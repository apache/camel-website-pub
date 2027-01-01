# Spring RabbitMQ

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send messages to [RabbitMQ](https://www.rabbitmq.com/), and receive messages from it. The component uses the library Spring AMQP. It also works without Spring, such as with Camel Main and Quarkus.

For other brokers, use [JMS](jms-component.md) (such as ActiveMQ Artemis and IBM MQ), [AMQP](amqp-component.md) (brokers with AMQP 1.0), or [Kafka](kafka-component.md).

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.8
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/spring-rabbitmq.md), [Quarkus](../../camel-quarkus/next/reference/extensions/spring-rabbitmq.md) (JVM and native)
-   **Run it locally**: `camel infra run rabbitmq` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring-rabbitmq</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-rabbitmq-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-spring-rabbitmq</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-spring-rabbitmq` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (42) | [Component Options](#_generated_component) (31) | [Message Headers](#_generated_headers) (21) | [Message Body](#_generated_body)

## Example

The first route sends an order to the exchange `orders`. The second one receives it from the queue `eu-orders`:

**Java**

```java
from("file:orders")
    .to("spring-rabbitmq:orders?routingKey=eu");

from("spring-rabbitmq:orders?queues=eu-orders&routingKey=eu")
    .log("Got ${body}")
    .to("bean:warehouse?method=reserve");
```

**XML**

```xml
<routes>
  <route>
    <from uri="file:orders"/>
    <to uri="spring-rabbitmq:orders?routingKey=eu"/>
  </route>
  <route>
    <from uri="spring-rabbitmq:orders?queues=eu-orders&amp;routingKey=eu"/>
    <log message="Got ${body}"/>
    <to uri="bean:warehouse?method=reserve"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: file:orders
      steps:
        - to:
            uri: spring-rabbitmq:orders
            parameters:
              routingKey: eu
- route:
    from:
      uri: spring-rabbitmq:orders
      parameters:
        queues: eu-orders
        routingKey: eu
      steps:
        - log:
            message: "Got ${body}"
        - to:
            uri: bean:warehouse
            parameters:
              method: reserve
