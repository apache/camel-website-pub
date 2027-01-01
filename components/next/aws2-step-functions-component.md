# AWS StepFunctions

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Start a workflow of AWS Step Functions from a route, and get its result.

-   **Category**: Cloud, Serverless
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-step-functions.md)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-step-functions</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-step-functions-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-step-functions` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (22) | [Message Headers](#_generated_headers) (22) | [Message Body](#_generated_body)

## Example

This route starts a workflow with the JSON of the body as its input:

**Java**

```java
from("direct:order")
    .setHeader("CamelAwsStepFunctionsStateMachineArn",
        constant("arn:aws:states:eu-west-1:123456789012:stateMachine:orders"))
    .setHeader("CamelAwsStepFunctionsExecutionInput", simple("${body}"))
    .to("aws2-step-functions:orders?operation=startExecution")
    .log("Started ${body.executionArn}");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <setHeader name="CamelAwsStepFunctionsStateMachineArn">
    <constant>arn:aws:states:eu-west-1:123456789012:stateMachine:orders</constant>
  </setHeader>
  <setHeader name="CamelAwsStepFunctionsExecutionInput">
    <simple>${body}</simple>
  </setHeader>
  <to uri="aws2-step-functions:orders?operation=startExecution"/>
  <log message="Started ${body.executionArn}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelAwsStepFunctionsStateMachineArn
            expression:
              constant:
                expression: "arn:aws:states:eu-west-1:123456789012:stateMachine:orders"
        - setHeader:
            name: CamelAwsStepFunctionsExecutionInput
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: aws2-step-functions:orders
            parameters:
              operation: startExecution
        - log:
            message: "Started ${body.executionArn}"
```

The workflow runs in the background, and the route goes on at once. The word `orders` after the colon is only a label.

> **Caution**
> Camel does not take the input from the body, only from the header. It must be JSON text. Turn a Java object or a `Map` into JSON first, with [Jackson](dataformats/jackson3-dataformat.md).

## Wait for the Result

With `startSyncExecution`, the route waits until the workflow ends. AWS allows this only for workflows of the type `EXPRESS`, which run up to 5 minutes:

**Java**

```java
from("direct:price")
    .setHeader("CamelAwsStepFunctionsStateMachineArn",
        constant("arn:aws:states:eu-west-1:123456789012:stateMachine:price"))
    .setHeader("CamelAwsStepFunctionsExecutionInput", simple("${body}"))
    .to("aws2-step-functions:orders?operation=startSyncExecution")
    .choice()
        .when(header("CamelAwsStepFunctionsExecutionStatus").isEqualTo("SUCCEEDED"))
            .setBody(simple("${body.output}"))
        .otherwise()
            .throwException(IllegalStateException.class,
                "Failed: ${header.CamelAwsStepFunctionsExecutionCause}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:price"/>
  <setHeader name="CamelAwsStepFunctionsStateMachineArn">
    <constant>arn:aws:states:eu-west-1:123456789012:stateMachine:price</constant>
  </setHeader>
  <setHeader name="CamelAwsStepFunctionsExecutionInput">
    <simple>${body}</simple>
  </setHeader>
  <to uri="aws2-step-functions:orders?operation=startSyncExecution"/>
  <choice>
    <when>
      <simple>${header.CamelAwsStepFunctionsExecutionStatus} == 'SUCCEEDED'</simple>
      <setBody>
        <simple>${body.output}</simple>
      </setBody>
    </when>
    <otherwise>
      <throwException exceptionType="java.lang.IllegalStateException"
                      message="Failed: ${header.CamelAwsStepFunctionsExecutionCause}"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - setHeader:
            name: CamelAwsStepFunctionsStateMachineArn
            expression:
              constant:
                expression: "arn:aws:states:eu-west-1:123456789012:stateMachine:price"
        - setHeader:
            name: CamelAwsStepFunctionsExecutionInput
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: aws2-step-functions:orders
            parameters:
              operation: startSyncExecution
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelAwsStepFunctionsExecutionStatus} == 'SUCCEEDED'"
                steps:
                  - setBody:
                      expression:
                        simple:
                          expression: "${body.output}"
            otherwise:
              steps:
                - throwException:
                    exceptionType: java.lang.IllegalStateException
                    message: "Failed: ${header.CamelAwsStepFunctionsExecutionCause}"
