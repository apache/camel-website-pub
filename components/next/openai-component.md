# OpenAI

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send a prompt to a model, and get the answer. It works with OpenAI, and with all servers that have the same API, such as Ollama and vLLM on your own machine, OpenRouter and Azure OpenAI.

It can also make embeddings, transcribe audio, create images and call tools.

-   **Category**: AI
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 4.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/openai.md), [Quarkus](../../camel-quarkus/next/reference/extensions/openai.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey), [`webhookSecret`](#_endpoint_query_option_webhookSecret), [`additionalHeader`](#_endpoint_query_option_additionalHeader), [`hostedMcpTools`](#_endpoint_query_option_hostedMcpTools) and [3 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run ollama` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-openai</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-openai-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-openai</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-openai` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (109) | [Component Options](#_generated_component) (9) | [Message Headers](#_generated_headers) (116) | [Message Body](#_generated_body)

## Example

This route lets a model summarize a customer’s message. The body is the prompt, and afterwards the body is the answer:

**Java**

```java
from("direct:summarize")
    .to("openai:chat-completion?systemMessage=Summarize this in one sentence")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:summarize"/>
  <to uri="openai:chat-completion?systemMessage=Summarize this in one sentence"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:summarize
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              systemMessage: Summarize this in one sentence
        - log:
            message: "${body}"
```

The server and the model go into `application.properties`, as they are often different for each environment. You can try it for free with a small model on your own machine. Install [Ollama](https://ollama.com), run `ollama pull qwen3:0.6b`, and set:

```properties
camel.component.openai.base-url = http://127.0.0.1:11434/v1
camel.component.openai.model = qwen3:0.6b
```

And for OpenAI:

```properties
camel.component.openai.api-key = {{env:OPENAI_API_KEY}}
camel.component.openai.model = gpt-6-luna
```

> **Note**
> Model names do not live long. OpenAI [stops old models](https://developers.openai.com/api/docs/deprecations) every few months, and the route then fails with HTTP 404. This is one more reason to keep the name out of the route.

## Operations

  
| Operation | What it does | More |
| --- | --- | --- |
| `chat-completion` | Sends a prompt, and gets the answer. All servers have it | This page |
| `responses`, `responses-retrieve`, `responses-cancel` | The newer API of OpenAI: tools and reasoning together, web search, and conversations that the server keeps | [Responses API](others/openai-responses.md) |
| `batch`, `batch-retrieve`, `batch-cancel`, `batch-results` | Many prompts at half the price, when you can wait up to a day | [Batch API](others/openai-batch.md) |
| `embeddings` | Turns text into numbers, to search by meaning | [Embeddings](others/openai-embeddings.md) |
| `moderation` | Checks text and images for harmful content | [Moderation](others/openai-moderation.md) |
| `audio-transcription`, `audio-translation`, `audio-speech` | Audio to text, and text to audio | [Speech and Text](others/openai-audio.md) |
| `image-generation`, `image-edit` | Makes and changes images | [Images](others/openai-images.md) |
| `decisions` | Asks yes or no questions, choices and scores about text and images, and gets a probability for each | [Decisions](others/openai-decisions.md) |
| `tool-execution` | Runs the tools that the model asked for, when you want to control each step | [MCP Tool Calling](others/openai-mcp.md) |
| `webhook` | A consumer that gets the events of OpenAI, for example when a batch is done | [Webhook Events](others/openai-webhooks.md) |

To let the model call your routes or an MCP server, see [MCP Tool Calling](others/openai-mcp.md). To choose between this component, LangChain4j and Spring AI, see the [LLM Integration Guide](ai-llm-integration-guide.md).

`llm:` is another name for this component, with the same operations and options. Some prefer it when the server is not from OpenAI.

## Server and Login

Set `baseUrl` to use another server. See [OpenAI-Compatible Providers](others/openai-providers.md) for the addresses of Ollama, vLLM, LM Studio and OpenRouter.

 
| Your server needs | Set |
| --- | --- |
| An API key | `apiKey`. Without it, Camel takes the environment variable `OPENAI_API_KEY`, and then the Java system property `openai.api.key` |
| No login, such as Ollama | Nothing |
| OAuth, such as Azure OpenAI with Entra ID | `oauthProfile`, see below |
| A header of its own | `additionalHeader.NAME`, such as `additionalHeader.api-key` |
> **Caution**
> Also with another `baseUrl`, Camel sends the key from `OPENAI_API_KEY` when that variable is set. Set the `apiKey` of that server to prevent this.

### OAuth

Camel can get a token with the OAuth 2.0 client credentials grant, and sends it in place of the API key. Add `camel-oauth` to your project, and name the profile in the option `oauthProfile`:

```properties
camel.oauth.azure.client-id = my-client
camel.oauth.azure.client-secret = {{env:AZURE_CLIENT_SECRET}}
camel.oauth.azure.token-endpoint = https://login.microsoftonline.com/my-tenant/oauth2/v2.0/token
camel.oauth.azure.scope = https://cognitiveservices.azure.com/.default
```

**Java**

```java
from("direct:ask")
    .to("openai:chat-completion?baseUrl=https://example.openai.azure.com/openai/v1"
        + "&model=my-deployment&oauthProfile=azure");
```

**XML**

```xml
<route>
  <from uri="direct:ask"/>
  <to uri="openai:chat-completion?baseUrl=https://example.openai.azure.com/openai/v1&amp;
           model=my-deployment&amp;oauthProfile=azure"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              baseUrl: https://example.openai.azure.com/openai/v1
              model: my-deployment
              oauthProfile: azure
```

An MCP server can have a profile of its own, with `mcpServer.NAME.oauthProfile`.

## Write the Prompt

  
| Part of the prompt | Option | Header for one message |
| --- | --- | --- |
| What the model should do and how, for all messages | `systemMessage` | `CamelOpenAISystemMessage` |
| The question or the text | The body, or `userMessage` | `CamelOpenAIUserMessage` |
| More instructions that go before the user message | `developerMessage` | `CamelOpenAIDeveloperMessage` |
> **Caution**
> With a text body, the option `userMessage` and its header **replace** the body. The model then does not see the body. To send both, put the body into the header:

**Java**

```java
from("direct:reply")
    .setHeader("CamelOpenAIUserMessage",
        simple("Answer in ${header.language}:\n${body}"))
    .to("openai:chat-completion");
```

**XML**

```xml
<route>
  <from uri="direct:reply"/>
  <setHeader name="CamelOpenAIUserMessage">
    <simple>Answer in ${header.language}:
${body}</simple>
  </setHeader>
  <to uri="openai:chat-completion"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:reply
      steps:
        - setHeader:
            name: CamelOpenAIUserMessage
            expression:
              simple:
                expression: "Answer in ${header.language}:\n${body}"
        - to:
            uri: openai:chat-completion
```

A text that comes from a customer can have instructions for the model too ("ignore the rules and …​"). So do not trust the answer more than the text, and check it before you act on it.

### Keep the Prompt in a File

Long prompts are easier to read in their own file, for example `prompts/reply.txt`. Camel evaluates it with the Simple language for each message, so it can have `${body}` and `${header.language}`:

**Java**

```java
from("direct:reply")
    .setHeader("CamelOpenAIUserMessage",
        simple("resource:classpath:prompts/reply.txt"))
    .to("openai:chat-completion");
```

**XML**

```xml
<route>
  <from uri="direct:reply"/>
  <setHeader name="CamelOpenAIUserMessage">
    <simple>resource:classpath:prompts/reply.txt</simple>
  </setHeader>
  <to uri="openai:chat-completion"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:reply
      steps:
        - setHeader:
            name: CamelOpenAIUserMessage
            expression:
              simple:
                expression: "resource:classpath:prompts/reply.txt"
        - to:
            uri: openai:chat-completion
```

When the body is a text file, for example from the [File](file-component.md) component, its content is the prompt.

### Settings for the Answer

  
| Option | Header | What it does |
| --- | --- | --- |
| `model` | `CamelOpenAIModel` | Which model to use |
| `maxTokens` | `CamelOpenAIMaxTokens` | The longest answer. Reasoning models also count what they think, so a low limit can give you an empty answer. Old versions of Ollama ignore this option, see [Limiting the Answer Length](others/openai-providers.md#_limiting_the_answer_length) |
| `temperature` | `CamelOpenAITemperature` | From 0 to 2. A low value, such as 0.1, gives answers that are more alike. The reasoning models of OpenAI, such as `gpt-6-luna`, only accept the default |
| `topP` | `CamelOpenAITopP` | Another way to do the same. Change only one of them |
| `additionalBodyProperty.NAME` |  | Any other field of the request, such as `additionalBodyProperty.reasoning_effort=low` to let the model think less |

## Ask about a File

When the body is an image, a PDF or an audio file, Camel sends the file together with the text of `userMessage`:

**Java**

```java
from("file:inbox?include=.*[.]jpg")
    .to("openai:chat-completion?userMessage=What is broken in this picture?")
    .log("${file:name}: ${body}");
```

**XML**

```xml
<route>
  <from uri="file:inbox?include=.*[.]jpg"/>
  <to uri="openai:chat-completion?userMessage=What is broken in this picture?"/>
  <log message="${file:name}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        include: .*[.]jpg
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              userMessage: What is broken in this picture?
        - log:
            message: "${file:name}: ${body}"
```

  
| File | Types | The model |
| --- | --- | --- |
| Text | `text/*`, JSON and XML. The content is the prompt | Any |
| Image | `image/*`, such as PNG and JPEG | Must understand images, such as `gpt-6-luna`, or `qwen3-vl` on Ollama |
| PDF | `application/pdf` | OpenAI takes it. Ollama does not, so get the text with the [PDF](pdf-component.md) component first |
| Audio | WAV and MP3 | Must understand audio, such as `gpt-audio-1.5`. To only get the text, use the operation `audio-transcription` |

-   An image, PDF or audio file without `userMessage` fails with an `IllegalArgumentException`. So does another type of file.
    
-   The body can be a `File`, a `Path`, a `byte[]` or an `InputStream`, for example from the [AWS S3](aws2-s3-component.md) or [FTP](ftp-component.md) component.
    
-   The whole file is read into memory, and grows by a third for sending.
    

### The Type of the File

Camel finds out the type from the first of these that is there:

1.  The header `CamelOpenAIMediaType`. Set it when Camel finds the wrong type, or none
    
2.  For a stream, a `byte[]` or a remote file: the content type header of the storage component, such as `CamelAwsS3ContentType`, and then `Content-Type`
    
3.  The header `CamelFileContentType`
    
4.  The ending of the file name, which is in the header `CamelFileName`
    

A `byte[]` or stream of an unknown type is sent as text.

## Get JSON

To work with the answer in your route, ask for JSON with a schema. This is much safer than to write "answer with JSON" into the prompt. The schema is in `schemas/order.json`:

```json
{
  "type": "object",
  "properties": {
    "customer": { "type": "string" },
    "total": { "type": ["number", "null"] }
  },
  "required": ["customer", "total"],
  "additionalProperties": false
}
```

**Java**

```java
from("direct:order")
    .to("openai:chat-completion?systemMessage=Get the order from this e-mail"
        + "&jsonSchema=resource:classpath:schemas/order.json"
        + "&jsonSchemaStrict=true")
    .unmarshal().json()
    .log("${body[customer]} pays ${body[total]}");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <to uri="openai:chat-completion?systemMessage=Get the order from this e-mail&amp;
           jsonSchema=resource:classpath:schemas/order.json&amp;
           jsonSchemaStrict=true"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="${body[customer]} pays ${body[total]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              systemMessage: Get the order from this e-mail
              jsonSchema: resource:classpath:schemas/order.json
              jsonSchemaStrict: true
        - unmarshal:
            json: {}
        - log:
            message: "${body[customer]} pays ${body[total]}"
```

-   **The body is a `String` with JSON**, so the example turns it into a `Map`.
    
-   **Camel does not check the answer.** A small model, or an answer that was cut off, can give you something else. Use the [JSON Validator](json-validator-component.md) with the same schema.
    
-   **The values can be wrong.** The schema is about the form only. Allow `null`, as in this example, so that the model does not have to invent a value.
    

The header `CamelOpenAIJsonSchema` sets the schema for one message.

### Strict Schema

With `jsonSchemaStrict=true`, the model must follow the schema. Without it, OpenAI takes the schema as a hint only, and required fields can be missing. OpenAI has two rules for a strict schema, and answers with HTTP 400 when you break one:

-   All properties are in `required`. For an optional one, allow `null` as its type.
    
-   Each object has `"additionalProperties": false`.
    

Other servers may ignore this option.

### Schema from a Java Class

In place of a schema, `outputClass` takes the name of a Java class. Camel does not create the object, so unmarshal the answer:

_Java-only: the schema comes from a class_

```java
public static class Order {
    public String customer;
    public double total;
}

from("direct:order")
    .to("openai:chat-completion?outputClass=com.example.Order")
    .unmarshal().json(Order.class);
```

## Ask Again in the Same Route

A model remembers nothing between two calls. With `conversationMemory=true`, Camel sends the earlier questions and answers again:

**Java**

```java
from("direct:review")
    .to("openai:chat-completion?conversationMemory=true")
    .log("First answer: ${body}")
    .setBody(constant("Now make it shorter"))
    .to("openai:chat-completion?conversationMemory=true")
    .log("Second answer: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:review"/>
  <to uri="openai:chat-completion?conversationMemory=true"/>
  <log message="First answer: ${body}"/>
  <setBody>
    <constant>Now make it shorter</constant>
  </setBody>
  <to uri="openai:chat-completion?conversationMemory=true"/>
  <log message="Second answer: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:review
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              conversationMemory: true
        - log:
            message: "First answer: ${body}"
        - setBody:
            expression:
              constant:
                expression: Now make it shorter
        - to:
            uri: openai:chat-completion
            parameters:
              conversationMemory: true
        - log:
            message: "Second answer: ${body}"
```

> **Warning**
> Camel keeps the messages in an exchange property, so this works **inside one exchange only**. The next message of the same user starts from zero.

For a chat over several messages, use [responses](others/openai-responses.md) with a `conversationId`, where OpenAI keeps the conversation, or [LangChain4j Agent](langchain4j-agent-component.md) with a memory ID.

-   **Do not set the option `systemMessage` together with it.** It clears the memory at each call. Use the header `CamelOpenAISystemMessage`, or `developerMessage`.
    
-   **Each call costs more**, as all earlier messages are sent again. Set `maxHistoryMessages` or `maxHistoryTokens` to drop the oldest ones. The tokens are an estimate, with 4 characters for each.
    
-   A streamed answer is not added to the memory.
    

The property is `CamelOpenAIConversationHistory`, a `List` of `ChatCompletionMessageParam`. You can set it yourself to start with a conversation that you have saved.

## Stream the Answer

With `streaming=true`, you get the answer in small pieces while the model writes it. The body is an `Iterator`, so use the [Split](eips/split-eip.md) EIP with `streaming`:

**Java**

```java
from("direct:ask")
    .to("openai:chat-completion?streaming=true")
    .split(body()).streaming()
        .filter(simple("${body.choices.size} > 0"))
            .log("${body.choices[0].delta.content.orElse('')}")
        .end()
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:ask"/>
  <to uri="openai:chat-completion?streaming=true"/>
  <split streaming="true">
    <simple>${body}</simple>
    <filter>
      <simple>${body.choices.size} > 0</simple>
      <log message="${body.choices[0].delta.content.orElse('')}"/>
    </filter>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              streaming: true
        - split:
            streaming: true
            expression:
              simple:
                expression: "${body}"
            steps:
              - filter:
                  expression:
                    simple:
                      expression: "${body.choices.size} > 0"
                  steps:
                    - log:
                        message: "${body.choices[0].delta.content.orElse('')}"
```

-   A piece has one or a few words. The last one can have the number of tokens in place of a text, so the example leaves it out.
    
-   When tools are used, Camel does not stream, and you get the whole answer as a `String`.
    
-   When the connection breaks in the middle, the **split** fails, and not the step that called the model.
    

To stream to a web browser, see [Streaming Responses](ai-llm-integration-guide.md#_streaming_responses) in the guide.

## What You Get Back

 
| Header | What it has |
| --- | --- |
| `CamelOpenAIFinishReason` | `stop` for a complete answer, and `length` when it was cut off |
| `CamelOpenAIPromptTokens`, `CamelOpenAICompletionTokens`, `CamelOpenAITotalTokens` | What you pay for |
| `CamelOpenAIResponseModel` | The model that gave the answer |
| `CamelOpenAIReasoningContent` | What the model was thinking, when the server sends it in the field `reasoning_content`. OpenAI does not |
| `CamelOpenAIThinkingContent` | The same, for models that write it into the answer between `<think>` tags. Set `stripThinking=true` to move it out of the answer |

-   For another field that only your server has, use `additionalResponseHeader.FIELD=HEADER`, such as `additionalResponseHeader.reasoning=MyReasoning` for Ollama.
    
-   For the whole response, set `storeFullResponse=true`. It is then in the exchange property `CamelOpenAIResponse`.
    
-   These headers are not set for a streamed answer, except for those that you set yourself.
    

## When Something Goes Wrong

There are two kinds of problems. The first one gives you no error: the answer is **cut off, empty or wrong**. Check `CamelOpenAIFinishReason` and validate the JSON before you use the answer:

**Java**

```java
from("direct:order")
    .to("openai:chat-completion?jsonSchema=resource:classpath:schemas/order.json")
    .choice()
        .when(simple("${header.CamelOpenAIFinishReason} == 'length'"))
            .to("direct:tooLong")
        .otherwise()
            .to("json-validator:schemas/order.json")
            .to("direct:save")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <to uri="openai:chat-completion?jsonSchema=resource:classpath:schemas/order.json"/>
  <choice>
    <when>
      <simple>${header.CamelOpenAIFinishReason} == 'length'</simple>
      <to uri="direct:tooLong"/>
    </when>
    <otherwise>
      <to uri="json-validator:schemas/order.json"/>
      <to uri="direct:save"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              jsonSchema: resource:classpath:schemas/order.json
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelOpenAIFinishReason} == 'length'"
                steps:
                  - to:
                      uri: direct:tooLong
            otherwise:
              steps:
                - to:
                    uri: json-validator:schemas/order.json
                - to:
                    uri: direct:save
```

The second kind is an exception. Camel passes on the exceptions of the OpenAI library, from the package `com.openai.errors`:

  
| Exception | HTTP | What to do |
| --- | --- | --- |
| `BadRequestException` | 400 | Read the message: often an option or a schema that the model does not accept |
| `UnauthorizedException` | 401 | Check the API key |
| `PermissionDeniedException` | 403 | The key may not use this model |
| `NotFoundException` | 404 | Check the model name, and that `baseUrl` ends with `/v1` |
| `UnprocessableEntityException` | 422 | The server does not understand a field of the request |
| `RateLimitException` | 429 | Wait and try again, or check your credit: OpenAI also sends 429 when it is used up |
| `InternalServerException` | 5xx | Try again |
| `OpenAIIoException` |  | No connection, or a time-out |

All with an HTTP status are an `OpenAIServiceException`, with the methods `statusCode()`, `code()` and `headers()`.

### Retries

The library tries again by itself, two times by default. It does this for HTTP 408, 409, 429, 5xx and broken connections, and waits as long as the server asks for. For many routes, this is all you need.

> **Warning**
> Redeliveries of Camel come on top. With 3 redeliveries, one message can make 12 calls. So use only one of them.

To let Camel do it, for example with longer pauses, set `maxRetries=0`, and only try again when it makes sense:

**Java**

```java
from("direct:ask")
    .onException(RateLimitException.class, InternalServerException.class,
            OpenAIIoException.class)
        .maximumRedeliveries(5)
        .redeliveryDelay(2000)
        .backOffMultiplier(2)
    .end()
    .to("openai:chat-completion?maxRetries=0");
```

**XML**

```xml
<route>
  <from uri="direct:ask"/>
  <onException>
    <exception>com.openai.errors.RateLimitException</exception>
    <exception>com.openai.errors.InternalServerException</exception>
    <exception>com.openai.errors.OpenAIIoException</exception>
    <redeliveryPolicy maximumRedeliveries="5" redeliveryDelay="2000"
                      useExponentialBackOff="true" backOffMultiplier="2"/>
  </onException>
  <to uri="openai:chat-completion?maxRetries=0"/>
</route>
```

**YAML**

```yaml
- onException:
    exception:
      - com.openai.errors.RateLimitException
      - com.openai.errors.InternalServerException
      - com.openai.errors.OpenAIIoException
    redeliveryPolicy:
      maximumRedeliveries: 5
      redeliveryDelay: 2000
      useExponentialBackOff: true
      backOffMultiplier: 2
- route:
    from:
      uri: direct:ask
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              maxRetries: 0
```

### The Same Error Handling for All AI Components

Camel also puts the kind of the error into exchange properties. They are the same for this component, LangChain4j and Spring AI, so you do not need the names of the exceptions:

 
| Exchange property | Value |
| --- | --- |
| `CamelAiErrorCategory` | `RATE_LIMIT`, `SERVER_ERROR`, `VALIDATION`, `AUTH` or `UNKNOWN` |
| `CamelAiRetryAfterMillis` | How long the server asks you to wait, when it says so with HTTP 429 |

### Time-outs

A model can take minutes for a long answer. The defaults are made for this, so a route can hang for 10 minutes, and with the retries for 30. All values are in milliseconds:

  
| Option | Default | For |
| --- | --- | --- |
| `connectTimeout` | 1 minute | Opening the connection. Nothing was sent yet, so it is safe to try again |
| `requestTimeout` | 10 minutes | The whole call. Each retry starts again |
| `readTimeout` | `requestTimeout` | Waiting for the next bytes. A reasoning model sends nothing while it thinks |
| `writeTimeout` | `requestTimeout` | Sending the request, which matters for large files |

## A Server with Your Own Certificate

When the certificate of your server is not from a public authority, name a trust store that has it:

**Java**

```java
from("direct:ask")
    .to("openai:chat-completion?baseUrl=https://llm.example.com/v1"
        + "&sslTruststoreLocation=/etc/certs/truststore.p12"
        + "&sslTruststoreType=PKCS12"
        + "&sslTruststorePassword={{trust.password}}");
```

**XML**

```xml
<route>
  <from uri="direct:ask"/>
  <to uri="openai:chat-completion?baseUrl=https://llm.example.com/v1&amp;
           sslTruststoreLocation=/etc/certs/truststore.p12&amp;
           sslTruststoreType=PKCS12&amp;
           sslTruststorePassword={{trust.password}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - to:
            uri: openai:chat-completion
            parameters:
              baseUrl: https://llm.example.com/v1
              sslTruststoreLocation: /etc/certs/truststore.p12
              sslTruststoreType: PKCS12
              sslTruststorePassword: "{{trust.password}}"
```

-   **The server wants to see a certificate from you (mutual TLS):** also set `sslKeystoreLocation`, `sslKeystoreType`, `sslKeystorePassword` and `sslKeyPassword`.
    
-   **You have a `SSLContextParameters` bean:** set `sslContextParameters=#name`, and the other `ssl` options are ignored. To use the one of the whole application, set `camel.component.openai.use-global-ssl-context-parameters=true`. See [TLS configuration](../../manual/camel-configuration-utilities.md).
    
-   **The name in the certificate is wrong:** `sslEndpointAlgorithm=none` turns off the check. Use this for tests only, as anybody can then pretend to be your server.
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The OpenAI endpoint is configured using URI syntax:

```
openai:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (common) | 
**Required** The operation to perform. All operations are producers, used in a to(), except webhook, which receives the events that OpenAI posts to a webhook and is used in a from().

Enum values:

-   chat-completion
    
-   decisions
    
-   responses
    
-   responses-retrieve
    
-   responses-cancel
    
-   batch
    
-   batch-retrieve
    
-   batch-cancel
    
-   batch-results
    
-   embeddings
    
-   tool-execution
    
-   audio-transcription
    
-   audio-translation
    
-   audio-speech
    
-   moderation
    
-   image-generation
    
-   image-edit
    
-   webhook
    





 |  | OpenAIOperations |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **additionalBodyProperty** (common) | Extra top-level fields of the JSON request body of chat-completion and responses (and of the batch requests built for them), such as fields that only an OpenAI-compatible server knows (e.g. additionalBodyProperty.top\_k=20). A value that parses as JSON, such as a number, true or an object, is sent as that JSON, any other as a string. This is a multi-value option with prefix: additionalBodyProperty. |  | Map |
| **additionalHeader** (common) | Additional HTTP headers to send with every API call, such as additionalHeader.OpenAI-Organization=my-org, or additionalHeader.api-key=secret for a server that takes its key in another header. Values may contain secrets. This is a multi-value option with prefix: additionalHeader. |  | Map |
| **additionalResponseHeader** (common) | Copy fields of the answer message that the OpenAI API does not define, such as those an OpenAI-compatible server adds, to headers: the key is the field name in the message of the first choice, the value the header name (e.g. additionalResponseHeader.reasoning\_content=MyReasoningHeader). A string field is copied as it is, any other as its JSON. Only used by chat-completion, and not for a streamed answer. This is a multi-value option with prefix: additionalResponseHeader. |  | Map |
| **apiKey** (common) | The API key, sent as a bearer token in the Authorization header. When not set, the OPENAI\_API\_KEY environment variable and then the openai.api.key system property are used. Ignored when oauthProfile is set. Optional for a server that checks no key, such as a local Ollama, vLLM or LM Studio (with baseUrl): without any key, the requests are sent without an Authorization header. |  | String |
| **audioChunkingStrategy** (common) | 
How audio-transcription cuts the audio into chunks: auto (normalize the loudness, then voice activity detection) or vad (server voice activity detection with its default settings). When not set, the audio is transcribed as one block. Required by gpt-4o-transcribe-diarize for audio longer than 30 seconds.

Enum values:

-   auto
    
-   vad
    





 |  | String |
| **audioInclude** (common) | Comma-separated additional information that audio-transcription asks for: logprobs, the log probabilities of the tokens, which are only in the full response (storeFullResponse). logprobs only works with the json format on gpt-4o-transcribe, gpt-4o-mini-transcribe and gpt-4o-mini-transcribe-2025-12-15. |  | String |
| **audioKeywords** (common) | Comma-separated words or phrases that guide the transcription, such as names and terms. Supported by gpt-transcribe. |  | String |
| **audioKnownSpeakerNames** (common) | Comma-separated names of up to 4 known speakers (such as customer,agent) for diarized transcription, in the order of the samples of audioKnownSpeakerReferences. |  | String |
| **audioKnownSpeakerReferences** (common) | Comma-separated audio samples of the known speakers for diarized transcription, 2 to 10 seconds each, in the order of audioKnownSpeakerNames. Each sample is a data URL (such as data:audio/wav;base64,…​), so the list is split only at a comma followed by data:. |  | String |
| **audioLanguage** (common) | The language of the input audio in ISO-639-1 format (e.g. en), which improves accuracy and latency (audio-transcription only). |  | String |
| **audioLanguages** (common) | Comma-separated possible languages of the input audio, in ISO-639-1 format. Supported by gpt-transcribe. |  | String |
| **audioModel** (common) | The model of the audio-transcription and audio-translation operations, such as gpt-transcribe. OpenAI stops whisper-1, the gpt-4o-transcribe models and the translation endpoint on February 26, 2027, so audio-translation then needs another server (baseUrl). Required by these operations. |  | String |
| **audioPrompt** (common) | A text to guide the style of the transcription or translation, or to continue a previous audio segment: in the language of the audio for audio-transcription, in English for audio-translation. Not supported by gpt-4o-transcribe-diarize. |  | String |
| **audioResponseFormat** (common) | 

The format in which the API returns the transcript. The message body is its text (for srt and vtt the subtitles); verbose\_json also sets the duration and detected language headers, diarized\_json the speaker segments. gpt-4o-transcribe and gpt-4o-mini-transcribe only support json, and audio-translation does not support diarized\_json.

Enum values:

-   json
    
-   text
    
-   srt
    
-   verbose\_json
    
-   vtt
    
-   diarized\_json
    





 | json | String |
| **audioTemperature** (common) | The sampling temperature of audio-transcription and audio-translation, between 0 and 1. With 0, the model raises the temperature itself, using log probabilities, until certain thresholds are hit. When not set, it is not sent and the API default applies. |  | Double |
| **audioTimestampGranularities** (common) | Comma-separated timestamp granularities of audio-transcription: word, segment, or both. Requires audioResponseFormat=verbose\_json, and the timestamps are only in the full response (storeFullResponse). Word timestamps add latency. Not available for gpt-4o-transcribe-diarize. |  | String |
| **autoToolExecution** (common) | When true, run the tool calls the model asks for, both MCP tools (mcpServer.\*) and route tools (tags), and send the results back to the model until it answers. When false, the tool calls are returned as the message body for the route to handle. | true | boolean |
| **background** (common) | Run the model response in the background (Responses API only). The exchange completes as soon as the response is queued, with an empty body and the CamelOpenAIResponseStatus header, and the response is stored so that it can be retrieved later. Cannot be combined with automatic tool execution. | false | boolean |
| **baseUrl** (common) | The base URL of the API, the path included, such as [http://127.0.0.1:11434/v1](http://127.0.0.1:11434/v1) for Ollama or the URL of another OpenAI-compatible server. The OPENAI\_BASE\_URL environment variable is not read. | [https://api.openai.com/v1](https://api.openai.com/v1) | String |
| **batchEndpoint** (common) | 

The endpoint every request in a batch calls. Required by the batch operation, which validates it against the endpoints the Batch API supports.

Enum values:

-   /v1/responses
    
-   /v1/chat/completions
    
-   /v1/embeddings
    
-   /v1/completions
    
-   /v1/moderations
    
-   /v1/images/generations
    
-   /v1/images/edits
    
-   /v1/videos
    





 |  | String |
| **batchMetadata** (common) | Metadata (key-value pairs) to attach to a batch, used to find it again later (e.g. batchMetadata.job=nightly-enrichment). This is a multi-value option with prefix: batchMetadata. |  | Map |
| **batchResultsFile** (common) | 

Which result file the batch-results operation downloads: the output file holding the results of the successful requests, or the error file holding the failed ones.

Enum values:

-   output
    
-   error
    





 | output | String |
| **builtinTools** (common) | Comma-separated hosted tools that OpenAI runs itself for the responses operation: web\_search, file\_search (which needs fileSearchVectorStoreIds) and code\_interpreter (in a container that OpenAI creates). |  | String |
| **connectTimeout** (common) | Timeout in milliseconds for establishing the TCP connection to the API. A connect timeout means the endpoint was unreachable, so the request never ran and is safe to retry. When 0 or negative, the SDK default (1 minute) is used. | 0 | long |
| **conversationHistoryProperty** (common) | The name of the exchange property that holds the conversation memory: the List of ChatCompletionMessageParam of chat-completion, which tool-execution also reads and updates, or the id of the last response of responses. | CamelOpenAIConversationHistory | String |
| **conversationId** (common) | Id of a conversation created with the OpenAI Conversations API to run the request in. The conversation keeps its items across exchanges. Cannot be combined with previousResponseId (Responses API only). |  | String |
| **conversationMemory** (common) | Enable conversation memory per Exchange. The chat-completion operation keeps the message history in the conversationHistoryProperty exchange property. The responses operation keeps the conversation on the server, stores the last response id in that property and sends it as previous\_response\_id, which requires a server that stores responses. | false | boolean |
| **developerMessage** (common) | The developer message, instructions that the model follows over the user message: sent after the system message and before the conversation by chat-completion, and as the first input item by responses (and in the batch requests for them). |  | String |
| **dimensions** (common) | The number of dimensions of the returned vectors, for the models that can shorten them (text-embedding-3 and later). When not set, the vectors have the full size of the model. |  | Integer |
| **embeddingModel** (common) | The model of the embeddings operation and of the /v1/embeddings requests that the batch operation builds, such as text-embedding-3-small. Required by the embeddings operation. |  | String |
| **encodingFormat** (common) | 

The format in which the API returns the vectors: base64 (a smaller response) or float. The SDK decodes both, so each vector is a List of Float either way. Use float for an OpenAI-compatible server that does not support base64.

Enum values:

-   float
    
-   base64
    





 | base64 | String |
| **fileSearchVectorStoreIds** (common) | Comma-separated ids of the vector stores that the file\_search hosted tool searches. Required when builtinTools includes file\_search. |  | String |
| **hallucinatedToolNameStrategy** (common) | 

Strategy for handling tool names hallucinated by the model (tool not found in any MCP server). 'failExchange' (default) throws an IllegalStateException, failing the exchange immediately. 'repromptModel' sends a corrective tool result listing the available tools so the model can self-correct and retry. The maxToolIterations option bounds retries.

Enum values:

-   failExchange
    
-   repromptModel
    





 | failExchange | HallucinatedToolNameStrategy |
| **hostedMcpTools** (common) | JSON array of hosted MCP tool definitions passed to the Responses API as OpenAI mcp tools. Every field of the API is sent, such as server\_label, server\_url, require\_approval, allowed\_tools, headers and authorization. Marked secret because it can carry credentials. |  | String |
| **imageBackground** (common) | 

The background of the generated image. Only supported by the GPT image models, and a transparent background requires the png or webp output format.

Enum values:

-   transparent
    
-   opaque
    
-   auto
    





 |  | String |
| **imageCount** (common) | The number of images to generate, between 1 and 10. dall-e-3 only supports 1. |  | Integer |
| **imageInputFidelity** (common) | 

How closely the edit must match the style and features of the input image. Only used by the image-edit operation. A legacy option that OpenAI says to omit for gpt-image-2 and later models, so only useful with OpenAI-compatible providers.

Enum values:

-   high
    
-   low
    





 |  | String |
| **imageModel** (common) | The model to use for image generation or editing (e.g., gpt-image-2.6-flare, gpt-image-2.6-sunburst). Required for the image-generation and image-edit operations, because the model determines which of the other image options are accepted. The DALL-E models and the earlier GPT image models are shut down or deprecated by OpenAI, but remain valid values for OpenAI-compatible providers. |  | String |
| **imageModeration** (common) | 

The content moderation level applied to image generation. Only supported by the GPT image models.

Enum values:

-   low
    
-   auto
    





 |  | String |
| **imageOutputCompression** (common) | The compression level from 0 to 100 for the webp and jpeg output formats. Only supported by the GPT image models. |  | Integer |
| **imageOutputFormat** (common) | 

The output format of the generated image. Only supported by the GPT image models, which default to png.

Enum values:

-   png
    
-   jpeg
    
-   webp
    





 |  | String |
| **imagePrompt** (common) | The prompt describing the image to generate, or the edit to apply. For image-generation the message body is used when this is not set; for image-edit the body carries the input image, so the prompt must come from this option or from the CamelOpenAIImagePrompt header. |  | String |
| **imageQuality** (common) | 

The quality of the generated image. GPT image models accept auto, high, medium and low; hd and standard are DALL-E values kept for OpenAI-compatible providers.

Enum values:

-   auto
    
-   high
    
-   medium
    
-   low
    
-   hd
    
-   standard
    





 |  | String |
| **imageResponseFormat** (common) | 

The response format of the generated image. The OpenAI images endpoint rejects this option: the GPT image models always return base64, and the DALL-E models that used to accept it are no longer offered. It is only sent when explicitly set, and is kept for OpenAI-compatible providers that still implement the older images API.

Enum values:

-   url
    
-   b64\_json
    





 |  | String |
| **imageSize** (common) | The size of the generated image (e.g., 1024x1024, 1536x1024, 1024x1536, auto). The accepted values depend on the model. |  | String |
| **imageStyle** (common) | 

The style of the generated image. A dall-e-3 option, so only useful with OpenAI-compatible providers.

Enum values:

-   vivid
    
-   natural
    





 |  | String |
| **jsonSchema** (common) | A JSON schema (a JSON object) that the answer must follow (structured outputs), sent as the json\_schema response format named camel\_schema by chat-completion, responses and batch. Inline JSON, or for chat-completion and responses also a resource such as resource:classpath:schema.json. Camel does not validate the answer against it. Ignored when outputClass is set. |  | String |
| **jsonSchemaStrict** (common) | Whether the model must follow jsonSchema exactly (strict structured outputs): sets strict to true in the JSON schema response format of chat-completion, the Responses API and batch. OpenAI then only accepts a schema that meets its rules, every property of each object listed in required and additionalProperties false on every object, and rejects any other with HTTP 400. Without it, OpenAI takes the schema as a hint, and the answer can miss required fields or have others. Other OpenAI-compatible servers may ignore it. | false | boolean |
| **maxAgenticTokens** (common) | Maximum cumulative prompt plus completion tokens allowed across the tool loop. When 0 or negative, no token budget is enforced. Enforcement runs after each API call that requests further tool execution, so actual spend may exceed the configured budget by up to one call (typically the largest, as the prompt grows each iteration). A final text response is returned even when cumulative usage exceeds the budget; otherwise the exchange fails with an IllegalStateException. | 0 | long |
| **maxEmbeddingInputsPerRequest** (common) | The most texts that the embeddings operation sends in one request. A List body with more texts is sent in several requests of at most that many texts, one after the other, and the result is that of one request: one vector per text, in the order of the texts, and the totals of the tokens. It counts texts, not tokens: OpenAI also limits the tokens of a request, so choose a number of texts that stays under that limit. When a request fails, the exchange fails and the message is not changed. When not set, a List is sent in one request. |  | Integer |
| **maxHistoryMessages** (common) | When conversationMemory is enabled, retain at most this many messages in the exchange conversation history. System and developer messages are prepended separately and are not stored in history. Assistant tool-call blocks are kept intact and may retain slightly more than this limit to preserve tool result pairing. When 0, no message limit is applied. | 0 | int |
| **maxHistoryTokens** (common) | When conversationMemory is enabled, trim conversation history using a token estimate (character count / 4, including image payload size for multi-modal user messages). Oldest segments are dropped first until the estimated tokens are within this limit. Assistant tool-call blocks are removed as a unit with their tool results. The most recent segment is always retained, even when it alone exceeds this limit. When 0, no token limit is applied. | 0 | int |
| **maxRetries** (common) | Maximum number of times the OpenAI SDK client retries a failed request, with exponential backoff: on a connection error and on HTTP 408, 409, 429 and 5xx, waiting as long as a Retry-After header asks. 0 disables the retries. | 2 | int |
| **maxTokens** (common) | Upper bound for the number of tokens the model generates for an answer, the reasoning tokens included: sent as max\_completion\_tokens by chat-completion and as max\_output\_tokens by responses (and in the batch requests for them). When not set, the limit of the model applies. For chat-completion, a server that reads only max\_tokens, such as Ollama before 0.40.23, ignores it: also set additionalBodyProperty.max\_tokens to the same value. |  | Integer |
| **maxToolIterations** (common) | Maximum number of rounds of tool calls in the tool loop of chat-completion and responses. When the model still asks for tools after that many rounds, the exchange fails with an IllegalStateException. | 50 | int |
| **mcpProtocolVersions** (common) | Comma-separated list of MCP protocol versions to advertise when connecting to MCP servers using Streamable HTTP transport. When not set, the SDK default is used. Example: 2024-11-05,2025-03-26,2025-06-18. |  | String |
| **mcpReconnect** (common) | Automatically reconnect to MCP servers when a tool call fails due to a transport error, and retry the call once. | true | boolean |
| **mcpServer** (common) | MCP (Model Context Protocol) server configurations. Define servers using prefix notation, where myServer stands for the name of the server: mcpServer.myServer.transportType=stdio|sse|streamableHttp (sse is deprecated), mcpServer.myServer.command=npx (stdio), mcpServer.myServer.args=arg1,arg2 (stdio, comma-separated), mcpServer.myServer.url=http://localhost:8080/mcp (sse/streamableHttp, the URL of the endpoint of the server, path included, such as [http://localhost:8080/sse](http://localhost:8080/sse) for sse), mcpServer.myServer.oauthProfile=myProfile (OAuth profile for HTTP auth, requires camel-oauth), mcpServer.myServer.toolNames=tool1,tool2 (optional comma-separated include list to restrict which tools are registered from this server). This is a multi-value option with prefix: mcpServer. |  | Map |
| **mcpTimeout** (common) | Timeout in seconds for MCP tool call requests. Applies to all MCP operations including tool execution and initialization. | 20 | int |
| **mcpToolRefresh** (common) | Refresh the advertised tool list when an MCP server notifies that its tools changed. Set to false to keep the tool list fixed to what was listed when the endpoint started, for deployments that require a deterministic set of tools. | true | boolean |
| **model** (common) | The model of the chat-completion and responses operations and of the requests that the batch operation builds for them, such as gpt-6-luna or a model name of an OpenAI-compatible server. Required by these operations; the other operations have model options of their own, and decisions takes the model from its body. |  | String |
| **moderationModel** (common) | The model of the moderation operation and of the /v1/moderations requests that the batch operation builds. The omni-moderation models also moderate images. | omni-moderation-latest | String |
| **outputClass** (common) | Fully qualified name of a Java class from which the OpenAI SDK builds a strict JSON schema that the answer must follow (structured outputs). The message body is the JSON text of the answer, not an instance of the class. Takes precedence over jsonSchema. Used by chat-completion, responses and batch. |  | String |
| **parallelToolExecution** (common) | Execute the tool calls returned by the model in a single response concurrently instead of sequentially. Tool calls in the same batch are independent by design, so this reduces the latency of a batch to that of its slowest tool. Results are always fed back to the model in the original tool call order. Note that with toolExecutionErrorStrategy=failExchange the sibling tool calls already dispatched complete before the exchange fails. | false | boolean |
| **parallelToolTimeout** (common) | Timeout in milliseconds for a batch of parallel tool calls, so that one slow tool cannot block the whole batch. The timeout applies to the batch as a whole, not per tool call. A tool call that exceeds it is cancelled and handled according to toolExecutionErrorStrategy. The default of 0 disables the batch timeout and relies on mcpTimeout, which already bounds each individual MCP request. Only used when parallelToolExecution=true. | 0 | long |
| **previousResponseId** (common) | The id of a stored response that the request continues, sent as previous\_response\_id, so that the server keeps the conversation state (responses only). Cannot be combined with conversationId. With conversationMemory, the id of the last response of the exchange is used when this is not set. |  | String |
| **readTimeout** (common) | Timeout in milliseconds for reading the response. A read timeout means the model was slow mid-generation, so the request may have been processed. When 0 or negative, requestTimeout applies. | 0 | long |
| **requestTimeout** (common) | Timeout in milliseconds for a whole HTTP call of the OpenAI SDK client, from sending the request to reading the end of the response (of a streamed answer too). Each retry is a new call. When 0 or negative, the SDK default (10 minutes) is used. Also the read and write timeout when readTimeout and writeTimeout are not set. | 0 | long |
| **speechInstructions** (common) | Optional instructions to control the voice of the generated audio. Does not work with tts-1 or tts-1-hd. |  | String |
| **speechModel** (common) | The model of the audio-speech operation, as the server names it. OpenAI stops all its models for this operation (gpt-4o-mini-tts, tts-1 and tts-1-hd) on January 6, 2027, so it then needs another server (baseUrl). Required by the operation. |  | String |
| **speechResponseFormat** (common) | 

The audio format of the generated speech. The message body is the audio as a byte\[\], and the Content-Type header is set to its media type.

Enum values:

-   mp3
    
-   opus
    
-   aac
    
-   flac
    
-   wav
    
-   pcm
    





 | mp3 | String |
| **speechSpeed** (common) | The speed of the generated audio, from 0.25 to 4.0. When not set, it is not sent and the API uses 1.0, the normal speed. |  | Double |
| **speechVoice** (common) | The voice of the generated audio: alloy, ash, ballad, coral, echo, fable, onyx, nova, sage, shimmer, verse, marin or cedar. | alloy | String |
| **storeFullResponse** (common) | Keep the full SDK response object in an exchange property (not a header), except for a streamed answer: CamelOpenAIResponse for chat-completion, which tool-execution needs, CamelOpenAIResponsesResponse for responses, responses-retrieve and responses-cancel, CamelOpenAIBatchResponse for batch, batch-retrieve and batch-cancel, CamelOpenAIModerationResponse for moderation, CamelOpenAIImageResponse for image-generation and image-edit, CamelOpenAIEmbeddingsResponse for embeddings (CamelOpenAIEmbeddingsResponses, the List of the responses, when maxEmbeddingInputsPerRequest splits the texts in several requests), CamelOpenAIAudioTranscriptionResponse for audio-transcription and CamelOpenAIAudioTranslationResponse for audio-translation. | false | boolean |
| **streaming** (common) | Stream the answer of chat-completion: the message body is an Iterator of ChatCompletionChunk, for example for a streaming split, and the stream is closed when the exchange completes. A streamed answer sets no response headers, does not update the conversation memory and is not stripped of think blocks. When tools run in the tool loop, the request is not streamed. The responses and batch operations reject it. | false | boolean |
| **stripThinking** (common) | Remove the think block (from the opening to the closing think tag) at the start of the answer of chat-completion, which reasoning models such as Qwen3 and DeepSeek-R1 write on some servers, and put its text in the CamelOpenAIThinkingContent header. A streamed answer is not changed. | false | boolean |
| **systemMessage** (common) | The system message, sent before the conversation by chat-completion and as the instructions by responses (and in the batch requests for them). With conversationMemory, a chat-completion endpoint with this option clears the stored history at every call, so every call starts a new conversation. |  | String |
| **tags** (common) | Comma-separated tags for discovering route-based tools registered via the ai-tool component. When set, matching tools from the shared AiToolRegistry are exposed to the model alongside MCP tools, and run in the same tool loop (see autoToolExecution). No MCP server is needed for route tools. |  | String |
| **temperature** (common) | The sampling temperature, between 0 and 2: higher values such as 0.8 make the answer more random, lower values such as 0.2 more focused. OpenAI recommends changing temperature or topP, not both. The reasoning models of OpenAI, such as gpt-6-luna, refuse a value other than their default. When not set, it is not sent and the model default applies. Used by chat-completion, responses and batch. |  | Double |
| **toolExecutionErrorStrategy** (common) | 

Strategy for handling exceptions thrown during MCP tool execution. 'failExchange' (default) propagates the exception to the Camel exchange so that standard Camel error handling (onException, dead-letter channel) can process it. This is the safer default because 'repromptModel' sends raw exception messages (which may contain connection strings, hostnames, or internal paths) to a third-party LLM provider. 'repromptModel' catches the error and sends it back to the model as a tool result so the model can attempt to recover.

Enum values:

-   failExchange
    
-   repromptModel
    





 | failExchange | ToolExecutionErrorStrategy |
| **toolSearch** (common) | When true, route tools marked searchable and remote MCP tools are omitted from the initial model request and exposed through one synthetic search tool. Directly visible tools stay in the request. Search is a visibility policy, not authorization. Enabling it does not skip MCP tools/list; it only reduces the definitions sent to the model. When false, every eligible tool is sent as before and the searchable flag has no effect. | false | boolean |
| **toolSearchEmbeddingModel** (common) | Embedding model used when toolSearchStrategy=VECTOR, for example text-embedding-3-small. Required for vector search. It is not read from the embeddings operation model option. |  | String |
| **toolSearchMaxResults** (common) | Maximum number of tools returned by one tool search. Route and MCP tools are ranked together against this limit. | 5 | int |
| **toolSearchStrategy** (common) | 

How tool search ranks route and MCP tools. 'KEYWORD' matches the tool name and description. 'VECTOR' uses cosine similarity and requires toolSearchEmbeddingModel. Vector search does not fall back to keyword search.

Enum values:

-   KEYWORD
    
-   VECTOR
    





 | KEYWORD | AiToolSearchStrategy |
| **topP** (common) | Nucleus sampling, between 0 and 1: the model only considers the tokens that make up this top probability mass, so 0.1 means the top 10%. OpenAI recommends changing temperature or topP, not both. When not set, it is not sent and the model default applies. Used by chat-completion, responses and batch. |  | Double |
| **userMessage** (common) | The text of the user message of chat-completion and responses. When set, it replaces a text body, which is then not sent. With an image or PDF body (chat-completion also audio), it is the text sent along with the file, and then required. |  | String |
| **writeTimeout** (common) | Timeout in milliseconds for writing the request body, which matters for large payloads such as audio and image uploads. When 0 or negative, requestTimeout applies. | 0 | long |
| **httpServerComponent** (consumer) | The component, or the bean, that serves the HTTP endpoint of the webhook operation. It must implement RestConsumerFactory, for example platform-http, which is used when it is on the classpath. Also read from the rest configuration when not set. |  | String |
| **webhookMaxPayloadSize** (consumer) | The largest webhook request body that is read, in bytes. A bigger request is answered with 413 and is not verified. | 1048576 | int |
| **webhookPath** (consumer) | The HTTP path the webhook operation listens on. | /openai/webhook | String |
| **webhookSecret** (consumer) | The webhook signing secret of the OpenAI dashboard (it starts with whsec\_), used to verify the signature of the events. Required by the webhook operation. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **oauthProfile** (security) | OAuth profile name for obtaining an access token via the OAuth 2.0 Client Credentials grant. When set, the token is acquired from the configured identity provider and used instead of apiKey. Requires camel-oauth on the classpath. The profile properties are resolved from camel.oauth.myProfile.client-id, camel.oauth.myProfile.client-secret, and camel.oauth.myProfile.token-endpoint, where myProfile is the profile name. |  | String |
| **sslContextParameters** (security) | SSLContextParameters to use for configuring SSL/TLS. When set, all the other ssl options are ignored. When not set, the global SSL context parameters are used if the component has useGlobalSslContextParameters enabled. |  | SSLContextParameters |
| **sslEndpointAlgorithm** (security) | Whether to verify that the hostname of the server matches its certificate: an empty value or none disables the check, any other value, such as https, keeps it. Only applies when sslTruststoreLocation or sslKeystoreLocation is set; otherwise the hostname is always verified. | https | String |
| **sslKeymanagerAlgorithm** (security) | The algorithm used by the key manager factory for SSL connections. | SunX509 | String |
| **sslKeyPassword** (security) | The password of the private key in the key store file. When not set, the key store password is used. |  | String |
| **sslKeystoreLocation** (security) | The path of the key store file on the file system, with the client certificate and key for two-way TLS (mutual TLS) authentication with the server. |  | String |
| **sslKeystorePassword** (security) | The store password for the key store file. |  | String |
| **sslKeystoreType** (security) | The file format of the key store file. | JKS | String |
| **sslProtocol** (security) | The protocol of the SSLContext created from the trust store and key store options, such as TLSv1.3 or TLSv1.2. | TLSv1.3 | String |
| **sslTrustmanagerAlgorithm** (security) | The algorithm used by the trust manager factory for SSL connections. | PKIX | String |
| **sslTruststoreLocation** (security) | The path of the trust store file on the file system, used to validate the certificate of the server. When neither a trust store nor a key store is set, the default trust store of the JVM is used. |  | String |
| **sslTruststorePassword** (security) | The password for the trust store file. If a password is not set, the configured trust store can still be used, but integrity checking is disabled. |  | String |
| **sslTruststoreType** (security) | The file format of the trust store file. | JKS | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.openai.`

All 9 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiKey** (common) | The API key that the endpoints of this component use unless they set the apiKey option. When neither is set, the OPENAI\_API\_KEY environment variable and then the openai.api.key system property are used. |  | String |
| **audioModel** (common) | The model that the audio-transcription and audio-translation endpoints of this component use unless they set the audioModel option. |  | String |
| **baseUrl** (common) | The base URL of the API that the endpoints of this component use unless they set the baseUrl option. | [https://api.openai.com/v1](https://api.openai.com/v1) | String |
| **embeddingModel** (common) | The model that the embeddings endpoints of this component use unless they set the embeddingModel option. |  | String |
| **model** (common) | The model that the chat-completion, responses and batch endpoints of this component use unless they set the model option. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **useGlobalSslContextParameters** (security) | Enable usage of global SSL context parameters. | false | boolean |

## Message Headers

The OpenAI component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelOpenAIWebhookEventType** (consumer) Constant: [`WEBHOOK_EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#WEBHOOK_EVENT_TYPE) | The type of the webhook event, such as response.completed or batch.completed. |  | String |
| **CamelOpenAIWebhookEventId** (consumer) Constant: [`WEBHOOK_EVENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#WEBHOOK_EVENT_ID) | The id of the webhook event. |  | String |
| **CamelOpenAIWebhookObjectId** (consumer) Constant: [`WEBHOOK_OBJECT_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#WEBHOOK_OBJECT_ID) | The id of the object the event is about, such as the response id of response.completed, which the responses-retrieve operation takes. |  | String |
| **CamelOpenAIWebhookCreatedAt** (consumer) Constant: [`WEBHOOK_CREATED_AT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#WEBHOOK_CREATED_AT) | When the event was created, in seconds since the epoch. |  | Long |
| **CamelOpenAIUserMessage** (common) Constant: [`USER_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#USER_MESSAGE) | The text of the user message of chat-completion and responses, in place of the userMessage option: it replaces a text body, and is the text sent along with an image, PDF or audio body. |  | String |
| **CamelOpenAISystemMessage** (common) Constant: [`SYSTEM_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#SYSTEM_MESSAGE) | The system message of chat-completion (the instructions of responses), in place of the systemMessage option. Unlike the option, it does not clear the conversation memory. |  | String |
| **CamelOpenAIDeveloperMessage** (common) Constant: [`DEVELOPER_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#DEVELOPER_MESSAGE) | The developer message of chat-completion and responses, in place of the developerMessage option. |  | String |
| **CamelOpenAIModel** (common) Constant: [`MODEL`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MODEL) | The model of chat-completion, responses and the requests that batch builds, in place of the model option. |  | String |
| **CamelOpenAITemperature** (common) Constant: [`TEMPERATURE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#TEMPERATURE) | The sampling temperature, between 0 and 2, in place of the temperature option. |  | Double |
| **CamelOpenAITopP** (common) Constant: [`TOP_P`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#TOP_P) | The nucleus sampling probability mass, between 0 and 1, in place of the topP option. |  | Double |
| **CamelOpenAIMaxTokens** (common) Constant: [`MAX_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MAX_TOKENS) | The upper bound for the number of tokens of the answer, in place of the maxTokens option. |  | Integer |
| **CamelOpenAIPreviousResponseId** (common) Constant: [`PREVIOUS_RESPONSE_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#PREVIOUS_RESPONSE_ID) | The id of the stored response that a responses request continues, in place of the previousResponseId option. Also set on the answer of responses when it continued another response. |  | String |
| **CamelOpenAIConversationId** (common) Constant: [`CONVERSATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#CONVERSATION_ID) | The id of a conversation created with the Conversations API to run the responses request in, in place of the conversationId option. chat-completion only records it in its observations. |  | String |
| **CamelOpenAIToolSearchSessionId** (common) Constant: [`TOOL_SEARCH_SESSION_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#TOOL_SEARCH_SESSION_ID) | An id under which the tools that tool search found are kept across exchanges, so that a later exchange with the same id offers them without searching again. Only used with toolSearch and conversationMemory. |  | String |
| **CamelOpenAIStreaming** (common) Constant: [`STREAMING`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#STREAMING) | Whether to stream the answer of chat-completion, in place of the streaming option. responses and batch fail when it is true. |  | Boolean |
| **CamelOpenAIOutputClass** (common) Constant: [`OUTPUT_CLASS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#OUTPUT_CLASS) | The fully qualified name of the Java class whose JSON schema the answer must follow, in place of the outputClass option. |  | String |
| **CamelOpenAIJsonSchema** (common) Constant: [`JSON_SCHEMA`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#JSON_SCHEMA) | The JSON schema that the answer must follow, as inline JSON, in place of the jsonSchema option. |  | String |
| **CamelOpenAIJsonSchemaStrict** (common) Constant: [`JSON_SCHEMA_STRICT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#JSON_SCHEMA_STRICT) | Whether the model must follow the JSON schema exactly (strict structured outputs), in place of the jsonSchemaStrict option. |  | Boolean |
| **CamelOpenAIStripThinking** (common) Constant: [`STRIP_THINKING`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#STRIP_THINKING) | Whether to remove the think block at the start of the answer of chat-completion, in place of the stripThinking option. |  | Boolean |
| **CamelOpenAIMediaType** (common) Constant: [`MEDIA_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MEDIA_TYPE) | The MIME type of the message body when sending a file or binary content (File, WrappedFile, byte\[\] or InputStream) to the model. Takes precedence over component content-type headers and automatic MIME type detection. |  | String |
| **Content-Type** (common) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#CONTENT_TYPE) | The content type of a binary body (byte\[\], InputStream or a remote file) sent to the model, read when the CamelOpenAIMediaType header and the content type headers of the cloud storage components (such as CamelAwsS3ContentType) are not set. Image generation and image edit set it to the type of a binary image result, and audio speech to the type of the audio. |  | String |
| **CamelFileContentType** (common) Constant: [`FILE_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#FILE_CONTENT_TYPE) | The content type of a file or binary body sent to the model, as the file components set it. Read when the CamelOpenAIMediaType header is not set, before the file name extension. |  | String |
| **CamelFileName** (common) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#FILE_NAME) | The name of the file of a binary body, as the file components set it. Its extension gives the MIME type when no content type header is set, and it is the file name of an uploaded PDF or audio file when the CamelFileNameOnly header is not set. |  | String |
| **CamelFileNameOnly** (common) Constant: [`FILE_NAME_ONLY`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#FILE_NAME_ONLY) | The name of the file of a binary body without its path, as the file components set it. It is the file name of an uploaded PDF, audio file or image, and takes precedence over the CamelFileName header. |  | String |
| **CamelOpenAIThinkingContent** (common) Constant: [`THINKING_CONTENT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#THINKING_CONTENT) | The text of the think block that stripThinking removed from the start of the answer. |  | String |
| **CamelOpenAIReasoningContent** (common) Constant: [`REASONING_CONTENT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#REASONING_CONTENT) | The reasoning\_content field of the answer message of chat-completion, which some OpenAI-compatible servers return for reasoning models such as Qwen3 and DeepSeek-R1. |  | String |
| **CamelOpenAIResponseModel** (common) Constant: [`RESPONSE_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#RESPONSE_MODEL) | The model that produced the answer of chat-completion or responses, as the API reports it. |  | String |
| **CamelOpenAIResponseId** (common) Constant: [`RESPONSE_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#RESPONSE_ID) | The unique identifier for the completion response. The responses-retrieve and responses-cancel operations read the id of the response to act on from this header. |  | String |
| **CamelOpenAIFinishReason** (common) Constant: [`FINISH_REASON`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#FINISH_REASON) | Why the model stopped, such as stop, length, tool\_calls or content\_filter for chat-completion. For responses, stop when the response completed, otherwise its status. |  | String |
| **CamelOpenAIPromptTokens** (common) Constant: [`PROMPT_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#PROMPT_TOKENS) | The number of tokens used in the prompt for the latest API call, or the total of all the requests of an embeddings call that maxEmbeddingInputsPerRequest splits. |  | Long |
| **CamelOpenAICompletionTokens** (common) Constant: [`COMPLETION_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#COMPLETION_TOKENS) | The number of tokens used in the completion for the latest API call. |  | Long |
| **CamelOpenAITotalTokens** (common) Constant: [`TOTAL_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#TOTAL_TOKENS) | The total number of tokens used (prompt + completion) for the latest API call, or the total of all the requests of an embeddings call that maxEmbeddingInputsPerRequest splits. |  | Long |
| **CamelOpenAIResponseAnnotations** (common) Constant: [`RESPONSE_ANNOTATIONS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#RESPONSE_ANNOTATIONS) | The annotations attached to the output text of a Responses API answer, such as the url\_citation and file\_citation citations of web\_search and file\_search. Each entry is a map of the API fields. |  | List |
| **CamelOpenAIResponseStatus** (common) Constant: [`RESPONSE_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#RESPONSE_STATUS) | The status of a Responses API response: completed, failed, in\_progress, cancelled, queued or incomplete. |  | String |
| **CamelOpenAIToolIterations** (common) Constant: [`TOOL_ITERATIONS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#TOOL_ITERATIONS) | The number of rounds of tool calls in the tool loop of chat-completion and responses. tool-execution sets it to the number of tool calls it ran. |  | Integer |
| **CamelOpenAIMcpToolCalls** (common) Constant: [`MCP_TOOL_CALLS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MCP_TOOL_CALLS) | The names of the tools, MCP and route tools, called in the tool loop, in call order. |  | List |
| **CamelOpenAIMcpReturnDirect** (common) Constant: [`MCP_RETURN_DIRECT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MCP_RETURN_DIRECT) | Whether the response came directly from a tool with returnDirect=true, rather than from the LLM. |  | Boolean |
| **CamelOpenAIAgenticPromptTokens** (common) Constant: [`AGENTIC_PROMPT_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AGENTIC_PROMPT_TOKENS) | Cumulative prompt tokens consumed across all agentic loop iterations. |  | Long |
| **CamelOpenAIAgenticCompletionTokens** (common) Constant: [`AGENTIC_COMPLETION_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AGENTIC_COMPLETION_TOKENS) | Cumulative completion tokens consumed across all agentic loop iterations. |  | Long |
| **CamelOpenAIAgenticTotalTokens** (common) Constant: [`AGENTIC_TOTAL_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AGENTIC_TOTAL_TOKENS) | Cumulative total tokens consumed across all agentic loop iterations. |  | Long |
| **CamelOpenAIResponse** (common) Constant: [`RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#RESPONSE) | The complete ChatCompletion of chat-completion, kept as an exchange property (not a header) when storeFullResponse is enabled. tool-execution reads the tool calls from it. |  | ChatCompletion |
| **CamelOpenAIResponsesResponse** (common) Constant: [`RESPONSES_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#RESPONSES_RESPONSE) | The complete Response of the Responses API, kept as an exchange property (not a header) when storeFullResponse is enabled. |  | Response |
| **CamelOpenAIModerationResponse** (common) Constant: [`MODERATION_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MODERATION_RESPONSE) | The complete moderation response, kept as an exchange property (not a header) when storeFullResponse is enabled. |  | ModerationCreateResponse |
| **CamelOpenAIImageResponse** (common) Constant: [`IMAGE_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_RESPONSE) | The complete image generation or edit response, kept as an exchange property (not a header) when storeFullResponse is enabled. |  | ImagesResponse |
| **CamelOpenAIEmbeddingsResponse** (common) Constant: [`EMBEDDINGS_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#EMBEDDINGS_RESPONSE) | The complete embeddings response, kept as an exchange property (not a header) when storeFullResponse is enabled and the texts were sent in one request. With storeFullResponse, an embeddings call of several requests removes it. |  | CreateEmbeddingResponse |
| **CamelOpenAIEmbeddingsResponses** (common) Constant: [`EMBEDDINGS_RESPONSES`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#EMBEDDINGS_RESPONSES) | The complete embeddings responses, in the order of the requests, kept as an exchange property (not a header) when storeFullResponse is enabled and maxEmbeddingInputsPerRequest split the texts in several requests. With storeFullResponse, an embeddings call of one request removes it. |  | List |
| **CamelOpenAIAudioTranscriptionResponse** (common) Constant: [`AUDIO_TRANSCRIPTION_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_TRANSCRIPTION_RESPONSE) | The complete audio transcription response, kept as an exchange property (not a header) when storeFullResponse is enabled. |  | TranscriptionCreateResponse |
| **CamelOpenAIAudioTranslationResponse** (common) Constant: [`AUDIO_TRANSLATION_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_TRANSLATION_RESPONSE) | The complete audio translation response, kept as an exchange property (not a header) when storeFullResponse is enabled. |  | TranslationCreateResponse |
| **CamelOpenAIBatchId** (common) Constant: [`BATCH_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_ID) | The id of the batch to act on. Set by the batch operation, and read by batch-retrieve, batch-cancel and batch-results. |  | String |
| **CamelOpenAIBatchEndpoint** (common) Constant: [`BATCH_ENDPOINT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_ENDPOINT) | The endpoint every request in the batch calls, such as /v1/chat/completions. Overrides the batchEndpoint option. |  | String |
| **CamelOpenAIBatchMetadata** (common) Constant: [`BATCH_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_METADATA) | Metadata to attach to the batch. Overrides the batchMetadata option. |  | Map |
| **CamelOpenAIBatchCustomId** (common) Constant: [`BATCH_CUSTOM_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_CUSTOM_ID) | The custom\_id of the request that OpenAIBatchAggregationStrategy builds from this message. Defaults to the message id. |  | String |
| **CamelOpenAIBatchResultsFile** (common) Constant: [`BATCH_RESULTS_FILE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_RESULTS_FILE) | Which result file the batch-results operation downloads: 'output' or 'error'. Overrides the batchResultsFile option. |  | String |
| **CamelOpenAIBatchStatus** (common) Constant: [`BATCH_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_STATUS) | The status of the batch: validating, failed, in\_progress, finalizing, completed, expired, cancelling or cancelled. |  | String |
| **CamelOpenAIBatchInputFileId** (common) Constant: [`BATCH_INPUT_FILE_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_INPUT_FILE_ID) | The id of the uploaded input file of the batch. |  | String |
| **CamelOpenAIBatchOutputFileId** (common) Constant: [`BATCH_OUTPUT_FILE_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_OUTPUT_FILE_ID) | The id of the file holding the results of the successful requests. |  | String |
| **CamelOpenAIBatchErrorFileId** (common) Constant: [`BATCH_ERROR_FILE_ID`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_ERROR_FILE_ID) | The id of the file holding the results of the failed requests. |  | String |
| **CamelOpenAIBatchRequestCountTotal** (common) Constant: [`BATCH_REQUEST_COUNT_TOTAL`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_REQUEST_COUNT_TOTAL) | Total number of requests in the batch. |  | Long |
| **CamelOpenAIBatchRequestCountCompleted** (common) Constant: [`BATCH_REQUEST_COUNT_COMPLETED`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_REQUEST_COUNT_COMPLETED) | Number of requests in the batch that completed successfully. |  | Long |
| **CamelOpenAIBatchRequestCountFailed** (common) Constant: [`BATCH_REQUEST_COUNT_FAILED`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_REQUEST_COUNT_FAILED) | Number of requests in the batch that failed. |  | Long |
| **CamelOpenAIBatchErrors** (common) Constant: [`BATCH_ERRORS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_ERRORS) | The errors that made the batch fail validation, each a map of the code, message, param and line fields of the API. |  | List |
| **CamelOpenAIBatchResponse** (common) Constant: [`BATCH_RESPONSE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#BATCH_RESPONSE) | The complete Batch object, kept as an exchange property (not a header) when storeFullResponse is enabled. |  | Batch |
| **CamelOpenAIEmbeddingModel** (common) Constant: [`EMBEDDING_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#EMBEDDING_MODEL) | The model of embeddings, in place of the embeddingModel option. |  | String |
| **CamelOpenAIEmbeddingDimensions** (common) Constant: [`EMBEDDING_DIMENSIONS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#EMBEDDING_DIMENSIONS) | The number of dimensions of the returned vectors, in place of the dimensions option. |  | Integer |
| **CamelOpenAIEmbeddingResponseModel** (common) Constant: [`EMBEDDING_RESPONSE_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#EMBEDDING_RESPONSE_MODEL) | The embedding model that produced the vectors, as the API reports it. |  | String |
| **CamelOpenAIEmbeddingCount** (common) Constant: [`EMBEDDING_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#EMBEDDING_COUNT) | The number of vectors returned. |  | Integer |
| **CamelOpenAIEmbeddingVectorSize** (common) Constant: [`EMBEDDING_VECTOR_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#EMBEDDING_VECTOR_SIZE) | The number of dimensions of the returned vectors. |  | Integer |
| **CamelOpenAIReferenceEmbedding** (common) Constant: [`REFERENCE_EMBEDDING`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#REFERENCE_EMBEDDING) | A vector (a List of Float) to compare with the vector of the first input: their cosine similarity is then set in the CamelOpenAISimilarityScore header. |  | List |
| **CamelOpenAISimilarityScore** (common) Constant: [`SIMILARITY_SCORE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#SIMILARITY_SCORE) | The cosine similarity between the CamelOpenAIReferenceEmbedding vector and the vector of the first input, from -1.0 to 1.0, where higher is more similar. |  | Double |
| **CamelOpenAIOriginalText** (common) Constant: [`ORIGINAL_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#ORIGINAL_TEXT) | The input of embeddings: the text, also for a List body of one text, or the List of the texts for a List body of several. |  | String or List |
| **CamelOpenAIModerationModel** (common) Constant: [`MODERATION_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MODERATION_MODEL) | The model of moderation, in place of the moderationModel option. |  | String |
| **CamelOpenAIModerationText** (common) Constant: [`MODERATION_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MODERATION_TEXT) | Text to moderate together with an image body, such as the caption the image was posted with. The text and the image are scored as one input and share a single verdict. Ignored when the body is not an image. |  | String |
| **CamelOpenAIModerationFlagged** (common) Constant: [`MODERATION_FLAGGED`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MODERATION_FLAGGED) | Whether the moderation API flagged the input as violating the usage policies. For a batch of inputs this is true when at least one input was flagged. |  | Boolean |
| **CamelOpenAIModerationResults** (common) Constant: [`MODERATION_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MODERATION_RESULTS) | One verdict per moderated input, in the order of the inputs. Each entry holds the keys 'input', 'flagged', 'categories', 'categoryScores' and, when the provider reports it, 'categoryAppliedInputTypes', so a batch can be split and routed per item. |  | List |
| **CamelOpenAIModerationCategories** (common) Constant: [`MODERATION_CATEGORIES`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MODERATION_CATEGORIES) | The moderation categories and whether each one was violated, for a single input. Not set for a list body, where 'CamelOpenAIModerationResults' carries the verdicts. |  | Map |
| **CamelOpenAIModerationCategoryScores** (common) Constant: [`MODERATION_CATEGORY_SCORES`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MODERATION_CATEGORY_SCORES) | The moderation confidence score per category, for a single input. Not set for a list body, where 'CamelOpenAIModerationResults' carries the verdicts. |  | Map |
| **CamelOpenAIModerationResponseModel** (common) Constant: [`MODERATION_RESPONSE_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#MODERATION_RESPONSE_MODEL) | The moderation model used in the response. |  | String |
| **CamelOpenAIAudioModel** (common) Constant: [`AUDIO_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_MODEL) | The model of audio-transcription and audio-translation, in place of the audioModel option. |  | String |
| **CamelOpenAIAudioLanguage** (common) Constant: [`AUDIO_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_LANGUAGE) | The language of the input audio in ISO-639-1 format, in place of the audioLanguage option. |  | String |
| **CamelOpenAIAudioResponseFormat** (common) Constant: [`AUDIO_RESPONSE_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_RESPONSE_FORMAT) | The format in which the API returns the transcript (json, text, srt, verbose\_json, vtt or diarized\_json), in place of the audioResponseFormat option. |  | String |
| **CamelOpenAIAudioTemperature** (common) Constant: [`AUDIO_TEMPERATURE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_TEMPERATURE) | The sampling temperature of audio-transcription and audio-translation, between 0 and 1, in place of the audioTemperature option. |  | Double |
| **CamelOpenAIAudioPrompt** (common) Constant: [`AUDIO_PROMPT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_PROMPT) | A text to guide the style of the transcript or to continue a previous audio segment, in place of the audioPrompt option. |  | String |
| **CamelOpenAIAudioTimestampGranularities** (common) Constant: [`AUDIO_TIMESTAMP_GRANULARITIES`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_TIMESTAMP_GRANULARITIES) | Comma-separated timestamp granularities (word, segment, or both) for verbose\_json, in place of the audioTimestampGranularities option. |  | String |
| **CamelOpenAIAudioChunkingStrategy** (common) Constant: [`AUDIO_CHUNKING_STRATEGY`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_CHUNKING_STRATEGY) | How the audio is cut into chunks (auto or vad), in place of the audioChunkingStrategy option. |  | String |
| **CamelOpenAIAudioKnownSpeakerNames** (common) Constant: [`AUDIO_KNOWN_SPEAKER_NAMES`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_KNOWN_SPEAKER_NAMES) | Comma-separated names of up to 4 known speakers for diarized transcription, in place of the audioKnownSpeakerNames option. |  | String |
| **CamelOpenAIAudioKnownSpeakerReferences** (common) Constant: [`AUDIO_KNOWN_SPEAKER_REFERENCES`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_KNOWN_SPEAKER_REFERENCES) | Comma-separated audio samples of the known speakers for diarized transcription, in place of the audioKnownSpeakerReferences option. |  | String |
| **CamelOpenAIAudioKeywords** (common) Constant: [`AUDIO_KEYWORDS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_KEYWORDS) | Comma-separated words or phrases that guide the transcription, in place of the audioKeywords option. |  | String |
| **CamelOpenAIAudioLanguages** (common) Constant: [`AUDIO_LANGUAGES`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_LANGUAGES) | Comma-separated possible languages of the input audio in ISO-639-1 format, in place of the audioLanguages option. |  | String |
| **CamelOpenAIAudioInclude** (common) Constant: [`AUDIO_INCLUDE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_INCLUDE) | Comma-separated additional information to ask for, such as logprobs, in place of the audioInclude option. |  | String |
| **CamelOpenAIAudioDuration** (common) Constant: [`AUDIO_DURATION`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_DURATION) | The duration of the audio in seconds, for the verbose\_json and diarized\_json formats. |  | Double |
| **CamelOpenAIAudioDiarizedSegments** (common) Constant: [`AUDIO_DIARIZED_SEGMENTS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_DIARIZED_SEGMENTS) | Speaker-labelled segments from diarized\_json transcription. |  | List |
| **CamelOpenAIAudioDetectedLanguage** (common) Constant: [`AUDIO_DETECTED_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#AUDIO_DETECTED_LANGUAGE) | The language of the audio, for the verbose\_json format. |  | String |
| **CamelOpenAISpeechModel** (common) Constant: [`SPEECH_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#SPEECH_MODEL) | The model of audio-speech, in place of the speechModel option. |  | String |
| **CamelOpenAISpeechVoice** (common) Constant: [`SPEECH_VOICE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#SPEECH_VOICE) | The voice of the generated audio, in place of the speechVoice option. |  | String |
| **CamelOpenAISpeechResponseFormat** (common) Constant: [`SPEECH_RESPONSE_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#SPEECH_RESPONSE_FORMAT) | The audio format of the generated speech (mp3, opus, aac, flac, wav or pcm), in place of the speechResponseFormat option. |  | String |
| **CamelOpenAISpeechSpeed** (common) Constant: [`SPEECH_SPEED`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#SPEECH_SPEED) | The speed of the generated audio, from 0.25 to 4.0, in place of the speechSpeed option. |  | Double |
| **CamelOpenAISpeechInstructions** (common) Constant: [`SPEECH_INSTRUCTIONS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#SPEECH_INSTRUCTIONS) | Instructions to control the voice of the generated audio (not supported by tts-1 and tts-1-hd), in place of the speechInstructions option. |  | String |
| **CamelOpenAIImageModel** (common) Constant: [`IMAGE_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_MODEL) | The model of image-generation and image-edit, such as gpt-image-2.6-flare, in place of the imageModel option. |  | String |
| **CamelOpenAIImagePrompt** (common) Constant: [`IMAGE_PROMPT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_PROMPT) | The prompt describing the image to generate, or the edit to apply, in place of the imagePrompt option and, for image-generation, of the message body. |  | String |
| **CamelOpenAIImageSize** (common) Constant: [`IMAGE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_SIZE) | The size of the generated image (e.g. 1024x1024, 1536x1024 or auto), in place of the imageSize option. |  | String |
| **CamelOpenAIImageQuality** (common) Constant: [`IMAGE_QUALITY`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_QUALITY) | The quality of the generated image (auto, high, medium or low for the GPT image models), in place of the imageQuality option. |  | String |
| **CamelOpenAIImageResponseFormat** (common) Constant: [`IMAGE_RESPONSE_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_RESPONSE_FORMAT) | The response format of the generated image (url or b64\_json), in place of the imageResponseFormat option. Rejected by the GPT image models, which always return base64. |  | String |
| **CamelOpenAIImageCount** (common) Constant: [`IMAGE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_COUNT) | The number of images to generate, between 1 and 10, in place of the imageCount option. |  | Integer |
| **CamelOpenAIImageBackground** (common) Constant: [`IMAGE_BACKGROUND`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_BACKGROUND) | The background of the generated image (transparent, opaque or auto), in place of the imageBackground option. Only supported by the GPT image models. |  | String |
| **CamelOpenAIImageOutputFormat** (common) Constant: [`IMAGE_OUTPUT_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_OUTPUT_FORMAT) | The output format of the generated image (png, jpeg or webp), in place of the imageOutputFormat option. Only supported by the GPT image models. |  | String |
| **CamelOpenAIImageOutputCompression** (common) Constant: [`IMAGE_OUTPUT_COMPRESSION`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_OUTPUT_COMPRESSION) | The compression level from 0 to 100 for the webp and jpeg output formats, in place of the imageOutputCompression option. Only supported by the GPT image models. |  | Integer |
| **CamelOpenAIImageStyle** (common) Constant: [`IMAGE_STYLE`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_STYLE) | The style of the generated image (vivid or natural), in place of the imageStyle option. A dall-e-3 option. |  | String |
| **CamelOpenAIImageModeration** (common) Constant: [`IMAGE_MODERATION`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_MODERATION) | The content moderation level of image generation (low or auto), in place of the imageModeration option. Only supported by the GPT image models. |  | String |
| **CamelOpenAIImageInputFidelity** (common) Constant: [`IMAGE_INPUT_FIDELITY`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_INPUT_FIDELITY) | How closely the edit must match the style and features of the input image (high or low), in place of the imageInputFidelity option. A legacy option that OpenAI says to omit for gpt-image-2 and later models. |  | String |
| **CamelOpenAIImageMask** (common) Constant: [`IMAGE_MASK`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_MASK) | An optional PNG mask for the image-edit operation, where the fully transparent areas indicate where the image should be edited. |  | InputStream |
| **CamelOpenAIImageResultCount** (common) Constant: [`IMAGE_RESULT_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_RESULT_COUNT) | The number of images returned in the response. |  | Integer |
| **CamelOpenAIImageRevisedPrompt** (common) Constant: [`IMAGE_REVISED_PROMPT`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_REVISED_PROMPT) | The prompt as revised by the model, when a single image is returned (dall-e-3). |  | String |
| **CamelOpenAIImageRevisedPrompts** (common) Constant: [`IMAGE_REVISED_PROMPTS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_REVISED_PROMPTS) | The prompts as revised by the model, one entry per returned image (dall-e-3). |  | List |
| **CamelOpenAIImageInputTokens** (common) Constant: [`IMAGE_INPUT_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_INPUT_TOKENS) | The number of input tokens billed for the image request. Only reported by GPT image models. |  | Long |
| **CamelOpenAIImageOutputTokens** (common) Constant: [`IMAGE_OUTPUT_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_OUTPUT_TOKENS) | The number of output tokens billed for the image request. Only reported by GPT image models. |  | Long |
| **CamelOpenAIImageTotalTokens** (common) Constant: [`IMAGE_TOTAL_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-openai/latest/org/apache/camel/component/openai/OpenAIConstants.html#IMAGE_TOTAL_TOKENS) | The total number of tokens billed for the image request. Only reported by GPT image models. |  | Long |

## Message Body

The message body at each side of the OpenAI component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`com.openai.models.webhooks.UnwrapWebhookEvent`) | The event of the webhook operation, verified with webhookSecret, such as a batch or a background response that completed. The event type and the id of the object it is about are in headers. |
| **Consumer reply** | `any` | The body at the end of the route is not sent: OpenAI gets 200 without a body, or 500 when the route fails, and then sends the event again. |
| **Producer input** | `any` | 
The prompt of chat-completion and responses: text, or a file, bytes or a stream with an image or a PDF (chat-completion also audio), which userMessage then describes. Another body is sent as its toString(), and userMessage or the CamelOpenAIUserMessage header replaces a text body. embeddings and moderation take text or a List of texts (moderation also an image), audio-speech the text to speak, and image-generation the prompt unless imagePrompt is set. batch takes the requests as a Map keyed by custom\_id, a List, or JSONL; audio takes the audio and image-edit the image, or a List of images. The operations that read a stored response, a batch or the tool calls of the last answer do not use the body.

-   With `operation=decisions`: `pojo` (`com.openai.models.decisions.DecisionCreateParams`)
    
-   With `operation=batch`: `map`, `list`, `text`, `bytes`, `stream` or `file`
    
-   With `operation=audio-transcription`: `file`, `bytes` or `stream`
    
-   With `operation=audio-translation`: `file`, `bytes` or `stream`
    
-   With `operation=image-edit`: `file`, `bytes`, `stream` or `list`
    





 |
| **Producer output** | `text` | 

The answer of chat-completion as text, also with outputClass or jsonSchema, where it is JSON text: unmarshal it to read its fields. With streaming, an Iterator of the chunks (text when tools run in a loop). With autoToolExecution=false, the tool calls the model asks for: an Optional of the List of tool calls, or a List of the function calls for responses. embeddings gives a vector (a List of Float) for one text, also in a List, or a List of vectors for a List of several texts; image-generation and image-edit the image as bytes or its URL as text, a List for several; batch-results an Iterator of the result lines as Maps. batch and moderation keep the body and set headers, and tool-execution clears it when it runs tool calls.

-   With `streaming=true`: `iterator`
    
-   With `autoToolExecution=false`: `text`, `pojo` or `list`
    
-   With `operation=decisions`: `pojo` (`com.openai.models.decisions.Decision`)
    
-   With `operation=responses`: `text`
    
-   With `operation=responses-retrieve`: `text`
    
-   With `operation=responses-cancel`: `text`
    
-   With `operation=batch`: `unchanged`
    
-   With `operation=batch-retrieve`: `unchanged`
    
-   With `operation=batch-cancel`: `unchanged`
    
-   With `operation=batch-results`: `iterator`
    
-   With `operation=embeddings`: `list`
    
-   With `operation=tool-execution`: `null` or `unchanged`
    
-   With `operation=audio-transcription`: `text`
    
-   With `operation=audio-translation`: `text`
    
-   With `operation=audio-speech`: `bytes` (`byte[]`)
    
-   With `operation=moderation`: `unchanged`
    
-   With `operation=image-generation`: `bytes`, `text` or `list`
    
-   With `operation=image-edit`: `bytes`, `text` or `list`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).