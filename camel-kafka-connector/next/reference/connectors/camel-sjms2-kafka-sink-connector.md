# camel-sjms2-kafka-connector sink configuration

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Connector Description: Send and receive messages to/from a JMS Queue or Topic using plain JMS 2.x API.

When using camel-sjms2-kafka-connector as sink make sure to use the following Maven dependency to have support for the connector:

```xml
<dependency>
  <groupId>org.apache.camel.kafkaconnector</groupId>
  <artifactId>camel-sjms2-kafka-connector</artifactId>
  <version>x.x.x</version>
  <!-- use the same version as your Camel Kafka connector version -->
</dependency>
```

To use this sink connector in Kafka connect you’ll need to set the following connector.class

```java
connector.class=org.apache.camel.kafkaconnector.sjms2.CamelSjms2SinkConnector
```

The camel-sjms2 sink connector supports 50 options, which are listed below.

   
| Name | Description | Default | Priority |
| --- | --- | --- | --- |
| **camel.sink.path.destinationType** | 
The kind of destination to use One of: \[queue\] \[topic\].

Enum values:

-   queue
    
-   topic
    





 | "queue" | MEDIUM |
| **camel.sink.path.destinationName** | **Required** DestinationName is a JMS queue or topic name. By default, the destinationName is interpreted as a queue name. |  | HIGH |
| **camel.sink.endpoint.acknowledgementMode** | 

The JMS acknowledgement name, which is one of: SESSION\_TRANSACTED, CLIENT\_ACKNOWLEDGE, AUTO\_ACKNOWLEDGE, DUPS\_OK\_ACKNOWLEDGE One of: \[SESSION\_TRANSACTED\] \[CLIENT\_ACKNOWLEDGE\] \[AUTO\_ACKNOWLEDGE\] \[DUPS\_OK\_ACKNOWLEDGE\].

Enum values:

-   SESSION\_TRANSACTED
    
-   CLIENT\_ACKNOWLEDGE
    
-   AUTO\_ACKNOWLEDGE
    
-   DUPS\_OK\_ACKNOWLEDGE
    





 | "AUTO\_ACKNOWLEDGE" | MEDIUM |
| **camel.sink.endpoint.connectionFactory** | The connection factory to be use. A connection factory must be configured either on the component or endpoint. |  | MEDIUM |
| **camel.sink.endpoint.disableReplyTo** | Specifies whether Camel ignores the JMSReplyTo header in messages. If true, Camel does not send a reply back to the destination specified in the JMSReplyTo header. You can use this option if you want Camel to consume from a route and you do not want Camel to automatically send back a reply message because another component in your code handles the reply message. You can also use this option if you want to use Camel as a proxy between different message brokers and you want to route message from one system to another. | false | MEDIUM |
| **camel.sink.endpoint.replyTo** | Provides an explicit ReplyTo destination (overrides any incoming value of Message.getJMSReplyTo() in consumer). |  | MEDIUM |
| **camel.sink.endpoint.testConnectionOnStartup** | Specifies whether to test the connection on startup. This ensures that when Camel starts that all the JMS consumers have a valid connection to the JMS broker. If a connection cannot be granted then Camel throws an exception on startup. This ensures that Camel is not started with failed connections. The JMS producers is tested as well. | false | MEDIUM |
| **camel.sink.endpoint.deliveryMode** | 

Specifies the delivery mode to be used. Possible values are those defined by jakarta.jms.DeliveryMode. NON\_PERSISTENT = 1 and PERSISTENT = 2. One of: \[1\] \[2\].

Enum values:

-   1
    
-   2
    





 |  | MEDIUM |
| **camel.sink.endpoint.deliveryPersistent** | Specifies whether persistent delivery is used by default. | true | MEDIUM |
| **camel.sink.endpoint.priority** | 

Values greater than 1 specify the message priority when sending (where 1 is the lowest priority and 9 is the highest). The explicitQosEnabled option must also be enabled in order for this option to have any effect. One of: \[1\] \[2\] \[3\] \[4\] \[5\] \[6\] \[7\] \[8\] \[9\].

Enum values:

-   1
    
-   2
    
