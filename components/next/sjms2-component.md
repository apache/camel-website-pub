# Simple JMS2

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send messages to the queues and topics of a message broker, and receive messages from them, without the Spring libraries.

 
| Component | Use it when |
| --- | --- |
| [JMS](jms-component.md) | This is the usual one. It uses Spring, and can do more: JTA transactions, a number of consumers that grows with the load, and one reply queue for several instances |
| SJMS2 | You do not want the Spring libraries, or you want to read messages in [batches](#_batch_consuming) |
| [SJMS](sjms-component.md) | Your client library only has the old API of JMS 1.1. Otherwise it is the same as SJMS2 |

For more brokers, see [Which one should I use](../../manual/choosing.md#_message_brokers).

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/sjms2.md), [Quarkus](../../camel-quarkus/next/reference/extensions/sjms2.md) (JVM and native)
-   **Run it locally**: `camel infra run artemis` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-sjms2</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-sjms2-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-sjms2</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-sjms2` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (55) | [Component Options](#_generated_component) (15) | [Message Headers](#_generated_headers) (17) | [Message Body](#_generated_body)

## Example

The first route sends an order to the queue `orders`, and the second one receives it:

**Java**

```java
from("timer:order?repeatCount=1")
    .setBody(constant("1 mug"))
    .to("sjms2:queue:orders");

from("sjms2:queue:orders")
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
    <to uri="sjms2:queue:orders"/>
  </route>
  <route>
    <from uri="sjms2:queue:orders"/>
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
            uri: sjms2:queue:orders
- route:
    from:
      uri: sjms2:queue:orders
      steps:
        - log:
            message: "New order: ${body}"
```

The `application.properties` file has the connection to the broker:

```properties
camel.beans.artemisCF = #class:org.apache.activemq.artemis.jms.client.ActiveMQConnectionFactory
camel.beans.artemisCF.brokerURL = tcp://localhost:61616
camel.beans.artemisCF.user = artemis
camel.beans.artemisCF.password = artemis
camel.beans.pooledCF = #class:org.messaginghub.pooled.jms.JmsPoolConnectionFactory
camel.beans.pooledCF.connectionFactory = #bean:artemisCF
camel.beans.pooledCF.maxConnections = 8

camel.component.sjms2.connection-factory = #bean:pooledCF
```

To try it, start Artemis with the Camel CLI. It needs Docker or Podman:

```bash
camel infra run artemis --background
camel run orders.camel.yaml application.properties
```

## Connecting to a Broker

The component needs the `ConnectionFactory` from the client library of your broker, and a pool around it. Without the pool, Camel opens a new connection for each message that it sends, which is slow.

When your application has exactly one `ConnectionFactory`, such as with Spring Boot, Camel finds it, and you do not need the last line of the example.

Both are set up in the same way as for the JMS component. See [Connecting to a broker](jms-component.md#_using_activemq) for Java, Spring Boot, Quarkus and IBM MQ, and [JMS - Connections](others/jms-connections.md) for TLS.

## Queue or Topic

 
| Address | Who gets a message |
| --- | --- |
| `sjms2:queue:orders`, or `sjms2:orders` | One consumer. The message waits in the queue until there is one |
| `sjms2:topic:orders` | Each consumer that is connected at this moment |
| `sjms2:topic:orders?durable=true` `&shared=true&subscriptionId=stock` | One consumer of the subscription `stock`. The broker keeps the messages while none is connected. Use it for an application with several instances |

A durable subscription without `shared=true` has one consumer only, and needs a `clientId` too. Then use a `ConnectionFactory` without a pool, such as `connectionFactory=#bean:artemisCF`.

ActiveMQ Classic has no shared subscriptions, and your route fails to start with `createSharedDurableConsumer(Topic, name) is not supported`. Use its virtual topics in place of them: send to `sjms2:topic:VirtualTopic.orders`, and read from the queue `sjms2:queue:Consumer.stock.VirtualTopic.orders`.

On a topic without `shared=true`, leave `concurrentConsumers` at 1. Otherwise your route gets each message several times.

## When Your Route Fails

By default, the message is **lost** when your route fails. Set `transacted=true` to put it back into the queue:

  
| Options of the consumer | Your route fails | The application crashes |
| --- | --- | --- |
| None | The message is lost | It is delivered again |
| `transacted=true` | It is delivered again | It is delivered again |
| `acknowledgementMode=CLIENT_ACKNOWLEDGE` | It is delivered again | It is delivered again |

The broker tries again at once. After several attempts, 10 for Artemis, it moves the message to its dead letter queue. The header `JMSXDeliveryCount` has the number of the attempt. To wait between the attempts, set a redelivery delay on the broker.

A message that is delivered again may have done a part of its work already. So your steps must be safe to run twice, for example with an [Idempotent Consumer](eips/idempotentConsumer-eip.md).

An error that your route handles, such as with `handled(true)`, is not a failure. Then the message is done.

## Send in a Transaction

With `transacted=true` on the endpoint that sends too, the new message is only sent when your whole route is done. When a later step fails, it is not sent:

**Java**

```java
from("sjms2:queue:orders?transacted=true")
    .to("bean:warehouse?method=reserve")
    .to("sjms2:queue:reserved?transacted=true")
    .to("bean:invoice?method=create");
```

**XML**

```xml
<route>
  <from uri="sjms2:queue:orders?transacted=true"/>
  <to uri="bean:warehouse?method=reserve"/>
  <to uri="sjms2:queue:reserved?transacted=true"/>
  <to uri="bean:invoice?method=create"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: sjms2:queue:orders
      parameters:
        transacted: true
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: reserve
        - to:
            uri: sjms2:queue:reserved
            parameters:
              transacted: true
        - to:
            uri: bean:invoice
            parameters:
              method: create
```

Without it, each attempt sends another message to `reserved`.

These are two transactions. The sent message is committed first, and the received one right after it. When the application crashes between the two, the order is delivered again, and so a second message is sent.

A request with a reply cannot be transacted. JTA is not supported, use the [JMS](jms-component.md) component for it.

## Request and Reply

To wait for an answer, send the message as `InOut`:

**Java**

```java
from("direct:stock")
    .to(ExchangePattern.InOut,
        "sjms2:queue:stock?requestTimeout=5000")
    .log("In stock: ${body}");

from("sjms2:queue:stock")
    .to("bean:warehouse?method=count");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:stock"/>
    <to uri="sjms2:queue:stock?requestTimeout=5000" pattern="InOut"/>
    <log message="In stock: ${body}"/>
  </route>
  <route>
    <from uri="sjms2:queue:stock"/>
    <to uri="bean:warehouse?method=count"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - to:
            uri: sjms2:queue:stock
            pattern: InOut
            parameters:
              requestTimeout: 5000
        - log:
            message: "In stock: ${body}"
- route:
    from:
      uri: sjms2:queue:stock
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: count
```

The second route is the service. What is in the message at its end is the answer.

-   **Timeout**. Camel waits 20 seconds by default. Then the message fails with an `ExchangeTimedOutException`.
    
-   **When the service fails**, no reply is sent. So the caller waits until the timeout. To answer at once, handle the error in the service, and reply with a message that says so.
    
-   **Messages from HTTP** are `InOut` already. To send such a message without waiting for an answer, use the pattern `InOnly`.
    
-   **Reply queue**. By default, the broker creates a temporary queue for each producer. With `replyTo=stock.replies`, you choose the queue. Only one producer can use it. So with several instances of your application, each one needs its own, such as `replyTo=stock.replies.{{env:HOSTNAME}}`.
    

## Choose the Queue at Runtime

Use [toD](eips/toD-eip.md) to take the name of the queue, or a part of it, from the message:

**Java**

```java
from("direct:order")
    .toD("sjms2:queue:orders.${header.region}");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <toD uri="sjms2:queue:orders.${header.region}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - toD:
            uri: "sjms2:queue:orders.${header.region}"
```

> **Warning**
> When the value comes from outside, check it first. Otherwise, the sender of the message chooses the queue.

Your own code can also set the header `CamelJmsDestinationName`, which is used in place of the name in the endpoint:

_Java-only: the name of the queue from a processor_

```java
from("direct:order")
    .process(e -> {
        String id = e.getMessage().getHeader("orderId", String.class);
        e.getMessage().setHeader("CamelJmsDestinationName", "order." + id);
    })
    .to("sjms2:queue:any");
```

Camel removes this header after sending.

## Several Messages at a Time

By default, your route takes one message after the other. Use `concurrentConsumers=5` for five at a time. The number is fixed, and the order of the messages is not kept.

## Read Messages in Batches

With `batching=true`, your route gets many messages at once. This is useful when the next system is much faster with one big request, such as an insert of 100 rows:

**Java**

```java
from("sjms2:queue:orders?batching=true&batchSize=100&transacted=true")
    .log("Got ${header.CamelSjmsBatchSize} orders")
    .split(body())
        .to("bean:warehouse?method=reserve")
    .end();
```

**XML**

```xml
<route>
  <from uri="sjms2:queue:orders?batching=true&amp;batchSize=100&amp;transacted=true"/>
  <log message="Got ${header.CamelSjmsBatchSize} orders"/>
  <split>
    <simple>${body}</simple>
    <to uri="bean:warehouse?method=reserve"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: sjms2:queue:orders
      parameters:
        batching: true
        batchSize: 100
        transacted: true
      steps:
        - log:
            message: "Got ${header.CamelSjmsBatchSize} orders"
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: bean:warehouse
                  parameters:
                    method: reserve
```

The body is a `List<Exchange>` with one exchange for each message. The [Split EIP](eips/split-eip.md) gives you the messages with their headers, one by one. Batches are new in Camel 4.24.

A batch is complete with 100 messages (`batchSize`), or 1 second after its first message (`batchInterval`), even if it is smaller. With `concurrentConsumers`, each consumer has its own batches. Replies are not supported.

**The messages of a batch succeed or fail together.** So one bad message brings the whole batch back, and after some attempts, all its messages are in the dead letter queue. To avoid this, handle the error for each message, such as with [Do Try](eips/doTry-eip.md) inside the split. Without `transacted=true` or `CLIENT_ACKNOWLEDGE`, a failed batch is lost.

**A message that cannot be read** fails when your route uses it, and so the whole batch fails. With `eagerLoadingOfProperties=true`, Camel reads each message when it arrives. Then the exchange in the list has an exception, and the body is the text from `eagerPoisonBody`. Check `exchange.getException()` before the split, as the split does not copy it.

**When the route stops**, it finishes the batch that it works on, as long as the [shutdown timeout](../../manual/graceful-shutdown.md) allows. With `transacted=true` or `CLIENT_ACKNOWLEDGE`, the messages of a batch that is not complete go back to the queue. Without them, this smaller batch is routed.

## Bodies and Headers

  
| Camel body | JMS message | Body when consumed |
| --- | --- | --- |
| `String`, other text (a `CharSequence` such as a `StringBuilder`) or XML `Node` | `TextMessage` | `String` |
| `byte[]`, `InputStream`, `Reader`, `ByteBuffer`, `File`, `Path` or `StreamCache` | `BytesMessage` | `byte[]` |
| `Map` (of simple values) | `MapMessage` | `Map` |
| Any body that converts to an `InputStream`, with `jmsMessageType=Stream` | `StreamMessage` | `InputStream` |
| `null` | `Message` | `null` |
| Other `Serializable` object (such as a number or a `List`) | `ObjectMessage` (only with `objectMessageEnabled=true`, fails otherwise) | the object |
| Any other object that converts to an `InputStream` (or `File`) | `BytesMessage` | `byte[]` |
| Any other object | none: sending fails with a `MessageFormatException` that names the class of the body | \- |

Convert a number or an object to text or JSON before you send it, as in the [Convert Body](eips/convertBodyTo-eip.md) or [Marshal EIP](eips/marshal-eip.md). With `mapJmsMessage=false`, the body that you receive is the `jakarta.jms.Message` itself.

**Headers** are sent when the value is text, a number, a `Boolean`, or a date. All others are left out. JMS does not allow a dot or a hyphen in the name, so Camel replaces them with `_DOT_` and `_HYPHEN_`, and back again when it receives the message. Names that start with `JMS` are reserved. See [JMS - Message Mapping](others/jms-message-mapping.md) for more.

## When the Broker Is Down

-   **Consumers** connect again by themselves, 1 second after the connection is lost, and then every 5 seconds (`recoveryInterval`).
    
-   **A message that you send** fails at once. Use the [redelivery](../../manual/exception-redelivery.md) of the error handler to try again.
    
-   **At the start**, your application does not start when there is no broker. To start anyway, and try again until the broker is there, use the supervised [route controller](../../manual/route-controller.md).
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Simple JMS2 endpoint is configured using URI syntax:

```
sjms2:destinationType:destinationName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **destinationType** (common) | 
Whether destinationName is a queue (the default) or a topic, given as a prefix of the destination name, such as queue:orders or topic:prices.

Enum values:

-   queue
    
-   topic
    





 | queue | String |
| **destinationName** (common) | **Required** The name of the JMS queue or topic to send to or receive from. It is a queue unless destinationType is topic. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **acknowledgementMode** (common) | 
The acknowledge mode of the JMS sessions of the consumer, and of a producer that sends without expecting a reply (InOnly). AUTO\_ACKNOWLEDGE: the session acknowledges each message, also when its exchange failed. CLIENT\_ACKNOWLEDGE: Camel acknowledges the message after its exchange has been routed, or recovers the session when the exchange failed, so the message is delivered again. DUPS\_OK\_ACKNOWLEDGE: the session acknowledges lazily, so a message may be delivered twice. For a transacted session use transacted=true, which sets SESSION\_TRANSACTED. A request/reply (InOut) producer and its reply consumer always use AUTO\_ACKNOWLEDGE.

Enum values:

-   SESSION\_TRANSACTED
    
-   CLIENT\_ACKNOWLEDGE
    
-   AUTO\_ACKNOWLEDGE
    
-   DUPS\_OK\_ACKNOWLEDGE
    





 | AUTO\_ACKNOWLEDGE | SessionAcknowledgementType |
| **connectionFactory** (common) | The JMS ConnectionFactory that creates the JMS connections; set it on the component or on the endpoint. The producer opens and closes a connection for each message it sends, so use a pooling ConnectionFactory for producers. |  | ConnectionFactory |
| **disableReplyTo** (common) | Whether to ignore reply-to. The consumer sends no reply, neither to the JMSReplyTo of a received message nor to replyTo. The producer sends an exchange that expects a reply (InOut) as a one-way message, without JMSReplyTo, and does not wait for a reply. Use it when another system sends the reply, or to move messages from one broker to another. | false | boolean |
| **replyTo** (common) | The name of a queue for the replies of request/reply. On the producer, Camel sets it as the JMSReplyTo of each request and receives the replies from it, instead of from a temporary queue. Only this producer should consume from the queue (see replyToType), so give each producer its own queue. Setting it makes the endpoint use the InOut exchange pattern. On the consumer, Camel sends the reply of every received message to this destination, instead of to the JMSReplyTo of the message. |  | String |
| **testConnectionOnStartup** (common) | Whether the consumer and the producer open (and close) a JMS connection when they start, so that Camel fails to start when the JMS broker cannot be reached, instead of starting with a consumer or producer that fails later. | false | boolean |
| **asyncConsumer** (consumer) | Whether the consumer lets the asynchronous routing engine continue an exchange, and receives the next message before that exchange is done. A message may then be acknowledged before its exchange is done, and messages may be processed out of order. By default each exchange is routed fully before the next message is received. Not used when transacted or synchronous is enabled. | false | boolean |
| **autoStartup** (consumer) | Whether the consumer starts its listener container (its JMS connection, sessions and MessageConsumers) when the consumer starts. When false, the consumer receives no messages until the listener container is started from Java with SjmsConsumer.startListenerContainer(). | true | boolean |
| **clientId** (consumer) | The JMS client ID that the consumer sets on its JMS connection (Connection.setClientID). The JMS provider allows a client ID on one connection at a time, so each consumer endpoint needs its own (the sessions of concurrentConsumers share the connection). A durable topic subscription that is not shared needs it. A request/reply producer sets it, with the suffix .CamelReplyManager, on the connection of its reply consumer. |  | String |
| **concurrentConsumers** (consumer) | The number of JMS sessions, each with its own MessageConsumer, that the consumer opens on its JMS connection to receive and route messages in parallel. Fixed when the consumer starts. With batching, each session collects its own batches. On a topic, use more than 1 only with a shared subscription (sjms2), as each MessageConsumer of a subscription that is not shared receives every message. A request/reply producer uses replyToConcurrentConsumers for its replies. | 1 | int |
| **durable** (consumer) | Whether the consumer creates a durable topic subscription, which the JMS broker keeps while the consumer is offline. Needs subscriptionId, and an unshared durable subscription also needs clientId. Setting durableSubscriptionName turns this option on. Not used for a queue. | false | boolean |
| **durableSubscriptionName** (consumer) | The name of the durable subscription that the consumer creates on the topic, so the JMS provider keeps its messages while the consumer is offline. A durable subscription that is not shared is identified by this name together with the clientId, so clientId must be set too. Not used for a queue. |  | String |
| **replyToDeliveryPersistent** (consumer) | Set to false to send the replies of the consumer with the NON\_PERSISTENT delivery mode, whatever deliveryPersistent and deliveryMode are. When true, the replies get the delivery mode of deliveryPersistent and deliveryMode. With preserveMessageQos, a JMSDeliveryMode header on the reply message wins. | true | boolean |
| **shared** (consumer) | Whether the consumer creates a shared topic subscription, a JMS 2.0 feature: all consumers of the subscription, also on other connections, share its messages, and each message goes to one of them. Needs subscriptionId; combine with durable for a shared durable subscription. Not used for a queue. | false | boolean |
| **subscriptionId** (consumer) | The name of the topic subscription that the consumer creates. A durable or shared subscription needs it: without a name the consumer subscribes to the topic with a plain non-durable, non-shared consumer. Setting durableSubscriptionName sets this option too. Not used for a queue. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **eagerLoadingOfProperties** (consumer (advanced)) | Whether the consumer reads the body and the JMS properties of each message when it receives it, instead of when the route first uses them. This costs time when the route does not use them, but finds a message that cannot be read before it is routed (see eagerPoisonBody). | false | boolean |
| **eagerPoisonBody** (consumer (advanced)) | With eagerLoadingOfProperties, the body to give the exchange of a message whose body or JMS properties cannot be read (a poison message), so that an onException or a dead letter channel can process it; the exception is set on the exchange, which is not redelivered. With batching, it is set on the exchange in the list, for the route to check. A Simple expression. Set to false to turn this off, so such a message fails. | Poison JMS message payload: ${exception.message} | String |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **messageSelector** (consumer (advanced)) | A JMS message selector, a condition in SQL-92 syntax on the JMS headers and properties of a message (such as JMSPriority > 4 AND region = 'EU'), that selects the messages the consumer receives. Also used when pollEnrich or a ConsumerTemplate receives from the endpoint. Not used for the replies of request/reply. |  | String |
| **replyToSameDestinationAllowed** (consumer (advanced)) | Whether the consumer may send a reply to the destination it consumes from, when the JMSReplyTo of a message is its JMSDestination. By default no reply is sent then, to avoid an endless loop of the consumer receiving its own replies. | false | boolean |
| **deliveryMode** (producer) | 

The JMS delivery mode of the messages that the producer sends: 1 (NON\_PERSISTENT) or 2 (PERSISTENT), as defined by jakarta.jms.DeliveryMode. Takes precedence over deliveryPersistent, and is also used for the replies that the consumer sends, unless replyToDeliveryPersistent is false. Setting it turns explicitQosEnabled on, unless that is set to false.

Enum values:

-   1
    
-   2
    





 |  | Integer |
| **deliveryPersistent** (producer) | Whether the producer sends messages with the PERSISTENT delivery mode (true) or the NON\_PERSISTENT one (false). deliveryMode takes precedence. Also used for the replies that the consumer sends, unless replyToDeliveryPersistent is false. Setting it turns explicitQosEnabled on, unless that is set to false. | true | boolean |
| **priority** (producer) | 

The JMS priority of the messages that the producer sends, from 1 to 9, where 9 is the highest (the JMS default is 4). Setting it turns explicitQosEnabled on, unless that is set to false.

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
    





 | 4 | int |
| **replyToConcurrentConsumers** (producer) | The number of JMS sessions, each with its own MessageConsumer, that a request/reply (InOut) producer uses to receive the replies from its reply queue. | 1 | int |
| **replyToOverride** (producer) | The destination to set as JMSReplyTo of the messages that the producer sends, instead of the queue that Camel receives the replies on (InOut), or the JMSReplyTo header (InOnly). A queue: or topic: prefix selects the type of destination; without a prefix it is that of the endpoint. For request/reply, Camel still waits for the reply on its own reply queue, so use it when another system forwards the reply to that queue. |  | String |
| **replyToType** (producer) | 

The kind of queue that a request/reply (InOut) producer receives its replies on: Temporary, a temporary queue that the producer creates, or Exclusive, the queue named by replyTo, which only this producer consumes from. The kind follows from replyTo: without replyTo a temporary queue is always used, whatever replyToType says, and Temporary together with replyTo fails when the producer starts.

Enum values:

-   Temporary
    
-   Exclusive
    





 |  | ReplyToType |
| **requestTimeout** (producer) | The time in millis that a request/reply (InOut) producer waits for the reply; the exchange then fails with an ExchangeTimedOutException. The CamelJmsRequestTimeout header overrides it per message. It is also the time to live of the request message, unless timeToLive is set or disableTimeToLive is enabled. The component option requestTimeoutCheckerInterval sets how often the timeouts are checked. | 20000 | long |
| **timeToLive** (producer) | The time to live in millis of the messages that the producer sends: the JMS provider discards a message that is not delivered within this time. -1 (the default) or 0 means that the messages do not expire. For request/reply (InOut) it takes precedence over requestTimeout as the time to live of the request. Also used for the replies that the consumer sends. Setting it turns explicitQosEnabled on, unless that is set to false. | \-1 | long |
| **allowNullBody** (producer (advanced)) | Whether the producer may send a message with a null body, as a JMS message without a body. When false, a null body fails with a JMSException. | true | boolean |
| **disableTimeToLive** (producer (advanced)) | For request/reply (InOut): whether to send the request without the time to live that Camel otherwise sets from requestTimeout, so that the request does not expire on the broker when the clocks of the sender and the receiver differ. A timeToLive that is set still applies. | false | boolean |
| **explicitQosEnabled** (producer (advanced)) | Whether the producer sends each message with the deliveryMode (or deliveryPersistent), priority and timeToLive of the endpoint, instead of the defaults of the JMS provider. Setting one of those options turns this option on, unless it is set to false. preserveMessageQos, by contrast, takes these values from the headers of each message. Also keeps the JMSReplyTo of a message that is sent without expecting a reply (InOnly). | false | Boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **preserveMessageQos** (producer (advanced)) | Whether the producer takes the delivery mode, priority and expiration of each message from its JMSDeliveryMode, JMSPriority and JMSExpiration headers (JMSExpiration is the time in millis since the epoch at which the message expires). A missing header falls back to the deliveryMode (or deliveryPersistent), priority and timeToLive of the endpoint. Also keeps the JMSReplyTo of a message that is sent without expecting a reply (InOnly). | false | boolean |
| **asyncStartListener** (advanced) | Whether the consumer starts its listener container (its JMS connection, sessions and MessageConsumers) on a separate thread, so the route starts without waiting for the JMS broker. If the listener container fails to start, the error is logged at WARN level, and the consumer receives no messages until the route is restarted. | false | boolean |
| **asyncStopListener** (advanced) | Whether the consumer stops its listener container (its JMS connection, sessions and MessageConsumers) on a separate thread, so stopping the route does not wait for it. | false | boolean |
| **destinationCreationStrategy** (advanced) | A custom DestinationCreationStrategy that creates the jakarta.jms.Destination for a destination name, and the temporary queue for the replies of request/reply. The default calls Session.createQueue, Session.createTopic or Session.createTemporaryQueue. |  | DestinationCreationStrategy |
| **exceptionListener** (advanced) | A jakarta.jms.ExceptionListener that the consumer (and the reply consumer of a request/reply producer) notifies when its JMS connection fails, or when a JMSException occurs while it handles a message. The consumer reconnects by itself (see recoveryInterval). |  | ExceptionListener |
| **headerFilterStrategy** (advanced) | A custom HeaderFilterStrategy that decides which Camel headers are sent as JMS properties, and which JMS properties of a received message become Camel headers. It replaces the default strategy, so includeAllJMSXProperties is then not used. |  | HeaderFilterStrategy |
| **includeAllJMSXProperties** (advanced) | Whether to also send the JMSX headers of the Camel message that the JMS provider sets itself (JMSXUserID, JMSXAppID, JMSXDeliveryCount, JMSXProducerTXID, JMSXConsumerTXID, JMSXRcvTimestamp, JMSXRecvTimestamp and JMSXState) as JMS properties of the messages that the producer sends (and of the replies of the consumer). By default they are not sent. The headers of a received message are not affected. Not used when headerFilterStrategy is set. | false | boolean |
| **jmsKeyFormatStrategy** (advanced) | The strategy that encodes the names of Camel headers into names that JMS allows for message properties when sending, and decodes them when receiving. The default replaces a dot with _DOT_ and a hyphen with _HYPHEN_, and back. Refer to a custom org.apache.camel.component.sjms.jms.JmsKeyFormatStrategy with the # notation. |  | JmsKeyFormatStrategy |
| **jmsMessageType** (advanced) | 

The type of JMS message to send, instead of the type that Camel chooses from the body: Bytes, Map, Object, Stream or Text. Camel converts the body to what the message type needs. Object needs objectMessageEnabled. Also used for the replies that the consumer sends.

Enum values:

-   Bytes
    
-   Map
    
-   Object
    
-   Stream
    
-   Text
    





 |  | JmsMessageType |
| **mapJmsMessage** (advanced) | Whether Camel maps the body of a received JMS message to a Java type: a TextMessage to a String, a BytesMessage to a byte array, a MapMessage to a Map, a StreamMessage to an InputStream, and an ObjectMessage (with objectMessageEnabled) to its object. When false, the body is the jakarta.jms.Message itself. | true | boolean |
| **messageCreatedStrategy** (advanced) | A MessageCreatedStrategy that Camel calls each time it creates a jakarta.jms.Message to send (also for the replies of the consumer), to change the message before it is sent. |  | MessageCreatedStrategy |
| **objectMessageEnabled** (advanced) | Whether to enable sending and receiving JMS ObjectMessage. By default this is disabled because Java object serialization is a known source of security vulnerabilities. Enable this option only if you trust the source of the messages and need to send or receive Java serialized objects via JMS. When disabled, Camel will refuse to create or read JMS ObjectMessage instances. Options that rely on ObjectMessage internally (such as transferException) require this option to be enabled. | false | boolean |
| **recoveryInterval** (advanced) | The time in millis between the attempts of the consumer (and of the reply consumer of a request/reply producer) to reconnect after its JMS connection failed. The first attempt is made 1 second after the failure, and the attempts go on until one succeeds or the consumer stops. | 5000 | long |
| **synchronous** (advanced) | Whether to process strictly synchronously: the producer completes each send, and waits for the reply of request/reply, on the calling thread, and the consumer routes each exchange fully before it receives the next message, even with asyncConsumer. | false | boolean |
| **transferException** (advanced) | For request/reply (InOut): whether the consumer sends the exception of a failed exchange back as the reply, in a JMS ObjectMessage, and the producer, when it receives such a reply, sets the exception on its exchange, so the caller fails with it. The exception must be Serializable, and both sides need objectMessageEnabled. Without it, a failed exchange gets no reply, and the caller fails when its requestTimeout has passed. Java serialization couples the producer and the consumer to the same exception classes. | false | boolean |
| **batching** (batch) | Enable batch consuming. The route receives one Exchange per batch, whose body is a list of Exchange objects, one for each JMS message, instead of one Exchange per message. | false | boolean |
| **batchInterval** (batch) | Time in millis, measured from the first message received into a new batch, after which the batch is dispatched even if batchSize has not been reached, comparable to the Aggregator EIP’s completionInterval. Default is 1000 ms, that is 1 second. Set to 0 to disable the interval, so a batch is only dispatched when batchSize is reached (not recommended). | 1000 | long |
| **batchSize** (batch) | Maximum number of messages per batch. | 100 | int |
| **deserializationFilter** (security) | Sets an ObjectInputFilter pattern (jdk.serialFilter syntax) applied as a defense-in-depth check on the class of the body returned by jakarta.jms.ObjectMessage.getObject(). The pattern is evaluated after the JMS provider has deserialized the payload, so this option alone does not prevent gadget-chain execution that happens inside the provider’s ObjectInputStream; to block such attacks, also configure the JMS provider’s own deserialization filter and/or the JVM-wide -Djdk.serialFilter. When this option is not set and no JVM-wide filter is configured, a conservative default filter denying java.net. **and otherwise allowing java.**, javax. **and org.apache.camel.** is applied. |  | String |
| **transacted** (transaction) | Whether the consumer and the producer use a transacted JMS session (a local transaction), which sets acknowledgementMode to SESSION\_TRANSACTED. The consumer commits the session after the exchange has been routed, or rolls it back when the exchange failed, so the JMS provider delivers the message again. The producer commits or rolls back its session when the exchange completes. A producer cannot be both transacted and InOut, and a transacted consumer always routes synchronously. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.sjms2.`

All 15 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clientId** (common) | The JMS client ID that the consumers set on their JMS connection (Connection.setClientID), for the endpoints that do not set their own. The JMS provider allows a client ID on one connection at a time, so set it on the component only when it has a single consumer endpoint. A durable topic subscription that is not shared needs it. A request/reply producer sets it, with the suffix .CamelReplyManager, on the connection of its reply consumer. |  | String |
| **connectionFactory** (common) | **Autowired** The JMS ConnectionFactory that creates the JMS connections; set it on the component or on the endpoint. The producer opens and closes a connection for each message it sends, so use a pooling ConnectionFactory for producers. |  | ConnectionFactory |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **destinationCreationStrategy** (advanced) | A custom DestinationCreationStrategy that creates the jakarta.jms.Destination for a destination name, and the temporary queue for the replies of request/reply. The default calls Session.createQueue, Session.createTopic or Session.createTemporaryQueue. |  | DestinationCreationStrategy |
| **exceptionListener** (advanced) | A jakarta.jms.ExceptionListener that the consumer (and the reply consumer of a request/reply producer) notifies when its JMS connection fails, or when a JMSException occurs while it handles a message. The consumer reconnects by itself (see recoveryInterval). |  | ExceptionListener |
| **jmsKeyFormatStrategy** (advanced) | The strategy that encodes the names of Camel headers into names that JMS allows for message properties when sending, and decodes them when receiving. The default replaces a dot with _DOT_ and a hyphen with _HYPHEN_, and back. Refer to a custom org.apache.camel.component.sjms.jms.JmsKeyFormatStrategy with the # notation. It is the default of the endpoints, which can set their own. |  | JmsKeyFormatStrategy |
| **messageCreatedStrategy** (advanced) | A MessageCreatedStrategy that Camel calls each time it creates a jakarta.jms.Message to send (also for the replies of the consumer), to change the message before it is sent. |  | MessageCreatedStrategy |
| **objectMessageEnabled** (advanced) | Whether to enable sending and receiving JMS ObjectMessage. By default this is disabled because Java object serialization is a known source of security vulnerabilities. Enable this option only if you trust the source of the messages and need to send or receive Java serialized objects via JMS. When disabled, Camel will refuse to create or read JMS ObjectMessage instances. Options that rely on ObjectMessage internally (such as transferException) require this option to be enabled. | false | boolean |
| **recoveryInterval** (advanced) | The time in millis between the attempts of the consumer (and of the reply consumer of a request/reply producer) to reconnect after its JMS connection failed. The first attempt is made 1 second after the failure, and the attempts go on until one succeeds or the consumer stops. | 5000 | long |
| **replyToOnTimeoutMaxConcurrentConsumers** (advanced) | The maximum number of threads, per request/reply (InOut) producer, that continue routing the exchanges whose reply did not arrive within the requestTimeout (they continue with an ExchangeTimedOutException). Must be at least 1. | 1 | int |
| **requestTimeoutCheckerInterval** (advanced) | How often, in millis, a request/reply (InOut) producer checks for requests whose requestTimeout has passed, and fails them with an ExchangeTimedOutException. Lower it to react sooner to a timeout. | 1000 | long |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **deserializationFilter** (security) | Sets an ObjectInputFilter pattern (jdk.serialFilter syntax) applied as a defense-in-depth check on the class of the body returned by jakarta.jms.ObjectMessage.getObject(). The pattern is evaluated after the JMS provider has deserialized the payload, so this option alone does not prevent gadget-chain execution that happens inside the provider’s ObjectInputStream; to block such attacks, also configure the JMS provider’s own deserialization filter and/or the JVM-wide -Djdk.serialFilter. When this option is not set and no JVM-wide filter is configured, a conservative default filter denying java.net. **and otherwise allowing java.**, javax. **and org.apache.camel.** is applied. |  | String |

## Message Headers

The Simple JMS2 component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelJMSDestinationName** (producer) Constant: [`JMS_DESTINATION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_DESTINATION_NAME) | The name of the queue or topic to send the message to, instead of the destinationName of the endpoint. It is a queue or a topic as the endpoint is. The producer removes the header from the message. |  | String |
| **CamelJmsRequestTimeout** (producer) Constant: [`JMS_REQUEST_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_REQUEST_TIMEOUT) | The time in millis that the producer waits for the reply of this request/reply (InOut) message, instead of the requestTimeout of the endpoint. |  | long |
| **JMSCorrelationID** (producer) Constant: [`JMS_CORRELATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_CORRELATION_ID) | The JMSCorrelationID of the message. The producer sets it on the message it sends; for request/reply (InOut) without this header, Camel generates one, and matches the reply by it. The consumer sets the header from the received message, and gives its reply the JMSCorrelationID of the request (or its JMSMessageID when it has none). |  | String |
| **JMSReplyTo** (producer) Constant: [`JMS_REPLY_TO`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_REPLY_TO) | The reply-to destination (a jakarta.jms.Destination, or a name where a queue: or topic: prefix selects the type) to set as JMSReplyTo of a message that the producer sends without expecting a reply (InOnly). It is kept only with preserveMessageQos or explicitQosEnabled, and replyToOverride takes precedence. For request/reply (InOut), Camel sets JMSReplyTo to the queue it receives the reply on. The consumer sets the header to the JMSReplyTo of the received message. |  | String |
| **JMSCorrelationIDAsBytes** (consumer) Constant: [`JMS_HEADER_CORRELATION_ID_AS_BYTES`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_CORRELATION_ID_AS_BYTES) | The JMSCorrelationID of the received message, read as bytes and turned into a String, or null when the JMS provider does not support it. The consumer sets it. |  | String |
| **JMSDeliveryMode** (common) Constant: [`JMS_HEADER_DELIVERY_MODE`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_DELIVERY_MODE) | The JMSDeliveryMode of the message: 1 (NON\_PERSISTENT) or 2 (PERSISTENT). The consumer sets it from the received message. The producer also takes the names PERSISTENT and NON\_PERSISTENT, and only uses it with preserveMessageQos; otherwise the deliveryMode of the endpoint applies. |  | int |
| **JMSDestination** (consumer) Constant: [`JMS_HEADER_DESTINATION`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_DESTINATION) | The JMSDestination of the received message: the queue or topic it was sent to. The consumer sets it; the producer does not use it. |  | Destination |
| **JMSExpiration** (common) Constant: [`JMS_HEADER_EXPIRATION`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_EXPIRATION) | The JMSExpiration of the message: the time in millis since the epoch at which it expires, or 0 when it does not expire. The consumer sets it from the received message. The producer only uses it with preserveMessageQos, as the time to live of the message it sends. |  | long |
| **JMSMessageID** (consumer) Constant: [`JMS_HEADER_MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_MESSAGE_ID) | The JMSMessageID of the received message: the unique id that the JMS provider assigned when it was sent. The consumer sets it; the producer does not use it. |  | String |
| **JMSPriority** (common) Constant: [`JMS_HEADER_PRIORITY`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_PRIORITY) | The JMSPriority of the message, from 0 (lowest) to 9 (highest). The consumer sets it from the received message. The producer only uses it with preserveMessageQos; otherwise the priority of the endpoint applies. |  | int |
| **JMSRedelivered** (consumer) Constant: [`JMS_HEADER_REDELIVERED`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_REDELIVERED) | Whether the received message is a redelivery of a message that was delivered before but not acknowledged (JMSRedelivered). The consumer sets it. |  | boolean |
| **JMSTimestamp** (consumer) Constant: [`JMS_HEADER_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_TIMESTAMP) | The JMSTimestamp of the received message: the time in millis since the epoch at which it was handed to the JMS provider to be sent. The consumer sets it; the producer does not use it. |  | long |
| **JMSType** (common) Constant: [`JMS_HEADER_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_TYPE) | The JMSType of the message: a message type identifier that the sending application sets. The consumer sets it from the received message, and the producer sets it on the message it sends. |  | String |
| **JMSXGroupID** (common) Constant: [`JMS_HEADER_X_GROUP_ID`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_X_GROUP_ID) | The JMSXGroupID property of the message: the message group it belongs to. The consumer sets it from the received message, and the producer sends it as a JMS property. |  | String |
| **JMSXUserID** (consumer) Constant: [`JMS_HEADER_X_USER_ID`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#JMS_HEADER_X_USER_ID) | The JMSXUserID property of the received message: the identity of the user that sent it, as the JMS provider sets it. The producer only sends it as a JMS property with includeAllJMSXProperties. |  | String |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#MESSAGE_TIMESTAMP) | The JMSTimestamp of the received message, in millis since the epoch, as the timestamp of the Camel message. The consumer sets it. |  | long |
| **CamelSjmsBatchSize** (batch) Constant: [`SJMS_BATCH_SIZE_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-sjms2/latest/org/apache/camel/component/sjms/SjmsConstants.html#SJMS_BATCH_SIZE_HEADER) | The number of messages in the batch, which is the size of the list in the body, set by the consumer when batching is enabled. |  | int |

## Message Body

The message body at each side of the Simple JMS2 component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text`, `bytes`, `map`, `stream` or `null` | 
By the JMS message received: a String for a TextMessage, a byte array for a BytesMessage, a Map for a MapMessage, an InputStream for a StreamMessage, and null for a plain Message. An ObjectMessage fails unless objectMessageEnabled.

-   With `mapJmsMessage=false`: `pojo` (`jakarta.jms.Message`)
    
-   With `objectMessageEnabled=true`: `text`, `bytes`, `map`, `stream`, `value`, `list`, `pojo` or `null`
    





 |
| **Consumer reply** | `text`, `bytes`, `stream`, `file`, `map` or `null` | The reply, sent as the producer sends a message. A reply that cannot be sent, such as a number or a List without objectMessageEnabled, fails the incoming message (rolled back when transacted) and the caller times out.

-   With `objectMessageEnabled=true`: `text`, `bytes`, `stream`, `file`, `map`, `value`, `list`, `pojo` or `null`
    

Not known when `jmsMessageType` is set.

 |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `map` or `null` | Text is sent as a TextMessage; bytes, a stream or a file as a BytesMessage; a Map of simple values as a MapMessage; null as an empty Message. A number, a List or another Serializable object fails unless objectMessageEnabled; a body that is not Serializable is sent as an empty Message.

-   With `objectMessageEnabled=true`: `text`, `bytes`, `stream`, `file`, `map`, `value`, `list`, `pojo` or `null`
    

Not known when `jmsMessageType` or `allowNullBody` is set.

 |
| **Producer output** | `unknown` | 

Unchanged for a message that expects no reply (InOnly). A message that expects one (InOut) gets the body of the reply, as the consumer gives it.

-   With `exchangePattern=InOnly`: `unchanged`
    
-   With `disableReplyTo=true`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).