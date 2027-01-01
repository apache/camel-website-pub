# Google Vertex AI

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Ask the AI models in Google Cloud: Gemini, Claude and others. They write text, make pictures, look at pictures, and turn text into embeddings for a search.

-   **Category**: AI, Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-vertexai.md)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-vertexai</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-vertexai-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-vertexai` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (18) | [Message Headers](#_generated_headers) (33) | [Message Body](#_generated_body)

## Example

This route asks Gemini to write a short text about each file:

**Java**

```java
from("file:letters")
    .setHeader("CamelGoogleVertexAISystemInstruction", constant("Write one sentence that says what this letter is about."))
    .to("google-vertexai:my-project:global:{{gemini.model}}")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="file:letters"/>
  <setHeader name="CamelGoogleVertexAISystemInstruction">
    <constant>Write one sentence that says what this letter is about.</constant>
  </setHeader>
  <to uri="google-vertexai:my-project:global:{{gemini.model}}"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:letters
      steps:
        - setHeader:
            name: CamelGoogleVertexAISystemInstruction
            expression:
              constant:
                expression: Write one sentence that says what this letter is about.
        - to:
            uri: google-vertexai:my-project:global:{{gemini.model}}
        - log:
            message: "${body}"
```

The body is the question, and after the call it is the answer. The address has your project, the location of the model, and its name.

Google replaces the models often, and turns the old ones off after about a year. So keep the name in `application.properties`, and take it from the [list of Google](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions):

```properties
gemini.model = gemini-3.1-flash-lite
```

> **Note**
> You must turn on the Vertex AI API in your project once: `gcloud services enable aiplatform.googleapis.com`.

## Login

On Google Cloud, such as on GKE or Cloud Run, you need no setting. Camel takes the service account of the place where it runs. On your own machine, it takes your user, after `gcloud auth application-default login`.

Everywhere else, use the key file of a service account:

```properties
camel.component.google-vertexai.service-account-key = file:/etc/camel/google-key.json
```

See [Login](google-summary.md#_login) on the Google page for more ways, such as from another cloud without a key file.

## What You Can Ask

  
| `operation` | What it does | The body after it |
| --- | --- | --- |
| `generateText` | Answers a question. This is the default. `generateChat` and `generateCode` do the same | The answer, as text |
| `generateChatStreaming` | The same, in small parts. Your route still gets all of it at the end | The answer, as text. With `streamOutputMode=chunks`, a list of the parts |
| `generateMultimodal` | Answers a question about a picture, a video or a sound. See [below](#_ask_about_a_picture) | The answer, as text |
| `generateImage` | Makes pictures, with a model for pictures | A list of `Image`, with `imageBytes()` |
| `generateEmbeddings` | Turns text into numbers, with a model for embeddings. The body can be one text or a list | A list with one list of numbers for each text |
| `rawPredict` | Asks Claude, Llama or Mistral. See [below](#_claude_llama_and_mistral) | The answer |
| `streamRawPredict` | The same, in small parts | The answer, when it is complete |

-   **Settings** such as `temperature` and `maxOutputTokens` are options, and there is a header for each. The answer has at most 1,024 tokens by default, and ends in the middle when this is not enough. The header `CamelGoogleVertexAIFinishReason` is then `MAX_TOKENS`.
    
-   **To get JSON**, set `jsonMode=true`, and ask for it in your question too.
    
-   **To see what you pay**, look at the header `CamelGoogleVertexAITotalTokenCount`.
    
-   **Each call stands alone.** The model does not remember the last question. For a chat, see the [LangChain4j Agent](langchain4j-agent-component.md) component.
    

## Ask About a Picture

The body is the picture, and the question is in a header:

**Java**

```java
from("file:pictures")
    .setHeader("CamelGoogleVertexAIPrompt", constant("What is in this picture?"))
    .to("google-vertexai:my-project:global:{{gemini.model}}?operation=generateMultimodal")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="file:pictures"/>
  <setHeader name="CamelGoogleVertexAIPrompt">
    <constant>What is in this picture?</constant>
  </setHeader>
  <to uri="google-vertexai:my-project:global:{{gemini.model}}?operation=generateMultimodal"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:pictures
      steps:
        - setHeader:
            name: CamelGoogleVertexAIPrompt
            expression:
              constant:
                expression: What is in this picture?
        - to:
            uri: google-vertexai:my-project:global:{{gemini.model}}
            parameters:
              operation: generateMultimodal
        - log:
            message: "${body}"
