# Spring AI Image

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Let a model paint a picture from a text. This works with the image models of [Spring AI](https://docs.spring.io/spring-ai/reference/api/imageclient.html), such as those of OpenAI and Stability AI, and with a local model in Ollama.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/spring-ai-image.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring-ai-image</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-ai-image-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-spring-ai-image` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (10) | [Message Headers](#_generated_headers) (9) | [Message Body](#_generated_body)

## Example

This route makes a picture, and saves it as a file:

**Java**

```java
from("direct:paint")
    .to("spring-ai-image:paint?width=1024&height=1024")
    .to("file:pictures?fileName=camel.png");
```

**XML**

```xml
<route>
  <from uri="direct:paint"/>
  <to uri="spring-ai-image:paint?width=1024&amp;height=1024"/>
  <to uri="file:pictures?fileName=camel.png"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:paint
      steps:
        - to:
            uri: spring-ai-image:paint
            parameters:
              width: 1024
              height: 1024
        - to:
            uri: file:pictures
            parameters:
              fileName: camel.png
```

Send `A camel walks through the desert at sunset`, and wait for some seconds.

In Spring Boot, add the starter of the model:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

```properties
spring.ai.openai.api-key = ${OPENAI_API_KEY}
spring.ai.openai.image.model = gpt-image-2.6-flare
```

-   For Stability AI, it is `spring-ai-starter-model-stability-ai`, with `spring.ai.stabilityai.image.api-key`
    
-   The name after `spring-ai-image:` is free, and only tells your endpoints apart
    
-   The [OpenAI](openai-component.md) component also makes pictures, and does not need Spring AI
    

## What You Get

The body is an `Image` of Spring AI. Camel makes the bytes of the picture out of it when the next step needs them, such as `file:` or `aws2-s3:`.

-   **Some models only give a link.** Then saving fails, as Camel does not load it for you. Set `responseFormat=b64_json`. The GPT image models of OpenAI always give the picture, and do not accept this option
    
-   With `n=3`, you get three pictures, and the body is a `List` of `Image`. Use a [Split](eips/split-eip.md) to save each one:
    

**Java**

```java
from("direct:three")
    .to("spring-ai-image:paint?n=3")
    .split(simple("${body}"))
        .to("file:pictures?fileName=camel-${exchangeProperty.CamelSplitIndex}.png")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:three"/>
  <to uri="spring-ai-image:paint?n=3"/>
  <split>
    <simple>${body}</simple>
    <to uri="file:pictures?fileName=camel-${exchangeProperty.CamelSplitIndex}.png"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:three
      steps:
        - to:
            uri: spring-ai-image:paint
            parameters:
              n: 3
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: file:pictures
                  parameters:
                    fileName: camel-${exchangeProperty.CamelSplitIndex}.png
```

## Change the Picture for Each Message

  
| Option | Header | What it does |
| --- | --- | --- |
| `model` | `CamelSpringAiImageModel` | The model |
| `width`, `height` | `CamelSpringAiImageWidth`, `CamelSpringAiImageHeight` | The size in pixels. Each model only knows some sizes. OpenAI needs both |
| `n` | `CamelSpringAiImageN` | How many pictures |
| `responseFormat` | `CamelSpringAiImageResponseFormat` | `b64_json` for the picture, `url` for a link |
| `style` | `CamelSpringAiImageStyle` | A style, when the model has some |

A header wins over the option. For settings that only one provider has, such as the quality of OpenAI, make an `ImagePrompt` with the options class of this provider, such as `OpenAiImageOptions`, and send it as the body. Then the options of the endpoint are not used. With the general `ImageOptionsBuilder`, they fill what is missing.

## Use a Model on Your Own Machine

Ollama can make pictures too, with the same API as OpenAI. In Spring Boot, use the starter of OpenAI, and change the address:

```properties
spring.ai.openai.base-url = http://localhost:11434/v1
spring.ai.openai.api-key = unused
spring.ai.openai.image.model = x/flux2-klein:4b
```

Without Spring Boot, create the model as a bean. This needs the dependencies `org.springframework.ai:spring-ai-openai` and, for XML and YAML, `camel-groovy`:

**Java**

```java
@BindToRegistry("imageModel")
public ImageModel imageModel() {
    return OpenAiImageModel.builder()
        .options(OpenAiImageOptions.builder()
            .baseUrl("http://localhost:11434/v1").apiKey("unused")
            .model("x/flux2-klein:4b").build())
        .build();
}
```

**XML**

```xml
<camel>
  <bean name="imageModel" type="org.springframework.ai.image.ImageModel"
        scriptLanguage="groovy">
    <script>
      import org.springframework.ai.openai.*

      OpenAiImageModel.builder()
        .options(OpenAiImageOptions.builder()
          .baseUrl('http://localhost:11434/v1').apiKey('unused')
          .model('x/flux2-klein:4b').build())
        .build()
    </script>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: imageModel
      type: org.springframework.ai.image.ImageModel
      scriptLanguage: groovy
      script: |
        import org.springframework.ai.openai.*

        OpenAiImageModel.builder()
          .options(OpenAiImageOptions.builder()
            .baseUrl('http://localhost:11434/v1').apiKey('unused')
            .model('x/flux2-klein:4b').build())
          .build()
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Spring AI Image endpoint is configured using URI syntax:

```
spring-ai-image:imageId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **imageId** (producer) | **Required** Any name that identifies the endpoint. It is not sent to the image model. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **height** (producer) | The height of the image in pixels. The accepted sizes depend on the provider and the model. OpenAI uses the height only together with the width, as the size WIDTHxHEIGHT (such as 1024x1024). |  | Integer |
| **imageModel** (producer) | **Autowired** **Required** The Spring AI ImageModel that generates the images, such as OpenAiImageModel. When not set, the single ImageModel in the registry is used. |  | ImageModel |
| **model** (producer) | The name of the model of the provider that generates the images, such as gpt-image-2.6-flare for OpenAI. When not set, the model of the default options of the ImageModel is used. |  | String |
| **n** (producer) | The number of images to generate. When the model returns more than one image, the message body is a List of Image. When not set, the ImageModel uses its default. |  | Integer |
| **responseFormat** (producer) | The format of the generated image: url (the Image has a URL to download the image from) or b64\_json (the Image has the base64-encoded image data, which converts to byte\[\]). When not set, the provider default applies. Support depends on the provider and the model. |  | String |
| **style** (producer) | The style of the generated image, such as vivid or natural. The accepted values depend on the provider and the model. The OpenAI GPT image models do not support it. |  | String |
| **width** (producer) | The width of the image in pixels. The accepted sizes depend on the provider and the model. OpenAI uses the width only together with the height, as the size WIDTHxHEIGHT (such as 1024x1024). |  | Integer |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.spring-ai-image.`

All 10 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that each endpoint starts from. The options of an endpoint override it. |  | SpringAiImageConfiguration |
| **height** (producer) | The height of the image in pixels. The accepted sizes depend on the provider and the model. OpenAI uses the height only together with the width, as the size WIDTHxHEIGHT (such as 1024x1024). |  | Integer |
| **imageModel** (producer) | **Autowired** **Required** The Spring AI ImageModel that generates the images, such as OpenAiImageModel. When not set, the single ImageModel in the registry is used. |  | ImageModel |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **model** (producer) | The name of the model of the provider that generates the images, such as gpt-image-2.6-flare for OpenAI. When not set, the model of the default options of the ImageModel is used. |  | String |
| **n** (producer) | The number of images to generate. When the model returns more than one image, the message body is a List of Image. When not set, the ImageModel uses its default. |  | Integer |
| **responseFormat** (producer) | The format of the generated image: url (the Image has a URL to download the image from) or b64\_json (the Image has the base64-encoded image data, which converts to byte\[\]). When not set, the provider default applies. Support depends on the provider and the model. |  | String |
| **style** (producer) | The style of the generated image, such as vivid or natural. The accepted values depend on the provider and the model. The OpenAI GPT image models do not support it. |  | String |
| **width** (producer) | The width of the image in pixels. The accepted sizes depend on the provider and the model. OpenAI uses the width only together with the height, as the size WIDTHxHEIGHT (such as 1024x1024). |  | Integer |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Spring AI Image component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSpringAiImageN** (producer) Constant: [`N`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-image/latest/org/apache/camel/component/springai/image/SpringAiImageHeaders.html#N) | The number of images to generate. Overrides the n option; an ImagePrompt body that sets n wins over both. |  | Integer |
| **CamelSpringAiImageWidth** (producer) Constant: [`WIDTH`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-image/latest/org/apache/camel/component/springai/image/SpringAiImageHeaders.html#WIDTH) | The width of the image in pixels. Overrides the width option; an ImagePrompt body that sets the width wins over both. |  | Integer |
| **CamelSpringAiImageHeight** (producer) Constant: [`HEIGHT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-image/latest/org/apache/camel/component/springai/image/SpringAiImageHeaders.html#HEIGHT) | The height of the image in pixels. Overrides the height option; an ImagePrompt body that sets the height wins over both. |  | Integer |
| **CamelSpringAiImageModel** (producer) Constant: [`MODEL`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-image/latest/org/apache/camel/component/springai/image/SpringAiImageHeaders.html#MODEL) | The name of the model of the provider that generates the images. Overrides the model option; an ImagePrompt body that sets the model wins over both. |  | String |
| **CamelSpringAiImageResponseFormat** (producer) Constant: [`RESPONSE_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-image/latest/org/apache/camel/component/springai/image/SpringAiImageHeaders.html#RESPONSE_FORMAT) | The format of the generated image: url or b64\_json. Overrides the responseFormat option; an ImagePrompt body that sets the response format wins over both. |  | String |
| **CamelSpringAiImageStyle** (producer) Constant: [`STYLE`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-image/latest/org/apache/camel/component/springai/image/SpringAiImageHeaders.html#STYLE) | The style of the generated image, such as vivid or natural. Overrides the style option; an ImagePrompt body that sets the style wins over both. |  | String |
| **CamelSpringAiImageResponseMetadata** (producer) Constant: [`RESPONSE_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-image/latest/org/apache/camel/component/springai/image/SpringAiImageHeaders.html#RESPONSE_METADATA) | The ImageResponseMetadata of the response, such as the creation time and, when the provider reports it, the usage. |  | ImageResponseMetadata |
| **CamelSpringAiImageGeneration** (producer) Constant: [`IMAGE_GENERATION`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-image/latest/org/apache/camel/component/springai/image/SpringAiImageHeaders.html#IMAGE_GENERATION) | The ImageGeneration when the model returns one image: the Image and its ImageGenerationMetadata (such as the revised prompt of OpenAI). |  | ImageGeneration |
| **CamelSpringAiImageGenerations** (producer) Constant: [`IMAGE_GENERATIONS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-image/latest/org/apache/camel/component/springai/image/SpringAiImageHeaders.html#IMAGE_GENERATIONS) | The list of ImageGeneration when the model returns more than one image, in the order of the Image list in the message body. |  | List |

## Message Body

The message body at each side of the Spring AI Image component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The prompt as text, or an ImagePrompt. The options and headers fill the generic options the ImagePrompt leaves unset; provider options such as OpenAiImageOptions are used as is. Another body is converted to text, and no body fails. |
| **Producer output** | `pojo` or `list` | The generated org.springframework.ai.image.Image, with a URL or base64 data, or a List of Image when the model returns more than one (n above 1). An Image converts to byte\[\] by decoding the base64 data; an Image with only a URL fails to convert to byte\[\], so set responseFormat=b64\_json to get the image data. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).