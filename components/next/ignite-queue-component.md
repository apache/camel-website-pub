# Ignite Queues

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A queue that all copies of your application share, in the memory of [Ignite](https://ignite.apache.org/docs/ignite2/latest/data-structures/queue-and-set).

-   **Category**: Cache, Clustering, Messaging
-   **Use it as**: Producer only (`to`)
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

The first route adds a task. In the second one, each copy of the application takes a task every second. No two of them get the same one:

**Java**

```java
from("direct:addTask")
    .to("ignite-queue:tasks?operation=ADD");

from("timer:work?period=1000")
    .to("ignite-queue:tasks?operation=POLL")
    .filter(simple("${body} != null"))
        .log("Task: ${body}")
    .end();
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:addTask"/>
    <to uri="ignite-queue:tasks?operation=ADD"/>
  </route>
  <route>
    <from uri="timer:work?period=1000"/>
    <to uri="ignite-queue:tasks?operation=POLL"/>
    <filter>
      <simple>${body} != null</simple>
      <log message="Task: ${body}"/>
    </filter>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:addTask
      steps:
        - to:
            uri: ignite-queue:tasks
            parameters:
              operation: ADD

- route:
    from:
      uri: timer:work
      parameters:
        period: 1000
      steps:
        - to:
            uri: ignite-queue:tasks
            parameters:
              operation: POLL
        - filter:
            expression:
              simple:
                expression: "${body} != null"
            steps:
              - log:
                  message: "Task: ${body}"
```

```properties
camel.component.ignite-queue.ignite-configuration = #class:org.apache.ignite.configuration.IgniteConfiguration
```

This starts an Ignite node inside your application. Java needs some options for it, see [Start Ignite](ignite-summary.md#_start_ignite). To use several Ignite components, [share one node](ignite-summary.md#_one_node_for_several_components).

A task is gone as soon as it is taken, also when the route then fails. For work that must not get lost, use a [message broker](../../manual/choosing.md).

## Operations

 
| operation | What it does |
| --- | --- |
| `ADD`, `OFFER`, `PUT` | Adds the body. When the queue has a `capacity` and is full, `ADD` fails, `OFFER` gives `false`, and `PUT` waits |
| `POLL`, `TAKE` | Takes the first element. When the queue is empty, `POLL` gives an empty body, and `TAKE` waits |
| `PEEK`, `ELEMENT` | Reads the first element, and leaves it there. When the queue is empty, `ELEMENT` fails |
| `DRAIN` | Takes all elements, or as many as the header `CamelIgniteQueueMaxElements` says |
| `SIZE`, `CONTAINS` | Counts the elements, or looks for the body |
| `REMOVE`, `RETAIN_ALL`, `CLEAR` | Removes the body, everything else, or everything |
| `ARRAY`, `ITERATOR` | Gives all elements, and leaves them there |

`timeoutMillis` is the time that `OFFER` and `POLL` wait. The header `CamelIgniteQueueOperation` can choose the operation for each message. Without it and without the option, the route fails. The operations that need an element fail without a body.

## URI format

```
ignite-queue:name[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Ignite Queues endpoint is configured using URI syntax:

```
ignite-queue:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (producer) | **Required** The name of the IgniteQueue. It is created with capacity and configuration when it does not exist. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **capacity** (producer) | The capacity of the queue when this endpoint creates it. 0 (the default) is unbounded. Ignored when the queue exists. |  | int |
| **configuration** (producer) | The CollectionConfiguration of the queue when this endpoint creates it, such as the cache mode, backups and collocation. Its properties can also be set with configuration.xyz=123 options, such as configuration.backups=1. Ignored when the queue exists. |  | CollectionConfiguration |
| **operation** (producer) | 
The queue operation to invoke. The CamelIgniteQueueOperation header overrides it; with neither, the producer fails.

Enum values:

-   CONTAINS
    
-   ADD
    
-   SIZE
    
-   REMOVE
    
-   ITERATOR
    
-   CLEAR
    
-   RETAIN\_ALL
    
-   ARRAY
    
-   DRAIN
    
-   ELEMENT
    
-   PEEK
    
-   OFFER
    
-   POLL
    
-   TAKE
    
-   PUT
    





 |  | IgniteQueueOperation |
| **propagateIncomingBodyIfNoReturnValue** (producer) | Whether the producer keeps the incoming message body when the Ignite operation has no result, such as a cache PUT, REMOVE or CLEAR, a queue PUT or CLEAR, a set CLEAR, a compute RUN or AFFINITY\_RUN, or a messaging send. When false, the body is null after such an operation. Not used by ignite-idgen and ignite-events. | true | boolean |
| **timeoutMillis** (producer) | The timeout in milliseconds that OFFER waits for space, and POLL for an element. By default they do not wait. The CamelIgniteQueueTimeoutMillis header overrides it. PUT and TAKE do not use it: they wait as long as needed. |  | Long |
| **treatCollectionsAsCacheObjects** (producer) | Whether a Collection in the body is one object, instead of several elements. By default a cache PUT of a Map without the CamelIgniteCacheKey header puts each of its entries, a cache GET or REMOVE of a Set works on each of its keys, a queue or set ADD, CONTAINS or REMOVE works on each element, and an UNORDERED messaging send sends each element as a message. When true, the Collection is stored, looked up or sent as one object. Not used by ignite-compute, ignite-idgen and ignite-events. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ignite-queue.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationResource** (producer) | A Spring XML configuration of Ignite to start a new Ignite node with (Ignition.start): a URL, an InputStream, or a String with the path or URL of the file. It takes precedence over igniteConfiguration, and is ignored when ignite is set. The component stops the node when it stops. |  | Object |
| **ignite** (producer) | An existing Ignite instance to use, instead of starting a new Ignite node. The component neither starts nor stops it, and ignores configurationResource and igniteConfiguration. |  | Ignite |
| **igniteConfiguration** (producer) | An IgniteConfiguration to start a new Ignite node with (Ignition.start), used when neither ignite nor configurationResource is set. The component stops the node when it stops. |  | IgniteConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Ignite Queues component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIgniteQueueOperation** (producer) Constant: [`IGNITE_QUEUE_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_QUEUE_OPERATION) | 
The queue operation to invoke, overriding the operation option.

Enum values:

-   CONTAINS
    
-   ADD
    
-   SIZE
    
-   REMOVE
    
-   ITERATOR
    
-   CLEAR
    
-   RETAIN\_ALL
    
-   ARRAY
    
-   DRAIN
    
-   ELEMENT
    
-   PEEK
    
-   OFFER
    
-   POLL
    
-   TAKE
    
-   PUT
    





 |  | IgniteQueueOperation |
| **CamelIgniteQueueMaxElements** (producer) Constant: [`IGNITE_QUEUE_MAX_ELEMENTS`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_QUEUE_MAX_ELEMENTS) | The maximum number of elements the DRAIN operation removes from the queue. By default it removes all. |  | Integer |
| **CamelIgniteQueueTransferredCount** (producer) Constant: [`IGNITE_QUEUE_TRANSFERRED_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_QUEUE_TRANSFERRED_COUNT) | The number of elements the DRAIN operation removed from the queue, set on the result. |  | Integer |
| **CamelIgniteQueueTimeoutMillis** (producer) Constant: [`IGNITE_QUEUE_TIMEOUT_MILLIS`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_QUEUE_TIMEOUT_MILLIS) | The timeout in milliseconds that OFFER and POLL wait for space or an element, overriding the timeoutMillis option. |  | Long |

## Message Body

The message body at each side of the Ignite Queues component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | ADD, OFFER, PUT, CONTAINS, REMOVE and RETAIN\_ALL use the body as the element, and a Collection as several elements unless treatCollectionsAsCacheObjects=true; no body fails them. DRAIN drains into a Collection body, or a new List. The other operations do not use the body. The operation is the operation option or the CamelIgniteQueueOperation header; with neither the producer fails. |
| **Producer output** | `unknown` | true or false for ADD, OFFER, CONTAINS, REMOVE and RETAIN\_ALL, the number of elements for SIZE, an Iterator for ITERATOR, an Object array for ARRAY, and the Collection of the drained elements for DRAIN, with their count in the CamelIgniteQueueTransferredCount header. ELEMENT, TAKE, PEEK and POLL give the head element; PEEK and POLL give null for an empty queue. CLEAR and PUT leave the body.
-   With `operation=ADD`: `value` (`java.lang.Boolean`)
    
-   With `operation=OFFER`: `value` (`java.lang.Boolean`)
    
-   With `operation=CONTAINS`: `value` (`java.lang.Boolean`)
    
-   With `operation=REMOVE`: `value` (`java.lang.Boolean`)
    
-   With `operation=RETAIN_ALL`: `value` (`java.lang.Boolean`)
    
-   With `operation=SIZE`: `value` (`java.lang.Integer`)
    
-   With `operation=ITERATOR`: `iterator`
    
-   With `operation=ARRAY`: `list`
    
-   With `operation=DRAIN`: `list`
    
-   With `operation=CLEAR`: `unchanged`
    
-   With `operation=PUT`: `unchanged`
    

Not known when `propagateIncomingBodyIfNoReturnValue` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).