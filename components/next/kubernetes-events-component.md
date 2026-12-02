# Kubernetes Event

**Since Camel 3.20**

**Both producer and consumer are supported**

The Kubernetes Event component is one of [Kubernetes Components](kubernetes-summary.md) which provides a producer to execute Kubernetes Event operations and a consumer to consume events related to Event objects.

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

The Kubernetes Event component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **kubernetesClient** (common) | **Autowired** An existing Kubernetes client for the endpoints of this component that do not set their own kubernetesClient option. The endpoints then do not use the options that configure the client (masterUrl, credentials, certificates, trustCerts, apiVersion, connectionTimeout). |  | KubernetesClient |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which mean any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Kubernetes Event endpoint is configured using URI syntax:

kubernetes-events:masterUrl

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

The Kubernetes Event component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKubernetesOperation** (producer) Constant: [`KUBERNETES_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_OPERATION) | The operation of the producer, such as listPods or createConfigMap. Used only when the operation option of the endpoint is not set; one of the two is required. |  | String |
| **CamelKubernetesNamespaceName** (producer) Constant: [`KUBERNETES_NAMESPACE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_NAMESPACE_NAME) | The namespace of the resource, which takes precedence over the namespace option of the endpoint. For kubernetes-namespaces, it is instead the name of the namespace to get, create, update or delete, where it is required. When no namespace is set, the list operations cover all namespaces (openshift-deploymentconfigs: the namespace of the Kubernetes client), getConfigMap, getDeployment and getDeploymentConfig use the namespace of the Kubernetes client, and the other operations fail; kubernetes-custom-resources requires a namespace for every operation. |  | String |
| **CamelKubernetesEventsLabels** (producer) Constant: [`KUBERNETES_EVENTS_LABELS`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENTS_LABELS) | The labels, as a map of label keys to values: listEventsByLabels (where they are required) lists only the Events that have all of them, and createEvent and updateEvent set them as the labels of the Event (also when the message body is an EventBuilder). |  | Map |
| **CamelKubernetesEventTime** (producer) Constant: [`KUBERNETES_EVENT_TIME`](https://javadoc.io/doc/org.apache.camel/camel-kubernetes/latest/org/apache/camel/component/kubernetes/KubernetesConstants.html#KUBERNETES_EVENT_TIME) | The eventTime of the Event for createEvent and updateEvent, as an RFC 3339 date-time with microseconds (the MicroTime of Kubernetes), such as 2011-12-03T10:15:30.000000+01:00. When not set, the current time of the JVM that runs Camel is used. Ignored when the message body is an EventBuilder. | server time | String |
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

## Usage

### Supported producer operation

-   `listEvents`
    
-   `listEventsByLabels`
    
-   `getEvent`
    
-   `createEvent`
    
-   `updateEvent`
    
-   `deleteEvent`
    

## Examples

### Kubernetes Events Producer Examples

-   `listEvents`: this operation lists the events
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:list")
    .to("kubernetes-events:///?kubernetesClient=#kubernetesClient&operation=listEvents")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:list"/>
  <to uri="kubernetes-events:///?kubernetesClient=#kubernetesClient&amp;operation=listEvents"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:list
      steps:
        - to:
            uri: kubernetes-events:///
            parameters:
              kubernetesClient: "#kubernetesClient"
              operation: listEvents
        - to:
            uri: mock:result
```

This operation returns a list of events from your cluster. The type of the events is `io.fabric8.kubernetes.api.model.events.v1.Event`.

To indicate from which namespace, the events are expected, it is possible to set the message header `CamelKubernetesNamespaceName`. By default, the events of all namespaces are returned.

-   `listEventsByLabels`: this operation lists the events selected by labels
    

_Java-only: using a Processor to set label headers on the exchange_

```java
from("direct:listByLabels")
    .process(exchange -> {
        Map<String, String> labels = new HashMap<>();
        labels.put("key1", "value1");
        labels.put("key2", "value2");
        exchange.getIn().setHeader("CamelKubernetesEventsLabels", labels);
    })
    .to("kubernetes-events:///?kubernetesClient=#kubernetesClient&operation=listEventsByLabels")
    .to("mock:result");
```

This operation returns a list of events from your cluster that occurred in any namespaces, using a label selector (in the example above only expect events which have the label "key1" set to "value1" and the label "key2" set to "value2"). The type of the events is `io.fabric8.kubernetes.api.model.events.v1.Event`.

This operation expects the message header `CamelKubernetesEventsLabels` to be set to a `Map<String, String>` where the key-value pairs represent the expected label names and values.

-   `getEvent`: this operation gives a specific event
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:get")
    .setHeader("CamelKubernetesNamespaceName", constant("test"))
    .setHeader("CamelKubernetesEventName", constant("event1"))
    .to("kubernetes-events:///?kubernetesClient=#kubernetesClient&operation=getEvent")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:get"/>
  <setHeader name="CamelKubernetesNamespaceName">
    <constant>test</constant>
  </setHeader>
  <setHeader name="CamelKubernetesEventName">
    <constant>event1</constant>
  </setHeader>
  <to uri="kubernetes-events:///?kubernetesClient=#kubernetesClient&amp;operation=getEvent"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:get
      steps:
        - setHeader:
            name: CamelKubernetesNamespaceName
            constant: test
        - setHeader:
            name: CamelKubernetesEventName
            constant: event1
        - to:
            uri: kubernetes-events:///
            parameters:
              kubernetesClient: "#kubernetesClient"
              operation: getEvent
        - to:
            uri: mock:result
```

This operation returns the event matching the criteria from your cluster. The type of the event is `io.fabric8.kubernetes.api.model.events.v1.Event`.

This operation expects two message headers which are `CamelKubernetesNamespaceName` and `CamelKubernetesEventName`, the first one needs to be set to the name of the target namespace and second one needs to be set to the target name of event.

If no matching event could be found, `null` is returned.

-   `createEvent`: this operation creates a new event
    

_Java-only: using a Processor to set event headers for creation (requires building a Map for labels)_

```java
from("direct:create")
    .process(exchange -> {
        exchange.getIn().setHeader("CamelKubernetesNamespaceName", "default");
        exchange.getIn().setHeader("CamelKubernetesEventName", "test1");
        Map<String, String> labels = new HashMap<>();
        labels.put("this", "rocks");
        exchange.getIn().setHeader("CamelKubernetesEventsLabels", labels);
        exchange.getIn().setHeader("CamelKubernetesEventAction", "Some Action");
        exchange.getIn().setHeader("CamelKubernetesEventType", "Normal");
        exchange.getIn().setHeader("CamelKubernetesEventReason", "Some Reason");
        exchange.getIn().setHeader("CamelKubernetesEventReportingController", "Some-Reporting-Controller");
        exchange.getIn().setHeader("CamelKubernetesEventReportingInstance", "Some-Reporting-Instance");
    })
    .to("kubernetes-events:///?kubernetesClient=#kubernetesClient&operation=createEvent")
    .to("mock:result");
```

This operation publishes a new event in your cluster. An event can be created in two ways either from message headers or directly from an `io.fabric8.kubernetes.api.model.events.v1.EventBuilder`.

Whatever the way used to create the event:

-   The operation expects two message headers which are `CamelKubernetesNamespaceName` and `CamelKubernetesEventName`, to set respectively the name of namespace and the name of the produced event.
    
-   The operation supports the message header `CamelKubernetesEventsLabels` to set the labels to the produced event.
    

The message headers that can be used to create an event are `CamelKubernetesEventTime`, `CamelKubernetesEventAction`, `CamelKubernetesEventType`, `CamelKubernetesEventReason`, `CamelKubernetesEventNote`,`CamelKubernetesEventRegarding`, `CamelKubernetesEventRelated`, `CamelKubernetesEventReportingController` and `CamelKubernetesEventReportingInstance`.

In case the supported message headers are not enough for a specific use case, it is still possible to set the message body with an object of type `io.fabric8.kubernetes.api.model.events.v1.EventBuilder` representing a prefilled builder to use when creating the event. Please note that the labels, name of event and name of namespace are always set from the message headers, even when the builder is provided.

-   `updateEvent`: this operation updates an existing event
    

The behavior is exactly the same as `createEvent`, only the name of the operation is different.

-   `deleteEvent`: this operation deletes an existing event.
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:delete")
    .setHeader("CamelKubernetesNamespaceName", constant("default"))
    .setHeader("CamelKubernetesEventName", constant("test1"))
    .to("kubernetes-events:///?kubernetesClient=#kubernetesClient&operation=deleteEvent")
    .to("mock:result");
```

```xml
<route>
  <from uri="direct:delete"/>
  <setHeader name="CamelKubernetesNamespaceName">
    <constant>default</constant>
  </setHeader>
  <setHeader name="CamelKubernetesEventName">
    <constant>test1</constant>
  </setHeader>
  <to uri="kubernetes-events:///?kubernetesClient=#kubernetesClient&amp;operation=deleteEvent"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:delete
      steps:
        - setHeader:
            name: CamelKubernetesNamespaceName
            constant: default
        - setHeader:
            name: CamelKubernetesEventName
            constant: test1
        - to:
            uri: kubernetes-events:///
            parameters:
              kubernetesClient: "#kubernetesClient"
              operation: deleteEvent
        - to:
            uri: mock:result
```

This operation removes an existing event from your cluster. It returns a `boolean` to indicate whether the operation was successful or not.

This operation expects two message headers which are `CamelKubernetesNamespaceName` and `CamelKubernetesEventName`, the first one needs to be set to the name of the target namespace and second one needs to be set to the target name of event.

### Kubernetes Events Consumer Example

-   Java
    
-   XML
    
-   YAML
    

```java
// The body is an io.fabric8.kubernetes.api.model.events.v1.Event object
from("kubernetes-events://{{host}}?oauthToken={{authToken}}")
    .to("log:result");
```

```xml
<!-- The body is an io.fabric8.kubernetes.api.model.events.v1.Event object -->
<route>
  <from uri="kubernetes-events://{{host}}?oauthToken={{authToken}}"/>
  <to uri="log:result"/>
</route>
```

```yaml
# The body is an io.fabric8.kubernetes.api.model.events.v1.Event object
- route:
    from:
      uri: kubernetes-events://{{host}}
      parameters:
        oauthToken: "{{authToken}}"
      steps:
        - to:
            uri: log:result
```

This consumer returns a message per event received in the whole cluster. It also set the action (`io.fabric8.kubernetes.client.Watcher.Action`) in the message header `CamelKubernetesEventAction` and the timestamp (`long`) in the message header `CamelKubernetesEventTimestamp`.

You can narrow the scope of the consumer using the following query parameter combinations:

-   `labelKey` + `labelValue` - Watch Events with the specified label in any namespace.
    
-   `namespace` - Watch all Events in the specified namespace.
    
-   `namespace` + `resourceName` - Watch the Event with the specified name in the given namespace.
    
-   `namespace` + `labelKey` + `labelValue` - Watch Events with the specified label in the given namespace.