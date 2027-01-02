# AMQP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send and receive messages with AMQP 1.0, a protocol that many brokers speak. Camel uses the client of [Apache Qpid JMS](https://qpid.apache.org/components/jms/index.html).

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 1.2
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/amqp.md), [Quarkus](../../camel-quarkus/next/reference/extensions/amqp.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username), [`keyStorePassword`](#_component_option_keyStorePassword), [`trustStorePassword`](#_component_option_trustStorePassword)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run artemis` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-amqp</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-amqp-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-amqp</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-amqp` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

The first route sends an order to the queue `orders`, and the second one receives it:

**Java**

```java
from("timer:order?repeatCount=1")
    .setBody(constant("1 mug"))
    .to("amqp:queue:orders");

from("amqp:queue:orders")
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
    <to uri="amqp:queue:orders"/>
  </route>
  <route>
    <from uri="amqp:queue:orders"/>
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
            uri: amqp:queue:orders

- route:
    from:
      uri: amqp:queue:orders
      steps:
        - log:
            message: "New order: ${body}"
```

```properties
camel.component.amqp.broker-url = amqp://localhost:61616
camel.component.amqp.username = artemis
camel.component.amqp.password = artemis
```

```bash
camel infra run artemis
```

> **Note**
> With Camel 4.24 and older, the Camel CLI and Camel Main do not use these properties for the connection. See [In Java Code](#_in_java_code) for the other way.

## Settings for Your Broker

  
| Broker | Value of broker-url | Also possible |
| --- | --- | --- |
| ActiveMQ Artemis | `amqp://localhost:5672`, or port 61616 | [JMS](jms-component.md) with the client of Artemis |
| ActiveMQ Classic | `amqp://localhost:5672` | [ActiveMQ 6.x](activemq6-component.md). It can do more with this broker |
| RabbitMQ 4 | `amqp://localhost:5672?jms.queuePrefix=/queues/`. The queue must exist, and there are no transactions | [Spring RabbitMQ](spring-rabbitmq-component.md), also for exchanges and routing keys |
| Azure Service Bus | `amqps://shop.servicebus.windows.net?amqp.idleTimeout=120000`. The name of the access policy is `username`, and its key `password` | [Azure Service Bus](azure-servicebus-component.md) |

## Queue or Topic

 
| Address | Who gets a message |
| --- | --- |
| `amqp:queue:orders`, or `amqp:orders` | One consumer. The message waits in the queue until there is one |
| `amqp:topic:orders` | Each consumer that is connected at this moment. For one that must not miss a message, see [Durable Subscriptions](others/jms-consumer.md#_durable_subscriptions) |

## Connect and Log In

Set the broker and the login once, in `application.properties`. This is a connection with TLS:

```properties
camel.component.amqp.broker-url = amqps://broker.example.com:5671?\
  transport.trustStoreLocation=/etc/shop/ca.p12&\
  transport.trustStorePassword={{env:TRUST_STORE_PASSWORD}}
camel.component.amqp.username = orders
camel.component.amqp.password = {{env:AMQP_PASSWORD}}
```

-   `amqps` turns TLS on. Without it, the password goes over the network in clear text
    
-   You only need the trust store when the certificate of the broker comes from a private authority
    
-   In place of `broker-url`, you can set `host` and `port`, with `useSsl`, `trustStoreLocation` and `trustStorePassword` for TLS
    
-   With a wrong login, the consumer tries again every 5 seconds, and the log says `Client failed to authenticate using SASL`, or `Unable to validate user`
    

After the `?`, you can set all options of the client, such as `amqp.traceFrames=true`, which writes everything that is sent into the log. See the [list of options](https://qpid.apache.org/releases/qpid-jms-2.11.0/docs/index.html).

### Connecting to several brokers (failover)

To connect to one of several brokers, and to reconnect to another one when the connection breaks, use a `failover:` URI of Qpid JMS as the `brokerUrl`:

```properties
camel.component.amqp.broker-url = failover:(amqp://host1:5672,amqp://host2:5672)?failover.maxReconnectAttempts=20
```

The options in the query of a failover URI have two prefixes:

-   `failover.` options configure the failover itself, such as `failover.maxReconnectAttempts` or `failover.reconnectDelay`.
    
-   `failover.nested.` options are added to each broker URI in the list, such as the TLS options of the transport.
    

The `useSsl`, keystore and truststore options of the component build a single `amqps://host:port` URI, and are not used together with `brokerUrl`. For TLS with failover, use `amqps` broker URIs and put the TLS options into the URI:

```properties
camel.component.amqp.broker-url = failover:(amqps://host1:5671,amqps://host2:5671)?failover.nested.transport.trustStoreLocation=/etc/certs/truststore.p12&failover.nested.transport.trustStorePassword=changeit
```

By default, Qpid JMS tries to connect forever, also for the first connection, so a broker that cannot be reached gives no error. Set `failover.maxReconnectAttempts` to give up after that many attempts, and `failover.startupMaxReconnectAttempts` for a different limit before the first connection succeeds. Qpid JMS logs a WARN every `failover.warnAfterReconnectAttempts` attempts (10 by default), without the reason. It logs the error of each attempt at TRACE level only, on the `org.apache.qpid.jms.provider.failover` logger. To see why the connection fails, enable that logger, or try a URI of a single broker without `failover:`.

A broker can send a list of failover servers when the client connects, such as Apache ActiveMQ Artemis in a high availability setup. By default, Qpid JMS replaces its own list with it. Set `failover.amqpOpenServerListAction` to `ADD` to add those servers to the list of the URI, or to `IGNORE` to keep only the list of the URI.

A failover URI connects to one broker at a time. To use several active brokers at the same time, create one AMQP component for each broker, and spread the messages over them with the [Load Balancer](eips/loadBalance-eip.md) EIP.

## When Your Route Fails

By default, the message is **lost**: Camel removes it from the queue before the route begins. With `transacted=true`, it goes back to the queue, and comes again:

**Java**

```java
from("amqp:queue:orders?transacted=true")
    .to("bean:warehouse?method=reserve")
    .to("amqp:queue:reserved");
```

**XML**

```xml
<route>
  <from uri="amqp:queue:orders?transacted=true"/>
  <to uri="bean:warehouse?method=reserve"/>
  <to uri="amqp:queue:reserved"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: amqp:queue:orders
      parameters:
        transacted: true
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: reserve
        - to:
            uri: amqp:queue:reserved
```

When the bean fails, nothing arrives in the queue `reserved`, as it is part of the same transaction. How often a message comes again depends on the broker:

 
| Broker | After a failure |
| --- | --- |
| ActiveMQ Artemis | 10 attempts, then the message goes to the dead letter queue `DLQ` |
| ActiveMQ Classic | The message comes again **without an end**. See below for the setting that stops it |
| RabbitMQ | It has no transactions with AMQP 1.0, so the consumer gets no messages with `transacted=true` |

For ActiveMQ Classic, tell the client how many more attempts you want, and keep the consumer open, as it does the counting. After that, the message goes to the queue `ActiveMQ.DLQ`:

```properties
camel.component.amqp.broker-url = amqp://localhost:5672?\
  jms.redeliveryPolicy.maxRedeliveries=3&\
  jms.redeliveryPolicy.outcome=REJECTED
camel.component.amqp.cache-level-name = CACHE_CONSUMER
```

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

## Exchanging messages with AMQP 1.0 clients that are not JMS

The AMQP component sends and receives JMS messages with the Qpid JMS client, which maps each JMS message type to an AMQP body section. A client that is not JMS, such as an AMQP 1.0 library of another language, sees these sections:

  
| Body of the Camel message | JMS message | AMQP body section |
| --- | --- | --- |
| `String` | `TextMessage` | `amqp-value` with a string |
| `byte[]`, `InputStream` or a file | `BytesMessage` | `data` |
| `Map` | `MapMessage` | `amqp-value` with a map |

A client that reads only `data` sections gets no body from a text message. To send the body as a `data` section, set `jmsMessageType=Bytes`, or convert the body to `byte[]` before the `amqp` endpoint.

A received message with a `data` section becomes a `BytesMessage`, and the body is a `byte[]`. When the content type of the message is text, such as `text/plain` or `application/json`, it becomes a `TextMessage` with a `String` body instead. An `amqp-value` with a string becomes a `TextMessage` as well.

The AMQP `content-type` property is mapped to the `CamelAmqpContentType` header by the consumer (regardless of `includeAmqpAnnotations`). On the producer, `CamelAmqpContentType` sets the AMQP `content-type` property only when sending a `BytesMessage` (an AMQP `data` section, such as a `byte[]` body or with `jmsMessageType=Bytes`); it is ignored for other JMS message types because AMQP 1.0 recommends setting `content-type` only on `data` sections.

The message headers become JMS properties, which Qpid JMS sends as AMQP application properties. The default `jmsKeyFormatStrategy` writes `.` and `-` in a header name as `_DOT_` and `_HYPHEN_`, so a client that is not JMS sees those names.

## Using topics

To use topics with `camel-amqp`, the connection factory must add the `topic://` prefix to the address of each topic. The connection factory that the component creates does it by default, from `brokerUrl` or from `host` and `port`:

```properties
camel.component.amqp.broker-url = amqp://localhost:5672
```

Set `useTopicPrefix=false` on the component when the broker does not want the prefix. The factory methods `AMQPComponent#amqpComponent(String)` and `AMQPComponent#amqpComponent(String, String, String)` add the prefix too.

A `connectionFactory` that you set yourself is not changed by `useTopicPrefix`: set the prefix on it, as shown below:

```xml
<bean name="amqp" type="org.apache.camel.component.amqp.AMQPComponent">
  <properties>
    <property key="connectionFactory" value="#class:org.apache.qpid.jms.JmsConnectionFactory"/>
    <property key="connectionFactory.remoteURI" value="amqp://localhost:5672"/>
    <property key="connectionFactory.topicPrefix" value="topic://"/>
  </properties>
</bean>
```

## Connections of the Producers

When the component creates the connection factory, from `brokerUrl`, from the `host`, `port`, `username`, `password` and `useSsl` options, or with the `amqpComponent` factory methods, its producers send over one shared connection to the broker. The component closes it when it stops. This also applies to request/reply and to the polling consumer (for example `pollEnrich`). The consumers keep their own connections, and a message sent in a transacted route takes part in the transaction as before.

To open and close a connection for every message sent instead, turn the `cacheConnection` option off:

```properties
camel.component.amqp.cache-connection = false
```

A `connectionFactory` that you set yourself, on the component or on an endpoint, is used as it is, and so is the connection factory of an endpoint with its own `username` and `password`. Without a connection pool around such a factory, the producer opens a new connection for every message it sends: put a pool around it, for example the `JmsPoolConnectionFactory` of [pooled-jms](https://github.com/messaginghub/pooled-jms), as shown for the [JMS](jms-component.md) component.

## In Java Code

You can also make the component yourself, and give it to Camel:

_Java-only: the component is made in code_

```java
AMQPComponent amqp = AMQPComponent.amqpComponent(
        "amqp://localhost:5672", "orders", "secret");
context.addComponent("amqp", amqp);
```

The addresses of AMQP 1.0 have no exchange and no routing key. These belong to AMQP 0-9-1, the older protocol of RabbitMQ. For them, use the [Spring RabbitMQ](spring-rabbitmq-component.md) component, such as `spring-rabbitmq:orders?routingKey=eu`.

## URI format

```
amqp:[queue:|topic:]name[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (106) | [Component Options](#_generated_component) (122) | [Message Headers](#_generated_headers) (21) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AMQP endpoint is configured using URI syntax:

```
amqp:destinationType:destinationName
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.amqp.`

All 122 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **brokerUrl** (common) | The connection URI of the broker in the Qpid JMS format, such as amqp://localhost:5672, amqps://broker:5671 or failover:(amqp://host1:5672,amqp://host2:5672), with Qpid JMS options in its query. The component creates a Qpid JMS connection factory from it, which replaces the connectionFactory of the component. The host, port, useSsl, keystore and truststore options are then not used. |  | String |
| **cacheConnection** (common) | Whether the producers send over one shared connection to the broker, when the component creates the connection factory: from brokerUrl, from the host, port, username, password and useSsl options, or with the amqpComponent factory methods. Turn it off to open and close a connection for every message sent. The consumers keep their own connections. A connectionFactory that you set yourself, on the component or on the endpoint, is used as it is. | true | boolean |
| **clientId** (common) | Sets the JMS client ID to use. Note that this value, if specified, must be unique and can only be used by a single JMS connection instance. It is typically only required for durable topic subscriptions with JMS 1.1. |  | String |
| **connectionFactory** (common) | The jakarta.jms.ConnectionFactory that the consumers and producers create their JMS connections with. When none is configured, the component uses the single ConnectionFactory found in the registry (see allowAutoWiredConnectionFactory). |  | ConnectionFactory |
| **disableReplyTo** (common) | Whether to disable request/reply. A consumer then ignores the JMSReplyTo of the received messages and sends no reply, for example when another part of the application sends the reply, or when Camel routes the messages from one message broker to another. A producer sends the messages as InOnly and without JMSReplyTo, also when the exchange is InOut. | false | boolean |
| **durableSubscriptionName** (common) | The name of a durable topic subscription. Setting it makes the subscription durable, as subscriptionDurable together with subscriptionName does (subscriptionName takes precedence for the name). A durable subscription that is not shared also requires the clientId option. |  | String |
| **host** (common) | The host name or IP address of the AMQP broker, default localhost. The component connects to amqp://host:port (amqps:// with useSsl) when neither brokerUrl nor connectionFactory is set. | localhost | String |
| **jmsMessageType** (common) | 
The JMS message type (Bytes, Map, Object, Stream or Text) of the messages that the producer sends (also the requests of request/reply) and of the replies that the consumer sends, instead of the type that Camel chooses from the message body. The CamelJmsMessageType header overrides it. Not used when receiving, as a received message keeps the type that its sender chose. Object requires objectMessageEnabled.

Enum values:

-   Bytes
    
-   Map
    
-   Object
    
-   Stream
    
-   Text
    





 |  | JmsMessageType |
| **port** (common) | The port of the AMQP broker, default 5672, also with useSsl. It is used with host when neither brokerUrl nor connectionFactory is set. | 5672 | Integer |
| **replyTo** (common) | The reply destination. A producer doing request/reply over JMS sets it as JMSReplyTo of the request and receives the replies from it (see replyToType); without it, a temporary queue is used. A consumer sends its replies to it, instead of to the JMSReplyTo of the received message. |  | String |
| **testConnectionOnStartup** (common) | Whether the consumers and producers create (and close) a JMS connection when they start, so that Camel fails to start, with an exception, when the JMS broker cannot be reached, instead of starting with failed connections. | false | boolean |
| **useTopicPrefix** (common) | Whether the connection factory that the component creates, from brokerUrl or from host and port, adds the topic:// prefix to the address of each topic (the topicPrefix option of Qpid JMS). The prefix is added unless this is false. A connectionFactory that you set yourself is not changed. | true | Boolean |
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
| **includeAmqpAnnotations** (consumer (advanced)) | Whether the message annotations of a received AMQP message become message headers, named JMS\_AMQP\_MA\_ followed by the annotation name. The delivery annotations are not mapped, as the Qpid JMS client gives no access to them. | false | boolean |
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
| **keyStoreLocation** (security) | The path of the keystore file with the client certificate and key that the client presents to the broker over TLS (the transport.keyStoreLocation option of Qpid JMS). Used only with useSsl. When not set, Qpid JMS uses the javax.net.ssl.keyStore system property. |  | String |
| **keyStorePassword** (security) | The password of the keystore file. Used only with useSsl and keyStoreLocation. |  | String |
| **keyStoreType** (security) | The type of the keystore file, such as JKS or PKCS12. Used only with useSsl and keyStoreLocation. | JKS | String |
| **password** (security) | Password to use with the ConnectionFactory. You can also configure username/password directly on the ConnectionFactory. See username for the connection factories that do not support it. |  | String |
| **trustStoreLocation** (security) | The path of the truststore file with the certificates that the client trusts to verify the broker over TLS (the transport.trustStoreLocation option of Qpid JMS). Used only with useSsl. When not set, Qpid JMS uses the javax.net.ssl.trustStore system property. |  | String |
| **trustStorePassword** (security) | The password of the truststore file. Used only with useSsl and trustStoreLocation. |  | String |
| **trustStoreType** (security) | The type of the truststore file, such as JKS or PKCS12. Used only with useSsl and trustStoreLocation. | JKS | String |
| **username** (security) | Username to use with the ConnectionFactory. You can also configure username/password directly on the ConnectionFactory. Cannot be used when the connectionFactory that you set, or that is autowired, is a Spring SingleConnectionFactory or CachingConnectionFactory: set the credentials on its target connection factory instead. |  | String |
| **useSsl** (security) | Whether the component connects to the broker over TLS, with an amqps:// connection URI built from host and port. Only then are the keystore and truststore options used. Not used when brokerUrl or connectionFactory is set. |  | Boolean |
| **transacted** (transaction) | Whether to use transacted JMS sessions: the consumer receives and processes each message in a transaction, which is rolled back when the processing fails, so that the JMS broker redelivers the message (see also transactionManager and lazyCreateTransactionManager), and the producer sends in a transacted session. The consumer then processes the messages synchronously. Not used by the producer of request/reply over JMS (see transactedInOut). | false | boolean |
| **transactedInOut** (transaction) | Whether the producer sends the requests of request/reply over JMS (InOut) in a transacted session (the sessionTransacted of Spring’s JmsTemplate): outside a transaction a short local JMS transaction, and within a Spring managed transaction (other than XA) a local JMS transaction that commits right after it. The reply consumer is never transacted. | false | boolean |
| **lazyCreateTransactionManager** (transaction (advanced)) | Whether Camel creates a JmsTransactionManager for the consumer when transacted is enabled and no transactionManager is set. When disabled, the consumer uses locally transacted JMS sessions without a transaction manager. | true | boolean |
| **transactionManager** (transaction (advanced)) | The Spring PlatformTransactionManager (such as a JmsTransactionManager or JtaTransactionManager) that the DefaultMessageListenerContainer of the consumer runs the receive and the processing of each message in. When not set and transacted is enabled, Camel creates a JmsTransactionManager (see lazyCreateTransactionManager). |  | PlatformTransactionManager |
| **transactionName** (transaction (advanced)) | The name of the transactions of the consumer. Defaults to the name of the consumer thread, which includes the destination. Only used with a transaction manager and the DefaultMessageListenerContainer. |  | String |
| **transactionTimeout** (transaction (advanced)) | The timeout in seconds of the transactions of the consumer. The default -1 uses the default timeout of the transaction manager. Only used with a transaction manager and the DefaultMessageListenerContainer. | \-1 | int |

## Message Headers

The AMQP component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **JMS\_AMQP\_MA\_** (consumer) Constant: [`JMS_AMQP_MA_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/amqp/AMQPConstants.html#JMS_AMQP_MA_PREFIX) | The prefix of the headers that hold the message annotations of the received AMQP message: one header per annotation, named JMS\_AMQP\_MA\_ followed by the annotation name (such as JMS\_AMQP\_MA\_x-opt-jms-dest). Set only when includeAmqpAnnotations is enabled. |  | Object |
| **CamelAmqpContentType** (common) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/amqp/AMQPConstants.html#CONTENT_TYPE) | The AMQP content-type property of the message (such as application/json or text/plain). The consumer sets it from the received AMQP message, and the producer sets the AMQP content-type of the sent message from it when sending a BytesMessage (a data section, such as with jmsMessageType=Bytes). |  | String |
| **CamelJmsDestination** (producer) Constant: [`JMS_DESTINATION`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_DESTINATION) | The destination to send the message to, instead of the destination of the endpoint. Takes precedence over CamelJmsDestinationName. The producer removes the header. |  | Destination |
| **CamelJmsDestinationName** (producer) Constant: [`JMS_DESTINATION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_DESTINATION_NAME) | The name of the queue or topic to send the message to, instead of the destination of the endpoint. The producer removes the header. |  | String |
| **CamelJMSDestinationProduced** (common) Constant: [`JMS_DESTINATION_NAME_PRODUCED`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_DESTINATION_NAME_PRODUCED) | The name of the queue or topic the message was sent to. |  | String |
| **JMSXGroupID** (common) Constant: [`JMS_X_GROUP_ID`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_X_GROUP_ID) | The JMSXGroupID property of the message: the identity of the message group it is part of. |  | String |
| **JMSMessageID** (common) Constant: [`JMS_HEADER_MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_MESSAGE_ID) | The JMSMessageID of the message: a unique id that the JMS provider assigns when the message is sent. |  | String |
| **JMSCorrelationID** (common) Constant: [`JMS_HEADER_CORRELATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_CORRELATION_ID) | The JMSCorrelationID of the message, which links it with another message, such as a reply with its request. |  | String |
| **JMSCorrelationIDAsBytes** (common) Constant: [`JMS_HEADER_CORRELATION_ID_AS_BYTES`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_CORRELATION_ID_AS_BYTES) | The JMSCorrelationID of a received message as a byte array (see the includeCorrelationIDAsBytes option of the component). |  | byte\[\] |
| **JMSDeliveryMode** (common) Constant: [`JMS_HEADER_DELIVERY_MODE`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_DELIVERY_MODE) | The JMSDeliveryMode of the message: 1 (NON\_PERSISTENT) or 2 (PERSISTENT); when sending, also the names PERSISTENT and NON\_PERSISTENT. When sending, it is only used with preserveMessageQos. |  | int |
| **JMSDestination** (common) Constant: [`JMS_HEADER_DESTINATION`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_DESTINATION) | The JMSDestination of a received message: the queue or topic it was sent to. Not used when sending. |  | Destination |
| **JMSExpiration** (common) Constant: [`JMS_HEADER_EXPIRATION`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_EXPIRATION) | The JMSExpiration of the message: the time in milliseconds since the epoch at which it expires, or 0 if it does not expire. When sending, it is only used with preserveMessageQos. |  | long |
| **JMSPriority** (common) Constant: [`JMS_HEADER_PRIORITY`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_PRIORITY) | The JMSPriority of the message, from 0 (lowest) to 9 (highest). When sending, it is only used with preserveMessageQos. |  | int |
| **JMSRedelivered** (common) Constant: [`JMS_HEADER_REDELIVERED`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_REDELIVERED) | Whether a received message is a redelivery of a message that was delivered before but not acknowledged (JMSRedelivered). |  | boolean |
| **JMSTimestamp** (common) Constant: [`JMS_HEADER_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_TIMESTAMP) | The JMSTimestamp of a received message: the time in milliseconds since the epoch at which it was handed to the JMS provider to be sent. Not used when sending. |  | long |
| **JMSReplyTo** (common) Constant: [`JMS_HEADER_REPLY_TO`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_REPLY_TO) | The JMS reply-to destination. On an incoming message this is the jakarta.jms.Destination of the JMS message. When set on an outgoing message it may also be a String holding the destination name, which is normalized and converted to a jakarta.jms.Destination. |  | Destination or String |
| **JMSType** (common) Constant: [`JMS_HEADER_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_TYPE) | The JMSType of the message: a message type identifier that the sending application sets. |  | String |
| **JMSXUserID** (common) Constant: [`JMS_HEADER_XUSER_ID`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_XUSER_ID) | The JMSXUserID property of a received message: the identity of the user that sent it, as set by the JMS provider. It is only sent as a JMS property when includeAllJMSXProperties is enabled. |  | String |
| **CamelJmsMessageType** (common) Constant: [`JMS_MESSAGE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_MESSAGE_TYPE) | 
The JMS message type (Bytes, Map, Object, Stream or Text) to send the message as, instead of the jmsMessageType option or the type that Camel chooses from the message body.

Enum values:

-   Bytes
    
-   Map
    
-   Object
    
-   Stream
    
-   Text
    
-   Blob
    





 |  | JmsMessageType |
| **CamelJmsRequestTimeout** (producer) Constant: [`JMS_REQUEST_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_REQUEST_TIMEOUT) | The time in milliseconds to wait for the reply of this message with request/reply over JMS (InOut), instead of the requestTimeout option. | 20000 | long |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-amqp/latest/org/apache/camel/component/jms/JmsConstants.html#MESSAGE_TIMESTAMP) | The JMSTimestamp of a received message, as the timestamp of the Camel message: the time in milliseconds since the epoch at which it was handed to the JMS provider to be sent. |  | long |

## Message Body

The message body at each side of the AMQP component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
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