```

> **Warning**
> A workflow that fails does not fail the route. Look at the header `CamelAwsStepFunctionsExecutionStatus`, as above. It is `SUCCEEDED`, `FAILED` or `TIMED_OUT`. The reason is in the headers `CamelAwsStepFunctionsExecutionError` and `CamelAwsStepFunctionsExecutionCause`.

For a workflow of the type `STANDARD`, keep the `executionArn` of `startExecution`, and ask with `describeExecution` if it is done.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws2-step-functions.use-default-credentials-provider = true
camel.component.aws2-step-functions.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right of each operation that you use, such as `states:StartExecution`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsStepFunctionsOperation`. The names of all headers start with `CamelAwsStepFunctions`, which is left out here. The body is always the answer of AWS.

  
| Operation | What it does | Headers that it reads |
| --- | --- | --- |
| **Run a workflow** |
| `startExecution`, `startSyncExecution` | Starts a workflow | `StateMachineArn`, `ExecutionInput`, `ExecutionName`, `ExecutionTraceHeader` |
| `describeExecution` | Shows the state and the output | `ExecutionArn` |
| `stopExecution` | Stops it | `ExecutionArn` |
| `getExecutionHistory` | Shows each step that ran | `ExecutionArn`, `ExecutionHistoryMaxResults`, `ExecutionHistoryReverseOrder`, `ExecutionHistoryIncludeExecutionData`, `NextToken` |
| `listExecutions` | Lists the runs of a workflow | `StateMachineArn`, `ExecutionMaxResults`, `NextToken` |
| **Manage workflows** |
| `createStateMachine` | Creates a workflow | `StateMachineName`, `StateMachineDefinition`, `StateMachineRoleArn`, `StateMachineType` |
| `updateStateMachine` | Changes a workflow | `StateMachineArn`, `StateMachineDefinition`, `StateMachineRoleArn` |
| `describeStateMachine`, `deleteStateMachine` | Shows or deletes a workflow | `StateMachineArn` |
| `listStateMachines` | Lists the workflows | `StateMachinesMaxResults`, `NextToken` |
| **Activities** |
| `createActivity` | Creates an activity, a step that your own program does | `ActivityName` |
| `getActivityTask` | Asks for work. AWS waits up to 60 seconds when there is none | `ActivityArn` |
| `describeActivity`, `deleteActivity` | Shows or deletes an activity | `ActivityArn` |
| `listActivities` | Lists the activities | `ActivitiesMaxResults`, `NextToken` |

A list comes in pages. When there are more, `${body.nextToken}` has the token of the next page. Put it into the header `CamelAwsStepFunctionsNextToken` yourself, and call the same operation again. Remove the header before you call another list operation.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:running")
    .setBody(constant(ListExecutionsRequest.builder()
        .stateMachineArn(
            "arn:aws:states:eu-west-1:123456789012:stateMachine:orders")
        .statusFilter(ExecutionStatus.RUNNING)
        .build()))
    .to("aws2-step-functions:orders?operation=listExecutions"
        + "&pojoRequest=true");
```

For your own client, see [Your Own Client](aws-summary.md#_your_own_client).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS StepFunctions endpoint is configured using URI syntax:

```
aws2-step-functions:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of the endpoint, which you choose freely. The producer does not use it: the state machine, activity or execution to act on is given in headers. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsStepFunctionsOperation header replaces this option.

Enum values:

-   createStateMachine
    
-   deleteStateMachine
    
-   updateStateMachine
    
-   describeStateMachine
    
-   listStateMachines
    
-   createActivity
    
-   deleteActivity
    
-   describeActivity
    
-   getActivityTask
    
-   listActivities
    
-   startExecution
    
-   startSyncExecution
    
-   stopExecution
    
-   describeExecution
    
-   listExecutions
    
