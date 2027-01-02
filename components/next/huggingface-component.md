# Hugging Face

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Run a model from [Hugging Face](https://huggingface.co/models) on your own machine: sort texts, chat, turn speech into text, make pictures, and more. Camel starts a Python process that runs the model. Most models need no account.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/huggingface.md)
-   **Secrets**: [`authToken`](#_endpoint_query_option_authToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-huggingface</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-huggingface-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-huggingface` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Each mail goes into the folder of the department that should answer it. You only write down the departments, and need no training:

**Java**

```java
from("file:inbox")
    .convertBodyTo(String.class)
    .setVariable("question")
        .groovy("[body, 'billing', 'technical problem', 'sales']")
    .toV("huggingface:zero-shot-classification"
        + "?modelId=typeform/distilbert-base-uncased-mnli",
        "question", "department")
    .toD("file:departments/${variable.department}");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <convertBodyTo type="String"/>
  <setVariable name="question">
    <groovy>[body, 'billing', 'technical problem', 'sales']</groovy>
  </setVariable>
  <to uri="huggingface:zero-shot-classification?modelId=typeform/distilbert-base-uncased-mnli"
      variableSend="question" variableReceive="department"/>
  <toD uri="file:departments/${variable.department}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - convertBodyTo:
            type: String
        - setVariable:
            name: question
            expression:
              groovy:
                expression: "[body, 'billing', 'technical problem', 'sales']"
        - to:
            uri: huggingface:zero-shot-classification
            parameters:
              modelId: typeform/distilbert-base-uncased-mnli
            variableSend: question
            variableReceive: department
        - toD:
            uri: file:departments/${variable.department}
```

-   The word after `huggingface:` is the task, and `modelId` is the name of the model on Hugging Face
    
-   This task wants a list with the text and the labels, so the route makes it in the variable `question`. The body is still the mail
    
-   Python and the model start with the first message. The very first time, the packages and the model are downloaded too, which takes some minutes
    
-   Small models make mistakes. A larger one, such as `facebook/bart-large-mnli`, is better and slower
    

## Set Up Python

You need Python 3 with `pip`. Make an environment for it, and tell Camel where it is:

```bash
python3 -m venv ~/hf
export PYTHON_EXECUTABLE=~/hf/bin/python
```

With the first message, `pip` installs the packages for the task by itself. Without `PYTHON_EXECUTABLE`, it uses the `python3` of your system. On many systems, this one does not allow `pip` to install something, and the message fails.

On Linux, `torch` comes with several GB for graphics cards. When you have none, install the small one first:

```bash
~/hf/bin/pip install torch --index-url https://download.pytorch.org/whl/cpu
```

The models are kept in `~/.cache/huggingface`. The environment variable `HF_HOME` sets another folder.

Without Python, use the [Deep Java Library](djl-component.md) component. It has fewer models.

## Load the Model at the Start

The first message waits until the model is ready. So that no user has to wait, send one yourself when the application starts:

**Java**

```java
from("timer:warmup?repeatCount=1")
    .setBody(constant("Hello"))
    .to("direct:review");
```

**XML**

```xml
<route>
  <from uri="timer:warmup?repeatCount=1"/>
  <setBody>
    <constant>Hello</constant>
  </setBody>
  <to uri="direct:review"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:warmup
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: Hello
        - to:
            uri: direct:review
```

This also shows at once when Python or the model is missing. The route `direct:review` is further down on this page.

An endpoint has one Python process, and it answers one message at a time. Keep the option `pooling` on: without it, each message starts Python and loads the model again.

## Chat

The chat remembers what was said before. Each user has a conversation of their own:

**Java**

```java
from("platform-http:/chat")
    .convertBodyTo(String.class)
    .setHeader("CamelChatMemoryId", simple("${header.user}"))
    .to("huggingface:chat?modelId=Qwen/Qwen2.5-0.5B-Instruct"
        + "&systemPrompt=Answer in one short sentence.&maxTokens=100");
```

**XML**

```xml
<route>
  <from uri="platform-http:/chat"/>
  <convertBodyTo type="String"/>
  <setHeader name="CamelChatMemoryId">
    <simple>${header.user}</simple>
  </setHeader>
  <to uri="huggingface:chat?modelId=Qwen/Qwen2.5-0.5B-Instruct&amp;
           systemPrompt=Answer in one short sentence.&amp;maxTokens=100"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/chat
      steps:
        - convertBodyTo:
            type: String
        - setHeader:
            name: CamelChatMemoryId
            expression:
              simple:
                expression: "${header.user}"
        - to:
            uri: huggingface:chat
            parameters:
              modelId: Qwen/Qwen2.5-0.5B-Instruct
              systemPrompt: Answer in one short sentence.
              maxTokens: 100
```

```bash
curl -H 'user: anna' -H 'Content-Type: text/plain' \
  -d 'My name is Anna.' http://localhost:8080/chat
curl -H 'user: anna' -H 'Content-Type: text/plain' \
  -d 'What is my name?' http://localhost:8080/chat
```

-   Without the header `CamelChatMemoryId`, all messages are one conversation
    
-   The header `CamelChatClearHistory` with the value `true` begins a new one
    
-   The conversations are in memory, so they are gone after a restart. See [History of a Chat](#_history_of_a_chat) for the limits
    
-   This model is small, and runs without a graphics card. A larger one gives better answers
    

For a server with a model that several applications use, see the [OpenAI](openai-component.md) component, which also works with Ollama and vLLM.

## Is the Text Positive or Negative?

**Java**

```java
from("direct:review")
    .to("huggingface:text-classification"
        + "?modelId=cardiffnlp/twitter-roberta-base-sentiment-latest"
        + "&topK=2")
    .log("${body.best.className}: ${body.best.probability}");
```

**XML**

```xml
<route>
  <from uri="direct:review"/>
  <to uri="huggingface:text-classification?modelId=cardiffnlp/twitter-roberta-base-sentiment-latest&amp;
           topK=2"/>
  <log message="${body.best.className}: ${body.best.probability}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:review
      steps:
        - to:
            uri: huggingface:text-classification
            parameters:
              modelId: cardiffnlp/twitter-roberta-base-sentiment-latest
              topK: 2
        - log:
            message: "${body.best.className}: ${body.best.probability}"
```

For `I love this movie!`, this writes `positive: 0.98...`. The body is a `Classifications` object of DJL, and `topK` is how many labels it has.

## Speech to Text

The task for speech wants an `Audio` object of DJL. One line of [Groovy](languages/groovy-language.md) makes it from a WAV file:

**Java**

```java
from("file:calls?include=.*\\.wav")
    .setBody().groovy("""
        ai.djl.modality.audio.AudioFactory.newInstance()
            .fromFile(body.file.toPath())""")
    .to("huggingface:automatic-speech-recognition"
        + "?modelId=openai/whisper-tiny")
    .log("${header.CamelFileName}: ${body}");
```

**XML**

```xml
<route>
  <from uri="file:calls?include=.*\.wav"/>
  <setBody>
    <groovy>
      ai.djl.modality.audio.AudioFactory.newInstance()
          .fromFile(body.file.toPath())
    </groovy>
  </setBody>
  <to uri="huggingface:automatic-speech-recognition?modelId=openai/whisper-tiny"/>
  <log message="${header.CamelFileName}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:calls
      parameters:
        include: .*\.wav
      steps:
        - setBody:
            expression:
              groovy:
                expression: |-
                  ai.djl.modality.audio.AudioFactory.newInstance()
                      .fromFile(body.file.toPath())
        - to:
            uri: huggingface:automatic-speech-recognition
            parameters:
              modelId: openai/whisper-tiny
        - log:
            message: "${header.CamelFileName}: ${body}"
```

The file must have the number of samples per second that the model was trained with, which is 16,000 for most of them. This program makes such a file: `ffmpeg -i call.mp3 -ar 16000 -ac 1 call.wav`.

## When Something Goes Wrong

 
| What you see | What to do |
| --- | --- |
| `pip install requirements failed` | Set `PYTHON_EXECUTABLE` to an environment of your own, as above |
| The first message fails after four minutes | The download and the loading of the model may take at most 240 seconds. Raise `modelLoadingTimeout`, in seconds |
| A message fails after two minutes | Raise `predictTimeout`, in seconds. Or take a smaller model |
| `... is a gated repo` or `401` | Accept the terms on the page of the model, and set `authToken` |
| `Cannot use weights_only=True` | The file of the model has an old format. Take a model that has a `safetensors` file |
| `Python inference failed: ...` | This is the message from Python. The exception is a `RuntimeCamelException`, so you can use `onException` |

## The exact rules

The rest of the page is for looking up.

## All Tasks

The component supports the following tasks:

    
| Task | Input Type | Output Type | Options | Models |
| --- | --- | --- | --- | --- |
| text-classification | String (text to classify) | _ai.djl.modality.Classifications_ | revision, device | Classification-tuned models (e.g., distilbert-base-uncased-finetuned-sst-2-english for sentiment, roberta-large for multi-label) |
| text-generation | String (prompt) | String (generated text) | revision, device, maxTokens, temperature | Generative models (e.g., gpt2 for completion, mistralai/Mistral-7B-Instruct-v0.2 for instruct-tuned generation) |
| question-answering | QAInput | String (extracted answer) | revision, device | QA-tuned models (e.g., distilbert-base-cased-distilled-squad for extractive QA, deepset/roberta-base-squad2 for robust Q&A) |
| summarization | String (text to summarize) | String (summary text) | revision, device, minLength, maxTokens, temperature | Summarization-tuned models (e.g., facebook/bart-large-cnn for abstractive summarization, t5-small for translation-like summarization) |
| zero-shot-classification | String\[\] or List<String> \[text, label1, label2, …​\] | String (best label), or _ai.djl.modality.Classifications_ with autoSelect=false | revision, device, multiLabel, autoSelect | NLI-based zero-shot models (e.g., facebook/bart-large-mnli for general zero-shot, MoritzLaurer/deberta-v3-large-zeroshot-v2.0 for multi-label) |
| sentence-embeddings | String\[\], List<String> or String (sentences to embed) | float\[\]\[\] (2D embedding tensor: batch × dimension) | revision, device | Embedding-tuned models (e.g., sentence-transformers/all-MiniLM-L6-v2) |
| text-to-image | String (prompt) | byte\[\] (PNG image bytes) | revision, device | Diffusion-based generation models (e.g., CompVis/stable-diffusion-v1-4 for general images, stable-diffusion-v1-5/stable-diffusion-v1-5 for improved quality) |
| automatic-speech-recognition | _ai.djl.modality.audio.Audio_ (the waveform) | String (transcribed text) | revision, device | ASR-tuned models (e.g., facebook/wav2vec2-base-960h) |
| text-to-speech | String (text prompt) | _ai.djl.modality.audio.Audio_ | revision, device | TTS-tuned models (e.g., facebook/mms-tts-eng for English TTS, microsoft/speecht5\_tts for multi-speaker) |
| chat | String (user message) | String (LLM response) | revision, device, maxTokens, temperature, systemPrompt, userRole, memoryIdHeader, maxChatHistories, maxHistoryMessages | Instruct-tuned/chat models (e.g., mistralai/Mistral-7B-Instruct-v0.2 for conversational, microsoft/Phi-3-mini-4k-instruct for efficient chat) |
| custom | What `prepareInput` of your class reads | What `processOutput` of your class sets | predictorBean (required), revision, device | Any HF model compatible with the custom predictor bean (e.g., google-t5/t5-small for translation, distilgpt2 for custom generation) |

A task fails with a `RuntimeCamelException` when its Python handler reports an error, which the handler does by returning a JSON object with the single field `error`. Any other output is the result, also a text or a JSON that has the word `error` in it. A task with no output fails too. A custom predictor (the `predictorBean` option) fails on the error payload only when its `processOutput` calls `failOnPythonError`, as shown in the custom task example below.

The text-to-speech task gives the waveform as a DJL `Audio`, not as encoded audio bytes, so it removes the `Content-Type` header from the message.

## History of a Chat

The chat task keeps the history of each conversation in memory, keyed by the `CamelChatMemoryId` header (the header named by the `memoryIdHeader` option), or `default` when the header is not set. It keeps at most `maxChatHistories` histories (1000 by default); when there are more, the history that was updated least recently is evicted first. The `maxHistoryMessages` option limits the messages of each history (50 by default, `0` for no limit, and at least 2 otherwise): the oldest messages are dropped first, the system prompt is kept, and the kept messages start with a user message, so an odd value keeps one message less. For long-running conversations, keep `maxHistoryMessages` within what the context of the model can take: a history that outgrows it makes every message of that conversation fail until the history is cleared. Set the `CamelChatClearHistory` header to `true` to clear the history of the conversation before the message is sent. The messages of one conversation are processed one at a time, so each message sees the history of the message before it, also when a concurrent consumer receives them; messages of different conversations are not held up by each other.

## Models That Need an Account

To download gated or private models, set the `authToken` option to a Hugging Face user access token.

The producer writes a Python handler for the task into a temporary directory, which only the user that runs Camel can read, and runs it with the DJL Python engine. The directory is removed when the producer stops. The `authToken` is not written into the handler: it is given to the Python process as the `HF_TOKEN` environment variable. The token must not contain a comma.

> **Note**
> DJL logs the options of the Python engine at DEBUG level, including the environment variables, so the token is written to the log when the `ai.djl.python.engine` logger is at DEBUG. Keep that logger above DEBUG in production.

### A Token from OAuth

When accessing private or gated models behind an OAuth-protected endpoint, set the `oauthProfile` parameter to acquire an access token via the OAuth 2.0 Client Credentials grant. The token is used as the `authToken` at producer startup, before the DJL model loader runs. This requires `camel-oauth` on the classpath.

> **Note**
> Camel gets the token when the route starts, and uses it with the first message, when the model is downloaded. So [load the model at the start](#_load_the_model_at_the_start), before the token expires. After that, the token is not needed any more, as the model runs on your machine.

```properties
camel.oauth.hf.client-id=my-client
camel.oauth.hf.client-secret=my-secret
camel.oauth.hf.token-endpoint=https://idp.example.com/token
```

**Java**

```java
from("direct:chat")
    .to("huggingface:chat?modelId=mistralai/Mistral-7B-Instruct-v0.2&oauthProfile=hf");
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="huggingface:chat?modelId=mistralai/Mistral-7B-Instruct-v0.2&amp;oauthProfile=hf"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: huggingface:chat
            parameters:
              modelId: mistralai/Mistral-7B-Instruct-v0.2
              oauthProfile: hf
```

## A Task of Your Own

Write a small Python program, and a class that starts it. This one translates from English to French:

_Java-only: the task is a Java class with a Python program_

```java
public class Translator extends AbstractTaskPredictor {

    @Override
    protected String getRequirements() {
        return "transformers\ntorch\n";
    }

    @Override
    protected String getPythonScript() {
        return """
            from transformers import AutoModelForSeq2SeqLM, AutoTokenizer
            from djl_python import Input, Output
            import json

            tokenizer = AutoTokenizer.from_pretrained(%s)
            model = AutoModelForSeq2SeqLM.from_pretrained(%s)

            def handle(inputs: Input):
                outputs = Output()
                if inputs.content.size() == 0:
                    return outputs  # the first call only loads the model
                try:
                    text = "translate English to French: " + inputs.get_as_string("data")
                    encoded = tokenizer(text, return_tensors="pt")
                    result = model.generate(**encoded, max_new_tokens=200)
                    answer = tokenizer.decode(result[0], skip_special_tokens=True)
                except Exception as e:
                    answer = json.dumps({"error": str(e)})
                outputs.add(answer, "data")
                return outputs
            """.formatted(pythonString(config.getModelId()),
                pythonString(config.getModelId()));
    }

    @Override
    protected Input prepareInput(Exchange exchange) throws Exception {
        Input input = new Input();
        input.add("data", exchange.getMessage().getMandatoryBody(byte[].class));
        return input;
    }

    @Override
    protected void processOutput(Exchange exchange, Output output) {
        String answer = output.getAsString("data");
        failOnPythonError(answer);
        exchange.getMessage().setBody(answer);
    }
}
```

```properties
camel.beans.translator = #class:com.example.Translator
```

**Java**

```java
from("direct:translate")
    .to("huggingface:custom?modelId=google-t5/t5-small"
        + "&predictorBean=translator")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:translate"/>
  <to uri="huggingface:custom?modelId=google-t5/t5-small&amp;
           predictorBean=translator"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:translate
      steps:
        - to:
            uri: huggingface:custom
            parameters:
              modelId: google-t5/t5-small
              predictorBean: translator
        - log:
            message: "${body}"
```

The Python function must be named `handle`. `failOnPythonError` makes the message fail when Python reports an error.

> **Note**
> A predictor bean belongs to one endpoint. Two endpoints that name the same singleton bean share one instance: each producer sets its endpoint on it and loads its model into it, so the last endpoint to start wins, and stopping either endpoint closes the model of the other. To use one bean definition for several endpoints, register it with prototype scope (such as `@Scope("prototype")` in Spring, or `bindAsPrototype` on the Camel registry), so each registry lookup gives a new instance.

## URI format

```
huggingface:task?modelId=model
```

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (25) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

Where _model_ is the model name hosted on Hugging Face and _task_ is one of [the tasks](#_supported_tasks).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Hugging Face endpoint is configured using URI syntax:

```
huggingface:task
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **task** (producer) | 
**Required** The task to run, such as text-classification or chat. The name is case insensitive, and a dash equals an underscore. CUSTOM, or any other name, needs the predictorBean option, whose bean then runs the task.

Enum values:

-   TEXT\_CLASSIFICATION
    
-   TEXT\_GENERATION
    
-   QUESTION\_ANSWERING
    
-   SUMMARIZATION
    
-   ZERO\_SHOT\_CLASSIFICATION
    
-   SENTENCE\_EMBEDDINGS
    
-   TEXT\_TO\_IMAGE
    
-   AUTOMATIC\_SPEECH\_RECOGNITION
    
-   TEXT\_TO\_SPEECH
    
-   CHAT
    
-   CUSTOM
    





 |  | HuggingFaceTask |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autoSelect** (producer) | Whether the zero-shot-classification task returns only the label with the highest score, as a String. If false, it returns a DJL Classifications with all the labels and their scores. | true | boolean |
| **device** (producer) | The device to run the model on, such as auto, cpu, cuda or mps. Most tasks give it to the Transformers pipeline as device\_map, where auto spreads the model over the available devices. sentence-embeddings and text-to-image use cuda for auto when it is available, else cpu. | auto | String |
| **maxChatHistories** (producer) | The maximum number of chat histories, one per memory ID, that the chat task keeps in memory. When there are more, the history that was updated least recently is evicted first. Zero or a negative value keeps them all. | 1000 | int |
| **maxHistoryMessages** (producer) | The maximum number of messages that the chat task keeps in a chat history, besides the system prompt. The oldest messages are dropped first, and the kept messages start with a user message, so an odd value keeps one message less. 0 keeps every message. 1 and negative values are rejected, as they would keep no reply. | 50 | int |
| **maxTokens** (producer) | The maximum number of new tokens that the model generates, as max\_new\_tokens, for the text-generation, summarization and chat tasks. | 512 | int |
| **memoryIdHeader** (producer) | The name of the header that holds the memory ID for the chat task. Each memory ID has its own chat history, so that several users can chat at the same time. A message without this header uses the memory ID default. | CamelChatMemoryId | String |
| **minLength** (producer) | The minimum length, in tokens, of the summary that the summarization task generates. | 30 | int |
| **modelId** (producer) | **Required** The ID of the model on the Hugging Face Hub, for example distilbert-base-uncased-finetuned-sst-2-english or Qwen/Qwen2.5-3B-Instruct. The model must support the task. |  | String |
| **modelLoadingTimeout** (producer) | The time in seconds that DJL waits for the Python process to start and load the model. With 0 or a negative value, DJL uses the MODEL\_LOADING\_TIMEOUT environment variable, or else 240 seconds. | \-1 | int |
| **multiLabel** (producer) | Whether the zero-shot-classification task scores each candidate label on its own, so that several labels can be true. If false, the scores of all the labels add up to 1. | false | boolean |
| **pooling** (producer) | Whether all requests share one Python process, which loads the model once and runs one request at a time. If false, each request starts a new Python process, which loads the model again, and stops it afterwards. | true | boolean |
| **predictorBean** (producer) | The name of a bean of type org.apache.camel.component.huggingface.tasks.TaskPredictor that runs the task instead of a built-in predictor. It is required for a task that is not built in. The producer fails to start if the registry has no such bean. A predictor bean belongs to one endpoint: to use one bean definition for several endpoints, register it with prototype scope, so each endpoint gets its own instance. |  | String |
| **predictTimeout** (producer) | The time in seconds that DJL waits for the Python process to answer one request. With 0 or a negative value, DJL uses the PREDICT\_TIMEOUT environment variable, or else 120 seconds. | \-1 | int |
| **revision** (producer) | The revision of the model on the Hugging Face Hub: a branch name, a tag name or a commit ID. | main | String |
| **systemPrompt** (producer) | The system message that the chat task puts first in a new chat history, for example You are a helpful assistant named Alan. |  | String |
| **temperature** (producer) | The sampling temperature for the text-generation, summarization and chat tasks. A higher value gives more random text. A value of 0 or less turns sampling off, so the model picks the most likely token each time. | 1 | float |
| **topK** (producer) | The number of labels with the highest scores that the text-classification task returns. | 5 | int |
| **userRole** (producer) | The role of the message that the chat task adds to the chat history from the message body. Set it to the role that the chat template of the model expects, for example human. | user | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **authToken** (security) | The Hugging Face user access token, needed to download gated or private models. When the oauthProfile option is set, the token that it obtains replaces this option. |  | String |
| **oauthProfile** (security) | OAuth profile name for obtaining an access token via the OAuth 2.0 Client Credentials grant. When set, the token is acquired from the configured identity provider and used as authToken. Requires camel-oauth on the classpath. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.huggingface.`

All 25 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autoSelect** (producer) | Whether the zero-shot-classification task returns only the label with the highest score, as a String. If false, it returns a DJL Classifications with all the labels and their scores. | true | boolean |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint uses a copy, in which its own options replace the values. |  | HuggingFaceConfiguration |
| **device** (producer) | The device to run the model on, such as auto, cpu, cuda or mps. Most tasks give it to the Transformers pipeline as device\_map, where auto spreads the model over the available devices. sentence-embeddings and text-to-image use cuda for auto when it is available, else cpu. | auto | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxChatHistories** (producer) | The maximum number of chat histories, one per memory ID, that the chat task keeps in memory. When there are more, the history that was updated least recently is evicted first. Zero or a negative value keeps them all. | 1000 | int |
| **maxHistoryMessages** (producer) | The maximum number of messages that the chat task keeps in a chat history, besides the system prompt. The oldest messages are dropped first, and the kept messages start with a user message, so an odd value keeps one message less. 0 keeps every message. 1 and negative values are rejected, as they would keep no reply. | 50 | int |
| **maxTokens** (producer) | The maximum number of new tokens that the model generates, as max\_new\_tokens, for the text-generation, summarization and chat tasks. | 512 | int |
| **memoryIdHeader** (producer) | The name of the header that holds the memory ID for the chat task. Each memory ID has its own chat history, so that several users can chat at the same time. A message without this header uses the memory ID default. | CamelChatMemoryId | String |
| **minLength** (producer) | The minimum length, in tokens, of the summary that the summarization task generates. | 30 | int |
| **modelId** (producer) | **Required** The ID of the model on the Hugging Face Hub, for example distilbert-base-uncased-finetuned-sst-2-english or Qwen/Qwen2.5-3B-Instruct. The model must support the task. |  | String |
| **modelLoadingTimeout** (producer) | The time in seconds that DJL waits for the Python process to start and load the model. With 0 or a negative value, DJL uses the MODEL\_LOADING\_TIMEOUT environment variable, or else 240 seconds. | \-1 | int |
| **multiLabel** (producer) | Whether the zero-shot-classification task scores each candidate label on its own, so that several labels can be true. If false, the scores of all the labels add up to 1. | false | boolean |
| **pooling** (producer) | Whether all requests share one Python process, which loads the model once and runs one request at a time. If false, each request starts a new Python process, which loads the model again, and stops it afterwards. | true | boolean |
| **predictorBean** (producer) | The name of a bean of type org.apache.camel.component.huggingface.tasks.TaskPredictor that runs the task instead of a built-in predictor. It is required for a task that is not built in. The producer fails to start if the registry has no such bean. A predictor bean belongs to one endpoint: to use one bean definition for several endpoints, register it with prototype scope, so each endpoint gets its own instance. |  | String |
| **predictTimeout** (producer) | The time in seconds that DJL waits for the Python process to answer one request. With 0 or a negative value, DJL uses the PREDICT\_TIMEOUT environment variable, or else 120 seconds. | \-1 | int |
| **revision** (producer) | The revision of the model on the Hugging Face Hub: a branch name, a tag name or a commit ID. | main | String |
| **systemPrompt** (producer) | The system message that the chat task puts first in a new chat history, for example You are a helpful assistant named Alan. |  | String |
| **temperature** (producer) | The sampling temperature for the text-generation, summarization and chat tasks. A higher value gives more random text. A value of 0 or less turns sampling off, so the model picks the most likely token each time. | 1 | float |
| **topK** (producer) | The number of labels with the highest scores that the text-classification task returns. | 5 | int |
| **userRole** (producer) | The role of the message that the chat task adds to the chat history from the message body. Set it to the role that the chat template of the model expects, for example human. | user | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **authToken** (security) | The Hugging Face user access token, needed to download gated or private models. When the oauthProfile option is set, the token that it obtains replaces this option. |  | String |
| **oauthProfile** (security) | OAuth profile name for obtaining an access token via the OAuth 2.0 Client Credentials grant. When set, the token is acquired from the configured identity provider and used as authToken. Requires camel-oauth on the classpath. |  | String |

## Message Headers

The Hugging Face component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelHuggingFaceOutput** (producer) Constant: [`OUTPUT`](https://javadoc.io/doc/org.apache.camel/camel-huggingface/latest/org/apache/camel/component/huggingface/HuggingFaceConstants.html#OUTPUT) | The result of the task, which the producer sets. It is the raw JSON for text-classification, sentence-embeddings and zero-shot-classification with autoSelect=false, the PNG bytes for text-to-image, the DJL Audio for text-to-speech, and else the same text as the body. |  | Object |
| **CamelChatClearHistory** (producer) Constant: [`CLEAR_HISTORY`](https://javadoc.io/doc/org.apache.camel/camel-huggingface/latest/org/apache/camel/component/huggingface/HuggingFaceConstants.html#CLEAR_HISTORY) | For the chat task, clears the stored conversation history of the current memory id before the request is built. The memory id is read from the header named by the memoryIdHeader option. |  | Boolean |
| **CamelChatMemoryId** (producer) Constant: [`MEMORY_ID`](https://javadoc.io/doc/org.apache.camel/camel-huggingface/latest/org/apache/camel/component/huggingface/HuggingFaceConstants.html#MEMORY_ID) | For the chat task, the memory id of the conversation: each memory id has its own chat history. Read from the header that the memoryIdHeader option names, which is this one by default; a message without it uses the memory id default. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-huggingface/latest/org/apache/camel/component/huggingface/HuggingFaceConstants.html#CONTENT_TYPE) | The content type of the result. The text-to-image task sets it to image/png, and the text-to-speech task removes it, as its body is a DJL Audio and not encoded audio bytes. |  | String |

## Message Body

The message body at each side of the Hugging Face component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text` | Most tasks take the text as a String, and fail on bytes or a stream: the text to classify, the prompt, or the text to summarize or speak. question-answering takes a DJL QAInput, zero-shot-classification a List or array of Strings with the text first and then the labels, sentence-embeddings a String or a List or array of them, and automatic-speech-recognition a DJL Audio. chat converts the body to the text of the user message, and a null body sends the history alone. With predictorBean, the predictor bean reads the body.
-   With `task=QUESTION_ANSWERING`: `pojo` (`ai.djl.modality.nlp.qa.QAInput`)
    
-   With `task=ZERO_SHOT_CLASSIFICATION`: `list`
    
-   With `task=SENTENCE_EMBEDDINGS`: `text` or `list`
    
-   With `task=AUTOMATIC_SPEECH_RECOGNITION`: `pojo` (`ai.djl.modality.audio.Audio`)
    
-   With `task=CHAT`: `text`, `bytes`, `stream`, `file` or `null`
    
-   With `task=CUSTOM`: `any`
    

Not known when `predictorBean` is set.

 |
| **Producer output** | `text` | The result as text for text-generation, question-answering (the answer), summarization, automatic-speech-recognition (the transcript) and chat (the reply). text-classification gives DJL Classifications, as zero-shot-classification does with autoSelect=false (else the best label as text); sentence-embeddings a float\[\]\[\] with a vector per sentence, text-to-image the PNG image as bytes, and text-to-speech a DJL Audio. The CamelHuggingFaceOutput header has the result too, as the raw JSON for the classifications and the embeddings.

-   With `task=TEXT_CLASSIFICATION`: `pojo` (`ai.djl.modality.Classifications`)
    
-   With `task=TEXT_GENERATION`: `text` (`java.lang.String`)
    
-   With `task=QUESTION_ANSWERING`: `text` (`java.lang.String`)
    
-   With `task=SUMMARIZATION`: `text` (`java.lang.String`)
    
-   With `task=ZERO_SHOT_CLASSIFICATION`: `text` (`java.lang.String`)
    
-   With `task=SENTENCE_EMBEDDINGS`: `list` (`float[][]`)
    
-   With `task=TEXT_TO_IMAGE`: `bytes` (`byte[]`)
    
-   With `task=AUTOMATIC_SPEECH_RECOGNITION`: `text` (`java.lang.String`)
    
-   With `task=TEXT_TO_SPEECH`: `pojo` (`ai.djl.modality.audio.Audio`)
    
-   With `task=CHAT`: `text` (`java.lang.String`)
    
-   With `task=CUSTOM`: `unknown`
    
-   With `autoSelect=false`: `pojo` (`ai.djl.modality.Classifications`)
    

Not known when `predictorBean` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).