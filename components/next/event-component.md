# Event

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Event component allows you to subscribe to Camel internal events such as route lifecycle events and exchange events. The component leverages Camel’s existing `EventNotifier` mechanism to receive events and dispatch them as exchanges into a route.

-   **Category**: Core, Monitoring
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/event.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-event</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-event-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-event` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
event:eventTypes[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (13) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (10) | [Message Body](#_generated_body)

Where `eventTypes` is a comma-separated list of event types to subscribe to. Event types correspond to `CamelEvent.Type` enum values (case-insensitive).

Wildcard patterns are supported using a `*` suffix:

```
event:Route*                          <-- all route events
event:Exchange*                       <-- all exchange events
event:CamelContext*                   <-- all context events
event:Step*                           <-- all step events
event:Service*                        <-- all service events
event:*                               <-- all events
event:RouteStarted,RouteStopped       <-- specific events
event:Route*,Exchange*                <-- combine wildcards
```

## Event Types

The following event types are available (corresponding to `org.apache.camel.spi.CamelEvent.Type`):

### CamelContext Events

-   `CamelContextInitializing`
    
-   `CamelContextInitialized`
    
-   `CamelContextStarting`
    
-   `CamelContextStarted`
    
-   `CamelContextStopping`
    
-   `CamelContextStopped`
    
-   `CamelContextResuming`
    
-   `CamelContextResumed`
    
-   `CamelContextSuspending`
    
-   `CamelContextSuspended`
    
-   `CamelContextReloading`
    
-   `CamelContextReloaded`
    
-   `CamelContextStartupFailure`
    
-   `CamelContextStopFailure`
    
-   `CamelContextResumeFailure`
    
-   `CamelContextReloadFailure`
    

### Route Events

-   `RouteAdded`
    
-   `RouteRemoved`
    
-   `RouteStarting`
    
-   `RouteStarted`
    
-   `RouteStopping`
    
-   `RouteStopped`
    
-   `RouteReloaded`
    
-   `RouteRestarting`
    
-   `RouteRestartingFailure`
    
-   `RoutesStarting`
    
-   `RoutesStarted`
    
-   `RoutesStopping`
    
-   `RoutesStopped`
    

### Exchange Events

-   `ExchangeCreated`
    
-   `ExchangeCompleted`
    
-   `ExchangeFailed`
    
-   `ExchangeFailureHandling`
    
-   `ExchangeFailureHandled`
    
-   `ExchangeRedelivery`
    
-   `ExchangeSending`
    
-   `ExchangeSent`
    

The deprecated `ExchangeAsyncProcessingStarted` type is only received when it is named in the event types. A wildcard such as `Exchange*` or `*` does not turn it on.

### Step Events

-   `StepStarted`
    
-   `StepCompleted`
    
-   `StepFailed`
    

### Service Events

-   `ServiceStartupFailure`
    
-   `ServiceStopFailure`
    

### AI Events

-   `Ai` (events fired by Camel AI components, such as tool calls and agentic loops; see `org.apache.camel.ai.AiEvent`)
    

## Wildcard Subscriptions

Instead of listing each event type individually, you can use wildcard patterns with a `*` suffix to match all event types that start with a given prefix.

**Java**

```java
// Subscribe to all route events (RouteStarted, RouteStopped, RouteAdded, etc.)
from("event:Route*")
    .log("Route event: ${header.CamelEventType}");

// Subscribe to all exchange events
from("event:Exchange*")
    .log("Exchange event: ${header.CamelEventType}");

// Subscribe to all events
from("event:*")
    .log("Event: ${header.CamelEventType}");

