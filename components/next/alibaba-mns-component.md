# Alibaba Simple Message Queue (SMQ)

**Since Camel 4.23**

**Both producer and consumer are supported**

The Alibaba Cloud Simple Message Queue (SMQ, formerly MNS) component allows you to integrate with [Alibaba Cloud SMQ](https://www.alibabacloud.com/product/message-service) for queue and topic messaging.

> **Note**
> Alibaba Cloud recommends RocketMQ for new messaging workloads. SMQ remains supported, but evaluate [ApsaraMQ for RocketMQ](https://www.alibabacloud.com/product/mq) or the Camel RocketMQ component for greenfield projects.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-alibaba-mns</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

Queue endpoints:

```none
alibaba-mns:queueName[?options]
```

Topic endpoints:

```none
alibaba-mns:topic:topicName[?options]
```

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

The Alibaba Simple Message Queue (SMQ) component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Endpoint Options

The Alibaba Simple Message Queue (SMQ) endpoint is configured using URI syntax:

alibaba-mns:queueName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **queueName** (common) | **Required** The name of the queue, or of the topic for a topic endpoint such as alibaba-mns:topic:myTopic. The CamelAlibabaMnsQueueName exchange property replaces the name of the queue for sendMessage and deleteMessage. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **accountEndpoint** (common) | **Required** The endpoint of Simple Message Queue for the Alibaba Cloud account, for example [https://123456.mns.cn-hangzhou.aliyuncs.com](https://123456.mns.cn-hangzhou.aliyuncs.com). The value must start with http:// or https://. |  | String |
| **region** (common) | **Required** The region ID of Simple Message Queue, for example cn-hangzhou. |  | String |
| **deleteAfterRead** (consumer) | Whether to delete the message from the queue after it is processed successfully. | true | boolean |
| **maxMessagesPerPoll** (consumer) | The maximum number of messages that the consumer receives in one poll. Simple Message Queue accepts a value of at most 16. The consumer treats a value of 0 or less as 1. | 1 | int |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **waitSeconds** (consumer) | The long polling wait time in seconds when the consumer receives messages. If 0 or less, the PollingWaitSeconds of the queue applies. Simple Message Queue accepts a value of at most 30. | 0 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **operation** (producer) | 

The operation that the producer performs. If not set, the producer performs publishMessage for a topic endpoint and sendMessage otherwise. The CamelAlibabaMnsOperation header replaces this option, and an exchange property of the same name replaces both.

Enum values:

-   sendMessage
    
-   deleteMessage
    
-   publishMessage
    





 |  | String |
| **topicName** (producer) | The name of the topic for publishMessage. If not set, a topic endpoint takes the name of the topic from its URI. The CamelAlibabaMnsTopicName header replaces this option, and an exchange property of the same name replaces both. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **mnsClient** (advanced) | **Autowired** To use a custom com.aliyun.mns.client.MNSClient. When this option is set or autowired, the region, accountEndpoint, accessKey, secretKey, and serviceKeys options are not used. The Camel endpoint does not close a client that is set or autowired. |  | MNSClient |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |
| **accessKey** (security) | The AccessKey ID of the AccessKey pair for Simple Message Queue. If not set, the accessKey of the serviceKeys option is used. |  | String |
| **secretKey** (security) | The AccessKey secret of the AccessKey pair for Simple Message Queue. If not set, the secretKey of the serviceKeys option is used. |  | String |
| **serviceKeys** (security) | The AccessKey pair as an org.apache.camel.component.alibaba.common.models.ServiceKeys. Its accessKey and its secretKey are each used when the option of the same name is not set. |  | ServiceKeys |

## Message Headers

The Alibaba Simple Message Queue (SMQ) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAlibabaMnsMessageId** (common) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#MESSAGE_ID) | The ID of the message. |  | String |
| **CamelAlibabaMnsReceiptHandle** (common) Constant: [`RECEIPT_HANDLE`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#RECEIPT_HANDLE) | The receipt handle of the message for deleteMessage. The consumer sets it for a received message. If this header is not set, the producer uses an exchange property of the same name. |  | String |
| **CamelAlibabaMnsMessageBodyMd5** (common) Constant: [`MESSAGE_BODY_MD5`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#MESSAGE_BODY_MD5) | The MD5 digest of the message body. |  | String |
| **CamelAlibabaMnsDelaySeconds** (producer) Constant: [`DELAY_SECONDS`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#DELAY_SECONDS) | The delay in seconds for sendMessage before the message becomes visible. The value must be from 0 to 604800. If this header is not set, the DelaySeconds of the queue applies. |  | Integer |
| **CamelAlibabaMnsPriority** (common) Constant: [`PRIORITY`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#PRIORITY) | The priority of the message for sendMessage. The consumer sets it for a received message. |  | Integer |
| **CamelAlibabaMnsMessageTag** (producer) Constant: [`MESSAGE_TAG`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#MESSAGE_TAG) | The tag of the message for publishMessage. Simple Message Queue accepts at most 16 characters. |  | String |
| **CamelAlibabaMnsOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#OPERATION) | 
The operation that the producer performs. This header replaces the operation option, and an exchange property of the same name replaces both.

Enum values:

-   sendMessage
    
-   deleteMessage
    
-   publishMessage
    





 |  | String |
| **CamelAlibabaMnsTopicName** (producer) Constant: [`TOPIC_NAME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#TOPIC_NAME) | The name of the topic for publishMessage. This header replaces the topicName option, and an exchange property of the same name replaces both. |  | String |
| **CamelAlibabaMnsDequeueCount** (consumer) Constant: [`DEQUEUE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#DEQUEUE_COUNT) | Number of times the message has been dequeued. |  | Integer |
| **CamelAlibabaMnsEnqueueTime** (consumer) Constant: [`ENQUEUE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#ENQUEUE_TIME) | Time when the message was enqueued. |  | Date |
| **CamelAlibabaMnsNextVisibleTime** (consumer) Constant: [`NEXT_VISIBLE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#NEXT_VISIBLE_TIME) | Next time the message becomes visible. |  | Date |
| **CamelAlibabaMnsFirstDequeueTime** (consumer) Constant: [`FIRST_DEQUEUE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-alibaba-mns/latest/org/apache/camel/component/alibaba/mns/constants/MNSHeaders.html#FIRST_DEQUEUE_TIME) | Time when the message was first dequeued. |  | Date |

## Message Body

The message body at each side of the Alibaba Simple Message Queue (SMQ) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` or `bytes` | The body of the MNS message: a String when it is UTF-8 text, else a byte array, such as for the bytes of a file a producer sent, with the message id, the receipt handle and the dequeue count in headers. Binary data that is valid UTF-8 arrives as a String, so getBody(byte\[\].class) is the reliable way to get the bytes of a message. |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
The body of the message to send or publish: text is sent as it is, and bytes, a stream or a file as their bytes, so binary data is kept. A Map, a List or a POJO is sent as its toString(), so marshal it first, and no body fails. deleteMessage does not use the body: it takes the receipt handle from the CamelAlibabaMnsReceiptHandle header.

-   With `operation=deleteMessage`: `any`
    





 |
| **Producer output** | `unchanged` | Unchanged: the message id and the MD5 of the body are set in headers (and also as exchange properties, as before), and the request id as an exchange property. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Operations

The producer supports the following operations:

-   `sendMessage` - send a message to a queue
    
-   `deleteMessage` - delete a message from a queue using its receipt handle
    
-   `publishMessage` - publish a message to a topic
    

The consumer receives the messages of a queue: it does not use the `operation` option.

### Message body

The producer sends a `String` body as it is, and a `byte[]`, a stream or a file as its bytes, so binary data is kept. Any other body, such as a `Map`, a `List` or a POJO, is sent as its `toString()`: marshal it first, for example to JSON. A message without a body fails.

The consumer gives the body of a message as a `String` when it is UTF-8 text, and as a `byte[]` otherwise, such as for the bytes of a file that a producer sent. Binary data whose bytes happen to be valid UTF-8 also arrives as a `String`, so when a route needs the bytes of a message, use `getBody(byte[].class)` (or `convertBodyTo(byte[].class)`), which gives back the same bytes in both cases, as UTF-8 is the default charset of Camel.

### Queue producer example

-   Java
    
-   YAML
    

```java
from("direct:start")
    .setBody(constant("Hello MNS"))
    .to("alibaba-mns:myQueue?operation=sendMessage&region=cn-hangzhou&accountEndpoint=https://123456.mns.cn-hangzhou.aliyuncs.com&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              constant:
                expression: Hello MNS
        - to:
            uri: alibaba-mns:myQueue
            parameters:
              operation: sendMessage
              accountEndpoint: https://123456.mns.cn-hangzhou.aliyuncs.com
              region: cn-hangzhou
              accessKey: "{{alibaba.access-key}}"
              secretKey: "{{alibaba.secret-key}}"
```

### Topic producer example

-   Java
    
-   YAML
    

```java
from("direct:start")
    .setBody(constant("Hello Topic"))
    .to("alibaba-mns:topic:myTopic?operation=publishMessage&region=cn-hangzhou&accountEndpoint=https://123456.mns.cn-hangzhou.aliyuncs.com&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)");
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              constant:
                expression: Hello Topic
        - to:
            uri: alibaba-mns:topic:myTopic
            parameters:
              operation: publishMessage
              accountEndpoint: https://123456.mns.cn-hangzhou.aliyuncs.com
              region: cn-hangzhou
              accessKey: "{{alibaba.access-key}}"
              secretKey: "{{alibaba.secret-key}}"
```

### Queue consumer example

-   Java
    
-   YAML
    

```java
from("alibaba-mns:myQueue?region=cn-hangzhou&accountEndpoint=https://123456.mns.cn-hangzhou.aliyuncs.com&accessKey=RAW(accessKey)&secretKey=RAW(secretKey)&deleteAfterRead=true")
    .to("bean:processMessage");
```

```yaml
- route:
    from:
      uri: alibaba-mns:myQueue
      parameters:
        region: cn-hangzhou
        accountEndpoint: https://123456.mns.cn-hangzhou.aliyuncs.com
        accessKey: "{{alibaba.access-key}}"
        secretKey: "{{alibaba.secret-key}}"
        deleteAfterRead: true
      steps:
        - to:
            uri: bean:processMessage
```

With `deleteAfterRead` (the default), the consumer deletes the message once its exchange completes, with the receipt handle it received the message with, whatever the route does with the `CamelAlibabaMnsReceiptHandle` header. If the exchange fails, the message is not deleted, and it is received again once it is visible again.

### Exchange properties evaluated by the producer

  
| Property | Type | Description |
| --- | --- | --- |
| `CamelAlibabaMnsOperation` | `String` | Operation to perform |
| `CamelAlibabaMnsQueueName` | `String` | Queue name override |
| `CamelAlibabaMnsTopicName` | `String` | Topic name for publish operations |
| `CamelAlibabaMnsReceiptHandle` | `String` | Receipt handle for delete operations |

### Headers and exchange properties set by the producer

`sendMessage` and `publishMessage` set these headers, as the consumer does:

  
| Header | Type | Description |
| --- | --- | --- |
| `CamelAlibabaMnsMessageId` | `String` | Message id returned by MNS |
| `CamelAlibabaMnsMessageBodyMd5` | `String` | MD5 digest of the message body |

They also set these exchange properties:

  
| Property | Type | Description |
| --- | --- | --- |
| `CamelAlibabaMnsRequestId` | `String` | Request id returned by MNS |
| `CamelAlibabaMnsMessageId` | `String` | Message id returned by MNS, as the header of the same name |
| `CamelAlibabaMnsMessageBodyMd5` | `String` | MD5 digest of the message body, as the header of the same name |

In Camel 4.23 the producer set the message id and the MD5 only as exchange properties. They are still set as properties, so that routes that read them keep working, but prefer the headers.

## Examples

For more examples, see the unit tests in the `camel-alibaba-mns` module.