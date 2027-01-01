# AWS Simple Queue Service (SQS)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send messages to a queue in Amazon SQS, and receive them. Each message goes to one receiver.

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

Jump to: [Endpoint Options](#_generated_endpoint) (70) | [Component Options](#_generated_component) (52) | [Message Headers](#_generated_headers) (16) | [Message Body](#_generated_body)

## Example

This route puts the content of each file into the queue `orders`:

**Java**

```java
from("file:outbox")
    .convertBodyTo(String.class)
    .to("aws2-sqs:orders");
```

**XML**

```xml
<route>
  <from uri="file:outbox"/>
  <convertBodyTo type="String"/>
  <to uri="aws2-sqs:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:outbox
      steps:
        - convertBodyTo:
            type: String
        - to:
            uri: aws2-sqs:orders
```

And this one receives the messages:

**Java**

```java
from("aws2-sqs:orders?waitTimeSeconds=20")
    .log("Order ${body}");
```

**XML**

```xml
<route>
  <from uri="aws2-sqs:orders?waitTimeSeconds=20"/>
  <log message="Order ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-sqs:orders
      parameters:
        waitTimeSeconds: 20
      steps:
        - log:
            message: "Order ${body}"
```

The body is the text of the message. With `waitTimeSeconds=20`, SQS answers as soon as there is a message. Without it, Camel asks again every half second, you pay for each request, and SQS often says that there is nothing although there is.

When you stop the application, Camel waits until the open request is done. With `waitTimeSeconds=20`, this can take 20 seconds. Use a smaller value, such as `5`, when a stop must be quick.

The queue must exist. To let Camel create it, set `autoCreateQueue=true`. In place of the name, you can use the ARN of the queue.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-sqs.use-default-credentials-provider = true
camel.component.aws2-sqs.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `sqs:GetQueueUrl` and `sqs:SendMessage` to send, and `sqs:GetQueueUrl`, `sqs:ReceiveMessage` and `sqs:DeleteMessage` to receive.

## When Your Route Fails

SQS hides a message when Camel gets it, for 30 seconds by default (the _visibility timeout_).

-   **When your route is done**, Camel deletes the message.
    
-   **When your route fails**, Camel does not delete it. SQS gives it out again when the time is over.
    
-   **When your route takes longer**, SQS gives the message out again while you still work on it. See [Slow Routes](#_batch_consumer).
    

A message can come twice, so use an [Idempotent Consumer](eips/idempotentConsumer-eip.md) with the header `CamelAwsSqsMessageId` when this is a problem.

A message that always fails comes again and again, until SQS deletes it after 4 days. So give the queue a _dead letter queue_. SQS moves the message there after some tries:

```bash
aws sqs set-queue-attributes --queue-url "$QUEUE_URL" --attributes \
  '{"RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:eu-west-1:123456789012:orders-failed\",\"maxReceiveCount\":\"5\"}"}'
```

To know which try it is, ask SQS for it with `attributeNames=ApproximateReceiveCount`. It is then a header with this name.

## Slow Routes, and More at Once

Camel gets up to 10 messages with one poll, and routes them **one after the other**. The time runs for all of them from the start. So the last one may be given out again before its turn.

To avoid this, let Camel ask SQS for more time while it works:

**Java**

```java
from("aws2-sqs:orders?visibilityTimeout=30&extendMessageVisibility=true")
    .to("bean:orders");
```

**XML**

```xml
<route>
  <from uri="aws2-sqs:orders?visibilityTimeout=30&amp;extendMessageVisibility=true"/>
  <to uri="bean:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-sqs:orders
      parameters:
        visibilityTimeout: 30
        extendMessageVisibility: true
      steps:
        - to:
            uri: bean:orders
```

 
| Option | What it does |
| --- | --- |
| `concurrentConsumers=5` | Five threads that poll and route at the same time |
| `maxMessagesPerPoll=1` | Gets one message at a time. Good for slow routes, but you pay for more requests |
| `extendMessageVisibility=true` | Asks for more time when 80% of it is over. Set `visibilityTimeout` to 10 seconds or more with it |
| `greedy=true` | Polls again at once when there were messages |

## Headers

**When you send**, the headers of your message go along as _message attributes_. These are texts, numbers, booleans and bytes. Others, and headers that start with `Camel`, are left out. SQS takes 10 at most: for more, Camel logs a `WARN` and leaves out the rest. To fail instead, set `messageHeaderExceededLimit=FAIL`.

**When you receive**, you get them only when you ask for them:

**Java**

```java
from("aws2-sqs:orders?messageAttributeNames=All")
    .log("${header.customer}: ${body}");
```

**XML**

```xml
<route>
  <from uri="aws2-sqs:orders?messageAttributeNames=All"/>
  <log message="${header.customer}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-sqs:orders
      parameters:
        messageAttributeNames: All
      steps:
        - log:
            message: "${header.customer}: ${body}"
```

When you send the message on to another queue, these headers go along too. Remove them with [Remove Headers](eips/removeHeaders-eip.md) when they should not.

## Send a Message Later

With `delaySeconds=60`, the receiver gets the message a minute later. The maximum is 15 minutes. For one message, set the header `CamelAwsSqsDelaySeconds`.

With `delayQueue=true` too, Camel changes the delay of the **queue** when the route starts. It is then for all messages, also those of other applications. For a FIFO queue, this is the only way.

## Send to Many Queues

When the name of the queue comes from the message, use [toD](eips/toD-eip.md). All the queues then share one endpoint and one SQS client:

**Java**

```java
from("direct:order")
    .toD("aws2-sqs:orders-${header.region}");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <toD uri="aws2-sqs:orders-${header.region}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - toD:
            uri: "aws2-sqs:orders-${header.region}"
```

Camel looks up a queue when a message names it for the first time. When the queue does not exist, the message fails with a `QueueDoesNotExistException`, or Camel creates the queue with `autoCreateQueue=true`. One `toD` can send to FIFO queues and to others.

`toD` puts the name in the header `CamelAwsSqsOverrideQueueName` for the send, and removes it afterwards. You can also set this header yourself, and use `to` with a fixed endpoint. Then remove it after the send, as the next `aws2-sqs` endpoint would use it too. If the header is already set, `toD` uses it in place of the name in the URI.

The header takes the name of a queue, not an ARN or a URL. With an ARN in the URI, `toD` uses an endpoint for each ARN. With the option `queueUrl`, the name in the URI is not used.

## Keep the Order With a FIFO Queue

SQS keeps the order only in a _FIFO queue_. Its name ends with `.fifo`. Each message is in a group, such as all messages of one order, and SQS keeps the order in each group:

**Java**

```java
from("direct:changes")
    .setProperty("CamelAwsMessageGroupId",
        simple("${header.orderId}"))
    .to("aws2-sqs:changes.fifo"
        + "?messageGroupIdStrategy=usePropertyValue");
```

**XML**

```xml
<route>
  <from uri="direct:changes"/>
  <setProperty name="CamelAwsMessageGroupId">
    <simple>${header.orderId}</simple>
  </setProperty>
  <to uri="aws2-sqs:changes.fifo?messageGroupIdStrategy=usePropertyValue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:changes
      steps:
        - setProperty:
            name: CamelAwsMessageGroupId
            expression:
              simple:
                expression: "${header.orderId}"
        - to:
            uri: aws2-sqs:changes.fifo
            parameters:
              messageGroupIdStrategy: usePropertyValue
```

 
| `messageGroupIdStrategy` | Which order you get |
| --- | --- |
| `usePropertyValue` | All messages with the same value of the property `CamelAwsMessageGroupId` stay in order |
| `useConstant` | All messages stay in order. Only one receiver can work at a time |
| `useExchangeId` | No order |

Without this option, the route fails with `messageGroupIdStrategy must be set for FIFO queues`.

A FIFO queue leaves out a message that it has already got in the last 5 minutes. By default, each exchange counts as a new message. To compare the body instead, set `messageDeduplicationIdStrategy=useContentBasedDeduplication`, and turn on the content-based deduplication of the queue.

**When you receive**, set `maxMessagesPerPoll=1` to keep the order also when a message fails. Otherwise, the next messages of the same group are already in the poll, and Camel routes them before SQS gives the failed one out again.

## More Operations

Without the option `operation`, Camel sends the body as one message. With it, you can do more. This route sends three messages with one request:

**Java**

```java
from("direct:colours")
    .setBody(constant("red,green,blue"))
    .to("aws2-sqs:orders?operation=sendBatchMessage");
```

**XML**

```xml
<route>
  <from uri="direct:colours"/>
  <setBody>
    <constant>red,green,blue</constant>
  </setBody>
  <to uri="aws2-sqs:orders?operation=sendBatchMessage"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:colours
      steps:
        - setBody:
            expression:
              constant:
                expression: red,green,blue
        - to:
            uri: aws2-sqs:orders
            parameters:
              operation: sendBatchMessage
```

  
| Operation | What it does | The body after it |
| --- | --- | --- |
| `sendBatchMessage` | Sends many messages with one request for each 10 of them. The body is a list, or a text that Camel splits at the `batchSeparator`, which is a comma by default. **It does not fail when SQS refuses some of them.** Check the header `CamelAwsSqsFailedMessageCount` | `SendMessageBatchResponse` |
| `deleteMessage` | Deletes the message with the header `CamelAwsSqsReceiptHandle`. For a consumer with `deleteAfterRead=false` | `DeleteMessageResponse` |
| `listQueues` | Lists the queues | `ListQueuesResponse` |
| `purgeQueue` | Deletes all messages of the queue | `PurgeQueueResponse` |
| `deleteQueue` | Deletes the queue | `DeleteQueueResponse` |

To turn these answers into JSON, add the transformer `aws2-sqs:application-json`, such as `.transformDataType("aws2-sqs:application-json")` in Java. The names are the same as in the AWS command line, such as `QueueUrls`.

## Leave Messages for Others

SQS has no selectors as JMS has. But a route can leave a message in the queue, for another application that uses the same queue. With `deleteAfterRead=false`, Camel deletes only the messages that you mark inside a Filter:

**Java**

```java
from("aws2-sqs:orders?messageAttributeNames=All&deleteAfterRead=false")
    .filter(simple("${header.country} == 'DK'"))
        .setProperty("CamelAwsSqsDeleteFiltered", constant(true))
        .to("bean:orders")
    .end();
```

**XML**

```xml
<route>
  <from uri="aws2-sqs:orders?messageAttributeNames=All&amp;deleteAfterRead=false"/>
  <filter>
    <simple>${header.country} == 'DK'</simple>
    <setProperty name="CamelAwsSqsDeleteFiltered">
      <constant>true</constant>
    </setProperty>
    <to uri="bean:orders"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-sqs:orders
      parameters:
        messageAttributeNames: All
        deleteAfterRead: false
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.country} == 'DK'"
            steps:
              - setProperty:
                  name: CamelAwsSqsDeleteFiltered
                  expression:
                    constant:
                      expression: "true"
              - to:
                  uri: bean:orders
```

The others come back after the visibility timeout. Each of these tries counts for the dead letter queue. So with many messages for others, it is better to give each application a queue of its own, with [SNS](aws2-sns-component.md) in front.

## Settings of the Queue

Some options are settings of the queue, such as `defaultVisibilityTimeout`, `messageRetentionPeriod`, `redrivePolicy`, `serverSideEncryptionEnabled` and `kmsMasterKeyId`. Camel writes them to the queue when the route starts, **also when the queue is already there**. This needs the right `sqs:SetQueueAttributes`.

With `autoCreateQueue=true`, it creates a queue that does not exist, which needs `sqs:CreateQueue`.

## Health Check

With `camel.health.producers-enabled = true`, there is a health check for each endpoint that you send to. It is down when the login fails, or when the queue does not exist.

It needs the right `sqs:GetQueueAttributes`, and `sqs:ListQueues` for an endpoint with `operation=listQueues` or a `toD` that [sends to many queues](#_send_to_many_queues), where it checks only the connection. Without it, the check is down with `AccessDenied`, although your route works. To turn it off, set `camel.component.aws2-sqs.health-check-producer-enabled = false`. See [Health Check](../../manual/health-check.md).

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws sqs --background
```

Tell Camel to use it:

```properties
camel.component.aws2-sqs.access-key = accesskey
camel.component.aws2-sqs.secret-key = secretkey
camel.component.aws2-sqs.region = us-east-1
camel.component.aws2-sqs.override-endpoint = true
camel.component.aws2-sqs.uri-endpoint-override = http://localhost:4566
```

With `autoCreateQueue=true` on the endpoints, you do not need to create the queues.

The same options work for other servers with the API of SQS. For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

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
| **CamelAwsSqsOverrideQueueName** (producer) Constant: [`OVERRIDE_QUEUE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-sqs/latest/org/apache/camel/component/aws2/sqs/Sqs2Constants.html#OVERRIDE_QUEUE_NAME) | The name of the queue that the producer operation uses, instead of the queue of the endpoint. It is a name, not an ARN or a URL, in the region and account of the endpoint. The options of the endpoint, such as autoCreateQueue, apply to this queue too. The header stays on the message, so remove it before the message is sent to another aws2-sqs endpoint. toD sets and removes it by itself. |  | String |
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