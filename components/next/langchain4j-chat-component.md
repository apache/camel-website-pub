# LangChain4j Chat

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send a text to a language model, and get its answer. Use it to sort, sum up, translate or write texts in a route. This works with OpenAI, Anthropic, Gemini, Mistral, Ollama and others, as the component uses [LangChain4j](https://github.com/langchain4j/langchain4j).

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

Jump to: [Endpoint Options](#_generated_endpoint) (14) | [Component Options](#_generated_component) (15) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

## Example

This route asks the model if a review is good or bad:

**Java**

```java
from("file:reviews?noop=true")
    .setBody(simple("Is this review positive or negative? Answer with one word.\n\n${body}"))
    .to("langchain4j-chat:reviews")
    .log("${header.CamelFileName} is ${body}");
```

**XML**

```xml
<route>
  <from uri="file:reviews?noop=true"/>
  <setBody>
    <simple>Is this review positive or negative? Answer with one word.

${body}</simple>
  </setBody>
  <to uri="langchain4j-chat:reviews"/>
  <log message="${header.CamelFileName} is ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:reviews
      parameters:
        noop: true
      steps:
        - setBody:
            expression:
              simple:
                expression: "Is this review positive or negative? Answer with one word.\n\n${body}"
        - to:
            uri: langchain4j-chat:reviews
        - log:
            message: "${header.CamelFileName} is ${body}"
```

The model is set in `application.properties`:

```properties
camel.component.langchain4j-chat.provider = ollama
camel.component.langchain4j-chat.model-name = qwen3:0.6b
camel.component.langchain4j-chat.base-url = http://localhost:11434
```

Install [Ollama](https://ollama.com), and get the model with `ollama pull qwen3:0.6b`. Put a text such as `The lamp is bright, and it came in two days.` into the folder `reviews`, and start the application. The log shows `lamp.txt is positive`.

> **Note**
> The model writes each answer anew. It can also say `Positive.` or `The review is positive`. When the route makes a decision with the answer, ask for [JSON](#_structured_output). `qwen3:0.6b` is good for a first try. Use a larger model for real work.

The name after `langchain4j-chat:` is free, and only tells your endpoints apart.

 
| You need | Use |
| --- | --- |
| A question and an answer, and maybe change the provider later | This component |
| The model calls your routes or MCP servers, or remembers the conversation | [LangChain4j Agent](langchain4j-agent-component.md) |
| The answer piece by piece (streaming), or what only OpenAI has | [OpenAI](openai-component.md) |

The [LLM Integration Guide](ai-llm-integration-guide.md) compares all components.

## Configuring the model by provider

Name the provider and the model, for all endpoints of the component or for one of them:

```properties
camel.component.langchain4j-chat.provider = openai
camel.component.langchain4j-chat.model-name = gpt-6-luna
camel.component.langchain4j-chat.api-key = {{env:OPENAI_API_KEY}}
```

**Java**

```java
from("direct:translate")
    .setBody(simple("Translate to German: ${body}"))
    .to("langchain4j-chat:german?provider=anthropic"
        + "&modelName=claude-haiku-5-5"
        + "&apiKey={{env:ANTHROPIC_API_KEY}}&timeout=2m"
        + "&model.maxTokens=1024");
```

**XML**

```xml
<route>
  <from uri="direct:translate"/>
  <setBody>
    <simple>Translate to German: ${body}</simple>
  </setBody>
  <to uri="langchain4j-chat:german?provider=anthropic&amp;
           modelName=claude-haiku-5-5&amp;apiKey={{env:ANTHROPIC_API_KEY}}&amp;
           timeout=2m&amp;model.maxTokens=1024"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:translate
      steps:
        - setBody:
            expression:
              simple:
                expression: "Translate to German: ${body}"
        - to:
            uri: langchain4j-chat:german
            parameters:
              provider: anthropic
              modelName: claude-haiku-5-5
              apiKey: "{{env:ANTHROPIC_API_KEY}}"
              timeout: 2m
              model.maxTokens: 1024
```

-   The providers are `ollama`, `openai`, `anthropic`, `gemini`, `vertex-ai`, `mistral`, `azure-openai`, `bedrock`, `hugging-face` and `github`. The page of LangChain4j Agent has a [table of them](langchain4j-agent-component.md#_configuring_the_model_by_provider) with the dependency that each one needs. The Camel CLI adds it for you
    
-   For other servers with the API of OpenAI, such as vLLM and LM Studio, use `openai` with their `baseUrl`
    
-   For another provider, set `customProvider` to the name of its LangChain4j class, such as `dev.langchain4j.model.jlama.JlamaChatModel`
    
-   Options that only one provider has begin with `model.`, such as `model.numPredict=512` for Ollama. In `application.properties`, they begin with `camel.component.langchain4j-chat.model-properties.`
    
-   An option that the provider does not know stops the application at the start, with an error
    
-   The model has 60 seconds for its answer. Set a longer `timeout` for long texts or a slow computer
    

### Use a Bean

When your own code uses the same model, or you want a setting that the options do not have, create the model as a bean:

**Java**

```java
@BindToRegistry("chatModel")
public ChatModel chatModel() {
    return OllamaChatModel.builder()
        .baseUrl("http://localhost:11434")
        .modelName("qwen3:0.6b")
        .temperature(0.0)
        .build();
}
```

**XML**

```xml
<camel>
  <bean name="chatModel" type="dev.langchain4j.model.chat.ChatModel"
        scriptLanguage="groovy">
    <script>
      dev.langchain4j.model.ollama.OllamaChatModel.builder()
        .baseUrl('http://localhost:11434')
        .modelName('qwen3:0.6b')
        .temperature(0.0)
        .build()
    </script>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: chatModel
      type: dev.langchain4j.model.chat.ChatModel
      scriptLanguage: groovy
      script: |
        dev.langchain4j.model.ollama.OllamaChatModel.builder()
          .baseUrl('http://localhost:11434')
          .modelName('qwen3:0.6b')
          .temperature(0.0)
          .build()
```

-   When there is one `ChatModel` bean, all endpoints use it, and `provider` is ignored. When there are more, name one: `langchain4j-chat:reviews?chatModel=#chatModel`
    
-   The XML and YAML files need the dependency `camel-groovy`. With the Camel CLI, also add `--dep=camel:langchain4j-chat` and `--dep=dev.langchain4j:langchain4j-ollama`
    
-   On Spring Boot, a starter of LangChain4j can create the bean. See [LangChain4j with Spring Boot](../../manual/langchain4j-spring-boot-integration.md)
    

## What You Send, and What You Get

The body is the question, and afterwards it is the answer, as text. The option `chatOperation` says what the body is:

 
| `chatOperation` | Body |
| --- | --- |
| `CHAT_SINGLE_MESSAGE` (default) | A text, or a `ChatMessage` of LangChain4j. With a `UserMessage` you can also send a picture |
| `CHAT_MULTIPLE_MESSAGES` | A `List` of `ChatMessage`, to [tell the model its role](#_chat_with_history) or to send a conversation |
| `CHAT_SINGLE_MESSAGE_WITH_PROMPT` | A `Map` with the values for a [prompt template](#_send_a_prompt_with_variables) | 
| Header that you get | Value |
| --- | --- |
| `CamelLangChain4jChatFinishReason` | `STOP` when the answer is complete, and `LENGTH` when it is cut |
| `CamelLangChain4jChatInputTokenCount`, `...OutputTokenCount`, `...TotalTokenCount` | How many tokens you pay for |
| `CamelLangChain4jChatRequestModel`, `...ResponseModel` | The model that you asked for, and the one that answered |

-   **Check for cut answers.** When the model reaches its limit of tokens, there is no error. The header is `LENGTH`, and the body is only the first part. It can also be empty, as models that think first use up their tokens for this
    
-   No body fails, but an empty text does not: the model gets it, and answers something
    
-   A `Map` is sent as its text, such as `{id=7}`. `marshal` it to JSON first, as the models know JSON well
    
-   The model remembers nothing. Each message is a new conversation
    

### Keep the Body

The answer replaces the body. When the route still needs the body, put the question and the answer into variables. Here the body is a `Map`:

**Java**

```java
from("direct:review")
    .setVariable("prompt", simple("Is this review positive or negative? Answer with one word.\n\n${body[comment]}"))
    .toV("langchain4j-chat:reviews", "prompt", "feeling")
    .log("Review ${body[id]} is ${variable.feeling}");
```

**XML**

```xml
<route>
  <from uri="direct:review"/>
  <setVariable name="prompt">
    <simple>Is this review positive or negative? Answer with one word.

${body[comment]}</simple>
  </setVariable>
  <to uri="langchain4j-chat:reviews" variableSend="prompt" variableReceive="feeling"/>
  <log message="Review ${body[id]} is ${variable.feeling}"/>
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
                expression: "Is this review positive or negative? Answer with one word.\n\n${body[comment]}"
        - to:
            uri: langchain4j-chat:reviews
            variableSend: prompt
            variableReceive: feeling
        - log:
            message: "Review ${body[id]} is ${variable.feeling}"
```

### Tell the Model Its Role

A _system message_ has the rules for the model. Send it in a list, before the question of the user:

**Java**

```java
from("direct:support")
    .setBody(e -> List.of(
        SystemMessage.from("You work for a lamp shop. Answer in one short sentence."),
        UserMessage.from(e.getMessage().getBody(String.class))))
    .to("langchain4j-chat:support?chatOperation=CHAT_MULTIPLE_MESSAGES");
```

**XML**

```xml
<route>
  <from uri="direct:support"/>
  <setBody>
    <groovy>
      import dev.langchain4j.data.message.*
      [SystemMessage.from('You work for a lamp shop. Answer in one short sentence.'),
       UserMessage.from(body)]
    </groovy>
  </setBody>
  <to uri="langchain4j-chat:support?chatOperation=CHAT_MULTIPLE_MESSAGES"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:support
      steps:
        - setBody:
            expression:
              groovy:
                expression: |
                  import dev.langchain4j.data.message.*
                  [SystemMessage.from('You work for a lamp shop. Answer in one short sentence.'),
                   UserMessage.from(body)]
        - to:
            uri: langchain4j-chat:support
            parameters:
              chatOperation: CHAT_MULTIPLE_MESSAGES
```

-   The model follows a system message more strictly than the same text in the question
    
-   To continue a conversation, add the earlier questions as `UserMessage` and the answers as `AiMessage`, in their order. [LangChain4j Agent](langchain4j-agent-component.md#_memory) can do this for you
    
-   The XML and YAML routes need the dependency `camel-groovy`
    

### Use a Prompt Template

Keep a long prompt in a file of its own, here `prompt.txt`, with names in double braces:

```text
Create a recipe for a {{dish}} with these ingredients: {{ingredients}}
```

The header has the template, and the body is a `Map` with the values:

**Java**

```java
from("direct:recipe")
    .setHeader("CamelLangChain4jChatPromptTemplate",
        constant("resource:classpath:prompt.txt"))
    .to("langchain4j-chat:cook?chatOperation=CHAT_SINGLE_MESSAGE_WITH_PROMPT");
```

**XML**

```xml
<route>
  <from uri="direct:recipe"/>
  <setHeader name="CamelLangChain4jChatPromptTemplate">
    <constant>resource:classpath:prompt.txt</constant>
  </setHeader>
  <to uri="langchain4j-chat:cook?chatOperation=CHAT_SINGLE_MESSAGE_WITH_PROMPT"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:recipe
      steps:
        - setHeader:
            name: CamelLangChain4jChatPromptTemplate
            expression:
              constant:
                expression: "resource:classpath:prompt.txt"
        - to:
            uri: langchain4j-chat:cook
            parameters:
              chatOperation: CHAT_SINGLE_MESSAGE_WITH_PROMPT
```

-   The names `{{current_date}}`, `{{current_time}}` and `{{current_date_time}}` always have a value. A missing value for another name fails
    
-   Do not write the template into the route. Camel would take `{{dish}}` for a property of the application, and not start
    
-   For a short prompt, the Simple language is easier, as in [the first example](#_usage)
    

## Get JSON Instead of Text

A route can work better with data than with sentences. Describe what you want with a JSON schema, here in the file `order.json`:

```json
{
  "type": "object",
  "properties": {
    "customer": { "type": "string", "description": "Name of the customer" },
    "total": { "type": "number", "description": "Total price in euro" }
  },
  "required": ["customer", "total"]
}
```

**Java**

```java
from("file:mails?noop=true")
    .setBody(simple("Give the name of the customer and the total price of the order in this mail.\n\n${body}"))
    .to("langchain4j-chat:orders?jsonSchema=resource:classpath:order.json")
    .unmarshal().json()
    .log("${body[customer]} pays ${body[total]} euro");
```

**XML**

```xml
<route>
  <from uri="file:mails?noop=true"/>
  <setBody>
    <simple>Give the name of the customer and the total price of the order in this mail.

${body}</simple>
  </setBody>
  <to uri="langchain4j-chat:orders?jsonSchema=resource:classpath:order.json"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="${body[customer]} pays ${body[total]} euro"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:mails
      parameters:
        noop: true
      steps:
        - setBody:
            expression:
              simple:
                expression: "Give the name of the customer and the total price of the order in this mail.\n\n${body}"
        - to:
            uri: langchain4j-chat:orders
            parameters:
              jsonSchema: resource:classpath:order.json
        - unmarshal:
            json: {}
        - log:
            message: "${body[customer]} pays ${body[total]} euro"
```

The mail `Hello, we take two lamps for 59.90 euro in total. Regards, Anna` gives `Anna pays 59.9 euro`.

-   The body is JSON as text. `unmarshal` makes a `Map` of it
    
-   The provider and the model must support this. Camel does not check the answer. To do so, send it to the [JSON Schema Validator](json-validator-component.md) with the same schema
    
-   Small models can also put a wrong value into the right field, so check the values that matter
    
-   For a decision, use `"enum": ["positive", "negative"]` in the schema. Then the answer is one of these words
    

You can also build the schema in Java, as a `ResponseFormat` bean. Name it with `responseFormat=#orderFormat`, and leave out `jsonSchema`:

_Java-only: ResponseFormat bean with a JSON schema_

```java
@BindToRegistry("orderFormat")
public ResponseFormat orderFormat() {
    return ResponseFormat.builder()
        .type(ResponseFormatType.JSON)
        .jsonSchema(JsonSchema.builder()
            .name("order")
            .rootElement(JsonObjectSchema.builder()
                .addStringProperty("customer")
                .addNumberProperty("total")
                .required("customer", "total")
                .build())
            .build())
        .build();
}
```

## Answer from Your Documents (RAG)

The model does not know your documents. With _retrieval-augmented generation_ (RAG), the route first searches for texts that fit the question, and sends them along with it:

![The question goes to enrich, which calls a second route. That route searches your documents, and gives back a list of texts. Camel adds the texts to the question, the model reads both, and answers.](_images/langchain4j-chat-rag.svg)

**Java**

```java
from("direct:ask")
    .enrich("direct:search", new LangChain4jRagAggregatorStrategy())
    .to("langchain4j-chat:shop");

from("direct:search")
    .to("langchain4j-embeddings:docs")
    .to("langchain4j-embeddingstore:docs?action=SEARCH"
        + "&returnTextContent=true&maxResults=3&minScore=0.7");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:ask"/>
    <enrich aggregationStrategy="#class:org.apache.camel.component.langchain4j.chat.rag.LangChain4jRagAggregatorStrategy">
      <constant>direct:search</constant>
    </enrich>
    <to uri="langchain4j-chat:shop"/>
  </route>
  <route>
    <from uri="direct:search"/>
    <to uri="langchain4j-embeddings:docs"/>
    <to uri="langchain4j-embeddingstore:docs?action=SEARCH&amp;
             returnTextContent=true&amp;maxResults=3&amp;minScore=0.7"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - enrich:
            aggregationStrategy: "#class:org.apache.camel.component.langchain4j.chat.rag.LangChain4jRagAggregatorStrategy"
            expression:
              constant:
                expression: "direct:search"
        - to:
            uri: langchain4j-chat:shop

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - to:
            uri: langchain4j-embeddingstore:docs
            parameters:
              action: SEARCH
              returnTextContent: true
              maxResults: 3
              minScore: 0.7
```

The model gets the question, and then the texts after the line `Answer using the following information:`.

-   The second route can find the texts in any way, such as with a database or a web service. [LangChain4j Embedding Store](langchain4j-embeddingstore-component.md) shows how to store and search texts by their meaning
    
-   **The second route must return a `List` of texts.** A single text is ignored without a warning, so make a list of it: `${list(${body})}`. A list of rows from a database fails. Take the text out of each row first
    
-   Use `enrich` more than once to search in more than one place
    
-   The texts stay in the header `CamelLangChain4jChatAugmentedData`, and go along with the next question too. Use `removeHeader` when the route asks the model again
    
-   When nothing is found, the model gets only the question, and can make up an answer. Add to your question: `Say that you do not know it when you have no information.`
    
-   With `CHAT_MULTIPLE_MESSAGES`, the texts go to the last message, when it is a `UserMessage`
    

From Java, you can set the header yourself, to a `List` of `Content`:

_Java-only: texts in the header_

```java
List<Content> texts = List.of(Content.from("The lamp Luna has a warranty of 7 years."));

String answer = template.requestBodyAndHeader("direct:chat",
    "How long is the warranty of the lamp Luna?",
    LangChain4jChatHeaders.AUGMENTED_DATA, texts, String.class);
```

## When the Model Fails

You get the exception of LangChain4j as it is. The exchange property `CamelAiErrorCategory` tells what kind of error it was:

  
| Category | Exception | What happened |
| --- | --- | --- |
| `RATE_LIMIT` | `RateLimitException` | Too many calls. Wait and try again |
| `SERVER_ERROR` | `InternalServerException`, `TimeoutException` | The provider has a problem, or took longer than `timeout`. Try again |
| `AUTH` | `AuthenticationException` | The API key is wrong |
| `VALIDATION` | `ModelNotFoundException`, `InvalidRequestException`, `ContentFilteredException` | The model is unknown, the text is too long, or the provider refused the content |
| `UNKNOWN` | All others, such as `RuntimeException` | For example, no connection to the server |

The exceptions are in the package `dev.langchain4j.exception`. Those that are worth another try extend `RetriableException`, and the others `NonRetriableException`.

LangChain4j tries again by itself, two times within a few seconds, before your route gets the error. With redeliveries of Camel on top, one message can call the provider many times. So turn the first off with `model.maxRetries=0`, when your route waits longer:

**Java**

```java
onException(RetriableException.class)
    .maximumRedeliveries(3)
    .redeliveryDelay(20000)
    .handled(true)
    .to("jms:queue:later");

from("jms:queue:reviews")
    .to("langchain4j-chat:reviews?model.maxRetries=0")
    .to("jms:queue:answers");
```

**XML**

```xml
<route>
  <from uri="jms:queue:reviews"/>
  <onException>
    <exception>dev.langchain4j.exception.RetriableException</exception>
    <redeliveryPolicy maximumRedeliveries="3" redeliveryDelay="20000"/>
    <handled>
      <constant>true</constant>
    </handled>
    <to uri="jms:queue:later"/>
  </onException>
  <to uri="langchain4j-chat:reviews?model.maxRetries=0"/>
  <to uri="jms:queue:answers"/>
</route>
```

**YAML**

```yaml
- onException:
    exception:
      - dev.langchain4j.exception.RetriableException
    redeliveryPolicy:
      maximumRedeliveries: 3
      redeliveryDelay: "20000"
    handled:
      constant:
        expression: "true"
    steps:
      - to:
          uri: jms:queue:later
- route:
    from:
      uri: jms:queue:reviews
      steps:
        - to:
            uri: langchain4j-chat:reviews
            parameters:
              model.maxRetries: 0
        - to:
            uri: jms:queue:answers
```

> **Note**
> The exceptions come from the class of the provider. Try what yours throws, before you rely on the type. OpenAI and Ollama behave as in the table.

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
| **modelName** (model) | The name of the model at the provider (qwen2.5, gpt-6-luna, …​), when the model is created from the provider. It is set under the name that the builder of the provider uses for it, such as modelId on Hugging Face. |  | String |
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
| **modelName** (model) | The name of the model at the provider (qwen2.5, gpt-6-luna, …​), when the model is created from the provider. It is set under the name that the builder of the provider uses for it, such as modelId on Hugging Face. |  | String |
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