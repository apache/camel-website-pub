# AWS Simple Queue Service (SQS)

The AWS2 SQS component supports sending and receiving messages to [Amazon’s SQS](https://aws.amazon.com/sqs) service.

Prerequisites

You must have a valid Amazon Web Services developer account, and be signed up to use Amazon SQS. More information is available at [Amazon SQS](https://aws.amazon.com/sqs).

-   **Category**: Cloud, Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 3.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-sqs.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-sqs.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken), [`queueOwnerAWSAccountId`](#_endpoint_query_option_queueOwnerAWSAccountId)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws sqs` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-sqs</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-sqs-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-sqs</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-sqs` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
aws2-sqs://queueNameOrArn[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (70) | [Component Options](#_generated_component) (52) | [Message Headers](#_generated_headers) (15) | [Message Body](#_generated_body)

The endpoint creates the queue only when the `autoCreateQueue` option is true.

Required SQS component options

You have to provide the amazonSQSClient in the Registry or your accessKey and secretKey to access the [Amazon’s SQS](https://aws.amazon.com/sqs).

## Usage

### Batch Consumer

This component implements the Batch Consumer.

This allows you, for instance, to know how many messages exist in this batch and for instance, let the Aggregator aggregate this number of messages.

Each poll receives up to `maxMessagesPerPoll` messages, 10 by default, which is the most that SQS returns to one receive request. With a higher value, each poll sends several receive requests of at most 10 messages, up to `concurrentRequestLimit` of them at the same time. With 0 or a negative value, each poll receives one message.

Without long polling, SQS answers a receive request from a sample of its servers, so it often returns fewer messages than asked for, or none, while more are in the queue. Set `waitTimeSeconds` (up to 20 seconds), or give the queue a `ReceiveMessageWaitTimeSeconds` attribute above 0, so that a receive request waits for messages.

The messages of a poll are routed one after the other, and the visibility timeout of each one runs from its receive. If the route is slow, the last messages of a poll can become visible again before their turn comes, and SQS then delivers them a second time. Enable `extendMessageVisibility` together with `visibilityTimeout`, which keeps every message of the poll invisible until it is processed, or use a visibility timeout that covers the processing of a whole poll.

With `extendMessageVisibility`, the visibility of a message is extended when 80% of its visibility timeout has passed, by a task that runs every half of the visibility timeout, in whole seconds. A `visibilityTimeout` below 2 seconds is rejected when the endpoint is created, as the extension would always come too late, and a value below 10 seconds is logged as a warning when the consumer starts, as it leaves only 1 to 2 seconds for the extension. Use a `visibilityTimeout` of 10 seconds or more.

With a FIFO queue, a poll can receive several messages of the same message group. A message that fails is not deleted, but the next messages of its group in the same poll are still routed and deleted, so the failed message is delivered again after them. Set `maxMessagesPerPoll=1` if the messages of a group must keep their order when one of them fails.

### Message headers and SQS message attributes

The producer sends the headers of the message as SQS message attributes. Exchange properties are not sent.

-   It leaves out the headers that the `headerFilterStrategy` filters: by default, the names that start with `Camel` or `camel`, and `breadcrumbId`. Set a custom `headerFilterStrategy` to choose which headers are sent.
    
-   It sends only values of type `String` (when not empty), `Number`, `Boolean`, `byte[]` and `ByteBuffer`. Headers of other types are skipped without a log.
    
-   SQS accepts at most 10 message attributes per message. The producer sends 10 headers, and `messageHeaderExceededLimit` (default `WARN`) decides what happens to the other ones: `WARN`, `WARN_ONCE`, `IGNORE` or `FAIL`.
    

The consumer gets message attributes only when it asks for them: set `messageAttributeNames` to `All`, or to the names of the attributes. Each received message attribute becomes a header of the same name, and all of them are in the `CamelAwsSqsMessageAttributes` header. The system attributes asked for with `attributeNames` (such as `SentTimestamp`) also become headers of their own name, and are in the `CamelAwsSqsAttributes` header.

A route that receives from one queue and sends to another one therefore sends these headers on as message attributes. Remove them (for example with the `removeHeaders` EIP) when the next queue must not get them, or when they would exceed the 10 message attributes.

### Static credentials, Default Credential Provider and Profile Credentials Provider

You have the possibility of avoiding the usage of explicit static credentials by specifying the useDefaultCredentialsProvider option and set it to true.

The order of evaluation for Default Credentials Provider is the following:

-   Java system properties - `aws.accessKeyId` and `aws.secretAccessKey`.
    
-   Environment variables - `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.
    
-   Web Identity Token from AWS STS.
    
-   The shared credentials and config files.
    
-   Amazon ECS container credentials - loaded from the Amazon ECS if the environment variable `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` is set.
    
-   Amazon EC2 Instance profile credentials.
    

You have also the possibility of using Profile Credentials Provider, by specifying the useProfileCredentialsProvider option to true and profileCredentialsName to the profile name.

Only one of static, default and profile credentials could be used at the same time.

For temporary credentials, such as those of an assumed IAM role, set `useSessionCredentials=true` together with the `accessKey`, `secretKey` and `sessionToken` options. Creating the client fails when one of the three is missing.

For more information about this you can look at [AWS credentials documentation](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)

### Using LocalStack or another SQS-compatible server

To send the requests to a local emulator, such as LocalStack, or to another server with the SQS API, set `overrideEndpoint=true` and the URL of the server in `uriEndpointOverride`. Set `region` too, as the AWS SDK signs the requests for a region. The endpoint then looks up the URL of the queue on that server, or creates the queue when `autoCreateQueue=true`.

Put the keys in `RAW()`, so that characters such as `+` or `/` in the secret key are not changed in the URI.

**Java**

```java
from("aws2-sqs://orders?overrideEndpoint=true&uriEndpointOverride=http://localhost:4566&region=us-east-1"
     + "&accessKey=RAW(xxx)&secretKey=RAW(xxx)")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="aws2-sqs://orders?overrideEndpoint=true&amp;uriEndpointOverride=http://localhost:4566&amp;region=us-east-1&amp;accessKey=RAW(xxx)&amp;secretKey=RAW(xxx)"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-sqs://orders
      parameters:
        overrideEndpoint: true
        uriEndpointOverride: http://localhost:4566
        region: us-east-1
        accessKey: RAW(xxx)
        secretKey: RAW(xxx)
      steps:
        - log:
            message: "${body}"
```

### JSON data type transformer

The `aws2-sqs:application-json` data type transformer converts AWS SQS response payloads to JSON strings. It accepts:

-   An AWS SDK v2 response or model object, such as `SendMessageResponse`, `SendMessageBatchResponse`, `DeleteMessageResponse`, `ListQueuesResponse`, `PurgeQueueResponse`, `DeleteQueueResponse` or a `Message` — serializes it to JSON with the AWS member names of its fields.
    
-   A `List` of AWS SDK v2 model objects — serializes it to a JSON array.
    
-   A `String`, `byte[]` or stream body — passes through unchanged. The consumer sets the body of each message to its `body()` string, and the default send operation leaves the body as the message text.
    
-   Other body types pass through unchanged without setting a `Content-Type` header.
    

The transformer sets the `Content-Type` header to `application/json` when it converts a body. It does not set or remove the header when the body passes through.

The JSON keys are the AWS member names of the SDK model fields (`MessageId`, `Body`, `MD5OfMessageBody`, …​), the names of the AWS API and CLI output, not the Java field names. Fields without a value are omitted, including the lists and maps that the SDK leaves unset; a list or map that is set to an empty value is written as `[]` or `{}`. Binary values (`SdkBytes`) are written as Base64 strings and enum members as their AWS string value (for example `running` or `STANDARD_IA`). The SDK transport metadata (`sdkHttpResponse`, `responseMetadata`) is not a modeled field and is left out.

Note that the default send operation sets the response fields as headers (`CamelAwsSqsMessageId`, `CamelAwsSqsMD5OfBody`, `CamelAwsSqsSequenceNumber`) and leaves the body unchanged; `sendBatchMessage` sets the body to `SendMessageBatchResponse`, and `deleteMessage`, `listQueues`, `purgeQueue` and `deleteQueue` set their response objects as body.

```yaml
- route:
    from:
      uri: direct:listQueues
      steps:
        - to:
            uri: aws2-sqs://myQueue
            parameters:
              operation: listQueues
        - transformDataType:
            toType: aws2-sqs:application-json
        - log:
            message: "JSON result: ${body}"
```

## Examples

### Advanced AmazonSQS configuration

If your Camel Application is running behind a firewall or if you need to have more control over the SqsClient instance configuration, you can create your own instance, and configure Camel to use your instance by the bean id.

In the example below, we use _myClient_ as the bean id:

_Java-only: programmatic `SqsClient` creation and registry binding_

```java
// create my own instance of SqsClient
SqsClient sqs = ...

// register the client into Camel registry
camelContext.getRegistry().bind("myClient", sqs);

// refer to the custom client via myClient as the bean id
from("aws2-sqs://MyQueue?amazonSQSClient=#myClient&delay=5000&maxMessagesPerPoll=5")
.to("mock:result");
```

### DelayQueue VS Delay for Single message

When the option delayQueue is set to true, the SQS Queue will be a DelayQueue with the DelaySeconds option as delay. For more information about DelayQueue you can read the [AWS SQS documentation](https://docs.aws.amazon.com/en_us/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-delay-queues.html). One important information to take into account is the following:

-   For standard queues, the per-queue delay setting is not retroactively—changing the setting doesn’t affect the delay of messages already in the queue.
    
-   For FIFO queues, the per-queue delay setting is retroactively—changing the setting affects the delay of messages already in the queue.
    

as stated in the official documentation. If you want to specify a delay on single messages, you can ignore the delayQueue option, while you can set this option to true if you need to add a fixed delay to all messages enqueued.

### Server Side Encryption

There is a set of Server Side Encryption attributes for a queue. The related option are: `serverSideEncryptionEnabled`, `kmsMasterKeyId` and `kmsDataKeyReusePeriodSeconds`. The SSE is disabled by default. You need to explicitly set the option to true and set the related parameters as queue attributes.

### JMS-style Selectors

SQS does not allow selectors, but you can effectively achieve this by using the Camel Filter EIP and setting an appropriate `visibilityTimeout`. When SQS dispatches a message, it will wait up to the visibility timeout before it tries to dispatch the message to a different consumer unless a DeleteMessage is received. By default, Camel will always send the DeleteMessage at the end of the route, unless the route ended in failure. To achieve appropriate filtering and not send the DeleteMessage even on successful completion of the route, use a Filter:

**Java**

```java
from("aws2-sqs://MyQueue?amazonSQSClient=#client&defaultVisibilityTimeout=5&deleteIfFiltered=true&deleteAfterRead=false")
.filter(simple("${header.login} == true"))
  .setProperty("CamelAwsSqsDeleteFiltered", constant(true))
  .to("mock:filter");
```

**XML**

```xml
<route>
  <from uri="aws2-sqs://MyQueue?amazonSQSClient=#client&amp;defaultVisibilityTimeout=5&amp;deleteIfFiltered=true&amp;deleteAfterRead=false"/>
  <filter>
    <simple>${header.login} == true</simple>
    <setProperty name="CamelAwsSqsDeleteFiltered">
      <constant>true</constant>
    </setProperty>
    <to uri="mock:filter"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-sqs://MyQueue
      parameters:
        amazonSQSClient: "#client"
        defaultVisibilityTimeout: 5
        deleteIfFiltered: true
        deleteAfterRead: false
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.login} == true"
            steps:
              - setProperty:
                  name: CamelAwsSqsDeleteFiltered
                  expression:
                    constant:
                      expression: "true"
              - to:
                  uri: mock:filter
```

> **Tip**
> In Java code, you can use the constant `Sqs2Constants.SQS_DELETE_FILTERED` for the property name.

In the above code, if an exchange doesn’t have an appropriate header, it will not make it through the filter AND also not be deleted from the SQS queue. After 5 seconds, the visibility timeout of the queue, the message will become visible to other consumers.

Note we must set the property `CamelAwsSqsDeleteFiltered` to `true` to instruct Camel to send the DeleteMessage, if being filtered.

### Available Producer Operations

-   single message (default)
    
-   sendBatchMessage
    
-   deleteMessage
    
-   listQueues
    
-   purgeQueue
    
-   deleteQueue
    

### Send Message

**Java**

```java
from("direct:start")
    .setBody(constant("Camel rocks!"))
    .to("aws2-sqs://camel-1?accessKey=RAW(xxx)&secretKey=RAW(xxx)&region=eu-west-1");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setBody>
    <constant>Camel rocks!</constant>
  </setBody>
  <to uri="aws2-sqs://camel-1?accessKey=RAW(xxx)&amp;secretKey=RAW(xxx)&amp;region=eu-west-1"/>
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
                expression: "Camel rocks!"
        - to:
            uri: aws2-sqs://camel-1
            parameters:
              accessKey: RAW(xxx)
              secretKey: RAW(xxx)
              region: eu-west-1
```

### Send Batch Message

You can set a `SendMessageBatchRequest`, an `Iterable`, or a `String` that the `batchSeparator` option splits into the messages. A body of bytes or a stream is read as a `String` and split in the same way.

_Java-only: requires constructing a `List` body programmatically for batch messages_

```java
from("direct:start")
  .setHeader("CamelAwsSqsOperation", constant("sendBatchMessage"))
  .process(exchange -> {
      List<String> c = new ArrayList<>();
      c.add("team1");
      c.add("team2");
      c.add("team3");
      c.add("team4");
      exchange.getIn().setBody(c);
  })
  .to("aws2-sqs://camel-1?accessKey=RAW(xxx)&secretKey=RAW(xxx)&region=eu-west-1");
```

An element of the `Iterable` that is not a `String` is converted to a `String`.

SQS accepts at most 10 entries in a request, so a batch of more than 10 entries (from an `Iterable` or a `String` split with the `batchSeparator` option) is sent in requests of 10.

A `SendMessageBatchRequest` body is sent as it is, in one request: the producer only fills in the queue URL of the endpoint when the request has none. It does not split it into requests of 10, and it does not apply the delay and FIFO options of the endpoint to its entries. Any other body fails the exchange with an `InvalidPayloadException`.

As result, you’ll get an exchange containing one `SendMessageBatchResponse` instance with the successful and the failed entries of all the requests, that you can examine to check what messages were successful and what not. The `CamelAwsSqsSuccessfulMessageCount` and `CamelAwsSqsFailedMessageCount` headers hold the number of successful and failed entries. The id set on each message of the batch will be a Random UUID.

### Delete single Message

Use deleteMessage operation to delete a single message. You’ll need to set a receipt handle header for the message you want to delete.

**Java**

```java
from("direct:start")
    .setHeader("CamelAwsSqsOperation", constant("deleteMessage"))
    .setHeader("CamelAwsSqsReceiptHandle", constant("123456"))
    .to("aws2-sqs://camel-1?accessKey=RAW(xxx)&secretKey=RAW(xxx)&region=eu-west-1");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <setHeader name="CamelAwsSqsOperation">
        <constant>deleteMessage</constant>
    </setHeader>
    <setHeader name="CamelAwsSqsReceiptHandle">
        <constant>123456</constant>
    </setHeader>
    <to uri="aws2-sqs://camel-1?accessKey=RAW(xxx)&amp;secretKey=RAW(xxx)&amp;region=eu-west-1"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelAwsSqsOperation
            expression:
              constant:
                expression: deleteMessage
        - setHeader:
            name: CamelAwsSqsReceiptHandle
            expression:
              constant:
                expression: "123456"
        - to:
            uri: aws2-sqs://camel-1
            parameters:
              accessKey: RAW(xxx)
              secretKey: RAW(xxx)
              region: eu-west-1
```

As result, you’ll get an exchange containing a `DeleteMessageResponse` instance, that you can use to check if the message was deleted or not.

### List Queues

Use listQueues operation to list queues.

**Java**

```java
from("direct:start")
    .setHeader("CamelAwsSqsOperation", constant("listQueues"))
    .to("aws2-sqs://camel-1?accessKey=RAW(xxx)&secretKey=RAW(xxx)&region=eu-west-1");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <setHeader name="CamelAwsSqsOperation">
        <constant>listQueues</constant>
    </setHeader>
    <to uri="aws2-sqs://camel-1?accessKey=RAW(xxx)&amp;secretKey=RAW(xxx)&amp;region=eu-west-1"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelAwsSqsOperation
            expression:
              constant:
                expression: listQueues
        - to:
            uri: aws2-sqs://camel-1
            parameters:
              accessKey: RAW(xxx)
              secretKey: RAW(xxx)
              region: eu-west-1
```

As result, you’ll get an exchange containing a `ListQueuesResponse` instance, that you can examine to check the actual queues.

### Purge Queue

Use purgeQueue operation to purge queue.

**Java**

```java
from("direct:start")
    .setHeader("CamelAwsSqsOperation", constant("purgeQueue"))
    .to("aws2-sqs://camel-1?accessKey=RAW(xxx)&secretKey=RAW(xxx)&region=eu-west-1");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <setHeader name="CamelAwsSqsOperation">
        <constant>purgeQueue</constant>
    </setHeader>
    <to uri="aws2-sqs://camel-1?accessKey=RAW(xxx)&amp;secretKey=RAW(xxx)&amp;region=eu-west-1"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelAwsSqsOperation
            expression:
              constant:
                expression: purgeQueue
        - to:
            uri: aws2-sqs://camel-1
            parameters:
              accessKey: RAW(xxx)
              secretKey: RAW(xxx)
              region: eu-west-1
```

As result you’ll get an exchange containing a `PurgeQueueResponse` instance.

### Queue Auto-creation

With the option `autoCreateQueue` users are able to avoid the autocreation of an SQS Queue in case it doesn’t exist. The default for this option is `false`. If set to _false_, any operation on a non-existent queue in AWS won’t be successful and an error will be returned.

### Send Batch Message and Message Deduplication Strategy

In case you’re using a SendBatchMessage Operation, you can set two different kinds of Message Deduplication Strategy: - useExchangeId - useContentBasedDeduplication

The first one will use a ExchangeIdMessageDeduplicationIdStrategy, that will use the Exchange ID as parameter The other one will use a NullMessageDeduplicationIdStrategy, that will use the body as a deduplication element.

With `useExchangeId`, each message of a send batch message operation gets the Exchange ID followed by `-` and its position in the batch, so that the messages of one batch are not duplicates of each other. With `useContentBasedDeduplication`, the queue must have the `content based deduplication` option enabled.

### Producer health check

When producer health checks are enabled with `camel.health.producersEnabled=true` (they are disabled by default, see [Health Check](../../manual/health-check.md)), each `aws2-sqs` producer has a health check with the id `producer:aws2-sqs-<endpoint id>`. It reads the `QueueArn` attribute of the queue that the producer sends to, with `GetQueueAttributes`, which checks the credentials, the connection to Amazon SQS and that the queue exists. The check is DOWN on any SQS service error, and when the queue is not found (for example when it does not exist and `autoCreateQueue` is `false`).

The `listQueues` and `deleteQueue` operations do not need the queue of the endpoint to exist: `listQueues` works on the account, and the queue is gone once `deleteQueue` has run. When the `operation` option of the endpoint is one of them, the check calls `ListQueues` with `MaxResults` 1 instead, which checks the credentials and the connection only, and needs the `sqs:ListQueues` permission. The check goes by the `operation` option of the endpoint, as it cannot know the operation that a message selects with the `CamelAwsSqsOperation` header: a route that only lists queues through the header should set `operation=listQueues` on the endpoint as well.

`GetQueueAttributes` needs the `sqs:GetQueueAttributes` permission on the queue, which `sqs:SendMessage` does not imply. With a policy that grants only the sending actions, the check is DOWN with an `AccessDenied` error although the route sends messages. Either grant `sqs:GetQueueAttributes` as well, or disable the check on the component, for example with `camel.component.aws2-sqs.healthCheckProducerEnabled=false`.

### FIFO queues and the message group id

A queue whose name ends with `.fifo` is a FIFO queue, and every message sent to it needs a message group id. The producer fails with `messageGroupIdStrategy must be set for FIFO queues` when `messageGroupIdStrategy` is not set. It takes one of these values:

-   `useConstant`: all messages are in one group, `CamelSingleMessageGroup`, so SQS delivers them strictly in order.
    
-   `useExchangeId`: the ID of the exchange, so each message is a group of its own, and there is no ordering between messages.
    
-   `usePropertyValue`: the value of the exchange property `CamelAwsMessageGroupId`, for example an order id, so the messages of one order keep their order.
    

The `messageDeduplicationIdStrategy` (see above) applies to FIFO queues too.

**Java**

```java
from("direct:start")
    .setProperty("CamelAwsMessageGroupId", simple("${header.orderId}"))
    .to("aws2-sqs://orders.fifo?messageGroupIdStrategy=usePropertyValue");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setProperty name="CamelAwsMessageGroupId">
    <simple>${header.orderId}</simple>
  </setProperty>
  <to uri="aws2-sqs://orders.fifo?messageGroupIdStrategy=usePropertyValue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setProperty:
            name: CamelAwsMessageGroupId
            expression:
              simple:
                expression: "${header.orderId}"
        - to:
            uri: aws2-sqs://orders.fifo
            parameters:
              messageGroupIdStrategy: usePropertyValue
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Simple Queue Service (SQS) endpoint is configured using URI syntax:

```
aws2-sqs:queueNameOrArn
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **queueNameOrArn** (common) | **Required** The name of the queue, or its ARN in the form arn:aws:sqs:region:account:name, which also sets the region and queueOwnerAWSAccountId options. For a name, the endpoint looks up the URL of the queue when it starts, unless queueUrl is set, and creates the queue if autoCreateQueue is true and none exists. A queue whose name ends with .fifo is a FIFO queue. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **amazonAWSHost** (common) | The domain of Amazon SQS, to which the endpoint adds sqs and the region, as in sqs.eu-west-1.amazonaws.com, to build the queue URL when the region and queueOwnerAWSAccountId options are set. Any other value is a complete host name, for example of an SQS compatible server: the client then sends its requests to it, with the protocol of the protocol option, unless overrideEndpoint is true, and the queue URL is built with it. | amazonaws.com | String |
| **autoCreateQueue** (common) | Whether the endpoint creates the queue when it starts and finds no queue with this name, with the queue attributes of the options of the queue group; a name that ends with .fifo creates a FIFO queue. The consumer also creates it when a receive request finds that it does not exist, and tries again 30 seconds later if it was deleted recently. The endpoint does not look for the queue at start when queueUrl is set, or when region and queueOwnerAWSAccountId are set, so it does not create it then. | false | boolean |
| **headerFilterStrategy** (common) | To use a custom HeaderFilterStrategy to choose which headers the producer sends as message attributes, and which received message attributes the consumer sets as headers. The default skips the names that start with Camel or camel, and the breadcrumbId header when sending. The producer sends a header only if its value is a non-empty String, a Number, Boolean, Date, byte\[\] or ByteBuffer. |  | HeaderFilterStrategy |
| **overrideEndpoint** (common) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **protocol** (common) | The protocol, http or https, of the URLs that the endpoint builds from the amazonAWSHost option: the queue URL when region and queueOwnerAWSAccountId are set, and the endpoint of the client when amazonAWSHost is not amazonaws.com and overrideEndpoint is false. | https | String |
| **queueOwnerAWSAccountId** (common) | The ID of the AWS account that owns the queue, to use a queue of another account. When the region option is set too, the endpoint builds the queue URL from both without calling Amazon SQS; otherwise it looks the URL up with GetQueueUrl for this account. A queue ARN in the path sets this option. |  | String |
| **region** (common) | 
The AWS region of Amazon SQS, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used. When the queue is given as an ARN, its region replaces the region of the component, and this option on the endpoint replaces both.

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
| **uriEndpointOverride** (common) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **attributeNames** (consumer) | The comma separated names of the message system attributes that each receive request asks for, as Amazon SQS spells them, such as SentTimestamp, ApproximateReceiveCount, MessageGroupId or All. The consumer logs and skips an unknown name. Each received attribute is set as a header of its own name and in the CamelAwsSqsAttributes header. |  | String |
| **concurrentConsumers** (consumer) | The number of threads that poll the queue at the same time, each one with its own receive requests, to increase the throughput. It applies only to the default scheduler of the consumer. | 1 | int |
| **concurrentRequestLimit** (consumer) | The maximum number of receive requests that the consumer runs at the same time, when maxMessagesPerPoll is above 10 and a poll is split into requests of at most 10 messages. The other requests of the poll wait for one of them to finish. A value below 1 is used as 1. | 50 | int |
| **defaultVisibilityTimeout** (consumer) | The VisibilityTimeout attribute of the queue in seconds, 0 to 43,200 (12 hours), which applies to every receive request that does not set its own, see visibilityTimeout. The endpoint sets it when it starts, on a queue it creates and on an existing queue, also for a producer. |  | Integer |
| **deleteAfterRead** (consumer) | Whether the consumer deletes the message from the queue when its exchange completes successfully. A message whose exchange fails is not deleted, and Amazon SQS delivers it again when its visibility timeout runs out. When false, see deleteIfFiltered. | true | boolean |
| **deleteIfFiltered** (consumer) | Whether the consumer deletes the message when its exchange completes successfully with the exchange property CamelAwsSqsDeleteFiltered set to true, for example by a Filter EIP that lets the message through. It applies only when deleteAfterRead is false, as the consumer otherwise deletes every message that completes successfully. | true | boolean |
| **extendMessageVisibility** (consumer) | Whether a background task keeps the messages of a poll hidden until their exchange completes or fails, for a route that takes longer than the visibility timeout. Every half of visibilityTimeout, in whole seconds, the task calls ChangeMessageVisibilityBatch for the messages that have used 80% of their visibility timeout, and sets it to visibilityTimeout again. It requires a visibilityTimeout of at least 2 seconds; 10 seconds or more is recommended. | false | boolean |
| **kmsDataKeyReusePeriodSeconds** (consumer) | How long in seconds, 60 to 86,400 (24 hours), Amazon SQS reuses a data key to encrypt or decrypt messages before it calls AWS KMS again; Amazon SQS uses 300 when it is not set. The endpoint sets it as the KmsDataKeyReusePeriodSeconds attribute of the queue when it starts, also on an existing queue, and only when serverSideEncryptionEnabled is true. |  | Integer |
| **kmsMasterKeyId** (consumer) | The ID, alias or ARN of the AWS KMS key that encrypts the messages of the queue, for example alias/aws/sqs for the AWS managed key of Amazon SQS. The endpoint sets it as the KmsMasterKeyId attribute of the queue when it starts, also on an existing queue, and only when serverSideEncryptionEnabled is true. |  | String |
| **maxMessagesPerPoll** (consumer) | The maximum number of messages to receive in each poll. A receive request returns at most 10 messages, so a value above 10 is split into several receive requests of at most 10 messages each, of which up to concurrentRequestLimit run at the same time, and 0 or a negative value receives one message per poll. The messages of a poll are routed one after the other, and the visibility timeout of each one runs from its receive: with a slow route, enable extendMessageVisibility together with visibilityTimeout, or use a visibility timeout that covers the whole poll. | 10 | int |
| **messageAttributeNames** (consumer) | The comma separated names of the message attributes that each receive request asks for; All or .\* asks for all of them, and a name that ends with .\* for those with that prefix. Amazon SQS returns no message attributes when this option is not set. Each received message attribute is set as a header of its own name, unless the headerFilterStrategy filters it, and in the CamelAwsSqsMessageAttributes header. |  | String |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **serverSideEncryptionEnabled** (consumer) | Whether the endpoint sets the kmsMasterKeyId and kmsDataKeyReusePeriodSeconds options as attributes of the queue when it starts, on a queue it creates and on an existing queue, to encrypt the queue with AWS KMS. False does not turn off the encryption of an existing queue. | false | boolean |
| **sortAttributeName** (consumer) | The name of a message system attribute, such as SentTimestamp, by which the consumer sorts the messages of a poll, comparing whole numbers (such as ApproximateReceiveCount) by their value and other values as text; a message without the attribute comes first. It applies only when maxMessagesPerPoll is above 10, as the receive requests of a poll then run at the same time and return the messages in no particular order. The consumer asks for the attribute in each receive request. All and unknown names are logged and not used. |  | String |
| **visibilityTimeout** (consumer) | The visibility timeout in seconds, 0 to 43,200 (12 hours), that each receive request sets on the messages it returns, so that they are hidden from other receive requests. If not set, the VisibilityTimeout attribute of the queue applies, see defaultVisibilityTimeout. It is required by extendMessageVisibility, which extends the visibility of a message by this duration. |  | Integer |
| **waitTimeSeconds** (consumer) | The WaitTimeSeconds of each receive request: how long in seconds, 0 to 20, the request waits for a message to arrive when the queue is empty (long polling). If not set, the ReceiveMessageWaitTimeSeconds attribute of the queue applies, which is 0 by default. |  | Integer |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **batchSeparator** (producer) | The separator that splits a String body, or a body of bytes or a stream read as text, into the messages of the sendBatchMessage operation. It is a plain string, not a regular expression. | , | String |
| **delaySeconds** (producer) | The delay in seconds, 0 to 900, before a sent message becomes visible to consumers. The producer sets it as the DelaySeconds of each message, and the CamelAwsSqsDelaySeconds header replaces it; it is not set for a FIFO queue, which supports only a delay of the queue. When delayQueue is true, the endpoint sets it as the DelaySeconds attribute of the queue instead. |  | Integer |
| **messageDeduplicationIdStrategy** (producer) | 

How the producer sets the MessageDeduplicationId of a message to a FIFO queue: useExchangeId uses the ID of the exchange, followed by - and the position of the message for sendBatchMessage, and useContentBasedDeduplication sets none, so that Amazon SQS deduplicates by a hash of the body, which the queue must enable. A FIFO queue that the endpoint creates with useContentBasedDeduplication has content-based deduplication enabled. It is not used for a standard queue.

Enum values:

-   useExchangeId
    
-   useContentBasedDeduplication
    





 | useExchangeId | String |
| **messageGroupIdStrategy** (producer) | 

How the producer sets the MessageGroupId of a message to a FIFO queue: useConstant puts all messages in the group CamelSingleMessageGroup, useExchangeId uses the ID of the exchange, so each message is a group of its own, and usePropertyValue uses the exchange property CamelAwsMessageGroupId. A FIFO queue requires it: without it the producer fails. It is not used for a standard queue.

Enum values:

-   useConstant
    
-   useExchangeId
    
-   usePropertyValue
    





 |  | String |
| **messageHeaderExceededLimit** (producer) | 

What the producer does when the message has more headers to send as message attributes than the 10 that Amazon SQS accepts: WARN logs a warning for each extra header and drops it, WARN\_ONCE logs one warning and drops the extra headers, IGNORE drops them without a warning, and FAIL fails the exchange without sending the message. Only the headers that the headerFilterStrategy does not filter, and whose value can be sent as a message attribute (a non-empty String, a number, a boolean, a date or bytes), count.

Enum values:

-   WARN
    
-   WARN\_ONCE
    
-   IGNORE
    
-   FAIL
    





 | WARN | String |
| **operation** (producer) | 

The operation of the producer. If not set, the producer sends the body as one message. The CamelAwsSqsOperation header replaces this option.

Enum values:

-   sendBatchMessage
    
-   deleteMessage
    
-   listQueues
    
-   purgeQueue
    
-   deleteQueue
    





 |  | Sqs2Operations |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **amazonSQSClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.sqs.SqsClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override, amazonAWSHost and trustAllCertificates options are not used to create a client. The endpoint does not close a client that is set or autowired. |  | SqsClient |
| **delayQueue** (advanced) | Whether the delaySeconds option sets the DelaySeconds attribute of the queue when the endpoint starts, which delays every message of the queue, instead of the delay of each sent message. The CamelAwsSqsDelaySeconds header is not used then. | false | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon SQS connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon SQS connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon SQS uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **maximumMessageSize** (queue) | The MaximumMessageSize attribute of the queue: how many bytes, 1,024 to 1,048,576 (1 MiB), a message can contain before Amazon SQS rejects it. The endpoint sets it when it starts, on a queue it creates and on an existing queue. |  | Integer |
| **messageRetentionPeriod** (queue) | The MessageRetentionPeriod attribute of the queue: how long in seconds, 60 to 1,209,600 (14 days), Amazon SQS keeps a message; 345,600 (4 days) by default. The endpoint sets it when it starts, on a queue it creates and on an existing queue. |  | Integer |
| **policy** (queue) | The access policy of the queue, a JSON document that the endpoint sets as the Policy attribute of the queue when it starts, on a queue it creates and on an existing queue. It is loaded from the classpath by default; use the prefix file: or http: to load it from another location. |  | String |
| **queueUrl** (queue) | The URL of the queue, to use instead of the URL that the endpoint looks up or builds from the queue name, region, queueOwnerAWSAccountId and amazonAWSHost options, for example for an SQS compatible server. The endpoint then does not look for the queue or create it when it starts. |  | String |
| **receiveMessageWaitTimeSeconds** (queue) | The ReceiveMessageWaitTimeSeconds attribute of the queue: how long in seconds, 0 to 20, a receive request that does not set its own wait time waits for a message, see waitTimeSeconds. The endpoint sets it when it starts, on a queue it creates and on an existing queue. |  | Integer |
| **redrivePolicy** (queue) | The RedrivePolicy attribute of the queue, a JSON object with the deadLetterTargetArn of the dead-letter queue and the maxReceiveCount after which Amazon SQS moves a message to it, for example \\{"deadLetterTargetArn":"arn:aws:sqs:us-east-1:123456789012:dlq","maxReceiveCount":"5"}. The endpoint sets it when it starts, on a queue it creates and on an existing queue. |  | String |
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
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonSQSClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonSQSClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon SQS trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-sqs.`

All 52 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **amazonAWSHost** (common) | The domain of Amazon SQS, to which the endpoint adds sqs and the region, as in sqs.eu-west-1.amazonaws.com, to build the queue URL when the region and queueOwnerAWSAccountId options are set. Any other value is a complete host name, for example of an SQS compatible server: the client then sends its requests to it, with the protocol of the protocol option, unless overrideEndpoint is true, and the queue URL is built with it. | amazonaws.com | String |
| **autoCreateQueue** (common) | Whether the endpoint creates the queue when it starts and finds no queue with this name, with the queue attributes of the options of the queue group; a name that ends with .fifo creates a FIFO queue. The consumer also creates it when a receive request finds that it does not exist, and tries again 30 seconds later if it was deleted recently. The endpoint does not look for the queue at start when queueUrl is set, or when region and queueOwnerAWSAccountId are set, so it does not create it then. | false | boolean |
| **configuration** (common) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | Sqs2Configuration |
| **overrideEndpoint** (common) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **protocol** (common) | The protocol, http or https, of the URLs that the endpoint builds from the amazonAWSHost option: the queue URL when region and queueOwnerAWSAccountId are set, and the endpoint of the client when amazonAWSHost is not amazonaws.com and overrideEndpoint is false. | https | String |
| **queueOwnerAWSAccountId** (common) | The ID of the AWS account that owns the queue, to use a queue of another account. When the region option is set too, the endpoint builds the queue URL from both without calling Amazon SQS; otherwise it looks the URL up with GetQueueUrl for this account. A queue ARN in the path sets this option. |  | String |
| **region** (common) | 
The AWS region of Amazon SQS, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the default region provider chain of the AWS SDK is used. When the queue is given as an ARN, its region replaces the region of the component, and this option on the endpoint replaces both.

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
| **uriEndpointOverride** (common) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **attributeNames** (consumer) | The comma separated names of the message system attributes that each receive request asks for, as Amazon SQS spells them, such as SentTimestamp, ApproximateReceiveCount, MessageGroupId or All. The consumer logs and skips an unknown name. Each received attribute is set as a header of its own name and in the CamelAwsSqsAttributes header. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **concurrentConsumers** (consumer) | The number of threads that poll the queue at the same time, each one with its own receive requests, to increase the throughput. It applies only to the default scheduler of the consumer. | 1 | int |
| **concurrentRequestLimit** (consumer) | The maximum number of receive requests that the consumer runs at the same time, when maxMessagesPerPoll is above 10 and a poll is split into requests of at most 10 messages. The other requests of the poll wait for one of them to finish. A value below 1 is used as 1. | 50 | int |
| **defaultVisibilityTimeout** (consumer) | The VisibilityTimeout attribute of the queue in seconds, 0 to 43,200 (12 hours), which applies to every receive request that does not set its own, see visibilityTimeout. The endpoint sets it when it starts, on a queue it creates and on an existing queue, also for a producer. |  | Integer |
| **deleteAfterRead** (consumer) | Whether the consumer deletes the message from the queue when its exchange completes successfully. A message whose exchange fails is not deleted, and Amazon SQS delivers it again when its visibility timeout runs out. When false, see deleteIfFiltered. | true | boolean |
| **deleteIfFiltered** (consumer) | Whether the consumer deletes the message when its exchange completes successfully with the exchange property CamelAwsSqsDeleteFiltered set to true, for example by a Filter EIP that lets the message through. It applies only when deleteAfterRead is false, as the consumer otherwise deletes every message that completes successfully. | true | boolean |
| **extendMessageVisibility** (consumer) | Whether a background task keeps the messages of a poll hidden until their exchange completes or fails, for a route that takes longer than the visibility timeout. Every half of visibilityTimeout, in whole seconds, the task calls ChangeMessageVisibilityBatch for the messages that have used 80% of their visibility timeout, and sets it to visibilityTimeout again. It requires a visibilityTimeout of at least 2 seconds; 10 seconds or more is recommended. | false | boolean |
| **kmsDataKeyReusePeriodSeconds** (consumer) | How long in seconds, 60 to 86,400 (24 hours), Amazon SQS reuses a data key to encrypt or decrypt messages before it calls AWS KMS again; Amazon SQS uses 300 when it is not set. The endpoint sets it as the KmsDataKeyReusePeriodSeconds attribute of the queue when it starts, also on an existing queue, and only when serverSideEncryptionEnabled is true. |  | Integer |
| **kmsMasterKeyId** (consumer) | The ID, alias or ARN of the AWS KMS key that encrypts the messages of the queue, for example alias/aws/sqs for the AWS managed key of Amazon SQS. The endpoint sets it as the KmsMasterKeyId attribute of the queue when it starts, also on an existing queue, and only when serverSideEncryptionEnabled is true. |  | String |
| **messageAttributeNames** (consumer) | The comma separated names of the message attributes that each receive request asks for; All or .\* asks for all of them, and a name that ends with .\* for those with that prefix. Amazon SQS returns no message attributes when this option is not set. Each received message attribute is set as a header of its own name, unless the headerFilterStrategy filters it, and in the CamelAwsSqsMessageAttributes header. |  | String |
| **serverSideEncryptionEnabled** (consumer) | Whether the endpoint sets the kmsMasterKeyId and kmsDataKeyReusePeriodSeconds options as attributes of the queue when it starts, on a queue it creates and on an existing queue, to encrypt the queue with AWS KMS. False does not turn off the encryption of an existing queue. | false | boolean |
| **sortAttributeName** (consumer) | The name of a message system attribute, such as SentTimestamp, by which the consumer sorts the messages of a poll, comparing whole numbers (such as ApproximateReceiveCount) by their value and other values as text; a message without the attribute comes first. It applies only when maxMessagesPerPoll is above 10, as the receive requests of a poll then run at the same time and return the messages in no particular order. The consumer asks for the attribute in each receive request. All and unknown names are logged and not used. |  | String |
| **visibilityTimeout** (consumer) | The visibility timeout in seconds, 0 to 43,200 (12 hours), that each receive request sets on the messages it returns, so that they are hidden from other receive requests. If not set, the VisibilityTimeout attribute of the queue applies, see defaultVisibilityTimeout. It is required by extendMessageVisibility, which extends the visibility of a message by this duration. |  | Integer |
| **waitTimeSeconds** (consumer) | The WaitTimeSeconds of each receive request: how long in seconds, 0 to 20, the request waits for a message to arrive when the queue is empty (long polling). If not set, the ReceiveMessageWaitTimeSeconds attribute of the queue applies, which is 0 by default. |  | Integer |
| **batchSeparator** (producer) | The separator that splits a String body, or a body of bytes or a stream read as text, into the messages of the sendBatchMessage operation. It is a plain string, not a regular expression. | , | String |
| **delaySeconds** (producer) | The delay in seconds, 0 to 900, before a sent message becomes visible to consumers. The producer sets it as the DelaySeconds of each message, and the CamelAwsSqsDelaySeconds header replaces it; it is not set for a FIFO queue, which supports only a delay of the queue. When delayQueue is true, the endpoint sets it as the DelaySeconds attribute of the queue instead. |  | Integer |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **messageDeduplicationIdStrategy** (producer) | 

How the producer sets the MessageDeduplicationId of a message to a FIFO queue: useExchangeId uses the ID of the exchange, followed by - and the position of the message for sendBatchMessage, and useContentBasedDeduplication sets none, so that Amazon SQS deduplicates by a hash of the body, which the queue must enable. A FIFO queue that the endpoint creates with useContentBasedDeduplication has content-based deduplication enabled. It is not used for a standard queue.

Enum values:

-   useExchangeId
    
-   useContentBasedDeduplication
    





 | useExchangeId | String |
| **messageGroupIdStrategy** (producer) | 

How the producer sets the MessageGroupId of a message to a FIFO queue: useConstant puts all messages in the group CamelSingleMessageGroup, useExchangeId uses the ID of the exchange, so each message is a group of its own, and usePropertyValue uses the exchange property CamelAwsMessageGroupId. A FIFO queue requires it: without it the producer fails. It is not used for a standard queue.

Enum values:

-   useConstant
    
-   useExchangeId
    
-   usePropertyValue
    





 |  | String |
| **messageHeaderExceededLimit** (producer) | 

What the producer does when the message has more headers to send as message attributes than the 10 that Amazon SQS accepts: WARN logs a warning for each extra header and drops it, WARN\_ONCE logs one warning and drops the extra headers, IGNORE drops them without a warning, and FAIL fails the exchange without sending the message. Only the headers that the headerFilterStrategy does not filter, and whose value can be sent as a message attribute (a non-empty String, a number, a boolean, a date or bytes), count.

Enum values:

-   WARN
    
-   WARN\_ONCE
    
-   IGNORE
    
-   FAIL
    





 | WARN | String |
| **operation** (producer) | 

The operation of the producer. If not set, the producer sends the body as one message. The CamelAwsSqsOperation header replaces this option.

Enum values:

-   sendBatchMessage
    
-   deleteMessage
    
-   listQueues
    
-   purgeQueue
    
-   deleteQueue
    





 |  | Sqs2Operations |
| **amazonSQSClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.sqs.SqsClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override, amazonAWSHost and trustAllCertificates options are not used to create a client. The endpoint does not close a client that is set or autowired. |  | SqsClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **delayQueue** (advanced) | Whether the delaySeconds option sets the DelaySeconds attribute of the queue when the endpoint starts, which delays every message of the queue, instead of the delay of each sent message. The CamelAwsSqsDelaySeconds header is not used then. | false | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Amazon SQS connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Amazon SQS connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Amazon SQS uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **maximumMessageSize** (queue) | The MaximumMessageSize attribute of the queue: how many bytes, 1,024 to 1,048,576 (1 MiB), a message can contain before Amazon SQS rejects it. The endpoint sets it when it starts, on a queue it creates and on an existing queue. |  | Integer |
| **messageRetentionPeriod** (queue) | The MessageRetentionPeriod attribute of the queue: how long in seconds, 60 to 1,209,600 (14 days), Amazon SQS keeps a message; 345,600 (4 days) by default. The endpoint sets it when it starts, on a queue it creates and on an existing queue. |  | Integer |
| **policy** (queue) | The access policy of the queue, a JSON document that the endpoint sets as the Policy attribute of the queue when it starts, on a queue it creates and on an existing queue. It is loaded from the classpath by default; use the prefix file: or http: to load it from another location. |  | String |
| **queueUrl** (queue) | The URL of the queue, to use instead of the URL that the endpoint looks up or builds from the queue name, region, queueOwnerAWSAccountId and amazonAWSHost options, for example for an SQS compatible server. The endpoint then does not look for the queue or create it when it starts. |  | String |
| **receiveMessageWaitTimeSeconds** (queue) | The ReceiveMessageWaitTimeSeconds attribute of the queue: how long in seconds, 0 to 20, a receive request that does not set its own wait time waits for a message, see waitTimeSeconds. The endpoint sets it when it starts, on a queue it creates and on an existing queue. |  | Integer |
| **redrivePolicy** (queue) | The RedrivePolicy attribute of the queue, a JSON object with the deadLetterTargetArn of the dead-letter queue and the maxReceiveCount after which Amazon SQS moves a message to it, for example \\{"deadLetterTargetArn":"arn:aws:sqs:us-east-1:123456789012:dlq","maxReceiveCount":"5"}. The endpoint sets it when it starts, on a queue it creates and on an existing queue. |  | String |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonSQSClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonSQSClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Amazon SQS trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Simple Queue Service (SQS) component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsSqsAttributes** (consumer) Constant: [`ATTRIBUTES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#ATTRIBUTES) | The message system attributes of the received message that the attributeNames option asks for, as a map from the attribute name to its value. Each one is also set as a header of its own name, such as SentTimestamp. |  | Map |
| **CamelAwsSqsMessageAttributes** (consumer) Constant: [`MESSAGE_ATTRIBUTES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#MESSAGE_ATTRIBUTES) | The message attributes of the received message that the messageAttributeNames option asks for, as a map from the attribute name to the MessageAttributeValue of the AWS SDK. Each one is also set as a header of its own name, unless the headerFilterStrategy filters it. |  | Map |
| **CamelAwsSqsMD5OfBody** (common) Constant: [`MD5_OF_BODY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#MD5_OF_BODY) | The MD5 digest of the body, as a hex string: of the received message, or the one that Amazon SQS computed for the message that the producer sent. |  | String |
| **CamelAwsSqsMessageId** (common) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#MESSAGE_ID) | The ID that Amazon SQS gave the message: the received message, or the message that the producer sent. |  | String |
| **CamelAwsSqsReceiptHandle** (common) Constant: [`RECEIPT_HANDLE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#RECEIPT_HANDLE) | The receipt handle of the received message, which identifies this receive of it to delete the message or change its visibility. The deleteMessage operation of the producer deletes the message of this receipt handle. |  | String |
| **CamelAwsSqsDelaySeconds** (producer) Constant: [`DELAY_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#DELAY_HEADER) | The delay in seconds, 0 to 900, before the sent message becomes visible to consumers. It replaces the delaySeconds option, and is not used for a FIFO queue or when delayQueue is true. |  | Integer |
| **CamelAwsSqsPrefix** (common) Constant: [`SQS_QUEUE_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#SQS_QUEUE_PREFIX) | The prefix of the names of the queues that the listQueues operation returns. |  | String |
| **CamelAwsSqsOperation** (common) Constant: [`SQS_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#SQS_OPERATION) | 
The operation of the producer, which replaces the operation option.

Enum values:

-   sendBatchMessage
    
-   deleteMessage
    
-   listQueues
    
-   purgeQueue
    
-   deleteQueue
    





 |  | Sqs2Operations |
| **CamelAwsSqsNextToken** (listQueues) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#NEXT_TOKEN) | The pagination token of the listQueues operation: the token of the page to return, and after the operation the token of the next page, or null if there is none. |  | String |
| **CamelAwsSqsMaxResults** (listQueues) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#MAX_RESULTS) | The maximum number of queue URLs, 1 to 1,000, that the listQueues operation returns. Amazon SQS returns a token for the next page only when it is set. |  | Integer |
| **CamelAwsSqsIsTruncated** (listQueues) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#IS_TRUNCATED) | Whether the listQueues operation has more queues to return, that is whether Amazon SQS returned a token for the next page. |  | Boolean |
| **CamelAwsSqsSequenceNumber** (producer) Constant: [`SEQUENCE_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#SEQUENCE_NUMBER) | The sequence number that Amazon SQS gave the message that the producer sent to a FIFO queue; null for a standard queue. |  | String |
| **CamelAwsSqsFailedMessageCount** (sendBatchMessage) Constant: [`FAILED_MESSAGE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#FAILED_MESSAGE_COUNT) | The number of messages of the sendBatchMessage operation that Amazon SQS did not accept, over all its requests. |  | Integer |
| **CamelAwsSqsSuccessfulMessageCount** (sendBatchMessage) Constant: [`SUCCESSFUL_MESSAGE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#SUCCESSFUL_MESSAGE_COUNT) | The number of messages of the sendBatchMessage operation that Amazon SQS accepted, over all its requests. |  | Integer |
| **CamelAwsSqsQueueName** (consumer) Constant: [`QUEUE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#QUEUE_NAME) | The name of the queue the message was received from: the last part of the path of the queueUrl option when it is set, otherwise the queue name of the endpoint. |  | String |

## Message Body

The message body at each side of the AWS Simple Queue Service (SQS) component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` (`java.lang.String`) | The body of the SQS message. |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
The body of the message to send, as text: bytes, a stream or a file are read as text, and a Map or a POJO is sent as its toString(): marshal it first. sendBatchMessage takes a List of text, text that batchSeparator splits, or a SendMessageBatchRequest.

-   With `operation=sendBatchMessage`: `list`, `text` or `pojo`
    





 |
| **Producer output** | `unchanged` | 

Unchanged for a send, with the id of the message in a header; the response of the AWS SDK for the other operations.

-   With `operation=sendBatchMessage`: `pojo` (`software.amazon.awssdk.services.sqs.model.SendMessageBatchResponse`)
    
-   With `operation=deleteMessage`: `pojo` (`software.amazon.awssdk.services.sqs.model.DeleteMessageResponse`)
    
-   With `operation=listQueues`: `pojo` (`software.amazon.awssdk.services.sqs.model.ListQueuesResponse`)
    
-   With `operation=purgeQueue`: `pojo` (`software.amazon.awssdk.services.sqs.model.PurgeQueueResponse`)
    
-   With `operation=deleteQueue`: `pojo` (`software.amazon.awssdk.services.sqs.model.DeleteQueueResponse`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the AWS Simple Queue Service (SQS) component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `SqsWorld`
Fake: FakeSqs: a standard SQS queue (ReceiveMessage, DeleteMessage, ChangeMessageVisibilityBatch) bound as amazonSQSClient

Tests: `SqsRedeliveryDstTest`, `SqsVisibilityDstTest`

 | 

**Covers:**

-   the visibility timeout extender (extendMessageVisibility=true)
    
-   short polling with one to three concurrent consumers and up to 10 messages per poll
    
-   processing that takes longer than the visibility timeout
    
-   synchronous redelivery by the error handler after a delay longer than the visibility timeout
    

**Faults:**

-   ReceiveMessage fails
    
-   ReceiveMessage answers slowly
    
-   DeleteMessage is lost
    
-   ChangeMessageVisibilityBatch fails
    
-   processing is slower than the visibility timeout
    
-   processing fails
    

**Invariants:**

-   no message is delivered again while the consumer holds it
    
-   every offered message is routed at least once
    
-   the queue is drained once the faults cleared
    
-   a redelivery waits at least the redelivery delay
    





 | [CAMEL-25700](https://issues.apache.org/jira/browse/CAMEL-25700)

[CAMEL-25737](https://issues.apache.org/jira/browse/CAMEL-25737)

[CAMEL-25738](https://issues.apache.org/jira/browse/CAMEL-25738)

[CAMEL-25911](https://issues.apache.org/jira/browse/CAMEL-25911)

 |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.md#_running_the_tests) and [Writing a fake world](others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).