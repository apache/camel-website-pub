# Kubernetes Event

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Hear what happens in the cluster, such as an image that is missing or a pod that does not fit on a node, and write events of your own.

It is one of the [Kubernetes components](kubernetes-summary.md). See [Connecting to the cluster](kubernetes-summary.md#_connecting_to_the_cluster) for the login, and for the role that a pod needs.

-   **Category**: Container, Cloud
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.20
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

Write each warning of the cluster to the log:

**Java**

```java
from("kubernetes-events:local")
    .filter(simple("${body.type} == 'Warning'"
        + " && ${header.CamelKubernetesEventAction} != 'DELETED'"))
        .log("${body.regarding.kind} ${body.regarding.name}: ${body.reason}"
            + " ${body.note}")
    .end();
```

**XML**

```xml
<route>
  <from uri="kubernetes-events:local"/>
  <filter>
    <simple>${body.type} == 'Warning' &amp;&amp; ${header.CamelKubernetesEventAction} != 'DELETED'</simple>
    <log message="${body.regarding.kind} ${body.regarding.name}: ${body.reason} ${body.note}"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kubernetes-events:local
      steps:
        - filter:
            expression:
              simple:
                expression: "${body.type} == 'Warning' && ${header.CamelKubernetesEventAction} != 'DELETED'"
            steps:
              - log:
                  message: "${body.regarding.kind} ${body.regarding.name}: ${body.reason} ${body.note}"
```

For a wrong image, this writes:

```text
Pod web-7c5d: Failed Failed to pull image "shop/web:9.9": ...
Pod web-7c5d: Failed Error: ErrImagePull
```

-   The message body is an `Event` of the group `events.k8s.io/v1`. `regarding` is the object that it is about
    
-   When the same thing happens again, you get a `MODIFIED` message with a higher `body.deprecatedCount` or `body.series.count`
    
-   Kubernetes keeps events for one hour by default. At the start, you also get those of the last hour
    

## Write Your Own Event

Then everybody who looks at the cluster sees what your application did:

**Java**

```java
from("direct:start")
    .setHeader("CamelKubernetesEventName",
        simple("orders-${date:now:yyyyMMddHHmmss}"))
    .setHeader("CamelKubernetesEventType", constant("Warning"))
    .setHeader("CamelKubernetesEventReason", constant("OrdersStopped"))
    .setHeader("CamelKubernetesEventNote",
        constant("The shop has sent no orders for 10 minutes"))
    .setHeader("CamelKubernetesEventRegarding").groovy("""
        import io.fabric8.kubernetes.api.model.ObjectReference

        new ObjectReference(apiVersion: 'apps/v1', kind: 'Deployment',
            name: 'web', namespace: 'shop')""")
    .setHeader("CamelKubernetesEventAction", constant("Consume"))
    .setHeader("CamelKubernetesEventReportingController",
        constant("example.com/orders"))
    .setHeader("CamelKubernetesEventReportingInstance", simple("${hostname}"))
    .to("kubernetes-events:local?operation=createEvent&namespace=shop")
    .log("Created ${body.metadata.name}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelKubernetesEventName">
    <simple>orders-${date:now:yyyyMMddHHmmss}</simple>
  </setHeader>
  <setHeader name="CamelKubernetesEventType">
    <constant>Warning</constant>
  </setHeader>
  <setHeader name="CamelKubernetesEventReason">
    <constant>OrdersStopped</constant>
  </setHeader>
  <setHeader name="CamelKubernetesEventNote">
    <constant>The shop has sent no orders for 10 minutes</constant>
  </setHeader>
  <setHeader name="CamelKubernetesEventRegarding">
    <groovy>
      import io.fabric8.kubernetes.api.model.ObjectReference

      new ObjectReference(apiVersion: 'apps/v1', kind: 'Deployment',
          name: 'web', namespace: 'shop')
    </groovy>
  </setHeader>
  <setHeader name="CamelKubernetesEventAction">
    <constant>Consume</constant>
  </setHeader>
  <setHeader name="CamelKubernetesEventReportingController">
    <constant>example.com/orders</constant>
  </setHeader>
  <setHeader name="CamelKubernetesEventReportingInstance">
    <simple>${hostname}</simple>
  </setHeader>
  <to uri="kubernetes-events:local?operation=createEvent&amp;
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
            name: CamelKubernetesEventName
            expression:
              simple:
                expression: "orders-${date:now:yyyyMMddHHmmss}"
        - setHeader:
            name: CamelKubernetesEventType
            expression:
              constant:
                expression: Warning
        - setHeader:
            name: CamelKubernetesEventReason
            expression:
              constant:
                expression: OrdersStopped
        - setHeader:
            name: CamelKubernetesEventNote
            expression:
              constant:
                expression: The shop has sent no orders for 10 minutes
        - setHeader:
            name: CamelKubernetesEventRegarding
            expression:
              groovy:
                expression: |-
                  import io.fabric8.kubernetes.api.model.ObjectReference

                  new ObjectReference(apiVersion: 'apps/v1', kind: 'Deployment',
                      name: 'web', namespace: 'shop')
        - setHeader:
            name: CamelKubernetesEventAction
            expression:
              constant:
                expression: Consume
        - setHeader:
            name: CamelKubernetesEventReportingController
            expression:
              constant:
                expression: example.com/orders
        - setHeader:
            name: CamelKubernetesEventReportingInstance
            expression:
              simple:
                expression: "${hostname}"
        - to:
            uri: kubernetes-events:local
            parameters:
              operation: createEvent
              namespace: shop
        - log:
            message: "Created ${body.metadata.name}"
```

```bash
kubectl get events.events.k8s.io --namespace shop
```

The name can only have small letters, digits, `-` and `.`. Kubernetes refuses an event without the type (`Normal` or `Warning`), the reason, the action, the two `Reporting` headers, or the object that it is about (`CamelKubernetesEventRegarding`).

## The exact rules

The rest of the page is for looking up.

## All Operations

The option `operation` says what the producer (`to`) does:

   
| Operation | Must be there | Can be there | Message body after it |
| --- | --- | --- | --- |
| `listEvents` | – | namespace | A `List` of `Event` |
| `listEventsByLabels` | `CamelKubernetesEventsLabels` | namespace | A `List` of `Event` |
| `getEvent` | `CamelKubernetesEventName` namespace | – | The `Event`, or `null` when there is none |
| `createEvent` | `CamelKubernetesEventName` namespace | `CamelKubernetesEventsLabels` | The new `Event` |
| `updateEvent` | `CamelKubernetesEventName` namespace | `CamelKubernetesEventsLabels` | The changed `Event` |
| `deleteEvent` | `CamelKubernetesEventName` namespace | – | `true`, or `false` when there is none |

-   **namespace** is the option `namespace`, or the header `CamelKubernetesNamespaceName`. The header wins when both are there. Without one, the `list` operations give you the objects of all namespaces
    
-   `update` replaces what is there. Labels and annotations that you do not send are removed, and it fails when there is no object with this name
    
-   In the [role](kubernetes-summary.md#_permissions) of the pod, `apiGroups` is `["events.k8s.io"]` and `resources` is `["events"]`
    
-   The header `CamelKubernetesOperation` chooses the operation when the option `operation` is not set
    

### Headers of a New Event

 
| Header | What it is |
| --- | --- |
| `CamelKubernetesEventReason` | Why, in one word, such as `OrdersStopped` |
| `CamelKubernetesEventNote` | The text for people |
| `CamelKubernetesEventType` | `Normal` or `Warning` |
| `CamelKubernetesEventAction` | What was done, such as `Consume` |
| `CamelKubernetesEventReportingController` | Who tells it, such as `example.com/camel` |
| `CamelKubernetesEventReportingInstance` | Which copy of it, such as the name of the pod |
| `CamelKubernetesEventRegarding` `CamelKubernetesEventRelated` | The object that it is about, as `ObjectReference` |
| `CamelKubernetesEventTime` | When, such as `2027-01-02T10:15:30+01:00`. The default is now |

When these are not enough, send an `io.fabric8.kubernetes.api.model.events.v1.EventBuilder` as the message body. Camel then does not read the headers in this table. The name, the namespace and the labels always come from their headers.

## Watch for Changes

The consumer (`from`) asks the cluster to tell it about each change. Each change is one message:

 
| Where | What |
| --- | --- |
| Message body | The `Event` after the change |
| Header `CamelKubernetesEventAction` | `ADDED`, `MODIFIED` or `DELETED` |
| Header `CamelKubernetesEventTimestamp` | When the message came, in milliseconds |

-   At the start, you also get one `ADDED` message for each object that is already there
    
-   One change in the cluster can give several `MODIFIED` messages, as the cluster writes the status step by step
    
-   When the connection breaks, Camel watches again by itself. Then `ADDED` can come again for the same object
    
-   When several copies of your application run, each of them gets all messages. To let only one of them work, see [Master](master-component.md)
    

These options say what you watch:

 
| Options | What you get |
| --- | --- |
| none | All events in all namespaces |
| `namespace` | All in this namespace |
| `namespace` and `resourceName` | Only the one with this name |
| `labelKey` and `labelValue` | Those with this label, in all namespaces, or in the one of `namespace` |

Jump to: [Endpoint Options](#_generated_endpoint) (29) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (14) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Kubernetes Event endpoint is configured using URI syntax:

```
kubernetes-events:masterUrl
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.kubernetes-events.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **kubernetesClient** (common) | **Autowired** An existing Kubernetes client for the endpoints of this component that do not set their own kubernetesClient option. The endpoints then do not use the options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout). |  | KubernetesClient |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Kubernetes Event component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKubernetesOperation** (producer) Constant: [`KUBERNETES_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_OPERATION) | The operation of the producer, such as listPods or createConfigMap. Used only when the operation option of the endpoint is not set; one of the two is required. |  | String |
| **CamelKubernetesNamespaceName** (producer) Constant: [`KUBERNETES_NAMESPACE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_NAMESPACE_NAME) | The namespace of the resource, which takes precedence over the namespace option of the endpoint. For kubernetes-namespaces, it is instead the name of the namespace to get, create, update or delete, where it is required. When no namespace is set, the list operations cover all namespaces (openshift-deploymentconfigs: the namespace of the Kubernetes client), getConfigMap, getDeployment and getDeploymentConfig use the namespace of the Kubernetes client, and the other operations fail; kubernetes-custom-resources requires a namespace for every operation. |  | String |
| **CamelKubernetesEventsLabels** (producer) Constant: [`KUBERNETES_EVENTS_LABELS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENTS_LABELS) | The labels, as a map of label keys to values: listEventsByLabels (where they are required) lists only the Events that have all of them, and createEvent and updateEvent set them as the labels of the Event (also when the message body is an EventBuilder). |  | Map |
| **CamelKubernetesEventTime** (producer) Constant: [`KUBERNETES_EVENT_TIME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_TIME) | The eventTime of the Event for createEvent and updateEvent, as an ISO 8601 date-time with an offset, such as 2011-12-03T10:15:30+01:00. Camel writes it with microseconds (the MicroTime of Kubernetes). When not set, the current time of the JVM that runs Camel is used. Ignored when the message body is an EventBuilder. | server time | String |
| **CamelKubernetesEventAction** (consumer) Constant: [`KUBERNETES_EVENT_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_ACTION) | 
The action of the watch event that the consumer received: ADDED, MODIFIED or DELETED. For kubernetes-events, the createEvent and updateEvent operations of the producer read a header of the same name as the action of the Event.

Enum values:

-   ADDED
    
-   MODIFIED
    
-   DELETED
    
-   ERROR
    
-   BOOKMARK
    





 |  | Action |
| **CamelKubernetesEventType** (producer) Constant: [`KUBERNETES_EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_TYPE) | The type of the Event for createEvent and updateEvent: Normal or Warning. Kubernetes requires it for a new Event. Ignored when the message body is an EventBuilder. |  | String |
| **CamelKubernetesEventReason** (producer) Constant: [`KUBERNETES_EVENT_REASON`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_REASON) | The reason of the Event for createEvent and updateEvent: why the action was taken, at most 128 characters. Kubernetes requires it for a new Event. Ignored when the message body is an EventBuilder. |  | String |
| **CamelKubernetesEventNote** (producer) Constant: [`KUBERNETES_EVENT_NOTE`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_NOTE) | The note of the Event for createEvent and updateEvent: a human-readable description of the status of the operation, at most 1 kB. Ignored when the message body is an EventBuilder. |  | String |
| **CamelKubernetesEventRegarding** (producer) Constant: [`KUBERNETES_EVENT_REGARDING`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_REGARDING) | The reference to the object that the Event is about (regarding) for createEvent and updateEvent. Ignored when the message body is an EventBuilder. |  | ObjectReference |
| **CamelKubernetesEventRelated** (producer) Constant: [`KUBERNETES_EVENT_RELATED`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_RELATED) | The reference to an optional second object of the Event (related) for createEvent and updateEvent. Ignored when the message body is an EventBuilder. |  | ObjectReference |
| **CamelKubernetesEventReportingController** (producer) Constant: [`KUBERNETES_EVENT_REPORTING_CONTROLLER`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_REPORTING_CONTROLLER) | The name of the controller that emits the Event (reportingController) for createEvent and updateEvent, such as kubernetes.io/kubelet. Kubernetes requires it for a new Event. Ignored when the message body is an EventBuilder. |  | String |
| **CamelKubernetesEventReportingInstance** (producer) Constant: [`KUBERNETES_EVENT_REPORTING_INSTANCE`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_REPORTING_INSTANCE) | The ID of the controller instance that emits the Event (reportingInstance) for createEvent and updateEvent, such as kubelet-xyzf. Kubernetes requires it for a new Event. Ignored when the message body is an EventBuilder. |  | String |
| **CamelKubernetesEventName** (producer) Constant: [`KUBERNETES_EVENT_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_NAME) | The name of the Event for getEvent, createEvent, updateEvent and deleteEvent, where it is required (also when the message body is an EventBuilder). |  | String |
| **CamelKubernetesEventTimestamp** (consumer) Constant: [`KUBERNETES_EVENT_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_TIMESTAMP) | The time when the consumer received the watch event, in milliseconds since the Unix epoch (not the time of the change in Kubernetes). |  | long |

## Message Body

The message body at each side of the Kubernetes Event component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`io.fabric8.kubernetes.api.model.events.v1.Event`) | The Event that changed, with the action (ADDED, MODIFIED or DELETED) in the CamelKubernetesEventAction header. |
| **Producer input** | `any` | createEvent and updateEvent use an EventBuilder of fabric8 from the body, when the body is one; otherwise the body is not used and the Event is built from the headers, such as its name in CamelKubernetesEventName and its note in CamelKubernetesEventNote. |
| **Producer output** | `list`, `pojo`, `null` or `value` | 
A List of the Events for the list operations, the Event of get, create and update (null when getEvent finds none), and a Boolean of whether deleteEvent deleted it.

-   With `operation=listEvents`: `list`
    
-   With `operation=listEventsByLabels`: `list`
    
-   With `operation=getEvent`: `pojo` or `null`
    
-   With `operation=createEvent`: `pojo` (`io.fabric8.kubernetes.api.model.events.v1.Event`)
    
-   With `operation=updateEvent`: `pojo` (`io.fabric8.kubernetes.api.model.events.v1.Event`)
    
-   With `operation=deleteEvent`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).