# Spring AI Vector Store

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store texts in a vector database, and find them by their meaning. A search for `holiday` also finds a text about `vacation`. Use it to let a model [answer from your own texts](spring-ai-chat-component.md#_retrieval_augmented_generation_rag). This works with the vector stores of [Spring AI](https://docs.spring.io/spring-ai/reference/api/vectordbs.html), such as PgVector, Qdrant, Redis and Elasticsearch.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/spring-ai-vector-store.md)
-   **Run it locally**: `camel infra run qdrant` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring-ai-vector-store</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-ai-vector-store-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-spring-ai-vector-store` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (9) | [Message Headers](#_generated_headers) (10) | [Message Body](#_generated_body)

## Example

The first route stores each file of a folder. The second one searches for the three texts that are closest to the body:

**Java**

```java
from("file:docs?noop=true")
    .convertBodyTo(String.class)
    .to("spring-ai-vector-store:docs");

from("direct:search")
    .to("spring-ai-vector-store:docs?operation=SIMILARITY_SEARCH&topK=3")
    .log("${body[0].text}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="file:docs?noop=true"/>
    <convertBodyTo type="String"/>
    <to uri="spring-ai-vector-store:docs"/>
  </route>
  <route>
    <from uri="direct:search"/>
    <to uri="spring-ai-vector-store:docs?operation=SIMILARITY_SEARCH&amp;
             topK=3"/>
    <log message="${body[0].text}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: file:docs
      parameters:
        noop: true
      steps:
        - convertBodyTo:
            type: String
        - to:
            uri: spring-ai-vector-store:docs

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: spring-ai-vector-store:docs
            parameters:
              operation: SIMILARITY_SEARCH
              topK: 3
        - log:
            message: "${body[0].text}"
```

Put some files into `docs`, one with the text `The lamp Luna has a warranty of 7 years.` Send `How long is the guarantee?` to the second route, and the log shows this text.

-   A search gives a `List` of `Document`, with the best one first. Each has `text`, `score`, `id` and `metadata`
    
-   The list also has texts that fit badly, see [Search Better](#_similarity_search). When nothing is found, it is empty, and `${body[0].text}` fails
    
-   A long text is hard to find, as one vector stands for all of it. Split it into paragraphs or chapters first
    
-   The name after `spring-ai-vector-store:` is free, and only tells your endpoints apart
    

## Choose the Vector Store

The component needs a `VectorStore` bean. The store itself needs an _embedding model_, which makes the vectors. In Spring Boot, two starters make both. This is for PostgreSQL with Ollama:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-pgvector</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-ollama</artifactId>
</dependency>
```

```properties
spring.datasource.url = jdbc:postgresql://localhost:5432/shop
spring.ai.vectorstore.pgvector.initialize-schema = true
spring.ai.ollama.embedding.model = all-minilm
```

-   With `initialize-schema`, Spring AI creates the table
    
-   There are also starters for `qdrant`, `redis`, `elasticsearch`, `opensearch`, `mongodb-atlas`, `neo4j`, `chroma`, `milvus` and `weaviate`. Put the word at the end of the name
    
-   The same embedding model must write and search. **When you change the model, store all texts again.** A wrong model often gives no error, but bad results
    
-   With several stores, name one on each endpoint with `vectorStore=#name`
    

### Create the Store Yourself

With Camel Main or the Camel CLI, create the store as a bean. `SimpleVectorStore` keeps all in memory, and is good for a first try and for tests:

**Java**

```java
@BindToRegistry("vectorStore")
public VectorStore vectorStore() {
    EmbeddingModel model = OllamaEmbeddingModel.builder()
        .ollamaApi(OllamaApi.builder()
            .baseUrl("http://localhost:11434").build())
        .options(OllamaEmbeddingOptions.builder()
            .model("all-minilm").build())
        .build();
    return SimpleVectorStore.builder(model).build();
}
```

**XML**

```xml
<camel>
  <bean name="vectorStore" type="org.springframework.ai.vectorstore.VectorStore"
        scriptLanguage="groovy">
    <script>
      import org.springframework.ai.ollama.OllamaEmbeddingModel
      import org.springframework.ai.ollama.api.*
      import org.springframework.ai.vectorstore.SimpleVectorStore

      def model = OllamaEmbeddingModel.builder()
        .ollamaApi(OllamaApi.builder().baseUrl('http://localhost:11434').build())
        .options(OllamaEmbeddingOptions.builder().model('all-minilm').build())
        .build()
      SimpleVectorStore.builder(model).build()
    </script>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: vectorStore
      type: org.springframework.ai.vectorstore.VectorStore
      scriptLanguage: groovy
      script: |
        import org.springframework.ai.ollama.OllamaEmbeddingModel
        import org.springframework.ai.ollama.api.*
        import org.springframework.ai.vectorstore.SimpleVectorStore

        def model = OllamaEmbeddingModel.builder()
          .ollamaApi(OllamaApi.builder().baseUrl('http://localhost:11434').build())
          .options(OllamaEmbeddingOptions.builder().model('all-minilm').build())
          .build()
        SimpleVectorStore.builder(model).build()
```

This needs the dependencies `org.springframework.ai:spring-ai-ollama` and, for XML and YAML, `camel-groovy`. Get the model with `ollama pull all-minilm`.

## Operations

  
| `operation` | Body | Result |
| --- | --- | --- |
| `ADD` (default) | A text, a `Document`, or a `List` of them | The header `CamelSpringAiVectorStoreDocumentIds` has the IDs. The body stays |
| `SIMILARITY_SEARCH` | A text | The body is a `List` of `Document` |
| `DELETE` | An ID, a `Document`, or a `List` of them, such as the result of a search. Without a body, the IDs of the header `CamelSpringAiVectorStoreDocumentIds` | `CamelSpringAiVectorStoreDocumentsDeleted` is how many IDs were sent, also those that did not exist |
| `UPSERT` | [Vectors](#_store_and_search_with_the_vectors_of_the_embeddings_component) that you have computed | The same as for `ADD` |

To choose it for each message, set the header `CamelSpringAiVectorStoreOperation`.

## Search Better

Without limits, a search gives the closest texts, also when none of them fits well. Set how close they must be, and search only in a part of the documents:

**Java**

```java
from("direct:lamps")
    .to("spring-ai-vector-store:docs?operation=SIMILARITY_SEARCH"
        + "&similarityThreshold=0.4"
        + "&filterExpression=file == 'lamp.txt'")
    .log("${body.size()} found");
```

**XML**

```xml
<route>
  <from uri="direct:lamps"/>
  <to uri="spring-ai-vector-store:docs?operation=SIMILARITY_SEARCH&amp;
           similarityThreshold=0.4&amp;filterExpression=file == 'lamp.txt'"/>
  <log message="${body.size()} found"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:lamps
      steps:
        - to:
            uri: spring-ai-vector-store:docs
            parameters:
              operation: SIMILARITY_SEARCH
              similarityThreshold: 0.4
              filterExpression: file == 'lamp.txt'
        - log:
            message: "${body.size()} found"
```

-   `similarityThreshold` is from 0 to 1. Each embedding model has other numbers, so look at the `score` of your results first
    
-   `filterExpression` compares the metadata of the documents, which [the next section](#_update_a_document) adds. It knows `==`, `!=`, `>`, `<`, `&&`, `||` and `in`
    
-   `topK` is how many texts you get at most, by default 5
    
-   There is a header for each of them, such as `CamelSpringAiVectorStoreFilterExpression`
    

> **Caution**
> When the filter decides what a user may see, do not put a value from outside into the text of the filter. Somebody could write another condition. Allow only known values.

## Update a Document

`ADD` gives each text a new ID. So when you store a file again, it is there twice. Make a `Document` with an ID from the file name, and the new text replaces the old one:

**Java**

```java
from("file:texts?idempotentKey=${file:name}-${file:modified}&noop=true")
    .convertBodyTo(String.class)
    .setBody().groovy("import org.springframework.ai.document.Document\nString name = headers.CamelFileName\nnew Document(UUID.nameUUIDFromBytes(name.bytes).toString(), body, [file: name])")
    .to("spring-ai-vector-store:docs");
```

**XML**

```xml
<route>
  <from uri="file:texts?idempotentKey=${file:name}-${file:modified}&amp;
             noop=true"/>
  <convertBodyTo type="String"/>
  <setBody>
    <groovy>import org.springframework.ai.document.Document
String name = headers.CamelFileName
new Document(UUID.nameUUIDFromBytes(name.bytes).toString(), body, [file: name])</groovy>
  </setBody>
  <to uri="spring-ai-vector-store:docs"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:texts
      parameters:
        idempotentKey: "${file:name}-${file:modified}"
        noop: true
      steps:
        - convertBodyTo:
            type: String
        - setBody:
            expression:
              groovy:
                expression: "import org.springframework.ai.document.Document\nString name = headers.CamelFileName\nnew Document(UUID.nameUUIDFromBytes(name.bytes).toString(), body, [file: name])"
        - to:
            uri: spring-ai-vector-store:docs
```

-   The last value, `[file: name]`, is the metadata. Add what you want to filter by, such as a language or a department
    
-   Some stores, such as Qdrant, only accept a UUID as the ID. That is why the name is made into one
    
-   When you split a file into parts, add the number of the part to the ID. When the file gets shorter, the last parts stay, so delete the old ones first
    

To delete a document, send the same ID:

**Java**

```java
from("direct:remove")
    .setBody().groovy("UUID.nameUUIDFromBytes(body.bytes).toString()")
    .to("spring-ai-vector-store:docs?operation=DELETE");
```

**XML**

```xml
<route>
  <from uri="direct:remove"/>
  <setBody>
    <groovy>UUID.nameUUIDFromBytes(body.bytes).toString()</groovy>
  </setBody>
  <to uri="spring-ai-vector-store:docs?operation=DELETE"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:remove
      steps:
        - setBody:
            expression:
              groovy:
                expression: UUID.nameUUIDFromBytes(body.bytes).toString()
        - to:
            uri: spring-ai-vector-store:docs
            parameters:
              operation: DELETE
```

`DELETE` does not use a filter. To delete by metadata, search first, and then delete the list that you get. But a search only gives `topK` documents.

## Store PDF and Word Files

[Docling](docling-component.md) reads these files, and splits them into parts that fit together. A transformer makes documents of them:

**Java**

```java
from("file:papers?noop=true&include=.*.pdf")
    .to("docling:CHUNK_HYBRID?useDoclingServe=true"
        + "&failOnPartialSuccess=true")
    .transformDataType("spring-ai-vector-store:docling-chunks")
    .to("spring-ai-vector-store:docs");
```

**XML**

```xml
<route>
  <from uri="file:papers?noop=true&amp;include=.*.pdf"/>
  <to uri="docling:CHUNK_HYBRID?useDoclingServe=true&amp;
           failOnPartialSuccess=true"/>
  <transformDataType toType="spring-ai-vector-store:docling-chunks"/>
  <to uri="spring-ai-vector-store:docs"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:papers
      parameters:
        noop: true
        include: .*.pdf
      steps:
        - to:
            uri: docling:CHUNK_HYBRID
            parameters:
              useDoclingServe: true
              failOnPartialSuccess: true
        - transformDataType:
            toType: spring-ai-vector-store:docling-chunks
        - to:
            uri: spring-ai-vector-store:docs
```

Each part has this metadata: `filename`, `chunk_index` (from 0), and, when they are known, `page_numbers` such as `[1,2]` and `headings` such as `["Report","Sales"]`. The last two are texts with JSON. So you can filter with `filename == 'report.pdf'`, and tell the user the page.

## Compute the Vectors in the Route

Normally, the store calls the embedding model. To do this in the route, for example to use a vector twice, compute it with [Spring AI Embeddings](spring-ai-embeddings-component.md). Then store it with `UPSERT`, and search with `searchByVector`:

**Java**

```java
from("direct:store")
    .to("spring-ai-embeddings:texts")
    .to("spring-ai-vector-store:docs?operation=UPSERT");

from("direct:find")
    .to("spring-ai-embeddings:texts")
    .to("spring-ai-vector-store:docs?operation=SIMILARITY_SEARCH"
        + "&searchByVector=true");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:store"/>
    <to uri="spring-ai-embeddings:texts"/>
    <to uri="spring-ai-vector-store:docs?operation=UPSERT"/>
  </route>
  <route>
    <from uri="direct:find"/>
    <to uri="spring-ai-embeddings:texts"/>
    <to uri="spring-ai-vector-store:docs?operation=SIMILARITY_SEARCH&amp;
             searchByVector=true"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:store
      steps:
        - to:
            uri: spring-ai-embeddings:texts
        - to:
            uri: spring-ai-vector-store:docs
            parameters:
              operation: UPSERT

- route:
    from:
      uri: direct:find
      steps:
        - to:
            uri: spring-ai-embeddings:texts
        - to:
            uri: spring-ai-vector-store:docs
            parameters:
              operation: SIMILARITY_SEARCH
              searchByVector: true
```

-   **With `ADD`, the vector is thrown away**, and the store computes it again
    
-   The store must support it. PgVector, Qdrant, Redis, Elasticsearch, OpenSearch, MongoDB Atlas, Neo4j, Chroma, Couchbase, MariaDB and Typesense do. The others fail with an `UnsupportedOperationException`, and so does `SimpleVectorStore`
    
-   To replace a document, set its ID in the header `CamelSpringAiVectorStoreUpsertDocumentId` first. For a `List` of texts, it is a `List` of IDs in `CamelSpringAiVectorStoreUpsertDocumentIds`
    
-   A `List` of `EmbeddedDocument` works too, and is the only way to store vectors together with metadata
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Spring AI Vector Store endpoint is configured using URI syntax:

```
spring-ai-vector-store:storeId
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.spring-ai-vector-store.`

All 9 component options

   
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