-   getExecutionHistory
    





 |  | StepFunctions2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a StartExecutionRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of Step Functions, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **trustAllCertificates** (producer) | Whether the HTTP client of Step Functions trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true, and then the AWS SDK does not put the sync- prefix before its host for startSyncExecution. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **awsSfnClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.sfn.SfnClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | SfnClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Step Functions connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Step Functions connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Step Functions uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is required, unless awsSfnClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is required, unless awsSfnClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-step-functions.`

All 22 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | StepFunctions2Configuration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. The CamelAwsStepFunctionsOperation header replaces this option.

Enum values:

-   createStateMachine
    
-   deleteStateMachine
    
-   updateStateMachine
    
-   describeStateMachine
    
-   listStateMachines
    
-   createActivity
    
-   deleteActivity
    
-   describeActivity
    
-   getActivityTask
    
-   listActivities
    
-   startExecution
    
-   startSyncExecution
    
-   stopExecution
    
-   describeExecution
    
-   listExecutions
    
-   getExecutionHistory
    





 |  | StepFunctions2Operations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, such as a StartExecutionRequest, which the producer sends as it is. The headers that give the input of the operation are then not used, and a body of another type fails the exchange. | false | boolean |
| **region** (producer) | 

The AWS region of Step Functions, as a region ID such as eu-west-1, which is the value of Region.EU\_WEST\_1.id(). If not set, the AWS SDK takes the region from its default region provider chain, for example the AWS\_REGION environment variable.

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
| **trustAllCertificates** (producer) | Whether the HTTP client of Step Functions trusts every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true, and then the AWS SDK does not put the sync- prefix before its host for startSyncExecution. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **awsSfnClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.sfn.SfnClient. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used. The Camel endpoint does not close a client that is set or autowired. |  | SfnClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP client of Step Functions connects through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP client of Step Functions connects through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP client of Step Functions uses to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is required, unless awsSfnClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is required, unless awsSfnClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS StepFunctions component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsStepFunctionsOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#OPERATION) | 
The operation that the producer performs, as text or as a StepFunctions2Operations. It replaces the operation option.

Enum values:

-   createStateMachine
    
-   deleteStateMachine
    
-   updateStateMachine
    
-   describeStateMachine
    
-   listStateMachines
    
-   createActivity
    
-   deleteActivity
    
-   describeActivity
    
-   getActivityTask
    
-   listActivities
    
-   startExecution
    
-   startSyncExecution
    
-   stopExecution
    
-   describeExecution
    
-   listExecutions
    
-   getExecutionHistory
    





 |  | StepFunctions2Operations |
| **CamelAwsStepFunctionsStateMachineName** (producer) Constant: [`STATE_MACHINE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#STATE_MACHINE_NAME) | The name of the state machine that createStateMachine creates. |  | String |
| **CamelAwsStepFunctionsStateMachineDefinition** (producer) Constant: [`STATE_MACHINE_DEFINITION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#STATE_MACHINE_DEFINITION) | The definition of the state machine in the Amazon States Language, as JSON text, for createStateMachine and updateStateMachine. |  | String |
| **CamelAwsStepFunctionsStateMachineType** (producer) Constant: [`STATE_MACHINE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#STATE_MACHINE_TYPE) | The type of the state machine that createStateMachine creates: STANDARD or EXPRESS, as text or as a StateMachineType. If not set, Step Functions creates a STANDARD state machine, and the type cannot be changed later. |  | String |
| **CamelAwsStepFunctionsStateMachineRoleArn** (producer) Constant: [`STATE_MACHINE_ROLE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#STATE_MACHINE_ROLE_ARN) | The Amazon Resource Name (ARN) of the IAM role that the state machine uses, for createStateMachine and updateStateMachine. |  | String |
| **CamelAwsStepFunctionsStateMachineArn** (producer) Constant: [`STATE_MACHINE_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#STATE_MACHINE_ARN) | The Amazon Resource Name (ARN) of the state machine, for deleteStateMachine, updateStateMachine, describeStateMachine, startExecution, startSyncExecution and listExecutions. To start or list executions, it can also be the ARN of a version or an alias of the state machine. |  | String |
| **CamelAwsStepFunctionsStateMachinesMaxResults** (producer) Constant: [`STATE_MACHINES_MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#STATE_MACHINES_MAX_RESULTS) | The maximum number of state machines that listStateMachines returns, at most 1000. If not set or 0, Step Functions returns up to 100. The response holds one page only, with a nextToken when there are more. |  | Integer |
| **CamelAwsStepFunctionsActivityName** (producer) Constant: [`ACTIVITY_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#ACTIVITY_NAME) | The name of the activity that createActivity creates. |  | String |
| **CamelAwsStepFunctionsActivityArn** (producer) Constant: [`ACTIVITY_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#ACTIVITY_ARN) | The Amazon Resource Name (ARN) of the activity, for deleteActivity, describeActivity and getActivityTask. |  | String |
| **CamelAwsStepFunctionsActivitiesMaxResults** (producer) Constant: [`ACTIVITIES_MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#ACTIVITIES_MAX_RESULTS) | The maximum number of activities that listActivities returns, at most 1000. If not set or 0, Step Functions returns up to 100. The response holds one page only, with a nextToken when there are more. |  | Integer |
| **CamelAwsStepFunctionsExecutionArn** (producer) Constant: [`EXECUTION_ARN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTION_ARN) | The Amazon Resource Name (ARN) of the execution, for stopExecution, describeExecution and getExecutionHistory. |  | String |
| **CamelAwsStepFunctionsExecutionName** (producer) Constant: [`EXECUTION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTION_NAME) | The name of the execution that startExecution or startSyncExecution starts, at most 80 characters. If not set, Step Functions generates a UUID as the name. |  | String |
| **CamelAwsStepFunctionsExecutionInput** (producer) Constant: [`EXECUTION_INPUT`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTION_INPUT) | The JSON input data of the execution that startExecution or startSyncExecution starts, as text (a String, a byte array or a stream). A value of another type, such as a Map, fails the exchange: marshal it to JSON first. |  | String |
| **CamelAwsStepFunctionsExecutionStatus** (startSyncExecution) Constant: [`EXECUTION_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTION_STATUS) | The status of the execution: SUCCEEDED, FAILED or TIMED\_OUT. The exchange does not fail when the execution did not succeed: check this header. |  | String |
| **CamelAwsStepFunctionsExecutionError** (startSyncExecution) Constant: [`EXECUTION_ERROR`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTION_ERROR) | The error code of the failure, when the execution failed. |  | String |
| **CamelAwsStepFunctionsExecutionCause** (startSyncExecution) Constant: [`EXECUTION_CAUSE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTION_CAUSE) | The cause of the failure, when the execution failed. |  | String |
| **CamelAwsStepFunctionsExecutionTraceHeader** (producer) Constant: [`EXECUTION_TRACE_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTION_TRACE_HEADER) | The AWS X-Ray trace header of the execution that startExecution or startSyncExecution starts. |  | String |
| **CamelAwsStepFunctionsExecutionHistoryMaxResults** (producer) Constant: [`EXECUTION_HISTORY_MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTION_HISTORY_MAX_RESULTS) | The maximum number of events that getExecutionHistory returns, at most 1000. If not set or 0, Step Functions returns up to 100. The response holds one page only, with a nextToken when there are more. |  | Integer |
| **CamelAwsStepFunctionsExecutionHistoryIncludeExecutionData** (producer) Constant: [`EXECUTION_HISTORY_INCLUDE_EXECUTION_DATA`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTION_HISTORY_INCLUDE_EXECUTION_DATA) | Whether getExecutionHistory returns the execution data, that is the input and output of the history events. If not set, Step Functions returns it. |  | Boolean |
| **CamelAwsStepFunctionsExecutionHistoryReverseOrder** (producer) Constant: [`EXECUTION_HISTORY_REVERSE_ORDER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTION_HISTORY_REVERSE_ORDER) | Whether getExecutionHistory lists the events in descending order of their timestamp, the latest first. If not set, the events are in ascending order. |  | Boolean |
| **CamelAwsStepFunctionsExecutionMaxResults** (producer) Constant: [`EXECUTIONS_MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#EXECUTIONS_MAX_RESULTS) | The maximum number of executions of the state machine that listExecutions returns, at most 1000. If not set or 0, Step Functions returns up to 100. The response holds one page only, with a nextToken when there are more. |  | Integer |
| **CamelAwsStepFunctionsNextToken** (listStateMachines listActivities listExecutions getExecutionHistory) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-step-functions/latest/org/apache/camel/component/aws2/stepfunctions/StepFunctions2Constants.html#NEXT_TOKEN) | The token of the page to return: the nextToken of the response of the previous call of the same operation. If not set, the first page is returned. The producer does not set this header from the response, so read the nextToken of the response in the body, and remove this header before calling another operation that reads it. |  | String |

## Message Body

The message body at each side of the AWS StepFunctions component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
Not used: the operations take their input from headers, such as the input of startExecution and startSyncExecution in the CamelAwsStepFunctionsExecutionInput header as JSON text: marshal a Map or a POJO first. With pojoRequest=true the request of the AWS SDK for the operation, such as a StartExecutionRequest: another body fails.

-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `pojo` | The response of the AWS SDK for the operation, such as the StartExecutionResponse of startExecution with the ARN of the execution. startSyncExecution gives a StartSyncExecutionResponse whose output is the JSON that the execution returns, as text: a failed execution does not fail the exchange, so check its status. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).