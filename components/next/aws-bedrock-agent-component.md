# AWS Bedrock Agent

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Load new and changed documents into a knowledge base of Amazon Bedrock, and see when this is done.

-   **Category**: AI, Cloud
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 4.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws-bedrock.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws-bedrock.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws-bedrock</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws-bedrock-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws-bedrock</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws-bedrock` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (42) | [Component Options](#_generated_component) (26) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

## Example

A knowledge base does not see new files in its bucket by itself. You start a job that loads them. This route does it each night:

**Java**

```java
from("quartz:load?cron=0 0 2 * * ?")
    .to("aws-bedrock-agent:docs?operation=startIngestionJob"
        + "&knowledgeBaseId=KB12345678&dataSourceId=DS12345678")
    .log("Started the job ${body}");
```

**XML**

```xml
<route>
  <from uri="quartz:load?cron=0 0 2 * * ?"/>
  <to uri="aws-bedrock-agent:docs?operation=startIngestionJob&amp;knowledgeBaseId=KB12345678&amp;dataSourceId=DS12345678"/>
  <log message="Started the job ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: quartz:load
      parameters:
        cron: "0 0 2 * * ?"
      steps:
        - to:
            uri: aws-bedrock-agent:docs
            parameters:
              operation: startIngestionJob
              knowledgeBaseId: KB12345678
              dataSourceId: DS12345678
        - log:
            message: "Started the job ${body}"
```

The data source is the place where the documents are, such as a bucket in S3. The body is then the ID of the job. The job runs in the background, and the route goes on at once. The word `docs` after the colon is only a label.

> **Note**
> This component only works with these jobs. To ask questions to the knowledge base, use [AWS Bedrock Agent Runtime](aws-bedrock-agent-runtime-component.md).

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws-bedrock-agent.use-default-credentials-provider = true
camel.component.aws-bedrock-agent.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `bedrock:StartIngestionJob`, `bedrock:GetIngestionJob` and `bedrock:ListIngestionJobs`.

## Wait Until the Job Is Done

Put the ID of the job into the header `CamelAwsBedrockAgentIngestionJobId`, and ask for the state until it is done:

**Java**

```java
from("direct:loadAndWait")
    .to("aws-bedrock-agent:docs?operation=startIngestionJob"
        + "&knowledgeBaseId=KB12345678&dataSourceId=DS12345678")
    .setHeader("CamelAwsBedrockAgentIngestionJobId", body())
    .setHeader("CamelAwsBedrockAgentIngestionJobStatus",
        constant("STARTING"))
    .loopDoWhile(simple("${header.CamelAwsBedrockAgentIngestionJobStatus}"
            + " in 'STARTING,IN_PROGRESS,STOPPING'"))
        .delay(5000).end()
        .to("aws-bedrock-agent:docs?operation=getIngestionJob"
            + "&knowledgeBaseId=KB12345678&dataSourceId=DS12345678")
    .end()
    .log("${header.CamelAwsBedrockAgentIngestionJobStatus}");
```

**XML**

```xml
<route>
  <from uri="direct:loadAndWait"/>
  <to uri="aws-bedrock-agent:docs?operation=startIngestionJob&amp;knowledgeBaseId=KB12345678&amp;dataSourceId=DS12345678"/>
  <setHeader name="CamelAwsBedrockAgentIngestionJobId">
    <simple>${body}</simple>
  </setHeader>
  <setHeader name="CamelAwsBedrockAgentIngestionJobStatus">
    <constant>STARTING</constant>
  </setHeader>
  <loop doWhile="true">
    <simple>${header.CamelAwsBedrockAgentIngestionJobStatus} in 'STARTING,IN_PROGRESS,STOPPING'</simple>
    <delay>
      <constant>5000</constant>
    </delay>
    <to uri="aws-bedrock-agent:docs?operation=getIngestionJob&amp;knowledgeBaseId=KB12345678&amp;dataSourceId=DS12345678"/>
  </loop>
  <log message="${header.CamelAwsBedrockAgentIngestionJobStatus}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:loadAndWait
      steps:
        - to:
            uri: aws-bedrock-agent:docs
            parameters:
              operation: startIngestionJob
              knowledgeBaseId: KB12345678
              dataSourceId: DS12345678
        - setHeader:
            name: CamelAwsBedrockAgentIngestionJobId
            expression:
              simple:
                expression: "${body}"
        - setHeader:
            name: CamelAwsBedrockAgentIngestionJobStatus
            expression:
              constant:
                expression: STARTING
        - loop:
            doWhile: true
            expression:
              simple:
                expression: "${header.CamelAwsBedrockAgentIngestionJobStatus} in 'STARTING,IN_PROGRESS,STOPPING'"
            steps:
              - delay:
                  expression:
                    constant:
                      expression: "5000"
              - to:
                  uri: aws-bedrock-agent:docs
                  parameters:
                    operation: getIngestionJob
                    knowledgeBaseId: KB12345678
                    dataSourceId: DS12345678
        - log:
            message: "${header.CamelAwsBedrockAgentIngestionJobStatus}"
