# LangChain4j Embedding Store

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store texts in a vector database, and find them by their meaning. It works the same way with Qdrant, Milvus, Weaviate, Pinecone, PostgreSQL and [many more](https://docs.langchain4j.dev/integrations/embedding-stores/), so you can change the database and keep the route.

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

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (10) | [Message Headers](#_generated_headers) (10) | [Message Body](#_generated_body)

## Example

The first route stores a text, and the second one finds the texts that are close to a question:

**Java**

```java
from("direct:store")
    .to("langchain4j-embeddings:docs")
    .to("langchain4j-embeddingstore:docs?action=ADD");

from("direct:search")
    .to("langchain4j-embeddings:docs")
    .to("langchain4j-embeddingstore:docs?action=SEARCH&minScore=0.7"
        + "&returnTextContent=true")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:store"/>
    <to uri="langchain4j-embeddings:docs"/>
    <to uri="langchain4j-embeddingstore:docs?action=ADD"/>
  </route>
  <route>
    <from uri="direct:search"/>
    <to uri="langchain4j-embeddings:docs"/>
    <to uri="langchain4j-embeddingstore:docs?action=SEARCH&amp;minScore=0.7&amp;
             returnTextContent=true"/>
    <log message="${body}"/>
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
            uri: langchain4j-embeddings:docs
        - to:
            uri: langchain4j-embeddingstore:docs
            parameters:
              action: ADD

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - to:
            uri: langchain4j-embeddingstore:docs
            parameters:
              action: SEARCH
              minScore: 0.7
              returnTextContent: true
        - log:
            message: "${body}"
```

Send _"Parcels are delivered within three days"_ to the first route. Then _"How long does shipping take?"_ finds it, although the two have no word in common.

The [LangChain4j Embeddings](langchain4j-embeddings-component.md) component turns a text into numbers, its _vector_. Texts that mean the same have vectors that are close to each other, and this is what the database searches for.

Set the store and the embedding model in `application.properties`. This needs no database, and uses a free model on your own machine, after `ollama pull all-minilm`:

```properties
camel.component.langchain4j-embeddings.provider = ollama
camel.component.langchain4j-embeddings.model-name = all-minilm
camel.component.langchain4j-embeddings.base-url = http://localhost:11434

camel.beans.docs = #class:dev.langchain4j.store.embedding.inmemory.InMemoryEmbeddingStore
```

The `InMemoryEmbeddingStore` is for tests only, as it forgets everything when Camel stops.

> **Important**
> Store and search with the same embedding model. The vectors of two models do not fit together. When you change the model, store all texts again.

The [LangChain4j Ingest](langchain4j-ingest-component.md) component cuts long documents into pieces, and stores them in the same way. To let a model answer with the texts that you found, see [LLM Integration Guide](ai-llm-integration-guide.md).

## Choose the Database

The store is a bean of the type `EmbeddingStore`. Each database has a module of LangChain4j that you add to your project, and a class for the store:

  
| Database | Module | Class |
| --- | --- | --- |
| Qdrant | `langchain4j-qdrant` | `dev.langchain4j.store.embedding.qdrant.QdrantEmbeddingStore` |
| Milvus | `langchain4j-milvus` | `dev.langchain4j.store.embedding.milvus.MilvusEmbeddingStore` |
| Weaviate | `langchain4j-weaviate` | `dev.langchain4j.store.embedding.weaviate.WeaviateEmbeddingStore` |
| Pinecone | `langchain4j-pinecone` | `dev.langchain4j.store.embedding.pinecone.PineconeEmbeddingStore` |
| PostgreSQL | `langchain4j-pgvector` | `dev.langchain4j.store.embedding.pgvector.PgVectorEmbeddingStore` |

This is the store for Qdrant. The others are made in the same way, with the settings of their own:

**Java**

```java
@BindToRegistry
public EmbeddingStore<TextSegment> docs() {
    return QdrantEmbeddingStore.builder()
        .host("localhost")
        .port(6334)
        .collectionName("docs")
        .build();
}
```

**XML**

```xml
<camel>
  <bean name="docs"
        type="dev.langchain4j.store.embedding.qdrant.QdrantEmbeddingStore"
        builderClass="dev.langchain4j.store.embedding.qdrant.QdrantEmbeddingStore$Builder">
    <properties>
      <property key="host" value="localhost"/>
      <property key="port" value="6334"/>
      <property key="collectionName" value="docs"/>
    </properties>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: docs
      type: dev.langchain4j.store.embedding.qdrant.QdrantEmbeddingStore
      builderClass: dev.langchain4j.store.embedding.qdrant.QdrantEmbeddingStore$Builder
      properties:
        host: localhost
        port: 6334
        collectionName: docs
```

-   When your application has only one store, Camel finds it by itself. With more than one, name it in each URI: `langchain4j-embeddingstore:docs?action=ADD&embeddingStore=#docs`. The name in the path of the URI, `docs` here, does not select the store
    
-   The option `embeddingStoreFactory` takes a bean that makes the store when the route starts
    
-   The collection or table must exist, and fit to the model. See the page of the database for how to create it. Some stores can do it for you, such as `PgVectorEmbeddingStore`
    

## Actions

  
| Action | Message | What you get |
| --- | --- | --- |
| `ADD` | The headers of `langchain4j-embeddings` | The ID, or a list of IDs |
| `SEARCH` | The headers of `langchain4j-embeddings` | A list of `EmbeddingMatch`, the closest one first, or a list of texts with `returnTextContent=true` |
| `REMOVE` | The body is an ID or a list of IDs, or a filter is set | The body stays as it is |

Set the action with the option `action`, or with the header `CamelLangchain4jEmbeddingStoreAction`, which wins.

> **Note**
> The headers of this component begin with `CamelLangchain4jEmbeddingStore`, with a small `c` in `chain`. Those of the embeddings component begin with `CamelLangChain4jEmbeddings`.

## Store Texts and Data

To store data together with the text, make the body a `TextSegment` with `Metadata`:

**Java**

```java
from("direct:storeLamp")
    .process(e -> e.getMessage().setBody(TextSegment.from(
        e.getMessage().getBody(String.class),
        Metadata.from("category", "lamps"))))
    .to("langchain4j-embeddings:docs")
    .to("langchain4j-embeddingstore:docs?action=ADD");
```

**XML**

```xml
<route>
  <from uri="direct:storeLamp"/>
  <setBody>
    <groovy>
      import dev.langchain4j.data.document.Metadata
      import dev.langchain4j.data.segment.TextSegment

      TextSegment.from(body, Metadata.from('category', 'lamps'))
    </groovy>
  </setBody>
  <to uri="langchain4j-embeddings:docs"/>
  <to uri="langchain4j-embeddingstore:docs?action=ADD"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:storeLamp
      steps:
        - setBody:
            expression:
              groovy:
                expression: |
                  import dev.langchain4j.data.document.Metadata
                  import dev.langchain4j.data.segment.TextSegment

                  TextSegment.from(body, Metadata.from('category', 'lamps'))
        - to:
            uri: langchain4j-embeddings:docs
        - to:
            uri: langchain4j-embeddingstore:docs
            parameters:
              action: ADD
```

Without an ID, each text gets a new random one. So when you store the same text again, you have it twice. The header `CamelLangchain4jEmbeddingStoreEmbeddingId` sets the ID. What is a valid ID, and if the old text is replaced, depends on the database: Qdrant needs a UUID, for example.

### Many Texts at Once

When the body is a list of texts, the model makes all vectors in one call, and one `ADD` stores them. This is much faster. You get a list of the IDs. To set them yourself, use the header `CamelLangchain4jEmbeddingStoreEmbeddingIds`, a list with one ID for each text. A list with another size fails.

## Search

Without `returnTextContent`, you also get the score, the ID and the metadata:

**Java**

```java
from("direct:searchScore")
    .to("langchain4j-embeddings:docs")
    .to("langchain4j-embeddingstore:docs?action=SEARCH&maxResults=3")
    .split(body())
        .log("${body.score}: ${body.embedded.text}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:searchScore"/>
  <to uri="langchain4j-embeddings:docs"/>
  <to uri="langchain4j-embeddingstore:docs?action=SEARCH&amp;maxResults=3"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.score}: ${body.embedded.text}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:searchScore
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - to:
            uri: langchain4j-embeddingstore:docs
            parameters:
              action: SEARCH
              maxResults: 3
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.score}: ${body.embedded.text}"
```

-   **Set `minScore`.** Without it, you always get the closest texts, also when nothing fits to the question
    
-   The score is from 0 to 1. Texts that have nothing to do with each other have about 0.5, so try some questions, and begin with 0.7. The components of the databases count in another way, and there the same two texts have another score
    
-   You get 5 texts. Set `maxResults` to change this
    
-   The headers `CamelLangchain4jEmbeddingStoreMaxResults` and `CamelLangchain4jEmbeddingStoreMinScore` change both for one message
    

### Search in a Part of the Texts

The header `CamelLangchain4jEmbeddingStoreFilter` takes a `Filter` on the metadata. It can use values of the message, such as the customer who asks:

**Java**

```java
from("direct:searchCategory")
    .process(e -> e.getMessage().setHeader(
        "CamelLangchain4jEmbeddingStoreFilter",
        MetadataFilterBuilder.metadataKey("category")
            .isEqualTo(e.getMessage().getHeader("category", String.class))))
    .to("langchain4j-embeddings:docs")
    .to("langchain4j-embeddingstore:docs?action=SEARCH&returnTextContent=true")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:searchCategory"/>
  <setHeader name="CamelLangchain4jEmbeddingStoreFilter">
    <groovy>
      import dev.langchain4j.store.embedding.filter.MetadataFilterBuilder

      MetadataFilterBuilder.metadataKey('category')
        .isEqualTo(header.category)
    </groovy>
  </setHeader>
  <to uri="langchain4j-embeddings:docs"/>
  <to uri="langchain4j-embeddingstore:docs?action=SEARCH&amp;
           returnTextContent=true"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:searchCategory
      steps:
        - setHeader:
            name: CamelLangchain4jEmbeddingStoreFilter
            expression:
              groovy:
                expression: |
                  import dev.langchain4j.store.embedding.filter.MetadataFilterBuilder

                  MetadataFilterBuilder.metadataKey('category')
                    .isEqualTo(header.category)
        - to:
            uri: langchain4j-embeddings:docs
        - to:
            uri: langchain4j-embeddingstore:docs
            parameters:
              action: SEARCH
              returnTextContent: true
        - log:
            message: "${body}"
```

## Remove Texts

The body is the ID that you got from `ADD`, or a list of IDs:

**Java**

```java
from("direct:remove")
    .setBody(simple("${header.textId}"))
    .to("langchain4j-embeddingstore:docs?action=REMOVE");
```

**XML**

```xml
<route>
  <from uri="direct:remove"/>
  <setBody>
    <simple>${header.textId}</simple>
  </setBody>
  <to uri="langchain4j-embeddingstore:docs?action=REMOVE"/>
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
              simple:
                expression: "${header.textId}"
        - to:
            uri: langchain4j-embeddingstore:docs
            parameters:
              action: REMOVE
```

To remove all texts with a value in the metadata, set the header `CamelLangchain4jEmbeddingStoreFilter` as for the search. When the header is there, the body does not count. So remove the header of an earlier search first.

Without an ID and without a filter, `REMOVE` fails, so you cannot empty the store by mistake.

## Without the Embeddings Component

When your application has a bean of the type `EmbeddingModel`, this component can make the vectors by itself. Name the bean in the option `embeddingModel`, or let Camel find it when there is only one. Then you can leave out the step with `langchain4j-embeddings`, and the body is the text, a `TextSegment`, or for `ADD` a list of them.

> **Caution**
> When the message already has the header `CamelLangChain4jEmbeddingsEmbedding`, Camel uses this vector, and not the body. Remove the headers `CamelLangChain4jEmbeddings*` before you store or search another text in the same route.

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