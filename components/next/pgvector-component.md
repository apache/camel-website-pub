# PGVector

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store texts and other data in a PostgreSQL table, and find them by their meaning. It uses the [pgvector](https://github.com/pgvector/pgvector) extension, so you need no other database when you already have PostgreSQL.

-   **Category**: Database, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/pgvector.md), [Quarkus](../../camel-quarkus/next/reference/extensions/pgvector.md) (JVM and native)
-   **Run it locally**: `camel infra run pgvector` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-pgvector</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-pgvector-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-pgvector</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-pgvector` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (7) | [Message Headers](#_generated_headers) (10) | [Message Body](#_generated_body)

## Example

The first route creates the table `docs`. The second one stores a text, and the third one finds the three texts that are closest to a question:

**Java**

```java
from("timer:create?repeatCount=1")
    .to("pgvector:docs?action=CREATE_TABLE&dimension=384");

from("direct:store")
    .to("langchain4j-embeddings:docs")
    .transformDataType("pgvector:embeddings")
    .to("pgvector:docs?action=UPSERT");

from("direct:search")
    .to("langchain4j-embeddings:docs")
    .transformDataType("pgvector:embeddings")
    .to("pgvector:docs?action=SIMILARITY_SEARCH")
    .transformDataType("pgvector:rag")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:create?repeatCount=1"/>
    <to uri="pgvector:docs?action=CREATE_TABLE&amp;dimension=384"/>
  </route>
  <route>
    <from uri="direct:store"/>
    <to uri="langchain4j-embeddings:docs"/>
    <transformDataType toType="pgvector:embeddings"/>
    <to uri="pgvector:docs?action=UPSERT"/>
  </route>
  <route>
    <from uri="direct:search"/>
    <to uri="langchain4j-embeddings:docs"/>
    <transformDataType toType="pgvector:embeddings"/>
    <to uri="pgvector:docs?action=SIMILARITY_SEARCH"/>
    <transformDataType toType="pgvector:rag"/>
    <log message="${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:create?repeatCount=1
      steps:
        - to:
            uri: pgvector:docs
            parameters:
              action: CREATE_TABLE
              dimension: 384

- route:
    from:
      uri: direct:store
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: pgvector:embeddings
        - to:
            uri: pgvector:docs
            parameters:
              action: UPSERT

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: pgvector:embeddings
        - to:
            uri: pgvector:docs
            parameters:
              action: SIMILARITY_SEARCH
        - transformDataType:
            toType: pgvector:rag
        - log:
            message: "${body}"
```

Send _"Parcels are delivered within three days"_ to the second route. Then _"How long does shipping take?"_ finds it, although the two have no word in common.

The [LangChain4j Embeddings](langchain4j-embeddings-component.md) component turns a text into numbers, its _vector_. Texts that mean the same have vectors that are close to each other, and this is what the database searches for.

Set the database and the embedding model in `application.properties`. This uses a free model on your own machine, after `ollama pull all-minilm`:

```properties
camel.component.langchain4j-embeddings.provider = ollama
camel.component.langchain4j-embeddings.model-name = all-minilm
camel.component.langchain4j-embeddings.base-url = http://localhost:11434

camel.beans.postgresDS = #class:org.postgresql.ds.PGSimpleDataSource
camel.beans.postgresDS.url = jdbc:postgresql://localhost:5432/postgres
camel.beans.postgresDS.user = postgres
camel.beans.postgresDS.password = secret
```

This command starts a database for it:

```bash
docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=secret pgvector/pgvector:pg18
```

> **Important**
> Store and search with the same embedding model. The vectors of two models do not fit together. When you change the model, store all texts again.

## The Database

Camel needs a `DataSource`, which is the connection to the database. When your application has only one, Camel finds it by itself. With more than one, name it in the option `dataSource=#postgresDS`.