```

Camel makes the exchange, the queue, and the connection between them (the _binding_), when the second route starts.

To run it, start RabbitMQ on your machine with `camel infra run rabbitmq`, and tell Camel where it is, in `application.properties`:

```properties
camel.beans.rabbitCF = #class:org.springframework.amqp.rabbit.connection.CachingConnectionFactory
camel.beans.rabbitCF.uri = amqp://localhost:5672
camel.beans.rabbitCF.username = guest
camel.beans.rabbitCF.password = guest
camel.beans.rabbitCF.publisherConfirmType = SIMPLE
```

## How a Message Gets to Your Route

![How a message goes through RabbitMQ. Your route sends it to an exchange with a routing key. The exchange gives it to each queue that is bound with the same routing key, and another route receives it from the queue. When this route fails 6 times, the message goes to the dead letter queue if you have one, and is lost otherwise](_images/rabbitmq-message-path.svg)

The name in the endpoint is always the one of the exchange, also in `from`. The queue is in the option `queues`.

 
| You want | Do this |
| --- | --- |
| Each message goes to **one** of your instances | Give all of them the same name in `queues` |
| Each message goes to **all** instances | Leave out `queues`. Each instance then has a queue of its own, which is deleted when it stops. It does not get the messages that come while it is stopped |
| To send to a queue, and not to an exchange | Use the exchange `default`, with the name of the queue as the routing key: `spring-rabbitmq:default?routingKey=eu-orders` |
| Other kinds of exchanges, such as `topic` | See [Exchanges and Queues](others/spring-rabbitmq-exchanges.md) |

## Do Not Lose Messages

With the defaults of RabbitMQ and Spring, messages can get lost without an error. Do these three things:

 
| A message is lost when | Do this |
| --- | --- |
| The connection breaks while you send, or the exchange does not exist | Set `publisherConfirmType` to `SIMPLE` in the connection factory, as above. Then Camel waits until RabbitMQ has the message, and your route fails otherwise |
| No queue has this routing key | Start the consumer first, or use `autoDeclareProducer=true`, see [When the Sender Starts First](others/spring-rabbitmq-exchanges.md#_when_the_sender_starts_first) |
| Your route fails 6 times | Use a dead letter queue, see [When Your Route Fails](others/spring-rabbitmq-consumer.md#_acknowledgement_retries_and_dead_lettering) |

## Connect to RabbitMQ

Camel needs a `CachingConnectionFactory`. It keeps the connection open, and shares it. When there is only one, Camel finds it by itself.

**Application properties**

```properties
camel.beans.rabbitCF = #class:org.springframework.amqp.rabbit.connection.CachingConnectionFactory
camel.beans.rabbitCF.uri = amqp://localhost:5672
camel.beans.rabbitCF.username = guest
camel.beans.rabbitCF.password = guest
camel.beans.rabbitCF.publisherConfirmType = SIMPLE
```

**Java**

```java
@BindToRegistry("rabbitCF")
public ConnectionFactory rabbitCF() {
    var factory = new CachingConnectionFactory("localhost", 5672);
    factory.setUsername("guest");
    factory.setPassword("guest");
    factory.setPublisherConfirmType(ConfirmType.SIMPLE);
    return factory;
}
```

**Spring Boot**

```properties
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=guest
spring.rabbitmq.password=guest
spring.rabbitmq.publisher-confirm-type=simple
```

Keep the password out of this file, such as with `{{env:RABBIT_PASSWORD}}`.

For several brokers, for TLS, and for what happens when the broker is gone, see [Connections](others/spring-rabbitmq-connections.md).

## More About RabbitMQ

 
| You want to | See |
| --- | --- |
| Retry, use a dead letter queue, acknowledge messages yourself, or go faster | [Receiving Messages](others/spring-rabbitmq-consumer.md) |
| Wait for a reply, choose the exchange while the route runs, delay a message, or know what is sent | [Sending Messages](others/spring-rabbitmq-producer.md) |
| Use topics, quorum queues, or the exchanges and queues that you have already | [Exchanges and Queues](others/spring-rabbitmq-exchanges.md) |
| Use several brokers, TLS, or notice a broker that does not answer | [Connections](others/spring-rabbitmq-connections.md) |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Spring RabbitMQ endpoint is configured using URI syntax:

```
spring-rabbitmq:exchangeName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **exchangeName** (common) | **Required** The exchange name determines the exchange to which the produced messages will be sent to. In the case of consumers, the exchange name determines the exchange the queue will be bound to. Note: to use default exchange then do not use empty name, but use default instead. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionFactory** (common) | The Spring AMQP ConnectionFactory to connect to RabbitMQ with, such as a CachingConnectionFactory. It must be set on the component or the endpoint; the component uses the single ConnectionFactory in the registry when there is one. |  | ConnectionFactory |
| **deadLetterExchange** (common) | The name of the dead letter exchange. Auto-declare (autoDeclare, autoDeclareProducer) declares it, of the deadLetterExchangeType, and declares the queues with it as their x-dead-letter-exchange argument, so that RabbitMQ dead-letters to it the messages that are rejected without requeue (see rejectAndDontRequeue) or that expire. Without auto-declare, this option is not used. |  | String |
| **deadLetterExchangeType** (common) | 
The type of the dead letter exchange that auto-declare declares: direct, fanout, headers or topic.

Enum values:

-   direct
    
-   fanout
    
-   headers
    
-   topic
    





 | direct | String |
| **deadLetterQueue** (common) | The name of the dead letter queue, which auto-declare declares as a durable queue and binds to the deadLetterExchange with the deadLetterRoutingKey. Only used together with deadLetterExchange. |  | String |
| **deadLetterRoutingKey** (common) | The routing key for the dead letter exchange (the x-dead-letter-routing-key of the consumer queue). An auto-declared deadLetterQueue is bound to the dead letter exchange with this routing key: it is required for a direct or topic dead letter exchange, and not needed for a fanout or headers one. |  | String |
| **disableReplyTo** (common) | Whether to ignore the reply-to of the messages. The consumer then sends no reply to a message that has a reply-to, for example because another part of the route sends the reply. The producer then sends an InOut exchange as InOnly, without waiting for a reply. | false | boolean |
| **queues** (common) | The names of the queues, separated by comma. The consumer consumes from them, and auto-declare declares them and binds them to the exchange. The producer sends to the exchange, not to the queues: it only declares them, with autoDeclareProducer. A polling consumer (pollEnrich) receives from a single queue. Without queues, the consumer consumes a queue with a generated name (spring.gen-…​), which autoDeclare declares as not durable, exclusive and auto-delete (see args). |  | String |
| **routingKey** (common) | The routing key. The producer sends the messages with it, unless the CamelSpringRabbitmqRoutingOverrideKey header is set, and auto-declare binds the queues to the exchange with it. With the default exchange, it is the name of the queue to send to. The default is empty, which suits a fanout or headers exchange. |  | String |
| **testConnectionOnStartup** (common) | Whether the consumers and producers test the connection to RabbitMQ when they start, by opening a connection with the connection factory: if that fails, the start fails, so that Camel does not start without a connection to RabbitMQ. Without it, a consumer starts while RabbitMQ is not available and keeps trying to connect. | false | boolean |
| **acknowledgeMode** (consumer) | 

