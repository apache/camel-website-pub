# AWS DynamoDB Streams

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get a message for each item that is added, changed or deleted in a table of Amazon DynamoDB.

-   **Category**: Cloud, Messaging
-   **Use it as**: Consumer only (`from`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-ddb.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-ddb.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws dynamodb` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-ddb</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-ddb-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-ddb</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-ddb` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (38) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

## Example

This route logs each change in the table `orders`:

**Java**

```java
from("aws2-ddbstream:orders")
    .log("${header.CamelAwsDdbStreamEventName} ${body.dynamodb.keys[id].s}");
```

**XML**

```xml
<route>
  <from uri="aws2-ddbstream:orders"/>
  <log message="${header.CamelAwsDdbStreamEventName} ${body.dynamodb.keys[id].s}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-ddbstream:orders
      steps:
        - log:
            message: "${header.CamelAwsDdbStreamEventName} ${body.dynamodb.keys[id].s}"
```

It logs `INSERT 1001` for a new item, `MODIFY 1001` when the item has changed, and `REMOVE 1001` when it is deleted.

The table needs a _stream_. Turn it on once, and say what the messages have inside. With `NEW_AND_OLD_IMAGES`, it is the whole item, before and after the change:

```bash
aws dynamodb update-table --table-name orders \
  --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES
```

Without a stream, each poll fails with `There is no stream associated with table configured`.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-ddbstream.use-default-credentials-provider = true
camel.component.aws2-ddbstream.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `dynamodb:ListStreams`, `dynamodb:DescribeStream`, `dynamodb:GetShardIterator` and `dynamodb:GetRecords`.

## What You Get

The body is a [`Record`](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/dynamodb/model/Record.html) of the AWS library:

 
| In your route | What it is |
| --- | --- |
| `${header.CamelAwsDdbStreamEventName}` | `INSERT`, `MODIFY` or `REMOVE` |
| `${body.dynamodb.keys[id].s}` | The key of the item, here with the name `id` |
| `${body.dynamodb?.newImage[total].n}` | A value after the change. There is none after a `REMOVE` |
| `${body.dynamodb?.oldImage[total].n}` | The value before the change. There is none for an `INSERT` |

Write `.s` for a text, `.n` for a number, and `.bool` for yes or no. The question mark is for a value that is not there: without it, the route fails then.

To send the change on as JSON, turn it into a text first:

**Java**

```java
from("aws2-ddbstream:orders")
    .transformDataType("aws2-ddb:application-x-struct")
    .to("kafka:changes");
```

**XML**

```xml
<route>
  <from uri="aws2-ddbstream:orders"/>
  <transformDataType toType="aws2-ddb:application-x-struct"/>
  <to uri="kafka:changes"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-ddbstream:orders
      steps:
        - transformDataType:
            toType: aws2-ddb:application-x-struct
        - to:
            uri: kafka:changes
```

## Do Not Miss a Change

> **Warning**
> Camel keeps the place in the stream only in memory. By default, the route starts with the changes that come from now on. **What changed while your application was down is lost for it.**

DynamoDB keeps the changes for 24 hours. With `streamIteratorType=FROM_START`, the route gets all of them again at each start. Then it can get a change twice, so use an [Idempotent Consumer](eips/idempotentConsumer-eip.md) with the header `CamelAwsDdbStreamEventId`, and a repository that survives a restart.

-   **When AWS does not answer for a while**, and your application runs on, Camel goes on where it was, if this is within the 24 hours.
    
-   **When your route fails** for a change, Camel logs the error and goes on with the next one. So handle the error in the route, such as with a [Dead Letter Channel](eips/dead-letter-channel.md).
    
-   **When you run the application twice**, both get all changes.
    

When you cannot live with this, let AWS Lambda read the stream and send the changes to a queue, and read them with [SQS](aws2-sqs-component.md).

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws dynamodb --background
```

Tell Camel to use it:

```properties
camel.component.aws2-ddbstream.access-key = accesskey
camel.component.aws2-ddbstream.secret-key = secretkey
camel.component.aws2-ddbstream.region = us-east-1
camel.component.aws2-ddbstream.override-endpoint = true
camel.component.aws2-ddbstream.uri-endpoint-override = http://localhost:4566
```

Use the [DynamoDB](aws2-ddb-component.md) component to write to the table.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS DynamoDB Streams endpoint is configured using URI syntax:

```
aws2-ddbstream:tableName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **tableName** (consumer) | **Required** The name of the DynamoDB table whose stream the consumer reads. DynamoDB Streams must be enabled on the table: the consumer reads the first stream that ListStreams returns for it, and the polls fail if there is none. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **maxResultsPerRequest** (consumer) | The maximum number of records that a poll reads. A poll sends a GetRecords request to each shard that it reads, with this number divided by the number of those shards as its Limit, and at least 1. DynamoDB Streams rejects a Limit above 1000. |  | int |
| **overrideEndpoint** (consumer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **region** (consumer) | 
The AWS region of Amazon DynamoDB Streams, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used.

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
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **streamIteratorType** (consumer) | 

Where the consumer starts to read the stream when it starts. FROM\_LATEST reads only the records that are added after the start (the LATEST shard iterator on the open shards). FROM\_START reads from the oldest record that the stream keeps, of the last 24 hours (the TRIM\_HORIZON shard iterator on the oldest shards), which can take a while to catch up. The consumer keeps its position in memory only, so it starts again at this position after a restart.

Enum values:

-   FROM\_LATEST
    
-   FROM\_START
    





 | FROM\_LATEST | StreamIteratorType |
| **uriEndpointOverride** (consumer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **amazonDynamoDbStreamsClient** (consumer (advanced)) | **Autowired** To use a custom software.amazon.awssdk.services.dynamodb.streams.DynamoDbStreamsClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | DynamoDbStreamsClient |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon DynamoDB Streams connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon DynamoDB Streams connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon DynamoDB Streams uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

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
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonDynamoDbStreamsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonDynamoDbStreamsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon DynamoDB Streams trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-ddbstream.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **configuration** (consumer) | The component configuration. |  | Ddb2StreamConfiguration |
| **maxResultsPerRequest** (consumer) | The maximum number of records that a poll reads. A poll sends a GetRecords request to each shard that it reads, with this number divided by the number of those shards as its Limit, and at least 1. DynamoDB Streams rejects a Limit above 1000. |  | int |
| **overrideEndpoint** (consumer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **region** (consumer) | 
The AWS region of Amazon DynamoDB Streams, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used.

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
| **streamIteratorType** (consumer) | 

Where the consumer starts to read the stream when it starts. FROM\_LATEST reads only the records that are added after the start (the LATEST shard iterator on the open shards). FROM\_START reads from the oldest record that the stream keeps, of the last 24 hours (the TRIM\_HORIZON shard iterator on the oldest shards), which can take a while to catch up. The consumer keeps its position in memory only, so it starts again at this position after a restart.

Enum values:

-   FROM\_LATEST
    
-   FROM\_START
    





 | FROM\_LATEST | StreamIteratorType |
| **uriEndpointOverride** (consumer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **amazonDynamoDbStreamsClient** (consumer (advanced)) | **Autowired** To use a custom software.amazon.awssdk.services.dynamodb.streams.DynamoDbStreamsClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | DynamoDbStreamsClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon DynamoDB Streams connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon DynamoDB Streams connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon DynamoDB Streams uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonDynamoDbStreamsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonDynamoDbStreamsClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon DynamoDB Streams trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS DynamoDB Streams component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsDdbStreamEventSource** (consumer) Constant: [`EVENT_SOURCE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddbstream/Ddb2StreamConstants.html#EVENT_SOURCE) | The Amazon Web Services service from which the stream record originated. For DynamoDB Streams, this is aws:dynamodb. |  | String |
| **CamelAwsDdbStreamEventId** (consumer) Constant: [`EVENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddbstream/Ddb2StreamConstants.html#EVENT_ID) | A globally unique identifier for the event that was recorded in this stream record. |  | String |
| **CamelAwsDdbStreamEventName** (consumer) Constant: [`EVENT_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddbstream/Ddb2StreamConstants.html#EVENT_NAME) | The type of data modification that was performed on the DynamoDB table (INSERT, MODIFY, REMOVE). |  | String |
| **CamelAwsDdbStreamSequenceNumber** (consumer) Constant: [`SEQUENCE_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddbstream/Ddb2StreamConstants.html#SEQUENCE_NUMBER) | The sequence number of the stream record. |  | String |
| **CamelAwsDdbStreamApproximateCreationDateTime** (consumer) Constant: [`APPROXIMATE_CREATION_DATE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddbstream/Ddb2StreamConstants.html#APPROXIMATE_CREATION_DATE_TIME) | The approximate date and time when the stream record was created. |  | Instant |
| **CamelAwsDdbStreamSizeBytes** (consumer) Constant: [`SIZE_BYTES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-ddb/latest/org/apache/camel/component/aws2/ddbstream/Ddb2StreamConstants.html#SIZE_BYTES) | The size of the stream record, in bytes. |  | Long |

## Message Body

The message body at each side of the AWS DynamoDB Streams component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`software.amazon.awssdk.services.dynamodb.model.Record`) | The change record of the stream, one message per record, with the event name (INSERT, MODIFY or REMOVE) in a header. The keys and the images of the item are maps of AttributeValue in body.dynamodb(). A Record is not a JavaBean, so Jackson cannot marshal it. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).