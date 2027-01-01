# LangChain4j Chat

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The LangChain4j Chat Component allows you to integrate with any Large Language Model (LLM) supported by [LangChain4j](https://github.com/langchain4j/langchain4j).

> **Tip**
> Not sure whether to use this component or [OpenAI](openai-component.md)? See the [LLM Integration Guide](ai-llm-integration-guide.md) decision matrix. For provider-agnostic structured JSON output, see [Structured output](#_structured_output) below. For streaming responses or OpenAI-specific features, see the [OpenAI](openai-component.md) component.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/langchain4j-chat.md), [Quarkus](../../camel-quarkus/next/reference/extensions/langchain4j-chat.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run ollama` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-chat</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-langchain4j-chat-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-langchain4j-chat</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-langchain4j-chat` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
langchain4j-chat:chatId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (14) | [Component Options](#_generated_component) (15) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

Where **chatId** can be any string to uniquely identify the endpoint

## Usage

### Configuring the model by provider

The chat model can be declared by its provider and the options every provider has, without a bean of the provider’s model class (since Camel 4.23). In `application.properties`, for every endpoint of the component:

```properties
camel.component.langchain4j-chat.provider = ollama
camel.component.langchain4j-chat.model-name = qwen2.5
camel.component.langchain4j-chat.base-url = http://localhost:11434
```

Or on the endpoint, where `model.` prefixes a provider-specific option of the model’s builder:

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: langchain4j-chat:assistant
            parameters:
              provider: openai
              apiKey: "{{openai.api.key}}"
              modelName: gpt-4o-mini
              timeout: 30s
              model.maxTokens: 1024
```

The provider is one of `ollama`, `openai`, `anthropic`, `azure-openai`, `mistral`, `gemini`, `vertex-ai`, `github`, `hugging-face`, `bedrock`; a provider not in the list is set as `customProvider`, the fully qualified class name of its LangChain4j model class (any class with a `builder()`, such as `dev.langchain4j.model.jlama.JlamaChatModel`). The LangChain4j module of the provider (`dev.langchain4j:langchain4j-ollama`, `dev.langchain4j:langchain4j-open-ai`, …​) must be on the classpath; the Camel CLI downloads it for the listed providers. Ollama, LocalAI, vLLM, LM Studio and the other servers that speak the OpenAI API can also be used through `provider: openai` with their `baseUrl`, which needs no module of their own. The common options are `modelName`, `baseUrl`, `apiKey`, `temperature` and `timeout`, set under the name the provider’s builder uses for them (`apiKey` is the access token of Hugging Face, `modelName` the deployment name of Azure OpenAI); an option the provider does not have (an `apiKey` for Ollama), or a `model.` property its builder does not have, is an error naming what the builder accepts.

Endpoints with the same provider options share one model instance. The provider is ignored when a model bean is configured (`chatModel`).

### The body is the message, and the answer replaces it

The component sends the body of the message to the model as the user message, and the answer of the model, a `String`, replaces the body. To keep the data the route works on, such as a review that it logs or sends on, build the prompt in a variable and receive the answer in another variable, with `variableSend` and `variableReceive` of the `to`. The body stays as it was:

**Java**

```java
from("direct:review")
    .setVariable("prompt", simple("Answer with one word, positive or negative: is this review positive? ${body[comment]}"))
    .toV("langchain4j-chat:sentiment", "prompt", "sentiment")
    .log("Review ${body[id]} is ${variable.sentiment}");
```

**XML**

```xml
<route>
  <from uri="direct:review"/>
  <setVariable name="prompt">
    <simple>Answer with one word, positive or negative: is this review positive? ${body[comment]}</simple>
  </setVariable>
  <to uri="langchain4j-chat:sentiment" variableSend="prompt" variableReceive="sentiment"/>
  <log message="Review ${body[id]} is ${variable.sentiment}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:review
      steps:
        - setVariable:
            name: prompt
            expression:
              simple:
                expression: "Answer with one word, positive or negative: is this review positive? ${body[comment]}"
        - to:
            uri: langchain4j-chat:sentiment
            variableSend: prompt
            variableReceive: sentiment
        - log:
            message: "Review ${body[id]} is ${variable.sentiment}"
```

The review is a `Map` here (such as after `unmarshal` of JSON), and the model is configured as in [Configuring the model by provider](#_configuring_the_model_by_provider). Without `variableSend`, the body itself is the prompt; without `variableReceive`, the answer replaces the body, and `${body[id]}` reads the answer of the model.

### Using a specific Chat Model

The Camel LangChain4j chat component provides an abstraction for interacting with various types of Large Language Models (LLMs) supported by [LangChain4j](https://github.com/langchain4j/langchain4j).

#### Integrating with specific LLM

To integrate with a specific LLM, users should follow the steps described below, which explain how to integrate with OpenAI.

##### Using LangChain4j Spring Boot Starters (Recommended for Spring Boot)

When using Camel with Spring Boot, you can leverage LangChain4j’s Spring Boot starters for automatic configuration.

Add the dependency for LangChain4j OpenAI Spring Boot starter:

pom.xml

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your LangChain4j version -->
</dependency>
```

Configure the OpenAI Chat Model in `application.properties` or `application.yml`:

application.properties

```properties
langchain4j.open-ai.chat-model.api-key=${OPENAI_API_KEY}
langchain4j.open-ai.chat-model.model-name=gpt-4o-mini
langchain4j.open-ai.chat-model.temperature=0.3
langchain4j.open-ai.chat-model.timeout=3000s
```

application.yml

```yaml
langchain4j:
  open-ai:
    chat-model:
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-4o-mini
      temperature: 0.3
      timeout: 3000s
```

The `ChatModel` bean will be automatically configured and available in the Spring context. Use it in your Camel routes:

**Java**

```java
from("direct:chat")
    .to("langchain4j-chat:test?chatModel=#chatLanguageModel");
```

**YAML**

```yaml
- route:
    from:
      uri: "direct:chat"
      steps:
        - to:
            uri: "langchain4j-chat:test"
            parameters:
              chatModel: "#chatLanguageModel"
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-chat:test?chatModel=#chatLanguageModel"/>
</route>
```

> **Note**
> LangChain4j Spring Boot starters provide auto-configuration for various LLM providers including:
>
> -   `langchain4j-open-ai-spring-boot-starter` - OpenAI
>     
> -   `langchain4j-azure-open-ai-spring-boot-starter` - Azure OpenAI
>     
> -   `langchain4j-google-ai-gemini-spring-boot-starter` - Google Gemini
>     
> -   `langchain4j-ollama-spring-boot-starter` - Ollama
>     
> -   `langchain4j-anthropic-spring-boot-starter` - Anthropic Claude
>     
> -   `langchain4j-mistral-ai-spring-boot-starter` - Mistral AI
>     
> -   `langchain4j-hugging-face-spring-boot-starter` - Hugging Face
>     
>
> For a complete list of available starters and their configuration options, refer to the [LangChain4j Spring Boot Integration documentation](https://docs.langchain4j.dev/tutorials/spring-boot-integration).

##### Manual Configuration (Alternative)

Alternatively, you can manually initialize the Chat Model and add it to the Camel Registry:

Add the dependency for LangChain4j OpenAI support:

pom.xml

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your LangChain4j version -->
</dependency>
```

Initialize the OpenAI Chat Model, and add it to the Camel Registry:

_Java-only: programmatic ChatModel initialization and registry binding_

```java
ChatModel model = OpenAiChatModel.builder()
    .apiKey(openApiKey)
    .modelName(GPT_4_O_MINI)
    .temperature(0.3)
    .timeout(ofSeconds(3000))
    .build();
context.getRegistry().bind("myChatModel", model);
```

Use the model in the Camel LangChain4j Chat Producer:

**Java**

```java
from("direct:chat")
    .to("langchain4j-chat:test?chatModel=#myChatModel");
```

**YAML**

```yaml
- route:
    from:
      uri: "direct:chat"
      steps:
        - to:
            uri: "langchain4j-chat:test"
            parameters:
              chatModel: "#myChatModel"
```

> **Note**
> To switch to another Large Language Model and its corresponding dependency, replace the `langchain4j-open-ai` dependency with the appropriate dependency for the desired model. Update the initialization parameters accordingly in the code snippet provided above.

### Structured output

The component supports provider-agnostic structured JSON output. Use the `jsonSchema` endpoint option when the schema is part of the route configuration. It accepts inline JSON or a resource reference such as `resource:classpath:person-schema.json`, so it can be configured directly in Java, YAML, and XML routes.

Configure a JSON Schema in YAML

```yaml
- route:
    from:
      uri: direct:person
      steps:
        - to:
            uri: langchain4j-chat:person
            parameters:
              chatModel: "#chatModel"
              jsonSchema: "resource:classpath:person-schema.json"
```

The referenced `person-schema.json` resource can contain a standard JSON Schema object, for example:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "age": { "type": "integer" }
  },
  "required": ["name", "age"]
}
```

The schema can also be supplied as inline JSON. Camel resolves property placeholders and loads resource references when the producer starts. The `jsonSchema` option cannot be combined with `responseFormat`. Camel converts supported schema keywords to LangChain4j’s typed JSON Schema elements; support for structured output and individual schema features depends on the selected model provider. The model response remains a `String`; Camel does not validate the response against the schema.

#### Advanced: configure a LangChain4j ResponseFormat bean in Java

For Java routes, or when a response format needs to be built programmatically, configure a LangChain4j `ResponseFormat` bean and reference it with `responseFormat=#personResponseFormat`:

```java
ResponseFormat personResponseFormat = ResponseFormat.builder()
        .type(ResponseFormatType.JSON)
        .jsonSchema(JsonSchema.builder()
                .name("Person")
                .rootElement(JsonObjectSchema.builder()
                        .addStringProperty("name")
                        .addIntegerProperty("age")
                        .required("name", "age")
                        .build())
                .build())
        .build();
camelContext.getRegistry().bind("personResponseFormat", personResponseFormat);

from("direct:person")
    .to("langchain4j-chat:person?chatModel=#chatModel&responseFormat=#personResponseFormat");
```

The `responseFormat` endpoint option accepts a LangChain4j `ResponseFormat` object, not raw JSON text. It is applied to each request and does not mutate the shared `ChatModel`; model-level default request parameters are preserved. Use a provider/model that supports the requested format.

### Send a prompt with variables

To send a prompt with variables, use the Operation type `LangChain4jChatOperations.CHAT_SINGLE_MESSAGE_WITH_PROMPT`. This operation allows you to send a single prompt message with dynamic variables, which will be replaced with values provided in the request. The template is the header `CamelLangChain4jChatPromptTemplate` (`LangChain4jChatHeaders.PROMPT_TEMPLATE`), and the body is a `Map` with the values of its variables.

> **Note**
> In YAML and XML routes, and in properties files, `{langchain4j-chat}` is a property placeholder, which Camel resolves before the route runs. There, build the prompt with the simple language instead, as in [The body is the message](#_the_body_is_the_message_and_the_answer_replaces_it).

Route example:

```java
 from("direct:chat")
      .to("langchain4j-chat:test?chatModel=#chatModel&chatOperation=CHAT_SINGLE_MESSAGE_WITH_PROMPT")
```

Usage example:

```java
var promptTemplate = "Create a recipe for a {{dishType}} with the following ingredients: {{ingredients}}";

Map<String, Object> variables = new HashMap<>();
variables.put("dishType", "oven dish");
variables.put("ingredients", "potato, tomato, feta, olive oil");

String response = template.requestBodyAndHeader("direct:chat", variables,
                LangChain4jChatHeaders.PROMPT_TEMPLATE, promptTemplate, String.class);
```

### Chat with history

You can send a new prompt along with the chat message history by passing all messages in a list of type `dev.langchain4j.data.message.ChatMessage`. Use the Operation type `LangChain4jChatOperations.CHAT_MULTIPLE_MESSAGES`. This operation allows you to continue the conversation with the context of previous messages.

Route example:

```java
 from("direct:chat")
      .to("langchain4j-chat:test?chatModel=#chatModel&chatOperation=CHAT_MULTIPLE_MESSAGES")
```

Usage example:

```java
List<ChatMessage> messages = new ArrayList<>();
messages.add(new SystemMessage("You are asked to provide recommendations for a restaurant based on user reviews."));
// Add more chat messages as needed

String response = template.requestBody("direct:chat", messages, String.class);
```

### Retrieval Augmented Generation (RAG)

Use the RAG feature to enrich exchanges with data retrieved from any type of Camel endpoint. The feature is compatible with all LangChain4 Chat operations and is ideal for orchestrating the RAG workflow, utilizing the extensive library of components and Enterprise Integration Patterns (EIPs) available in Apache Camel.

There are two ways for utilizing the RAG feature:

#### Using RAG with Content Enricher and LangChain4jRagAggregatorStrategy

Enrich the exchange by retrieving a list of strings using any Camel producer. The `LangChain4jRagAggregatorStrategy` is specifically designed to augment data within LangChain4j chat producers.

Usage example:

```java
// Create an instance of the RAG aggregator strategy
LangChain4jRagAggregatorStrategy aggregatorStrategy = new LangChain4jRagAggregatorStrategy();

from("direct:test")
     .enrich("direct:rag", aggregatorStrategy)
     .to("langchain4j-chat:test1?chatOperation=CHAT_SINGLE_MESSAGE");

  from("direct:rag")
          .process(exchange -> {
                List<String> augmentedData = List.of("data 1", "data 2" );
                exchange.getIn().setBody(augmentedData);
              });
```

> **Note**
> This method leverages a separate Camel route to fetch and process the augmented data.

It is possible to enrich the message from multiple sources within the same exchange.

Usage example:

```java
// Create an instance of the RAG aggregator strategy
LangChain4jRagAggregatorStrategy aggregatorStrategy = new LangChain4jRagAggregatorStrategy();

from("direct:test")
     .enrich("direct:rag-from-source-1", aggregatorStrategy)
     .enrich("direct:rag-from-source-2", aggregatorStrategy)
     .to("langchain4j-chat:test1?chatOperation=CHAT_SINGLE_MESSAGE");
```

#### Using RAG with headers

Directly add augmented data into the header. This method is particularly efficient for straightforward use cases where the augmented data is predefined or static. You must add augmented data as a List of `dev.langchain4j.rag.content.Content` directly inside the header `CamelLangChain4jChatAugmentedData`.

Usage example:

```java
import dev.langchain4j.rag.content.Content;

...

Content augmentedContent = Content.from("data test");
List<Content> contents = List.of(augmentedContent);

String response = template.requestBodyAndHeader("direct:chat", messages, LangChain4jChatHeaders.AUGMENTED_DATA, contents, String.class);
```

## Error Handling

The component does not wrap what the chat model throws. LangChain4j maps provider HTTP errors onto its own hierarchy in `dev.langchain4j.exception`, and that exception reaches the exchange unchanged, so `onException` can match it by type.

The hierarchy already splits along the axis that matters for retries:

 
| Exception | Meaning |
| --- | --- |
| `RetriableException` | Base type for failures worth another attempt |
| `RateLimitException` | Provider rejected the call with a rate limit |
| `InternalServerException` | Provider-side failure |
| `TimeoutException` | The call did not complete within the model’s timeout |
| `NonRetriableException` | Base type for failures that will fail the same way again |
| `InvalidRequestException` | Malformed request, including context-length errors |
| `ContentFilteredException` | Content rejected by the provider’s moderation, a subclass of `InvalidRequestException` |
| `AuthenticationException` | Bad or missing API key |
| `ModelNotFoundException` | Unknown model name |
| `UnresolvedModelServerException` | The model server address could not be resolved |

Because the two base classes carry the decision, a route rarely has to enumerate the concrete types:

```java
onException(RetriableException.class)
    .maximumRedeliveries(3)
    .redeliveryDelay(2000)
    .backOffMultiplier(2)
    .useExponentialBackOff();

onException(NonRetriableException.class)
    .maximumRedeliveries(0)
    .handled(true)
    .to("direct:rejected");

from("direct:chat")
    .to("langchain4j-chat:my-chat");
```

### Structured error exchange properties

When a LangChain4j chat call fails, Camel sets structured metadata on the exchange **before** the model exception propagates. This works even when GenAI observability is disabled.

 
| Exchange property | Meaning |
| --- | --- |
| `CamelAiErrorCategory` | Coarse category derived from the LangChain4j exception: `RATE_LIMIT`, `SERVER_ERROR`, `VALIDATION`, `AUTH`, or `UNKNOWN` |
| `CamelAiRetryAfterMillis` | Not populated for LangChain4j providers (OpenAI-only today) |

Category-based handling complements matching on `RetriableException` / `NonRetriableException` above:

```java
onException(Exception.class)
    .process(exchange -> {
        String category = exchange.getProperty("CamelAiErrorCategory", String.class);
        if ("VALIDATION".equals(category)) {
            exchange.getIn().setHeader("Rejected", true);
        }
    })
    .handled(true)
    .to("direct:rejected");
```

The same properties are set by [LangChain4j Agent](langchain4j-agent-component.md) and [LangChain4j Embeddings](langchain4j-embeddings-component.md) on their failure paths. See [AI LLM integration guide](ai-llm-integration-guide.md#_structured_error_exchange_properties) for a cross-component overview.

> **Important**
> The mapping is performed by the LangChain4j model implementation, not by Camel. `OpenAiChatModel` and `OllamaChatModel` route their calls through LangChain4j’s exception mapper, but a model that does not will propagate the raw exception of its own HTTP client instead. Verify what your provider throws before relying on the type.

### Model retries vs Camel redelivery

Most LangChain4j builders expose `maxRetries`, defaulting to `2`, which means one call already makes up to three attempts before any exception reaches Camel. Adding `maximumRedeliveries(3)` on top of that multiplies out to twelve attempts against a provider that is already rate limiting you.

Configure one layer. Either leave the model retries alone and skip Camel redelivery, or build the model with `maxRetries(0)` and drive retries from `onException` so they are visible to the Camel error handler:

```java
ChatModel model = OpenAiChatModel.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .modelName("gpt-4o-mini")
        .maxRetries(0)
        .build();
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The LangChain4j Chat endpoint is configured using URI syntax:

```
langchain4j-chat:chatId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **chatId** (producer) | **Required** The name of the endpoint, any text that tells the endpoints apart. The producer does not use it: it selects no model, chat or chat memory. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **chatOperation** (producer) | 
**Required** What the producer sends to the chat model. CHAT\_SINGLE\_MESSAGE sends the body as one message: a ChatMessage as it is, any other body as the text of a UserMessage. CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT fills the PromptTemplate in the CamelLangChain4jChatPromptTemplate header with the variables of the Map body, and sends the result as a UserMessage. CHAT\_MULTIPLE\_MESSAGES sends the List of ChatMessage in the body in one request, such as a SystemMessage and the conversation so far.

Enum values:

-   CHAT\_SINGLE\_MESSAGE
    
-   CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT
    
-   CHAT\_MULTIPLE\_MESSAGES
    





 | CHAT\_SINGLE\_MESSAGE | LangChain4jChatOperations |
| **jsonSchema** (producer) | A JSON schema (a JSON object) that the answer must follow (structured output), sent as a JSON response format. Inline JSON, or a resource such as resource:classpath:schema.json. Camel does not validate the answer against it. Cannot be combined with responseFormat. |  | String |
| **responseFormat** (producer) | The LangChain4j response format to request from the model. Supply a ResponseFormat bean, for example one containing a JSON Schema, by referencing it from the endpoint (responseFormat=#myResponseFormat). |  | ResponseFormat |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **chatModel** (advanced) | **Autowired** The LangChain4j ChatModel that answers the messages, such as an OpenAiChatModel or OllamaChatModel bean. Autowired when the registry has exactly one ChatModel. When it is not set, the model is created from provider or customProvider; with neither, the producer fails to start. |  | ChatModel |
| **baseUrl** (model) | The URL of the provider’s API ([http://localhost:11434](http://localhost:11434) for a local Ollama), when the model is created from the provider. Ollama has no default and needs it; OpenAI uses [https://api.openai.com/v1](https://api.openai.com/v1) when it is not set. |  | String |
| **modelName** (model) | The name of the model at the provider (qwen2.5, gpt-4o-mini, …​), when the model is created from the provider. It is set under the name that the builder of the provider uses for it, such as modelId on Hugging Face. |  | String |
| **provider** (model) | 

The LangChain4j provider of the chat model, to create the model from the options here (modelName, baseUrl, apiKey, temperature, timeout, and provider-specific model.\* properties) instead of a ChatModel bean. The LangChain4j module of the provider (dev.langchain4j:langchain4j-ollama, …​) must be on the classpath; the Camel CLI downloads it. Endpoints with the same model options share one model. Ignored when chatModel is set, also when it is autowired. For a provider not listed, set customProvider instead.

Enum values:

-   ollama
    
-   openai
    
-   anthropic
    
-   azure-openai
    
-   mistral
    
-   gemini
    
-   vertex-ai
    
-   github
    
-   hugging-face
    
-   bedrock
    





 |  | String |
| **temperature** (model) | The sampling temperature of the model, when the model is created from the provider: lower values give more focused and repeatable answers, higher values more varied ones. The accepted range depends on the provider (0.0 to 2.0 on OpenAI). The provider’s default when not set. |  | Double |
| **timeout** (model) | The timeout of the HTTP requests to the provider (30s, 2m), when the model is created from the provider. OpenAI and Ollama use it as both the connect and the read timeout; when it is not set, they wait 15 seconds to connect and 60 seconds for the answer. |  | Duration |
| **customProvider** (model (advanced)) | The fully qualified class name of the LangChain4j chat model class of a provider that is not listed in provider (dev.langchain4j.model.jlama.JlamaChatModel), created from the options here through its static builder() as a listed provider is. Set either provider or customProvider; setting both fails. |  | String |
| **modelProperties** (model (advanced)) | Provider-specific properties of the model, set on the model’s builder as they are (model.numPredict=512 for Ollama, model.maxTokens=1024 for OpenAI), when the model is created from the provider. A property that the builder does not have fails when the endpoint is created. This is a multi-value option with prefix: model. |  | Map |
| **apiKey** (security) | The API key or access token of the provider, when the model is created from the provider (set as accessToken on Hugging Face and gitHubToken on GitHub Models). Setting it for a provider that has none, such as Ollama, fails. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.langchain4j-chat.`

All 15 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **chatOperation** (producer) | 
**Required** What the producer sends to the chat model. CHAT\_SINGLE\_MESSAGE sends the body as one message: a ChatMessage as it is, any other body as the text of a UserMessage. CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT fills the PromptTemplate in the CamelLangChain4jChatPromptTemplate header with the variables of the Map body, and sends the result as a UserMessage. CHAT\_MULTIPLE\_MESSAGES sends the List of ChatMessage in the body in one request, such as a SystemMessage and the conversation so far.

Enum values:

-   CHAT\_SINGLE\_MESSAGE
    
-   CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT
    
-   CHAT\_MULTIPLE\_MESSAGES
    





 | CHAT\_SINGLE\_MESSAGE | LangChain4jChatOperations |
| **configuration** (producer) | The configuration shared by the endpoints. Each endpoint starts from a copy of it. |  | LangChain4jChatConfiguration |
| **jsonSchema** (producer) | A JSON schema (a JSON object) that the answer must follow (structured output), sent as a JSON response format. Inline JSON, or a resource such as resource:classpath:schema.json. Camel does not validate the answer against it. Cannot be combined with responseFormat. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **responseFormat** (producer) | The LangChain4j response format to request from the model. Supply a ResponseFormat bean, for example one containing a JSON Schema, by referencing it from the endpoint (responseFormat=#myResponseFormat). |  | ResponseFormat |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **chatModel** (advanced) | **Autowired** The LangChain4j ChatModel that answers the messages, such as an OpenAiChatModel or OllamaChatModel bean. Autowired when the registry has exactly one ChatModel. When it is not set, the model is created from provider or customProvider; with neither, the producer fails to start. |  | ChatModel |
| **baseUrl** (model) | The URL of the provider’s API ([http://localhost:11434](http://localhost:11434) for a local Ollama), when the model is created from the provider. Ollama has no default and needs it; OpenAI uses [https://api.openai.com/v1](https://api.openai.com/v1) when it is not set. |  | String |
| **modelName** (model) | The name of the model at the provider (qwen2.5, gpt-4o-mini, …​), when the model is created from the provider. It is set under the name that the builder of the provider uses for it, such as modelId on Hugging Face. |  | String |
| **provider** (model) | 

The LangChain4j provider of the chat model, to create the model from the options here (modelName, baseUrl, apiKey, temperature, timeout, and provider-specific model.\* properties) instead of a ChatModel bean. The LangChain4j module of the provider (dev.langchain4j:langchain4j-ollama, …​) must be on the classpath; the Camel CLI downloads it. Endpoints with the same model options share one model. Ignored when chatModel is set, also when it is autowired. For a provider not listed, set customProvider instead.

Enum values:

-   ollama
    
-   openai
    
-   anthropic
    
-   azure-openai
    
-   mistral
    
-   gemini
    
-   vertex-ai
    
-   github
    
-   hugging-face
    
-   bedrock
    





 |  | String |
| **temperature** (model) | The sampling temperature of the model, when the model is created from the provider: lower values give more focused and repeatable answers, higher values more varied ones. The accepted range depends on the provider (0.0 to 2.0 on OpenAI). The provider’s default when not set. |  | Double |
| **timeout** (model) | The timeout of the HTTP requests to the provider (30s, 2m), when the model is created from the provider. OpenAI and Ollama use it as both the connect and the read timeout; when it is not set, they wait 15 seconds to connect and 60 seconds for the answer. |  | Duration |
| **customProvider** (model (advanced)) | The fully qualified class name of the LangChain4j chat model class of a provider that is not listed in provider (dev.langchain4j.model.jlama.JlamaChatModel), created from the options here through its static builder() as a listed provider is. Set either provider or customProvider; setting both fails. |  | String |
| **modelProperties** (model (advanced)) | Provider-specific properties of the model, set on the model’s builder as they are (model.numPredict=512 for Ollama, model.maxTokens=1024 for OpenAI), when the model is created from the provider. A property that the builder does not have fails when the endpoint is created. This is a multi-value option with prefix: model. |  | Map |
| **apiKey** (security) | The API key or access token of the provider, when the model is created from the provider (set as accessToken on Hugging Face and gitHubToken on GitHub Models). Setting it for a provider that has none, such as Ollama, fails. |  | String |

## Message Headers

The LangChain4j Chat component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelLangChain4jChatPromptTemplate** (producer) Constant: [`PROMPT_TEMPLATE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-chat/latest/org/apache/camel/component/langchain4j/chat/LangChain4jChatHeaders.html#PROMPT_TEMPLATE) | The prompt template that CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT fills with the variables of the Map body, as a LangChain4j PromptTemplate: \\{{name}} is replaced with the toString() of the value of name, and \\{{current\_date}}, \\{{current\_time}} and \\{{current\_date\_time}} are always available. A missing header, or a variable without a value in the Map, fails. |  | String |
| **CamelLangChain4jChatAugmentedData** (producer) Constant: [`AUGMENTED_DATA`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-chat/latest/org/apache/camel/component/langchain4j/chat/LangChain4jChatHeaders.html#AUGMENTED_DATA) | The contents retrieved for RAG (retrieval-augmented generation), which the DefaultContentInjector of LangChain4j appends to the user message after the line 'Answer using the following information:'. Only a UserMessage with a single text content gets them, and with CHAT\_MULTIPLE\_MESSAGES only when it is the last message; other messages are sent unchanged. LangChain4jRagAggregatorStrategy sets it, turning the retrieved Strings into Content. |  | List |
| **CamelLangChain4jChatFinishReason** (producer) Constant: [`FINISH_REASON`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-chat/latest/org/apache/camel/component/langchain4j/chat/LangChain4jChatHeaders.html#FINISH_REASON) | 
Why the model stopped generating the answer: STOP, LENGTH (the maximum number of output tokens was reached), TOOL\_EXECUTION, CONTENT\_FILTER or OTHER. Not set when the provider does not report it.

Enum values:

-   STOP
    
-   LENGTH
    
-   TOOL\_EXECUTION
    
-   CONTENT\_FILTER
    
-   OTHER
    





 |  | FinishReason |
| **CamelLangChain4jChatInputTokenCount** (producer) Constant: [`INPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-chat/latest/org/apache/camel/component/langchain4j/chat/LangChain4jChatHeaders.html#INPUT_TOKEN_COUNT) | The number of input tokens of the request, as the provider reports it. Not set when the response has no token usage. |  | int |
| **CamelLangChain4jChatOutputTokenCount** (producer) Constant: [`OUTPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-chat/latest/org/apache/camel/component/langchain4j/chat/LangChain4jChatHeaders.html#OUTPUT_TOKEN_COUNT) | The number of output tokens of the answer, as the provider reports it. Not set when the response has no token usage. |  | int |
| **CamelLangChain4jChatTotalTokenCount** (producer) Constant: [`TOTAL_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-chat/latest/org/apache/camel/component/langchain4j/chat/LangChain4jChatHeaders.html#TOTAL_TOKEN_COUNT) | The number of input and output tokens together, as the provider reports it. Not set when the response has no token usage. |  | int |
| **CamelLangChain4jChatRequestModel** (producer) Constant: [`REQUEST_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-chat/latest/org/apache/camel/component/langchain4j/chat/LangChain4jChatHeaders.html#REQUEST_MODEL) | The name of the model that the request went to, read from the default request parameters of the ChatModel, or unknown when Camel cannot read it. |  | String |
| **CamelLangChain4jChatResponseModel** (producer) Constant: [`RESPONSE_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-chat/latest/org/apache/camel/component/langchain4j/chat/LangChain4jChatHeaders.html#RESPONSE_MODEL) | The name of the model that answered, from the response of the model, or the request model name when the response does not hold it. |  | String |

## Message Body

The message body at each side of the LangChain4j Chat component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The prompt as text, or a ChatMessage; another body is sent as its toString(), and no body fails. CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT takes the variables of the template in the CamelLangChain4jChatPromptTemplate header as a Map, and CHAT\_MULTIPLE\_MESSAGES a List of ChatMessage.

-   With `chatOperation=CHAT_SINGLE_MESSAGE_WITH_PROMPT`: `map`
    
-   With `chatOperation=CHAT_MULTIPLE_MESSAGES`: `list`
    





 |
| **Producer output** | `text` | The answer of the model as text, also when it is asked for JSON: unmarshal it to read its fields. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).