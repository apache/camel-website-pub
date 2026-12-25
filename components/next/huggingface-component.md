# Hugging Face

**Since Camel 4.19**

**Only producer is supported**

The **Hugging Face** (HF) component provides an opinionated integration with Hugging Face models for various AI tasks, such as text classification, generation, and audio processing. It uses [Deep Java Library](https://djl.ai/)'s Python engine to run Hugging Face’s Transformers library in a Python subprocess, allowing easy access to HF pipelines. The Python environment needs to be setup before using the component.

This component is made to allow users to hit the ground running with HF models. If high-throughput/low-latency or the Python subprocess is an issue, users are encouraged to use the **camel-djl** for a more Java native approach.

To use the HF component, Maven users will need to add the following dependency to their `pom.xml`:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-huggingface</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

huggingface:task?modelId=model

Where _model_ is the model name hosted on Hugging Face and _task_ is one of the supported HF task listed below. For example, to use the [Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct) model with the _chat_ task:

Object detection

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start-chat")
    .to("huggingface:chat?modelId=Qwen/Qwen2.5-3B-Instruct");
```

```xml
<route>
  <from uri="direct:start-chat"/>
  <to uri="huggingface:chat?modelId=Qwen/Qwen2.5-3B-Instruct"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start-chat
      steps:
        - to:
            uri: huggingface:chat
            parameters:
              modelId: Qwen/Qwen2.5-3B-Instruct
```

### Supported Tasks

The component supports the following tasks:

    
| Task | Input Type | Output Type | Options | Models |
| --- | --- | --- | --- | --- |
| text-classification | String (text to classify) | _ai.djl.modality.Classifications_ | revision, device | Classification-tuned models (e.g., distilbert-base-uncased-finetuned-sst-2-english for sentiment, roberta-large for multi-label) |
| text-generation | String (prompt) | String (generated text) | revision, device, maxTokens, temperature | Generative models (e.g., gpt2 for completion, mistralai/Mistral-7B-Instruct-v0.2 for instruct-tuned generation) |
| question-answering | QAInput | String (extracted answer) | revision, device | QA-tuned models (e.g., distilbert-base-cased-distilled-squad for extractive QA, deepset/roberta-base-squad2 for robust Q&A) |
| summarization | String (text to summarize) | String (summary text) | revision, device, minLength, maxTokens, temperature | Summarization-tuned models (e.g., facebook/bart-large-cnn for abstractive summarization, t5-small for translation-like summarization) |
| zero-shot-classification | String\[\] or List<String> \[text, label1, label2, …​\] | String (best label), or _ai.djl.modality.Classifications_ with autoSelect=false | revision, device, multiLabel, autoSelect | NLI-based zero-shot models (e.g., facebook/bart-large-mnli for general zero-shot, joeddav/deberta-v3-large-zeroshot-v1 for multi-label) |
| sentence-embeddings | String\[\], List<String> or String (sentences to embed) | float\[\]\[\] (2D embedding tensor: batch × dimension) | revision, device | Embedding-tuned models (e.g., sentence-transformers/all-MiniLM-L6-v2) |
| text-to-image | String (prompt) | byte\[\] (PNG image bytes) | revision, device | Diffusion-based generation models (e.g., CompVis/stable-diffusion-v1-4 for general images, runwayml/stable-diffusion-v1-5 for improved quality) |
| automatic-speech-recognition | _ai.djl.modality.audio.Audio_ (the waveform) | String (transcribed text) | revision, device | ASR-tuned models (e.g., facebook/wav2vec2-base-960h) |
| text-to-speech | String (text prompt) | _ai.djl.modality.audio.Audio_ | revision, device | TTS-tuned models (e.g., facebook/mms-tts-eng for English TTS, microsoft/speecht5\_tts for multi-speaker) |
| chat | String (user message) | String (LLM response) | revision, device, maxTokens, temperature, systemPrompt, userRole, memoryIdHeader, maxChatHistories, maxHistoryMessages | Instruct-tuned/chat models (e.g., mistralai/Mistral-7B-Instruct-v0.2 for conversational, microsoft/Phi-3-mini-4k-instruct for efficient chat) |
| custom | TBD | TBD | predictorBean (required), revision, device | Any HF model compatible with the custom predictor bean (e.g., Helsinki-NLP/opus-mt-en-fr for translation, distilgpt2 for custom generation) |

A task fails with a `RuntimeCamelException` when its Python handler reports an error, which the handler does by returning a JSON object with the single field `error`. Any other output is the result, also a text or a JSON that has the word `error` in it. A task with no output fails too. A custom predictor (the `predictorBean` option) fails on the error payload only when its `processOutput` calls `failOnPythonError`, as shown in the custom task example below.

The text-to-speech task gives the waveform as a DJL `Audio`, not as encoded audio bytes, so it removes the `Content-Type` header from the message.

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

The Hugging Face component supports the following options which are listed below.

   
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

## Endpoint Options

The Hugging Face endpoint is configured using URI syntax:

huggingface:task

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

## Authentication

To download gated or private models, set the `authToken` option to a Hugging Face user access token.

The producer writes a Python handler for the task into a temporary directory, which only the user that runs Camel can read, and runs it with the DJL Python engine. The directory is removed when the producer stops. The `authToken` is not written into the handler: it is given to the Python process as the `HF_TOKEN` environment variable. The token must not contain a comma.

> **Note**
> DJL logs the options of the Python engine at DEBUG level, including the environment variables, so the token is written to the log when the `ai.djl.python.engine` logger is at DEBUG. Keep that logger above DEBUG in production.

## OAuth Authentication

When accessing private or gated models behind an OAuth-protected endpoint, set the `oauthProfile` parameter to acquire an access token via the OAuth 2.0 Client Credentials grant. The token is used as the `authToken` at producer startup, before the DJL model loader runs. This requires `camel-oauth` on the classpath.

> **Note**
> The token is only needed during model download at startup. Once the model is loaded, inference runs locally and no further calls to Hugging Face are made, so a token that expires after the route starts does not affect inference.

```properties
camel.oauth.hf.client-id=my-client
camel.oauth.hf.client-secret=my-secret
camel.oauth.hf.token-endpoint=https://idp.example.com/token
```

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:chat")
    .to("huggingface:chat?modelId=mistralai/Mistral-7B-Instruct-v0.2&oauthProfile=hf");
```

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="huggingface:chat?modelId=mistralai/Mistral-7B-Instruct-v0.2&amp;oauthProfile=hf"/>
</route>
```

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

## Examples

Classify sentiment of text:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("huggingface:text-classification?modelId=modelId=cardiffnlp/twitter-roberta-base-sentiment-latest&topK=2")
    .to("log:result");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="huggingface:text-classification?modelId=modelId=cardiffnlp/twitter-roberta-base-sentiment-latest&amp;topK=2"/>
  <to uri="log:result"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: huggingface:text-classification
            parameters:
              modelId: "cardiffnlp/twitter-roberta-base-sentiment-latest"
              topK: 2
        - to:
            uri: log:result
```

```cmd
Input : "I love this movie!"
Output : DJL Classifications [{"className" : "positive","probability" : 0.9847}, {"className" : "neutral", "probability" : 0.01182}]
```

Chat Example

Simple chat route with automatic history:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start-chat")
    .to("huggingface:chat?modelId=mistralai/Mistral-7B-Instruct-v0.2&systemPrompt=You are a helpful assistant&maxTokens=100&temperature=0.7")
    .to("log:response");
```

```xml
<route>
  <from uri="direct:start-chat"/>
  <to uri="huggingface:chat?modelId=mistralai/Mistral-7B-Instruct-v0.2&amp;systemPrompt=You are a helpful assistant&amp;maxTokens=100&amp;temperature=0.7"/>
  <to uri="log:response"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start-chat
      steps:
        - to:
            uri: huggingface:chat
            parameters:
              modelId: mistralai/Mistral-7B-Instruct-v0.2
              systemPrompt: You are a helpful assistant
              maxTokens: 100
              temperature: 0.7
        - to:
            uri: log:response
```

Send multiple messages to "direct:start-chat" — history is maintained automatically.

The chat task keeps the history of each conversation in memory, keyed by the `CamelChatMemoryId` header (the header named by the `memoryIdHeader` option), or `default` when the header is not set. It keeps at most `maxChatHistories` histories (1000 by default); when there are more, the history that was updated least recently is evicted first. The `maxHistoryMessages` option limits the messages of each history (50 by default, `0` for no limit, and at least 2 otherwise): the oldest messages are dropped first, the system prompt is kept, and the kept messages start with a user message, so an odd value keeps one message less. For long-running conversations, keep `maxHistoryMessages` within what the context of the model can take: a history that outgrows it makes every message of that conversation fail until the history is cleared. Set the `CamelChatClearHistory` header to `true` to clear the history of the conversation before the message is sent. The messages of one conversation are processed one at a time, so each message sees the history of the message before it, also when a concurrent consumer receives them; messages of different conversations are not held up by each other.

Custom Task

For a custom task (e.g., _translation_): Define a custom predictor bean in your application or test:

_Java-only: defining a custom predictor bean_

```java
public class TranslationPredictor extends AbstractTaskPredictor {
    // Implement

    @Override
    protected void processOutput(Exchange exchange, Output output) throws Exception {
        String result = output.getAsString("data");
        // fails on the error payload of the Python handler, or when there is no output
        failOnPythonError(result);
        exchange.getMessage().setBody(result);
    }
}

@Bean
public TranslationPredictor myCustomPredictor() {
    return new TranslationPredictor();
}
```

> **Note**
> A predictor bean belongs to one endpoint. Two endpoints that name the same singleton bean share one instance: each producer sets its endpoint on it and loads its model into it, so the last endpoint to start wins, and stopping either endpoint closes the model of the other. To use one bean definition for several endpoints, register it with prototype scope (such as `@Scope("prototype")` in Spring, or `bindAsPrototype` on the Camel registry), so each registry lookup gives a new instance.

Route:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start-custom")
    .to("huggingface:custom?modelId=Helsinki-NLP/opus-mt-en-fr&predictorBean=myCustomPredictor")
    .to("log:translated");
```

```xml
<route>
  <from uri="direct:start-custom"/>
  <to uri="huggingface:custom?modelId=Helsinki-NLP/opus-mt-en-fr&amp;predictorBean=myCustomPredictor"/>
  <to uri="log:translated"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start-custom
      steps:
        - to:
            uri: huggingface:custom
            parameters:
              modelId: Helsinki-NLP/opus-mt-en-fr
              predictorBean: myCustomPredictor
        - to:
            uri: log:translated
```

This allows extending the component for most HF tasks.

When using a large model for the first time, downloading can take some time so make sure to set the _modelLoadingTimeout_ option (in seconds, default is 240).

When performing a computationally expensive task, make sure to set the _predictTimeout_ option (in seconds, default is 120).

For more examples, see the tests in the source code. For questions or contributions, checkout the Apache Camel community.