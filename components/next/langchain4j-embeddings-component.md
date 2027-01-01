# LangChain4j Embeddings

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The LangChain4j embeddings component provides support for compute embeddings using [LangChain4j](https://docs.langchain4j.dev/) embeddings.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/langchain4j-embeddings.md), [Quarkus](../../camel-quarkus/next/reference/extensions/langchain4j-embeddings.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-embeddings</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-langchain4j-embeddings-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-langchain4j-embeddings</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-langchain4j-embeddings` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
langchain4j-embeddings:embeddingId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (12) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

Where **embeddingId** can be any string to uniquely identify the endpoint

## Usage

### Configuring the model by provider

The embedding model can be declared by its provider and the options every provider has, without a bean of the provider’s model class (since Camel 4.23). In `application.properties`, for every endpoint of the component:

```properties
camel.component.langchain4j-embeddings.provider = ollama
camel.component.langchain4j-embeddings.model-name = nomic-embed-text
camel.component.langchain4j-embeddings.base-url = http://localhost:11434
```

Or on the endpoint, where `model.` prefixes a provider-specific option of the model’s builder:

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: langchain4j-embeddings:documents
            parameters:
              provider: openai
              apiKey: "{{openai.api.key}}"
              modelName: text-embedding-3-small
              timeout: 30s
```

The provider is one of `ollama`, `openai`, `anthropic`, `azure-openai`, `mistral`, `gemini`, `vertex-ai`, `github`, `hugging-face`, `bedrock`; a provider not in the list is set as `customProvider`, the fully qualified class name of its LangChain4j embedding model class (any `EmbeddingModel` class with a `builder()`, such as `dev.langchain4j.model.jlama.JlamaEmbeddingModel`). The LangChain4j module of the provider (`dev.langchain4j:langchain4j-ollama`, `dev.langchain4j:langchain4j-open-ai`, …​) must be on the classpath; Camel JBang downloads it for the listed providers. Ollama, LocalAI, vLLM, LM Studio and the other servers that speak the OpenAI API can also be used through `provider: openai` with their `baseUrl`, which needs no module of their own. The `anthropic` provider has no embedding model. The common options are `modelName`, `baseUrl`, `apiKey`, `temperature` and `timeout` (embedding models have no `temperature`), set under the name the provider’s builder uses for them (`apiKey` is the access token of Hugging Face, `modelName` the deployment name of Azure OpenAI); an option the provider does not have (an `apiKey` for Ollama), or a `model.` property its builder does not have, is an error naming what the builder accepts.

Endpoints with the same provider options share one model instance. The provider is ignored when a model bean is configured (`embeddingModel`).

### Using Embedding Models

The Camel LangChain4j embeddings component provides support for generating embeddings using various embedding models supported by [LangChain4j](https://docs.langchain4j.dev/).

#### Integrating with specific Embedding Model

##### Using LangChain4j Spring Boot Starters (Recommended for Spring Boot)

When using Camel with Spring Boot, you can leverage LangChain4j’s Spring Boot starters for automatic configuration of embedding models.

Add the dependency for LangChain4j OpenAI Spring Boot starter:

pom.xml

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>
    <version>1.10.0</version>
    <!-- use the same version as your LangChain4j version -->
</dependency>
```

Configure the OpenAI Embedding Model in `application.properties` or `application.yml`:

application.properties

```properties
langchain4j.open-ai.embedding-model.api-key=${OPENAI_API_KEY}
langchain4j.open-ai.embedding-model.model-name=text-embedding-ada-002
```

application.yml

```yaml
langchain4j:
  open-ai:
    embedding-model:
      api-key: ${OPENAI_API_KEY}
      model-name: text-embedding-ada-002
```

The `EmbeddingModel` bean will be automatically configured and available in the Spring context. Use it in your Camel routes:

**Java**

```java
from("direct:embeddings")
    .to("langchain4j-embeddings:test?embeddingModel=#embeddingModel");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:embeddings
      steps:
        - to:
            uri: langchain4j-embeddings:test
            parameters:
              embeddingModel: "#embeddingModel"
```

**XML**

```xml
<route>
  <from uri="direct:embeddings"/>
  <to uri="langchain4j-embeddings:test?embeddingModel=#embeddingModel"/>
</route>
```

> **Note**
> LangChain4j Spring Boot starters provide auto-configuration for various embedding model providers including:
>
> -   `langchain4j-open-ai-spring-boot-starter` - OpenAI embeddings
>     
> -   `langchain4j-azure-open-ai-spring-boot-starter` - Azure OpenAI embeddings
>     
> -   `langchain4j-ollama-spring-boot-starter` - Ollama embeddings
>     
> -   `langchain4j-hugging-face-spring-boot-starter` - Hugging Face embeddings
>     
> -   `langchain4j-vertex-ai-spring-boot-starter` - Google Vertex AI embeddings
>     
>
> For a complete list of available starters and their configuration options, refer to the [LangChain4j Spring Boot Integration documentation](https://docs.langchain4j.dev/tutorials/spring-boot-integration).

##### Manual Configuration (Alternative)

Alternatively, you can manually initialize the Embedding Model and add it to the Camel Registry:

Add the dependency for LangChain4j OpenAI support:

pom.xml

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <version>1.10.0</version>
    <!-- use the same version as your LangChain4j version -->
</dependency>
```

Initialize the OpenAI Embedding Model:

_Java-only: programmatic EmbeddingModel initialization and registry binding_

```java
EmbeddingModel embeddingModel = OpenAiEmbeddingModel.builder()
    .apiKey(openApiKey)
    .modelName("text-embedding-ada-002")
    .build();
context.getRegistry().bind("myEmbeddingModel", embeddingModel);
```

Use the model in the Camel LangChain4j Embeddings Producer:

**Java**

```java
from("direct:embeddings")
    .to("langchain4j-embeddings:test?embeddingModel=#myEmbeddingModel");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:embeddings
      steps:
        - to:
            uri: langchain4j-embeddings:test
            parameters:
              embeddingModel: "#myEmbeddingModel"
```

### The text to embed

The body is the text to embed: a `String` or a LangChain4j `TextSegment`. Bytes, a stream and a file (such as the body of a `file` consumer) are read as text, so a `from("file:…​")` route needs no `convertBodyTo(String.class)`. So is any other value Camel converts to its text, such as a `char[]`, a `ByteBuffer`, a Netty `ByteBuf`, a number, or a type with its own type converter to `String`. A `UUID`, a `URI`, a `URL`, a `java.time` value or a `Date` is also embedded, as its `toString()` is its text. A non-empty `List` of them is embedded in one batch. A `Chunk` of [Docling](docling-component.md) is embedded with its metadata, see [Docling chunks](#_docling_chunks).

Any other body, or element of a `List` body, such as a `Map` or a POJO, fails the exchange with an `InvalidPayloadException` instead of being embedded as its `toString()`, since that is all Camel reads of it. The rule is the text itself: a value fails when the text Camel gives for it is no more than its `toString()`. Marshal such a body first, to JSON, say, or, when its `toString()` is the text to embed, convert it with `convertBodyTo(String.class)`. No body fails too.

The body is kept. A single text sets the `CamelLangChain4jEmbeddingsEmbedding`, `CamelLangChain4jEmbeddingsVector` and `CamelLangChain4jEmbeddingsTextSegment` headers, and a `List` the `CamelLangChain4jEmbeddingsEmbeddings` and `CamelLangChain4jEmbeddingsTextSegments` headers. Each call removes the headers of an earlier call on the same exchange, so a single text after a batch is not stored as the old batch by a later embedding store `ADD`. The exchange fails if the model returns a different number of embeddings than the number of input segments.

### Docling chunks

The `CHUNK_HYBRID` and `CHUNK_HIERARCHICAL` operations of the [Docling](docling-component.md) component split a document into chunks (`ai.docling.serve.api.chunk.response.Chunk`): a `ChunkDocumentResponse` body, or the `List` of its chunks with `contentInBody=true`. This component maps a chunk to a LangChain4j `TextSegment`, so that the file name, the page numbers and the headings of each chunk go with its text into the embedding store:

-   A `Chunk` body, or a `List` of `Chunk` body, is embedded as is: a type converter maps each chunk.
    
-   The `langchain4j-embeddings:docling-chunks` data type transformer maps the chunks of a `ChunkDocumentResponse` or of a `List` of `Chunk` to a `List` of `TextSegment`, in their order, and a `Chunk` to a `TextSegment`. Use it for the default body of the chunking operations, or to give the segments to another step, such as an `ADD` of the [LangChain4j Embedding Store](langchain4j-embeddingstore-component.md) component that embeds them itself.
    

The text of a segment is the text of the chunk as Docling gives it (`Chunk.getText()`), not its raw text. Its metadata has these keys, without the ones whose value is absent:

  
| Key | Type | Value |
| --- | --- | --- |
| `filename` | `String` | The file name of the source document. |
| `chunk_index` | `Integer` | The zero-based index of the chunk in the document. |
| `page_numbers` | `String` | The pages the chunk is on, as a JSON array in the order of the chunk, such as `[1,2]`. |
| `headings` | `String` | The headings the chunk is under, as a JSON array in the order of the chunk, such as `["Report","Intro"]`. |

LangChain4j metadata takes no `List`, so the page numbers and the headings are JSON text. The captions, the number of tokens, the document items and the metadata map of the chunk are not mapped. A chunk without text fails the exchange, unless it is sent straight to this component and the application has its own type converter from `Chunk` to `String`: the chunk is then embedded as that text, without metadata. Use the transformer when such a chunk must fail.

The mapping uses the Docling API (`ai.docling:docling-serve-api`), which `camel-docling` brings: it is an optional dependency of this component, so a route without Docling does not get it. The type converter is loaded with this component when the Docling API is there. Camel JBang downloads the JARs of a route as it needs them: when it downloads `camel-docling` after this component, such as when a reload adds it, use the transformer, or start the integration again.

A document that docling-serve converted only in part gives no chunks (see the [document status](docling-component.md#_document_status) of the Docling component), and this component fails on an empty `List`: skip the embedding then, as below, or set `failOnPartialSuccess=true` on the Docling endpoint to fail such a document instead.

**Java**

```java
from("file:///data/documents?include=.*\\.pdf")
    .setHeader("CamelDoclingInputFilePath", simple("${file:absolute.path}"))
    .to("docling:CHUNK_HYBRID?useDoclingServe=true")
    .transformDataType(new DataType("langchain4j-embeddings:docling-chunks"))
    .filter(simple("${size()} > 0"))
        .to("langchain4j-embeddings:embed")
        .to("langchain4j-embeddingstore:myStore?action=ADD")
    .end();
```

**YAML**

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
            toType: "langchain4j-embeddings:docling-chunks"
        - filter:
            expression:
              simple:
                expression: "${size()} > 0"
            steps:
              - to:
                  uri: langchain4j-embeddings:embed
              - to:
                  uri: langchain4j-embeddingstore:myStore
                  parameters:
                    action: ADD
```

### Integration with Vector Stores

The LangChain4j Embeddings component works seamlessly with vector databases for RAG (Retrieval-Augmented Generation) workflows.

#### Using with Qdrant

This example shows how to embed text and store it in Qdrant vector database:

**Java**

```java
from("direct:store")
    .to("langchain4j-embeddings:embed")
    .setHeader(QdrantHeaders.ACTION).constant(QdrantAction.UPSERT)
    .setHeader(QdrantHeaders.POINT_ID).constant(1)
    .transformDataType(new DataType("qdrant:embeddings"))
    .to("qdrant:myCollection");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:store
      steps:
        - to:
            uri: langchain4j-embeddings:embed
        - setHeader:
            name: CamelQdrantAction
            expression:
              constant:
                expression: UPSERT
        - setHeader:
            name: CamelQdrantPointId
            expression:
              constant:
                expression: "1"
        - transformDataType:
            toType: "qdrant:embeddings"
        - to:
            uri: qdrant:myCollection
```

#### Similarity Search for RAG

Retrieve relevant content using similarity search:

**Java**

```java
from("direct:search")
    .to("langchain4j-embeddings:embed")
    .transformDataType(new DataType("qdrant:embeddings"))
    .setHeader(QdrantHeaders.ACTION, constant(QdrantAction.SIMILARITY_SEARCH))
    .setHeader(QdrantHeaders.INCLUDE_PAYLOAD, constant(true))
    .to("qdrant:myCollection")
    .transformDataType(new DataType("qdrant:rag"));
```

**YAML**

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:embed
        - transformDataType:
            toType: "qdrant:embeddings"
        - setHeader:
            name: CamelQdrantAction
            expression:
              constant:
                expression: SIMILARITY_SEARCH
        - setHeader:
            name: CamelQdrantWithPayload
            expression:
              constant:
                expression: "true"
        - to:
            uri: qdrant:myCollection
        - transformDataType:
            toType: "qdrant:rag"
```

#### Using with PGVector

This example shows how to embed text and store it in PostgreSQL with pgvector:

**Java**

```java
from("direct:store")
    .to("langchain4j-embeddings:embed")
    .setHeader(PgVectorHeaders.ACTION).constant(PgVectorAction.UPSERT)
    .transformDataType(new DataType("pgvector:embeddings"))
    .to("pgvector:myCollection");
```

**YAML**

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
```

Similarity search with PGVector and RAG:

**Java**

```java
from("direct:search")
    .to("langchain4j-embeddings:embed")
    .transformDataType(new DataType("pgvector:embeddings"))
    .setHeader(PgVectorHeaders.ACTION, constant(PgVectorAction.SIMILARITY_SEARCH))
    .to("pgvector:myCollection")
    .transformDataType(new DataType("pgvector:rag"));
```

**YAML**

```yaml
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

#### Using with LangChain4j Embedding Store Component

For a simpler integration, use the `langchain4j-embeddingstore` component which provides a unified interface:

**Java**

```java
from("direct:store")
    .to("langchain4j-embeddings:embed")
    .to("langchain4j-embeddingstore:myStore?action=ADD");

from("direct:search")
    .to("langchain4j-embeddings:embed")
    .to("langchain4j-embeddingstore:myStore?action=SEARCH&maxResults=5&returnTextContent=true");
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
```

### Structured error exchange properties

When a LangChain4j embeddings call fails, Camel sets structured metadata on the exchange **before** the model exception propagates. This works even when GenAI observability is disabled.

 
| Exchange property | Meaning |
| --- | --- |
| `CamelAiErrorCategory` | Coarse category derived from the LangChain4j exception: `RATE_LIMIT`, `SERVER_ERROR`, `VALIDATION`, `AUTH`, or `UNKNOWN` |
| `CamelAiRetryAfterMillis` | Not populated for LangChain4j providers (OpenAI-only today) |

Use categories when a route should branch on failure type without matching every LangChain4j exception class. See [LangChain4j Chat structured error properties](langchain4j-chat-component.md#_structured_error_exchange_properties) and [AI LLM integration guide](ai-llm-integration-guide.md#_structured_error_exchange_properties) for related detail.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The LangChain4j Embeddings endpoint is configured using URI syntax:

```
langchain4j-embeddings:embeddingId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **embeddingId** (producer) | **Required** The name of the endpoint, any text that tells the endpoints apart. The producer does not use it: it selects no model. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **embeddingModel** (producer) | **Autowired** The LangChain4j EmbeddingModel that computes the embeddings, such as an OpenAiEmbeddingModel or OllamaEmbeddingModel bean. Autowired when the registry has exactly one EmbeddingModel. When it is not set, the model is created from provider or customProvider; with neither, the producer fails to start. |  | EmbeddingModel |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **baseUrl** (model) | The URL of the provider’s API ([http://localhost:11434](http://localhost:11434) for a local Ollama), when the model is created from the provider. Ollama has no default and needs it; OpenAI uses [https://api.openai.com/v1](https://api.openai.com/v1) when it is not set. |  | String |
| **modelName** (model) | The name of the embedding model at the provider (nomic-embed-text, text-embedding-3-small, …​), when the model is created from the provider. It is set under the name that the builder of the provider uses for it, such as modelId on Hugging Face. Ollama has no default and needs it. |  | String |
| **provider** (model) | 
The LangChain4j provider of the embedding model, to create the model from the options here (modelName, baseUrl, apiKey, timeout, and provider-specific model.\* properties) instead of an EmbeddingModel bean. The LangChain4j module of the provider (dev.langchain4j:langchain4j-ollama, …​) must be on the classpath; the Camel CLI downloads it. anthropic has no embedding model and fails. Endpoints with the same model options share one model. Ignored when embeddingModel is set, also when it is autowired. For a provider not listed, set customProvider instead.

Enum values:

-   ollama
    
-   openai
    
-   anthropic
    
-   azure-openai
    
-   mistral
    
-   gemini
    
-   vertex-ai
    
-   github
    
-   hugging-face
    
-   bedrock
    





 |  | String |
| **temperature** (model) | The sampling temperature, which embedding models do not use: the builders of the embedding models of OpenAI, Ollama, Azure OpenAI, Gemini and Hugging Face have no temperature, so setting it fails when the endpoint is created. It only works with a model class whose builder has a temperature. |  | Double |
| **timeout** (model) | The timeout of the HTTP requests to the provider (30s, 2m), when the model is created from the provider. OpenAI and Ollama use it as both the connect and the read timeout; when it is not set, they wait 15 seconds to connect and 60 seconds for the response. |  | Duration |
| **customProvider** (model (advanced)) | The fully qualified class name of the LangChain4j embedding model class of a provider that is not listed in provider (dev.langchain4j.model.jlama.JlamaEmbeddingModel), created from the options here through its static builder() as a listed provider is. The class must implement EmbeddingModel. Set either provider or customProvider; setting both fails. |  | String |
| **modelProperties** (model (advanced)) | Provider-specific properties of the embedding model, set on the model’s builder as they are (model.dimensions=512 to shorten the vectors of an OpenAI text-embedding-3 model, model.maxRetries=5), when the model is created from the provider. A property that the builder does not have fails when the endpoint is created. This is a multi-value option with prefix: model. |  | Map |
| **apiKey** (security) | The API key or access token of the provider, when the model is created from the provider (set as accessToken on Hugging Face and gitHubToken on GitHub Models). Setting it for a provider that has none, such as Ollama, fails. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.langchain4j-embeddings.`

All 12 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration shared by the endpoints. Each endpoint starts from a copy of it, and the options of the endpoint replace its values. |  | LangChain4jEmbeddingsConfiguration |
| **embeddingModel** (producer) | **Autowired** The LangChain4j EmbeddingModel that computes the embeddings, such as an OpenAiEmbeddingModel or OllamaEmbeddingModel bean. Autowired when the registry has exactly one EmbeddingModel. When it is not set, the model is created from provider or customProvider; with neither, the producer fails to start. |  | EmbeddingModel |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **baseUrl** (model) | The URL of the provider’s API ([http://localhost:11434](http://localhost:11434) for a local Ollama), when the model is created from the provider. Ollama has no default and needs it; OpenAI uses [https://api.openai.com/v1](https://api.openai.com/v1) when it is not set. |  | String |
| **modelName** (model) | The name of the embedding model at the provider (nomic-embed-text, text-embedding-3-small, …​), when the model is created from the provider. It is set under the name that the builder of the provider uses for it, such as modelId on Hugging Face. Ollama has no default and needs it. |  | String |
| **provider** (model) | 
The LangChain4j provider of the embedding model, to create the model from the options here (modelName, baseUrl, apiKey, timeout, and provider-specific model.\* properties) instead of an EmbeddingModel bean. The LangChain4j module of the provider (dev.langchain4j:langchain4j-ollama, …​) must be on the classpath; the Camel CLI downloads it. anthropic has no embedding model and fails. Endpoints with the same model options share one model. Ignored when embeddingModel is set, also when it is autowired. For a provider not listed, set customProvider instead.

Enum values:

-   ollama
    
-   openai
    
-   anthropic
    
-   azure-openai
    
-   mistral
    
-   gemini
    
-   vertex-ai
    
-   github
    
-   hugging-face
    
-   bedrock
    





 |  | String |
| **temperature** (model) | The sampling temperature, which embedding models do not use: the builders of the embedding models of OpenAI, Ollama, Azure OpenAI, Gemini and Hugging Face have no temperature, so setting it fails when the endpoint is created. It only works with a model class whose builder has a temperature. |  | Double |
| **timeout** (model) | The timeout of the HTTP requests to the provider (30s, 2m), when the model is created from the provider. OpenAI and Ollama use it as both the connect and the read timeout; when it is not set, they wait 15 seconds to connect and 60 seconds for the response. |  | Duration |
| **customProvider** (model (advanced)) | The fully qualified class name of the LangChain4j embedding model class of a provider that is not listed in provider (dev.langchain4j.model.jlama.JlamaEmbeddingModel), created from the options here through its static builder() as a listed provider is. The class must implement EmbeddingModel. Set either provider or customProvider; setting both fails. |  | String |
| **modelProperties** (model (advanced)) | Provider-specific properties of the embedding model, set on the model’s builder as they are (model.dimensions=512 to shorten the vectors of an OpenAI text-embedding-3 model, model.maxRetries=5), when the model is created from the provider. A property that the builder does not have fails when the endpoint is created. This is a multi-value option with prefix: model. |  | Map |
| **apiKey** (security) | The API key or access token of the provider, when the model is created from the provider (set as accessToken on Hugging Face and gitHubToken on GitHub Models). Setting it for a provider that has none, such as Ollama, fails. |  | String |

## Message Headers

The LangChain4j Embeddings component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelLangChain4jEmbeddingsFinishReason** (producer) Constant: [`FINISH_REASON`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#FINISH_REASON) | 
**Deprecated** The finish reason, which an embedding call does not have. The producer removes this header and does not set it. Deprecation note: The producer no longer sets this header, as the EmbeddingResponse of LangChain4j has no finish reason.

Enum values:

-   STOP
    
-   LENGTH
    
-   TOOL\_EXECUTION
    
-   CONTENT\_FILTER
    
-   OTHER
    





 |  | FinishReason |
| **CamelLangChain4jEmbeddingsInputTokenCount** (producer) Constant: [`INPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#INPUT_TOKEN_COUNT) | The number of input tokens of the embedded text, or of all the texts of a List body, as the provider reports it. Not set when the provider does not report it. |  | int |
| **CamelLangChain4jEmbeddingsOutputTokenCount** (producer) Constant: [`OUTPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#OUTPUT_TOKEN_COUNT) | The number of output tokens, as the provider reports it. Embedding models such as OpenAI and Ollama report none, and the header is then not set. |  | int |
| **CamelLangChain4jEmbeddingsTotalTokenCount** (producer) Constant: [`TOTAL_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#TOTAL_TOKEN_COUNT) | The number of input and output tokens together, as the provider reports it. Not set when the provider does not report it. |  | int |
| **CamelLangChain4jEmbeddingsRequestModel** (producer) Constant: [`REQUEST_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#REQUEST_MODEL) | The name of the model that the request went to, read from the default request parameters or the modelName() of the EmbeddingModel, or unknown when Camel cannot read it. |  | String |
| **CamelLangChain4jEmbeddingsResponseModel** (producer) Constant: [`RESPONSE_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#RESPONSE_MODEL) | The name of the model that computed the embeddings, from the EmbeddingResponse of LangChain4j: the model that the provider reports, or the configured model name. Not set when the response has none. |  | String |
| **CamelLangChain4jEmbeddingsEmbedding** (producer) Constant: [`EMBEDDING`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#EMBEDDING) | The Embedding of the text, when the body is a single text. Its vector is as the EmbeddingModel returned it, with the dimension of the model; Camel does not normalize it. The langchain4j-embeddingstore component reads it. Not set for a List body. |  | Embedding |
| **CamelLangChain4jEmbeddingsEmbeddings** (producer) Constant: [`EMBEDDINGS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#EMBEDDINGS) | The Embeddings of a List body, one per element, in the order of the elements and of the CamelLangChain4jEmbeddingsTextSegments header. Not set for a single text. |  | List |
| **CamelLangChain4jEmbeddingsVector** (producer) Constant: [`VECTOR`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#VECTOR) | The vector of the Embedding of the text as a float array, when the body is a single text: one value per dimension of the model, as the model returned it (Camel does not normalize it). The embeddings data types of the vector database components, such as qdrant:embeddings, read it. Not set for a List body. |  | float\[\] |
| **CamelLangChain4jEmbeddingsTextSegment** (producer) Constant: [`TEXT_SEGMENT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#TEXT_SEGMENT) | The TextSegment that was embedded, when the body is a single text: the body itself when it is a TextSegment, with its metadata, otherwise a TextSegment with the text of the body and no metadata. Not set for a List body. |  | TextSegment |
| **CamelLangChain4jEmbeddingsTextSegments** (producer) Constant: [`TEXT_SEGMENTS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-embeddings/latest/org/apache/camel/component/langchain4j/embeddings/LangChain4jEmbeddingsHeaders.html#TEXT_SEGMENTS) | The TextSegments that were embedded for a List body, one per element, in the order of the elements and of the CamelLangChain4jEmbeddingsEmbeddings header. Not set for a single text. |  | List |

## Message Body

The message body at each side of the LangChain4j Embeddings component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `list` | The text to embed: a String, bytes, a stream, a file or another value Camel converts to its text, such as a char\[\], a LangChain4j TextSegment, or a Docling Chunk of camel-docling, embedded with its metadata; or a non-empty List of them to embed in one batch. A body or List element Camel reads only as its toString(), such as a Map or a POJO, fails, as does no body: marshal it first. |
| **Producer output** | `unchanged` | The body is kept. The vector goes in the CamelLangChain4jEmbeddingsVector header as a float array, with the Embedding and the TextSegment in the CamelLangChain4jEmbeddingsEmbedding and CamelLangChain4jEmbeddingsTextSegment headers; a List body gives Lists of them in the CamelLangChain4jEmbeddingsEmbeddings and CamelLangChain4jEmbeddingsTextSegments headers instead. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).