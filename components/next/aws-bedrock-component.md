# AWS Bedrock

Ask the AI models of Amazon Bedrock from a route, such as Claude, Amazon Nova, Llama or Mistral.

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

Jump to: [Endpoint Options](#_generated_endpoint) (27) | [Component Options](#_generated_component) (30) | [Message Headers](#_generated_headers) (23) | [Message Body](#_generated_body)

## Example

This route sends a question to a model, and logs the answer:

**Java**

```java
from("direct:ask")
    .setBody(constant("What is Apache Camel?"))
    .to("aws-bedrock:chat?operation=converse&modelId={{model}}")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:ask"/>
  <setBody>
    <constant>What is Apache Camel?</constant>
  </setBody>
  <to uri="aws-bedrock:chat?operation=converse&amp;modelId={{model}}"/>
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
                expression: What is Apache Camel?
        - to:
            uri: aws-bedrock:chat
            parameters:
              operation: converse
              modelId: "{{model}}"
        - log:
            message: "${body}"
```

The model is in `application.properties`, so you can change it without a change of the route:

```properties
model = eu.amazon.nova-2-lite-v1:0
```

The question goes in as text, and the answer comes back as text. This is the operation `converse`. It works the same with every model that can chat, so start with it. The word `chat` after the colon is only a label.

> **Note**
> A model does not remember. Each call is a new conversation, unless you send the earlier messages too. See [Conversations and Tools](others/aws-bedrock-examples.md).

## Choose a Model

AWS adds and removes models often. Take the ID from the [list of models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards.html) of AWS. There are two kinds of IDs:

  
| Kind | Example | What it means |
| --- | --- | --- |
| Model ID | `amazon.titan-embed-text-v2:0` | The model runs in your region |
| Inference profile ID | `eu.amazon.nova-2-lite-v1:0` | AWS sends the call to one of several regions, here in Europe. Other prefixes are `us.` and `global.` |

Most new models only work with an inference profile. If AWS answers that on-demand throughput is not supported, add the prefix. The ARN of a profile works too.

Before the first call, check these points:

-   The model must be available in your region.
    
-   For some models of Anthropic, you fill out a form about your use case once per account.
    
-   Models that AWS sells through its Marketplace also need the right to subscribe, such as `aws-marketplace:Subscribe`. Models of Amazon, Meta and Mistral do not.
    

AWS explains this in [Access to models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html).

> **Note**
> `camel validate` only knows older model IDs, and reports a newer one as an error when it is in the route. The route works. With the ID in `application.properties`, as above, there is no error.

## Login

Tell Camel to log in the same way as the AWS command line:

```properties
camel.component.aws-bedrock.use-default-credentials-provider = true
camel.component.aws-bedrock.region = eu-west-1
```

This works on your own machine after `aws configure`, and on EC2, ECS, EKS and Lambda with the role of the place where it runs. Without a login, the route does not start. See [Login](aws-summary.md#_login) on the AWS page for access keys, profiles and roles.

Your user or role needs the right `bedrock:InvokeModel`.

To stream, it also needs `bedrock:InvokeModelWithResponseStream`, and for guardrails `bedrock:ApplyGuardrail` and `bedrock:GetGuardrail`.

## Tell the Model How to Answer

Put a short instruction into the question itself. This works in every DSL:

**Java**

```java
from("direct:summary")
    .setBody(simple("Summarize this email in one sentence:\\n\\n${body}"))
    .to("aws-bedrock:chat?operation=converse&modelId={{model}}");
```

**XML**

```xml
<route>
  <from uri="direct:summary"/>
  <setBody>
    <simple>Summarize this email in one sentence:\n\n${body}</simple>
  </setBody>
  <to uri="aws-bedrock:chat?operation=converse&amp;modelId={{model}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:summary
      steps:
        - setBody:
            expression:
              simple:
                expression: "Summarize this email in one sentence:\n\n${body}"
        - to:
            uri: aws-bedrock:chat
            parameters:
              operation: converse
              modelId: "{{model}}"
```

For a system prompt or a limit of the answer, set headers. They take objects of the AWS library, so this is Java:

_Java-only: the headers take objects of the AWS library_

```java
from("direct:support")
    .setHeader("CamelAwsBedrockConverseSystem", constant(List.of(
        SystemContentBlock.fromText("You help the customers of a shop."))))
    .setHeader("CamelAwsBedrockConverseInferenceConfig", constant(
        InferenceConfiguration.builder().maxTokens(500).build()))
    .to("aws-bedrock:chat?operation=converse&modelId={{model}}");
```

  
| Header | Type | What it does |
| --- | --- | --- |
| `CamelAwsBedrockConverseSystem` | `List<SystemContentBlock>` | The system prompt: who the model is, and what it must do |
| `CamelAwsBedrockConverseInferenceConfig` | `InferenceConfiguration` | The longest answer (`maxTokens`), `temperature`, `topP` and `stopSequences` |
| `CamelAwsBedrockConverseMessages` | `List<Message>` | The whole conversation. Camel then does not look at the body |
| `CamelAwsBedrockConverseToolConfig` | `ToolConfiguration` | The tools that the model can ask for |
| `CamelAwsBedrockConverseAdditionalFields` | `Document` | Settings that only this model has |
> **Caution**
> These headers stay on the message. When a second `converse` step follows in the same route, it uses them again. Remove them first when you do not want this, above all `CamelAwsBedrockConverseMessages`.

## Check the Answer

> **Warning**
> An answer that was cut off or blocked does **not** fail your route. Check the header `CamelAwsBedrockConverseStopReason`.

**Java**

```java
from("direct:checked")
    .to("aws-bedrock:chat?operation=converse&modelId={{model}}")
    .filter(header("CamelAwsBedrockConverseStopReason").isNotEqualTo("end_turn"))
        .log(LoggingLevel.WARN,
            "No full answer: ${header.CamelAwsBedrockConverseStopReason}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:checked"/>
  <to uri="aws-bedrock:chat?operation=converse&amp;modelId={{model}}"/>
  <filter>
    <simple>${header.CamelAwsBedrockConverseStopReason} != 'end_turn'</simple>
    <log message="No full answer: ${header.CamelAwsBedrockConverseStopReason}"
         loggingLevel="WARN"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:checked
      steps:
        - to:
            uri: aws-bedrock:chat
            parameters:
              operation: converse
              modelId: "{{model}}"
        - filter:
            expression:
              simple:
                expression: "${header.CamelAwsBedrockConverseStopReason} != 'end_turn'"
            steps:
              - log:
                  message: "No full answer: ${header.CamelAwsBedrockConverseStopReason}"
                  loggingLevel: WARN
```

 
| Stop reason | What happened |
| --- | --- |
| `end_turn` | The model is done. This is the normal case |
| `max_tokens` | The answer is cut off at `maxTokens` |
| `guardrail_intervened` | Your guardrail has blocked the question or the answer |
| `content_filtered` | The filter of the model has blocked it |
| `tool_use` | The model wants the result of a tool |

The header `CamelAwsBedrockConverseUsage` says what the call has used, for example `${header.CamelAwsBedrockConverseUsage.totalTokens}`. The header `CamelAwsBedrockConverseOutputMessage` has the answer as an object of the AWS library.

## Streaming

The operation `converseStream` gets the answer in pieces. The option `streamOutputMode` says what is in the body:

-   `complete` (the default): the whole answer as one text, the same as with `converse`.
    
-   `chunks`: a list with the pieces.
    

> **Note**
> The route waits in both cases until the model is done. So streaming does not show the first words earlier.

**Java**

```java
from("direct:chunks")
    .to("aws-bedrock:chat?operation=converseStream&modelId={{model}}"
        + "&streamOutputMode=chunks")
    .log("${body.size} pieces, ${header.CamelAwsBedrockConverseStopReason}");
```

**XML**

```xml
<route>
  <from uri="direct:chunks"/>
  <to uri="aws-bedrock:chat?operation=converseStream&amp;modelId={{model}}&amp;streamOutputMode=chunks"/>
  <log message="${body.size} pieces, ${header.CamelAwsBedrockConverseStopReason}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chunks
      steps:
        - to:
            uri: aws-bedrock:chat
            parameters:
              operation: converseStream
              modelId: "{{model}}"
              streamOutputMode: chunks
        - log:
            message: "${body.size} pieces, ${header.CamelAwsBedrockConverseStopReason}"
```

The headers are the same as with `converse`, without `CamelAwsBedrockConverseOutputMessage`. The header `CamelAwsBedrockChunkCount` has the number of pieces. Set `includeStreamingMetadata=false` to get no headers.

## Guardrails

A guardrail checks the question and the answer. It blocks topics that you do not want, or hides personal data. Create it in the console of Amazon Bedrock, and use its ID:

**Java**

```java
from("direct:safe")
    .to("aws-bedrock:chat?operation=converse&modelId={{model}}"
        + "&guardrailIdentifier=abc123xyz&guardrailVersion=1")
    .log("${header.CamelAwsBedrockConverseStopReason}: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:safe"/>
  <to uri="aws-bedrock:chat?operation=converse&amp;modelId={{model}}&amp;guardrailIdentifier=abc123xyz&amp;guardrailVersion=1"/>
  <log message="${header.CamelAwsBedrockConverseStopReason}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:safe
      steps:
        - to:
            uri: aws-bedrock:chat
            parameters:
              operation: converse
              modelId: "{{model}}"
              guardrailIdentifier: abc123xyz
              guardrailVersion: 1
        - log:
            message: "${header.CamelAwsBedrockConverseStopReason}: ${body}"
```

When the guardrail blocks something, the body has the text that you wrote for this case in the console, and the stop reason is `guardrail_intervened`.

Without `guardrailVersion`, AWS takes the version `DRAFT`, which is the one that you edit. Use a number in production. With `guardrailTrace=true`, the header `CamelAwsBedrockGuardrailTrace` says what the guardrail has found.

For one message, set the header `CamelAwsBedrockGuardrailConfig` in Java, with a `GuardrailConfiguration` of the AWS library. It replaces the options.

> **Note**
> The operations `invokeTextModel`, `invokeImageModel` and `invokeEmbeddingsModel` do not use the guardrail options.

### Check a Text Without a Model

The operation `applyGuardrail` checks any text, for example before you store it, or before you send it to a model somewhere else. The text is in the body:

**Java**

```java
from("direct:comment")
    .setProperty("comment", body())
    .to("aws-bedrock:check?operation=applyGuardrail"
        + "&guardrailIdentifier=abc123xyz&guardrailVersion=1")
    .filter(body().isEqualTo("GUARDRAIL_INTERVENED"))
        .log("Blocked: ${header.CamelAwsBedrockGuardrailOutput[0].text}")
        .stop()
    .end()
    .setBody(exchangeProperty("comment"))
    .to("direct:store");
```

**XML**

```xml
<route>
  <from uri="direct:comment"/>
  <setProperty name="comment">
    <simple>${body}</simple>
  </setProperty>
  <to uri="aws-bedrock:check?operation=applyGuardrail&amp;guardrailIdentifier=abc123xyz&amp;guardrailVersion=1"/>
  <filter>
    <simple>${body} == 'GUARDRAIL_INTERVENED'</simple>
    <log message="Blocked: ${header.CamelAwsBedrockGuardrailOutput[0].text}"/>
    <stop/>
  </filter>
  <setBody>
    <exchangeProperty>comment</exchangeProperty>
  </setBody>
  <to uri="direct:store"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:comment
      steps:
        - setProperty:
            name: comment
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: aws-bedrock:check
            parameters:
              operation: applyGuardrail
              guardrailIdentifier: abc123xyz
              guardrailVersion: "1"
        - filter:
            expression:
              simple:
                expression: "${body} == 'GUARDRAIL_INTERVENED'"
            steps:
              - log:
                  message: "Blocked: ${header.CamelAwsBedrockGuardrailOutput[0].text}"
              - stop: {}
        - setBody:
            expression:
              exchangeProperty:
                expression: comment
        - to:
            uri: direct:store
```

> **Caution**
> The body is then `NONE` or `GUARDRAIL_INTERVENED`, and no longer your text. So keep the text first, as above.

When the guardrail only hides personal data, the body is also `GUARDRAIL_INTERVENED`, and the header `CamelAwsBedrockGuardrailOutput` has the cleaned text. Set the header `CamelAwsBedrockGuardrailSource` to `OUTPUT` when the text is the answer of a model. The details are in the header `CamelAwsBedrockGuardrailAssessments`.

### Guardrails and Streaming

With `converseStream`, the option `guardrailStreamProcessingMode` says when the guardrail checks the pieces:

-   `sync` (the default): before you get them. This takes a little longer.
    
-   `async`: while you already get them. Text that the guardrail does not allow can come through, and it cannot hide personal data.
    

To choose this for one message, put a `GuardrailStreamConfiguration` into the header `CamelAwsBedrockGuardrailConfig`.

## Turn Text into a Vector

To search by meaning, you need the text as a list of numbers, which is called an embedding. The operation `converse` cannot do this. Use `invokeEmbeddingsModel`, which takes a request in the format of the model:

**Java**

```java
from("direct:embed")
    .setBody().body(String.class, text -> Map.of("inputText", text))
    .setHeader("CamelAwsBedrockContentType", constant("application/json"))
    .setHeader("CamelAwsBedrockAcceptContentType",
        constant("application/json"))
    .to("aws-bedrock:embed?operation=invokeEmbeddingsModel"
        + "&modelId=amazon.titan-embed-text-v2:0")
    .setBody(simple("${body.body.asUtf8String}"))
    .unmarshal().json()
    .log("${body[embedding]}");
```

**XML**

```xml
<route>
  <from uri="direct:embed"/>
  <setBody>
    <groovy>[inputText: body]</groovy>
  </setBody>
  <setHeader name="CamelAwsBedrockContentType">
    <constant>application/json</constant>
  </setHeader>
  <setHeader name="CamelAwsBedrockAcceptContentType">
    <constant>application/json</constant>
  </setHeader>
  <to uri="aws-bedrock:embed?operation=invokeEmbeddingsModel&amp;modelId=amazon.titan-embed-text-v2:0"/>
  <setBody>
    <simple>${body.body.asUtf8String}</simple>
  </setBody>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="${body[embedding]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:embed
      steps:
        - setBody:
            expression:
              groovy:
                expression: "[inputText: body]"
        - setHeader:
            name: CamelAwsBedrockContentType
            expression:
              constant:
                expression: application/json
        - setHeader:
            name: CamelAwsBedrockAcceptContentType
            expression:
              constant:
                expression: application/json
        - to:
            uri: aws-bedrock:embed
            parameters:
              operation: invokeEmbeddingsModel
              modelId: "amazon.titan-embed-text-v2:0"
        - setBody:
            expression:
              simple:
                expression: "${body.body.asUtf8String}"
        - unmarshal:
            json: {}
        - log:
            message: "${body[embedding]}"
```

Camel makes the JSON from the `Map`, so quotes in the text do no harm. The answer is an object of the AWS library, and its `body` is the JSON.

Store the vector for example with [S3 Vectors](aws2-s3-vectors-component.md). Other models, and images, are in [Requests in the Format of a Model](others/aws-bedrock-models.md).

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAwsBedrockOperation`. There is no default.

  
| Operation | The body | What you get |
| --- | --- | --- |
| **For every chat model** |
| `converse` | The question as text | The answer as text |
| `converseStream` | The question as text | The answer as text, or as a list of pieces |
| **Guardrails** |
| `applyGuardrail` | The text to check | `NONE` or `GUARDRAIL_INTERVENED` |
| **In the format of a model** |
| `invokeTextModel` | JSON, or a `Map` | Depends on the model, see [Requests in the Format of a Model](others/aws-bedrock-models.md) |
| `invokeTextModelStreaming` | JSON, or a `Map` | The answer as text, or as a list of pieces |
| `invokeEmbeddingsModel` | JSON, or a `Map` | The `InvokeModelResponse` of the AWS library |
| `invokeImageModel` | JSON, or a `Map` | A JSON list with the images, in Base64 |

`invokeImageModelStreaming` and `invokeEmbeddingsModelStreaming` are deprecated, as these models do not stream.

## Your Own Request

For a setting that has no header, make the request with the AWS library, and set `pojoRequest=true`. Camel sends it as it is:

_Java-only: the request is an object of the AWS library_

```java
from("direct:own")
    .setBody(e -> ConverseRequest.builder()
        .modelId("eu.amazon.nova-2-lite-v1:0")
        .messages(Message.builder()
            .role(ConversationRole.USER)
            .content(ContentBlock.fromText(
                e.getMessage().getBody(String.class)))
            .build())
        .build())
    .to("aws-bedrock:chat?operation=converse&pojoRequest=true");
```

The request then has the model, so you can leave out `modelId`.

For your own client, see [Your Own Client](aws-summary.md#_your_own_client), with the option `bedrockRuntimeClient` or `bedrockRuntimeAsyncClient`. The streaming operations use the second one. When you give only one of them, Camel makes the other one from the options of the endpoint.

## More

-   [Conversations and Tools](others/aws-bedrock-examples.md): a chat that remembers, and a model that calls your code.
    
-   [Requests in the Format of a Model](others/aws-bedrock-models.md): text, images and vectors with `invokeTextModel` and the other invoke operations.
    
-   [AWS Bedrock Agent Runtime](aws-bedrock-agent-runtime-component.md): answers from your own documents.
    
-   [LangChain4j Agent](langchain4j-agent-component.md): the same models with `provider=bedrock`, where your routes are the tools, with memory.
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS Bedrock endpoint is configured using URI syntax:

```
aws-bedrock:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A logical name of the endpoint, which you choose freely. The producer does not use it: the model and the operation are given by options and headers. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **guardrailIdentifier** (producer) | The ID or ARN of the guardrail to apply. converse and converseStream apply it when the CamelAwsBedrockGuardrailConfig header is not set, and applyGuardrail uses it when the CamelAwsBedrockGuardrailIdentifier header is not set. Not used with pojoRequest. |  | String |
| **guardrailStreamProcessingMode** (producer) | 
How converseStream applies the guardrail of the guardrailIdentifier option to the streamed response. With sync, Bedrock buffers the chunks and checks them with the guardrail before it sends them. With async, Bedrock sends the chunks at once and checks them in the background, so chunks that the guardrail would block can be sent before it blocks the rest, and masking of sensitive information is not supported. Not used when the CamelAwsBedrockGuardrailConfig header is set.

Enum values:

-   sync
    
-   async
    





 | sync | String |
| **guardrailTrace** (producer) | Whether converse and converseStream ask for the trace of the guardrail of the guardrailIdentifier option, which the producer gives in the CamelAwsBedrockGuardrailTrace header. Not used when the CamelAwsBedrockGuardrailConfig header is set, and not used by applyGuardrail. | false | boolean |
| **guardrailVersion** (producer) | The version of the guardrail, a number such as 1, or DRAFT for its working draft. converse and converseStream use it together with guardrailIdentifier, and applyGuardrail also with the guardrail of the CamelAwsBedrockGuardrailIdentifier header. | DRAFT | String |
| **includeStreamingMetadata** (producer) | Whether the streaming operations and converseStream set headers about the response: the chunk count, the completion reason and the token count for the invoke operations, and the chunk count, stop reason, usage and guardrail trace for converseStream, each when the model sends it. | true | boolean |
| **modelId** (producer) | 

**Required** The ID of the model to invoke, for example anthropic.claude-3-5-sonnet-20241022-v2:0, or of a cross-region inference profile, such as us.anthropic.claude-3-5-sonnet-20241022-v2:0, or its ARN. invokeTextModel and the streaming operations read the response in the format of the model family that the ID names. applyGuardrail does not use it, and with pojoRequest the model of the request is used instead.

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

**Required** The operation that the producer performs. The CamelAwsBedrockOperation header replaces this option. The invokeImageModelStreaming and invokeEmbeddingsModelStreaming operations are deprecated, as the image generation and embedding models do not stream: use invokeImageModel, invokeEmbeddingsModel or invokeTextModelStreaming instead.

Enum values:

-   invokeTextModel
    
-   invokeImageModel
    
-   invokeEmbeddingsModel
    
-   invokeTextModelStreaming
    
-   invokeImageModelStreaming
    
-   invokeEmbeddingsModelStreaming
    
-   converse
    
-   converseStream
    
-   applyGuardrail
    





 |  | BedrockOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, which the producer sends as it is: an InvokeModelRequest for the invoke operations, an InvokeModelWithResponseStreamRequest for the streaming ones, or a ConverseRequest, ConverseStreamRequest or ApplyGuardrailRequest. The options and headers that build the request are then not used, and a body of another type fails the exchange. | false | boolean |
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
| **streamOutputMode** (producer) | 

How the streaming operations and converseStream give the response: complete gives the whole text as a String, and chunks gives a List of the text of each chunk. In both modes the producer waits until the model has finished. The CamelAwsBedrockStreamOutputMode header replaces this option.

Enum values:

-   complete
    
-   chunks
    





 | complete | String |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **bedrockRuntimeAsyncClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.bedrockruntime.BedrockRuntimeAsyncClient for the streaming operations: invokeTextModelStreaming, its deprecated variants and converseStream. When it is not set, the endpoint builds one from the credentials, region, proxy and endpoint override options, also when bedrockRuntimeClient is set: without credentials options, that client uses the default credentials provider chain of the AWS SDK. The Camel endpoint does not close a client that is set or autowired. |  | BedrockRuntimeAsyncClient |
| **bedrockRuntimeClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.bedrockruntime.BedrockRuntimeClient for the operations that do not stream: invokeTextModel, invokeImageModel, invokeEmbeddingsModel, converse and applyGuardrail. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used for this client. When it is not set, the endpoint builds one from these options, also when bedrockRuntimeAsyncClient is set: without credentials options, that client uses the default credentials provider chain of the AWS SDK. The Camel endpoint does not close a client that is set or autowired. |  | BedrockRuntimeClient |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP clients of Bedrock Runtime connect through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP clients of Bedrock Runtime connect through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP clients of Bedrock Runtime use to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is required, unless bedrockRuntimeClient or bedrockRuntimeAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is required, unless bedrockRuntimeClient or bedrockRuntimeAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP clients of Bedrock Runtime trust every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws-bedrock.`

All 30 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints of the component start from. Each endpoint uses a copy of it, in which its own URI options replace the values. |  | BedrockConfiguration |
| **guardrailIdentifier** (producer) | The ID or ARN of the guardrail to apply. converse and converseStream apply it when the CamelAwsBedrockGuardrailConfig header is not set, and applyGuardrail uses it when the CamelAwsBedrockGuardrailIdentifier header is not set. Not used with pojoRequest. |  | String |
| **guardrailStreamProcessingMode** (producer) | 
How converseStream applies the guardrail of the guardrailIdentifier option to the streamed response. With sync, Bedrock buffers the chunks and checks them with the guardrail before it sends them. With async, Bedrock sends the chunks at once and checks them in the background, so chunks that the guardrail would block can be sent before it blocks the rest, and masking of sensitive information is not supported. Not used when the CamelAwsBedrockGuardrailConfig header is set.

Enum values:

-   sync
    
-   async
    





 | sync | String |
| **guardrailTrace** (producer) | Whether converse and converseStream ask for the trace of the guardrail of the guardrailIdentifier option, which the producer gives in the CamelAwsBedrockGuardrailTrace header. Not used when the CamelAwsBedrockGuardrailConfig header is set, and not used by applyGuardrail. | false | boolean |
| **guardrailVersion** (producer) | The version of the guardrail, a number such as 1, or DRAFT for its working draft. converse and converseStream use it together with guardrailIdentifier, and applyGuardrail also with the guardrail of the CamelAwsBedrockGuardrailIdentifier header. | DRAFT | String |
| **includeStreamingMetadata** (producer) | Whether the streaming operations and converseStream set headers about the response: the chunk count, the completion reason and the token count for the invoke operations, and the chunk count, stop reason, usage and guardrail trace for converseStream, each when the model sends it. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **modelId** (producer) | 

**Required** The ID of the model to invoke, for example anthropic.claude-3-5-sonnet-20241022-v2:0, or of a cross-region inference profile, such as us.anthropic.claude-3-5-sonnet-20241022-v2:0, or its ARN. invokeTextModel and the streaming operations read the response in the format of the model family that the ID names. applyGuardrail does not use it, and with pojoRequest the model of the request is used instead.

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

**Required** The operation that the producer performs. The CamelAwsBedrockOperation header replaces this option. The invokeImageModelStreaming and invokeEmbeddingsModelStreaming operations are deprecated, as the image generation and embedding models do not stream: use invokeImageModel, invokeEmbeddingsModel or invokeTextModelStreaming instead.

Enum values:

-   invokeTextModel
    
-   invokeImageModel
    
-   invokeEmbeddingsModel
    
-   invokeTextModelStreaming
    
-   invokeImageModelStreaming
    
-   invokeEmbeddingsModelStreaming
    
-   converse
    
-   converseStream
    
-   applyGuardrail
    





 |  | BedrockOperations |
| **overrideEndpoint** (producer) | Whether to send the requests to the URI of the uriEndpointOverride option instead of the endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (producer) | Whether the body is the request object of the AWS SDK for the operation, which the producer sends as it is: an InvokeModelRequest for the invoke operations, an InvokeModelWithResponseStreamRequest for the streaming ones, or a ConverseRequest, ConverseStreamRequest or ApplyGuardrailRequest. The options and headers that build the request are then not used, and a body of another type fails the exchange. | false | boolean |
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
| **streamOutputMode** (producer) | 

How the streaming operations and converseStream give the response: complete gives the whole text as a String, and chunks gives a List of the text of each chunk. In both modes the producer waits until the model has finished. The CamelAwsBedrockStreamOutputMode header replaces this option.

Enum values:

-   complete
    
-   chunks
    





 | complete | String |
| **uriEndpointOverride** (producer) | The URI of the endpoint to use instead of the endpoint of the region, for example [http://localhost:4566](http://localhost:4566) for a local emulator. It is used only when overrideEndpoint is true. |  | String |
| **useDefaultCredentialsProvider** (producer) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (producer) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **bedrockRuntimeAsyncClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.bedrockruntime.BedrockRuntimeAsyncClient for the streaming operations: invokeTextModelStreaming, its deprecated variants and converseStream. When it is not set, the endpoint builds one from the credentials, region, proxy and endpoint override options, also when bedrockRuntimeClient is set: without credentials options, that client uses the default credentials provider chain of the AWS SDK. The Camel endpoint does not close a client that is set or autowired. |  | BedrockRuntimeAsyncClient |
| **bedrockRuntimeClient** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.bedrockruntime.BedrockRuntimeClient for the operations that do not stream: invokeTextModel, invokeImageModel, invokeEmbeddingsModel, converse and applyGuardrail. When this option is set or autowired, the credentials, region, proxy, endpoint override and trustAllCertificates options are not used for this client. When it is not set, the endpoint builds one from these options, also when bedrockRuntimeAsyncClient is set: without credentials options, that client uses the default credentials provider chain of the AWS SDK. The Camel endpoint does not close a client that is set or autowired. |  | BedrockRuntimeClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the HTTP clients of Bedrock Runtime connect through. The proxy is used only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the HTTP clients of Bedrock Runtime connect through. The proxy is used only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol that the HTTP clients of Bedrock Runtime use to connect to the proxy. It is used only when the proxyHost and proxyPort options are set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. It is required, unless bedrockRuntimeClient or bedrockRuntimeAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. It is required, unless bedrockRuntimeClient or bedrockRuntimeAsyncClient is set or useDefaultCredentialsProvider or useProfileCredentialsProvider is true. It is also required when useSessionCredentials is true. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the HTTP clients of Bedrock Runtime trust every TLS certificate without checking it. It applies to any endpoint, not only to an overridden one, so use it only for testing, for example against a local emulator. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS Bedrock component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsBedrockOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   invokeTextModel
    
-   invokeImageModel
    
-   invokeEmbeddingsModel
    
-   invokeTextModelStreaming
    
-   invokeImageModelStreaming
    
-   invokeEmbeddingsModelStreaming
    
-   converse
    
-   converseStream
    
-   applyGuardrail
    





 |  | BedrockOperations |
| **CamelAwsBedrockContentType** (producer) Constant: [`MODEL_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#MODEL_CONTENT_TYPE) | The MIME type of the request body of the invoke operations, usually application/json. The invoke operations fail without it, unless pojoRequest is true. |  | String |
| **CamelAwsBedrockAcceptContentType** (producer) Constant: [`MODEL_ACCEPT_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#MODEL_ACCEPT_CONTENT_TYPE) | The MIME type of the response that the invoke operations ask the model for, usually application/json. The invoke operations fail without it, unless pojoRequest is true. |  | String |
| **CamelAwsBedrockStreamOutputMode** (producer) Constant: [`STREAM_OUTPUT_MODE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#STREAM_OUTPUT_MODE) | The output mode of the streaming operations and converseStream: complete or chunks. It replaces the streamOutputMode option. |  | String |
| **CamelAwsBedrockCompletionReason** (producer) Constant: [`STREAMING_COMPLETION_REASON`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#STREAMING_COMPLETION_REASON) | The reason why the model stopped generating, in the terms of its model family, such as end\_turn or FINISH. Set by the streaming invoke operations when includeStreamingMetadata is true and the model sends it. |  | String |
| **CamelAwsBedrockTokenCount** (producer) Constant: [`STREAMING_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#STREAMING_TOKEN_COUNT) | The number of tokens that the model generated. Set by the streaming invoke operations when includeStreamingMetadata is true and the model sends a count. |  | Integer |
| **CamelAwsBedrockChunkCount** (producer) Constant: [`STREAMING_CHUNK_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#STREAMING_CHUNK_COUNT) | The number of chunks of the response stream. Set by the streaming invoke operations and converseStream when includeStreamingMetadata is true. |  | Integer |
| **CamelAwsBedrockConverseMessages** (producer) Constant: [`CONVERSE_MESSAGES`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#CONVERSE_MESSAGES) | The messages of the conversation for converse and converseStream, as a List of Message of the AWS SDK. When not set, the body as text is sent as one user message. |  | List |
| **CamelAwsBedrockConverseSystem** (producer) Constant: [`CONVERSE_SYSTEM`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#CONVERSE_SYSTEM) | The system prompts for converse and converseStream, as a List of SystemContentBlock of the AWS SDK. |  | List |
| **CamelAwsBedrockConverseInferenceConfig** (producer) Constant: [`CONVERSE_INFERENCE_CONFIG`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#CONVERSE_INFERENCE_CONFIG) | The inference parameters for converse and converseStream, such as maxTokens, temperature and topP. |  | InferenceConfiguration |
| **CamelAwsBedrockConverseToolConfig** (producer) Constant: [`CONVERSE_TOOL_CONFIG`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#CONVERSE_TOOL_CONFIG) | The tools that the model can ask to use in converse and converseStream, and how it chooses them. |  | ToolConfiguration |
| **CamelAwsBedrockConverseAdditionalFields** (producer) Constant: [`CONVERSE_ADDITIONAL_MODEL_REQUEST_FIELDS`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#CONVERSE_ADDITIONAL_MODEL_REQUEST_FIELDS) | The request fields of the model that the Converse API does not define, for converse and converseStream, as a Document of the AWS SDK. |  | Document |
| **CamelAwsBedrockConverseStopReason** (producer) Constant: [`CONVERSE_STOP_REASON`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#CONVERSE_STOP_REASON) | The reason why the model stopped generating, such as end\_turn, tool\_use or max\_tokens. Set by converse, and by converseStream when includeStreamingMetadata is true. |  | String |
| **CamelAwsBedrockConverseUsage** (producer) Constant: [`CONVERSE_USAGE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#CONVERSE_USAGE) | The input, output and total token counts of the request. Set by converse, and by converseStream when includeStreamingMetadata is true. |  | TokenUsage |
| **CamelAwsBedrockConverseOutputMessage** (producer) Constant: [`CONVERSE_OUTPUT_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#CONVERSE_OUTPUT_MESSAGE) | The message that the model returned, with all its content blocks, such as the requests to use a tool, while the body has only its text. Set by converse only. |  | Message |
| **CamelAwsBedrockGuardrailConfig** (producer) Constant: [`GUARDRAIL_CONFIG`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#GUARDRAIL_CONFIG) | The guardrail to apply in converse and converseStream, as a GuardrailConfiguration of the AWS SDK; converseStream also takes a GuardrailStreamConfiguration. It replaces the guardrailIdentifier, guardrailVersion and guardrailTrace options. |  | GuardrailConfiguration |
| **CamelAwsBedrockGuardrailIdentifier** (producer) Constant: [`GUARDRAIL_IDENTIFIER`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#GUARDRAIL_IDENTIFIER) | The ID or ARN of the guardrail for applyGuardrail. It replaces the guardrailIdentifier option. converse and converseStream do not read it. |  | String |
| **CamelAwsBedrockGuardrailContent** (producer) Constant: [`GUARDRAIL_CONTENT`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#GUARDRAIL_CONTENT) | The content that applyGuardrail checks, as a List of GuardrailContentBlock of the AWS SDK. When not set, the body as text is checked. |  | List |
| **CamelAwsBedrockGuardrailSource** (producer) Constant: [`GUARDRAIL_SOURCE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#GUARDRAIL_SOURCE) | Whether applyGuardrail checks the content as the input of a model (INPUT) or as its output (OUTPUT). The default is INPUT. |  | String |
| **CamelAwsBedrockGuardrailOutput** (producer) Constant: [`GUARDRAIL_OUTPUT`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#GUARDRAIL_OUTPUT) | The output of the guardrail, such as the blocked message or the text with masked content. Set by applyGuardrail when the guardrail returns it. |  | List |
| **CamelAwsBedrockGuardrailTrace** (producer) Constant: [`GUARDRAIL_TRACE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#GUARDRAIL_TRACE) | The trace of the guardrail evaluation. Set by converse, and by converseStream when includeStreamingMetadata is true, when the trace of the guardrail is enabled. |  | GuardrailTraceAssessment |
| **CamelAwsBedrockGuardrailAssessments** (producer) Constant: [`GUARDRAIL_ASSESSMENTS`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#GUARDRAIL_ASSESSMENTS) | The assessments of the policies of the guardrail, such as its content and topic policies. Set by applyGuardrail. |  | List |
| **CamelAwsBedrockGuardrailUsage** (producer) Constant: [`GUARDRAIL_USAGE`](https://javadoc.io/doc/org.apache.camel/camel-aws-bedrock/latest/org/apache/camel/component/aws2/bedrock/runtime/BedrockConstants.html#GUARDRAIL_USAGE) | The number of text units that each policy of the guardrail processed. Set by applyGuardrail. |  | GuardrailUsage |

## Message Body

The message body at each side of the AWS Bedrock component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `map` | 
The request of the model as JSON text for the invoke operations, which also need the CamelAwsBedrockContentType and CamelAwsBedrockAcceptContentType headers. Bytes, a stream or a file are sent as they are, and a Map or a Jackson JsonNode is marshalled to JSON: marshal another POJO to JSON first. No body fails. converse and converseStream take the messages of the CamelAwsBedrockConverseMessages header, or else the body as text as one user message; applyGuardrail takes the CamelAwsBedrockGuardrailContent header, or else the body as text. With pojoRequest=true an InvokeModelRequest of the AWS SDK: another body fails.

-   With `operation=converse`: `text`
    
-   With `operation=converseStream`: `text`
    
-   With `operation=applyGuardrail`: `text`
    





 |
| **Producer output** | `text` or `list` | 

The streaming operations and converseStream give the text, or a List of the chunks with streamOutputMode=chunks: an image or embedding model fails, as it does not stream. invokeTextModel gives the JSON response as text for the Amazon Titan models, and a Jackson JsonNode for the others: the response, or the generated text for Llama, Cohere and Claude 2. invokeImageModel gives a JsonNode array of the images as Base64 text, and invokeEmbeddingsModel the InvokeModelResponse of the AWS SDK. converse gives the answer as text, empty when the model asks for a tool, and applyGuardrail its action as text: NONE or GUARDRAIL\_INTERVENED.

-   With `operation=invokeTextModel`: `text` or `pojo`
    
-   With `operation=invokeImageModel`: `pojo`
    
-   With `operation=invokeEmbeddingsModel`: `pojo` (`software.amazon.awssdk.services.bedrockruntime.model.InvokeModelResponse`)
    
-   With `operation=converse`: `text` (`java.lang.String`)
    
-   With `operation=applyGuardrail`: `text` (`java.lang.String`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).