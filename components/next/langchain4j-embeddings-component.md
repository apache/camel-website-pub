# LangChain4j Embeddings

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Turn a text into numbers, its _vector_. Texts that mean the same have vectors that are close to each other. So you can find a text by its meaning, and not only by its words.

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

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (12) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

## Example

The body is the text. It stays as it is, and the vector is in a header:

**Java**

```java
from("direct:embed")
    .to("langchain4j-embeddings:docs")
    .log("${body} has ${header.CamelLangChain4jEmbeddingsVector.length} numbers");
```

**XML**

```xml
<route>
  <from uri="direct:embed"/>
  <to uri="langchain4j-embeddings:docs"/>
  <log message="${body} has ${header.CamelLangChain4jEmbeddingsVector.length} numbers"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:embed
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - log:
            message: "${body} has ${header.CamelLangChain4jEmbeddingsVector.length} numbers"
```

Set the model in `application.properties`. This one is free and runs on your own machine, after `ollama pull all-minilm`:

```properties
camel.component.langchain4j-embeddings.provider = ollama
camel.component.langchain4j-embeddings.model-name = all-minilm
camel.component.langchain4j-embeddings.base-url = http://localhost:11434
```

The name in the path of the URI, `docs` here, is free. It tells your endpoints apart.

## Store the Vector, and Search

The next step stores the vector in a database, or searches with it. Each of these pages starts with an example for both:

 
| Component | When to use it |
| --- | --- |
| [LangChain4j Embedding Store](langchain4j-embeddingstore-component.md) | The easiest one. The routes are the same for all databases, and a search takes a lowest score |
| [LangChain4j Ingest](langchain4j-ingest-component.md) | You have long documents. It cuts them, makes the vectors and stores them in one step |
| [PGVector](pgvector-component.md) | You have PostgreSQL already |
| [Qdrant](qdrant-component.md), [Milvus](milvus-component.md), [Weaviate](weaviate-component.md), [Pinecone](pinecone-component.md), [Neo4j](neo4j-component.md) | You need the special features of this database |
> **Important**
> Store and search with the same model. The vectors of two models do not fit together. When you change the model, store all texts again.

## Choose the Model

Name the provider and the model. For OpenAI, for example:

```properties
camel.component.langchain4j-embeddings.provider = openai
camel.component.langchain4j-embeddings.model-name = text-embedding-3-small
camel.component.langchain4j-embeddings.api-key = {{env:OPENAI_API_KEY}}
```

Each provider needs the module of LangChain4j as a dependency. The Camel CLI adds it for you.

  
| `provider` | Dependency | Good to know |
| --- | --- | --- |
| `ollama` | `dev.langchain4j:langchain4j-ollama` | Needs `baseUrl` |
| `openai` | `dev.langchain4j:langchain4j-open-ai` | With `baseUrl`, also for other servers with the same API, such as vLLM and LM Studio |
| `azure-openai` | `dev.langchain4j:langchain4j-azure-open-ai` | `modelName` is the name of your deployment |
| `mistral` | `dev.langchain4j:langchain4j-mistral-ai` |  |
| `gemini` | `dev.langchain4j:langchain4j-google-ai-gemini` |  |
| `vertex-ai` | `dev.langchain4j:langchain4j-vertex-ai` |  |
| `bedrock` | `dev.langchain4j:langchain4j-bedrock` | Uses the login of the AWS SDK, and no `apiKey` |
| `hugging-face` | `dev.langchain4j:langchain4j-hugging-face` | `apiKey` is the access token |
| `github` | `dev.langchain4j:langchain4j-github-models` | `apiKey` is the GitHub token |

-   `anthropic` has no model for this
    
-   For another provider, set `customProvider` to the name of its LangChain4j class
    
-   Options that only one provider has begin with `model.`, such as `model.dimensions=512` for shorter vectors of OpenAI
    
-   An option that the provider does not know stops the route at the start, and the message says which ones it knows
    

Each model has its own size of the vectors, and the collection or table in the database must have the same:

  
| Model | Provider | Size |
| --- | --- | --- |
| `all-minilm` | Ollama | 384 |
| `nomic-embed-text` | Ollama | 768 |
| `text-embedding-3-small` | OpenAI | 1,536 |
| `text-embedding-3-large` | OpenAI | 3,072 |

### Use a Bean