The `DataSource` of the example makes a new connection for each call, which is slow. Use a connection pool in production. Spring Boot and Quarkus have one already. See [The Database](sql-component.md#_datasource) on the page of the SQL component for the settings of each runtime.

## Actions

```
pgvector:table[?options]
```

  
| Action | Message | What you get |
| --- | --- | --- |
| `CREATE_TABLE` | Not used. The option `dimension` is the size of the vectors, 384 if you do not set it | `true`, also when the table is there already |
| `CREATE_INDEX` | Not used | `true`. Searching gets faster with many rows |
| `UPSERT` | The body is the vector. See [Store Texts and Data](#_store_texts_and_data) | The ID. A row with the same ID is replaced |
| `SIMILARITY_SEARCH` | The body is the vector | A list of `Map`, the closest one first |
| `DELETE` | The header `CamelPgVectorRecordId` | `true`, or `false` when there was none |
| `DELETE_BY_FILTER` | See [Delete Many Rows](#_delete_by_filter) | The number of rows |
| `DROP_TABLE` | Not used | `true` |

A vector is a list of numbers, a `float[]` or a `double[]`. The table has the columns `id`, `text_content`, `metadata` and `embedding`.

Set the action with the option `action`, or with the header `CamelPgVectorAction`. The header wins over the option, and it stays on the message. So it also changes the next call to PGVector in the route.

The sizes are 384 for `all-minilm`, 768 for `nomic-embed-text` and 1536 for `text-embedding-3-small`. An index can have at most 2,000 dimensions.

> **Note**
> `CREATE_TABLE` does not change a table that exists. When you change to a model with another size, drop the table first. Otherwise each `UPSERT` fails with `expected 384 dimensions, not 768`.

## Store Texts and Data

Without an ID, each text gets a new random one. So when you store the same text again, you have it twice. Set the header `CamelPgVectorRecordId` to replace it. The header `CamelPgVectorMetadata` takes more data, best as JSON, because then you can search in it:

**Java**

```java
from("direct:storeProduct")
    .setHeader("CamelPgVectorRecordId", simple("${header.productId}"))
    .setHeader("CamelPgVectorMetadata", constant("{\"category\": \"lamps\"}"))
    .to("langchain4j-embeddings:docs")
    .transformDataType("pgvector:embeddings")
    .to("pgvector:docs?action=UPSERT");
```

**XML**

```xml
<route>
  <from uri="direct:storeProduct"/>
  <setHeader name="CamelPgVectorRecordId">
    <simple>${header.productId}</simple>
  </setHeader>
  <setHeader name="CamelPgVectorMetadata">
    <constant>{"category": "lamps"}</constant>
  </setHeader>
  <to uri="langchain4j-embeddings:docs"/>
  <transformDataType toType="pgvector:embeddings"/>
  <to uri="pgvector:docs?action=UPSERT"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:storeProduct
      steps:
        - setHeader:
            name: CamelPgVectorRecordId
            expression:
              simple:
                expression: "${header.productId}"
        - setHeader:
            name: CamelPgVectorMetadata
            expression:
              constant:
                expression: "{\"category\": \"lamps\"}"
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: pgvector:embeddings
        - to:
            uri: pgvector:docs
            parameters:
              action: UPSERT
```

The ID has at most 36 characters. The transformer `pgvector:embeddings` puts the text into the header `CamelPgVectorTextContent`. Without this transformer, set the header yourself.

## Search

`pgvector:rag` keeps only the texts. Leave it out to see how close each row is:

**Java**

```java
from("direct:searchDistance")
    .to("langchain4j-embeddings:docs")
    .transformDataType("pgvector:embeddings")
    .to("pgvector:docs?action=SIMILARITY_SEARCH")
    .split(body())
        .log("${body[distance]}: ${body[text_content]}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:searchDistance"/>
  <to uri="langchain4j-embeddings:docs"/>
  <transformDataType toType="pgvector:embeddings"/>
  <to uri="pgvector:docs?action=SIMILARITY_SEARCH"/>
  <split>
    <simple>${body}</simple>
    <log message="${body[distance]}: ${body[text_content]}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:searchDistance
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: pgvector:embeddings
        - to:
            uri: pgvector:docs
            parameters:
              action: SIMILARITY_SEARCH
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body[distance]}: ${body[text_content]}"
```

-   **You always get the closest rows**, also when nothing fits to the question. The distance is 0 when two texts are the same, and bigger when they are not alike. Try some questions to find a good limit, and filter on it: `${body[distance]} < 0.6`
    
-   You get 3 rows. Set the header `CamelPgVectorQueryTopK` to get more
    
-   The option `distanceType` changes how the distance is counted: `COSINE`, `EUCLIDEAN` or `INNER_PRODUCT`. Use the same one for the search and for `CREATE_INDEX`
    

### Search in a Part of the Table

The header `CamelPgVectorFilter` takes an SQL condition. Put a `?` for each value, and the values in `CamelPgVectorFilterParams`:

**Java**

```java
from("direct:searchCategory")
    .to("langchain4j-embeddings:docs")
    .transformDataType("pgvector:embeddings")
    .setHeader("CamelPgVectorFilter",
        constant("metadata::jsonb->>'category' = ?"))
    .setHeader("CamelPgVectorFilterParams",
        simple("${list(${header.category})}"))
    .to("pgvector:docs?action=SIMILARITY_SEARCH")
    .transformDataType("pgvector:rag")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:searchCategory"/>
  <to uri="langchain4j-embeddings:docs"/>
  <transformDataType toType="pgvector:embeddings"/>
  <setHeader name="CamelPgVectorFilter">
    <constant>metadata::jsonb->>'category' = ?</constant>
  </setHeader>
  <setHeader name="CamelPgVectorFilterParams">
    <simple>${list(${header.category})}</simple>
  </setHeader>
  <to uri="pgvector:docs?action=SIMILARITY_SEARCH"/>
  <transformDataType toType="pgvector:rag"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:searchCategory
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: pgvector:embeddings
        - setHeader:
            name: CamelPgVectorFilter
            expression:
              constant:
                expression: "metadata::jsonb->>'category' = ?"
        - setHeader:
            name: CamelPgVectorFilterParams
            expression:
              simple:
                expression: "${list(${header.category})}"
        - to:
            uri: pgvector:docs
            parameters:
              action: SIMILARITY_SEARCH
        - transformDataType:
            toType: pgvector:rag
        - log:
            message: "${body}"
```

> **Warning**
> The condition becomes a part of the SQL. Never put a value from a message into it, as a user could then read or delete other rows (SQL injection). Values belong in `CamelPgVectorFilterParams` only. See [Security Model](../../manual/security-model.md).

## Store Many Texts at Once

When the body is a list of texts, the model makes all vectors in one call, and one `UPSERT` stores all rows. This is much faster. The transformer is `pgvector:batch-embeddings`:

**Java**

```java
from("direct:storeMany")
    .to("langchain4j-embeddings:docs")
    .transformDataType("pgvector:batch-embeddings")
    .to("pgvector:docs?action=UPSERT")
    .log("Stored ${body.size} texts");
```

**XML**

```xml
<route>
  <from uri="direct:storeMany"/>
  <to uri="langchain4j-embeddings:docs"/>
  <transformDataType toType="pgvector:batch-embeddings"/>
  <to uri="pgvector:docs?action=UPSERT"/>
  <log message="Stored ${body.size} texts"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:storeMany
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: pgvector:batch-embeddings
        - to:
            uri: pgvector:docs
            parameters:
              action: UPSERT
        - log:
            message: "Stored ${body.size} texts"
```

It is one transaction: either all rows are stored, or none. You get the list of the IDs.

The headers for many rows are lists too, with one entry for each text, in the same order:

 
| Header | Value |
| --- | --- |
| `CamelPgVectorRecordIds` | The IDs. Without the header, or with `null` in it, a row gets a random ID |
| `CamelPgVectorTextContents` | The texts. The transformer sets it |
| `CamelPgVectorMetadatas` | The data of each row. The transformer sets it from the metadata of a LangChain4j `TextSegment` |
| `CamelPgVectorMetadata` | The data of all rows that have none of their own |

-   A list with another number of entries fails, before anything is stored
    
-   The headers for one row, `CamelPgVectorRecordId` and `CamelPgVectorTextContent`, fail together with a list
    
-   A list with one vector is still a list, and you get a list with one ID
    
-   When Camel repeats the call after an error, the random IDs are new ones, and you can have rows twice. Set IDs that stay the same, such as the name of the file and the number of the piece
    
-   When your route has a transaction, such as with JTA or Spring, the rows become a part of it. Otherwise the `DataSource` must use auto-commit, which is the default
    

## Replace a Document

A long document is cut into pieces, and each piece is a row. When the document changes, delete its old pieces first. `DELETE_BY_FILTER` does this, with the SQL condition in the option `deleteFilter`. In this route the body is the list of the new pieces, and the header `CamelFileName` has the name of the document:

**Java**

```java
from("direct:replaceDocument")
    .setVariable("pieces", body())
    .setHeader("CamelPgVectorFilterParams",
        simple("${list(${header.CamelFileName})}"))
    .to("pgvector:docs?action=DELETE_BY_FILTER"
        + "&deleteFilter=RAW(metadata::jsonb->>'source' = ?)")
    .setBody(variable("pieces"))
    .to("langchain4j-embeddings:docs")
    .transformDataType("pgvector:batch-embeddings")
    .setHeader("CamelPgVectorMetadata",
        simple("{\"source\": \"${escape(json,${header.CamelFileName})}\"}"))
    .to("pgvector:docs?action=UPSERT");
```

**XML**

```xml
<route>
  <from uri="direct:replaceDocument"/>
  <setVariable name="pieces">
    <simple>${body}</simple>
  </setVariable>
  <setHeader name="CamelPgVectorFilterParams">
    <simple>${list(${header.CamelFileName})}</simple>
  </setHeader>
  <to uri="pgvector:docs?action=DELETE_BY_FILTER&amp;
           deleteFilter=RAW(metadata::jsonb->>'source' = ?)"/>
  <setBody>
    <variable>pieces</variable>
  </setBody>
  <to uri="langchain4j-embeddings:docs"/>
  <transformDataType toType="pgvector:batch-embeddings"/>
  <setHeader name="CamelPgVectorMetadata">
    <simple>{"source": "${escape(json,${header.CamelFileName})}"}</simple>
  </setHeader>
  <to uri="pgvector:docs?action=UPSERT"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:replaceDocument
      steps:
        - setVariable:
            name: pieces
            expression:
              simple:
                expression: "${body}"
        - setHeader:
            name: CamelPgVectorFilterParams
            expression:
              simple:
                expression: "${list(${header.CamelFileName})}"
        - to:
            uri: pgvector:docs
            parameters:
              action: DELETE_BY_FILTER
              deleteFilter: RAW(metadata::jsonb->>'source' = ?)
        - setBody:
            expression:
              variable:
                expression: pieces
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: pgvector:batch-embeddings
        - setHeader:
            name: CamelPgVectorMetadata
            expression:
              simple:
                expression: "{\"source\": \"${escape(json,${header.CamelFileName})}\"}"
        - to:
            uri: pgvector:docs
            parameters:
              action: UPSERT
```

-   Write the condition on one line, inside `RAW(...)`, so that Camel does not change it
    
-   The condition is an option and not a header, so that no message can change what is deleted. `DELETE_BY_FILTER` fails without it, and when the header `CamelPgVectorFilter` is there from a search before
    
-   Do not use `toD` with a value of the message in the condition
    
-   These are two transactions. When the second one fails, the document is gone until you store it again. Do not store the same document twice at the same time
    

The [LangChain4j Ingest](langchain4j-ingest-component.md) component cuts documents into pieces for you.

## With the OpenAI Component

The [embeddings operation](others/openai-embeddings.md) of the OpenAI component works with OpenAI, and with the servers that have the same API. It puts the vector into the body, so you need no transformer, but you set the text yourself:

**Java**

```java
from("direct:storeOpenAI")
    .setHeader("CamelPgVectorTextContent", body())
    .to("openai:embeddings?embeddingModel={{embedding.model}}")
    .to("pgvector:docs?action=UPSERT");

from("direct:searchOpenAI")
    .to("openai:embeddings?embeddingModel={{embedding.model}}")
    .to("pgvector:docs?action=SIMILARITY_SEARCH")
    .log("${body[0][text_content]}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:storeOpenAI"/>
    <setHeader name="CamelPgVectorTextContent">
      <simple>${body}</simple>
    </setHeader>
    <to uri="openai:embeddings?embeddingModel={{embedding.model}}"/>
    <to uri="pgvector:docs?action=UPSERT"/>
  </route>
  <route>
    <from uri="direct:searchOpenAI"/>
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
      uri: direct:storeOpenAI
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
      uri: direct:searchOpenAI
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

With a list of texts, use the transformer `pgvector:batch-embeddings` between the two, as above.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The PGVector endpoint is configured using URI syntax:

```
pgvector:collection
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.pgvector.`

All 7 component options

   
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