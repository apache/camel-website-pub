# OpenAI - Embeddings

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to OpenAI](../openai-component.md)

An _embedding_ is a list of numbers that says what a text is about. Two texts with a similar meaning have similar numbers, also when they share no word. So you can search by meaning, and find the texts that a model needs to answer a question.

## Example

The first route stores a text in PostgreSQL with [PGVector](../pgvector-component.md). The second one gets a question, and finds the text with the closest meaning:

**Java**

```java
from("direct:store")
    .setHeader("CamelPgVectorTextContent", body())
    .to("openai:embeddings?embeddingModel={{embedding.model}}")
    .to("pgvector:docs?action=UPSERT");

from("direct:search")
    .to("openai:embeddings?embeddingModel={{embedding.model}}")
    .to("pgvector:docs?action=SIMILARITY_SEARCH")
    .log("${body[0][text_content]}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:store"/>
    <setHeader name="CamelPgVectorTextContent">
      <simple>${body}</simple>
    </setHeader>
    <to uri="openai:embeddings?embeddingModel={{embedding.model}}"/>
    <to uri="pgvector:docs?action=UPSERT"/>
  </route>
  <route>
    <from uri="direct:search"/>
    <to uri="openai:embeddings?embeddingModel={{embedding.model}}"/>
    <to uri="pgvector:docs?action=SIMILARITY_SEARCH"/>
    <log message="${body[0][text_content]}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:store
      steps:
        - setHeader:
            name: CamelPgVectorTextContent
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: openai:embeddings
            parameters:
              embeddingModel: "{{embedding.model}}"
        - to:
            uri: pgvector:docs
            parameters:
              action: UPSERT

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: openai:embeddings
            parameters:
              embeddingModel: "{{embedding.model}}"
        - to:
            uri: pgvector:docs
            parameters:
              action: SIMILARITY_SEARCH
        - log:
            message: "${body[0][text_content]}"
```

```properties
embedding.model = text-embedding-3-small
```

Store `Parcels to Norway take five days` and `The lamp has a warranty of two years`. Then ask `How long is the delivery to Oslo?`, and the log shows the first text.

How to make the table and its index is on the page of [PGVector](../pgvector-component.md). Camel also has [Qdrant](../qdrant-component.md), [Milvus](../milvus-component.md), [Weaviate](../weaviate-component.md) and [Pinecone](../pinecone-component.md).

