# ActiveMQ 6.x

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send and receive messages with [Apache ActiveMQ Classic](https://activemq.apache.org/components/classic/) 6.

 
| Your broker | The component |
| --- | --- |
| ActiveMQ Classic 6 | This one |
| ActiveMQ Classic 5 | [ActiveMQ 5.x](activemq-component.md) |
| ActiveMQ Artemis | [JMS](jms-component.md), with the client library of Artemis |
| Another broker | See [Which one should I use](../../manual/choosing.md#_message_brokers) |

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 4.7
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/activemq6.md), [Quarkus](../../camel-quarkus/next/reference/extensions/activemq6.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run artemis` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-activemq6</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-activemq6-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-activemq6</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-activemq6` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

The first route sends an order to the queue `orders`, and the second one receives it:

**Java**

```java
from("timer:order?repeatCount=1")
    .setBody(constant("1 mug"))
    .to("activemq6:queue:orders");

from("activemq6:queue:orders")
    .log("New order: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:order?repeatCount=1"/>
    <setBody>
      <constant>1 mug</constant>
    </setBody>
    <to uri="activemq6:queue:orders"/>
  </route>
  <route>
    <from uri="activemq6:queue:orders"/>
    <log message="New order: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:order
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: 1 mug
        - to:
            uri: activemq6:queue:orders

- route:
    from:
      uri: activemq6:queue:orders
      steps:
        - log:
            message: "New order: ${body}"
```

```properties
camel.component.activemq6.broker-url = tcp://localhost:61616
camel.component.activemq6.username = artemis
camel.component.activemq6.password = artemis
```

```bash
camel infra run artemis
```

This starts an Artemis broker, as it also speaks the protocol of ActiveMQ Classic. To try it with ActiveMQ Classic itself, and without a login, run `docker run -p 61616:61616 apache/activemq-classic:6.2.0`.

## Queue or Topic

 
| Address | Who gets a message |
| --- | --- |
| `activemq6:queue:orders`, or `activemq6:orders` | One consumer. The message waits in the queue until there is one |
| `activemq6:topic:orders` | Each consumer that is connected at this moment. For one that must not miss a message, see [Durable Subscriptions](others/jms-consumer.md#_durable_subscriptions). Or use a [virtual topic](#_send_to_several_applications) |

## Connect and Log In

Set the broker and the login once, in `application.properties`. This is for two brokers, where Camel takes the other one when the first one is down:

```properties
camel.component.activemq6.broker-url = failover:\
  (tcp://broker1:61616,tcp://broker2:61616)?randomize=false
camel.component.activemq6.username = orders
camel.component.activemq6.password = {{env:ACTIVEMQ_PASSWORD}}
```

 
| What you see | What to do |
| --- | --- |
| `User name [null] or password is invalid` | The broker wants a login. Set `username` and `password` |
| `Could not refresh JMS Connection ... retrying` | The consumer does not reach the broker. It tries again every 5 seconds |
| Nothing at all, and the route waits | With `failover:`, the client tries without an end, also at the start. Add `startupMaxReconnectAttempts=5` after the `?` to get an error |
| An error about `JmsPoolConnectionFactory` | The library of the pool is missing, see below |

With a Maven project, also add `org.messaginghub:pooled-jms`. Camel uses it to keep connections open, and not to open a new one for each message. The Camel CLI gets it by itself. To work without it, set `usePooledConnection=false`.

For TLS, the address is `ssl://broker1:61617`. See [TLS](others/jms-connections.md#_tls) for the certificates.

## When Your Route Fails

By default, the message is **lost**: Camel removes it from the queue before the route begins. With `transacted=true`, it goes back to the queue, and comes again:

**Java**

```java
from("activemq6:queue:orders?transacted=true")
    .to("bean:warehouse?method=reserve")
    .to("activemq6:queue:reserved");
```

**XML**

```xml
<route>
  <from uri="activemq6:queue:orders?transacted=true"/>
  <to uri="bean:warehouse?method=reserve"/>
  <to uri="activemq6:queue:reserved"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq6:queue:orders
      parameters:
        transacted: true
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: reserve
        - to:
            uri: activemq6:queue:reserved
```

> **Important**
> The message that this route sends to `reserved` must be taken back too when the route fails. This only works when both endpoints share one connection factory. With `broker-url` alone, each endpoint has its own one, and the message in `reserved` stays, one for each attempt.

So make one connection factory for the component, in place of `broker-url`:

```properties
camel.beans.activemqCF = #class:org.apache.activemq.ActiveMQConnectionFactory
camel.beans.activemqCF.brokerURL = tcp://localhost:61616
camel.beans.activemqCF.userName = orders
camel.beans.activemqCF.password = {{env:ACTIVEMQ_PASSWORD}}
camel.beans.pooledCF = #class:org.messaginghub.pooled.jms.JmsPoolConnectionFactory
camel.beans.pooledCF.connectionFactory = #bean:activemqCF

camel.component.activemq6.connection-factory = #bean:pooledCF
```

### Number of Attempts

A message comes seven times, one right after the other. Then ActiveMQ moves it to the queue `ActiveMQ.DLQ`, for the failed messages of all queues. From the second attempt on, the header `JMSXDeliveryCount` says which one it is.

This makes ten attempts, with 30 seconds between them:

```properties
camel.beans.activemqCF.brokerURL = tcp://localhost:61616?\
  jms.redeliveryPolicy.maximumRedeliveries=9&\
  jms.redeliveryPolicy.initialRedeliveryDelay=30000&\
  jms.redeliveryPolicy.redeliveryDelay=30000
```

**Java**

```java
from("activemq6:queue:orders?transacted=true&cacheLevelName=CACHE_CONSUMER")
    .to("bean:warehouse?method=reserve")
    .to("activemq6:queue:reserved");
```

**XML**

```xml
<route>
  <from uri="activemq6:queue:orders?transacted=true&amp;
             cacheLevelName=CACHE_CONSUMER"/>
  <to uri="bean:warehouse?method=reserve"/>
  <to uri="activemq6:queue:reserved"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq6:queue:orders
      parameters:
        transacted: true
        cacheLevelName: CACHE_CONSUMER
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: reserve
        - to:
            uri: activemq6:queue:reserved
```

-   Without `cacheLevelName=CACHE_CONSUMER`, there is no pause. The client counts the time, but Camel would start a new one after each failure
    
-   While the client waits, this consumer gets no other messages. With `concurrentConsumers`, the other ones go on
    

## Send to Several Applications

With a virtual topic, each application has a queue of its own. So no one misses a message when it is stopped, and several copies of an application share the work:

**Java**

```java
from("direct:order")
    .to("activemq6:topic:VirtualTopic.Orders");

from("activemq6:queue:Consumer.stock.VirtualTopic.Orders")
    .log("Stock: ${body}");

from("activemq6:queue:Consumer.mail.VirtualTopic.Orders")
    .log("Mail: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:order"/>
    <to uri="activemq6:topic:VirtualTopic.Orders"/>
  </route>
  <route>
    <from uri="activemq6:queue:Consumer.stock.VirtualTopic.Orders"/>
    <log message="Stock: ${body}"/>
  </route>
  <route>
    <from uri="activemq6:queue:Consumer.mail.VirtualTopic.Orders"/>
    <log message="Mail: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: activemq6:topic:VirtualTopic.Orders

- route:
    from:
      uri: activemq6:queue:Consumer.stock.VirtualTopic.Orders
      steps:
        - log:
            message: "Stock: ${body}"

- route:
    from:
      uri: activemq6:queue:Consumer.mail.VirtualTopic.Orders
      steps:
        - log:
            message: "Mail: ${body}"
```

The names have fixed parts: the topic begins with `VirtualTopic.`, and the queue is `Consumer.`, a name for the application, and the name of the topic. The queue begins to collect messages when the application connects for the first time.

## Many Queues

A consumer can read from many queues, and a producer can send to several ones at once:

 
| Address | What it means |
| --- | --- |
| `from`: `activemq6:queue:orders.*` | The queues `orders.eu` and `orders.us`, but not `orders.us.ny` |
| `from`: `activemq6:queue:orders.>` | All queues that begin with `orders.` |
| `to`: `activemq6:queue:orders.eu,audit` | Both queues get the message |

The header `JMSDestination` says which queue a message came from.

## Send a Message Later

The broker can keep a message back. This reminder comes after one hour:

**Java**

```java
from("direct:remind")
    .setHeader("AMQ_SCHEDULED_DELAY", constant("3600000"))
    .to("activemq6:queue:reminders");
```

**XML**

```xml
<route>
  <from uri="direct:remind"/>
  <setHeader name="AMQ_SCHEDULED_DELAY">
    <constant>3600000</constant>
  </setHeader>
  <to uri="activemq6:queue:reminders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:remind
      steps:
        - setHeader:
            name: AMQ_SCHEDULED_DELAY
            expression:
              constant:
                expression: "3600000"
        - to:
            uri: activemq6:queue:reminders
```

The value is in milliseconds. This only works when the broker has `schedulerSupport="true"` on the element `<broker>` of its `activemq.xml`. By default, it has not, and the message arrives at once.

## More Topics

The component is built on the JMS component, and has all its options and features. These pages are for both:

 
| Page | What you find there |
| --- | --- |
| [JMS](jms-component.md) | Send a request and wait for the reply, types of messages |
| [Consumers and Transactions](others/jms-consumer.md) | Several messages at a time, order, durable subscriptions, a dead letter queue of your own |
| [Sending](others/jms-sending.md) | A queue from the message, priority, expiry |
| [Request-Reply](others/jms-request-reply.md) | Time-outs, and queues for the replies |
| [Message Mapping](others/jms-message-mapping.md) | How body and headers are sent |

## The exact rules

The rest of the page is for looking up.

## Connection factory and transactions

With only `brokerURL` set, each endpoint creates its own connection factory, and with `usePooledConnection=true` (the default) its own pool, which needs `org.messaginghub:pooled-jms` on the classpath. A message sent from a transacted route, for example `from("activemq6:queue:in?transacted=true").to("activemq6:queue:out")`, is then not part of the transaction of the consumed message: when the route fails, the consumed message is rolled back and delivered again, but the message sent to `out` is not rolled back.

To send in the transaction of the consumer, set one `connectionFactory` on the component, for example a pooled one, so that the endpoints share it. A `transactionManager` that you set must use that same connection factory: a transaction manager on another connection factory does not make the message part of the transaction.

```properties
camel.beans.activemqCF = #class:org.apache.activemq.ActiveMQConnectionFactory
camel.beans.activemqCF.brokerURL = tcp://localhost:61616
camel.beans.pooledCF = #class:org.messaginghub.pooled.jms.JmsPoolConnectionFactory
camel.beans.pooledCF.connectionFactory = #bean:activemqCF
camel.component.activemq6.connection-factory = #bean:pooledCF
```

When the endpoints share one pool, they get the same connection, whose client id cannot be changed: give an endpoint with its own `clientId` (for example for a durable subscription) a `connectionFactory` of its own, otherwise its consumer cannot connect and keeps retrying. `useSingleConnection=true` cannot be combined with a `clientId`: the shared connection of the Spring `SingleConnectionFactory` refuses to set a client id.

The options `useSingleConnection` and `usePooledConnection` can also be set on an endpoint, such as `activemq6:queue:orders?useSingleConnection=true`. They are not used when a `connectionFactory` is set.

## Spring Boot

With Spring Boot, use the `camel-activemq6-starter`. When the application also uses `spring-boot-starter-activemq`, Spring Boot creates one `ConnectionFactory` bean from the `spring.activemq.*` properties. The component then uses that bean: when no `connectionFactory` is set, it takes the single `ConnectionFactory` of the registry (`allowAutoWiredConnectionFactory`, enabled by default).

```properties
spring.activemq.broker-url = tcp://localhost:61616
spring.activemq.user = admin
spring.activemq.password = secret
```

Set the credentials there, and not with the `username` and `password` options of the component: by default that bean is a Spring `CachingConnectionFactory`, which does not support them, and creating the endpoint fails.

The component does not autowire a connection factory when a `transactionManager` is set, or when the registry has more than one `ConnectionFactory`. Then set it with `camel.component.activemq6.connection-factory = #bean:myConnectionFactory`. Without `spring-boot-starter-activemq`, the component creates its own connection factory from `camel.component.activemq6.broker-url`.

## URI format

```
activemq6:[queue:|topic:]name[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (107) | [Component Options](#_generated_component) (114) | [Message Headers](#_generated_headers) (19) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The ActiveMQ 6.x endpoint is configured using URI syntax:

```
activemq6:destinationType:destinationName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **destinationType** (common) | 
The kind of destination: queue, topic, temp-queue (a temporary queue) or temp-topic (a temporary topic).

Enum values:

-   queue
    
-   topic
    
-   temp-queue
    
-   temp-topic
    





 | queue | String |
| **destinationName** (common) | **Required** Name of the queue or topic to use as destination. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clientId** (common) | Sets the JMS client ID to use. Note that this value, if specified, must be unique and can only be used by a single JMS connection instance. It is typically only required for durable topic subscriptions with JMS 1.1. |  | String |
| **connectionFactory** (common) | The jakarta.jms.ConnectionFactory that the consumers and producers create their JMS connections with. When none is configured, the component uses the single ConnectionFactory found in the registry (see allowAutoWiredConnectionFactory). |  | ConnectionFactory |
| **disableReplyTo** (common) | Whether to disable request/reply. A consumer then ignores the JMSReplyTo of the received messages and sends no reply, for example when another part of the application sends the reply, or when Camel routes the messages from one message broker to another. A producer sends the messages as InOnly and without JMSReplyTo, also when the exchange is InOut. | false | boolean |
| **durableSubscriptionName** (common) | The name of a durable topic subscription. Setting it makes the subscription durable, as subscriptionDurable together with subscriptionName does (subscriptionName takes precedence for the name). A durable subscription that is not shared also requires the clientId option. |  | String |
| **jmsMessageType** (common) | 
The JMS message type (Bytes, Map, Object, Stream or Text) of the messages that the producer sends (also the requests of request/reply) and of the replies that the consumer sends, instead of the type that Camel chooses from the message body. The CamelJmsMessageType header overrides it. Not used when receiving, as a received message keeps the type that its sender chose. Object requires objectMessageEnabled.

Enum values:

-   Bytes
    
-   Map
    
-   Object
    
-   Stream
    
-   Text
    





 |  | JmsMessageType |
| **replyTo** (common) | The reply destination. A producer doing request/reply over JMS sets it as JMSReplyTo of the request and receives the replies from it (see replyToType); without it, a temporary queue is used. A consumer sends its replies to it, instead of to the JMSReplyTo of the received message. |  | String |
| **testConnectionOnStartup** (common) | Whether the consumers and producers create (and close) a JMS connection when they start, so that Camel fails to start, with an exception, when the JMS broker cannot be reached, instead of starting with failed connections. | false | boolean |
| **acknowledgementModeName** (consumer) | 

The JMS acknowledgement mode of the sessions of the consumer: AUTO\_ACKNOWLEDGE, CLIENT\_ACKNOWLEDGE, DUPS\_OK\_ACKNOWLEDGE or SESSION\_TRANSACTED. Not used when transacted is enabled, as the sessions are then transacted. With the DefaultMessageListenerContainer, AUTO\_ACKNOWLEDGE acknowledges a message when it is received, before the route processes it, so a failed message is not redelivered. CLIENT\_ACKNOWLEDGE acknowledges it after it has been processed successfully, and transacted also redelivers it when the processing fails.

Enum values:

-   SESSION\_TRANSACTED
    
-   CLIENT\_ACKNOWLEDGE
    
-   AUTO\_ACKNOWLEDGE
    
-   DUPS\_OK\_ACKNOWLEDGE
    





 | AUTO\_ACKNOWLEDGE | String |
| **artemisConsumerPriority** (consumer) | The consumer priority of the consumer on an Apache ActiveMQ Artemis broker, which Camel adds to the destination name as the consumer-priority parameter (0, the default, adds none). The broker delivers the messages to the consumers of the highest priority (round-robin between those of the same priority), and to consumers of a lower priority only when those have no credit or do not accept the message, for example because of their selector. |  | int |
| **asyncConsumer** (consumer) | Whether the JmsConsumer processes the Exchange asynchronously. If enabled, then the JmsConsumer may pick up the next message from the JMS queue, while the previous message is being processed asynchronously (by the Asynchronous Routing Engine). This means that messages may be processed not 100% strictly in order. If disabled (as default), then the Exchange is fully processed before the JmsConsumer will pick up the next message from the JMS queue. Note if transacted has been enabled, then asyncConsumer=true does not run asynchronously, as transaction must be executed synchronously. | false | boolean |
| **autoStartup** (consumer) | Whether the consumer starts its listener container, and so receives messages, when the consumer starts. When disabled, the listener container is started when the consumer is resumed. | true | boolean |
| **cacheLevel** (consumer) | The cache level of the JMS resources of the DefaultMessageListenerContainer of the consumer, by number: 0 (CACHE\_NONE), 1 (CACHE\_CONNECTION), 2 (CACHE\_SESSION), 3 (CACHE\_CONSUMER) or 4 (CACHE\_AUTO). Takes precedence over cacheLevelName, which describes the levels. |  | int |
| **cacheLevelName** (consumer) | 

The cache level of the JMS resources (connection, session and consumer) that the DefaultMessageListenerContainer of the consumer keeps between receives: CACHE\_NONE, CACHE\_CONNECTION, CACHE\_SESSION, CACHE\_CONSUMER or CACHE\_AUTO. CACHE\_AUTO uses CACHE\_NONE when there is a transaction manager (including the JmsTransactionManager that Camel creates when transacted is enabled), and CACHE\_CONSUMER otherwise. Not used by the SimpleMessageListenerContainer. See also cacheLevel.

Enum values:

-   CACHE\_AUTO
    
-   CACHE\_CONNECTION
    
-   CACHE\_CONSUMER
    
-   CACHE\_NONE
    
-   CACHE\_SESSION
    





 | CACHE\_AUTO | String |
| **concurrentConsumers** (consumer) | The number of concurrent consumers that consume from the destination: the minimum number with the DefaultMessageListenerContainer, which scales up to maxConcurrentConsumers. The SimpleMessageListenerContainer uses a fixed number, which is maxConcurrentConsumers when that is set. Not used by the reply consumer of request/reply over JMS (see replyToConcurrentConsumers). On a topic, each consumer has its own subscription and receives every message, unless subscriptionShared is enabled. | 1 | int |
| **maxConcurrentConsumers** (consumer) | The maximum number of concurrent consumers that consume from the destination: the DefaultMessageListenerContainer scales between concurrentConsumers and this number (see also maxMessagesPerTask, idleTaskExecutionLimit and idleConsumerLimit), and the SimpleMessageListenerContainer uses this fixed number of consumers. Must not be lower than concurrentConsumers. Not used by the reply consumer of request/reply over JMS (see replyToMaxConcurrentConsumers). On a topic, each consumer has its own subscription and receives every message, unless subscriptionShared is enabled. |  | int |
| **replyToDeliveryPersistent** (consumer) | Whether the consumer sends its replies of request/reply with persistent delivery (PERSISTENT) or not (NON\_PERSISTENT). Takes effect only when the QoS options of the endpoint of the consumer are used (see explicitQosEnabled), not with preserveMessageQos. | true | boolean |
| **selector** (consumer) | The JMS message selector (an SQL-92 conditional expression on the JMS headers and properties of the messages, such as color = 'red') that the consumer uses to receive only the matching messages. |  | String |
| **subscriptionDurable** (consumer) | Whether the topic subscription is durable, so the JMS broker keeps its messages while the consumer is not connected. Its name is set with subscriptionName. Only for topics: Spring JMS switches the listener container to the publish-subscribe domain when it is enabled. A durable subscription that is not shared also requires the clientId option. | false | boolean |
| **subscriptionName** (consumer) | The name of the shared or durable topic subscription to create. It must be unique within the JMS client id of the connection. Defaults to the class name of the message listener (org.apache.camel.component.jms.EndpointMessageListener). A subscription that is not shared allows only one concurrent consumer. |  | String |
| **subscriptionShared** (consumer) | Whether the topic subscription is shared (JMS 2.0), so its consumers (the concurrent consumers, and those of other connections that use the same subscriptionName) share its messages, instead of each receiving every message. Can be combined with subscriptionDurable. Only for topics: Spring JMS switches the listener container to the publish-subscribe domain when it is enabled. Requires a JMS 2.0 message broker. | false | boolean |
| **acceptMessagesWhileStopping** (consumer (advanced)) | Specifies whether the consumer accepts messages while it is stopping. You may consider enabling this option if you start and stop JMS routes at runtime, while there are still messages enqueued in the queue. If this option is false, and you stop the JMS route, then messages may be rejected. In this case, the JMS broker would have to attempt redeliveries, which yet again may be rejected, and eventually the message may be moved to a dead letter queue on the JMS broker. To avoid this, it’s recommended to enable this option. | false | boolean |
| **allowReplyManagerQuickStop** (consumer (advanced)) | Whether the DefaultMessageListenerContainer of the reply consumer of request/reply over JMS stops receiving right away when the CamelContext is stopping and acceptMessagesWhileStopping is disabled, as the regular JMS consumers do. Disabled by default, so the reply consumer keeps receiving replies while the CamelContext is stopping. | false | boolean |
| **consumerType** (consumer (advanced)) | 

The consumer type to use, which can be one of: Simple, Default, or Custom. The consumer type determines which Spring JMS listener to use. Default will use org.springframework.jms.listener.DefaultMessageListenerContainer, Simple will use org.springframework.jms.listener.SimpleMessageListenerContainer. When Custom is specified, the MessageListenerContainerFactory defined by the messageListenerContainerFactory option will determine what org.springframework.jms.listener.AbstractMessageListenerContainer to use.

Enum values:

-   Simple
    
-   Default
    
-   Custom
    





 | Default | ConsumerType |
| **defaultTaskExecutorType** (consumer (advanced)) | 

Specifies what default TaskExecutor type to use in the DefaultMessageListenerContainer, for both consumer endpoints and the ReplyTo consumer of producer endpoints. Possible values: SimpleAsync (uses Spring’s SimpleAsyncTaskExecutor) or ThreadPool (uses Spring’s ThreadPoolTaskExecutor with optimal values - cached threadpool-like). If not set, it defaults to the previous behavior, which uses a cached thread pool for consumer endpoints and SimpleAsync for reply consumers. The use of ThreadPool is recommended to reduce thread trash in elastic configurations with dynamically increasing and decreasing concurrent consumers.

Enum values:

-   ThreadPool
    
-   SimpleAsync
    





 |  | DefaultTaskExecutorType |
| **destinationOptions** (consumer (advanced)) | Options of the ActiveMQ Classic destination, set in the URI with the destination. prefix, for example destination.consumer.prefetchSize=10. The component adds them as a query to the destination name, and the ActiveMQ client sets the options that start with consumer. on the consumer, such as consumer.prefetchSize, consumer.exclusive or consumer.retroactive. An unknown consumer. option fails the creation of the consumer. This is a multi-value option with prefix: destination. |  | Map |
| **eagerLoadingOfProperties** (consumer (advanced)) | Whether the consumer reads the body and the properties of a JMS message as soon as it receives it, instead of when the route uses them. This is generally less efficient, but catches problems of the JMS provider with the message early. See also eagerPoisonBody. | false | boolean |
| **eagerPoisonBody** (consumer (advanced)) | The text that replaces the message body when eagerLoadingOfProperties is enabled and the body or the properties of the JMS message cannot be read (a poison message), so that an onException or a dead letter channel can process the message; the cause is stored as the exception of the exchange, which is not redelivered. It can be a simple language expression. Set it to false to turn this off. | Poison JMS message payload: ${exception.message} | String |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **exposeListenerSession** (consumer (advanced)) | Whether the listener container exposes the JMS session of the consumer to the Spring JmsTemplate calls on the same thread, so a producer in the route that uses the same connection factory reuses that session (and its local transaction). Disable it to use a new session of the same connection instead, which some JMS providers need. A session of a transaction manager is always exposed. | true | boolean |
| **replyToConsumerType** (consumer (advanced)) | 

The consumer type of the reply consumer (when doing request/reply), which can be one of: Simple, Default, or Custom. The consumer type determines which Spring JMS listener to use. Default will use org.springframework.jms.listener.DefaultMessageListenerContainer. Simple will use org.springframework.jms.listener.SimpleMessageListenerContainer. When Custom is specified, the MessageListenerContainerFactory defined by the messageListenerContainerFactory option will determine what org.springframework.jms.listener.AbstractMessageListenerContainer to use.

Enum values:

-   Simple
    
-   Default
    
-   Custom
    





 | Default | ConsumerType |
| **replyToSameDestinationAllowed** (consumer (advanced)) | Whether the consumer may send a reply to the destination it consumes from. Disabled by default, to prevent an endless loop of consuming and sending back the same message to itself. | false | boolean |
| **taskExecutor** (consumer (advanced)) | A custom Spring TaskExecutor that the listener container of the consumer (and of the reply consumer of request/reply) runs its consumers with. When not set, see defaultTaskExecutorType. |  | TaskExecutor |
| **deliveryDelay** (producer) | The delivery delay in milliseconds of the messages sent: the JMS broker delivers a message no earlier than this delay after it was sent. The default -1 sets none. Requires a JMS 2.0 message broker. | \-1 | long |
| **deliveryMode** (producer) | 

The JMS delivery mode of the messages sent: 1 (NON\_PERSISTENT) or 2 (PERSISTENT), as defined by jakarta.jms.DeliveryMode. Takes precedence over deliveryPersistent. Setting it enables explicitQosEnabled, unless that is configured.

Enum values:

-   1
    
-   2
    





 |  | Integer |
| **deliveryPersistent** (producer) | Whether the messages are sent with persistent delivery (PERSISTENT) or not (NON\_PERSISTENT). Not used when deliveryMode is set. Setting it enables explicitQosEnabled, unless that is configured. | true | boolean |
| **explicitQosEnabled** (producer) | Whether the producer sends the messages with the deliveryMode (or deliveryPersistent), priority and timeToLive options of the endpoint (the explicitQosEnabled of Spring’s JmsTemplate); otherwise the defaults of the JMS provider apply. It is enabled automatically when one of these options is set, unless explicitQosEnabled is configured, and always for the requests of request/reply over JMS. In contrast, preserveMessageQos takes the values from the message headers. Also keeps the JMSReplyTo of a message sent as InOnly. | false | Boolean |
| **formatDateHeadersToIso8601** (producer) | Whether the java.util.Date headers are sent as JMS string properties in the ISO 8601 format (in UTC), instead of the format of Date.toString(). | false | boolean |
| **preserveMessageQos** (producer) | Whether the producer sends each message with the QoS values of the message instead of those of the endpoint: the JMSPriority, JMSDeliveryMode and JMSExpiration headers, of which you can set all or only some. JMSExpiration is the time in milliseconds at which the message expires, which is turned into the time to live. Without a JMSExpiration header the timeToLive of the endpoint (or the requestTimeout of request/reply) is used. Without a JMSDeliveryMode or JMSPriority header the values of the JMS message are used: PERSISTENT and the default priority of the JMS provider, or those of a received JMS message that is sent on. Also keeps the JMSReplyTo of a message sent as InOnly. In contrast, explicitQosEnabled uses the options of the endpoint. | false | boolean |
| **priority** (producer) | 

The JMS priority of the messages sent, from 0 (lowest) to 9 (highest). Setting it enables explicitQosEnabled, unless that is configured.

Enum values:

-   0
    
-   1
    
-   2
    
-   3
    
-   4
    
-   5
    
-   6
    
-   7
    
-   8
    
-   9
    





 | 4 | int |
| **replyToConcurrentConsumers** (producer) | The number of concurrent consumers of the reply consumer of request/reply over JMS: the minimum number with the DefaultMessageListenerContainer, which scales up to replyToMaxConcurrentConsumers. | 1 | int |
| **replyToMaxConcurrentConsumers** (producer) | The maximum number of concurrent consumers of the reply consumer of request/reply over JMS: the DefaultMessageListenerContainer scales between replyToConcurrentConsumers and this number. Not used with replyToConsumerType Simple. |  | int |
| **replyToOnTimeoutMaxConcurrentConsumers** (producer) | The maximum number of threads of the thread pool that continues routing the exchanges whose reply of request/reply over JMS did not arrive within requestTimeout. Must be at least 1. | 1 | int |
| **replyToOverride** (producer) | The destination to set as JMSReplyTo of the messages sent, instead of the reply queue (replyTo, or the temporary queue) that the producer receives the replies from. Useful when a remote system receives the message, and the reply reaches the reply queue of the producer in another way. |  | String |
| **replyToType** (producer) | 

The kind of reply queue of request/reply over JMS: Temporary (a temporary queue of the producer, the default without replyTo, and not allowed with replyTo), Shared (the replyTo queue, which others may use as well, so the reply consumer selects its replies with a JMS message selector; the default with replyTo, and slower than the others) or Exclusive (the replyTo queue, which only this producer uses, so no selector is needed). See the documentation about the implications in a clustered environment.

Enum values:

-   Temporary
    
-   Shared
    
-   Exclusive
    





 |  | ReplyToType |
| **requestTimeout** (producer) | The time in milliseconds that the producer waits for the reply with request/reply over JMS (InOut). The CamelJmsRequestTimeout header overrides it for a message. Also used as the time to live of the request, unless timeToLive is set or disableTimeToLive is enabled. See also requestTimeoutCheckerInterval. | 20000 | long |
| **timeToLive** (producer) | The time to live in milliseconds of the messages sent, after which the JMS broker discards them. The default -1 sets none, so the messages do not expire, except the requests of request/reply over JMS, which use requestTimeout instead (see disableTimeToLive). Setting it enables explicitQosEnabled, unless that is configured. | \-1 | long |
| **allowAdditionalHeaders** (producer (advanced)) | This option is used to allow additional headers which may have values that are invalid according to JMS specification. For example, some message systems, such as WMQ, do this with header names using prefix JMS\_IBM\_MQMD\_ containing values with byte array or other invalid types. You can specify multiple header names separated by comma, and use \* as suffix for wildcard matching. |  | String |
| **allowNullBody** (producer (advanced)) | Whether to allow sending messages without a body. If this option is false and the message body is null, then a JMSException is thrown. | true | boolean |
| **alwaysCopyMessage** (producer (advanced)) | Whether the producer always creates a new JMS message from the Camel message, instead of sending a received JMS message as it is (when the route did not change it). Camel enables it when replyToDestinationSelectorName is set. | false | boolean |
| **correlationProperty** (producer (advanced)) | The name of the JMS property that request/reply over JMS (InOut) correlates the request and the reply with, instead of JMSCorrelationID. The producer generates its value, unless the message has a header with that name, and the reply must carry it. JMSCorrelationID is then not used, nor set by Camel. |  | String |
| **disableTimeToLive** (producer (advanced)) | Whether to send the messages without a time to live, so they do not expire, also when timeToLive is set. By default request/reply over JMS sends the request with requestTimeout as time to live, which requires the clocks of the sending and the receiving systems to be in sync; enable this option to avoid that. | false | boolean |
| **forceSendOriginalMessage** (producer (advanced)) | When using mapJmsMessage=false Camel will create a new JMS message to send to a new JMS destination if you touch the headers (get or set) during the route. Set this option to true to force Camel to send the original JMS message that was received. | false | boolean |
| **includeSentJMSMessageID** (producer (advanced)) | Whether the producer sets the JMSMessageID header to the JMSMessageID that the JMS provider assigned to the message sent. Only for messages sent as InOnly (fire and forget). | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **replyCorrelationProperty** (producer (advanced)) | The name of the JMS property of the reply that holds the correlation id, for a Shared reply queue without replyToDestinationSelectorName: the JMS message selector of the reply consumer then matches this property instead of JMSCorrelationID. In contrast, correlationProperty names the property of the request, and does not change the selector. |  | String |
| **replyToCacheLevelName** (producer (advanced)) | 

The cache level of the DefaultMessageListenerContainer of the reply consumer of request/reply over JMS. By default Camel uses CACHE\_CONSUMER for a temporary or Exclusive reply queue, and for a Shared reply queue with replyToDestinationSelectorName, and CACHE\_SESSION for a Shared reply queue without it (whose message selector changes with the requests). Some JMS brokers, such as IBM WebSphere, may require CACHE\_NONE, which is not allowed with temporary reply queues.

Enum values:

-   CACHE\_AUTO
    
-   CACHE\_CONNECTION
    
-   CACHE\_CONSUMER
    
-   CACHE\_NONE
    
-   CACHE\_SESSION
    





 |  | String |
| **replyToDestinationSelectorName** (producer (advanced)) | The name of a JMS property that the producer sets on each request to a value unique to the producer, and that its reply consumer selects the replies on (a fixed JMS message selector), so the producer receives only its own replies from a Shared reply queue. The reply must carry the property with the same value. Enables alwaysCopyMessage. |  | String |
| **streamMessageTypeEnabled** (producer (advanced)) | Sets whether StreamMessage type is enabled or not. Message payloads of streaming kind such as files, InputStream, and others, will either be sent as BytesMessage or StreamMessage. This option controls which kind will be used. By default, BytesMessage is used which enforces the entire message payload to be read into memory. By enabling this option, the message payload is read into memory in chunks, and each chunk is then written to the StreamMessage until no more data. | false | boolean |
| **allowSerializedHeaders** (advanced) | Whether transferExchange also sends the headers (and exchange properties and variables) whose values are other serializable objects; otherwise only the values of the types String, Number, Character, Boolean and Date are sent, and the others are left out and logged at WARN level. Applies only when transferExchange is enabled. | false | boolean |
| **artemisStreamingEnabled** (advanced) | Whether to use the large message streaming of Apache ActiveMQ Artemis: the producer streams the body into a BytesMessage (instead of a StreamMessage) with the JMS\_AMQ\_InputStream property, and the consumer streams a large BytesMessage into a stream cache with the JMS\_AMQ\_SaveStream property, instead of reading the whole body into memory. Only enable it with Apache ActiveMQ Artemis. | false | boolean |
| **asyncStartListener** (advanced) | Whether to start up the JmsConsumer message listener asynchronously, when starting a route. For example, if a JmsConsumer cannot get a connection to a remote JMS broker, then it may block while retrying and/or failover. This will cause Camel to block while starting routes. By setting this option to true, you will let routes start up, while the JmsConsumer connects to the JMS broker using a dedicated thread in asynchronous mode. If this option is used, then beware that if the connection could not be established, then an exception is logged at WARN level, and the consumer will not be able to receive messages; You can then restart the route to retry. | false | boolean |
| **asyncStopListener** (advanced) | Whether to stop the JmsConsumer message listener asynchronously, when stopping a route. | false | boolean |
| **browseLimit** (advanced) | The maximum number of messages that browsing the queue of the endpoint (with a JMS QueueBrowser) reads into memory and returns. Use 0 for unlimited. | 100 | int |
| **destinationResolver** (advanced) | A pluggable org.springframework.jms.support.destination.DestinationResolver that allows you to use your own resolver (for example, to look up the real destination in a JNDI registry). |  | DestinationResolver |
| **errorHandler** (advanced) | A Spring org.springframework.util.ErrorHandler that the listener container invokes for the uncaught exceptions thrown while processing a message, such as a failed exchange that the route did not handle. When not set, Camel logs these exceptions at the level of errorHandlerLoggingLevel, with a stack trace unless errorHandlerLogStackTrace is disabled. |  | ErrorHandler |
| **exceptionListener** (advanced) | A jakarta.jms.ExceptionListener that the listener container of the consumer (and of the reply consumer of request/reply) notifies of the JMSExceptions it gets, such as when it cannot connect to the JMS broker. |  | ExceptionListener |
| **headerFilterStrategy** (advanced) | To use a custom HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **idleConsumerLimit** (advanced) | The maximum number of consumers of the DefaultMessageListenerContainer that may be idle at any time: a new consumer is only scheduled when fewer consumers are idle. Raising it scales up faster. Also used by the reply consumer of request/reply. | 1 | int |
| **idleReceivesPerTaskLimit** (advanced) | The number of consecutive receives without a message after which a consumer task of the DefaultMessageListenerContainer is marked idle and released. Each receive waits up to receiveTimeout. Also used by the reply consumer of request/reply. Unlike maxMessagesPerTask, which releases a task after a number of receives whether they got a message or not, this option releases the task only once there are no more messages. idleTaskExecutionLimit then decides after how many idle executions the consumer is shut down. On its own it applies only to the surplus consumers above concurrentConsumers. For example, with receiveTimeout 1000 and idleReceivesPerTaskLimit 60, a task is released after 60 seconds without messages. When not set, Spring JMS uses 10 for the surplus consumers, unless the task executor prefers short-lived tasks. |  | int |
| **idleTaskExecutionLimit** (advanced) | The number of consecutive executions without a message after which a consumer task of the DefaultMessageListenerContainer shuts down when the container scales dynamically (see maxConcurrentConsumers); the concurrentConsumers consumers are kept. Also used by the reply consumer of request/reply. Raise it if the consumers scale up and down too often. | 1 | int |
| **includeAllJMSXProperties** (advanced) | Whether the JMSX headers defined by the JMS specification that the JMS provider sets (JMSXUserID, JMSXAppID, JMSXDeliveryCount, JMSXProducerTXID, JMSXConsumerTXID, JMSXRcvTimestamp and JMSXState) are also sent as JMS properties when sending a message; by default they are left out. Not used with a custom headerFilterStrategy. | false | boolean |
| **jmsKeyFormatStrategy** (advanced) | 

The strategy that encodes the names of the Camel headers into valid JMS property names when sending, and decodes them back when receiving: default replaces a dot with _DOT_ and a hyphen with _HYPHEN_, and passthrough keeps the names as they are (for JMS brokers that accept such names). You can also refer to your own implementation of org.apache.camel.component.jms.JmsKeyFormatStrategy with the # notation.

Enum values:

-   default
    
-   passthrough
    





 |  | JmsKeyFormatStrategy |
| **mapJmsMessage** (advanced) | Whether the body of a received JMS message is mapped to a Java type: a TextMessage to String, a BytesMessage to byte\[\], a MapMessage to Map, a StreamMessage to InputStream and an ObjectMessage to its object (see objectMessageEnabled). When disabled, the body is the jakarta.jms.Message itself. Not used when messageConverter is set. | true | boolean |
| **maxMessagesPerTask** (advanced) | The maximum number of receive attempts (including those that time out without a message, see receiveTimeout) that a consumer task of the DefaultMessageListenerContainer makes before it is released and scheduled again; also used by the reply consumer of request/reply. With a range of concurrent consumers (maxConcurrentConsumers higher than concurrentConsumers), a value such as 100 controls how fast the surplus consumers shrink when less work is required. The default -1 leaves it to Spring JMS: unlimited, or 10 when the task executor prefers short-lived tasks (such as with defaultTaskExecutorType ThreadPool). | \-1 | int |
| **messageConverter** (advanced) | A custom Spring org.springframework.jms.support.converter.MessageConverter that converts the message body to a jakarta.jms.Message when sending, and a received jakarta.jms.Message to the message body. It replaces the body mapping of Camel (mapJmsMessage and jmsMessageType); the headers are still mapped by Camel. |  | MessageConverter |
| **messageCreatedStrategy** (advanced) | A MessageCreatedStrategy that Camel invokes each time it creates a jakarta.jms.Message to send, so the message can be customized. |  | MessageCreatedStrategy |
| **messageIdEnabled** (advanced) | When sending, specifies whether message IDs should be added. This is just a hint to the JMS broker. If the JMS provider accepts this hint, these messages must have the message ID set to null; if the provider ignores the hint, the message ID must be set to its normal unique value. | true | boolean |
| **messageListenerContainerFactory** (advanced) | The MessageListenerContainerFactory that creates the org.springframework.jms.listener.AbstractMessageListenerContainer of the consumer (and of the reply consumer when replyToConsumerType is Custom). Setting it sets consumerType to Custom. |  | MessageListenerContainerFactory |
| **messageTimestampEnabled** (advanced) | Specifies whether timestamps should be enabled by default on sending messages. This is just a hint to the JMS broker. If the JMS provider accepts this hint, these messages must have the timestamp set to zero; if the provider ignores the hint, the timestamp must be set to its normal value. | true | boolean |
| **objectMessageEnabled** (advanced) | Whether to enable sending and receiving JMS ObjectMessage. By default this is disabled because Java object serialization is a known source of security vulnerabilities. Enable this option only if you trust the source of the messages and need to send or receive Java serialized objects via JMS. When disabled, Camel will refuse to create or read JMS ObjectMessage instances. Options that rely on ObjectMessage internally (such as transferExchange and transferException) require this option to be enabled. | false | boolean |
| **pubSubNoLocal** (advanced) | Specifies whether to inhibit the delivery of messages published by its own connection. | false | boolean |
| **receiveTimeout** (advanced) | The time in milliseconds that a consumer of the DefaultMessageListenerContainer (also of the reply consumer of request/reply) waits for a message in each receive call. 0 waits without a timeout, which prevents the consumer from stopping cleanly. With a transaction manager it must be shorter than the transaction timeout. Not used by the SimpleMessageListenerContainer. | 1000 | long |
| **recoveryInterval** (advanced) | The interval in milliseconds between the attempts of the DefaultMessageListenerContainer of the consumer (and of the reply consumer of request/reply) to recover, such as to connect again after the connection to the JMS broker failed. | 5000 | long |
| **requestTimeoutCheckerInterval** (advanced) | Configures how often Camel should check for timed out Exchanges when doing request/reply over JMS. By default, Camel checks once per second. But if you must react faster when a timeout occurs, then you can lower this interval to check more frequently. The timeout is determined by the option requestTimeout. | 1000 | long |
| **synchronous** (advanced) | Whether to process strictly synchronously: the consumer processes each message in the thread that received it (also when asyncConsumer is enabled), and the producer blocks the calling thread until request/reply over JMS has received its reply. | false | boolean |
| **temporaryQueueResolver** (advanced) | A pluggable TemporaryQueueResolver that allows you to use your own resolver for creating temporary queues (some messaging systems has special requirements for creating temporary queues). |  | TemporaryQueueResolver |
| **transferException** (advanced) | Whether the consumer of request/reply (InOut) sends the exception of a failed exchange back as the reply, in a jakarta.jms.ObjectMessage, and the producer rethrows it; the exception may be wrapped, such as in org.apache.camel.RuntimeCamelException. This allows you to use Camel JMS as a bridge in your routing, for example with persistent queues for robust routing. Takes precedence over transferExchange. Must be enabled on both the producer and the consumer, requires objectMessageEnabled, and the exception must be serializable. Use it with caution: Java serialization couples the producers and the consumers to compatible classes. | false | boolean |
| **transferExchange** (advanced) | Whether to send the exchange instead of only the body and headers: the in and out body and headers, the exchange properties and variables, and the exception, as a Java serialized jakarta.jms.ObjectMessage. Values that are not serializable are left out and logged at WARN level. Must be enabled on both the producer and the consumer, and requires objectMessageEnabled. Use it with caution: Java serialization couples the producers and the consumers to compatible Camel versions. | false | boolean |
| **useMessageIDAsCorrelationID** (advanced) | Whether request/reply over JMS correlates the reply with the JMSMessageID of the request, instead of a JMSCorrelationID that the producer sets: the replier must set the JMSCorrelationID of the reply to the JMSMessageID of the request, which a consumer does when this option is enabled. | false | boolean |
| **waitForProvisionCorrelationToBeUpdatedCounter** (advanced) | The number of times to wait (each for waitForProvisionCorrelationToBeUpdatedThreadSleepingTime) for the provisional correlation id to be updated to the JMSMessageID of the request, when a reply arrives before that, with request/reply over JMS and useMessageIDAsCorrelationID enabled. | 50 | int |
| **waitForProvisionCorrelationToBeUpdatedThreadSleepingTime** (advanced) | The interval in milliseconds between the attempts of waitForProvisionCorrelationToBeUpdatedCounter. | 100 | long |
| **waitForTemporaryReplyToToBeUpdatedCounter** (advanced) | The number of times to wait (each for waitForTemporaryReplyToToBeUpdatedThreadSleepingTime) for the reply queue of request/reply over JMS (the temporary queue, or the replyTo queue) to be ready, before sending a request. | 200 | int |
| **waitForTemporaryReplyToToBeUpdatedThreadSleepingTime** (advanced) | The interval in milliseconds between the attempts of waitForTemporaryReplyToToBeUpdatedCounter. | 100 | long |
| **errorHandlerLoggingLevel** (logging) | 

The logging level at which the default errorHandler (used when no errorHandler is set) logs the uncaught exceptions thrown while processing a message.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | WARN | LoggingLevel |
| **errorHandlerLogStackTrace** (logging) | Whether the default errorHandler (used when no errorHandler is set) logs the stack trace of the uncaught exceptions thrown while processing a message. | true | boolean |
| **deserializationFilter** (security) | Sets an ObjectInputFilter pattern (jdk.serialFilter syntax) applied as a defense-in-depth check on the class of the body returned by jakarta.jms.ObjectMessage.getObject(). The pattern is evaluated after the JMS provider has deserialized the payload, so this option alone does not prevent gadget-chain execution that happens inside the provider’s ObjectInputStream; to block such attacks, also configure the JMS provider’s own deserialization filter and/or the JVM-wide -Djdk.serialFilter. When this option is not set and no JVM-wide filter is configured, a conservative default filter denying java.net. **and otherwise allowing java.**, javax. **and org.apache.camel.** is applied. |  | String |
| **password** (security) | Password to use with the ConnectionFactory. You can also configure username/password directly on the ConnectionFactory. See username for the connection factories that do not support it. |  | String |
| **username** (security) | Username to use with the ConnectionFactory. You can also configure username/password directly on the ConnectionFactory. Cannot be used when the connectionFactory that you set, or that is autowired, is a Spring SingleConnectionFactory or CachingConnectionFactory: set the credentials on its target connection factory instead. |  | String |
| **transacted** (transaction) | Whether to use transacted JMS sessions: the consumer receives and processes each message in a transaction, which is rolled back when the processing fails, so that the JMS broker redelivers the message (see also transactionManager and lazyCreateTransactionManager), and the producer sends in a transacted session. The consumer then processes the messages synchronously. Not used by the producer of request/reply over JMS (see transactedInOut). | false | boolean |
| **transactedInOut** (transaction) | Whether the producer sends the requests of request/reply over JMS (InOut) in a transacted session (the sessionTransacted of Spring’s JmsTemplate): outside a transaction a short local JMS transaction, and within a Spring managed transaction (other than XA) a local JMS transaction that commits right after it. The reply consumer is never transacted. | false | boolean |
| **lazyCreateTransactionManager** (transaction (advanced)) | Whether Camel creates a JmsTransactionManager for the consumer when transacted is enabled and no transactionManager is set. When disabled, the consumer uses locally transacted JMS sessions without a transaction manager. | true | boolean |
| **transactionManager** (transaction (advanced)) | The Spring PlatformTransactionManager (such as a JmsTransactionManager or JtaTransactionManager) that the DefaultMessageListenerContainer of the consumer runs the receive and the processing of each message in. When not set and transacted is enabled, Camel creates a JmsTransactionManager (see lazyCreateTransactionManager). |  | PlatformTransactionManager |
| **transactionName** (transaction (advanced)) | The name of the transactions of the consumer. Defaults to the name of the consumer thread, which includes the destination. Only used with a transaction manager and the DefaultMessageListenerContainer. |  | String |
| **transactionTimeout** (transaction (advanced)) | The timeout in seconds of the transactions of the consumer. The default -1 uses the default timeout of the transaction manager. Only used with a transaction manager and the DefaultMessageListenerContainer. | \-1 | int |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.activemq6.`

All 114 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **brokerURL** (common) | The URL of the ActiveMQ Classic broker that the component creates its ActiveMQConnectionFactory with, such as tcp://localhost:61616, ssl://host:61617 or failover:(tcp://host1:61616,tcp://host2:61616). Options of the connection factory can be added to the query with the jms. prefix, for example jms.prefetchPolicy.all=10. When not set, the default of the ActiveMQ client is used: failover://tcp://localhost:61616, where the host and port come from the JVM system properties AMQ\_HOST and AMQ\_PORT (or org.apache.activemq.AMQ\_HOST and org.apache.activemq.AMQ\_PORT), and the whole tcp URL from BROKER\_BIND\_URL (or org.apache.activemq.BROKER\_BIND\_URL). When you set a connectionFactory, the component does not create one, and this URL is set only on an ActiveMQConnectionFactory that is set directly or inside a Spring CachingConnectionFactory or DelegatingConnectionFactory. |  | String |
| **clientId** (common) | Sets the JMS client ID to use. Note that this value, if specified, must be unique and can only be used by a single JMS connection instance. It is typically only required for durable topic subscriptions with JMS 1.1. |  | String |
| **connectionFactory** (common) | The jakarta.jms.ConnectionFactory that the consumers and producers create their JMS connections with. When none is configured, the component uses the single ConnectionFactory found in the registry (see allowAutoWiredConnectionFactory). |  | ConnectionFactory |
| **disableReplyTo** (common) | Whether to disable request/reply. A consumer then ignores the JMSReplyTo of the received messages and sends no reply, for example when another part of the application sends the reply, or when Camel routes the messages from one message broker to another. A producer sends the messages as InOnly and without JMSReplyTo, also when the exchange is InOut. | false | boolean |
| **durableSubscriptionName** (common) | The name of a durable topic subscription. Setting it makes the subscription durable, as subscriptionDurable together with subscriptionName does (subscriptionName takes precedence for the name). A durable subscription that is not shared also requires the clientId option. |  | String |
| **embedded** (common) | Whether to connect to an embedded, in-memory and non-persistent ActiveMQ Classic broker, for development and testing. When true, brokerURL is set to vm://localhost?broker.persistent=false: the vm transport of the ActiveMQ client starts a broker named localhost in the JVM on the first connection. This needs the org.apache.activemq:activemq-broker JAR on the classpath. Setting it to false does not change brokerURL. | false | boolean |
| **jmsMessageType** (common) | 
The JMS message type (Bytes, Map, Object, Stream or Text) of the messages that the producer sends (also the requests of request/reply) and of the replies that the consumer sends, instead of the type that Camel chooses from the message body. The CamelJmsMessageType header overrides it. Not used when receiving, as a received message keeps the type that its sender chose. Object requires objectMessageEnabled.

Enum values:

-   Bytes
    
-   Map
    
-   Object
    
-   Stream
    
-   Text
    





 |  | JmsMessageType |
| **replyTo** (common) | The reply destination. A producer doing request/reply over JMS sets it as JMSReplyTo of the request and receives the replies from it (see replyToType); without it, a temporary queue is used. A consumer sends its replies to it, instead of to the JMSReplyTo of the received message. |  | String |
| **testConnectionOnStartup** (common) | Whether the consumers and producers create (and close) a JMS connection when they start, so that Camel fails to start, with an exception, when the JMS broker cannot be reached, instead of starting with failed connections. | false | boolean |
| **usePooledConnection** (common) | Whether the ActiveMQConnectionFactory that the component creates is wrapped in a pooled-jms JmsPoolConnectionFactory, which keeps JMS connections and sessions open and reuses them. Each endpoint gets its own pool, with the defaults of pooled-jms. This needs the org.messaginghub:pooled-jms JAR on the classpath, otherwise creating the connection factory fails. When false, and useSingleConnection is false, the plain ActiveMQConnectionFactory is used, and the Spring JmsTemplate of a producer opens and closes a connection, session and producer for every message it sends. useSingleConnection takes precedence over this option. Not used when a connectionFactory is set. | true | boolean |
| **useSingleConnection** (common) | Whether the ActiveMQConnectionFactory that the component creates is wrapped in a Spring SingleConnectionFactory, so that each endpoint uses one shared JMS connection that stays open, and opens a new session and producer for every message it sends. Takes precedence over usePooledConnection. It cannot be combined with clientId: the shared connection refuses to set a client ID. Not used when a connectionFactory is set. | false | boolean |
| **acknowledgementModeName** (consumer) | 

The JMS acknowledgement mode of the sessions of the consumer: AUTO\_ACKNOWLEDGE, CLIENT\_ACKNOWLEDGE, DUPS\_OK\_ACKNOWLEDGE or SESSION\_TRANSACTED. Not used when transacted is enabled, as the sessions are then transacted. With the DefaultMessageListenerContainer, AUTO\_ACKNOWLEDGE acknowledges a message when it is received, before the route processes it, so a failed message is not redelivered. CLIENT\_ACKNOWLEDGE acknowledges it after it has been processed successfully, and transacted also redelivers it when the processing fails.

Enum values:

-   SESSION\_TRANSACTED
    
-   CLIENT\_ACKNOWLEDGE
    
-   AUTO\_ACKNOWLEDGE
    
-   DUPS\_OK\_ACKNOWLEDGE
    





 | AUTO\_ACKNOWLEDGE | String |
| **artemisConsumerPriority** (consumer) | The consumer priority of the consumer on an Apache ActiveMQ Artemis broker, which Camel adds to the destination name as the consumer-priority parameter (0, the default, adds none). The broker delivers the messages to the consumers of the highest priority (round-robin between those of the same priority), and to consumers of a lower priority only when those have no credit or do not accept the message, for example because of their selector. |  | int |
| **asyncConsumer** (consumer) | Whether the JmsConsumer processes the Exchange asynchronously. If enabled, then the JmsConsumer may pick up the next message from the JMS queue, while the previous message is being processed asynchronously (by the Asynchronous Routing Engine). This means that messages may be processed not 100% strictly in order. If disabled (as default), then the Exchange is fully processed before the JmsConsumer will pick up the next message from the JMS queue. Note if transacted has been enabled, then asyncConsumer=true does not run asynchronously, as transaction must be executed synchronously. | false | boolean |
| **autoStartup** (consumer) | Whether the consumer starts its listener container, and so receives messages, when the consumer starts. When disabled, the listener container is started when the consumer is resumed. | true | boolean |
| **cacheLevel** (consumer) | The cache level of the JMS resources of the DefaultMessageListenerContainer of the consumer, by number: 0 (CACHE\_NONE), 1 (CACHE\_CONNECTION), 2 (CACHE\_SESSION), 3 (CACHE\_CONSUMER) or 4 (CACHE\_AUTO). Takes precedence over cacheLevelName, which describes the levels. |  | int |
| **cacheLevelName** (consumer) | 

The cache level of the JMS resources (connection, session and consumer) that the DefaultMessageListenerContainer of the consumer keeps between receives: CACHE\_NONE, CACHE\_CONNECTION, CACHE\_SESSION, CACHE\_CONSUMER or CACHE\_AUTO. CACHE\_AUTO uses CACHE\_NONE when there is a transaction manager (including the JmsTransactionManager that Camel creates when transacted is enabled), and CACHE\_CONSUMER otherwise. Not used by the SimpleMessageListenerContainer. See also cacheLevel.

Enum values:

-   CACHE\_AUTO
    
-   CACHE\_CONNECTION
    
-   CACHE\_CONSUMER
    
-   CACHE\_NONE
    
-   CACHE\_SESSION
    





 | CACHE\_AUTO | String |
| **concurrentConsumers** (consumer) | The number of concurrent consumers that consume from the destination: the minimum number with the DefaultMessageListenerContainer, which scales up to maxConcurrentConsumers. The SimpleMessageListenerContainer uses a fixed number, which is maxConcurrentConsumers when that is set. Not used by the reply consumer of request/reply over JMS (see replyToConcurrentConsumers). On a topic, each consumer has its own subscription and receives every message, unless subscriptionShared is enabled. | 1 | int |
| **maxConcurrentConsumers** (consumer) | The maximum number of concurrent consumers that consume from the destination: the DefaultMessageListenerContainer scales between concurrentConsumers and this number (see also maxMessagesPerTask, idleTaskExecutionLimit and idleConsumerLimit), and the SimpleMessageListenerContainer uses this fixed number of consumers. Must not be lower than concurrentConsumers. Not used by the reply consumer of request/reply over JMS (see replyToMaxConcurrentConsumers). On a topic, each consumer has its own subscription and receives every message, unless subscriptionShared is enabled. |  | int |
| **replyToDeliveryPersistent** (consumer) | Whether the consumer sends its replies of request/reply with persistent delivery (PERSISTENT) or not (NON\_PERSISTENT). Takes effect only when the QoS options of the endpoint of the consumer are used (see explicitQosEnabled), not with preserveMessageQos. | true | boolean |
| **selector** (consumer) | The JMS message selector (an SQL-92 conditional expression on the JMS headers and properties of the messages, such as color = 'red') that the consumer uses to receive only the matching messages. |  | String |
| **subscriptionDurable** (consumer) | Whether the topic subscription is durable, so the JMS broker keeps its messages while the consumer is not connected. Its name is set with subscriptionName. Only for topics: Spring JMS switches the listener container to the publish-subscribe domain when it is enabled. A durable subscription that is not shared also requires the clientId option. | false | boolean |
| **subscriptionName** (consumer) | The name of the shared or durable topic subscription to create. It must be unique within the JMS client id of the connection. Defaults to the class name of the message listener (org.apache.camel.component.jms.EndpointMessageListener). A subscription that is not shared allows only one concurrent consumer. |  | String |
| **subscriptionShared** (consumer) | Whether the topic subscription is shared (JMS 2.0), so its consumers (the concurrent consumers, and those of other connections that use the same subscriptionName) share its messages, instead of each receiving every message. Can be combined with subscriptionDurable. Only for topics: Spring JMS switches the listener container to the publish-subscribe domain when it is enabled. Requires a JMS 2.0 message broker. | false | boolean |
| **acceptMessagesWhileStopping** (consumer (advanced)) | Specifies whether the consumer accepts messages while it is stopping. You may consider enabling this option if you start and stop JMS routes at runtime, while there are still messages enqueued in the queue. If this option is false, and you stop the JMS route, then messages may be rejected. In this case, the JMS broker would have to attempt redeliveries, which yet again may be rejected, and eventually the message may be moved to a dead letter queue on the JMS broker. To avoid this, it’s recommended to enable this option. | false | boolean |
| **allowReplyManagerQuickStop** (consumer (advanced)) | Whether the DefaultMessageListenerContainer of the reply consumer of request/reply over JMS stops receiving right away when the CamelContext is stopping and acceptMessagesWhileStopping is disabled, as the regular JMS consumers do. Disabled by default, so the reply consumer keeps receiving replies while the CamelContext is stopping. | false | boolean |
| **consumerType** (consumer (advanced)) | 

The consumer type to use, which can be one of: Simple, Default, or Custom. The consumer type determines which Spring JMS listener to use. Default will use org.springframework.jms.listener.DefaultMessageListenerContainer, Simple will use org.springframework.jms.listener.SimpleMessageListenerContainer. When Custom is specified, the MessageListenerContainerFactory defined by the messageListenerContainerFactory option will determine what org.springframework.jms.listener.AbstractMessageListenerContainer to use.

Enum values:

-   Simple
    
-   Default
    
-   Custom
    





 | Default | ConsumerType |
| **defaultTaskExecutorType** (consumer (advanced)) | 

Specifies what default TaskExecutor type to use in the DefaultMessageListenerContainer, for both consumer endpoints and the ReplyTo consumer of producer endpoints. Possible values: SimpleAsync (uses Spring’s SimpleAsyncTaskExecutor) or ThreadPool (uses Spring’s ThreadPoolTaskExecutor with optimal values - cached threadpool-like). If not set, it defaults to the previous behavior, which uses a cached thread pool for consumer endpoints and SimpleAsync for reply consumers. The use of ThreadPool is recommended to reduce thread trash in elastic configurations with dynamically increasing and decreasing concurrent consumers.

Enum values:

-   ThreadPool
    
-   SimpleAsync
    





 |  | DefaultTaskExecutorType |
| **eagerLoadingOfProperties** (consumer (advanced)) | Whether the consumer reads the body and the properties of a JMS message as soon as it receives it, instead of when the route uses them. This is generally less efficient, but catches problems of the JMS provider with the message early. See also eagerPoisonBody. | false | boolean |
| **eagerPoisonBody** (consumer (advanced)) | The text that replaces the message body when eagerLoadingOfProperties is enabled and the body or the properties of the JMS message cannot be read (a poison message), so that an onException or a dead letter channel can process the message; the cause is stored as the exception of the exchange, which is not redelivered. It can be a simple language expression. Set it to false to turn this off. | Poison JMS message payload: ${exception.message} | String |
| **exposeListenerSession** (consumer (advanced)) | Whether the listener container exposes the JMS session of the consumer to the Spring JmsTemplate calls on the same thread, so a producer in the route that uses the same connection factory reuses that session (and its local transaction). Disable it to use a new session of the same connection instead, which some JMS providers need. A session of a transaction manager is always exposed. | true | boolean |
| **replyToConsumerType** (consumer (advanced)) | 

The consumer type of the reply consumer (when doing request/reply), which can be one of: Simple, Default, or Custom. The consumer type determines which Spring JMS listener to use. Default will use org.springframework.jms.listener.DefaultMessageListenerContainer. Simple will use org.springframework.jms.listener.SimpleMessageListenerContainer. When Custom is specified, the MessageListenerContainerFactory defined by the messageListenerContainerFactory option will determine what org.springframework.jms.listener.AbstractMessageListenerContainer to use.

Enum values:

-   Simple
    
-   Default
    
-   Custom
    





 | Default | ConsumerType |
| **replyToSameDestinationAllowed** (consumer (advanced)) | Whether the consumer may send a reply to the destination it consumes from. Disabled by default, to prevent an endless loop of consuming and sending back the same message to itself. | false | boolean |
| **taskExecutor** (consumer (advanced)) | A custom Spring TaskExecutor that the listener container of the consumer (and of the reply consumer of request/reply) runs its consumers with. When not set, see defaultTaskExecutorType. |  | TaskExecutor |
| **deliveryDelay** (producer) | The delivery delay in milliseconds of the messages sent: the JMS broker delivers a message no earlier than this delay after it was sent. The default -1 sets none. Requires a JMS 2.0 message broker. | \-1 | long |
| **deliveryMode** (producer) | 

The JMS delivery mode of the messages sent: 1 (NON\_PERSISTENT) or 2 (PERSISTENT), as defined by jakarta.jms.DeliveryMode. Takes precedence over deliveryPersistent. Setting it enables explicitQosEnabled, unless that is configured.

Enum values:

-   1
    
-   2
    





 |  | Integer |
| **deliveryPersistent** (producer) | Whether the messages are sent with persistent delivery (PERSISTENT) or not (NON\_PERSISTENT). Not used when deliveryMode is set. Setting it enables explicitQosEnabled, unless that is configured. | true | boolean |
| **explicitQosEnabled** (producer) | Whether the producer sends the messages with the deliveryMode (or deliveryPersistent), priority and timeToLive options of the endpoint (the explicitQosEnabled of Spring’s JmsTemplate); otherwise the defaults of the JMS provider apply. It is enabled automatically when one of these options is set, unless explicitQosEnabled is configured, and always for the requests of request/reply over JMS. In contrast, preserveMessageQos takes the values from the message headers. Also keeps the JMSReplyTo of a message sent as InOnly. | false | Boolean |
| **formatDateHeadersToIso8601** (producer) | Whether the java.util.Date headers are sent as JMS string properties in the ISO 8601 format (in UTC), instead of the format of Date.toString(). | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **preserveMessageQos** (producer) | Whether the producer sends each message with the QoS values of the message instead of those of the endpoint: the JMSPriority, JMSDeliveryMode and JMSExpiration headers, of which you can set all or only some. JMSExpiration is the time in milliseconds at which the message expires, which is turned into the time to live. Without a JMSExpiration header the timeToLive of the endpoint (or the requestTimeout of request/reply) is used. Without a JMSDeliveryMode or JMSPriority header the values of the JMS message are used: PERSISTENT and the default priority of the JMS provider, or those of a received JMS message that is sent on. Also keeps the JMSReplyTo of a message sent as InOnly. In contrast, explicitQosEnabled uses the options of the endpoint. | false | boolean |
| **priority** (producer) | 

The JMS priority of the messages sent, from 0 (lowest) to 9 (highest). Setting it enables explicitQosEnabled, unless that is configured.

Enum values:

-   0
    
-   1
    
-   2
    
-   3
    
-   4
    
-   5
    
-   6
    
-   7
    
-   8
    
-   9
    





 | 4 | int |
| **replyToConcurrentConsumers** (producer) | The number of concurrent consumers of the reply consumer of request/reply over JMS: the minimum number with the DefaultMessageListenerContainer, which scales up to replyToMaxConcurrentConsumers. | 1 | int |
| **replyToMaxConcurrentConsumers** (producer) | The maximum number of concurrent consumers of the reply consumer of request/reply over JMS: the DefaultMessageListenerContainer scales between replyToConcurrentConsumers and this number. Not used with replyToConsumerType Simple. |  | int |
| **replyToOnTimeoutMaxConcurrentConsumers** (producer) | The maximum number of threads of the thread pool that continues routing the exchanges whose reply of request/reply over JMS did not arrive within requestTimeout. Must be at least 1. | 1 | int |
| **replyToOverride** (producer) | The destination to set as JMSReplyTo of the messages sent, instead of the reply queue (replyTo, or the temporary queue) that the producer receives the replies from. Useful when a remote system receives the message, and the reply reaches the reply queue of the producer in another way. |  | String |
| **replyToType** (producer) | 

The kind of reply queue of request/reply over JMS: Temporary (a temporary queue of the producer, the default without replyTo, and not allowed with replyTo), Shared (the replyTo queue, which others may use as well, so the reply consumer selects its replies with a JMS message selector; the default with replyTo, and slower than the others) or Exclusive (the replyTo queue, which only this producer uses, so no selector is needed). See the documentation about the implications in a clustered environment.

Enum values:

-   Temporary
    
-   Shared
    
-   Exclusive
    





 |  | ReplyToType |
| **requestTimeout** (producer) | The time in milliseconds that the producer waits for the reply with request/reply over JMS (InOut). The CamelJmsRequestTimeout header overrides it for a message. Also used as the time to live of the request, unless timeToLive is set or disableTimeToLive is enabled. See also requestTimeoutCheckerInterval. | 20000 | long |
| **timeToLive** (producer) | The time to live in milliseconds of the messages sent, after which the JMS broker discards them. The default -1 sets none, so the messages do not expire, except the requests of request/reply over JMS, which use requestTimeout instead (see disableTimeToLive). Setting it enables explicitQosEnabled, unless that is configured. | \-1 | long |
| **allowAdditionalHeaders** (producer (advanced)) | This option is used to allow additional headers which may have values that are invalid according to JMS specification. For example, some message systems, such as WMQ, do this with header names using prefix JMS\_IBM\_MQMD\_ containing values with byte array or other invalid types. You can specify multiple header names separated by comma, and use \* as suffix for wildcard matching. |  | String |
| **allowNullBody** (producer (advanced)) | Whether to allow sending messages without a body. If this option is false and the message body is null, then a JMSException is thrown. | true | boolean |
| **alwaysCopyMessage** (producer (advanced)) | Whether the producer always creates a new JMS message from the Camel message, instead of sending a received JMS message as it is (when the route did not change it). Camel enables it when replyToDestinationSelectorName is set. | false | boolean |
| **correlationProperty** (producer (advanced)) | The name of the JMS property that request/reply over JMS (InOut) correlates the request and the reply with, instead of JMSCorrelationID. The producer generates its value, unless the message has a header with that name, and the reply must carry it. JMSCorrelationID is then not used, nor set by Camel. |  | String |
| **disableTimeToLive** (producer (advanced)) | Whether to send the messages without a time to live, so they do not expire, also when timeToLive is set. By default request/reply over JMS sends the request with requestTimeout as time to live, which requires the clocks of the sending and the receiving systems to be in sync; enable this option to avoid that. | false | boolean |
| **forceSendOriginalMessage** (producer (advanced)) | When using mapJmsMessage=false Camel will create a new JMS message to send to a new JMS destination if you touch the headers (get or set) during the route. Set this option to true to force Camel to send the original JMS message that was received. | false | boolean |
| **includeSentJMSMessageID** (producer (advanced)) | Whether the producer sets the JMSMessageID header to the JMSMessageID that the JMS provider assigned to the message sent. Only for messages sent as InOnly (fire and forget). | false | boolean |
| **replyCorrelationProperty** (producer (advanced)) | The name of the JMS property of the reply that holds the correlation id, for a Shared reply queue without replyToDestinationSelectorName: the JMS message selector of the reply consumer then matches this property instead of JMSCorrelationID. In contrast, correlationProperty names the property of the request, and does not change the selector. |  | String |
| **replyToCacheLevelName** (producer (advanced)) | 

The cache level of the DefaultMessageListenerContainer of the reply consumer of request/reply over JMS. By default Camel uses CACHE\_CONSUMER for a temporary or Exclusive reply queue, and for a Shared reply queue with replyToDestinationSelectorName, and CACHE\_SESSION for a Shared reply queue without it (whose message selector changes with the requests). Some JMS brokers, such as IBM WebSphere, may require CACHE\_NONE, which is not allowed with temporary reply queues.

Enum values:

-   CACHE\_AUTO
    
-   CACHE\_CONNECTION
    
-   CACHE\_CONSUMER
    
-   CACHE\_NONE
    
-   CACHE\_SESSION
    





 |  | String |
| **replyToDestinationSelectorName** (producer (advanced)) | The name of a JMS property that the producer sets on each request to a value unique to the producer, and that its reply consumer selects the replies on (a fixed JMS message selector), so the producer receives only its own replies from a Shared reply queue. The reply must carry the property with the same value. Enables alwaysCopyMessage. |  | String |
| **streamMessageTypeEnabled** (producer (advanced)) | Sets whether StreamMessage type is enabled or not. Message payloads of streaming kind such as files, InputStream, and others, will either be sent as BytesMessage or StreamMessage. This option controls which kind will be used. By default, BytesMessage is used which enforces the entire message payload to be read into memory. By enabling this option, the message payload is read into memory in chunks, and each chunk is then written to the StreamMessage until no more data. | false | boolean |
| **allowAutoWiredConnectionFactory** (advanced) | Whether to auto-discover ConnectionFactory from the registry, if no connection factory has been configured. If only one instance of ConnectionFactory is found then it will be used. This is enabled by default. | true | boolean |
| **allowAutoWiredDestinationResolver** (advanced) | Whether to auto-discover a DestinationResolver (and a TemporaryQueueResolver) from the registry, if none has been configured. If only one instance is found then it will be used. This is enabled by default. | true | boolean |
| **allowSerializedHeaders** (advanced) | Whether transferExchange also sends the headers (and exchange properties and variables) whose values are other serializable objects; otherwise only the values of the types String, Number, Character, Boolean and Date are sent, and the others are left out and logged at WARN level. Applies only when transferExchange is enabled. | false | boolean |
| **artemisStreamingEnabled** (advanced) | Whether to use the large message streaming of Apache ActiveMQ Artemis: the producer streams the body into a BytesMessage (instead of a StreamMessage) with the JMS\_AMQ\_InputStream property, and the consumer streams a large BytesMessage into a stream cache with the JMS\_AMQ\_SaveStream property, instead of reading the whole body into memory. Only enable it with Apache ActiveMQ Artemis. | false | boolean |
| **asyncStartListener** (advanced) | Whether to start up the JmsConsumer message listener asynchronously, when starting a route. For example, if a JmsConsumer cannot get a connection to a remote JMS broker, then it may block while retrying and/or failover. This will cause Camel to block while starting routes. By setting this option to true, you will let routes start up, while the JmsConsumer connects to the JMS broker using a dedicated thread in asynchronous mode. If this option is used, then beware that if the connection could not be established, then an exception is logged at WARN level, and the consumer will not be able to receive messages; You can then restart the route to retry. | false | boolean |
| **asyncStopListener** (advanced) | Whether to stop the JmsConsumer message listener asynchronously, when stopping a route. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **browseLimit** (advanced) | The maximum number of messages that browsing the queue of the endpoint (with a JMS QueueBrowser) reads into memory and returns. Use 0 for unlimited. | 100 | int |
| **configuration** (advanced) | To use a shared JMS configuration. |  | JmsConfiguration |
| **destinationResolver** (advanced) | A pluggable org.springframework.jms.support.destination.DestinationResolver that allows you to use your own resolver (for example, to look up the real destination in a JNDI registry). |  | DestinationResolver |
| **errorHandler** (advanced) | A Spring org.springframework.util.ErrorHandler that the listener container invokes for the uncaught exceptions thrown while processing a message, such as a failed exchange that the route did not handle. When not set, Camel logs these exceptions at the level of errorHandlerLoggingLevel, with a stack trace unless errorHandlerLogStackTrace is disabled. |  | ErrorHandler |
| **exceptionListener** (advanced) | A jakarta.jms.ExceptionListener that the listener container of the consumer (and of the reply consumer of request/reply) notifies of the JMSExceptions it gets, such as when it cannot connect to the JMS broker. |  | ExceptionListener |
| **idleConsumerLimit** (advanced) | The maximum number of consumers of the DefaultMessageListenerContainer that may be idle at any time: a new consumer is only scheduled when fewer consumers are idle. Raising it scales up faster. Also used by the reply consumer of request/reply. | 1 | int |
| **idleReceivesPerTaskLimit** (advanced) | The number of consecutive receives without a message after which a consumer task of the DefaultMessageListenerContainer is marked idle and released. Each receive waits up to receiveTimeout. Also used by the reply consumer of request/reply. Unlike maxMessagesPerTask, which releases a task after a number of receives whether they got a message or not, this option releases the task only once there are no more messages. idleTaskExecutionLimit then decides after how many idle executions the consumer is shut down. On its own it applies only to the surplus consumers above concurrentConsumers. For example, with receiveTimeout 1000 and idleReceivesPerTaskLimit 60, a task is released after 60 seconds without messages. When not set, Spring JMS uses 10 for the surplus consumers, unless the task executor prefers short-lived tasks. |  | int |
| **idleTaskExecutionLimit** (advanced) | The number of consecutive executions without a message after which a consumer task of the DefaultMessageListenerContainer shuts down when the container scales dynamically (see maxConcurrentConsumers); the concurrentConsumers consumers are kept. Also used by the reply consumer of request/reply. Raise it if the consumers scale up and down too often. | 1 | int |
| **includeAllJMSXProperties** (advanced) | Whether the JMSX headers defined by the JMS specification that the JMS provider sets (JMSXUserID, JMSXAppID, JMSXDeliveryCount, JMSXProducerTXID, JMSXConsumerTXID, JMSXRcvTimestamp and JMSXState) are also sent as JMS properties when sending a message; by default they are left out. Not used with a custom headerFilterStrategy. | false | boolean |
| **includeCorrelationIDAsBytes** (advanced) | Whether a received JMS message gets the JMSCorrelationIDAsBytes header, holding its JMSCorrelationID as a byte array. | true | boolean |
| **jmsKeyFormatStrategy** (advanced) | 

The strategy that encodes the names of the Camel headers into valid JMS property names when sending, and decodes them back when receiving: default replaces a dot with _DOT_ and a hyphen with _HYPHEN_, and passthrough keeps the names as they are (for JMS brokers that accept such names). You can also refer to your own implementation of org.apache.camel.component.jms.JmsKeyFormatStrategy with the # notation.

Enum values:

-   default
    
-   passthrough
    





 |  | JmsKeyFormatStrategy |
| **mapJmsMessage** (advanced) | Whether the body of a received JMS message is mapped to a Java type: a TextMessage to String, a BytesMessage to byte\[\], a MapMessage to Map, a StreamMessage to InputStream and an ObjectMessage to its object (see objectMessageEnabled). When disabled, the body is the jakarta.jms.Message itself. Not used when messageConverter is set. | true | boolean |
| **maxMessagesPerTask** (advanced) | The maximum number of receive attempts (including those that time out without a message, see receiveTimeout) that a consumer task of the DefaultMessageListenerContainer makes before it is released and scheduled again; also used by the reply consumer of request/reply. With a range of concurrent consumers (maxConcurrentConsumers higher than concurrentConsumers), a value such as 100 controls how fast the surplus consumers shrink when less work is required. The default -1 leaves it to Spring JMS: unlimited, or 10 when the task executor prefers short-lived tasks (such as with defaultTaskExecutorType ThreadPool). | \-1 | int |
| **messageConverter** (advanced) | A custom Spring org.springframework.jms.support.converter.MessageConverter that converts the message body to a jakarta.jms.Message when sending, and a received jakarta.jms.Message to the message body. It replaces the body mapping of Camel (mapJmsMessage and jmsMessageType); the headers are still mapped by Camel. |  | MessageConverter |
| **messageCreatedStrategy** (advanced) | A MessageCreatedStrategy that Camel invokes each time it creates a jakarta.jms.Message to send, so the message can be customized. |  | MessageCreatedStrategy |
| **messageIdEnabled** (advanced) | When sending, specifies whether message IDs should be added. This is just a hint to the JMS broker. If the JMS provider accepts this hint, these messages must have the message ID set to null; if the provider ignores the hint, the message ID must be set to its normal unique value. | true | boolean |
| **messageListenerContainerFactory** (advanced) | The MessageListenerContainerFactory that creates the org.springframework.jms.listener.AbstractMessageListenerContainer of the consumer (and of the reply consumer when replyToConsumerType is Custom). Setting it sets consumerType to Custom. |  | MessageListenerContainerFactory |
| **messageTimestampEnabled** (advanced) | Specifies whether timestamps should be enabled by default on sending messages. This is just a hint to the JMS broker. If the JMS provider accepts this hint, these messages must have the timestamp set to zero; if the provider ignores the hint, the timestamp must be set to its normal value. | true | boolean |
| **objectMessageEnabled** (advanced) | Whether to enable sending and receiving JMS ObjectMessage. By default this is disabled because Java object serialization is a known source of security vulnerabilities. Enable this option only if you trust the source of the messages and need to send or receive Java serialized objects via JMS. When disabled, Camel will refuse to create or read JMS ObjectMessage instances. Options that rely on ObjectMessage internally (such as transferExchange and transferException) require this option to be enabled. | false | boolean |
| **pubSubNoLocal** (advanced) | Specifies whether to inhibit the delivery of messages published by its own connection. | false | boolean |
| **queueBrowseStrategy** (advanced) | To use a custom QueueBrowseStrategy when browsing queues. |  | QueueBrowseStrategy |
| **receiveTimeout** (advanced) | The time in milliseconds that a consumer of the DefaultMessageListenerContainer (also of the reply consumer of request/reply) waits for a message in each receive call. 0 waits without a timeout, which prevents the consumer from stopping cleanly. With a transaction manager it must be shorter than the transaction timeout. Not used by the SimpleMessageListenerContainer. | 1000 | long |
| **recoveryInterval** (advanced) | The interval in milliseconds between the attempts of the DefaultMessageListenerContainer of the consumer (and of the reply consumer of request/reply) to recover, such as to connect again after the connection to the JMS broker failed. | 5000 | long |
| **requestTimeoutCheckerInterval** (advanced) | Configures how often Camel should check for timed out Exchanges when doing request/reply over JMS. By default, Camel checks once per second. But if you must react faster when a timeout occurs, then you can lower this interval to check more frequently. The timeout is determined by the option requestTimeout. | 1000 | long |
| **serviceLocationEnabled** (advanced) | Whether to detect the network address location of the JMS broker on startup. This information is gathered via reflection on the ConnectionFactory, and is vendor specific. This option can be used to turn this off. | true | boolean |
| **synchronous** (advanced) | Whether to process strictly synchronously: the consumer processes each message in the thread that received it (also when asyncConsumer is enabled), and the producer blocks the calling thread until request/reply over JMS has received its reply. | false | boolean |
| **temporaryQueueResolver** (advanced) | A pluggable TemporaryQueueResolver that allows you to use your own resolver for creating temporary queues (some messaging systems has special requirements for creating temporary queues). |  | TemporaryQueueResolver |
| **transferException** (advanced) | Whether the consumer of request/reply (InOut) sends the exception of a failed exchange back as the reply, in a jakarta.jms.ObjectMessage, and the producer rethrows it; the exception may be wrapped, such as in org.apache.camel.RuntimeCamelException. This allows you to use Camel JMS as a bridge in your routing, for example with persistent queues for robust routing. Takes precedence over transferExchange. Must be enabled on both the producer and the consumer, requires objectMessageEnabled, and the exception must be serializable. Use it with caution: Java serialization couples the producers and the consumers to compatible classes. | false | boolean |
| **transferExchange** (advanced) | Whether to send the exchange instead of only the body and headers: the in and out body and headers, the exchange properties and variables, and the exception, as a Java serialized jakarta.jms.ObjectMessage. Values that are not serializable are left out and logged at WARN level. Must be enabled on both the producer and the consumer, and requires objectMessageEnabled. Use it with caution: Java serialization couples the producers and the consumers to compatible Camel versions. | false | boolean |
| **trustAllPackages** (advanced) | Whether the ActiveMQConnectionFactory that the component creates deserializes the body of a JMS ObjectMessage of any class (trustAllPackages of the ActiveMQ client). When false, the client deserializes only primitive and basic java.lang types and classes of the trusted packages (org.apache.activemq, org.fusesource.hawtbuf and com.thoughtworks.xstream.mapper by default, or the list in the JVM system property org.apache.activemq.SERIALIZABLE\_PACKAGES), and fails on other classes. Java deserialization of untrusted data can run code, so enable this only when you trust every sender. Camel reads an ObjectMessage only with objectMessageEnabled. Not used when a connectionFactory is set. | false | boolean |
| **useMessageIDAsCorrelationID** (advanced) | Whether request/reply over JMS correlates the reply with the JMSMessageID of the request, instead of a JMSCorrelationID that the producer sets: the replier must set the JMSCorrelationID of the reply to the JMSMessageID of the request, which a consumer does when this option is enabled. | false | boolean |
| **waitForProvisionCorrelationToBeUpdatedCounter** (advanced) | The number of times to wait (each for waitForProvisionCorrelationToBeUpdatedThreadSleepingTime) for the provisional correlation id to be updated to the JMSMessageID of the request, when a reply arrives before that, with request/reply over JMS and useMessageIDAsCorrelationID enabled. | 50 | int |
| **waitForProvisionCorrelationToBeUpdatedThreadSleepingTime** (advanced) | The interval in milliseconds between the attempts of waitForProvisionCorrelationToBeUpdatedCounter. | 100 | long |
| **waitForTemporaryReplyToToBeUpdatedCounter** (advanced) | The number of times to wait (each for waitForTemporaryReplyToToBeUpdatedThreadSleepingTime) for the reply queue of request/reply over JMS (the temporary queue, or the replyTo queue) to be ready, before sending a request. | 200 | int |
| **waitForTemporaryReplyToToBeUpdatedThreadSleepingTime** (advanced) | The interval in milliseconds between the attempts of waitForTemporaryReplyToToBeUpdatedCounter. | 100 | long |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **errorHandlerLoggingLevel** (logging) | 

The logging level at which the default errorHandler (used when no errorHandler is set) logs the uncaught exceptions thrown while processing a message.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | WARN | LoggingLevel |
| **errorHandlerLogStackTrace** (logging) | Whether the default errorHandler (used when no errorHandler is set) logs the stack trace of the uncaught exceptions thrown while processing a message. | true | boolean |
| **deserializationFilter** (security) | Sets an ObjectInputFilter pattern (jdk.serialFilter syntax) applied as a defense-in-depth check on the class of the body returned by jakarta.jms.ObjectMessage.getObject(). The pattern is evaluated after the JMS provider has deserialized the payload, so this option alone does not prevent gadget-chain execution that happens inside the provider’s ObjectInputStream; to block such attacks, also configure the JMS provider’s own deserialization filter and/or the JVM-wide -Djdk.serialFilter. When this option is not set and no JVM-wide filter is configured, a conservative default filter denying java.net. **and otherwise allowing java.**, javax. **and org.apache.camel.** is applied. |  | String |
| **password** (security) | Password to use with the ConnectionFactory. You can also configure username/password directly on the ConnectionFactory. See username for the connection factories that do not support it. |  | String |
| **username** (security) | Username to use with the ConnectionFactory. You can also configure username/password directly on the ConnectionFactory. Cannot be used when the connectionFactory that you set, or that is autowired, is a Spring SingleConnectionFactory or CachingConnectionFactory: set the credentials on its target connection factory instead. |  | String |
| **transacted** (transaction) | Whether to use transacted JMS sessions: the consumer receives and processes each message in a transaction, which is rolled back when the processing fails, so that the JMS broker redelivers the message (see also transactionManager and lazyCreateTransactionManager), and the producer sends in a transacted session. The consumer then processes the messages synchronously. Not used by the producer of request/reply over JMS (see transactedInOut). | false | boolean |
| **transactedInOut** (transaction) | Whether the producer sends the requests of request/reply over JMS (InOut) in a transacted session (the sessionTransacted of Spring’s JmsTemplate): outside a transaction a short local JMS transaction, and within a Spring managed transaction (other than XA) a local JMS transaction that commits right after it. The reply consumer is never transacted. | false | boolean |
| **lazyCreateTransactionManager** (transaction (advanced)) | Whether Camel creates a JmsTransactionManager for the consumer when transacted is enabled and no transactionManager is set. When disabled, the consumer uses locally transacted JMS sessions without a transaction manager. | true | boolean |
| **transactionManager** (transaction (advanced)) | The Spring PlatformTransactionManager (such as a JmsTransactionManager or JtaTransactionManager) that the DefaultMessageListenerContainer of the consumer runs the receive and the processing of each message in. When not set and transacted is enabled, Camel creates a JmsTransactionManager (see lazyCreateTransactionManager). |  | PlatformTransactionManager |
| **transactionName** (transaction (advanced)) | The name of the transactions of the consumer. Defaults to the name of the consumer thread, which includes the destination. Only used with a transaction manager and the DefaultMessageListenerContainer. |  | String |
| **transactionTimeout** (transaction (advanced)) | The timeout in seconds of the transactions of the consumer. The default -1 uses the default timeout of the transaction manager. Only used with a transaction manager and the DefaultMessageListenerContainer. | \-1 | int |

## Message Headers

The ActiveMQ 6.x component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelJmsDestination** (producer) Constant: [`JMS_DESTINATION`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_DESTINATION) | The destination to send the message to, instead of the destination of the endpoint. Takes precedence over CamelJmsDestinationName. The producer removes the header. |  | Destination |
| **CamelJmsDestinationName** (producer) Constant: [`JMS_DESTINATION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_DESTINATION_NAME) | The name of the queue or topic to send the message to, instead of the destination of the endpoint. The producer removes the header. |  | String |
| **CamelJMSDestinationProduced** (common) Constant: [`JMS_DESTINATION_NAME_PRODUCED`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_DESTINATION_NAME_PRODUCED) | The name of the queue or topic the message was sent to. |  | String |
| **JMSXGroupID** (common) Constant: [`JMS_X_GROUP_ID`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_X_GROUP_ID) | The JMSXGroupID property of the message: the identity of the message group it is part of. |  | String |
| **JMSMessageID** (common) Constant: [`JMS_HEADER_MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_MESSAGE_ID) | The JMSMessageID of the message: a unique id that the JMS provider assigns when the message is sent. |  | String |
| **JMSCorrelationID** (common) Constant: [`JMS_HEADER_CORRELATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_CORRELATION_ID) | The JMSCorrelationID of the message, which links it with another message, such as a reply with its request. |  | String |
| **JMSCorrelationIDAsBytes** (common) Constant: [`JMS_HEADER_CORRELATION_ID_AS_BYTES`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_CORRELATION_ID_AS_BYTES) | The JMSCorrelationID of a received message as a byte array (see the includeCorrelationIDAsBytes option of the component). |  | byte\[\] |
| **JMSDeliveryMode** (common) Constant: [`JMS_HEADER_DELIVERY_MODE`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_DELIVERY_MODE) | The JMSDeliveryMode of the message: 1 (NON\_PERSISTENT) or 2 (PERSISTENT); when sending, also the names PERSISTENT and NON\_PERSISTENT. When sending, it is only used with preserveMessageQos. |  | int |
| **JMSDestination** (common) Constant: [`JMS_HEADER_DESTINATION`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_DESTINATION) | The JMSDestination of a received message: the queue or topic it was sent to. Not used when sending. |  | Destination |
| **JMSExpiration** (common) Constant: [`JMS_HEADER_EXPIRATION`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_EXPIRATION) | The JMSExpiration of the message: the time in milliseconds since the epoch at which it expires, or 0 if it does not expire. When sending, it is only used with preserveMessageQos. |  | long |
| **JMSPriority** (common) Constant: [`JMS_HEADER_PRIORITY`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_PRIORITY) | The JMSPriority of the message, from 0 (lowest) to 9 (highest). When sending, it is only used with preserveMessageQos. |  | int |
| **JMSRedelivered** (common) Constant: [`JMS_HEADER_REDELIVERED`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_REDELIVERED) | Whether a received message is a redelivery of a message that was delivered before but not acknowledged (JMSRedelivered). |  | boolean |
| **JMSTimestamp** (common) Constant: [`JMS_HEADER_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_TIMESTAMP) | The JMSTimestamp of a received message: the time in milliseconds since the epoch at which it was handed to the JMS provider to be sent. Not used when sending. |  | long |
| **JMSReplyTo** (common) Constant: [`JMS_HEADER_REPLY_TO`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_REPLY_TO) | The JMS reply-to destination. On an incoming message this is the jakarta.jms.Destination of the JMS message. When set on an outgoing message it may also be a String holding the destination name, which is normalized and converted to a jakarta.jms.Destination. |  | Destination or String |
| **JMSType** (common) Constant: [`JMS_HEADER_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_TYPE) | The JMSType of the message: a message type identifier that the sending application sets. |  | String |
| **JMSXUserID** (common) Constant: [`JMS_HEADER_XUSER_ID`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_XUSER_ID) | The JMSXUserID property of a received message: the identity of the user that sent it, as set by the JMS provider. It is only sent as a JMS property when includeAllJMSXProperties is enabled. |  | String |
| **CamelJmsMessageType** (common) Constant: [`JMS_MESSAGE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_MESSAGE_TYPE) | 
The JMS message type (Bytes, Map, Object, Stream or Text) to send the message as, instead of the jmsMessageType option or the type that Camel chooses from the message body.

Enum values:

-   Bytes
    
-   Map
    
-   Object
    
-   Stream
    
-   Text
    
-   Blob
    





 |  | JmsMessageType |
| **CamelJmsRequestTimeout** (producer) Constant: [`JMS_REQUEST_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_REQUEST_TIMEOUT) | The time in milliseconds to wait for the reply of this message with request/reply over JMS (InOut), instead of the requestTimeout option. | 20000 | long |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-activemq6/latest/org/apache/camel/component/jms/JmsConstants.html#MESSAGE_TIMESTAMP) | The JMSTimestamp of a received message, as the timestamp of the Camel message: the time in milliseconds since the epoch at which it was handed to the JMS provider to be sent. |  | long |

## Message Body

The message body at each side of the ActiveMQ 6.x component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text`, `bytes`, `map`, `stream` or `null` | By the JMS message received: a String for a TextMessage, a byte array for a BytesMessage, a Map for a MapMessage, a stream for a StreamMessage; an ObjectMessage only with objectMessageEnabled.
-   With `mapJmsMessage=false`: `pojo` (`jakarta.jms.Message`)
    
-   With `objectMessageEnabled=true`: `text`, `bytes`, `map`, `stream`, `pojo` or `null`
    

Not known when `messageConverter` or `transferExchange` is set.

 |
| **Consumer reply** | `text`, `bytes`, `stream`, `file` or `map` | The reply, sent as the producer sends a message.

-   With `objectMessageEnabled=true`: `text`, `bytes`, `stream`, `file`, `map` or `pojo`
    

Not known when `jmsMessageType` or `messageConverter` or `transferExchange` is set.

 |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `map` | Text is sent as a TextMessage; bytes, a stream or a file as a BytesMessage; a Map as a MapMessage. Another Serializable object fails unless objectMessageEnabled.

-   With `objectMessageEnabled=true`: `text`, `bytes`, `stream`, `file`, `map` or `pojo`
    

Not known when `jmsMessageType` or `messageConverter` or `transferExchange` is set.

 |
| **Producer output** | `unknown` | 

Unchanged for a message that expects no reply (InOnly). A message that expects one (InOut) gets the body of the reply, as the consumer gives it.

-   With `exchangePattern=InOnly`: `unchanged`
    
-   With `disableReplyTo=true`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).