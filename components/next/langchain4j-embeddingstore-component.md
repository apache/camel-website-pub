# LangChain4j Embedding Store

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The LangChain4j Embedding Store component provides integration with [LangChain4j](https://github.com/langchain4j/langchain4j) embedding stores for vector database operations. This component enables storing, retrieving, and searching embeddings across multiple vector database implementations through LangChain4j’s unified interface.

-   **Category**: Database, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.14
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/langchain4j-embeddingstore.md), [Quarkus](../../camel-quarkus/next/reference/extensions/langchain4j-embeddingstore.md) (JVM and native)
-   **Run it locally**: `camel infra run qdrant` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-embeddingstore</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-langchain4j-embeddingstore-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-langchain4j-embeddingstore</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-langchain4j-embeddingstore` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Features

The LangChain4j Embedding Store component offers the following key features:

-   **Vector Operations**: Add, remove, and search embeddings in vector databases
    
-   **Similarity Search**: Perform semantic search with configurable scoring thresholds
    
-   **Metadata Filtering**: Search with metadata-based constraints using filters
    
-   **Multi-Database Support**: Support for various vector databases including Qdrant, Milvus, Weaviate, Neo4j, and others
    
-   **Flexible Configuration**: Configure embedding stores via direct instances or factory patterns
    

## Supported Operations

The component supports three main operations controlled by the `CamelLangchain4jEmbeddingStoreAction` header:

-   **ADD** - Store embeddings with optional text segments and metadata. Supports single and batch operations, as well as caller-supplied IDs.
    
-   **REMOVE** - Delete embeddings by single ID, collection of IDs, or metadata filter.
    
-   **SEARCH** - Perform similarity search with configurable filters and scoring
    

## URI format

```none
langchain4j-embeddingstore:embeddingStoreId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (10) | [Message Headers](#_generated_headers) (10) | [Message Body](#_generated_body)

Where **embeddingStoreId** is a name of your choosing for the endpoint. The component does not use it to look up the store: the `EmbeddingStore` comes from the `embeddingStore` or `embeddingStoreFactory` option.

## Usage

### Configuring an Embedding Store

The component requires an `EmbeddingStore` instance. Register it in the Camel registry:

_Java-only: programmatic EmbeddingStore configuration and registry binding_

```java
EmbeddingStore<TextSegment> embeddingStore = PgVectorEmbeddingStore.builder()
    .host("localhost")
    .port(5432)
    .database("vectordb")
    .user("postgres")
    .password("postgres")
    .table("embeddings")
    .dimension(384)
    .build();

context.getRegistry().bind("myEmbeddingStore", embeddingStore);
```

### Auto-Embedding with `embeddingModel`

When an `EmbeddingModel` is configured (either explicitly or via autowiring from the registry), the ADD and SEARCH operations can accept plain text in the message body instead of requiring a pre-computed embedding in the `CamelLangChain4jEmbeddingsEmbedding` header. The component will automatically compute the embedding from the body text.

If the `CamelLangChain4jEmbeddingsEmbedding` header is present, it always takes precedence over auto-embedding.

The body is embedded as follows:

-   A `TextSegment` body is embedded and stored as is, with its metadata.
    
-   Text, bytes, a stream or a file is read as a `String`, and stored as a `TextSegment` of that text.
    
-   Any other body, such as a `Map` or a POJO, fails the exchange with an `InvalidPayloadException` instead of being embedded as its `toString()`: turn it into text first, with `convertBodyTo(String.class)` or a marshal to JSON, say. When the `CamelLangChain4jEmbeddingsTextSegment` header is set, the body is not embedded and not checked.
    
-   For ADD, a `List` of `String` or `TextSegment` is embedded and stored as a batch, one entry per element, and the response body is the `List` of the generated IDs (the `CamelLangchain4jEmbeddingStoreEmbeddingIds` header supplies your own IDs). A `List` with another element type, or an empty `List`, fails with `IllegalArgumentException`.
    
-   For SEARCH, the body is one query: a `List` body fails with `IllegalArgumentException`.
    

**Java**

```java
from("direct:store")
    .to("langchain4j-embeddingstore:myStore?action=ADD");

from("direct:search")
    .to("langchain4j-embeddingstore:myStore?action=SEARCH&returnTextContent=true");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:store
      steps:
        - to:
            uri: langchain4j-embeddingstore:myStore
            parameters:
              action: ADD
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddingstore:myStore
            parameters:
              action: SEARCH
              returnTextContent: true
```

This eliminates the need for a separate `langchain4j-embeddings:embed` step in the route.

### Storing Embeddings (ADD Operation)

Store embeddings with optional text segments. Without `embeddingModel`, a pre-computed embedding must be provided via the `langchain4j-embeddings` component:

**Java**

```java
from("direct:store")
    .to("langchain4j-embeddings:embed")
    .to("langchain4j-embeddingstore:myStore?action=ADD");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:store
      steps:
        - to:
            uri: langchain4j-embeddings:embed
        - to:
            uri: langchain4j-embeddingstore:myStore
            parameters:
              action: ADD
```

The response body contains the generated embedding ID.

#### ADD with Caller-Supplied ID

You can provide your own embedding ID using the `CamelLangchain4jEmbeddingStoreEmbeddingId` header:

```java
from("direct:store-with-id")
    .to("langchain4j-embeddings:embed")
    .setHeader("CamelLangchain4jEmbeddingStoreEmbeddingId", constant("my-custom-id"))
    .to("langchain4j-embeddingstore:myStore?action=ADD");
```

When both a caller-supplied ID and a text segment are present, the component preserves both using `addAll` with singleton lists.

#### Batch ADD (addAll)

For RAG ingestion pipelines, batch adding is significantly more efficient. Send a `List<String>` or `List<TextSegment>` as the body to the `langchain4j-embeddings` component to produce batch embeddings:

```java
from("direct:batch-store")
    // Body is a List<String> or List<TextSegment>
    .to("langchain4j-embeddings:embed")
    // After batch embed, the CamelLangChain4jEmbeddingsEmbeddings header contains List<Embedding>
    // and the CamelLangChain4jEmbeddingsTextSegments header preserves the original text segments
    .to("langchain4j-embeddingstore:myStore?action=ADD");
// Body: List<String> of generated IDs
```

You can also supply caller-supplied IDs for the batch via the `CamelLangchain4jEmbeddingStoreEmbeddingIds` header.

> **Note**
> The sizes of `EMBEDDING_IDS`, `EMBEDDINGS`, and text segments must all match. A size mismatch throws `IllegalArgumentException`.

### Searching Embeddings (SEARCH Operation)

Perform similarity search to find relevant content. Without `embeddingModel`, a pre-computed query embedding must be provided:

**Java**

```java
from("direct:search")
    .to("langchain4j-embeddings:embed")
    .to("langchain4j-embeddingstore:myStore?action=SEARCH&maxResults=5&minScore=0.7");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:embed
        - to:
            uri: langchain4j-embeddingstore:myStore
            parameters:
              action: SEARCH
              maxResults: 5
              minScore: 0.7
```

The response contains a list of `EmbeddingMatch` objects with the matching text segments and scores.

#### Returning Text Content Directly

Use the `returnTextContent` option to get a list of strings instead of `EmbeddingMatch` objects:

**Java**

```java
from("direct:search")
    .to("langchain4j-embeddings:embed")
    .to("langchain4j-embeddingstore:myStore?action=SEARCH&maxResults=5&returnTextContent=true")
    .log("Found texts: ${body}");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:embed
        - to:
            uri: langchain4j-embeddingstore:myStore
            parameters:
              action: SEARCH
              maxResults: 5
              returnTextContent: true
        - log:
            message: "Found texts: ${body}"
```

### Removing Embeddings (REMOVE Operation)

The REMOVE operation supports multiple strategies:

#### Remove by Single ID

Delete a single embedding by its ID (body is a `String`, or bytes or a stream read as a `String`). Another body type, such as a `Map` or a number, fails with `IllegalArgumentException`:

**Java**

```java
from("direct:remove")
    .setBody(simple("${header.embeddingId}"))
    .to("langchain4j-embeddingstore:myStore?action=REMOVE");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:remove
      steps:
        - setBody:
            expression:
              simple:
                expression: "${header.embeddingId}"
        - to:
            uri: langchain4j-embeddingstore:myStore
            parameters:
              action: REMOVE
```

#### Remove by Collection of IDs

Delete multiple embeddings by passing a `Collection<String>` as the body. A collection with an element that is not a `String` fails with `IllegalArgumentException`:

```java
from("direct:remove-batch")
    .setBody(constant(List.of("id-1", "id-2", "id-3")))
    .to("langchain4j-embeddingstore:myStore?action=REMOVE");
```

#### Remove by Metadata Filter

Delete all embeddings matching a metadata filter using the `CamelLangchain4jEmbeddingStoreFilter` header:

```java
from("direct:remove-by-filter")
    .setHeader("CamelLangchain4jEmbeddingStoreFilter", constant(metadataFilter))
    .to("langchain4j-embeddingstore:myStore?action=REMOVE");
```

> **Note**
> A REMOVE with no body and no filter throws `IllegalArgumentException`. This is intentional — destructive "clear all" operations require explicit intent.

### Complete RAG Pipeline Example

A complete example showing document ingestion and retrieval:

_Java-only: multi-route RAG pipeline with split and tokenize_

```java
// Ingestion route: chunk, embed, and store documents
from("file:documents?include=.*\\.txt")
    .split().tokenize("\n\n") // Split by paragraphs
    .to("langchain4j-embeddings:embed")
    .to("langchain4j-embeddingstore:ragStore?action=ADD")
    .log("Stored embedding with ID: ${body}");

// Query route: embed query, search, and return text results
from("direct:query")
    .to("langchain4j-embeddings:embed")
    .to("langchain4j-embeddingstore:ragStore?action=SEARCH&maxResults=3&returnTextContent=true");
```

### Supported Vector Databases

The component supports any vector database that LangChain4j provides an `EmbeddingStore` implementation for:

-   **PGVector** - PostgreSQL with pgvector extension
    
-   **Qdrant** - High-performance vector database
    
-   **Milvus** - Cloud-native vector database
    
-   **Weaviate** - Vector search engine
    
-   **Chroma** - Open-source embedding database
    
-   **Pinecone** - Managed vector database
    
-   **Neo4j** - Graph database with vector capabilities
    
-   **InMemoryEmbeddingStore** - For testing purposes
    

Refer to the [LangChain4j Embedding Stores documentation](https://docs.langchain4j.dev/integrations/embedding-stores/) for the complete list and configuration options.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The LangChain4j Embedding Store endpoint is configured using URI syntax:

```
langchain4j-embeddingstore:embeddingStoreId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **embeddingStoreId** (producer) | **Required** A name of your choosing for the endpoint. The component does not use it to look up the store: the EmbeddingStore comes from the embeddingStore or embeddingStoreFactory option. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The operation to perform: ADD stores an embedding, REMOVE deletes embeddings by id or by Filter, and SEARCH returns the stored embeddings closest to a query embedding. The CamelLangchain4jEmbeddingStoreAction header overrides it, and one of the two is required.

Enum values:

-   ADD
    
-   REMOVE
    
-   SEARCH
    





 |  | LangChain4jEmbeddingStoreAction |
| **embeddingModel** (producer) | **Autowired** The LangChain4j EmbeddingModel that embeds the message body when the CamelLangChain4jEmbeddingsEmbedding header (for a batch ADD the CamelLangChain4jEmbeddingsEmbeddings header) is not set. ADD stores the body as a TextSegment with its embedding (a List of String or TextSegment as a batch), and SEARCH uses the embedding of the body as the query. When the CamelLangChain4jEmbeddingsTextSegment header is set, that TextSegment is embedded instead of the body. |  | EmbeddingModel |
| **embeddingStore** (producer) | **Autowired** The LangChain4j EmbeddingStore of TextSegment that ADD, REMOVE and SEARCH work on. It is replaced by the store that the embeddingStoreFactory creates, when that option is set. |  | EmbeddingStore |
| **embeddingStoreFactory** (producer) | **Autowired** A factory that creates the EmbeddingStore when the producer starts. When set, the store it creates is used instead of the embeddingStore option. |  | EmbeddingStoreFactory |
| **maxResults** (producer) | The maximum number of matches that SEARCH returns (the maxResults of the LangChain4j EmbeddingSearchRequest); it must be greater than 0. The CamelLangchain4jEmbeddingStoreMaxResults header overrides it. | 5 | Integer |
| **minScore** (producer) | The minimum relevance score, from 0.0 to 1.0, of the matches that SEARCH returns (the minScore of the LangChain4j EmbeddingSearchRequest). When it is not set, LangChain4j uses 0.0, so no match is left out by its score. The CamelLangchain4jEmbeddingStoreMinScore header overrides it. |  | Double |
| **returnTextContent** (producer) | Whether SEARCH returns a List of the texts of the matched TextSegments instead of a List of EmbeddingMatch. A match that was stored without a TextSegment is left out of the list. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.langchain4j-embeddingstore.`

All 10 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The operation to perform: ADD stores an embedding, REMOVE deletes embeddings by id or by Filter, and SEARCH returns the stored embeddings closest to a query embedding. The CamelLangchain4jEmbeddingStoreAction header overrides it, and one of the two is required.

Enum values:

-   ADD
    
-   REMOVE
    
-   SEARCH
    





 |  | LangChain4jEmbeddingStoreAction |
| **configuration** (producer) | The shared configuration of the component. Each endpoint starts from a copy of it and then applies its own options. |  | LangChain4jEmbeddingStoreConfiguration |
| **embeddingModel** (producer) | **Autowired** The LangChain4j EmbeddingModel that embeds the message body when the CamelLangChain4jEmbeddingsEmbedding header (for a batch ADD the CamelLangChain4jEmbeddingsEmbeddings header) is not set. ADD stores the body as a TextSegment with its embedding (a List of String or TextSegment as a batch), and SEARCH uses the embedding of the body as the query. When the CamelLangChain4jEmbeddingsTextSegment header is set, that TextSegment is embedded instead of the body. |  | EmbeddingModel |
| **embeddingStore** (producer) | **Autowired** The LangChain4j EmbeddingStore of TextSegment that ADD, REMOVE and SEARCH work on. It is replaced by the store that the embeddingStoreFactory creates, when that option is set. |  | EmbeddingStore |
| **embeddingStoreFactory** (producer) | **Autowired** A factory that creates the EmbeddingStore when the producer starts. When set, the store it creates is used instead of the embeddingStore option. |  | EmbeddingStoreFactory |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxResults** (producer) | The maximum number of matches that SEARCH returns (the maxResults of the LangChain4j EmbeddingSearchRequest); it must be greater than 0. The CamelLangchain4jEmbeddingStoreMaxResults header overrides it. | 5 | Integer |
| **minScore** (producer) | The minimum relevance score, from 0.0 to 1.0, of the matches that SEARCH returns (the minScore of the LangChain4j EmbeddingSearchRequest). When it is not set, LangChain4j uses 0.0, so no match is left out by its score. The CamelLangchain4jEmbeddingStoreMinScore header overrides it. |  | Double |
| **returnTextContent** (producer) | Whether SEARCH returns a List of the texts of the matched TextSegments instead of a List of EmbeddingMatch. A match that was stored without a TextSegment is left out of the list. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The LangChain4j Embedding Store component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelLangchain4jEmbeddingStoreAction** (producer) Constant: [`ACTION`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddingstore/latest/org/apache/camel/component/langchain4j/embeddingstore/LangChain4jEmbeddingStoreHeaders.html#ACTION) | 
The operation to perform: ADD, REMOVE or SEARCH. It overrides the action option.

Enum values:

-   ADD
    
-   REMOVE
    
-   SEARCH
    





 |  | String |
| **CamelLangchain4jEmbeddingStoreMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddingstore/latest/org/apache/camel/component/langchain4j/embeddingstore/LangChain4jEmbeddingStoreHeaders.html#MAX_RESULTS) | The maximum number of matches that SEARCH returns; it must be greater than 0. It overrides the maxResults option. | 5 | Integer |
| **CamelLangchain4jEmbeddingStoreMinScore** (producer) Constant: [`MIN_SCORE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddingstore/latest/org/apache/camel/component/langchain4j/embeddingstore/LangChain4jEmbeddingStoreHeaders.html#MIN_SCORE) | The minimum relevance score, from 0.0 to 1.0, of the matches that SEARCH returns. It overrides the minScore option. |  | Double |
| **CamelLangchain4jEmbeddingStoreFilter** (producer) Constant: [`FILTER`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddingstore/latest/org/apache/camel/component/langchain4j/embeddingstore/LangChain4jEmbeddingStoreHeaders.html#FILTER) | A LangChain4j Filter on the metadata of the embeddings, such as one built with MetadataFilterBuilder. SEARCH returns only the matches that the Filter accepts, and REMOVE deletes all the embeddings that it accepts and ignores the body. A value that is not a Filter and that no type converter turns into one fails the exchange. |  | Filter |
| **CamelLangchain4jEmbeddingStoreEmbeddingId** (producer) Constant: [`EMBEDDING_ID`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddingstore/latest/org/apache/camel/component/langchain4j/embeddingstore/LangChain4jEmbeddingStoreHeaders.html#EMBEDDING_ID) | The id under which ADD stores a single embedding, instead of an id that the EmbeddingStore generates. ADD returns it as the body. |  | String |
| **CamelLangchain4jEmbeddingStoreEmbeddingIds** (producer) Constant: [`EMBEDDING_IDS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddingstore/latest/org/apache/camel/component/langchain4j/embeddingstore/LangChain4jEmbeddingStoreHeaders.html#EMBEDDING_IDS) | The ids under which a batch ADD stores the embeddings, one per embedding and in the same order, instead of ids that the EmbeddingStore generates. The List must have as many ids as there are embeddings. |  | List |
| **CamelLangChain4jEmbeddingsEmbedding** (producer) Constant: [`EMBEDDING`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddingstore/latest/org/apache/camel/component/langchain4j/embeddingstore/LangChain4jEmbeddingStoreHeaders.html#EMBEDDING) | The Embedding that ADD stores and SEARCH looks for, as the langchain4j-embeddings producer sets it. Required, unless an embeddingModel is configured, which then embeds the CamelLangChain4jEmbeddingsTextSegment header or the body. |  | Embedding |
| **CamelLangChain4jEmbeddingsEmbeddings** (producer) Constant: [`EMBEDDINGS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddingstore/latest/org/apache/camel/component/langchain4j/embeddingstore/LangChain4jEmbeddingStoreHeaders.html#EMBEDDINGS) | The Embeddings that a batch ADD stores, as the langchain4j-embeddings producer sets them for a List body. When set, ADD stores them all and ignores the CamelLangChain4jEmbeddingsEmbedding header. |  | List |
| **CamelLangChain4jEmbeddingsTextSegment** (producer) Constant: [`TEXT_SEGMENT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddingstore/latest/org/apache/camel/component/langchain4j/embeddingstore/LangChain4jEmbeddingStoreHeaders.html#TEXT_SEGMENT) | The TextSegment that ADD stores with a single embedding, as the langchain4j-embeddings producer sets it. With an embeddingModel and no CamelLangChain4jEmbeddingsEmbedding header, ADD and SEARCH embed this TextSegment instead of the body. |  | TextSegment |
| **CamelLangChain4jEmbeddingsTextSegments** (producer) Constant: [`TEXT_SEGMENTS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddingstore/latest/org/apache/camel/component/langchain4j/embeddingstore/LangChain4jEmbeddingStoreHeaders.html#TEXT_SEGMENTS) | The TextSegments that a batch ADD stores with the embeddings of the CamelLangChain4jEmbeddingsEmbeddings header, one per embedding and in the same order, as the langchain4j-embeddings producer sets them. When not set, a List of TextSegment body is used. |  | List |

## Message Body

The message body at each side of the LangChain4j Embedding Store component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `list` | 
ADD and SEARCH take the embedding from the CamelLangChain4jEmbeddingsEmbedding header (a batch ADD from the CamelLangChain4jEmbeddingsEmbeddings header) and ignore the body, but with an embeddingModel and no such header they embed the body: text, bytes, a stream or a file read as text, or a LangChain4j TextSegment as is with its metadata. Another body, such as a Map or a POJO, fails, as does no body: convert it to text first. ADD embeds a List of String or TextSegment as a batch, one entry per element, and SEARCH fails on a List. REMOVE takes the id as text or a Collection of String ids, unless the CamelLangchain4jEmbeddingStoreFilter header is set, and fails on another body.

-   With `action=SEARCH`: `text`, `bytes`, `stream` or `file`
    
-   With `action=REMOVE`: `text` or `list`
    





 |
| **Producer output** | `text`, `list` or `unchanged` | 

By the action, from the endpoint or the CamelLangchain4jEmbeddingStoreAction header: the id of the added embedding as a String for ADD, a List of the ids for a batch ADD, and a List of EmbeddingMatch for SEARCH (a List of the matched texts with returnTextContent). REMOVE keeps the body.

-   With `action=ADD`: `text` or `list`
    
-   With `action=REMOVE`: `unchanged`
    
-   With `action=SEARCH`: `list`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).