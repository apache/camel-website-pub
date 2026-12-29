# PGVector

**Since Camel 4.19**

**Only producer is supported**

The PGVector Component provides support for interacting with [pgvector](https://github.com/pgvector/pgvector), the open-source vector similarity search extension for PostgreSQL.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-pgvector</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

pgvector:collection\[?options\]

Where **collection** represents the table name used to store vectors in the PostgreSQL database.

## Configuring the DataSource

A `javax.sql.DataSource` must be provided. It is recommended to use a connection pooling DataSource (such as HikariCP) for production deployments. The DataSource can be set on the component or endpoint configuration, or autowired from the registry.

## Actions

The `action` option of the endpoint, such as `pgvector:myTable?action=SIMILARITY_SEARCH`, or the `CamelPgVectorAction` header selects the action; the header, when set, wins over the option. Without either, the producer fails. The following actions are supported:

-   `CREATE_TABLE` - Creates the pgvector extension and a table with columns: id, text\_content, metadata, embedding
    
-   `CREATE_INDEX` - Creates an HNSW index on the embedding column for faster approximate nearest neighbor search. The index uses the distance type configured on the endpoint (default: COSINE)
    
-   `DROP_TABLE` - Drops the table
    
-   `UPSERT` - Inserts or updates a vector record. The body is the vector: a List of numbers, such as a `List<Float>` or the `List<Double>` a JSON array unmarshals to, or a `float[]` or `double[]`; each number is converted to a float, and another body fails. Set `CamelPgVectorRecordId` for the ID (auto-generated UUID if not set), `CamelPgVectorTextContent` for text, and `CamelPgVectorMetadata` for metadata. Returns the ID as a `String`. A `List` of vectors is a batch, which stores several records in one transaction, see [Batch UPSERT](#_batch_upsert)
    
-   `DELETE` - Deletes a record by `CamelPgVectorRecordId`. Returns a `Boolean`, `false` when no record had the ID
    
-   `DELETE_BY_FILTER` - Deletes the records that the SQL predicate of the `deleteFilter` endpoint option matches, with the values of `CamelPgVectorFilterParams` bound to its `?` placeholders. Returns the number of deleted records as an `Integer`. A missing or blank predicate fails rather than deleting every record, and so does the `CamelPgVectorFilter` header, see [Delete by filter](#_delete_by_filter)
    
-   `SIMILARITY_SEARCH` - Searches for similar vectors. The body is the query vector, of the same types as the single vector of `UPSERT`: a batch fails. Set `CamelPgVectorQueryTopK` for max results (default 3). Optionally set `CamelPgVectorFilter` with a SQL WHERE clause to filter results (e.g., `text_content LIKE '%hello%'`). Returns a `List<Map<String, Object>>` with keys: id, text\_content, metadata, distance
    

## Defaults

-   **dimension**: `384` (matches common embedding models like `all-MiniLM-L6-v2`)
    
-   **distanceType**: `COSINE` (other options: `EUCLIDEAN`, `INNER_PRODUCT`)
    

## Parameterized Filters

When using the `SIMILARITY_SEARCH` action, you can filter results using a SQL WHERE clause via the `CamelPgVectorFilter` header. For safe handling of dynamic values, use parameterized queries with `?` placeholders and provide values via the `CamelPgVectorFilterParams` header:

_Java-only: setting parameterized filter headers programmatically_

```java
from("direct:search")
    .setHeader(PgVectorHeaders.ACTION).constant(PgVectorAction.SIMILARITY_SEARCH)
    .setHeader(PgVectorHeaders.FILTER).constant("text_content LIKE ? AND metadata::jsonb->>'category' = ?")
    .setHeader(PgVectorHeaders.FILTER_PARAMS).constant(List.of("%hello%", "science"))
    .to("pgvector:documents");
```

## Batch UPSERT

`UPSERT` also takes the vectors of several records in one message, such as the embeddings of all the chunks of a document, and writes them as one JDBC batch in one transaction: either every record is stored, or none. The body is then a batch: a `List` of vectors, each a `List` of numbers, a `float[]` or a `double[]`, such as the `List<List<Float>>` that the [OpenAI](openai-component.md) component returns for several texts, or the `List<float[]>` of [Spring AI Embeddings](spring-ai-embeddings-component.md). The ID, text and metadata of each record are at the same index of `List` headers:

 
| Header | Value |
| --- | --- |
| `CamelPgVectorRecordIds` | The IDs of the records, of at most 36 characters. A missing header, or a `null` element, gets a random UUID. The IDs must be distinct. |
| `CamelPgVectorTextContents` | The texts of the records, such as the chunks that were embedded. A `null` element stores no text. |
| `CamelPgVectorMetadatas` | The metadata of the records. A record whose element is `null` takes the `CamelPgVectorMetadata` header, if set. |

Each of these headers that is set must have one element per vector: otherwise `UPSERT` fails before it takes a connection. The `CamelPgVectorMetadata` header is the metadata of every record that has none of its own, such as the source of all the chunks of a document. A batch with the `CamelPgVectorRecordId` or the `CamelPgVectorTextContent` header of a single record fails, also a batch of one: otherwise the ID of that header would not be used, and each ingest of the record would add one with a new ID. Set `CamelPgVectorRecordIds` and `CamelPgVectorTextContents` instead.

After the commit, the body is the `List<String>` of the IDs of the records, in the order of the vectors.

The generated IDs are new on each call. When the connection to the database is lost during the commit, the exchange fails even if the database committed, and a redelivery stores the records again with other IDs. A route that redelivers can set IDs that it can compute again, such as the name of the document and the index of the chunk, so that a redelivery updates the same records.

When the connection of the `DataSource` is not in auto-commit mode, such as in a JTA or Spring transaction, the batch joins that transaction and does not commit it, as the other actions do: the owner of the transaction commits it. So, unless a transaction manager commits them, the `DataSource` must give connections in auto-commit mode, which is the default of JDBC and of the connection pools.

The shape of the body tells a batch from a single vector, never a header:

-   a `List` of numbers, a `float[]` and a `double[]` are a single vector, whatever their size, and `UPSERT` returns its ID as a `String`;
    
-   a `List` that holds a vector is a batch, also when it holds only one: `UPSERT` returns a `List` of one ID;
    
-   an empty `List` is a vector without dimensions, which PostgreSQL rejects, not an empty batch.
    

A single vector with one of the `List` headers fails, rather than storing the record without the ID, text or metadata of that header. This happens with the [OpenAI](openai-component.md) component, which returns a single vector, not a `List` of one, for a `List` of one text: use the `pgvector:batch-embeddings` transformer, which makes it a batch of one, as the example of [Ingesting the chunks of a document](#_ingesting_the_chunks_of_a_document) does, or put the vector in a `List`.

## Delete by filter

`DELETE_BY_FILTER` deletes the records that a SQL predicate matches, such as the chunks of the version of a document that was ingested before. An `UPSERT` with stable IDs per chunk replaces the chunks that the new version still has, but leaves the others behind, so delete them first. The predicate is the `deleteFilter` option of the endpoint, with the values of its `?` placeholders in the `CamelPgVectorFilterParams` header, a `List` or an array. The body becomes the number of deleted records as an `Integer`, `0` when none matched.

The predicate is part of the route, as no header can set an endpoint option: only the values of its placeholders come from the message. In an endpoint URI, write it on one line as `RAW(…​)`, which keeps its spaces, quotes and `?` as they are. Camel joins the lines of a URI written on several lines without a separator, so a predicate on several lines would change.

`DELETE_BY_FILTER` fails before it takes a connection, and deletes nothing:

-   when the `deleteFilter` option is missing or blank, rather than deleting every record of the table. An endpoint with `action=DELETE_BY_FILTER` and no `deleteFilter` fails to start;
    
-   when the `CamelPgVectorFilter` header is set, also to `null`, such as for a `SIMILARITY_SEARCH` before it in the route: remove the header. `DELETE_BY_FILTER` never takes its predicate from a header.
    

Any other predicate deletes every record it matches, which can be every record of the table. `DELETE` still deletes one record by its `CamelPgVectorRecordId`, and returns a `Boolean`.

-   Java
    
-   YAML
    

```java
from("direct:delete-document")
    .setHeader(PgVectorHeaders.ACTION).constant(PgVectorAction.DELETE_BY_FILTER)
    .setHeader(PgVectorHeaders.FILTER_PARAMS).simple("${list(${header.CamelFileName})}")
    .to("pgvector:documents?deleteFilter=RAW(metadata::jsonb->>'source' = ?)")
    .log("Deleted ${body} chunks");
```

```yaml
- route:
    from:
      uri: direct:delete-document
      steps:
        - setHeader:
            name: CamelPgVectorAction
            expression:
              constant:
                expression: DELETE_BY_FILTER
        - setHeader:
            name: CamelPgVectorFilterParams
            expression:
              simple:
                expression: "${list(${header.CamelFileName})}"
        - to:
            uri: pgvector:documents
            parameters:
              deleteFilter: "RAW(metadata::jsonb->>'source' = ?)"
        - log:
            message: "Deleted ${body} chunks"
```

## Security

A SQL predicate is SQL: `SIMILARITY_SEARCH` appends the `CamelPgVectorFilter` header as the `WHERE` clause of its query, and `DELETE_BY_FILTER` the `deleteFilter` option as the `WHERE` clause of its `DELETE`, as they are. When using static, developer-controlled predicates this is safe. However, **never pass untrusted user input directly as a predicate**: set it in the route, and pass a value from a message only in `CamelPgVectorFilterParams`, whose values are bound to the `?` placeholders. Otherwise this could lead to SQL injection.

`DELETE_BY_FILTER` takes its predicate only from the `deleteFilter` endpoint option, which no header can set, and fails when the `CamelPgVectorFilter` header is set, so a route cannot delete by a predicate that it copied from a message into a header. Do not build the `deleteFilter` option out of data of the message either, such as with `toD` and `${header.name}`: this could lead to the deletion of any record of the table.

The default header filter strategy of Camel stops the sender of a message from setting `Camel*` headers, such as `CamelPgVectorFilter` and `CamelPgVectorAction`, on a consumer that uses it. A route that copies data of the message into these headers, such as with `setHeader` and an expression of a message header, gives their control to the sender. See the [security model](../../manual/security-model.md).

## OpenAI Integration

The component works directly with the [OpenAI](openai-component.md) component for embedding generation. For one text, the OpenAI embeddings endpoint returns a `List<Float>`, which is exactly the body format expected by the pgvector UPSERT and SIMILARITY\_SEARCH actions. To store the embeddings of a `List` of texts in one [batch UPSERT](#_batch_upsert), use the `pgvector:batch-embeddings` transformer, as in [Ingesting the chunks of a document](#_ingesting_the_chunks_of_a_document).

-   Java
    
-   YAML
    

```java
// Index a document
from("direct:index")
    .setVariable("text", body())
    .to("openai:embeddings?embeddingModel=nomic-embed-text")
    .setHeader(PgVectorHeaders.ACTION).constant(PgVectorAction.UPSERT)
    .setHeader(PgVectorHeaders.TEXT_CONTENT).variable("text")
    .to("pgvector:documents");

// Similarity search
from("direct:search")
    .to("openai:embeddings?embeddingModel=nomic-embed-text")
    .setHeader(PgVectorHeaders.ACTION).constant(PgVectorAction.SIMILARITY_SEARCH)
    .setHeader(PgVectorHeaders.QUERY_TOP_K).constant(5)
    .to("pgvector:documents");
```

```yaml
- route:
    from:
      uri: direct:index
      steps:
        - setVariable:
            name: text
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: openai:embeddings
            parameters:
              embeddingModel: nomic-embed-text
        - setHeader:
            name: CamelPgVectorAction
            expression:
              constant:
                expression: UPSERT
        - setHeader:
            name: CamelPgVectorTextContent
            expression:
              simple:
                expression: "${variable.text}"
        - to:
            uri: pgvector:documents

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: openai:embeddings
            parameters:
              embeddingModel: nomic-embed-text
        - setHeader:
            name: CamelPgVectorAction
            expression:
              constant:
                expression: SIMILARITY_SEARCH
        - setHeader:
            name: CamelPgVectorQueryTopK
            expression:
              constant:
                expression: "5"
        - to:
            uri: pgvector:documents
```

## LangChain4j Integration

This component provides data type transformers for [LangChain4j Embeddings](langchain4j-embeddings-component.md) integration:

-   `pgvector:embeddings` - Transforms LangChain4j embedding output into a format suitable for the PGVector UPSERT action
    
-   `pgvector:batch-embeddings` - Transforms the LangChain4j embeddings of a `List` of texts, in the `CamelLangChain4jEmbeddingsEmbeddings` and `CamelLangChain4jEmbeddingsTextSegments` headers, into a [batch UPSERT](#_batch_upsert): the vectors become the body, as a `List<float[]>`, and the texts and the metadata of the text segments, as JSON objects, the `CamelPgVectorTextContents` and `CamelPgVectorMetadatas` headers. The IDs are the `CamelPgVectorRecordIds` header when the route sets it, otherwise random UUIDs. It also takes the embeddings of the [OpenAI](openai-component.md) component, see [Ingesting the chunks of a document](#_ingesting_the_chunks_of_a_document)
    
-   `pgvector:rag` - Transforms similarity search results into a `List<String>` for RAG pipelines
    

-   Java
    
-   YAML
    

```java
// Store embeddings
from("direct:store")
    .to("langchain4j-embeddings:embed")
    .setHeader(PgVectorHeaders.ACTION).constant(PgVectorAction.UPSERT)
    .transformDataType(new DataType("pgvector:embeddings"))
    .to("pgvector:myCollection");

// Store the embeddings of a List of texts in one batch
from("direct:store-batch")
    .to("langchain4j-embeddings:embed")
    .setHeader(PgVectorHeaders.ACTION).constant(PgVectorAction.UPSERT)
    .transformDataType(new DataType("pgvector:batch-embeddings"))
    .to("pgvector:myCollection");

// Similarity search for RAG
from("direct:search")
    .to("langchain4j-embeddings:embed")
    .transformDataType(new DataType("pgvector:embeddings"))
    .setHeader(PgVectorHeaders.ACTION, constant(PgVectorAction.SIMILARITY_SEARCH))
    .to("pgvector:myCollection")
    .transformDataType(new DataType("pgvector:rag"));
```

```yaml
- route:
    from:
      uri: direct:store
      steps:
        - to:
            uri: langchain4j-embeddings:embed
        - setHeader:
            name: CamelPgVectorAction
            expression:
              constant:
                expression: UPSERT
        - transformDataType:
            toType: "pgvector:embeddings"
        - to:
            uri: pgvector:myCollection

- route:
    from:
      uri: direct:store-batch
      steps:
        - to:
            uri: langchain4j-embeddings:embed
        - setHeader:
            name: CamelPgVectorAction
            expression:
              constant:
                expression: UPSERT
        - transformDataType:
            toType: "pgvector:batch-embeddings"
        - to:
            uri: pgvector:myCollection

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:embed
        - transformDataType:
            toType: "pgvector:embeddings"
        - setHeader:
            name: CamelPgVectorAction
            expression:
              constant:
                expression: SIMILARITY_SEARCH
        - to:
            uri: pgvector:myCollection
        - transformDataType:
            toType: "pgvector:rag"
```

## Ingesting the chunks of a document

A retrieval-augmented generation (RAG) pipeline splits each document into chunks, embeds them, and stores them. The route below embeds all the chunks of a document in one call to the [OpenAI](openai-component.md) component, and stores them in one [batch UPSERT](#_batch_upsert), with the name of the document in the metadata of every chunk. Before that, it deletes the chunks of the version of the document that was ingested before, by that name, so a shorter version leaves no chunk behind. The body is the `List` of the text chunks of one document, such as the output of a chunking step, and the `CamelFileName` header names the document.

The `pgvector:batch-embeddings` transformer turns the output of OpenAI into the message of the batch UPSERT:

-   the vectors of the body, a `List<List<Float>>`, become the body, as a `List<float[]>`. For a document of one chunk, OpenAI returns a single vector, a `List<Float>`, which becomes a batch of one;
    
-   the texts of the `CamelOpenAIOriginalText` header, a `List<String>`, or the `String` of a single chunk, become the `CamelPgVectorTextContents` header, in the same order. A number of texts other than the number of vectors fails;
    
-   OpenAI gives no metadata per text: the transformer removes the `CamelPgVectorMetadatas` header, so the `CamelPgVectorMetadata` header is the metadata of every chunk. A route with metadata per chunk sets `CamelPgVectorMetadatas` after the transformer.
    

The transformer reads the headers of LangChain4j first: a route that embeds with both [LangChain4j Embeddings](langchain4j-embeddings-component.md) and OpenAI removes the `CamelLangChain4jEmbeddingsEmbeddings` and `CamelLangChain4jEmbeddingsTextSegments` headers before it calls OpenAI.

The `DELETE_BY_FILTER` and the `UPSERT` are two transactions: when the embedding, the transformer or the `UPSERT` fails, the document has no chunks until it is ingested again. Ingest the versions of a document one at a time: when two exchanges ingest the same file name at the same time, both can delete before either stores its chunks, and the chunks of both versions are kept.

The example uses the `nomic-embed-text` model of Ollama, as the [OpenAI Integration](#_openai_integration) above: set the `baseUrl` of the OpenAI component to the Ollama server, such as `[http://127.0.0.1:11434/v1](http://127.0.0.1:11434/v1)`, and create the table with `dimension=768`, the number of dimensions of the vectors of this model. With another model, use the number of dimensions of its vectors.

-   Java
    
-   YAML
    

```java
from("direct:ingest")
    .setVariable("chunks", body())
    // delete the chunks of the version of the document that was ingested before: the predicate is fixed, and only
    // the name of the document comes from the message, as a bound value
    .setHeader(PgVectorHeaders.ACTION).constant(PgVectorAction.DELETE_BY_FILTER)
    .setHeader(PgVectorHeaders.FILTER_PARAMS).simple("${list(${header.CamelFileName})}")
    .to("pgvector:documents?deleteFilter=RAW(metadata::jsonb->>'source' = ?)")
    // embed all the chunks in one call
    .setBody().variable("chunks")
    .to("openai:embeddings?embeddingModel=nomic-embed-text")
    // the vectors and the texts of the chunks, also of a document of one chunk, become a batch
    .transformDataType(new DataType("pgvector:batch-embeddings"))
    // store all the chunks in one batch, with the name of the document as the metadata of each
    .setHeader(PgVectorHeaders.ACTION).constant(PgVectorAction.UPSERT)
    .setHeader(PgVectorHeaders.METADATA).simple("{\"source\":\"${escape(json,${header.CamelFileName})}\"}")
    .to("pgvector:documents");
```

```yaml
- route:
    from:
      uri: direct:ingest
      steps:
        - setVariable:
            name: chunks
            expression:
              simple:
                expression: "${body}"
        - setHeader:
            name: CamelPgVectorAction
            expression:
              constant:
                expression: DELETE_BY_FILTER
        - setHeader:
            name: CamelPgVectorFilterParams
            expression:
              simple:
                expression: "${list(${header.CamelFileName})}"
        - to:
            uri: pgvector:documents
            parameters:
              deleteFilter: "RAW(metadata::jsonb->>'source' = ?)"
        - setBody:
            expression:
              simple:
                expression: "${variable.chunks}"
        - to:
            uri: openai:embeddings
            parameters:
              embeddingModel: nomic-embed-text
        - transformDataType:
            toType: "pgvector:batch-embeddings"
        - setHeader:
            name: CamelPgVectorAction
            expression:
              constant:
                expression: UPSERT
        - setHeader:
            name: CamelPgVectorMetadata
            expression:
              simple:
                expression: '{"source":"${escape(json,${header.CamelFileName})}"}'
        - to:
            uri: pgvector:documents
```

### The chunks of Docling, with their metadata

The [Docling](docling-component.md) component chunks a document along its structure, and its `docling:chunk-texts` transformer turns the chunks into the `List` of their texts, with their metadata in the `CamelDoclingChunkMetadatas` header: one JSON object per chunk, in the same order, with the `filename`, the `chunk_index`, the `page_numbers` and the `headings` of the chunk (see [Chunking for RAG Pipelines](docling-component.html#_chunking_for_rag_pipelines)). As the `pgvector:batch-embeddings` transformer removes the `CamelPgVectorMetadatas` header after OpenAI, the route copies the metadata of the chunks to it after the transformer. The `maxEmbeddingInputsPerRequest` option of OpenAI sends the texts of a large document in several requests, and keeps one vector per text, in the order of the texts.

Java

```java
from("direct:ingest-chunks")
    // the List<Chunk> of docling:CHUNK_HYBRID with contentInBody=true
    .transformDataType(new DataType("docling:chunk-texts"))
    .filter(simple("${size()} > 0"))
        .to("openai:embeddings?embeddingModel=nomic-embed-text&maxEmbeddingInputsPerRequest=256")
        .transformDataType(new DataType("pgvector:batch-embeddings"))
        // the metadata of each chunk, after the transformer
        .setHeader(PgVectorHeaders.METADATAS).header("CamelDoclingChunkMetadatas")
        .setHeader(PgVectorHeaders.ACTION).constant(PgVectorAction.UPSERT)
        .to("pgvector:documents")
    .end();
```

YAML

```yaml
- route:
    from:
      uri: direct:ingest-chunks
      steps:
        - transformDataType:
            toType: "docling:chunk-texts"
        - filter:
            expression:
              simple:
                expression: "${size()} > 0"
            steps:
              - to:
                  uri: openai:embeddings
                  parameters:
                    embeddingModel: nomic-embed-text
                    maxEmbeddingInputsPerRequest: 256
              - transformDataType:
                  toType: "pgvector:batch-embeddings"
              - setHeader:
                  name: CamelPgVectorMetadatas
                  expression:
                    simple:
                      expression: "${header.CamelDoclingChunkMetadatas}"
              - setHeader:
                  name: CamelPgVectorAction
                  expression:
                    constant:
                      expression: UPSERT
              - to:
                  uri: pgvector:documents
```

The metadata of each chunk is stored as it is. The `CamelPgVectorMetadata` header is only the metadata of a record whose element of `CamelPgVectorMetadatas` is `null`, and it is not merged into the metadata of the chunks: the rows have no `source` key. To delete the chunks of the version of a document that was ingested before, as the `direct:ingest` route above does with the `source` key, filter on the `filename` key, with `deleteFilter=RAW(metadata::jsonb→>'filename' = ?)` and the file name in the `CamelPgVectorFilterParams` header.

The `filename` is the name that docling-serve got for the document: the name of the file without its directory, or a generated name when the body of the docling step is the content of the document rather than a file. Delete by it only when it names one document, and the same document every time, such as the files of one directory: otherwise the delete removes the chunks of another document with the same name, or none.

Each UPSERT stores the chunks as new records, with new IDs. A route that ingests the same document again can also set the `CamelPgVectorRecordIds` header to IDs that it computes again, of at most 36 characters, such as a name-based UUID of an identifier of the document that the route knows, such as the absolute path of the file, and of the `chunk_index` of each chunk: an UPSERT then updates the records of the chunks that are still there, but keeps those of a longer earlier version.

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

The PGVector component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action to perform. The CamelPgVectorAction header, when set, wins over this option.

Enum values:

-   CREATE\_TABLE
    
-   CREATE\_INDEX
    
-   DROP\_TABLE
    
-   UPSERT
    
-   DELETE
    
-   DELETE\_BY\_FILTER
    
-   SIMILARITY\_SEARCH
    





 |  | PgVectorAction |
| **configuration** (producer) | The configuration shared by the endpoints of the component. Each endpoint uses a copy of it, which its own options then change. |  | PgVectorConfiguration |
| **dataSource** (producer) | **Autowired** The javax.sql.DataSource of the PostgreSQL database. The endpoint fails to start when no DataSource is set or autowired. The producer takes a new connection from it for each message, so a pooling DataSource is recommended. |  | DataSource |
| **dimension** (producer) | The number of dimensions of the embedding column that CREATE\_TABLE creates, as vector(n). It must match the size of the vectors of the embedding model, as PostgreSQL rejects a vector of another size. The other actions do not use it. | 384 | int |
| **distanceType** (producer) | 

The distance function of SIMILARITY\_SEARCH and of the HNSW index that CREATE\_INDEX creates: COSINE (cosine distance), EUCLIDEAN (L2 distance) or INNER\_PRODUCT (the negative inner product, so the closest records have the lowest distance). A search uses the index only when both use the same distance type.

Enum values:

-   COSINE
    
-   EUCLIDEAN
    
-   INNER\_PRODUCT
    





 | COSINE | PgVectorDistanceType |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The PGVector endpoint is configured using URI syntax:

pgvector:collection

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **collection** (producer) | **Required** The name of the table that holds the records. It must be a plain SQL identifier of letters, digits and underscores that does not start with a digit. CREATE\_INDEX names the index after the table, followed by \_embedding\_idx. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action to perform. The CamelPgVectorAction header, when set, wins over this option.

Enum values:

-   CREATE\_TABLE
    
-   CREATE\_INDEX
    
-   DROP\_TABLE
    
-   UPSERT
    
-   DELETE
    
-   DELETE\_BY\_FILTER
    
-   SIMILARITY\_SEARCH
    





 |  | PgVectorAction |
| **dataSource** (producer) | **Autowired** The javax.sql.DataSource of the PostgreSQL database. The endpoint fails to start when no DataSource is set or autowired. The producer takes a new connection from it for each message, so a pooling DataSource is recommended. |  | DataSource |
| **deleteFilter** (producer) | The SQL predicate of the rows that DELETE\_BY\_FILTER deletes, as the WHERE clause of its DELETE, such as metadata::jsonb→>'source' = ?, with the values of its ? placeholders in the CamelPgVectorFilterParams header. It is route configuration, which no header can set: DELETE\_BY\_FILTER fails when it is missing or blank, and when the CamelPgVectorFilter header is set. In an endpoint uri, write it on one line as RAW(…​), which keeps its spaces, quotes and ? as they are. The other actions do not use it. WARNING: the producer appends the predicate to the SQL as it is: never build it from the data of a message, such as with toD, and pass such a value only in the CamelPgVectorFilterParams header, as this could lead to SQL injection and to the deletion of any row of the table. |  | String |
| **dimension** (producer) | The number of dimensions of the embedding column that CREATE\_TABLE creates, as vector(n). It must match the size of the vectors of the embedding model, as PostgreSQL rejects a vector of another size. The other actions do not use it. | 384 | int |
| **distanceType** (producer) | 

The distance function of SIMILARITY\_SEARCH and of the HNSW index that CREATE\_INDEX creates: COSINE (cosine distance), EUCLIDEAN (L2 distance) or INNER\_PRODUCT (the negative inner product, so the closest records have the lowest distance). A search uses the index only when both use the same distance type.

Enum values:

-   COSINE
    
-   EUCLIDEAN
    
-   INNER\_PRODUCT
    





 | COSINE | PgVectorDistanceType |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The PGVector component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelPgVectorAction** (producer) Constant: [`ACTION`](https://javadoc.io/doc/org.apache.camel/camel-pgvector/latest/org/apache/camel/component/pgvector/PgVectorHeaders.html#ACTION) | 
The action that the producer performs. It replaces the action option.

Enum values:

-   CREATE\_TABLE
    
-   CREATE\_INDEX
    
-   DROP\_TABLE
    
-   UPSERT
    
-   DELETE
    
-   DELETE\_BY\_FILTER
    
-   SIMILARITY\_SEARCH
    





 |  | String |
| **CamelPgVectorRecordId** (producer) Constant: [`RECORD_ID`](https://javadoc.io/doc/org.apache.camel/camel-pgvector/latest/org/apache/camel/component/pgvector/PgVectorHeaders.html#RECORD_ID) | The id of the record, of at most 36 characters. UPSERT of a single vector inserts the record with this id or replaces it, and uses a random UUID when the header is not set. DELETE requires it. UPSERT of a batch with this header fails: a batch takes its ids from CamelPgVectorRecordIds, also a batch of one. |  | String |
| **CamelPgVectorQueryTopK** (producer) Constant: [`QUERY_TOP_K`](https://javadoc.io/doc/org.apache.camel/camel-pgvector/latest/org/apache/camel/component/pgvector/PgVectorHeaders.html#QUERY_TOP_K) | The maximum number of results to return for similarity search. | 3 | Integer |
| **CamelPgVectorTextContent** (producer) Constant: [`TEXT_CONTENT`](https://javadoc.io/doc/org.apache.camel/camel-pgvector/latest/org/apache/camel/component/pgvector/PgVectorHeaders.html#TEXT_CONTENT) | The text that UPSERT of a single vector stores in the text\_content column of the record. UPSERT of a batch with this header fails: a batch takes its texts from CamelPgVectorTextContents, also a batch of one. |  | String |
| **CamelPgVectorMetadata** (producer) Constant: [`METADATA`](https://javadoc.io/doc/org.apache.camel/camel-pgvector/latest/org/apache/camel/component/pgvector/PgVectorHeaders.html#METADATA) | The metadata that UPSERT stores in the metadata column of the record, a TEXT column. For a batch, it is the metadata of every row that has none in the CamelPgVectorMetadatas header, such as the source of the chunks of a document. The producer does not check the value; the pgvector:embeddings transformer sets it as a JSON object. |  | String |
| **CamelPgVectorRecordIds** (producer) Constant: [`RECORD_IDS`](https://javadoc.io/doc/org.apache.camel/camel-pgvector/latest/org/apache/camel/component/pgvector/PgVectorHeaders.html#RECORD_IDS) | The ids of the rows of a batch UPSERT, a List with one id of at most 36 characters per vector of the body, in the same order. A missing header, or a null element, gets a random UUID. The ids must be distinct. A single vector with this header fails. |  | List |
| **CamelPgVectorTextContents** (producer) Constant: [`TEXT_CONTENTS`](https://javadoc.io/doc/org.apache.camel/camel-pgvector/latest/org/apache/camel/component/pgvector/PgVectorHeaders.html#TEXT_CONTENTS) | The texts of the rows of a batch UPSERT, a List with one text per vector of the body, in the same order, such as the chunks that were embedded. A null element stores no text. A single vector with this header fails. |  | List |
| **CamelPgVectorMetadatas** (producer) Constant: [`METADATAS`](https://javadoc.io/doc/org.apache.camel/camel-pgvector/latest/org/apache/camel/component/pgvector/PgVectorHeaders.html#METADATAS) | The metadata of the rows of a batch UPSERT, a List with one value per vector of the body, in the same order. A row whose element is null takes the CamelPgVectorMetadata header, if set. The pgvector:batch-embeddings transformer sets the metadata of the text segments of langchain4j-embeddings, as JSON objects, and removes the header for openai embeddings, which give no metadata per text. A single vector with this header fails. |  | List |
| **CamelPgVectorFilter** (producer) Constant: [`FILTER`](https://javadoc.io/doc/org.apache.camel/camel-pgvector/latest/org/apache/camel/component/pgvector/PgVectorHeaders.html#FILTER) | The SQL predicate of SIMILARITY\_SEARCH, as its WHERE clause. It reads the id, text\_content and metadata columns, such as metadata::jsonb→>'category' = ?, with the values of its ? placeholders in the CamelPgVectorFilterParams header. DELETE\_BY\_FILTER fails when it is set: its predicate is the deleteFilter endpoint option. WARNING: the producer appends the predicate to the SQL as it is: set it in the route, and pass a value from a message only as a parameter, never in the predicate, as this could lead to SQL injection. |  | String |
| **CamelPgVectorFilterParams** (producer) Constant: [`FILTER_PARAMS`](https://javadoc.io/doc/org.apache.camel/camel-pgvector/latest/org/apache/camel/component/pgvector/PgVectorHeaders.html#FILTER_PARAMS) | The values of the ? placeholders of the CamelPgVectorFilter header of SIMILARITY\_SEARCH, or of the deleteFilter option of DELETE\_BY\_FILTER, in order. For example the filter text\_content LIKE ? AND metadata::jsonb→>'category' = ? with the List \["%hello%", "science"\]. SIMILARITY\_SEARCH binds it only when the CamelPgVectorFilter header is set. DELETE\_BY\_FILTER fails when it is not a List or an array. |  | List |

## Message Body

The message body at each side of the PGVector component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `list` or `null` | 
By the action in the action option or the CamelPgVectorAction header: the vector as a List of numbers, such as the List of Double a JSON array unmarshals to, or a float or double array for UPSERT and SIMILARITY\_SEARCH, with the id, text and metadata of UPSERT in headers. UPSERT also takes a batch, a List of such vectors, such as a List of List of Float or a List of float\[\], with the ids, texts and metadata of its rows in List headers. CREATE\_TABLE, CREATE\_INDEX, DROP\_TABLE, DELETE and DELETE\_BY\_FILTER do not read the body, DELETE takes the id from the CamelPgVectorRecordId header and DELETE\_BY\_FILTER the SQL predicate from the deleteFilter option. Another body fails: the pgvector:embeddings and pgvector:batch-embeddings data type transformers build the body from the output of langchain4j-embeddings.

-   With `action=UPSERT`: `list`
    
-   With `action=SIMILARITY_SEARCH`: `list`
    
-   With `action=CREATE_TABLE`: `any`
    
-   With `action=CREATE_INDEX`: `any`
    
-   With `action=DROP_TABLE`: `any`
    
-   With `action=DELETE`: `any`
    
-   With `action=DELETE_BY_FILTER`: `any`
    





 |
| **Producer output** | `value`, `text` or `list` | 

By the action: a Boolean for CREATE\_TABLE, CREATE\_INDEX, DROP\_TABLE and DELETE (false when no record had the id), the number of deleted rows as an Integer for DELETE\_BY\_FILTER, the record id as a String for UPSERT of a single vector, or the List of String of the ids of a batch, in the order of its vectors, and a List of Map with the keys id, text\_content, metadata and distance for SIMILARITY\_SEARCH.

-   With `action=CREATE_TABLE`: `value` (`java.lang.Boolean`)
    
-   With `action=CREATE_INDEX`: `value` (`java.lang.Boolean`)
    
-   With `action=DROP_TABLE`: `value` (`java.lang.Boolean`)
    
-   With `action=DELETE`: `value` (`java.lang.Boolean`)
    
-   With `action=DELETE_BY_FILTER`: `value` (`java.lang.Integer`)
    
-   With `action=UPSERT`: `text` or `list`
    
-   With `action=SIMILARITY_SEARCH`: `list` (`java.util.List<java.util.Map<java.lang.String, java.lang.Object>>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).