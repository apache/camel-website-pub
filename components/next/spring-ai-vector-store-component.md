# Spring AI Vector Store

**Since Camel 4.17**

**Only producer is supported**

The Spring AI Vector Store component provides support for storing and retrieving documents in vector databases using [Spring AI](https://docs.spring.io/spring-ai/reference/api/vectordbs.md) vector store capabilities.

Vector stores enable:

-   Storage of documents with embeddings
    
-   Similarity search based on vector distance
    
-   Metadata-based filtering
    
-   Document management (add, upsert, delete)
    

## URI format

spring-ai-vector-store:storeId\[?options\]

Where **storeId** can be any string to uniquely identify the endpoint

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

The Spring AI Vector Store component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints start from. Each endpoint uses a copy, so its own options replace the options of this configuration. |  | SpringAiVectorStoreConfiguration |
| **filterExpression** (producer) | The filter on the metadata of the documents for SIMILARITY\_SEARCH, in the portable filter expression syntax of Spring AI, for example country == 'UK' && year >= 2020. The CamelSpringAiVectorStoreFilterExpression header replaces this option. Only SIMILARITY\_SEARCH uses it: DELETE does not delete by filter, and fails without ids. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs: ADD adds documents, which the vector store embeds; UPSERT writes documents with their vectors as they are, and replaces a document with the same id; DELETE deletes documents by id; SIMILARITY\_SEARCH finds the documents most similar to a query. The CamelSpringAiVectorStoreOperation header replaces this option.

Enum values:

-   ADD
    
-   DELETE
    
-   SIMILARITY\_SEARCH
    
-   UPSERT
    





 | ADD | SpringAiVectorStoreOperation |
| **searchByVector** (producer) | Whether SIMILARITY\_SEARCH of a float\[\] body, such as the vector of spring-ai-embeddings, searches with this vector. By default it searches for the text of the CamelSpringAiEmbeddingInputText header, which the vector store embeds again. The vector store must support the search with a vector, and the vector must come from the same embedding model as the stored vectors. | false | boolean |
| **similarityThreshold** (producer) | The minimum similarity score, from 0 to 1, of the documents that SIMILARITY\_SEARCH returns. The default 0.0 accepts all documents. The CamelSpringAiVectorStoreSimilarityThreshold header replaces this option. | 0 | double |
| **topK** (producer) | The maximum number of documents that SIMILARITY\_SEARCH returns. The value must not be negative. The CamelSpringAiVectorStoreTopK header replaces this option. | 5 | int |
| **vectorStore** (producer) | **Autowired** **Required** The Spring AI org.springframework.ai.vectorstore.VectorStore that the producer uses, such as a Qdrant or PGvector vector store. For ADD and for SIMILARITY\_SEARCH of a text, the vector store embeds the text with its own embedding model. |  | VectorStore |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The Spring AI Vector Store endpoint is configured using URI syntax:

spring-ai-vector-store:storeId

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **storeId** (producer) | **Required** A name that identifies the endpoint. The component does not use it otherwise, so endpoints with different names can use different options for the same vector store. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **filterExpression** (producer) | The filter on the metadata of the documents for SIMILARITY\_SEARCH, in the portable filter expression syntax of Spring AI, for example country == 'UK' && year >= 2020. The CamelSpringAiVectorStoreFilterExpression header replaces this option. Only SIMILARITY\_SEARCH uses it: DELETE does not delete by filter, and fails without ids. |  | String |
| **operation** (producer) | 
The operation that the producer performs: ADD adds documents, which the vector store embeds; UPSERT writes documents with their vectors as they are, and replaces a document with the same id; DELETE deletes documents by id; SIMILARITY\_SEARCH finds the documents most similar to a query. The CamelSpringAiVectorStoreOperation header replaces this option.

Enum values:

-   ADD
    
-   DELETE
    
-   SIMILARITY\_SEARCH
    
-   UPSERT
    





 | ADD | SpringAiVectorStoreOperation |
| **searchByVector** (producer) | Whether SIMILARITY\_SEARCH of a float\[\] body, such as the vector of spring-ai-embeddings, searches with this vector. By default it searches for the text of the CamelSpringAiEmbeddingInputText header, which the vector store embeds again. The vector store must support the search with a vector, and the vector must come from the same embedding model as the stored vectors. | false | boolean |
| **similarityThreshold** (producer) | The minimum similarity score, from 0 to 1, of the documents that SIMILARITY\_SEARCH returns. The default 0.0 accepts all documents. The CamelSpringAiVectorStoreSimilarityThreshold header replaces this option. | 0 | double |
| **topK** (producer) | The maximum number of documents that SIMILARITY\_SEARCH returns. The value must not be negative. The CamelSpringAiVectorStoreTopK header replaces this option. | 5 | int |
| **vectorStore** (producer) | **Autowired** **Required** The Spring AI org.springframework.ai.vectorstore.VectorStore that the producer uses, such as a Qdrant or PGvector vector store. For ADD and for SIMILARITY\_SEARCH of a text, the vector store embeds the text with its own embedding model. |  | VectorStore |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The Spring AI Vector Store component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSpringAiVectorStoreOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-vector-store/latest/org/apache/camel/component/springai/vectorstore/SpringAiVectorStoreHeaders.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   ADD
    
-   DELETE
    
-   SIMILARITY\_SEARCH
    
-   UPSERT
    





 |  | SpringAiVectorStoreOperation |
| **CamelSpringAiVectorStoreTopK** (producer) Constant: [`TOP_K`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-vector-store/latest/org/apache/camel/component/springai/vectorstore/SpringAiVectorStoreHeaders.html#TOP_K) | The maximum number of documents that SIMILARITY\_SEARCH returns. It replaces the topK option. |  | Integer |
| **CamelSpringAiVectorStoreSimilarityThreshold** (producer) Constant: [`SIMILARITY_THRESHOLD`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-vector-store/latest/org/apache/camel/component/springai/vectorstore/SpringAiVectorStoreHeaders.html#SIMILARITY_THRESHOLD) | The minimum similarity score, from 0 to 1, of the documents that SIMILARITY\_SEARCH returns. It replaces the similarityThreshold option. |  | Double |
| **CamelSpringAiVectorStoreFilterExpression** (producer) Constant: [`FILTER_EXPRESSION`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-vector-store/latest/org/apache/camel/component/springai/vectorstore/SpringAiVectorStoreHeaders.html#FILTER_EXPRESSION) | The filter on the metadata of the documents for SIMILARITY\_SEARCH, in the portable filter expression syntax of Spring AI. It replaces the filterExpression option. DELETE does not use it. |  | String |
| **CamelSpringAiVectorStoreUpsertDocumentId** (producer) Constant: [`UPSERT_DOCUMENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-vector-store/latest/org/apache/camel/component/springai/vectorstore/SpringAiVectorStoreHeaders.html#UPSERT_DOCUMENT_ID) | The id of the document that UPSERT writes from a float\[\] body: the document with this id is replaced. Without it, the document gets a random UUID. |  | String |
| **CamelSpringAiVectorStoreUpsertDocumentIds** (producer) Constant: [`UPSERT_DOCUMENT_IDS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-vector-store/latest/org/apache/camel/component/springai/vectorstore/SpringAiVectorStoreHeaders.html#UPSERT_DOCUMENT_IDS) | The ids of the documents that UPSERT writes from a List of float\[\] body, one per vector: the documents with these ids are replaced. Without it, each document gets a random UUID. |  | List |
| **CamelSpringAiVectorStoreDocumentIds** (producer) Constant: [`DOCUMENT_IDS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-vector-store/latest/org/apache/camel/component/springai/vectorstore/SpringAiVectorStoreHeaders.html#DOCUMENT_IDS) | The ids of the documents that ADD or UPSERT wrote, or that SIMILARITY\_SEARCH found. DELETE reads the ids to delete from this header when the message has no body. |  | List |
| **CamelSpringAiVectorStoreSimilarDocuments** (producer) Constant: [`SIMILAR_DOCUMENTS`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-vector-store/latest/org/apache/camel/component/springai/vectorstore/SpringAiVectorStoreHeaders.html#SIMILAR_DOCUMENTS) | The documents that SIMILARITY\_SEARCH found. The message body holds the same List. |  | List |
| **CamelSpringAiVectorStoreDocumentsAdded** (producer) Constant: [`DOCUMENTS_ADDED`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-vector-store/latest/org/apache/camel/component/springai/vectorstore/SpringAiVectorStoreHeaders.html#DOCUMENTS_ADDED) | Number of documents added by ADD, or written by UPSERT. |  | Integer |
| **CamelSpringAiVectorStoreDocumentsDeleted** (producer) Constant: [`DOCUMENTS_DELETED`](https://javadoc.io/doc/org.apache.camel/camel-spring-ai-vector-store/latest/org/apache/camel/component/springai/vectorstore/SpringAiVectorStoreHeaders.html#DOCUMENTS_DELETED) | Number of document IDs that DELETE gave to the vector store, as the vector store does not tell how many of them existed. |  | Integer |

## Message Body

The message body at each side of the Spring AI Vector Store component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
ADD takes a Document, a List of Document or of texts, or text (another body is added as its text); a List with another element fails. After spring-ai-embeddings, for a float\[\] (or List of float\[\]) body it adds the text of the CamelSpringAiEmbeddingInputText(s) header, which the vector store embeds again (the vector is not stored, UPSERT stores it), and a vector without its text fails. DELETE takes the id, a Document, or a List of ids or Documents (such as the result of SIMILARITY\_SEARCH); the CamelSpringAiVectorStoreDocumentIds header is used only without a body, and without ids DELETE fails (it does not delete by filter). SIMILARITY\_SEARCH takes the query text, or after spring-ai-embeddings the float\[\] body with the CamelSpringAiEmbeddingInputText header, or the float\[\] alone with searchByVector. UPSERT writes the float\[\] (or List of float\[\]) body of spring-ai-embeddings as it is, with the text of the CamelSpringAiEmbeddingInputText(s) header, or takes an EmbeddedDocument or a List of EmbeddedDocument. Otherwise no body fails. The CamelSpringAiVectorStoreOperation header overrides operation.

-   With `operation=DELETE`: `text`, `list`, `pojo` or `null`
    
-   With `operation=SIMILARITY_SEARCH`: `text` or `list`
    
-   With `operation=UPSERT`: `list` or `pojo`
    





 |
| **Producer output** | `unchanged` | 

SIMILARITY\_SEARCH gives the List of Document found. ADD, UPSERT and DELETE keep the body, with the ids and the count in headers.

-   With `operation=SIMILARITY_SEARCH`: `list`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Operations

The component supports four operations:

### ADD Operation

Stores documents in the vector store. Can accept:

-   String text (embeddings will be generated automatically)
    
-   Document objects
    
-   List of Documents or of String texts (an element of another type fails)
    
-   The chunks of Docling, once the `spring-ai-vector-store:docling-chunks` transformer has mapped them to Documents (see [Add Docling Chunks](#_add_docling_chunks))
    
-   Output from the spring-ai-embeddings component: a `float[]` body with the `CamelSpringAiEmbeddingInputText` header, or a List of `float[]` body with the `CamelSpringAiEmbeddingInputTexts` header with one text per vector. ADD stores the text, not the vector (see below). A vector without its text fails.
    

The `CamelSpringAiEmbeddingInputText(s)` headers are only used together with a vector body, so a header left over from an earlier spring-ai-embeddings call does not replace a Document or text body.

ADD of a vector stores its text, and the vector store embeds the text again with its own embedding model, because a Spring AI `Document` has no vector and `VectorStore.add` always embeds. The vector of the body is not stored, and ADD gives the vector store a document without metadata. To store the vector itself, use UPSERT.

After documents are added, the component sets the `CamelSpringAiVectorStoreDocumentIds` header containing a list of the IDs of the added documents. This allows you to reference or track the stored documents in subsequent processing steps.

> **Note**
> **Best Practice:** Use the ADD operation directly with the vector store component when working with text. The component will automatically handle embedding generation internally if the vector store is configured with an embedding model. This is the recommended approach as it simplifies your routes and reduces the number of steps.

### UPSERT Operation

Writes vectors that are already computed, such as the output of the spring-ai-embeddings component, as they are. The embedding model of the vector store is not called. A document with the same ID is replaced, otherwise a new document is added. UPSERT takes:

-   A `float[]` body with the `CamelSpringAiEmbeddingInputText` header, the text of the vector. The `CamelSpringAiVectorStoreUpsertDocumentId` header is the ID of the document. Without it, the document gets a random UUID.
    
-   A List of `float[]` body with the `CamelSpringAiEmbeddingInputTexts` header, with one text per vector. The `CamelSpringAiVectorStoreUpsertDocumentIds` header is the List of IDs, with one ID per vector. Without it, each document gets a random UUID.
    
-   A Spring AI `EmbeddedDocument` (a Document with its vector), or a List of `EmbeddedDocument`. The ID and the metadata are the ones of the Document, and the ID headers are not used.
    

A vector without its text fails, and so does a List of texts or of IDs with another size than the List of vectors.

Like ADD, UPSERT sets the `CamelSpringAiVectorStoreDocumentsAdded` header to the number of documents written, and the `CamelSpringAiVectorStoreDocumentIds` header to their IDs. UPSERT does not read the IDs from `CamelSpringAiVectorStoreDocumentIds`, as ADD, UPSERT and SIMILARITY\_SEARCH set this header to their own output IDs.

The vector store must support UPSERT. In Spring AI 2.1, the Chroma, Couchbase, Elasticsearch, MariaDB, MongoDB Atlas, Neo4j, OpenSearch, PgVector, Qdrant, Redis and Typesense vector stores do. With another vector store, such as `SimpleVectorStore`, UPSERT fails with an `UnsupportedOperationException` and nothing is written: use ADD instead. Some vector stores only accept IDs in a given format, for example Qdrant needs UUIDs.

### DELETE Operation

Removes documents from the vector store by their IDs. The body has the documents to delete: an ID, a Document, or a List of IDs or of Documents (such as the result of SIMILARITY\_SEARCH). Only when there is no body, the IDs are taken from the `CamelSpringAiVectorStoreDocumentIds` header. The body comes first because ADD and SIMILARITY\_SEARCH set this header to their own output IDs.

DELETE does not delete by filter: the `filterExpression` option and the `CamelSpringAiVectorStoreFilterExpression` header are only used by SIMILARITY\_SEARCH. Without IDs in the body or the header, DELETE fails with an `IllegalArgumentException`, and nothing is deleted.

The `CamelSpringAiVectorStoreDocumentsDeleted` header is the number of IDs given to the vector store. The Spring AI `VectorStore` API does not tell how many of them existed, so IDs that are not in the store are counted too.

### SIMILARITY\_SEARCH Operation

Searches for documents similar to a query text. After the spring-ai-embeddings component, where the body is the `float[]` vector of the text, the query is the text in the `CamelSpringAiEmbeddingInputText` header (the vector store embeds the query itself).

With the `searchByVector` option, the `float[]` body is the query: the vector store searches with this vector, and does not embed a text. The `CamelSpringAiEmbeddingInputText` header is then not needed. A text body is still searched as a text. The vector store must support the search with a vector, as for UPSERT, otherwise the search fails with an `UnsupportedOperationException`. The `topK`, `similarityThreshold` and `filterExpression` options and headers apply as for a text.

The component returns matching documents in the message body and sets the following headers:

-   `CamelSpringAiVectorStoreSimilarDocuments` - List of Document objects found
    
-   `CamelSpringAiVectorStoreDocumentIds` - List of IDs of the found documents
    

### ADD or UPSERT

-   With ADD and a text query, the vector store embeds the texts with its own embedding model, when it writes and when it searches. This is the simplest way.
    
-   With UPSERT and `searchByVector`, the route computes the vectors, for example with the spring-ai-embeddings component, and the vector store writes and searches with these vectors as they are. Use it to choose the embedding model in the route, or to embed each text only once.
    

> **Important**
> Use the same embedding model, with the same settings, to write and to search. A vector of another model gives meaningless results, and no error is raised. This also applies when you mix the operations: documents written with UPSERT and searched with a text use the embedding model of the vector store for the query, and documents written with ADD and searched with `searchByVector` use the model of the route for the query.

## Usage Examples

### Add Documents from Text (Recommended)

This is the **recommended best practice** for adding documents. The vector store component handles embedding generation internally:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:store")
    .to("spring-ai-vector-store:myStore?operation=ADD&vectorStore=#vectorStore");
```

```xml
<route>
  <from uri="direct:store"/>
  <to uri="spring-ai-vector-store:myStore?operation=ADD&amp;vectorStore=#vectorStore"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:store
      steps:
        - to:
            uri: spring-ai-vector-store:myStore
            parameters:
              operation: ADD
              vectorStore: "#vectorStore"
```

When you send plain text to this route, the component automatically: 1. Generates embeddings using the embedding model configured in the vector store 2. Creates a Document object 3. Stores it in the vector store

This single-step approach is simpler and more efficient than manually chaining the embeddings component.

### Add Docling Chunks

The `CHUNK_HYBRID` and `CHUNK_HIERARCHICAL` operations of the [Docling](docling-component.md) component split a document into chunks (`ai.docling.serve.api.chunk.response.Chunk`): a `ChunkDocumentResponse` body, or the `List` of its chunks with `contentInBody=true`. The `spring-ai-vector-store:docling-chunks` data type transformer maps them to a `List` of Spring AI `Document`, in their order, which `ADD` stores with one `VectorStore.add` call (how the embeddings are computed in batches depends on the vector store). A single `Chunk`, after a split, becomes a `Document`.

The text of a document is the text of the chunk as Docling gives it (`Chunk.getText()`), not its raw text. Its metadata has these keys, without the ones whose value is absent, as a `Document` takes no null value:

  
| Key | Type | Value |
| --- | --- | --- |
| `filename` | `String` | The file name of the source document. |
| `chunk_index` | `Integer` | The zero-based index of the chunk in the document. |
| `page_numbers` | `String` | The pages the chunk is on, as a JSON array in the order of the chunk, such as `[1,2]`. |
| `headings` | `String` | The headings the chunk is under, as a JSON array in the order of the chunk, such as `["Report","Intro"]`. |

The page numbers and the headings are JSON text, as in the `TextSegment` of the `langchain4j-embeddings:docling-chunks` transformer of the [LangChain4j Embeddings](langchain4j-embeddings-component.md) component, whose metadata takes no `List`: both give the same metadata. A search can filter on the `filename` and `chunk_index` keys, such as `filename == 'report.pdf' && chunk_index > 3`. The captions, the number of tokens, the document items and the metadata map of the chunk are not mapped. A chunk without text fails the exchange. Each document gets a new random id. The mapping uses the Docling API (`ai.docling:docling-serve-api`), which `camel-docling` brings: it is an optional dependency of this component, so a route without Docling does not get it.

A document that docling-serve converted only in part gives no chunks (see the [document status](docling-component.html#_document_status) of the Docling component), and a vector store such as `SimpleVectorStore` fails to add an empty `List`. The route below skips `ADD` then; or set `failOnPartialSuccess=true` on the Docling endpoint to fail such a document instead.

-   Java
    
-   YAML
    

```java
from("file:///data/documents?include=.*\\.pdf")
    .setHeader("CamelDoclingInputFilePath", simple("${file:absolute.path}"))
    .to("docling:CHUNK_HYBRID?useDoclingServe=true")
    .transformDataType(new DataType("spring-ai-vector-store:docling-chunks"))
    .filter(simple("${size()} > 0"))
        .to("spring-ai-vector-store:myStore?operation=ADD&vectorStore=#vectorStore")
    .end();
```

```yaml
- route:
    from:
      uri: file:///data/documents
      parameters:
        include: ".*\\.pdf"
      steps:
        - setHeader:
            name: CamelDoclingInputFilePath
            expression:
              simple:
                expression: "${file:absolute.path}"
        - to:
            uri: docling:CHUNK_HYBRID
            parameters:
              useDoclingServe: true
        - transformDataType:
            toType: "spring-ai-vector-store:docling-chunks"
        - filter:
            expression:
              simple:
                expression: "${size()} > 0"
            steps:
              - to:
                  uri: spring-ai-vector-store:myStore
                  parameters:
                    operation: ADD
                    vectorStore: "#vectorStore"
```

### Add from Embeddings Component (Alternative)

ADD also takes the output of the spring-ai-embeddings component, for example in a route that needs the vectors for something else too. ADD stores the text of the `CamelSpringAiEmbeddingInputText` header, and the vector store embeds it again, so the vectors of the embeddings component are not stored:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:embedAndStore")
    .to("spring-ai-embeddings:test?embeddingModel=#embeddingModel")
    .to("spring-ai-vector-store:test?vectorStore=#vectorStore");
```

```xml
<route>
  <from uri="direct:embedAndStore"/>
  <to uri="spring-ai-embeddings:test?embeddingModel=#embeddingModel"/>
  <to uri="spring-ai-vector-store:test?vectorStore=#vectorStore"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:embedAndStore
      steps:
        - to:
            uri: spring-ai-embeddings:test
            parameters:
              embeddingModel: "#embeddingModel"
        - to:
            uri: spring-ai-vector-store:test
            parameters:
              vectorStore: "#vectorStore"
```

> **Note**
> A change to the vectors between the two endpoints has no effect with ADD. To store the vectors of the embeddings component, use UPSERT (shown below). For most use cases, the direct ADD operation (shown above) is preferred.

### Store and Search with the Vectors of the Embeddings Component

UPSERT stores the vectors that the spring-ai-embeddings component computes, and `searchByVector` searches with the vector of the query. The vector store does not embed any text, so it must support UPSERT and the search with a vector.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:store")
    .to("spring-ai-embeddings:embed?embeddingModel=#embeddingModel")
    .to("spring-ai-vector-store:myStore?operation=UPSERT&vectorStore=#vectorStore");

from("direct:search")
    .to("spring-ai-embeddings:embed?embeddingModel=#embeddingModel")
    .to("spring-ai-vector-store:myStore?operation=SIMILARITY_SEARCH&searchByVector=true&topK=5&vectorStore=#vectorStore");
```

```xml
<route>
  <from uri="direct:store"/>
  <to uri="spring-ai-embeddings:embed?embeddingModel=#embeddingModel"/>
  <to uri="spring-ai-vector-store:myStore?operation=UPSERT&amp;vectorStore=#vectorStore"/>
</route>
<route>
  <from uri="direct:search"/>
  <to uri="spring-ai-embeddings:embed?embeddingModel=#embeddingModel"/>
  <to uri="spring-ai-vector-store:myStore?operation=SIMILARITY_SEARCH&amp;searchByVector=true&amp;topK=5&amp;vectorStore=#vectorStore"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:store
      steps:
        - to:
            uri: spring-ai-embeddings:embed
            parameters:
              embeddingModel: "#embeddingModel"
        - to:
            uri: spring-ai-vector-store:myStore
            parameters:
              operation: UPSERT
              vectorStore: "#vectorStore"
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: spring-ai-embeddings:embed
            parameters:
              embeddingModel: "#embeddingModel"
        - to:
            uri: spring-ai-vector-store:myStore
            parameters:
              operation: SIMILARITY_SEARCH
              searchByVector: true
              topK: 5
              vectorStore: "#vectorStore"
```

To replace a document, for example when its text changes, set its ID in the `CamelSpringAiVectorStoreUpsertDocumentId` header (or the IDs in `CamelSpringAiVectorStoreUpsertDocumentIds` for a List of texts) before UPSERT.

### Similarity Search

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:search")
    .setBody(constant("What is AI?"))
    .to("spring-ai-vector-store:myStore?operation=SIMILARITY_SEARCH&topK=5&similarityThreshold=0.7")
    .log("Found ${header.CamelSpringAiVectorStoreSimilarDocuments.size()} similar documents")
    .log("Document IDs: ${header.CamelSpringAiVectorStoreDocumentIds}");
```

```xml
<route>
  <from uri="direct:search"/>
  <setBody><constant>What is AI?</constant></setBody>
  <to uri="spring-ai-vector-store:myStore?operation=SIMILARITY_SEARCH&amp;topK=5&amp;similarityThreshold=0.7"/>
  <log message="Found ${header.CamelSpringAiVectorStoreSimilarDocuments.size()} similar documents"/>
  <log message="Document IDs: ${header.CamelSpringAiVectorStoreDocumentIds}"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - setBody:
            constant: "What is AI?"
        - to:
            uri: spring-ai-vector-store:myStore
            parameters:
              operation: SIMILARITY_SEARCH
              topK: 5
              similarityThreshold: 0.7
        - log:
            message: "Found ${header.CamelSpringAiVectorStoreSimilarDocuments.size()} similar documents"
        - log:
            message: "Document IDs: ${header.CamelSpringAiVectorStoreDocumentIds}"
```

### Delete Documents

Delete documents by specifying their IDs in the body:

_Java-only: Arrays.asList()_

```java
from("direct:delete")
    .setBody(constant(Arrays.asList("doc1", "doc2")))
    .to("spring-ai-vector-store:myStore?operation=DELETE");
```

You can also chain operations to search for documents and then delete the documents found:

_Java-only: Java constants and enum values_

```java
from("direct:searchAndDelete")
    .setBody(constant("outdated content"))
    .to("spring-ai-vector-store:myStore?operation=SIMILARITY_SEARCH&topK=10")
    .log("Found ${header.CamelSpringAiVectorStoreDocumentIds.size()} documents to delete")
    // DELETE deletes the List of Document that SIMILARITY_SEARCH gives in the body
    .setHeader(SpringAiVectorStoreHeaders.OPERATION, constant(SpringAiVectorStoreOperation.DELETE))
    .to("spring-ai-vector-store:myStore");
```

### Dynamic Operation

_Java-only: Java constants and enum values_

```java
from("direct:dynamic")
    .setHeader(SpringAiVectorStoreHeaders.OPERATION, constant(SpringAiVectorStoreOperation.ADD))
    .to("spring-ai-vector-store:myStore");
```

## Configuration

### Configuring the Vector Store

To use the ADD operation with automatic embedding generation (recommended), configure your vector store with an embedding model:

_Java-only: Java Spring AI SDK configuration_

```java
// Create a Qdrant Client
QdrantClient qdrantClient
                = new QdrantClient(QdrantGrpcClient.newBuilder(QDRANT.getGrpcHost(), QDRANT.getGrpcPort(), false).build());

// Create an embedding model
EmbeddingModel embeddingModel = new OllamaEmbeddingModel(ollamaApi, options);

// Create a vector store with the embedding model
// Example with Qdrant
VectorStore vectorStore = QdrantVectorStore.builder(qdrantClient, embeddingModel)
    .collectionName("my_collection")
    .initializeSchema(true)
    .build();

// Or with Simple Vector Store
VectorStore vectorStore = new SimpleVectorStore(embeddingModel);

// Register in Camel context
context.getRegistry().bind("vectorStore", vectorStore);

// Use in route - the component will use the configured embedding model
from("direct:start")
    .to("spring-ai-vector-store:test?vectorStore=#vectorStore&operation=ADD");
```

> **Important**
> Make sure your vector store is configured with an embedding model to enable automatic embedding generation when using the ADD operation with text input.

### Search Parameters

-   `topK` - Maximum number of results (default: 5)
    
-   `similarityThreshold` - Minimum similarity score 0-1 (default: 0.0)
    
-   `filterExpression` - Metadata-based filter expression (SIMILARITY\_SEARCH only, DELETE does not use it)
    
-   `searchByVector` - Search with the `float[]` body instead of the text of the `CamelSpringAiEmbeddingInputText` header (default: false)