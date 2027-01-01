# weaviate

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Weaviate Component provides support for interacting with the [weaviate Vector Database](https://weaviate.io/).

-   **Category**: Database, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.12
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/weaviate.md), [Quarkus](../../camel-quarkus/next/reference/extensions/weaviate.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run weaviate` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-weaviate</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-weaviate-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-weaviate</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-weaviate` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
weaviate:collection[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (10) | [Message Headers](#_generated_headers) (12) | [Message Body](#_generated_body)

Where **collection** is the name of a Weaviate collection: a set of objects, each with properties and a vector.

## Connect and log in

Set the server and the key once, in `application.properties`. All endpoints use them:

```properties
camel.component.weaviate.scheme = https
camel.component.weaviate.host = weaviate.example.com
camel.component.weaviate.apiKey = {{env:WEAVIATE_API_KEY}}
```

The client uses two connections, HTTP and gRPC. When gRPC has another host or port, set `grpcHost` and `grpcPort`. With `scheme = http`, the key goes over the network in clear text.

With a wrong key, or without one, the route does not start: `HTTP 401 …​ unauthorized: invalid api key`, or `anonymous access not enabled`.

## Usage

The `action` option of the endpoint, such as `weaviate:myCollection?action=BM25_QUERY`, or the `CamelWeaviateAction` header selects the operation; the header, when set, wins over the option. Without either, the producer fails. The weaviate:embeddings data type transformer runs before the endpoint, so it reads the header only. The routes below create a collection, add an object with its vector (the message body) and its properties (the `CamelWeaviateProperties` header), and run a keyword (BM25) search for the text in the message body:

```yaml
- route:
    from:
      uri: direct:createCollection
      steps:
        - setHeader:
            name: CamelWeaviateAction
            expression:
              constant:
                expression: CREATE_COLLECTION
        - to:
            uri: weaviate:Articles
            parameters:
              host: localhost:8080
- route:
    from:
      uri: direct:addArticle
      steps:
        - setHeader:
            name: CamelWeaviateAction
            expression:
              constant:
                expression: CREATE
        - setHeader:
            name: CamelWeaviateProperties
            expression:
              groovy:
                expression: "[title: 'Camel in Action', category: 'books']"
        - setBody:
            expression:
              groovy:
                expression: "[0.1f, 0.2f, 0.3f]"
        - to:
            uri: weaviate:Articles
            parameters:
              host: localhost:8080
- route:
    from:
      uri: direct:search
      steps:
        - setHeader:
            name: CamelWeaviateAction
            expression:
              constant:
                expression: BM25_QUERY
        - setHeader:
            name: CamelWeaviateQueryTopK
            expression:
              constant:
                expression: "5"
        - to:
            uri: weaviate:Articles
            parameters:
              host: localhost:8080
        - log:
            message: "${body}"
```

The vector of CREATE, UPDATE\_BY\_ID and QUERY is the message body, and the optional vector of HYBRID\_QUERY is the `CamelWeaviateQueryVector` header. Either is a List of numbers, such as the List of Double a JSON array unmarshals to, or a `float[]` or a `double[]`; each number is converted to a float. Another body fails, and so does a List with an element that is not a number.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The weaviate endpoint is configured using URI syntax:

```
weaviate:collection
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **collection** (producer) | **Required** The name of the collection that the action works on. The CamelWeaviateCollectionName header, when set, wins over it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action to perform. The CamelWeaviateAction header, when set, wins over this option.

Enum values:

-   AGGREGATE
    
-   BATCH\_CREATE
    
-   BM25\_QUERY
    
-   CREATE\_COLLECTION
    
-   CREATE
    
-   DELETE\_BY\_ID
    
-   DELETE\_COLLECTION
    
-   HYBRID\_QUERY
    
-   QUERY
    
-   QUERY\_BY\_ID
    
-   UPDATE\_BY\_ID
    





 |  | WeaviateVectorDbAction |
| **apiKey** (producer) | The API key to authenticate with Weaviate. The client sends it as a bearer token on the HTTP (REST) and gRPC connections. If not set, the client does not authenticate. Not used when the client option is set. |  | String |
| **grpcHost** (producer) | The host name or IP address of the gRPC endpoint of Weaviate, without a port. If not set, the host of the host option is used. Not used when the client option is set. |  | String |
| **grpcPort** (producer) | The port of the gRPC endpoint of Weaviate. If not set, the port is 443 with the https scheme and 50051 otherwise. Not used when the client option is set. |  | Integer |
| **host** (producer) | The host name or IP address of the Weaviate server, with an optional port for the HTTP (REST) connection and an optional scheme, such as localhost:8080, \[::1\]:8080 or [https://localhost:8443](https://localhost:8443). A scheme in the host wins over the scheme option. Without a port, the port is 443 with the https scheme and 8080 otherwise. Not used when the client option is set. |  | String |
| **scheme** (producer) | The scheme of the connection to Weaviate: http, or https to use TLS for both the HTTP (REST) and the gRPC connection. With https, both ports are 443 unless set in the host and grpcPort options. Not used when the client option is set. | http | String |
| **client** (producer (advanced)) | **Autowired** The Weaviate client to use, for example a WeaviateClient that the application creates and configures. When set, the connection options (scheme, host, grpcHost, grpcPort and apiKey) are not used, and Camel does not close the client when the endpoint stops. |  | WeaviateClient |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.weaviate.`

All 10 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action to perform. The CamelWeaviateAction header, when set, wins over this option.

Enum values:

-   AGGREGATE
    
-   BATCH\_CREATE
    
-   BM25\_QUERY
    
-   CREATE\_COLLECTION
    
-   CREATE
    
-   DELETE\_BY\_ID
    
-   DELETE\_COLLECTION
    
-   HYBRID\_QUERY
    
-   QUERY
    
-   QUERY\_BY\_ID
    
-   UPDATE\_BY\_ID
    





 |  | WeaviateVectorDbAction |
| **apiKey** (producer) | The API key to authenticate with Weaviate. The client sends it as a bearer token on the HTTP (REST) and gRPC connections. If not set, the client does not authenticate. Not used when the client option is set. |  | String |
| **configuration** (producer) | The configuration that the endpoints start from. Each endpoint gets a copy, and its options override the values of the copy. |  | WeaviateVectorDbConfiguration |
| **grpcHost** (producer) | The host name or IP address of the gRPC endpoint of Weaviate, without a port. If not set, the host of the host option is used. Not used when the client option is set. |  | String |
| **grpcPort** (producer) | The port of the gRPC endpoint of Weaviate. If not set, the port is 443 with the https scheme and 50051 otherwise. Not used when the client option is set. |  | Integer |
| **host** (producer) | The host name or IP address of the Weaviate server, with an optional port for the HTTP (REST) connection and an optional scheme, such as localhost:8080, \[::1\]:8080 or [https://localhost:8443](https://localhost:8443). A scheme in the host wins over the scheme option. Without a port, the port is 443 with the https scheme and 8080 otherwise. Not used when the client option is set. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **scheme** (producer) | The scheme of the connection to Weaviate: http, or https to use TLS for both the HTTP (REST) and the gRPC connection. With https, both ports are 443 unless set in the host and grpcPort options. Not used when the client option is set. | http | String |
| **client** (producer (advanced)) | **Autowired** The Weaviate client to use, for example a WeaviateClient that the application creates and configures. When set, the connection options (scheme, host, grpcHost, grpcPort and apiKey) are not used, and Camel does not close the client when the endpoint stops. |  | WeaviateClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The weaviate component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelWeaviateAction** (producer) Constant: [`ACTION`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#ACTION) | 
The action to perform. It wins over the action option.

Enum values:

-   AGGREGATE
    
-   BATCH\_CREATE
    
-   BM25\_QUERY
    
-   CREATE\_COLLECTION
    
-   CREATE
    
-   DELETE\_BY\_ID
    
-   DELETE\_COLLECTION
    
-   HYBRID\_QUERY
    
-   QUERY
    
-   QUERY\_BY\_ID
    
-   UPDATE\_BY\_ID
    





 |  | String |
| **CamelWeaviateTextFieldName** (producer) Constant: [`TEXT_FIELD_NAME`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#TEXT_FIELD_NAME) | The name of the property in which the weaviate:embeddings data type transformer puts the text of the TextSegment, in the CamelWeaviateProperties header for CREATE and UPDATE\_BY\_ID. Default text. The producer does not read this header. |  | String |
| **CamelWeaviateCollectionName** (producer) Constant: [`COLLECTION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#COLLECTION_NAME) | The name of the collection that the action works on. It wins over the collection in the endpoint URI. |  | String |
| **CamelWeaviateFields** (producer) Constant: [`FIELDS`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#FIELDS) | The properties that QUERY, HYBRID\_QUERY and BM25\_QUERY return, as the keys of a Map (the values are not used). Without it, the query returns all properties that are not cross-references. |  | HashMap |
| **CamelWeaviateProperties** (producer) Constant: [`PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#PROPERTIES) | The properties of the object for CREATE and UPDATE\_BY\_ID, as a Map of property name to value. Without it, CREATE inserts an object without properties. |  | HashMap |
| **CamelWeaviateIndexId** (producer) Constant: [`INDEX_ID`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#INDEX_ID) | The id (a UUID) of the object for QUERY\_BY\_ID, UPDATE\_BY\_ID and DELETE\_BY\_ID, which require it. |  | String |
| **CamelWeaviateQueryTopK** (producer) Constant: [`QUERY_TOP_K`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#QUERY_TOP_K) | The maximum number of objects that QUERY, HYBRID\_QUERY and BM25\_QUERY return (the limit of the query). Default 10. |  | Integer |
| **CamelWeaviateUpdateWithMerge** (producer) Constant: [`UPDATE_WITH_MERGE`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#UPDATE_WITH_MERGE) | Whether UPDATE\_BY\_ID merges the properties of the CamelWeaviateProperties header into the object (true, a PATCH request), or replaces all properties of the object with them (false, a PUT request), which removes the properties that are not in the header. A merge without a vector in the body keeps the vector of the object; a replace requires the vector and the CamelWeaviateProperties header. | true | Boolean |
| **CamelWeaviateKeyName** (producer) Constant: [`KEY_NAME`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#KEY_NAME) | The name of the property in which the weaviate:embeddings data type transformer puts the value of the CamelWeaviateKeyValue header, in the CamelWeaviateProperties header. Default id. The producer does not read this header. |  | String |
| **CamelWeaviateKeyValue** (producer) Constant: [`KEY_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#KEY_VALUE) | A value that the weaviate:embeddings data type transformer adds to the properties of the object, under the name in the CamelWeaviateKeyName header. It is a property, not the id (UUID) of the object, and only CREATE and UPDATE\_BY\_ID store it. The producer does not read this header. |  | String |
| **CamelWeaviateHybridAlpha** (producer) Constant: [`HYBRID_ALPHA`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#HYBRID_ALPHA) | The weight of the vector search against the keyword (BM25) search in HYBRID\_QUERY, from 0 (keyword search only) to 1 (vector search only). Without it, Weaviate uses its default. |  | Float |
| **CamelWeaviateQueryVector** (producer) Constant: [`QUERY_VECTOR`](https://javadoc.io/doc/org.apache.camel/camel-weaviate/latest/org/apache/camel/component/weaviate/WeaviateVectorDbHeaders.html#QUERY_VECTOR) | The vector for the vector search of HYBRID\_QUERY, as a List of numbers. Without it, Weaviate computes the vector from the query text with the vectorizer of the collection. |  | List |

## Message Body

The message body at each side of the weaviate component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `list`, `text` or `null` | 
By the action in the action option or the CamelWeaviateAction header: the vector as a List of numbers, such as the List of Double a JSON array unmarshals to, or a float or double array for CREATE, UPDATE\_BY\_ID and QUERY, with the properties in the CamelWeaviateProperties header (no body for an UPDATE\_BY\_ID that merges only the properties), a List of WeaviateObject for BATCH\_CREATE, and the query text for HYBRID\_QUERY and BM25\_QUERY. CREATE\_COLLECTION, DELETE\_COLLECTION, QUERY\_BY\_ID, DELETE\_BY\_ID and AGGREGATE do not read the body, the id is in the CamelWeaviateIndexId header. Another body fails: the weaviate:embeddings data type transformer builds the vector from the output of langchain4j-embeddings.

-   With `action=CREATE`: `list`
    
-   With `action=BATCH_CREATE`: `list` (`java.util.List<io.weaviate.client6.v1.api.collections.WeaviateObject<java.util.Map<java.lang.String, java.lang.Object>>>`)
    
-   With `action=UPDATE_BY_ID`: `list` or `null`
    
-   With `action=QUERY`: `list`
    
-   With `action=HYBRID_QUERY`: `text` (`java.lang.String`)
    
-   With `action=BM25_QUERY`: `text` (`java.lang.String`)
    
-   With `action=CREATE_COLLECTION`: `any`
    
-   With `action=DELETE_COLLECTION`: `any`
    
-   With `action=QUERY_BY_ID`: `any`
    
-   With `action=DELETE_BY_ID`: `any`
    
-   With `action=AGGREGATE`: `any`
    





 |
| **Producer output** | `pojo` or `value` | 

By the action: a WeaviateObject for CREATE, an InsertManyResponse for BATCH\_CREATE, a QueryResponse for QUERY, HYBRID\_QUERY and BM25\_QUERY, an Optional of WeaviateObject for QUERY\_BY\_ID, an AggregateResponse for AGGREGATE, and a Boolean for CREATE\_COLLECTION, UPDATE\_BY\_ID, DELETE\_BY\_ID and DELETE\_COLLECTION.

-   With `action=CREATE`: `pojo` (`io.weaviate.client6.v1.api.collections.WeaviateObject<java.util.Map<java.lang.String, java.lang.Object>>`)
    
-   With `action=BATCH_CREATE`: `pojo` (`io.weaviate.client6.v1.api.collections.data.InsertManyResponse`)
    
-   With `action=QUERY`: `pojo` (`io.weaviate.client6.v1.api.collections.query.QueryResponse<java.util.Map<java.lang.String, java.lang.Object>>`)
    
-   With `action=HYBRID_QUERY`: `pojo` (`io.weaviate.client6.v1.api.collections.query.QueryResponse<java.util.Map<java.lang.String, java.lang.Object>>`)
    
-   With `action=BM25_QUERY`: `pojo` (`io.weaviate.client6.v1.api.collections.query.QueryResponse<java.util.Map<java.lang.String, java.lang.Object>>`)
    
-   With `action=QUERY_BY_ID`: `pojo` (`java.util.Optional<io.weaviate.client6.v1.api.collections.WeaviateObject<java.util.Map<java.lang.String, java.lang.Object>>>`)
    
-   With `action=AGGREGATE`: `pojo` (`io.weaviate.client6.v1.api.collections.aggregate.AggregateResponse`)
    
-   With `action=CREATE_COLLECTION`: `value` (`java.lang.Boolean`)
    
-   With `action=UPDATE_BY_ID`: `value` (`java.lang.Boolean`)
    
-   With `action=DELETE_BY_ID`: `value` (`java.lang.Boolean`)
    
-   With `action=DELETE_COLLECTION`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).