```

-   **For a file**, Camel sees from its name which type it is, such as `.png`. For bytes or a stream, set the header `CamelGoogleVertexAIMediaMimeType`, such as `image/png`.
    
-   **For a file in Google Storage**, set the header `CamelGoogleVertexAIMediaGcsUri`, such as `gs://my-bucket/photo.jpg`, and the type.
    
-   **When the picture is not the body**, put its bytes into the header `CamelGoogleVertexAIMediaData`, and set the type.
    

## Claude, Llama and Mistral

For models of other companies, use `rawPredict`, and say with `publisher` who made the model: `anthropic`, `meta` or `mistralai`.

**Java**

```java
from("direct:claude")
    .setBody(constant("What is Apache Camel?"))
    .to("google-vertexai:my-project:us-east5:{{claude.model}}?publisher=anthropic"
        + "&operation=rawPredict")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:claude"/>
  <setBody>
    <constant>What is Apache Camel?</constant>
  </setBody>
  <to uri="google-vertexai:my-project:us-east5:{{claude.model}}?publisher=anthropic&amp;operation=rawPredict"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:claude
      steps:
        - setBody:
            expression:
              constant:
                expression: What is Apache Camel?
        - to:
            uri: google-vertexai:my-project:us-east5:{{claude.model}}
            parameters:
              publisher: anthropic
              operation: rawPredict
        - log:
            message: "${body}"
```

```properties
claude.model = claude-sonnet-4-5@20250929
```

