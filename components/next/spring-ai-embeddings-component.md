# Spring AI Embeddings

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Turn a text into a _vector_, a list of numbers that stands for its meaning. Texts with a similar meaning have similar vectors. This is the base for a search by meaning, for finding duplicates, and for sorting texts into groups.

> **Note**
> To store and search texts, you do not need this component. [Spring AI Vector Store](spring-ai-vector-store-component.md) computes the vectors itself.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/spring-ai-embeddings.md)
-   **Run it locally**: `camel infra run ollama` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring-ai-embeddings</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-ai-embeddings-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-spring-ai-embeddings` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (3) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

## Example

This route computes the vector of a text:

**Java**

```java
from("direct:embed")
    .to("spring-ai-embeddings:texts")
    .log("The vector has ${body.length} numbers");
```

**XML**

```xml
<route>
  <from uri="direct:embed"/>
  <to uri="spring-ai-embeddings:texts"/>
  <log message="The vector has ${body.length} numbers"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:embed
      steps:
        - to:
            uri: spring-ai-embeddings:texts
        - log:
            message: "The vector has ${body.length} numbers"
```

With the model `all-minilm`, the log shows `The vector has 384 numbers`. Each model has its own number.

In Spring Boot, a model starter makes the `EmbeddingModel`, such as `org.springframework.ai:spring-ai-starter-model-ollama`:

```properties
spring.ai.ollama.embedding.model = all-minilm
```

Without Spring Boot, create it as a bean. This needs the dependencies `org.springframework.ai:spring-ai-ollama` and, for XML and YAML, `camel-groovy`:

**Java**

```java
@BindToRegistry("embeddingModel")
public EmbeddingModel embeddingModel() {
    return OllamaEmbeddingModel.builder()
        .ollamaApi(OllamaApi.builder()
            .baseUrl("http://localhost:11434").build())
        .options(OllamaEmbeddingOptions.builder()
            .model("all-minilm").build())
        .build();
}
```

**XML**

```xml
<camel>
  <bean name="embeddingModel" type="org.springframework.ai.embedding.EmbeddingModel"
        scriptLanguage="groovy">
    <script>
      import org.springframework.ai.ollama.OllamaEmbeddingModel
      import org.springframework.ai.ollama.api.*

      OllamaEmbeddingModel.builder()
        .ollamaApi(OllamaApi.builder().baseUrl('http://localhost:11434').build())
        .options(OllamaEmbeddingOptions.builder().model('all-minilm').build())
        .build()
    </script>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: embeddingModel
      type: org.springframework.ai.embedding.EmbeddingModel
      scriptLanguage: groovy
      script: |
        import org.springframework.ai.ollama.OllamaEmbeddingModel
        import org.springframework.ai.ollama.api.*

        OllamaEmbeddingModel.builder()
          .ollamaApi(OllamaApi.builder().baseUrl('http://localhost:11434').build())
          .options(OllamaEmbeddingOptions.builder().model('all-minilm').build())
          .build()
```

The name after `spring-ai-embeddings:` is free. When there are several models, name one with `embeddingModel=#name`. Vectors of different models cannot be compared.

## Many Texts in One Call

With a `List` of texts, the model gets all of them in one call. This is much faster than one call for each:

**Java**

```java
from("direct:many")
    .setBody(simple("${list('a red lamp','a lamp in red','an old car')}"))
    .to("spring-ai-embeddings:texts")
    .log("${body.size()} vectors");
```

**XML**

```xml
<route>
  <from uri="direct:many"/>
  <setBody>
    <simple>${list('a red lamp','a lamp in red','an old car')}</simple>
  </setBody>
  <to uri="spring-ai-embeddings:texts"/>
  <log message="${body.size()} vectors"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:many
      steps:
        - setBody:
            expression:
              simple:
                expression: "${list('a red lamp','a lamp in red','an old car')}"
        - to:
            uri: spring-ai-embeddings:texts
        - log:
            message: "${body.size()} vectors"
```

  
|  | One text | A `List` of texts |
| --- | --- | --- |
| Body | `float[]` | `List` of `float[]`, in the same order |
| The texts | Header `CamelSpringAiEmbeddingInputText` | Header `CamelSpringAiEmbeddingInputTexts` |
| Objects of Spring AI | Header `CamelSpringAiEmbedding` | Header `CamelSpringAiEmbeddings` |
| About the call, such as the tokens | Header `CamelSpringAiEmbeddingMetadata` | The same |

