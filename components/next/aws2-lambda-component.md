# AWS Lambda

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Call a function in AWS Lambda from a route. You can also create, update and delete functions.

-   **Category**: Cloud, Serverless
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.2
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-lambda.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-lambda.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws lambda` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-lambda</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-lambda-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-lambda</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-lambda` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (25) | [Message Headers](#_generated_headers) (58) | [Message Body](#_generated_body)

## Example

This route calls the function `greet`, and logs its answer:

**Java**

```java
from("direct:greet")
    .to("aws2-lambda:greet")
    .log("The function says: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:greet"/>
  <to uri="aws2-lambda:greet"/>
  <log message="The function says: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:greet
      steps:
        - to:
            uri: aws2-lambda:greet
        - log:
            message: "The function says: ${body}"
```

The body of your message is the input of the function. Most functions want JSON, so turn a `Map` or a Java object into JSON first, with a `marshal`. Text, bytes and streams are sent as they are.

The answer is the new body, as a text. Turn it from JSON into a `Map` with an `unmarshal`.

In place of the name, you can use the ARN. To call a version or an alias, add it after a colon, such as `aws2-lambda:greet:prod`.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-lambda.use-default-credentials-provider = true
camel.component.aws2-lambda.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right `lambda:InvokeFunction`.

## When the Function Fails

> **Warning**
> When your function ends with an error, **the route goes on**. The body is then the error as JSON, and the header `CamelAwsLambdaFunctionError` is set.

So check the header, and fail the route yourself when you need to:

**Java**

```java
from("direct:greetSafely")
    .to("aws2-lambda:greet")
    .filter(header("CamelAwsLambdaFunctionError").isNotNull())
        .throwException(IllegalStateException.class,
            "greet failed: ${body}")
    .end()
    .log("The function says: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:greetSafely"/>
  <to uri="aws2-lambda:greet"/>
  <filter>
    <simple>${header.CamelAwsLambdaFunctionError} != null</simple>
    <throwException exceptionType="java.lang.IllegalStateException"
                    message="greet failed: ${body}"/>
  </filter>
  <log message="The function says: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:greetSafely
      steps:
        - to:
            uri: aws2-lambda:greet
        - filter:
            expression:
              simple:
                expression: "${header.CamelAwsLambdaFunctionError} != null"
            steps:
              - throwException:
                  exceptionType: java.lang.IllegalStateException
                  message: "greet failed: ${body}"
        - log:
            message: "The function says: ${body}"
```

When AWS does not run the function at all, such as because it does not exist, or you have no right to call it, the route fails without this check.

## Do Not Wait for the Answer

By default, your route waits until the function is done. With `invocationType=Event`, it goes on at once:

**Java**

```java
from("direct:later")
    .to("aws2-lambda:greet?invocationType=Event");
```

**XML**

```xml
<route>
  <from uri="direct:later"/>
  <to uri="aws2-lambda:greet?invocationType=Event"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:later
      steps:
        - to:
            uri: aws2-lambda:greet
            parameters:
              invocationType: Event
```

Lambda puts the call into a queue, and tries it again when the function fails. The body is then empty, and the header `CamelAwsLambdaStatusCode` is `202`. You do not get the answer.

With `invocationType=DryRun`, Lambda only checks if you may call the function.

To see what the function has written to its log, set `logType=Tail`. The last 4 KB are in the header `CamelAwsLambdaLogResult`, in Base64.

## Create and Update a Function

This route takes a zip file with a function for Node.js, and creates the function `greet`:

**Java**

```java
from("file:functions?fileName=greet.zip")
    .setHeader("CamelAwsLambdaRuntime", constant("nodejs22.x"))
    .setHeader("CamelAwsLambdaHandler", constant("greet.handler"))
    .setHeader("CamelAwsLambdaRole", constant("arn:aws:iam::123456789012:role/greet"))
    .to("aws2-lambda:greet?operation=createFunction");
```

**XML**

```xml
<route>
  <from uri="file:functions?fileName=greet.zip"/>
  <setHeader name="CamelAwsLambdaRuntime">
    <constant>nodejs22.x</constant>
  </setHeader>
  <setHeader name="CamelAwsLambdaHandler">
    <constant>greet.handler</constant>
  </setHeader>
  <setHeader name="CamelAwsLambdaRole">
    <constant>arn:aws:iam::123456789012:role/greet</constant>
  </setHeader>
  <to uri="aws2-lambda:greet?operation=createFunction"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:functions
      parameters:
        fileName: greet.zip
      steps:
        - setHeader:
            name: CamelAwsLambdaRuntime
            expression:
              constant:
                expression: nodejs22.x
        - setHeader:
            name: CamelAwsLambdaHandler
            expression:
              constant:
                expression: greet.handler
        - setHeader:
            name: CamelAwsLambdaRole
            expression:
              constant:
                expression: "arn:aws:iam::123456789012:role/greet"
        - to:
            uri: aws2-lambda:greet
            parameters:
              operation: createFunction
```

The handler is the name of the file in the zip, and the name of the function in it. The role is the one that the function runs with. It needs at least the policy `AWSLambdaBasicExecutionRole`.

To take the zip file from a bucket, set the headers `CamelAwsLambdaS3Bucket` and `CamelAwsLambdaS3Key`, and Camel does not look at the body.

`operation=updateFunction` takes the new code in the same way.

The header `CamelAwsLambdaZipFile` can have the name of a local zip file. It works only with `allowZipFileFromHeader=true`, so that a sender cannot make your application upload its files.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsLambdaOperation`. The names of all headers start with `CamelAwsLambda`, which is left out here. The answer of AWS is the new body, as an object of the AWS library.

 
| Operation | Headers that it reads |
| --- | --- |
| **Functions** |
| `invokeFunction` | `InvocationType`, `LogType` |
| `createFunction` | `Runtime`, `Handler` and `Role`, and if you like `Description`, `MemorySize`, `Timeout`, `EnvironmentVariables` and others |
| `updateFunction` | The new code, as above |
| `getFunction`, `deleteFunction` |  |
| `listFunctions` | `MaxItems`, `Marker` |
| **Settings** |
| `getFunctionConfiguration` |  |
| `updateFunctionConfiguration` | `FunctionMemorySize` (in MB), `FunctionTimeout` (in seconds), `FunctionRuntime`, `FunctionHandler`, `Description`, `Role`, `EnvironmentVariables` |
| **Versions and aliases** |
| `publishVersion` | `VersionDescription`, `VersionRevisionId` |
| `listVersions` | `MaxItems`, `Marker` |
| `createAlias` | `AliasFunctionName`, `FunctionVersion`, `AliasFunctionDescription` |
| `getAlias`, `deleteAlias` | `AliasFunctionName` |
| `listAliases` | `FunctionVersion`, `MaxItems`, `Marker` |
| **A web address for a function** |
| `createFunctionUrlConfig`, `updateFunctionUrlConfig` | `FunctionUrlAuthType`, which is `NONE` for everybody, or `AWS_IAM` for users of AWS with the right to call it. For browsers, also `FunctionUrlCorsAllowOrigins`, `FunctionUrlCorsAllowMethods` and the other `FunctionUrlCors...` headers, with lists. Afterwards, `FunctionUrl` has the address |
| `getFunctionUrlConfig`, `deleteFunctionUrlConfig` |  |
| `listFunctionUrlConfigs` | `MaxItems`, `Marker` |
| **How often it may run at the same time** |
| `putFunctionConcurrency` | `ReservedConcurrentExecutions` |
| `getFunctionConcurrency`, `deleteFunctionConcurrency` |  |
| **Who may call it** |
| `addPermission` | `StatementId` (a name that you choose), `Action` such as `lambda:InvokeFunction`, `Principal` such as `s3.amazonaws.com`, `SourceArn`, `SourceAccount` |
| `removePermission` | `StatementId` |
| `getPolicy` |  |
| **Event sources, such as an SQS queue that starts the function** |
| `createEventSourceMapping` | `EventSourceArn`, `EventSourceBatchSize` |
| `deleteEventSourceMapping` | `EventSourceUuid` |
| `listEventSourceMapping` | `MaxItems`, `Marker` |
| **Tags** |
| `listTags` | `ResourceArn` |
| `tagResource` | `ResourceArn`, `ResourceTags` |
| `untagResource` | `ResourceArn`, `ResourceTagKeys` |

A list comes in pages. When the header `CamelAwsLambdaIsTruncated` is `true`, call it again, with the header `CamelAwsLambdaMarker` that the last call has set.

This route lets a bucket call the function:

**Java**

```java
from("direct:allowBucket")
    .setHeader("CamelAwsLambdaStatementId", constant("from-my-bucket"))
    .setHeader("CamelAwsLambdaAction", constant("lambda:InvokeFunction"))
    .setHeader("CamelAwsLambdaPrincipal", constant("s3.amazonaws.com"))
    .setHeader("CamelAwsLambdaSourceArn", constant("arn:aws:s3:::my-bucket"))
    .to("aws2-lambda:greet?operation=addPermission");
```

**XML**

```xml
<route>
  <from uri="direct:allowBucket"/>
  <setHeader name="CamelAwsLambdaStatementId">
    <constant>from-my-bucket</constant>
  </setHeader>
  <setHeader name="CamelAwsLambdaAction">
    <constant>lambda:InvokeFunction</constant>
  </setHeader>
  <setHeader name="CamelAwsLambdaPrincipal">
    <constant>s3.amazonaws.com</constant>
  </setHeader>
  <setHeader name="CamelAwsLambdaSourceArn">
    <constant>arn:aws:s3:::my-bucket</constant>
  </setHeader>
  <to uri="aws2-lambda:greet?operation=addPermission"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:allowBucket
      steps:
        - setHeader:
            name: CamelAwsLambdaStatementId
            expression:
              constant:
                expression: from-my-bucket
        - setHeader:
            name: CamelAwsLambdaAction
            expression:
              constant:
                expression: "lambda:InvokeFunction"
        - setHeader:
            name: CamelAwsLambdaPrincipal
            expression:
              constant:
                expression: s3.amazonaws.com
        - setHeader:
            name: CamelAwsLambdaSourceArn
            expression:
              constant:
                expression: "arn:aws:s3:::my-bucket"
        - to:
            uri: aws2-lambda:greet
            parameters:
              operation: addPermission
```

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:versions")
    .setBody(constant(ListVersionsByFunctionRequest.builder()
        .functionName("greet").maxItems(5).build()))
    .to("aws2-lambda:greet?operation=listVersions&pojoRequest=true")
    .log("${body.versions.size} versions");
```

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like AWS. It needs Docker:

```bash
camel infra run aws lambda --background
```

Tell Camel to use it:

```properties
camel.component.aws2-lambda.access-key = accesskey
camel.component.aws2-lambda.secret-key = secretkey
camel.component.aws2-lambda.region = us-east-1
camel.component.aws2-lambda.override-endpoint = true
camel.component.aws2-lambda.uri-endpoint-override = http://localhost:4566
```

This server can create, change and list functions, but **it does not run them**: a call gives an error of the function, as described in [When the Function Fails](#_when_the_function_fails). For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Lambda endpoint is configured using URI syntax:

```
aws2-lambda:function
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **function** (producer) | **Required** The name or ARN of the Lambda function that the operation works on, for example my-function or arn:aws:lambda:us-east-1:123456789012:function:my-function. For invokeFunction, a version or alias can follow after a colon, such as my-function:prod. listFunctions, deleteEventSourceMapping, listTags, tagResource and untagResource do not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **invocationType** (producer) | 
How invokeFunction invokes the function. RequestResponse waits until the function has finished and gives its result. Event queues the event for an asynchronous invocation and answers at once with status code 202 and an empty body. DryRun only checks that the function can be invoked (status code 204). The CamelAwsLambdaInvocationType header overrides it per message. Not used with pojoRequest.

Enum values:

-   RequestResponse
    
-   Event
    
-   DryRun
    





 | RequestResponse | String |
| **logType** (producer) | 

Set to Tail to get the last 4 KB of the execution log of a RequestResponse invocation in the CamelAwsLambdaLogResult header (base64-encoded). The CamelAwsLambdaLogType header overrides it per message. Not used with pojoRequest.

Enum values:

-   None
    
-   Tail
    





 | None | String |
| **operation** (producer) | 

The operation that the producer performs. The CamelAwsLambdaOperation header replaces this option.

Enum values:

-   listFunctions
    
-   getFunction
    
-   createAlias
    
-   deleteAlias
    
-   getAlias
    
-   listAliases
    
-   createFunction
    
-   deleteFunction
    
-   invokeFunction
    
-   updateFunction
    
-   createEventSourceMapping
    
-   deleteEventSourceMapping
    
-   listEventSourceMapping
    
-   listTags
    
-   tagResource
    
-   untagResource
    
-   publishVersion
    
-   listVersions
    
-   createFunctionUrlConfig
    
-   getFunctionUrlConfig
    
-   updateFunctionUrlConfig
    
-   deleteFunctionUrlConfig
    
-   listFunctionUrlConfigs
    
-   getFunctionConfiguration
    
-   updateFunctionConfiguration
    
-   putFunctionConcurrency
    
-   deleteFunctionConcurrency
    
-   getFunctionConcurrency
    
-   addPermission
    
-   removePermission
    
-   getPolicy
    





 | invokeFunction | Lambda2Operations |
| **overrideEndpoint** (producer) | Whether the Lambda client sends the requests to the URI of the uriEndpointOverride option instead of the Lambda endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request of the AWS SDK for the operation, such as an InvokeRequest for invokeFunction or a CreateFunctionRequest for createFunction. If true, the producer sends that request as it is, without the function of the endpoint, the invocationType and logType options or the headers, and a body of another type fails. If false, the producer builds the request from the endpoint, its options and the headers. | false | boolean |
| **region** (producer) | 

The ID of the AWS region of the Lambda service, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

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
| **uriEndpointOverride** (producer) | The URI that the Lambda client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **awsLambdaClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.lambda.LambdaClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | LambdaClient |
| **proxyHost** (proxy) | The host name of the proxy that the Lambda client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the Lambda client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the Lambda client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless awsLambdaClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **allowZipFileFromHeader** (security) | Whether createFunction and updateFunction may take the code of the function from the local .zip file named by the CamelAwsLambdaZipFile header. Disabled by default, and then a message with this header fails; set the file as the message body instead. Enable it only when the source of the header is trusted, since it lets a message choose the local file that is uploaded. | false | boolean |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless awsLambdaClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the Lambda client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-lambda.`

All 25 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | Lambda2Configuration |
| **invocationType** (producer) | 
How invokeFunction invokes the function. RequestResponse waits until the function has finished and gives its result. Event queues the event for an asynchronous invocation and answers at once with status code 202 and an empty body. DryRun only checks that the function can be invoked (status code 204). The CamelAwsLambdaInvocationType header overrides it per message. Not used with pojoRequest.

Enum values:

-   RequestResponse
    
-   Event
    
-   DryRun
    





 | RequestResponse | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **logType** (producer) | 

Set to Tail to get the last 4 KB of the execution log of a RequestResponse invocation in the CamelAwsLambdaLogResult header (base64-encoded). The CamelAwsLambdaLogType header overrides it per message. Not used with pojoRequest.

Enum values:

-   None
    
-   Tail
    





 | None | String |
| **operation** (producer) | 

The operation that the producer performs. The CamelAwsLambdaOperation header replaces this option.

Enum values:

-   listFunctions
    
-   getFunction
    
-   createAlias
    
-   deleteAlias
    
-   getAlias
    
-   listAliases
    
-   createFunction
    
-   deleteFunction
    
-   invokeFunction
    
-   updateFunction
    
-   createEventSourceMapping
    
-   deleteEventSourceMapping
    
-   listEventSourceMapping
    
-   listTags
    
-   tagResource
    
-   untagResource
    
-   publishVersion
    
-   listVersions
    
-   createFunctionUrlConfig
    
-   getFunctionUrlConfig
    
-   updateFunctionUrlConfig
    
-   deleteFunctionUrlConfig
    
-   listFunctionUrlConfigs
    
-   getFunctionConfiguration
    
-   updateFunctionConfiguration
    
-   putFunctionConcurrency
    
-   deleteFunctionConcurrency
    
-   getFunctionConcurrency
    
-   addPermission
    
-   removePermission
    
-   getPolicy
    





 | invokeFunction | Lambda2Operations |
| **overrideEndpoint** (producer) | Whether the Lambda client sends the requests to the URI of the uriEndpointOverride option instead of the Lambda endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request of the AWS SDK for the operation, such as an InvokeRequest for invokeFunction or a CreateFunctionRequest for createFunction. If true, the producer sends that request as it is, without the function of the endpoint, the invocationType and logType options or the headers, and a body of another type fails. If false, the producer builds the request from the endpoint, its options and the headers. | false | boolean |
| **region** (producer) | 

The ID of the AWS region of the Lambda service, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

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
| **uriEndpointOverride** (producer) | The URI that the Lambda client sends the requests to, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **awsLambdaClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.lambda.LambdaClient, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The endpoint does not close a client that is set or autowired. |  | LambdaClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the Lambda client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the Lambda client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the Lambda client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless awsLambdaClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **allowZipFileFromHeader** (security) | Whether createFunction and updateFunction may take the code of the function from the local .zip file named by the CamelAwsLambdaZipFile header. Disabled by default, and then a message with this header fails; set the file as the message body instead. Enable it only when the source of the header is trusted, since it lets a message choose the local file that is uploaded. | false | boolean |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless awsLambdaClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the Lambda client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Lambda component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsLambdaOperation** (all) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#OPERATION) | 
**Required** The operation to perform. It replaces the operation option of the endpoint.

Enum values:

-   listFunctions
    
-   getFunction
    
-   createAlias
    
-   deleteAlias
    
-   getAlias
    
-   listAliases
    
-   createFunction
    
-   deleteFunction
    
-   invokeFunction
    
-   updateFunction
    
-   createEventSourceMapping
    
-   deleteEventSourceMapping
    
-   listEventSourceMapping
    
-   listTags
    
-   tagResource
    
-   untagResource
    
-   publishVersion
    
-   listVersions
    
-   createFunctionUrlConfig
    
-   getFunctionUrlConfig
    
-   updateFunctionUrlConfig
    
-   deleteFunctionUrlConfig
    
-   listFunctionUrlConfigs
    
-   getFunctionConfiguration
    
-   updateFunctionConfiguration
    
-   putFunctionConcurrency
    
-   deleteFunctionConcurrency
    
-   getFunctionConcurrency
    
-   addPermission
    
-   removePermission
    
-   getPolicy
    





 |  | Lambda2Operations |
| **CamelAwsLambdaS3Bucket** (createFunction) Constant: [`S3_BUCKET`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#S3_BUCKET) | The name of the Amazon S3 bucket that holds the deployment package (the .zip file) of the function, used together with CamelAwsLambdaS3Key. The bucket must be in the same AWS region as the function. updateFunction uses it too. It cannot be combined with CamelAwsLambdaZipFile. |  | String |
| **CamelAwsLambdaS3Key** (createFunction) Constant: [`S3_KEY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#S3_KEY) | The key of the Amazon S3 object that is the deployment package (the .zip file) of the function, used together with CamelAwsLambdaS3Bucket. updateFunction uses it too. |  | String |
| **CamelAwsLambdaS3ObjectVersion** (createFunction) Constant: [`S3_OBJECT_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#S3_OBJECT_VERSION) | The version of the Amazon S3 object of the deployment package, for a versioned bucket. It needs CamelAwsLambdaS3Bucket and CamelAwsLambdaS3Key. updateFunction uses it too. |  | String |
| **CamelAwsLambdaZipFile** (createFunction) Constant: [`ZIP_FILE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#ZIP_FILE) | The path of a local .zip file that is the deployment package of the function. updateFunction uses it too. It is used only when the allowZipFileFromHeader option is true; otherwise a message with this header fails. It cannot be combined with the S3 headers. Without this header and the S3 headers, the message body is the .zip file. |  | String |
| **CamelAwsLambdaDescription** (createFunction) Constant: [`DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#DESCRIPTION) | The description of the function. updateFunctionConfiguration uses it too. |  | String |
| **CamelAwsLambdaRole** (createFunction) Constant: [`ROLE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#ROLE) | **Required** The ARN of the execution role of the function: the IAM role that Lambda assumes to run the function and access other AWS resources. updateFunctionConfiguration uses it too, where it is optional. |  | String |
| **CamelAwsLambdaRuntime** (createFunction) Constant: [`RUNTIME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#RUNTIME) | **Required** The identifier of the runtime of the function, for example nodejs22.x, java21 or python3.13. |  | String |
| **CamelAwsLambdaHandler** (createFunction) Constant: [`HANDLER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#HANDLER) | **Required** The method in the code that Lambda calls to run the function. For Node.js it is file-name.export-name, for example index.handler; for Java it is package.Class::method or package.Class. |  | String |
| **CamelAwsLambdaTargetArn** (createFunction) Constant: [`TARGET_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#TARGET_ARN) | The ARN of the Amazon SQS queue or Amazon SNS topic that is the dead-letter queue of the function: Lambda sends to it the events of asynchronous invocations that fail. |  | String |
| **CamelAwsLambdaMemorySize** (createFunction) Constant: [`MEMORY_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#MEMORY_SIZE) | The amount of memory, in MB, available to the function at runtime. More memory also gives the function more CPU. The value can be any multiple of 1 MB; Lambda uses 128 MB if not set. |  | Integer |
| **CamelAwsLambdaKMSKeyArn** (createFunction) Constant: [`KMS_KEY_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#KMS_KEY_ARN) | The ARN of the AWS KMS customer managed key that encrypts the environment variables of the function. If not set, Lambda uses an AWS owned key or an AWS managed key. |  | String |
| **CamelAwsLambdaEnvironmentVariables** (createFunction) Constant: [`ENVIRONMENT_VARIABLES`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#ENVIRONMENT_VARIABLES) | The environment variables of the function, as a Map of names to values. updateFunctionConfiguration uses it too. |  | Map |
| **CamelAwsLambdaPublish** (createFunction updateFunction) Constant: [`PUBLISH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#PUBLISH) | Whether to publish a version of the function: for createFunction, the first version, together with the function; for updateFunction, a new version after the code is updated. |  | Boolean |
| **CamelAwsLambdaTimeout** (createFunction) Constant: [`TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#TIMEOUT) | The time, in seconds, that Lambda allows the function to run before it stops it. The default is 3 seconds and the maximum is 900 seconds. |  | Integer |
| **CamelAwsLambdaTags** (createFunction) Constant: [`TAGS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#TAGS) | The tags of the new function, as a Map of keys to values. |  | Map |
| **CamelAwsLambdaTracingConfig** (createFunction) Constant: [`TRACING_CONFIG`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#TRACING_CONFIG) | The AWS X-Ray tracing mode of the function: Active or PassThrough. |  | String |
| **CamelAwsLambdaSecurityGroupIds** (createFunction) Constant: [`SECURITY_GROUP_IDS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#SECURITY_GROUP_IDS) | The IDs of the security groups of the function in a VPC, as a List. Set it, together with CamelAwsLambdaSubnetIds, to connect the function to a VPC. |  | List |
| **CamelAwsLambdaSubnetIds** (createFunction) Constant: [`SUBNET_IDS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#SUBNET_IDS) | The IDs of the subnets of the function in a VPC, as a List. Set it, together with CamelAwsLambdaSecurityGroupIds, to connect the function to a VPC. |  | List |
| **CamelAwsLambdaEventSourceArn** (createEventSourceMapping) Constant: [`EVENT_SOURCE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#EVENT_SOURCE_ARN) | The ARN of the event source, for example of an Amazon SQS queue, an Amazon Kinesis stream or a DynamoDB stream. Required. |  | String |
| **CamelAwsLambdaEventSourceBatchSize** (createEventSourceMapping) Constant: [`EVENT_SOURCE_BATCH_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#EVENT_SOURCE_BATCH_SIZE) | The maximum number of records in each batch that Lambda reads from the stream or queue and sends to the function. If not set, Lambda uses the default of the event source, for example 10 for Amazon SQS and 100 for Amazon Kinesis. |  | Integer |
| **CamelAwsLambdaEventSourceUuid** (deleteEventSourceMapping) Constant: [`EVENT_SOURCE_UUID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#EVENT_SOURCE_UUID) | The UUID of the event source mapping to delete. Required. |  | String |
| **CamelAwsLambdaResourceArn** (listTags tagResource untagResource) Constant: [`RESOURCE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#RESOURCE_ARN) | The ARN of the function whose tags to list, add or remove. Required. Lambda does not support tags on an alias or a version. |  | String |
| **CamelAwsLambdaResourceTags** (tagResource) Constant: [`RESOURCE_TAGS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#RESOURCE_TAGS) | The tags to add to the function, as a Map of keys to values. Required. |  | Map |
| **CamelAwsLambdaResourceTagKeys** (untagResource) Constant: [`RESOURCE_TAG_KEYS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#RESOURCE_TAG_KEYS) | The keys of the tags to remove from the function, as a List. Required. |  | List |
| **CamelAwsLambdaVersionDescription** (publishVersion) Constant: [`VERSION_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#VERSION_DESCRIPTION) | The description of the version. If not set, the version has the description of the function. |  | String |
| **CamelAwsLambdaVersionRevisionId** (publishVersion) Constant: [`VERSION_REVISION_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#VERSION_REVISION_ID) | Publish the version only if the revision ID of the function matches this ID, so that no version is published when the function configuration changed since you last read it. |  | String |
| **CamelAwsLambdaFunctionVersion** (createAlias listAliases) Constant: [`FUNCTION_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_VERSION) | For createAlias, the function version that the alias points to, which is required. For listAliases, only the aliases that point to this version are listed. |  | String |
| **CamelAwsLambdaAliasFunctionName** (createAlias deleteAlias getAlias) Constant: [`FUNCTION_ALIAS_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_ALIAS_NAME) | **Required** The name of the alias. Required. |  | String |
| **CamelAwsLambdaAliasFunctionDescription** (createAlias) Constant: [`FUNCTION_ALIAS_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_ALIAS_DESCRIPTION) | The description of the alias. |  | String |
| **CamelAwsLambdaMarker** (listFunctions listVersions listAliases listEventSourceMapping listTags) Constant: [`MARKER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#MARKER) | The pagination token. Set it to the value of this header that a previous list returned, to get the next page. listFunctions, listVersions, listAliases, listEventSourceMapping and listFunctionUrlConfigs set it to the token of the next page, or to null when there are no more results. |  | String |
| **CamelAwsLambdaMaxItems** (listFunctions listVersions listAliases listEventSourceMapping) Constant: [`MAX_ITEMS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#MAX_ITEMS) | The maximum number of items to return. listFunctions, listVersions and listFunctionUrlConfigs return at most 50 items per call, even if this value is higher. |  | Integer |
| **CamelAwsLambdaIsTruncated** (listFunctions listVersions listAliases listEventSourceMapping) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#IS_TRUNCATED) | Whether more results are available: true when the response has the token of a next page in CamelAwsLambdaMarker. |  | Boolean |
| **CamelAwsLambdaFunctionArn** (createFunction getFunction publishVersion createAlias getAlias) Constant: [`FUNCTION_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_ARN) | The ARN of the function, set by createFunction, getFunctionConfiguration, updateFunctionConfiguration, createFunctionUrlConfig, getFunctionUrlConfig and updateFunctionUrlConfig. |  | String |
| **CamelAwsLambdaStatusCode** (invokeFunction) Constant: [`STATUS_CODE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#STATUS_CODE) | The HTTP status code of the function invocation: 200 for RequestResponse, 202 for Event and 204 for DryRun. |  | Integer |
| **CamelAwsLambdaFunctionError** (invokeFunction) Constant: [`FUNCTION_ERROR`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_ERROR) | If present, indicates that an error occurred during function execution. The exchange does not fail: the body is the JSON of the error. |  | String |
| **CamelAwsLambdaLogResult** (invokeFunction) Constant: [`LOG_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#LOG_RESULT) | The last 4 KB of the execution log, base64-encoded. Lambda returns it only when the log type is Tail (the logType option or the CamelAwsLambdaLogType header). |  | String |
| **CamelAwsLambdaInvocationType** (invokeFunction) Constant: [`INVOCATION_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#INVOCATION_TYPE) | How to invoke the function: RequestResponse, Event or DryRun. Overrides the invocationType option. |  | String |
| **CamelAwsLambdaLogType** (invokeFunction) Constant: [`LOG_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#LOG_TYPE) | Set to Tail to get the last 4 KB of the execution log in the CamelAwsLambdaLogResult header, or None. Overrides the logType option. |  | String |
| **CamelAwsLambdaFunctionUrlAuthType** (createFunctionUrlConfig updateFunctionUrlConfig) Constant: [`FUNCTION_URL_AUTH_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_URL_AUTH_TYPE) | **Required** The type of authentication of the function URL: AWS\_IAM allows only authenticated IAM users and roles, NONE makes the URL public, so that anyone can invoke the function. Required for createFunctionUrlConfig; updateFunctionUrlConfig changes the type only when it is set. |  | String |
| **CamelAwsLambdaFunctionUrlQualifier** (createFunctionUrlConfig updateFunctionUrlConfig getFunctionUrlConfig deleteFunctionUrlConfig) Constant: [`FUNCTION_URL_QUALIFIER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_URL_QUALIFIER) | The qualifier of the function. For the function URL operations, the name of an alias; without it, they work on the function URL of the unqualified function. getFunctionConfiguration, addPermission, removePermission and getPolicy use it too, as a version number or an alias name. |  | String |
| **CamelAwsLambdaFunctionUrlCorsAllowCredentials** (createFunctionUrlConfig updateFunctionUrlConfig) Constant: [`FUNCTION_URL_CORS_ALLOW_CREDENTIALS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_URL_CORS_ALLOW_CREDENTIALS) | Whether the function URL allows cookies or other credentials in cross-origin (CORS) requests. Lambda defaults to false. |  | String |
| **CamelAwsLambdaFunctionUrlCorsAllowOrigins** (createFunctionUrlConfig updateFunctionUrlConfig) Constant: [`FUNCTION_URL_CORS_ALLOW_ORIGINS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_URL_CORS_ALLOW_ORIGINS) | The origins that can access the function URL in cross-origin (CORS) requests, as a List, for example [https://www.example.com](https://www.example.com), or \* for all origins. |  | List |
| **CamelAwsLambdaFunctionUrlCorsAllowMethods** (createFunctionUrlConfig updateFunctionUrlConfig) Constant: [`FUNCTION_URL_CORS_ALLOW_METHODS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_URL_CORS_ALLOW_METHODS) | The HTTP methods allowed in cross-origin (CORS) requests to the function URL, as a List, for example GET and POST, or \* for all methods. |  | List |
| **CamelAwsLambdaFunctionUrlCorsAllowHeaders** (createFunctionUrlConfig updateFunctionUrlConfig) Constant: [`FUNCTION_URL_CORS_ALLOW_HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_URL_CORS_ALLOW_HEADERS) | The HTTP headers that cross-origin (CORS) requests to the function URL can include, as a List. |  | List |
| **CamelAwsLambdaFunctionUrlCorsExposeHeaders** (createFunctionUrlConfig updateFunctionUrlConfig) Constant: [`FUNCTION_URL_CORS_EXPOSE_HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_URL_CORS_EXPOSE_HEADERS) | The HTTP headers of the function response that browsers expose to the origins of cross-origin (CORS) requests, as a List. |  | List |
| **CamelAwsLambdaFunctionUrlCorsMaxAge** (createFunctionUrlConfig updateFunctionUrlConfig) Constant: [`FUNCTION_URL_CORS_MAX_AGE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_URL_CORS_MAX_AGE) | The time, in seconds, that browsers can cache the result of a CORS preflight request to the function URL. Lambda defaults to 0, which means no caching. |  | Integer |
| **CamelAwsLambdaFunctionUrl** (createFunctionUrlConfig getFunctionUrlConfig) Constant: [`FUNCTION_URL`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_URL) | The URL of the function URL, the HTTPS endpoint that invokes the function, set by createFunctionUrlConfig, getFunctionUrlConfig and updateFunctionUrlConfig. |  | String |
| **CamelAwsLambdaFunctionMemorySize** (updateFunctionConfiguration) Constant: [`FUNCTION_MEMORY_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_MEMORY_SIZE) | The amount of memory available to the function at runtime. Increasing the function memory also increases its CPU allocation. The default value is 128 MB. The value can be any multiple of 1 MB. |  | Integer |
| **CamelAwsLambdaFunctionTimeout** (updateFunctionConfiguration) Constant: [`FUNCTION_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_TIMEOUT) | The amount of time (in seconds) that Lambda allows a function to run before stopping it. The default is 3 seconds. The maximum allowed value is 900 seconds. |  | Integer |
| **CamelAwsLambdaFunctionRuntime** (updateFunctionConfiguration) Constant: [`FUNCTION_RUNTIME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_RUNTIME) | The new runtime of the function, for example java21. |  | String |
| **CamelAwsLambdaFunctionHandler** (updateFunctionConfiguration) Constant: [`FUNCTION_HANDLER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#FUNCTION_HANDLER) | The new handler of the function: the method in the code that Lambda calls to run the function. |  | String |
| **CamelAwsLambdaReservedConcurrentExecutions** (putFunctionConcurrency) Constant: [`RESERVED_CONCURRENT_EXECUTIONS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#RESERVED_CONCURRENT_EXECUTIONS) | **Required** The number of simultaneous executions to reserve for the function. |  | Integer |
| **CamelAwsLambdaStatementId** (addPermission) Constant: [`STATEMENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#STATEMENT_ID) | **Required** The ID of the statement in the resource-based policy of the function: of the new statement for addPermission, of the statement to remove for removePermission. Required. |  | String |
| **CamelAwsLambdaAction** (addPermission) Constant: [`ACTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#ACTION) | **Required** The action that the principal can use on the function. For example, lambda:InvokeFunction or lambda:GetFunction. |  | String |
| **CamelAwsLambdaPrincipal** (addPermission) Constant: [`PRINCIPAL`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#PRINCIPAL) | **Required** The Amazon Web Services service, Amazon Web Services account, IAM user, or IAM role that invokes the function. For example, s3.amazonaws.com or 123456789012. |  | String |
| **CamelAwsLambdaSourceAccount** (addPermission) Constant: [`SOURCE_ACCOUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#SOURCE_ACCOUNT) | The Amazon Web Services account ID of the principal. |  | String |
| **CamelAwsLambdaSourceArn** (addPermission) Constant: [`SOURCE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-lambda/latest/org/apache/camel/component/aws2/lambda/Lambda2Constants.html#SOURCE_ARN) | The ARN of the Amazon Web Services resource that invokes the function. For example, an Amazon S3 bucket or Amazon SNS topic. |  | String |

## Message Body

The message body at each side of the AWS Lambda component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The payload of invokeFunction, the default, as JSON text: bytes and a stream are sent as they are, a file is read as text, a Map or a POJO is sent as its toString(), so marshal it first, and no body invokes the function without a payload. createFunction and updateFunction take the code from the CamelAwsLambdaZipFile header (with allowZipFileFromHeader=true) or the S3 headers, which win over the body, else the body is the zip of the code as bytes, a stream or a file, and a body that does not convert to bytes fails. The other operations take their input from headers, or with pojoRequest=true from the request of the AWS SDK in the body.

-   With `operation=invokeFunction`: `text`, `bytes`, `stream`, `file` or `null`
    
-   With `operation=createFunction`: `bytes`, `stream`, `file` or `null`
    
-   With `operation=updateFunction`: `bytes`, `stream`, `file` or `null`
    





 |
| **Producer output** | `pojo` | 

The response of the AWS SDK for the operation, such as a ListFunctionsResponse. For invokeFunction, the default, the payload of the response as text: the JSON the function returns, or the JSON of its error with the CamelAwsLambdaFunctionError header set, as an error of the function does not fail the exchange.

-   With `operation=invokeFunction`: `text` (`java.lang.String`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).