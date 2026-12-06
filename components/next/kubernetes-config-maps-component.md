# Kubernetes ConfigMap

**Since Camel 2.17**

**Both producer and consumer are supported**

The Kubernetes ConfigMap component is one of [Kubernetes Components](kubernetes-summary.md) which provides a producer to execute Kubernetes ConfigMap operations and a consumer to consume events related to ConfigMap objects.

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The Kubernetes ConfigMap component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **kubernetesClient** (common) | **Autowired** An existing Kubernetes client for the endpoints of this component that do not set their own kubernetesClient option. The endpoints then do not use the options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout). |  | KubernetesClient |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which mean any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Kubernetes ConfigMap endpoint is configured using URI syntax:

kubernetes-config-maps:masterUrl

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **masterUrl** (common) | **Required** The URL of the Kubernetes API server, such as [https://kubernetes.default.svc](https://kubernetes.default.svc). Use local or client to create the Kubernetes client from the auto-detected configuration (kubeconfig file, in-cluster service account, system properties and environment variables) without applying the options that configure the client (credentials, certificates, trustCerts, apiVersion, connectionTimeout). With a URL, the client also starts from the auto-detected configuration, and these options override it. Not used when the kubernetesClient option is set. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiVersion** (common) | The default API version of the Kubernetes client (the client default is v1). The client uses it only for a resource type that does not give its own version, and the resource types of these components all give theirs. |  | String |
| **dnsDomain** (common) | Not used. It was the DNS domain for the ServiceCall EIP, which was removed in Camel 4.19. |  | String |
| **kubernetesClient** (common) | An existing Kubernetes client to use. The options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout) are then not used, and Camel does not close the client when the endpoint stops. |  | KubernetesClient |
| **namespace** (common) | The namespace of the resources. For the producer, the CamelKubernetesNamespaceName header takes precedence. When neither is set, the list operations and the consumer cover all namespaces, and the operations on a single resource fail; openshift-deploymentconfigs then uses the namespace of the Kubernetes client, and kubernetes-custom-resources fails. Not used by kubernetes-namespaces, kubernetes-nodes and kubernetes-persistent-volumes, whose resources are cluster-scoped. When Camel creates the client from a URL, it is also the default namespace of the client. |  | String |
| **portName** (common) | Not used. It was the port name for the ServiceCall EIP, which was removed in Camel 4.19. |  | String |
| **portProtocol** (common) | Not used. It was the port protocol for the ServiceCall EIP, which was removed in Camel 4.19. | tcp | String |
| **crdGroup** (consumer) | The API group of the custom resource, such as sources.knative.dev. Used only by kubernetes-custom-resources: the consumer requires it, and the producer uses the CamelKubernetesCRDGroup header when it is not set. |  | String |
| **crdName** (consumer) | The name of the custom resource definition (CRD), such as githubsources.sources.knative.dev. Used only by kubernetes-custom-resources: the consumer requires it, and the producer uses the CamelKubernetesCRDName header when it is not set. |  | String |
| **crdPlural** (consumer) | The plural name of the custom resource, as used in its API path, such as githubsources. Used only by kubernetes-custom-resources: the consumer requires it, and the producer uses the CamelKubernetesCRDPlural header when it is not set. |  | String |
| **crdScope** (consumer) | The scope of the custom resource: Namespaced or Cluster (the client takes any value other than Namespaced as cluster-scoped). Used only by kubernetes-custom-resources: the consumer requires it, and the producer uses the CamelKubernetesCRDScope header when it is not set. |  | String |
| **crdVersion** (consumer) | The version of the custom resource API, such as v1alpha1. Used only by kubernetes-custom-resources: the consumer requires it, and the producer uses the CamelKubernetesCRDVersion header when it is not set. |  | String |
| **labelKey** (consumer) | The label key that the consumer filters the watched resources on. Used only together with labelValue, and it takes precedence over resourceName. Not used by kubernetes-custom-resources. |  | String |
| **labelValue** (consumer) | The label value that the consumer filters the watched resources on. Used only together with labelKey. Not used by kubernetes-custom-resources. |  | String |
| **poolSize** (consumer) | The number of threads of the consumer that create the watch, and watch again when the Kubernetes client closed it with an error. The client delivers the events one at a time on its own threads, so one thread is enough. | 1 | int |
| **resourceName** (consumer) | The name of the single resource that the consumer watches. Not used when labelKey and labelValue are set, nor when namespace is not set, except by kubernetes-namespaces and kubernetes-nodes, whose resources are cluster-scoped. Not used by kubernetes-custom-resources. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which mean any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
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

## Message Headers

