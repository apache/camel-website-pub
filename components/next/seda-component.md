# SEDA

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send a message to another route of the same application, and go on at once. The message waits in a queue in memory, and the other route takes it with a thread of its own.

> **Warning**
> The queue is only in memory. When the application stops normally, Camel first finishes the messages in the queue, as long as the [shutdown timeout](../../manual/graceful-shutdown.md) allows. When it crashes, they are lost. For messages that you must not lose, use [JMS](jms-component.md) or [Kafka](kafka-component.md).

> **Tip**
> To call the other route in the same thread, like a method, use [Direct](direct-component.md). See also [Which one should I use](../../manual/choosing.md#_from_one_route_to_another).

-   **Category**: Core, Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 1.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/seda.md), [Quarkus](../../camel-quarkus/next/reference/extensions/seda.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-seda</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-seda-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-seda</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-seda` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (10) | [Message Body](#_generated_body)

## Example

The client gets its answer at once, and the slow work is done later:

**Java**

```java
from("platform-http:/orders")
    .to(ExchangePattern.InOnly, "seda:orders")
    .setBody(constant("Thank you"));

from("seda:orders")
    .delay(5000)
    .log("Order ${body} is ready");
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/orders"/>
    <to uri="seda:orders" pattern="InOnly"/>
    <setBody>
      <constant>Thank you</constant>
    </setBody>
  </route>
  <route>
    <from uri="seda:orders"/>
    <delay>
      <constant>5000</constant>
    </delay>
    <log message="Order ${body} is ready"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      steps:
        - to:
            uri: seda:orders
            pattern: InOnly
        - setBody:
            expression:
              constant:
                expression: Thank you
- route:
    from:
      uri: seda:orders
      steps:
        - delay:
            expression:
              constant:
                expression: "5000"
        - log:
            message: "Order ${body} is ready"
```

The name after `seda:` is the name of the queue. All endpoints with this name in the same `CamelContext` use the same queue.

## Wait for the Answer, or Not

![Direct and SEDA: with Direct, one thread runs your route, the other route and your next step. With SEDA and InOnly, your next step runs at once, and another thread takes the message from the queue. With SEDA and InOut, your route waits for the answer of the other route](_images/direct-seda-threads.svg)

 
| The message is | What your route does |
| --- | --- |
| `InOnly` | Goes on at once. Messages are `InOnly` when they come from a timer, a file, a message broker, or `sendBody` in Java |
| `InOut` | Waits until the other route is done, and goes on with its answer. Messages are `InOut` when they come from an HTTP request or `requestBody` in Java |

So without `InOnly` in the example above, the client would wait five seconds. Instead of the pattern, you can set an option of the endpoint:

 
| Option | What it does |
| --- | --- |
| `waitForTaskToComplete=Never` | Never waits |
| `waitForTaskToComplete=Always` | Always waits, also for `InOnly` |
| `timeout=5000` | How long it waits, in milliseconds. Then the message fails with an `ExchangeTimedOutException`. The default is 30 seconds |

## When the Queue Is Full

The queue takes 1000 messages. Set another number with `size`, and use the same one on all endpoints of the queue. When the other route is too slow, the queue gets full. Then it depends on the options of the endpoint that sends:

 
| Option | What the sender gets |
| --- | --- |
| No option | The message fails at once with `IllegalStateException: Queue full` |
| `blockWhenFull=true` | Waits until there is space. So the sender becomes as slow as the other route |
| `blockWhenFull=true&offerTimeout=300` | Waits for 300 milliseconds at most. Then the message fails |
| `discardWhenFull=true` | The message is dropped, and the sender goes on without an error |

For a file or a message broker as the source, `blockWhenFull=true` is often right: the messages wait there, and not in the memory.

### When No Route Takes the Messages

When no route takes messages from the queue, or this route is stopped, the messages wait in it. To get an error instead, use `failIfNoConsumers=true`. To drop them, use `discardIfNoConsumers=true`.

## Take Several Messages at a Time

By default, one thread takes the messages, one after the other. Use `concurrentConsumers` for more:

**Java**

```java
from("seda:orders?concurrentConsumers=5")
    .to("direct:order");
```

**XML**

```xml
<route>
  <from uri="seda:orders?concurrentConsumers=5"/>
  <to uri="direct:order"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:orders
      parameters:
        concurrentConsumers: 5
      steps:
        - to:
            uri: direct:order
```

Then the order of the messages is not kept. Do not add `threads()` to such a route: its pool has a queue of its own, so the messages would wait in two places.

`concurrentConsumers` limits the threads that poll the queue, not the exchanges in flight. A consumer thread routes the exchange until the route continues asynchronously, for example at an asynchronous producer or at a `delay` (which is asynchronous by default, `asyncDelayed`). Then the thread polls the queue again before that exchange completes, so more exchanges than `concurrentConsumers` can be in flight. To cap them, add a throttle in concurrent requests mode at the start of the route, or keep the steps synchronous (such as `delay(...).syncDelayed()`):

**Java**

```java
from("seda:orders?concurrentConsumers=5")
    .throttle(5).concurrentRequestsMode()
    .delay(1000)
    .to("log:out");
```

**XML**

```xml
<route>
  <from uri="seda:orders?concurrentConsumers=5"/>
  <throttle mode="ConcurrentRequests">
    <constant>5</constant>
  </throttle>
  <delay>
    <constant>1000</constant>
  </delay>
  <to uri="log:out"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:orders
      parameters:
        concurrentConsumers: 5
      steps:
        - throttle:
            mode: ConcurrentRequests
            expression:
              constant:
                expression: "5"
        - delay:
            expression:
              constant:
                expression: "1000"
        - to:
            uri: log:out
```

The throttle waits on the consumer thread for a permit, and releases it when the exchange completes.

## A Copy for Each Route

A queue has one route that takes its messages. With `multipleConsumers=true`, several routes can, and each one gets a copy of every message:

**Java**

```java
from("seda:orders?multipleConsumers=true").routeId("stock")
    .log("Stock: ${body}");

from("seda:orders?multipleConsumers=true").routeId("invoice")
    .log("Invoice: ${body}");
```

**XML**

```xml
<routes>
  <route id="stock">
    <from uri="seda:orders?multipleConsumers=true"/>
    <log message="Stock: ${body}"/>
  </route>
  <route id="invoice">
    <from uri="seda:orders?multipleConsumers=true"/>
    <log message="Invoice: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    id: stock
    from:
      uri: seda:orders
      parameters:
        multipleConsumers: true
      steps:
        - log:
            message: "Stock: ${body}"
- route:
    id: invoice
    from:
      uri: seda:orders
      parameters:
        multipleConsumers: true
      steps:
        - log:
            message: "Invoice: ${body}"
```

Set this option on all routes that take from the queue. The other options can be different, such as `concurrentConsumers`.

## When the File or Message Is Done

Your route reads a file, sends it to SEDA, and is done. The file is moved only when the **other** route is done too, as it may still read the file. The same is true for a message of a broker: it is acknowledged when the other route is done. When the other route fails, the file or the message is handled as failed.

In detail:

-   While the copy waits in the queue, the on completions wait too, also when the queue has no consumer.
    
-   With `failIfNoConsumers=true` and no consumer, the caller’s exchange fails, and the on completions stay with it.
    
-   With `discardIfNoConsumers=true` and no consumer, nothing is queued, and the on completions stay with the caller.
    
-   When the copy cannot be added to the queue (for example, the queue is full), the on completions go back to the caller.
    
-   With `waitForTaskToComplete=Always` (or an `InOut` exchange), the producer waits for the copy, and the on completions stay with the caller.
    

Here the on completions are the tasks at the end of an exchange, such as to move the file or acknowledge the message.

## See What Is in the Queue

With the Camel CLI, `camel cmd browse` lists the queues with their sizes, and shows the messages. See [Inflight Exchanges](../../manual/inflight-exchanges.md).

In Java, ask the endpoint. Any endpoint with the name of the queue gives the same number:

_Java-only: the number of messages in the queue_

```java
SedaEndpoint seda = context.getEndpoint("seda:orders", SedaEndpoint.class);
int size = seda.getCurrentQueueSize();
```

`getExchanges()` gives a copy of the messages in the queue. In JMX, the size is the attribute `CurrentQueueSize` of the endpoint.

## Your Own Queue

Camel creates a `LinkedBlockingQueue`. To use another one, such as for messages with a priority, set a factory. Camel has `LinkedBlockingQueueFactory`, `ArrayBlockingQueueFactory` and `PriorityBlockingQueueFactory`:

_XML-only: the messages with the highest priority first_

```xml
<camel>
  <bean name="priorityQueueFactory" type="org.apache.camel.component.seda.PriorityBlockingQueueFactory">
    <properties>
      <property key="comparator" value="#class:com.foo.MyExchangeComparator"/>
    </properties>
  </bean>

  <route>
    <from uri="seda:priority?queueFactory=#priorityQueueFactory&amp;size=100"/>
    <to uri="bean:processOrder"/>
  </route>
</camel>
```

You write the comparator for your messages. A priority queue has no limit, so it is never full.

Or set the queue itself. Then `size` is not used:

_XML-only: a queue of your own_

```xml
<camel>
  <bean name="arrayQueue" type="java.util.concurrent.ArrayBlockingQueue">
    <constructors>
      <constructor index="0" value="10"/> <!-- size -->
      <constructor index="1" value="true"/> <!-- fairness -->
    </constructors>
  </bean>

  <route>
    <from uri="seda:array?queue=#arrayQueue"/>
    <to uri="bean:processOrder"/>
  </route>
</camel>
```

Do not put your own objects in this queue. Camel expects its `Exchange` objects there, and other ones are lost with an error in the log. Send them to the endpoint instead.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The SEDA endpoint is configured using URI syntax:

```
seda:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (common) | **Required** The name of the queue. All the endpoints with the same name in the CamelContext share one queue, whatever their options. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **size** (common) | The capacity of the queue: the maximum number of messages it can hold. If not set, the queueSize of the component is used. The endpoint that creates the queue sets its capacity, and an endpoint with the same name that sets a different size fails to start. A PriorityBlockingQueue (from PriorityBlockingQueueFactory) is unbounded and uses it only as its initial capacity. | 1000 | int |
| **concurrentConsumers** (consumer) | The number of threads that poll the queue and process the messages (at most 500, unless limitConcurrentConsumers is disabled). When virtualThreadPerTask is enabled, it is instead the maximum number of messages processed at the same time, where 0 means no limit; when not set explicitly, the default of 1 is changed to 0 (no limit). | 1 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **limitConcurrentConsumers** (consumer (advanced)) | Whether to limit the number of concurrentConsumers to the maximum of 500. By default, an exception will be thrown if an endpoint is configured with a greater number. You can disable that check by turning this option off. | true | boolean |
| **multipleConsumers** (consumer (advanced)) | Whether several consumers can consume from the queue, each receiving its own copy of every message (publish-subscribe). When disabled, each message goes to one consumer only. Enable it on every consumer endpoint of the queue: a consumer whose setting differs from that of the queue fails to start. | false | boolean |
| **pollTimeout** (consumer (advanced)) | The timeout (in milliseconds) used when polling. When a timeout occurs, the consumer can check whether it is allowed to continue running. Setting a lower value allows the consumer to react more quickly upon shutdown. | 1000 | int |
| **purgeWhenStopping** (consumer (advanced)) | Whether to discard the messages waiting in the queue when the consumer stops, so the route stops at once instead of waiting until they are processed. Each discarded message fails with a RejectedExecutionException, which also ends the wait of a producer waiting for its reply. Suspending the route keeps the messages. | false | boolean |
| **virtualThreadPerTask** (consumer (advanced)) | Whether the consumer processes each message in a task of its own, instead of in a fixed pool of concurrentConsumers threads: one thread polls the queue and hands each message to a new task of a cached thread pool, and concurrentConsumers becomes the maximum number of tasks at the same time (0 means no limit). The tasks run on virtual threads when they are enabled with camel.threads.virtual.enabled=true, and on platform threads otherwise. | false | boolean |
| **timeout** (producer) | The time in milliseconds the producer waits for the consumer route to process the message, when it waits (see waitForTaskToComplete). On timeout the exchange fails with ExchangeTimedOutException, and the message is removed from the queue if no consumer has taken it yet. 0 or a negative value waits without a time limit. | 30000 | long |
| **waitForTaskToComplete** (producer) | 

Whether the producer waits until the consumer route has processed the message, and then uses its result as the reply. Always waits, Never does not wait (the caller continues with its message unchanged), and IfReplyExpected waits only for a message that expects a reply (exchange pattern InOut). The exchange property CamelAsyncWait overrides it for one message.

Enum values:

-   Never
    
-   IfReplyExpected
    
-   Always
    





 | IfReplyExpected | WaitForTaskToComplete |
| **blockWhenFull** (producer (advanced)) | Whether a producer that sends to a full queue waits until there is free space (up to offerTimeout), instead of failing at once with IllegalStateException (Queue full). It cannot be enabled together with discardWhenFull. | false | boolean |
| **discardIfNoConsumers** (producer (advanced)) | Whether the producer drops the message, instead of adding it to the queue, when no consumer is active on the queue (no route consumes from it, or its route is suspended or stopped). A producer that waits for the reply fails with RejectedExecutionException. When failIfNoConsumers is also enabled, it takes precedence. | false | boolean |
| **discardWhenFull** (producer (advanced)) | Whether a producer that sends to a full queue drops the message and continues, instead of failing with IllegalStateException (Queue full). A producer that waits for the reply fails with RejectedExecutionException instead. It cannot be enabled together with blockWhenFull. | false | boolean |
| **failIfNoConsumers** (producer (advanced)) | Whether the producer fails with SedaConsumerNotAvailableException, instead of adding the message to the queue, when no consumer is active on the queue (no route consumes from it, or its route is suspended or stopped). It takes precedence over discardIfNoConsumers. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **offerTimeout** (producer (advanced)) | The time in milliseconds a producer waits for free space in a full queue, when blockWhenFull is enabled, before it fails with IllegalStateException. 0 waits without a time limit. |  | long |
| **browseLimit** (advanced) | **Deprecated** Not used by this endpoint: browsing it returns all the messages waiting in the queue. The value is only shown as the browse limit in JMX. Deprecation note: Has no effect on this endpoint. Browsing always returns all messages waiting in the queue. | 100 | int |
| **queue** (advanced) | A custom BlockingQueue to use as the queue, instead of one that the queue factory creates. Its remaining capacity becomes the size. It is only used when no queue with this name exists yet; otherwise the existing queue is used. |  | BlockingQueue |
| **queueFactory** (advanced) | A custom BlockingQueueFactory to use when creating queues. It is only used when no queue with this name exists yet; otherwise the existing queue is used. Set it to PriorityBlockingQueueFactory to use a priority queue. The queue option takes precedence over this option. |  | BlockingQueueFactory |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.seda.`

All 10 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **concurrentConsumers** (consumer) | The default of the concurrentConsumers option of the endpoints: the number of threads that poll the queue and process the messages. | 1 | int |
| **defaultPollTimeout** (consumer (advanced)) | The default of the pollTimeout option of the endpoints: the time in milliseconds a consumer thread waits for a message before it checks whether it should keep running. | 1000 | int |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **defaultBlockWhenFull** (producer (advanced)) | The default of the blockWhenFull option of the endpoints: whether a producer that sends to a full queue waits until there is free space, instead of failing. | false | boolean |
| **defaultDiscardWhenFull** (producer (advanced)) | The default of the discardWhenFull option of the endpoints: whether a producer that sends to a full queue drops the message and continues, instead of failing. | false | boolean |
| **defaultOfferTimeout** (producer (advanced)) | The default of the offerTimeout option of the endpoints: the time in milliseconds a producer waits for free space in a full queue, when blockWhenFull is enabled. 0 waits without a time limit. |  | long |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **defaultQueueFactory** (advanced) | The BlockingQueueFactory that creates the queues, unless an endpoint gives its own queue or queueFactory. The default creates a LinkedBlockingQueue. |  | BlockingQueueFactory |
| **queueSize** (advanced) | The default capacity of the queues: the maximum number of messages a queue can hold, used when an endpoint does not set size. 0 or less creates the queues with the default capacity of the queue factory, which is unbounded (Integer.MAX\_VALUE) for the default LinkedBlockingQueue. | 1000 | int |

## Message Body

The message body at each side of the SEDA component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unchanged` | The body the producer sent. |
| **Producer input** | `any` | 
 |
| **Producer output** | `unknown` | 

Unchanged for a message that expects no reply (InOnly). A message that expects one (InOut), or waitForTaskToComplete=Always, waits for the body the seda route ends with.

-   With `waitForTaskToComplete=Never`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).