```

> **Warning**
> A job that fails does **not** fail your route. At the end, the state is `COMPLETE`, `FAILED` or `STOPPED`. The reasons are in the header `CamelAwsBedrockAgentIngestionJobFailureReasons`.

With `COMPLETE`, some documents can still be missing. `${body.statistics.numberOfDocumentsFailed}` has their number.

## Watch a Job

The consumer looks at one job, again and again:

**Java**

```java
from("aws-bedrock-agent:docs?knowledgeBaseId=KB12345678"
        + "&dataSourceId=DS12345678&ingestionJobId=JOB1234567&delay=30000")
    .filter(simple("${header.CamelAwsBedrockAgentIngestionJobStatus}"
            + " == 'COMPLETE'"))
        .log("The documents are loaded");
```

**XML**

```xml
<route>
  <from uri="aws-bedrock-agent:docs?knowledgeBaseId=KB12345678&amp;dataSourceId=DS12345678&amp;ingestionJobId=JOB1234567&amp;delay=30000"/>
  <filter>
    <simple>${header.CamelAwsBedrockAgentIngestionJobStatus} == 'COMPLETE'</simple>
    <log message="The documents are loaded"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws-bedrock-agent:docs
      parameters:
        knowledgeBaseId: KB12345678
        dataSourceId: DS12345678
        ingestionJobId: JOB1234567
        delay: 30000
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.CamelAwsBedrockAgentIngestionJobStatus} == 'COMPLETE'"
            steps:
              - log:
                  message: "The documents are loaded"
```

The body is the `IngestionJob` of the AWS library.

> **Caution**
> You get a message on **each** look, also when nothing has changed, and also after the job is done. As the ID of the job is fixed in the endpoint, the loop above is the better choice for most routes.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsBedrockAgentOperation`. There is no default.

  
| Operation | What it does | The body |
| --- | --- | --- |
| `startIngestionJob` | Starts a job | The ID of the job |
| `getIngestionJob` | Shows one job | The `IngestionJob` of the AWS library |
| `listIngestionJobs` | Lists the jobs of a data source | A list of `IngestionJobSummary` |

The options `knowledgeBaseId`, `dataSourceId` and `ingestionJobId` say which ones. For one message, the headers `CamelAwsBedrockAgentKnowledgeBaseId`, `CamelAwsBedrockAgentDataSourceId` and `CamelAwsBedrockAgentIngestionJobId` replace them.

