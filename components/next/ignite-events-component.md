# Ignite Events

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Hear what happens in an [Ignite](https://ignite.apache.org/docs/ignite2/latest/events/listening-to-events) node, such as a changed value in a cache, or a node that joins or leaves.

-   **Category**: Messaging, Cache, Clustering
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 2.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ignite.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ignite.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ignite</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ignite-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ignite</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ignite` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Write to the log when another copy of the application comes or goes:

**Java**

```java
from("ignite-events:nodes"
    + "?events=EVT_NODE_JOINED,EVT_NODE_LEFT,EVT_NODE_FAILED")
    .log("${body.shortDisplay}");
```

**XML**

```xml
<route>
  <from uri="ignite-events:nodes?events=EVT_NODE_JOINED,EVT_NODE_LEFT,EVT_NODE_FAILED"/>
  <log message="${body.shortDisplay}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ignite-events:nodes
      parameters:
        events: EVT_NODE_JOINED,EVT_NODE_LEFT,EVT_NODE_FAILED
      steps:
        - log:
            message: "${body.shortDisplay}"
```

One line in `application.properties` starts the Ignite node:

```properties
camel.component.ignite-events.ignite-configuration = #class:org.apache.ignite.configuration.IgniteConfiguration
```

Java needs some `--add-opens` options for it, see [Start Ignite](ignite-summary.md#_start_ignite). When you use more than one Ignite component, see [One Node for Several Components](ignite-summary.md#_one_node_for_several_components).

The name after `ignite-events:` has no meaning. The body is the event, an object of Ignite. The names of all events are in its [EventType](https://ignite.apache.org/releases/latest/javadoc/org/apache/ignite/events/EventType.html) class. Put a comma between them. A group such as `EVTS_CACHE` also works. When a name is wrong, the route does not start.

## Events of a Cache

> **Important**
> Most events are off in Ignite, as they cost time. Then your route gets nothing, and there is no error. Only the events about nodes, and a few others, are always on. Turn on the ones that you need, in the code that starts the node:

_Java-only: turn on two events_

```java
config.setIncludeEventTypes(
        EventType.EVT_CACHE_OBJECT_PUT,
        EventType.EVT_CACHE_OBJECT_REMOVED);
```

See [One Node for Several Components](ignite-summary.md#_one_node_for_several_components) for the rest of this code. You only get the events of your own node. For the changes of a cache on all nodes, [listen to the cache](ignite-cache-component.md#_listen_for_changes) in place of this.

## URI format

```
ignite-events:endpointId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (5) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Ignite Events endpoint is configured using URI syntax:

```
ignite-events:endpointId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **endpointId** (consumer) | An identifier of the endpoint, not used by the component: it only tells endpoints apart. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clusterGroupExpression** (consumer) | A ClusterGroupExpression that returns the ClusterGroup of the IgniteEvents (Ignite.events(ClusterGroup)). It has no effect: the consumer listens with IgniteEvents.localListen, which receives the events of the local node only. |  | ClusterGroupExpression |
| **events** (consumer) | The event types to listen to: the names of EventType constants, separated by commas, such as EVT\_CACHE\_OBJECT\_PUT,EVT\_CACHE\_OBJECT\_REMOVED. An EVTS\_ constant is a group of event types, such as EVTS\_CACHE, and EVTS\_ALL is all event types. The consumer does not start with an unknown name. Ignite always fires the discovery events, such as EVT\_NODE\_JOINED, and a few others. It fires most event types, such as the cache events, only when its IgniteConfiguration includes them (includeEventTypes). | EVTS\_ALL | String |
| **propagateIncomingBodyIfNoReturnValue** (consumer) | Whether the producer keeps the incoming message body when the Ignite operation has no result, such as a cache PUT, REMOVE or CLEAR, a queue PUT or CLEAR, a set CLEAR, a compute RUN or AFFINITY\_RUN, or a messaging send. When false, the body is null after such an operation. Not used by ignite-idgen and ignite-events. | true | boolean |
| **treatCollectionsAsCacheObjects** (consumer) | Whether a Collection in the body is one object, instead of several elements. By default a cache PUT of a Map without the CamelIgniteCacheKey header puts each of its entries, a cache GET or REMOVE of a Set works on each of its keys, a queue or set ADD, CONTAINS or REMOVE works on each element, and an UNORDERED messaging send sends each element as a message. When true, the Collection is stored, looked up or sent as one object. Not used by ignite-compute, ignite-idgen and ignite-events. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ignite-events.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **configurationResource** (consumer) | A Spring XML configuration of Ignite to start a new Ignite node with (Ignition.start): a URL, an InputStream, or a String with the path or URL of the file. It takes precedence over igniteConfiguration, and is ignored when ignite is set. The component stops the node when it stops. |  | Object |
| **ignite** (consumer) | An existing Ignite instance to use, instead of starting a new Ignite node. The component neither starts nor stops it, and ignores configurationResource and igniteConfiguration. |  | Ignite |
| **igniteConfiguration** (consumer) | An IgniteConfiguration to start a new Ignite node with (Ignition.start), used when neither ignite nor configurationResource is set. The component stops the node when it stops. |  | IgniteConfiguration |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the Ignite Events component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`org.apache.ignite.events.Event`) | The Ignite Event, such as a CacheEvent or a JobEvent, with its type in type(); no headers are set. Ignite always fires the discovery events, and most others only when its configuration includes them (includeEventTypes). |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).