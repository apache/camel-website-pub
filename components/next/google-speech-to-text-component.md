# Google Cloud Speech To Text

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Turn speech into text. You give Google a short audio file, and get the words in it.

-   **Category**: Cloud, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-speech-to-text.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-speech-to-text</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-speech-to-text-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-speech-to-text` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (9) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Example

This route writes the words of each audio file into a text file:

**Java**

```java
from("file:audio?include=.*.wav")
    .to("google-speech-to-text:recognize?languageCode=en-GB"
        + "&encoding=LINEAR16&sampleRateHertz=16000")
    .to("file:texts?fileName=${file:name.noext}.txt");
```

**XML**

```xml
<route>
  <from uri="file:audio?include=.*.wav"/>
  <to uri="google-speech-to-text:recognize?languageCode=en-GB&amp;encoding=LINEAR16&amp;sampleRateHertz=16000"/>
  <to uri="file:texts?fileName=${file:name.noext}.txt"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:audio
      parameters:
        include: ".*.wav"
      steps:
        - to:
            uri: google-speech-to-text:recognize
            parameters:
              languageCode: en-GB
              encoding: LINEAR16
              sampleRateHertz: 16000
        - to:
            uri: file:texts
            parameters:
              fileName: "${file:name.noext}.txt"
```

The body is the audio: a file, bytes or a stream. After the call, it is the text. The whole answer of Google is in the header `GoogleCloudSpeechToTextResponseObject`.

## Login

On Google Cloud, such as on GKE or Cloud Run, you need no setting. Camel takes the service account of the place where it runs. On your own machine, it takes your user, after `gcloud auth application-default login`.

Everywhere else, use the key file of a service account:

```properties
camel.component.google-speech-to-text.service-account-key = file:/etc/camel/google-key.json
```

See [Login](google-summary.md#_login) on the Google page for more ways, such as from another cloud without a key file.

## The Audio

 
| Option | What to set |
| --- | --- |
| `languageCode=fr-FR` | The language of the speech. The default is `en-US`. Google does not guess it, and a wrong one gives wrong words |
| `encoding=FLAC` | The format of the audio. The default is `LINEAR16`, for WAV files. Others are `FLAC`, `OGG_OPUS` and `MP3` |
| `sampleRateHertz=16000` | The same number as in the audio file. For WAV and FLAC files, you can leave it out, as Google reads it from the file |

-   **The audio can have at most one minute.** This is a limit of Google for this kind of call. Cut longer audio into parts.
    
-   **For settings that have no option**, such as names and words that are special for you, set `pojoRequest=true`. Then the body is a `RecognizeRequest` of the Google library, and Camel does not use the other options.
    
-   **For other settings of the connection**, make a `SpeechClient` bean, and use it with `client=#myClient`.
    

_Java-only: help Google with special words_

```java
from("file:audio?include=.*.wav")
    .process(e -> e.getMessage().setBody(
        RecognizeRequest.newBuilder()
            .setConfig(RecognitionConfig.newBuilder()
                .setLanguageCode("en-GB")
                .addSpeechContexts(SpeechContext.newBuilder()
                    .addPhrases("Apache Camel")))
            .setAudio(RecognitionAudio.newBuilder().setContent(
                ByteString.copyFrom(e.getMessage().getBody(byte[].class))))
            .build()))
    .to("google-speech-to-text:recognize?pojoRequest=true")
    .log("${body}");
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Cloud Speech To Text endpoint is configured using URI syntax:

```
google-speech-to-text:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (common) | 
**Required** The operation to perform. The only operation is recognize, which sends the audio in one synchronous call, so it suits short audio (the service accepts up to one minute). The CamelGoogleCloudSpeechToTextOperation header overrides it, and with pojoRequest=true it is ignored.

Enum values:

-   recognize
    





 |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **serviceAccountKey** (common) | The service account key file (JSON) used to create the SpeechClient. It is loaded as a resource with the classpath:, file:, http: or https: prefix, and a value without a prefix is read from the classpath. When not set, the Application Default Credentials are used, for example from the GOOGLE\_APPLICATION\_CREDENTIALS environment variable. Not used when the client option is set. |  | String |
| **encoding** (producer) | 
The encoding of the audio in the message body, as a name of the RecognitionConfig.AudioEncoding enum: ENCODING\_UNSPECIFIED, LINEAR16, FLAC, MULAW, AMR, AMR\_WB, OGG\_OPUS, SPEEX\_WITH\_HEADER\_BYTE, MP3 or WEBM\_OPUS. Use ENCODING\_UNSPECIFIED to let the service read the encoding from the header of a FLAC or WAV file. Google documents MP3 as available only in the v1p1beta1 API, while this component calls the v1 API.

Enum values:

-   ENCODING\_UNSPECIFIED
    
-   LINEAR16
    
-   FLAC
    
-   MULAW
    
-   AMR
    
-   AMR\_WB
    
-   OGG\_OPUS
    
-   SPEEX\_WITH\_HEADER\_BYTE
    
-   MP3
    
-   WEBM\_OPUS
    





 | LINEAR16 | String |
