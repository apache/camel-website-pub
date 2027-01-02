# Kubernetes Job

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Start a program in the cluster that runs until its work is done, and wait for the result.

It is one of the [Kubernetes components](kubernetes-summary.md). See [Connecting to the cluster](kubernetes-summary.md#_connecting_to_the_cluster) for the login, and for the role that a pod needs.

-   **Category**: Container, Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/kubernetes.md), [Quarkus](../../camel-quarkus/next/reference/extensions/kubernetes.md) (JVM and native)
-   **Secrets**: [`oauthToken`](#_endpoint_query_option_oauthToken), [`password`](#_endpoint_query_option_password), [`clientKeyAlgo`](#_endpoint_query_option_clientKeyAlgo), [`clientKeyData`](#_endpoint_query_option_clientKeyData) and [7 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-kubernetes</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-kubernetes-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-kubernetes</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-kubernetes` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Start a job for each file that comes in. The file `job.yaml` is the same one that you would give to `kubectl`:

```yaml
# job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: report
spec:
  backoffLimit: 2
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: report
          image: busybox
          command: ["echo", "The report is ready"]
```

**Java**

```java
from("file:orders")
    .setHeader("CamelKubernetesJobName",
        simple("report-${date:now:yyyyMMdd-HHmmss}"))
    .setHeader("CamelKubernetesJobSpec").groovy("""
        import io.fabric8.kubernetes.api.model.batch.v1.Job
        import io.fabric8.kubernetes.client.utils.Serialization
        Serialization.unmarshal(new File('job.yaml').text, Job).spec""")
    .to("kubernetes-job:local?operation=createJob&namespace=shop")
    .log("Started ${body.metadata.name}");
```

**XML**

```xml
<route>
  <from uri="file:orders"/>
  <setHeader name="CamelKubernetesJobName">
    <simple>report-${date:now:yyyyMMdd-HHmmss}</simple>
  </setHeader>
  <setHeader name="CamelKubernetesJobSpec">
    <groovy>
      import io.fabric8.kubernetes.api.model.batch.v1.Job
      import io.fabric8.kubernetes.client.utils.Serialization
      Serialization.unmarshal(new File('job.yaml').text, Job).spec
    </groovy>
  </setHeader>
  <to uri="kubernetes-job:local?operation=createJob&amp;namespace=shop"/>
  <log message="Started ${body.metadata.name}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:orders
      steps:
        - setHeader:
            name: CamelKubernetesJobName
            expression:
              simple:
                expression: "report-${date:now:yyyyMMdd-HHmmss}"
        - setHeader:
            name: CamelKubernetesJobSpec
            expression:
              groovy:
                expression: |-
                  import io.fabric8.kubernetes.api.model.batch.v1.Job
                  import io.fabric8.kubernetes.client.utils.Serialization
                  Serialization.unmarshal(new File('job.yaml').text, Job).spec
        - to:
            uri: kubernetes-job:local
            parameters:
              operation: createJob
              namespace: shop
        - log:
            message: "Started ${body.metadata.name}"
```

-   Each job needs a name of its own, so the route puts the time into it
    
-   `ttlSecondsAfterFinished` lets Kubernetes remove the job when it is done. Without it, the jobs stay
    
-   Groovy reads the file, so add the dependency `camel-groovy`. In Java, you can also use the builders of the Kubernetes client, such as `new JobSpecBuilder()`
    

## Wait for the Result

The route asks every two seconds until the job is done:

**Java**

```java
from("direct:start")
    .setHeader("CamelKubernetesJobName", simple("${body}"))
    .to("kubernetes-job:local?operation=getJob&namespace=shop")
    .loopDoWhile().groovy("""
        !body.status.conditions.any { it.type in ['Complete', 'Failed'] }""")
        .delay(2000).end()
        .to("kubernetes-job:local?operation=getJob&namespace=shop")
    .end()
    .choice()
        .when(simple("${body.status.succeeded} > 0"))
            .log("${body.metadata.name} is done")
        .otherwise()
            .log("${body.metadata.name} failed")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelKubernetesJobName">
    <simple>${body}</simple>
  </setHeader>
  <to uri="kubernetes-job:local?operation=getJob&amp;namespace=shop"/>
  <loop doWhile="true">
    <groovy>!body.status.conditions.any { it.type in ['Complete', 'Failed'] }</groovy>
    <delay>
      <constant>2000</constant>
    </delay>
    <to uri="kubernetes-job:local?operation=getJob&amp;namespace=shop"/>
  </loop>
  <choice>
    <when>
      <simple>${body.status.succeeded} > 0</simple>
      <log message="${body.metadata.name} is done"/>
    </when>
    <otherwise>
      <log message="${body.metadata.name} failed"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelKubernetesJobName
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: kubernetes-job:local
            parameters:
              operation: getJob
              namespace: shop
        - loop:
            doWhile: true
            expression:
              groovy:
                expression: "!body.status.conditions.any { it.type in ['Complete', 'Failed'] }"
            steps:
              - delay:
                  expression:
                    constant:
                      expression: "2000"
              - to:
                  uri: kubernetes-job:local
                  parameters:
                    operation: getJob
                    namespace: shop
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body.status.succeeded} > 0"
                steps:
                  - log:
                      message: "${body.metadata.name} is done"
            otherwise:
              steps:
                - log:
                    message: "${body.metadata.name} failed"
```

The message body is the name of the job.

## The exact rules

The rest of the page is for looking up.

## All Operations

The option `operation` says what the producer (`to`) does:

   
| Operation | Must be there | Can be there | Message body after it |
| --- | --- | --- | --- |
| `listJob` | – | namespace | A `List` of `Job` |
| `listJobByLabels` | `CamelKubernetesJobLabels` | namespace | A `List` of `Job` |
| `getJob` | `CamelKubernetesJobName` namespace | – | The `Job`, or `null` when there is none |
| `createJob` | `CamelKubernetesJobName` `CamelKubernetesJobSpec` namespace | `CamelKubernetesJobAnnotations` `CamelKubernetesJobLabels` | The new `Job` |
| `updateJob` | `CamelKubernetesJobName` `CamelKubernetesJobSpec` namespace | `CamelKubernetesJobAnnotations` `CamelKubernetesJobLabels` | The changed `Job` |
| `deleteJob` | `CamelKubernetesJobName` namespace | – | The body is not changed |

-   **namespace** is the option `namespace`, or the header `CamelKubernetesNamespaceName`. The header wins when both are there. Without one, the `list` operations give you the objects of all namespaces
    
-   `update` replaces what is there. Labels and annotations that you do not send are removed, and it fails when there is no object with this name
    
-   In the [role](kubernetes-summary.md#_permissions) of the pod, `apiGroups` is `["batch"]` and `resources` is `["jobs"]`
    
-   The header `CamelKubernetesOperation` chooses the operation when the option `operation` is not set
    

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Kubernetes Job endpoint is configured using URI syntax:

```
kubernetes-job:masterUrl
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **masterUrl** (producer) | **Required** The URL of the Kubernetes API server, such as [https://kubernetes.default.svc](https://kubernetes.default.svc). Use local or client to create the Kubernetes client from the auto-detected configuration (kubeconfig file, in-cluster service account, system properties and environment variables) without applying the options that configure the client (credentials, certificates, trustCerts, apiVersion, connectionTimeout). With a URL, the client also starts from the auto-detected configuration, and these options override it. Not used when the kubernetesClient option is set. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiVersion** (producer) | The default API version of the Kubernetes client (the client default is v1). The client uses it only for a resource type that does not give its own version, and the resource types of these components all give theirs. |  | String |
| **dnsDomain** (producer) | Not used. It was the DNS domain for the ServiceCall EIP, which was removed in Camel 4.19. |  | String |
| **kubernetesClient** (producer) | An existing Kubernetes client to use. The options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout) are then not used, and Camel does not close the client when the endpoint stops. |  | KubernetesClient |
| **namespace** (producer) | The namespace of the resources. For the producer, the CamelKubernetesNamespaceName header takes precedence. When neither is set, the list operations and the consumer cover all namespaces, and the operations on a single resource fail; openshift-deploymentconfigs then uses the namespace of the Kubernetes client, and kubernetes-custom-resources fails. Not used by kubernetes-namespaces, kubernetes-nodes and kubernetes-persistent-volumes, whose resources are cluster-scoped. When Camel creates the client from a URL, it is also the default namespace of the client. |  | String |
| **operation** (producer) | The producer operation to perform, such as listPods or createConfigMap; the page of each component lists its operations. When it is not set, the CamelKubernetesOperation header gives the operation; the option takes precedence over the header. |  | String |
| **portName** (producer) | Not used. It was the port name for the ServiceCall EIP, which was removed in Camel 4.19. |  | String |
| **portProtocol** (producer) | Not used. It was the port protocol for the ServiceCall EIP, which was removed in Camel 4.19. | tcp | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **connectionTimeout** (advanced) | The timeout in milliseconds to establish a connection to the API server. When it is not set, the Kubernetes client default of 10000 applies; 0 or less leaves the timeout to the HTTP client implementation. |  | Integer |
| **caCertData** (security) | The certificate of the certificate authority (CA) to trust for the API server, as Base64-encoded PEM data. Takes precedence over caCertFile. |  | String |
| **caCertFile** (security) | The path of a PEM file with the certificate of the certificate authority (CA) to trust for the API server. caCertData takes precedence over it. |  | String |
| **clientCertData** (security) | The client certificate for TLS client authentication, as Base64-encoded PEM data. Takes precedence over clientCertFile, and is used only together with clientKeyData or clientKeyFile. |  | String |
| **clientCertFile** (security) | The path of a PEM file with the client certificate for TLS client authentication. Used only together with clientKeyData or clientKeyFile; clientCertData takes precedence over it. |  | String |
| **clientKeyAlgo** (security) | The algorithm of the client private key: RSA (the default of the Kubernetes client) or EC. |  | String |
| **clientKeyData** (security) | The private key for TLS client authentication, as Base64-encoded unencrypted PEM data. Takes precedence over clientKeyFile. |  | String |
| **clientKeyFile** (security) | The path of a file with the private key for TLS client authentication, as unencrypted PEM. clientKeyData takes precedence over it. |  | String |
| **clientKeyPassphrase** (security) | The password with which the Kubernetes client protects the client private key in the key store that it builds in memory (the client default is changeit). It does not decrypt the key, which must be unencrypted. |  | String |
| **oauthToken** (security) | The bearer token to authenticate to the API server, such as a service account token or an OAuth access token. When it is set, username and password are not used. |  | String |
| **password** (security) | The password for HTTP basic authentication to the API server. Used only together with username, and not when oauthToken is set. |  | String |
| **trustCerts** (security) | Whether to trust any certificate of the API server without checking it. This is insecure: set caCertData or caCertFile instead. Setting it to false does not override true from the auto-detected configuration. |  | Boolean |
| **username** (security) | The username for HTTP basic authentication to the API server. Used only together with password, and not when oauthToken is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.kubernetes-job.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **kubernetesClient** (producer) | **Autowired** An existing Kubernetes client for the endpoints of this component that do not set their own kubernetesClient option. The endpoints then do not use the options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout). |  | KubernetesClient |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Kubernetes Job component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKubernetesOperation** (producer) Constant: [`KUBERNETES_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_OPERATION) | The operation of the producer, such as listPods or createConfigMap. Used only when the operation option of the endpoint is not set; one of the two is required. |  | String |
| **CamelKubernetesNamespaceName** (producer) Constant: [`KUBERNETES_NAMESPACE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_NAMESPACE_NAME) | The namespace of the resource, which takes precedence over the namespace option of the endpoint. For kubernetes-namespaces, it is instead the name of the namespace to get, create, update or delete, where it is required. When no namespace is set, the list operations cover all namespaces (openshift-deploymentconfigs: the namespace of the Kubernetes client), getConfigMap, getDeployment and getDeploymentConfig use the namespace of the Kubernetes client, and the other operations fail; kubernetes-custom-resources requires a namespace for every operation. |  | String |
| **CamelKubernetesJobName** (producer) Constant: [`KUBERNETES_JOB_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_JOB_NAME) | The name of the Job for getJob, createJob, updateJob and deleteJob, where it is required. |  | String |
| **CamelKubernetesJobSpec** (producer) Constant: [`KUBERNETES_JOB_SPEC`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_JOB_SPEC) | The JobSpec of the Job to create or update; required for createJob and updateJob. |  | JobSpec |
| **CamelKubernetesJobLabels** (producer) Constant: [`KUBERNETES_JOB_LABELS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_JOB_LABELS) | The labels, as a map of label keys to values: listJobByLabels (where they are required) lists only the Jobs that have all of them, and createJob and updateJob set them as the labels of the Job. |  | Map |
| **CamelKubernetesJobAnnotations** (producer) Constant: [`KUBERNETES_JOB_ANNOTATIONS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_JOB_ANNOTATIONS) | The annotations, as a map of keys to values, that createJob and updateJob set on the Job. |  | Map |

## Message Body

The message body at each side of the Kubernetes Job component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Not used: the operations take their input from headers, such as the name of the Job in CamelKubernetesJobName and its JobSpec in CamelKubernetesJobSpec. |
| **Producer output** | `list`, `pojo`, `null` or `unchanged` | 
A List of the Jobs for the list operations, the Job of get, create and update (null when getJob finds none), and the body as it was after deleteJob.

-   With `operation=listJob`: `list`
    
-   With `operation=listJobByLabels`: `list`
    
-   With `operation=getJob`: `pojo` or `null`
    
-   With `operation=createJob`: `pojo` (`io.fabric8.kubernetes.api.model.batch.v1.Job`)
    
-   With `operation=updateJob`: `pojo` (`io.fabric8.kubernetes.api.model.batch.v1.Job`)
    
-   With `operation=deleteJob`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).