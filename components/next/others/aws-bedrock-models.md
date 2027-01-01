# AWS Bedrock - Requests in the Format of a Model

[Back to AWS Bedrock Component](../aws-bedrock-component.md)

Each family of models has its own JSON format. For text, you do not need it: use the operation [converse](../aws-bedrock-component.md), which is the same for all. Use the invoke operations on this page for vectors, for images, and for a setting that only one model has.

## Text

This route asks Claude in its own format, and reads the text from the answer:

**Java**

```java
from("direct:claude")
    .setBody().body(String.class, text -> Map.of(
        "anthropic_version", "bedrock-2023-05-31",
        "max_tokens", 500,
        "messages", List.of(Map.of("role", "user", "content", text))))
    .setHeader("CamelAwsBedrockContentType", constant("application/json"))
    .setHeader("CamelAwsBedrockAcceptContentType",
        constant("application/json"))
    .to("aws-bedrock:claude?operation=invokeTextModel&modelId={{claude}}")
    .setBody().jq(".content[0].text")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:claude"/>
  <setBody>
    <groovy>
      [anthropic_version: 'bedrock-2023-05-31', max_tokens: 500,
       messages: [[role: 'user', content: body]]]
    </groovy>
  </setBody>
  <setHeader name="CamelAwsBedrockContentType">
    <constant>application/json</constant>
  </setHeader>
  <setHeader name="CamelAwsBedrockAcceptContentType">
    <constant>application/json</constant>
  </setHeader>
  <to uri="aws-bedrock:claude?operation=invokeTextModel&amp;modelId={{claude}}"/>
  <setBody>
    <jq>.content[0].text</jq>
  </setBody>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:claude
      steps:
        - setBody:
            expression:
              groovy:
                expression: |
                  [anthropic_version: 'bedrock-2023-05-31', max_tokens: 500,
                   messages: [[role: 'user', content: body]]]
        - setHeader:
            name: CamelAwsBedrockContentType
            expression:
              constant:
                expression: application/json
        - setHeader:
            name: CamelAwsBedrockAcceptContentType
            expression:
              constant:
                expression: application/json
        - to:
            uri: aws-bedrock:claude
            parameters:
              operation: invokeTextModel
              modelId: "{{claude}}"
        - setBody:
            expression:
              jq:
                expression: ".content[0].text"
        - log:
            message: "${body}"
```

```properties
claude = eu.anthropic.claude-haiku-5-5
```

The body can be JSON text, or a `Map`, which Camel turns into JSON. Both headers are required. The examples need `camel-groovy` (XML and YAML) and `camel-jq`.

What you get in the body depends on the family:

  
| Model | The smallest request | What `invokeTextModel` gives you |
| --- | --- | --- |
| Claude | `{"anthropic_version": "bedrock-2023-05-31", "max_tokens": 500, "messages": [{"role": "user", "content": "Hello"}]}` | The whole JSON. The text is in `.content[0].text` |
| Amazon Nova | `{"messages": [{"role": "user", "content": [{"text": "Hello"}]}]}` | The whole JSON. The text is in `.output.message.content[0].text` |
| Mistral | `{"messages": [{"role": "user", "content": "Hello"}]}` | The whole JSON. The text is in `.choices[0].message.content` |
| Llama | `{"prompt": "Hello"}` | The text |

Camel finds the family in the model ID. Models of other makers, such as DeepSeek, OpenAI or Qwen, give an error here. Use `converse` for them.

> **Caution**
> `invokeTextModel` and `invokeTextModelStreaming` only know the prefixes `us.`, `eu.`, `apac.` and `us-gov.` of an inference profile. With another one, such as `global.` or `jp.`, the step fails. For `invokeTextModel`, this happens after the model has answered, so you pay for the call. Use `converse`, which works with all of them.

With `invokeTextModelStreaming`, the request is the same, and you get the text, or with `streamOutputMode=chunks` a list of pieces. The headers `CamelAwsBedrockCompletionReason`, `CamelAwsBedrockTokenCount` and `CamelAwsBedrockChunkCount` say more.

## Vectors

The route is on the component page: [Turn Text into a Vector](../aws-bedrock-component.md#_turn_text_into_a_vector). The requests are:

   
| Model | Model ID | Request | Where the vector is |
| --- | --- | --- | --- |
| Titan Text Embeddings V2 | `amazon.titan-embed-text-v2:0` | `{"inputText": "Hello", "dimensions": 1024}`. The size can be 256, 512 or 1024 | `.embedding` |
| Cohere Embed v4 | `cohere.embed-v4:0` | `{"input_type": "search_document", "texts": ["Hello"], "output_dimension": 1536}`. The size can be 256, 512, 1024 or 1536 | `.embeddings[0]` |

With Cohere, use `search_document` for the texts that you store, and `search_query` for the question. One request can have up to 96 texts.

Use the same model and the same size for the texts and for the question. Vectors of two models do not fit together.

## Images

This route makes a picture from a text, and writes it to a file:

**Java**

```java
from("direct:picture")
    .setBody().body(String.class, text -> Map.of("prompt", text))
    .setHeader("CamelAwsBedrockContentType", constant("application/json"))
    .setHeader("CamelAwsBedrockAcceptContentType",
        constant("application/json"))
    .to("aws-bedrock:picture?operation=invokeImageModel"
        + "&modelId=stability.stable-image-core-v1:1&region=us-west-2")
    .setBody().jq(".[0]")
    .unmarshal().base64()
    .to("file:pictures?fileName=picture.png");
```

**XML**

```xml
<route>
  <from uri="direct:picture"/>
  <setBody>
    <groovy>[prompt: body]</groovy>
  </setBody>
  <setHeader name="CamelAwsBedrockContentType">
    <constant>application/json</constant>
  </setHeader>
  <setHeader name="CamelAwsBedrockAcceptContentType">
    <constant>application/json</constant>
  </setHeader>
  <to uri="aws-bedrock:picture?operation=invokeImageModel&amp;modelId=stability.stable-image-core-v1:1&amp;region=us-west-2"/>
  <setBody>
    <jq>.[0]</jq>
  </setBody>
  <unmarshal>
    <base64/>
  </unmarshal>
  <to uri="file:pictures?fileName=picture.png"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:picture
      steps:
        - setBody:
            expression:
              groovy:
                expression: "[prompt: body]"
        - setHeader:
            name: CamelAwsBedrockContentType
            expression:
              constant:
                expression: application/json
        - setHeader:
            name: CamelAwsBedrockAcceptContentType
            expression:
              constant:
                expression: application/json
        - to:
            uri: aws-bedrock:picture
            parameters:
              operation: invokeImageModel
              modelId: "stability.stable-image-core-v1:1"
              region: us-west-2
        - setBody:
            expression:
              jq:
                expression: ".[0]"
        - unmarshal:
            base64: {}
        - to:
            uri: file:pictures
            parameters:
              fileName: picture.png
```

The body after the call is the JSON list `images` of the answer. Each image is a text in Base64.

> **Note**
> AWS ends Stable Image Core on 9 May 2027, and the older image models of Amazon are gone. Look at the [list of models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards.html) of AWS before you start.

## All Models

-   The [list of models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards.html) has the IDs and the regions.
    
-   [Request formats](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters.html) has all fields for each family.
    
-   [Model lifecycle](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html) says which models will end, and when.