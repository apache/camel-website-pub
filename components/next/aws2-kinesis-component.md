# AWS Kinesis

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Write records to a data stream in Amazon Kinesis, and read them. A stream keeps its records for a day or longer, so many applications can read the same ones, and read them again.

-   **Category**: Cloud, Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 3.2
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-kinesis.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-kinesis.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws kinesis` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-kinesis</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-kinesis-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-kinesis</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-kinesis` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (54) | [Component Options](#_generated_component) (38) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

## Example

This route writes the content of each file to the stream `orders`:

**Java**

```java
from("file:outbox")
    .setHeader("CamelAwsKinesisPartitionKey", simple("${file:name}"))
    .to("aws2-kinesis:orders");
```

**XML**

```xml
<route>
  <from uri="file:outbox"/>
  <setHeader name="CamelAwsKinesisPartitionKey">
    <simple>${file:name}</simple>
  </setHeader>
  <to uri="aws2-kinesis:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:outbox
      steps:
        - setHeader:
            name: CamelAwsKinesisPartitionKey
            expression:
              simple:
                expression: "${file:name}"
        - to:
            uri: aws2-kinesis:orders
```

And this one reads the records:

**Java**

```java
from("aws2-kinesis:orders?iteratorType=LATEST")
    .convertBodyTo(String.class)
    .log("${header.CamelAwsKinesisShardId}: ${body}");
```

**XML**

```xml
<route>
  <from uri="aws2-kinesis:orders?iteratorType=LATEST"/>
  <convertBodyTo type="String"/>
  <log message="${header.CamelAwsKinesisShardId}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-kinesis:orders
      parameters:
        iteratorType: LATEST
      steps:
        - convertBodyTo:
            type: String
        - log:
            message: "${header.CamelAwsKinesisShardId}: ${body}"
```

The stream must exist. A record is bytes, so convert it to text, or unmarshal it from JSON.

The header `CamelAwsKinesisPartitionKey` is required when you write. A stream has one or more _shards_, and the key decides which one the record goes to. Kinesis keeps the order of records with the same key. So use something that belongs to your data, such as the number of the customer.

![A Camel route writes records with partition keys to a stream with two shards. The records of Anna and Carl go to the first shard, and the ones of Bob to the second. A Camel route reads both shards at the same time, and keeps the order in each](_images/aws2-kinesis-shards.svg)

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-kinesis.use-default-credentials-provider = true
camel.component.aws2-kinesis.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `kinesis:PutRecord` and `kinesis:PutRecords` to write, and `kinesis:ListShards`, `kinesis:GetShardIterator` and `kinesis:GetRecords` to read.

## Where Reading Starts

> **Warning**
> By default, Camel does not remember what it has read. Each time the route starts, it **reads all records again** that the stream still has.

Choose the place with `iteratorType`:

 
| `iteratorType` | The route starts with |
| --- | --- |
| `TRIM_HORIZON` | The oldest record that the stream has. This is the default |
| `LATEST` | The records that come from now on. What came while your application was down is lost for it |
| `AT_TIMESTAMP` | The records since the time in `messageTimestamp`, such as `2027-01-01T08:00:00Z` |
| `AT_SEQUENCE_NUMBER`, `AFTER_SEQUENCE_NUMBER` | The record in `sequenceNumber`, or the one after it. Use it together with `shardId` |

To go on where the application has stopped, there are two ways:

-   Let Amazon’s library do the work, and keep the place in a DynamoDB table. See [Several Applications](#_aws_kinesis_kcl_consumer).
    
-   Keep the place yourself, with a [resume strategy](eips/resume-strategies.md).
    

## When Your Route Fails

Kinesis has no queue where a record waits for you. When your route fails for a record, Camel logs the error and **goes on with the next record**. So handle the error in the route, such as with a [Dead Letter Channel](eips/dead-letter-channel.md).

## Faster or Slower

Camel asks each shard for new records twice a second. It reads up to 10 shards at the same time, and routes the records of each shard one after the other.

 
| Option | What it does |
| --- | --- |
| `maxResultsPerRequest` | How many records to get from a shard in one go: 1,000 by default, and up to 10,000. They are all in memory until they are routed |
| `delay` | How many milliseconds to wait between two polls: 500 by default |
| `greedy=true` | Polls again at once when there were records |
| `maxConcurrentShards` | How many shards to read at the same time: 10 by default. With `1`, one thread reads all shards, one after the other |
| `shardId` | Reads only this shard |

Kinesis allows 5 requests and 2 MB per second for each shard, **for all applications together**. Above this, the poll fails with `ProvisionedThroughputExceededException`, and Camel tries again with the next one. With large records, lower `maxResultsPerRequest`, or raise `delay`.

To work on many records together, such as to store them with one request, add an [Aggregate](eips/aggregate-eip.md). See [Batch Consumer](../../manual/batch-consumer.md).

When you stop the route, Camel finishes the record that it works on in each shard, and leaves the others. To route all records that it has already got, set `shutdownRunningTask` to `CompleteAllTasks`.

## Write Many Records in One Go

When the body is a list, Camel writes each element as a record of its own, and needs fewer requests. This route collects up to 500 messages of a queue, or what comes in one second:

**Java**

```java
from("jms:queue:clicks")
    .aggregate(constant(true), new GroupedBodyAggregationStrategy())
        .completionSize(500).completionTimeout(1000)
        .setHeader("CamelAwsKinesisPartitionKey", simple("${exchangeId}"))
        .to("aws2-kinesis:clicks")
    .end();
```

**XML**

```xml
<camel>
  <bean name="grouped"
        type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>

  <route>
    <from uri="jms:queue:clicks"/>
    <aggregate aggregationStrategy="grouped" completionSize="500"
               completionTimeout="1000">
      <correlationExpression>
        <constant>true</constant>
      </correlationExpression>
      <setHeader name="CamelAwsKinesisPartitionKey">
        <simple>${exchangeId}</simple>
      </setHeader>
      <to uri="aws2-kinesis:clicks"/>
    </aggregate>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: grouped
      type: org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy
- route:
    from:
      uri: jms:queue:clicks
      steps:
        - aggregate:
            aggregationStrategy: grouped
            completionSize: 500
            completionTimeout: 1000
            correlationExpression:
              constant:
                expression: "true"
            steps:
              - setHeader:
                  name: CamelAwsKinesisPartitionKey
                  expression:
                    simple:
                      expression: "${exchangeId}"
              - to:
                  uri: aws2-kinesis:clicks
```

The elements can be texts, bytes or streams. They all get the same key, and so go to the same shard. For a key for each of them, set the header `CamelAwsKinesisPartitionKeys` to a list of the same length.

-   **Any size works.** Camel sends 500 records with each request, and at most 10 MB.
    
-   **When Kinesis refuses some records**, such as because you write too fast, Camel sends these again, up to 3 times. If some are still not written, the exchange fails. The header `CamelAwsKinesisFailedRecordCount` then says how many, out of `CamelAwsKinesisRecordCount`.
    
-   **The order can change**, as a refused record is written after the others. When the order matters, write the records one by one, with a [Split](eips/split-eip.md).
    
-   **A record can be written twice.** When the exchange fails and is tried again, the whole list is sent again. So put an ID into your data, with which the reader can find the copies.
    

## Several Applications

When you run your application twice, both read all records. To share the shards between them, and to go on at the right place after a restart, let the _Kinesis Client Library_ (KCL) of Amazon read the stream:

**Java**

```java
from("aws2-kinesis:orders?useKclConsumers=true&asyncClient=true"
        + "&applicationName=order-service")
    .convertBodyTo(String.class)
    .log("Order ${body}");
```

**XML**

```xml
<route>
  <from uri="aws2-kinesis:orders?useKclConsumers=true&amp;asyncClient=true&amp;applicationName=order-service"/>
  <convertBodyTo type="String"/>
  <log message="Order ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-kinesis:orders
      parameters:
        useKclConsumers: true
        asyncClient: true
        applicationName: order-service
      steps:
        - convertBodyTo:
            type: String
        - log:
            message: "Order ${body}"
```

The library keeps the place of each shard in a DynamoDB table with the name in `applicationName`. Instances with the same name share the work. Without the option, it is the name of the stream.

-   Your user also needs rights for DynamoDB, and for CloudWatch, where the library writes metrics. To turn the metrics off, set `kclDisableCloudwatchMetricsExport=true`.
    
-   The first start takes about a minute, as the library creates the table.
    
-   The options `maxResultsPerRequest`, `delay` and `greedy` have no effect here.
    

### When Your Route Fails With KCL

A record that fails counts as read, as above. With `kclStopCheckpointOnFailure=true`, the saved place stays in front of the first failed record. After a restart, or when another instance takes over the shard, your route gets this record again. Know what this costs:

-   All records after the failed one come again too. So your route must be able to get a record twice.
    
-   It does not try the failed record again while it runs. It goes on with the next ones.
    
-   A record that always fails holds the place back forever. Only one `WARN` in the log tells you.
    
-   When the shard ends, as the stream was split, the failed records are lost.
    

## Custom Resume Action

With a [resume strategy](eips/resume-strategies.md), Camel starts each shard after the sequence number that the strategy has saved for it. To change this, extend the class `KinesisResumeAction`, and register it with the name `CamelKinesisDbResumeAction`.

Camel makes an object of your class for each shard, so the class needs a public constructor without arguments. It calls the method `evalEntry` for each saved entry, with the ID of a shard and a sequence number. Compare the ID with `getShardId()`, as the entries of the other shards come too.

## Health Check

With `camel.health.producers-enabled = true`, there is a health check for each endpoint that you write to. It is down when the login fails, when the stream does not exist, and while AWS creates or deletes it.

It needs the right `kinesis:DescribeStreamSummary`. Without it, the check is down with `AccessDenied`, although your route works. AWS allows 20 of these calls per second for the whole account, so check less often when you have many endpoints. To turn it off, set `camel.component.aws2-kinesis.health-check-producer-enabled = false`. See [Health Check](../../manual/health-check.md).

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws kinesis --background
```

Tell Camel to use it:

```properties
camel.component.aws2-kinesis.access-key = accesskey
camel.component.aws2-kinesis.secret-key = secretkey
camel.component.aws2-kinesis.region = us-east-1
camel.component.aws2-kinesis.override-endpoint = true
camel.component.aws2-kinesis.uri-endpoint-override = http://localhost:4566
```

Then create the stream. For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

```bash
aws kinesis create-stream --stream-name orders --shard-count 2 \
  --endpoint-url http://localhost:4566
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Kinesis endpoint is configured using URI syntax:

```
aws2-kinesis:streamName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **streamName** (common) | **Required** The name of the Kinesis data stream that the producer writes the records to, or that the consumer reads the records from. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cborEnabled** (common) | Whether the Kinesis client uses the CBOR format of the AWS SDK for the requests and responses. When false, the endpoint sets the JVM system property aws.cborEnabled to false before it creates its clients, so that they use JSON, and clears the property when it stops. The property applies to every AWS SDK client created in the JVM while it is set. A client set with amazonKinesisClient or amazonKinesisAsyncClient keeps the format it was created with. | true | boolean |
| **overrideEndpoint** (common) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **region** (common) | 
The AWS region of Amazon Kinesis Data Streams, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used. The KCL consumer also uses it for the DynamoDB and CloudWatch clients that it creates.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   eu-isoe-west-1
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   ca-west-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 |  | String |
| **uriEndpointOverride** (common) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. The DynamoDB and CloudWatch clients that the KCL consumer creates also use it. |  | String |
| **iteratorType** (consumer) | 

Where the consumer starts to read each shard of the stream (the type of the shard iterator): TRIM\_HORIZON at the oldest record that the stream keeps, LATEST after the most recent record, AT\_SEQUENCE\_NUMBER or AFTER\_SEQUENCE\_NUMBER at or after the record of the sequenceNumber option, and AT\_TIMESTAMP at the time of the messageTimestamp option. A resume strategy can change where a shard starts. A shard created by a split or a merge while the consumer runs is read from its first record. Not used by the KCL consumer (useKclConsumers), which starts a shard that has no checkpoint at LATEST.

Enum values:

-   AT\_SEQUENCE\_NUMBER
    
-   AFTER\_SEQUENCE\_NUMBER
    
-   TRIM\_HORIZON
    
-   LATEST
    
-   AT\_TIMESTAMP
    
-   null
    





 | TRIM\_HORIZON | ShardIteratorType |
| **maxConcurrentShards** (consumer) | Maximum number of shards that the consumer reads at the same time in a poll, each on a thread of a thread pool of the consumer, which also routes the records of the shard. With 1 (or less), or a stream of one shard, the consumer reads the shards one after the other on its own thread. Not used with shardId, or by the KCL consumer (useKclConsumers). | 10 | int |
| **maxResultsPerRequest** (consumer) | Maximum number of records fetched from each shard in each poll: the Limit of the GetRecords request, from 1 to 10000. Not used by the KCL consumer (useKclConsumers). | 1000 | int |
| **messageTimestamp** (consumer) | The time where the consumer starts to read, used only with iteratorType AT\_TIMESTAMP, which requires it: the consumer reads the records whose approximate arrival time is at that time or later. A whole number of up to 13 digits is read as milliseconds since the epoch, any other number (such as 1732882967.573) as seconds since the epoch, and other text as an ISO-8601 instant (such as 2024-11-29T12:22:47Z). Not used by the KCL consumer (useKclConsumers). |  | String |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **sequenceNumber** (consumer) | The sequence number of the record where the consumer starts to read, used only with iteratorType AT\_SEQUENCE\_NUMBER (at that record) or AFTER\_SEQUENCE\_NUMBER (after it), which require it: without it the endpoint fails to start. A sequence number belongs to one shard, and the consumer uses it for each shard that it reads, so set shardId too when the stream has several shards. Not used by the KCL consumer (useKclConsumers). |  | String |
| **shardClosed** (consumer) | 

Define what the consumer does when a shard it reads is closed, after it read all the records of the shard. A split or a merge of shards closes the parent shards, which stay listed for the retention period of the stream. Possible values are ignore, silent and fail. With ignore a WARN message is logged once and the shard is skipped, with silent the shard is skipped without logging, with fail a ReachedClosedStatusException is reported once to the exception handler of the consumer (logged as a WARN, or routed to the error handler of the route with bridgeErrorHandler=true) and the shard is then skipped. Without shardId the consumer goes on with the other shards of the stream, which include the child shards of the closed shard. With shardId the consumer reads only that shard, so it has no more messages to read once the shard is closed.

Enum values:

-   ignore
    
-   fail
    
-   silent
    





 | ignore | Kinesis2ShardClosedStrategyEnum |
| **shardId** (consumer) | The ID of the one shard that the consumer reads, for example shardId-000000000000. If not set, the consumer reads all the shards of the stream. When the stream has no shard with this ID, each poll logs a WARN and reads nothing. Not used by the KCL consumer (useKclConsumers). |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **kclStopCheckpointOnFailure** (consumer (advanced)) | Whether the KCL consumer (useKclConsumers) keeps the checkpoint of a shard before the first record whose exchange fails, so the next holder of the lease of the shard (the route started again, or another worker) consumes the records from that one on again. The consumer goes on routing the shard, so these records can be routed twice and out of order. By default a failed record is reported to the exception handler and checkpointed with its batch. See the KCL consumer section of the docs. | false | boolean |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **shardMonitorInterval** (consumer (advanced)) | The interval in milliseconds between two listings of the shards of the stream (ListShards requests), which find the shards created by a split or a merge. The first listing runs when the consumer starts, and the polls read nothing until a listing has succeeded. A value of 0 or less fails the start of the consumer. Not used by the KCL consumer (useKclConsumers). | 10000 | long |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **amazonKinesisAsyncClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.kinesis.KinesisAsyncClient, which is autowired when the registry has a single one. The KCL consumer (useKclConsumers) uses it, and the polling consumer uses it when asyncClient is true. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used for that client. |  | KinesisAsyncClient |
| **amazonKinesisClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.kinesis.KinesisClient for all the requests of this endpoint that use the synchronous client, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used for that client. |  | KinesisClient |
| **applicationName** (advanced) | The name of the KCL application, used only by the KCL consumer (useKclConsumers). KCL also uses it as the name of its DynamoDB lease table and as the CloudWatch namespace of its metrics. Defaults to the stream name. |  | String |
| **asyncClient** (advanced) | Whether the endpoint creates a KinesisAsyncClient instead of a KinesisClient from its options, when amazonKinesisAsyncClient is not set. The polling consumer then sends its requests with the asynchronous client, and waits for each response. With useKclConsumers=true the endpoint creates an async client regardless of this option (unless amazonKinesisAsyncClient is set). The producer does not use it: it always sends with a KinesisClient. | false | boolean |
| **cloudWatchAsyncClient** (advanced) | The CloudWatch client that the KCL consumer (useKclConsumers) publishes its metrics with. If not set, the consumer creates one from the same credentials, region, proxy, endpoint override and trustAllCertificates options as the Kinesis client. |  | CloudWatchAsyncClient |
| **dynamoDbAsyncClient** (advanced) | The DynamoDB client that the KCL consumer (useKclConsumers) uses for its lease table, which holds the leases and the checkpoints of the shards. If not set, the consumer creates one from the same credentials, region, proxy, endpoint override and trustAllCertificates options as the Kinesis client. |  | DynamoDbAsyncClient |
| **kclDisableCloudwatchMetricsExport** (advanced) | Whether the KCL consumer (useKclConsumers) does not publish metrics to CloudWatch: it then uses the metrics level NONE. | false | boolean |
| **useKclConsumers** (advanced) | Whether to consume with the Kinesis Client Library (KCL) instead of polling the shards. KCL reads the shards with leases and checkpoints that it keeps in a DynamoDB table, and publishes metrics to CloudWatch. The endpoint creates an async Kinesis client for the KCL consumer (unless amazonKinesisAsyncClient is set). The scheduler options do not apply to the KCL consumer. | false | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Kinesis connects through. The proxy is used only when the proxyPort option is set too. The DynamoDB and CloudWatch clients that the KCL consumer creates also use it. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Kinesis connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Kinesis uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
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
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonKinesisClient or amazonKinesisAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. The KCL consumer also uses it for the DynamoDB and CloudWatch clients that it creates. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. The KCL consumer also uses it for the DynamoDB and CloudWatch clients that it creates, when useProfileCredentialsProvider is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonKinesisClient or amazonKinesisAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. The KCL consumer also uses it for the DynamoDB and CloudWatch clients that it creates. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. The Kinesis client uses it only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. The DynamoDB and CloudWatch clients that the KCL consumer creates also use it, with accessKey and secretKey, when useSessionCredentials is true. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Kinesis trusts every TLS certificate without checking it, with or without an endpoint override. Use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether the Kinesis client loads the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether the Kinesis client loads the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether the Kinesis client uses temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-kinesis.`

All 38 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cborEnabled** (common) | Whether the Kinesis client uses the CBOR format of the AWS SDK for the requests and responses. When false, the endpoint sets the JVM system property aws.cborEnabled to false before it creates its clients, so that they use JSON, and clears the property when it stops. The property applies to every AWS SDK client created in the JVM while it is set. A client set with amazonKinesisClient or amazonKinesisAsyncClient keeps the format it was created with. | true | boolean |
| **configuration** (common) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | Kinesis2Configuration |
| **overrideEndpoint** (common) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **region** (common) | 
The AWS region of Amazon Kinesis Data Streams, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used. The KCL consumer also uses it for the DynamoDB and CloudWatch clients that it creates.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   eu-isoe-west-1
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   ca-west-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 |  | String |
| **uriEndpointOverride** (common) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. The DynamoDB and CloudWatch clients that the KCL consumer creates also use it. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **iteratorType** (consumer) | 

Where the consumer starts to read each shard of the stream (the type of the shard iterator): TRIM\_HORIZON at the oldest record that the stream keeps, LATEST after the most recent record, AT\_SEQUENCE\_NUMBER or AFTER\_SEQUENCE\_NUMBER at or after the record of the sequenceNumber option, and AT\_TIMESTAMP at the time of the messageTimestamp option. A resume strategy can change where a shard starts. A shard created by a split or a merge while the consumer runs is read from its first record. Not used by the KCL consumer (useKclConsumers), which starts a shard that has no checkpoint at LATEST.

Enum values:

-   AT\_SEQUENCE\_NUMBER
    
-   AFTER\_SEQUENCE\_NUMBER
    
-   TRIM\_HORIZON
    
-   LATEST
    
-   AT\_TIMESTAMP
    
-   null
    





 | TRIM\_HORIZON | ShardIteratorType |
| **maxConcurrentShards** (consumer) | Maximum number of shards that the consumer reads at the same time in a poll, each on a thread of a thread pool of the consumer, which also routes the records of the shard. With 1 (or less), or a stream of one shard, the consumer reads the shards one after the other on its own thread. Not used with shardId, or by the KCL consumer (useKclConsumers). | 10 | int |
| **maxResultsPerRequest** (consumer) | Maximum number of records fetched from each shard in each poll: the Limit of the GetRecords request, from 1 to 10000. Not used by the KCL consumer (useKclConsumers). | 1000 | int |
| **messageTimestamp** (consumer) | The time where the consumer starts to read, used only with iteratorType AT\_TIMESTAMP, which requires it: the consumer reads the records whose approximate arrival time is at that time or later. A whole number of up to 13 digits is read as milliseconds since the epoch, any other number (such as 1732882967.573) as seconds since the epoch, and other text as an ISO-8601 instant (such as 2024-11-29T12:22:47Z). Not used by the KCL consumer (useKclConsumers). |  | String |
| **sequenceNumber** (consumer) | The sequence number of the record where the consumer starts to read, used only with iteratorType AT\_SEQUENCE\_NUMBER (at that record) or AFTER\_SEQUENCE\_NUMBER (after it), which require it: without it the endpoint fails to start. A sequence number belongs to one shard, and the consumer uses it for each shard that it reads, so set shardId too when the stream has several shards. Not used by the KCL consumer (useKclConsumers). |  | String |
| **shardClosed** (consumer) | 

Define what the consumer does when a shard it reads is closed, after it read all the records of the shard. A split or a merge of shards closes the parent shards, which stay listed for the retention period of the stream. Possible values are ignore, silent and fail. With ignore a WARN message is logged once and the shard is skipped, with silent the shard is skipped without logging, with fail a ReachedClosedStatusException is reported once to the exception handler of the consumer (logged as a WARN, or routed to the error handler of the route with bridgeErrorHandler=true) and the shard is then skipped. Without shardId the consumer goes on with the other shards of the stream, which include the child shards of the closed shard. With shardId the consumer reads only that shard, so it has no more messages to read once the shard is closed.

Enum values:

-   ignore
    
-   fail
    
-   silent
    





 | ignore | Kinesis2ShardClosedStrategyEnum |
| **shardId** (consumer) | The ID of the one shard that the consumer reads, for example shardId-000000000000. If not set, the consumer reads all the shards of the stream. When the stream has no shard with this ID, each poll logs a WARN and reads nothing. Not used by the KCL consumer (useKclConsumers). |  | String |
| **kclStopCheckpointOnFailure** (consumer (advanced)) | Whether the KCL consumer (useKclConsumers) keeps the checkpoint of a shard before the first record whose exchange fails, so the next holder of the lease of the shard (the route started again, or another worker) consumes the records from that one on again. The consumer goes on routing the shard, so these records can be routed twice and out of order. By default a failed record is reported to the exception handler and checkpointed with its batch. See the KCL consumer section of the docs. | false | boolean |
| **shardMonitorInterval** (consumer (advanced)) | The interval in milliseconds between two listings of the shards of the stream (ListShards requests), which find the shards created by a split or a merge. The first listing runs when the consumer starts, and the polls read nothing until a listing has succeeded. A value of 0 or less fails the start of the consumer. Not used by the KCL consumer (useKclConsumers). | 10000 | long |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **amazonKinesisAsyncClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.kinesis.KinesisAsyncClient, which is autowired when the registry has a single one. The KCL consumer (useKclConsumers) uses it, and the polling consumer uses it when asyncClient is true. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used for that client. |  | KinesisAsyncClient |
| **amazonKinesisClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.kinesis.KinesisClient for all the requests of this endpoint that use the synchronous client, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used for that client. |  | KinesisClient |
| **applicationName** (advanced) | The name of the KCL application, used only by the KCL consumer (useKclConsumers). KCL also uses it as the name of its DynamoDB lease table and as the CloudWatch namespace of its metrics. Defaults to the stream name. |  | String |
| **asyncClient** (advanced) | Whether the endpoint creates a KinesisAsyncClient instead of a KinesisClient from its options, when amazonKinesisAsyncClient is not set. The polling consumer then sends its requests with the asynchronous client, and waits for each response. With useKclConsumers=true the endpoint creates an async client regardless of this option (unless amazonKinesisAsyncClient is set). The producer does not use it: it always sends with a KinesisClient. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **cloudWatchAsyncClient** (advanced) | The CloudWatch client that the KCL consumer (useKclConsumers) publishes its metrics with. If not set, the consumer creates one from the same credentials, region, proxy, endpoint override and trustAllCertificates options as the Kinesis client. |  | CloudWatchAsyncClient |
| **dynamoDbAsyncClient** (advanced) | The DynamoDB client that the KCL consumer (useKclConsumers) uses for its lease table, which holds the leases and the checkpoints of the shards. If not set, the consumer creates one from the same credentials, region, proxy, endpoint override and trustAllCertificates options as the Kinesis client. |  | DynamoDbAsyncClient |
| **kclDisableCloudwatchMetricsExport** (advanced) | Whether the KCL consumer (useKclConsumers) does not publish metrics to CloudWatch: it then uses the metrics level NONE. | false | boolean |
| **useKclConsumers** (advanced) | Whether to consume with the Kinesis Client Library (KCL) instead of polling the shards. KCL reads the shards with leases and checkpoints that it keeps in a DynamoDB table, and publishes metrics to CloudWatch. The endpoint creates an async Kinesis client for the KCL consumer (unless amazonKinesisAsyncClient is set). The scheduler options do not apply to the KCL consumer. | false | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Kinesis connects through. The proxy is used only when the proxyPort option is set too. The DynamoDB and CloudWatch clients that the KCL consumer creates also use it. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Kinesis connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Kinesis uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonKinesisClient or amazonKinesisAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. The KCL consumer also uses it for the DynamoDB and CloudWatch clients that it creates. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. The KCL consumer also uses it for the DynamoDB and CloudWatch clients that it creates, when useProfileCredentialsProvider is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonKinesisClient or amazonKinesisAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. The KCL consumer also uses it for the DynamoDB and CloudWatch clients that it creates. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. The Kinesis client uses it only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. The DynamoDB and CloudWatch clients that the KCL consumer creates also use it, with accessKey and secretKey, when useSessionCredentials is true. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Kinesis trusts every TLS certificate without checking it, with or without an endpoint override. Use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether the Kinesis client loads the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether the Kinesis client loads the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether the Kinesis client uses temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Kinesis component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsKinesisSequenceNumber** (common) Constant: [`SEQUENCE_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#SEQUENCE_NUMBER) | The sequence number of the record. The consumer sets it to the sequence number of the record that it read. The producer sets it, after it sent a single record, to the sequence number that Kinesis gave the record. When the header is set before the producer sends a single record, its value is sent as the SequenceNumberForOrdering of the PutRecord request. |  | String |
| **CamelAwsKinesisApproximateArrivalTimestamp** (common) Constant: [`APPROX_ARRIVAL_TIME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#APPROX_ARRIVAL_TIME) | Set by the consumer: the approximate time when Kinesis stored the record (its ApproximateArrivalTimestamp), as a java.time.Instant. |  | String |
| **CamelAwsKinesisPartitionKey** (common) Constant: [`PARTITION_KEY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#PARTITION_KEY) | The partition key of the record, whose MD5 hash Kinesis uses to choose the shard of the record. The producer requires it for a single record, and for the records of a batch that the CamelAwsKinesisPartitionKeys header does not cover. The consumer sets it to the partition key of the record that it read. |  | String |
| **CamelMessageTimestamp** (common) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#MESSAGE_TIMESTAMP) | Set by the consumer: the approximate arrival time of the record, in milliseconds since the epoch. |  | long |
| **CamelOffset** (consumer) Constant: [`OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#OFFSET) | Set by KinesisConsumerOffsetProcessor, a processor that a route can call for the resumable EIP: the offset of the record, as a Resumable made of its shard ID and its sequence number, which the resume strategy stores as the last offset of the shard. |  | Resumable |
| **CamelKinesisDbResumeAction** (consumer) Constant: [`RESUME_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#RESUME_ACTION) | Not a message header: the name of the KinesisResumeAction bean that the consumer looks up in the registry when it uses a resume strategy. The consumer creates an instance of its class for each shard, which sets where the shard starts. |  | String |
| **CamelAwsKinesisShardId** (common) Constant: [`SHARD_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#SHARD_ID) | The ID of the shard of the record. The consumer sets it to the shard that it read the record from. The producer sets it, after it sent a single record, to the shard where Kinesis stored the record. |  | String |
| **CamelAwsKinesisStreamName** (consumer) Constant: [`STREAM_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#STREAM_NAME) | The name of the stream the record was read from. |  | String |
| **CamelAwsKinesisPartitionKeys** (producer) Constant: [`PARTITION_KEYS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#PARTITION_KEYS) | The partition keys of the records of a batch (a body that is an Iterable), as a List of String: the record at each index gets the key at the same index. The records after the end of the list get the CamelAwsKinesisPartitionKey header, which they then require. An empty list fails the exchange. Not used for a single record. |  | List |
| **CamelAwsKinesisFailedRecordCount** (producer) Constant: [`FAILED_RECORD_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#FAILED_RECORD_COUNT) | Set by the producer after it sent a batch (a body that is an Iterable): the number of records of the batch that Kinesis did not write, after the retries of the producer. |  | Integer |
| **CamelAwsKinesisRecordCount** (producer) Constant: [`RECORD_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-kinesis/latest/org/apache/camel/component/aws2/kinesis/Kinesis2Constants.html#RECORD_COUNT) | Set by the producer after it sent a batch (a body that is an Iterable): the number of records of the batch. |  | Integer |

## Message Body

The message body at each side of the AWS Kinesis component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` (`byte[]`) | 
The data of the record as a byte array, one message per record, with its partition key, sequence number and shard id in headers. With useKclConsumers=true a java.nio.ByteBuffer: convert it to a String or bytes for the steps that read text.

-   With `useKclConsumers=true`: `pojo` (`java.nio.ByteBuffer`)
    





 |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `list` | The data of the record: text, bytes, a stream or a file. A List or another Iterable is sent as a batch, one record per element, and each element must be text, bytes, a ByteBuffer or a stream. A Map or a POJO fails: marshal it first. |
| **Producer output** | `unchanged` | Unchanged, with the sequence number and the shard id of the record in headers, or the number of records of a batch. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the AWS Kinesis component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `KinesisWorld`
Fake: FakeKinesis: a data stream with shards that can be split and merged (GetShardIterator, GetRecords, ListShards) bound as amazonKinesisClient

Tests: `KinesisConsumerDstTest`

 | 

**Covers:**

-   the iterator types TRIM\_HORIZON and LATEST, with one or two shards at the start and more after resharding
    
-   shard iterators that expire between two polls, while the route is suspended or an exchange is slow
    
-   a closed shard and its child shards after a split or a merge (shardClosed ignore and silent)
    
-   checkpoints with the resumable EIP and KinesisResumeStrategy, and the resume after a route restart
    
-   route restart and route suspend and resume between two polls
    

**Faults:**

-   GetRecords fails
    
-   GetShardIterator fails
    
-   ListShards fails
    
-   calls answer slowly
    
-   GetRecords returns fewer records than it could
    
-   processing fails
    
-   processing is slow
    
-   the stream is resharded
    

**Invariants:**

-   the consumer uses the Kinesis API as documented
    
-   a consumer routes a record at most once, apart from a record after its checkpoint
    
-   a restarted route resumes after its checkpoint
    
-   every record is routed once the faults cleared, apart from records skipped by a LATEST iterator
    
-   the checkpoint reaches the last record of each open shard once the faults cleared
    





 | [CAMEL-25569](https://issues.apache.org/jira/browse/CAMEL-25569)

[CAMEL-25942](https://issues.apache.org/jira/browse/CAMEL-25942)

[CAMEL-26968](https://issues.apache.org/jira/browse/CAMEL-26968)

 |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.md#_running_the_tests) and [Writing a fake world](others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).