# Kubernetes ConfigMap

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read and change the settings of applications that are in config maps. Your own application can also [read its settings](#_using_configmap_properties_function_with_kubernetes) from there, without this component in a route.

It is one of the [Kubernetes components](kubernetes-summary.md). See [Connecting to the cluster](kubernetes-summary.md#_connecting_to_the_cluster) for the login, and for the role that a pod needs.

-   **Category**: Container, Cloud
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.17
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

Each file in the folder `settings` becomes a config map. When you change the file, the config map changes too:

**Java**

```java
from("file:settings?noop=true&idempotentKey=${file:name}-${file:modified}")
    .convertBodyTo(String.class)
    .setHeader("CamelKubernetesConfigMapName",
        simple("${file:onlyname.noext}"))
    .setHeader("CamelKubernetesConfigData")
        .groovy("[(headers.CamelFileName): body]")
    .to("kubernetes-config-maps:local?operation=getConfigMap&namespace=shop")
    .choice()
        .when(simple("${body} == null"))
            .to("kubernetes-config-maps:local?operation=createConfigMap"
                + "&namespace=shop")
        .otherwise()
            .to("kubernetes-config-maps:local?operation=updateConfigMap"
                + "&namespace=shop")
    .end()
    .log("Saved ${body.metadata.name}");
```

**XML**

```xml
<route>
  <from uri="file:settings?noop=true&amp;
             idempotentKey=${file:name}-${file:modified}"/>
  <convertBodyTo type="String"/>
  <setHeader name="CamelKubernetesConfigMapName">
    <simple>${file:onlyname.noext}</simple>
  </setHeader>
  <setHeader name="CamelKubernetesConfigData">
    <groovy>[(headers.CamelFileName): body]</groovy>
  </setHeader>
  <to uri="kubernetes-config-maps:local?operation=getConfigMap&amp;
           namespace=shop"/>
  <choice>
    <when>
      <simple>${body} == null</simple>
      <to uri="kubernetes-config-maps:local?operation=createConfigMap&amp;
               namespace=shop"/>
    </when>
    <otherwise>
      <to uri="kubernetes-config-maps:local?operation=updateConfigMap&amp;
               namespace=shop"/>
    </otherwise>
  </choice>
  <log message="Saved ${body.metadata.name}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:settings
      parameters:
        noop: true
        idempotentKey: "${file:name}-${file:modified}"
      steps:
        - convertBodyTo:
            type: String
        - setHeader:
            name: CamelKubernetesConfigMapName
            expression:
              simple:
                expression: "${file:onlyname.noext}"
        - setHeader:
            name: CamelKubernetesConfigData
            expression:
              groovy:
                expression: "[(headers.CamelFileName): body]"
        - to:
            uri: kubernetes-config-maps:local
            parameters:
              operation: getConfigMap
              namespace: shop
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} == null"
                steps:
                  - to:
                      uri: kubernetes-config-maps:local
                      parameters:
                        operation: createConfigMap
                        namespace: shop
            otherwise:
              steps:
                - to:
                    uri: kubernetes-config-maps:local
                    parameters:
                      operation: updateConfigMap
                      namespace: shop
        - log:
            message: "Saved ${body.metadata.name}"
```

-   `getConfigMap` gives `null` when there is no config map with this name, so the route knows whether to create or to update it
    
-   `CamelKubernetesConfigData` is a `Map` with **all** values. A value that is not in it is removed
    
-   The name of a config map can have small letters, digits, `-` and `.`
    

## Read One Value

**Java**

```java
from("direct:start")
    .setHeader("CamelKubernetesConfigMapName", constant("prices"))
    .to("kubernetes-config-maps:local?operation=getConfigMap&namespace=shop")
    .log("The discount is ${body.data[discount]}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelKubernetesConfigMapName">
    <constant>prices</constant>
  </setHeader>
  <to uri="kubernetes-config-maps:local?operation=getConfigMap&amp;
           namespace=shop"/>
  <log message="The discount is ${body.data[discount]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelKubernetesConfigMapName
            expression:
              constant:
                expression: prices
        - to:
            uri: kubernetes-config-maps:local
            parameters:
              operation: getConfigMap
              namespace: shop
        - log:
            message: "The discount is ${body.data[discount]}"
```

## Notice a Change

**Java**

```java
from("kubernetes-config-maps:local?namespace=shop&labelKey=app"
    + "&labelValue=web")
    .log("${header.CamelKubernetesEventAction}: ${body.metadata.name} has"
        + " ${body.data}");
```

**XML**

```xml
<route>
  <from uri="kubernetes-config-maps:local?namespace=shop&amp;labelKey=app&amp;
             labelValue=web"/>
  <log message="${header.CamelKubernetesEventAction}: ${body.metadata.name} has ${body.data}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kubernetes-config-maps:local
      parameters:
        namespace: shop
        labelKey: app
        labelValue: web
      steps:
        - log:
            message: "${header.CamelKubernetesEventAction}: ${body.metadata.name} has ${body.data}"
```

## The exact rules

The rest of the page is for looking up.

## All Operations

The option `operation` says what the producer (`to`) does:

   
| Operation | Must be there | Can be there | Message body after it |
| --- | --- | --- | --- |
| `listConfigMaps` | – | namespace | A `List` of `ConfigMap` |
| `listConfigMapsByLabels` | `CamelKubernetesConfigMapsLabels` | namespace | A `List` of `ConfigMap` |
| `getConfigMap` | `CamelKubernetesConfigMapName` | namespace | The `ConfigMap`, or `null` when there is none |
| `createConfigMap` | `CamelKubernetesConfigMapName` `CamelKubernetesConfigData` namespace | `CamelKubernetesConfigMapsAnnotations` `CamelKubernetesConfigMapsLabels` | The new `ConfigMap` |
| `updateConfigMap` | `CamelKubernetesConfigMapName` `CamelKubernetesConfigData` namespace | `CamelKubernetesConfigMapsAnnotations` `CamelKubernetesConfigMapsLabels` | The changed `ConfigMap` |
| `deleteConfigMap` | `CamelKubernetesConfigMapName` namespace | – | `true`, or `false` when there is none |

-   **namespace** is the option `namespace`, or the header `CamelKubernetesNamespaceName`. The header wins when both are there. Without one, the `list` operations give you the objects of all namespaces
    
-   `update` replaces what is there. Labels and annotations that you do not send are removed, and it fails when there is no object with this name
    
-   In the [role](kubernetes-summary.md#_permissions) of the pod, `apiGroups` is `[""]` and `resources` is `["configmaps"]`
    
-   The header `CamelKubernetesOperation` chooses the operation when the option `operation` is not set
    

## Watch for Changes

The consumer (`from`) asks the cluster to tell it about each change. Each change is one message:

 
| Where | What |
| --- | --- |
| Message body | The `ConfigMap` after the change |
| Header `CamelKubernetesEventAction` | `ADDED`, `MODIFIED` or `DELETED` |
| Header `CamelKubernetesEventTimestamp` | When the message came, in milliseconds |

-   At the start, you also get one `ADDED` message for each object that is already there
    
-   One change in the cluster can give several `MODIFIED` messages, as the cluster writes the status step by step
    
-   When the connection breaks, Camel watches again by itself. Then `ADDED` can come again for the same object
    
-   When several copies of your application run, each of them gets all messages. To let only one of them work, see [Master](master-component.md)
    

These options say what you watch:

 
| Options | What you get |
| --- | --- |
| none | All config maps in all namespaces |
| `namespace` | All in this namespace |
| `namespace` and `resourceName` | Only the one with this name |
| `labelKey` and `labelValue` | Those with this label, in all namespaces, or in the one of `namespace` |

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

**Java**

```java
from("direct:start")
    .log("What {{configmap:myconfig/drink}} do you want?")
    .log("I want {{configmap:myconfig/first}}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <log message="What {{configmap:myconfig/drink}} do you want?"/>
  <log message="I want {{configmap:myconfig/first}}"/>
</route>
```

**YAML**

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

Jump to: [Endpoint Options](#_generated_endpoint) (29) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Kubernetes ConfigMap endpoint is configured using URI syntax:

```
kubernetes-config-maps:masterUrl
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.kubernetes-config-maps.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **kubernetesClient** (common) | **Autowired** An existing Kubernetes client for the endpoints of this component that do not set their own kubernetesClient option. The endpoints then do not use the options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout). |  | KubernetesClient |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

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