## Choose a Model

  
| Where | Set | Numbers for each text |
| --- | --- | --- |
| OpenAI | `embeddingModel=text-embedding-3-small` | 1536 |
| Your own machine, with [Ollama](https://ollama.com) | `embeddingModel=all-minilm` and `baseUrl=http://localhost:11434/v1` | 384 |

-   **Use the same model to store and to search.** The numbers of two models have nothing in common. When you change the model, store all texts again
    
-   The table of the database must have the same number of numbers. With `dimensions`, some models give fewer, which needs less space
    
-   A model only reads the beginning of a long text. Cut a document into pieces first, for example with [LangChain4j Ingest](../langchain4j-ingest-component.md) or [Docling](../docling-component.md)
    

## Many Texts at Once

With a `List` of texts in the body, you get a `List` with the numbers of each text, in the same order. This is much faster than one call for each text:

**Java**

```java
from("direct:many")
    .to("openai:embeddings?embeddingModel={{embedding.model}}"
        + "&maxEmbeddingInputsPerRequest=500")
    .log("${header.CamelOpenAIEmbeddingCount} texts, ${header.CamelOpenAIPromptTokens} tokens");
```

**XML**

```xml
<route>
  <from uri="direct:many"/>
  <to uri="openai:embeddings?embeddingModel={{embedding.model}}&amp;
           maxEmbeddingInputsPerRequest=500"/>
  <log message="${header.CamelOpenAIEmbeddingCount} texts, ${header.CamelOpenAIPromptTokens} tokens"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:many
      steps:
        - to:
            uri: openai:embeddings
            parameters:
              embeddingModel: "{{embedding.model}}"
              maxEmbeddingInputsPerRequest: 500
        - log:
            message: "${header.CamelOpenAIEmbeddingCount} texts, ${header.CamelOpenAIPromptTokens} tokens"
```

A server takes only so much in one request. OpenAI takes 2,048 texts and 300,000 tokens. With `maxEmbeddingInputsPerRequest`, Camel makes several requests out of a long list, and puts the results together.

## Compare Two Texts

To know how close two texts are, you need no database. Put the numbers of the first one into a header, and the second call gives a score up to 1:

**Java**

```java
from("direct:compare")
    .setVariable("second", simple("${header.second}"))
    .to("openai:embeddings?embeddingModel={{embedding.model}}")
    .setHeader("CamelOpenAIReferenceEmbedding", body())
    .setBody(variable("second"))
    .to("openai:embeddings?embeddingModel={{embedding.model}}")
    .log("${header.CamelOpenAISimilarityScore}");
```

**XML**

```xml
<route>
  <from uri="direct:compare"/>
  <setVariable name="second">
    <simple>${header.second}</simple>
  </setVariable>
  <to uri="openai:embeddings?embeddingModel={{embedding.model}}"/>
  <setHeader name="CamelOpenAIReferenceEmbedding">
    <simple>${body}</simple>
  </setHeader>
  <setBody>
    <variable>second</variable>
  </setBody>
  <to uri="openai:embeddings?embeddingModel={{embedding.model}}"/>
  <log message="${header.CamelOpenAISimilarityScore}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:compare
      steps:
        - setVariable:
            name: second
            expression:
              simple:
                expression: "${header.second}"
        - to:
            uri: openai:embeddings
            parameters:
              embeddingModel: "{{embedding.model}}"
        - setHeader:
            name: CamelOpenAIReferenceEmbedding
            expression:
              simple:
                expression: "${body}"
        - setBody:
            expression:
              variable:
                expression: second
        - to:
            uri: openai:embeddings
            parameters:
              embeddingModel: "{{embedding.model}}"
        - log:
            message: "${header.CamelOpenAISimilarityScore}"
```

The first text is in the body, and the second one in the header `second`. What a good score is depends on the model, so try it with your texts. In Java, `SimilarityUtils.cosineSimilarity(a, b)` does the same for two lists that you have.

## The exact rules

The rest of the page is for looking up.

## How Texts and Vectors Belong Together

The vectors are paired with the texts by the index that the API gives each vector, not by their position in the response. A response that does not have exactly one vector for each text, each index once and in range, or that has an empty vector or a coordinate that is `null` or not finite, fails the exchange with an `IllegalStateException`, rather than pairing a vector with the wrong text. A vector without its `index` fails earlier, with the `OpenAIInvalidDataException` of the OpenAI SDK.

## A Large List in Several Requests

The option counts texts, not tokens: choose a number of texts whose tokens stay under the limit of the server. For example, chunks of at most 256 tokens, such as the `chunkingMaxTokens` of the Docling hybrid chunker gives, are at most 256,000 tokens in a request of 1,000 texts, under the 300,000 tokens of OpenAI.

The result is that of one request:

-   the body has one vector per text, in the order of the texts. The number of texts of the body decides its shape, not the size of the last request: a single text, or a `List` of one, still gives a `List<Float>` and the text in the `CamelOpenAIOriginalText` header;
    
-   `CamelOpenAIOriginalText` is the `List` of all the texts, `CamelOpenAIEmbeddingCount` counts all the vectors, and `CamelOpenAIPromptTokens` and `CamelOpenAITotalTokens` are the totals of all the requests;
    
-   the vectors of all the responses must have the same size, and all the responses must come from the same model, reported in `CamelOpenAIEmbeddingResponseModel`: otherwise the exchange fails, as vectors of two models cannot be compared;
    
-   `CamelOpenAISimilarityScore` compares the `CamelOpenAIReferenceEmbedding` header with the vector of the first text;
    
-   with `storeFullResponse=true`, the `CamelOpenAIEmbeddingsResponses` exchange property is the `List` of the SDK responses, in the order of the requests, in place of the `CamelOpenAIEmbeddingsResponse` property of a single request.
    

All the texts are converted and checked before the first request. When a request fails, the exchange fails with the exception of that request, and the message is not changed: no vector, header or response property of the requests that succeeded is set. These requests are not undone, and the server bills them; a redelivery of the exchange, by the error handler of the route, sends all the requests again. The `maxRetries` option applies to each request. The elements of a `List` are read once: when the route redelivers, set the body to the texts, not to streams or readers, before the endpoint.

With GenAI observability, each request is an observation of its own, with the tokens of that request. The `batch` operation, which sends its requests through the Batch API, does not use this option.

## Input Text

The text to embed is read from the message body, and from each element of a `java.util.List` body:

-   a `String` is embedded as it is;
    
-   a `File` body is read as UTF-8, and a `File` element of a `List` is read with the charset of the exchange (the `CamelCharsetName` header, else the `CamelCharsetName` exchange property), or the default charset of the JVM;
    
-   any other value is embedded as the text Camel converts it to, such as a `byte[]`, an `InputStream`, a `Reader`, a `char[]`, a number, a `UUID`, or a type with its own type converter to `String` whose text is not its `toString()`. A `URL` is read as the content at that address: to embed the address itself, set the text to `URL.toExternalForm()` first, as `convertBodyTo(String.class)` reads the content too.
    

A body, or element of a `List` body, that Camel reads only as its `toString()`, such as a `Map` or a POJO, fails the exchange with an `InvalidPayloadException`, rather than embedding text like `{text=...}` or `MyChunk@1b6d3586`. Marshal such a body first, for example with `marshal().json()`, or, when its `toString()` is the text to embed, add `convertBodyTo(String.class)` before the endpoint. For a `List` of such objects, set the body to a `List` of the texts to embed, or split the `List` and set the body to the text of each element. For the chunks of the [Docling](../docling-component.md) component, the `docling:chunk-texts` data type transformer gives the `List` of their texts, and their metadata in a header (see [Chunking for RAG Pipelines](../docling-component.md#_chunking_for_rag_pipelines)).

A value that Camel converts to no text fails with an `InvalidPayloadException` too: set the body to the text to embed first. An element of a `List` that Camel fails to convert, such as a `File` that does not exist, fails with an `InvalidPayloadException` whose message names its index and type, and whose cause is the error of the conversion. For the body itself, that error is thrown as it is.

Only a `java.util.List` is embedded as a batch. A `Set` or an array of texts is read as one value, which Camel reads only as its `toString()` unless a type converter gives it another text, so it fails as above. A `null` element of a `List` fails with an `IllegalArgumentException` that names its index. A `null` body and an empty `List` fail with an `IllegalArgumentException` too.

## The Full Response

Set `storeFullResponse=true` to keep the complete SDK response in the `CamelOpenAIEmbeddingsResponse` exchange property, or the `List` of the responses in the `CamelOpenAIEmbeddingsResponses` property when `maxEmbeddingInputsPerRequest` sends the texts in several requests. With `storeFullResponse=true`, each removes the other, left by an earlier call.