How the listener container acknowledges the messages. AUTO (the default) acknowledges a message when the route processed it, and when the route failed after the retries, rejects or drops it (see rejectAndDontRequeue). MANUAL leaves it to the route, which acknowledges with basicAck on the Channel of the CamelSpringRabbitmqChannel exchange property and the CamelSpringRabbitmqDeliveryTag header. NONE consumes with auto-ack: RabbitMQ considers each message acknowledged as soon as it delivers it.

Enum values:

-   NONE
    
-   MANUAL
    
-   AUTO
    





 |  | AcknowledgeMode |
| **asyncConsumer** (consumer) | Whether the consumer processes the exchange asynchronously, with the asynchronous routing engine. When the route continues on another thread, the listener container then takes the next message while the previous one is still being processed, so the messages may be processed out of order, and it acknowledges the message (acknowledgeMode AUTO) before its processing is done, so that a failure is not retried or rejected but handled by the exception handler of the consumer. If false (the default), the exchange is fully processed before the next message is taken. | false | boolean |
| **autoDeclare** (consumer) | Whether the consumer declares the exchange (of the exchangeType), its queues and their bindings to the exchange with the routing key, and the dead letter exchange and queue when they are configured, when it starts, and again on every new connection of the connection factory (except with a CachingConnectionFactory in CONNECTION cache mode). The exchange and the queues of the queues option are durable and not auto-delete, and a queue with a generated name (without the queues option) is not durable, exclusive and auto-delete, unless the args option says otherwise. The amqpAdmin of the component declares them, else a RabbitAdmin that Camel creates. | true | boolean |
| **autoStartup** (consumer) | Whether the consumer starts its listener container, and so consumes messages, when it starts. If false, the listener container is started later, when the consumer is resumed. | true | boolean |
| **exchangeType** (consumer) | 

The type of the exchange that auto-declare (autoDeclare, autoDeclareProducer) declares: direct, fanout, headers or topic.

Enum values:

-   direct
    
-   fanout
    
-   headers
    
-   topic
    





 | direct | String |
| **exclusive** (consumer) | Whether the consumers are exclusive (the exclusive flag of basic.consume): RabbitMQ then lets no other consumer consume from the queue. Requires concurrentConsumers 1. For an exclusive queue, use arg.queue.exclusive=true instead. | false | boolean |
| **maximumRetryAttempts** (consumer) | How many times the consumer retries a message that the route failed to process. The retries run in the listener container, without a redelivery by RabbitMQ. The first try is not counted, so 5 means up to 6 tries; 0 or less means no retry. After the last try, rejectAndDontRequeue decides what happens to the message. | 5 | int |
| **noLocal** (consumer) | Whether the consumers are no-local (the no-local flag of basic.consume), so that they do not receive the messages published on the same connection. RabbitMQ does not implement this flag and ignores it. | false | boolean |
| **rejectAndDontRequeue** (consumer) | What the consumer does with a message that the route still failed to process after the retries. If true, it rejects the message without requeue, so that RabbitMQ dead-letters it when the queue has a dead letter exchange (see deadLetterExchange), and discards it otherwise. If false, the message is dropped after the retries: Spring AMQP logs it and acknowledges it (with acknowledgeMode AUTO), so it is not requeued, and not dead-lettered either. To keep such messages, leave it true and configure a dead letter exchange (deadLetterExchange). | true | boolean |
| **retryDelay** (consumer) | The delay in milliseconds between the retries of a message that the route failed to process (see maximumRetryAttempts), the same for every retry. 0 retries without a delay; a negative value fails the start of the consumer. | 1000 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **concurrentConsumers** (consumer (advanced)) | The number of consumers: with DMLC, the consumers per queue; with SMLC, the consumers that each consume from all the queues. With more than one consumer, the messages are not processed in order. The default is the concurrentConsumers of the component, 1. |  | Integer |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **maxConcurrentConsumers** (consumer (advanced)) | The maximum number of consumers, up to which a SimpleMessageListenerContainer (SMLC) adds consumers when the load increases. Not used with DMLC. If not set, the number of consumers stays at concurrentConsumers. |  | Integer |
| **messageListenerContainerType** (consumer (advanced)) | 

