# AWS StepFunctions

**Since Camel 4.0**

**Only producer is supported**

The AWS2 Step Functions component supports the following operations on [AWS Step Functions](https://aws.amazon.com/step-functions/):

-   Create, delete, update, describe, list state machines.
    
-   Create, delete, describe, list activities.
    
-   Start, start sync, stop, list, describe executions.
    
-   Get activities task.
    
-   Get execution history
    

Prerequisites

You must have a valid Amazon Web Services developer account, and be signed up to use Amazon Step Functions. More information is available at [AWS Step Functions](https://aws.amazon.com/step-functions/).

## URI Format

aws2-step-functions://label\[?options\]

You can append query options to the URI in the following format:

`?options=value&option2=value&…​`

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The AWS StepFunctions component supports the following options which are listed below.

   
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

## Endpoint Options

The AWS StepFunctions endpoint is configured using URI syntax:

aws2-step-functions:label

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

Required Step Functions component options

You have to provide the awsSfnClient in the Registry or your accessKey and secretKey to access the [AWS Step Functions](https://aws.amazon.com/step-functions/) service.

## Usage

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

For more information about this you can look at [AWS credentials documentation](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html)

### Step Functions Producer operations

Camel-AWS Step Functions component provides the following operation on the producer side:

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
    

The startExecution and startSyncExecution operations take the input of the execution from the `CamelAwsStepFunctionsExecutionInput` header, which must be JSON text (a String, a byte array or a stream). A value of another type, such as a `Map`, is not turned into JSON: the exchange fails.

The startSyncExecution operation waits for the execution to end, and sets the body to the `StartSyncExecutionResponse` of the AWS SDK, which holds the output. It sets the `CamelAwsStepFunctionsExecutionStatus` header to the status of the execution (`SUCCEEDED`, `FAILED` or `TIMED_OUT`), and, when the execution failed, the `CamelAwsStepFunctionsExecutionError` and `CamelAwsStepFunctionsExecutionCause` headers. The exchange does not fail when the execution did not succeed: check the status header.

The listStateMachines, listActivities, listExecutions and getExecutionHistory operations return one page of results, the response of the AWS SDK, which has a `nextToken()` when there are more. To read the next page, set the `CamelAwsStepFunctionsNextToken` header to that token and call the operation again. The producer does not set this header from the response, so remove it before calling another of these operations.

## Examples

### Producer Examples

-   createStateMachine: this operation will create a state machine
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:createStateMachine")
    .to("aws2-step-functions://test?awsSfnClient=#awsSfnClient&operation=createStateMachine");
```

```xml
<route>
  <from uri="direct:createStateMachine"/>
  <to uri="aws2-step-functions://test?awsSfnClient=#awsSfnClient&amp;operation=createStateMachine"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:createStateMachine
      steps:
        - to:
            uri: aws2-step-functions://test
            parameters:
              awsSfnClient: "#awsSfnClient"
              operation: createStateMachine
```

### Using a POJO as body

Sometimes building an AWS Request can be complex because of multiple options. We introduce the possibility to use a POJO as the body. In AWS Step Functions, there are multiple operations you can submit, as an example for Create state machine request, you can do something like:

_Java-only: using a POJO request body with the AWS SDK builder_

```java
from("direct:start")
  .setBody(CreateStateMachineRequest.builder().name("state-machine").build())
  .to("aws2-step-functions://test?awsSfnClient=#awsSfnClient&operation=createStateMachine&pojoRequest=true")
```

In this way, you’ll pass the request directly without the need of passing headers and options specifically related to this operation.

## Dependencies

Maven users will need to add the following dependency to their pom.xml.

**pom.xml**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-step-functions</artifactId>
    <version>${camel-version}</version>
</dependency>
```

where `${camel-version}` must be replaced by the actual version of Camel.