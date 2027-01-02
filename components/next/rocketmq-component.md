# RocketMQ

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send and receive messages with [Apache RocketMQ](https://rocketmq.apache.org/), version 4 and 5.

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.20
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/rocketmq.md), [Quarkus](../../camel-quarkus/next/reference/extensions/rocketmq.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run rocketmq` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-rocketmq</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-rocketmq-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-rocketmq</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-rocketmq` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

One route sends orders, the other one works on them. When you start more copies of the second route, they share the work:

**Java**

```java
from("timer:shop?period=1000")
    .setBody(simple("Order ${exchangeId}"))
    .to("rocketmq:ORDERS?producerGroup=shop");

from("rocketmq:ORDERS?consumerGroup=stock")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:shop?period=1000"/>
    <setBody>
      <simple>Order ${exchangeId}</simple>
    </setBody>
    <to uri="rocketmq:ORDERS?producerGroup=shop"/>
  </route>
  <route>
    <from uri="rocketmq:ORDERS?consumerGroup=stock"/>
    <log message="${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:shop
      parameters:
        period: 1000
      steps:
        - setBody:
            expression:
              simple:
                expression: "Order ${exchangeId}"
        - to:
            uri: rocketmq:ORDERS
            parameters:
              producerGroup: shop

- route:
    from:
      uri: rocketmq:ORDERS
      parameters:
        consumerGroup: stock
      steps:
        - log:
            message: "${body}"
```

```properties
camel.component.rocketmq.namesrvAddr = localhost:9876
```

```bash
camel infra run rocketmq
```

-   `consumerGroup` and `producerGroup` are names that you choose. Both are needed
    
-   Each message goes to one consumer of a group. Another group gets all messages too
    
-   RocketMQ remembers how far a group is. A stopped application gets the messages that it missed
    
-   When the consumer starts before its topic exists, it can take half a minute until it gets the first message
    

## Get Only Some Messages

A message can have a tag, and a consumer can ask for some tags only. The broker does not send the others:

**Java**

```java
from("direct:order")
    .setHeader("CamelRocketMQOverrideTag", simple("${header.country}"))
    .to("rocketmq:ORDERS?producerGroup=shop");

from("rocketmq:ORDERS?consumerGroup=stock-europe&subscribeTags=DK || DE")
    .log("${header.CamelRocketMQTag}: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:order"/>
    <setHeader name="CamelRocketMQOverrideTag">
      <simple>${header.country}</simple>
    </setHeader>
    <to uri="rocketmq:ORDERS?producerGroup=shop"/>
  </route>
  <route>
    <from uri="rocketmq:ORDERS?consumerGroup=stock-europe&amp;
               subscribeTags=DK || DE"/>
    <log message="${header.CamelRocketMQTag}: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelRocketMQOverrideTag
            expression:
              simple:
                expression: "${header.country}"
        - to:
            uri: rocketmq:ORDERS
            parameters:
              producerGroup: shop

- route:
    from:
      uri: rocketmq:ORDERS
      parameters:
        consumerGroup: stock-europe
        subscribeTags: DK || DE
      steps:
        - log:
            message: "${header.CamelRocketMQTag}: ${body}"
```

-   All consumers of one group must ask for the same tags
    
-   With `messageSelectorType=sql`, the option `subscribeSql` is a condition, such as `TAGS = 'DK'`. The broker must allow this with `enablePropertyFilter=true`
    
-   The producer does not send the headers of the Camel message. Only the tag and the key travel with the body
    

## When a Message Fails

When the route fails, RocketMQ sends the message again: after 10 seconds, then 30 seconds, one minute, two minutes, and so on, up to two hours. After 16 times, it puts it into the topic `%DLQ%stock`, where `stock` is the consumer group. The header `CamelRocketMQReconsumeTimes` says how often the message has come before. See [Error handling](#_error_handling) for the details.

## Ask and Wait for the Answer

One route asks for a price, and another one answers:

**Java**

```java
from("direct:price")
    .to("rocketmq:PRICE_REQUESTS?exchangePattern=InOut"
        + "&producerGroup=shop&replyToTopic=PRICE_REPLIES"
        + "&replyToConsumerGroup=shop-replies")
    .log("${body}");

from("rocketmq:PRICE_REQUESTS?consumerGroup=prices")
    .setHeader("CamelRocketMQOverrideMessageKey", header("CamelRocketMQKey"))
    .setBody(simple("${body} costs 5 euro"))
    .to("rocketmq:PRICE_REPLIES?producerGroup=prices");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:price"/>
    <to uri="rocketmq:PRICE_REQUESTS?exchangePattern=InOut&amp;
             producerGroup=shop&amp;replyToTopic=PRICE_REPLIES&amp;
             replyToConsumerGroup=shop-replies"/>
    <log message="${body}"/>
  </route>
  <route>
    <from uri="rocketmq:PRICE_REQUESTS?consumerGroup=prices"/>
    <setHeader name="CamelRocketMQOverrideMessageKey">
      <header>CamelRocketMQKey</header>
    </setHeader>
    <setBody>
      <simple>${body} costs 5 euro</simple>
    </setBody>
    <to uri="rocketmq:PRICE_REPLIES?producerGroup=prices"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - to:
            uri: rocketmq:PRICE_REQUESTS
            parameters:
              exchangePattern: InOut
              producerGroup: shop
              replyToTopic: PRICE_REPLIES
              replyToConsumerGroup: shop-replies
        - log:
            message: "${body}"

- route:
    from:
      uri: rocketmq:PRICE_REQUESTS
      parameters:
        consumerGroup: prices
      steps:
        - setHeader:
            name: CamelRocketMQOverrideMessageKey
            expression:
              header:
                expression: CamelRocketMQKey
        - setBody:
            expression:
              simple:
                expression: "${body} costs 5 euro"
        - to:
            uri: rocketmq:PRICE_REPLIES
            parameters:
              producerGroup: prices
```

-   Camel gives each request a key. The answer must have the same key, so the second route copies it
    
-   Without an answer, the route fails after `requestTimeoutMillis` (10 seconds)
    
-   Create both topics before you start, see [Topics](#_topics). With new topics, the first answer comes too late
    
-   When several copies of your application ask, give each one its own `replyToConsumerGroup`. Otherwise, a copy can get the answer of another one
    

## Connect and Log In

Set the name servers and the login once, in `application.properties`. All endpoints use them:

```properties
camel.component.rocketmq.namesrvAddr = rocketmq1.example.com:9876;rocketmq2.example.com:9876
camel.component.rocketmq.accessKey = orders
camel.component.rocketmq.secretKey = {{env:ROCKETMQ_SECRET}}
```

`accessKey` is the name of the user, and `secretKey` the password. Without them, a broker that wants a login says `CODE: 16 DESC: username cannot be null`.

The name server tells Camel the address of each broker, and Camel connects to this address. So it must be one that your application can reach. `brokerIP1` in the configuration of the broker sets it.

## Topics

By default, the broker creates a topic with the first message. In production, this is often turned off (`autoCreateTopicEnable=false`), and sending fails with `No route info of this topic`. This creates a topic:

```bash
mqadmin updateTopic -n rocketmq1.example.com:9876 -c DefaultCluster -t ORDERS
```

## The exact rules

The rest of the page is for looking up.

## Topic, Tag and Key of a Message

These headers change a message that the producer sends:

 
| Header | What it sets |
| --- | --- |
| `CamelRocketMQOverrideTopicName` | The topic, in place of the one of the endpoint |
| `CamelRocketMQOverrideTag` | The tag, in place of `sendTag` |
| `CamelRocketMQOverrideMessageKey` | The key, by which you can find the message in the tools of RocketMQ |

## Error handling

The consumer acknowledges a message to RocketMQ (`CONSUME_SUCCESS`) when the exchange completes. When the exchange fails, or is marked rollback only, the consumer answers `RECONSUME_LATER`, and RocketMQ delivers the message again with an increasing delay, up to the maximum reconsume times of the consumer group (16 by default); after that the message goes to the dead letter queue of the consumer group. To acknowledge a message whose processing failed, handle the exception in the route, for example with `onException(...).handled(true)`.

## URI format

```
rocketmq:topic[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (20) | [Message Headers](#_generated_headers) (20) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The RocketMQ endpoint is configured using URI syntax:

```
rocketmq:topicName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **topicName** (common) | **Required** The name of the topic. The consumer subscribes to this topic, and the producer sends to it unless the CamelRocketMQOverrideTopicName header names another topic. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **accessChannel** (common) | 
The access channel of the RocketMQ client: LOCAL for an Apache RocketMQ cluster, or CLOUD for a RocketMQ service of a cloud provider. With CLOUD the message traces go to a trace topic per region, in the format of the cloud service.

Enum values:

-   LOCAL
    
-   CLOUD
    





 | LOCAL | String |
| **enableTrace** (common) | Whether the producer and the consumer record message traces, which the RocketMQ client sends to the trace topic RMQ\_SYS\_TRACE\_TOPIC. | false | boolean |
| **namespace** (common) | The namespace of the topics and groups, which the RocketMQ client sends with each request. Set it for a RocketMQ instance that uses namespaces, such as a serverless instance. |  | String |
| **namesrvAddr** (common) | The address of the RocketMQ name server, as host:port. Separate several name servers with a semicolon. | localhost:9876 | String |
| **consumerGroup** (consumer) | The consumer group of the consumer. The consumers of a group share the messages of the topic, and each message goes to one of them. The consumer fails to start if it is not set. |  | String |
| **messageSelectorType** (consumer) | 

How the consumer selects the messages of the topic that it receives: tag uses the subscribeTags option, and sql uses the subscribeSql option.

Enum values:

-   tag
    
-   sql
    





 | tag | String |
| **subscribeSql** (consumer) | The SQL92 expression on the message properties that selects the messages that the consumer receives, when messageSelectorType is sql. The broker must have enablePropertyFilter set to true. The default 1 = 1 receives all messages. | 1 = 1 | String |
| **subscribeTags** (consumer) | The tags of the messages that the consumer receives, when messageSelectorType is tag. Separate several tags with ||, for example TagA||TagB. The default \* receives all messages. | \* | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **producerGroup** (producer) | The producer group of the producer. The producer fails to start if it is not set. |  | String |
| **replyToConsumerGroup** (producer) | The consumer group that receives the replies on replyToTopic, required with replyToTopic. Use a group per producer: in a shared group a reply can reach another producer, which ignores it, and the exchange times out. |  | String |
| **replyToTopic** (producer) | The topic on which the producer receives the reply of an InOut exchange. The reply must carry the keys of the request, one of which the producer generates to match the reply. If not set, an InOut exchange does not wait for a reply. |  | String |
| **sendTag** (producer) | The tag of each message that the producer sends. The CamelRocketMQOverrideTag header replaces it. If not set, the messages are sent with an empty tag. |  | String |
| **waitForSendResult** (producer) | Whether the producer waits for the send result before the exchange continues. When true, a send that fails, or whose status is not SEND\_OK, fails the exchange. When false, an InOnly exchange continues as soon as the message is handed to the RocketMQ client, and a failed send is only logged. An InOut exchange always waits for the send result, and for the reply when replyToTopic is set. | true | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **requestTimeoutCheckerIntervalMillis** (producer (advanced)) | How often, in milliseconds, the producer checks for InOut exchanges whose requestTimeoutMillis has passed. A timeout can be detected up to this interval late. | 1000 | long |
| **requestTimeoutMillis** (producer (advanced)) | How long, in milliseconds, the producer waits for the reply of an InOut exchange on replyToTopic before it fails the exchange with an ExchangeTimedOutException. A value of 0 or less waits for Integer.MAX\_VALUE milliseconds (about 24 days). | 10000 | long |
| **accessKey** (security) | The access key of the RocketMQ ACL credentials. The producer and the consumer sign their requests only when both accessKey and secretKey are set. |  | String |
| **secretKey** (security) | The secret key of the RocketMQ ACL credentials. The producer and the consumer sign their requests only when both accessKey and secretKey are set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.rocketmq.`

All 20 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **accessChannel** (common) | 
The access channel of the RocketMQ client: LOCAL for an Apache RocketMQ cluster, or CLOUD for a RocketMQ service of a cloud provider. With CLOUD the message traces go to a trace topic per region, in the format of the cloud service.

Enum values:

-   LOCAL
    
-   CLOUD
    





 | LOCAL | String |
| **enableTrace** (common) | Whether the producer and the consumer record message traces, which the RocketMQ client sends to the trace topic RMQ\_SYS\_TRACE\_TOPIC. | false | boolean |
| **namespace** (common) | The namespace of the topics and groups, which the RocketMQ client sends with each request. Set it for a RocketMQ instance that uses namespaces, such as a serverless instance. |  | String |
| **namesrvAddr** (common) | The address of the RocketMQ name server, as host:port. Separate several name servers with a semicolon. | localhost:9876 | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **consumerGroup** (consumer) | The consumer group of the consumer. The consumers of a group share the messages of the topic, and each message goes to one of them. The consumer fails to start if it is not set. |  | String |
| **messageSelectorType** (consumer) | 

How the consumer selects the messages of the topic that it receives: tag uses the subscribeTags option, and sql uses the subscribeSql option.

Enum values:

-   tag
    
-   sql
    





 | tag | String |
| **subscribeSql** (consumer) | The SQL92 expression on the message properties that selects the messages that the consumer receives, when messageSelectorType is sql. The broker must have enablePropertyFilter set to true. The default 1 = 1 receives all messages. | 1 = 1 | String |
| **subscribeTags** (consumer) | The tags of the messages that the consumer receives, when messageSelectorType is tag. Separate several tags with ||, for example TagA||TagB. The default \* receives all messages. | \* | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **producerGroup** (producer) | The producer group of the producer. The producer fails to start if it is not set. |  | String |
| **replyToConsumerGroup** (producer) | The consumer group that receives the replies on replyToTopic, required with replyToTopic. Use a group per producer: in a shared group a reply can reach another producer, which ignores it, and the exchange times out. |  | String |
| **replyToTopic** (producer) | The topic on which the producer receives the reply of an InOut exchange. The reply must carry the keys of the request, one of which the producer generates to match the reply. If not set, an InOut exchange does not wait for a reply. |  | String |
| **sendTag** (producer) | The tag of each message that the producer sends. The CamelRocketMQOverrideTag header replaces it. If not set, the messages are sent with an empty tag. |  | String |
| **waitForSendResult** (producer) | Whether the producer waits for the send result before the exchange continues. When true, a send that fails, or whose status is not SEND\_OK, fails the exchange. When false, an InOnly exchange continues as soon as the message is handed to the RocketMQ client, and a failed send is only logged. An InOut exchange always waits for the send result, and for the reply when replyToTopic is set. | true | boolean |
| **requestTimeoutCheckerIntervalMillis** (producer (advanced)) | How often, in milliseconds, the producer checks for InOut exchanges whose requestTimeoutMillis has passed. A timeout can be detected up to this interval late. | 1000 | long |
| **requestTimeoutMillis** (producer (advanced)) | How long, in milliseconds, the producer waits for the reply of an InOut exchange on replyToTopic before it fails the exchange with an ExchangeTimedOutException. A value of 0 or less waits for Integer.MAX\_VALUE milliseconds (about 24 days). | 10000 | long |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **accessKey** (security) | The access key of the RocketMQ ACL credentials. The producer and the consumer sign their requests only when both accessKey and secretKey are set. |  | String |
| **secretKey** (security) | The secret key of the RocketMQ ACL credentials. The producer and the consumer sign their requests only when both accessKey and secretKey are set. |  | String |

## Message Headers

The RocketMQ component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelRocketMQTopic** (common) Constant: [`TOPIC`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#TOPIC) | The topic of the message. The consumer sets it, and so does the producer for the reply of an InOut exchange. |  | String |
| **CamelRocketMQTag** (common) Constant: [`TAG`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#TAG) | The tag of the message, or null if it has none. |  | String |
| **CamelRocketMQKey** (common) Constant: [`KEY`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#KEY) | The keys of the message, separated by a space if there are several, or null if it has none. |  | String |
| **CamelRocketMQOverrideTopicName** (producer) Constant: [`OVERRIDE_TOPIC_NAME`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#OVERRIDE_TOPIC_NAME) | The topic to send the message to. It replaces the topic name of the endpoint. |  | String |
| **CamelRocketMQOverrideTag** (producer) Constant: [`OVERRIDE_TAG`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#OVERRIDE_TAG) | The tag of the message to send. It replaces the sendTag option. |  | String |
| **CamelRocketMQOverrideMessageKey** (producer) Constant: [`OVERRIDE_MESSAGE_KEY`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#OVERRIDE_MESSAGE_KEY) | The keys of the message to send, separated by a space if there are several. For an InOut exchange the producer adds a key that it generates to match the reply. |  | String |
| **CamelRocketMQBrokerName** (common) Constant: [`BROKER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#BROKER_NAME) | The name of the broker that holds the message queue of the message. |  | String |
| **CamelRocketMQQueueId** (common) Constant: [`QUEUE_ID`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#QUEUE_ID) | The ID of the message queue of the topic that holds the message. |  | int |
| **CamelRocketMQStoreSize** (common) Constant: [`STORE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#STORE_SIZE) | The size in bytes of the message as the broker stored it. |  | int |
| **CamelRocketMQQueueOffset** (common) Constant: [`QUEUE_OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#QUEUE_OFFSET) | The offset of the message in its message queue. |  | long |
| **CamelRocketMQSysFlag** (common) Constant: [`SYS_FLAG`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#SYS_FLAG) | The system flags of the message, a bit set that RocketMQ uses for compression and the transaction type. |  | int |
| **CamelRocketMQBornTimestamp** (common) Constant: [`BORN_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#BORN_TIMESTAMP) | The time when the producer sent the message, in milliseconds since the epoch. |  | long |
| **CamelRocketMQBornHost** (common) Constant: [`BORN_HOST`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#BORN_HOST) | The address of the producer client that sent the message. |  | SocketAddress |
| **CamelRocketMQStoreTimestamp** (common) Constant: [`STORE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#STORE_TIMESTAMP) | The time when the broker stored the message, in milliseconds since the epoch. |  | long |
| **CamelRocketMQStoreHost** (common) Constant: [`STORE_HOST`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#STORE_HOST) | The address of the broker that stored the message. |  | SocketAddress |
| **CamelRocketMQMsgId** (common) Constant: [`MSG_ID`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#MSG_ID) | The ID of the message: the unique ID that the producer client created for it, or else the offset message ID that the broker built from its address and the commit log offset. |  | String |
| **CamelRocketMQCommitLogOffset** (common) Constant: [`COMMIT_LOG_OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#COMMIT_LOG_OFFSET) | The physical offset of the message in the commit log of the broker. |  | long |
| **CamelRocketMQBodyCrc** (common) Constant: [`BODY_CRC`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#BODY_CRC) | The CRC32 checksum of the message body, which the broker computed when it stored the message. |  | int |
| **CamelRocketMQReconsumeTimes** (common) Constant: [`RECONSUME_TIMES`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#RECONSUME_TIMES) | How many times RocketMQ has delivered the message again after a failed consumption, 0 on the first delivery. |  | int |
| **CamelRocketMQPreparedTransactionOffset** (common) Constant: [`PREPARED_TRANSACTION_OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-rocketmq/latest/org/apache/camel/component/rocketmq/RocketMQConstants.html#PREPARED_TRANSACTION_OFFSET) | For a message of a transaction, the commit log offset of its prepared (half) message. |  | long |

## Message Body

The message body at each side of the RocketMQ component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` (`byte[]`) | The body of the RocketMQ message. The consumer does not reply: the body the route ends with is not sent back. |
| **Producer input** | `text`, `bytes`, `stream` or `file` | What converts to a byte array: text, bytes, a stream or a file, sent as the body of the message. A Map, a POJO, a number or no body fails, and the broker rejects an empty body: marshal it first. |
| **Producer output** | `unchanged` | The body is left as it was. With the InOut pattern and a replyToTopic, the producer waits for the reply and the body is the reply as a byte array.
Not known when `replyToTopic` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).