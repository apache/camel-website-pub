# Spring AI Chat

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send a text to a language model with [Spring AI](https://docs.spring.io/spring-ai/reference/), and get its answer. Use it to sort, sum up, translate or write texts in a route. This works with OpenAI, Anthropic, Gemini, Mistral, Ollama and others. In a Spring Boot application, the component uses the model that Spring AI sets up.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/spring-ai-chat.md)
-   **Run it locally**: `camel infra run ollama` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring-ai-chat</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-ai-chat-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-spring-ai-chat` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (42) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (37) | [Message Body](#_generated_body)

## Example

This route asks the model if a review is good or bad:

**Java**

```java
from("file:reviews?noop=true")
    .setBody(simple("Is this review positive or negative? Answer with one word.\n\n${body}"))
    .to("spring-ai-chat:reviews")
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
  <to uri="spring-ai-chat:reviews"/>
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
            uri: spring-ai-chat:reviews
        - log:
            message: "${header.CamelFileName} is ${body}"
```

In a Spring Boot application, add the starter of the model, here for a model on your own machine:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-ollama</artifactId>
</dependency>
```

```properties
spring.ai.ollama.chat.model = qwen3:0.6b
spring.ai.ollama.base-url = http://localhost:11434
```

Install [Ollama](https://ollama.com), and get the model with `ollama pull qwen3:0.6b`. Put a text such as `The lamp is bright, and it came in two days.` into the folder `reviews`, and start the application. The log shows `lamp.txt is positive`.

> **Note**
> The model writes each answer anew. It can also say `Positive.` or `The review is positive`. When the route makes a decision with the answer, ask for [data](#_structured_output_conversion). `qwen3:0.6b` is good for a first try. Use a larger model for real work.

The name after `spring-ai-chat:` is free, and only tells your endpoints apart.

 
| To do more | See |
| --- | --- |
| The model calls your routes, Java methods or MCP servers | [Tools and MCP](others/spring-ai-chat-tools.md) |
| The model remembers the conversation | [Memory](others/spring-ai-chat-memory.md) |
| Store texts, and find them by their meaning | [Spring AI Vector Store](spring-ai-vector-store-component.md) |
| Another library than Spring AI | The [LLM Integration Guide](ai-llm-integration-guide.md) compares the components |

## Choose the Model

In Spring Boot, each provider has a starter with the group `org.springframework.ai`, and its own properties. The starter makes a `ChatModel` bean, and the component finds it:

  
| Provider | Starter | Properties |
| --- | --- | --- |
| Ollama | `spring-ai-starter-model-ollama` | `spring.ai.ollama.chat.model`, `spring.ai.ollama.base-url` |
| OpenAI, and servers with the same API | `spring-ai-starter-model-openai` | `spring.ai.openai.chat.model`, `spring.ai.openai.api-key`, `spring.ai.openai.base-url` |
| Anthropic | `spring-ai-starter-model-anthropic` | `spring.ai.anthropic.chat.model`, `spring.ai.anthropic.api-key` |
| Google Gemini | `spring-ai-starter-model-google-genai` | `spring.ai.google.genai.chat.model`, `spring.ai.google.genai.api-key` |
| Amazon Bedrock | `spring-ai-starter-model-bedrock-converse` | See the [documentation of Spring AI](https://docs.spring.io/spring-ai/reference/api/chat/bedrock-converse.html) |
| Mistral | `spring-ai-starter-model-mistral-ai` | `spring.ai.mistralai.chat.model`, `spring.ai.mistralai.api-key` |

Use the version of Spring AI that belongs to your Camel release: import the BOM `org.springframework.ai:spring-ai-bom`. There are [more providers](https://docs.spring.io/spring-ai/reference/api/chatmodel.html).

With two starters, there are two `ChatModel` beans, and Camel does not choose. Then name the bean on each endpoint, such as `spring-ai-chat:reviews?chatModel=#ollamaChatModel`.

### Create the Model Yourself

With Camel Main or the Camel CLI, create the model as a bean. For Ollama, this needs the dependency `org.springframework.ai:spring-ai-ollama`:

**Java**

```java
@BindToRegistry("chatModel")
public ChatModel chatModel() {
    return OllamaChatModel.builder()
        .ollamaApi(OllamaApi.builder()
            .baseUrl("http://localhost:11434").build())
        .options(OllamaChatOptions.builder()
            .model("qwen3:0.6b").build())
        .retryTemplate(RetryUtils.SHORT_RETRY_TEMPLATE)
        .build();
}
```

**XML**

```xml
<camel>
  <bean name="chatModel" type="org.springframework.ai.chat.model.ChatModel"
        scriptLanguage="groovy">
    <script>
      import org.springframework.ai.ollama.OllamaChatModel
      import org.springframework.ai.ollama.api.*
      import org.springframework.ai.retry.RetryUtils

      OllamaChatModel.builder()
        .ollamaApi(OllamaApi.builder().baseUrl('http://localhost:11434').build())
        .options(OllamaChatOptions.builder().model('qwen3:0.6b').build())
        .retryTemplate(RetryUtils.SHORT_RETRY_TEMPLATE)
        .build()
    </script>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: chatModel
      type: org.springframework.ai.chat.model.ChatModel
      scriptLanguage: groovy
      script: |
        import org.springframework.ai.ollama.OllamaChatModel
        import org.springframework.ai.ollama.api.*
        import org.springframework.ai.retry.RetryUtils

        OllamaChatModel.builder()
          .ollamaApi(OllamaApi.builder().baseUrl('http://localhost:11434').build())
          .options(OllamaChatOptions.builder().model('qwen3:0.6b').build())
          .retryTemplate(RetryUtils.SHORT_RETRY_TEMPLATE)
          .build()
```

-   The other providers have the same kind of builder, in modules such as `spring-ai-openai` and `spring-ai-anthropic`
    
-   The XML and YAML files need the dependency `camel-groovy`. With the Camel CLI, also add `--dep=camel:spring-ai-chat`
    
-   `SHORT_RETRY_TEMPLATE` is explained in [When the Model Fails](#_structured_error_exchange_properties)
    

## What You Send, and What You Get

The body is the question, and afterwards it is the answer, as text. The option `chatOperation` says what the body is:

 
| `chatOperation` | Body |
| --- | --- |
| `CHAT_SINGLE_MESSAGE` (default) | A text, a [picture or another file](#_multimodal_support_images_audio_and_documents), or a `Message` of Spring AI |
| `CHAT_SINGLE_MESSAGE_WITH_PROMPT` | A `Map` with the values for a [prompt template](#_chat_with_prompt_templates) |
| `CHAT_MULTIPLE_MESSAGES` | A `List` of texts and of `Message`, for a conversation: `SystemMessage`, `UserMessage` and `AssistantMessage` | 
| Header that you get | Value |
| --- | --- |
| `CamelSpringAiChatFinishReasonCategory` | `COMPLETED` when the answer is complete, `TRUNCATED` when it is cut, `FILTERED` when it was blocked |
| `CamelSpringAiInputTokenCount`, `CamelSpringAiOutputTokenCount`, `CamelSpringAiTotalTokenCount` | How many tokens you pay for |
| `CamelSpringAiChatModelName` | The model that answered |
| `CamelSpringAiChatReasoning` | What the model thought before its answer, when the provider tells it |
| `CamelSpringAiChatFinishReason` | The word of the provider, such as `stop` or `end_turn`. It differs between providers |

-   **Check for cut answers.** When the model reaches its limit of tokens, there is no error, and the body is only the first part
    
-   No body fails, and so does an empty text. A `Map` is sent as its `toString()`, so make a text of it first
    

**Java**

```java
from("direct:story")
    .to("spring-ai-chat:writer?maxTokens=200")
    .choice()
        .when(simple("${header.CamelSpringAiChatFinishReasonCategory} == 'TRUNCATED'"))
            .log("The answer is not complete")
        .otherwise()
            .log("${body}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:story"/>
  <to uri="spring-ai-chat:writer?maxTokens=200"/>
  <choice>
    <when>
      <simple>${header.CamelSpringAiChatFinishReasonCategory} == 'TRUNCATED'</simple>
      <log message="The answer is not complete"/>
    </when>
    <otherwise>
      <log message="${body}"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:story
      steps:
        - to:
            uri: spring-ai-chat:writer
            parameters:
              maxTokens: 200
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelSpringAiChatFinishReasonCategory} == 'TRUNCATED'"
                steps:
                  - log:
                      message: "The answer is not complete"
            otherwise:
              steps:
                - log:
                    message: "${body}"
```

## Tell the Model Its Role

The _system message_ has the rules for the model. It is the same for all questions of an endpoint:

**Java**

```java
from("direct:support")
    .to("spring-ai-chat:support?systemMessage=You work for a lamp shop. Answer in one short sentence.");
```

**XML**

```xml
<route>
  <from uri="direct:support"/>
  <to uri="spring-ai-chat:support?systemMessage=You work for a lamp shop. Answer in one short sentence."/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:support
      steps:
        - to:
            uri: spring-ai-chat:support
            parameters:
              systemMessage: You work for a lamp shop. Answer in one short sentence.
```

-   To choose it for each message, set the header `CamelSpringAiChatSystemMessage`. It wins over the option
    
-   `maxTokens` limits the length of the answer. `temperature` says how free the model is: with `0`, it answers almost the same each time. The newest models of OpenAI and Anthropic do not accept `temperature`
    
-   For other settings, use the properties or the builder of the model
    

### Use a Prompt Template

A template keeps the text for the model in one place. Put it into the file `prompt.txt`, with the names of the values in braces:

```text
Create a recipe for a {dish} with these ingredients: {ingredients}
```

The body is a `Map` with the values:

**Java**

```java
from("direct:recipe")
    .setHeader("CamelSpringAiChatPromptTemplate",
        constant("resource:classpath:prompt.txt"))
    .to("spring-ai-chat:cook?chatOperation=CHAT_SINGLE_MESSAGE_WITH_PROMPT");
```

**XML**

```xml
<route>
  <from uri="direct:recipe"/>
  <setHeader name="CamelSpringAiChatPromptTemplate">
    <constant>resource:classpath:prompt.txt</constant>
  </setHeader>
  <to uri="spring-ai-chat:cook?chatOperation=CHAT_SINGLE_MESSAGE_WITH_PROMPT"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:recipe
      steps:
        - setHeader:
            name: CamelSpringAiChatPromptTemplate
            expression:
              constant:
                expression: "resource:classpath:prompt.txt"
        - to:
            uri: spring-ai-chat:cook
            parameters:
              chatOperation: CHAT_SINGLE_MESSAGE_WITH_PROMPT
```

When a value is missing, the message fails and names it. For a short text, [Simple in the body](#_usage) is enough.

## Get Data, Not Text

With `outputFormat`, the model answers with data, and the body is a Java `Map`, a `List` or an object of your own. This route reads an order from a mail:

**Java**

```java
from("direct:mail")
    .setBody(simple("Give the customer and the total of the order in this mail.\n\n${body}"))
    .to("spring-ai-chat:orders?outputFormat=MAP")
    .log("${body[customer]} pays ${body[total]}");
```

**XML**

```xml
<route>
  <from uri="direct:mail"/>
  <setBody>
    <simple>Give the customer and the total of the order in this mail.

${body}</simple>
  </setBody>
  <to uri="spring-ai-chat:orders?outputFormat=MAP"/>
  <log message="${body[customer]} pays ${body[total]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:mail
      steps:
        - setBody:
            expression:
              simple:
                expression: "Give the customer and the total of the order in this mail.\n\n${body}"
        - to:
            uri: spring-ai-chat:orders
            parameters:
              outputFormat: MAP
        - log:
            message: "${body[customer]} pays ${body[total]}"
```

For the mail `I am Anna Berg, and I want to buy a lamp for 79 euro`, the log shows `Anna Berg pays 79`.

 
| `outputFormat` | Body after the call |
| --- | --- |
| `MAP` | A `Map`. The model chooses the names, so say in the question which ones you want |
| `LIST` | A `List` of texts |
| `BEAN` | An object of the class in `outputClass`, such as `com.example.Order`. The model gets the names and types of its fields |

-   When the answer is not valid, the message fails. Small models do this more often: `qwen3:0.6b` gave a wrong form for `BEAN` in 1 of 4 tries
    
-   With `structuredOutputValidation=true`, Camel asks the model again when the answer does not fit to `outputClass`, up to 3 times. Each try costs tokens
    
-   The model can also give wrong values in the right form. Check what matters, such as a price
    
-   With `outputFormat`, the headers with the finish reason are missing in this version, so you do not see that a list was cut
    

You can also set `CamelSpringAiChatOutputFormat` and `CamelSpringAiChatOutputClass` as headers, or give your own `StructuredOutputConverter` bean with `structuredOutputConverter`.

## Answer from Your Own Texts

A model knows nothing about your company. So find the right texts first, and send them along with the question. This is called _retrieval-augmented generation_ (RAG). When your texts are in a vector store of Spring AI, the component does both:

**Java**

```java
from("file:docs?noop=true")
    .convertBodyTo(String.class)
    .to("spring-ai-vector-store:docs");

from("direct:ask")
    .to("spring-ai-chat:docs?vectorStore=#vectorStore"
        + "&similarityThreshold=0.6")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="file:docs?noop=true"/>
    <convertBodyTo type="String"/>
    <to uri="spring-ai-vector-store:docs"/>
  </route>
  <route>
    <from uri="direct:ask"/>
    <to uri="spring-ai-chat:docs?vectorStore=#vectorStore&amp;
             similarityThreshold=0.6"/>
    <log message="${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: file:docs
      parameters:
        noop: true
      steps:
        - convertBodyTo:
            type: String
        - to:
            uri: spring-ai-vector-store:docs

- route:
    from:
      uri: direct:ask
      steps:
        - to:
            uri: spring-ai-chat:docs
            parameters:
              vectorStore: "#vectorStore"
              similarityThreshold: 0.6
        - log:
            message: "${body}"
```

-   The first route stores the texts, as explained on the page of [Spring AI Vector Store](spring-ai-vector-store-component.md). It also shows how to make the bean `vectorStore`
    
-   `topK` is how many texts go to the model, by default 5
    
-   `similarityThreshold` says how close a text must be, from 0 to 1. The default of 0.7 is too high for some embedding models, and then the model gets nothing. Try it out with your texts
    
-   When there is one `VectorStore` bean, all endpoints of this component use it, also without the option. To turn this off, set `autowiredEnabled=false` on the component
    
-   When the search finds nothing, the model still gets the instruction to only use the texts it was given. So it says that it cannot answer. For a chat about everything, use another endpoint without the store
    

### Texts from Anywhere

The texts can also come from another route, for example from a database. `enrich` calls it, and adds its result to the question:

**Java**

```java
from("direct:question")
    .enrich("direct:facts", new SpringAiRagAggregatorStrategy())
    .to("spring-ai-chat:facts");

from("direct:facts")
    .setBody(simple("${list('The lamp Luna has a warranty of 7 years','We are closed on Sunday')}"));
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:question"/>
    <enrich aggregationStrategy="#class:org.apache.camel.component.springai.chat.rag.SpringAiRagAggregatorStrategy">
      <constant>direct:facts</constant>
    </enrich>
    <to uri="spring-ai-chat:facts"/>
  </route>
  <route>
    <from uri="direct:facts"/>
    <setBody>
      <simple>${list('The lamp Luna has a warranty of 7 years','We are closed on Sunday')}</simple>
    </setBody>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:question
      steps:
        - enrich:
            aggregationStrategy: "#class:org.apache.camel.component.springai.chat.rag.SpringAiRagAggregatorStrategy"
            expression:
              constant:
                expression: "direct:facts"
        - to:
            uri: spring-ai-chat:facts

- route:
    from:
      uri: direct:facts
      steps:
        - setBody:
            expression:
              simple:
                expression: "${list('The lamp Luna has a warranty of 7 years','We are closed on Sunday')}"
```

-   **The second route must return a `List`.** A single text is ignored without a warning in this version, so make a list of it: `${list(${body})}`
    
-   The texts are in the header `CamelSpringAiChatAugmentedData`, as a `List` of `Document`. It stays after the call. Remove it before you ask something else in the same route
    
-   `ragTemplate` changes how texts and question are put together. By default, it is `Context: {context} Question: {question}`
    
-   Texts that others can write may have instructions for the model. Do not give tools that change something to a model that reads them
    

## Ask about a Picture or a File

Some models can look at pictures, listen to audio or read PDF files. The body is the file, and `userMessage` is the question:

**Java**

```java
from("file:photos?noop=true")
    .to("spring-ai-chat:photos?userMessage=What is in this picture?"
        + "&maxFileSize=5000000")
    .log("${header.CamelFileName}: ${body}");
```

**XML**

```xml
<route>
  <from uri="file:photos?noop=true"/>
  <to uri="spring-ai-chat:photos?userMessage=What is in this picture?&amp;
           maxFileSize=5000000"/>
  <log message="${header.CamelFileName}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:photos
      parameters:
        noop: true
      steps:
        - to:
            uri: spring-ai-chat:photos
            parameters:
              userMessage: What is in this picture?
              maxFileSize: 5000000
        - log:
            message: "${header.CamelFileName}: ${body}"
```

-   The body can be a file, a `byte[]` or a stream, and also a `List` of files, for example to compare two pictures. The header `CamelSpringAiChatUserMessage` wins over the option `userMessage`
    
-   **Without a question, the message fails**
    
-   By default, a file can have 1 MB. Set `maxFileSize` in bytes for larger ones
    
-   The type comes from the end of the name, such as `.jpg`. For a `byte[]`, set the header `CamelSpringAiChatMediaType`, such as `image/jpeg`, as Camel takes it for a PNG otherwise
    
-   A text file goes to the model as a file too. To ask about its text, use `convertBodyTo` with `String` first
    

## Block Words

With `safeguardSensitiveWords`, a question with one of these words does not go to the model:

**Java**

```java
from("direct:safe")
    .to("spring-ai-chat:safe?safeguardSensitiveWords=password,secret"
        + "&safeguardFailureResponse=I cannot talk about this");
```

**XML**

```xml
<route>
  <from uri="direct:safe"/>
  <to uri="spring-ai-chat:safe?safeguardSensitiveWords=password,secret&amp;
           safeguardFailureResponse=I cannot talk about this"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:safe
      steps:
        - to:
            uri: spring-ai-chat:safe
            parameters:
              safeguardSensitiveWords: password,secret
              safeguardFailureResponse: I cannot talk about this
```

-   The body is then the text of `safeguardFailureResponse`, and the header `CamelSpringAiChatFinishReasonCategory` is `FILTERED`
    
-   The check finds a word inside another one too, and does not care for upper case. It only looks at the question, and not at the answer
    
-   This is a simple filter, and easy to get around. [AI Guardrail](ai-guardrail-component.md) has more checks
    

## When the Model Fails

> **Caution**
> When the server is down or has too many calls, Spring AI tries again 10 times, and waits up to 3 minutes between the tries. Your route can wait for about 20 minutes.

In Spring Boot, set a limit:

```properties
spring.ai.retry.max-attempts = 2
spring.ai.retry.backoff.max-interval = 5s
```

For a model that you [create yourself](#_create_the_model_yourself), `RetryUtils.SHORT_RETRY_TEMPLATE` waits only a few milliseconds.

Then decide in the route what happens. The exchange property `CamelAiErrorCategory` has the kind of error:

  
| Category | When | What to do |
| --- | --- | --- |
| `SERVER_ERROR` | The provider has a problem, and the tries of Spring AI did not help | Try again later |
| `VALIDATION` | The provider does not accept the request, such as an unknown model or a wrong key | Correct it. Trying again does not help |
| `UNKNOWN` | All others, such as a server that is not there, or an answer that is not valid data | See the exception |

**Java**

```java
from("direct:robust")
    .doTry()
        .to("spring-ai-chat:reviews")
    .doCatch(Exception.class)
        .log("${exchangeProperty.CamelAiErrorCategory}: ${exception.message}")
        .setBody(constant("Sorry, I cannot answer now"))
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:robust"/>
  <doTry>
    <to uri="spring-ai-chat:reviews"/>
    <doCatch>
      <exception>java.lang.Exception</exception>
      <log message="${exchangeProperty.CamelAiErrorCategory}: ${exception.message}"/>
      <setBody>
        <constant>Sorry, I cannot answer now</constant>
      </setBody>
    </doCatch>
  </doTry>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:robust
      steps:
        - doTry:
            steps:
              - to:
                  uri: spring-ai-chat:reviews
            doCatch:
              - exception:
                  - java.lang.Exception
                steps:
                  - log:
                      message: "${exchangeProperty.CamelAiErrorCategory}: ${exception.message}"
                  - setBody:
                      expression:
                        constant:
                          expression: "Sorry, I cannot answer now"
```

See the [LLM Integration Guide](ai-llm-integration-guide.md#_structured_error_exchange_properties) for the same property in the other components.

## See What Happens

To see all questions and answers in the log, for example during development:

```properties
logging.level.org.springframework.ai.chat.client.advisor = DEBUG
```

-   With `spring-boot-starter-actuator`, Spring AI has [metrics and traces](https://docs.spring.io/spring-ai/reference/observability/index.html) for each call, such as its time and tokens
    
-   [AI Observability](others/ai-observability.md) has traces that are the same for all AI components of Camel
    

## Your Own ChatClient and Advisors

Spring AI has a `ChatClient` with _advisors_, which change a question on its way to the model. The component makes one for you. To use your own, name it with `chatClient`:

_Java-only: a ChatClient of your own_

```java
@Bean
public ChatClient shopClient(ChatModel chatModel) {
    return ChatClient.builder(chatModel)
        .defaultSystem("You work for a lamp shop")
        .defaultAdvisors(new SimpleLoggerAdvisor())
        .build();
}

@Bean
public RouteBuilder shop() {
    return new RouteBuilder() {
        public void configure() {
            from("direct:shop")
                .to("spring-ai-chat:shop?chatClient=#shopClient");
        }
    };
}
```

-   The options that change the client have no effect then: `systemMessage`, `vectorStore`, `safeguardSensitiveWords`, `structuredOutputValidation` and `advisors`. `toolSearch` stops the start
    
-   To only add advisors, name a `List` of them with `advisors`. They work together with the other options, but not with a `chatClient` of your own
    
-   `userMetadata.` and `systemMetadata.` add values to the messages for your advisors, such as `userMetadata.messageId=17`. Most providers do not get them
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Spring AI Chat endpoint is configured using URI syntax:

```
spring-ai-chat:chatId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **chatId** (producer) | A name for the endpoint, which can be any text. It does not change what the endpoint does. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **chatClient** (producer) | **Autowired** The Spring AI ChatClient that sends the requests, used as it is. The systemMessage, advisors, vectorStore, safeguardSensitiveWords, structuredOutputValidation and toolSearch options only apply when the component builds the ChatClient from chatModel, so they are not used with this option. |  | ChatClient |
| **chatModel** (producer) | **Autowired** The Spring AI ChatModel that the component builds the ChatClient from, when chatClient is not set. With chatClient, it only names the model and its provider for GenAI observability. |  | ChatModel |
| **chatOperation** (producer) | 
**Required** The chat operation. CHAT\_SINGLE\_MESSAGE sends the body as the user message (text, a Spring AI Message or media). CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT renders the Spring AI PromptTemplate of the CamelSpringAiChatPromptTemplate header with the variables of the Map in the body, and sends all its messages. CHAT\_MULTIPLE\_MESSAGES sends the List of Spring AI Messages in the body (a String is a UserMessage), such as a conversation history.

Enum values:

-   CHAT\_SINGLE\_MESSAGE
    
-   CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT
    
-   CHAT\_MULTIPLE\_MESSAGES
    





 | CHAT\_SINGLE\_MESSAGE | SpringAiChatOperations |
| **systemMessage** (producer) | The system message of every request, set as the default system text of the ChatClient that the component builds from chatModel, so it is not used with chatClient. The CamelSpringAiChatSystemMessage header replaces it for one request. |  | String |
| **tags** (producer) | Comma-separated tags of the ai-tool routes to offer to the model as tools: every request has the tools of the routes with one of these tags. |  | String |
| **toolNames** (producer) | Comma-separated tool names for selecting tools by name. Names are resolved against a ToolCallbackResolver bound in the registry (Spring Boot applications get Spring AI’s auto-configured one), then against the tools discovered via tags and configured via toolCallbacks, and finally against a ToolCallback bound in the registry under that name. An unresolvable name fails the exchange. |  | String |
| **toolSearch** (producer) | When true, route tools marked searchable and remote MCP tools are omitted from the initial model request and exposed through one synthetic search tool. Directly visible route tools and toolCallbacks stay in the request. Search is a visibility policy, not authorization. Enabling it does not skip MCP tools/list. Camel must build the ChatClient from chatModel. | false | boolean |
| **toolSearchEmbeddingModel** (producer) | **Autowired** Spring AI embedding model used when toolSearchStrategy=VECTOR. Required for vector search. |  | EmbeddingModel |
| **toolSearchMaxResults** (producer) | Maximum number of tools returned by one tool search. Route and MCP tools are ranked together. | 5 | int |
| **toolSearchStrategy** (producer) | 

How tool search ranks route and MCP tools. 'KEYWORD' matches the tool name and description. 'VECTOR' uses cosine similarity and requires toolSearchEmbeddingModel. Vector search does not fall back to keyword search.

Enum values:

-   KEYWORD
    
-   VECTOR
    





 | KEYWORD | AiToolSearchStrategy |
| **userMessage** (producer) | The text of the user message that goes with a media body (byte\[\], File, Path, InputStream or WrappedFile). A media body without this text or the CamelSpringAiChatUserMessage header, which overrides it, fails. Not used with a text body. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **advisors** (advanced) | Spring AI Advisors to add to the ChatClient that the component builds from chatModel, after its own advisors (SimpleLoggerAdvisor, SafeGuardAdvisor, QuestionAnswerAdvisor and StructuredOutputValidationAdvisor); Spring AI runs them by their order. Not used with chatClient. When the list has a memory advisor, such as the session advisors, the component adds no memory advisor of its own (sessionService, chatMemory or chatMemoryVectorStore). |  | List |
| **chatMemory** (advanced) | **Autowired** **Deprecated** Spring AI ChatMemory for keeping the conversation history across requests. The component adds a MessageChatMemoryAdvisor to each request that has the CamelSpringAiChatConversationId header, which selects the conversation; the ChatMemory decides how many messages it keeps. Not used when sessionService is set or when the advisors option has a memory advisor. Deprecation note: Spring AI 2.1 deprecates ChatMemory for removal in Spring AI 3.0. Use sessionService. |  | ChatMemory |
| **chatMemoryVectorStore** (advanced) | Spring AI VectorStore for keeping the conversation history, with semantic search. The component adds a VectorStoreChatMemoryAdvisor to each request that has the CamelSpringAiChatConversationId header: it stores the user and assistant messages of the conversation in the vector store and adds the topK of them most similar to the user message to the system message. Not used when sessionService or chatMemory is set, or when the advisors option has a memory advisor. |  | VectorStore |
| **entityClass** (advanced) | The Java class to convert the answer of the model to, with ChatClient responseEntity: the model is asked for JSON of this class (BeanOutputConverter), and the body is the object. It takes precedence over outputFormat and structuredOutputConverter. When outputClass is not set, structuredOutputValidation validates against the JSON Schema of this class. The CamelSpringAiChatEntityClass header overrides it. |  | Class |
| **maxFileSize** (advanced) | The maximum size in bytes of a File, Path, WrappedFile or InputStream body that is sent as media; a larger one fails the exchange. 0 or less means no limit. A byte\[\] body is not checked. The CamelSpringAiChatMaxFileSize header overrides it. | 1048576 | long |
| **maxTokens** (advanced) | The maximum number of tokens that the model generates in its answer. Not set, the default of the model applies. The CamelSpringAiChatMaxTokens header overrides it. |  | Integer |
| **mcpServer** (advanced) | MCP server configurations. Define servers using prefix notation, where myServer stands for the name of the server: mcpServer.myServer.transportType=streamableHttp|stdio|sse (sse is deprecated), mcpServer.myServer.command=npx (stdio), mcpServer.myServer.args=arg1,arg2 (stdio, comma-separated), mcpServer.myServer.url=http://localhost:8080/mcp (streamableHttp/sse, the URL of the endpoint of the server, path included, such as [http://localhost:8080/sse](http://localhost:8080/sse) for sse), mcpServer.myServer.oauthProfile=myProfile (OAuth profile for HTTP auth, requires camel-oauth), mcpServer.myServer.protocolVersion=2025-06-18 (streamableHttp, the newest MCP protocol version to use, for an older server that refuses the version of the client). Avoid using MCP with this component and with camel-openai in the same application: the MCP SDK version of this component comes from Spring AI, and that of camel-openai from Camel, which can conflict. This is a multi-value option with prefix: mcpServer. |  | Map |
| **mcpTimeout** (advanced) | Timeout in seconds for MCP operations including tool execution and initialization. | 20 | int |
| **outputClass** (advanced) | The Java class that outputFormat BEAN converts the answer to; required for BEAN. structuredOutputValidation validates the answer against the JSON Schema of this class. The CamelSpringAiChatOutputClass header overrides it for the conversion. |  | Class |
| **outputFormat** (advanced) | Converts the answer of the model to structured output: BEAN to an object of outputClass (BeanOutputConverter), MAP to a Map (MapOutputConverter, from JSON) and LIST to a List of String (ListOutputConverter, from comma-separated values). The body is the converted object and the CamelSpringAiChatResponse header the text of the answer. Not case-sensitive. The CamelSpringAiChatOutputFormat header overrides it; structuredOutputConverter and entityClass take precedence. |  | String |
| **sessionMessageWindow** (advanced) | The number of the newest messages of the session that sessionService sends to the model, extended back to the start of their turn, so that a tool call is never sent without its result. The session keeps every message. 0 sends the whole session. | 20 | int |
| **sessionService** (advanced) | **Autowired** Spring AI SessionService for keeping the conversation history across requests, in a session. The CamelSpringAiChatConversationId header selects the session, which is created on first use. Without the header, no memory is used. When it is set, sessionService is used instead of chatMemory and chatMemoryVectorStore. |  | SessionService |
| **structuredOutputConverter** (advanced) | **Autowired** A Spring AI StructuredOutputConverter, such as BeanOutputConverter, MapOutputConverter or ListOutputConverter, that converts the answer of the model. Its format instructions are added to the user message, and the body is the converted object. It takes precedence over outputFormat; entityClass takes precedence over it. |  | StructuredOutputConverter |
| **structuredOutputValidation** (advanced) | Whether to validate the answer of the model against the JSON Schema of outputClass, or else entityClass, with a Spring AI StructuredOutputValidationAdvisor. While the answer is not valid, the advisor sends the request again with the validation errors added to the user message, up to structuredOutputValidationMaxAttempts times; after the last attempt, the last answer is used as it is. Needs the outputClass or entityClass option, and only applies when the component builds the ChatClient from chatModel. | false | boolean |
| **structuredOutputValidationMaxAttempts** (advanced) | The number of times that the StructuredOutputValidationAdvisor of structuredOutputValidation sends the request again, after the first one, when the answer is not valid. 0 means no retry; a negative value fails. | 3 | int |
| **systemMetadata** (advanced) | Metadata (Spring AI Message metadata) to set on the system message of the systemMessage option and of the CamelSpringAiChatSystemMessage header. The CamelSpringAiChatSystemMetadata header replaces it for the system message of the CamelSpringAiChatSystemMessage header. |  | Map |
| **temperature** (advanced) | The sampling temperature of the model: a higher value gives more random answers, a lower one more focused answers. The range depends on the model. Not set, the default of the model applies. The CamelSpringAiChatTemperature header overrides it. |  | Double |
| **toolCallbacks** (advanced) | **Autowired** Spring AI ToolCallbacks to offer to the model as tools, next to the ai-tool routes of tags; a route tool with the same name takes precedence. For the @Tool methods of a bean, use List.of(MethodToolCallbackProvider.builder().toolObjects(bean).build().getToolCallbacks()). |  | List |
| **toolContext** (advanced) | Values for the Spring AI ToolContext that a tool receives when the model calls it, such as a @Tool method with a ToolContext parameter. The entries of the CamelSpringAiChatToolContext header are added to them and take precedence. |  | Map |
| **topKSampling** (advanced) | The number of most likely tokens that the model picks the next token from (top-k sampling). Not every model supports it. Not set, the default of the model applies. The CamelSpringAiChatTopK header overrides it. Not to be confused with topK, which is for retrieval. |  | Integer |
| **topP** (advanced) | The probability mass, from 0 to 1, of nucleus sampling (top-p): the model picks the next token only from the most likely tokens whose probabilities add up to this value. Not set, the default of the model applies. The CamelSpringAiChatTopP header overrides it. |  | Double |
| **userMetadata** (advanced) | Metadata (Spring AI Message metadata) to set on the user message that CHAT\_SINGLE\_MESSAGE builds from a text or media body. The CamelSpringAiChatUserMetadata header replaces it. |  | Map |
| **ragTemplate** (rag) | The template that adds the documents of the CamelSpringAiChatAugmentedData header to the user message: {context} stands for the texts of the documents, separated by a blank line, and {question} for the text of the user message. Only for CHAT\_SINGLE\_MESSAGE with a text body. vectorStore does not use it. | Context:\\n{context}\\n\\nQuestion: {question} | String |
| **similarityThreshold** (rag) | The minimum similarity score, from 0 to 1, of the documents that the QuestionAnswerAdvisor of vectorStore retrieves. 0 accepts every document. | 0.7 | double |
| **topK** (rag) | The number of documents that the QuestionAnswerAdvisor of vectorStore retrieves, and the number of past messages that the VectorStoreChatMemoryAdvisor of chatMemoryVectorStore retrieves. It must be 0 or more, and more than 0 with chatMemoryVectorStore. | 5 | int |
| **vectorStore** (rag) | **Autowired** Spring AI VectorStore for retrieval augmented generation (RAG). The component adds a QuestionAnswerAdvisor, which searches the vector store with the text of the user message (topK, similarityThreshold) and adds the documents it finds to the user message. Only applies when the component builds the ChatClient from chatModel. |  | VectorStore |
| **safeguardFailureResponse** (security) | The answer that the SafeGuardAdvisor gives when the prompt contains one of safeguardSensitiveWords. Not set, Spring AI’s default answer applies: I’m unable to respond to that due to sensitive content. Could we rephrase or discuss something else?. |  | String |
| **safeguardSensitiveWords** (security) | Comma-separated words that block a request. The component adds a Spring AI SafeGuardAdvisor, which looks for each word in the text of all messages of the prompt (not case-sensitive, also inside other words) and, on a match, answers with safeguardFailureResponse without calling the model. It does not check the answer of the model. Only applies when the component builds the ChatClient from chatModel. |  | String |
| **safeguardOrder** (security (advanced)) | The order of the SafeGuardAdvisor among the advisors: an advisor with a lower order runs first. Not set, Spring AI’s default 0 applies. |  | Integer |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.spring-ai-chat.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **chatModel** (advanced) | The Spring AI ChatModel for every endpoint of this component that does not set the chatModel option. |  | ChatModel |

## Message Headers

The Spring AI Chat component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSpringAiChatResponse** (producer) Constant: [`CHAT_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#CHAT_RESPONSE) | The answer of the model as text. With outputFormat or structuredOutputConverter, the body is the converted object and this header the text; with entityClass, it is not set. |  | String |
| **CamelSpringAiInputTokenCount** (producer) Constant: [`INPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#INPUT_TOKEN_COUNT) | The number of input tokens used. |  | Integer |
| **CamelSpringAiOutputTokenCount** (producer) Constant: [`OUTPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#OUTPUT_TOKEN_COUNT) | The number of output tokens used. |  | Integer |
| **CamelSpringAiTotalTokenCount** (producer) Constant: [`TOTAL_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TOTAL_TOKEN_COUNT) | The total number of tokens used. |  | Integer |
| **CamelSpringAiChatPromptTemplate** (producer) Constant: [`PROMPT_TEMPLATE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#PROMPT_TEMPLATE) | The Spring AI PromptTemplate of CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT, with {name} placeholders that the Map in the body fills in. Required for that operation. |  | String |
| **CamelSpringAiChatAugmentedData** (producer) Constant: [`AUGMENTED_DATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#AUGMENTED_DATA) | Documents to add to the user message as context (RAG), with ragTemplate. Only for CHAT\_SINGLE\_MESSAGE with a text body. |  | List |
| **CamelSpringAiChatSystemMessage** (producer) Constant: [`SYSTEM_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#SYSTEM_MESSAGE) | The system message of this request. It replaces the systemMessage option. |  | String |
| **CamelSpringAiChatTemperature** (producer) Constant: [`TEMPERATURE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TEMPERATURE) | The sampling temperature of the model for this request. It overrides the temperature option. |  | Double |
| **CamelSpringAiChatMaxTokens** (producer) Constant: [`MAX_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#MAX_TOKENS) | The maximum number of tokens that the model generates in its answer to this request. It overrides the maxTokens option. |  | Integer |
| **CamelSpringAiChatTopP** (producer) Constant: [`TOP_P`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TOP_P) | The probability mass, from 0 to 1, of nucleus sampling (top-p) for this request. It overrides the topP option. |  | Double |
| **CamelSpringAiChatTopK** (producer) Constant: [`TOP_K`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TOP_K) | The number of most likely tokens that the model picks the next token from (top-k sampling) for this request. It overrides the topKSampling option. |  | Integer |
| **CamelSpringAiChatUserMessage** (producer) Constant: [`USER_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#USER_MESSAGE) | The text of the user message that goes with a media body. It overrides the userMessage option. |  | String |
| **CamelSpringAiChatMediaData** (producer) Constant: [`MEDIA_DATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#MEDIA_DATA) | Not used: the component reads the media from the message body. |  | byte\[\] |
| **CamelSpringAiChatMediaType** (producer) Constant: [`MEDIA_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#MEDIA_TYPE) | The media type (MIME type) of a media body, such as image/png or audio/wav. Without it, a byte\[\] body is image/png, and a file gets the media type of the CamelFileContentType header or of its file name extension. |  | String |
| **CamelSpringAiChatOutputFormat** (producer) Constant: [`OUTPUT_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#OUTPUT_FORMAT) | The output format for this request: BEAN, MAP or LIST, or a Spring AI StructuredOutputConverter. A converter takes precedence over the structuredOutputConverter option, and a format name over the outputFormat option. |  | String |
| **CamelSpringAiChatOutputClass** (producer) Constant: [`OUTPUT_CLASS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#OUTPUT_CLASS) | The Java class that the BEAN output format converts the answer to. It overrides the outputClass option. |  | Class |
| **CamelSpringAiChatStructuredOutput** (producer) Constant: [`STRUCTURED_OUTPUT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#STRUCTURED_OUTPUT) | The answer of the model converted by outputFormat or structuredOutputConverter, which is also the body. |  | Object |
| **CamelSpringAiChatSafeguardSensitiveWords** (producer) Constant: [`SAFEGUARD_SENSITIVE_WORDS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#SAFEGUARD_SENSITIVE_WORDS) | Comma-separated words that block this request, in addition to the words of the safeguardSensitiveWords option: a SafeGuardAdvisor for this request answers with the failure response, without calling the model, when the prompt contains one of them. The header cannot remove the words of the option. |  | String |
| **CamelSpringAiChatSafeguardFailureResponse** (producer) Constant: [`SAFEGUARD_FAILURE_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#SAFEGUARD_FAILURE_RESPONSE) | The answer of the SafeGuardAdvisor of this request when the prompt contains a sensitive word. It overrides the safeguardFailureResponse option. |  | String |
| **CamelSpringAiChatSafeguardOrder** (producer) Constant: [`SAFEGUARD_ORDER`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#SAFEGUARD_ORDER) | The order of the SafeGuardAdvisor of this request among the advisors. It overrides the safeguardOrder option. |  | Integer |
| **CamelSpringAiChatAdvisors** (producer) Constant: [`ADVISORS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#ADVISORS) | Spring AI Advisors to add to this request, also with a chatClient. |  | List |
| **CamelSpringAiChatEntityClass** (producer) Constant: [`ENTITY_CLASS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#ENTITY_CLASS) | The Java class to convert the answer of the model to, with ChatClient responseEntity. It overrides the entityClass option. |  | Class |
| **CamelSpringAiChatUserMetadata** (producer) Constant: [`USER_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#USER_METADATA) | Metadata to set on the user message that CHAT\_SINGLE\_MESSAGE builds from the body. It replaces the userMetadata option. |  | Map |
| **CamelSpringAiChatSystemMetadata** (producer) Constant: [`SYSTEM_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#SYSTEM_METADATA) | Metadata to set on the system message of the CamelSpringAiChatSystemMessage header. It replaces the systemMetadata option. |  | Map |
| **CamelSpringAiChatConversationId** (producer) Constant: [`CONVERSATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#CONVERSATION_ID) | The conversation ID. It selects the session (sessionService) or the conversation (chatMemory, chatMemoryVectorStore), and is passed to every memory advisor, also to those of the advisors option or of a configured chatClient. Session advisors require it. |  | String |
| **CamelSpringAiChatMaxFileSize** (producer) Constant: [`MAX_FILE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#MAX_FILE_SIZE) | The maximum size in bytes of a File, Path, WrappedFile or InputStream body that is sent as media; 0 or less means no limit. It overrides the maxFileSize option. |  | Long |
| **CamelSpringAiChatFinishReason** (producer) Constant: [`FINISH_REASON`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#FINISH_REASON) | The reason why the chat response generation stopped (e.g., STOP, LENGTH, TOOL\_CALLS). |  | String |
| **CamelSpringAiChatFinishReasonCategory** (producer) Constant: [`FINISH_REASON_CATEGORY`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#FINISH_REASON_CATEGORY) | 
The category of the finish reason, the same for every provider: COMPLETED, TRUNCATED (a token or length limit), TOOL\_CALL, FILTERED (a content filter, or a refusal of the SafeGuard advisor), OTHER or UNSPECIFIED.

Enum values:

-   COMPLETED
    
-   TRUNCATED
    
-   TOOL\_CALL
    
-   FILTERED
    
-   OTHER
    
-   UNSPECIFIED
    





 |  | String |
| **CamelSpringAiChatReasoning** (producer) Constant: [`REASONING`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#REASONING) | The reasoning of the model for its reply (thinking, thoughts or reasoning content), when the model returns it as text. |  | String |
| **CamelSpringAiChatModelName** (producer) Constant: [`MODEL_NAME`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#MODEL_NAME) | The name of the AI model used to generate the response. |  | String |
| **CamelSpringAiChatResponseId** (producer) Constant: [`RESPONSE_ID`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#RESPONSE_ID) | The unique ID of the chat response. |  | String |
| **CamelSpringAiChatResponseMetadata** (producer) Constant: [`RESPONSE_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#RESPONSE_METADATA) | The metadata of the answer as a Map, with the keys that are available: id, model, finishReason, finishReasonCategory, reasoning, usage, rateLimit and promptMetadata. |  | Map |
| **CamelSpringAiChatToolNames** (producer) Constant: [`TOOL_NAMES`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TOOL_NAMES) | Comma-separated names of the tools to offer to the model in this request. It overrides the toolNames option. |  | String |
| **CamelSpringAiChatToolContext** (producer) Constant: [`TOOL_CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#TOOL_CONTEXT) | Values for the Spring AI ToolContext that the tools receive in this request. They are added to the toolContext option and take precedence. |  | Map |
| **CamelFileContentType** (producer) Constant: [`FILE_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#FILE_CONTENT_TYPE) | The media type of a File, Path, InputStream or WrappedFile body that CHAT\_SINGLE\_MESSAGE sends as media, when the CamelSpringAiChatMediaType header is not set, as camel-file and the other file components set it. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#CONTENT_TYPE) | The media type of an InputStream body that CHAT\_SINGLE\_MESSAGE sends as media, when neither the CamelSpringAiChatMediaType nor the CamelFileContentType header is set. |  | String |
| **CamelFileName** (producer) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-chat/latest/org/apache/camel/component/springai/chat/SpringAiChatConstants.html#FILE_NAME) | The file name of an InputStream body: when no media type header is set, CHAT\_SINGLE\_MESSAGE takes the media type from its extension, and sends the stream as media when it is an image, audio, video or document. |  | String |

## Message Body

The message body at each side of the Spring AI Chat component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The prompt as text, or a UserMessage or another Spring AI Message. A byte\[\] is sent as media (image/png unless the CamelSpringAiChatMediaType header says otherwise), and a WrappedFile of a local file, or a List of them, as media files. A java.io.File, a Path or a stream is sent as media when its media type (from the headers or the file name) is an image, audio, video or document, and as its text otherwise. Media needs userMessage or the CamelSpringAiChatUserMessage header for the text, else it fails. Another body is sent as its text, and no body fails. CHAT\_SINGLE\_MESSAGE\_WITH\_PROMPT takes the variables of the template in the CamelSpringAiChatPromptTemplate header as a Map, and CHAT\_MULTIPLE\_MESSAGES a List of Message or String (a String is a UserMessage).

-   With `chatOperation=CHAT_SINGLE_MESSAGE_WITH_PROMPT`: `map`
    
-   With `chatOperation=CHAT_MULTIPLE_MESSAGES`: `list`
    





 |
| **Producer output** | `text` | The answer of the model as text, also in the CamelSpringAiChatResponse header. entityClass makes it an object of that class, and outputFormat an object of outputClass, a Map or a List of texts; the CamelSpringAiChatEntityClass and CamelSpringAiChatOutputFormat headers do the same per message.

With `entityClass` set: an object of the class it names, or null.

-   With `outputFormat=BEAN`: `pojo`, or an object of the class `outputClass` names when it is set
    
-   With `outputFormat=MAP`: `map`
    
-   With `outputFormat=LIST`: `list`
    

Not known when `structuredOutputConverter` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).