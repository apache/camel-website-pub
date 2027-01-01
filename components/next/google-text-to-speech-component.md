# Google Cloud Text To Speech

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Turn text into speech. Google reads your text aloud, and you get an audio file.

-   **Category**: Cloud, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-text-to-speech.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-text-to-speech</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-text-to-speech-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-text-to-speech` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (10) | [Component Options](#_generated_component) (2) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Example

This route makes an MP3 file of each text file:

**Java**

```java
from("file:texts")
    .to("google-text-to-speech:synthesize?languageCode=en-GB"
        + "&audioEncoding=MP3")
    .to("file:audio?fileName=${file:name.noext}.mp3");
```

**XML**

```xml
<route>
  <from uri="file:texts"/>
  <to uri="google-text-to-speech:synthesize?languageCode=en-GB&amp;audioEncoding=MP3"/>
  <to uri="file:audio?fileName=${file:name.noext}.mp3"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:texts
      steps:
        - to:
            uri: google-text-to-speech:synthesize
            parameters:
              languageCode: en-GB
              audioEncoding: MP3
        - to:
            uri: file:audio
            parameters:
              fileName: "${file:name.noext}.mp3"
```

The body is the text. After the call, it is the audio, as bytes.

## Login

On Google Cloud, such as on GKE or Cloud Run, you need no setting. Camel takes the service account of the place where it runs. On your own machine, it takes your user, after `gcloud auth application-default login`.

Everywhere else, use the key file of a service account:

```bash
export GOOGLE_APPLICATION_CREDENTIALS=/etc/camel/google-key.json
```

Or set the option `serviceAccountKey=file:/etc/camel/google-key.json` on each endpoint. See [Login](google-summary.md#_login) on the Google page for more ways, such as from another cloud without a key file.

## The Voice

 
| Option | What it does |
| --- | --- |
| `languageCode=fr-FR` | The language. The default is `en-US` |
| `voiceName=fr-FR-Wavenet-A` | One voice of this language. See the [list of voices](https://cloud.google.com/text-to-speech/docs/list-voices-and-types), where you can also hear them |
| `speakingRate=1.2` | Faster (above 1) or slower (below 1) |
| `pitch=-2.0` | Higher (above 0) or lower (below 0) |
| `audioEncoding=OGG_OPUS` | The format. Others are `MP3` and `LINEAR16` (WAV) |

To get the names of the voices in your route, use the operation `listVoices`:

**Java**

```java
from("direct:voices")
    .to("google-text-to-speech:listVoices?languageCode=fr-FR")
    .split(body())
        .log("${body.name}");
```

**XML**

```xml
<route>
  <from uri="direct:voices"/>
  <to uri="google-text-to-speech:listVoices?languageCode=fr-FR"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.name}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:voices
      steps:
        - to:
            uri: google-text-to-speech:listVoices
            parameters:
              languageCode: fr-FR
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.name}"
```

Without `languageCode`, you get the voices of all languages.

## More Control

-   **For settings that have no option**, such as text with pauses (SSML), set `pojoRequest=true`. Then the body is the request of the Google library: a `SynthesizeSpeechRequest`, or a `ListVoicesRequest` for `listVoices`. Camel does not use the other options then.
    
-   **To choose the operation in the route**, set the header `CamelGoogleCloudTextToSpeechOperation`.
    
-   **For other settings of the connection**, make a `TextToSpeechClient` bean, and use it with `client=#myClient`.
    

_Java-only: speech with a pause, as SSML_

