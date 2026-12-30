# Spring AI Embeddings

**Since Camel 4.17**

**Only producer is supported**

The Spring AI Embeddings component provides support for computing embeddings using [Spring AI embedding models](https://docs.spring.io/spring-ai/reference/api/embeddings.html).

Embeddings are numerical vector representations of text that capture semantic relationships between inputs. They are useful for:

-   Semantic similarity search
    
-   Text clustering and classification
    
-   Retrieval-Augmented Generation (RAG)
    
-   Recommendation systems
    

> **Note**
> This is a low-level component for direct embedding computation. For most use cases, you can use the `camel-spring-ai-chat` component with appropriate configuration for RAG scenarios, or the `camel-spring-ai-vector-store` component which can handle embeddings automatically without requiring this component directly.

## URI format

spring-ai-embeddings:embeddingId\[?options\]

Where **embeddingId** can be any string to uniquely identify the endpoint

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

The Spring AI Embeddings component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that each endpoint starts from. The options of an endpoint override it. |  | SpringAiEmbeddingsConfiguration |
| **embeddingModel** (producer) | **Autowired** **Required** The Spring AI EmbeddingModel that computes the embeddings, such as OllamaEmbeddingModel or OpenAiEmbeddingModel. The EmbeddingRequest carries empty EmbeddingOptions, so the model and the dimensions are those of the default options of the EmbeddingModel. When not set, the single EmbeddingModel in the registry is used. |  | EmbeddingModel |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Spring AI Embeddings endpoint is configured using URI syntax:

spring-ai-embeddings:embeddingId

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

## Usage

The component accepts two types of input:

-   **Single text**: A String containing the text to embed
    
-   **Batch processing**: A List<String> containing multiple texts to embed at once
    

Bytes, a stream, a `Reader` or a file is read as text, and so is any other value Camel converts to its text, such as a `char[]`, a `ByteBuffer`, a Netty `ByteBuf`, a number or a type with its own type converter to `String`. A `UUID`, a `URI`, a `URL`, a `java.time` value or a `Date` is embedded as its `toString()`, which is its text, and a Spring AI `Document` as its text. This holds for the body and for each element of a List.

Any other body or List element, such as a `Map` or a POJO, fails the exchange with an `InvalidPayloadException` instead of being embedded as its `toString()`, since that is all Camel reads of it. The rule is the text itself: a value fails when the text Camel gives for it is no more than its `toString()`. Marshal such a body first, to JSON, say, or, when its `toString()` is the text to embed, convert it with `convertBodyTo(String.class)`. No body, or a `null` element in a List, fails the exchange with an `IllegalArgumentException`.

The embedding vectors are returned in the message body, with additional metadata available in headers.

### Single Text Example

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .to("spring-ai-embeddings:myEmbedding")
    .log("Embedding vector: ${body}");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="spring-ai-embeddings:myEmbedding"/>
  <log message="Embedding vector: ${body}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: spring-ai-embeddings:myEmbedding
        - log:
            message: "Embedding vector: ${body}"
```

When processing a single String, the component returns:

-   **Message Body**: The embedding vector as `float[]`
    
-   **Headers**:
    
    -   `CamelSpringAiEmbedding` - The Embedding object
        
    -   `CamelSpringAiEmbeddingIndex` - The index (0 for single embeddings)
        
    -   `CamelSpringAiEmbeddingInputText` - The original input text
        
    -   `CamelSpringAiEmbeddingMetadata` - Response metadata
        
    

### Batch Processing Example

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:batch")
    .setBody(constant(List.of("text 1", "text 2", "text 3")))
    .to("spring-ai-embeddings:myEmbedding")
    .log("Number of embeddings: ${body.size()}");
```

```xml
<route>
  <from uri="direct:batch"/>
  <setBody>
    <simple>${list(text 1,text 2,text 3)}</simple>
  </setBody>
  <to uri="spring-ai-embeddings:myEmbedding"/>
  <log message="Number of embeddings: ${body.size()}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:batch
      steps:
        - setBody:
            expression:
              simple:
                expression: "${list(text 1,text 2,text 3)}"
        - to:
            uri: spring-ai-embeddings:myEmbedding
        - log:
            message: "Number of embeddings: ${body.size()}"
```

When processing a List<String>, the component returns the following, also for a List with a single text. An empty List gives an empty List, without calling the embedding model.

-   **Message Body**: List of embedding vectors as `List<float[]>`
    
-   **Headers**:
    
    -   `CamelSpringAiEmbeddings` - List of Embedding objects
        
    -   `CamelSpringAiEmbeddingInputTexts` - The original input texts as List<String>
        
    -   `CamelSpringAiEmbeddingMetadata` - Response metadata