The Kubernetes ConfigMap component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKubernetesOperation** (producer) Constant: [`KUBERNETES_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_OPERATION) | The operation of the producer, such as listPods or createConfigMap. Used only when the operation option of the endpoint is not set; one of the two is required. |  | String |
| **CamelKubernetesNamespaceName** (producer) Constant: [`KUBERNETES_NAMESPACE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_NAMESPACE_NAME) | The namespace of the resource, which takes precedence over the namespace option of the endpoint. For kubernetes-namespaces, it is instead the name of the namespace to get, create, update or delete, where it is required. When no namespace is set, the list operations cover all namespaces (openshift-deploymentconfigs: the namespace of the Kubernetes client), getConfigMap, getDeployment and getDeploymentConfig use the namespace of the Kubernetes client, and the other operations fail; kubernetes-custom-resources requires a namespace for every operation. |  | String |
| **CamelKubernetesConfigMapsLabels** (producer) Constant: [`KUBERNETES_CONFIGMAPS_LABELS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CONFIGMAPS_LABELS) | The labels, as a map of label keys to values: listConfigMapsByLabels (where they are required) lists only the ConfigMaps that have all of them, and createConfigMap and updateConfigMap set them as the labels of the ConfigMap. |  | Map |
| **CamelKubernetesConfigMapName** (producer) Constant: [`KUBERNETES_CONFIGMAP_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CONFIGMAP_NAME) | The name of the ConfigMap for getConfigMap, createConfigMap, updateConfigMap and deleteConfigMap, where it is required. |  | String |
| **CamelKubernetesConfigData** (producer) Constant: [`KUBERNETES_CONFIGMAP_DATA`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CONFIGMAP_DATA) | The data of the ConfigMap, as a map of keys to values; required for createConfigMap and updateConfigMap. |  | Map |
| **CamelKubernetesConfigMapsAnnotations** (producer) Constant: [`KUBERNETES_CONFIGMAPS_ANNOTATIONS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_CONFIGMAPS_ANNOTATIONS) | The annotations, as a map of keys to values, that createConfigMap and updateConfigMap set on the ConfigMap. |  | Map |
| **CamelKubernetesEventAction** (consumer) Constant: [`KUBERNETES_EVENT_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_ACTION) | 
The action of the watch event that the consumer received: ADDED, MODIFIED or DELETED. For kubernetes-events, the createEvent and updateEvent operations of the producer read a header of the same name as the action of the Event.

Enum values:

-   ADDED
    
-   MODIFIED
    
-   DELETED
    
-   ERROR
    
-   BOOKMARK
    





 |  | Action |
