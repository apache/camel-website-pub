# Pulsar

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send and receive messages with [Apache Pulsar](https://pulsar.apache.org/), a message broker that keeps the messages and runs on many machines.

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.24
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/pulsar.md), [Quarkus](../../camel-quarkus/next/reference/extensions/pulsar.md) (JVM only)
-   **Secrets**: [`authenticationParams`](#_endpoint_query_option_authenticationParams)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run pulsar` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-pulsar</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-pulsar-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-pulsar</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-pulsar` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

One route sends orders, the other one works on them:

**Java**

```java
from("timer:shop?period=1000")
    .setBody(simple("Order ${exchangeId}"))
    .to("pulsar:persistent://public/default/orders");

from("pulsar:persistent://public/default/orders?subscriptionName=stock")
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
    <to uri="pulsar:persistent://public/default/orders"/>
  </route>
  <route>
    <from uri="pulsar:persistent://public/default/orders?subscriptionName=stock"/>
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
            uri: pulsar:persistent://public/default/orders

- route:
    from:
      uri: pulsar:persistent://public/default/orders
      parameters:
        subscriptionName: stock
      steps:
        - log:
            message: "${body}"
```

```properties
camel.component.pulsar.serviceUrl = pulsar://localhost:6650
```

```bash
camel infra run pulsar
```

-   The address of a topic has four parts: `persistent` (kept on disk) or `non-persistent`, the tenant, the namespace and the name. `public/default` is there from the start
    
-   Pulsar remembers by `subscriptionName` how far you are. A stopped application gets the messages that it missed
    
-   Each subscription gets all messages. So another application, with another name, gets every order too
    

## Several Copies of Your Application

`subscriptionType` says who gets the messages when several consumers use the same subscription:

  
| subscriptionType | Who gets the messages | Order |
| --- | --- | --- |
| `EXCLUSIVE` (default) | One consumer. A second one does not start: `ConsumerBusyException` | Kept |
| `FAILOVER` | One consumer. Another one takes over when it is gone | Kept |
| `SHARED` | All consumers share them | Lost |
| `KEY_SHARED` | All consumers share them, and messages with the same key go to the same one | Kept for each key |

So with more than one copy of your application, use one of the last three. Here, all orders of a customer stay in order:

**Java**

```java
from("direct:order")
    .setHeader("CamelPulsarProducerMessageKey", simple("${header.customer}"))
    .to("pulsar:persistent://public/default/orders"
        + "?batcherBuilder=KEY_BASED");

from("pulsar:persistent://public/default/orders?subscriptionName=stock"
    + "&subscriptionType=KEY_SHARED")
    .log("${header.key}: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:order"/>
    <setHeader name="CamelPulsarProducerMessageKey">
      <simple>${header.customer}</simple>
    </setHeader>
    <to uri="pulsar:persistent://public/default/orders?batcherBuilder=KEY_BASED"/>
  </route>
  <route>
    <from uri="pulsar:persistent://public/default/orders?subscriptionName=stock&amp;
               subscriptionType=KEY_SHARED"/>
    <log message="${header.key}: ${body}"/>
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
            name: CamelPulsarProducerMessageKey
            expression:
              simple:
                expression: "${header.customer}"
        - to:
            uri: pulsar:persistent://public/default/orders
            parameters:
              batcherBuilder: KEY_BASED

- route:
    from:
      uri: pulsar:persistent://public/default/orders
      parameters:
        subscriptionName: stock
        subscriptionType: KEY_SHARED
      steps:
        - log:
            message: "${header.key}: ${body}"
```

> **Note**
> The producer puts messages that come at the same time into one batch, and a batch goes to one consumer, whatever the keys are. With `batcherBuilder=KEY_BASED`, each key gets batches of its own. Always set it on the producer for `KEY_SHARED`.

## When a Message Fails

When the route fails, the message comes again after one minute, without an end. This consumer tries it three more times, every five seconds, and then puts it into another topic:

**Java**

```java
from("pulsar:persistent://public/default/orders?subscriptionName=stock"
    + "&subscriptionType=SHARED"
    + "&negativeAckRedeliveryDelayMicros=5000000&maxRedeliverCount=3"
    + "&deadLetterTopic=persistent://public/default/orders-failed"
    + "&enableBatchIndexAcknowledgment=true")
    .to("bean:orderService");

from("pulsar:persistent://public/default/orders-failed"
    + "?subscriptionName=support")
    .log("Look at this order: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="pulsar:persistent://public/default/orders?subscriptionName=stock&amp;
               subscriptionType=SHARED&amp;
               negativeAckRedeliveryDelayMicros=5000000&amp;
               maxRedeliverCount=3&amp;
               deadLetterTopic=persistent://public/default/orders-failed&amp;
               enableBatchIndexAcknowledgment=true"/>
    <to uri="bean:orderService"/>
  </route>
  <route>
    <from uri="pulsar:persistent://public/default/orders-failed?subscriptionName=support"/>
    <log message="Look at this order: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: pulsar:persistent://public/default/orders
      parameters:
        subscriptionName: stock
        subscriptionType: SHARED
        negativeAckRedeliveryDelayMicros: 5000000
        maxRedeliverCount: 3
        deadLetterTopic: persistent://public/default/orders-failed
        enableBatchIndexAcknowledgment: true
      steps:
        - to:
            uri: bean:orderService

- route:
    from:
      uri: pulsar:persistent://public/default/orders-failed
      parameters:
        subscriptionName: support
      steps:
        - log:
            message: "Look at this order: ${body}"
```

-   `maxRedeliverCount` works with `SHARED` and `KEY_SHARED` only
    
-   The header `CamelPulsarRedeliveryCount` says how often the message has come before
    
-   `enableBatchIndexAcknowledgment` is important: without it, all messages of a batch come again when one of them fails, also the good ones, and the good ones can end up in the topic for failed messages too
    
-   When the route needs more than 10 seconds for a message, Pulsar thinks that it is lost, and sends it again. Set `ackTimeoutMillis` to a longer time then, or to `0`
    

## Send a Message Later

Pulsar can keep a message back. This reminder comes after one hour:

**Java**

```java
from("direct:remind")
    .setHeader("CamelPulsarProducerMessageDeliverAfter", constant("3600000"))
    .to("pulsar:persistent://public/default/reminders");

from("pulsar:persistent://public/default/reminders?subscriptionName=mail"
    + "&subscriptionType=SHARED")
    .log("Time for: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:remind"/>
    <setHeader name="CamelPulsarProducerMessageDeliverAfter">
      <constant>3600000</constant>
    </setHeader>
    <to uri="pulsar:persistent://public/default/reminders"/>
  </route>
  <route>
    <from uri="pulsar:persistent://public/default/reminders?subscriptionName=mail&amp;
               subscriptionType=SHARED"/>
    <log message="Time for: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:remind
      steps:
        - setHeader:
            name: CamelPulsarProducerMessageDeliverAfter
            expression:
              constant:
                expression: "3600000"
        - to:
            uri: pulsar:persistent://public/default/reminders

- route:
    from:
      uri: pulsar:persistent://public/default/reminders
      parameters:
        subscriptionName: mail
        subscriptionType: SHARED
      steps:
        - log:
            message: "Time for: ${body}"
```

The value is in milliseconds. With `CamelPulsarProducerMessageDeliverAt`, you give the time itself. Consumers that are not `SHARED` or `KEY_SHARED` get the message at once.

## Read Old Messages, and Many Topics

A new subscription begins with the next message. With `subscriptionInitialPosition=EARLIEST`, it begins with the oldest one that Pulsar still has. With `topicsPattern`, the name is a regular expression:

**Java**

```java
from("pulsar:persistent://public/default/orders-.*?topicsPattern=true"
    + "&subscriptionName=audit&subscriptionInitialPosition=EARLIEST")
    .log("${header.topic_name}: ${body}");
```

**XML**

```xml
<route>
  <from uri="pulsar:persistent://public/default/orders-.*?topicsPattern=true&amp;
             subscriptionName=audit&amp;
             subscriptionInitialPosition=EARLIEST"/>
  <log message="${header.topic_name}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: pulsar:persistent://public/default/orders-.*
      parameters:
        topicsPattern: true
        subscriptionName: audit
        subscriptionInitialPosition: EARLIEST
      steps:
        - log:
            message: "${header.topic_name}: ${body}"
```

## Connect and log in

Set the cluster and the token once, in `application.properties`. All endpoints use them:

```properties
camel.component.pulsar.serviceUrl = pulsar://pulsar.example.com:6650
camel.component.pulsar.authenticationClass = org.apache.pulsar.client.impl.auth.AuthenticationToken
camel.component.pulsar.authenticationParams = token:{{env:PULSAR_TOKEN}}
```

The class and the parameters belong together: one without the other does nothing. For another way to log in, such as OAuth 2.0, use the class of that [authentication plugin of Pulsar](https://pulsar.apache.org/docs/security-overview/), and the parameters it expects.

For TLS, use `pulsar+ssl://pulsar.example.com:6651`. When the certificate comes from a private authority, give its certificate as a PEM file with `tlsTrustCertsFilePath`.

With a wrong token, or without one, the route does not start: `PulsarClientException$AuthenticationException: Failed to authenticate`.

## The exact rules

The rest of the page is for looking up.

## The Body of a Message

The producer sends the body as a byte array: text, bytes, a stream or a file are sent as their content. A body that does not convert to a byte array, such as a `Map`, a `List`, a number or a POJO, fails, and so does no body: marshal it first, for example to JSON with `marshal().json()`. The consumer gives the payload as a byte array, so convert or unmarshal it in the route.

Before Camel 4.24 such a body was sent with Java serialization, which only a Java client that deserializes it can read. The deprecated `allowJavaSerializedObject` option turns this back on for compatibility, and will be removed.

## Acknowledgement and redelivery

The consumer acknowledges a message when the route completes. When the route fails, the consumer negatively acknowledges the message, and the message is redelivered after `negativeAckRedeliveryDelayMicros` (1 minute by default). Before Camel 4.23, a failed message was not acknowledged at all, and was redelivered when `ackTimeoutMillis` expired.

A message that is not acknowledged within `ackTimeoutMillis` (10 seconds by default) is redelivered too. Set the option to 0 to turn this timeout off.

To let the delay grow with the number of redeliveries, set `negativeAckRedeliveryBackoff` (and `ackTimeoutRedeliveryBackoff` for the acknowledgement timeout) to a Pulsar `RedeliveryBackoff`, such as a `MultiplierRedeliveryBackoff`.

Set `maxRedeliverCount` to send a message to a dead letter topic after that many redeliveries, instead of redelivering it again. The `deadLetterTopic` option names that topic. If it is not set, the Pulsar client uses `<topic>-<subscription>-DLQ`. Without `maxRedeliverCount`, Camel creates no dead letter policy.

### Manual acknowledgement

With `allowManualAcknowledgement=true`, the consumer neither acknowledges nor negatively acknowledges the message after the route. It sets a `PulsarMessageReceipt` in the `message_receipt` header instead. The route calls `acknowledge()`, `acknowledgeAsync()`, `acknowledgeCumulative()` or `negativeAcknowledge()` on it. A message that the route does not acknowledge is redelivered when `ackTimeoutMillis` expires.

```java
from("pulsar:persistent://public/default/orders?subscriptionName=order-processor&allowManualAcknowledgement=true")
    .to("bean:orderService")
    .process(exchange -> {
        PulsarMessageReceipt receipt = exchange.getMessage()
                .getHeader(PulsarMessageHeaders.MESSAGE_RECEIPT, PulsarMessageReceipt.class);
        receipt.acknowledge();
    });
```

## Producer sequence ids and deduplication

With a `producerName` and deduplication enabled on the broker, the producer continues the sequence ids after the last sequence id the broker stored for that producer name, also after a restart, so the broker does not drop the messages of the new run as duplicates. Set `initialSequenceId` only to start from a given sequence id: every start then begins after that value again, so with a `producerName` and deduplication the broker drops the messages until their sequence ids pass the last one it stored. Leave the option unset to let the client continue.

## URI format

```
pulsar:[persistent|non-persistent]://tenant/namespace/topic[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (54) | [Component Options](#_generated_component) (53) | [Message Headers](#_generated_headers) (18) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Pulsar endpoint is configured using URI syntax:

```
pulsar:persistence://tenant/namespace/topic
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **persistence** (common) | 
**Required** Whether the topic is persistent (its messages are stored by the broker) or non-persistent (its messages are only kept in memory, and only delivered to the consumers connected at the time).

Enum values:

-   persistent
    
-   non-persistent
    





 |  | String |
| **tenant** (common) | **Required** The Pulsar tenant of the topic. |  | String |
| **namespace** (common) | **Required** The namespace of the topic, within the tenant. |  | String |
| **topic** (common) | **Required** The name of the topic. With the topicsPattern option, a regular expression that the names of the topics of the namespace must match. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **authenticationClass** (common) | The fully qualified class name of the Pulsar authentication plugin, such as org.apache.pulsar.client.impl.auth.AuthenticationToken. Only used together with authenticationParams, and not when a pulsarClient is given. |  | String |
| **authenticationParams** (common) | The parameters of the authentication plugin set in authenticationClass, as one string in the format that the plugin reads. Only used together with authenticationClass, and not when a pulsarClient is given. |  | String |
| **serviceUrl** (common) | The Pulsar service URL to connect to, such as pulsar://localhost:6650, or pulsar+ssl://host:6651 for TLS. Not used when a pulsarClient is given. |  | String |
| **ackGroupTimeMillis** (consumer) | The time in milliseconds during which the consumer groups the acknowledgements before it sends them to the broker. 0 sends each acknowledgement at once. | 100 | long |
| **ackTimeoutMillis** (consumer) | The time in milliseconds after which a message that is not acknowledged is redelivered. 0 turns the timeout off; any other value must be at least 1000. | 10000 | long |
| **ackTimeoutRedeliveryBackoff** (consumer) | A RedeliveryBackoff, such as a MultiplierRedeliveryBackoff, that gives the delay before a message whose ackTimeoutMillis expired is redelivered, from the number of times it was redelivered. Only used when ackTimeoutMillis is not 0. |  | RedeliveryBackoff |
| **allowManualAcknowledgement** (consumer) | Whether the route acknowledges the messages itself. When enabled, the consumer neither acknowledges nor negatively acknowledges a message after the route, and sets a PulsarMessageReceipt in the message\_receipt header instead, to acknowledge the message with before ackTimeoutMillis expires. | false | boolean |
| **consumerName** (consumer) | The name of the consumer with the EXCLUSIVE subscription type. The name identifies the consumer, for example in the topic stats. | sole-consumer | String |
| **consumerNamePrefix** (consumer) | The prefix of the consumer names with the SHARED, FAILOVER and KEY\_SHARED subscription types. Each consumer is named the prefix followed by its index, starting at 0. | cons | String |
| **consumerQueueSize** (consumer) | The size of the receiver queue of each consumer: how many messages the consumer fetches from the broker ahead of processing them. 0 turns prefetching off. | 10 | int |
| **deadLetterTopic** (consumer) | The name of the dead letter topic. Only used when maxRedeliverCount is set. If not set, the Pulsar client uses topicName-subscriptionName-DLQ. |  | String |
| **enableBatchIndexAcknowledgment** (consumer) | When enabled, allows each individual message in a batch to be acknowledged independently. By default Pulsar redelivers the entire batch when any single message in the batch is not acknowledged. This option also requires the Pulsar broker to be configured with acknowledgmentAtBatchIndexLevelEnabled=true. | false | boolean |
| **enableRetry** (consumer) | Whether to enable the retry letter topic mode of the Pulsar consumer: the consumer also subscribes to the retry letter topic, which receives the messages passed to Consumer.reconsumeLater. Camel itself negatively acknowledges a failed message and does not call reconsumeLater. If maxRedeliverCount is not set, the Pulsar client uses its default dead letter policy of 16 redeliveries. | false | boolean |
| **keySharedPolicy** (consumer) | 
The key shared policy of the consumers, for the KEY\_SHARED subscription type. AUTO\_SPLIT has the broker split the hash range of the message keys over the consumers. The STICKY policy of the Pulsar client needs hash ranges assigned to each consumer, which Camel does not set, so it is not supported.

Enum values:

-   AUTO\_SPLIT
    





 |  | String |
| **maxRedeliverCount** (consumer) | The number of redeliveries after which a message is sent to the dead letter topic instead. Must be greater than 0. If not set, Camel creates no dead letter policy, and deadLetterTopic and retryLetterTopic are not used. |  | Integer |
| **messageListener** (consumer) | Whether the Pulsar client delivers the messages to a message listener, on the listener threads of the client, or Camel receives them with a thread pool of its own of numberOfConsumerThreads threads for each consumer. | true | boolean |
| **negativeAckRedeliveryBackoff** (consumer) | A RedeliveryBackoff, such as a MultiplierRedeliveryBackoff, that gives the delay before a negatively acknowledged message is redelivered, from the number of times it was redelivered. When set, negativeAckRedeliveryDelayMicros is not used. |  | RedeliveryBackoff |
| **negativeAckRedeliveryDelayMicros** (consumer) | The delay in microseconds before a message that failed in the route (negatively acknowledged) is redelivered. The default is 1 minute. Not used when negativeAckRedeliveryBackoff is set. | 60000000 | long |
| **numberOfConsumers** (consumer) | The number of Pulsar consumers to subscribe with the SHARED, FAILOVER and KEY\_SHARED subscription types. The EXCLUSIVE subscription type always uses one consumer. | 1 | int |
| **numberOfConsumerThreads** (consumer) | The number of threads that receive and process the messages of each consumer, when messageListener is disabled. | 1 | int |
| **readCompacted** (consumer) | Whether to read the compacted topic instead of its full backlog, so that up to the point of the last compaction only the latest message of each key is received. Only for persistent topics with the EXCLUSIVE or FAILOVER subscription type: with SHARED or KEY\_SHARED the subscribe fails. | false | boolean |
| **retryLetterTopic** (consumer) | The name of the retry letter topic. Only used when enableRetry is enabled and maxRedeliverCount is set. If not set, the Pulsar client uses topicName-subscriptionName-RETRY. |  | String |
| **subscriptionInitialPosition** (consumer) | 

Where a new subscription starts: LATEST at the next message published, EARLIEST at the oldest message kept in the topic. Not used when the subscription already exists.

Enum values:

-   EARLIEST
    
-   LATEST
    





 | LATEST | SubscriptionInitialPosition |
| **subscriptionMode** (consumer) | 

Determines the subscription mode for the consumer. Durable subscriptions persist the cursor position if the consumer disconnects while non-durable subscriptions do not.

Enum values:

-   DURABLE
    
-   NON\_DURABLE
    





 | DURABLE | SubscriptionMode |
| **subscriptionName** (consumer) | The name of the subscription. The broker creates the subscription when it does not exist yet. | subs | String |
| **subscriptionTopicsMode** (consumer) | 

Which topics a topicsPattern subscription covers: the persistent topics, the non-persistent topics, or all topics. Only used when topicsPattern is enabled.

Enum values:

-   PersistentOnly
    
-   NonPersistentOnly
    
-   AllTopics
    





 | PersistentOnly | RegexSubscriptionMode |
| **subscriptionType** (consumer) | 

The subscription type. EXCLUSIVE allows a single consumer on the subscription. SHARED spreads the messages over the consumers. FAILOVER delivers the messages to one active consumer, and the others take over when it disconnects. KEY\_SHARED spreads the messages over the consumers by key, the messages of a key going to the same consumer.

Enum values:

-   EXCLUSIVE
    
-   SHARED
    
-   FAILOVER
    
-   KEY\_SHARED
    





 | EXCLUSIVE | SubscriptionType |
| **topicsPattern** (consumer) | Whether the topic of the endpoint URI is a regular expression. The consumer then subscribes to all the topics of the namespace whose name matches it, also to the topics created later. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **batcherBuilder** (producer) | 

Control batching method used by the producer. DEFAULT batches the messages together regardless of their key. KEY\_BASED batches the messages of each key separately, so that a Key\_Shared subscription spreads the keys over its consumers. A custom BatcherBuilder can be given as a bean reference.

Enum values:

-   DEFAULT
    
-   KEY\_BASED
    





 | DEFAULT | BatcherBuilder |
| **batchingEnabled** (producer) | Whether the producer groups the messages into batches. Must be disabled to use chunkingEnabled. | true | boolean |
| **batchingMaxMessages** (producer) | The maximum number of messages in a batch, when batchingEnabled is true. | 1000 | int |
| **batchingMaxPublishDelayMicros** (producer) | The maximum time in microseconds that the producer holds the messages to send them in one batch. Only used when batchingEnabled is true, and then it must be at least 1000 (1 millisecond). | 1000 | long |
| **blockIfQueueFull** (producer) | Whether a send waits when the queue of pending messages (maxPendingMessages) is full, instead of failing with a ProducerQueueIsFullError. | false | boolean |
| **chunkingEnabled** (producer) | Whether the producer splits a message that is larger than the maximum message size of the broker into chunks, which the consumer joins again. Requires batchingEnabled to be false, otherwise the producer fails to start. | false | boolean |
| **compressionType** (producer) | 

The compression type of the message payloads.

Enum values:

-   NONE
    
-   LZ4
    
-   ZLIB
    
-   ZSTD
    
-   SNAPPY
    





 | NONE | CompressionType |
| **hashingScheme** (producer) | 

The hash function of the message key that chooses the partition of a message with a key, with the RoundRobinPartition and SinglePartition routing modes.

Enum values:

-   JavaStringHash
    
-   Murmur3\_32Hash
    





 | JavaStringHash | String |
| **initialSequenceId** (producer) | The first message published will have a sequence Id of initialSequenceId plus one. The default -1 leaves it to the Pulsar client, which continues after the last sequence id the broker has for the producer name. | \-1 | long |
| **maxPendingMessages** (producer) | The maximum number of sent messages that wait for the acknowledgement of the broker. When the queue is full, a send fails, unless blockIfQueueFull is enabled. 0 means no limit. Must not be greater than maxPendingMessagesAcrossPartitions. | 1000 | int |
| **maxPendingMessagesAcrossPartitions** (producer) | **Deprecated** The maximum number of pending messages across all the partitions of a partitioned topic, each partition having its own queue of pending messages. The maxPendingMessages value is reduced if (number of partitions \* maxPendingMessages) exceeds this value. When it is lower than maxPendingMessages, maxPendingMessages is used. Deprecation note: The Pulsar client deprecates it, as it limits the memory used by the pending messages of all the producers of a client instead. | 50000 | int |
| **messageRouter** (producer) | A custom MessageRouter that chooses the partition of a partitioned topic for each message. When set, messageRoutingMode is not used. |  | MessageRouter |
| **messageRoutingMode** (producer) | 

How the producer chooses the partition of a partitioned topic for a message without a key: RoundRobinPartition spreads the messages over all the partitions, SinglePartition sends them all to one partition picked at random, and CustomPartition uses the messageRouter, which it requires. A message with a key goes to the partition given by the hash of its key (hashingScheme). Not used when messageRouter is set.

Enum values:

-   SinglePartition
    
-   RoundRobinPartition
    
-   CustomPartition
    





 | RoundRobinPartition | MessageRoutingMode |
| **producerName** (producer) | Name of the producer. If unset, lets Pulsar select a unique identifier. |  | String |
| **sendTimeoutMs** (producer) | The time in milliseconds within which the broker must acknowledge a sent message, otherwise the send fails. 0 means no timeout. | 30000 | int |
| **allowJavaSerializedObject** (producer (advanced)) | **Deprecated** Whether the producer sends a body that does not convert to a byte array (such as a Map, a List, a number or a POJO) with Java serialization, as Camel did before 4.24. Such a message can only be read by a Java client that deserializes it. By default the producer fails such a body: marshal it first, for example to JSON. Deprecation note: Java serialization of the body is kept only for compatibility, and will be removed: marshal the body before sending it. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **hostnameVerification** (security) | Whether to check that the certificate of the broker matches the host Camel connects to, with pulsar+ssl://. When disabled, any certificate trusted by the client is accepted, whatever host it was issued for. Not used when a pulsarClient is given. | true | boolean |
| **tlsTrustCertsFilePath** (security) | The path of a PEM file with the certificates of the certificate authorities to trust, for a broker on pulsar+ssl:// whose certificate is not signed by an authority that the JVM trusts. Not used when a pulsarClient is given. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.pulsar.`

All 53 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **authenticationClass** (common) | The fully qualified class name of the Pulsar authentication plugin, such as org.apache.pulsar.client.impl.auth.AuthenticationToken. Only used together with authenticationParams, and not when a pulsarClient is given. |  | String |
| **authenticationParams** (common) | The parameters of the authentication plugin set in authenticationClass, as one string in the format that the plugin reads. Only used together with authenticationClass, and not when a pulsarClient is given. |  | String |
| **configuration** (common) | Allows to pre-configure the Pulsar component with common options that the endpoints will reuse. |  | PulsarConfiguration |
| **serviceUrl** (common) | The Pulsar service URL to connect to, such as pulsar://localhost:6650, or pulsar+ssl://host:6651 for TLS. Not used when a pulsarClient is given. |  | String |
| **ackGroupTimeMillis** (consumer) | The time in milliseconds during which the consumer groups the acknowledgements before it sends them to the broker. 0 sends each acknowledgement at once. | 100 | long |
| **ackTimeoutMillis** (consumer) | The time in milliseconds after which a message that is not acknowledged is redelivered. 0 turns the timeout off; any other value must be at least 1000. | 10000 | long |
| **ackTimeoutRedeliveryBackoff** (consumer) | A RedeliveryBackoff, such as a MultiplierRedeliveryBackoff, that gives the delay before a message whose ackTimeoutMillis expired is redelivered, from the number of times it was redelivered. Only used when ackTimeoutMillis is not 0. |  | RedeliveryBackoff |
| **allowManualAcknowledgement** (consumer) | Whether the route acknowledges the messages itself. When enabled, the consumer neither acknowledges nor negatively acknowledges a message after the route, and sets a PulsarMessageReceipt in the message\_receipt header instead, to acknowledge the message with before ackTimeoutMillis expires. | false | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **consumerName** (consumer) | The name of the consumer with the EXCLUSIVE subscription type. The name identifies the consumer, for example in the topic stats. | sole-consumer | String |
| **consumerNamePrefix** (consumer) | The prefix of the consumer names with the SHARED, FAILOVER and KEY\_SHARED subscription types. Each consumer is named the prefix followed by its index, starting at 0. | cons | String |
| **consumerQueueSize** (consumer) | The size of the receiver queue of each consumer: how many messages the consumer fetches from the broker ahead of processing them. 0 turns prefetching off. | 10 | int |
| **deadLetterTopic** (consumer) | The name of the dead letter topic. Only used when maxRedeliverCount is set. If not set, the Pulsar client uses topicName-subscriptionName-DLQ. |  | String |
| **enableBatchIndexAcknowledgment** (consumer) | When enabled, allows each individual message in a batch to be acknowledged independently. By default Pulsar redelivers the entire batch when any single message in the batch is not acknowledged. This option also requires the Pulsar broker to be configured with acknowledgmentAtBatchIndexLevelEnabled=true. | false | boolean |
| **enableRetry** (consumer) | Whether to enable the retry letter topic mode of the Pulsar consumer: the consumer also subscribes to the retry letter topic, which receives the messages passed to Consumer.reconsumeLater. Camel itself negatively acknowledges a failed message and does not call reconsumeLater. If maxRedeliverCount is not set, the Pulsar client uses its default dead letter policy of 16 redeliveries. | false | boolean |
| **keySharedPolicy** (consumer) | 
The key shared policy of the consumers, for the KEY\_SHARED subscription type. AUTO\_SPLIT has the broker split the hash range of the message keys over the consumers. The STICKY policy of the Pulsar client needs hash ranges assigned to each consumer, which Camel does not set, so it is not supported.

Enum values:

-   AUTO\_SPLIT
    





 |  | String |
| **maxRedeliverCount** (consumer) | The number of redeliveries after which a message is sent to the dead letter topic instead. Must be greater than 0. If not set, Camel creates no dead letter policy, and deadLetterTopic and retryLetterTopic are not used. |  | Integer |
| **messageListener** (consumer) | Whether the Pulsar client delivers the messages to a message listener, on the listener threads of the client, or Camel receives them with a thread pool of its own of numberOfConsumerThreads threads for each consumer. | true | boolean |
| **negativeAckRedeliveryBackoff** (consumer) | A RedeliveryBackoff, such as a MultiplierRedeliveryBackoff, that gives the delay before a negatively acknowledged message is redelivered, from the number of times it was redelivered. When set, negativeAckRedeliveryDelayMicros is not used. |  | RedeliveryBackoff |
| **negativeAckRedeliveryDelayMicros** (consumer) | The delay in microseconds before a message that failed in the route (negatively acknowledged) is redelivered. The default is 1 minute. Not used when negativeAckRedeliveryBackoff is set. | 60000000 | long |
| **numberOfConsumers** (consumer) | The number of Pulsar consumers to subscribe with the SHARED, FAILOVER and KEY\_SHARED subscription types. The EXCLUSIVE subscription type always uses one consumer. | 1 | int |
| **numberOfConsumerThreads** (consumer) | The number of threads that receive and process the messages of each consumer, when messageListener is disabled. | 1 | int |
| **readCompacted** (consumer) | Whether to read the compacted topic instead of its full backlog, so that up to the point of the last compaction only the latest message of each key is received. Only for persistent topics with the EXCLUSIVE or FAILOVER subscription type: with SHARED or KEY\_SHARED the subscribe fails. | false | boolean |
| **retryLetterTopic** (consumer) | The name of the retry letter topic. Only used when enableRetry is enabled and maxRedeliverCount is set. If not set, the Pulsar client uses topicName-subscriptionName-RETRY. |  | String |
| **subscriptionInitialPosition** (consumer) | 

Where a new subscription starts: LATEST at the next message published, EARLIEST at the oldest message kept in the topic. Not used when the subscription already exists.

Enum values:

-   EARLIEST
    
-   LATEST
    





 | LATEST | SubscriptionInitialPosition |
| **subscriptionMode** (consumer) | 

Determines the subscription mode for the consumer. Durable subscriptions persist the cursor position if the consumer disconnects while non-durable subscriptions do not.

Enum values:

-   DURABLE
    
-   NON\_DURABLE
    





 | DURABLE | SubscriptionMode |
| **subscriptionName** (consumer) | The name of the subscription. The broker creates the subscription when it does not exist yet. | subs | String |
| **subscriptionTopicsMode** (consumer) | 

Which topics a topicsPattern subscription covers: the persistent topics, the non-persistent topics, or all topics. Only used when topicsPattern is enabled.

Enum values:

-   PersistentOnly
    
-   NonPersistentOnly
    
-   AllTopics
    





 | PersistentOnly | RegexSubscriptionMode |
| **subscriptionType** (consumer) | 

The subscription type. EXCLUSIVE allows a single consumer on the subscription. SHARED spreads the messages over the consumers. FAILOVER delivers the messages to one active consumer, and the others take over when it disconnects. KEY\_SHARED spreads the messages over the consumers by key, the messages of a key going to the same consumer.

Enum values:

-   EXCLUSIVE
    
-   SHARED
    
-   FAILOVER
    
-   KEY\_SHARED
    





 | EXCLUSIVE | SubscriptionType |
| **topicsPattern** (consumer) | Whether the topic of the endpoint URI is a regular expression. The consumer then subscribes to all the topics of the namespace whose name matches it, also to the topics created later. | false | boolean |
| **pulsarMessageReceiptFactory** (consumer (advanced)) | A factory that creates the PulsarMessageReceipt set in the message\_receipt header when allowManualAcknowledgement is enabled, to provide an implementation other than the default. |  | PulsarMessageReceiptFactory |
| **batcherBuilder** (producer) | 

Control batching method used by the producer. DEFAULT batches the messages together regardless of their key. KEY\_BASED batches the messages of each key separately, so that a Key\_Shared subscription spreads the keys over its consumers. A custom BatcherBuilder can be given as a bean reference.

Enum values:

-   DEFAULT
    
-   KEY\_BASED
    





 | DEFAULT | BatcherBuilder |
| **batchingEnabled** (producer) | Whether the producer groups the messages into batches. Must be disabled to use chunkingEnabled. | true | boolean |
| **batchingMaxMessages** (producer) | The maximum number of messages in a batch, when batchingEnabled is true. | 1000 | int |
| **batchingMaxPublishDelayMicros** (producer) | The maximum time in microseconds that the producer holds the messages to send them in one batch. Only used when batchingEnabled is true, and then it must be at least 1000 (1 millisecond). | 1000 | long |
| **blockIfQueueFull** (producer) | Whether a send waits when the queue of pending messages (maxPendingMessages) is full, instead of failing with a ProducerQueueIsFullError. | false | boolean |
| **chunkingEnabled** (producer) | Whether the producer splits a message that is larger than the maximum message size of the broker into chunks, which the consumer joins again. Requires batchingEnabled to be false, otherwise the producer fails to start. | false | boolean |
| **compressionType** (producer) | 

The compression type of the message payloads.

Enum values:

-   NONE
    
-   LZ4
    
-   ZLIB
    
-   ZSTD
    
-   SNAPPY
    





 | NONE | CompressionType |
| **hashingScheme** (producer) | 

The hash function of the message key that chooses the partition of a message with a key, with the RoundRobinPartition and SinglePartition routing modes.

Enum values:

-   JavaStringHash
    
-   Murmur3\_32Hash
    





 | JavaStringHash | String |
| **initialSequenceId** (producer) | The first message published will have a sequence Id of initialSequenceId plus one. The default -1 leaves it to the Pulsar client, which continues after the last sequence id the broker has for the producer name. | \-1 | long |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxPendingMessages** (producer) | The maximum number of sent messages that wait for the acknowledgement of the broker. When the queue is full, a send fails, unless blockIfQueueFull is enabled. 0 means no limit. Must not be greater than maxPendingMessagesAcrossPartitions. | 1000 | int |
| **maxPendingMessagesAcrossPartitions** (producer) | **Deprecated** The maximum number of pending messages across all the partitions of a partitioned topic, each partition having its own queue of pending messages. The maxPendingMessages value is reduced if (number of partitions \* maxPendingMessages) exceeds this value. When it is lower than maxPendingMessages, maxPendingMessages is used. Deprecation note: The Pulsar client deprecates it, as it limits the memory used by the pending messages of all the producers of a client instead. | 50000 | int |
| **messageRouter** (producer) | A custom MessageRouter that chooses the partition of a partitioned topic for each message. When set, messageRoutingMode is not used. |  | MessageRouter |
| **messageRoutingMode** (producer) | 

How the producer chooses the partition of a partitioned topic for a message without a key: RoundRobinPartition spreads the messages over all the partitions, SinglePartition sends them all to one partition picked at random, and CustomPartition uses the messageRouter, which it requires. A message with a key goes to the partition given by the hash of its key (hashingScheme). Not used when messageRouter is set.

Enum values:

-   SinglePartition
    
-   RoundRobinPartition
    
-   CustomPartition
    





 | RoundRobinPartition | MessageRoutingMode |
| **producerName** (producer) | Name of the producer. If unset, lets Pulsar select a unique identifier. |  | String |
| **sendTimeoutMs** (producer) | The time in milliseconds within which the broker must acknowledge a sent message, otherwise the send fails. 0 means no timeout. | 30000 | int |
| **allowJavaSerializedObject** (producer (advanced)) | **Deprecated** Whether the producer sends a body that does not convert to a byte array (such as a Map, a List, a number or a POJO) with Java serialization, as Camel did before 4.24. Such a message can only be read by a Java client that deserializes it. By default the producer fails such a body: marshal it first, for example to JSON. Deprecation note: Java serialization of the body is kept only for compatibility, and will be removed: marshal the body before sending it. | false | boolean |
| **autoConfiguration** (advanced) | An AutoConfiguration that, when an endpoint is created, creates its tenant and namespace with the Pulsar admin client if they do not exist yet. A failure is only logged. |  | AutoConfiguration |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **pulsarClient** (advanced) | **Autowired** The Pulsar client that all the endpoints use. When set, the endpoints do not create a client of their own, and serviceUrl, the authentication options and the TLS options are not used. |  | PulsarClient |
| **hostnameVerification** (security) | Whether to check that the certificate of the broker matches the host Camel connects to, with pulsar+ssl://. When disabled, any certificate trusted by the client is accepted, whatever host it was issued for. Not used when a pulsarClient is given. | true | boolean |
| **tlsTrustCertsFilePath** (security) | The path of a PEM file with the certificates of the certificate authorities to trust, for a broker on pulsar+ssl:// whose certificate is not signed by an authority that the JVM trusts. Not used when a pulsarClient is given. |  | String |

## Message Headers

The Pulsar component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **properties** (consumer) Constant: [`PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#PROPERTIES) | The properties attached to the message. |  | Map |
| **producer\_name** (consumer) Constant: [`PRODUCER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#PRODUCER_NAME) | The name of the producer that published the message. |  | String |
| **sequence\_id** (consumer) Constant: [`SEQUENCE_ID`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#SEQUENCE_ID) | The sequence id associated with the message. |  | long |
| **publish\_time** (consumer) Constant: [`PUBLISH_TIME`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#PUBLISH_TIME) | The time the message was published, in milliseconds since the epoch. |  | long |
| **message\_id** (consumer) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#MESSAGE_ID) | The unique message ID associated with the message. |  | MessageId |
| **event\_time** (consumer) Constant: [`EVENT_TIME`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#EVENT_TIME) | The event time the producer set on the message, in milliseconds since the epoch, or 0 when none was set. |  | long |
| **key** (consumer) Constant: [`KEY`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#KEY) | The key of the message, or null when it has none. |  | String |
| **key\_bytes** (consumer) Constant: [`KEY_BYTES`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#KEY_BYTES) | The key of the message as bytes: decoded when the key is Base64 encoded, otherwise the UTF-8 bytes of the key. Null when the message has no key. |  | byte\[\] |
| **topic\_name** (consumer) Constant: [`TOPIC_NAME`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#TOPIC_NAME) | The full name of the topic the message was published to, which tells the topics of a topicsPattern subscription apart. |  | String |
| **message\_receipt** (consumer) Constant: [`MESSAGE_RECEIPT`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#MESSAGE_RECEIPT) | The PulsarMessageReceipt to acknowledge the message with. Only set when allowManualAcknowledgement is enabled. |  | PulsarMessageReceipt |
| **CamelPulsarProducerMessageKey** (producer) Constant: [`KEY_OUT`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#KEY_OUT) | The key of the message to send. It chooses the partition of a partitioned topic, and the consumer of a Key\_Shared subscription. |  | String |
| **CamelPulsarProducerMessageProperties** (producer) Constant: [`PROPERTIES_OUT`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#PROPERTIES_OUT) | The properties to attach to the message to send. |  | Map |
| **CamelPulsarProducerMessageEventTime** (producer) Constant: [`EVENT_TIME_OUT`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#EVENT_TIME_OUT) | The event time of the message to send, in milliseconds since the epoch. |  | Long |
| **CamelPulsarProducerMessageDeliverAt** (producer) Constant: [`DELIVER_AT_OUT`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#DELIVER_AT_OUT) | Deliver the message only at or after this time, in milliseconds since the epoch (as System.currentTimeMillis). The delay only applies to the consumers of a Shared or Key\_Shared subscription; other subscription types receive the message at once. |  | Long |
| **CamelPulsarRedeliveryCount** (consumer) Constant: [`PULSAR_REDELIVERY_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#PULSAR_REDELIVERY_COUNT) | How many times the broker has redelivered the message, as counted by the broker: 0 on the first delivery. |  | int |
| **CamelPulsarProducerMessageDeliverAfter** (producer) Constant: [`DELIVER_AFTER`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#DELIVER_AFTER) | Deliver the message only after this delay, in milliseconds. The delay only applies to the consumers of a Shared or Key\_Shared subscription; other subscription types receive the message at once. |  | Long |
| **CamelPulsarProducerMessageId** (producer) Constant: [`PRODUCER_MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#PRODUCER_MESSAGE_ID) | The message id the broker assigned to the published message. |  | MessageId |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-pulsar/latest/org/apache/camel/component/pulsar/utils/message/PulsarMessageHeaders.html#MESSAGE_TIMESTAMP) | The time the message was published, in milliseconds since the epoch: the same value as publish\_time. |  | long |

## Message Body

The message body at each side of the Pulsar component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` or `null` (`byte[]`) | The payload of the Pulsar message as a byte array, null for a message with a null value (a tombstone), with the key and the properties in headers: convert or unmarshal it. |
| **Producer input** | `text`, `bytes`, `stream` or `file` | What converts to a byte array: text, bytes, a stream or a file, sent as the payload. Any other body, such as a Map, a List, a number or a POJO, fails, and so does no body: marshal it first.
Not known when `allowJavaSerializedObject` is set.

 |
| **Producer output** | `unchanged` | Unchanged, also when the exchange expects a reply, with the id of the published message in a header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the Pulsar component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `PulsarWorld`
Fake: FakePulsar: a broker and client for one topic and one durable subscription

Tests: `PulsarConsumerDstTest`

 | 

**Covers:**

-   subscription types Exclusive, Shared, Failover and Key\_Shared with one to three consumers
    
-   the message listener (messageListener=true, one consumer thread)
    
-   the ack timeout and the redelivery of a failed exchange after a negative acknowledgement
    
-   route start, restart, suspend and resume
    
-   an asynchronous downstream step
    

**Faults:**

-   subscribe fails (the broker cannot be reached before the operation timeout)
    
-   the broker restarts
    
-   the downstream step answers slowly
    
-   the downstream step fails
    

**Invariants:**

-   no unexpected client call or consumer count
    
-   the route is started
    
-   a started route holds the configured number of Pulsar consumers
    
-   every offered message is routed at least once
    
-   the subscription is drained once the faults cleared
    





 | [CAMEL-25869](https://issues.apache.org/jira/browse/CAMEL-25869) |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.md#_running_the_tests) and [Writing a fake world](others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).