| **languageCode** (producer) | The language of the speech in the audio, as a BCP-47 language tag such as en-US or fr-FR. | en-US | String |
| **pojoRequest** (producer) | Whether the message body is a RecognizeRequest of the Google Cloud SDK, which is sent as it is. The request then carries the audio and its RecognitionConfig, so the operation, encoding, sampleRateHertz and languageCode options and the operation header are not used. | false | boolean |
| **sampleRateHertz** (producer) | The sample rate in Hertz of the audio in the message body, from 8000 to 48000. When not set, no rate is sent, which works for FLAC and WAV files that carry it in their header. The service requires it for the other encodings. |  | Integer |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | **Autowired** The SpeechClient to use for the calls. When not set, a single SpeechClient in the registry is used, otherwise the endpoint creates one with the serviceAccountKey or the Application Default Credentials and closes it when it stops. A client that is set or autowired is not closed by the endpoint. |  | SpeechClient |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-speech-to-text.`

All 9 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The component configuration. |  | GoogleCloudSpeechToTextConfiguration |
| **serviceAccountKey** (common) | The service account key file (JSON) used to create the SpeechClient. It is loaded as a resource with the classpath:, file:, http: or https: prefix, and a value without a prefix is read from the classpath. When not set, the Application Default Credentials are used, for example from the GOOGLE\_APPLICATION\_CREDENTIALS environment variable. Not used when the client option is set. |  | String |
| **encoding** (producer) | 
The encoding of the audio in the message body, as a name of the RecognitionConfig.AudioEncoding enum: ENCODING\_UNSPECIFIED, LINEAR16, FLAC, MULAW, AMR, AMR\_WB, OGG\_OPUS, SPEEX\_WITH\_HEADER\_BYTE, MP3 or WEBM\_OPUS. Use ENCODING\_UNSPECIFIED to let the service read the encoding from the header of a FLAC or WAV file. Google documents MP3 as available only in the v1p1beta1 API, while this component calls the v1 API.

Enum values:

-   ENCODING\_UNSPECIFIED
    
-   LINEAR16
    
-   FLAC
    
-   MULAW
    
-   AMR
    
-   AMR\_WB
    
-   OGG\_OPUS
    
-   SPEEX\_WITH\_HEADER\_BYTE
    
-   MP3
    
-   WEBM\_OPUS
    





 | LINEAR16 | String |
| **languageCode** (producer) | The language of the speech in the audio, as a BCP-47 language tag such as en-US or fr-FR. | en-US | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **pojoRequest** (producer) | Whether the message body is a RecognizeRequest of the Google Cloud SDK, which is sent as it is. The request then carries the audio and its RecognitionConfig, so the operation, encoding, sampleRateHertz and languageCode options and the operation header are not used. | false | boolean |
| **sampleRateHertz** (producer) | The sample rate in Hertz of the audio in the message body, from 8000 to 48000. When not set, no rate is sent, which works for FLAC and WAV files that carry it in their header. The service requires it for the other encodings. |  | Integer |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **client** (advanced) | **Autowired** The SpeechClient to use for the calls. When not set, a single SpeechClient in the registry is used, otherwise the endpoint creates one with the serviceAccountKey or the Application Default Credentials and closes it when it stops. A client that is set or autowired is not closed by the endpoint. |  | SpeechClient |

## Message Headers

The Google Cloud Speech To Text component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleCloudSpeechToTextOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-google-speech-to-text/latest/org/apache/camel/component/google/speechtotext/GoogleCloudSpeechToTextConstants.html#OPERATION) | 
The operation to perform, which overrides the operation of the endpoint URI. The only operation is recognize. Not used when pojoRequest=true.

Enum values:

-   recognize
    





 |  | GoogleCloudSpeechToTextOperations |
| **CamelGoogleCloudSpeechToTextResponseObject** (producer) Constant: [`RESPONSE_OBJECT`](https://javadoc.io/doc/org.apache.camel/camel-google-speech-to-text/latest/org/apache/camel/component/google/speechtotext/GoogleCloudSpeechToTextConstants.html#RESPONSE_OBJECT) | The RecognizeResponse returned by the service, with all the results and alternatives. The message body holds only the best alternative of each result. |  | RecognizeResponse |

## Message Body

The message body at each side of the Google Cloud Speech To Text component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `bytes`, `stream` or `file` | 
The audio to transcribe, sent inline in the encoding and sample rate of the encoding and sampleRateHertz options (LINEAR16 by default). A stream or a file is read into bytes and a String is sent as its bytes, a Map, a POJO or no body fails. With pojoRequest=true a RecognizeRequest of the Google Cloud SDK: another body fails.

-   With `pojoRequest=true`: `pojo` (`com.google.cloud.speech.v1.RecognizeRequest`)
    





 |
| **Producer output** | `text` (`java.lang.String`) | The transcript: the best alternative of each result, one line per result, or an empty String when nothing is recognized, also with pojoRequest=true. The RecognizeResponse is in the CamelGoogleCloudSpeechToTextResponseObject header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).