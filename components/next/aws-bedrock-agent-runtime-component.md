# AWS Bedrock Agent Runtime

Get answers from your own documents with a knowledge base of Amazon Bedrock, and run its flows and agents from a route.

-   **Category**: AI, Cloud
-   **Use it as**: Producer only (`to`)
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

Jump to: [Endpoint Options](#_generated_endpoint) (31) | [Component Options](#_generated_component) (34) | [Message Headers](#_generated_headers) (26) | [Message Body](#_generated_body)

## Example

A knowledge base has your documents, for example from a bucket in S3. This route asks a question about them:

**Java**

```java
from("direct:ask")
    .setBody(constant("How long can I return my order?"))
    .to("aws-bedrock-agent-runtime:docs?operation=retrieveAndGenerate"
        + "&knowledgeBaseId=KB12345678&modelId={{model}}")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:ask"/>
  <setBody>
    <constant>How long can I return my order?</constant>
  </setBody>
  <to uri="aws-bedrock-agent-runtime:docs?operation=retrieveAndGenerate&amp;knowledgeBaseId=KB12345678&amp;modelId={{model}}"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - setBody:
            expression:
              constant:
                expression: How long can I return my order?
        - to:
            uri: aws-bedrock-agent-runtime:docs
            parameters:
              operation: retrieveAndGenerate
              knowledgeBaseId: KB12345678
              modelId: "{{model}}"
        - log:
            message: "${body}"
```

```properties
model = arn:aws:bedrock:eu-west-1::foundation-model/amazon.nova-lite-v1:0
```

Bedrock looks for the parts of your documents that fit the question, and the model writes an answer from them. The answer is text in the body. The header `CamelAwsBedrockAgentRuntimeCitations` says which documents it comes from. The word `docs` after the colon is only a label.

Set the model with its ARN, as AWS asks for. To load new documents into the knowledge base, use [AWS Bedrock Agent](aws-bedrock-agent-component.md).

To ask a second question in the same conversation, keep the header `CamelAwsBedrockAgentRuntimeSessionId` from the first answer, and send it again.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws-bedrock-agent-runtime.use-default-credentials-provider = true
camel.component.aws-bedrock-agent-runtime.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the rights `bedrock:RetrieveAndGenerate`, `bedrock:Retrieve` and `bedrock:InvokeModel`.

For flows and agents, it needs `bedrock:InvokeFlow`, `bedrock:InvokeAgent` or `bedrock:InvokeInlineAgent`.

## Only Search

The operation `retrieve` gives you the parts that fit, without an answer from a model. Use it to look at what the search finds, or to ask another model:

**Java**

```java
from("direct:search")
    .setHeader("CamelAwsBedrockAgentRuntimeNumberOfResults", constant(5))
    .to("aws-bedrock-agent-runtime:docs?operation=retrieve"
        + "&knowledgeBaseId=KB12345678")
    .split(body())
        .log("${body.score}: ${body.content.text}");
```

**XML**

```xml
<route>
  <from uri="direct:search"/>
  <setHeader name="CamelAwsBedrockAgentRuntimeNumberOfResults">
    <constant>5</constant>
  </setHeader>
  <to uri="aws-bedrock-agent-runtime:docs?operation=retrieve&amp;knowledgeBaseId=KB12345678"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.score}: ${body.content.text}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - setHeader:
            name: CamelAwsBedrockAgentRuntimeNumberOfResults
            expression:
              constant:
                expression: 5
        - to:
            uri: aws-bedrock-agent-runtime:docs
            parameters:
              operation: retrieve
              knowledgeBaseId: KB12345678
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.score}: ${body.content.text}"
```

The body is a list of `KnowledgeBaseRetrievalResult`. These headers change the search. Their names start with `CamelAwsBedrockAgentRuntime`, which is left out here:

 
| Header | What it does |
| --- | --- |
| `NumberOfResults` | The most parts that you want |
| `SearchType` | `SEMANTIC` searches by meaning, and `HYBRID` also by words |
| `NextToken` | The token of the next page. Camel sets it when there is one. Call the same step again to get that page |

When the knowledge base has a guardrail, the header `RetrieveGuardrailAction` says what it did.

## Run a Flow

A flow is a workflow with prompts that you draw in the console of Amazon Bedrock. Start it with the operation `invokeFlow`:

**Java**

```java
from("direct:flow")
    .to("aws-bedrock-agent-runtime:flow?operation=invokeFlow"
        + "&flowIdentifier=FLOW123456&flowAliasIdentifier=ALIAS12345")
    .log("${header.CamelAwsBedrockAgentRuntimeFlowCompletionReason}: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:flow"/>
  <to uri="aws-bedrock-agent-runtime:flow?operation=invokeFlow&amp;flowIdentifier=FLOW123456&amp;flowAliasIdentifier=ALIAS12345"/>
  <log message="${header.CamelAwsBedrockAgentRuntimeFlowCompletionReason}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:flow
      steps:
        - to:
            uri: aws-bedrock-agent-runtime:flow
            parameters:
              operation: invokeFlow
              flowIdentifier: FLOW123456
              flowAliasIdentifier: ALIAS12345
        - log:
            message: "${header.CamelAwsBedrockAgentRuntimeFlowCompletionReason}: ${body}"
```

The text of the body goes to the node `FlowInputNode` of the flow. A `Map` is sent as JSON text. For other nodes, send a `FlowInput` of the AWS library, or a list of them.

The body is then the last output of the flow. When the flow has more than one, they are all in the header `CamelAwsBedrockAgentRuntimeFlowOutputs`. When it has none, the body does not change. With `enableTrace=true`, the header `CamelAwsBedrockAgentRuntimeFlowTraces` says what each node did.

The headers `CamelAwsBedrockAgentRuntimeFlowIdentifier`, `CamelAwsBedrockAgentRuntimeFlowAliasIdentifier` and `CamelAwsBedrockAgentRuntimeFlowEnableTrace` replace the options for one message.

## Ask an Agent

> **Important**
> AWS calls these agents _Bedrock Agents Classic_ now. They are closed for new customers since 30 July 2026. If you already use them, they go on working. This is about the operations `invokeAgent` and `invokeInlineAgent`, and not about knowledge bases. AWS says to use [Bedrock AgentCore](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-classic-maintenance-mode.html) for new agents. To build an agent with Camel, see [LangChain4j Agent](langchain4j-agent-component.md).

**Java**

```java
from("direct:agent")
    .to("aws-bedrock-agent-runtime:agent?operation=invokeAgent"
        + "&agentId=AGENT12345&agentAliasId=ALIAS12345")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:agent"/>
  <to uri="aws-bedrock-agent-runtime:agent?operation=invokeAgent&amp;agentId=AGENT12345&amp;agentAliasId=ALIAS12345"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:agent
      steps:
        - to:
            uri: aws-bedrock-agent-runtime:agent
            parameters:
              operation: invokeAgent
              agentId: AGENT12345
              agentAliasId: ALIAS12345
        - log:
            message: "${body}"
```

The question and the answer are text in the body. The headers `CamelAwsBedrockAgentRuntimeAgentId` and `CamelAwsBedrockAgentRuntimeAgentAliasId` replace the options for one message.

An agent remembers the conversation by its session. Without one, Camel makes a new session for each message. The header `CamelAwsBedrockAgentRuntimeSessionId` has its ID after the call. Send the same header with the next question to go on.

### What You Get Back

The names of these headers start with `CamelAwsBedrockAgentRuntime`, which is left out here:

 
| Header | What it has |
| --- | --- |
| `SessionId` | The session, for the next question |
| `Citations` | The documents that the answer comes from |
| `AgentReturnControl` | What the agent wants you to do, when it gives the work back to you |
| `AgentFiles` | The files that the agent has made |
| `AgentTraces` | The steps of the agent, with `enableTrace=true` |

With `streamOutputMode=chunks`, the body is a list with the pieces of the answer. The route waits until the agent is done, also with this option.

### An Agent Without a Setup

The operation `invokeInlineAgent` needs no agent in AWS. You say with each call which model it uses, and what it must do:

**Java**

```java
from("direct:inline")
    .to("aws-bedrock-agent-runtime:agent?operation=invokeInlineAgent"
        + "&foundationModel={{agentModel}}&instruction={{instruction}}")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:inline"/>
  <to uri="aws-bedrock-agent-runtime:agent?operation=invokeInlineAgent&amp;foundationModel={{agentModel}}&amp;instruction={{instruction}}"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:inline
      steps:
        - to:
            uri: aws-bedrock-agent-runtime:agent
            parameters:
              operation: invokeInlineAgent
              foundationModel: "{{agentModel}}"
              instruction: "{{instruction}}"
        - log:
            message: "${body}"
```

```properties
agentModel = eu.amazon.nova-2-lite-v1:0
instruction = You help the customers of a shop. Answer in two sentences or less.
```

AWS wants an instruction with at least 40 characters. For tools, knowledge bases and guardrails, make an `InvokeInlineAgentRequest` with the AWS library, and set `pojoRequest=true`.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsBedrockAgentRuntimeOperation`. There is no default.

  
| Operation | Needs | What you get |
| --- | --- | --- |
| `retrieveAndGenerate` | `knowledgeBaseId`, `modelId` | The answer as text |
| `retrieve` | `knowledgeBaseId` | A list of `KnowledgeBaseRetrievalResult` |
| `invokeFlow` | `flowIdentifier`, `flowAliasIdentifier` | The last output of the flow |
| `invokeAgent` | `agentId`, `agentAliasId` | The answer as text |
| `invokeInlineAgent` | `foundationModel`, `instruction` | The answer as text |

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:returns")
    .setBody(e -> RetrieveRequest.builder()
        .knowledgeBaseId("KB12345678")
        .retrievalQuery(q -> q.text(e.getMessage().getBody(String.class)))
        .retrievalConfiguration(c -> c.vectorSearchConfiguration(v -> v
            .filter(RetrievalFilter.fromEqualsValue(f -> f
                .key("topic").value(Document.fromString("returns"))))))
        .build())
    .to("aws-bedrock-agent-runtime:docs?operation=retrieve&pojoRequest=true");
```

This one searches only in documents that have the value `returns` in the field `topic`.

For your own client, see [Your Own Client](aws-summary.md#_your_own_client), with the option `bedrockAgentRuntimeClient`. Flows and agents use `bedrockAgentRuntimeAsyncClient`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Bedrock Agent Runtime endpoint is configured using URI syntax:

```
aws-bedrock-agent-runtime:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of the endpoint, which you choose freely. The producer does not use it: the knowledge base, agent or flow and the operation are given by options and headers. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **knowledgeBaseId** (producer) | The ID of the knowledge base that retrieve and retrieveAndGenerate query. The other operations do not use it, and neither do these with pojoRequest. |  | String |
| **modelId** (producer) | 
The ID or ARN of the model that retrieveAndGenerate generates the answer with, for example anthropic.claude-3-5-sonnet-20241022-v2:0. The other operations do not use it, and neither does retrieveAndGenerate with pojoRequest.

Enum values:

-   amazon.titan-text-express-v1
    
-   amazon.titan-text-lite-v1
    
-   amazon.titan-image-generator-v1
    
-   amazon.titan-embed-text-v1
    
-   amazon.titan-embed-image-v1
    
-   amazon.titan-text-premier-v1:0
    
-   amazon.titan-embed-text-v2:0
    
-   amazon.titan-image-generator-v2:0
    
-   amazon.nova-canvas-v1:0
    
-   amazon.nova-lite-v1:0
    
-   amazon.nova-micro-v1:0
    
-   amazon.nova-premier-v1:0
    
-   amazon.nova-pro-v1:0
    
-   amazon.nova-reel-v1:0
    
-   amazon.nova-reel-v1:1
    
-   amazon.nova-sonic-v1:0
    
-   amazon.rerank-v1:0
    
-   ai21.jamba-1-5-large-v1:0
    
-   ai21.jamba-1-5-mini-v1:0
    
-   anthropic.claude-3-sonnet-20240229-v1:0
    
-   anthropic.claude-3-5-sonnet-20240620-v1:0
    
-   anthropic.claude-3-5-sonnet-20241022-v2:0
    
-   anthropic.claude-3-haiku-20240307-v1:0
    
-   anthropic.claude-3-5-haiku-20241022-v1:0
    
-   anthropic.claude-3-opus-20240229-v1:0
    
-   anthropic.claude-3-7-sonnet-20250219-v1:0
    
-   anthropic.claude-opus-4-20250514-v1:0
    
-   anthropic.claude-sonnet-4-20250514-v1:0
    
-   cohere.command-r-plus-v1:0
    
-   cohere.command-r-v1:0
    
-   cohere.embed-english-v3
    
-   cohere.embed-multilingual-v3
    
-   cohere.rerank-v3-5:0
    
-   meta.llama3-8b-instruct-v1:0
    
-   meta.llama3-70b-instruct-v1:0
    
-   meta.llama3-1-8b-instruct-v1:0
    
-   meta.llama3-1-70b-instruct-v1:0
    
-   meta.llama3-1-405b-instruct-v1:0
    
-   meta.llama3-2-1b-instruct-v1:0
    
-   meta.llama3-2-3b-instruct-v1:0
    
-   meta.llama3-2-11b-instruct-v1:0
    
-   meta.llama3-2-90b-instruct-v1:0
    
-   meta.llama3-3-70b-instruct-v1:0
    
-   meta.llama4-maverick-17b-instruct-v1:0
    
-   meta.llama4-scout-17b-instruct-v1:0
    
-   mistral.mistral-7b-instruct-v0:2
    
-   mistral.mixtral-8x7b-instruct-v0:1
    
-   mistral.mistral-large-2402-v1:0
    
-   mistral.mistral-large-2407-v1:0
    
-   mistral.mistral-small-2402-v1:0
    
-   mistral.pixtral-large-2502-v1:0
    
-   stability.sd3-5-large-v1:0
    
-   stability.stable-image-control-sketch-v1:0
    
-   stability.stable-image-control-structure-v1:0
    
-   stability.stable-image-core-v1:1
    





 |  | String |
| **operation** (producer) | 

**Required** The operation that the producer performs. The CamelAwsBedrockAgentRuntimeOperation header replaces this option.

Enum values:

-   retrieveAndGenerate
    
-   invokeFlow
    
-   invokeAgent
    
-   invokeInlineAgent
    
-   retrieve
    





 |  | BedrockAgentRuntimeOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, which the producer sends as it is: a RetrieveAndGenerateRequest, RetrieveRequest, InvokeFlowRequest, InvokeAgentRequest or InvokeInlineAgentRequest. The options and headers that build the request are then not used, and a body of another type fails the exchange. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **region** (producer) | 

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
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **bedrockAgentRuntimeAsyncClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.bedrockagentruntime.BedrockAgentRuntimeAsyncClient for invokeFlow, invokeAgent and invokeInlineAgent, which receive their response as an event stream. When it is not set, the endpoint builds one from the credentials, region, proxy and endpoint override options: at start when the operation option is one of these, or else on first use, also when bedrockAgentRuntimeClient is set: without credentials options, that client uses the default credentials provider chain of the AWS SDK. The Camel endpoint does not close a client that is set or autowired. |  | BedrockAgentRuntimeAsyncClient |
| **bedrockAgentRuntimeClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.bedrockagentruntime.BedrockAgentRuntimeClient for retrieve and retrieveAndGenerate. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used for this client. When it is not set, the endpoint builds one from these options, also when bedrockAgentRuntimeAsyncClient is set: without credentials options, that client uses the default credentials provider chain of the AWS SDK. The Camel endpoint does not close a client that is set or autowired. |  | BedrockAgentRuntimeClient |
| **agentAliasId** (agent) | The ID of the alias of the agent that invokeAgent invokes. The CamelAwsBedrockAgentRuntimeAgentAliasId header replaces this option. |  | String |
| **agentId** (agent) | The ID of the agent that invokeAgent invokes. The CamelAwsBedrockAgentRuntimeAgentId header replaces this option. |  | String |
| **enableTrace** (agent) | Whether invokeFlow, invokeAgent and invokeInlineAgent ask for the trace events of the invocation, which the producer gives in the CamelAwsBedrockAgentRuntimeFlowTraces or CamelAwsBedrockAgentRuntimeAgentTraces header. The CamelAwsBedrockAgentRuntimeFlowEnableTrace header replaces it for invokeFlow, and the CamelAwsBedrockAgentRuntimeAgentEnableTrace header for the agent operations. | false | boolean |
| **foundationModel** (agent) | The ID of the foundation model that the inline agent of invokeInlineAgent uses, for example anthropic.claude-3-5-sonnet-20241022-v2:0. The CamelAwsBedrockAgentRuntimeAgentFoundationModel header replaces this option. |  | String |
| **instruction** (agent) | The instructions that tell the inline agent of invokeInlineAgent what to do and how to interact with users. The CamelAwsBedrockAgentRuntimeAgentInstruction header replaces this option. |  | String |
| **sessionId** (agent) | The ID of the session of invokeAgent and invokeInlineAgent: reuse the same value to continue the conversation. The CamelAwsBedrockAgentRuntimeSessionId header replaces this option. If neither is set, the producer uses a random ID for each message, and gives it in that header. |  | String |
| **streamOutputMode** (agent) | 

How invokeAgent and invokeInlineAgent give the answer: complete gives the whole text as a String, and chunks gives a List of the text of each chunk. In both modes the producer waits until the agent has finished. The CamelAwsBedrockAgentRuntimeAgentStreamOutputMode header replaces this option.

Enum values:

-   complete
    
-   chunks
    





 | complete | String |
| **flowAliasIdentifier** (flow) | The ID of the alias of the flow that invokeFlow invokes. The CamelAwsBedrockAgentRuntimeFlowAliasIdentifier header replaces this option. |  | String |
| **flowIdentifier** (flow) | The ID of the flow that invokeFlow invokes. The CamelAwsBedrockAgentRuntimeFlowIdentifier header replaces this option. |  | String |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP clients of Bedrock Agent Runtime connect through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP clients of Bedrock Agent Runtime connect through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP clients of Bedrock Agent Runtime use to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is required, unless bedrockAgentRuntimeClient or bedrockAgentRuntimeAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is required, unless bedrockAgentRuntimeClient or bedrockAgentRuntimeAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP clients of Bedrock Agent Runtime trust every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws-bedrock-agent-runtime.`

All 34 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | BedrockAgentRuntimeConfiguration |
| **knowledgeBaseId** (producer) | The ID of the knowledge base that retrieve and retrieveAndGenerate query. The other operations do not use it, and neither do these with pojoRequest. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **modelId** (producer) | 
The ID or ARN of the model that retrieveAndGenerate generates the answer with, for example anthropic.claude-3-5-sonnet-20241022-v2:0. The other operations do not use it, and neither does retrieveAndGenerate with pojoRequest.

Enum values:

-   amazon.titan-text-express-v1
    
-   amazon.titan-text-lite-v1
    
-   amazon.titan-image-generator-v1
    
-   amazon.titan-embed-text-v1
    
-   amazon.titan-embed-image-v1
    
-   amazon.titan-text-premier-v1:0
    
-   amazon.titan-embed-text-v2:0
    
-   amazon.titan-image-generator-v2:0
    
-   amazon.nova-canvas-v1:0
    
-   amazon.nova-lite-v1:0
    
-   amazon.nova-micro-v1:0
    
-   amazon.nova-premier-v1:0
    
-   amazon.nova-pro-v1:0
    
-   amazon.nova-reel-v1:0
    
-   amazon.nova-reel-v1:1
    
-   amazon.nova-sonic-v1:0
    
-   amazon.rerank-v1:0
    
-   ai21.jamba-1-5-large-v1:0
    
-   ai21.jamba-1-5-mini-v1:0
    
-   anthropic.claude-3-sonnet-20240229-v1:0
    
-   anthropic.claude-3-5-sonnet-20240620-v1:0
    
-   anthropic.claude-3-5-sonnet-20241022-v2:0
    
-   anthropic.claude-3-haiku-20240307-v1:0
    
-   anthropic.claude-3-5-haiku-20241022-v1:0
    
-   anthropic.claude-3-opus-20240229-v1:0
    
-   anthropic.claude-3-7-sonnet-20250219-v1:0
    
-   anthropic.claude-opus-4-20250514-v1:0
    
-   anthropic.claude-sonnet-4-20250514-v1:0
    
-   cohere.command-r-plus-v1:0
    
-   cohere.command-r-v1:0
    
-   cohere.embed-english-v3
    
-   cohere.embed-multilingual-v3
    
-   cohere.rerank-v3-5:0
    
-   meta.llama3-8b-instruct-v1:0
    
-   meta.llama3-70b-instruct-v1:0
    
-   meta.llama3-1-8b-instruct-v1:0
    
-   meta.llama3-1-70b-instruct-v1:0
    
-   meta.llama3-1-405b-instruct-v1:0
    
-   meta.llama3-2-1b-instruct-v1:0
    
-   meta.llama3-2-3b-instruct-v1:0
    
-   meta.llama3-2-11b-instruct-v1:0
    
-   meta.llama3-2-90b-instruct-v1:0
    
-   meta.llama3-3-70b-instruct-v1:0
    
-   meta.llama4-maverick-17b-instruct-v1:0
    
-   meta.llama4-scout-17b-instruct-v1:0
    
-   mistral.mistral-7b-instruct-v0:2
    
-   mistral.mixtral-8x7b-instruct-v0:1
    
-   mistral.mistral-large-2402-v1:0
    
-   mistral.mistral-large-2407-v1:0
    
-   mistral.mistral-small-2402-v1:0
    
-   mistral.pixtral-large-2502-v1:0
    
-   stability.sd3-5-large-v1:0
    
-   stability.stable-image-control-sketch-v1:0
    
-   stability.stable-image-control-structure-v1:0
    
-   stability.stable-image-core-v1:1
    





 |  | String |
| **operation** (producer) | 

**Required** The operation that the producer performs. The CamelAwsBedrockAgentRuntimeOperation header replaces this option.

Enum values:

-   retrieveAndGenerate
    
-   invokeFlow
    
-   invokeAgent
    
-   invokeInlineAgent
    
-   retrieve
    





 |  | BedrockAgentRuntimeOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, which the producer sends as it is: a RetrieveAndGenerateRequest, RetrieveRequest, InvokeFlowRequest, InvokeAgentRequest or InvokeInlineAgentRequest. The options and headers that build the request are then not used, and a body of another type fails the exchange. | false | boolean |
| **profileCredentialsName** (producer) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **region** (producer) | 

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
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **bedrockAgentRuntimeAsyncClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.bedrockagentruntime.BedrockAgentRuntimeAsyncClient for invokeFlow, invokeAgent and invokeInlineAgent, which receive their response as an event stream. When it is not set, the endpoint builds one from the credentials, region, proxy and endpoint override options: at start when the operation option is one of these, or else on first use, also when bedrockAgentRuntimeClient is set: without credentials options, that client uses the default credentials provider chain of the AWS SDK. The Camel endpoint does not close a client that is set or autowired. |  | BedrockAgentRuntimeAsyncClient |
| **bedrockAgentRuntimeClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.bedrockagentruntime.BedrockAgentRuntimeClient for retrieve and retrieveAndGenerate. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used for this client. When it is not set, the endpoint builds one from these options, also when bedrockAgentRuntimeAsyncClient is set: without credentials options, that client uses the default credentials provider chain of the AWS SDK. The Camel endpoint does not close a client that is set or autowired. |  | BedrockAgentRuntimeClient |
| **agentAliasId** (agent) | The ID of the alias of the agent that invokeAgent invokes. The CamelAwsBedrockAgentRuntimeAgentAliasId header replaces this option. |  | String |
| **agentId** (agent) | The ID of the agent that invokeAgent invokes. The CamelAwsBedrockAgentRuntimeAgentId header replaces this option. |  | String |
| **enableTrace** (agent) | Whether invokeFlow, invokeAgent and invokeInlineAgent ask for the trace events of the invocation, which the producer gives in the CamelAwsBedrockAgentRuntimeFlowTraces or CamelAwsBedrockAgentRuntimeAgentTraces header. The CamelAwsBedrockAgentRuntimeFlowEnableTrace header replaces it for invokeFlow, and the CamelAwsBedrockAgentRuntimeAgentEnableTrace header for the agent operations. | false | boolean |
| **foundationModel** (agent) | The ID of the foundation model that the inline agent of invokeInlineAgent uses, for example anthropic.claude-3-5-sonnet-20241022-v2:0. The CamelAwsBedrockAgentRuntimeAgentFoundationModel header replaces this option. |  | String |
| **instruction** (agent) | The instructions that tell the inline agent of invokeInlineAgent what to do and how to interact with users. The CamelAwsBedrockAgentRuntimeAgentInstruction header replaces this option. |  | String |
| **sessionId** (agent) | The ID of the session of invokeAgent and invokeInlineAgent: reuse the same value to continue the conversation. The CamelAwsBedrockAgentRuntimeSessionId header replaces this option. If neither is set, the producer uses a random ID for each message, and gives it in that header. |  | String |
| **streamOutputMode** (agent) | 

How invokeAgent and invokeInlineAgent give the answer: complete gives the whole text as a String, and chunks gives a List of the text of each chunk. In both modes the producer waits until the agent has finished. The CamelAwsBedrockAgentRuntimeAgentStreamOutputMode header replaces this option.

Enum values:

-   complete
    
-   chunks
    





 | complete | String |
| **flowAliasIdentifier** (flow) | The ID of the alias of the flow that invokeFlow invokes. The CamelAwsBedrockAgentRuntimeFlowAliasIdentifier header replaces this option. |  | String |
| **flowIdentifier** (flow) | The ID of the flow that invokeFlow invokes. The CamelAwsBedrockAgentRuntimeFlowIdentifier header replaces this option. |  | String |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP clients of Bedrock Agent Runtime connect through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP clients of Bedrock Agent Runtime connect through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP clients of Bedrock Agent Runtime use to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is required, unless bedrockAgentRuntimeClient or bedrockAgentRuntimeAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is required, unless bedrockAgentRuntimeClient or bedrockAgentRuntimeAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP clients of Bedrock Agent Runtime trust every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Bedrock Agent Runtime component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsBedrockAgentRuntimeOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   retrieveAndGenerate
    
-   invokeFlow
    
-   invokeAgent
    
-   invokeInlineAgent
    
-   retrieve
    





 |  | BedrockAgentRuntimeOperations |
| **CamelAwsBedrockAgentRuntimeCitations** (producer) Constant: [`CITATIONS`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#CITATIONS) | The citations of the answer, which link its parts to the sources that they come from. Set by retrieveAndGenerate, invokeAgent and invokeInlineAgent when the answer has citations. |  | List |
| **CamelAwsBedrockAgentRuntimeSessionId** (producer) Constant: [`SESSION_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#SESSION_ID) | The ID of the session. retrieveAndGenerate, invokeAgent and invokeInlineAgent read it to continue a session, and set it to the session of the response; for the agent operations it replaces the sessionId option. |  | String |
| **CamelAwsBedrockAgentRuntimeAgentId** (producer) Constant: [`AGENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_ID) | The ID of the agent for invokeAgent. It replaces the agentId option. |  | String |
| **CamelAwsBedrockAgentRuntimeAgentAliasId** (producer) Constant: [`AGENT_ALIAS_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_ALIAS_ID) | The ID of the alias of the agent for invokeAgent. It replaces the agentAliasId option. |  | String |
| **CamelAwsBedrockAgentRuntimeAgentEnableTrace** (producer) Constant: [`AGENT_ENABLE_TRACE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_ENABLE_TRACE) | Whether invokeAgent and invokeInlineAgent ask for the trace events of the invocation. It replaces the enableTrace option for them. |  | Boolean |
| **CamelAwsBedrockAgentRuntimeAgentEndSession** (producer) Constant: [`AGENT_END_SESSION`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_END_SESSION) | Whether invokeAgent and invokeInlineAgent end the session after this invocation. |  | Boolean |
| **CamelAwsBedrockAgentRuntimeAgentMemoryId** (producer) Constant: [`AGENT_MEMORY_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_MEMORY_ID) | The ID of the memory of the agent for invokeAgent, which keeps a summary of the earlier sessions. invokeInlineAgent does not read it. |  | String |
| **CamelAwsBedrockAgentRuntimeAgentStreamOutputMode** (producer) Constant: [`AGENT_STREAM_OUTPUT_MODE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_STREAM_OUTPUT_MODE) | The output mode of invokeAgent and invokeInlineAgent: complete or chunks. It replaces the streamOutputMode option. |  | String |
| **CamelAwsBedrockAgentRuntimeAgentFoundationModel** (producer) Constant: [`AGENT_FOUNDATION_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_FOUNDATION_MODEL) | The ID of the foundation model of the inline agent for invokeInlineAgent. It replaces the foundationModel option. |  | String |
| **CamelAwsBedrockAgentRuntimeAgentInstruction** (producer) Constant: [`AGENT_INSTRUCTION`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_INSTRUCTION) | The instructions of the inline agent for invokeInlineAgent. It replaces the instruction option. |  | String |
| **CamelAwsBedrockAgentRuntimeAgentTraces** (producer) Constant: [`AGENT_TRACES`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_TRACES) | The trace events of the invocation: TracePart elements for invokeAgent, and InlineAgentTracePart elements for invokeInlineAgent. Set when the trace is enabled and the agent sends trace events. |  | List |
| **CamelAwsBedrockAgentRuntimeAgentReturnControl** (producer) Constant: [`AGENT_RETURN_CONTROL`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_RETURN_CONTROL) | The actions that the agent returns to the caller to carry out, instead of calling an action group itself: ReturnControlPayload elements for invokeAgent, and InlineAgentReturnControlPayload elements for invokeInlineAgent. Set when the agent returns control. |  | List |
| **CamelAwsBedrockAgentRuntimeAgentFiles** (producer) Constant: [`AGENT_FILES`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#AGENT_FILES) | The files that the agent generated: FilePart elements for invokeAgent, and InlineAgentFilePart elements for invokeInlineAgent. Set when the agent sends files. |  | List |
| **CamelAwsBedrockAgentRuntimeFlowIdentifier** (producer) Constant: [`FLOW_IDENTIFIER`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#FLOW_IDENTIFIER) | The ID of the flow for invokeFlow. It replaces the flowIdentifier option. |  | String |
| **CamelAwsBedrockAgentRuntimeFlowAliasIdentifier** (producer) Constant: [`FLOW_ALIAS_IDENTIFIER`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#FLOW_ALIAS_IDENTIFIER) | The ID of the alias of the flow for invokeFlow. It replaces the flowAliasIdentifier option. |  | String |
| **CamelAwsBedrockAgentRuntimeFlowEnableTrace** (producer) Constant: [`FLOW_ENABLE_TRACE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#FLOW_ENABLE_TRACE) | Whether invokeFlow asks for the trace events of the flow. It replaces the enableTrace option for invokeFlow. |  | Boolean |
| **CamelAwsBedrockAgentRuntimeFlowExecutionId** (producer) Constant: [`FLOW_EXECUTION_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#FLOW_EXECUTION_ID) | The ID of a flow execution that invokeFlow continues, for a flow that waits for more input, as in a multi-turn conversation. |  | String |
| **CamelAwsBedrockAgentRuntimeFlowOutputs** (producer) Constant: [`FLOW_OUTPUTS`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#FLOW_OUTPUTS) | The output events of the flow, set by invokeFlow, as an empty List when the flow has no output. The body is the document of the last one. |  | List |
| **CamelAwsBedrockAgentRuntimeFlowTraces** (producer) Constant: [`FLOW_TRACES`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#FLOW_TRACES) | The trace events of the flow. Set by invokeFlow when the trace is enabled and the flow sends trace events. |  | List |
| **CamelAwsBedrockAgentRuntimeFlowCompletionReason** (producer) Constant: [`FLOW_COMPLETION_REASON`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#FLOW_COMPLETION_REASON) | The reason why the flow completed: SUCCESS, or INPUT\_REQUIRED when it waits for more input. Set by invokeFlow when the flow sends a completion event. |  | String |
| **CamelAwsBedrockAgentRuntimeRetrievedResults** (producer) Constant: [`RETRIEVED_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#RETRIEVED_RESULTS) | The results that retrieve found in the knowledge base, the same List as the body. |  | List |
| **CamelAwsBedrockAgentRuntimeNumberOfResults** (producer) Constant: [`NUMBER_OF_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#NUMBER_OF_RESULTS) | The maximum number of results that retrieve returns. If not set, Amazon Bedrock uses its default. |  | Integer |
| **CamelAwsBedrockAgentRuntimeSearchType** (producer) Constant: [`OVERRIDE_SEARCH_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#OVERRIDE_SEARCH_TYPE) | The search type of retrieve: HYBRID, which combines the vector search with a text search, or SEMANTIC, which uses the vector search only. If not set, Amazon Bedrock chooses one. |  | String |
| **CamelAwsBedrockAgentRuntimeNextToken** (producer) Constant: [`NEXT_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#NEXT_TOKEN) | The token of the next page of the results of retrieve. Set it to get that page; retrieve sets it when there are more results, and removes it when there are none. |  | String |
| **CamelAwsBedrockAgentRuntimeRetrieveGuardrailAction** (producer) Constant: [`RETRIEVE_GUARDRAIL_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/agentruntime/BedrockAgentRuntimeConstants.html#RETRIEVE_GUARDRAIL_ACTION) | Whether the guardrail of the knowledge base intervened in retrieve: INTERVENED or NONE. Set by retrieve when the response has it, and removed otherwise. |  | String |

## Message Body

The message body at each side of the AWS Bedrock Agent Runtime component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `map` | 
The question, the query or the input of the agent as text for retrieveAndGenerate, retrieve, invokeAgent and invokeInlineAgent: bytes, a stream or a file are read as text, a Map or a Jackson JsonNode is sent as JSON text, another POJO as its toString(), so take the text out of it first, and no body fails. invokeFlow takes a String, which becomes the document of the input node FlowInputNode, or a FlowInput or a List of FlowInput of the AWS SDK: another body is read as text, as for the other operations. With pojoRequest=true the request of the AWS SDK for the operation, such as a RetrieveAndGenerateRequest: another body fails.

-   With `operation=invokeFlow`: `text`, `bytes`, `stream`, `file`, `map`, `list` or `pojo`
    





 |
| **Producer output** | `text` or `list` | 

The answer as text for retrieveAndGenerate, with the citations and the session id in headers, and a List of KnowledgeBaseRetrievalResult for retrieve. invokeAgent and invokeInlineAgent give the answer as text, or a List of the chunks with streamOutputMode=chunks or the CamelAwsBedrockAgentRuntimeAgentStreamOutputMode header; the text is empty when the agent returns control. invokeFlow gives the document of the last output of the flow as text, or as a Document of the AWS SDK for another type, and keeps the body when the flow has no output.

-   With `operation=retrieveAndGenerate`: `text` (`java.lang.String`)
    
-   With `operation=retrieve`: `list` (`java.util.List<software.amazon.awssdk.services.bedrockagentruntime.model.KnowledgeBaseRetrievalResult>`)
    
-   With `operation=invokeFlow`: `text`, `pojo` or `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).