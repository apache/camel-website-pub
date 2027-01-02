# LangChain4j Agent - Files, Pictures and Audio

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to LangChain4j Agent](../langchain4j-agent-component.md)

Ask the model about a picture, a PDF document, a sound or a text file. Your route gives the file to the agent, and Camel sends it in the right way.

## Example

This route asks about each picture in the folder `photos`. The header is the question:

**Java**

```java
from("file:photos?noop=true")
    .setHeader("CamelLangChain4jAgentUserMessage",
        constant("What is the headline in this picture?"))
    .to("langchain4j-agent:viewer")
    .log("${header.CamelFileName}: ${body}");
```

**XML**

```xml
<route>
  <from uri="file:photos?noop=true"/>
  <setHeader name="CamelLangChain4jAgentUserMessage">
    <constant>What is the headline in this picture?</constant>
  </setHeader>
  <to uri="langchain4j-agent:viewer"/>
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
        - setHeader:
            name: CamelLangChain4jAgentUserMessage
            expression:
              constant:
                expression: "What is the headline in this picture?"
        - to:
            uri: langchain4j-agent:viewer
        - log:
            message: "${header.CamelFileName}: ${body}"
```

The model must be able to see, such as `qwen3-vl:2b` of Ollama:

```properties
camel.component.langchain4j-agent.provider = ollama
camel.component.langchain4j-agent.model-name = qwen3-vl:2b
camel.component.langchain4j-agent.base-url = http://localhost:11434
camel.component.langchain4j-agent.timeout = 5m
```

Without the header, the model only gets the picture, and has to guess what you want to know.

## Which Files Work

 
| Type of the file | What the model gets |
| --- | --- |
| `image/*`, `audio/*`, `video/*` | The picture, sound or video |
| `application/pdf` | The PDF document |
| `text/*`, JSON, XML and YAML | The text. This works with all models |
| All others, such as Word and Excel | The message fails. Turn the file into text first, with [Docling](../docling-component.md) or [Tika](../tika-component.md) |

Each model knows only some of them. LangChain4j has [a list](https://docs.langchain4j.dev/integrations/language-models/). For example, the models of Ollama take pictures, but no PDF documents.

## How Camel Knows the Type

Camel takes the first one that it finds:

1.  The header `CamelLangChain4jAgentMediaType`
    
2.  The content type of S3, Azure Storage Blob or Google Storage, and the header `Content-Type`
    
3.  The header `CamelFileContentType`
    
4.  The end of the file name, such as `.png`
    

So a file from a folder, or from S3, works without another step. For bytes without any of these headers, set the type:

**Java**

```java
from("platform-http:/receipt")
    .convertBodyTo(byte[].class)
    .setHeader("CamelLangChain4jAgentMediaType", constant("image/png"))
    .setHeader("CamelLangChain4jAgentUserMessage",
        constant("What is the total on this receipt?"))
    .to("langchain4j-agent:viewer");
```

**XML**

```xml
<route>
  <from uri="platform-http:/receipt"/>
  <convertBodyTo type="byte[]"/>
  <setHeader name="CamelLangChain4jAgentMediaType">
    <constant>image/png</constant>
  </setHeader>
  <setHeader name="CamelLangChain4jAgentUserMessage">
    <constant>What is the total on this receipt?</constant>
  </setHeader>
  <to uri="langchain4j-agent:viewer"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/receipt
      steps:
        - convertBodyTo:
            type: byte[]
        - setHeader:
            name: CamelLangChain4jAgentMediaType
            expression:
              constant:
                expression: image/png
        - setHeader:
            name: CamelLangChain4jAgentUserMessage
            expression:
              constant:
                expression: "What is the total on this receipt?"
        - to:
            uri: langchain4j-agent:viewer
```

## Build the Message in Java

`AiAgentBody` has everything in one object. For example, the model can also load a picture from a URL:

_Java-only: message with a picture from a URL_

```java
from("direct:picture")
    .process(e -> e.getMessage().setBody(new AiAgentBody<ImageContent>()
        .withSystemMessage("Answer in one sentence")
        .withUserMessage("What is in this picture?")
        .withContent(new ImageContent("https://example.com/lamp.png"))))
    .to("langchain4j-agent:viewer");
```

The headers for the question, the system message and the memory are not used then.

> **Note**
> Not every model can load a URL. Ollama, for example, cannot, as of this version.