-   3
    
-   4
    
-   5
    
-   6
    
-   7
    
-   8
    
-   9
    





 | 4 | MEDIUM |
| **camel.sink.endpoint.replyToConcurrentConsumers** | Specifies the default number of concurrent consumers when doing request/reply over JMS. | 1 | MEDIUM |
| **camel.sink.endpoint.replyToOverride** | Provides an explicit ReplyTo destination in the JMS message, which overrides the setting of replyTo. It is useful if you want to forward the message to a remote Queue and receive the reply message from the ReplyTo destination. |  | MEDIUM |
| **camel.sink.endpoint.replyToType** | 

Allows for explicitly specifying which kind of strategy to use for replyTo queues when doing request/reply over JMS. Possible values are: Temporary or Exclusive. By default Camel will use temporary queues. However if replyTo has been configured, then Exclusive is used. One of: \[Temporary\] \[Exclusive\].

Enum values:

-   Temporary
    
-   Exclusive
    





 |  | MEDIUM |
| **camel.sink.endpoint.requestTimeout** | The timeout for waiting for a reply when using the InOut Exchange Pattern (in milliseconds). The default is 20 seconds. You can include the header CamelJmsRequestTimeout to override this endpoint configured timeout value, and thus have per message individual timeout values. See also the requestTimeoutCheckerInterval option. | 20000L | MEDIUM |
| **camel.sink.endpoint.timeToLive** | When sending messages, specifies the time-to-live of the message (in milliseconds). | \-1L | MEDIUM |
| **camel.sink.endpoint.allowNullBody** | Whether to allow sending messages with no body. If this option is false and the message body is null, then an JMSException is thrown. | true | MEDIUM |
| **camel.sink.endpoint.disableTimeToLive** | Use this option to force disabling time to live. For example when you do request/reply over JMS, then Camel will by default use the requestTimeout value as time to live on the message being sent. The problem is that the sender and receiver systems have to have their clocks synchronized, so they are in sync. This is not always so easy to archive. So you can use disableTimeToLive=true to not set a time to live value on the sent message. Then the message will not expire on the receiver system. See below in section About time to live for more details. | false | MEDIUM |
| **camel.sink.endpoint.explicitQosEnabled** | Set if the deliveryMode, priority or timeToLive qualities of service should be used when sending messages. This option is based on Spring’s JmsTemplate. The deliveryMode, priority and timeToLive options are applied to the current endpoint. This contrasts with the preserveMessageQos option, which operates at message granularity, reading QoS properties exclusively from the Camel In message headers. | "false" | MEDIUM |
| **camel.sink.endpoint.lazyStartProducer** | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | MEDIUM |
| **camel.sink.endpoint.preserveMessageQos** | Set to true, if you want to send message using the QoS settings specified on the message, instead of the QoS settings on the JMS endpoint. The following three headers are considered JMSPriority, JMSDeliveryMode, and JMSExpiration. You can provide all or only some of them. If not provided, Camel will fall back to use the values from the endpoint instead. So, when using this option, the headers override the values from the endpoint. The explicitQosEnabled option, by contrast, will only use options set on the endpoint, and not values from the message header. | false | MEDIUM |
| **camel.sink.endpoint.asyncStartListener** | Whether to startup the consumer message listener asynchronously, when starting a route. For example if a JmsConsumer cannot get a connection to a remote JMS broker, then it may block while retrying and/or fail over. This will cause Camel to block while starting routes. By setting this option to true, you will let routes startup, while the JmsConsumer connects to the JMS broker using a dedicated thread in asynchronous mode. If this option is used, then beware that if the connection could not be established, then an exception is logged at WARN level, and the consumer will not be able to receive messages; You can then restart the route to retry. | false | MEDIUM |
| **camel.sink.endpoint.asyncStopListener** | Whether to stop the consumer message listener asynchronously, when stopping a route. | false | MEDIUM |
| **camel.sink.endpoint.destinationCreationStrategy** | To use a custom DestinationCreationStrategy. |  | MEDIUM |
| **camel.sink.endpoint.exceptionListener** | Specifies the JMS Exception Listener that is to be notified of any underlying JMS exceptions. |  | MEDIUM |
| **camel.sink.endpoint.headerFilterStrategy** | To use a custom HeaderFilterStrategy to filter header to and from Camel message. |  | MEDIUM |
| **camel.sink.endpoint.includeAllJMSXProperties** | Whether to include all JMSXxxx properties when mapping from JMS to Camel Message. Setting this to true will include properties such as JMSXAppID, and JMSXUserID etc. Note: If you are using a custom headerFilterStrategy then this option does not apply. | false | MEDIUM |
| **camel.sink.endpoint.jmsKeyFormatStrategy** | Pluggable strategy for encoding and decoding JMS keys so they can be compliant with the JMS specification. Camel provides two implementations out of the box: default and passthrough. The default strategy will safely marshal dots and hyphens (. and -). The passthrough strategy leaves the key as is. Can be used for JMS brokers which do not care whether JMS header keys contain illegal characters. You can provide your own implementation of the org.apache.camel.component.jms.JmsKeyFormatStrategy and refer to it using the # notation. |  | MEDIUM |
| **camel.sink.endpoint.jmsMessageType** | 