```java
from("direct:ssml")
    .process(e -> e.getMessage().setBody(
        SynthesizeSpeechRequest.newBuilder()
            .setInput(SynthesisInput.newBuilder().setSsml(
                "<speak>One<break time='1s'/>two</speak>"))
            .setVoice(VoiceSelectionParams.newBuilder()
                .setLanguageCode("en-GB"))
            .setAudioConfig(AudioConfig.newBuilder()
                .setAudioEncoding(AudioEncoding.MP3))
            .build()))
    .to("google-text-to-speech:synthesize?pojoRequest=true")
    .to("file:audio?fileName=pause.mp3");
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Cloud Text To Speech endpoint is configured using URI syntax:

```
google-text-to-speech:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (common) | **Required** The operation to perform: synthesize turns the text of the message body into audio, listVoices lists the voices that the service supports. The CamelGoogleCloudTextToSpeechOperation header overrides it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **serviceAccountKey** (common) | The service account key file (JSON) used to create the TextToSpeechClient. It is loaded as a resource with the classpath:, file:, http: or https: prefix, or base64: followed by the Base64 encoded content of the file. A value without a prefix is looked up on the classpath first, then in the file system. When not set, the Application Default Credentials are used, for example from the GOOGLE\_APPLICATION\_CREDENTIALS environment variable. Not used when the client option is set. |  | String |
| **audioEncoding** (producer) | The encoding of the audio that synthesize returns, as the name of an AudioEncoding constant (case-sensitive): MP3, OGG\_OPUS, LINEAR16, MULAW or ALAW (these three with a WAV header), PCM (16-bit linear PCM without a header) or M4A. | MP3 | String |
| **languageCode** (producer) | The BCP-47 language tag of the voice, such as en-US or fr-FR. For synthesize it is the language code of the VoiceSelectionParams; the service may pick a voice of another region (or a close language) when it has no voice for this one. For listVoices it returns only the voices that can speak this language, and only when the option is set: the default en-US applies to synthesize, and without the option listVoices returns the voices of all languages. | en-US | String |
| **pitch** (producer) | The change of the speaking pitch of synthesize, in semitones from -20.0 to 20.0. When not set (or 0.0), the native pitch of the voice is used. |  | Double |
| **pojoRequest** (producer) | Whether the message body is the request of the Google Cloud SDK: a SynthesizeSpeechRequest for synthesize (for example to send SSML in the SynthesisInput) or a ListVoicesRequest for listVoices. The languageCode, voiceName, audioEncoding, speakingRate and pitch options are not used then. | false | boolean |
| **speakingRate** (producer) | The speaking rate of synthesize, from 0.25 to 2.0: 1.0 is the native speed of the voice, 2.0 twice as fast and 0.5 half as fast. When not set (or 0.0), the native speed is used; other values outside the range fail the request. |  | Double |
| **voiceName** (producer) | The name of the voice for synthesize, such as en-US-Wavenet-D, as returned by listVoices. When not set, the service chooses a voice for the language in the languageCode option. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | **Autowired** The TextToSpeechClient to use, instead of a client that the endpoint creates from the serviceAccountKey option. Camel does not close this client when the endpoint stops. |  | TextToSpeechClient |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-text-to-speech.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Google Cloud Text To Speech component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleCloudTextToSpeechOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-google-text-to-speech/latest/org/apache/camel/component/google/texttospeech/GoogleCloudTextToSpeechConstants.html#OPERATION) | 
The operation to perform, which overrides the operation of the endpoint URI.

Enum values:

-   synthesize
    
-   listVoices
    





 |  | GoogleCloudTextToSpeechOperations |
| **CamelGoogleCloudTextToSpeechResponseObject** (producer) Constant: [`RESPONSE_OBJECT`](https://javadoc.io/doc/org.apache.camel/camel-google-text-to-speech/latest/org/apache/camel/component/google/texttospeech/GoogleCloudTextToSpeechConstants.html#RESPONSE_OBJECT) | The SynthesizeSpeechResponse of the synthesize operation, whose audio content is also the message body. Not set by listVoices. |  | SynthesizeSpeechResponse |

## Message Body

The message body at each side of the Google Cloud Text To Speech component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The text to speak for synthesize: bytes, a stream or a file are read as text, a Map or a POJO is spoken as its toString(), so take the text out of it first, and no body fails. listVoices does not use the body. With pojoRequest=true the request of the Google Cloud SDK for the operation: a SynthesizeSpeechRequest for synthesize, a ListVoicesRequest for listVoices; another body fails.

-   With `operation=synthesize`: `text`, `bytes`, `stream` or `file`
    
-   With `operation=listVoices`: `any`
    
-   With `pojoRequest=true`: `pojo`
    





 |
| **Producer output** | `bytes` or `list` | 

The audio of synthesize as bytes, in the audioEncoding option (MP3 by default), with the SynthesizeSpeechResponse in the CamelGoogleCloudTextToSpeechResponseObject header. The List of the voices for listVoices: of the language in the languageCode option when it is set, of all languages when it is not, and with pojoRequest=true of the ListVoicesRequest.

-   With `operation=synthesize`: `bytes` (`byte[]`)
    
-   With `operation=listVoices`: `list` (`java.util.List<com.google.cloud.texttospeech.v1.Voice>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).