// Mix wildcards with specific types
from("event:Route*,ExchangeFailed")
    .log("Event: ${header.CamelEventType}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="event:Route*"/>
    <log message="Route event: ${header.CamelEventType}"/>
  </route>
  <route>
    <from uri="event:Exchange*"/>
    <log message="Exchange event: ${header.CamelEventType}"/>
  </route>
  <route>
    <from uri="event:*"/>
    <log message="Event: ${header.CamelEventType}"/>
  </route>
  <route>
    <from uri="event:Route*,ExchangeFailed"/>
    <log message="Event: ${header.CamelEventType}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: "event:Route*"
      steps:
        - log:
            message: "Route event: ${header.CamelEventType}"

- route:
    from:
      uri: "event:Exchange*"
      steps:
        - log:
            message: "Exchange event: ${header.CamelEventType}"

- route:
    from:
      uri: "event:*"
      steps:
        - log:
            message: "Event: ${header.CamelEventType}"

- route:
    from:
      uri: "event:Route*,ExchangeFailed"
      steps:
        - log:
            message: "Event: ${header.CamelEventType}"
```

## Filtering

You can filter events using the `include` option. For route events, this matches the route ID. For exchange events, this matches the route ID of the exchange (from route).

For example, to only receive events for routes `myRoute1` and `myRoute2`:

```
event:RouteStarted,RouteStopped?include=myRoute1,myRoute2
```

### Exclusion Filter

The `exclude` option allows you to exclude events from specific routes. This can be used on its own or combined with the `include` option.

```
event:ExchangeCompleted?exclude=internalRoute
event:Route*?include=myRoute1,myRoute2&exclude=myRoute2
```

### Custom Event Class Filter

The `customEventClass` option allows filtering by a specific custom event class. When subscribing to `Custom` events, this restricts delivery to only events that are instances of the specified class.

```
event:Custom?customEventClass=com.example.MyCustomEvent
```

## Message Headers

The following headers are set on exchanges created by this component. Header constants are defined in `org.apache.camel.component.camelevent.CamelEventConstants`.

### Common Headers

  
| Header | Type | Description |
| --- | --- | --- |
| CamelEventType | String | The event type name (e.g., `RouteStarted`, `ExchangeCompleted`) |
| CamelEventTimestamp | Long | The event timestamp in milliseconds since epoch (if available) |

### Route Event Headers

  
| Header | Type | Description |
| --- | --- | --- |
| CamelEventRouteId | String | The route ID |

### Exchange Event Headers

  
| Header | Type | Description |
| --- | --- | --- |
| CamelEventExchangeId | String | The exchange ID |
| CamelEventRouteId | String | The route ID of the exchange (from route) |
| CamelEventEndpointUri | String | The from endpoint URI of the exchange |

### Failure Event Headers

Set on any failure event (`ExchangeFailed`, `RouteRestartingFailure`, `ServiceStartupFailure`, etc.):

  
| Header | Type | Description |
| --- | --- | --- |
| CamelEventException | String | The exception message from `FailureEvent.getCause()` |

### ExchangeSent Event Headers

In addition to the common exchange event headers, `ExchangeSent` events include:

  
| Header | Type | Description |
| --- | --- | --- |
| CamelEventEndpointUri | String | The endpoint URI the exchange was sent to (overrides the from endpoint URI) |
| CamelEventDuration | Long | The time taken in milliseconds |

### ExchangeSending Event Headers

In addition to the common exchange event headers, `ExchangeSending` events include:

  
| Header | Type | Description |
| --- | --- | --- |
| CamelEventEndpointUri | String | The endpoint URI the exchange is being sent to (overrides the from endpoint URI) |

### ExchangeRedelivery Event Headers

  
| Header | Type | Description |
| --- | --- | --- |
| CamelEventRedeliveryAttempt | Integer | The redelivery attempt number |

### Step Event Headers

  
| Header | Type | Description |
| --- | --- | --- |
| CamelEventStepId | String | The step ID |

## Message Body

The message body contains the `CamelEvent` object, which can be cast to the specific event sub-interface for additional details.

## Examples

Subscribe to route started and stopped events:

**Java**

```java
from("event:RouteStarted,RouteStopped")
    .log("Route ${header.CamelEventRouteId} event: ${header.CamelEventType}");
```

**XML**

```xml
<route>
  <from uri="event:RouteStarted,RouteStopped"/>
  <log message="Route ${header.CamelEventRouteId} event: ${header.CamelEventType}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: event:RouteStarted,RouteStopped
      steps:
        - log:
            message: "Route ${header.CamelEventRouteId} event: ${header.CamelEventType}"
```

Subscribe to all route events using a wildcard:

**Java**

```java
from("event:Route*")
    .log("Route ${header.CamelEventRouteId} event: ${header.CamelEventType}");
```

**XML**

```xml
<route>
  <from uri="event:Route*"/>
  <log message="Route ${header.CamelEventRouteId} event: ${header.CamelEventType}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: "event:Route*"
      steps:
        - log:
            message: "Route ${header.CamelEventRouteId} event: ${header.CamelEventType}"
```

Subscribe to exchange completed events for a specific route:

**Java**

```java
from("event:ExchangeCompleted?include=myRoute")
    .log("Exchange completed on route myRoute");
```

**XML**

```xml
<route>
  <from uri="event:ExchangeCompleted?include=myRoute"/>
  <log message="Exchange completed on route myRoute"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: event:ExchangeCompleted
      parameters:
        include: myRoute
      steps:
        - log:
            message: "Exchange completed on route myRoute"
```

Monitor exchange failures with error details:

**Java**

```java
from("event:ExchangeFailed")
    .log("Exchange ${header.CamelEventExchangeId} failed on route ${header.CamelEventRouteId}: ${header.CamelEventException}");
```

**XML**

```xml
<route>
  <from uri="event:ExchangeFailed"/>
  <log message="Exchange ${header.CamelEventExchangeId} failed on route ${header.CamelEventRouteId}: ${header.CamelEventException}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: event:ExchangeFailed
      steps:
        - log:
            message: "Exchange ${header.CamelEventExchangeId} failed on route ${header.CamelEventRouteId}: ${header.CamelEventException}"
```

Monitor exchange latency using ExchangeSent events:

**Java**

```java
from("event:ExchangeSent")
    .log("Exchange sent to ${header.CamelEventEndpointUri} took ${header.CamelEventDuration}ms");
```

**XML**

```xml
<route>
  <from uri="event:ExchangeSent"/>
  <log message="Exchange sent to ${header.CamelEventEndpointUri} took ${header.CamelEventDuration}ms"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: event:ExchangeSent
      steps:
        - log:
            message: "Exchange sent to ${header.CamelEventEndpointUri} took ${header.CamelEventDuration}ms"
```

Exclude internal routes from monitoring:

**Java**

```java
from("event:ExchangeCompleted?exclude=internalRoute1,internalRoute2")
    .log("Exchange completed on route ${header.CamelEventRouteId}");
```

**XML**

```xml
<route>
  <from uri="event:ExchangeCompleted?exclude=internalRoute1,internalRoute2"/>
  <log message="Exchange completed on route ${header.CamelEventRouteId}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: event:ExchangeCompleted
      parameters:
        exclude: "internalRoute1,internalRoute2"
      steps:
        - log:
            message: "Exchange completed on route ${header.CamelEventRouteId}"
```

Subscribe to specific custom events:

**Java**

```java
from("event:Custom?customEventClass=com.example.MyCustomEvent")
    .log("Custom event received: ${body}");
```

**XML**

```xml
<route>
  <from uri="event:Custom?customEventClass=com.example.MyCustomEvent"/>
  <log message="Custom event received: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: event:Custom
      parameters:
        customEventClass: com.example.MyCustomEvent
      steps:
        - log:
            message: "Custom event received: ${body}"
```

## Async Processing

By default, events are processed synchronously on the event notifier thread. This means the event notifier is blocked until the route has finished processing the event.

To process events asynchronously, set the `async` option to `true`. This dispatches event processing to a thread pool, freeing the event notifier thread immediately.

Use the `asyncPoolSize` option to control the maximum number of concurrent event processing threads (default: 10).

**Java**

```java
// Process events asynchronously with default pool size (10)
from("event:ExchangeCompleted?async=true")
    .log("Exchange completed: ${header.CamelEventExchangeId}");

// Process events asynchronously with a custom pool size
from("event:Exchange*?async=true&asyncPoolSize=5")
    .log("Exchange event: ${header.CamelEventType}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="event:ExchangeCompleted?async=true"/>
    <log message="Exchange completed: ${header.CamelEventExchangeId}"/>
  </route>
  <route>
    <from uri="event:Exchange*?async=true&amp;asyncPoolSize=5"/>
    <log message="Exchange event: ${header.CamelEventType}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: event:ExchangeCompleted
      parameters:
        async: true
      steps:
        - log:
            message: "Exchange completed: ${header.CamelEventExchangeId}"

- route:
    from:
      uri: "event:Exchange*"
      parameters:
        async: true
        asyncPoolSize: 5
      steps:
        - log:
            message: "Exchange event: ${header.CamelEventType}"
```

### Backpressure

When async processing is enabled, events are placed into a bounded blocking queue (default capacity: 1000, configurable via `asyncQueueSize`). When the queue is full, the `backpressurePolicy` option controls the behavior:

-   `Block` (default) — blocks the event notifier thread until space is available.
    
-   `Drop` — silently discards the event.
    
-   `Fail` — discards the event and passes an `IllegalStateException` to the exception handler of the consumer. By default it is logged at WARN level; with `bridgeErrorHandler=true` the error handler of the route handles it. Camel ignores an exception that an event notifier throws, so the event that does not fit is never processed and the code that fired it does not fail. The events fired while a full queue is reported, such as the events of the exchange that `bridgeErrorHandler=true` routes to the error handler, are dropped without a report of their own when they do not fit.
    

**Java**

```java
// Async with a small queue and Drop policy (discard events when overloaded)
from("event:ExchangeCompleted?async=true&asyncQueueSize=100&backpressurePolicy=Drop")
    .log("Exchange completed: ${header.CamelEventExchangeId}");

// Async with Fail policy (a full queue is reported to the exception handler of the consumer)
from("event:Exchange*?async=true&asyncQueueSize=500&backpressurePolicy=Fail")
    .log("Exchange event: ${header.CamelEventType}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="event:ExchangeCompleted?async=true&amp;asyncQueueSize=100&amp;backpressurePolicy=Drop"/>
    <log message="Exchange completed: ${header.CamelEventExchangeId}"/>
  </route>
  <route>
    <from uri="event:Exchange*?async=true&amp;asyncQueueSize=500&amp;backpressurePolicy=Fail"/>
    <log message="Exchange event: ${header.CamelEventType}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: event:ExchangeCompleted
      parameters:
        async: true
        asyncQueueSize: 100
        backpressurePolicy: Drop
      steps:
        - log:
            message: "Exchange completed: ${header.CamelEventExchangeId}"

- route:
    from:
      uri: "event:Exchange*"
      parameters:
        async: true
        asyncQueueSize: 500
        backpressurePolicy: Fail
      steps:
        - log:
            message: "Exchange event: ${header.CamelEventType}"
```

## Event Batching

For high-throughput scenarios, events can be collected into batches and dispatched as a single exchange containing a `java.util.List<CamelEvent>` body. This reduces the overhead of creating individual exchanges for each event.

Set `batchSize` to the number of events per batch. The `batchTimeout` option (default: 1000ms) controls the maximum time to wait for a full batch before flushing a partial batch.

When batching is enabled, the `CamelEventBatchSize` header is set with the number of events in the batch.

**Java**

```java
// Collect events in batches of 50, flush every 2 seconds
from("event:ExchangeCompleted?batchSize=50&batchTimeout=2000")
    .log("Received batch of ${header.CamelEventBatchSize} events");

// Combine async processing with batching
from("event:Exchange*?async=true&batchSize=100&batchTimeout=5000")
    .log("Batch of ${header.CamelEventBatchSize} exchange events");
```

**XML**

```xml
<routes>
  <route>
    <from uri="event:ExchangeCompleted?batchSize=50&amp;batchTimeout=2000"/>
    <log message="Received batch of ${header.CamelEventBatchSize} events"/>
  </route>
  <route>
    <from uri="event:Exchange*?async=true&amp;batchSize=100&amp;batchTimeout=5000"/>
    <log message="Batch of ${header.CamelEventBatchSize} exchange events"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: event:ExchangeCompleted
      parameters:
        batchSize: 50
        batchTimeout: 2000
      steps:
        - log:
            message: "Received batch of ${header.CamelEventBatchSize} events"

- route:
    from:
      uri: "event:Exchange*"
      parameters:
        async: true
        batchSize: 100
        batchTimeout: 5000
      steps:
        - log:
            message: "Batch of ${header.CamelEventBatchSize} exchange events"
```

## JBang Quick Start

You can quickly try the Event component using [Camel CLI](../../manual/camel-jbang.md).

Create a file called `event-monitor.yaml`:

```yaml
- route:
    from:
      uri: event:Route*
      steps:
        - log:
            message: "Route event: ${header.CamelEventType} - route ${header.CamelEventRouteId}"

- route:
    from:
      uri: event:ExchangeCompleted,ExchangeFailed
      steps:
        - log:
            message: "Exchange ${header.CamelEventExchangeId} on route ${header.CamelEventRouteId}: ${header.CamelEventType}"

- route:
    id: myRoute
    from:
      uri: timer:tick
      parameters:
        period: 5000
      steps:
        - setBody:
            expression:
              constant:
                expression: "Hello from myRoute!"
        - log:
            message: "${body}"
```

Then run it:

```bash
camel run event-monitor.yaml
```

## Distributed Events

The Event component captures events within a single CamelContext (JVM). To propagate events across multiple Camel instances, use standard Camel routes to forward events to a messaging system:

**Java**

```java
// Producer side: capture local events and publish to Kafka
from("event:RouteStarted,RouteStopped,ExchangeFailed")
    .setBody(simple("${header.CamelEventType}: ${header.CamelEventRouteId} at ${header.CamelEventTimestamp}"))
    .to("kafka:camel-events");

// Consumer side (same or different JVM): process distributed events
from("kafka:camel-events")
    .to("log:distributed-events");
```

**XML**

```xml
<routes>
  <route>
    <from uri="event:RouteStarted,RouteStopped,ExchangeFailed"/>
    <setBody>
      <simple>${header.CamelEventType}: ${header.CamelEventRouteId} at ${header.CamelEventTimestamp}</simple>
    </setBody>
    <to uri="kafka:camel-events"/>
  </route>
  <route>
    <from uri="kafka:camel-events"/>
    <to uri="log:distributed-events"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: event:RouteStarted,RouteStopped,ExchangeFailed
      steps:
        - setBody:
            expression:
              simple:
                expression: "${header.CamelEventType}: ${header.CamelEventRouteId} at ${header.CamelEventTimestamp}"
        - to:
            uri: kafka:camel-events

- route:
    from:
      uri: kafka:camel-events
      steps:
        - to:
            uri: log:distributed-events
```

This approach is transport-agnostic — you can use Kafka, JMS, AMQP, NATS, or any other Camel messaging component. It gives you full control over event serialization, filtering, and routing logic.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Event endpoint is configured using URI syntax:

```
event:events
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **events** (consumer) | **Required** A comma-separated list of the event types to consume, as names of the CamelEvent.Type enum, ignoring case, for example RouteStarted,ExchangeFailed. A name that ends with \* matches every type that starts with the text before it: Route\* matches RouteStarted and also RoutesStarted, and \* matches all types. An unknown name fails the creation of the endpoint. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **async** (consumer) | Whether to put the events in a bounded queue that a pool of threads routes, so the thread that fires an event does not wait for the route. If false, the event is routed on the thread that fires it. | false | boolean |
| **asyncPoolSize** (consumer) | The number of threads that take the events from the queue and route them. Only used when async is true. | 10 | int |
| **asyncQueueSize** (consumer) | The capacity of the bounded event queue used when async is enabled. When the queue is full, the backpressure policy determines the behavior. Only used when the async option is enabled. | 1000 | int |
| **backpressurePolicy** (consumer) | 
What happens to an event when the async queue is full. Block makes the thread that fires the event wait for space, Drop discards the event with a DEBUG log, and Fail discards the event and passes an IllegalStateException to the exception handler of the consumer, which logs it at WARN by default, or with bridgeErrorHandler=true hands it to the error handler of the route.

Enum values:

-   Block
    
-   Drop
    
-   Fail
    





 | Block | BackpressurePolicy |
| **batchSize** (consumer) | The number of events to collect into one exchange, whose body is a java.util.List of the events. A batch is sent when it is full, and every batchTimeout with the events collected so far. With 0 or 1, each event is its own exchange, with the event as the body. | 0 | int |
| **batchTimeout** (consumer) | The interval in milliseconds at which a timer sends the events collected so far, even if the batch is not full. Only used when batchSize is greater than 1. | 1000 | long |
| **customEventClass** (consumer) | The fully qualified name of an event class. The consumer drops an event that is not an instance of this class, in addition to the event types of the path. Use it with the Custom event type to consume only your own events of this class. |  | String |
| **exclude** (consumer) | A comma-separated list of route IDs. The consumer drops a route event of one of these routes, and an exchange event of an exchange that one of these routes created. It applies after the include option, and does not affect events without a route. |  | String |
| **include** (consumer) | A comma-separated list of route IDs. The consumer drops a route event of another route, and an exchange event of an exchange that another route created. Events without a route, such as CamelContext and service events, are always consumed. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.event.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Event component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelEventType** (consumer) Constant: [`HEADER_EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-event/latest/org/apache/camel/component/camelevent/CamelEventConstants.html#HEADER_EVENT_TYPE) | The name of the event type, such as RouteStarted or ExchangeCompleted. For a batch, the type of the first event in the List. |  | String |
| **CamelEventTimestamp** (consumer) Constant: [`HEADER_EVENT_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-event/latest/org/apache/camel/component/camelevent/CamelEventConstants.html#HEADER_EVENT_TIMESTAMP) | The time of the event in milliseconds since the epoch. Only set when the event factory of the CamelContext records timestamps, for example with camel.main.camelEventsTimestampEnabled=true. |  | Long |
| **CamelEventRouteId** (consumer) Constant: [`HEADER_EVENT_ROUTE_ID`](https://javadoc.io/doc/org.apache.camel/camel-event/latest/org/apache/camel/component/camelevent/CamelEventConstants.html#HEADER_EVENT_ROUTE_ID) | The route ID. For route events, the route that triggered the event. For exchange events, the route the exchange originated from. |  | String |
| **CamelEventExchangeId** (consumer) Constant: [`HEADER_EVENT_EXCHANGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-event/latest/org/apache/camel/component/camelevent/CamelEventConstants.html#HEADER_EVENT_EXCHANGE_ID) | The exchange ID (for exchange events). |  | String |
| **CamelEventEndpointUri** (consumer) Constant: [`HEADER_EVENT_ENDPOINT_URI`](https://javadoc.io/doc/org.apache.camel/camel-event/latest/org/apache/camel/component/camelevent/CamelEventConstants.html#HEADER_EVENT_ENDPOINT_URI) | The endpoint URI. For ExchangeSent/ExchangeSending events, the target endpoint. For other exchange events, the from endpoint of the exchange. |  | String |
| **CamelEventException** (consumer) Constant: [`HEADER_EVENT_EXCEPTION`](https://javadoc.io/doc/org.apache.camel/camel-event/latest/org/apache/camel/component/camelevent/CamelEventConstants.html#HEADER_EVENT_EXCEPTION) | The exception message from FailureEvent.getCause() (for failure events such as ExchangeFailed, RouteRestartingFailure, ServiceStartupFailure, etc.). |  | String |
| **CamelEventDuration** (consumer) Constant: [`HEADER_EVENT_DURATION`](https://javadoc.io/doc/org.apache.camel/camel-event/latest/org/apache/camel/component/camelevent/CamelEventConstants.html#HEADER_EVENT_DURATION) | The time taken in milliseconds for ExchangeSent events. |  | Long |
| **CamelEventStepId** (consumer) Constant: [`HEADER_EVENT_STEP_ID`](https://javadoc.io/doc/org.apache.camel/camel-event/latest/org/apache/camel/component/camelevent/CamelEventConstants.html#HEADER_EVENT_STEP_ID) | The step ID (for step events such as StepStarted, StepCompleted, StepFailed). |  | String |
| **CamelEventRedeliveryAttempt** (consumer) Constant: [`HEADER_EVENT_REDELIVERY_ATTEMPT`](https://javadoc.io/doc/org.apache.camel/camel-event/latest/org/apache/camel/component/camelevent/CamelEventConstants.html#HEADER_EVENT_REDELIVERY_ATTEMPT) | The redelivery attempt number (for ExchangeRedelivery events). |  | Integer |
| **CamelEventBatchSize** (consumer) Constant: [`HEADER_EVENT_BATCH_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-event/latest/org/apache/camel/component/camelevent/CamelEventConstants.html#HEADER_EVENT_BATCH_SIZE) | The number of events in the List body. Only set on a batch, when batchSize is greater than 1. |  | Integer |

## Message Body

The message body at each side of the Event component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`org.apache.camel.spi.CamelEvent`) | The event, such as a RouteStartedEvent or an ExchangeCompletedEvent. With a batchSize above 1, a List of the events.
Not known when `batchSize` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).