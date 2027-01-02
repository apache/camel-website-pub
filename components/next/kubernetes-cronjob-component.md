# Kubernetes Cronjob

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Create, pause and list cron jobs, which are programs that Kubernetes starts at fixed times.

It is one of the [Kubernetes components](kubernetes-summary.md). See [Connecting to the cluster](kubernetes-summary.md#_connecting_to_the_cluster) for the login, and for the role that a pod needs.

-   **Category**: Container, Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.3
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

Pause the cron job `backup`, for example during maintenance:

**Java**

```java
from("direct:start")
    .setHeader("CamelKubernetesCronJobName", constant("backup"))
    .to("kubernetes-cronjob:local?operation=getCronJob&namespace=shop")
    .script().groovy("body.spec.suspend = true")
    .setHeader("CamelKubernetesCronJobSpec", simple("${body.spec}"))
    .setHeader("CamelKubernetesCronJobLabels",
        simple("${body.metadata.labels}"))
    .setHeader("CamelKubernetesCronJobAnnotations",
        simple("${body.metadata.annotations}"))
    .to("kubernetes-cronjob:local?operation=updateCronJob&namespace=shop")
    .log("Paused: ${body.spec.suspend}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelKubernetesCronJobName">
    <constant>backup</constant>
  </setHeader>
  <to uri="kubernetes-cronjob:local?operation=getCronJob&amp;
           namespace=shop"/>
  <script>
    <groovy>body.spec.suspend = true</groovy>
  </script>
  <setHeader name="CamelKubernetesCronJobSpec">
    <simple>${body.spec}</simple>
  </setHeader>
  <setHeader name="CamelKubernetesCronJobLabels">
    <simple>${body.metadata.labels}</simple>
  </setHeader>
  <setHeader name="CamelKubernetesCronJobAnnotations">
    <simple>${body.metadata.annotations}</simple>
  </setHeader>
  <to uri="kubernetes-cronjob:local?operation=updateCronJob&amp;
           namespace=shop"/>
  <log message="Paused: ${body.spec.suspend}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelKubernetesCronJobName
            expression:
              constant:
                expression: backup
        - to:
            uri: kubernetes-cronjob:local
            parameters:
              operation: getCronJob
              namespace: shop
        - script:
            expression:
              groovy:
                expression: body.spec.suspend = true
        - setHeader:
            name: CamelKubernetesCronJobSpec
            expression:
              simple:
                expression: "${body.spec}"
        - setHeader:
            name: CamelKubernetesCronJobLabels
            expression:
              simple:
                expression: "${body.metadata.labels}"
        - setHeader:
            name: CamelKubernetesCronJobAnnotations
            expression:
              simple:
                expression: "${body.metadata.annotations}"
        - to:
            uri: kubernetes-cronjob:local
            parameters:
              operation: updateCronJob
              namespace: shop
        - log:
            message: "Paused: ${body.spec.suspend}"
```

-   With `false`, it starts again at its next time
    
-   The route sends the labels and annotations too, because `updateCronJob` removes those that it does not get
    
-   To start a **route** at fixed times, you need no cron job. See [Quartz](quartz-component.md) and [Timer](timer-component.md)
    

## When Did They Run Last?

**Java**

```java
from("timer:cronjobs?period=60000")
    .to("kubernetes-cronjob:local?operation=listCronJob")
    .split(simple("${body}"))
        .log("${body.metadata.name} (${body.spec.schedule}) ran at"
            + " ${body.status.lastScheduleTime}")
    .end();
```

**XML**

```xml
<route>
  <from uri="timer:cronjobs?period=60000"/>
  <to uri="kubernetes-cronjob:local?operation=listCronJob"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.metadata.name} (${body.spec.schedule}) ran at ${body.status.lastScheduleTime}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:cronjobs
      parameters:
        period: 60000
      steps:
        - to:
            uri: kubernetes-cronjob:local
            parameters:
              operation: listCronJob
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.metadata.name} (${body.spec.schedule}) ran at ${body.status.lastScheduleTime}"
```

## Create One from a File

**Java**

```java
from("direct:start")
    .setHeader("CamelKubernetesCronJobName", constant("backup"))
    .setHeader("CamelKubernetesCronJobSpec").groovy("""
        import io.fabric8.kubernetes.api.model.batch.v1.CronJob
        import io.fabric8.kubernetes.client.utils.Serialization
        Serialization.unmarshal(new File('cronjob.yaml').text, CronJob).spec""")
    .to("kubernetes-cronjob:local?operation=createCronJob&namespace=shop")
    .log("Created ${body.metadata.name}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelKubernetesCronJobName">
    <constant>backup</constant>
  </setHeader>
  <setHeader name="CamelKubernetesCronJobSpec">
    <groovy>
      import io.fabric8.kubernetes.api.model.batch.v1.CronJob
      import io.fabric8.kubernetes.client.utils.Serialization
      Serialization.unmarshal(new File('cronjob.yaml').text, CronJob).spec
    </groovy>
  </setHeader>
  <to uri="kubernetes-cronjob:local?operation=createCronJob&amp;
           namespace=shop"/>
  <log message="Created ${body.metadata.name}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelKubernetesCronJobName
            expression:
              constant:
                expression: backup
        - setHeader:
            name: CamelKubernetesCronJobSpec
            expression:
              groovy:
                expression: |-
                  import io.fabric8.kubernetes.api.model.batch.v1.CronJob
                  import io.fabric8.kubernetes.client.utils.Serialization
                  Serialization.unmarshal(new File('cronjob.yaml').text, CronJob).spec
        - to:
            uri: kubernetes-cronjob:local
            parameters:
              operation: createCronJob
              namespace: shop
        - log:
            message: "Created ${body.metadata.name}"
```

Groovy reads the file, so add the dependency `camel-groovy`. In Java, you can also use the builders of the Kubernetes client, such as `new CronJobSpecBuilder()`.

## The exact rules

The rest of the page is for looking up.

## All Operations

The option `operation` says what the producer (`to`) does:

   
| Operation | Must be there | Can be there | Message body after it |
| --- | --- | --- | --- |
| `listCronJob` | – | namespace | A `List` of `CronJob` |
| `listCronJobByLabels` | `CamelKubernetesCronJobLabels` | namespace | A `List` of `CronJob` |
| `getCronJob` | `CamelKubernetesCronJobName` namespace | – | The `CronJob`, or `null` when there is none |
| `createCronJob` | `CamelKubernetesCronJobName` `CamelKubernetesCronJobSpec` namespace | `CamelKubernetesCronJobAnnotations` `CamelKubernetesCronJobLabels` | The new `CronJob` |
| `updateCronJob` | `CamelKubernetesCronJobName` `CamelKubernetesCronJobSpec` namespace | `CamelKubernetesCronJobAnnotations` `CamelKubernetesCronJobLabels` | The changed `CronJob` |
| `deleteCronJob` | `CamelKubernetesCronJobName` namespace | – | The body is not changed |

-   **namespace** is the option `namespace`, or the header `CamelKubernetesNamespaceName`. The header wins when both are there. Without one, the `list` operations give you the objects of all namespaces
    
-   `update` replaces what is there. Labels and annotations that you do not send are removed, and it fails when there is no object with this name
    
-   In the [role](kubernetes-summary.md#_permissions) of the pod, `apiGroups` is `["batch"]` and `resources` is `["cronjobs"]`
    
-   The header `CamelKubernetesOperation` chooses the operation when the option `operation` is not set
    

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (5) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Kubernetes Cronjob endpoint is configured using URI syntax:

```
kubernetes-cronjob:masterUrl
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.kubernetes-cronjob.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **kubernetesClient** (producer) | **Autowired** An existing Kubernetes client for the endpoints of this component that do not set their own kubernetesClient option. The endpoints then do not use the options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout). |  | KubernetesClient |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Kubernetes Cronjob component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKubernetesOperation** (producer) Constant: [`KUBERNETES_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_OPERATION) | The operation of the producer, such as listPods or createConfigMap. Used only when the operation option of the endpoint is not set; one of the two is required. |  | String |
| **CamelKubernetesCronJobLabels** (producer) Constant: [`KUBERNETES_CRON_JOB_LABELS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRON_JOB_LABELS) | The labels, as a map of label keys to values: listCronJobByLabels (where they are required) lists only the CronJobs that have all of them, and createCronJob and updateCronJob set them as the labels of the CronJob. |  | Map |
| **CamelKubernetesCronJobName** (producer) Constant: [`KUBERNETES_CRON_JOB_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRON_JOB_NAME) | The name of the CronJob for getCronJob, createCronJob, updateCronJob and deleteCronJob, where it is required. |  | String |
| **CamelKubernetesCronJobSpec** (producer) Constant: [`KUBERNETES_CRON_JOB_SPEC`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRON_JOB_SPEC) | The CronJobSpec of the CronJob to create or update; required for createCronJob and updateCronJob. |  | CronJobSpec |
| **CamelKubernetesCronJobAnnotations** (producer) Constant: [`KUBERNETES_CRON_JOB_ANNOTATIONS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRON_JOB_ANNOTATIONS) | The annotations, as a map of keys to values, that createCronJob and updateCronJob set on the CronJob. |  | Map |

## Message Body

The message body at each side of the Kubernetes Cronjob component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Not used: the operations take their input from headers, such as the name of the CronJob in CamelKubernetesCronJobName and its CronJobSpec in CamelKubernetesCronJobSpec. |
| **Producer output** | `list`, `pojo`, `null` or `unchanged` | 
A List of the CronJobs for the list operations, the CronJob of get, create and update (null when getCronJob finds none), and the body as it was after deleteCronJob.

-   With `operation=listCronJob`: `list`
    
-   With `operation=listCronJobByLabels`: `list`
    
-   With `operation=getCronJob`: `pojo` or `null`
    
-   With `operation=createCronJob`: `pojo` (`io.fabric8.kubernetes.api.model.batch.v1.CronJob`)
    
-   With `operation=updateCronJob`: `pojo` (`io.fabric8.kubernetes.api.model.batch.v1.CronJob`)
    
-   With `operation=deleteCronJob`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).