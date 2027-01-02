# Kubernetes Custom Resources

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Work with objects that did not come with Kubernetes, but that something else brought into your cluster, such as the certificates of cert-manager or the topics of Strimzi.

It is one of the [Kubernetes components](kubernetes-summary.md). See [Connecting to the cluster](kubernetes-summary.md#_connecting_to_the_cluster) for the login, and for the role that a pod needs.

-   **Category**: Container, Cloud
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.7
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

When do the certificates of cert-manager expire?

**Java**

```java
from("direct:start")
    .to("kubernetes-custom-resources:local?operation=listCustomResources"
        + "&namespace=shop&crdName=certificates.cert-manager.io"
        + "&crdGroup=cert-manager.io&crdVersion=v1"
        + "&crdPlural=certificates&crdScope=Namespaced")
    .split(simple("${body}"))
        .filter(simple("${body.additionalProperties[status]} != null"))
            .log("${body.metadata.name} expires on"
                + " ${body.additionalProperties[status][notAfter]}")
        .end()
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="kubernetes-custom-resources:local?operation=listCustomResources&amp;
           namespace=shop&amp;crdName=certificates.cert-manager.io&amp;
           crdGroup=cert-manager.io&amp;crdVersion=v1&amp;
           crdPlural=certificates&amp;crdScope=Namespaced"/>
  <split>
    <simple>${body}</simple>
    <filter>
      <simple>${body.additionalProperties[status]} != null</simple>
      <log message="${body.metadata.name} expires on ${body.additionalProperties[status][notAfter]}"/>
    </filter>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: kubernetes-custom-resources:local
            parameters:
              operation: listCustomResources
              namespace: shop
              crdName: certificates.cert-manager.io
              crdGroup: cert-manager.io
              crdVersion: v1
              crdPlural: certificates
              crdScope: Namespaced
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - filter:
                  expression:
                    simple:
                      expression: "${body.additionalProperties[status]} != null"
                  steps:
                    - log:
                        message: "${body.metadata.name} expires on ${body.additionalProperties[status][notAfter]}"
```

-   The five `crd` options tell Camel which objects you want. `kubectl get crd certificates.cert-manager.io -o yaml` shows their values: `crdName` is the name, and `crdPlural` is `spec.names.plural`
    
-   You can also give them as headers, such as `CamelKubernetesCRDName`. The options win
    
-   `namespace` must be there, for all operations
    
-   A new certificate has no `status` and no date yet, so the route leaves it out
    

## Create One from a File

The header `CamelKubernetesCRDInstance` is the text of the file, in YAML or JSON:

```yaml
# certificate.yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: shop
spec:
  secretName: shop-tls
  dnsNames: ["shop.example.com"]
  issuerRef:
    name: letsencrypt
    kind: ClusterIssuer
```

**Java**

```java
from("file:certificates")
    .setHeader("CamelKubernetesCRDInstance", simple("${bodyAs(String)}"))
    .to("kubernetes-custom-resources:local?operation=createCustomResource"
        + "&namespace=shop&crdName=certificates.cert-manager.io"
        + "&crdGroup=cert-manager.io&crdVersion=v1"
        + "&crdPlural=certificates&crdScope=Namespaced")
    .log("Created ${body.metadata.name}");
```

**XML**

```xml
<route>
  <from uri="file:certificates"/>
  <setHeader name="CamelKubernetesCRDInstance">
    <simple>${bodyAs(String)}</simple>
  </setHeader>
  <to uri="kubernetes-custom-resources:local?operation=createCustomResource&amp;
           namespace=shop&amp;crdName=certificates.cert-manager.io&amp;
           crdGroup=cert-manager.io&amp;crdVersion=v1&amp;
           crdPlural=certificates&amp;crdScope=Namespaced"/>
  <log message="Created ${body.metadata.name}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:certificates
      steps:
        - setHeader:
            name: CamelKubernetesCRDInstance
            expression:
              simple:
                expression: "${bodyAs(String)}"
        - to:
            uri: kubernetes-custom-resources:local
            parameters:
              operation: createCustomResource
              namespace: shop
              crdName: certificates.cert-manager.io
              crdGroup: cert-manager.io
              crdVersion: v1
              crdPlural: certificates
              crdScope: Namespaced
        - log:
            message: "Created ${body.metadata.name}"
```

## Notice a Change

Here the message body is JSON, and not a Java object:

**Java**

```java
from("kubernetes-custom-resources:local?namespace=shop"
    + "&crdName=certificates.cert-manager.io&crdGroup=cert-manager.io"
    + "&crdVersion=v1&crdPlural=certificates&crdScope=Namespaced")
    .log("${header.CamelKubernetesCRDEventAction} ${jq(.metadata.name)}");
```

**XML**

```xml
<route>
  <from uri="kubernetes-custom-resources:local?namespace=shop&amp;
             crdName=certificates.cert-manager.io&amp;
             crdGroup=cert-manager.io&amp;crdVersion=v1&amp;
             crdPlural=certificates&amp;crdScope=Namespaced"/>
  <log message="${header.CamelKubernetesCRDEventAction} ${jq(.metadata.name)}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kubernetes-custom-resources:local
      parameters:
        namespace: shop
        crdName: certificates.cert-manager.io
        crdGroup: cert-manager.io
        crdVersion: v1
        crdPlural: certificates
        crdScope: Namespaced
      steps:
        - log:
            message: "${header.CamelKubernetesCRDEventAction} ${jq(.metadata.name)}"
```

## The exact rules

The rest of the page is for looking up.

## All Operations

The option `operation` says what the producer (`to`) does:

   
| Operation | Must be there | Can be there | Message body after it |
| --- | --- | --- | --- |
| `listCustomResources` | namespace | – | A `List` with the objects |
| `listCustomResourcesByLabels` | `CamelKubernetesCRDLabels` namespace | – | A `List` with the objects |
| `getCustomResource` | `CamelKubernetesCRDInstanceName` namespace | – | A `Map` with the object, empty when there is none |
| `deleteCustomResource` | `CamelKubernetesCRDInstanceName` namespace | – | The body is not changed. The header `CamelKubernetesDeleteResult` is `true`, or `false` when there is none |
| `createCustomResource` | `CamelKubernetesCRDInstance` namespace | – | The new object |
| `updateCustomResource` | `CamelKubernetesCRDInstance` namespace | – | The changed object |

-   **namespace** is the option `namespace`, or the header `CamelKubernetesNamespaceName`. The header wins when both are there. It must always be there
    
-   `update` replaces what is there. Labels and annotations that you do not send are removed, and it fails when there is no object with this name
    
-   In the [role](kubernetes-summary.md#_permissions) of the pod, `apiGroups` is the value of `crdGroup`, and `resources` that of `crdPlural`
    
-   The header `CamelKubernetesOperation` chooses the operation when the option `operation` is not set
    

## Watch for Changes

The consumer (`from`) asks the cluster to tell it about each change. Each change is one message:

 
| Where | What |
| --- | --- |
| Message body | The object after the change, as JSON |
| Header `CamelKubernetesCRDEventAction` | `ADDED`, `MODIFIED` or `DELETED` |
| Header `CamelKubernetesCRDEventTimestamp` | When the message came, in milliseconds |

-   At the start, you also get one `ADDED` message for each object that is already there
    
-   One change in the cluster can give several `MODIFIED` messages, as the cluster writes the status step by step
    
-   When the connection breaks, Camel watches again by itself. Then `ADDED` can come again for the same object
    
-   When several copies of your application run, each of them gets all messages. To let only one of them work, see [Master](master-component.md)
    

The consumer needs the option `namespace` and all five `crd` options. It gets all objects of this kind in the namespace.

Jump to: [Endpoint Options](#_generated_endpoint) (34) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (13) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Kubernetes Custom Resources endpoint is configured using URI syntax:

```
kubernetes-custom-resources:masterUrl
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **masterUrl** (common) | **Required** The URL of the Kubernetes API server, such as [https://kubernetes.default.svc](https://kubernetes.default.svc). Use local or client to create the Kubernetes client from the auto-detected configuration (kubeconfig file, in-cluster service account, system properties and environment variables) without applying the options that configure the client (credentials, certificates, trustCerts, apiVersion, connectionTimeout). With a URL, the client also starts from the auto-detected configuration, and these options override it. Not used when the kubernetesClient option is set. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiVersion** (common) | The default API version of the Kubernetes client (the client default is v1). The client uses it only for a resource type that does not give its own version, and the resource types of these components all give theirs. |  | String |
| **crdGroup** (common) | The API group of the custom resource, such as sources.knative.dev. Used only by kubernetes-custom-resources: the consumer requires it, and the producer uses the CamelKubernetesCRDGroup header when it is not set. |  | String |
| **crdName** (common) | The name of the custom resource definition (CRD), such as githubsources.sources.knative.dev. Used only by kubernetes-custom-resources: the consumer requires it, and the producer uses the CamelKubernetesCRDName header when it is not set. |  | String |
| **crdPlural** (common) | The plural name of the custom resource, as used in its API path, such as githubsources. Used only by kubernetes-custom-resources: the consumer requires it, and the producer uses the CamelKubernetesCRDPlural header when it is not set. |  | String |
| **crdScope** (common) | The scope of the custom resource: Namespaced or Cluster (the client takes any value other than Namespaced as cluster-scoped). Used only by kubernetes-custom-resources: the consumer requires it, and the producer uses the CamelKubernetesCRDScope header when it is not set. |  | String |
| **crdVersion** (common) | The version of the custom resource API, such as v1alpha1. Used only by kubernetes-custom-resources: the consumer requires it, and the producer uses the CamelKubernetesCRDVersion header when it is not set. |  | String |
| **dnsDomain** (common) | Not used. It was the DNS domain for the ServiceCall EIP, which was removed in Camel 4.19. |  | String |
| **kubernetesClient** (common) | An existing Kubernetes client to use. The options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout) are then not used, and Camel does not close the client when the endpoint stops. |  | KubernetesClient |
| **namespace** (common) | The namespace of the resources. For the producer, the CamelKubernetesNamespaceName header takes precedence. When neither is set, the list operations and the consumer cover all namespaces, and the operations on a single resource fail; openshift-deploymentconfigs then uses the namespace of the Kubernetes client, and kubernetes-custom-resources fails. Not used by kubernetes-namespaces, kubernetes-nodes and kubernetes-persistent-volumes, whose resources are cluster-scoped. When Camel creates the client from a URL, it is also the default namespace of the client. |  | String |
| **portName** (common) | Not used. It was the port name for the ServiceCall EIP, which was removed in Camel 4.19. |  | String |
| **portProtocol** (common) | Not used. It was the port protocol for the ServiceCall EIP, which was removed in Camel 4.19. | tcp | String |
| **labelKey** (consumer) | The label key that the consumer filters the watched resources on. Used only together with labelValue, and it takes precedence over resourceName. Not used by kubernetes-custom-resources. |  | String |
| **labelValue** (consumer) | The label value that the consumer filters the watched resources on. Used only together with labelKey. Not used by kubernetes-custom-resources. |  | String |
| **poolSize** (consumer) | The number of threads of the consumer that create the watch, and watch again when the Kubernetes client closed it with an error. The client delivers the events one at a time on its own threads, so one thread is enough. | 1 | int |
| **resourceName** (consumer) | The name of the single resource that the consumer watches. Not used when labelKey and labelValue are set, nor when namespace is not set, except by kubernetes-namespaces and kubernetes-nodes, whose resources are cluster-scoped. Not used by kubernetes-custom-resources. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **operation** (producer) | The producer operation to perform, such as listPods or createConfigMap; the page of each component lists its operations. When it is not set, the CamelKubernetesOperation header gives the operation; the option takes precedence over the header. |  | String |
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.kubernetes-custom-resources.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **kubernetesClient** (common) | **Autowired** An existing Kubernetes client for the endpoints of this component that do not set their own kubernetesClient option. The endpoints then do not use the options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout). |  | KubernetesClient |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Kubernetes Custom Resources component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKubernetesOperation** (producer) Constant: [`KUBERNETES_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_OPERATION) | The operation of the producer, such as listPods or createConfigMap. Used only when the operation option of the endpoint is not set; one of the two is required. |  | String |
| **CamelKubernetesNamespaceName** (producer) Constant: [`KUBERNETES_NAMESPACE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_NAMESPACE_NAME) | The namespace of the resource, which takes precedence over the namespace option of the endpoint. For kubernetes-namespaces, it is instead the name of the namespace to get, create, update or delete, where it is required. When no namespace is set, the list operations cover all namespaces (openshift-deploymentconfigs: the namespace of the Kubernetes client), getConfigMap, getDeployment and getDeploymentConfig use the namespace of the Kubernetes client, and the other operations fail; kubernetes-custom-resources requires a namespace for every operation. |  | String |
| **CamelKubernetesCRDInstanceName** (producer) Constant: [`KUBERNETES_CRD_INSTANCE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRD_INSTANCE_NAME) | The name of the custom resource for getCustomResource and deleteCustomResource, where it is required. createCustomResource and updateCustomResource take the name in the manifest of the CamelKubernetesCRDInstance header. |  | String |
| **CamelKubernetesCRDEventTimestamp** (consumer) Constant: [`KUBERNETES_CRD_EVENT_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRD_EVENT_TIMESTAMP) | The time when the consumer received the watch event, in milliseconds since the Unix epoch (not the time of the change in Kubernetes). |  | long |
| **CamelKubernetesCRDEventAction** (consumer) Constant: [`KUBERNETES_CRD_EVENT_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRD_EVENT_ACTION) | 
The action of the watch event that the consumer received: ADDED, MODIFIED or DELETED. The message body is the custom resource as a JSON string.

Enum values:

-   ADDED
    
-   MODIFIED
    
-   DELETED
    
-   ERROR
    
-   BOOKMARK
    





 |  | Action |
| **CamelKubernetesCRDName** (producer) Constant: [`KUBERNETES_CRD_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRD_NAME) | The name of the custom resource definition (its plural name and group joined by a dot), such as githubsources.sources.knative.dev. Used by the producer when the crdName option is not set (the option takes precedence); every operation needs all five custom resource definition values (name, group, scope, version and plural), from the options or the headers. |  | String |
| **CamelKubernetesCRDGroup** (producer) Constant: [`KUBERNETES_CRD_GROUP`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRD_GROUP) | The API group of the custom resources, such as sources.knative.dev. Used by the producer when the crdGroup option is not set (the option takes precedence); every operation needs all five custom resource definition values (name, group, scope, version and plural), from the options or the headers. |  | String |
| **CamelKubernetesCRDScope** (producer) Constant: [`KUBERNETES_CRD_SCOPE`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRD_SCOPE) | The scope of the custom resources, Namespaced or Cluster. Used by the producer when the crdScope option is not set (the option takes precedence); every operation needs all five custom resource definition values (name, group, scope, version and plural), from the options or the headers. |  | String |
| **CamelKubernetesCRDVersion** (producer) Constant: [`KUBERNETES_CRD_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRD_VERSION) | The API version of the custom resources, such as v1alpha1. Used by the producer when the crdVersion option is not set (the option takes precedence); every operation needs all five custom resource definition values (name, group, scope, version and plural), from the options or the headers. |  | String |
| **CamelKubernetesCRDPlural** (producer) Constant: [`KUBERNETES_CRD_PLURAL`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRD_PLURAL) | The plural name of the custom resources, as in the URL path of the API, such as githubsources. Used by the producer when the crdPlural option is not set (the option takes precedence); every operation needs all five custom resource definition values (name, group, scope, version and plural), from the options or the headers. |  | String |
| **CamelKubernetesCRDLabels** (producer) Constant: [`KUBERNETES_CRD_LABELS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRD_LABELS) | The labels, as a map of label keys to values: listCustomResourcesByLabels (where they are required) lists only the custom resources that have all of them. |  | Map |
| **CamelKubernetesCRDInstance** (producer) Constant: [`KUBERNETES_CRD_INSTANCE`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CRD_INSTANCE) | The manifest of the custom resource to create or update, as a JSON or YAML string (the Kubernetes client reads it as YAML unless it starts with \\{ or \[); required for createCustomResource and updateCustomResource. |  | String |
| **CamelKubernetesDeleteResult** (producer) Constant: [`KUBERNETES_DELETE_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_DELETE_RESULT) | Set by deleteCustomResource: true when the custom resource was deleted, false when it did not exist. The message body is not changed. |  | boolean |

## Message Body

The message body at each side of the Kubernetes Custom Resources component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` (`java.lang.String`), as json | The custom resource that changed as JSON text, with the action (ADDED, MODIFIED or DELETED) in the CamelKubernetesCRDEventAction header. |
| **Producer input** | `any` | Not used: the operations take their input from headers, such as the name of the instance in CamelKubernetesCRDInstanceName and, for createCustomResource and updateCustomResource, the instance as JSON text in CamelKubernetesCRDInstance. |
| **Producer output** | `list`, `map`, `pojo` or `unchanged` | 
A JsonArray of the GenericKubernetesResource of the instances for the list operations, a JsonObject of the instance for getCustomResource (an empty one when it is not found), and the GenericKubernetesResource of create and update. deleteCustomResource leaves the body as it was, with whether it deleted the instance in the CamelKubernetesDeleteResult header.

-   With `operation=listCustomResources`: `list` (`org.apache.camel.util.json.JsonArray`)
    
-   With `operation=listCustomResourcesByLabels`: `list` (`org.apache.camel.util.json.JsonArray`)
    
-   With `operation=getCustomResource`: `map` (`org.apache.camel.util.json.JsonObject`)
    
-   With `operation=createCustomResource`: `pojo` (`io.fabric8.kubernetes.api.model.GenericKubernetesResource`)
    
-   With `operation=updateCustomResource`: `pojo` (`io.fabric8.kubernetes.api.model.GenericKubernetesResource`)
    
-   With `operation=deleteCustomResource`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).