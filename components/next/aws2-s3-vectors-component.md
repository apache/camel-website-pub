# AWS S3 Vectors

The AWS S3 Vectors component stores and queries vector embeddings using [Amazon S3 Vectors](https://aws.amazon.com/s3/features/vectors/).

Prerequisites

You need an AWS account with access to S3 Vectors. See [Amazon S3 Vectors](https://aws.amazon.com/s3/features/vectors/).

-   **Category**: Cloud, AI
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 4.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-s3-vectors.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-s3-vectors</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-s3-vectors-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-s3-vectors` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
aws2-s3-vectors://vectorBucketName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (48) | [Component Options](#_generated_component) (33) | [Message Headers](#_generated_headers) (21) | [Message Body](#_generated_body)

You can append query options to the URI:

`?option1=value&option2=value&…​`

## Usage

### Producer Operations

-   `putVectors` - Insert vectors
    
-   `queryVectors` - Search similar vectors
    
-   `deleteVectors` - Delete vectors
    
-   `getVectors` - Retrieve vectors by ID
    
-   `createVectorBucket` - Create bucket
    
-   `deleteVectorBucket` - Delete bucket
    
-   `listVectorBuckets` - List buckets (the first page of the result only)
    
-   `describeVectorBucket` - Get bucket info
    
-   `createVectorIndex` - Create index
    
-   `deleteVectorIndex` - Delete index
    
-   `listVectorIndexes` - List indexes (the first page of the result only)
    
-   `describeVectorIndex` - Get index info
    

`listVectorBuckets` and `listVectorIndexes` send a single request, so they return the first page of the buckets or indexes that S3 Vectors returns, not all of them.

### Bucket and index of an operation

Each operation uses the vector bucket of the endpoint URI and the `vectorIndexName` option. The `CamelAwsS3VectorsVectorBucketName` and `CamelAwsS3VectorsVectorIndexName` headers override them for a single message. These headers are inputs only: neither the producer nor the consumer sets them, so a route that reads from one bucket and writes to another one does not write back into the bucket it reads from.

### Vector keys

`putVectors` puts the vector under the key of the `CamelAwsS3VectorsVectorId` header, or under the exchange id when the header is not set, and sets the header to the key it used.

`getVectors` and `deleteVectors` take their keys from the message body when the body holds keys: a `String`, or a `Collection` or an array whose elements are all Strings. Otherwise they take the keys from the `CamelAwsS3VectorsVectorId` header (a `String` or a list of Strings). Keys that are not Strings, such as a list of numbers, fail with an `IllegalArgumentException`. As the body comes first, a `getVectors` after a `putVectors` in the same route gets the keys of its body, not the key that the `putVectors` left in the header.

`getVectors` returns the vectors with their data and their metadata.

### Vector data and metadata

The vector of `putVectors` and `queryVectors` is a `List` of numbers, a `float[]` or a `double[]`. A `null` element fails with an `IllegalArgumentException` that names its position.

The `CamelAwsS3VectorsVectorMetadata` header of `putVectors` is a `Map` whose values may be Strings, numbers, booleans, or lists of these. Any other value fails with an `IllegalArgumentException` that names its key.

### Metadata filter and distance

The `CamelAwsS3VectorsMetadataFilter` header of `queryVectors` and the `consumerMetadataFilter` option of the consumer are JSON objects with the [filter operators of S3 Vectors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-metadata-filtering.html), such as `{"genre": {"$eq": "drama"}}` or `{"$and": [{"genre": "drama"}, {"year": {"$gte": 2020}}]}`. Only the vectors whose metadata match the filter are returned. A filter that is not a valid JSON object fails with an `IllegalArgumentException`: the producer fails the exchange, and the consumer does not start.

`queryVectors` and the consumer return the vectors with their metadata and their distance from the query vector. The distance is computed with the distance metric of the index (`cosine` or `euclidean`): the lower, the closer. S3 Vectors has no similarity threshold, so the `similarityThreshold` option and the `CamelAwsS3VectorsSimilarityThreshold` and `CamelAwsS3VectorsSimilarityScore` headers are deprecated and do nothing. To keep only the close vectors, filter on the distance, such as `.filter(simple("${header.CamelAwsS3VectorsDistance} < 0.3"))` after the consumer.

### Index data type and distance metric

The `dataType` option of `createVectorIndex` is `float32`, the only data type of S3 Vectors. The `distanceMetric` option is `cosine` (the default) or `euclidean`.

### Paging listVectorBuckets, listVectorIndexes and queryVectors

S3 Vectors answers these three operations one page at a time. Set `CamelAwsS3VectorsMaxResults` to choose how many entries `listVectorBuckets` and `listVectorIndexes` return per call; `queryVectors` uses the `topK` option (or the `CamelAwsS3VectorsTopK` header) as its page size instead.

When more entries follow, the producer sets `CamelAwsS3VectorsIsTruncated` to `true` and `CamelAwsS3VectorsNextToken` to the token of the next page. Send that token back in `CamelAwsS3VectorsNextToken` to read on. On the last page the producer sets `CamelAwsS3VectorsIsTruncated` to `false` and **removes** `CamelAwsS3VectorsNextToken`, so a route that loops while the header is present stops by itself.

### Consumer

The consumer polls for vectors using similarity search. It tracks processed vector IDs to avoid duplicates.

Each consumed vector is a `QueryOutputVector` in the message body, with its metadata. The consumer sets the `CamelAwsS3VectorsVectorId` header to the key of the vector and the `CamelAwsS3VectorsDistance` header to its distance from the `consumerQueryVector`.

## Examples

The vector in the message body is a `List` of numbers, a `float[]` or a `double[]`. The YAML DSL has no way to write such a list as a constant, so the YAML examples build it with a Groovy expression and need `camel-groovy` on the classpath.

### Insert Vectors

**Java**

```java
from("direct:insert")
    .setHeader(AWS2S3VectorsConstants.VECTOR_ID, constant("doc-001"))
    .setBody(constant(Arrays.asList(0.1f, 0.2f, 0.3f)))
    .to("aws2-s3-vectors://my-bucket?operation=putVectors&vectorIndexName=my-index");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:insert
      steps:
        - setHeader:
            name: CamelAwsS3VectorsVectorId
            expression:
              constant:
                expression: doc-001
        - setBody:
            expression:
              groovy:
                expression: "[0.1, 0.2, 0.3]"
        - to:
            uri: aws2-s3-vectors://my-bucket
            parameters:
              operation: putVectors
              vectorIndexName: my-index
```

### Query Similar Vectors

**Java**

```java
from("direct:search")
    .setBody(constant(Arrays.asList(0.15f, 0.25f, 0.35f)))
    .setHeader(AWS2S3VectorsConstants.TOP_K, constant(5))
    .to("aws2-s3-vectors://my-bucket?operation=queryVectors&vectorIndexName=my-index")
    .log("Found ${body.size} similar vectors");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - setBody:
            expression:
              groovy:
                expression: "[0.15, 0.25, 0.35]"
        - setHeader:
            name: CamelAwsS3VectorsTopK
            expression:
              constant:
                expression: "5"
        - to:
            uri: aws2-s3-vectors://my-bucket
            parameters:
              operation: queryVectors
              vectorIndexName: my-index
        - log:
            message: "Found ${body.size} similar vectors"
```

### Consumer Polling

**Java**

```java
from("aws2-s3-vectors://my-bucket?"
    + "vectorIndexName=my-index"
    + "&consumerQueryVector=0.1,0.2,0.3"
    + "&delay=5000"
    + "&maxMessagesPerPoll=10")
    .log("Vector ID: ${header.CamelAwsS3VectorsVectorId}")
    .to("direct:process");
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-s3-vectors://my-bucket
      parameters:
        vectorIndexName: my-index
        consumerQueryVector: "0.1,0.2,0.3"
        delay: 5000
        maxMessagesPerPoll: 10
      steps:
        - log:
            message: "Vector ID: ${header.CamelAwsS3VectorsVectorId}"
        - to:
            uri: direct:process
```

### Query with a Metadata Filter

**Java**

```java
from("direct:search")
    .setBody(constant(Arrays.asList(0.15f, 0.25f, 0.35f)))
    .setHeader(AWS2S3VectorsConstants.METADATA_FILTER, constant("{\"genre\": {\"$eq\": \"drama\"}}"))
    .to("aws2-s3-vectors://my-bucket?operation=queryVectors&vectorIndexName=my-index")
    .log("Found ${body.size} similar drama vectors");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - setBody:
            expression:
              groovy:
                expression: "[0.15, 0.25, 0.35]"
        - setHeader:
            name: CamelAwsS3VectorsMetadataFilter
            expression:
              constant:
                expression: '{"genre": {"$eq": "drama"}}'
        - to:
            uri: aws2-s3-vectors://my-bucket
            parameters:
              operation: queryVectors
              vectorIndexName: my-index
        - log:
            message: "Found ${body.size} similar drama vectors"
```

### Create Index

**Java**

```java
from("direct:createIndex")
    .setHeader(AWS2S3VectorsConstants.VECTOR_DIMENSIONS, constant(1536))
    .setHeader(AWS2S3VectorsConstants.DATA_TYPE, constant("float32"))
    .setHeader(AWS2S3VectorsConstants.DISTANCE_METRIC, constant("cosine"))
    .to("aws2-s3-vectors://my-bucket?operation=createVectorIndex&vectorIndexName=my-index");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createIndex
      steps:
        - setHeader:
            name: CamelAwsS3VectorsVectorDimensions
            expression:
              constant:
                expression: "1536"
        - setHeader:
            name: CamelAwsS3VectorsDataType
            expression:
              constant:
                expression: float32
        - setHeader:
            name: CamelAwsS3VectorsDistanceMetric
            expression:
              constant:
                expression: cosine
        - to:
            uri: aws2-s3-vectors://my-bucket
            parameters:
              operation: createVectorIndex
              vectorIndexName: my-index
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS S3 Vectors endpoint is configured using URI syntax:

```
aws2-s3-vectors://vectorBucketName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **vectorBucketName** (common) | **Required** The name or the ARN of the vector bucket that the consumer and the producer operations use, except listVectorBuckets. The CamelAwsS3VectorsVectorBucketName header replaces it for one message of the producer. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **dataType** (common) | 
The data type of the vectors of the index to create. S3 Vectors supports float32 only.

Enum values:

-   float32
    





 | float32 | String |
| **distanceMetric** (common) | 

The distance metric of the index to create, which the similarity search uses. Options: cosine, euclidean.

Enum values:

-   cosine
    
-   euclidean
    





 | cosine | String |
| **overrideEndpoint** (common) | Whether the S3 Vectors client sends the requests to the URI of the uriEndpointOverride option instead of the S3 Vectors endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **region** (common) | 

The ID of the AWS region of the S3 Vectors service, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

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
| **similarityThreshold** (common) | **Deprecated** (deprecated) Never used: S3 Vectors has no similarity threshold. The consumer sets the CamelAwsS3VectorsDistance header to the distance of each vector from the query vector. Deprecation note: S3 Vectors has no similarity threshold, the component never used this option. Filter the results on their CamelAwsS3VectorsDistance header instead. |  | Float |
| **topK** (common) | The number of nearest vectors that a similarity search returns. It is used by queryVectors, where the CamelAwsS3VectorsTopK header replaces it, and by each poll of the consumer, where a positive maxMessagesPerPoll caps it. | 10 | Integer |
| **uriEndpointOverride** (common) | The URI that the S3 Vectors client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **vectorDimensions** (common) | The dimension of the index that createVectorIndex creates: the number of values of each vector, which must match the embedding model, for example 1536 for OpenAI text-embedding-3-small. The CamelAwsS3VectorsVectorDimensions header replaces it. Only createVectorIndex uses it. | 1536 | Integer |
| **vectorIndexName** (common) | The name of the vector index that the consumer and the producer operations on vectors (putVectors, queryVectors, getVectors, deleteVectors) and on an index (createVectorIndex, deleteVectorIndex, describeVectorIndex) use. The CamelAwsS3VectorsVectorIndexName header replaces it for one message of the producer. The consumer requires it. |  | String |
| **consumerMetadataFilter** (consumer) | The metadata filter of the similarity search of the consumer, as a JSON object with the filter operators of S3 Vectors, such as \\{genre: \\{$eq: drama}}. Only the vectors whose metadata match the filter are consumed. |  | String |
| **consumerQueryVector** (consumer) | The query vector of the similarity search that the consumer runs at each poll, as numbers separated by commas, such as 0.1,0.2,0.3, as many as the dimension of the index. The consumer fails to start if a value is not a number. If not set, the polls consume nothing. |  | String |
| **delay** (consumer) | The time between two polls of the consumer, in milliseconds unless the timeUnit option sets another unit. | 500 | long |
| **deleteAfterRead** (consumer) | Whether the consumer deletes each consumed vector from the index after its exchange completes successfully. A vector whose exchange fails is not deleted, and a later poll consumes it again. If false, the consumer keeps the keys of the consumed vectors in memory and does not consume these vectors again until it is restarted. | false | boolean |
| **maxMessagesPerPoll** (consumer) | The maximum number of vectors that one poll of the consumer asks for: the similarity search returns at most the lower of topK and this value. A poll consumes fewer when some of them were consumed before. Set 0 or a negative value to use topK alone. | 10 | int |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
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

The operation that the producer performs. The CamelAwsS3VectorsOperation header replaces this option. If neither is set, the producer fails.

Enum values:

-   putVectors
    
-   queryVectors
    
-   deleteVectors
    
-   getVectors
    
-   createVectorBucket
    
-   deleteVectorBucket
    
-   listVectorBuckets
    
-   describeVectorBucket
    
-   createVectorIndex
    
-   deleteVectorIndex
    
-   listVectorIndexes
    
-   describeVectorIndex
    





 |  | AWS2S3VectorsOperations |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **s3VectorsClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.s3vectors.S3VectorsClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | S3VectorsClient |
| **proxyHost** (proxy) | The host name of the proxy that the S3 Vectors client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the S3 Vectors client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the S3 Vectors client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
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
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless s3VectorsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless s3VectorsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the S3 Vectors client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-s3-vectors.`

All 33 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (common) | The component configuration. |  | AWS2S3VectorsConfiguration |
| **dataType** (common) | 
The data type of the vectors of the index to create. S3 Vectors supports float32 only.

Enum values:

-   float32
    





 | float32 | String |
| **distanceMetric** (common) | 

The distance metric of the index to create, which the similarity search uses. Options: cosine, euclidean.

Enum values:

-   cosine
    
-   euclidean
    





 | cosine | String |
| **overrideEndpoint** (common) | Whether the S3 Vectors client sends the requests to the URI of the uriEndpointOverride option instead of the S3 Vectors endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **region** (common) | 

The ID of the AWS region of the S3 Vectors service, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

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
| **similarityThreshold** (common) | **Deprecated** (deprecated) Never used: S3 Vectors has no similarity threshold. The consumer sets the CamelAwsS3VectorsDistance header to the distance of each vector from the query vector. Deprecation note: S3 Vectors has no similarity threshold, the component never used this option. Filter the results on their CamelAwsS3VectorsDistance header instead. |  | Float |
| **topK** (common) | The number of nearest vectors that a similarity search returns. It is used by queryVectors, where the CamelAwsS3VectorsTopK header replaces it, and by each poll of the consumer, where a positive maxMessagesPerPoll caps it. | 10 | Integer |
| **uriEndpointOverride** (common) | The URI that the S3 Vectors client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **vectorDimensions** (common) | The dimension of the index that createVectorIndex creates: the number of values of each vector, which must match the embedding model, for example 1536 for OpenAI text-embedding-3-small. The CamelAwsS3VectorsVectorDimensions header replaces it. Only createVectorIndex uses it. | 1536 | Integer |
| **vectorIndexName** (common) | The name of the vector index that the consumer and the producer operations on vectors (putVectors, queryVectors, getVectors, deleteVectors) and on an index (createVectorIndex, deleteVectorIndex, describeVectorIndex) use. The CamelAwsS3VectorsVectorIndexName header replaces it for one message of the producer. The consumer requires it. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **consumerMetadataFilter** (consumer) | The metadata filter of the similarity search of the consumer, as a JSON object with the filter operators of S3 Vectors, such as \\{genre: \\{$eq: drama}}. Only the vectors whose metadata match the filter are consumed. |  | String |
| **consumerQueryVector** (consumer) | The query vector of the similarity search that the consumer runs at each poll, as numbers separated by commas, such as 0.1,0.2,0.3, as many as the dimension of the index. The consumer fails to start if a value is not a number. If not set, the polls consume nothing. |  | String |
| **delay** (consumer) | The time between two polls of the consumer, in milliseconds unless the timeUnit option sets another unit. | 500 | long |
| **deleteAfterRead** (consumer) | Whether the consumer deletes each consumed vector from the index after its exchange completes successfully. A vector whose exchange fails is not deleted, and a later poll consumes it again. If false, the consumer keeps the keys of the consumed vectors in memory and does not consume these vectors again until it is restarted. | false | boolean |
| **maxMessagesPerPoll** (consumer) | The maximum number of vectors that one poll of the consumer asks for: the similarity search returns at most the lower of topK and this value. A poll consumes fewer when some of them were consumed before. Set 0 or a negative value to use topK alone. | 10 | int |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 

The operation that the producer performs. The CamelAwsS3VectorsOperation header replaces this option. If neither is set, the producer fails.

Enum values:

-   putVectors
    
-   queryVectors
    
-   deleteVectors
    
-   getVectors
    
-   createVectorBucket
    
-   deleteVectorBucket
    
-   listVectorBuckets
    
-   describeVectorBucket
    
-   createVectorIndex
    
-   deleteVectorIndex
    
-   listVectorIndexes
    
-   describeVectorIndex
    





 |  | AWS2S3VectorsOperations |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **s3VectorsClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.s3vectors.S3VectorsClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | S3VectorsClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the S3 Vectors client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the S3 Vectors client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the S3 Vectors client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless s3VectorsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless s3VectorsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the S3 Vectors client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS S3 Vectors component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsS3VectorsOperation** (common) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#OPERATION) | 
The operation that the producer performs, instead of the operation option.

Enum values:

-   putVectors
    
-   queryVectors
    
-   deleteVectors
    
-   getVectors
    
-   createVectorBucket
    
-   deleteVectorBucket
    
-   listVectorBuckets
    
-   describeVectorBucket
    
-   createVectorIndex
    
-   deleteVectorIndex
    
-   listVectorIndexes
    
-   describeVectorIndex
    





 |  | AWS2S3VectorsOperations |
| **CamelAwsS3VectorsVectorBucketName** (producer) Constant: [`VECTOR_BUCKET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#VECTOR_BUCKET_NAME) | The name of the vector bucket to use for the current operation instead of the vector bucket of the endpoint. An input only: neither the producer nor the consumer sets it. |  | String |
| **CamelAwsS3VectorsVectorIndexName** (producer) Constant: [`VECTOR_INDEX_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#VECTOR_INDEX_NAME) | The name of the vector index to use for the current operation instead of the vectorIndexName option of the endpoint. An input only: neither the producer nor the consumer sets it. |  | String |
| **CamelAwsS3VectorsVectorId** (common) Constant: [`VECTOR_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#VECTOR_ID) | The key of a vector. putVectors puts the vector under this key (the exchange id when it is not set) and sets it to the key it used. getVectors and deleteVectors take their key, or a list of keys, from this header only when the message body holds no keys. The consumer sets it to the key of the consumed vector. |  | String or List |
| **CamelAwsS3VectorsVectorData** (producer) Constant: [`VECTOR_DATA`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#VECTOR_DATA) | The vector that putVectors puts, as a List of numbers, a float\[\] or a double\[\]. If not set, the message body holds the vector. |  | List or float\[\] |
| **CamelAwsS3VectorsVectorDimensions** (producer) Constant: [`VECTOR_DIMENSIONS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#VECTOR_DIMENSIONS) | The dimension of the index that createVectorIndex creates, instead of the vectorDimensions option. |  | Integer |
| **CamelAwsS3VectorsDataType** (producer) Constant: [`DATA_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#DATA_TYPE) | The data type of the vectors of the index that createVectorIndex creates, instead of the dataType option. S3 Vectors supports float32 only. |  | String |
| **CamelAwsS3VectorsVectorMetadata** (producer) Constant: [`VECTOR_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#VECTOR_METADATA) | The metadata that putVectors stores with the vector, as a Map. The values may be Strings, numbers, booleans or lists of these. |  | Map |
| **CamelAwsS3VectorsQueryVector** (producer) Constant: [`QUERY_VECTOR`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#QUERY_VECTOR) | The query vector of queryVectors, as a List of numbers, a float\[\] or a double\[\]. If not set, the message body holds the query vector. |  | List or float\[\] |
| **CamelAwsS3VectorsTopK** (producer) Constant: [`TOP_K`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#TOP_K) | The number of nearest vectors that queryVectors returns, instead of the topK option. |  | Integer |
| **CamelAwsS3VectorsDistanceMetric** (producer) Constant: [`DISTANCE_METRIC`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#DISTANCE_METRIC) | The distance metric of the index that createVectorIndex creates (cosine or euclidean), instead of the distanceMetric option. |  | String |
| **CamelAwsS3VectorsSimilarityThreshold** (producer) Constant: [`SIMILARITY_THRESHOLD`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#SIMILARITY_THRESHOLD) | **Deprecated** (deprecated) Never used: S3 Vectors has no similarity threshold. Deprecation note: S3 Vectors has no similarity threshold, the component never used this header. Filter the results on their CamelAwsS3VectorsDistance header instead. |  | Float |
| **CamelAwsS3VectorsMetadataFilter** (producer) Constant: [`METADATA_FILTER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#METADATA_FILTER) | The metadata filter of queryVectors, as a JSON object with the filter operators of S3 Vectors, such as $eq, $in or $and. Only the vectors whose metadata match the filter are returned. |  | String |
| **CamelAwsS3VectorsSimilarityScore** (consumer) Constant: [`SIMILARITY_SCORE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#SIMILARITY_SCORE) | **Deprecated** (deprecated) Never set: S3 Vectors returns a distance, see CamelAwsS3VectorsDistance. Deprecation note: S3 Vectors returns a distance, not a similarity score, and the component never set this header. Use the CamelAwsS3VectorsDistance header instead. |  | Float |
| **CamelAwsS3VectorsDistance** (consumer) Constant: [`DISTANCE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#DISTANCE) | The distance of the consumed vector from the query vector, computed with the distance metric of the index: the lower, the closer. |  | Float |
| **CamelAwsS3VectorsResultCount** (consumer) Constant: [`RESULT_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#RESULT_COUNT) | The number of vectors that queryVectors returned. |  | Integer |
| **CamelAwsS3VectorsIndexStatus** (consumer) Constant: [`INDEX_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#INDEX_STATUS) | **Deprecated** (deprecated) Never set: an S3 Vectors index has no status. Deprecation note: An S3 Vectors index has no status, and the component never set this header. |  | String |
| **CamelAwsS3VectorsVectorBucketArn** (consumer) Constant: [`VECTOR_BUCKET_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#VECTOR_BUCKET_ARN) | The ARN of the vector bucket that createVectorBucket created. |  | String |
| **CamelAwsS3VectorsNextToken** (producer) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#NEXT_TOKEN) | The pagination token of listVectorBuckets, listVectorIndexes and queryVectors. Set it to the value a previous call returned, to get the next page. The producer sets it after the operation to the token of the next page, and removes it when the page is the last one. |  | String |
| **CamelAwsS3VectorsMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#MAX_RESULTS) | The maximum number of entries that one listVectorBuckets or listVectorIndexes call returns. queryVectors uses the topK option or the CamelAwsS3VectorsTopK header instead. |  | Integer |
| **CamelAwsS3VectorsIsTruncated** (producer) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3-vectors/latest/org/apache/camel/component/aws2/s3vectors/AWS2S3VectorsConstants.html#IS_TRUNCATED) | Whether the answer of listVectorBuckets, listVectorIndexes or queryVectors was truncated, so that more pages follow. The producer sets it after the operation. |  | Boolean |

## Message Body

The message body at each side of the AWS S3 Vectors component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`software.amazon.awssdk.services.s3vectors.model.QueryOutputVector`) | One message per vector that the similarity search of consumerQueryVector finds and that was not sent before, as a QueryOutputVector of the AWS SDK with its key, its metadata and its distance, the key also in the CamelAwsS3VectorsVectorId header and the distance in the CamelAwsS3VectorsDistance header. |
| **Producer input** | `any` | The vector of putVectors and queryVectors, unless the CamelAwsS3VectorsVectorData or CamelAwsS3VectorsQueryVector header has it: one vector as a List of numbers, a float\[\] or a double\[\]. Text such as a JSON array fails, so unmarshal it first. The keys of getVectors and deleteVectors: a String, a String\[\] or a List of Strings. When the body holds no keys, they come from the CamelAwsS3VectorsVectorId header. The other operations do not use the body. |
| **Producer output** | `pojo` | 
The response of the AWS SDK for the operation, such as the PutVectorsResponse of putVectors, with the key of the vector in the CamelAwsS3VectorsVectorId header. A List for queryVectors, getVectors, listVectorBuckets and listVectorIndexes, the last two the first page only. The vectors of queryVectors hold their keys, their metadata and their distance, and the vectors of getVectors their keys, their data and their metadata.

-   With `operation=queryVectors`: `list` (`java.util.List<software.amazon.awssdk.services.s3vectors.model.QueryOutputVector>`)
    
-   With `operation=getVectors`: `list` (`java.util.List<software.amazon.awssdk.services.s3vectors.model.GetOutputVector>`)
    
-   With `operation=listVectorBuckets`: `list` (`java.util.List<software.amazon.awssdk.services.s3vectors.model.VectorBucketSummary>`)
    
-   With `operation=listVectorIndexes`: `list` (`java.util.List<software.amazon.awssdk.services.s3vectors.model.IndexSummary>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).