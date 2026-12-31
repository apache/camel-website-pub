# SEDA

The SEDA component provides asynchronous [SEDA](https://en.wikipedia.org/wiki/Staged_event-driven_architecture) behavior, so that messages are exchanged on a [BlockingQueue](http://java.sun.com/j2se/1.5.0/docs/api/java/util/concurrent/BlockingQueue.html) and consumers are invoked in a separate thread from the producer.

Note that queues are only visible within the same CamelContext.

> **Note**
> This component does not implement any kind of persistence or recovery if the JVM terminates while messages are yet to be processed. If you need persistence, reliability or distributed SEDA, try using [JMS](jms-component.md).

> **Tip**
> **Synchronous**
>
> The [Direct](direct-component.md) component provides synchronous invocation (uses no threading; it directly invokes the consumer when sending) of any consumers when a producer sends a message exchange.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_from_one_route_to_another) for calls between routes.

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

## URI format

```
seda:someId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (10) | [Message Body](#_generated_body)

Where _someId_ can be any string that uniquely identifies the endpoint within the current CamelContext.

## Usage

### Choosing BlockingQueue implementation

By default, the SEDA component always instantiates a `LinkedBlockingQueue`, but you can use different implementation, you can reference your own `BlockingQueue` implementation, in this case the size option is not used:

_XML-only: bean definition for custom BlockingQueue_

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

The queue holds the `Exchange` objects that the SEDA producer puts in it. Do not add your own objects to the queue: send them to the endpoint, for example with `producerTemplate.sendBody("seda:array", body)`. The consumer fails on an object that is not an `Exchange` with a `ClassCastException`, which is logged, and the object is lost.

You can also reference a `BlockingQueueFactory` implementation. Three implementations are provided:

-   `LinkedBlockingQueueFactory`
    
-   `ArrayBlockingQueueFactory`
    
-   `PriorityBlockingQueueFactory`
    

_XML-only: bean definition for custom BlockingQueueFactory_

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

### Use of Request Reply

The [SEDA](#) component supports using Request Reply, where the caller will wait for the Async route to complete. For instance:

**Java**

```java
from("mina:tcp://0.0.0.0:9876?textline=true&sync=true").to("seda:input");

from("seda:input").to("bean:processInput").to("bean:createResponse");
```

**XML**

```xml
<route>
  <from uri="mina:tcp://0.0.0.0:9876?textline=true&amp;sync=true"/>
  <to uri="seda:input"/>
</route>
<route>
  <from uri="seda:input"/>
  <to uri="bean:processInput"/>
  <to uri="bean:createResponse"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mina:tcp://0.0.0.0:9876
      parameters:
        textline: true
        sync: true
      steps:
        - to:
            uri: seda:input
- route:
    from:
      uri: seda:input
      steps:
        - to:
            uri: bean:processInput
        - to:
            uri: bean:createResponse
```

In the route above, we have a TCP listener on port 9876 that accepts incoming requests. The request is routed to the `seda:input` queue. As it is a Request Reply message, we wait for the response. When the consumer on the `seda:input` queue is complete, it copies the response to the original message response.

The producer waits when the exchange expects a reply (exchange pattern `InOut`), as `waitForTaskToComplete` is `IfReplyExpected` by default. Many callers create `InOut` exchanges: HTTP consumers (also with the REST DSL), CXF web services, MINA with `sync=true`, and `ProducerTemplate.requestBody()` in Java code. The producer waits up to `timeout` (30 seconds by default). After that, the exchange fails with an `ExchangeTimedOutException`.

To hand off a message without waiting, send it as `InOnly`, for example `to(ExchangePattern.InOnly, "seda:input")`, or set `waitForTaskToComplete=Never` on the endpoint. The example below shows the first one.

### Concurrent consumers

By default, the SEDA endpoint uses a single consumer thread, but you can configure it to use concurrent consumer threads. So instead of thread pools, you can use:

**Java**

```java
from("seda:stageName?concurrentConsumers=5").process(...)
```

**XML**

```xml
<from uri="seda:stageName?concurrentConsumers=5"/>
```

**YAML**

```yaml
from:
  uri: seda:stageName
  parameters:
    concurrentConsumers: 5
```

As for the difference between the two, note a _thread pool_ can increase/shrink dynamically at runtime depending on load, whereas the number of concurrent consumers is always fixed.

The consumer threads poll the queue while the route runs. Stopping or removing the route ends them.

`concurrentConsumers` limits the threads that poll the queue, not the exchanges in flight. A consumer thread routes the exchange until the route continues asynchronously, for example at an asynchronous producer or at a `delay` (which is asynchronous by default, `asyncDelayed`). Then the thread polls the queue again before that exchange completes, so more exchanges than `concurrentConsumers` can be in flight. To cap them, add a throttle in concurrent requests mode at the start of the route, or keep the steps synchronous (such as `delay(…​).syncDelayed()`):

**Java**

```java
from("seda:stageName?concurrentConsumers=5")
    .throttle(5).concurrentRequestsMode()
    .delay(1000)
    .to("log:out");
```

**XML**

```xml
<route>
  <from uri="seda:stageName?concurrentConsumers=5"/>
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
      uri: seda:stageName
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

