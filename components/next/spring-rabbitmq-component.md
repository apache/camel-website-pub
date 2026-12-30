# Spring RabbitMQ

**Since Camel 3.8**

**Both producer and consumer are supported**

The Spring RabbitMQ component allows you to produce and consume messages from [RabbitMQ](http://www.rabbitmq.com/) instances. Using the Spring RabbitMQ client.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring-rabbitmq</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

spring-rabbitmq:exchangeName?\[options\]

The exchange name determines the exchange to which the produced messages will be sent to. In the case of consumers, the exchange name determines the exchange the queue will be bound to.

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

The Spring RabbitMQ component supports the following options which are listed below.

   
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

## Endpoint Options

The Spring RabbitMQ endpoint is configured using URI syntax:

spring-rabbitmq:exchangeName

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

## Usage

### Using a connection factory

To connect to RabbitMQ, you need to set up a `ConnectionFactory` (same as with JMS) with the login details such as:

> **Tip**
> It is recommended to use `CachingConnectionFactory` from spring-rabbit as it comes with connection pooling out of the box.

```xml
<bean id="rabbitConnectionFactory" class="org.springframework.amqp.rabbit.connection.CachingConnectionFactory">
  <property name="uri" value="amqp://localhost:5672"/>
</bean>
```

When the registry has a single `ConnectionFactory`, such as the one Spring Boot creates from the `spring.rabbitmq.*` properties, the component uses it, so you can do:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:cheese")
    .to("spring-rabbitmq:foo?routingKey=cheese");
```

```xml
<camelContext>
  <route>
    <from uri="direct:cheese"/>
    <to uri="spring-rabbitmq:foo?routingKey=cheese"/>
  </route>
</camelContext>
```

```yaml
- route:
    from:
      uri: direct:cheese
      steps:
        - to:
            uri: spring-rabbitmq:foo
            parameters:
              routingKey: cheese
```

To connect to several RabbitMQ brokers, define one `ConnectionFactory` bean per broker and set it on each endpoint, such as `spring-rabbitmq:orders?connectionFactory=#brokerA` and `spring-rabbitmq:audit?connectionFactory=#brokerB`. The connection factory of the endpoint wins over the one of the component. With more than one `ConnectionFactory` in the registry, the component does not pick one.

### Using TLS

The component has no TLS options: TLS is set on the `ConnectionFactory` it uses.

On Spring Boot, set `spring.rabbitmq.ssl.enabled=true`, and the certificates with `spring.rabbitmq.ssl.bundle` (or `spring.rabbitmq.ssl.trust-store` and `spring.rabbitmq.ssl.key-store`). Spring Boot checks the server certificate and the host name by default.

Without Spring Boot, create a `com.rabbitmq.client.ConnectionFactory`, call `useSslProtocol(sslContext)` with an `SSLContext` from your trust store and `enableHostnameVerification()`, and pass it to a `CachingConnectionFactory`:

_Java-only: a TLS connection factory_

```java
SSLContext sslContext = sslContextParameters.createSSLContext(camelContext);

com.rabbitmq.client.ConnectionFactory rabbit = new com.rabbitmq.client.ConnectionFactory();
rabbit.setHost("rabbit.example.com");
rabbit.setPort(5671);
rabbit.useSslProtocol(sslContext);
rabbit.enableHostnameVerification();

CachingConnectionFactory connectionFactory = new CachingConnectionFactory(rabbit);
```

> **Warning**
> An `amqps://` URI on its own, or `useSslProtocol()` without an `SSLContext`, makes the RabbitMQ client trust every server certificate. Use it only for tests.

### Noticing a dead or silent broker

How soon a route notices a broker that stopped answering without closing the connection (the host is gone, or a firewall or NAT drops the packets) depends on the connection factory. The durations below describe how Spring AMQP and the RabbitMQ Java client behave by default, approximately; they are not guarantees of Camel.

**Publisher confirms.** Without publisher confirms, the producer hands the message to the client and reports success: on a silent or reset connection the send succeeds and the message can be lost without an error. Configure the connection factory with simple publisher confirms. With the default `confirm=auto` the producer then waits up to `confirmTimeout` (5 seconds) for RabbitMQ to confirm each message sent InOnly, and the send fails when it is not confirmed, so the error handler can redeliver it. `confirm=enabled` waits the same way, and needs the connection factory to have publisher confirms.

**Heartbeat.** The RabbitMQ Java client notices a silent connection through the heartbeat, 60 seconds by default (the lower of the values that the client and the broker request). It reads with a timeout of a quarter of the heartbeat and closes the connection after more than 8 such timeouts in a row: about 2.25 × the heartbeat, so about 135 seconds by default. Until then a consumer receives nothing and logs no error. A lower heartbeat notices it sooner, for example about 34 seconds with 15 seconds.

**Channel operations.** An operation that waits for an answer of the broker on a channel, such as opening a channel or cancelling a consumer when the route stops, waits until the connection is closed or for up to the `channelRpcTimeout` of the client, 10 minutes by default.

```xml
<bean id="rabbitConnectionFactory" class="org.springframework.amqp.rabbit.connection.CachingConnectionFactory">
  <property name="uri" value="amqp://localhost:5672"/>
  <property name="publisherConfirmType" value="SIMPLE"/>
  <property name="requestedHeartBeat" value="15"/>
</bean>
```

In Java, `connectionFactory.getRabbitConnectionFactory().setChannelRpcTimeout(30000)` sets the channel timeout. With Spring Boot:

```properties
spring.rabbitmq.publisher-confirm-type=simple
spring.rabbitmq.requested-heartbeat=15s
spring.rabbitmq.channel-rpc-timeout=30s
```

After the connection breaks, the broker requeues the messages that the consumer received but did not acknowledge, while the consumer may still process the ones it had already received: expect duplicates after a reconnect, up to `prefetchCount` (250 by default) per consumer. Make the processing idempotent, or lower `prefetchCount`.

**Suspending or stopping a route.** The consumer stops its listener container, which cancels its consumers and waits for the broker to answer, then waits up to its `shutdownTimeout` (the `shutdownTimeout` of the component, 5 seconds by default, unless a custom `listenerContainerFactory` sets another one) for the messages that the route is still processing. A route that suspends its own consumer, such as with a route policy when an exchange is done, waits that whole `shutdownTimeout`, as the listener container waits for the message that the route is processing; the listener container then closes the channel of that message, so the broker delivers it again once the route is resumed (unless it was acknowledged on delivery, with `acknowledgeMode=NONE`). The consumer waits for the listener container to stop at most the `shutdownTimeout` of the component plus the `shutdownAwaitTermination` of the `ExecutorServiceManager` (10 seconds by default), so that a broker that does not answer the cancel does not hold up the [graceful shutdown](../../manual/graceful-shutdown.md). When that time elapses, the consumer logs a WARN with the endpoint and its queues, and returns: the listener container goes on stopping in the background, and is destroyed once the cancel returns. When the route is resumed or started again, the consumer creates a new listener container.

### Default Exchange Name

To use default exchange name (which would be an empty exchange name in RabbitMQ) then you should use `default` as name in the endpoint uri, such as:

-   Java
    
-   XML
    
-   YAML
    

```java
to("spring-rabbitmq:default?routingKey=foo")
```

```xml
<to uri="spring-rabbitmq:default?routingKey=foo"/>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: spring-rabbitmq:default
            parameters:
              routingKey: foo
```

### Auto declare exchanges, queues and bindings

Before you can send or receive messages from RabbitMQ, then exchanges, queues and bindings must be setup first.

Since Camel 4.5, a consumer declares them when it starts, as `autoDeclare` is `true` by default: the exchange, of the `exchangeType` (`direct` by default), the queues, and the binding between the exchange, the queues and the routing key. A producer declares them only with `autoDeclareProducer=true`.

If the broker already has one of these elements with other settings, such as an exchange of another type or a queue with other arguments, the broker refuses the declaration with `PRECONDITION_FAILED` and the consumer fails to start. Configure the endpoint with the settings of the existing elements, or turn the declaration off with `autoDeclare=false` (on the endpoint or the component), or for some elements with `skipDeclareExchange`, `skipDeclareQueue` or `skipBindQueue`.

The consumer declares them again each time the connection factory opens a new connection, for example after the connection to RabbitMQ was lost: a queue that RabbitMQ deleted meanwhile, such as an auto-delete or exclusive queue, is declared again when the consumer reconnects.

Without the `queues` option, the consumer consumes a queue with a generated name (`spring.gen-…​`), and a producer with `autoDeclareProducer=true` declares one. The name is new on every start, so such a queue is declared not durable, exclusive and auto-delete, as a Spring AMQP `AnonymousQueue`: RabbitMQ deletes it when the consumer stops or the connection closes, instead of keeping it bound to the exchange, collecting messages that nobody consumes. The consumer declares it again, with the same name, when it reconnects or is resumed.

The queue is exclusive only when the consumers use the connection that declares it: the `amqpAdmin` is a `RabbitAdmin` on the same connection factory as the consumer (the `RabbitAdmin` that Camel creates, or one in the registry on that connection factory), and the connection factory is not a `CachingConnectionFactory` whose cache mode is `CONNECTION`. Otherwise, such as when the endpoint has its own `connectionFactory` and the `AmqpAdmin` in the registry (as the `RabbitAdmin` of Spring Boot) uses another one, the queue is not exclusive, as the consumers could not consume it from their connection, and it is durable (and auto-delete): RabbitMQ deprecates queues that are neither durable nor exclusive (the deprecated feature `transient_nonexcl_queues`, denied by default since RabbitMQ 4.3). A queue with a generated name that is not exclusive is durable by default for the same reason, also with `arg.queue.exclusive=false`.

A quorum or stream queue (`arg.queue.x-queue-type=quorum` or `stream`, on the endpoint or in the `args` of the component) can only be durable, not exclusive and not auto-delete: a queue with a generated name of these types is declared with these flags by default, as a queue of the `queues` option. Set `arg.queue.durable`, `arg.queue.autoDelete` and `arg.queue.exclusive` to declare it with other flags. The queues of the `queues` option are durable and not auto-delete by default.

When RabbitMQ is not available when the consumer starts, the consumer logs a warning and starts anyway: the listener container keeps trying to connect, and the exchange, queue and binding are declared when it connects. To fail the start instead, set `testConnectionOnStartup=true`.

> **Note**
> With a `CachingConnectionFactory` whose cache mode is `CONNECTION`, the consumer declares only when it starts, as Spring’s `RabbitAdmin`, and fails to start when RabbitMQ is not available.

The elements can be configured using the multivalued `args` option.

For example, to specify the queue as exclusive, you can configure the endpoint uri with `arg.queue.exclusive=true`.

The arguments of the binding between the exchange and the queues use `arg.binding.`. For example, a consumer of a headers exchange that receives the messages with the header `type` set to `order` uses `exchangeType=headers&arg.binding.x-match=any&arg.binding.type=order`.

**Exchanges**

   
| Option | Type | Description | Default |
| --- | --- | --- | --- |
| autoDelete | boolean | True if the server should delete the exchange when it is no longer in use (if all bindings are deleted). | false |
| durable | boolean | A durable exchange will survive a server restart. | true |

You can also configure any additional `x-` arguments. See details in the RabbitMQ documentation.

**Queues**

   
| Option | Type | Description | Default |
| --- | --- | --- | --- |
| autoDelete | boolean | True if the server should delete the queue when it is no longer in use (queue that has had at least one consumer is deleted when last consumer unsubscribes). | false (true for a queue with a generated name, except a quorum or stream queue) |
| durable | boolean | A durable queue will survive a server restart. | true (false for an exclusive queue with a generated name) |
| exclusive | boolean | Whether the queue is exclusive: only the connection that declares it can use it, and RabbitMQ deletes it when that connection closes. | false (true for a queue with a generated name, when the `amqpAdmin` is a `RabbitAdmin` on the connection factory of the consumer, the cache mode is not `CONNECTION`, and it is not a quorum or stream queue) |
| x-dead-letter-exchange | String | The name of the dead letter exchange. The `deadLetterExchange` option takes precedence when it is set. |  |
| x-dead-letter-routing-key | String | The routing key for the dead letter exchange. The `deadLetterRoutingKey` option takes precedence when it is set together with `deadLetterExchange`. |  |

You can also configure any additional `x-` arguments, such as the message time to live, via `x-message-ttl`, and many others. See details in the RabbitMQ documentation.

### Mapping from Camel to RabbitMQ

The message body is mapped from Camel Message body to a `byte[]` which is the type that RabbitMQ uses for message body. Camel will use its type converter to convert the message body to a byte array.

Spring Rabbit comes out of the box with support for mapping Java serialized objects, but Camel Spring RabbitMQ does **not** support this due to security vulnerabilities and using Java objects is a bad design as it enforces strong coupling.

Custom message headers are mapped from Camel Message headers to RabbitMQ headers. This behaviour can be customized by configuring a new implementation of `HeaderFilterStrategy` on the Camel component.

The content type of a sent message is taken from the `CamelSpringRabbitmqContentType` header when it is set, otherwise it is derived from the message body (`text/plain` for a `String`, `application/octet-stream` for other bodies). The consumer sets this header to the content type of the consumed message, so a route that forwards a consumed message to another queue keeps that content type. When the route changes the type of the body, such as turning a text message into a byte array, remove the header before sending, otherwise the receiver reads the body with the content type of the original message (a byte array sent as `text/plain` is received as a `String`):

-   Java
    
-   XML
    
-   YAML
    

```java
from("spring-rabbitmq:orders?queues=incoming")
    .convertBodyTo(byte[].class)
    .removeHeader("CamelSpringRabbitmqContentType")
    .to("spring-rabbitmq:orders?routingKey=binary");
```

```xml
<route>
  <from uri="spring-rabbitmq:orders?queues=incoming"/>
  <convertBodyTo type="byte[]"/>
  <removeHeader name="CamelSpringRabbitmqContentType"/>
  <to uri="spring-rabbitmq:orders?routingKey=binary"/>
</route>
```

```yaml
- route:
    from:
      uri: spring-rabbitmq:orders
      parameters:
        queues: incoming
      steps:
        - convertBodyTo:
            type: "byte[]"
        - removeHeader:
            name: CamelSpringRabbitmqContentType
        - to:
            uri: spring-rabbitmq:orders
            parameters:
              routingKey: binary
```

### Delayed delivery

A quorum queue of RabbitMQ 4.4 or newer holds a message back until its delivery time. No plugin and no queue argument is needed for it. Set the delivery time in the `CamelSpringRabbitmqDeliveryTime` header, for example to receive a reminder 15 minutes after the order:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:order")
    .setHeader("CamelSpringRabbitmqDeliveryTime", simple("${date:now+15m}"))
    .to("spring-rabbitmq:orders?routingKey=reminder");

from("spring-rabbitmq:orders?routingKey=reminder&queues=reminders&arg.queue.x-queue-type=quorum")
    .to("bean:reminder");
```

```xml
<route>
  <from uri="direct:order"/>
  <setHeader name="CamelSpringRabbitmqDeliveryTime">
    <simple>${date:now+15m}</simple>
  </setHeader>
  <to uri="spring-rabbitmq:orders?routingKey=reminder"/>
</route>
<route>
  <from uri="spring-rabbitmq:orders?routingKey=reminder&amp;queues=reminders&amp;arg.queue.x-queue-type=quorum"/>
  <to uri="bean:reminder"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelSpringRabbitmqDeliveryTime
            simple: "${date:now+15m}"
        - to:
            uri: spring-rabbitmq:orders
            parameters:
              routingKey: reminder
- route:
    from:
      uri: spring-rabbitmq:orders
      parameters:
        routingKey: reminder
        queues: reminders
        arg.queue.x-queue-type: quorum
      steps:
        - to:
            uri: bean:reminder
```

The value is a point in time, not a delay: an `Instant`, a `Date`, a `ZonedDateTime` or an `OffsetDateTime`, the milliseconds since the epoch as a number or a `String`, or an ISO-8601 `String` with an offset, such as `2026-12-24T18:00:00Z`. The exchange fails when Camel cannot convert the value to a time. It also fails for a time before the year 2000, which is most likely a delay in milliseconds, such as `15000`, or a time in seconds. When the delivery time has passed already, RabbitMQ delivers the message at once.

-   Any other queue, such as a classic queue, and any older RabbitMQ delivers the message at once, without an error.
    
-   The producer sends the time as the `x-opt-delivery-time` header, which is the one RabbitMQ uses. A route can also set that header itself, to a `Long` with the milliseconds since the epoch: RabbitMQ ignores a `String` and delivers the message at once. `CamelSpringRabbitmqDeliveryTime` wins when both are set.
    
-   A consumed message has the `x-opt-delivery-time` header, and not `CamelSpringRabbitmqDeliveryTime`. When the route sends the message to another queue it still has that time, which has passed, so it is not delayed again. A message that was not held back, such as one from a classic queue, can have a time that has not passed: remove the `x-opt-delivery-time` header to send it to a quorum queue without a delay.
    
-   `CamelSpringRabbitmqDeliveryTime` stays on the message of the route after it is sent. Remove it when the route then sends another message, or a reply, that must not be delayed.
    
-   When the body is a Spring AMQP `org.springframework.amqp.core.Message`, the producer sends it as it is, without the headers of the Camel message. Set the time with `setDeliveryTime` on its `MessageProperties` instead.
    
-   The time to live of the message (`CamelSpringRabbitmqExpiration`) starts when it is sent: a message that expires before its delivery time is dead-lettered or discarded, and never delivered.
    
-   With request/reply (InOut), the `replyTimeout` also starts when the message is sent: with a later delivery time the exchange fails, and the message is delivered anyway.
    

The delayed message exchange plugin (`x-delayed-message` exchanges) is another mechanism: its `x-delay` header is a delay in milliseconds instead of a point in time, and the exchange holds the message back instead of the queue. RabbitMQ no longer maintains this plugin, and Spring AMQP has deprecated its support for it. Neither header is translated to the other: a quorum queue does not use `x-delay`.

### Request / Reply

Request and reply messaging is supported using [RabbitMQ direct reply-to](https://www.rabbitmq.com/direct-reply-to.html).

The example below will do request/reply, where the message is sent via the cheese exchange name and routing key `foo.bar`, which is being consumed by the second Camel route, that prepends the message with \`Hello \`, and then sends back the message.

So if we send `World` as message body to _direct:start_ then, we will se the message being logged

-   `log:request → World`
    
-   `log:input → World`
    
-   `log:response → Hello World`
    

_Java-only: Java DSL with ExchangePattern.InOut and body().prepend()_

```java
from("direct:start")
    .to("log:request")
    .to(ExchangePattern.InOut, "spring-rabbitmq:cheese?routingKey=foo.bar")
    .to("log:response");

from("spring-rabbitmq:cheese?queues=myqueue&routingKey=foo.bar")
    .to("log:input")
    .transform(body().prepend("Hello "));
```

The consumer sets the `CamelSpringRabbitmqContentType` header to the content type of the request. When the route leaves this header unchanged, the reply inherits the content type of the request depending on the reply body:

-   A `String` reply keeps it, so a JSON `String` reply to an `application/json` request is sent as `application/json`.
    
-   A byte array or stream reply (such as the output of `marshal`) keeps it, unless it is a text content type such as `text/plain`. Then the reply is sent as `application/octet-stream`, so a byte array reply to a text request is received as a byte array.
    
-   Any other reply body does not keep it, and the message converter derives the content type from the reply body.
    

A content type the route sets in the `CamelSpringRabbitmqContentType` header, other than the one of the request, is always used.

When the route ends with a Spring AMQP `org.springframework.amqp.core.Message` as the body, that message is sent as the reply as it is. If it has no correlation id, the correlation id of the request is set on it, so the requester can match the reply.

The producer does request/reply for every exchange that is InOut, not only with `to(ExchangePattern.InOut, …​)`. An exchange that comes from a REST or HTTP consumer, or from `requestBody` of a `ProducerTemplate`, is InOut too. The producer then waits for a reply, up to `replyTimeout` (30 seconds by default), and fails when none comes. To send such a message without waiting for a reply, use `to(ExchangePattern.InOnly, …​)` or set `disableReplyTo=true`.

The producer sends the message to the exchange with the routing key, and RabbitMQ routes it to the queues by their bindings. RabbitMQ drops a message that no binding matches: the producer does not set the `mandatory` flag, so it is not told about it.

### Reuse endpoint and send to different destinations computed at runtime

If you need to send messages to a lot of different RabbitMQ exchanges, it makes sense to reuse an endpoint and specify the real destination in a message header. This allows Camel to reuse the same endpoint, but send to different exchanges. This greatly reduces the number of endpoints created and economizes on memory and thread resources.

> **Tip**
> Using [toD](eips/toD-eip.md) is easier than specifying the dynamic destination with headers

You can specify using the following headers:

  
| Header | Type | Description |
| --- | --- | --- |
| `CamelSpringRabbitmqExchangeOverrideName` | `String` | The exchange name. |
| `CamelSpringRabbitmqRoutingOverrideKey` | `String` | The routing key. |

For example, the following route shows how you can compute a destination at run time and use it to override the exchange appearing in the endpoint URL:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file://inbox")
    .to("bean:computeDestination")
    .to("spring-rabbitmq:dummy");
```

```xml
<route>
  <from uri="file:inbox"/>
  <to uri="bean:computeDestination"/>
  <to uri="spring-rabbitmq:dummy"/>
</route>
```

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - to:
            uri: bean:computeDestination
        - to:
            uri: spring-rabbitmq:dummy
```

The exchange name, `dummy`, is just a placeholder. It must be provided as part of the RabbitMQ endpoint URL, but it will be ignored in this example.

In the `computeDestination` bean, specify the real destination by setting the `CamelSpringRabbitmqExchangeOverrideName` header as follows:

_Java-only: Java handler method_

```java
public void setExchangeHeader(Exchange exchange) {
   String region = ....
   exchange.getIn().setHeader("CamelSpringRabbitmqExchangeOverrideName", "order-" + region);
}
```

Then Camel will read this header and use it as the exchange name instead of the one configured on the endpoint. So, in this example Camel sends the message to `spring-rabbitmq:order-emea`, assuming the `region` value was `emea`.

Keep in mind that the producer removes both `CamelSpringRabbitmqExchangeOverrideName` and `CamelSpringRabbitmqRoutingOverrideKey` headers from the exchange and do not propagate them to the created Rabbitmq message to avoid the accidental loops in the routes (in scenarios when the message will be forwarded to another RabbitMQ endpoint).

### Using toD

If you need to send messages to a lot of different exchanges, it makes sense to reuse an endpoint and specify the dynamic destinations with simple language using [toD](eips/toD-eip.md).

For example, suppose you need to send messages to exchanges with order types, then using toD could, for example, be done as follows:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:order")
  .toD("spring-rabbitmq:order-${header.orderType}");
```

```xml
<route>
  <from uri="direct:order"/>
  <toD uri="spring-rabbitmq:order-${header.orderType}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - toD:
            uri: "spring-rabbitmq:order-${header.orderType}"
```

### Acknowledgement, retries and dead lettering

With the default `acknowledgeMode=AUTO`, the listener container acknowledges a message when the route has processed it. When the route fails, the container retries and then rejects the message:

-   A failure that the Camel error handler handles, such as with a dead letter channel or `onException` with `handled(true)`, is a success for the listener container: it acknowledges the message.
    
-   When the exchange still fails, the listener container runs the route again, up to `maximumRetryAttempts` times (5 by default), `retryDelay` milliseconds apart (1000 by default). These retries run in the consumer: RabbitMQ does not deliver the message again.
    
-   After the last retry, with `rejectAndDontRequeue=true` (the default), the consumer rejects the message without requeue. RabbitMQ then dead-letters it when the queue has a dead letter exchange (see `deadLetterExchange`), and discards it otherwise.
    
-   With `rejectAndDontRequeue=false`, the message is dropped: Spring AMQP logs the WARN `Message(s) dropped on recovery` and acknowledges the message, so it is not requeued, and not dead-lettered either. To keep such messages, leave `rejectAndDontRequeue=true` and configure a dead letter exchange (`deadLetterExchange`).
    
-   A custom `retry` interceptor replaces `maximumRetryAttempts`, `retryDelay` and `rejectAndDontRequeue`.
    

For example, to retry 3 times, 2 seconds apart, and then dead-letter the message to an auto-declared dead letter queue:

-   Java
    
-   YAML
    

```java
from("spring-rabbitmq:orders?queues=order-queue&maximumRetryAttempts=3&retryDelay=2000"
     + "&deadLetterExchange=orders-dlx&deadLetterQueue=order-dlq&deadLetterRoutingKey=order")
    .to("bean:orderService");
```

```yaml
- route:
    from:
      uri: spring-rabbitmq:orders
      parameters:
        queues: order-queue
        maximumRetryAttempts: 3
        retryDelay: 2000
        deadLetterExchange: orders-dlx
        deadLetterQueue: order-dlq
        deadLetterRoutingKey: order
      steps:
        - to:
            uri: bean:orderService
```

The dead letter options are used by auto-declare only. For a queue that Camel does not declare, set its dead letter exchange yourself, such as with a policy in RabbitMQ.

With `asyncConsumer=true`, the listener container may acknowledge a message before the route is done. A failure is then not retried or rejected, but handled by the exception handler of the consumer.

With `acknowledgeMode=NONE`, RabbitMQ considers each message acknowledged when it delivers it. A message that the route fails to process is not delivered again.

The `prefetchCount` option (250 by default) is how many unacknowledged messages RabbitMQ sends to each consumer at a time. Lower it when the route is slow, so that the messages are spread over the other consumers, and fewer messages are delivered again after a reconnect.

### Polling consumer

The polling consumer, used by `pollEnrich` or `ConsumerTemplate.receive`, receives one message per call, from the single queue of the `queues` option. It receives the message without a listener container: the message is acknowledged when it is received, and the `acknowledgeMode`, retry and dead letter options do not apply. So the message is not returned to the queue when the route fails later.

_Java-only: receive one message with a timeout_

```java
from("timer:poll?period=5000")
    .pollEnrich("spring-rabbitmq:orders?queues=order-queue", 1000)
    .to("log:order");
```

### Manual Acknowledgement

If we need to manually acknowledge a message for some use case, we can do it by setting acknowledgeMode to MANUAL and using the below snippet of code to get Channel and deliveryTag to manually acknowledge the message:

_Java-only: inline Processor with Spring RabbitMQ API_

```java
from("spring-rabbitmq:%s?queues=%s&acknowledgeMode=MANUAL")
    .process(exchange -> {
        Channel channel = exchange.getProperty(SpringRabbitMQConstants.CHANNEL, Channel.class);
        long deliveryTag = exchange.getMessage().getHeader(SpringRabbitMQConstants.DELIVERY_TAG, long.class);
        channel.basicAck(deliveryTag, false);
    })
```