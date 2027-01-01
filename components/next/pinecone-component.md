# Pinecone

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Pinecone Component provides support for interacting with the [Pinecone Vector Database](https://pinecone.io/).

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

## URI format

```
pinecone:collection[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (13) | [Component Options](#_generated_component) (14) | [Message Headers](#_generated_headers) (18) | [Message Body](#_generated_body)

Where **collection** is the name of the Pinecone collection, a static copy of an index, that CREATE\_COLLECTION creates and DELETE\_COLLECTION deletes. The other actions work on the index of the `indexName` option or the `CamelPineconeIndexName` header, and do not use it.

## Usage

The `action` option, or the `CamelPineconeAction` header, selects the operation. The first route below creates a serverless index. The second route queries the index with a vector, and the `CamelPineconeQueryTopK` header sets how many matches it returns (10 without it):

```yaml
- route:
    from:
      uri: direct:createIndex
      steps:
        - to:
            uri: pinecone:my-collection
            parameters:
              action: CREATE_SERVERLESS_INDEX
              token: "{{pinecone.token}}"
              indexName: my-index
              collectionSimilarityMetric: cosine
              collectionDimension: 3
              cloud: aws
              cloudRegion: us-east-1
- route:
    from:
      uri: direct:query
      steps:
        - setHeader:
            name: CamelPineconeQueryTopK
            expression:
              constant:
                expression: "3"
        - setBody:
            expression:
              groovy:
                expression: "[0.1f, 0.2f, 0.3f]"
        - to:
            uri: pinecone:my-collection
            parameters:
              action: QUERY
              token: "{{pinecone.token}}"
              indexName: my-index
        - log:
            message: "${body}"
```

The vector of UPSERT, UPDATE and QUERY is the message body: a List of numbers, such as the List of Double a JSON array unmarshals to, or a `float[]` or a `double[]`; each number is converted to a float. Another body fails, and so does a List with an element that is not a number. UPSERT stores the vector under the id in the `CamelPineconeIndexId` header; without the header, it generates a random UUID and sets the header to it.

UPSERT stores the `CamelPineconeMetadata` header, a `com.google.protobuf.Struct`, as the metadata of the vector, and UPDATE sets the fields of that header in the metadata of the vector.

The `pinecone:embeddings` data type transformer turns the embedding of the `CamelLangChain4jEmbeddingsVector` header, which the langchain4j-embeddings component sets, into the vector of the message body, and fails when the header is missing. It puts the text of a LangChain4j `TextSegment` or `String` body in the `text_segment` field of the `CamelPineconeMetadata` header, and keeps the other fields of that header. Without the `CamelPineconeIndexId` header, it sets it to a random UUID. It leaves the `CamelPineconeIndexName` header unset when the route does not set it, so that the producer uses the `indexName` option of its endpoint.

The `pinecone:rag` data type transformer turns the result of a QUERY or QUERY\_BY\_ID into the List of the texts of its matches, read from their `text_segment` metadata, which the query returns when the `CamelPineconeQueryIncludeMetadata` header is `true`.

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