### When the caller’s message is committed

When the producer does not wait (an `InOnly` exchange), it puts a copy of the exchange in the queue, and hands over the on completions of the exchange to the copy. These are the tasks that run when the exchange is done, such as a file consumer moving or deleting the file, or a message consumer acknowledging or rolling back the message. So they run when the SEDA route has completed the copy, with its outcome: when the SEDA route fails, the file or message of the caller is rolled back, although the caller route has completed.

-   While the copy waits in the queue, the on completions wait too, also when the queue has no consumer.
    
-   With `failIfNoConsumers=true` and no consumer, the caller’s exchange fails, and the on completions stay with it.
    
-   With `discardIfNoConsumers=true` and no consumer, nothing is queued, and the on completions stay with the caller.
    
-   When the copy cannot be added to the queue (for example, the queue is full), the on completions go back to the caller.
    
-   With `waitForTaskToComplete=Always` (or an `InOut` exchange), the producer waits for the copy, and the on completions stay with the caller.
    

### Thread pools

Be aware that adding a thread pool to a SEDA endpoint by doing something like:

_Java-only: thread pool added to SEDA endpoint_

```java
from("seda:stageName").threads(5).process(...)
```

Can wind up with two `BlockQueues`: one from the SEDA endpoint, and one from the work queue of the thread pool, which may not be what you want. Instead, you might wish to configure a [Direct](direct-component.md) endpoint with a thread pool, which can process messages both synchronously and asynchronously. For example:

_Java-only: thread pool on a Direct endpoint_

```java
from("direct:stageName").threads(5).process(...)
```

You can also directly configure number of threads that process messages on a SEDA endpoint using the `concurrentConsumers` option.

## Examples

In the route below, we use the SEDA queue to send the request to this async queue. As such, it is able to send a _fire-and-forget_ message for further processing in another thread, and return a constant reply in this thread to the original caller.

We send a _Hello World_ message and expect the reply to be _OK_. The message is sent to the SEDA queue as `InOnly`: when the caller expects a reply (for example with `ProducerTemplate.requestBody()`), a plain `to("seda:next")` waits for the `seda:next` route to complete.

**Java**

```java
from("direct:start")
    .to(ExchangePattern.InOnly, "seda:next")
    .transform(constant("OK"));

from("seda:next").to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="seda:next" pattern="InOnly"/>
  <transform>
    <constant>OK</constant>
  </transform>
</route>
<route>
  <from uri="seda:next"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: seda:next
            pattern: InOnly
        - transform:
            expression:
              constant:
                expression: "OK"
- route:
    from:
      uri: seda:next
      steps:
        - to:
            uri: mock:result
```

The _Hello World_ message will be consumed from the SEDA queue from another thread for further processing. Since this is from a unit test, it will be sent to a `mock` endpoint where we can do assertions in the unit test.

### Using multipleConsumers

In this example, we have defined two consumers.

**Java**

```java
from("seda:foo?multipleConsumers=true").routeId("foo").to("mock:foo");
from("seda:foo?multipleConsumers=true").routeId("bar").to("mock:bar");
```

**XML**

```xml
<route id="foo">
  <from uri="seda:foo?multipleConsumers=true"/>
  <to uri="mock:foo"/>
</route>
<route id="bar">
  <from uri="seda:foo?multipleConsumers=true"/>
  <to uri="mock:bar"/>
</route>
```

**YAML**

```yaml
- route:
    id: foo
    from:
      uri: seda:foo
      parameters:
        multipleConsumers: true
      steps:
        - to:
            uri: mock:foo
- route:
    id: bar
    from:
      uri: seda:foo
      parameters:
        multipleConsumers: true
      steps:
        - to:
            uri: mock:bar
```

Since we have specified `multipleConsumers=true` on the seda `foo` endpoint we can have those two consumers receive their own copy of the message as a kind of _publish/subscribe_ style messaging.

The consumers share the queue by its name, so they can use different consumer options, such as `seda:foo?multipleConsumers=true&concurrentConsumers=5`, and still each receive their own copy of the message. The `multipleConsumers=true` option must be specified on every consumer.

### Queue size

`getEndpoint(String)` returns an `Endpoint`. Ask for the `SedaEndpoint` type to read the number of messages in the queue:

_Java-only: programmatic access to `SedaEndpoint` internals_

```java
SedaEndpoint seda = context.getEndpoint("seda:xxxx", SedaEndpoint.class);
int size = seda.getCurrentQueueSize();
```

The endpoints share the queue by its name, so any `seda:xxxx` endpoint gives the same size, whatever its options. `getExchanges()` returns a copy of the queue: use it to browse the messages, not to count them.

For example, a timer route that logs the size of the `orders` queue every 10 seconds:

```java
from("timer:queueSize?period=10000")
    .process(e -> {
        SedaEndpoint seda = e.getContext().getEndpoint("seda:orders", SedaEndpoint.class);
        e.getMessage().setBody(seda.getCurrentQueueSize());
    })
    .log("seda:orders holds ${body} messages");
```

With JMX enabled, the same value is the `CurrentQueueSize` attribute of the endpoint MBean.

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