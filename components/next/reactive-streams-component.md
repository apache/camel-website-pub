# Reactive Streams

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Connect Camel routes with reactive code, such as [Reactor](https://projectreactor.io/) or [RxJava](https://github.com/ReactiveX/RxJava). Camel reads from more than 300 systems, and your reactive code works on the values. When one side is slow, the other side waits (backpressure).

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/reactive-streams.md), [Quarkus](../../camel-quarkus/next/reference/extensions/reactive-streams.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-reactive-streams</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-reactive-streams-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-reactive-streams</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-reactive-streams` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

A route reads the temperature from a sensor. Reactor makes the average of ten values, and a second route sends it on:

**Java**

```java
from("paho-mqtt5:sensors/kitchen/temperature")
    .to("reactive-streams:temperatures");

from("reactive-streams:averages")
    .log("Average: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="paho-mqtt5:sensors/kitchen/temperature"/>
    <to uri="reactive-streams:temperatures"/>
  </route>
  <route>
    <from uri="reactive-streams:averages"/>
    <log message="Average: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: paho-mqtt5:sensors/kitchen/temperature
      steps:
        - to:
            uri: reactive-streams:temperatures

- route:
    from:
      uri: reactive-streams:averages
      steps:
        - log:
            message: "Average: ${body}"
```

_Java-only: the code between the two routes_

```java
CamelReactiveStreamsService camel = CamelReactiveStreams.get(context);

Flux.from(camel.fromStream("temperatures", Double.class))
    .buffer(10)
    .map(list -> list.stream().mapToDouble(d -> d).average().orElse(0))
    .subscribe(camel.streamSubscriber("averages", Double.class));
```

-   `temperatures` and `averages` are names that you choose. A route and the code find each other by the name
    
-   Camel converts the body to the type that you give, here from the bytes of the message to a `Double`
    
-   Run this code once, before the routes start, such as in the `configure` method of a `RouteBuilder`, with `getContext()`
    

Add the reactive library to your project, as Camel does not bring one:

```xml
<dependency>
    <groupId>io.projectreactor</groupId>
    <artifactId>reactor-core</artifactId>
</dependency>
```

## Four Ways to Connect

`CamelReactiveStreamsService` has a method for each direction. With a name, it connects to a `reactive-streams` route. With the address of an endpoint, you need no route at all:

  
| You want to | With a route | With an endpoint |
| --- | --- | --- |
| [Get values](#_get_values_from_camel) from Camel | `fromStream("orders")` | `from("file:orders")` |
| [Send values](#_send_values_to_camel) to Camel | `streamSubscriber("orders")` | `subscriber("jms:orders")` |
| [Ask Camel](#_ask_camel_for_each_value) for each value, and get the answer | `toStream("price", item)` | `to("direct:price", item)` |
| [Do a step](#_a_reactive_step_in_a_route) of a route in reactive code | \- | `process("direct:enrich", ...)` |

All of them take a class as the last parameter, such as `String.class`, to get the body in this type. Without it, you get the whole `Exchange`, with the headers.

## Get Values from Camel

This reads files without a route:

_Java-only: files as a stream_

```java
Flux.from(camel.from("file:orders", String.class))
    .filter(text -> text.contains("mug"))
    .subscribe(System.out::println);
```

-   Several subscribers of a stream all get each value
    
-   When nobody has subscribed, the message fails with a `ReactiveStreamsNoActiveSubscriptionsException`. So subscribe before the routes start
    
-   A message is done as soon as the subscribers have received it. An error in the reactive code after this does not go back to the route
    
-   A body that Camel cannot convert to your type ends the stream with a `ClassCastException`. Convert it in the route, where you can handle the error
    

## Send Values to Camel

_Java-only: send to an endpoint_

```java
Flux.just("1 mug", "2 cups")
    .subscribe(camel.subscriber("seda:orders", String.class));
```

By default, a route does not hear about the end of a stream, and an error is only logged. With these options, both come as a message:

**Java**

```java
from("reactive-streams:orders?forwardOnComplete=true&forwardOnError=true")
    .choice()
        .when(simple("${header.CamelReactiveStreamsEventType} == 'onError'"))
            .log("The stream is broken: ${body}")
        .when(simple("${header.CamelReactiveStreamsEventType} == 'onComplete'"))
            .log("That was all")
        .otherwise()
            .log("Order: ${body}")
    .end();
```

**XML**

```xml
<route>
  <from uri="reactive-streams:orders?forwardOnComplete=true&amp;
             forwardOnError=true"/>
  <choice>
    <when>
      <simple>${header.CamelReactiveStreamsEventType} == 'onError'</simple>
      <log message="The stream is broken: ${body}"/>
    </when>
    <when>
      <simple>${header.CamelReactiveStreamsEventType} == 'onComplete'</simple>
      <log message="That was all"/>
    </when>
    <otherwise>
      <log message="Order: ${body}"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: reactive-streams:orders
      parameters:
        forwardOnComplete: true
        forwardOnError: true
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelReactiveStreamsEventType} == 'onError'"
                steps:
                  - log:
                      message: "The stream is broken: ${body}"
              - expression:
                  simple:
                    expression: "${header.CamelReactiveStreamsEventType} == 'onComplete'"
                steps:
                  - log:
                      message: "That was all"
            otherwise:
              steps:
                - log:
                    message: "Order: ${body}"
```

## Ask Camel for Each Value

The reactive code sends each article to a route, and goes on with the answer:

**Java**

```java
from("direct:price")
    .to("sql:select price from articles where name = :#${body}"
        + "?outputType=SelectOne");
```

**XML**

```xml
<route>
  <from uri="direct:price"/>
  <to uri="sql:select price from articles where name = :#${body}?outputType=SelectOne"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - to:
            uri: sql:select price from articles where name = :#${body}
            parameters:
              outputType: SelectOne
```

_Java-only: ask the route for each article_

```java
Flux.just("mug", "cup")
    .flatMap(name -> camel.to("direct:price", name, Double.class))
    .reduce(Double::sum)
    .subscribe(total -> System.out.println("Total: " + total));
```

When the route fails, the stream ends with this error. To go on with the other values, handle the error inside of `flatMap`, such as with `onErrorResume`. `flatMap` asks for many values at the same time, and the answers can come in another order. `concatMap` keeps the order.

## A Reactive Step in a Route

The route calls an endpoint, and reactive code gives the answer:

**Java**

```java
from("platform-http:/hello")
    .setBody(simple("${header.name}"))
    .to("direct:greet");
```

**XML**

```xml
<route>
  <from uri="platform-http:/hello"/>
  <setBody>
    <simple>${header.name}</simple>
  </setBody>
  <to uri="direct:greet"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/hello
      steps:
        - setBody:
            expression:
              simple:
                expression: "${header.name}"
        - to:
            uri: direct:greet
```

_Java-only: the step direct:greet_

```java
camel.process("direct:greet", String.class, names -> Flux.from(names)
    .flatMap(name -> customers.findByName(name))
    .map(customer -> "Hello " + customer.getFullName()));
```

Here, `customers` is a reactive repository, such as one of Spring Data.

 
| The code gives | The route goes on with |
| --- | --- |
| One value | This value as the body |
| Several values | A `List` as the body |
| Nothing | An empty body |
| An error | The error, which `onException` or `doCatch` can handle |

The function works on a copy of the exchange. The items that it emits become the message body (a `List` when it emits more than one). Changes that the function makes to the headers or properties of the copy are lost, unless it emits the `Exchange` itself: then the message and the properties of the emitted exchange replace those of the route.

## When One Side Is Slow

**Camel is slow:** a route never asks for more than 128 values at once. This is the option `maxInflightExchanges`. One thread works on them, so the order is kept. With `concurrentConsumers`, more threads work, and the order is lost:

**Java**

```java
from("reactive-streams:orders?maxInflightExchanges=20&concurrentConsumers=5")
    .to("direct:order");
```

**XML**

```xml
<route>
  <from uri="reactive-streams:orders?maxInflightExchanges=20&amp;
             concurrentConsumers=5"/>
  <to uri="direct:order"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: reactive-streams:orders
      parameters:
        maxInflightExchanges: 20
        concurrentConsumers: 5
      steps:
        - to:
            uri: direct:order
```

**Your code is slow:** Camel keeps the waiting messages in memory, without a limit. You can change this with `backpressureStrategy`:

 
| Strategy | What happens to the waiting messages |
| --- | --- |
| `BUFFER` (default) | All are kept. This can use all the memory |
| `LATEST` | Only the newest one is kept. Good for values such as a temperature |
| `OLDEST` | Only the oldest one is kept |

**Java**

```java
from("paho-mqtt5:sensors/kitchen/temperature")
    .to("reactive-streams:temperatures?backpressureStrategy=LATEST");
```

**XML**

```xml
<route>
  <from uri="paho-mqtt5:sensors/kitchen/temperature"/>
  <to uri="reactive-streams:temperatures?backpressureStrategy=LATEST"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: paho-mqtt5:sensors/kitchen/temperature
      steps:
        - to:
            uri: reactive-streams:temperatures
            parameters:
              backpressureStrategy: LATEST
```

A message that is not kept fails with a `ReactiveStreamsDiscardedException`. Handle it with `onException`, or the log fills up.

When no message may be lost, stop the route while too many messages wait:

**Java**

```java
ThrottlingInflightRoutePolicy policy = new ThrottlingInflightRoutePolicy();
policy.setMaxInflightExchanges(10);

from("jms:queue:orders")
    .routePolicy(policy)
    .to("reactive-streams:orders");
```

**XML**

```xml
<camel>
  <bean name="tenAtOnce"
        type="org.apache.camel.throttling.ThrottlingInflightRoutePolicy">
    <properties>
      <property key="maxInflightExchanges" value="10"/>
    </properties>
  </bean>
  <route routePolicyRef="tenAtOnce">
    <from uri="jms:queue:orders"/>
    <to uri="reactive-streams:orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: tenAtOnce
      type: org.apache.camel.throttling.ThrottlingInflightRoutePolicy
      properties:
        maxInflightExchanges: 10
- route:
    routePolicyRef: tenAtOnce
    from:
      uri: jms:queue:orders
      steps:
        - to:
            uri: reactive-streams:orders
```

The route stops reading from the queue when more than 10 messages wait, and starts again when your code has caught up. With several subscribers, the slowest one counts. Do not use this for an HTTP route, as it would not answer in this time.

## The exact rules

The rest of the page is for looking up.

## Suspending the consumer

The consumer can be suspended: by suspending its route (route controller, JMX), by a route policy such as `ThrottlingInflightRoutePolicy`, and during a graceful shutdown. A suspended consumer requests no more items from the publisher and does not route the items it has already received (the items queued for its threads, and the items the publisher still sends for the demand requested before the suspend). The exchanges being routed complete normally, and the suspend does not wait for the queued items: they are routed in order when the consumer is resumed, or when it is stopped.

A graceful shutdown (stopping the route, all the routes or the CamelContext) also suspends the consumer first, but then routes its queued items, and waits for them up to the shutdown timeout, before it stops the routes the items go to, such as a `direct` or `seda` route. No more items are requested from the publisher.

When backpressure is disabled (`maxInflightExchanges` not positive), a suspended consumer cannot limit what the publisher sends: the items it receives while suspended are kept in memory until it is resumed or stopped.

## URI format

```
reactive-streams:stream[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (9) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Reactive Streams endpoint is configured using URI syntax:

```
reactive-streams:stream
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **stream** (common) | The name of the stream, which routes and external code of the same CamelContext share. A producer publishes the exchanges to the Subscribers of the stream (CamelReactiveStreamsService.fromStream), and completes each exchange once every Subscriber received it, or fails it with ReactiveStreamsNoActiveSubscriptionsException when the stream has no Subscriber. A consumer routes the items that a Publisher sends to the Subscriber of the stream (CamelReactiveStreamsService.streamSubscriber). A stream has at most one producer and one consumer. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **concurrentConsumers** (consumer) | The number of threads that route the items received from the stream. With more than one thread, the items can be routed out of order. | 1 | int |
| **exchangesRefillLowWatermark** (consumer) | When the consumer requests more items from the Publisher, as a fraction (from 0 to 1) of maxInflightExchanges: once the items requested and not finished routing drop to this fraction of maxInflightExchanges or below, the consumer calls request(n) for the items missing up to maxInflightExchanges. With 0, it requests a new batch of maxInflightExchanges items only after all the items of the previous batch are routed; with 1, it requests more items each time an item is routed. Not used when backpressure is disabled (maxInflightExchanges of 0 or less). | 0.25 | double |
| **forwardOnComplete** (consumer) | Whether to route an exchange when the Publisher signals onComplete: the exchange has no body and the CamelReactiveStreamsEventType header set to onComplete. Otherwise the completion is only logged. | false | boolean |
| **forwardOnError** (consumer) | Whether to route an exchange when the Publisher signals onError: the exchange has the Throwable as body and the CamelReactiveStreamsEventType header set to onError. The error is logged at ERROR level in any case. | false | boolean |
| **maxInflightExchanges** (consumer) | The maximum number of items that the consumer has requested from the Publisher with request(n) and not finished routing yet (the items not received yet, plus the items queued or being routed). This is the backpressure of the consumer. A value of 0 or less requests Long.MAX\_VALUE items, which disables backpressure. | 128 | Integer |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **backpressureStrategy** (producer) | 

The backpressure strategy of the stream that the producer publishes to, instead of the one of the component: what the Publisher of the stream does with the exchanges sent to it while a Subscriber has not requested them yet with request(n). BUFFER keeps all of them, OLDEST keeps only the oldest one and discards the newer ones, LATEST keeps only the newest one and discards the older one. A discarded exchange fails with ReactiveStreamsDiscardedException.

Enum values:

-   BUFFER
    
-   OLDEST
    
-   LATEST
    





 |  | ReactiveStreamsBackpressureStrategy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.reactive-streams.`

All 9 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **threadPoolMaxSize** (common) | The maximum number of threads of the worker thread pool of the built-in engine. It must not be lower than threadPoolMinSize. Threads above threadPoolMinSize are only started when the task queue of the pool is full. Idle threads stop after the keep alive time of the default thread pool profile (60 seconds by default). Not used when reactiveStreamsEngineConfiguration is set, when the engine is a bean of the registry, or with another engine (see serviceType). | 10 | int |
| **threadPoolMinSize** (common) | The core number of threads of the worker thread pool of the built-in engine. The pool creates threads up to this number before queuing additional tasks. It is capped at threadPoolMaxSize. Not used when reactiveStreamsEngineConfiguration is set, when the engine is a bean of the registry, or with another engine (see serviceType). | 10 | int |
| **threadPoolName** (common) | The name of the worker thread pool of the built-in engine, used in the names of its threads. The pool calls onNext, onError and onComplete of the external Subscribers of the streams. Not used when reactiveStreamsEngineConfiguration is set, when the engine is a bean of the registry, or with another engine (see serviceType), such as reactor or rxjava. | CamelReactiveStreamsWorker | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **backpressureStrategy** (producer) | 
The default backpressure strategy of the streams that routes publish to: what the Publisher of a stream does with the exchanges sent to it while a Subscriber has not requested them yet with request(n). BUFFER keeps all of them, OLDEST keeps only the oldest one and discards the newer ones, LATEST keeps only the newest one and discards the older one. A discarded exchange fails with ReactiveStreamsDiscardedException. An endpoint can set its own strategy.

Enum values:

-   BUFFER
    
-   OLDEST
    
-   LATEST
    





 | BUFFER | ReactiveStreamsBackpressureStrategy |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **reactiveStreamsEngineConfiguration** (advanced) | The configuration of the worker thread pool of the built-in engine: its name, core and maximum number of threads. When set, the threadPoolName, threadPoolMinSize and threadPoolMaxSize options are not used. |  | ReactiveStreamsEngineConfiguration |
| **serviceType** (advanced) | The name of the reactive streams engine (CamelReactiveStreamsService) to use: a CamelReactiveStreamsService or CamelReactiveStreamsServiceFactory bean with this name in the registry, or else the factory registered under this name on the classpath, such as reactor (camel-reactor) or rxjava (camel-rxjava). When not set, the only CamelReactiveStreamsService or CamelReactiveStreamsServiceFactory bean of the registry is used, or else the built-in engine (default-service). |  | String |

## Message Headers

The Reactive Streams component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelReactiveStreamsEventType** (consumer) Constant: [`REACTIVE_STREAMS_EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-reactive-streams/latest/org/apache/camel/component/reactive/streams/ReactiveStreamsConstants.html#REACTIVE_STREAMS_EVENT_TYPE) | The Reactive Streams signal that the exchange routed by the consumer comes from: onNext (the exchange carries an item), onComplete (the end of the stream, only routed with forwardOnComplete) or onError (the error as body, only routed with forwardOnError). |  | String |
| **CamelReactiveStreamsCallback** (common) Constant: [`REACTIVE_STREAMS_CALLBACK`](https://javadoc.io/doc/org.apache.camel/camel-reactive-streams/latest/org/apache/camel/component/reactive/streams/ReactiveStreamsConstants.html#REACTIVE_STREAMS_CALLBACK) | Internal: the DispatchCallback that the producer sets on the exchange it publishes. The engine calls it once every Subscriber of the stream received the exchange (or it was discarded), which completes the exchange, and the producer then removes the header. |  | DispatchCallback |

## Message Body

The message body at each side of the Reactive Streams component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unknown` | The item the publisher emits, as it is (an Exchange it emits is routed as it is). With forwardOnComplete, the end of the stream comes as an exchange without a body; with forwardOnError, the error as a Throwable body. The CamelReactiveStreamsEventType header says which. |
| **Consumer reply** | `any` | A caller of toStream or to() gets the exchange the route ends with, or its body converted to the type it asks for. |
| **Producer input** | `any` | The exchange is handed to the subscribers of the stream as it is; a subscriber that asks for a type gets the body converted to it. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).