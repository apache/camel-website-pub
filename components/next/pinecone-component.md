# Pinecone

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store texts and other data in the [Pinecone](https://www.pinecone.io) vector database, which runs in the cloud, and find them by their meaning.

-   **Category**: Database, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.6
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/pinecone.md), [Quarkus](../../camel-quarkus/next/reference/extensions/pinecone.md) (JVM and native)
-   **Secrets**: [`token`](#_endpoint_query_option_token)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run pinecone` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-pinecone</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-pinecone-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-pinecone</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-pinecone` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (13) | [Component Options](#_generated_component) (14) | [Message Headers](#_generated_headers) (18) | [Message Body](#_generated_body)

## Example

The first route stores a text, and the second one finds the texts that are closest to a question:

**Java**

```java
from("direct:store")
    .to("langchain4j-embeddings:docs")
    .transformDataType("pinecone:embeddings")
    .to("pinecone:docs?action=UPSERT");

from("direct:search")
    .to("langchain4j-embeddings:docs")
    .transformDataType("pinecone:embeddings")
    .setHeader("CamelPineconeQueryIncludeMetadata", constant("true"))
    .setHeader("CamelPineconeQueryTopK", constant("3"))
    .to("pinecone:docs?action=QUERY")
    .transformDataType("pinecone:rag")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:store"/>
    <to uri="langchain4j-embeddings:docs"/>
    <transformDataType toType="pinecone:embeddings"/>
    <to uri="pinecone:docs?action=UPSERT"/>
  </route>
  <route>
    <from uri="direct:search"/>
    <to uri="langchain4j-embeddings:docs"/>
    <transformDataType toType="pinecone:embeddings"/>
    <setHeader name="CamelPineconeQueryIncludeMetadata">
      <constant>true</constant>
    </setHeader>
    <setHeader name="CamelPineconeQueryTopK">
      <constant>3</constant>
    </setHeader>
    <to uri="pinecone:docs?action=QUERY"/>
    <transformDataType toType="pinecone:rag"/>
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
        - transformDataType:
            toType: pinecone:embeddings
        - to:
            uri: pinecone:docs
            parameters:
              action: UPSERT

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: pinecone:embeddings
        - setHeader:
            name: CamelPineconeQueryIncludeMetadata
            expression:
              constant:
                expression: "true"
        - setHeader:
            name: CamelPineconeQueryTopK
            expression:
              constant:
                expression: "3"
        - to:
            uri: pinecone:docs
            parameters:
              action: QUERY
        - transformDataType:
            toType: pinecone:rag
        - log:
            message: "${body}"
```

Send _"Parcels are delivered within three days"_ to the first route. Then _"How long does shipping take?"_ finds it, although the two have no word in common.

The [LangChain4j Embeddings](langchain4j-embeddings-component.md) component turns a text into numbers, its _vector_. Texts that mean the same have vectors that are close to each other, and this is what the database searches for.

Set the database and the embedding model in `application.properties`. This uses a free model on your own machine, after `ollama pull all-minilm`:

```properties
camel.component.langchain4j-embeddings.provider = ollama
camel.component.langchain4j-embeddings.model-name = all-minilm
camel.component.langchain4j-embeddings.base-url = http://localhost:11434
camel.component.pinecone.token = {{env:PINECONE_API_KEY}}
camel.component.pinecone.index-name = docs
```

Without `CamelPineconeQueryIncludeMetadata`, Pinecone returns no texts, and `pinecone:rag` gives you empty ones.

> **Note**
> A new text is not found at once. Pinecone needs some seconds to add it to the index.

> **Important**
> Store and search with the same embedding model. The vectors of two models do not fit together. When you change the model, store all texts again.

## Create the Index

The index must exist before you store the first text. Create it once, on the web page of Pinecone or with a route. `collectionDimension` is the size of the vectors of your model:

**Java**

```java
from("direct:create")
    .to("pinecone:docs?action=CREATE_SERVERLESS_INDEX"
        + "&collectionDimension=384&collectionSimilarityMetric=cosine"
        + "&cloud=aws&cloudRegion=us-east-1");
```

**XML**

```xml
<route>
  <from uri="direct:create"/>
  <to uri="pinecone:docs?action=CREATE_SERVERLESS_INDEX&amp;
           collectionDimension=384&amp;collectionSimilarityMetric=cosine&amp;
           cloud=aws&amp;cloudRegion=us-east-1"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:create
      steps:
        - to:
            uri: pinecone:docs
            parameters:
              action: CREATE_SERVERLESS_INDEX
              collectionDimension: 384
              collectionSimilarityMetric: cosine
              cloud: aws
              cloudRegion: us-east-1
```

The sizes are 384 for `all-minilm`, 768 for `nomic-embed-text` and 1536 for `text-embedding-3-small`. An index that exists fails with a `PineconeAlreadyExistsException`.

## Actions

```
pinecone:collection[?options]
```

The option `indexName`, or the header `CamelPineconeIndexName`, says which index to use. The _collection_ in the URI is something else: a copy of an index that does not change. Only the two actions for collections use it, so any name will do for the others.

  
| Action | Message | What you get |
| --- | --- | --- |
| `UPSERT` | The body is the vector. The header `CamelPineconeMetadata` is the data, and `CamelPineconeIndexId` the ID | Stored. A vector with the same ID is replaced |
| `UPDATE` | As `UPSERT`. The ID is required | Changes the vector, and only the data that you give |
| `QUERY` | The body is the vector | The closest ones, in `${body.matchesList}` |
| `QUERY_BY_ID` | The header `CamelPineconeIndexId` | Those closest to a vector that is stored |
| `FETCH` | The body is a list of IDs | A `FetchResponse` |
| `DELETE_BY_ID` | The body is a list of IDs | Deleted. There is no error when nothing matches |
| `CREATE_SERVERLESS_INDEX`, `CREATE_POD_INDEX`, `DELETE_INDEX` | Not used | Creates or deletes the index |
| `CREATE_COLLECTION`, `DELETE_COLLECTION` | Not used | Makes or deletes a copy of an index |

A vector is a list of numbers, a `float[]` or a `double[]`.

Set the action with the option `action`, or with the header `CamelPineconeAction`. The header wins over the option, and it stays on the message. So it also changes the next call to Pinecone in the route.

## Store Texts and Data

Without an ID, each text gets a new random one. So when you store the same text again, you have it twice. Set the header `CamelPineconeIndexId` to replace it. The header `CamelPineconeMetadata` takes more data as a `Struct`, and the transformer adds the text to it:

**Java**

```java
from("direct:storeProduct")
    .setHeader("CamelPineconeIndexId", simple("${header.productId}"))
    .setHeader("CamelPineconeMetadata", constant(Struct.newBuilder()
        .putFields("category",
            Value.newBuilder().setStringValue("lamps").build())
        .build()))
    .to("langchain4j-embeddings:docs")
    .transformDataType("pinecone:embeddings")
    .to("pinecone:docs?action=UPSERT");
```

**XML**

```xml
<route>
  <from uri="direct:storeProduct"/>
  <setHeader name="CamelPineconeIndexId">
    <simple>${header.productId}</simple>
  </setHeader>
  <setHeader name="CamelPineconeMetadata">
    <groovy>
      import com.google.protobuf.*

      Struct.newBuilder()
        .putFields('category',
          Value.newBuilder().setStringValue('lamps').build())
        .build()
    </groovy>
  </setHeader>
  <to uri="langchain4j-embeddings:docs"/>
  <transformDataType toType="pinecone:embeddings"/>
  <to uri="pinecone:docs?action=UPSERT"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:storeProduct
      steps:
        - setHeader:
            name: CamelPineconeIndexId
            expression:
              simple:
                expression: "${header.productId}"
        - setHeader:
            name: CamelPineconeMetadata
            expression:
              groovy:
                expression: |
                  import com.google.protobuf.*

                  Struct.newBuilder()
                    .putFields('category',
                      Value.newBuilder().setStringValue('lamps').build())
                    .build()
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: pinecone:embeddings
        - to:
            uri: pinecone:docs
            parameters:
              action: UPSERT
```

To keep the data of your customers apart, set the header `CamelPineconeNamespace` when you store and when you search.

## Search

`pinecone:rag` keeps only the texts. Leave it out to see the ID and how close each text is. This route also looks only at the lamps, with a [filter](https://docs.pinecone.io/guides/search/filter-by-metadata) in the header `CamelPineconeQueryFilter`:

**Java**

```java
from("direct:searchLamps")
    .to("langchain4j-embeddings:docs")
    .transformDataType("pinecone:embeddings")
    .setHeader("CamelPineconeQueryIncludeMetadata", constant(true))
    .setHeader("CamelPineconeQueryFilter", constant(Struct.newBuilder()
        .putFields("category",
            Value.newBuilder().setStringValue("lamps").build())
        .build()))
    .to("pinecone:docs?action=QUERY")
    .split(simple("${body.matchesList}"))
        .log("${body.score}: ${body.id}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:searchLamps"/>
  <to uri="langchain4j-embeddings:docs"/>
  <transformDataType toType="pinecone:embeddings"/>
  <setHeader name="CamelPineconeQueryIncludeMetadata">
    <constant>true</constant>
  </setHeader>
  <setHeader name="CamelPineconeQueryFilter">
    <groovy>
      import com.google.protobuf.*

      Struct.newBuilder()
        .putFields('category',
          Value.newBuilder().setStringValue('lamps').build())
        .build()
    </groovy>
  </setHeader>
  <to uri="pinecone:docs?action=QUERY"/>
  <split>
    <simple>${body.matchesList}</simple>
    <log message="${body.score}: ${body.id}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:searchLamps
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: pinecone:embeddings
        - setHeader:
            name: CamelPineconeQueryIncludeMetadata
            expression:
              constant:
                expression: "true"
        - setHeader:
            name: CamelPineconeQueryFilter
            expression:
              groovy:
                expression: |
                  import com.google.protobuf.*

                  Struct.newBuilder()
                    .putFields('category',
                      Value.newBuilder().setStringValue('lamps').build())
                    .build()
        - to:
            uri: pinecone:docs
            parameters:
              action: QUERY
        - split:
            expression:
              simple:
                expression: "${body.matchesList}"
            steps:
              - log:
                  message: "${body.score}: ${body.id}"
```

-   The text is `${body.metadata.fieldsMap[text_segment].stringValue}`
    
-   **You always get the closest texts**, also when nothing fits to the question. With `cosine`, a score near 1 is very close. Try some questions to find a good limit, and filter on it
    
-   You get 10 matches. Set the header `CamelPineconeQueryTopK` to change this
    

## Read and Delete

`FETCH` and `DELETE_BY_ID` need a list, also for one ID:

**Java**

```java
from("direct:read")
    .setBody(simple("${list(${header.productId})}"))
    .to("pinecone:docs?action=FETCH")
    .log("${body}");

from("direct:delete")
    .setBody(simple("${list(${header.productId})}"))
    .to("pinecone:docs?action=DELETE_BY_ID");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:read"/>
    <setBody>
      <simple>${list(${header.productId})}</simple>
    </setBody>
    <to uri="pinecone:docs?action=FETCH"/>
    <log message="${body}"/>
  </route>
  <route>
    <from uri="direct:delete"/>
    <setBody>
      <simple>${list(${header.productId})}</simple>
    </setBody>
    <to uri="pinecone:docs?action=DELETE_BY_ID"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:read
      steps:
        - setBody:
            expression:
              simple:
                expression: "${list(${header.productId})}"
        - to:
            uri: pinecone:docs
            parameters:
              action: FETCH
        - log:
            message: "${body}"

- route:
    from:
      uri: direct:delete
      steps:
        - setBody:
            expression:
              simple:
                expression: "${list(${header.productId})}"
        - to:
            uri: pinecone:docs
            parameters:
              action: DELETE_BY_ID
```

## Test on Your Machine

`camel infra run pinecone` starts [Pinecone Local](https://docs.pinecone.io/guides/operations/local-development), which needs no account. It forgets everything when it stops. Add to `application.properties`:

```properties
camel.component.pinecone.token = anything
camel.component.pinecone.host = http://localhost:5080
camel.component.pinecone.tls = false
```

When your network needs an HTTP proxy, set `proxyHost` and `proxyPort`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Pinecone endpoint is configured using URI syntax:

```
pinecone:collection
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **collection** (producer) | **Required** The name of the collection that CREATE\_COLLECTION creates and DELETE\_COLLECTION deletes. A Pinecone collection is a static copy of an index. The CamelPineconeCollectionName header, when set, wins over it. The other actions do not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action to perform. The CamelPineconeAction header, when set, wins over this option.

Enum values:

-   CREATE\_COLLECTION
    
-   CREATE\_SERVERLESS\_INDEX
    
-   CREATE\_POD\_INDEX
    
-   FETCH
    
-   UPSERT
    
-   DELETE\_INDEX
    
-   DELETE\_COLLECTION
    
-   QUERY
    
-   QUERY\_BY\_ID
    
-   UPDATE
    
-   DELETE\_BY\_ID
    





 |  | PineconeVectorDbAction |
| **cloud** (producer) | 

The cloud provider that hosts the serverless index that CREATE\_SERVERLESS\_INDEX creates, which requires it. CREATE\_POD\_INDEX does not use it. The CamelPineconeCollectionCloud header, when set, wins over this option.

Enum values:

-   aws
    
-   azure
    
-   gcp
    





 |  | String |
| **cloudRegion** (producer) | The region of the cloud provider that hosts the serverless index that CREATE\_SERVERLESS\_INDEX creates, such as us-east-1, which it requires. CREATE\_POD\_INDEX does not use it. The CamelPineconeCollectionCloudRegion header, when set, wins over this option. |  | String |
| **collectionDimension** (producer) | The number of dimensions of the vectors in the index that CREATE\_SERVERLESS\_INDEX and CREATE\_POD\_INDEX create, which must match the embedding model, and be at least 1. The CamelPineconeCollectionDimension header, when set, wins over this option. | 1536 | Integer |
| **collectionSimilarityMetric** (producer) | The similarity metric of the index that CREATE\_SERVERLESS\_INDEX and CREATE\_POD\_INDEX create: cosine, euclidean or dotproduct. CREATE\_SERVERLESS\_INDEX requires it, CREATE\_POD\_INDEX uses cosine if not set. The CamelPineconeCollectionSimilarityMetric header, when set, wins over this option. |  | String |
| **host** (producer) | The base URL of the Pinecone control plane (REST), such as [http://localhost:5080](http://localhost:5080) for Pinecone Local. If not set, [https://api.pinecone.io](https://api.pinecone.io) is used. The data plane (gRPC) connects to the host that Pinecone returns for the index, not to this one. Not used when a Pinecone client is set with PineconeVectorDbConfiguration.setClient(). |  | String |
| **indexName** (producer) | The name of the index that the action works on, the index that CREATE\_SERVERLESS\_INDEX and CREATE\_POD\_INDEX create, or the source index of CREATE\_COLLECTION. DELETE\_COLLECTION does not use it. The CamelPineconeIndexName header, when set, wins over this option. |  | String |
| **proxyHost** (producer) | The host name or IP address of an HTTP proxy that the control plane (REST) and data plane (gRPC) requests go through. Only used together with proxyPort. Not used when a Pinecone client is set with PineconeVectorDbConfiguration.setClient(). |  | String |
| **proxyPort** (producer) | The port of the HTTP proxy that the control plane (REST) and data plane (gRPC) requests go through. Only used together with proxyHost. Not used when a Pinecone client is set with PineconeVectorDbConfiguration.setClient(). |  | Integer |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **tls** (security) | Whether the data plane (gRPC) connection to the index uses TLS. Default true, matching the Pinecone client, which enables TLS by default. Set it to false only for a local server that does not use TLS, such as Pinecone Local. The control plane (REST) uses the scheme of the host option instead. Not used when a Pinecone client is set with PineconeVectorDbConfiguration.setClient(). | true | boolean |
| **token** (security) | The API key of the Pinecone project. The client sends it in the Api-Key header of the control plane (REST) requests and in the api-key metadata of the data plane (gRPC) requests. Required: without it, the producer fails to start. Not used when a Pinecone client is set with PineconeVectorDbConfiguration.setClient(). |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.pinecone.`

All 14 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action to perform. The CamelPineconeAction header, when set, wins over this option.

Enum values:

-   CREATE\_COLLECTION
    
-   CREATE\_SERVERLESS\_INDEX
    
-   CREATE\_POD\_INDEX
    
-   FETCH
    
-   UPSERT
    
-   DELETE\_INDEX
    
-   DELETE\_COLLECTION
    
-   QUERY
    
-   QUERY\_BY\_ID
    
-   UPDATE
    
-   DELETE\_BY\_ID
    





 |  | PineconeVectorDbAction |
| **cloud** (producer) | 

The cloud provider that hosts the serverless index that CREATE\_SERVERLESS\_INDEX creates, which requires it. CREATE\_POD\_INDEX does not use it. The CamelPineconeCollectionCloud header, when set, wins over this option.

Enum values:

-   aws
    
-   azure
    
-   gcp
    





 |  | String |
| **cloudRegion** (producer) | The region of the cloud provider that hosts the serverless index that CREATE\_SERVERLESS\_INDEX creates, such as us-east-1, which it requires. CREATE\_POD\_INDEX does not use it. The CamelPineconeCollectionCloudRegion header, when set, wins over this option. |  | String |
| **collectionDimension** (producer) | The number of dimensions of the vectors in the index that CREATE\_SERVERLESS\_INDEX and CREATE\_POD\_INDEX create, which must match the embedding model, and be at least 1. The CamelPineconeCollectionDimension header, when set, wins over this option. | 1536 | Integer |
| **collectionSimilarityMetric** (producer) | The similarity metric of the index that CREATE\_SERVERLESS\_INDEX and CREATE\_POD\_INDEX create: cosine, euclidean or dotproduct. CREATE\_SERVERLESS\_INDEX requires it, CREATE\_POD\_INDEX uses cosine if not set. The CamelPineconeCollectionSimilarityMetric header, when set, wins over this option. |  | String |
| **configuration** (producer) | The configuration that the endpoints of this component start from: each endpoint gets a copy of it, and its own options override the copy. |  | PineconeVectorDbConfiguration |
| **host** (producer) | The base URL of the Pinecone control plane (REST), such as [http://localhost:5080](http://localhost:5080) for Pinecone Local. If not set, [https://api.pinecone.io](https://api.pinecone.io) is used. The data plane (gRPC) connects to the host that Pinecone returns for the index, not to this one. Not used when a Pinecone client is set with PineconeVectorDbConfiguration.setClient(). |  | String |
| **indexName** (producer) | The name of the index that the action works on, the index that CREATE\_SERVERLESS\_INDEX and CREATE\_POD\_INDEX create, or the source index of CREATE\_COLLECTION. DELETE\_COLLECTION does not use it. The CamelPineconeIndexName header, when set, wins over this option. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **proxyHost** (producer) | The host name or IP address of an HTTP proxy that the control plane (REST) and data plane (gRPC) requests go through. Only used together with proxyPort. Not used when a Pinecone client is set with PineconeVectorDbConfiguration.setClient(). |  | String |
| **proxyPort** (producer) | The port of the HTTP proxy that the control plane (REST) and data plane (gRPC) requests go through. Only used together with proxyHost. Not used when a Pinecone client is set with PineconeVectorDbConfiguration.setClient(). |  | Integer |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **tls** (security) | Whether the data plane (gRPC) connection to the index uses TLS. Default true, matching the Pinecone client, which enables TLS by default. Set it to false only for a local server that does not use TLS, such as Pinecone Local. The control plane (REST) uses the scheme of the host option instead. Not used when a Pinecone client is set with PineconeVectorDbConfiguration.setClient(). | true | boolean |
| **token** (security) | The API key of the Pinecone project. The client sends it in the Api-Key header of the control plane (REST) requests and in the api-key metadata of the data plane (gRPC) requests. Required: without it, the producer fails to start. Not used when a Pinecone client is set with PineconeVectorDbConfiguration.setClient(). |  | String |

## Message Headers

The Pinecone component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelPineconeAction** (producer) Constant: [`ACTION`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#ACTION) | 
The action to perform. It wins over the action option.

Enum values:

-   CREATE\_COLLECTION
    
-   CREATE\_SERVERLESS\_INDEX
    
-   CREATE\_POD\_INDEX
    
-   FETCH
    
-   UPSERT
    
-   DELETE\_INDEX
    
-   DELETE\_COLLECTION
    
-   QUERY
    
-   QUERY\_BY\_ID
    
-   UPDATE
    
-   DELETE\_BY\_ID
    





 |  | String |
| **CamelPineconeTextFieldName** (producer) Constant: [`TEXT_FIELD_NAME`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#TEXT_FIELD_NAME) | Not used: neither the producer nor the data type transformers read this header. |  | String |
| **CamelPineconeVectorFieldName** (producer) Constant: [`VECTOR_FIELD_NAME`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#VECTOR_FIELD_NAME) | Not used: neither the producer nor the data type transformers read this header. |  | String |
| **CamelPineconeIndexName** (producer) Constant: [`INDEX_NAME`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#INDEX_NAME) | The name of the index that the action works on, the index that CREATE\_SERVERLESS\_INDEX and CREATE\_POD\_INDEX create, or the source index of CREATE\_COLLECTION. It wins over the indexName option. DELETE\_COLLECTION does not use it. |  | String |
| **CamelPineconeIndexPodType** (producer) Constant: [`INDEX_POD_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#INDEX_POD_TYPE) | The pod type of the index that CREATE\_POD\_INDEX creates, which requires it: s1, p1 or p2, then a dot and the size x1, x2, x4 or x8, such as p1.x1. |  | String |
| **CamelPineconeIndexPodEnvironment** (producer) Constant: [`INDEX_POD_ENVIRONMENT`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#INDEX_POD_ENVIRONMENT) | The environment (cloud region) that hosts the index that CREATE\_POD\_INDEX creates, which requires it, such as us-east4-gcp. |  | String |
| **CamelPineconeCollectionName** (producer) Constant: [`COLLECTION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#COLLECTION_NAME) | The name of the collection that CREATE\_COLLECTION creates and DELETE\_COLLECTION deletes. It wins over the collection in the endpoint URI. |  | String |
| **CamelPineconeCollectionSimilarityMetric** (producer) Constant: [`COLLECTION_SIMILARITY_METRIC`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#COLLECTION_SIMILARITY_METRIC) | 

The similarity metric of the index that CREATE\_SERVERLESS\_INDEX and CREATE\_POD\_INDEX create. It wins over the collectionSimilarityMetric option.

Enum values:

-   cosine
    
-   euclidean
    
-   dotproduct
    





 |  | String |
| **CamelPineconeCollectionDimension** (producer) Constant: [`COLLECTION_DIMENSION`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#COLLECTION_DIMENSION) | The number of dimensions of the vectors in the index that CREATE\_SERVERLESS\_INDEX and CREATE\_POD\_INDEX create. It wins over the collectionDimension option. |  | int |
| **CamelPineconeCollectionCloud** (producer) Constant: [`COLLECTION_CLOUD`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#COLLECTION_CLOUD) | 

The cloud provider that hosts the serverless index that CREATE\_SERVERLESS\_INDEX creates. It wins over the cloud option.

Enum values:

-   aws
    
-   gcp
    
-   azure
    





 |  | String |
| **CamelPineconeCollectionCloudRegion** (producer) Constant: [`COLLECTION_CLOUD_REGION`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#COLLECTION_CLOUD_REGION) | 

The region of the cloud provider that hosts the serverless index that CREATE\_SERVERLESS\_INDEX creates, such as us-east-1. It wins over the cloudRegion option.

Enum values:

-   aws
    
-   gcp
    
-   azure
    





 |  | String |
| **CamelPineconeIndexId** (producer) Constant: [`INDEX_ID`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#INDEX_ID) | The id of the vector for UPSERT, UPDATE and QUERY\_BY\_ID, which UPDATE requires. Without it, UPSERT generates a random UUID and sets this header to it. |  | String |
| **CamelPineconeQueryTopK** (producer) Constant: [`QUERY_TOP_K`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#QUERY_TOP_K) | The number of matches QUERY and QUERY\_BY\_ID return. | 10 | Integer |
| **CamelPineconeNamespace** (producer) Constant: [`NAMESPACE`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#NAMESPACE) | The namespace in the index that UPSERT, UPDATE, QUERY, QUERY\_BY\_ID, FETCH and DELETE\_BY\_ID work on. Without it, they work on the default namespace. |  | String |
| **CamelPineconeQueryFilter** (producer) Constant: [`QUERY_FILTER`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#QUERY_FILTER) | The metadata filter of QUERY and QUERY\_BY\_ID, as a Struct in the filter syntax of Pinecone (metadata fields with operators such as $eq or $in): only the vectors whose metadata matches it are returned. Without it, the query does not filter. |  | Struct |
| **CamelPineconeQueryIncludeValues** (producer) Constant: [`QUERY_INCLUDE_VALUES`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#QUERY_INCLUDE_VALUES) | Whether QUERY and QUERY\_BY\_ID return the values (the vector) of each match. Default false. |  | boolean |
| **CamelPineconeQueryIncludeMetadata** (producer) Constant: [`QUERY_INCLUDE_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#QUERY_INCLUDE_METADATA) | Whether QUERY and QUERY\_BY\_ID return the metadata of each match, which the pinecone:rag data type transformer reads. Default false. |  | boolean |
| **CamelPineconeMetadata** (producer) Constant: [`METADATA`](https://javadoc.io/doc/org.apache.camel/camel-pinecone/latest/org/apache/camel/component/pinecone/PineconeVectorDbHeaders.html#METADATA) | The metadata UPSERT stores with the vector, and the fields of the metadata UPDATE sets. The pinecone:embeddings data type transformer puts the text of the embedding in its text\_segment field, which the pinecone:rag data type transformer reads. |  | Struct |

## Message Body

The message body at each side of the Pinecone component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `list` or `null` | 
By the action in the action option or the CamelPineconeAction header: the vector as a List of numbers, such as the List of Double a JSON array unmarshals to, or a float or double array for UPSERT, UPDATE and QUERY, with the id in the CamelPineconeIndexId header (UPSERT generates one without it), and the ids as a List of String for FETCH and DELETE\_BY\_ID. The other actions do not read the body. Another body fails: the pinecone:embeddings data type transformer builds the vector from the output of langchain4j-embeddings.

-   With `action=UPSERT`: `list`
    
-   With `action=UPDATE`: `list`
    
-   With `action=QUERY`: `list`
    
-   With `action=FETCH`: `list`
    
-   With `action=DELETE_BY_ID`: `list`
    
-   With `action=QUERY_BY_ID`: `any`
    
-   With `action=CREATE_COLLECTION`: `any`
    
-   With `action=CREATE_SERVERLESS_INDEX`: `any`
    
-   With `action=CREATE_POD_INDEX`: `any`
    
-   With `action=DELETE_INDEX`: `any`
    
-   With `action=DELETE_COLLECTION`: `any`
    





 |
| **Producer output** | `pojo` or `unchanged` | 

By the action: the response of the Pinecone SDK, such as an UpsertResponse, a FetchResponse or a QueryResponseWithUnsignedIndices with the matches. DELETE\_INDEX and DELETE\_COLLECTION keep the body.

-   With `action=UPSERT`: `pojo` (`io.pinecone.proto.UpsertResponse`)
    
-   With `action=UPDATE`: `pojo` (`io.pinecone.proto.UpdateResponse`)
    
-   With `action=QUERY`: `pojo` (`io.pinecone.unsigned_indices_model.QueryResponseWithUnsignedIndices`)
    
-   With `action=QUERY_BY_ID`: `pojo` (`io.pinecone.unsigned_indices_model.QueryResponseWithUnsignedIndices`)
    
-   With `action=FETCH`: `pojo` (`io.pinecone.proto.FetchResponse`)
    
-   With `action=DELETE_BY_ID`: `pojo` (`io.pinecone.proto.DeleteResponse`)
    
-   With `action=CREATE_COLLECTION`: `pojo` (`org.openapitools.db_control.client.model.CollectionModel`)
    
-   With `action=CREATE_SERVERLESS_INDEX`: `pojo` (`org.openapitools.db_control.client.model.IndexModel`)
    
-   With `action=CREATE_POD_INDEX`: `pojo` (`org.openapitools.db_control.client.model.IndexModel`)
    
-   With `action=DELETE_INDEX`: `unchanged`
    
-   With `action=DELETE_COLLECTION`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).