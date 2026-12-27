# JMS

**Since Camel 1.0**

**Both producer and consumer are supported**

This component allows messages to be sent to (or consumed from) a [JMS](http://java.sun.com/products/jms/) Queue or Topic. It uses Spring’s JMS support for declarative transactions, including Spring’s `JmsTemplate` for sending and a `MessageListenerContainer` for consuming.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jms</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

> **Tip**
> **Using ActiveMQ**
>
> If you are using [Apache ActiveMQ](http://activemq.apache.org/) Classic, you should prefer the ActiveMQ component as it has been optimized for ActiveMQ. All the options and samples on this page are also valid for the ActiveMQ component. For ActiveMQ Artemis, use this component, as shown in _Connecting to a broker_ below.

> **Note**
> **Transacted and caching**
>
> See section _Transactions and Cache Levels_ below if you are using transactions with [JMS](#) as it can impact performance.

> **Note**
> **Request/Reply over JMS**
>
> Make sure to read the section _Request-reply over JMS_ further below on this page for important notes about request/reply, as Camel offers a number of options to configure for performance, and clustered environments.

## Connecting to a broker

The JMS component needs a `ConnectionFactory` from the client library of the broker. Create it as a bean, and set it on the component with the `connectionFactory` option. Put a connection pool around it: without a pool, the component opens a new connection for every message it sends.

For example, for ActiveMQ Artemis (such as the broker that `camel infra run artemis` starts), with the [pooled-jms](https://github.com/messaginghub/pooled-jms) connection pool:

-   Application properties
    
-   Java
    
-   Spring XML
    

```properties
camel.beans.artemisCF = #class:org.apache.activemq.artemis.jms.client.ActiveMQConnectionFactory
camel.beans.artemisCF.brokerURL = tcp://localhost:61616
camel.beans.artemisCF.user = artemis
camel.beans.artemisCF.password = artemis
camel.beans.pooledCF = #class:org.messaginghub.pooled.jms.JmsPoolConnectionFactory
camel.beans.pooledCF.connectionFactory = #bean:artemisCF
camel.beans.pooledCF.maxConnections = 8
camel.component.jms.connection-factory = #bean:pooledCF
```

```java
ActiveMQConnectionFactory artemis = new ActiveMQConnectionFactory("tcp://localhost:61616", "artemis", "artemis");
JmsPoolConnectionFactory pool = new JmsPoolConnectionFactory();
pool.setConnectionFactory(artemis);
pool.setMaxConnections(8);
context.getComponent("jms", JmsComponent.class).setConnectionFactory(pool);
```

```xml
<bean id="artemisCF" class="org.apache.activemq.artemis.jms.client.ActiveMQConnectionFactory">
  <property name="brokerURL" value="tcp://localhost:61616"/>
  <property name="user" value="artemis"/>
  <property name="password" value="artemis"/>
</bean>

<bean id="pooledCF" class="org.messaginghub.pooled.jms.JmsPoolConnectionFactory" destroy-method="stop">
  <property name="connectionFactory" ref="artemisCF"/>
  <property name="maxConnections" value="8"/>
</bean>

<bean id="jms" class="org.apache.camel.component.jms.JmsComponent">
  <property name="connectionFactory" ref="pooledCF"/>
</bean>
```

The application properties work with routes in any DSL (YAML, XML or Java) on Camel Main and Camel JBang. Then the routes use the broker as usual, for example `jms:queue:orders`.

When the registry has exactly one `ConnectionFactory`, the component uses it without the `connectionFactory` option (`allowAutoWiredConnectionFactory`, which is on by default). The example has two, the one of the client and the pool, so it sets the pool on the component.

When no connection factory is set, the endpoints fail with `connectionFactory must be specified`. The message names the endpoint and says why the component did not autowire one: the registry has no `ConnectionFactory`, or several, which it names.

`camel run` downloads the client libraries of these classes. In a Maven project, add `org.apache.artemis:artemis-jakarta-client` and `org.messaginghub:pooled-jms`.

Other brokers work the same way, with the `ConnectionFactory` of their client library, for example `com.ibm.mq.jakarta.jms.MQConnectionFactory` for IBM MQ (with `hostName`, `port`, `channel`, `queueManager`, and `transportType` set to `1` for a client connection). For ActiveMQ Classic, the [ActiveMQ](activemq-component.md) component sets up the connection factory from a `brokerURL`.

### Connecting with TLS

The JMS component has no TLS options of its own: TLS is set on the `ConnectionFactory` of the client library. For example, for ActiveMQ Artemis add `sslEnabled=true` and the trust store to the broker URL, such as `tcp://broker:61617?sslEnabled=true&trustStorePath=/etc/truststore.p12&trustStorePassword=secret`. For IBM MQ, set the cipher suite with `setSSLCipherSuite(…​)` on the `MQConnectionFactory`, and a trust store of your own with `setSSLSocketFactory(…​)`.

### Rotated credentials

When a vault detects that a secret changed and Camel reloads the context, the JMS component uses the new value of the `username` and `password` options:

-   set in an endpoint URI, such as `jms:queue:orders?username=camel&password=RAW({{aws:jms/password}})`: the routes and their endpoints are created again, with the new value. Keep `RAW()` around the placeholder: Camel resolves it before it parses the URI, and a generated secret can contain `+`, `&` or `%`, which would change the password or break the URI after a rotation.
    
-   set with a placeholder on the component, such as `camel.component.jms.password = {{aws:jms/password}}` on Camel Main: the component is created again with the new value, and the endpoints of the reloaded routes use it.
    

With a new password the component wraps its connection factory in a new `UserCredentialsConnectionFactoryAdapter`, so the new connections authenticate with it. A pool that keys its connections by username and password, such as pooled-jms, then opens new connections for the new password, and no longer hands out the ones opened with the old one.

The ActiveMQ components create the connection factory themselves when none is set or autowired. They then create it with the credentials, and do not wrap it.

The connection factory bean is not reloaded, and the component does not create it, so it cannot authenticate it again:

-   A connection factory of the broker client keeps the `user` and `password` it was created with, also when they are set with a placeholder such as `camel.beans.artemisCF.password = {{aws:jms/password}}`: a reload does not change a bean that exists already.
    
-   A pool, or a Spring `CachingConnectionFactory`, keeps the connections it has open, authenticated with the credentials of the connection factory it wraps. A `CachingConnectionFactory` or `SingleConnectionFactory` cannot take `username` and `password` from the component, as it does not support credentials per connection: creating the endpoint fails. Set the credentials on its target connection factory, or make its target a `UserCredentialsConnectionFactoryAdapter`.
    

So when the credentials rotate, set them on the component or the endpoints, not on the connection factory, and use a connection factory that supports credentials per connection, such as pooled-jms. With a `CachingConnectionFactory` or `SingleConnectionFactory`, or with the credentials on the connection factory, the connection factory must be created again by the application, or the application restarted.

## URI format

jms:\[queue:|topic:\]destinationName\[?options\]

Where `destinationName` is a JMS queue or topic name. By default, the `destinationName` is interpreted as a queue name. For example, to connect to the queue, `FOO.BAR` use:

jms:FOO.BAR

You can include the optional `queue:` prefix, if you prefer:

jms:queue:FOO.BAR

To connect to a topic, you _must_ include the `topic:` prefix. For example, to  
connect to the topic, `Stocks.Prices`, use:

jms:topic:Stocks.Prices

You append query options to the URI by using the following format, `?option=value&option=value&…​`

## Notes

### Using ActiveMQ

The JMS component reuses Spring’s `JmsTemplate` for sending messages. Without a connection pool, `JmsTemplate` opens and closes a connection, a session and a producer for every message, which leads to [poor performance](https://activemq.apache.org/components/classic/documentation/jmstemplate-gotchas). Put a pool around the connection factory, as shown in _Connecting to a broker_ above.

For ActiveMQ Classic, the [ActiveMQ](activemq-component.md) component creates the connection factory, and pools it with pooled-jms by default (its `usePooledConnection` option).

> **Warning**
> **Mapping to Spring JMS**
>
> Many of these properties map to properties on Spring JMS, which Camel uses for sending and receiving messages. So you can get more information about these properties by consulting the relevant Spring documentation.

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

The JMS component supports the following options which are listed below.

   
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
| **eagerPoisonBody** (consumer (advanced)) | The text that replaces the message body when eagerLoadingOfProperties is enabled and the body or the properties of the JMS message cannot be read (a poison message), so the message can be processed; the cause is stored as the exception of the exchange, which is not redelivered. It can be a simple language expression. Set it to false to turn this off. | Poison JMS message payload: ${exception.message} | String |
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

## Endpoint Options

The JMS endpoint is configured using URI syntax:

jms:destinationType:destinationName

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
| **eagerPoisonBody** (consumer (advanced)) | The text that replaces the message body when eagerLoadingOfProperties is enabled and the body or the properties of the JMS message cannot be read (a poison message), so the message can be processed; the cause is stored as the exception of the exchange, which is not redelivered. It can be a simple language expression. Set it to false to turn this off. | Poison JMS message payload: ${exception.message} | String |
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

## Message Headers

The JMS component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelJmsDestination** (producer) Constant: [`JMS_DESTINATION`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_DESTINATION) | The destination to send the message to, instead of the destination of the endpoint. Takes precedence over CamelJmsDestinationName. The producer removes the header. |  | Destination |
| **CamelJmsDestinationName** (producer) Constant: [`JMS_DESTINATION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_DESTINATION_NAME) | The name of the queue or topic to send the message to, instead of the destination of the endpoint. The producer removes the header. |  | String |
| **CamelJMSDestinationProduced** (common) Constant: [`JMS_DESTINATION_NAME_PRODUCED`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_DESTINATION_NAME_PRODUCED) | The name of the queue or topic the message was sent to. |  | String |
| **JMSXGroupID** (common) Constant: [`JMS_X_GROUP_ID`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_X_GROUP_ID) | The JMSXGroupID property of the message: the identity of the message group it is part of. |  | String |
| **JMSMessageID** (common) Constant: [`JMS_HEADER_MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_MESSAGE_ID) | The JMSMessageID of the message: a unique id that the JMS provider assigns when the message is sent. |  | String |
| **JMSCorrelationID** (common) Constant: [`JMS_HEADER_CORRELATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_CORRELATION_ID) | The JMSCorrelationID of the message, which links it with another message, such as a reply with its request. |  | String |
| **JMSCorrelationIDAsBytes** (common) Constant: [`JMS_HEADER_CORRELATION_ID_AS_BYTES`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_CORRELATION_ID_AS_BYTES) | The JMSCorrelationID of a received message as a byte array (see the includeCorrelationIDAsBytes option of the component). |  | byte\[\] |
| **JMSDeliveryMode** (common) Constant: [`JMS_HEADER_DELIVERY_MODE`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_DELIVERY_MODE) | The JMSDeliveryMode of the message: 1 (NON\_PERSISTENT) or 2 (PERSISTENT); when sending, also the names PERSISTENT and NON\_PERSISTENT. When sending, it is only used with preserveMessageQos. |  | int |
| **JMSDestination** (common) Constant: [`JMS_HEADER_DESTINATION`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_DESTINATION) | The JMSDestination of a received message: the queue or topic it was sent to. Not used when sending. |  | Destination |
| **JMSExpiration** (common) Constant: [`JMS_HEADER_EXPIRATION`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_EXPIRATION) | The JMSExpiration of the message: the time in milliseconds since the epoch at which it expires, or 0 if it does not expire. When sending, it is only used with preserveMessageQos. |  | long |
| **JMSPriority** (common) Constant: [`JMS_HEADER_PRIORITY`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_PRIORITY) | The JMSPriority of the message, from 0 (lowest) to 9 (highest). When sending, it is only used with preserveMessageQos. |  | int |
| **JMSRedelivered** (common) Constant: [`JMS_HEADER_REDELIVERED`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_REDELIVERED) | Whether a received message is a redelivery of a message that was delivered before but not acknowledged (JMSRedelivered). |  | boolean |
| **JMSTimestamp** (common) Constant: [`JMS_HEADER_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_TIMESTAMP) | The JMSTimestamp of a received message: the time in milliseconds since the epoch at which it was handed to the JMS provider to be sent. Not used when sending. |  | long |
| **JMSReplyTo** (common) Constant: [`JMS_HEADER_REPLY_TO`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_REPLY_TO) | The JMS reply-to destination. On an incoming message this is the jakarta.jms.Destination of the JMS message. When set on an outgoing message it may also be a String holding the destination name, which is normalized and converted to a jakarta.jms.Destination. |  | Destination or String |
| **JMSType** (common) Constant: [`JMS_HEADER_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_TYPE) | The JMSType of the message: a message type identifier that the sending application sets. |  | String |
| **JMSXUserID** (common) Constant: [`JMS_HEADER_XUSER_ID`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_HEADER_XUSER_ID) | The JMSXUserID property of a received message: the identity of the user that sent it, as set by the JMS provider. It is only sent as a JMS property when includeAllJMSXProperties is enabled. |  | String |
| **CamelJmsMessageType** (common) Constant: [`JMS_MESSAGE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_MESSAGE_TYPE) | 
The JMS message type (Bytes, Map, Object, Stream or Text) to send the message as, instead of the jmsMessageType option or the type that Camel chooses from the message body.

Enum values:

-   Bytes
    
-   Map
    
-   Object
    
-   Stream
    
-   Text
    
-   Blob
    





 |  | JmsMessageType |
| **CamelJmsRequestTimeout** (producer) Constant: [`JMS_REQUEST_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#JMS_REQUEST_TIMEOUT) | The time in milliseconds to wait for the reply of this message with request/reply over JMS (InOut), instead of the requestTimeout option. | 20000 | long |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-jms/latest/org/apache/camel/component/jms/JmsConstants.html#MESSAGE_TIMESTAMP) | The JMSTimestamp of a received message, as the timestamp of the Camel message: the time in milliseconds since the epoch at which it was handed to the JMS provider to be sent. |  | long |

## Message Body

The message body at each side of the JMS component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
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

## Examples

JMS is used in many examples for other components as well. But we provide a few samples below to get started.

### Receiving from JMS

In the following sample, we configure a route that receives JMS messages and routes the message to a POJO:

-   Java
    
-   XML
    
-   YAML
    

```java
from("jms:queue:foo")
  .to("bean:myBusinessLogic");
```

```xml
<route>
  <from uri="jms:queue:foo"/>
  <to uri="bean:myBusinessLogic"/>
</route>
```

```yaml
- route:
    from:
      uri: jms:queue:foo
      steps:
        - to:
            uri: bean:myBusinessLogic
```

### Sending a request and waiting for the reply

To send a request and wait for its reply, the caller sends with the `InOut` exchange pattern, and the service is a route that consumes the queue: the body at the end of its route is the reply. You do not need to set `replyTo` or a `JMSReplyTo` header: Camel uses a temporary reply queue by default and sets `JMSReplyTo` itself. Set `replyTo` for a fixed (shared or exclusive) reply queue, see [Request-reply over JMS](others/jms-request-reply.html#_request_reply_over_jms). With `variableReceive`, the reply goes into a variable, and the body is kept:

-   Java
    
-   XML
    
-   YAML
    

```java
from("timer:order?repeatCount=1")
  .setBody(constant("{\"orderId\": \"ORD-1001\", \"sku\": \"CAMEL-MUG\"}"))
  .setExchangePattern(ExchangePattern.InOut)
  .toV("jms:queue:stock", null, "stockReply")
  .log("Order ${body} got the reply ${variable.stockReply}");

from("jms:queue:stock")
  .log("Stock service got ${body}")
  .setBody(constant("{\"reserved\": true}"));
```

```xml
<route>
  <from uri="timer:order?repeatCount=1"/>
  <setBody>
    <constant>{"orderId": "ORD-1001", "sku": "CAMEL-MUG"}</constant>
  </setBody>
  <to uri="jms:queue:stock" pattern="InOut" variableReceive="stockReply"/>
  <log message="Order ${body} got the reply ${variable.stockReply}"/>
</route>
<route>
  <from uri="jms:queue:stock"/>
  <log message="Stock service got ${body}"/>
  <setBody>
    <constant>{"reserved": true}</constant>
  </setBody>
</route>
```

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
                expression: '{"orderId": "ORD-1001", "sku": "CAMEL-MUG"}'
        - to:
            uri: jms:queue:stock
            pattern: InOut
            variableReceive: stockReply
        - log:
            message: "Order ${body} got the reply ${variable.stockReply}"
- route:
    from:
      uri: jms:queue:stock
      steps:
        - log:
            message: "Stock service got ${body}"
        - setBody:
            expression:
              constant:
                expression: '{"reserved": true}'
```

> **Note**
> In Java, `setExchangePattern(ExchangePattern.InOut)` keeps the exchange `InOut` for the rest of the route, while `pattern` on the XML and YAML `to` applies to that send only. Here it makes no difference, as only a `log` follows; with another `to("jms:…​")` later in the route, set the pattern back with `setExchangePattern(ExchangePattern.InOnly)`, or use `to(ExchangePattern.InOut, "jms:…​")`, which applies to that send only.

The reply queue can also be shared or exclusive: see [Request-reply over JMS](others/jms-request-reply.html#_request_reply_over_jms).

### Routing JMS messages

You can use any of the EIP patterns so the route can be context based. For example, here’s how to filter an order topic for the big spenders:

-   Java
    
-   XML
    
-   YAML
    

```java
from("jms:topic:OrdersTopic")
  .filter().method("myBean", "isGoldCustomer")
  .to("jms:queue:BigSpendersQueue");
```

```xml
<route>
  <from uri="jms:topic:OrdersTopic"/>
  <filter>
    <method ref="myBean" method="isGoldCustomer"/>
    <to uri="jms:queue:BigSpendersQueue"/>
  </filter>
</route>
```

```yaml
- route:
    from:
      uri: jms:topic:OrdersTopic
      steps:
        - filter:
            method:
              ref: myBean
              method: isGoldCustomer
            steps:
              - to:
                  uri: jms:queue:BigSpendersQueue
```

### Sending to JMS

In the sample below, we poll a file folder and send the file content to a JMS topic. As we want the content of the file as a `TextMessage` instead of a `BytesMessage`, we need to convert the body to a `String`:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file://orders")
  .convertBodyTo(String.class)
  .to("jms:topic:OrdersTopic");
```

```xml
<route>
  <from uri="file://orders"/>
  <convertBodyTo type="String"/>
  <to uri="jms:topic:OrdersTopic"/>
</route>
```

```yaml
- route:
    from:
      uri: file://orders
      steps:
        - convertBodyTo:
            type: String
        - to:
            uri: jms:topic:OrdersTopic
```

### Using Annotations

Camel also has annotations, so you can use [POJO Consuming](../../manual/pojo-consuming.md) and [POJO Producing](../../manual/pojo-producing.md).

### Other Examples

JMS appears in many of the examples for other components and EIP patterns, as well in this Camel documentation. So feel free to browse the documentation.

### Using JMS as a Dead Letter Queue storing Exchange

Normally, when using [JMS](#) as the transport, it only transfers the body and headers as the payload. If you want to use [JMS](#) with a [Dead Letter Channel](eips/dead-letter-channel.md), using a JMS queue as the Dead Letter Queue, then normally the caused Exception is not stored in the JMS message. You can, however, use the `transferExchange` option on the JMS dead letter queue to instruct Camel to store the entire Exchange in the queue as a `jakarta.jms.ObjectMessage` that holds a `org.apache.camel.support.DefaultExchangeHolder`. This allows you to consume from the Dead Letter Queue and retrieve the caused exception from the Exchange property with the key `Exchange.EXCEPTION_CAUGHT`. The demo below illustrates this:

_Java-only: `errorHandler` configuration is Java DSL specific_

```java
// setup error handler to use JMS as queue and store the entire Exchange
errorHandler(deadLetterChannel("jms:queue:dead?transferExchange=true"));
```

Then you can consume from the JMS queue and analyze the problem:

-   Java
    
-   XML
    
-   YAML
    

```java
from("jms:queue:dead").to("bean:myErrorAnalyzer");
```

```xml
<route>
  <from uri="jms:queue:dead"/>
  <to uri="bean:myErrorAnalyzer"/>
</route>
```

```yaml
- route:
    from:
      uri: jms:queue:dead
      steps:
        - to:
            uri: bean:myErrorAnalyzer
```

And in the `myErrorAnalyzer` bean:

_Java-only: programmatic access to exchange properties and exception_

```java
String body = exchange.getIn().getBody();
Exception cause = exchange.getProperty(Exchange.EXCEPTION_CAUGHT, Exception.class);
// the cause message is
String problem = cause.getMessage();
```

### Using JMS as a Dead Letter Channel storing error only

You can use JMS to store the cause error message or to store a custom body, which you can initialize yourself. The following example uses the Message Translator EIP to do a transformation on the failed exchange before it is moved to the [JMS](#) dead letter queue:

_Java-only: `errorHandler` and `exceptionMessage()` are Java DSL specific_

```java
// we sent it to a seda dead queue first
errorHandler(deadLetterChannel("seda:dead"));

// and on the seda dead queue we can do the custom transformation before its sent to the JMS queue
from("seda:dead").transform(exceptionMessage()).to("jms:queue:dead");
```

Here we only store the original cause error message in the transform. You can, however, use any Expression to send whatever you like. For example, you can invoke a method on a Bean or use a custom processor.

## Usage

These topics have their own pages:

-   [Request-Reply](others/jms-request-reply.md) - JMSReplyTo, temporary, shared and exclusive reply queues, time to live, late replies and request timeouts
    
-   [Message Mapping](others/jms-message-mapping.md) - How JMS messages map to Camel messages and back: body types, headers, a custom MessageConverter
    
-   [Consumers and Transactions](others/jms-consumer.md) - Durable subscriptions, concurrent consumers and prefetch, acknowledgement modes, transactions, connection errors
    

### Quality of service

By default, the JMS provider sets the priority, the delivery mode and the expiration of the messages that the producer sends, with its own defaults. The `JMSPriority`, `JMSDeliveryMode` and `JMSExpiration` headers of the Camel message are not used. Two options change that:

-   `preserveMessageQos=true`: the producer sends each message with the values of these headers. You can set all of them or only some. `JMSPriority` is 0 (lowest) to 9 (highest), `JMSDeliveryMode` is `1` or `NON_PERSISTENT`, or `2` or `PERSISTENT`, and `JMSExpiration` is the time in milliseconds since the epoch at which the message expires (not a time to live). Without a `JMSExpiration` header, the `timeToLive` of the endpoint is used.
    
-   `explicitQosEnabled=true`: the producer sends the messages with the `priority`, `deliveryMode` (or `deliveryPersistent`) and `timeToLive` options of the endpoint. Setting one of these options turns it on, unless `explicitQosEnabled` is set as well.
    

For example, to send one message with the highest priority:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:urgent")
    .setHeader("JMSPriority", constant(9))
    .to("jms:queue:orders?preserveMessageQos=true");
```

```xml
<route>
    <from uri="direct:urgent"/>
    <setHeader name="JMSPriority">
        <constant>9</constant>
    </setHeader>
    <to uri="jms:queue:orders?preserveMessageQos=true"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:urgent
      steps:
        - setHeader:
            name: JMSPriority
            expression:
              constant:
                expression: "9"
        - to:
            uri: jms:queue:orders
            parameters:
              preserveMessageQos: true
```

To send all the messages of an endpoint with the same values, set the options of the endpoint instead, such as `jms:queue:orders?priority=9&timeToLive=60000`.

With `preserveMessageQos=true`, a message without a `JMSDeliveryMode` or `JMSPriority` header is sent with the values of the JMS message (`PERSISTENT` and the default priority of the JMS provider), not with the `deliveryMode`, `deliveryPersistent` or `priority` options of the endpoint, and the `deliveryDelay` option is not applied. This is tracked in [CAMEL-27885](https://issues.apache.org/jira/browse/CAMEL-27885).

### Reuse endpoint and send to different destinations computed at runtime

If you need to send messages to a lot of different JMS destinations, it makes sense to reuse a JMS endpoint and specify the real destination in a message header. This allows Camel to reuse the same endpoint, but send to different destinations. This greatly reduces the number of endpoints created and economizes on memory and thread resources.

You can specify the destination in the following headers:

  
| Header | Type | Description |
| --- | --- | --- |
| `CamelJmsDestination` | `jakarta.jms.Destination` | A destination object. |
| `CamelJmsDestinationName` | `String` | The destination name. |

For example, the following route shows how you can compute a destination at run time and use it to override the destination appearing in the JMS URL:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file://inbox")
  .to("bean:computeDestination")
  .to("activemq:queue:dummy");
```

```xml
<route>
  <from uri="file://inbox"/>
  <to uri="bean:computeDestination"/>
  <to uri="activemq:queue:dummy"/>
</route>
```

```yaml
- route:
    from:
      uri: file://inbox
      steps:
        - to:
            uri: bean:computeDestination
        - to:
            uri: activemq:queue:dummy
```

The queue name, `dummy`, is just a placeholder. It must be provided as part of the JMS endpoint URL, but it will be ignored in this example.

In the `computeDestination` bean, specify the real destination by setting the `CamelJmsDestinationName` header as follows:

_Java-only: bean method that sets the destination header programmatically_

```java
public void setJmsHeader(Exchange exchange) {
   String id = ....
   exchange.getIn().setHeader("CamelJmsDestinationName", "order:" + id);
}
```

Then Camel will read this header and use it as the destination instead of the one configured on the endpoint. So, in this example Camel sends the message to `activemq:queue:order:2`, assuming the `id` value was 2.

If both the `CamelJmsDestination` and the `CamelJmsDestinationName` headers are set, `CamelJmsDestination` takes priority. Keep in mind that the JMS producer removes both `CamelJmsDestination` and `CamelJmsDestinationName` headers from the exchange and do not propagate them to the created JMS message to avoid the accidental loops in the routes (in scenarios when the message will be forwarded to another JMS endpoint).

### Browsing a queue

A `jms` endpoint of a queue is a browsable endpoint: it reads the messages of the queue with a JMS `QueueBrowser`, which does not consume them. A topic cannot be browsed. The `browseLimit` option (100 by default, `0` for no limit) is the maximum number of messages that browsing reads into memory and returns. When the endpoint has a `selector`, only the matching messages are browsed.

_Java-only: browsing the messages of a queue_

```java
BrowsableEndpoint endpoint = context.getEndpoint("jms:queue:orders?browseLimit=10", BrowsableEndpoint.class);
for (Exchange exchange : endpoint.getExchanges()) {
    log.info("Pending order: {}", exchange.getMessage().getBody(String.class));
}
```

The Camel CLI browses the queues of the `jms` endpoints of a running integration with `camel cmd browse`, for example `camel cmd browse --endpoint=jms:queue:orders`.

The [Browse](browse-component.md) component is not for JMS queues: it keeps the exchanges that were sent to a `browse:` endpoint in memory.

### Configuring different JMS providers

You can configure as many JMS component instances as you wish, each with its own connection factory, and give each a unique name. For example, a component named `artemis`, with the `pooledCF` connection factory from _Connecting to a broker_ above:

-   Application properties
    
-   Spring XML
    

```properties
camel.beans.artemis = #class:org.apache.camel.component.jms.JmsComponent
camel.beans.artemis.connectionFactory = #bean:pooledCF
```

```xml
<bean id="artemis" class="org.apache.camel.component.jms.JmsComponent">
  <property name="connectionFactory" ref="pooledCF"/>
</bean>
```

Once you have a named JMS component, you can refer to destinations of that component with its name as the scheme, for example `artemis:[queue:|topic:]destinationName`. Camel looks up the component by that name in the registry. You can do the same for other JMS providers, such as IBM MQ or TIBCO EMS.

#### Using JNDI to find the ConnectionFactory

If you are using a J2EE container, you might need to look up JNDI to find the JMS `ConnectionFactory` rather than use the usual `<bean>` mechanism in Spring. You can do this using Spring’s factory bean or the new Spring XML namespace. For example:

```xml
<bean id="weblogic" class="org.apache.camel.component.jms.JmsComponent">
  <property name="connectionFactory" ref="myConnectionFactory"/>
</bean>

<jee:jndi-lookup id="myConnectionFactory" jndi-name="jms/connectionFactory"/>
```

See [The jee schema](http://static.springsource.org/spring/docs/3.0.x/spring-framework-reference/html/xsd-config.html#xsd-config-body-schemas-jee) in the Spring reference documentation for more details about JNDI lookup.

### Sending while the broker cannot be reached

When the producer cannot reach the broker, the send fails with the exception of the JMS client, and the error handler of the route handles it. Camel does not keep the message to send it later.

To try again, set redelivery on the error handler, such as `maximumRedeliveries(-1)` with a `redeliveryDelay`. The redelivery waits in the thread of the route (unless `asyncDelayedRedelivery` is enabled), so with one consumer thread the following messages wait too and stay in order. Or let the JMS client wait for the connection, such as the `failover:` transport of ActiveMQ Classic, which blocks a send until it is connected again.

A message that must not be lost when the application stops should come from a transacted or acknowledged source, so that it is not taken from there before it is sent.

### Setting JMS provider options on the destination

Some JMS providers, like IBM’s WebSphere MQ, need options to be set on the JMS destination. For example, you may need to specify the `targetClient` option. Since `targetClient` is a WebSphere MQ option and not a Camel URI option, you need to set that on the JMS destination name like so:

-   Java
    
-   XML
    
-   YAML
    

```java
// ...
.setHeader("CamelJmsDestinationName", constant("queue:///MY_QUEUE?targetClient=1"))
.to("wmq:queue:MY_QUEUE?useMessageIDAsCorrelationID=true");
```

```xml
<!-- ... -->
<setHeader name="CamelJmsDestinationName">
  <constant>queue:///MY_QUEUE?targetClient=1</constant>
</setHeader>
<to uri="wmq:queue:MY_QUEUE?useMessageIDAsCorrelationID=true"/>
```

```yaml
# ...
- setHeader:
    name: CamelJmsDestinationName
    constant: "queue:///MY_QUEUE?targetClient=1"
- to:
    uri: wmq:queue:MY_QUEUE
    parameters:
      useMessageIDAsCorrelationID: true
```

Some versions of WMQ won’t accept this option on the destination name, and you will get an exception like:

com.ibm.msg.client.jms.DetailedJMSException: JMSCC0005: The specified
value 'MY\_QUEUE?targetClient=1' is not allowed for
'XMSC\_DESTINATION\_NAME'

A workaround is to use a custom DestinationResolver:

_Java-only: programmatic JMS component configuration with custom \`DestinationResolver\`_

```java
JmsComponent wmq = new JmsComponent(connectionFactory);

wmq.setDestinationResolver((session, destinationName, pubSubDomain) -> {
    return session.createQueue("queue:///" + destinationName + "?targetClient=1");
});
```

Do not cast the session to an IBM MQ class such as `MQQueueSession`. A pooled connection factory (`JmsPoolConnectionFactory`) or Spring’s `CachingConnectionFactory` hands out a wrapper or a proxy of the session, so the cast fails with a `ClassCastException`. The wrapper passes `createQueue` on to the IBM MQ session, which parses the `queue:///` name itself.