# AWS Eventbridge

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send events to an event bus in Amazon EventBridge, and receive the events of a rule. A rule picks the events that somebody wants, and EventBridge sends them to its targets.

-   **Category**: Cloud, Management
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 3.6
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-eventbridge.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-eventbridge.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws event-bridge` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-eventbridge</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-eventbridge-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-eventbridge</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-eventbridge` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (48) | [Component Options](#_generated_component) (32) | [Message Headers](#_generated_headers) (17) | [Message Body](#_generated_body)

## Example

This route sends an event to the bus `default`:

**Java**

```java
from("direct:orderPaid")
    .setHeader("CamelAwsEventbridgeSource", constant("com.example.shop"))
    .setHeader("CamelAwsEventbridgeDetailType", constant("OrderPaid"))
    .to("aws2-eventbridge:default?operation=putEvent");
```

**XML**

```xml
<route>
  <from uri="direct:orderPaid"/>
  <setHeader name="CamelAwsEventbridgeSource">
    <constant>com.example.shop</constant>
  </setHeader>
  <setHeader name="CamelAwsEventbridgeDetailType">
    <constant>OrderPaid</constant>
  </setHeader>
  <to uri="aws2-eventbridge:default?operation=putEvent"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orderPaid
      steps:
        - setHeader:
            name: CamelAwsEventbridgeSource
            expression:
              constant:
                expression: com.example.shop
        - setHeader:
            name: CamelAwsEventbridgeDetailType
            expression:
              constant:
                expression: OrderPaid
        - to:
            uri: aws2-eventbridge:default
            parameters:
              operation: putEvent
```

The body must be a **JSON object** as a text, such as `{"order": 1001}`. The two headers say who sends the event, and what has happened. You choose the texts.

And this one receives all events that the rule `orders-paid` picks:

**Java**

```java
from("aws2-eventbridge:default?ruleName=orders-paid")
    .unmarshal().json()
    .log("Order ${body[detail][order]}");
```

**XML**

```xml
<route>
  <from uri="aws2-eventbridge:default?ruleName=orders-paid"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="Order ${body[detail][order]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-eventbridge:default
      parameters:
        ruleName: orders-paid
      steps:
        - unmarshal:
            json: {}
        - log:
            message: "Order ${body[detail][order]}"
```

The body is the whole event as JSON. What you have sent is in the field `detail`. The fields `source`, `detail-type`, `time` and others are next to it.

The rule must exist. See [Make a Rule](#_make_a_rule).

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-eventbridge.use-default-credentials-provider = true
camel.component.aws2-eventbridge.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right `events:PutEvents` to send. To receive, see [Rights](#_iam_permissions).

## How Receiving Works

EventBridge only sends events to targets. So Camel makes a queue in SQS, adds it as a target of your rule, and reads from the queue.

![An application sends events to an event bus. The rule orders-paid picks some of them, and EventBridge sends these to an SQS queue that Camel has made. The Camel route reads from the queue](_images/aws2-eventbridge-consumer.svg)

-   **When your route is done**, Camel deletes the event from the queue.
    
-   **When your route fails**, the event comes again after 30 seconds (`visibilityTimeout`). So your route can get an event twice.
    

> **Warning**
> By default, Camel deletes the queue when the route stops. **Events that come while your application is down are lost for it.**

These are your choices:

  
|  | Events while the application is down | Two instances of the application |
| --- | --- | --- |
| By default | Lost | Each has its own queue, and both get all events |
| `deleteQueueOnShutdown=false` | Wait in the queue | Share one queue, and each event goes to one of them |
| `queueUrl=https://sqs...`, your own queue | Wait in the queue | Share the queue |

With `deleteQueueOnShutdown=false`, delete the queue and its target yourself when you do not need the route any more.

Your own queue must allow the rule to send to it. Camel does not change its access policy, but it adds the queue as a target of the rule, and leaves it there.

### Rights

To receive events, your user or role needs:

-   `events:DescribeRule`, `events:PutTargets` and `events:RemoveTargets`
    
-   `sqs:GetQueueAttributes`, `sqs:ReceiveMessage` and `sqs:DeleteMessage`
    
-   `sqs:CreateQueue`, `sqs:SetQueueAttributes` and `sqs:DeleteQueue`, when Camel makes the queue
    

## Make a Rule

Most people make their rules with the tool that they use for the rest of AWS, or with the AWS command line:

```bash
aws events put-rule --name orders-paid \
  --event-pattern '{"source": ["com.example.shop"], "detail-type": ["OrderPaid"]}'
```

A route can do it too. It reads the pattern from a file:

**Java**

```java
from("timer:setup?repeatCount=1")
    .setHeader("CamelAwsEventbridgeRuleName", constant("orders-paid"))
    .to("aws2-eventbridge:default?operation=putRule"
        + "&eventPatternFile=file:orders-paid.json");
```

**XML**

```xml
<route>
  <from uri="timer:setup?repeatCount=1"/>
  <setHeader name="CamelAwsEventbridgeRuleName">
    <constant>orders-paid</constant>
  </setHeader>
  <to uri="aws2-eventbridge:default?operation=putRule&amp;eventPatternFile=file:orders-paid.json"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:setup
      parameters:
        repeatCount: 1
      steps:
        - setHeader:
            name: CamelAwsEventbridgeRuleName
            expression:
              constant:
                expression: orders-paid
        - to:
            uri: aws2-eventbridge:default
            parameters:
              operation: putRule
              eventPatternFile: file:orders-paid.json
```

The pattern can also be in the header `CamelAwsEventbridgeEventPattern`. When the rule exists, it is changed.

A pattern has lists of values. An event must have one value of each list. See [Event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html). Many services of AWS send events to the bus `default`, so a rule can also pick these.

### Send Events

-   **When EventBridge refuses the event**, such as because the body is not a JSON object, the route fails, and the error says why.
    
-   **When no rule picks the event**, nothing happens, and there is no error.
    
-   **After the call**, the body is the `PutEventsResponse` of AWS, which has the ID of the event.
    
-   **To say which things in AWS the event is about**, set the header `CamelAwsEventbridgeResourcesArn`, with the ARNs and commas between them.
    

## All Operations

> **Warning**
> Without the option `operation`, the endpoint does a `putRule`, and does not send an event.

The names of all headers start with `CamelAwsEventbridge`, which is left out here.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| `putEvent` | Sends an event | `Source`, `DetailType`, `ResourcesArn` |
| `putRule` | Creates a rule, or changes it | `RuleName`, `EventPattern` |
| `enableRule`, `disableRule`, `describeRule`, `deleteRule` | Turns a rule on or off, shows it, or deletes it. Remove its targets before you delete it | `RuleName` |
| `listRules` | Lists the rules of the bus | `RuleNamePrefix`, `Limit` |
| `putTargets` | Adds targets to a rule | `RuleName`, `Targets` |
| `removeTargets` | Removes targets from a rule | `RuleName`, `TargetsIds`, a list of their IDs |
| `listTargetsByRule` | Lists the targets of a rule | `RuleName`, `Limit` |
| `listRuleNamesByTarget` | Lists the rules with this target | `TargetArn`, `Limit` |

A list comes in pages. When the header `CamelAwsEventbridgeIsTruncated` is `true`, call it again, with the header `CamelAwsEventbridgeNextToken` that the last call has set.

This route sends the events of a rule to a queue:

_Java-only: the targets are objects of the AWS library_

```java
from("direct:addTarget")
    .setHeader("CamelAwsEventbridgeRuleName", constant("orders-paid"))
    .setHeader("CamelAwsEventbridgeTargets", constant(List.of(
        Target.builder().id("shop-queue")
            .arn("arn:aws:sqs:eu-west-1:123456789012:shop").build())))
    .to("aws2-eventbridge:default?operation=putTargets");
```

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel then sends the body as it is.

## In a Private Network

When your application reaches AWS only through private addresses (_VPC endpoints_), give both of them, as the consumer also needs SQS:

```properties
camel.component.aws2-eventbridge.override-endpoint = true
camel.component.aws2-eventbridge.uri-endpoint-override = https://vpce-0a1b.events.eu-west-1.vpce.amazonaws.com
camel.component.aws2-eventbridge.sqs-uri-endpoint-override = https://vpce-0c2d.sqs.eu-west-1.vpce.amazonaws.com
```

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws event-bridge --background
```

Tell Camel to use it:

```properties
camel.component.aws2-eventbridge.access-key = accesskey
camel.component.aws2-eventbridge.secret-key = secretkey
camel.component.aws2-eventbridge.region = us-east-1
camel.component.aws2-eventbridge.override-endpoint = true
camel.component.aws2-eventbridge.uri-endpoint-override = http://localhost:4566
```

The server has SQS too, so you can also receive events. For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Eventbridge endpoint is configured using URI syntax:

```
aws2-eventbridge://eventbusNameOrArn
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **eventbusNameOrArn** (common) | **Required** The name or ARN of the event bus, for example default for the default event bus of the AWS account. The producer uses it for every operation, except with pojoRequest, and the consumer for its rule. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **eventPatternFile** (common) | The location of a JSON file with the event pattern of the rule, for the putRule operation, which reads the file on every call. It is loaded from the classpath by default; use the prefix file: or http: to load it from another location. The CamelAwsEventbridgeEventPattern header replaces it, and putRule fails when neither is set. |  | String |
| **operation** (common) | 
**Required** The operation that the producer performs. The CamelAwsEventbridgeOperation header replaces this option.

Enum values:

-   putRule
    
-   putTargets
    
-   removeTargets
    
-   deleteRule
    
-   enableRule
    
-   disableRule
    
-   describeRule
    
-   listRules
    
-   listTargetsByRule
    
-   listRuleNamesByTarget
    
-   putEvent
    





 | putRule | EventbridgeOperations |
| **overrideEndpoint** (common) | Whether the EventBridge client sends the requests to the URI of the uriEndpointOverride option instead of the EventBridge endpoint of the region. The SQS client of the consumer then sends its requests to the URI of the sqsUriEndpointOverride option, or to the URI of uriEndpointOverride when sqsUriEndpointOverride is not set. It has no effect when neither URI is set. | false | boolean |
| **pojoRequest** (common) | Whether the body is the request of the AWS SDK for the operation, such as a PutRuleRequest for putRule or a PutEventsRequest for putEvent. If true, the producer sends that request as it is, without the event bus of the endpoint, the eventPatternFile option or the headers, and a body of another type fails. If false, the producer builds the request from the event bus of the endpoint, the options and the headers. | false | boolean |
| **region** (common) | 

The ID of the AWS region of EventBridge, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). The SQS client of the consumer uses this region too. If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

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
| **uriEndpointOverride** (common) | The URI that the EventBridge client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. The SQS client of the consumer uses it too, so it must serve SQS as well, unless the sqsUriEndpointOverride option is set. It is used only when overrideEndpoint is true. |  | String |
| **autoCreateQueue** (consumer) | Whether the consumer creates an SQS queue when it starts, if queueUrl is not set, with an access policy that lets only the rule send messages to it, and adds the queue as a target of the rule. If false, queueUrl is required. | true | boolean |
| **deleteQueueOnShutdown** (consumer) | Whether to delete the auto-created SQS queue and remove the EventBridge target on shutdown. When false, the queue and its target are kept, so the queue collects the events while the consumer is stopped, and the queue name is derived from the event bus and the rule name, so the next start reuses the queue. | true | boolean |
| **maxMessagesPerPoll** (consumer) | The maximum number of messages that one poll receives from the SQS queue, from 1 to 10. SQS rejects a value out of this range, which fails every poll. | 10 | int |
| **queueUrl** (consumer) | The URL of an existing SQS queue that the consumer adds as a target of the rule and receives the events from, instead of creating a queue. The consumer does not change the access policy of the queue, which must allow EventBridge (events.amazonaws.com) to send messages to it. The target stays on the rule on shutdown, so the queue keeps collecting the events. If set, autoCreateQueue is not used. |  | String |
| **ruleName** (consumer) | The name of the rule, on the event bus of the endpoint, whose events the consumer receives: the consumer adds its SQS queue as a target of the rule, so the event pattern of the rule selects the events. The rule must exist. Required for the consumer; the producer takes the rule name from the CamelAwsEventbridgeRuleName header instead. |  | String |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **visibilityTimeout** (consumer) | How long, in seconds, the messages that a poll receives stay hidden from other receive requests, from 0 to 43200 (12 hours). The consumer deletes a message when its exchange completes. A message whose exchange fails, or is not done within this time, becomes visible again and is received again. | 30 | int |
| **waitTimeSeconds** (consumer) | How long, in seconds, a poll waits for a message to arrive in an empty SQS queue (long polling), from 0 to 20. The poll returns as soon as a message is available, and 0 returns at once (short polling). | 20 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **sqsUriEndpointOverride** (consumer (advanced)) | The URI that the SQS client of the consumer sends the requests to, instead of the URI of the uriEndpointOverride option. Set it when the EventBridge endpoint does not serve SQS, for example with a private endpoint (VPC endpoint) of EventBridge, which needs the private endpoint of SQS for the SQS client. It is used only when overrideEndpoint is true. If not set, the SQS client uses the URI of uriEndpointOverride. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **eventbridgeClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.eventbridge.EventBridgeClient, which is autowired when the registry has a single one. When this option is set, the EventBridge client does not use the credentials, region, proxy, endpoint override and trustAllCertificates options, but the consumer still uses them for its SQS client. The SQS client takes the region and the credentials of this client when the region option and the credentials options are not set. The endpoint does not close a client that is set or autowired. |  | EventBridgeClient |
| **proxyHost** (proxy) | The host name of the proxy that the EventBridge client, and the SQS client of the consumer, use. The clients use a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the EventBridge client, and the SQS client of the consumer, use. The clients use a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the EventBridge client, and the SQS client of the consumer, use. It is used only when the proxyHost and proxyPort options are both set.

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
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless eventbridgeClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless eventbridgeClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the EventBridge client, and the SQS client of the consumer, accept any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-eventbridge.`

All 32 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (common) | Component configuration. |  | EventbridgeConfiguration |
| **eventPatternFile** (common) | The location of a JSON file with the event pattern of the rule, for the putRule operation, which reads the file on every call. It is loaded from the classpath by default; use the prefix file: or http: to load it from another location. The CamelAwsEventbridgeEventPattern header replaces it, and putRule fails when neither is set. |  | String |
| **operation** (common) | 
**Required** The operation that the producer performs. The CamelAwsEventbridgeOperation header replaces this option.

Enum values:

-   putRule
    
-   putTargets
    
-   removeTargets
    
-   deleteRule
    
-   enableRule
    
-   disableRule
    
-   describeRule
    
-   listRules
    
-   listTargetsByRule
    
-   listRuleNamesByTarget
    
-   putEvent
    





 | putRule | EventbridgeOperations |
| **overrideEndpoint** (common) | Whether the EventBridge client sends the requests to the URI of the uriEndpointOverride option instead of the EventBridge endpoint of the region. The SQS client of the consumer then sends its requests to the URI of the sqsUriEndpointOverride option, or to the URI of uriEndpointOverride when sqsUriEndpointOverride is not set. It has no effect when neither URI is set. | false | boolean |
| **pojoRequest** (common) | Whether the body is the request of the AWS SDK for the operation, such as a PutRuleRequest for putRule or a PutEventsRequest for putEvent. If true, the producer sends that request as it is, without the event bus of the endpoint, the eventPatternFile option or the headers, and a body of another type fails. If false, the producer builds the request from the event bus of the endpoint, the options and the headers. | false | boolean |
| **region** (common) | 

The ID of the AWS region of EventBridge, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). The SQS client of the consumer uses this region too. If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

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
| **uriEndpointOverride** (common) | The URI that the EventBridge client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. The SQS client of the consumer uses it too, so it must serve SQS as well, unless the sqsUriEndpointOverride option is set. It is used only when overrideEndpoint is true. |  | String |
| **autoCreateQueue** (consumer) | Whether the consumer creates an SQS queue when it starts, if queueUrl is not set, with an access policy that lets only the rule send messages to it, and adds the queue as a target of the rule. If false, queueUrl is required. | true | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **deleteQueueOnShutdown** (consumer) | Whether to delete the auto-created SQS queue and remove the EventBridge target on shutdown. When false, the queue and its target are kept, so the queue collects the events while the consumer is stopped, and the queue name is derived from the event bus and the rule name, so the next start reuses the queue. | true | boolean |
| **maxMessagesPerPoll** (consumer) | The maximum number of messages that one poll receives from the SQS queue, from 1 to 10. SQS rejects a value out of this range, which fails every poll. | 10 | int |
| **queueUrl** (consumer) | The URL of an existing SQS queue that the consumer adds as a target of the rule and receives the events from, instead of creating a queue. The consumer does not change the access policy of the queue, which must allow EventBridge (events.amazonaws.com) to send messages to it. The target stays on the rule on shutdown, so the queue keeps collecting the events. If set, autoCreateQueue is not used. |  | String |
| **ruleName** (consumer) | The name of the rule, on the event bus of the endpoint, whose events the consumer receives: the consumer adds its SQS queue as a target of the rule, so the event pattern of the rule selects the events. The rule must exist. Required for the consumer; the producer takes the rule name from the CamelAwsEventbridgeRuleName header instead. |  | String |
| **visibilityTimeout** (consumer) | How long, in seconds, the messages that a poll receives stay hidden from other receive requests, from 0 to 43200 (12 hours). The consumer deletes a message when its exchange completes. A message whose exchange fails, or is not done within this time, becomes visible again and is received again. | 30 | int |
| **waitTimeSeconds** (consumer) | How long, in seconds, a poll waits for a message to arrive in an empty SQS queue (long polling), from 0 to 20. The poll returns as soon as a message is available, and 0 returns at once (short polling). | 20 | int |
| **sqsUriEndpointOverride** (consumer (advanced)) | The URI that the SQS client of the consumer sends the requests to, instead of the URI of the uriEndpointOverride option. Set it when the EventBridge endpoint does not serve SQS, for example with a private endpoint (VPC endpoint) of EventBridge, which needs the private endpoint of SQS for the SQS client. It is used only when overrideEndpoint is true. If not set, the SQS client uses the URI of uriEndpointOverride. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **eventbridgeClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.eventbridge.EventBridgeClient, which is autowired when the registry has a single one. When this option is set, the EventBridge client does not use the credentials, region, proxy, endpoint override and trustAllCertificates options, but the consumer still uses them for its SQS client. The SQS client takes the region and the credentials of this client when the region option and the credentials options are not set. The endpoint does not close a client that is set or autowired. |  | EventBridgeClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the EventBridge client, and the SQS client of the consumer, use. The clients use a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the EventBridge client, and the SQS client of the consumer, use. The clients use a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the EventBridge client, and the SQS client of the consumer, use. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless eventbridgeClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless eventbridgeClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the EventBridge client, and the SQS client of the consumer, accept any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Eventbridge component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsEventbridgeOperation** (common) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#OPERATION) | 
The operation to perform, which replaces the operation option.

Enum values:

-   putRule
    
-   putTargets
    
-   removeTargets
    
-   deleteRule
    
-   enableRule
    
-   disableRule
    
-   describeRule
    
-   listRules
    
-   listTargetsByRule
    
-   listRuleNamesByTarget
    
-   putEvent
    





 |  | EventbridgeOperations |
| **CamelAwsEventbridgeRuleName** (common) Constant: [`RULE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#RULE_NAME) | The name of the rule, for the putRule, putTargets, removeTargets, deleteRule, enableRule, disableRule, describeRule and listTargetsByRule operations, which AWS rejects without it. putRule creates the rule, or updates the rule with this name. |  | String |
| **CamelAwsEventbridgeRuleNamePrefix** (common) Constant: [`RULE_NAME_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#RULE_NAME_PREFIX) | For listRules: list only the rules whose name starts with this prefix. If not set, all the rules of the event bus are listed. |  | String |
| **CamelAwsEventbridgeEventPattern** (common) Constant: [`EVENT_PATTERN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#EVENT_PATTERN) | For putRule: the event pattern of the rule, as JSON text. It replaces the eventPatternFile option, and putRule fails when neither is set. |  | String |
| **CamelAwsEventbridgeTargets** (common) Constant: [`TARGETS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#TARGETS) | For putTargets: the targets to add to the rule, as a collection of the Target of the AWS SDK. A target with the ID of a target of the rule replaces it. Required. |  | Collection |
| **CamelAwsEventbridgeTargetsIds** (common) Constant: [`TARGETS_IDS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#TARGETS_IDS) | For removeTargets: the IDs of the targets to remove from the rule. Required. |  | Collection |
| **CamelAwsEventbridgeTargetArn** (common) Constant: [`TARGET_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#TARGET_ARN) | For listRuleNamesByTarget: the ARN of the target, such as an SQS queue, whose rules to list. AWS rejects the request without it. |  | String |
| **CamelAwsEventbridgeResourcesArn** (common) Constant: [`EVENT_RESOURCES_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#EVENT_RESOURCES_ARN) | For putEvent: the ARNs of the AWS resources that the event concerns, as a comma-separated list. Optional: without it the event has no resources. |  | String |
| **CamelAwsEventbridgeSource** (common) Constant: [`EVENT_SOURCE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#EVENT_SOURCE) | For putEvent: the source of the event, which names the application that sends it, such as com.mycompany.myapp. Required. |  | String |
| **CamelAwsEventbridgeDetailType** (common) Constant: [`EVENT_DETAIL_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#EVENT_DETAIL_TYPE) | For putEvent: the detail type of the event, free-form text that tells, together with the source, what kind of event it is. Required. |  | String |
| **CamelAwsEventbridgeNextToken** (listRules listTargetsByRule listRuleNamesByTarget) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#NEXT_TOKEN) | The token of the page of results to get, from this header of the previous response. The producer sets it to the token of the next page, or to null on the last page. |  | String |
| **CamelAwsEventbridgeLimit** (listRules listTargetsByRule listRuleNamesByTarget) Constant: [`LIMIT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#LIMIT) | The maximum number of results on one page, from 1 to 100. |  | Integer |
| **CamelAwsEventbridgeIsTruncated** (listRules listTargetsByRule listRuleNamesByTarget) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#IS_TRUNCATED) | Set by the producer: true when there are more results, which the CamelAwsEventbridgeNextToken header gets. |  | Boolean |
| **CamelAwsEventbridgeRuleArn** (putRule describeRule) Constant: [`RULE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#RULE_ARN) | The Amazon Resource Name (ARN) of the rule. |  | String |
| **CamelAwsEventbridgeFailedEntryCount** (putEvent putTargets removeTargets) Constant: [`FAILED_ENTRY_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#FAILED_ENTRY_COUNT) | The number of failed entries in the response. The putEvent operation fails the exchange when an entry failed. |  | Integer |
| **CamelAwsEventbridgeMessageId** (consumer) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#MESSAGE_ID) | The ID of the SQS message that carried the event. |  | String |
| **CamelAwsEventbridgeReceiptHandle** (consumer) Constant: [`RECEIPT_HANDLE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-eventbridge/latest/org/apache/camel/component/aws2/eventbridge/EventbridgeConstants.html#RECEIPT_HANDLE) | The receipt handle of the SQS message, with which the consumer deletes the message from the queue when the exchange completes. |  | String |

## Message Body

The message body at each side of the AWS Eventbridge component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` (`java.lang.String`) | The event as JSON text, one message per event the rule sends to the SQS queue of the consumer: the envelope of EventBridge, with the data of the event in its detail field, and the id of the SQS message in a header. |
| **Producer input** | `any` | 
Not used by putRule, the default, and the other operations, which take their input from headers and the eventPatternFile option. putEvent sends the body as the detail of the event, which must be a JSON object as text: bytes, a stream or a file are read as text, a Map or a POJO is sent as its toString(), so marshal it first, and no body fails. With pojoRequest=true the request of the AWS SDK, such as a PutEventsRequest.

-   With `operation=putEvent`: `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation: a PutRuleResponse for putRule, the default, and a PutEventsResponse for putEvent. An event that AWS rejects, such as one whose detail is not a JSON object, fails the exchange with the error code and message of the rejected event. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).