The type of the Spring AMQP listener container: DMLC (DirectMessageListenerContainer) calls the route on a thread of the RabbitMQ client, with concurrentConsumers consumers per queue; SMLC (SimpleMessageListenerContainer) calls it on its own consumer threads, each consuming from all the queues, and can add consumers up to maxConcurrentConsumers.

Enum values:

-   DMLC
    
-   SMLC
    





 | DMLC | String |
| **prefetchCount** (consumer (advanced)) | The prefetch count (basic.qos) of each consumer: how many unacknowledged messages RabbitMQ sends to a consumer at a time. A high value improves throughput; after a reconnect, up to this many messages per consumer may be delivered again. Not used with acknowledgeMode NONE. The default is the prefetchCount of the component, 250. |  | Integer |
| **retry** (consumer (advanced)) | A custom StatelessRetryOperationsInterceptor, such as one built with RetryInterceptorBuilder.stateless(), that the listener container uses to retry a message that the route failed to process. When it is set, maximumRetryAttempts, retryDelay and rejectAndDontRequeue are not used. |  | StatelessRetryOperationsInterceptor |
| **allowNullBody** (producer) | Whether to allow sending a message with a null body, which is then sent with an empty body. If false, the default message converter fails to send a null body with a MessageConversionException. | false | boolean |
| **autoDeclareProducer** (producer) | Whether the producer declares the exchange, the queues and their bindings, and the dead letter exchange and queue when they are configured, when it starts, as autoDeclare does for the consumer. Without the queues option, it declares a queue with a generated name, which is not durable, exclusive and auto-delete (see args), so that RabbitMQ deletes it when the connection closes: use skipDeclareQueue and skipBindQueue to declare the exchange only. | false | boolean |
| **confirm** (producer) | 

Whether the producer waits for RabbitMQ to confirm each message sent InOnly (publisher confirms), up to the confirmTimeout: auto waits when the connection factory has publisher confirms (simple or correlated), enabled always waits and needs a connection factory with publisher confirms, and disabled never waits. A message sent InOut is not confirmed.

Enum values:

-   auto
    
-   enabled
    
-   disabled
    





 | auto | String |