The names and the locations are in the [list of partner models](https://cloud.google.com/vertex-ai/generative-ai/docs/partner-models/use-partner-models). You must also turn on each model once in the Google Cloud console.

Camel turns a text into the request of the model. To set more than this, make the body a request yourself, as JSON or as a `Map`:

_Java-only: the request is a text block_

```java
from("direct:haiku")
    .setBody(constant("""
        {
          "max_tokens": 512,
          "system": "You write haikus.",
          "messages": [{"role": "user", "content": "Write about camels"}]
        }
        """))
    .to("google-vertexai:my-project:us-east5:{{claude.model}}"
        + "?publisher=anthropic&operation=rawPredict")
    .log("${body}");
```

For Claude, the body after it is the text of the answer, and the whole answer is in the header `CamelGoogleVertexAIRawResponse`. For the others, the body is the whole answer as JSON.

## When Gemini Does Not Want to Answer

-   **When Google blocks your question**, there is no body, and the header `CamelGoogleVertexAIContentBlocked` is `true`.
    
-   **When Google stops the answer**, the call fails with an `IllegalArgumentException` that names the reason, such as `SAFETY`.
    

In both cases, the header `CamelGoogleVertexAISafetyRatings` can say why. To change the limits, set them as Java objects:

_Java-only: the settings are objects of the Google library_

```java
from("direct:prompt")
    .setHeader("CamelGoogleVertexAISafetySettings", constant(List.of(
        SafetySetting.builder()
            .category(HarmCategory.Known.HARM_CATEGORY_HARASSMENT)
            .threshold(HarmBlockThreshold.Known.BLOCK_LOW_AND_ABOVE)
            .build())))
    .to("google-vertexai:my-project:global:{{gemini.model}}")
    .log("${body}");
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Vertex AI endpoint is configured using URI syntax:

```
google-vertexai:projectId:location:modelId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **projectId** (common) | **Required** The ID of the Google Cloud project to call Vertex AI in. It is the project of the GenAI client of the generate operations, and of the endpoint name of rawPredict and streamRawPredict. |  | String |
| **location** (common) | **Required** The Google Cloud location of the Vertex AI endpoint, a region such as us-central1, or global. For rawPredict and streamRawPredict, global is replaced by us-east5, as the Prediction Service client needs a regional endpoint. |  | String |
| **modelId** (common) | **Required** The ID of the model to call, such as gemini-2.5-flash for the generate operations, or the ID of the partner model with its version, as the Vertex AI Model Garden lists it, for rawPredict and streamRawPredict. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **serviceAccountKey** (common) | The location of the JSON key file of the service account that the Vertex AI clients use as credentials. It is loaded as a resource: the classpath:, file:, http: or https: prefix says where from, and a value without a prefix is looked up on the classpath first and then in the file system. When not set, the Application Default Credentials are used, for example from the GOOGLE\_APPLICATION\_CREDENTIALS environment variable. Not used for a client set with the client or predictionServiceClient option. |  | String |
| **anthropicVersion** (producer) | The Anthropic API version, for rawPredict and streamRawPredict with publisher anthropic: it is added as anthropic\_version to a request that has none. The CamelGoogleVertexAIAnthropicVersion header overrides it. | vertex-2023-10-16 | String |
| **candidateCount** (producer) | The number of response variations (candidates) the model generates, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. The CamelGoogleVertexAIcandidateCount header overrides it. The body has the text of the first candidate only, while the CamelGoogleVertexAICandidatesTokenCount header counts the tokens of all of them. | 1 | Integer |
| **jsonMode** (producer) | Whether to ask the model for a JSON response: the response MIME type of the GenerateContentConfig is set to application/json, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. The prompt should ask for JSON as well, otherwise the behavior of the model is undefined. Not used by generateImage, generateEmbeddings, rawPredict and streamRawPredict. | false | boolean |
| **maxOutputTokens** (producer) | The maximum number of tokens that can be generated in the response. It is set in the GenerateContentConfig of generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal, where the CamelGoogleVertexAIMaxOutputTokens header overrides it, and in the request that rawPredict and streamRawPredict build from a plain text prompt. | 1024 | Integer |
| **operation** (producer) | 
The operation to perform, generateText when not set. The CamelGoogleVertexAIOperation header overrides it. generateChat and generateCode send the same request as generateText. rawPredict and streamRawPredict call a partner model, such as Claude, or a custom model through the Prediction Service; the other operations use the Google GenAI client.

Enum values:

-   generateText
    
-   generateChat
    
-   generateChatStreaming
    
-   generateImage
    
-   generateEmbeddings
    
-   generateCode
    
-   generateMultimodal
    
-   rawPredict
    
-   streamRawPredict
    





 |  | GoogleVertexAIOperations |
| **publisher** (producer) | The publisher of the partner model, such as anthropic, meta or mistralai, for rawPredict and streamRawPredict, which fail without it. The request goes to the endpoint projects/{projectId}/locations/{location}/publishers/{publisher}/models/{modelId}. A plain text prompt is turned into a request in the format of the API of anthropic, meta or mistralai, and into a request with instances and parameters for any other publisher. |  | String |
| **streamOutputMode** (producer) | 

How generateChatStreaming returns the streamed response: complete gives the text of all the chunks joined, chunks gives a List with the text of each chunk. The CamelGoogleVertexAIStreamOutputMode header overrides it. streamRawPredict always joins the chunks.

Enum values:

-   complete
    
-   chunks
    





 | complete | String |
| **temperature** (producer) | The temperature, which controls the degree of randomness in token selection: lower values give less open-ended responses, higher values more diverse or creative ones. The range depends on the model, such as 0.0 to 2.0 for Gemini and 0.0 to 1.0 for Claude. It is set in the GenerateContentConfig of generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal, where the CamelGoogleVertexAITemperature header overrides it, and in the request that rawPredict and streamRawPredict build from a plain text prompt. | 0.7 | Float |
| **topK** (producer) | The top-K value: for each token selection step, the K tokens with the highest probabilities are sampled, then filtered by top-P, and the final token is selected with temperature sampling. Lower values give less random responses. It is set in the GenerateContentConfig of generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal, where the CamelGoogleVertexAITopK header overrides it, and in the request that rawPredict and streamRawPredict build from a plain text prompt for publisher anthropic or meta. | 40 | Integer |
| **topP** (producer) | The top-P value of nucleus sampling: tokens are selected from the most to the least probable until the sum of their probabilities equals this value. Lower values give less random responses. It is set in the GenerateContentConfig of generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal, where the CamelGoogleVertexAITopP header overrides it, and in the request that rawPredict and streamRawPredict build from a plain text prompt for publisher anthropic or meta. Not set by default, so the model uses its own default (the newer Claude models do not accept both temperature and top-P). |  | Float |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | **Autowired** The Google GenAI Client for the generate operations, used in place of the one the endpoint creates from projectId, location and serviceAccountKey. The endpoint does not close a client set here. |  | Client |
| **predictionServiceClient** (advanced) | **Autowired** The PredictionServiceClient of the Vertex AI SDK (google-cloud-aiplatform) for rawPredict and streamRawPredict, used in place of the one the endpoint creates from location and serviceAccountKey. The endpoint does not close a client set here. |  | PredictionServiceClient |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-vertexai.`

All 18 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **serviceAccountKey** (common) | The location of the JSON key file of the service account that the Vertex AI clients use as credentials. It is loaded as a resource: the classpath:, file:, http: or https: prefix says where from, and a value without a prefix is looked up on the classpath first and then in the file system. When not set, the Application Default Credentials are used, for example from the GOOGLE\_APPLICATION\_CREDENTIALS environment variable. Not used for a client set with the client or predictionServiceClient option. |  | String |
| **anthropicVersion** (producer) | The Anthropic API version, for rawPredict and streamRawPredict with publisher anthropic: it is added as anthropic\_version to a request that has none. The CamelGoogleVertexAIAnthropicVersion header overrides it. | vertex-2023-10-16 | String |
| **candidateCount** (producer) | The number of response variations (candidates) the model generates, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. The CamelGoogleVertexAIcandidateCount header overrides it. The body has the text of the first candidate only, while the CamelGoogleVertexAICandidatesTokenCount header counts the tokens of all of them. | 1 | Integer |
| **configuration** (producer) | The component configuration. |  | GoogleVertexAIConfiguration |
| **jsonMode** (producer) | Whether to ask the model for a JSON response: the response MIME type of the GenerateContentConfig is set to application/json, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. The prompt should ask for JSON as well, otherwise the behavior of the model is undefined. Not used by generateImage, generateEmbeddings, rawPredict and streamRawPredict. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxOutputTokens** (producer) | The maximum number of tokens that can be generated in the response. It is set in the GenerateContentConfig of generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal, where the CamelGoogleVertexAIMaxOutputTokens header overrides it, and in the request that rawPredict and streamRawPredict build from a plain text prompt. | 1024 | Integer |
| **operation** (producer) | 
The operation to perform, generateText when not set. The CamelGoogleVertexAIOperation header overrides it. generateChat and generateCode send the same request as generateText. rawPredict and streamRawPredict call a partner model, such as Claude, or a custom model through the Prediction Service; the other operations use the Google GenAI client.

Enum values:

-   generateText
    
-   generateChat
    
-   generateChatStreaming
    
-   generateImage
    
-   generateEmbeddings
    
-   generateCode
    
-   generateMultimodal
    
-   rawPredict
    
-   streamRawPredict
    





 |  | GoogleVertexAIOperations |
| **publisher** (producer) | The publisher of the partner model, such as anthropic, meta or mistralai, for rawPredict and streamRawPredict, which fail without it. The request goes to the endpoint projects/{projectId}/locations/{location}/publishers/{publisher}/models/{modelId}. A plain text prompt is turned into a request in the format of the API of anthropic, meta or mistralai, and into a request with instances and parameters for any other publisher. |  | String |
| **streamOutputMode** (producer) | 

How generateChatStreaming returns the streamed response: complete gives the text of all the chunks joined, chunks gives a List with the text of each chunk. The CamelGoogleVertexAIStreamOutputMode header overrides it. streamRawPredict always joins the chunks.

Enum values:

-   complete
    
-   chunks
    





 | complete | String |
| **temperature** (producer) | The temperature, which controls the degree of randomness in token selection: lower values give less open-ended responses, higher values more diverse or creative ones. The range depends on the model, such as 0.0 to 2.0 for Gemini and 0.0 to 1.0 for Claude. It is set in the GenerateContentConfig of generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal, where the CamelGoogleVertexAITemperature header overrides it, and in the request that rawPredict and streamRawPredict build from a plain text prompt. | 0.7 | Float |
| **topK** (producer) | The top-K value: for each token selection step, the K tokens with the highest probabilities are sampled, then filtered by top-P, and the final token is selected with temperature sampling. Lower values give less random responses. It is set in the GenerateContentConfig of generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal, where the CamelGoogleVertexAITopK header overrides it, and in the request that rawPredict and streamRawPredict build from a plain text prompt for publisher anthropic or meta. | 40 | Integer |
| **topP** (producer) | The top-P value of nucleus sampling: tokens are selected from the most to the least probable until the sum of their probabilities equals this value. Lower values give less random responses. It is set in the GenerateContentConfig of generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal, where the CamelGoogleVertexAITopP header overrides it, and in the request that rawPredict and streamRawPredict build from a plain text prompt for publisher anthropic or meta. Not set by default, so the model uses its own default (the newer Claude models do not accept both temperature and top-P). |  | Float |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **client** (advanced) | **Autowired** The Google GenAI Client for the generate operations, used in place of the one the endpoint creates from projectId, location and serviceAccountKey. The endpoint does not close a client set here. |  | Client |
| **predictionServiceClient** (advanced) | **Autowired** The PredictionServiceClient of the Vertex AI SDK (google-cloud-aiplatform) for rawPredict and streamRawPredict, used in place of the one the endpoint creates from location and serviceAccountKey. The endpoint does not close a client set here. |  | PredictionServiceClient |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The Google Vertex AI component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleVertexAIOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#OPERATION) | 
The operation to perform, in place of the operation option.

Enum values:

-   generateText
    
-   generateChat
    
-   generateChatStreaming
    
-   generateImage
    
-   generateEmbeddings
    
-   generateCode
    
-   generateMultimodal
    
-   rawPredict
    
-   streamRawPredict
    





 |  | GoogleVertexAIOperations |
| **CamelGoogleVertexAIModelId** (producer) Constant: [`MODEL_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#MODEL_ID) | Set on the response by generateImage, generateEmbeddings, rawPredict and streamRawPredict: the ID of the model that was called. The producer does not read it: the model is the modelId of the endpoint. |  | String |
| **CamelGoogleVertexAIProjectId** (producer) Constant: [`PROJECT_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#PROJECT_ID) | Not used: the producer does not read or set this header, the project is the projectId of the endpoint. |  | String |
| **CamelGoogleVertexAILocation** (producer) Constant: [`LOCATION`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#LOCATION) | Not used: the producer does not read or set this header, the location is the location of the endpoint. |  | String |
| **CamelGoogleVertexAITemperature** (producer) Constant: [`TEMPERATURE`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#TEMPERATURE) | The temperature, in place of the temperature option, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. |  | Float |
| **CamelGoogleVertexAITopP** (producer) Constant: [`TOP_P`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#TOP_P) | The top-P value, in place of the topP option, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. |  | Float |
| **CamelGoogleVertexAITopK** (producer) Constant: [`TOP_K`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#TOP_K) | The top-K value, in place of the topK option, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. |  | Integer |
| **CamelGoogleVertexAIMaxOutputTokens** (producer) Constant: [`MAX_OUTPUT_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#MAX_OUTPUT_TOKENS) | The maximum number of output tokens, in place of the maxOutputTokens option, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. |  | Integer |
| **CamelGoogleVertexAIcandidateCount** (producer) Constant: [`CANDIDATE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#CANDIDATE_COUNT) | The number of candidates to generate, in place of the candidateCount option, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. |  | Integer |
| **CamelGoogleVertexAIStreamOutputMode** (producer) Constant: [`STREAM_OUTPUT_MODE`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#STREAM_OUTPUT_MODE) | How generateChatStreaming returns the response, complete or chunks, in place of the streamOutputMode option. |  | String |
| **CamelGoogleVertexAIPrompt** (producer) Constant: [`PROMPT`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#PROMPT) | The prompt, in place of the body, for generateText, generateChat, generateChatStreaming, generateCode and generateImage, and the text part next to the media for generateMultimodal. |  | String |
| **CamelGoogleVertexAIChatMessages** (producer) Constant: [`CHAT_MESSAGES`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#CHAT_MESSAGES) | **Deprecated** The chat messages for chat generation. Deprecation note: Not used: the producer does not read this header, and generateChat sends the prompt only, without a conversation history. |  | List |
| **CamelGoogleVertexAISystemInstruction** (producer) Constant: [`SYSTEM_INSTRUCTION`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#SYSTEM_INSTRUCTION) | The system instruction for the model, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. |  | String |
| **CamelGoogleVertexAISafetySettings** (producer) Constant: [`SAFETY_SETTINGS`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#SAFETY_SETTINGS) | The safety settings for content filtering, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal. |  | List |
| **CamelGoogleVertexAIFinishReason** (producer) Constant: [`FINISH_REASON`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#FINISH_REASON) | Why the model stopped generating tokens in the first candidate, such as STOP or MAX\_TOKENS, for generateText, generateChat, generateChatStreaming, generateCode and generateMultimodal (of the last chunk for generateChatStreaming). |  | String |
| **CamelGoogleVertexAIPromptTokenCount** (producer) Constant: [`PROMPT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#PROMPT_TOKEN_COUNT) | The number of tokens in the prompt. |  | Integer |
| **CamelGoogleVertexAICandidatesTokenCount** (producer) Constant: [`CANDIDATES_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#CANDIDATES_TOKEN_COUNT) | The number of tokens in all the generated candidates. |  | Integer |
| **CamelGoogleVertexAITotalTokenCount** (producer) Constant: [`TOTAL_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#TOTAL_TOKEN_COUNT) | The total number of tokens of the request: of the prompt, of the candidates, and of the tool use prompts and the thoughts of the model. |  | Integer |
| **CamelGoogleVertexAISafetyRatings** (producer) Constant: [`SAFETY_RATINGS`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#SAFETY_RATINGS) | The safety ratings of the first candidate of the response, or of the prompt when it was blocked. |  | List |
| **CamelGoogleVertexAIContentBlocked** (producer) Constant: [`CONTENT_BLOCKED`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#CONTENT_BLOCKED) | Whether the prompt was blocked by the safety filters: the response then has no text, and the body is null. A response that a safety filter stops fails the exchange. |  | Boolean |
| **CamelGoogleVertexAIChunkCount** (producer generateChatStreaming streamRawPredict) Constant: [`CHUNK_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#CHUNK_COUNT) | The number of streamed chunks: the chunks with text for generateChatStreaming, all the chunks for streamRawPredict. |  | Integer |
| **CamelGoogleVertexAIImageNumberOfImages** (producer generateImage) Constant: [`IMAGE_NUMBER_OF_IMAGES`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#IMAGE_NUMBER_OF_IMAGES) | The number of images to generate. |  | Integer |
| **CamelGoogleVertexAIImageAspectRatio** (producer generateImage) Constant: [`IMAGE_ASPECT_RATIO`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#IMAGE_ASPECT_RATIO) | The aspect ratio for generated images (e.g., 1:1, 16:9, 9:16, 3:4, 4:3). |  | String |
| **CamelGoogleVertexAIGeneratedImages** (producer generateImage) Constant: [`GENERATED_IMAGES`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#GENERATED_IMAGES) | The generated images from an image generation operation. |  | List |
| **CamelGoogleVertexAIEmbeddingTaskType** (producer generateEmbeddings) Constant: [`EMBEDDING_TASK_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#EMBEDDING_TASK_TYPE) | The task type for embeddings (e.g., RETRIEVAL\_QUERY, RETRIEVAL\_DOCUMENT, SEMANTIC\_SIMILARITY, CLASSIFICATION, CLUSTERING, QUESTION\_ANSWERING, FACT\_VERIFICATION). |  | String |
| **CamelGoogleVertexAIEmbeddingOutputDimensionality** (producer generateEmbeddings) Constant: [`EMBEDDING_OUTPUT_DIMENSIONALITY`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#EMBEDDING_OUTPUT_DIMENSIONALITY) | The reduced dimension of the output embeddings: the values beyond it are truncated from the end. Not supported by older embedding models. |  | Integer |
| **CamelGoogleVertexAIMediaData** (producer generateMultimodal) Constant: [`MEDIA_DATA`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#MEDIA_DATA) | The media bytes, such as an image, to send inline for generateMultimodal. The CamelGoogleVertexAIMediaMimeType header must give its MIME type. |  | byte\[\] |
| **CamelGoogleVertexAIMediaMimeType** (producer generateMultimodal) Constant: [`MEDIA_MIME_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#MEDIA_MIME_TYPE) | The MIME type of the media of the CamelGoogleVertexAIMediaData or CamelGoogleVertexAIMediaGcsUri header, or of the body, such as image/png, image/jpeg, video/mp4 or audio/mp3. Without it, a file body gets the MIME type of its file name, and a Cloud Storage URI is sent as application/octet-stream. |  | String |
| **CamelGoogleVertexAIMediaGcsUri** (producer generateMultimodal) Constant: [`MEDIA_GCS_URI`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#MEDIA_GCS_URI) | The Cloud Storage URI of the media for generateMultimodal, such as gs://bucket/image.png. |  | String |
| **CamelFileName** (producer generateMultimodal) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#FILE_NAME) | The name of the file of a file body, such as the body of a file or FTP consumer: when CamelGoogleVertexAIMediaMimeType is not set, generateMultimodal takes the MIME type of the media from the extension of this name. |  | String |
| **CamelGoogleVertexAIPublisher** (producer) Constant: [`PUBLISHER`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#PUBLISHER) | Set on the response by rawPredict and streamRawPredict: the publisher of the partner model. The producer does not read it: the publisher is the publisher option. |  | String |
| **CamelGoogleVertexAIRawResponse** (producer) Constant: [`RAW_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#RAW_RESPONSE) | The raw response for publisher anthropic, whose body is the text of Claude: the JSON of rawPredict, or the server-sent events of streamRawPredict. |  | String |
| **CamelGoogleVertexAIAnthropicVersion** (producer) Constant: [`ANTHROPIC_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-google-vertexai/latest/org/apache/camel/component/google/vertexai/GoogleVertexAIConstants.html#ANTHROPIC_VERSION) | Anthropic API version for Claude models, for rawPredict and streamRawPredict with publisher anthropic: added to a request that has no anthropic\_version, in place of the anthropicVersion option. |  | String |

## Message Body

The message body at each side of the Google Vertex AI component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
The prompt for generateText, the default, and the other generate operations, unless the CamelGoogleVertexAIPrompt header has it: bytes, a stream or a file are read as text, a Map or a POJO is sent as its toString(), and no body fails. generateEmbeddings also takes a List of texts. generateMultimodal uses the body only when the CamelGoogleVertexAIMediaData and CamelGoogleVertexAIMediaGcsUri headers are not set: a text body without the CamelGoogleVertexAIPrompt header is the prompt, and any other body, such as bytes, a stream or a file, is sent as media with the MIME type of the CamelGoogleVertexAIMediaMimeType header, or of the file name for a file; it fails without one, and an empty text or byte array is not sent. rawPredict and streamRawPredict take the JSON request as a Map, or as text, bytes, a stream or a file, which are read as text: text that is not JSON is a plain text prompt, and a POJO, a List or no body fails.

-   With `operation=generateEmbeddings`: `text`, `bytes`, `stream`, `file` or `list`
    
-   With `operation=rawPredict`: `text`, `bytes`, `stream`, `file` or `map`
    
-   With `operation=streamRawPredict`: `text`, `bytes`, `stream`, `file` or `map`
    





 |
| **Producer output** | `text` or `null` | 

The text the model answers for generateText, the default, and the other generate operations, JSON with jsonMode=true, with the token counts, the finish reason and the safety ratings in headers. When the prompt was blocked, the CamelGoogleVertexAIContentBlocked header is true and there is no text: no body, or an empty one for generateChatStreaming. generateChatStreaming joins the chunks, or gives the List of them with streamOutputMode=chunks. The List of the generated images for generateImage, and one vector of Floats per input text for generateEmbeddings. rawPredict and streamRawPredict give the JSON the model answers, or for publisher anthropic the text of Claude with the JSON in the CamelGoogleVertexAIRawResponse header.

-   With `streamOutputMode=chunks`: `list` (`java.util.List<String>`)
    
-   With `operation=generateImage`: `list` (`java.util.List<com.google.genai.types.Image>`)
    
-   With `operation=generateEmbeddings`: `list` (`java.util.List<java.util.List<Float>>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).