-   An empty `List` gives an empty `List`, and the model is not called
    
-   A file, a stream or a number is read as its text. A `Map` or an object of your own fails, so make a text or JSON of it first
    
-   No body fails too
    
-   Most models only read the first part of a long text, or fail. Split it first
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Spring AI Embeddings endpoint is configured using URI syntax:

```
spring-ai-embeddings:embeddingId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **embeddingId** (producer) | **Required** Any name that identifies the endpoint. It is not sent to the embedding model. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **embeddingModel** (producer) | **Autowired** **Required** The Spring AI EmbeddingModel that computes the embeddings, such as OllamaEmbeddingModel or OpenAiEmbeddingModel. The EmbeddingRequest carries empty EmbeddingOptions, so the model and the dimensions are those of the default options of the EmbeddingModel. When not set, the single EmbeddingModel in the registry is used. |  | EmbeddingModel |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.spring-ai-embeddings.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that each endpoint starts from. The options of an endpoint override it. |  | SpringAiEmbeddingsConfiguration |
| **embeddingModel** (producer) | **Autowired** **Required** The Spring AI EmbeddingModel that computes the embeddings, such as OllamaEmbeddingModel or OpenAiEmbeddingModel. The EmbeddingRequest carries empty EmbeddingOptions, so the model and the dimensions are those of the default options of the EmbeddingModel. When not set, the single EmbeddingModel in the registry is used. |  | EmbeddingModel |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Spring AI Embeddings component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSpringAiEmbeddingMetadata** (producer) Constant: [`EMBEDDING_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-embeddings/latest/org/apache/camel/component/springai/embeddings/SpringAiEmbeddingsHeaders.html#EMBEDDING_METADATA) | The EmbeddingResponseMetadata of the response: the name of the model that computed the embeddings and, when the provider reports it, the usage (the token counts). Not set for an empty List body, as the model is not called. |  | EmbeddingResponseMetadata |
| **CamelSpringAiEmbeddingIndex** (producer) Constant: [`EMBEDDING_INDEX`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-embeddings/latest/org/apache/camel/component/springai/embeddings/SpringAiEmbeddingsHeaders.html#EMBEDDING_INDEX) | The index of the Embedding in the EmbeddingResponse, which is 0 as one text is embedded. Only set when the body is one text, not a List. |  | Integer |
| **CamelSpringAiEmbedding** (producer) Constant: [`EMBEDDING`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-embeddings/latest/org/apache/camel/component/springai/embeddings/SpringAiEmbeddingsHeaders.html#EMBEDDING) | The Spring AI Embedding of the text: the vector (the float\[\] of the message body), its index and its EmbeddingResultMetadata. Only set when the body is one text, not a List. |  | Embedding |
| **CamelSpringAiEmbeddingInputText** (producer) Constant: [`INPUT_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-embeddings/latest/org/apache/camel/component/springai/embeddings/SpringAiEmbeddingsHeaders.html#INPUT_TEXT) | The text that was embedded, such as the text of a Document body. Only set when the body is one text, not a List. spring-ai-vector-store reads it to store or search the text with the vector. |  | String |
| **CamelSpringAiEmbeddings** (producer) Constant: [`EMBEDDINGS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-embeddings/latest/org/apache/camel/component/springai/embeddings/SpringAiEmbeddingsHeaders.html#EMBEDDINGS) | The list of Embedding of a List body, in the order of the float\[\] list of the message body. Only set when the body is a List, and empty for an empty List. |  | List |
| **CamelSpringAiEmbeddingInputTexts** (producer) Constant: [`INPUT_TEXTS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-embeddings/latest/org/apache/camel/component/springai/embeddings/SpringAiEmbeddingsHeaders.html#INPUT_TEXTS) | The texts that were embedded of a List body, in the order of the List. Only set when the body is a List. spring-ai-vector-store reads it to store the texts with the vectors. |  | List |

## Message Body

The message body at each side of the Spring AI Embeddings component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `list` | The text to embed: a String, bytes, a stream, a file or another value Camel converts to its text, such as a char\[\], or a Spring AI Document as its text; or a java.util.List of them for a batch (a Set or an array of them fails). A body or List element Camel reads only as its toString(), such as a Map or a POJO, fails, as do no body and a null element: marshal it first. |
| **Producer output** | `list` | The vector as a float\[\] for one text, and a List of float\[\] for a List of texts, also for a List with one text or none. The Embedding and the input text are in headers, which spring-ai-vector-store reads. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).