The list comes in pages. When there are more, the header `CamelAwsBedrockAgentNextToken` is set. Call the same step again to get the next page. On the last page, Camel removes the header. Set the size of a page with `CamelAwsBedrockAgentMaxResults`.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:failed")
    .setBody(constant(ListIngestionJobsRequest.builder()
        .knowledgeBaseId("KB12345678").dataSourceId("DS12345678")
        .filters(f -> f.attribute("STATUS").operator("EQ").values("FAILED"))
        .build()))
    .to("aws-bedrock-agent:docs?operation=listIngestionJobs"
        + "&pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client), with the option `bedrockAgentClient`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Bedrock Agent endpoint is configured using URI syntax:

```
aws-bedrock-agent:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (common) | **Required** A logical name of the endpoint, which you choose freely. The consumer and the producer do not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **dataSourceId** (common) | The ID of the data source of the knowledge base, which the ingestion jobs sync. The consumer and all the operations need it; the CamelAwsBedrockAgentDataSourceId header replaces it for the producer. Not used with pojoRequest. |  | String |
| **ingestionJobId** (common) | The ID of the ingestion job that the consumer polls and that getIngestionJob gets. The CamelAwsBedrockAgentIngestionJobId header replaces it for getIngestionJob. startIngestionJob and listIngestionJobs do not use it. |  | String |
| **knowledgeBaseId** (common) | The ID of the knowledge base of the ingestion jobs. The consumer and all the operations need it; the CamelAwsBedrockAgentKnowledgeBaseId header replaces it for the producer. Not used with pojoRequest. |  | String |
| **operation** (common) | 
The operation that the producer performs. The CamelAwsBedrockAgentOperation header replaces this option, and the producer fails when neither is set. The consumer does not use it: it gets the ingestion job of the ingestionJobId option in each poll.

Enum values:

-   startIngestionJob
    
-   listIngestionJobs
    
-   getIngestionJob
    





 |  | BedrockAgentOperations |
| **overrideEndpoint** (common) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (common) | Whether the body is the request object of the AWS SDK for the operation, a StartIngestionJobRequest, ListIngestionJobsRequest or GetIngestionJobRequest, which the producer sends as it is. The ID options and headers are then not used, and a body of another type fails the exchange. The consumer does not use it. | false | boolean |
| **profileCredentialsName** (common) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **region** (common) | 

The AWS region of Amazon Bedrock, as a region ID such as us-east-1, which is the value of Region.US\_EAST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

Enum values:

-   us-east-1
    
-   us-east-2
    
-   us-west-2
    
-   us-gov-west-1
    
-   ap-northeast-1
    
-   ap-northeast-2
    
-   ap-south-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   ca-central-1
    
-   eu-central-1
    
-   eu-central-2
    
-   eu-west-1
    
-   eu-west-2
    
-   eu-west-3
    
-   sa-east-1
    





 |  | String |
| **uriEndpointOverride** (common) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (common) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (common) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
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
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **bedrockAgentClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.bedrockagent.BedrockAgentClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | BedrockAgentClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Bedrock Agent connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Bedrock Agent connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Bedrock Agent uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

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
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is required, unless bedrockAgentClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is required, unless bedrockAgentClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Bedrock Agent trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws-bedrock-agent.`

All 26 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (common) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | BedrockAgentConfiguration |
| **dataSourceId** (common) | The ID of the data source of the knowledge base, which the ingestion jobs sync. The consumer and all the operations need it; the CamelAwsBedrockAgentDataSourceId header replaces it for the producer. Not used with pojoRequest. |  | String |
| **ingestionJobId** (common) | The ID of the ingestion job that the consumer polls and that getIngestionJob gets. The CamelAwsBedrockAgentIngestionJobId header replaces it for getIngestionJob. startIngestionJob and listIngestionJobs do not use it. |  | String |
| **knowledgeBaseId** (common) | The ID of the knowledge base of the ingestion jobs. The consumer and all the operations need it; the CamelAwsBedrockAgentKnowledgeBaseId header replaces it for the producer. Not used with pojoRequest. |  | String |
| **operation** (common) | 
The operation that the producer performs. The CamelAwsBedrockAgentOperation header replaces this option, and the producer fails when neither is set. The consumer does not use it: it gets the ingestion job of the ingestionJobId option in each poll.

Enum values:

-   startIngestionJob
    
-   listIngestionJobs
    
-   getIngestionJob
    





 |  | BedrockAgentOperations |
| **overrideEndpoint** (common) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (common) | Whether the body is the request object of the AWS SDK for the operation, a StartIngestionJobRequest, ListIngestionJobsRequest or GetIngestionJobRequest, which the producer sends as it is. The ID options and headers are then not used, and a body of another type fails the exchange. The consumer does not use it. | false | boolean |
| **profileCredentialsName** (common) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **region** (common) | 

The AWS region of Amazon Bedrock, as a region ID such as us-east-1, which is the value of Region.US\_EAST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

Enum values:

-   us-east-1
    
-   us-east-2
    
-   us-west-2
    
-   us-gov-west-1
    
-   ap-northeast-1
    
-   ap-northeast-2
    
-   ap-south-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   ca-central-1
    
-   eu-central-1
    
-   eu-central-2
    
-   eu-west-1
    
-   eu-west-2
    
-   eu-west-3
    
-   sa-east-1
    





 |  | String |
| **uriEndpointOverride** (common) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (common) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (common) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **bedrockAgentClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.bedrockagent.BedrockAgentClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | BedrockAgentClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Bedrock Agent connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Bedrock Agent connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Bedrock Agent uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is required, unless bedrockAgentClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is required, unless bedrockAgentClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP client of Bedrock Agent trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Bedrock Agent component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsBedrockAgentOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agent/BedrockAgentConstants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   startIngestionJob
    
-   listIngestionJobs
    
-   getIngestionJob
    





 |  | BedrockAgentOperations |
| **CamelAwsBedrockAgentDataSourceId** (producer) Constant: [`DATASOURCE_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agent/BedrockAgentConstants.html#DATASOURCE_ID) | The ID of the data source for the producer. It replaces the dataSourceId option. |  | String |
| **CamelAwsBedrockAgentKnowledgeBaseId** (producer) Constant: [`KNOWLEDGE_BASE_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agent/BedrockAgentConstants.html#KNOWLEDGE_BASE_ID) | The ID of the knowledge base for the producer. It replaces the knowledgeBaseId option. |  | String |
| **CamelAwsBedrockAgentIngestionJobId** (producer) Constant: [`INGESTION_JOB_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agent/BedrockAgentConstants.html#INGESTION_JOB_ID) | The ID of the ingestion job for getIngestionJob. It replaces the ingestionJobId option. |  | String |
| **CamelAwsBedrockAgentIngestionJobStatus** (common) Constant: [`INGESTION_JOB_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agent/BedrockAgentConstants.html#INGESTION_JOB_STATUS) | 

The status of the ingestion job, such as STARTING, IN\_PROGRESS, COMPLETE or FAILED. Set by the consumer and by getIngestionJob.

Enum values:

-   STARTING
    
-   IN\_PROGRESS
    
-   COMPLETE
    
-   FAILED
    
-   STOPPING
    
-   STOPPED
    
-   null
    





 |  | IngestionJobStatus |
| **CamelAwsBedrockAgentIngestionJobFailureReasons** (common) Constant: [`INGESTION_JOB_FAILURE_REASONS`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agent/BedrockAgentConstants.html#INGESTION_JOB_FAILURE_REASONS) | The failure reasons of the ingestion job, set by the consumer and by the getIngestionJob operation when the job has failure reasons. |  | List |
| **CamelAwsBedrockAgentMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agent/BedrockAgentConstants.html#MAX_RESULTS) | The maximum number of ingestion jobs that listIngestionJobs returns in one page. If not set, Amazon Bedrock uses its default. |  | Integer |
| **CamelAwsBedrockAgentNextToken** (producer) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agent/BedrockAgentConstants.html#NEXT_TOKEN) | The token of the next page of the ingestion jobs of listIngestionJobs. Set it to get that page; listIngestionJobs sets it when there are more ingestion jobs, and removes it when there are none. |  | String |

## Message Body

The message body at each side of the AWS Bedrock Agent component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`software.amazon.awssdk.services.bedrockagent.model.IngestionJob`) | The ingestion job of the knowledgeBaseId, dataSourceId and ingestionJobId options, one message per poll, also when the job did not change, with its status in the CamelAwsBedrockAgentIngestionJobStatus header. |
| **Producer input** | `any` | 
Not used: the knowledge base, the data source and the ingestion job come from the options, or from headers such as CamelAwsBedrockAgentKnowledgeBaseId, which override the options. With pojoRequest=true the request of the AWS SDK for the operation, such as a StartIngestionJobRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` (`software.amazon.awssdk.services.bedrockagent.model.IngestionJob`) | 

The id of the ingestion job as text for startIngestionJob, a List of IngestionJobSummary for listIngestionJobs, and the IngestionJob for getIngestionJob, with its status in the CamelAwsBedrockAgentIngestionJobStatus header.

-   With `operation=startIngestionJob`: `text` (`java.lang.String`)
    
-   With `operation=listIngestionJobs`: `list` (`java.util.List<software.amazon.awssdk.services.bedrockagent.model.IngestionJobSummary>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).