| **CamelKubernetesEventTimestamp** (consumer) Constant: [`KUBERNETES_EVENT_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_TIMESTAMP) | The time when the consumer received the watch event, in milliseconds since the Unix epoch (not the time of the change in Kubernetes). |  | long |

## Message Body

The message body at each side of the Kubernetes ConfigMap component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`io.fabric8.kubernetes.api.model.ConfigMap`) | The ConfigMap that changed, with the action (ADDED, MODIFIED or DELETED) in the CamelKubernetesEventAction header. |
| **Producer input** | `any` | Not used: the operations take their input from headers, such as the name of the ConfigMap in CamelKubernetesConfigMapName and its data as a Map in CamelKubernetesConfigData. |
| **Producer output** | `list`, `pojo`, `null` or `value` | 
A List of the ConfigMaps for the list operations, the ConfigMap of get, create and update (null when getConfigMap finds none), and a Boolean of whether deleteConfigMap deleted it.

-   With `operation=listConfigMaps`: `list`
    
-   With `operation=listConfigMapsByLabels`: `list`
    
-   With `operation=getConfigMap`: `pojo` or `null`
    
-   With `operation=createConfigMap`: `pojo` (`io.fabric8.kubernetes.api.model.ConfigMap`)
    
-   With `operation=updateConfigMap`: `pojo` (`io.fabric8.kubernetes.api.model.ConfigMap`)
    
-   With `operation=deleteConfigMap`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Supported producer operation

-   `listConfigMaps`
    
-   `listConfigMapsByLabels`
    
-   `getConfigMap`
    
-   `createConfigMap`
    
-   `updateConfigMap`
    
-   `deleteConfigMap`
    

## Examples

### Kubernetes ConfigMaps Producer Examples

-   `listConfigMaps`: this operation lists the configmaps
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:list")
    .to("kubernetes-config-maps:///?kubernetesClient=#kubernetesClient&operation=listConfigMaps")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:list"/>
  <to uri="kubernetes-config-maps:///?kubernetesClient=#kubernetesClient&amp;operation=listConfigMaps"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:list
      steps:
        - to:
            uri: kubernetes-config-maps:///
            parameters:
              kubernetesClient: "#kubernetesClient"
              operation: listConfigMaps
        - to:
            uri: mock:result
```

This operation returns a List of ConfigMaps from your cluster

-   `listConfigMapsByLabels`: this operation lists the configmaps selected by label
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:listByLabels")
    .setHeader("CamelKubernetesConfigMapsLabels", constant("key1=value1,key2=value2"))
    .to("kubernetes-config-maps:///?kubernetesClient=#kubernetesClient&operation=listConfigMapsByLabels")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:listByLabels"/>
  <setHeader name="CamelKubernetesConfigMapsLabels">
    <constant>key1=value1,key2=value2</constant>
  </setHeader>
  <to uri="kubernetes-config-maps:///?kubernetesClient=#kubernetesClient&amp;operation=listConfigMapsByLabels"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:listByLabels
      steps:
        - setHeader:
            name: CamelKubernetesConfigMapsLabels
            expression:
              constant:
                expression: key1=value1,key2=value2
        - to:
            uri: kubernetes-config-maps:///
            parameters:
              kubernetesClient: "#kubernetesClient"
              operation: listConfigMapsByLabels
        - to:
            uri: mock:result
```

This operation returns a List of ConfigMaps from your cluster, using a label selector (with key1 and key2, with value value1 and value2)

### Kubernetes ConfigMaps Consumer Example

-   Java
    
-   XML
    
-   YAML
    

```java
from("kubernetes-config-maps://{{kubernetes-host}}?oauthToken={{kubernetes-token}}")
    .to("log:result");
```

```xml
<route>
  <from uri="kubernetes-config-maps://{{kubernetes-host}}?oauthToken={{kubernetes-token}}"/>
  <to uri="log:result"/>
</route>
```

```yaml
- route:
    from:
      uri: kubernetes-config-maps://{{kubernetes-host}}
      parameters:
        oauthToken: "{{kubernetes-token}}"
      steps:
        - to:
            uri: log:result
```

This consumer returns a message per event received for all ConfigMaps from all namespaces in the cluster.

You can narrow the scope of the consumer using the following query parameter combinations:

-   `labelKey` + `labelValue` - Watch ConfigMaps with the specified label in any namespace.
    
-   `namespace` - Watch all ConfigMaps in the specified namespace.
    
-   `namespace` + `resourceName` - Watch the ConfigMap with the specified name in the given namespace.
    
-   `namespace` + `labelKey` + `labelValue` - Watch ConfigMaps with the specified label in the given namespace.
    

## Using configmap properties function with Kubernetes

The `camel-kubernetes` component include the following configmap related functions:

-   `configmap` - A function to lookup the string property from Kubernetes ConfigMaps.
    
-   `configmap-binary` - A function to lookup the binary property from Kubernetes ConfigMaps.
    

Camel reads Configmaps from the Kubernetes API Server. And when RBAC is enabled on the cluster, the ServiceAccount that is used to run the application needs to have the proper permissions for such access.

Before the Kubernetes property placeholder functions can be used they need to be configured with either (or both)

-   path - A _mount path_ that must be mounted to the running pod, to load the configmaps or secrets from local disk.
    
-   kubernetes client - **Autowired** An `io.fabric8.kubernetes.client.KubernetesClient` instance to use for connecting to the Kubernetes API server.
    

Camel will first use _mount paths_ (if configured) to lookup, and then fallback to use the `KubernetesClient`.

### Using configmap with Kubernetes

Given a configmap named `myconfig` in Kubernetes that has two entries:

```properties
drink = beer
first = Carlsberg
```

Then these values can be used in your Camel routes such as:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .log("What {{configmap:myconfig/drink}} do you want?")
    .log("I want {{configmap:myconfig/first}}");
```

```xml
<camelContext>
  <route>
    <from uri="direct:start"/>
    <log message="What {{configmap:myconfig/drink}} do you want?"/>
    <log message="I want {{configmap:myconfig/first}}"/>
  </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "What {{configmap:myconfig/drink}} do you want?"
        - log:
            message: "I want {{configmap:myconfig/first}}"
```

You can also provide a default value in case a key does not exist:

```xml
    <log message="I want {{configmap:myconfig/second:Heineken}}"/>
```

## Automatic Camel context reloading on Configmaps Refresh

Being able to reload Camel context on a Configmap Refresh could be done by specifying the following properties:

```properties
camel.vault.kubernetescm.refreshEnabled=true
camel.vault.kubernetescm.configmaps=Configmap
camel.main.context-reload-enabled = true
```

where `camel.vault.kubernetescm.refreshEnabled` will enable the automatic context reload and `camel.vault.kubernetescm.configmaps` is a regex representing or a comma separated lists of the configmaps we want to track for updates.

Note that `camel.vault.kubernetescm.configmaps` is not mandatory: Camel also tracks each configmap that a `configmap:` or `configmap-binary:` placeholder looked up through the Kubernetes API server (by its exact name, not as a pattern). A configmap read from a mount path is not tracked: the kubelet updates the mounted files only some time after the configmap is updated, so a reload at the update would read the old value.

Whenever a tracked configmap is updated in the same namespace of the running application, the Camel context will be reloaded, refreshing the configmap value.

Camel lists the ConfigMaps of that namespace and then watches them (with a Kubernetes informer), so when RBAC is enabled the ServiceAccount needs the `list` and `watch` permissions on `configmaps`. When the API server closes the watch (for example with 410 Gone because the watch is too old), Camel lists the ConfigMaps again, so an update made in the meantime still reloads the context.