Allows you to force the use of a specific jakarta.jms.Message implementation for sending JMS messages. Possible values are: Bytes, Map, Object, Stream, Text. By default, Camel would determine which JMS message type to use from the In body type. This option allows you to specify it. One of: \[Bytes\] \[Map\] \[Object\] \[Stream\] \[Text\].

Enum values:

-   Bytes
    
-   Map
    
-   Object
    
-   Stream
    
-   Text
    





 |  | MEDIUM |
| **camel.sink.endpoint.mapJmsMessage** | Specifies whether Camel should auto map the received JMS message to a suited payload type, such as jakarta.jms.TextMessage to a String etc. See section about how mapping works below for more details. | true | MEDIUM |
| **camel.sink.endpoint.messageCreatedStrategy** | To use the given MessageCreatedStrategy which are invoked when Camel creates new instances of jakarta.jms.Message objects when Camel is sending a JMS message. |  | MEDIUM |
| **camel.sink.endpoint.objectMessageEnabled** | Whether to enable sending and receiving JMS ObjectMessage. By default this is disabled because Java object serialization is a known source of security vulnerabilities. Enable this option only if you trust the source of the messages and need to send or receive Java serialized objects via JMS. When disabled, Camel will refuse to create or read JMS ObjectMessage instances. Options that rely on ObjectMessage internally (such as transferException) require this option to be enabled. | false | MEDIUM |
| **camel.sink.endpoint.recoveryInterval** | Specifies the interval between recovery attempts, i.e. when a connection is being refreshed, in milliseconds. The default is 5000 ms, that is, 5 seconds. | 5000L | MEDIUM |
| **camel.sink.endpoint.synchronous** | Sets whether synchronous processing should be strictly used. | false | MEDIUM |
| **camel.sink.endpoint.transferException** | If enabled and you are using Request Reply messaging (InOut) and an Exchange failed on the consumer side, then the caused Exception will be send back in response as a jakarta.jms.ObjectMessage. If the client is Camel, the returned Exception is rethrown. This allows you to use Camel JMS as a bridge in your routing - for example, using persistent queues to enable robust routing. Notice that if you also have transferExchange enabled, this option takes precedence. The caught exception is required to be serializable. The original Exception on the consumer side can be wrapped in an outer exception such as org.apache.camel.RuntimeCamelException when returned to the producer. Use this with caution as the data is using Java Object serialization and requires the received to be able to deserialize the data at Class level, which forces a strong coupling between the producers and consumer!. | false | MEDIUM |
| **camel.sink.endpoint.deserializationFilter** | Sets an ObjectInputFilter pattern (jdk.serialFilter syntax) applied as a defense-in-depth check on the class of the body returned by jakarta.jms.ObjectMessage.getObject(). The pattern is evaluated after the JMS provider has deserialized the payload, so this option alone does not prevent gadget-chain execution that happens inside the provider’s ObjectInputStream; to block such attacks, also configure the JMS provider’s own deserialization filter and/or the JVM-wide -Djdk.serialFilter. When this option is not set and no JVM-wide filter is configured, a conservative default filter denying java.net. and otherwise allowing java., javax. and org.apache.camel. is applied. |  | MEDIUM |
| **camel.sink.endpoint.transacted** | Specifies whether to use transacted mode. | false | MEDIUM |
| **camel.component.sjms2.clientId** | Sets the JMS client ID to use. Note that this value, if specified, must be unique and can only be used by a single JMS connection instance. It is typically only required for durable topic subscriptions. If using Apache ActiveMQ you may prefer to use Virtual Topics instead. |  | MEDIUM |
| **camel.component.sjms2.connectionFactory** | The connection factory to be use. A connection factory must be configured either on the component or endpoint. |  | MEDIUM |
| **camel.component.sjms2.lazyStartProducer** | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | MEDIUM |
| **camel.component.sjms2.autowiredEnabled** | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | MEDIUM |
| **camel.component.sjms2.destinationCreationStrategy** | To use a custom DestinationCreationStrategy. |  | MEDIUM |
| **camel.component.sjms2.exceptionListener** | Specifies the JMS Exception Listener that is to be notified of any underlying JMS exceptions. |  | MEDIUM |
| **camel.component.sjms2.jmsKeyFormatStrategy** | Pluggable strategy for encoding and decoding JMS keys so they can be compliant with the JMS specification. Camel provides one implementation out of the box: default. The default strategy will safely marshal dots and hyphens (. and -). Can be used for JMS brokers which do not care whether JMS header keys contain illegal characters. You can provide your own implementation of the org.apache.camel.component.jms.JmsKeyFormatStrategy and refer to it using the # notation. |  | MEDIUM |
| **camel.component.sjms2.messageCreatedStrategy** | To use the given MessageCreatedStrategy which are invoked when Camel creates new instances of jakarta.jms.Message objects when Camel is sending a JMS message. |  | MEDIUM |
| **camel.component.sjms2.objectMessageEnabled** | Whether to enable sending and receiving JMS ObjectMessage. By default this is disabled because Java object serialization is a known source of security vulnerabilities. Enable this option only if you trust the source of the messages and need to send or receive Java serialized objects via JMS. When disabled, Camel will refuse to create or read JMS ObjectMessage instances. Options that rely on ObjectMessage internally (such as transferException) require this option to be enabled. | false | MEDIUM |
| **camel.component.sjms2.recoveryInterval** | Specifies the interval between recovery attempts, i.e. when a connection is being refreshed, in milliseconds. The default is 5000 ms, that is, 5 seconds. | 5000L | MEDIUM |
| **camel.component.sjms2.replyToOnTimeoutMaxConcurrentConsumers** | Specifies the maximum number of concurrent consumers for continue routing when timeout occurred when using request/reply over JMS. | 1 | MEDIUM |
| **camel.component.sjms2.requestTimeoutCheckerInterval** | Configures how often Camel should check for timed out Exchanges when doing request/reply over JMS. By default Camel checks once per second. But if you must react faster when a timeout occurs, then you can lower this interval, to check more frequently. The timeout is determined by the option requestTimeout. | 1000L | MEDIUM |
| **camel.component.sjms2.headerFilterStrategy** | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | MEDIUM |
| **camel.component.sjms2.deserializationFilter** | Sets an ObjectInputFilter pattern (jdk.serialFilter syntax) applied as a defense-in-depth check on the class of the body returned by jakarta.jms.ObjectMessage.getObject(). The pattern is evaluated after the JMS provider has deserialized the payload, so this option alone does not prevent gadget-chain execution that happens inside the provider’s ObjectInputStream; to block such attacks, also configure the JMS provider’s own deserialization filter and/or the JVM-wide -Djdk.serialFilter. When this option is not set and no JVM-wide filter is configured, a conservative default filter denying java.net. and otherwise allowing java., javax. and org.apache.camel. is applied. |  | MEDIUM |

The camel-sjms2 sink connector has no converters out of the box.

The camel-sjms2 sink connector has no transforms out of the box.

The camel-sjms2 sink connector has no aggregation strategies out of the box.