When your application already has a bean of the type `EmbeddingModel`, Camel finds it by itself, and ignores the options for the provider. This is so with the [Spring Boot starters](https://docs.langchain4j.dev/tutorials/spring-boot-integration) of LangChain4j:

```properties
langchain4j.open-ai.embedding-model.api-key = ${OPENAI_API_KEY}
langchain4j.open-ai.embedding-model.model-name = text-embedding-3-small
```

Without Spring Boot, make the bean yourself, for example to set an option that Camel does not have:

_Java-only: bean of a LangChain4j model_

```java
@BindToRegistry
public EmbeddingModel myModel() {
    return OllamaEmbeddingModel.builder()
        .baseUrl("http://localhost:11434")
        .modelName("all-minilm")
        .build();
}
```

With more than one bean, name it in the option `embeddingModel=#myModel`.

LangChain4j also has [models that run inside your application](https://docs.langchain4j.dev/integrations/embedding-models/in-process), so you need no server and no account. Add the dependency `dev.langchain4j:langchain4j-embeddings-all-minilm-l6-v2`, and the bean:

```properties
camel.beans.miniLm = #class:dev.langchain4j.model.embedding.onnx.allminilml6v2.AllMiniLmL6V2EmbeddingModel
```

This does not work with `camel run` yet, see [CAMEL-29155](https://issues.apache.org/jira/browse/CAMEL-29155).

## What You Can Send, and What You Get

 
| The body is | You get these headers |
| --- | --- |
| A text, a file, a stream, bytes, or a LangChain4j `TextSegment` | `CamelLangChain4jEmbeddingsEmbedding`, `CamelLangChain4jEmbeddingsVector` and `CamelLangChain4jEmbeddingsTextSegment` |
| A list of them | `CamelLangChain4jEmbeddingsEmbeddings` and `CamelLangChain4jEmbeddingsTextSegments`, in the same order |

-   **A list needs only one call**, and is much faster than one call for each text
    
-   A file is read as text. So a route from the [File](file-component.md) component works without another step. For a PDF or Word file, get the text first, with [Docling](docling-component.md) or [Tika](tika-component.md)
    
-   A `Map` or an object of your own fails with an `InvalidPayloadException`. Turn it into text first, such as with `marshal().json()`
    
-   A long text is a problem. Most models read only its first part, so cut it into pieces first
    
-   The next call removes the headers of this one
    
-   The headers for the tokens are only there when the provider reports them
    

## Embed the Pieces of a PDF

The [Docling](docling-component.md) component reads PDF and Office files, and cuts them into pieces. The transformer `langchain4j-embeddings:docling-chunks` makes a list of texts from them, with the page numbers as metadata:

**Java**

```java
from("file:documents?include=.*[.]pdf&noop=true")
    .to("docling:CHUNK_HYBRID?useDoclingServe=true")
    .transformDataType("langchain4j-embeddings:docling-chunks")
    .filter(simple("${body.size} > 0"))
        .to("langchain4j-embeddings:docs")
        .to("langchain4j-embeddingstore:docs?action=ADD")
        .log("Stored ${body.size} pieces of ${file:name}")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:documents?include=.*[.]pdf&amp;noop=true"/>
  <to uri="docling:CHUNK_HYBRID?useDoclingServe=true"/>
  <transformDataType toType="langchain4j-embeddings:docling-chunks"/>
  <filter>
    <simple>${body.size} > 0</simple>
    <to uri="langchain4j-embeddings:docs"/>
    <to uri="langchain4j-embeddingstore:docs?action=ADD"/>
    <log message="Stored ${body.size} pieces of ${file:name}"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:documents
      parameters:
        include: .*[.]pdf
        noop: true
      steps:
        - to:
            uri: docling:CHUNK_HYBRID
            parameters:
              useDoclingServe: true
        - transformDataType:
            toType: langchain4j-embeddings:docling-chunks
        - filter:
            expression:
              simple:
                expression: "${body.size} > 0"
            steps:
              - to:
                  uri: langchain4j-embeddings:docs
              - to:
                  uri: langchain4j-embeddingstore:docs
                  parameters:
                    action: ADD
              - log:
                  message: "Stored ${body.size} pieces of ${file:name}"
```

`camel infra run docling` starts the server that this needs. When Docling can read a file only in part, there are no pieces, and the list is empty. The filter skips these files. Set `failOnPartialSuccess=true` to get an error.

The metadata of each piece:

  
| Name | Type | Value |
| --- | --- | --- |
| `filename` | Text | The name of the file |
| `chunk_index` | Number | The place of the piece in the file, from 0 |
| `page_numbers` | Text | The pages as JSON, such as `[1,2]` |
| `headings` | Text | The headings above the piece as JSON, such as `["Report","Intro"]` |

## When Something Goes Wrong

When the model fails, the exchange property `CamelAiErrorCategory` says what kind of error it is: `RATE_LIMIT`, `SERVER_ERROR`, `VALIDATION`, `AUTH` or `UNKNOWN`. So your error handler can wait and try again only when this makes sense. This is the same for all AI components, see [LLM Integration Guide](ai-llm-integration-guide.md#_structured_error_exchange_properties).

The option `timeout` is the longest time to wait for the model, such as `30s`.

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