| **confirmTimeout** (producer) | The time in milliseconds that the producer waits for RabbitMQ to confirm a message sent InOnly, when it waits for publisher confirms (see confirm). When no confirm arrives in time, the exchange fails with an AmqpTimeoutException; a message that RabbitMQ negatively acknowledges fails too. 0 or a negative value waits forever. | 5000 | long |
| **replyTimeout** (producer) | The time in milliseconds that the producer waits for the reply to a request/reply (InOut) message, which it receives with RabbitMQ direct reply-to. When no reply arrives in time, the exchange fails with an AmqpReplyTimeoutException. 0 or a negative value waits forever: beware that every reply that never arrives then leaks memory. | 30000 | long |
| **skipBindQueue** (producer) | Whether auto-declare (autoDeclare, autoDeclareProducer) skips binding the queues to the exchange. | false | boolean |
| **skipDeclareExchange** (producer) | Whether auto-declare (autoDeclare, autoDeclareProducer) skips declaring the exchange and declares only the queues and their bindings, for an exchange that exists already. | false | boolean |
| **skipDeclareQueue** (producer) | Whether auto-declare (autoDeclare, autoDeclareProducer) skips declaring the queues, for queues that exist already. They are still bound to the exchange, unless skipBindQueue is true; without the queues option, there is no queue to bind, and only the exchange is declared. | false | boolean |
| **usePublisherConnection** (producer) | Whether to send the messages on the publisher connection of the connection factory, a separate connection from the one of the consumers, so that a publisher that RabbitMQ blocks does not block the consumers. The consumer sends its replies this way too. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **args** (advanced) | The arguments of the elements that are auto-declared and of the consumers, each with the prefix of its element: arg.exchange., arg.queue. and arg.binding. for the exchange, the queues and their bindings; arg.dlq.exchange., arg.dlq.queue. and arg.dlq.binding. for the dead letter exchange, queue and binding; and arg.consumer. for the consumer arguments of basic.consume. The keys durable and autoDelete of the exchange, and durable, autoDelete and exclusive of a queue, set these flags (durable is true by default, the others false, except for a queue with a generated name, which is by default not durable, exclusive and auto-delete; when it is not exclusive, as with a CachingConnectionFactory in CONNECTION cache mode or an amqpAdmin on another connection factory, it is durable and auto-delete, as RabbitMQ deprecates queues that are neither durable nor exclusive; with arg.queue.x-queue-type quorum or stream, it is durable, not exclusive and not auto-delete); the other keys are sent as arguments, such as arg.queue.x-message-ttl=60000 for a message TTL of 60 seconds. This is a multi-value option with prefix: arg. |  | Map |
| **messageConverter** (advanced) | A custom Spring AMQP MessageConverter that converts the message body to and from the body of a RabbitMQ message (org.springframework.amqp.core.Message). The default converter turns a received message with a text content type into a String, decoded with its content encoding, and any other message into a byte array; it sends a String as text, converts any other body to a byte array with the type converters, and never serializes or deserializes Java objects. |  | MessageConverter |
| **messagePropertiesConverter** (advanced) | A custom MessagePropertiesConverter of this component that maps the Camel message headers to and from the MessageProperties of a RabbitMQ message (org.springframework.amqp.core.MessageProperties). The default maps the CamelSpringRabbitmq headers to the message properties, and the other headers that the header filter strategy allows to the headers of the RabbitMQ message. |  | MessagePropertiesConverter |
| **synchronous** (advanced) | Whether the consumer processes each exchange synchronously, also when asyncConsumer is enabled. The producer does not use this option. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.spring-rabbitmq.`

All 31 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **amqpAdmin** (common) | **Autowired** The AmqpAdmin, such as a RabbitAdmin, that declares the exchanges, queues and bindings when auto-declaring (autoDeclare, autoDeclareProducer). The component uses the single AmqpAdmin in the registry when there is one; otherwise Camel creates a RabbitAdmin on the connection factory of the endpoint. |  | AmqpAdmin |
| **connectionFactory** (common) | **Autowired** The Spring AMQP ConnectionFactory to connect to RabbitMQ with, such as a CachingConnectionFactory. It must be set on the component or the endpoint; the component uses the single ConnectionFactory in the registry when there is one. |  | ConnectionFactory |
| **testConnectionOnStartup** (common) | Whether the consumers and producers test the connection to RabbitMQ when they start, by opening a connection with the connection factory: if that fails, the start fails, so that Camel does not start without a connection to RabbitMQ. Without it, a consumer starts while RabbitMQ is not available and keeps trying to connect. | false | boolean |
| **autoDeclare** (consumer) | Whether the consumer declares the exchange (of the exchangeType), its queues and their bindings to the exchange with the routing key, and the dead letter exchange and queue when they are configured, when it starts, and again on every new connection of the connection factory (except with a CachingConnectionFactory in CONNECTION cache mode). The exchange and the queues of the queues option are durable and not auto-delete, and a queue with a generated name (without the queues option) is not durable, exclusive and auto-delete, unless the args option says otherwise. The amqpAdmin of the component declares them, else a RabbitAdmin that Camel creates. | true | boolean |
| **autoStartup** (consumer) | Whether the consumer starts its listener container, and so consumes messages, when it starts. If false, the listener container is started later, when the consumer is resumed. | true | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **deadLetterExchange** (consumer) | The name of the dead letter exchange. Auto-declare (autoDeclare, autoDeclareProducer) declares it, of the deadLetterExchangeType, and declares the queues with it as their x-dead-letter-exchange argument, so that RabbitMQ dead-letters to it the messages that are rejected without requeue (see rejectAndDontRequeue) or that expire. Without auto-declare, this option is not used. |  | String |
| **deadLetterExchangeType** (consumer) | 
The type of the dead letter exchange that auto-declare declares: direct, fanout, headers or topic.

Enum values:

-   direct
    
-   fanout
    
-   headers
    
-   topic
    





 | direct | String |
| **deadLetterQueue** (consumer) | The name of the dead letter queue, which auto-declare declares as a durable queue and binds to the deadLetterExchange with the deadLetterRoutingKey. Only used together with deadLetterExchange. |  | String |
| **deadLetterRoutingKey** (consumer) | The routing key for the dead letter exchange (the x-dead-letter-routing-key of the consumer queue). An auto-declared deadLetterQueue is bound to the dead letter exchange with this routing key: it is required for a direct or topic dead letter exchange, and not needed for a fanout or headers one. |  | String |
| **maximumRetryAttempts** (consumer) | How many times the consumer retries a message that the route failed to process. The retries run in the listener container, without a redelivery by RabbitMQ. The first try is not counted, so 5 means up to 6 tries; 0 or less means no retry. After the last try, rejectAndDontRequeue decides what happens to the message. | 5 | int |
| **rejectAndDontRequeue** (consumer) | What the consumer does with a message that the route still failed to process after the retries. If true, it rejects the message without requeue, so that RabbitMQ dead-letters it when the queue has a dead letter exchange (see deadLetterExchange), and discards it otherwise. If false, the message is dropped after the retries: Spring AMQP logs it and acknowledges it (with acknowledgeMode AUTO), so it is not requeued, and not dead-lettered either. To keep such messages, leave it true and configure a dead letter exchange (deadLetterExchange). | true | boolean |
| **retryDelay** (consumer) | The delay in milliseconds between the retries of a message that the route failed to process (see maximumRetryAttempts), the same for every retry. 0 retries without a delay; a negative value fails the start of the consumer. | 1000 | int |
| **concurrentConsumers** (consumer (advanced)) | The number of consumers: with DMLC, the consumers per queue; with SMLC, the consumers that each consume from all the queues. With more than one consumer, the messages are not processed in order. | 1 | int |
| **errorHandler** (consumer (advanced)) | A custom Spring ErrorHandler that the listener container calls with the exceptions that the message listener throws, such as for a message that is rejected after the retries. By default the listener container uses a ConditionalRejectingErrorHandler. |  | ErrorHandler |
| **listenerContainerFactory** (consumer (advanced)) | To use a custom factory for creating and configuring ListenerContainer to be used by the consumer for receiving messages. |  | ListenerContainerFactory |
| **maxConcurrentConsumers** (consumer (advanced)) | The maximum number of consumers, up to which a SimpleMessageListenerContainer (SMLC) adds consumers when the load increases. Not used with DMLC. If not set, the number of consumers stays at concurrentConsumers. |  | Integer |
| **messageListenerContainerType** (consumer (advanced)) | 

The type of the Spring AMQP listener container: DMLC (DirectMessageListenerContainer) calls the route on a thread of the RabbitMQ client, with concurrentConsumers consumers per queue; SMLC (SimpleMessageListenerContainer) calls it on its own consumer threads, each consuming from all the queues, and can add consumers up to maxConcurrentConsumers.

Enum values:

-   DMLC
    
-   SMLC
    





 | DMLC | String |
| **prefetchCount** (consumer (advanced)) | The prefetch count (basic.qos) of each consumer: how many unacknowledged messages RabbitMQ sends to a consumer at a time. A high value improves throughput; after a reconnect, up to this many messages per consumer may be delivered again. Not used with acknowledgeMode NONE. | 250 | int |
| **retry** (consumer (advanced)) | A custom StatelessRetryOperationsInterceptor, such as one built with RetryInterceptorBuilder.stateless(), that the listener container uses to retry a message that the route failed to process. When it is set, maximumRetryAttempts, retryDelay and rejectAndDontRequeue are not used. |  | StatelessRetryOperationsInterceptor |
| **shutdownTimeout** (consumer (advanced)) | The time to wait for workers in milliseconds after the container is stopped. If any workers are active when the shutdown signal comes they will be allowed to finish processing as long as they can finish within this timeout. | 5000 | long |
| **allowNullBody** (producer) | Whether to allow sending a message with a null body, which is then sent with an empty body. If false, the default message converter fails to send a null body with a MessageConversionException. | false | boolean |
| **autoDeclareProducer** (producer) | Whether the producer declares the exchange, the queues and their bindings, and the dead letter exchange and queue when they are configured, when it starts, as autoDeclare does for the consumer. Without the queues option, it declares a queue with a generated name, which is not durable, exclusive and auto-delete (see args), so that RabbitMQ deletes it when the connection closes: use skipDeclareQueue and skipBindQueue to declare the exchange only. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **replyTimeout** (producer) | The time in milliseconds that the producer waits for the reply to a request/reply (InOut) message, which it receives with RabbitMQ direct reply-to. When no reply arrives in time, the exchange fails with an AmqpReplyTimeoutException. 0 or a negative value waits forever: beware that every reply that never arrives then leaks memory. | 30000 | long |
| **args** (advanced) | The arguments of the elements that are auto-declared and of the consumers, for all the endpoints (the arg. options of an endpoint add to them), each key with the prefix of its element: exchange., queue. and binding. for the exchange, the queues and their bindings; dlq.exchange., dlq.queue. and dlq.binding. for the dead letter exchange, queue and binding; and consumer. for the consumer arguments of basic.consume. The keys durable and autoDelete of the exchange, and durable, autoDelete and exclusive of a queue, set these flags (durable is true by default, the others false, except for a queue with a generated name, which is by default not durable, exclusive and auto-delete; when it is not exclusive, as with a CachingConnectionFactory in CONNECTION cache mode or an amqpAdmin on another connection factory, it is durable and auto-delete, as RabbitMQ deprecates queues that are neither durable nor exclusive; with queue.x-queue-type quorum or stream, it is durable, not exclusive and not auto-delete); the other keys are sent as arguments, such as queue.x-message-ttl=60000 for a message TTL of 60 seconds. |  | Map |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **ignoreDeclarationExceptions** (advanced) | Whether the RabbitAdmin that Camel creates for auto-declaring ignores the exceptions of a declaration that fails, such as of a queue that exists with other arguments, so that the start does not fail: the consumer then binds and consumes such a queue by its name. Not used when the amqpAdmin option is set. | false | boolean |
| **messageConverter** (advanced) | A custom Spring AMQP MessageConverter that converts the message body to and from the body of a RabbitMQ message (org.springframework.amqp.core.Message). The default converter turns a received message with a text content type into a String, decoded with its content encoding, and any other message into a byte array; it sends a String as text, converts any other body to a byte array with the type converters, and never serializes or deserializes Java objects. |  | MessageConverter |
| **messagePropertiesConverter** (advanced) | A custom MessagePropertiesConverter of this component that maps the Camel message headers to and from the MessageProperties of a RabbitMQ message (org.springframework.amqp.core.MessageProperties). The default maps the CamelSpringRabbitmq headers to the message properties, and the other headers that the header filter strategy allows to the headers of the RabbitMQ message. |  | MessagePropertiesConverter |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |

## Message Headers

The Spring RabbitMQ component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSpringRabbitmqRoutingOverrideKey** (producer) Constant: [`ROUTING_OVERRIDE_KEY`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#ROUTING_OVERRIDE_KEY) | The routing key to send the message with, instead of the routingKey of the endpoint. The producer removes this header. |  | String |
| **CamelSpringRabbitmqExchangeOverrideName** (producer) Constant: [`EXCHANGE_OVERRIDE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#EXCHANGE_OVERRIDE_NAME) | The name of the exchange to send the message to, instead of the exchange of the endpoint (default for the default exchange). The producer removes this header. |  | String |
| **CamelSpringRabbitmqRedelivered** (consumer) Constant: [`REDELIVERED`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#REDELIVERED) | Whether RabbitMQ delivered the message before (the redelivered flag): it was requeued, or delivered to a consumer that did not acknowledge it. |  | Boolean |
| **CamelSpringRabbitmqDeliveryTag** (consumer) Constant: [`DELIVERY_TAG`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#DELIVERY_TAG) | The delivery tag of the message on its channel. With acknowledgeMode MANUAL, the route acknowledges the message with basicAck on the Channel of the CamelSpringRabbitmqChannel exchange property. |  | long |
| **CamelSpringRabbitmqExchangeName** (consumer) Constant: [`EXCHANGE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#EXCHANGE_NAME) | The exchange name that was used when publishing the message. |  | String |
| **CamelSpringRabbitmqRoutingKey** (consumer) Constant: [`ROUTING_KEY`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#ROUTING_KEY) | The routing key that was used when publishing the message. |  | String |
| **CamelSpringRabbitmqDeliveryMode** (common) Constant: [`DELIVERY_MODE`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#DELIVERY_MODE) | 
The delivery mode of the message: PERSISTENT or NON\_PERSISTENT. The producer sends a message as PERSISTENT unless this header says otherwise.

Enum values:

-   NON\_PERSISTENT
    
-   PERSISTENT
    





 |  | MessageDeliveryMode |
| **CamelSpringRabbitmqType** (common) Constant: [`TYPE`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#TYPE) | Application-specific message type. |  | String |
| **CamelSpringRabbitmqContentType** (common) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#CONTENT_TYPE) | The content type of the message. Unless this header is set, the producer sends a String body as text/plain and other bodies as application/octet-stream. The consumer turns the body of a message whose content type starts with text into a String. |  | String |
| **CamelSpringRabbitmqContentLength** (common) Constant: [`CONTENT_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#CONTENT_LENGTH) | The length of the message body in bytes, a property of Spring AMQP that RabbitMQ does not carry: the default message converter sets it from the body it sends, and a consumed message does not have it. |  | long |
| **CamelSpringRabbitmqContentEncoding** (common) Constant: [`CONTENT_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#CONTENT_ENCODING) | The content encoding of the message, the charset of a text body. The producer encodes a String body with it (with the default charset of the JVM, which it then sets, when the header is not set), and the consumer decodes a text body with it. |  | String |
| **CamelSpringRabbitmqMessageId** (common) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#MESSAGE_ID) | Arbitrary message id. |  | String |
| **CamelSpringRabbitmqCorrelationId** (common) Constant: [`CORRELATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#CORRELATION_ID) | Identifier to correlate RPC responses with requests. |  | String |
| **CamelSpringRabbitmqReplyTo** (common) Constant: [`REPLY_TO`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#REPLY_TO) | The reply-to address of the message. A consumer that receives a message with a reply-to sends the result of the route to it as the reply, unless disableReplyTo is enabled. |  | String |
| **CamelSpringRabbitmqExpiration** (common) Constant: [`EXPIRATION`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#EXPIRATION) | The per-message TTL in milliseconds, as a String (the expiration property): RabbitMQ dead-letters or discards the message when it expires in a queue. |  | String |
| **CamelSpringRabbitmqTimestamp** (common) Constant: [`TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#TIMESTAMP) | Application-provided timestamp. |  | Date |
| **CamelSpringRabbitmqUserId** (common) Constant: [`USER_ID`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#USER_ID) | The user id of the message, which RabbitMQ checks against the user of the connection that publishes it. |  | String |
| **CamelSpringRabbitmqAppId** (common) Constant: [`APP_ID`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#APP_ID) | The application name. |  | String |
| **CamelSpringRabbitmqPriority** (common) Constant: [`PRIORITY`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#PRIORITY) | The message priority. |  | Integer |
| **CamelSpringRabbitmqClusterId** (common) Constant: [`CLUSTER_ID`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#CLUSTER_ID) | The cluster id. |  | String |
| **CamelSpringRabbitmqDeliveryTime** (producer) Constant: [`DELIVERY_TIME`](https://javadoc.io/doc/org.apache.camel/camel-spring-rabbitmq/latest/org/apache/camel/component/springrabbit/SpringRabbitMQConstants.html#DELIVERY_TIME) | The time to deliver the message at, instead of at once: an Instant, Date, ZonedDateTime or OffsetDateTime, the milliseconds since the epoch, or an ISO-8601 date-time with an offset such as 2026-12-24T18:00:00Z. It is a point in time, not a delay. Only quorum queues of RabbitMQ 4.4 or newer hold the message back, other queues deliver it at once. |  | Instant |

## Message Body

The message body at each side of the Spring RabbitMQ component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` or `bytes` | A String when the content type starts with text, as for text this component sends; a byte array otherwise, JSON and Java serialized objects too, which are not deserialized.
Not known when `messageConverter` is set.

 |
| **Consumer reply** | `text`, `bytes`, `stream` or `file` | The reply to a message with a reply-to, converted as the producer converts a body: a Map or a POJO fails.

-   With `allowNullBody=true`: `null`, `text`, `bytes`, `stream` or `file`
    

Not known when `messageConverter` is set.

 |
| **Producer input** | `text`, `bytes`, `stream` or `file` | Text, bytes, a stream or a file, sent as a byte array, text as text/plain unless the CamelSpringRabbitmqContentType header says another type. A Map or a POJO fails, as it is not serialized: marshal it first.

-   With `allowNullBody=true`: `null`, `text`, `bytes`, `stream` or `file`
    

Not known when `messageConverter` is set.

 |
| **Producer output** | `unknown` | 

Unchanged for a message that expects no reply (InOnly). A message that expects one (InOut) gets the body of the reply as the consumer gives it: a String for a text content type, a byte array otherwise.

-   With `exchangePattern=InOnly`: `unchanged`
    
-   With `disableReplyTo=true`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).