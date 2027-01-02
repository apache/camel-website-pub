# OpenAI - Speech and Text

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to OpenAI](../openai-component.md)

Turn speech into text, and text into speech. Use OpenAI, or a server on your own machine.

> **Important**
> OpenAI stops most of its audio models in the beginning of 2027:
>
> -   January 6: all models for speech (`tts-1`, `tts-1-hd`, `gpt-4o-mini-tts`)
>     
> -   February 26: translation, and the models `whisper-1` and `gpt-4o-*transcribe*`
>     
>
> For speech to text, `gpt-transcribe` stays. For all others, use a server such as [Speaches](https://github.com/speaches-ai/speaches). It is free, and runs on your own machine.

## Speech to Text

**Java**

```java
from("file:calls")
    .to("openai:audio-transcription?audioModel=gpt-transcribe")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="file:calls"/>
  <to uri="openai:audio-transcription?audioModel=gpt-transcribe"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:calls
      steps:
        - to:
            uri: openai:audio-transcription
            parameters:
              audioModel: gpt-transcribe
        - log:
            message: "${body}"
```

The body is the file, a stream or bytes. It can be `mp3`, `mp4`, `m4a`, `wav`, `webm`, `ogg` or `flac`. The answer is the text.

### On Your Own Machine

Start Speaches, and let it load a model for each direction:

```bash
docker run -d -p 8000:8000 ghcr.io/speaches-ai/speaches:latest-cpu
curl -X POST http://localhost:8000/v1/models/Systran/faster-whisper-small
curl -X POST http://localhost:8000/v1/models/speaches-ai/Kokoro-82M-v1.0-ONNX
```

Then set its address and the model for all routes:

```properties
camel.component.openai.base-url = http://localhost:8000/v1
camel.component.openai.audio-model = Systran/faster-whisper-small
```

On a Mac, [MLX Audio](https://github.com/Blaizzy/mlx-audio) also works. Some servers want the path of a folder as the name of the model.

## Subtitles and Times

This makes a file with subtitles for each video:

**Java**

```java
from("file:videos")
    .to("openai:audio-transcription?audioModel=Systran/faster-whisper-small"
        + "&baseUrl=http://localhost:8000/v1&audioResponseFormat=srt")
    .to("file:subtitles?fileName=${file:name.noext}.srt");
```

**XML**

```xml
<route>
  <from uri="file:videos"/>
  <to uri="openai:audio-transcription?audioModel=Systran/faster-whisper-small&amp;
           baseUrl=http://localhost:8000/v1&amp;audioResponseFormat=srt"/>
  <to uri="file:subtitles?fileName=${file:name.noext}.srt"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:videos
      steps:
        - to:
            uri: openai:audio-transcription
            parameters:
              audioModel: Systran/faster-whisper-small
              baseUrl: http://localhost:8000/v1
              audioResponseFormat: srt
        - to:
            uri: file:subtitles
            parameters:
              fileName: "${file:name.noext}.srt"
```

 
| audioResponseFormat | What you get |
| --- | --- |
| `json`, `text` | The text |
| `srt`, `vtt` | Subtitles, with the time of each line |
| `verbose_json` | The text, and the headers `CamelOpenAIAudioDuration` and `CamelOpenAIAudioDetectedLanguage`. For the time of each word, also set `audioTimestampGranularities=word` and `storeFullResponse=true` |
| `diarized_json` | The text, and who said what, in the header `CamelOpenAIAudioDiarizedSegments`. Only with `gpt-4o-transcribe-diarize` |

`gpt-transcribe` only gives `json` and `text`.

## Get Better Texts

A model does not know your names and words. Tell it what it will hear:

  
| For gpt-transcribe | For other models | What it does |
| --- | --- | --- |
| `audioKeywords=Camel,Kafka` | `audioPrompt` | Words and names that come up |
| `audioLanguages=da,en` | `audioLanguage=da` | The languages that are spoken |

## Text to Speech

The body is the text, and then the sound:

**Java**

```java
from("direct:speak")
    .to("openai:audio-speech?speechModel=speaches-ai/Kokoro-82M-v1.0-ONNX"
        + "&speechVoice=af_heart&baseUrl=http://localhost:8000/v1")
    .to("file:out?fileName=answer.mp3");
```

**XML**

```xml
<route>
  <from uri="direct:speak"/>
  <to uri="openai:audio-speech?speechModel=speaches-ai/Kokoro-82M-v1.0-ONNX&amp;
           speechVoice=af_heart&amp;baseUrl=http://localhost:8000/v1"/>
  <to uri="file:out?fileName=answer.mp3"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:speak
      steps:
        - to:
            uri: openai:audio-speech
            parameters:
              speechModel: speaches-ai/Kokoro-82M-v1.0-ONNX
              speechVoice: af_heart
              baseUrl: http://localhost:8000/v1
        - to:
            uri: file:out
            parameters:
              fileName: answer.mp3
```

-   `speechResponseFormat` gives `mp3`, `wav`, `flac`, `aac`, `opus` or `pcm`. What works depends on the server
    
-   `speechSpeed` goes from `0.25` to `4`
    
-   The voices depend on the model. The default, `alloy`, is a voice of OpenAI, so always set one
    
-   The sound is in memory, so do not read a whole book in one message
    
-   To speak the answer of a model, put `openai:chat-completion` before
    

## Any Language to English

`audio-translation` works like `audio-transcription`, but the text is always in English:

**Java**

```java
from("file:voicemail")
    .to("openai:audio-translation?audioModel=Systran/faster-whisper-small"
        + "&baseUrl=http://localhost:8000/v1")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="file:voicemail"/>
  <to uri="openai:audio-translation?audioModel=Systran/faster-whisper-small&amp;
           baseUrl=http://localhost:8000/v1"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:voicemail
      steps:
        - to:
            uri: openai:audio-translation
            parameters:
              audioModel: Systran/faster-whisper-small
              baseUrl: http://localhost:8000/v1
        - log:
            message: "${body}"
```

For another language than English, take the text in its own language, and let a model translate it with `openai:chat-completion`.

## The Full Response

With `storeFullResponse=true`, the whole answer is an object in the exchange property `CamelOpenAIAudioTranscriptionResponse`, or `CamelOpenAIAudioTranslationResponse`.