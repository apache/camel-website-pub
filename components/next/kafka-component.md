# Kafka

The Kafka component is used for communicating with [Apache Kafka](http://kafka.apache.org/) message broker.

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.13
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/kafka.md), [Quarkus](../../camel-quarkus/next/reference/extensions/kafka.md) (JVM and native)
-   **Secrets**: [`oauthClientSecret`](#_endpoint_query_option_oauthClientSecret), [`saslJaasConfig`](#_endpoint_query_option_saslJaasConfig), [`saslPassword`](#_endpoint_query_option_saslPassword), [`schemaRegistryOauthClientSecret`](#_endpoint_query_option_schemaRegistryOauthClientSecret) and [4 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run kafka` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-kafka</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-kafka-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-kafka</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-kafka` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
kafka:topic[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (131) | [Component Options](#_generated_component) (140) | [Message Headers](#_generated_headers) (14) | [Message Body](#_generated_body)

For more information about Producer/Consumer configuration:

[http://kafka.apache.org/documentation.html#newconsumerconfigs](http://kafka.apache.org/documentation.html#newconsumerconfigs) [http://kafka.apache.org/documentation.html#producerconfigs](http://kafka.apache.org/documentation.html#producerconfigs)

If you want to send a message to a dynamic topic then use the `CamelKafkaOverrideTopic` header as it is used as a one-time header that is not sent along the message, and actually is removed in the producer.

## Usage

These topics have their own pages:

-   [Security](others/kafka-security.md) - TLS, SSL configuration, SASL and JAAS authentication, and Kerberos
    
-   [Schema Registry](others/kafka-schema-registry.md) - Avro, JSON Schema and Protobuf with a schema registry
    
-   [Transactions](others/kafka-transactions.md) - Kafka transactions and exactly-once (read-process-write)
    
-   [Commits and Idempotency](others/kafka-commits.md) - Manual commits, the batching consumer and its commits, and the Kafka idempotent repository
    

### Share groups (queues)

To consume the records of a topic like a queue, with more consumers than partitions and an acknowledgement per record, use a share group (KIP-932) with the [Kafka Share](kafka-share-component.md) component.

### Consumer error handling

While kafka consumer is polling messages from the kafka broker, then errors can happen. This section describes what happens and what you can configure.

The consumer may throw exception when invoking the Kafka `poll` API. For example, if the message cannot be deserialized due to invalid data, and many other kinds of errors. Those errors are in the form of `KafkaException` which are either _retriable_ or not. The exceptions which can be retried (`RetriableException`) will be retried again (with a poll timeout in between). All other kinds of exceptions are handled according to the _pollOnError_ configuration. This configuration has the following values:

-   DISCARD will discard the message and continue to poll the next message.
    
-   ERROR\_HANDLER will use Camel’s error handler to process the exception, and afterwards continue to poll the next message.
    
-   RECONNECT will re-connect the consumer and try to poll the message again.
    
-   RETRY will let the consumer retry polling the same message again
    
-   STOP will stop the consumer (it has to be manually started/restarted if the consumer should be able to consume messages again).
    

The default is **ERROR\_HANDLER**, which will let Camel’s error handler (if any configured) process the caused exception. Afterwards continue to poll the next message. This behavior is similar to the _bridgeErrorHandler_ option that Camel components have.

An authentication or authorization error, such as a `TopicAuthorizationException`, is an exception, too. With ERROR\_HANDLER, the error handler handles it, and then the consumer stops polling. With RECONNECT, an authentication error also stops the consumer, as it does not reconnect. The consumer thread then ends: restart the route once the cause is fixed. To keep polling until the broker accepts the consumer, use RETRY.

The _pollOnError_ configuration applies to exceptions only. The Kafka client wraps only a `RuntimeException` of a deserializer in a `RecordDeserializationException`. A `java.lang.Error`, such as an `ExceptionInInitializerError` or `NoClassDefFoundError` of a deserializer whose classes cannot be loaded, fails every poll the same way. The consumer thread then logs the error, closes its Kafka consumer and terminates, and the consumer health check reports DOWN. Fix the cause (for example, a dependency version), and then restart the route or the application.

For advanced control a custom implementation of `org.apache.camel.component.kafka.PollExceptionStrategy` can be configured on the component level, which allows controlling which of the strategies to use for each exception.

A single `PollExceptionStrategy` is shared by all consumer threads of an endpoint. If the strategy must be bound to its consumer thread, for example to drive a reconnect or to wrap one of the built-in strategies, configure a `org.apache.camel.component.kafka.PollExceptionStrategyFactory` with the `pollExceptionStrategyFactory` option instead. The factory is invoked each time a consumer thread creates its Kafka consumer, so each thread gets its own strategy. Use it when the endpoint runs more than one consumer thread (`consumersCount` > 1), or to decorate a built-in strategy by extending `org.apache.camel.component.kafka.consumer.errorhandler.DefaultPollExceptionStrategyFactory`.

### Consumer error handling (advanced)

By default, Camel will poll using the **ERROR\_HANDLER** to process exceptions. How Camel handles a message that results in an exception can be altered using the `breakOnFirstError` attribute in the configuration. By default, a record that fails is logged and skipped, and the consumer continues with the next record. With `breakOnFirstError=true`, the consumer stops routing the records of the poll at the failed record. It keeps the same Kafka consumer, seeks back to the last committed offset, waits `breakOnFirstErrorDelayMs` (1000 ms by default), and polls again. A partition with no committed offset is seeked to the first record of the poll, or to the first record of the failed batch when that batch started in an earlier poll, so `autoOffsetReset=latest` does not skip it. With `offsetRepository` or a resume strategy, the consumer seeks to the stored offset instead of the Kafka committed offset. If the seek-back cannot work out the position, the consumer reconnects and starts from the committed offset. A partition with no committed offset then follows `autoOffsetReset`. So the record that failed is consumed again when its offset was not committed. The consumer does not leave the group, so a failed record does not trigger a rebalance.

What is committed at the break depends on the `CommitManager`. With a synchronous or asynchronous commit manager, Camel commits the offset of the records before the failed one. With the default `NoopCommitManager`, Camel commits nothing at the break: the same Kafka consumer seeks back to the offset that the route (with `KafkaManualCommit`) or the Kafka client (with `autoCommitEnable=true`) committed last. Records before the failed one can then be processed again.

You can configure this on the component level, either programmatically in Java, or via configuration properties:

_Java-only: programmatic component configuration_

```java
KafkaComponent kafka = new KafkaComponent();
kafka.setBreakOnFirstError(true);
camelContext.addComponent("kafka", kafka);
```

Or using configuration properties:

```properties
camel.component.kafka.break-on-first-error=true
camel.component.kafka.break-on-first-error-delay-ms=1000
```

It is recommended that you read the section below "Manual commits with the Kafka consumer" to understand how `breakOnFirstError` will work based on the `CommitManager` that is configured.

#### Retrying a failed record

A consumer thread routes the records of a poll one at a time, and waits for each exchange to complete. The redeliveries of the error handler (`maximumRedeliveries` and `redeliveryDelay`) run on that thread too, before the next record. Kafka expects the consumer to poll again within `maxPollIntervalMs` (5 minutes by default). Keep the time to route all the records of one poll below it, redeliveries included: a poll returns up to `maxPollRecords` (500 by default) records. Otherwise Kafka considers the consumer failed and rebalances the group, and the records whose offset was not committed are consumed again.

With `breakOnFirstError=true`, the same Kafka consumer seeks back and waits `breakOnFirstErrorDelayMs` (1000 ms by default) before it polls again. A record that always fails (a poison record) is then consumed again and again, and the records after it in the partition are not processed. Use the error handler to retry with a longer delay, and a Dead Letter Channel to move such a record out of the way. After the last redelivery, the Dead Letter Channel sends the record to its dead letter endpoint, for example another Kafka topic. The exchange is then handled, and the consumer continues with the next record.

**Java**

```java
errorHandler(deadLetterChannel("kafka:orders-dlq")
    .maximumRedeliveries(3)
    .redeliveryDelay(2000));

from("kafka:orders?groupId=orders")
    .to("bean:orderService");
```

**YAML**

```yaml
- errorHandler:
    deadLetterChannel:
      deadLetterUri: kafka:orders-dlq
      redeliveryPolicy:
        maximumRedeliveries: 3
        redeliveryDelay: "2000"
- route:
    from:
      uri: kafka:orders
      parameters:
        groupId: orders
      steps:
        - to:
            uri: bean:orderService
```

### Consumer groups

The `groupId` option sets the Kafka consumer group of the consumer. The consumers of a group share the partitions of the topic, so each record is processed by one of them. The group keeps the committed offsets: after a restart, a consumer resumes where the group stopped.

The group can also be set with the `group.id` Kafka property in `additionalProperties` (`additionalProperties.group.id=my-group` on the endpoint, or `camel.component.kafka.additional-properties[group.id]` on the component). When both `groupId` and the `group.id` property are set, `groupId` is used. A `group.id` set on the component applies to every consumer endpoint without `groupId`, so routes that consume the same topic share its records.

Without either, the consumer uses a generated group id, a new one at each start, and logs a WARN when it starts:

-   After a restart the consumer does not resume from the offsets committed before. It starts where `autoOffsetReset` says: with the default `latest`, the records sent while the application was stopped are not consumed.
    
-   Each instance of the application (for example each replica of a deployment) is a group of its own, and receives every record.
    

This only suits a consumer that must receive every record in each instance, from the time it starts. Set `groupId` on the other consumers.

### Consumer threads, ordering and parallelism

The consumer runs `consumersCount` threads (1 by default), and each thread has its own Kafka consumer in the group. A thread polls records and routes them one at a time, in the order of their partition. It waits for each exchange to complete before it routes the next record.

Kafka assigns each partition to one consumer of the group. So the number of partitions limits the parallelism: with three partitions, at most three consumers get records, counting the consumers of all the application instances. To process more records in parallel, add partitions to the topic and raise `consumersCount` or the number of instances.

The order of the records holds within a partition, not across partitions. A step that hands the exchange over to an asynchronous endpoint, such as `seda`, completes the exchange for the consumer once the message is queued. The consumer then routes the next record while the previous ones are still processed, so the records are no longer processed in order. Their offsets can also be committed while the messages wait in the in-memory queue, and they are lost if the application crashes. The `parallelProcessing` option of EIPs such as Split or Multicast processes the parts of one record in parallel; the consumer still waits for the EIP to complete before the next record.

Suspending the route pauses the Kafka consumers after the records of the current poll are routed. The threads keep polling with the partitions paused, so the consumers stay in the group and the group does not rebalance. On resume, the consumers continue from the committed offsets.

### Where a new consumer group starts reading

The `autoOffsetReset` option controls where a Kafka consumer group begins reading when it has **no previously committed offset** for the topic partition, or when the committed offset is no longer available on the broker (e.g. it has been deleted by retention).

> **Important**
> `autoOffsetReset` is **only consulted for new or reset consumer groups**. If the group already has a committed offset, Kafka resumes from that offset and ignores this option entirely. Setting `by_duration:PT5M` does **not** rewind an existing consumer group by 5 minutes — it only affects the very first read of a brand-new group, or a group whose offsets have expired.

The available values are:

`latest` (default)

The consumer starts at the end of the partition (the latest offset). Messages produced before the consumer first connected are skipped.

`earliest`

The consumer starts at the beginning of the partition. All retained messages are replayed from the oldest available offset.

`none`

An exception is thrown if no previous offset is found. Use this to detect accidental group-name changes or offset expiry.

`by_duration:<ISO-8601 duration>`

**(Kafka 4.0+)** The consumer starts at the first offset with a timestamp at or after `now - duration`. For example, `by_duration:PT1H` starts one hour back and `by_duration:P1D` starts one day back. Like the other values, this only takes effect when the group has no committed offset.

**Java**

```java
// New consumer group starting 1 hour back (only on first run)
from("kafka:orders?brokers=localhost:9092&groupId=reporting&autoOffsetReset=by_duration:PT1H")
    .log("Order received: ${body}");
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:orders
      parameters:
        brokers: "localhost:9092"
        groupId: reporting
        autoOffsetReset: "by_duration:PT1H"
      steps:
        - log:
            message: "Order received: ${body}"
```

> **Note**
> If you want to reposition an **existing** consumer group on every restart, use the `seekTo` option (`BEGINNING` or `END`) instead. Unlike `autoOffsetReset`, `seekTo` applies unconditionally when a partition is assigned after the route starts, regardless of whether committed offsets exist, until the first records of that partition have been polled. A later assignment of the same partition, after a rebalance or a reconnect, keeps the committed offset. If the partition moves to another consumer of the same route before that first poll, `seekTo` is applied again on the new owner.

### Pausable Consumers

The Kafka component supports pausable consumers. This type of consumer can pause consuming data based on conditions external to the component itself, such as an external system being unavailable or other transient conditions.

_Java-only: pausable consumer with lambda_

```java
from("kafka:topic?groupId=my-group")
    .pausable(new KafkaConsumerListener(), () -> canContinue())
    .routeId("pausable-route")
    .process(this::process)
    .to("some:destination");
```

In this example, consuming messages can pause (by calling the Kafka’s Consumer pause method) if the result from `canContinue` is false.

The check runs after every poll, before the records of the poll are processed. When it returns false, or when the processing of a record fails, the consumer pauses the partitions and seeks each partition back to its first record that was not processed: the records of that poll, or the failed record and the records after it. After the consumer resumes, it continues with that record. The `seekTo` option only applies when the consumer starts.

This holds for the running consumer. With an `offsetRepository`, the offset of a failed record is saved as well (unless `breakOnFirstError=true`), so a consumer that starts, or gets the partition in a rebalance, before the failed record is processed again continues after it.

> **Note**
> Use the pausable EIP with `consumersCount=1` (the default). The consumer threads of an endpoint share one `KafkaConsumerListener`, which works with one Kafka consumer at a time.

> **Important**
> The pausable EIP is meant to be used as a support mechanism when **there is an exception** somewhere in the route that prevents the exchange from being processed. More specifically, the check called by the `pausable` EIP should be used to test for transient conditions preventing the exchange from being processed.

> **Note**
> When using pausable consumers, it is recommended to set `autoCommitEnable=false` and `allowManualCommit=true` so that offsets are only committed after successful processing. With `autoCommitEnable=true`, Kafka may auto-commit offsets for records that were polled but not yet processed, which can lead to message loss during pause/resume cycles.

> **Note**
> most users should prefer using the [RoutePolicy](../../manual/route-policy.md), which offers better control of the route.

### Kafka Headers propagation

When consuming messages from Kafka, headers will be propagated to camel exchange headers automatically. Producing flow backed by same behaviour - camel headers of particular exchange will be propagated to kafka message headers.

Since kafka headers allow only `byte[]` values, in order camel exchange header to be propagated its value should be serialized to `bytes[]`, otherwise header will be skipped. The following header value types are supported: `String`, `Integer`, `Long`, `Double`, `Boolean`, `byte[]`. Note: all headers propagated **from** kafka **to** camel exchange will contain `byte[]` value by default.

The default header serializer writes the values as follows:

 
| Type | Bytes in the Kafka header |
| --- | --- |
| `String` | The text in the default charset of the JVM (UTF-8 by default) |
| `Integer` | 4 bytes, binary big-endian |
| `Long` | 8 bytes, binary big-endian |
| `Double` | 8 bytes, binary big-endian (IEEE 754) |
| `Boolean` | The text `true` or `false` |
| `byte[]` | As is |
| Other types | Converted to `byte[]` with the type converter; the header is skipped when that fails |

On the consumer side, with the default header deserializer, a header value is the `byte[]` of the Kafka header. Read a text header with `getHeader("name", String.class)`. A number that a Camel producer wrote as an `Integer` or `Long` is binary, not text: read it with `KafkaSerdeHelper.numericHeader` or a custom `headerDeserializer`, as shown in [The Kafka idempotent repository](others/kafka-commits.md#_the_kafka_idempotent_repository).

To override default functionality, these uri parameters can be set: `headerDeserializer` for `from` route and `headerSerializer` for `to` route. For example:

**Java**

```java
from("kafka:my_topic?headerDeserializer=#myDeserializer")
    .to("kafka:my_topic?headerSerializer=#mySerializer");
```

**XML**

```xml
<route>
  <from uri="kafka:my_topic?headerDeserializer=#myDeserializer"/>
  <to uri="kafka:my_topic?headerSerializer=#mySerializer"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:my_topic
      parameters:
        headerDeserializer: "#myDeserializer"
      steps:
        - to:
            uri: kafka:my_topic
            parameters:
              headerSerializer: "#mySerializer"
```

By default, all headers are being filtered by `KafkaHeaderFilterStrategy`. Strategy filters out headers which start with `Camel` or `org.apache.camel` prefixes. Default strategy can be overridden by using `headerFilterStrategy` uri parameter in both `to` and `from` routes:

**Java**

```java
from("kafka:my_topic?headerFilterStrategy=#myStrategy")
    .to("kafka:my_topic?headerFilterStrategy=#myStrategy");
```

**XML**

```xml
<route>
  <from uri="kafka:my_topic?headerFilterStrategy=#myStrategy"/>
  <to uri="kafka:my_topic?headerFilterStrategy=#myStrategy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:my_topic
      parameters:
        headerFilterStrategy: "#myStrategy"
      steps:
        - to:
            uri: kafka:my_topic
            parameters:
              headerFilterStrategy: "#myStrategy"
```

`myStrategy` object should be a subclass of `HeaderFilterStrategy` and must be placed in the Camel registry, either manually or by registration as a bean in Spring, as it is `CamelContext` aware.

### Sending several records at once

With `useIterator=true` (the default), the producer does not send a body that is an `Iterable` or an `Iterator` as one record. It sends one record per element, and the exchange continues once Kafka has acknowledged all of them. A Jackson JSON array node is also sent as one record per element. Set `useIterator=false` to send such a body as one record.

An element can be an `Exchange` or a `Message`, for example the `List<Exchange>` that the Aggregate EIP builds with `AggregationStrategies.groupedExchange()`. For such an element, the producer reads these headers from the element:

-   `CamelKafkaKey`: the key of the record. The `key` option is only used when the element has no such header.
    
-   `CamelKafkaOverrideTopic`: the topic of the record.
    
-   `CamelKafkaPartitionKey`: the partition, unless the `partitionKey` option is set.
    
-   `CamelKafkaOverrideTimestamp`: the timestamp of the record.
    

For any other element, such as a `String`, every record goes to the topic of the message that holds the body, with the key of the `key` option. The `CamelKafkaKey` header of that message is not used.

By default, every record gets the Kafka headers made from the message that holds the body. Set `batchWithIndividualHeaders=true` to make the Kafka headers of each record from its own `Exchange` or `Message` element.

With `recordMetadata=true`, the `CamelKafkaRecordMeta` header holds the `RecordMetadata` of every record, and each `Exchange` or `Message` element gets the metadata of its own record.

> **Note**
> The Kafka producer has no request-reply. With the `InOut` exchange pattern, the exchange continues once Kafka has acknowledged the record, and the body is unchanged.

### Custom Subscription Adapters

Applications with complex subscription logic may provide a custom bean to handle the subscription process. To so, it is necessary to implement the interface `SubscribeAdapter`.

_Java-only: custom subscribe adapter class_

```java
public class CustomSubscribeAdapter implements SubscribeAdapter {
    @Override
    public void subscribe(Consumer<?, ?> consumer, ConsumerRebalanceListener reBalanceListener, TopicInfo topicInfo) {
        if (topicInfo.isPattern()) {
            consumer.subscribe(topicInfo.getPattern(), reBalanceListener);
        } else {
            consumer.subscribe(topicInfo.getTopics(), reBalanceListener);
        }
    }
}
```

Then, it is necessary to add it as a named bean instance to the registry:

_Java-only: registering the bean_

```java
context.getRegistry().bind("subscribeAdapter", new CustomSubscribeAdapter());
```

The adapter is looked up by the name `subscribeAdapter`, and every Kafka consumer of the CamelContext uses it.

To consume chosen partitions instead of subscribing to the topics, call `assign` in the adapter:

_Java-only: subscribe adapter that assigns partition 0 of each topic_

```java
public class AssignSubscribeAdapter implements SubscribeAdapter {
    @Override
    public void subscribe(Consumer<?, ?> consumer, ConsumerRebalanceListener reBalanceListener, TopicInfo topicInfo) {
        consumer.assign(topicInfo.getTopics().stream().map(t -> new TopicPartition(t, 0)).toList());
    }
}
```

With `assign`, Kafka does not rebalance, and does not call the rebalance listener. The consumer starts from the committed offset of its `groupId`, or else from `autoOffsetReset`. The `seekTo` option and a resume strategy, which act when partitions are assigned by a rebalance, are not applied. With `consumersCount` greater than 1, each consumer assigns itself the same partitions, so they all read the same records.

### Interoperability

#### JMS

When interoperating Kafka and JMS, it may be necessary to coerce the JMS headers into their expected type.

For instance, when consuming messages from Kafka carrying JMS headers and then sending them to a JMS broker, those headers are first deserialized into a byte array. Then, the `camel-jms` component tries to coerce this byte array into the specific type used by. However, both the origin endpoint as well as how this was setup on the code itself may affect how the data is serialized and deserialized. As such, it is not feasible to naively assume the data type of the byte array.

To address this issue, we provide a custom header deserializer to force Kafka to de-serialize the JMS data according to the JMS specification. This approach ensures that the headers are properly interpreted and processed by the camel-jms component.

Due to the inherent complexity of each possible system and endpoint, it may not be possible for this deserializer to cover all possible scenarios. As such, it is provided as model that can be modified and/or adapted for the specific needs of each application.

To utilize this solution, you need to modify the route URI on the consumer end of the pipeline by including the `headerDeserializer` option. For example:

**Java**

```java
from("kafka:topic?headerDeserializer=#class:org.apache.camel.component.kafka.consumer.support.interop.JMSDeserializer")
    .to("direct:process");
```

**XML**

```xml
<route>
  <from uri="kafka:topic?headerDeserializer=#class:org.apache.camel.component.kafka.consumer.support.interop.JMSDeserializer"/>
  <to uri="direct:process"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:topic
      parameters:
        headerDeserializer: "#class:org.apache.camel.component.kafka.consumer.support.interop.JMSDeserializer"
      steps:
        - to:
            uri: direct:process
```

### Producer Performance

If the producer is performing too slowly for your needs, you may want to aggregate the exchanges before sending.

**Java**

```java
from("direct:start")
    .aggregate(constant(true), new GroupedExchangeAggregationStrategy())
        .completionSize(100)
        .completionTimeout(1000)
    .to("kafka:my-topic");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <aggregate aggregationStrategy="#groupedExchange" completionSize="100" completionTimeout="1000">
    <correlationExpression>
      <constant>true</constant>
    </correlationExpression>
    <to uri="kafka:my-topic"/>
  </aggregate>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - aggregate:
            aggregationStrategy: "#groupedExchange"
            completionSize: 100
            completionTimeout: "1000"
            correlationExpression:
              constant:
                expression: "true"
            steps:
              - to:
                  uri: kafka:my-topic
```

> **Tip**
> In XML and YAML, register the `GroupedExchangeAggregationStrategy` as a bean named `groupedExchange` in the registry.

The reason for this is related to how the producer handles the two different cases:

-   with the `aggregate` it should process the messages in a "batch-sized chunk" semi-asynchronously (that is, send all messages in the batch and then wait for their acknowledgements)
    
-   without that, it sends synchronously, eventually blocking on the record metadata fetch per exchange.
    

> **Note**
> the downside of this approach is an increased number of in-flight exchanges and the potential risks (even though small and rare) associated with that.

## Examples

### Consuming messages from Kafka

Here is the minimal route you need to read messages from Kafka. Set `groupId` so that the consumer resumes from its committed offsets after a restart (see [Consumer groups](#_consumer_groups)).

**Java**

```java
from("kafka:test?brokers=localhost:9092&groupId=my-group")
    .log("Message received from Kafka : ${body}")
    .log("    on the topic ${headers[CamelKafkaTopic]}")
    .log("    on the partition ${headers[CamelKafkaPartition]}")
    .log("    with the offset ${headers[CamelKafkaOffset]}")
    .log("    with the key ${headers[CamelKafkaKey]}")
```

**XML**

```xml
<route>
  <from uri="kafka:test?brokers=localhost:9092&amp;groupId=my-group"/>
  <log message="Message received from Kafka : ${body}"/>
  <log message="    on the topic ${headers[CamelKafkaTopic]}"/>
  <log message="    on the partition ${headers[CamelKafkaPartition]}"/>
  <log message="    with the offset ${headers[CamelKafkaOffset]}"/>
  <log message="    with the key ${headers[CamelKafkaKey]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:test
      parameters:
        brokers: "localhost:9092"
        groupId: my-group
      steps:
        - log:
            message: "Message received from Kafka : ${body}"
        - log:
            message: "    on the topic ${headers[CamelKafkaTopic]}"
        - log:
            message: "    on the partition ${headers[CamelKafkaPartition]}"
        - log:
            message: "    with the offset ${headers[CamelKafkaOffset]}"
        - log:
            message: "    with the key ${headers[CamelKafkaKey]}"
```

If you need to consume messages from multiple topics, you can use a comma separated list of topic names.

**Java**

```java
from("kafka:test,test1,test2?brokers=localhost:9092&groupId=my-group")
    .log("Message received from Kafka : ${body}")
    .log("    on the topic ${headers[CamelKafkaTopic]}")
    .log("    on the partition ${headers[CamelKafkaPartition]}")
    .log("    with the offset ${headers[CamelKafkaOffset]}")
    .log("    with the key ${headers[CamelKafkaKey]}")
```

**XML**

```xml
<route>
  <from uri="kafka:test,test1,test2?brokers=localhost:9092&amp;groupId=my-group"/>
  <log message="Message received from Kafka : ${body}"/>
  <log message="    on the topic ${headers[CamelKafkaTopic]}"/>
  <log message="    on the partition ${headers[CamelKafkaPartition]}"/>
  <log message="    with the offset ${headers[CamelKafkaOffset]}"/>
  <log message="    with the key ${headers[CamelKafkaKey]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: "kafka:test,test1,test2"
      parameters:
        brokers: "localhost:9092"
        groupId: my-group
      steps:
        - log:
            message: "Message received from Kafka : ${body}"
        - log:
            message: "    on the topic ${headers[CamelKafkaTopic]}"
        - log:
            message: "    on the partition ${headers[CamelKafkaPartition]}"
        - log:
            message: "    with the offset ${headers[CamelKafkaOffset]}"
        - log:
            message: "    with the key ${headers[CamelKafkaKey]}"
```

It’s also possible to subscribe to multiple topics giving a pattern as the topic name and using the `topicIsPattern` option.

**Java**

```java
from("kafka:test.*?brokers=localhost:9092&groupId=my-group&topicIsPattern=true")
    .log("Message received from Kafka : ${body}")
    .log("    on the topic ${headers[CamelKafkaTopic]}")
    .log("    on the partition ${headers[CamelKafkaPartition]}")
    .log("    with the offset ${headers[CamelKafkaOffset]}")
    .log("    with the key ${headers[CamelKafkaKey]}")
```

**XML**

```xml
<route>
  <from uri="kafka:test.*?brokers=localhost:9092&amp;groupId=my-group&amp;topicIsPattern=true"/>
  <log message="Message received from Kafka : ${body}"/>
  <log message="    on the topic ${headers[CamelKafkaTopic]}"/>
  <log message="    on the partition ${headers[CamelKafkaPartition]}"/>
  <log message="    with the offset ${headers[CamelKafkaOffset]}"/>
  <log message="    with the key ${headers[CamelKafkaKey]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: "kafka:test.*"
      parameters:
        brokers: "localhost:9092"
        groupId: my-group
        topicIsPattern: true
      steps:
        - log:
            message: "Message received from Kafka : ${body}"
        - log:
            message: "    on the topic ${headers[CamelKafkaTopic]}"
        - log:
            message: "    on the partition ${headers[CamelKafkaPartition]}"
        - log:
            message: "    with the offset ${headers[CamelKafkaOffset]}"
        - log:
            message: "    with the key ${headers[CamelKafkaKey]}"
```

When consuming messages from Kafka, you can use your own offset management and not delegate this management to Kafka. To keep the offsets, the component needs a `StateRepository` implementation such as `FileStateRepository`. This bean should be available in the registry. Here how to use it :

> **Note**
> The `FileStateRepository` bean must be registered in the Camel registry before it can be referenced by the route.

_Java-only: registering the bean_

```java
FileStateRepository repository = FileStateRepository.fileStateRepository(new File("/path/to/repo.dat"));

// Bind this repository into the Camel registry
Registry registry = createCamelRegistry();
registry.bind("offsetRepo", repository);
```

**Java**

```java
from("kafka:my-topic?brokers=localhost:9092&groupId=A&autoOffsetReset=earliest&offsetRepository=#offsetRepo")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="kafka:my-topic?brokers=localhost:9092&amp;groupId=A&amp;autoOffsetReset=earliest&amp;offsetRepository=#offsetRepo"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:my-topic
      parameters:
        brokers: "localhost:9092"
        groupId: A
        autoOffsetReset: earliest
        offsetRepository: "#offsetRepo"
      steps:
        - to:
            uri: mock:result
```

### Producing messages to Kafka

Here is the minimal route you need to produce messages to Kafka.

**Java**

```java
from("direct:start")
    .setBody(constant("Message from Camel"))
    .setHeader("CamelKafkaKey", constant("Camel"))
    .to("kafka:test?brokers=localhost:9092");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setBody>
    <constant>Message from Camel</constant>
  </setBody>
  <setHeader name="CamelKafkaKey">
    <constant>Camel</constant>
  </setHeader>
  <to uri="kafka:test?brokers=localhost:9092"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              constant:
                expression: "Message from Camel"
        - setHeader:
            name: CamelKafkaKey
            expression:
              constant:
                expression: "Camel"
        - to:
            uri: kafka:test
            parameters:
              brokers: "localhost:9092"
```

> **Tip**
> The header name is `CamelKafkaKey`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Kafka endpoint is configured using URI syntax:

```
kafka:topic
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **topic** (common) | **Required** Name of the topic. On the consumer, a comma-separated list of topics, or a regular expression when topicIsPattern is enabled. On the producer, a single topic: the CamelKafkaOverrideTopic header overrides it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **additionalProperties** (common) | Sets additional properties for either kafka consumer or kafka producer in case they can’t be set directly on the camel configurations (e.g.: new Kafka properties that are not reflected yet in Camel configurations), the properties have to be prefixed with additionalProperties., e.g.: additionalProperties.transactional.id=12345&additionalProperties.schema.registry.url=http://localhost:8811/avro. If the properties are set in the application.properties file, they must be prefixed with camel.component.kafka.additional-properties (camel.component.kafka-share.additional-properties for the Kafka Share component) followed by the property name enclosed in square brackets, for example the delivery.timeout.ms property in square brackets. When sslContextParameters is configured, additional properties whose names start with ssl. are ignored because that SSL context configures the complete TLS engine. This is a multi-value option with prefix: additionalProperties. |  | Map |
| **brokers** (common) | URL of the Kafka brokers to use. The format is host1:port1,host2:port2, and the list can be a subset of brokers or a VIP pointing to a subset of brokers. This option is known as bootstrap.servers in the Kafka documentation. |  | String |
| **clientId** (common) | The client id is a user-specified string sent in each request to help trace calls. It should logically identify the application making the request. |  | String |
| **connectionMaxIdleMs** (common) | Close idle connections after the number of milliseconds specified by this config. | 540000 | Integer |
| **exactlyOnce** (common) | Enables Kafka read-process-write exactly-once mode. On the source endpoint, also configure allowManualCommit=true, autoCommitEnable=false, breakOnFirstError=true and an explicit, non-blank groupId. On the destination endpoint, configure an explicit transactionalId base that is unique to this Camel runtime instance and stable across restarts. Camel appends the owning route id so producers in different routes do not share a Kafka transactional id. transacted=true without an explicit transactional id is not sufficient for exactly-once mode. | false | boolean |
| **headerFilterStrategy** (common) | To use a custom HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **metadataMaxAgeMs** (common) | The period of time in milliseconds after which we force a refresh of metadata even if we haven’t seen any partition leadership changes to proactively discover any new brokers or partitions. | 300000 | Integer |
| **metricReporters** (common) | A list of classes to use as metrics reporters. Implementing the org.apache.kafka.common.metrics.MetricsReporter interface allows plugging in classes that will be notified of new metric creation. When custom reporters are set and org.apache.kafka.common.metrics.JmxReporter is needed, it has to be explicitly added to the list. |  | String |
| **metricsSampleWindowMs** (common) | The window of time a metrics sample is computed over. | 30000 | Integer |
| **noOfMetricsSample** (common) | The number of samples maintained to compute metrics. | 2 | Integer |
| **receiveBufferBytes** (common) | The size of the TCP receive buffer (SO\_RCVBUF) to use when reading data. If the value is -1, the OS default will be used. | 65536 | Integer |
| **reconnectBackoffMaxMs** (common) | The maximum amount of time in milliseconds to wait when reconnecting to a broker that has repeatedly failed to connect. If provided, the backoff per host will increase exponentially for each consecutive connection failure, up to this maximum. After calculating the backoff increase, 20% random jitter is added to avoid connection storms. | 1000 | Integer |
| **reconnectBackoffMs** (common) | The base amount of time to wait before attempting to reconnect to a given host. This avoids repeatedly connecting to a host in a tight loop. This backoff applies to all connection attempts by the client to a broker. This value is the initial backoff value and will increase exponentially for each consecutive connection failure, up to the reconnectBackoffMaxMs value. | 50 | Integer |
| **retryBackoffMaxMs** (common) | The maximum amount of time in milliseconds to wait when retrying a request to the broker that has repeatedly failed. If provided, the backoff per client will increase exponentially for each failed request, up to this maximum. To prevent all clients from being synchronized upon retry, a randomized jitter with a factor of 0.2 will be applied to the backoff, resulting in the backoff falling within a range between 20% below and 20% above the computed value. If retry.backoff.ms is set to be higher than retry.backoff.max.ms, then retry.backoff.max.ms will be used as a constant backoff from the beginning without any exponential increase. | 1000 | Integer |
| **retryBackoffMs** (common) | The amount of time to wait before attempting to retry a failed request to a given topic partition. This avoids repeatedly sending requests in a tight loop under some failure scenarios. This value is the initial backoff value and will increase exponentially for each failed request, up to the retry.backoff.max.ms value. | 100 | Integer |
| **sendBufferBytes** (common) | The size of the TCP send buffer (SO\_SNDBUF) to use when sending data. If the value is -1, the OS default will be used. | 131072 | Integer |
| **shutdownTimeout** (common) | Timeout in milliseconds to wait gracefully for the consumer or producer to shut down and terminate its worker threads. | 30000 | int |
| **allowManualCommit** (consumer) | Whether to allow manual commits with KafkaManualCommit. If enabled, the consumer stores a KafkaManualCommit in the CamelKafkaManualCommit header of each exchange (in batching mode, the one of the last record), and the route calls its commit() method to commit the offset of the record. Disable autoCommitEnable too, otherwise the Kafka consumer also commits the offsets in the background. How commit() commits is set by kafkaManualCommitFactory. | false | boolean |
| **autoCommitEnable** (consumer) | Whether the Kafka consumer commits the offsets periodically in the background (enable.auto.commit), every autoCommitIntervalMs. Camel turns it off when offsetRepository is set or batching is enabled. When off, the offsets are committed by the route with allowManualCommit, by Camel to the offsetRepository, or by Camel after each batch in batching mode; otherwise no offsets are committed. | true | boolean |
| **autoCommitIntervalMs** (consumer) | The frequency in milliseconds that the consumer offsets are auto-committed to Kafka if autoCommitEnable is set to true. | 5000 | Integer |
| **autoOffsetReset** (consumer) | Where a consumer group starts reading when it has no committed offset, or the committed offset is out of range. Valid values are: earliest (seek to the earliest available offset), latest (seek to the latest offset, the default), none (throw an exception if no previous offset is found), by\_duration: followed by an ISO-8601 duration (e.g. by\_duration:PT5M or by\_duration:P1D; requires Kafka 4.0 or later). | latest | String |
| **batching** (consumer) | Whether the consumer processes the records in batches instead of one exchange per record. The body of a batch exchange is a List with the exchanges of the records. A batch is processed when it has maxPollRecords records, when batchingIntervalMs has passed, or when a poll returns no records and pollTimeoutMs has passed since the batch was started. Batching turns off the Kafka auto commit: unless allowManualCommit or offsetRepository is set, Camel commits the offsets of a batch asynchronously when its exchange completes successfully. | false | boolean |
| **batchingIntervalMs** (consumer) | In batching mode, the time in milliseconds after which an incomplete batch (fewer than maxPollRecords records) is processed. The check is done after each poll, so the batch is processed up to pollTimeoutMs later: with 10000 and the default pollTimeoutMs of 5000, an incomplete batch is processed after 10 to 15 seconds. If not set, an incomplete batch is processed only when a poll returns no records and pollTimeoutMs has passed since the batch was started. |  | Integer |
| **breakOnFirstError** (consumer) | Whether the consumer stops at the first exchange that fails (an exception that the error handler did not handle) and consumes that record again. If false, the consumer logs the failure with the exceptionHandler and goes on with the next record. If true, Camel commits the offsets of the records before the failed record (with allowManualCommit, only when kafkaManualCommitFactory is DefaultKafkaManualCommitFactory or DefaultKafkaManualAsyncCommitFactory; without it, only with offsetRepository; otherwise nothing is committed), seeks the same Kafka consumer back to the last committed offset, waits breakOnFirstErrorDelayMs, and polls again: the failed record is consumed again, and so are the records after the last commit. A record that always fails is consumed again and again, so handle such errors with the Camel error handler. In batching mode, nothing is committed with allowManualCommit; without it the offset of the first record of the failed batch is committed, so the whole batch is consumed again. | false | boolean |
| **breakOnFirstErrorDelayMs** (consumer) | The time in milliseconds that the consumer waits after a breakOnFirstError failure, before it polls again. The same Kafka consumer seeks back to the last committed offset and retries the failed record, without closing the consumer or rebalancing the group. 0 polls again at once. A record that always fails is retried after every delay, so handle such errors with the Camel error handler. The delay must stay below max.poll.interval.ms, otherwise the consumer leaves the group. | 1000 | long |
| **checkCrcs** (consumer) | Automatically check the CRC32 of the records consumed. This ensures no on-the-wire or on-disk corruption to the messages occurred. This check adds some overhead, so it may be disabled in cases seeking extreme performance. | true | Boolean |
| **commitTimeoutMs** (consumer) | The maximum time, in milliseconds, that a synchronous commit (commitSync) waits for the broker: the commit() of KafkaManualCommit with the default or the DefaultKafkaManualCommitFactory, and the commit of breakOnFirstError with that factory. When it expires, the commit fails with org.apache.kafka.common.errors.TimeoutException. It also bounds the close of the Kafka consumer when the consumer stops, which makes the last auto-commit and waits for the pending async commits, instead of the 30 seconds default of the Kafka client. | 5000 | Long |
| **consumerRequestTimeoutMs** (consumer) | The configuration controls the maximum amount of time the client will wait for the response of a request. If the response is not received before the timeout elapsed, the client will resend the request if necessary or fail the request if retries are exhausted. | 30000 | Integer |
| **consumersCount** (consumer) | The number of Kafka consumers that the endpoint runs, each on its own thread with its own connection to the brokers. They are members of the same consumer group, so they share the partitions of the topic: the consumers beyond the number of partitions (counting the consumers of all the application instances) get no records. With groupInstanceId, each consumer gets its own group instance id. | 1 | int |
| **fetchMaxBytes** (consumer) | The maximum amount of data the server should return for a fetch request. This is not an absolute maximum, if the first message in the first non-empty partition of the fetch is larger than this value, the message will still be returned to ensure that the consumer can make progress. The maximum message size accepted by the broker is defined via message.max.bytes (broker config) or max.message.bytes (topic config). Note that the consumer performs multiple fetches in parallel. | 52428800 | Integer |
| **fetchMinBytes** (consumer) | The minimum amount of data the server should return for a fetch request. If insufficient data is available, the request will wait for that much data to accumulate before answering the request. | 1 | Integer |
| **fetchWaitMaxMs** (consumer) | The maximum time, in milliseconds, that the server blocks before answering a fetch request when there isn’t enough data to immediately satisfy fetchMinBytes. | 500 | Integer |
| **groupId** (consumer) | A string that uniquely identifies the group of consumer processes to which this consumer belongs. By setting the same group id, multiple processes can indicate that they are all part of the same consumer group. It takes precedence over a group.id set in additionalProperties. If neither is set, the consumer uses a generated group id, a new one at each start, and logs a WARN: it does not resume from the offsets committed before a restart, and each instance of the application receives every record. Set it on a consumer that must resume after a restart or share the records with other instances. |  | String |
| **groupInstanceId** (consumer) | A unique identifier of the consumer instance provided by the end user. Only non-empty strings are permitted. If set, the consumer is treated as a static member, which means that only one instance with this ID is allowed in the consumer group at any time. This can be used in combination with a larger session timeout to avoid group rebalances caused by transient unavailability (e.g., process restarts). If not set, the consumer will join the group as a dynamic member, which is the traditional behavior. When consumersCount is greater than 1, each consumer is a static member of its own, with this ID followed by a dash and the index of the consumer (myId-0, myId-1, …​). |  | String |
| **groupProtocol** (consumer) | 
The consumer group protocol to use. The classic protocol uses the traditional partition assignment and rebalancing mechanism. The consumer protocol enables the new KIP-848 consumer rebalance protocol which provides faster and more efficient rebalancing. When set to consumer, classic-only properties (heartbeatIntervalMs, sessionTimeoutMs, partitionAssignor) are automatically excluded from the consumer configuration.

Enum values:

-   classic
    
-   consumer
    





 | classic | String |
| **groupRemoteAssignor** (consumer) | The name of the server-side assignor to use when groupProtocol is set to consumer. If not specified, the group coordinator uses the default assignor configured on the broker (group.consumer.assignors). |  | String |
| **headerDeserializer** (consumer) | To use a custom KafkaHeaderDeserializer to deserialize kafka headers values. |  | KafkaHeaderDeserializer |
| **heartbeatIntervalMs** (consumer) | The expected time between heartbeats to the consumer coordinator when using Kafka’s group management facilities. Heartbeats are used to ensure that the consumer’s session stays active and to facilitate rebalancing when new consumers join or leave the group. This option is only used when groupProtocol is set to classic. In that case, the value must be set lower than sessionTimeoutMs, but typically should be set no higher than 1/3 of that value. It can be adjusted even lower to control the expected time for normal rebalances. When groupProtocol is set to consumer, the heartbeat interval is controlled by the broker with group.consumer.heartbeat.interval.ms, and this option is left out of the consumer configuration. | 3000 | Integer |
| **keyDeserializer** (consumer) | Deserializer class for the key that implements the Deserializer interface. | org.apache.kafka.common.serialization.StringDeserializer | String |
| **maxPartitionFetchBytes** (consumer) | The maximum amount of data per-partition the server will return. This is not an absolute maximum, if the first record batch in the first non-empty partition of the fetch is larger than this value, the batch will still be returned to ensure that the consumer can make progress. The maximum record batch size accepted by the broker is defined via message.max.bytes (broker config) or max.message.bytes (topic config). See fetchMaxBytes for limiting the consumer request size. | 1048576 | Integer |
| **maxPollIntervalMs** (consumer) | The maximum delay between invocations of poll() when using consumer group management. This places an upper bound on the amount of time that the consumer can be idle before fetching more records. If poll() is not called before expiration of this timeout, then the consumer is considered failed, and the group will re-balance to reassign the partitions to another member. | 300000 | Integer |
| **maxPollRecords** (consumer) | The maximum number of records returned in a single call to poll(). It does not change how much data the consumer fetches from the brokers. In batching mode, it is also the maximum number of records in a batch. | 500 | Integer |
| **offsetRepository** (consumer) | The repository (a StateRepository) in which the consumer stores the offset of each partition, under the key topic/partition, after it has processed the records of the partition. When a partition is assigned, the consumer seeks to the stored offset, so it resumes after the last stored record. Setting it turns off the Kafka auto commit, and without allowManualCommit the offsets are not committed to Kafka. seekTo is not used when it is set. |  | StateRepository |
| **partitionAssignor** (consumer) | The class names of the partition assignment strategies, ordered by preference, that the client will use to distribute partition ownership amongst consumer instances when group management is used. Multiple class names can be separated by comma. If not set, the Kafka default is used: org.apache.kafka.clients.consumer.RangeAssignor and org.apache.kafka.clients.consumer.CooperativeStickyAssignor. This uses the RangeAssignor, but allows upgrading to the CooperativeStickyAssignor with a single rolling restart that removes the RangeAssignor from the list. This option is only used when groupProtocol is set to classic. |  | String |
| **pollOnError** (consumer) | 

What to do when the Kafka consumer throws an exception while polling, for example for a record that cannot be deserialized. DISCARD logs it and polls again. ERROR\_HANDLER routes the exception to the Camel error handler of the route and polls again, but stops the consumer on an authentication or authorization error. RECONNECT closes the Kafka consumer and creates a new one, which polls again from the committed offset, but stops the consumer on an authentication error. RETRY polls again with the same Kafka consumer. STOP stops the consumer: restart the route to consume again. DISCARD and ERROR\_HANDLER skip a record that cannot be deserialized (the consumer seeks to the next offset); the other exceptions do not move the offsets. Not used when the component has a pollExceptionStrategy or a pollExceptionStrategyFactory.

Enum values:

-   DISCARD
    
-   ERROR\_HANDLER
    
-   RECONNECT
    
-   RETRY
    
-   STOP
    





 | ERROR\_HANDLER | PollOnError |
| **pollTimeoutMs** (consumer) | The maximum time, in milliseconds, that each poll() of the Kafka consumer waits for records when none are available. In batching mode, an incomplete batch is also processed when a poll returns no records and this time has passed since the batch was started. | 5000 | Long |
| **preValidateHostAndPort** (consumer) | Whether to eager validate that broker host:port is valid and can be DNS resolved to known host during starting this consumer. If the validation fails, then an exception is thrown, which makes Camel fail fast. Disabling this will postpone the validation after the consumer is started, and Camel will keep re-connecting in case of validation or DNS resolution error. | true | boolean |
| **seekTo** (consumer) | 

Seeks the consumer to the beginning (BEGINNING) or to the end (END) of each partition that is assigned to it, regardless of the committed offset: BEGINNING reads all the records of the partition again, END skips the records that are already there. The seek is done only the first time a partition is assigned after the route starts. A later assignment of the same partition, after a rebalance or a reconnect, keeps the committed offset. Not used when offsetRepository is set.

Enum values:

-   BEGINNING
    
-   END
    





 |  | SeekPolicy |
| **sessionTimeoutMs** (consumer) | The timeout used to detect client failures when using Kafka’s group management facility. The client sends periodic heartbeats to indicate its liveness to the broker. If no heartbeats are received by the broker before the expiration of this session timeout, then the broker will remove this client from the group and initiate a rebalance. Note that the value must be in the allowable range as configured in the broker configuration by group.min.session.timeout.ms and group.max.session.timeout.ms. This option is only used when groupProtocol is set to classic. When groupProtocol is set to consumer, the session timeout is controlled by the broker with group.consumer.session.timeout.ms, and this option is left out of the consumer configuration. | 45000 | Integer |
| **specificAvroReader** (consumer) | This enables the use of a specific Avro reader for use with the in multiple Schema registries documentation with Avro Deserializers implementation. This option is only available externally (not standard Apache Kafka). When schemaRegistryVendor is set, it is set under the property of the vendor (for apicurio apicurio.registry.use-specific-avro-reader, for aws-glue avroRecordType=SPECIFIC\_RECORD). | false | boolean |
| **topicIsPattern** (consumer) | Whether the topic is a regular expression (java.util.regex.Pattern): the consumer subscribes to every topic whose name matches it, also to the topics created later, which the Kafka consumer finds when it refreshes its metadata (see metadataMaxAgeMs). | false | boolean |
| **valueDeserializer** (consumer) | Deserializer class for value that implements the Deserializer interface. | org.apache.kafka.common.serialization.StringDeserializer | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **isolationLevel** (consumer (advanced)) | 

Controls how to read messages written transactionally. If set to read\_committed, consumer.poll() will only return transactional messages which have been committed. If set to read\_uncommitted (the default), consumer.poll() will return all messages, even transactional messages which have been aborted. Non-transactional messages will be returned unconditionally in either mode. Messages will always be returned in offset order. Hence, in read\_committed mode, consumer.poll() will only return messages up to the last stable offset (LSO), which is the one less than the offset of the first open transaction. In particular, any messages appearing after messages belonging to ongoing transactions will be withheld until the relevant transaction has been completed. As a result, read\_committed consumers will not be able to read up to the high watermark when there are in flight transactions. Further, when in read\_committed the seekToEnd method will return the LSO.

Enum values:

-   read\_uncommitted
    
-   read\_committed
    





 | read\_uncommitted | String |
| **kafkaManualCommitFactory** (consumer (advanced)) | The factory that creates the KafkaManualCommit of each exchange when allowManualCommit is enabled, which also selects how the offsets are committed. With DefaultKafkaManualCommitFactory, commit() commits synchronously (commitSync). With DefaultKafkaManualAsyncCommitFactory, commit() records the offset and the consumer thread commits it asynchronously (commitAsync) before its next poll, so commit() can be called from another thread. With these two, breakOnFirstError also commits the records before the failed record (not in batching mode). When not set, commit() commits synchronously. When not set, or with a custom factory (which creates custom KafkaManualCommit instances), Camel commits no offsets of its own, also not for breakOnFirstError. |  | KafkaManualCommitFactory |
| **batchWithIndividualHeaders** (producer) | When the producer sends each element of an Iterable or Iterator body as a record (see useIterator), whether the Kafka headers of the record of an element that is an Exchange or a Message are made from the headers of that element. If false, every record gets the headers of the message that holds the body. | false | boolean |
| **bufferMemorySize** (producer) | The total bytes of memory the producer can use to buffer records waiting to be sent to the server. If records are sent faster than they can be delivered to the server, the producer will block for maxBlockMs after which it will fail with an exception. This setting should correspond roughly to the total memory the producer will use, but is not a hard bound since not all memory the producer uses is used for buffering. Some additional memory will be used for compression (if compression is enabled) as well as for maintaining in-flight requests. | 33554432 | Integer |
| **compressionCodec** (producer) | 

This parameter allows you to specify the compression codec for all data generated by this producer. Valid values are none, gzip, snappy, lz4 and zstd.

Enum values:

-   none
    
-   gzip
    
-   snappy
    
-   lz4
    
-   zstd
    





 | none | String |
| **deliveryTimeoutMs** (producer) | An upper bound on the time to report success or failure after a call to send() returns. This limits the total time that a record will be delayed prior to sending, the time to await acknowledgement from the broker (if expected), and the time allowed for retriable send failures. The producer may report failure to send a record earlier than this config if either an unrecoverable error is encountered, the retries have been exhausted, or the record is added to a batch which reached an earlier delivery expiration deadline. The value of this config should be greater than or equal to the sum of requestTimeoutMs and lingerMs. | 120000 | Integer |
| **enableIdempotence** (producer) | When set to 'true', the producer will ensure that exactly one copy of each message is written in the stream. If 'false', producer retries due to broker failures, etc., may write duplicates of the retried message in the stream. Note that enabling idempotence requires max.in.flight.requests.per.connection to be less than or equal to 5 (with message ordering preserved for any allowable value), retries to be greater than 0, and acks must be 'all'. Idempotence is enabled by default if no conflicting configurations are set. If conflicting configurations are set and idempotence is not explicitly enabled, idempotence is disabled. If idempotence is explicitly enabled and conflicting configurations are set, a ConfigException is thrown. | true | boolean |
| **headerSerializer** (producer) | The KafkaHeaderSerializer that converts the values of the Camel headers that the headerFilterStrategy lets through into the values of the Kafka record headers. The default DefaultKafkaHeaderSerializer writes a String or a Boolean as text, a Long, Integer or Double as its bytes, keeps a byte\[\], converts other values to byte\[\] with the Camel type converter, and leaves out a header that it cannot convert. |  | KafkaHeaderSerializer |
| **key** (producer) | The key of the records, converted for the keySerializer. It takes precedence over the CamelKafkaKey header, except for an element of an Iterable body (see useIterator) that is an Exchange or a Message with that header. |  | String |
| **keySerializer** (producer) | The serializer class for keys. It must implement the org.apache.kafka.common.serialization.Serializer interface. | org.apache.kafka.common.serialization.StringSerializer | String |
| **lingerMs** (producer) | The producer groups together any records that arrive in between request transmissions into a single, batched, request. Normally, this occurs only under load when records arrive faster than they can be sent out. However, in some circumstances, the client may want to reduce the number of requests even under a moderate load. This setting achieves this by adding a small amount of artificial delay. That is, rather than immediately sending out a record, the producer will wait for up to the given delay to allow other records to be sent so that they can be batched together. This can be thought of as analogous to Nagle’s algorithm in TCP. This setting gives the upper bound on the delay for batching: once we get producerBatchSize worth of records for a partition, it will be sent immediately regardless of this setting, however, if we have fewer than this many bytes accumulated for this partition, we will 'linger' for the specified time waiting for more records to show up. This setting defaults to 5 (i.e., 5ms delay). Increasing it to 50, for example, would have the effect of reducing the number of requests sent but would add up to 50ms of latency to records sent in the absence of load. The default changed from 0 to 5 in Apache Kafka 4.0 as the efficiency gains from larger batches typically result in similar or lower producer latency despite the increased linger. | 5 | Integer |
| **maxBlockMs** (producer) | The configuration controls how long the KafkaProducer’s send(), partitionsFor(), initTransactions(), sendOffsetsToTransaction(), commitTransaction() and abortTransaction() methods will block. For send() this timeout bounds the total time waiting for both metadata fetch and buffer allocation (blocking in the user-supplied serializers or partitioner is not counted against this timeout). For partitionsFor() this time out bounds the time spent waiting for metadata if it is unavailable. The transaction-related methods always block, but may time out if the transaction coordinator could not be discovered or did not respond within the timeout. | 60000 | Integer |
| **maxInFlightRequest** (producer) | The maximum number of unacknowledged requests the client will send on a single connection before blocking. Note that if this setting is set to be greater than 1 and enableIdempotence is set to false, there is a risk of message reordering after a failed send due to retries (i.e., if retries are enabled); if retries are disabled or if enableIdempotence is set to true, ordering will be preserved. Additionally, enabling idempotence requires the value of this setting to be less than or equal to 5, because the broker only retains at most 5 batches for each producer. If the value is more than 5, previous batches may be removed on the broker side. | 5 | Integer |
| **maxRequestSize** (producer) | The maximum size of a request in bytes. This setting will limit the number of record batches the producer will send in a single request to avoid sending huge requests. This is also effectively a cap on the maximum uncompressed record batch size. Note that the server has its own cap on the record batch size (after compression if compression is enabled) which may be different from this. | 1048576 | Integer |
| **partitioner** (producer) | The partitioner class that determines which partition to send a record to. If not set, the default partitioning logic is used: a record with a key goes to a partition chosen by a hash of the key, and a record without a key goes to a sticky partition that changes when at least producerBatchSize bytes have been produced to it. A custom partitioner implements the org.apache.kafka.clients.producer.Partitioner interface. |  | String |
| **partitionerIgnoreKeys** (producer) | Whether the default partitioning logic ignores the record keys (partitioner.ignore.keys): if true, a record with a key goes to a partition as a record without a key does, instead of to the partition of the hash of its key. No effect when partitioner is set. | false | boolean |
| **partitionKey** (producer) | The partition to send the records to. It takes precedence over the CamelKafkaPartitionKey header. If neither is set, the partitioner chooses the partition. |  | Integer |
| **producerBatchSize** (producer) | The producer will attempt to batch records together into fewer requests whenever multiple records are being sent to the same partition. This helps performance on both the client and the server. This configuration controls the default batch size in bytes. No attempt will be made to batch records larger than this size. Requests sent to brokers will contain multiple batches, one for each partition with data available to be sent. A small batch size will make batching less common and may reduce throughput (a batch size of zero will disable batching entirely). A very large batch size may use memory a bit more wastefully as we will always allocate a buffer of the specified batch size in anticipation of additional records. | 16384 | Integer |
| **queueBufferingMaxMessages** (producer) | **Deprecated** Deprecated: this option has no effect. Use bufferMemorySize or maxBlockMs instead. Deprecation note: This option has no effect since the old Scala Kafka producer was removed (CAMEL-9467). Use bufferMemorySize or maxBlockMs instead. | 10000 | Integer |
| **requestRequiredAcks** (producer) | 

The number of acknowledgments the producer requires the leader to have received before considering a request complete. This controls the durability of records that are sent. The following settings are allowed: acks=0 If set to zero, then the producer will not wait for any acknowledgment from the server at all. The record will be immediately added to the socket buffer and considered sent. No guarantee can be made that the server has received the record in this case, and the retry configuration will not take effect (as the client won’t generally know of any failures). The offset given back for each record will always be set to -1. acks=1 This will mean the leader will write the record to its local log but will respond without awaiting full acknowledgment from all followers. In this case should the leader fail immediately after acknowledging the record, but before the followers have replicated it, then the record will be lost. acks=all This means the leader will wait for the full set of in-sync replicas to acknowledge the record. This guarantees that the record will not be lost as long as at least one in-sync replica remains alive. This is the strongest available guarantee. This is equivalent to the acks=-1 setting. Note that enabling idempotence requires this config value to be 'all'. If conflicting configurations are set and idempotence is not explicitly enabled, idempotence is disabled.

Enum values:

-   all
    
-   \-1
    
-   0
    
-   1
    





 | all | String |
| **requestTimeoutMs** (producer) | The configuration controls the maximum amount of time the client will wait for the response of a request. If the response is not received before the timeout elapses, the client will resend the request if necessary or fail the request if retries are exhausted. This should be larger than replica.lag.time.max.ms (a broker configuration) to reduce the possibility of message duplication due to unnecessary producer retries. | 30000 | Integer |
| **retries** (producer) | Number of times to retry a request that fails with a transient error. Setting a value greater than zero will cause the client to resend any record whose send fails with a potentially transient error. Requests will be retried this many times until they succeed, fail with a non-transient error, or the deliveryTimeoutMs expires. Note that this automatic retry will simply resend the same record upon receiving the error. Setting a value of zero will disable this automatic retry behaviour, so that the transient errors will be propagated to the application to be handled. Users should generally prefer to leave this config unset and instead use deliveryTimeoutMs to control retry behavior. Enabling idempotence requires this config value to be greater than 0. If conflicting configurations are set and idempotence is not explicitly enabled, idempotence is disabled. Allowing retries while setting enable.idempotence to false and max.in.flight.requests.per.connection to greater than 1 will potentially change the ordering of records, because if two batches are sent to a single partition, and the first fails and is retried but the second succeeds; then the records in the second batch may appear first. |  | Integer |
| **transacted** (producer) | Whether the producer is transactional, with a transactional.id that Camel makes from the id of the endpoint (endpoint followed by a number, in the order in which Camel creates the endpoints) and the route id. Each exchange sends its records in a Kafka transaction that is committed when the exchange completes, or aborted when it fails. Set transactionalId for an id that stays the same across restarts. Not used when transactionalId or the transactional.id additional property is set. | false | boolean |
| **transactionalId** (producer) | The transactional.id of the producer, which makes it a transactional producer: each exchange sends its records in a Kafka transaction that is committed when the exchange completes, or aborted when it fails. Use an id that is unique to the producer and stays the same across restarts. When it is set, transacted is not used. With exactlyOnce, Camel appends the route id. |  | String |
| **useIterator** (producer) | Sets whether sending to kafka should send the message body as a single record, or use a java.util.Iterator to send multiple records to kafka (if the message body can be iterated). A Jackson JSON array node is sent as one record per element, and any other JSON node (such as an object) as one record. | true | boolean |
| **valueSerializer** (producer) | The serializer class for values (the message body). It must implement the org.apache.kafka.common.serialization.Serializer interface. | org.apache.kafka.common.serialization.StringSerializer | String |
| **workerPool** (producer) | The thread pool on which the producer continues routing the exchange after Kafka has acknowledged the records (the send callback runs on the I/O thread of the Kafka producer, which must not route). Only used when synchronous is disabled. Camel does not shut down a pool set here: you manage its lifecycle. If not set, the producer creates a pool with workerPoolCoreSize and workerPoolMaxSize threads. |  | ExecutorService |
| **workerPoolCoreSize** (producer) | The number of core threads of the worker pool that the producer creates when workerPool is not set, on which it continues routing the exchange after Kafka has acknowledged the records. | 10 | Integer |
| **workerPoolMaxSize** (producer) | The maximum number of threads of the worker pool that the producer creates when workerPool is not set, on which it continues routing the exchange after Kafka has acknowledged the records. | 20 | Integer |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **recordMetadata** (producer (advanced)) | Whether the producer stores the RecordMetadata (topic, partition, offset and timestamp) that Kafka returns for the records it sent, as a List of RecordMetadata in the CamelKafkaRecordMeta header. With an Iterable body (see useIterator), the list has the metadata of every record, and each element that is an Exchange or a Message gets the metadata of its own record in the same header. | false | boolean |
| **kafkaClientFactory** (advanced) | The factory that creates the Kafka clients (org.apache.kafka.clients.consumer.KafkaConsumer and org.apache.kafka.clients.producer.KafkaProducer) from the properties of the endpoint, and gives their bootstrap servers, for example to create clients that extend the Kafka clients. The default DefaultKafkaClientFactory creates the Kafka clients and uses the brokers option. |  | KafkaClientFactory |
| **synchronous** (advanced) | Whether the producer sends synchronously: the routing thread sends the records and waits until Kafka has acknowledged them, and no worker pool is used. If false, the producer is asynchronous: the routing of the exchange continues on the worker pool when Kafka has acknowledged the records. | false | boolean |
| **interceptorClasses** (monitoring) | Comma-separated class names of Kafka interceptors (interceptor.classes), set on both the Kafka producer and the Kafka consumer of the endpoint. A producer interceptor implements org.apache.kafka.clients.producer.ProducerInterceptor, a consumer interceptor org.apache.kafka.clients.consumer.ConsumerInterceptor. A Kafka client fails to start (KafkaException) when the list has an interceptor of the other kind, so use it on an endpoint that only produces or only consumes. |  | String |
| **schemaFormat** (schema) | 

The format of the record values in the schema registry, which selects the serializer and deserializer of the schemaRegistryVendor. Not every vendor supports every format: azure supports only avro. Only used when schemaRegistryVendor is set.

Enum values:

-   avro
    
-   json
    
-   protobuf
    





 | avro | String |
| **schemaRegistryURL** (schema) | URL of the schema registry servers to use. The format is host1:port1,host2:port2. This is known as schema.registry.url in multiple Schema registries documentation. This option is only available externally (not standard Apache Kafka). When schemaRegistryVendor is set, the URL is set under the property of the vendor: schema.registry.url for confluent, apicurio.registry.url for apicurio (the URL of the registry API, such as [http://localhost:8080/apis/registry/v3](http://localhost:8080/apis/registry/v3)), schema.registry.url for azure (the fully qualified namespace, such as my-namespace.servicebus.windows.net), and endpoint for aws-glue (optional, as Glue is addressed by the AWS region). |  | String |
| **schemaRegistryVendor** (schema) | 

The schema registry vendor, which sets up the value serializer (producer), the value deserializer (consumer) and the registry properties of the vendor for the schemaFormat, so that you do not need to know the class names or the property names of the vendor. The schemaRegistryURL is set as the registry URL of the vendor. A valueSerializer or valueDeserializer other than the default, and additionalProperties, take precedence. The serde jars of the vendor must be on the classpath, as Camel does not include them. Leave it unset to configure the serializer, deserializer and registry properties yourself.

Enum values:

-   confluent
    
-   apicurio
    
-   aws-glue
    
-   azure
    





 |  | String |
| **kerberosBeforeReloginMinTime** (security) | Login thread sleep time between refresh attempts. | 60000 | Integer |
| **kerberosConfigLocation** (security) | Location of the kerberos config file. |  | String |
| **kerberosInitCmd** (security) | Kerberos kinit command path. Default is /usr/bin/kinit. | /usr/bin/kinit | String |
| **kerberosPrincipalToLocalRules** (security) | A list of rules for mapping from principal names to short names (typically operating system usernames). The rules are evaluated in order, and the first rule that matches a principal name is used to map it to a short name. Any later rules in the list are ignored. By default, principal names made of a username, a hostname and a Kerberos realm are mapped to the username. For more details on the format, please see the Security Authorization and ACLs documentation (at the Apache Kafka project website). Multiple values can be separated by comma. | DEFAULT | String |
| **kerberosRenewJitter** (security) | Percentage of random jitter added to the renewal time. | 0.05 | Double |
| **kerberosRenewWindowFactor** (security) | Login thread will sleep until the specified window factor of time from last refresh to ticket’s expiry has been reached, at which time it will try to renew the ticket. | 0.8 | Double |
| **oauthClientId** (security) | OAuth client ID. Used when saslAuthType is set to OAUTH. |  | String |
| **oauthClientSecret** (security) | OAuth client secret. Used when saslAuthType is set to OAUTH. |  | String |
| **oauthScope** (security) | OAuth scope. Used when saslAuthType is set to OAUTH. |  | String |
| **oauthTokenEndpointUri** (security) | OAuth token endpoint URI. Used when saslAuthType is set to OAUTH. |  | String |
| **saslAuthType** (security) | 

Simplified authentication type to use. This provides an easier way to configure Kafka authentication without manually setting securityProtocol, saslMechanism, and saslJaasConfig. When set, the appropriate security settings are automatically derived. Note: This is optional. You can still use the traditional approach with explicit securityProtocol, saslMechanism, and saslJaasConfig properties.

Enum values:

-   NONE
    
-   PLAIN
    
-   SCRAM\_SHA\_256
    
-   SCRAM\_SHA\_512
    
-   SSL
    
-   OAUTH
    
-   AWS\_MSK\_IAM
    
-   KERBEROS
    





 |  | KafkaAuthType |
| **saslJaasConfig** (security) | Expose the kafka sasl.jaas.config parameter Example: org.apache.kafka.common.security.plain.PlainLoginModule required username="USERNAME" password="PASSWORD";. |  | String |
| **saslKerberosServiceName** (security) | The Kerberos principal name that Kafka runs as. This can be defined either in Kafka’s JAAS config or in Kafka’s config. |  | String |
| **saslMechanism** (security) | The Simple Authentication and Security Layer (SASL) Mechanism used. For the valid values see [http://www.iana.org/assignments/sasl-mechanisms/sasl-mechanisms.xhtml](http://www.iana.org/assignments/sasl-mechanisms/sasl-mechanisms.xhtml). | GSSAPI | String |
| **saslPassword** (security) | Password for SASL authentication. Used when saslAuthType is set to PLAIN, SCRAM\_SHA\_256, or SCRAM\_SHA\_512. |  | String |
| **saslUsername** (security) | Username for SASL authentication. Used when saslAuthType is set to PLAIN, SCRAM\_SHA\_256, or SCRAM\_SHA\_512. |  | String |
| **schemaRegistryOauthClientId** (security) | The OAuth2 client id to log in to the schema registry with client credentials. Used with schemaRegistryVendor confluent and apicurio. |  | String |
| **schemaRegistryOauthClientSecret** (security) | The OAuth2 client secret to log in to the schema registry with client credentials. |  | String |
| **schemaRegistryOauthScope** (security) | The OAuth2 scope to ask for when logging in to the schema registry with client credentials (optional). |  | String |
| **schemaRegistryOauthTokenEndpoint** (security) | The token endpoint of the OAuth2 server to log in to the schema registry with client credentials, with schemaRegistryOauthClientId and schemaRegistryOauthClientSecret. Used with schemaRegistryVendor confluent (bearer.auth.issuer.endpoint.url) and apicurio (apicurio.registry.auth.service.token.endpoint, such as the token endpoint of a Keycloak realm). |  | String |
| **schemaRegistryPassword** (security) | The password to log in to the schema registry with basic auth, with schemaRegistryUsername. For Confluent Cloud, the API secret. |  | String |
| **schemaRegistryUsername** (security) | The username to log in to the schema registry with basic auth, with schemaRegistryPassword. Used with schemaRegistryVendor confluent (basic.auth.user.info, which is the API key for Confluent Cloud) and apicurio (apicurio.registry.auth.username). The azure and aws-glue vendors log in with the credentials of the environment instead. |  | String |
| **securityProtocol** (security) | Protocol used to communicate with brokers. SASL\_PLAINTEXT, PLAINTEXT, SASL\_SSL and SSL are supported. | PLAINTEXT | String |
| **sslCipherSuites** (security) | A list of cipher suites. This is a named combination of authentication, encryption, MAC and key exchange algorithm used to negotiate the security settings for a network connection using TLS or SSL network protocol. By default, all the available cipher suites are supported. |  | String |
| **sslContextParameters** (security) | SSL configuration using a Camel SSLContextParameters object. When configured, Camel creates Kafka TLS engines with its own SslEngineFactory and this SSL context. It takes precedence over the other SSL endpoint options and additionalProperties entries whose names start with ssl.; only sslEndpointAlgorithm remains applicable for broker hostname verification. |  | SSLContextParameters |
| **sslEnabledProtocols** (security) | The list of protocols enabled for SSL connections. The default is TLSv1.2,TLSv1.3. This means that clients and servers will prefer TLSv1.3 if both support it and fallback to TLSv1.2 otherwise (assuming both support at least TLSv1.2). This default should be fine for most use cases. Also see the documentation of sslProtocol to understand how it can impact the TLS version negotiation behavior. | TLSv1.2,TLSv1.3 | String |
| **sslEndpointAlgorithm** (security) | The endpoint identification algorithm to validate server hostname using server certificate. Use none or false to disable server hostname verification. | https | String |
| **sslKeymanagerAlgorithm** (security) | The algorithm used by key manager factory for SSL connections. Default value is the key manager factory algorithm configured for the Java Virtual Machine. | SunX509 | String |
| **sslKeyPassword** (security) | The password of the private key in the key store file or the PEM key specified in sslKeystoreKey. This is required for clients only if two-way authentication is configured. |  | String |
| **sslKeystoreLocation** (security) | The location of the key store file. This is optional for the client and can be used for two-way authentication for the client. |  | String |
| **sslKeystorePassword** (security) | The store password for the key store file. This is optional for the client and only needed if sslKeystoreLocation is configured. Key store password is not supported for PEM format. |  | String |
| **sslKeystoreType** (security) | The file format of the key store file. This is optional for the client. The supported values are JKS, PKCS12 and PEM. | JKS | String |
| **sslProtocol** (security) | The SSL protocol used to generate the SSLContext. The default is TLSv1.3, which should be fine for most use cases. A typical alternative to the default is TLSv1.2. Allowed values for this config are dependent on the JVM. Clients using the defaults for this config and sslEnabledProtocols will downgrade to TLSv1.2 if the server does not support TLSv1.3. If this config is set to TLSv1.2, however, clients will not use TLSv1.3 even if it is one of the values in sslEnabledProtocols and the server only supports TLSv1.3. | TLSv1.3 | String |
| **sslProvider** (security) | The name of the security provider used for SSL connections. Default value is the default security provider of the JVM. |  | String |
| **sslTrustmanagerAlgorithm** (security) | The algorithm used by trust manager factory for SSL connections. Default value is the trust manager factory algorithm configured for the Java Virtual Machine. | PKIX | String |
| **sslTruststoreLocation** (security) | The location of the trust store file. |  | String |
| **sslTruststorePassword** (security) | The password for the trust store file. If a password is not set, trust store file configured will still be used, but integrity checking is disabled. Trust store password is not supported for PEM format. |  | String |
| **sslTruststoreType** (security) | The file format of the trust store file. The supported values are JKS, PKCS12 and PEM. | JKS | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.kafka.`

All 140 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **additionalProperties** (common) | Sets additional properties for either kafka consumer or kafka producer in case they can’t be set directly on the camel configurations (e.g.: new Kafka properties that are not reflected yet in Camel configurations), the properties have to be prefixed with additionalProperties., e.g.: additionalProperties.transactional.id=12345&additionalProperties.schema.registry.url=http://localhost:8811/avro. If the properties are set in the application.properties file, they must be prefixed with camel.component.kafka.additional-properties (camel.component.kafka-share.additional-properties for the Kafka Share component) followed by the property name enclosed in square brackets, for example the delivery.timeout.ms property in square brackets. When sslContextParameters is configured, additional properties whose names start with ssl. are ignored because that SSL context configures the complete TLS engine. This is a multi-value option with prefix: additionalProperties. |  | Map |
| **brokers** (common) | URL of the Kafka brokers to use. The format is host1:port1,host2:port2, and the list can be a subset of brokers or a VIP pointing to a subset of brokers. This option is known as bootstrap.servers in the Kafka documentation. |  | String |
| **clientId** (common) | The client id is a user-specified string sent in each request to help trace calls. It should logically identify the application making the request. |  | String |
| **configuration** (common) | Allows to pre-configure the Kafka component with common options that the endpoints will reuse. |  | KafkaConfiguration |
| **connectionMaxIdleMs** (common) | Close idle connections after the number of milliseconds specified by this config. | 540000 | Integer |
| **exactlyOnce** (common) | Enables Kafka read-process-write exactly-once mode. On the source endpoint, also configure allowManualCommit=true, autoCommitEnable=false, breakOnFirstError=true and an explicit, non-blank groupId. On the destination endpoint, configure an explicit transactionalId base that is unique to this Camel runtime instance and stable across restarts. Camel appends the owning route id so producers in different routes do not share a Kafka transactional id. transacted=true without an explicit transactional id is not sufficient for exactly-once mode. | false | boolean |
| **headerFilterStrategy** (common) | To use a custom HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **metadataMaxAgeMs** (common) | The period of time in milliseconds after which we force a refresh of metadata even if we haven’t seen any partition leadership changes to proactively discover any new brokers or partitions. | 300000 | Integer |
| **metricReporters** (common) | A list of classes to use as metrics reporters. Implementing the org.apache.kafka.common.metrics.MetricsReporter interface allows plugging in classes that will be notified of new metric creation. When custom reporters are set and org.apache.kafka.common.metrics.JmxReporter is needed, it has to be explicitly added to the list. |  | String |
| **metricsSampleWindowMs** (common) | The window of time a metrics sample is computed over. | 30000 | Integer |
| **noOfMetricsSample** (common) | The number of samples maintained to compute metrics. | 2 | Integer |
| **receiveBufferBytes** (common) | The size of the TCP receive buffer (SO\_RCVBUF) to use when reading data. If the value is -1, the OS default will be used. | 65536 | Integer |
| **reconnectBackoffMaxMs** (common) | The maximum amount of time in milliseconds to wait when reconnecting to a broker that has repeatedly failed to connect. If provided, the backoff per host will increase exponentially for each consecutive connection failure, up to this maximum. After calculating the backoff increase, 20% random jitter is added to avoid connection storms. | 1000 | Integer |
| **reconnectBackoffMs** (common) | The base amount of time to wait before attempting to reconnect to a given host. This avoids repeatedly connecting to a host in a tight loop. This backoff applies to all connection attempts by the client to a broker. This value is the initial backoff value and will increase exponentially for each consecutive connection failure, up to the reconnectBackoffMaxMs value. | 50 | Integer |
| **retryBackoffMaxMs** (common) | The maximum amount of time in milliseconds to wait when retrying a request to the broker that has repeatedly failed. If provided, the backoff per client will increase exponentially for each failed request, up to this maximum. To prevent all clients from being synchronized upon retry, a randomized jitter with a factor of 0.2 will be applied to the backoff, resulting in the backoff falling within a range between 20% below and 20% above the computed value. If retry.backoff.ms is set to be higher than retry.backoff.max.ms, then retry.backoff.max.ms will be used as a constant backoff from the beginning without any exponential increase. | 1000 | Integer |
| **retryBackoffMs** (common) | The amount of time to wait before attempting to retry a failed request to a given topic partition. This avoids repeatedly sending requests in a tight loop under some failure scenarios. This value is the initial backoff value and will increase exponentially for each failed request, up to the retry.backoff.max.ms value. | 100 | Integer |
| **sendBufferBytes** (common) | The size of the TCP send buffer (SO\_SNDBUF) to use when sending data. If the value is -1, the OS default will be used. | 131072 | Integer |
| **shutdownTimeout** (common) | Timeout in milliseconds to wait gracefully for the consumer or producer to shut down and terminate its worker threads. | 30000 | int |
| **allowManualCommit** (consumer) | Whether to allow manual commits with KafkaManualCommit. If enabled, the consumer stores a KafkaManualCommit in the CamelKafkaManualCommit header of each exchange (in batching mode, the one of the last record), and the route calls its commit() method to commit the offset of the record. Disable autoCommitEnable too, otherwise the Kafka consumer also commits the offsets in the background. How commit() commits is set by kafkaManualCommitFactory. | false | boolean |
| **autoCommitEnable** (consumer) | Whether the Kafka consumer commits the offsets periodically in the background (enable.auto.commit), every autoCommitIntervalMs. Camel turns it off when offsetRepository is set or batching is enabled. When off, the offsets are committed by the route with allowManualCommit, by Camel to the offsetRepository, or by Camel after each batch in batching mode; otherwise no offsets are committed. | true | boolean |
| **autoCommitIntervalMs** (consumer) | The frequency in milliseconds that the consumer offsets are auto-committed to Kafka if autoCommitEnable is set to true. | 5000 | Integer |
| **autoOffsetReset** (consumer) | Where a consumer group starts reading when it has no committed offset, or the committed offset is out of range. Valid values are: earliest (seek to the earliest available offset), latest (seek to the latest offset, the default), none (throw an exception if no previous offset is found), by\_duration: followed by an ISO-8601 duration (e.g. by\_duration:PT5M or by\_duration:P1D; requires Kafka 4.0 or later). | latest | String |
| **batching** (consumer) | Whether the consumer processes the records in batches instead of one exchange per record. The body of a batch exchange is a List with the exchanges of the records. A batch is processed when it has maxPollRecords records, when batchingIntervalMs has passed, or when a poll returns no records and pollTimeoutMs has passed since the batch was started. Batching turns off the Kafka auto commit: unless allowManualCommit or offsetRepository is set, Camel commits the offsets of a batch asynchronously when its exchange completes successfully. | false | boolean |
| **batchingIntervalMs** (consumer) | In batching mode, the time in milliseconds after which an incomplete batch (fewer than maxPollRecords records) is processed. The check is done after each poll, so the batch is processed up to pollTimeoutMs later: with 10000 and the default pollTimeoutMs of 5000, an incomplete batch is processed after 10 to 15 seconds. If not set, an incomplete batch is processed only when a poll returns no records and pollTimeoutMs has passed since the batch was started. |  | Integer |
| **breakOnFirstError** (consumer) | Whether the consumer stops at the first exchange that fails (an exception that the error handler did not handle) and consumes that record again. If false, the consumer logs the failure with the exceptionHandler and goes on with the next record. If true, Camel commits the offsets of the records before the failed record (with allowManualCommit, only when kafkaManualCommitFactory is DefaultKafkaManualCommitFactory or DefaultKafkaManualAsyncCommitFactory; without it, only with offsetRepository; otherwise nothing is committed), seeks the same Kafka consumer back to the last committed offset, waits breakOnFirstErrorDelayMs, and polls again: the failed record is consumed again, and so are the records after the last commit. A record that always fails is consumed again and again, so handle such errors with the Camel error handler. In batching mode, nothing is committed with allowManualCommit; without it the offset of the first record of the failed batch is committed, so the whole batch is consumed again. | false | boolean |
| **breakOnFirstErrorDelayMs** (consumer) | The time in milliseconds that the consumer waits after a breakOnFirstError failure, before it polls again. The same Kafka consumer seeks back to the last committed offset and retries the failed record, without closing the consumer or rebalancing the group. 0 polls again at once. A record that always fails is retried after every delay, so handle such errors with the Camel error handler. The delay must stay below max.poll.interval.ms, otherwise the consumer leaves the group. | 1000 | long |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **checkCrcs** (consumer) | Automatically check the CRC32 of the records consumed. This ensures no on-the-wire or on-disk corruption to the messages occurred. This check adds some overhead, so it may be disabled in cases seeking extreme performance. | true | Boolean |
| **commitTimeoutMs** (consumer) | The maximum time, in milliseconds, that a synchronous commit (commitSync) waits for the broker: the commit() of KafkaManualCommit with the default or the DefaultKafkaManualCommitFactory, and the commit of breakOnFirstError with that factory. When it expires, the commit fails with org.apache.kafka.common.errors.TimeoutException. It also bounds the close of the Kafka consumer when the consumer stops, which makes the last auto-commit and waits for the pending async commits, instead of the 30 seconds default of the Kafka client. | 5000 | Long |
| **consumerRequestTimeoutMs** (consumer) | The configuration controls the maximum amount of time the client will wait for the response of a request. If the response is not received before the timeout elapsed, the client will resend the request if necessary or fail the request if retries are exhausted. | 30000 | Integer |
| **consumersCount** (consumer) | The number of Kafka consumers that the endpoint runs, each on its own thread with its own connection to the brokers. They are members of the same consumer group, so they share the partitions of the topic: the consumers beyond the number of partitions (counting the consumers of all the application instances) get no records. With groupInstanceId, each consumer gets its own group instance id. | 1 | int |
| **fetchMaxBytes** (consumer) | The maximum amount of data the server should return for a fetch request. This is not an absolute maximum, if the first message in the first non-empty partition of the fetch is larger than this value, the message will still be returned to ensure that the consumer can make progress. The maximum message size accepted by the broker is defined via message.max.bytes (broker config) or max.message.bytes (topic config). Note that the consumer performs multiple fetches in parallel. | 52428800 | Integer |
| **fetchMinBytes** (consumer) | The minimum amount of data the server should return for a fetch request. If insufficient data is available, the request will wait for that much data to accumulate before answering the request. | 1 | Integer |
| **fetchWaitMaxMs** (consumer) | The maximum time, in milliseconds, that the server blocks before answering a fetch request when there isn’t enough data to immediately satisfy fetchMinBytes. | 500 | Integer |
| **groupId** (consumer) | A string that uniquely identifies the group of consumer processes to which this consumer belongs. By setting the same group id, multiple processes can indicate that they are all part of the same consumer group. It takes precedence over a group.id set in additionalProperties. If neither is set, the consumer uses a generated group id, a new one at each start, and logs a WARN: it does not resume from the offsets committed before a restart, and each instance of the application receives every record. Set it on a consumer that must resume after a restart or share the records with other instances. |  | String |
| **groupInstanceId** (consumer) | A unique identifier of the consumer instance provided by the end user. Only non-empty strings are permitted. If set, the consumer is treated as a static member, which means that only one instance with this ID is allowed in the consumer group at any time. This can be used in combination with a larger session timeout to avoid group rebalances caused by transient unavailability (e.g., process restarts). If not set, the consumer will join the group as a dynamic member, which is the traditional behavior. When consumersCount is greater than 1, each consumer is a static member of its own, with this ID followed by a dash and the index of the consumer (myId-0, myId-1, …​). |  | String |
| **groupProtocol** (consumer) | 
The consumer group protocol to use. The classic protocol uses the traditional partition assignment and rebalancing mechanism. The consumer protocol enables the new KIP-848 consumer rebalance protocol which provides faster and more efficient rebalancing. When set to consumer, classic-only properties (heartbeatIntervalMs, sessionTimeoutMs, partitionAssignor) are automatically excluded from the consumer configuration.

Enum values:

-   classic
    
-   consumer
    





 | classic | String |
| **groupRemoteAssignor** (consumer) | The name of the server-side assignor to use when groupProtocol is set to consumer. If not specified, the group coordinator uses the default assignor configured on the broker (group.consumer.assignors). |  | String |
| **headerDeserializer** (consumer) | To use a custom KafkaHeaderDeserializer to deserialize kafka headers values. |  | KafkaHeaderDeserializer |
| **heartbeatIntervalMs** (consumer) | The expected time between heartbeats to the consumer coordinator when using Kafka’s group management facilities. Heartbeats are used to ensure that the consumer’s session stays active and to facilitate rebalancing when new consumers join or leave the group. This option is only used when groupProtocol is set to classic. In that case, the value must be set lower than sessionTimeoutMs, but typically should be set no higher than 1/3 of that value. It can be adjusted even lower to control the expected time for normal rebalances. When groupProtocol is set to consumer, the heartbeat interval is controlled by the broker with group.consumer.heartbeat.interval.ms, and this option is left out of the consumer configuration. | 3000 | Integer |
| **keyDeserializer** (consumer) | Deserializer class for the key that implements the Deserializer interface. | org.apache.kafka.common.serialization.StringDeserializer | String |
| **maxPartitionFetchBytes** (consumer) | The maximum amount of data per-partition the server will return. This is not an absolute maximum, if the first record batch in the first non-empty partition of the fetch is larger than this value, the batch will still be returned to ensure that the consumer can make progress. The maximum record batch size accepted by the broker is defined via message.max.bytes (broker config) or max.message.bytes (topic config). See fetchMaxBytes for limiting the consumer request size. | 1048576 | Integer |
| **maxPollIntervalMs** (consumer) | The maximum delay between invocations of poll() when using consumer group management. This places an upper bound on the amount of time that the consumer can be idle before fetching more records. If poll() is not called before expiration of this timeout, then the consumer is considered failed, and the group will re-balance to reassign the partitions to another member. | 300000 | Integer |
| **maxPollRecords** (consumer) | The maximum number of records returned in a single call to poll(). It does not change how much data the consumer fetches from the brokers. In batching mode, it is also the maximum number of records in a batch. | 500 | Integer |
| **offsetRepository** (consumer) | The repository (a StateRepository) in which the consumer stores the offset of each partition, under the key topic/partition, after it has processed the records of the partition. When a partition is assigned, the consumer seeks to the stored offset, so it resumes after the last stored record. Setting it turns off the Kafka auto commit, and without allowManualCommit the offsets are not committed to Kafka. seekTo is not used when it is set. |  | StateRepository |
| **partitionAssignor** (consumer) | The class names of the partition assignment strategies, ordered by preference, that the client will use to distribute partition ownership amongst consumer instances when group management is used. Multiple class names can be separated by comma. If not set, the Kafka default is used: org.apache.kafka.clients.consumer.RangeAssignor and org.apache.kafka.clients.consumer.CooperativeStickyAssignor. This uses the RangeAssignor, but allows upgrading to the CooperativeStickyAssignor with a single rolling restart that removes the RangeAssignor from the list. This option is only used when groupProtocol is set to classic. |  | String |
| **pollOnError** (consumer) | 

What to do when the Kafka consumer throws an exception while polling, for example for a record that cannot be deserialized. DISCARD logs it and polls again. ERROR\_HANDLER routes the exception to the Camel error handler of the route and polls again, but stops the consumer on an authentication or authorization error. RECONNECT closes the Kafka consumer and creates a new one, which polls again from the committed offset, but stops the consumer on an authentication error. RETRY polls again with the same Kafka consumer. STOP stops the consumer: restart the route to consume again. DISCARD and ERROR\_HANDLER skip a record that cannot be deserialized (the consumer seeks to the next offset); the other exceptions do not move the offsets. Not used when the component has a pollExceptionStrategy or a pollExceptionStrategyFactory.

Enum values:

-   DISCARD
    
-   ERROR\_HANDLER
    
-   RECONNECT
    
-   RETRY
    
-   STOP
    





 | ERROR\_HANDLER | PollOnError |
| **pollTimeoutMs** (consumer) | The maximum time, in milliseconds, that each poll() of the Kafka consumer waits for records when none are available. In batching mode, an incomplete batch is also processed when a poll returns no records and this time has passed since the batch was started. | 5000 | Long |
| **preValidateHostAndPort** (consumer) | Whether to eager validate that broker host:port is valid and can be DNS resolved to known host during starting this consumer. If the validation fails, then an exception is thrown, which makes Camel fail fast. Disabling this will postpone the validation after the consumer is started, and Camel will keep re-connecting in case of validation or DNS resolution error. | true | boolean |
| **seekTo** (consumer) | 

Seeks the consumer to the beginning (BEGINNING) or to the end (END) of each partition that is assigned to it, regardless of the committed offset: BEGINNING reads all the records of the partition again, END skips the records that are already there. The seek is done only the first time a partition is assigned after the route starts. A later assignment of the same partition, after a rebalance or a reconnect, keeps the committed offset. Not used when offsetRepository is set.

Enum values:

-   BEGINNING
    
-   END
    





 |  | SeekPolicy |
| **sessionTimeoutMs** (consumer) | The timeout used to detect client failures when using Kafka’s group management facility. The client sends periodic heartbeats to indicate its liveness to the broker. If no heartbeats are received by the broker before the expiration of this session timeout, then the broker will remove this client from the group and initiate a rebalance. Note that the value must be in the allowable range as configured in the broker configuration by group.min.session.timeout.ms and group.max.session.timeout.ms. This option is only used when groupProtocol is set to classic. When groupProtocol is set to consumer, the session timeout is controlled by the broker with group.consumer.session.timeout.ms, and this option is left out of the consumer configuration. | 45000 | Integer |
| **specificAvroReader** (consumer) | This enables the use of a specific Avro reader for use with the in multiple Schema registries documentation with Avro Deserializers implementation. This option is only available externally (not standard Apache Kafka). When schemaRegistryVendor is set, it is set under the property of the vendor (for apicurio apicurio.registry.use-specific-avro-reader, for aws-glue avroRecordType=SPECIFIC\_RECORD). | false | boolean |
| **topicIsPattern** (consumer) | Whether the topic is a regular expression (java.util.regex.Pattern): the consumer subscribes to every topic whose name matches it, also to the topics created later, which the Kafka consumer finds when it refreshes its metadata (see metadataMaxAgeMs). | false | boolean |
| **valueDeserializer** (consumer) | Deserializer class for value that implements the Deserializer interface. | org.apache.kafka.common.serialization.StringDeserializer | String |
| **createConsumerBackoffInterval** (consumer (advanced)) | The delay in milliseconds between two attempts to create the Kafka consumer (see createConsumerBackoffMaxAttempts). | 5000 | long |
| **createConsumerBackoffMaxAttempts** (consumer (advanced)) | The maximum number of attempts to create and subscribe the Kafka consumer of a consumer thread (also when it is created again after a reconnect), after which Camel gives up and terminates that consumer thread. Creating the consumer fails both for temporary causes, such as a broker host name that cannot be resolved yet, and for lasting ones, such as an invalid configuration, and the Kafka client does not tell them apart. 0 (the default) or a negative value retries forever. To try again after Camel gave up, restart the route. |  | int |
| **isolationLevel** (consumer (advanced)) | 

Controls how to read messages written transactionally. If set to read\_committed, consumer.poll() will only return transactional messages which have been committed. If set to read\_uncommitted (the default), consumer.poll() will return all messages, even transactional messages which have been aborted. Non-transactional messages will be returned unconditionally in either mode. Messages will always be returned in offset order. Hence, in read\_committed mode, consumer.poll() will only return messages up to the last stable offset (LSO), which is the one less than the offset of the first open transaction. In particular, any messages appearing after messages belonging to ongoing transactions will be withheld until the relevant transaction has been completed. As a result, read\_committed consumers will not be able to read up to the high watermark when there are in flight transactions. Further, when in read\_committed the seekToEnd method will return the LSO.

Enum values:

-   read\_uncommitted
    
-   read\_committed
    





 | read\_uncommitted | String |
| **kafkaManualCommitFactory** (consumer (advanced)) | **Autowired** The factory that creates the KafkaManualCommit of each exchange when allowManualCommit is enabled, which also selects how the offsets are committed. With DefaultKafkaManualCommitFactory, commit() commits synchronously (commitSync). With DefaultKafkaManualAsyncCommitFactory, commit() records the offset and the consumer thread commits it asynchronously (commitAsync) before its next poll, so commit() can be called from another thread. With these two, breakOnFirstError also commits the records before the failed record (not in batching mode). When not set, commit() commits synchronously. When not set, or with a custom factory (which creates custom KafkaManualCommit instances), Camel commits no offsets of its own, also not for breakOnFirstError. |  | KafkaManualCommitFactory |
| **pollExceptionStrategy** (consumer (advanced)) | **Autowired** A custom PollExceptionStrategy that decides how the consumer handles an exception thrown while polling records, instead of pollOnError. One instance is shared by all consumer threads; pollExceptionStrategyFactory takes precedence. Only used by the kafka component. |  | PollExceptionStrategy |
| **pollExceptionStrategyFactory** (consumer (advanced)) | **Autowired** Factory to create a PollExceptionStrategy per Kafka consumer fetch thread. Unlike the pollExceptionStrategy option, which shares a single strategy across all consumer threads, the factory is invoked each time a fetch thread creates its Kafka consumer (on start and on every reconnect), so each thread gets its own strategy bound to its current consumer. This is required by strategies that drive the consumer (such as the built-in reconnect, stop, and bridge strategies), and it also works correctly when an endpoint uses multiple consumer threads. The factory may be called concurrently and must be thread-safe. |  | PollExceptionStrategyFactory |
| **subscribeConsumerBackoffInterval** (consumer (advanced)) | **Deprecated** Deprecated: this option has no effect. Use createConsumerBackoffInterval instead. | 5000 | long |
| **subscribeConsumerBackoffMaxAttempts** (consumer (advanced)) | **Deprecated** Deprecated: this option has no effect. Use createConsumerBackoffMaxAttempts instead. |  | int |
| **subscribeConsumerTopicMustExists** (consumer (advanced)) | Whether the consumer checks, after it has subscribed, that the topic exists on the brokers (with topicIsPattern, that a topic matches the pattern), and fails if it does not. The failure is retried as set by createConsumerBackoffMaxAttempts and createConsumerBackoffInterval. If false, the consumer also subscribes to a topic that does not exist, and receives its records once it is created. | false | boolean |
| **batchWithIndividualHeaders** (producer) | When the producer sends each element of an Iterable or Iterator body as a record (see useIterator), whether the Kafka headers of the record of an element that is an Exchange or a Message are made from the headers of that element. If false, every record gets the headers of the message that holds the body. | false | boolean |
| **bufferMemorySize** (producer) | The total bytes of memory the producer can use to buffer records waiting to be sent to the server. If records are sent faster than they can be delivered to the server, the producer will block for maxBlockMs after which it will fail with an exception. This setting should correspond roughly to the total memory the producer will use, but is not a hard bound since not all memory the producer uses is used for buffering. Some additional memory will be used for compression (if compression is enabled) as well as for maintaining in-flight requests. | 33554432 | Integer |
| **compressionCodec** (producer) | 

This parameter allows you to specify the compression codec for all data generated by this producer. Valid values are none, gzip, snappy, lz4 and zstd.

Enum values:

-   none
    
-   gzip
    
-   snappy
    
-   lz4
    
-   zstd
    





 | none | String |
| **deliveryTimeoutMs** (producer) | An upper bound on the time to report success or failure after a call to send() returns. This limits the total time that a record will be delayed prior to sending, the time to await acknowledgement from the broker (if expected), and the time allowed for retriable send failures. The producer may report failure to send a record earlier than this config if either an unrecoverable error is encountered, the retries have been exhausted, or the record is added to a batch which reached an earlier delivery expiration deadline. The value of this config should be greater than or equal to the sum of requestTimeoutMs and lingerMs. | 120000 | Integer |
| **enableIdempotence** (producer) | When set to 'true', the producer will ensure that exactly one copy of each message is written in the stream. If 'false', producer retries due to broker failures, etc., may write duplicates of the retried message in the stream. Note that enabling idempotence requires max.in.flight.requests.per.connection to be less than or equal to 5 (with message ordering preserved for any allowable value), retries to be greater than 0, and acks must be 'all'. Idempotence is enabled by default if no conflicting configurations are set. If conflicting configurations are set and idempotence is not explicitly enabled, idempotence is disabled. If idempotence is explicitly enabled and conflicting configurations are set, a ConfigException is thrown. | true | boolean |
| **headerSerializer** (producer) | The KafkaHeaderSerializer that converts the values of the Camel headers that the headerFilterStrategy lets through into the values of the Kafka record headers. The default DefaultKafkaHeaderSerializer writes a String or a Boolean as text, a Long, Integer or Double as its bytes, keeps a byte\[\], converts other values to byte\[\] with the Camel type converter, and leaves out a header that it cannot convert. |  | KafkaHeaderSerializer |
| **key** (producer) | The key of the records, converted for the keySerializer. It takes precedence over the CamelKafkaKey header, except for an element of an Iterable body (see useIterator) that is an Exchange or a Message with that header. |  | String |
| **keySerializer** (producer) | The serializer class for keys. It must implement the org.apache.kafka.common.serialization.Serializer interface. | org.apache.kafka.common.serialization.StringSerializer | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **lingerMs** (producer) | The producer groups together any records that arrive in between request transmissions into a single, batched, request. Normally, this occurs only under load when records arrive faster than they can be sent out. However, in some circumstances, the client may want to reduce the number of requests even under a moderate load. This setting achieves this by adding a small amount of artificial delay. That is, rather than immediately sending out a record, the producer will wait for up to the given delay to allow other records to be sent so that they can be batched together. This can be thought of as analogous to Nagle’s algorithm in TCP. This setting gives the upper bound on the delay for batching: once we get producerBatchSize worth of records for a partition, it will be sent immediately regardless of this setting, however, if we have fewer than this many bytes accumulated for this partition, we will 'linger' for the specified time waiting for more records to show up. This setting defaults to 5 (i.e., 5ms delay). Increasing it to 50, for example, would have the effect of reducing the number of requests sent but would add up to 50ms of latency to records sent in the absence of load. The default changed from 0 to 5 in Apache Kafka 4.0 as the efficiency gains from larger batches typically result in similar or lower producer latency despite the increased linger. | 5 | Integer |
| **maxBlockMs** (producer) | The configuration controls how long the KafkaProducer’s send(), partitionsFor(), initTransactions(), sendOffsetsToTransaction(), commitTransaction() and abortTransaction() methods will block. For send() this timeout bounds the total time waiting for both metadata fetch and buffer allocation (blocking in the user-supplied serializers or partitioner is not counted against this timeout). For partitionsFor() this time out bounds the time spent waiting for metadata if it is unavailable. The transaction-related methods always block, but may time out if the transaction coordinator could not be discovered or did not respond within the timeout. | 60000 | Integer |
| **maxInFlightRequest** (producer) | The maximum number of unacknowledged requests the client will send on a single connection before blocking. Note that if this setting is set to be greater than 1 and enableIdempotence is set to false, there is a risk of message reordering after a failed send due to retries (i.e., if retries are enabled); if retries are disabled or if enableIdempotence is set to true, ordering will be preserved. Additionally, enabling idempotence requires the value of this setting to be less than or equal to 5, because the broker only retains at most 5 batches for each producer. If the value is more than 5, previous batches may be removed on the broker side. | 5 | Integer |
| **maxRequestSize** (producer) | The maximum size of a request in bytes. This setting will limit the number of record batches the producer will send in a single request to avoid sending huge requests. This is also effectively a cap on the maximum uncompressed record batch size. Note that the server has its own cap on the record batch size (after compression if compression is enabled) which may be different from this. | 1048576 | Integer |
| **partitioner** (producer) | The partitioner class that determines which partition to send a record to. If not set, the default partitioning logic is used: a record with a key goes to a partition chosen by a hash of the key, and a record without a key goes to a sticky partition that changes when at least producerBatchSize bytes have been produced to it. A custom partitioner implements the org.apache.kafka.clients.producer.Partitioner interface. |  | String |
| **partitionerIgnoreKeys** (producer) | Whether the default partitioning logic ignores the record keys (partitioner.ignore.keys): if true, a record with a key goes to a partition as a record without a key does, instead of to the partition of the hash of its key. No effect when partitioner is set. | false | boolean |
| **partitionKey** (producer) | The partition to send the records to. It takes precedence over the CamelKafkaPartitionKey header. If neither is set, the partitioner chooses the partition. |  | Integer |
| **producerBatchSize** (producer) | The producer will attempt to batch records together into fewer requests whenever multiple records are being sent to the same partition. This helps performance on both the client and the server. This configuration controls the default batch size in bytes. No attempt will be made to batch records larger than this size. Requests sent to brokers will contain multiple batches, one for each partition with data available to be sent. A small batch size will make batching less common and may reduce throughput (a batch size of zero will disable batching entirely). A very large batch size may use memory a bit more wastefully as we will always allocate a buffer of the specified batch size in anticipation of additional records. | 16384 | Integer |
| **queueBufferingMaxMessages** (producer) | **Deprecated** Deprecated: this option has no effect. Use bufferMemorySize or maxBlockMs instead. Deprecation note: This option has no effect since the old Scala Kafka producer was removed (CAMEL-9467). Use bufferMemorySize or maxBlockMs instead. | 10000 | Integer |
| **requestRequiredAcks** (producer) | 

The number of acknowledgments the producer requires the leader to have received before considering a request complete. This controls the durability of records that are sent. The following settings are allowed: acks=0 If set to zero, then the producer will not wait for any acknowledgment from the server at all. The record will be immediately added to the socket buffer and considered sent. No guarantee can be made that the server has received the record in this case, and the retry configuration will not take effect (as the client won’t generally know of any failures). The offset given back for each record will always be set to -1. acks=1 This will mean the leader will write the record to its local log but will respond without awaiting full acknowledgment from all followers. In this case should the leader fail immediately after acknowledging the record, but before the followers have replicated it, then the record will be lost. acks=all This means the leader will wait for the full set of in-sync replicas to acknowledge the record. This guarantees that the record will not be lost as long as at least one in-sync replica remains alive. This is the strongest available guarantee. This is equivalent to the acks=-1 setting. Note that enabling idempotence requires this config value to be 'all'. If conflicting configurations are set and idempotence is not explicitly enabled, idempotence is disabled.

Enum values:

-   all
    
-   \-1
    
-   0
    
-   1
    





 | all | String |
| **requestTimeoutMs** (producer) | The configuration controls the maximum amount of time the client will wait for the response of a request. If the response is not received before the timeout elapses, the client will resend the request if necessary or fail the request if retries are exhausted. This should be larger than replica.lag.time.max.ms (a broker configuration) to reduce the possibility of message duplication due to unnecessary producer retries. | 30000 | Integer |
| **retries** (producer) | Number of times to retry a request that fails with a transient error. Setting a value greater than zero will cause the client to resend any record whose send fails with a potentially transient error. Requests will be retried this many times until they succeed, fail with a non-transient error, or the deliveryTimeoutMs expires. Note that this automatic retry will simply resend the same record upon receiving the error. Setting a value of zero will disable this automatic retry behaviour, so that the transient errors will be propagated to the application to be handled. Users should generally prefer to leave this config unset and instead use deliveryTimeoutMs to control retry behavior. Enabling idempotence requires this config value to be greater than 0. If conflicting configurations are set and idempotence is not explicitly enabled, idempotence is disabled. Allowing retries while setting enable.idempotence to false and max.in.flight.requests.per.connection to greater than 1 will potentially change the ordering of records, because if two batches are sent to a single partition, and the first fails and is retried but the second succeeds; then the records in the second batch may appear first. |  | Integer |
| **transacted** (producer) | Whether the producer is transactional, with a transactional.id that Camel makes from the id of the endpoint (endpoint followed by a number, in the order in which Camel creates the endpoints) and the route id. Each exchange sends its records in a Kafka transaction that is committed when the exchange completes, or aborted when it fails. Set transactionalId for an id that stays the same across restarts. Not used when transactionalId or the transactional.id additional property is set. | false | boolean |
| **transactionalId** (producer) | The transactional.id of the producer, which makes it a transactional producer: each exchange sends its records in a Kafka transaction that is committed when the exchange completes, or aborted when it fails. Use an id that is unique to the producer and stays the same across restarts. When it is set, transacted is not used. With exactlyOnce, Camel appends the route id. |  | String |
| **useIterator** (producer) | Sets whether sending to kafka should send the message body as a single record, or use a java.util.Iterator to send multiple records to kafka (if the message body can be iterated). A Jackson JSON array node is sent as one record per element, and any other JSON node (such as an object) as one record. | true | boolean |
| **valueSerializer** (producer) | The serializer class for values (the message body). It must implement the org.apache.kafka.common.serialization.Serializer interface. | org.apache.kafka.common.serialization.StringSerializer | String |
| **workerPool** (producer) | The thread pool on which the producer continues routing the exchange after Kafka has acknowledged the records (the send callback runs on the I/O thread of the Kafka producer, which must not route). Only used when synchronous is disabled. Camel does not shut down a pool set here: you manage its lifecycle. If not set, the producer creates a pool with workerPoolCoreSize and workerPoolMaxSize threads. |  | ExecutorService |
| **workerPoolCoreSize** (producer) | The number of core threads of the worker pool that the producer creates when workerPool is not set, on which it continues routing the exchange after Kafka has acknowledged the records. | 10 | Integer |
| **workerPoolMaxSize** (producer) | The maximum number of threads of the worker pool that the producer creates when workerPool is not set, on which it continues routing the exchange after Kafka has acknowledged the records. | 20 | Integer |
| **recordMetadata** (producer (advanced)) | Whether the producer stores the RecordMetadata (topic, partition, offset and timestamp) that Kafka returns for the records it sent, as a List of RecordMetadata in the CamelKafkaRecordMeta header. With an Iterable body (see useIterator), the list has the metadata of every record, and each element that is an Exchange or a Message gets the metadata of its own record in the same header. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **kafkaClientFactory** (advanced) | **Autowired** The factory that creates the Kafka clients (org.apache.kafka.clients.consumer.KafkaConsumer and org.apache.kafka.clients.producer.KafkaProducer) from the properties of the endpoint, and gives their bootstrap servers, for example to create clients that extend the Kafka clients. The default DefaultKafkaClientFactory creates the Kafka clients and uses the brokers option. |  | KafkaClientFactory |
| **synchronous** (advanced) | Whether the producer sends synchronously: the routing thread sends the records and waits until Kafka has acknowledged them, and no worker pool is used. If false, the producer is asynchronous: the routing of the exchange continues on the worker pool when Kafka has acknowledged the records. | false | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **interceptorClasses** (monitoring) | Comma-separated class names of Kafka interceptors (interceptor.classes), set on both the Kafka producer and the Kafka consumer of the endpoint. A producer interceptor implements org.apache.kafka.clients.producer.ProducerInterceptor, a consumer interceptor org.apache.kafka.clients.consumer.ConsumerInterceptor. A Kafka client fails to start (KafkaException) when the list has an interceptor of the other kind, so use it on an endpoint that only produces or only consumes. |  | String |
| **schemaFormat** (schema) | 

The format of the record values in the schema registry, which selects the serializer and deserializer of the schemaRegistryVendor. Not every vendor supports every format: azure supports only avro. Only used when schemaRegistryVendor is set.

Enum values:

-   avro
    
-   json
    
-   protobuf
    





 | avro | String |
| **schemaRegistryURL** (schema) | URL of the schema registry servers to use. The format is host1:port1,host2:port2. This is known as schema.registry.url in multiple Schema registries documentation. This option is only available externally (not standard Apache Kafka). When schemaRegistryVendor is set, the URL is set under the property of the vendor: schema.registry.url for confluent, apicurio.registry.url for apicurio (the URL of the registry API, such as [http://localhost:8080/apis/registry/v3](http://localhost:8080/apis/registry/v3)), schema.registry.url for azure (the fully qualified namespace, such as my-namespace.servicebus.windows.net), and endpoint for aws-glue (optional, as Glue is addressed by the AWS region). |  | String |
| **schemaRegistryVendor** (schema) | 

The schema registry vendor, which sets up the value serializer (producer), the value deserializer (consumer) and the registry properties of the vendor for the schemaFormat, so that you do not need to know the class names or the property names of the vendor. The schemaRegistryURL is set as the registry URL of the vendor. A valueSerializer or valueDeserializer other than the default, and additionalProperties, take precedence. The serde jars of the vendor must be on the classpath, as Camel does not include them. Leave it unset to configure the serializer, deserializer and registry properties yourself.

Enum values:

-   confluent
    
-   apicurio
    
-   aws-glue
    
-   azure
    





 |  | String |
| **kerberosBeforeReloginMinTime** (security) | Login thread sleep time between refresh attempts. | 60000 | Integer |
| **kerberosConfigLocation** (security) | Location of the kerberos config file. |  | String |
| **kerberosInitCmd** (security) | Kerberos kinit command path. Default is /usr/bin/kinit. | /usr/bin/kinit | String |
| **kerberosPrincipalToLocalRules** (security) | A list of rules for mapping from principal names to short names (typically operating system usernames). The rules are evaluated in order, and the first rule that matches a principal name is used to map it to a short name. Any later rules in the list are ignored. By default, principal names made of a username, a hostname and a Kerberos realm are mapped to the username. For more details on the format, please see the Security Authorization and ACLs documentation (at the Apache Kafka project website). Multiple values can be separated by comma. | DEFAULT | String |
| **kerberosRenewJitter** (security) | Percentage of random jitter added to the renewal time. | 0.05 | Double |
| **kerberosRenewWindowFactor** (security) | Login thread will sleep until the specified window factor of time from last refresh to ticket’s expiry has been reached, at which time it will try to renew the ticket. | 0.8 | Double |
| **oauthClientId** (security) | OAuth client ID. Used when saslAuthType is set to OAUTH. |  | String |
| **oauthClientSecret** (security) | OAuth client secret. Used when saslAuthType is set to OAUTH. |  | String |
| **oauthScope** (security) | OAuth scope. Used when saslAuthType is set to OAUTH. |  | String |
| **oauthTokenEndpointUri** (security) | OAuth token endpoint URI. Used when saslAuthType is set to OAUTH. |  | String |
| **saslAuthType** (security) | 

Simplified authentication type to use. This provides an easier way to configure Kafka authentication without manually setting securityProtocol, saslMechanism, and saslJaasConfig. When set, the appropriate security settings are automatically derived. Note: This is optional. You can still use the traditional approach with explicit securityProtocol, saslMechanism, and saslJaasConfig properties.

Enum values:

-   NONE
    
-   PLAIN
    
-   SCRAM\_SHA\_256
    
-   SCRAM\_SHA\_512
    
-   SSL
    
-   OAUTH
    
-   AWS\_MSK\_IAM
    
-   KERBEROS
    





 |  | KafkaAuthType |
| **saslJaasConfig** (security) | Expose the kafka sasl.jaas.config parameter Example: org.apache.kafka.common.security.plain.PlainLoginModule required username="USERNAME" password="PASSWORD";. |  | String |
| **saslKerberosServiceName** (security) | The Kerberos principal name that Kafka runs as. This can be defined either in Kafka’s JAAS config or in Kafka’s config. |  | String |
| **saslMechanism** (security) | The Simple Authentication and Security Layer (SASL) Mechanism used. For the valid values see [http://www.iana.org/assignments/sasl-mechanisms/sasl-mechanisms.xhtml](http://www.iana.org/assignments/sasl-mechanisms/sasl-mechanisms.xhtml). | GSSAPI | String |
| **saslPassword** (security) | Password for SASL authentication. Used when saslAuthType is set to PLAIN, SCRAM\_SHA\_256, or SCRAM\_SHA\_512. |  | String |
| **saslUsername** (security) | Username for SASL authentication. Used when saslAuthType is set to PLAIN, SCRAM\_SHA\_256, or SCRAM\_SHA\_512. |  | String |
| **schemaRegistryOauthClientId** (security) | The OAuth2 client id to log in to the schema registry with client credentials. Used with schemaRegistryVendor confluent and apicurio. |  | String |
| **schemaRegistryOauthClientSecret** (security) | The OAuth2 client secret to log in to the schema registry with client credentials. |  | String |
| **schemaRegistryOauthScope** (security) | The OAuth2 scope to ask for when logging in to the schema registry with client credentials (optional). |  | String |
| **schemaRegistryOauthTokenEndpoint** (security) | The token endpoint of the OAuth2 server to log in to the schema registry with client credentials, with schemaRegistryOauthClientId and schemaRegistryOauthClientSecret. Used with schemaRegistryVendor confluent (bearer.auth.issuer.endpoint.url) and apicurio (apicurio.registry.auth.service.token.endpoint, such as the token endpoint of a Keycloak realm). |  | String |
| **schemaRegistryPassword** (security) | The password to log in to the schema registry with basic auth, with schemaRegistryUsername. For Confluent Cloud, the API secret. |  | String |
| **schemaRegistryUsername** (security) | The username to log in to the schema registry with basic auth, with schemaRegistryPassword. Used with schemaRegistryVendor confluent (basic.auth.user.info, which is the API key for Confluent Cloud) and apicurio (apicurio.registry.auth.username). The azure and aws-glue vendors log in with the credentials of the environment instead. |  | String |
| **securityProtocol** (security) | Protocol used to communicate with brokers. SASL\_PLAINTEXT, PLAINTEXT, SASL\_SSL and SSL are supported. | PLAINTEXT | String |
| **sslCipherSuites** (security) | A list of cipher suites. This is a named combination of authentication, encryption, MAC and key exchange algorithm used to negotiate the security settings for a network connection using TLS or SSL network protocol. By default, all the available cipher suites are supported. |  | String |
| **sslContextParameters** (security) | SSL configuration using a Camel SSLContextParameters object. When configured, Camel creates Kafka TLS engines with its own SslEngineFactory and this SSL context. It takes precedence over the other SSL endpoint options and additionalProperties entries whose names start with ssl.; only sslEndpointAlgorithm remains applicable for broker hostname verification. |  | SSLContextParameters |
| **sslEnabledProtocols** (security) | The list of protocols enabled for SSL connections. The default is TLSv1.2,TLSv1.3. This means that clients and servers will prefer TLSv1.3 if both support it and fallback to TLSv1.2 otherwise (assuming both support at least TLSv1.2). This default should be fine for most use cases. Also see the documentation of sslProtocol to understand how it can impact the TLS version negotiation behavior. | TLSv1.2,TLSv1.3 | String |
| **sslEndpointAlgorithm** (security) | The endpoint identification algorithm to validate server hostname using server certificate. Use none or false to disable server hostname verification. | https | String |
| **sslKeymanagerAlgorithm** (security) | The algorithm used by key manager factory for SSL connections. Default value is the key manager factory algorithm configured for the Java Virtual Machine. | SunX509 | String |
| **sslKeyPassword** (security) | The password of the private key in the key store file or the PEM key specified in sslKeystoreKey. This is required for clients only if two-way authentication is configured. |  | String |
| **sslKeystoreLocation** (security) | The location of the key store file. This is optional for the client and can be used for two-way authentication for the client. |  | String |
| **sslKeystorePassword** (security) | The store password for the key store file. This is optional for the client and only needed if sslKeystoreLocation is configured. Key store password is not supported for PEM format. |  | String |
| **sslKeystoreType** (security) | The file format of the key store file. This is optional for the client. The supported values are JKS, PKCS12 and PEM. | JKS | String |
| **sslProtocol** (security) | The SSL protocol used to generate the SSLContext. The default is TLSv1.3, which should be fine for most use cases. A typical alternative to the default is TLSv1.2. Allowed values for this config are dependent on the JVM. Clients using the defaults for this config and sslEnabledProtocols will downgrade to TLSv1.2 if the server does not support TLSv1.3. If this config is set to TLSv1.2, however, clients will not use TLSv1.3 even if it is one of the values in sslEnabledProtocols and the server only supports TLSv1.3. | TLSv1.3 | String |
| **sslProvider** (security) | The name of the security provider used for SSL connections. Default value is the default security provider of the JVM. |  | String |
| **sslTrustmanagerAlgorithm** (security) | The algorithm used by trust manager factory for SSL connections. Default value is the trust manager factory algorithm configured for the Java Virtual Machine. | PKIX | String |
| **sslTruststoreLocation** (security) | The location of the trust store file. |  | String |
| **sslTruststorePassword** (security) | The password for the trust store file. If a password is not set, trust store file configured will still be used, but integrity checking is disabled. Trust store password is not supported for PEM format. |  | String |
| **sslTruststoreType** (security) | The file format of the trust store file. The supported values are JKS, PKCS12 and PEM. | JKS | String |
| **useGlobalSslContextParameters** (security) | Whether to use the global SSL context parameters of the CamelContext when the endpoint has no sslContextParameters. | false | boolean |

## Message Headers

The Kafka component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelKafkaPartitionKey** (producer) Constant: [`PARTITION_KEY`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#PARTITION_KEY) | The partition (0-based) to send the record to. The partitionKey option takes precedence. If neither is set, the partitioner chooses the partition. |  | Integer |
| **CamelKafkaPartition** (consumer) Constant: [`PARTITION`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#PARTITION) | The partition where the message was stored. |  | Integer |
| **CamelKafkaKey** (common) Constant: [`KEY`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#KEY) | **Required** Producer: the key of the record, converted for the keySerializer. The key option takes precedence, except for an element of an Iterable body that is an Exchange or a Message with this header. The default partitioner sends the records with the same key to the same partition (unless partitionerIgnoreKeys is true). Consumer: the key of the record. The header is not set when the record has no key. |  | Object |
| **CamelKafkaTopic** (consumer) Constant: [`TOPIC`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#TOPIC) | The topic from where the message originated. |  | String |
| **CamelKafkaOverrideTopic** (producer) Constant: [`OVERRIDE_TOPIC`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#OVERRIDE_TOPIC) | The topic to send the record to, instead of the topic of the endpoint. The producer removes the header from the message. |  | String |
| **CamelKafkaOffset** (consumer) Constant: [`OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#OFFSET) | The offset of the message. |  | Long |
| **CamelKafkaHeaders** (consumer) Constant: [`HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#HEADERS) | The headers of the record, as the Kafka Headers object. The headers are also mapped one by one to message headers, through the headerFilterStrategy and the headerDeserializer. |  | Headers |
| **CamelKafkaLastRecordBeforeCommit** (consumer) Constant: [`LAST_RECORD_BEFORE_COMMIT`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#LAST_RECORD_BEFORE_COMMIT) | Whether the record is the last record of its partition in the current poll. Only set when autoCommitEnable is false or offsetRepository is set, and not in batching mode. |  | Boolean |
| **CamelKafkaLastPollRecord** (consumer) Constant: [`LAST_POLL_RECORD`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#LAST_POLL_RECORD) | Whether the record is the last record of the current poll. Only set when autoCommitEnable is false, offsetRepository is set or allowManualCommit is true, and not in batching mode. |  | Boolean |
| **CamelKafkaTimestamp** (consumer) Constant: [`TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#TIMESTAMP) | The timestamp of the record, in milliseconds since the epoch: the create time or the log append time, as configured on the topic. |  | Long |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#MESSAGE_TIMESTAMP) | The timestamp of the record, in milliseconds since the epoch, the same value as the CamelKafkaTimestamp header. Message.getMessageTimestamp() returns it. |  | Long |
| **CamelKafkaOverrideTimestamp** (producer) Constant: [`OVERRIDE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#OVERRIDE_TIMESTAMP) | The timestamp of the record, in milliseconds since the epoch. If not set, the Kafka producer uses the current time. On a topic with the LogAppendTime timestamp type, the broker replaces it with its own time. The producer removes the header from the message. |  | Long |
| **CamelKafkaRecordMeta** (producer) Constant: [`KAFKA_RECORD_META`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#KAFKA_RECORD_META) | The RecordMetadata (topic, partition, offset and timestamp) that Kafka returned for the sent records. Only set when the recordMetadata option is true. |  | List |
| **CamelKafkaManualCommit** (consumer) Constant: [`MANUAL_COMMIT`](https://javadoc.io/doc/org.apache.camel/camel-kafka/latest/org/apache/camel/component/kafka/KafkaConstants.html#MANUAL_COMMIT) | The KafkaManualCommit whose commit() method commits the offset of the record (in batching mode, the batch exchange has the one of the last record). Only set when allowManualCommit is true. |  | KafkaManualCommit |

## Message Body

The message body at each side of the Kafka component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` or `null` | The value of the record: a String with the default valueDeserializer (StringDeserializer), null for a tombstone. With batching, a List of the exchanges of the records.
-   With `valueDeserializer=org.apache.kafka.common.serialization.ByteArrayDeserializer`: `bytes` or `null` (`byte[]`)
    
-   With `batching=true`: `list`
    

Not known when `valueDeserializer` is set.

 |
| **Producer input** | `any` | The value of the record, converted for the valueSerializer: text with the default StringSerializer, so a Map or a POJO is sent as its toString(): marshal it first. With useIterator, an Iterable or an Iterator is sent as one record per element, but a Jackson JSON node only when it is an array: an object node is one record.

Not known when `valueSerializer` is set.

 |
| **Producer output** | `unchanged` | 

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the Kafka component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `KafkaWorld`
Fake: FakeKafka: a topic with one or two partitions and a consumer group (classic protocol, eager rebalance), behind the Consumer interface of KafkaClientFactory

Tests: `KafkaConsumerDstTest`

 | 

**Covers:**

-   commits by Kafka’s auto-commit, by manual synchronous or asynchronous commits in the route, and per batch with batching=true
    
-   breakOnFirstError
    
-   pollOnError ERROR\_HANDLER, DISCARD, RETRY and RECONNECT
    
-   a poll that fails while a batch is incomplete
    
-   route restart, also while the consumer polls
    
-   route suspend and resume, with a second request while the consumer handles the first
    
-   partitions revoked and assigned again by a rebalance while records are processed
    

**Faults:**

-   the Kafka consumer cannot be created
    
-   poll fails
    
-   commitSync times out
    
-   commitAsync fails
    
-   auto-commit fails
    
-   commits are slow
    
-   committed answers slowly
    
-   committed() fails
    
-   processing fails
    
-   processing is slow
    
-   a member joins and leaves the group
    

**Invariants:**

-   the consumer uses the Kafka consumer as documented
    
-   a committed offset never passes a record the route has not finished with
    
-   a suspended route stops fetching
    
-   every record is finished once the faults cleared
    
-   the committed offsets reach the end once the faults cleared
    
-   the route holds one Kafka consumer once the faults cleared
    
-   no Kafka consumer is left open after the route stopped
    





 | [CAMEL-25313](https://issues.apache.org/jira/browse/CAMEL-25313)

[CAMEL-25756](https://issues.apache.org/jira/browse/CAMEL-25756)

[CAMEL-26967](https://issues.apache.org/jira/browse/CAMEL-26967)

[CAMEL-28300](https://issues.apache.org/jira/browse/CAMEL-28300)

 |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.md#_running_the_tests) and [Writing a fake world](others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).