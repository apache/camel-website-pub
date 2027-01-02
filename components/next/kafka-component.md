# Kafka

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send records to [Apache Kafka](https://kafka.apache.org/), and read them.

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

Jump to: [Endpoint Options](#_generated_endpoint) (133) | [Component Options](#_generated_component) (142) | [Message Headers](#_generated_headers) (14) | [Message Body](#_generated_body)

## Example

The address is `kafka:topic`, with the name of your topic, and the options after it. The first route writes an order to the topic `orders`, and the second one reads it:

**Java**

```java
from("timer:order?repeatCount=1")
    .setHeader("CamelKafkaKey", constant("anna"))
    .setBody(constant("2 mugs"))
    .to("kafka:orders");

from("kafka:orders?groupId=shop&autoOffsetReset=earliest")
    .log("Order of ${header.CamelKafkaKey}: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:order?repeatCount=1"/>
    <setHeader name="CamelKafkaKey">
      <constant>anna</constant>
    </setHeader>
    <setBody>
      <constant>2 mugs</constant>
    </setBody>
    <to uri="kafka:orders"/>
  </route>
  <route>
    <from uri="kafka:orders?groupId=shop&amp;autoOffsetReset=earliest"/>
    <log message="Order of ${header.CamelKafkaKey}: ${body}"/>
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
        - setHeader:
            name: CamelKafkaKey
            expression:
              constant:
                expression: anna
        - setBody:
            expression:
              constant:
                expression: 2 mugs
        - to:
            uri: kafka:orders
- route:
    from:
      uri: kafka:orders
      parameters:
        groupId: shop
        autoOffsetReset: earliest
      steps:
        - log:
            message: "Order of ${header.CamelKafkaKey}: ${body}"
```

To try it, start Kafka with the Camel CLI, which needs Docker or Podman. Then run the route with its address:

```bash
camel infra run kafka --background
camel run orders.camel.yaml --prop=camel.component.kafka.brokers=localhost:9092
```

The log says `Order of anna: 2 mugs`.

## The Connection

Set the address of Kafka in `application.properties`, for all endpoints:

```properties
camel.component.kafka.brokers=broker1:9092,broker2:9092
```

The option `brokers` of an endpoint does the same for this endpoint only. When your Kafka needs a password or TLS, see [Security](others/kafka-security.md).

A setting of the Kafka client that has no option here can be set with the prefix `additionalProperties.`, such as `additionalProperties.fetch.max.wait.ms=100` in an address. See the settings of Kafka for [consumers](https://kafka.apache.org/documentation.html#consumerconfigs) and [producers](https://kafka.apache.org/documentation.html#producerconfigs).

## What the Route Gets

The body is the value of the record, as a text. The rest is in headers:

 
| Header | Value |
| --- | --- |
| `CamelKafkaKey` | The key |
| `CamelKafkaTopic` | The topic |
| `CamelKafkaPartition` | The partition |
| `CamelKafkaOffset` | The number of the record in this partition |
| `CamelKafkaTimestamp` | The time of the record, in milliseconds |

The headers of the record are also headers of the message, each as a `byte[]`. In a text such as `${header.user}`, Camel makes a text of it. In Java, use `getHeader("user", String.class)`. For numbers, see [Headers](others/kafka-more.md#_kafka_headers_propagation).

For other data than text, change how the value is read, such as `valueDeserializer=org.apache.kafka.common.serialization.ByteArrayDeserializer` for a `byte[]`. For Avro, JSON Schema and Protobuf, see [Schema Registry](others/kafka-schema-registry.md).

## Groups, Partitions and Threads

![A topic with 3 partitions and two instances of an application with the same groupId. Each instance has two consumers. Each partition goes to one consumer, which reads one record after the other. There are 4 consumers and only 3 partitions, so the fourth consumer has nothing to do. Records with the same key are always in the same partition](_images/kafka-partitions.svg)

**Always set `groupId`.** All consumers with the same `groupId` share the records: each record goes to one of them. Two groups get all records each. Kafka remembers how far each group has read, so after a restart, your application goes on where it was.

> **Warning**
> Without `groupId`, Camel makes a new name at each start, and warns about it. So records that come while the application is stopped are not read, and with several instances, each one gets every record.

**A consumer reads one record after the other.** It takes the next one when the route is done with this one. To read more at the same time, use more consumers: set `consumersCount`, or start more instances of your application. More consumers than partitions do not help, as each partition has only one consumer.

**The order is kept in a partition**, and not in the whole topic. Records with the same key are in the same partition. So when the orders of a customer must stay in order, use the customer as the key.

> **Warning**
> After a step such as `seda` or `wireTap`, the message goes on in another thread. Then the consumer takes the next record at once, so the order is not kept. And when the application crashes, records that are still waiting there are lost, as Kafka counts them as read.

**A suspended route** stays in the group, and does not read. When it is resumed, it goes on with the next record.

To use more consumers than partitions, with an answer for each record, like a queue, see [Kafka Share](kafka-share-component.md).

## Where a New Group Starts

When a group reads a topic for the first time, `autoOffsetReset` says where it starts:

 
| Value | The group starts with |
| --- | --- |
| `latest` | The next new record. Records that are there already are not read. This is the default |
| `earliest` | The oldest record that Kafka still has |
| `by_duration:PT1H` | The records of the last hour, here. `P1D` is one day. This needs Kafka 4.0 or later |
| `none` | Nothing. It is an error, so you see when the name of the group is wrong |
> **Warning**
> This counts only for a group that Kafka does not know, or has forgotten after some time. After that, the group goes on where it was, whatever you set. To read all records again, use a new `groupId`, or the option `seekTo`.

`seekTo=BEGINNING` and `seekTo=END` count at each start of the route, for a group that is known too. When a partition goes to another consumer later, this one goes on where the other one was. With `breakOnFirstError=true`, a record that fails is still read again when `seekTo` started this run before or after an old committed offset.

### Several Topics

 
| You want to read | Address |
| --- | --- |
| Some topics | `kafka:orders,returns?groupId=shop` |
| All topics that match a regular expression | `kafka:orders-.*?groupId=shop&topicIsPattern=true` |

## When a Record Fails

> **Warning**
> By default, a record that fails is written to the log, and then skipped. The next one is read, and the failed one is lost for your application.

To keep these records, put them in a topic of their own, with the [Dead Letter Channel](eips/dead-letter-channel.md). Here Camel tries each record 3 more times before that:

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

 
| You want to | Use |
| --- | --- |
| Skip it, after some more tries | An [error handler](../../manual/error-handler.md) with redeliveries |
| Keep it in another topic | The Dead Letter Channel, as above |
| Stop at it, and read it again until it works | `breakOnFirstError=true`. The records after it must wait |
| Decide yourself which records are done | [Manual commits](others/kafka-commits.md) |
> **Warning**
> Kafka gives a consumer 5 minutes (`maxPollIntervalMs`) for all records of one poll, which are up to 500 (`maxPollRecords`). Tries again count too. When it takes longer, Kafka gives the partition to another consumer, and these records are read a second time. For slow routes, set `maxPollRecords` to a lower number.

For all details, and for errors while Camel reads from Kafka, see [Errors](others/kafka-errors.md).

## Write Records

The body is the value of the record. The producer makes a text of it, so use `marshal` for JSON first. The step waits until Kafka has the record on all its copies, and the body stays the same.

 
| You want to set | Use |
| --- | --- |
| The key | The option `key`, or the header `CamelKafkaKey`. A key that the message got from another topic is sent too |
| The topic, for each message | The header `CamelKafkaOverrideTopic`. It is removed after the record is sent |
| The partition | The option `partitionKey`, or the header `CamelKafkaPartitionKey`. Without it, Kafka takes it from the key |
| Headers | Headers of the message. Names that start with `Camel` are not sent, see [Headers](others/kafka-more.md#_kafka_headers_propagation) |
| The time | The header `CamelKafkaOverrideTimestamp`, in milliseconds |

To know where the record went, set `recordMetadata=true`. Then the header `CamelKafkaRecordMeta` has its partition and its number.

For records that must be written all together or not at all, see [Transactions](others/kafka-transactions.md).

### Several Records at Once

> **Warning**
> When the body is a list, each element is sent as a record of its own. To send the list as one record, set `useIterator=false`, or use `marshal`.

An element of the list can be an `Exchange` or a `Message`, for example the `List<Exchange>` that the Aggregate EIP builds with `AggregationStrategies.groupedExchange()`. For such an element, the producer reads these headers from the element:

-   `CamelKafkaKey`: the key of the record. The `key` option is only used when the element has no such header.
    
-   `CamelKafkaOverrideTopic`: the topic of the record.
    
-   `CamelKafkaPartitionKey`: the partition, unless the `partitionKey` option is set.
    
-   `CamelKafkaOverrideTimestamp`: the timestamp of the record.
    

For any other element, such as a `String`, every record goes to the topic of the message that holds the body, with the key of the `key` option. The `CamelKafkaKey` header of that message is not used.

By default, every record gets the Kafka headers made from the message that holds the body. Set `batchWithIndividualHeaders=true` to make the Kafka headers of each record from its own `Exchange` or `Message` element.

With `recordMetadata=true`, the `CamelKafkaRecordMeta` header holds the `RecordMetadata` of every record, and each `Exchange` or `Message` element gets the metadata of its own record.

### Write Faster

Each step waits for the answer of Kafka. With many messages in one thread, this is slow. Collect them first, and send them together:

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
> In XML and YAML, add the class `org.apache.camel.processor.aggregate.GroupedExchangeAggregationStrategy` as a bean with the name `groupedExchange`.

When the application crashes, the messages that are still being collected are lost.

## More About Kafka

 
| Page | What is on it |
| --- | --- |
| [Errors](others/kafka-errors.md) | Records that fail, `breakOnFirstError`, and errors while Camel reads from Kafka |
| [Commits and Idempotency](others/kafka-commits.md) | Say yourself when a record is done, read records in batches, and skip records that were read already |
| [Transactions](others/kafka-transactions.md) | Write several records all together or not at all, and exactly-once |
| [Security](others/kafka-security.md) | User and password, TLS and Kerberos |
| [Schema Registry](others/kafka-schema-registry.md) | Avro, JSON Schema and Protobuf |
| [More Settings](others/kafka-more.md) | Headers, pause while another system is down, your own store for the offsets, chosen partitions, headers for JMS |
| [Kafka Share](kafka-share-component.md) | Share groups, to use a topic like a queue |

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
| **kerberosKeytab** (security) | Path to the Kerberos keytab file used when saslAuthType is set to KERBEROS. |  | String |
| **kerberosPrincipal** (security) | Kerberos principal used when saslAuthType is set to KERBEROS. Optional when using an external JAAS configuration. |  | String |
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

All 142 component options

   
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
| **kerberosKeytab** (security) | Path to the Kerberos keytab file used when saslAuthType is set to KERBEROS. |  | String |
| **kerberosPrincipal** (security) | Kerberos principal used when saslAuthType is set to KERBEROS. Optional when using an external JAAS configuration. |  | String |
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