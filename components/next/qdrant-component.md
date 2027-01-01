# Qdrant

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Qdrant Component provides support for interacting with the [Qdrant Vector Database](https://qdrant.tech).

-   **Category**: Database, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/qdrant.md), [Quarkus](../../camel-quarkus/next/reference/extensions/qdrant.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run qdrant` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-qdrant</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-qdrant-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-qdrant</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-qdrant` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
qdrant:collection[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (12) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

Where **collection** represents a named set of points (vectors with a payload) defined in your database.

The `action` option of the endpoint, or the `CamelQdrantAction` header, selects the action, such as `qdrant:myCollection?action=SIMILARITY_SEARCH`. The header, when set, wins over the option, so one endpoint can also run several actions. Without either, the producer fails.

## Connect and log in

Set the server and the key once, in `application.properties`. All endpoints use them:

```properties
camel.component.qdrant.host = qdrant.example.com
camel.component.qdrant.port = 6334
camel.component.qdrant.apiKey = {{env:QDRANT_API_KEY}}
camel.component.qdrant.tls = true
```

`port` is the gRPC port of Qdrant. The REST port `6333` does not work. Without `tls`, the key goes over the network in clear text.

Without a key, the route starts, and the first message fails: `UNAUTHENTICATED: Must provide an API key or an Authorization bearer token`.

## Examples

In YAML, a Groovy expression builds the request objects of the Qdrant client, such as `VectorParams` or `PointStruct`.

### Collection Examples

In the route below, we use the Qdrant component to create a collection named _myCollection_ with the given parameters:

#### Create Collection

**Java**

```java
from("direct:in")
    .setHeader(QdrantHeaders.ACTION)
        .constant(QdrantAction.CREATE_COLLECTION)
    .setBody()
        .constant(
            Collections.VectorParams.newBuilder()
                .setSize(2)
                .setDistance(Collections.Distance.Cosine).build())
    .to("qdrant:myCollection");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - setHeader:
            name: CamelQdrantAction
            expression:
              constant:
                expression: CREATE_COLLECTION
        - setBody:
            expression:
              groovy:
                expression: >-
                  io.qdrant.client.grpc.Collections.VectorParams.newBuilder()
                  .setSize(2)
                  .setDistance(io.qdrant.client.grpc.Collections.Distance.Cosine)
                  .build()
        - to:
            uri: qdrant:myCollection
```

#### Delete Collection

In the route below, we use the Qdrant component to delete a collection named _myCollection_:

**Java**

```java
from("direct:in")
    .setHeader(QdrantHeaders.ACTION)
        .constant(QdrantAction.DELETE_COLLECTION)
    .to("qdrant:myCollection");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - setHeader:
            name: CamelQdrantAction
            expression:
              constant:
                expression: DELETE_COLLECTION
        - to:
            uri: qdrant:myCollection
```

#### Collection Info

In the route below, we use the qdrant component to get information about the collection named `myCollection`:

**Java**

```java
from("direct:in")
    .setHeader(QdrantHeaders.ACTION)
        .constant(QdrantAction.COLLECTION_INFO)
    .to("qdrant:myCollection")
    .process(this::process);
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - setHeader:
            name: CamelQdrantAction
            expression:
              constant:
                expression: COLLECTION_INFO
        - to:
            uri: qdrant:myCollection
        - log:
            message: "${body}"
```

If there is a collection, you will receive a reply of type `Collections.CollectionInfo`. If there is not, the exchange will contain an exception of type `QdrantActionException` with a cause of type `StatusRuntimeException statusRuntimeException` and status `Status.NOT_FOUND`.

### Points Examples

#### Upsert

In the route below we use the qdrant component to perform insert + updates (upsert) on points in the collection named _myCollection_:

**Java**

```java
from("direct:in")
    .setHeader(QdrantHeaders.ACTION)
        .constant(QdrantAction.UPSERT)
    .setBody()
        .constant(
            Points.PointStruct.newBuilder()
                .setId(id(8))
                .setVectors(VectorsFactory.vectors(List.of(3.5f, 4.5f)))
                .putAllPayload(Map.of(
                        "foo", value("hello"),
                        "bar", value(1)))
                .build())
    .to("qdrant:myCollection");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - setHeader:
            name: CamelQdrantAction
            expression:
              constant:
                expression: UPSERT
        - setBody:
            expression:
              groovy:
                expression: >-
                  io.qdrant.client.grpc.Points.PointStruct.newBuilder()
                  .setId(io.qdrant.client.PointIdFactory.id(8))
                  .setVectors(io.qdrant.client.VectorsFactory.vectors([3.5f, 4.5f]))
                  .putAllPayload([foo: io.qdrant.client.ValueFactory.value('hello'),
                  bar: io.qdrant.client.ValueFactory.value(1)])
                  .build()
        - to:
            uri: qdrant:myCollection
```

#### Retrieve

In the route below, we use the Qdrant component to retrieve information of a single point by id from the collection named _myCollection_:

**Java**

```java
from("direct:in")
    .setHeader(QdrantHeaders.ACTION)
        .constant(QdrantAction.RETRIEVE)
    .setBody()
        .constant(PointIdFactory.id(8))
    .to("qdrant:myCollection");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - setHeader:
            name: CamelQdrantAction
            expression:
              constant:
                expression: RETRIEVE
        - setBody:
            expression:
              groovy:
                expression: "io.qdrant.client.PointIdFactory.id(8)"
        - to:
            uri: qdrant:myCollection
```

#### Delete

In the route below, we use the qdrant component to delete points from the collection named `myCollection` according to a criteria:

**Java**

```java
from("direct:in")
    .setHeader(QdrantHeaders.ACTION)
        .constant(QdrantAction.DELETE)
    .setBody()
        .constant(ConditionFactory.matchKeyword("foo", "hello"))
    .to("qdrant:myCollection");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - setHeader:
            name: CamelQdrantAction
            expression:
              constant:
                expression: DELETE
        - setBody:
            expression:
              groovy:
                expression: "io.qdrant.client.ConditionFactory.matchKeyword('foo', 'hello')"
        - to:
            uri: qdrant:myCollection
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Qdrant endpoint is configured using URI syntax:

```
qdrant:collection
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **collection** (producer) | **Required** The name of the collection that the action works on, or that CREATE\_COLLECTION creates. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action to perform. The CamelQdrantAction header, when set, wins over this option.

Enum values:

-   CREATE\_COLLECTION
    
-   DELETE\_COLLECTION
    
-   UPSERT
    
-   RETRIEVE
    
-   DELETE
    
-   COLLECTION\_INFO
    
-   SIMILARITY\_SEARCH
    





 |  | QdrantAction |
| **host** (producer) | The host name or IP address of the Qdrant server. Not used when the client option is set. | localhost | String |
| **maxResults** (producer) | The maximum number of points that SIMILARITY\_SEARCH returns (the limit of the query). The CamelQdrantMaxResults header, when set, wins over this option. | 3 | int |
| **port** (producer) | The gRPC port of the Qdrant server (the REST port 6333 does not work). Not used when the client option is set. | 6334 | int |
| **timeout** (producer) | The deadline of each gRPC request, such as 5s or PT5S (a plain number is milliseconds). A request that takes longer fails with DEADLINE\_EXCEEDED. If not set, the requests have no deadline. When the client option is set, it applies only to SIMILARITY\_SEARCH. |  | Duration |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | **Autowired** The Qdrant client to use, for example a QdrantClient that the application creates and configures. When set, the connection options (host, port, tls and apiKey) are not used, the timeout option applies only to SIMILARITY\_SEARCH, and Camel does not close the client when the endpoint stops. |  | QdrantClient |
| **filter** (advanced) | **Autowired** The Filter that the points must match in SIMILARITY\_SEARCH, such as conditions on payload fields. The other actions do not use it. If the registry has a single Filter bean, it is used automatically (autowired). |  | Filter |
| **apiKey** (security) | The API key that the client sends in the api-key metadata of each gRPC request to authenticate with Qdrant. If not set, the client sends no credentials. Not used when the client option is set. |  | String |
| **tls** (security) | Whether to connect to the Qdrant server with TLS. The client trusts the certificate authorities of the JVM. If false, the connection is plaintext, and the API key is sent in clear text. Not used when the client option is set. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.qdrant.`

All 12 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action to perform. The CamelQdrantAction header, when set, wins over this option.

Enum values:

-   CREATE\_COLLECTION
    
-   DELETE\_COLLECTION
    
-   UPSERT
    
-   RETRIEVE
    
-   DELETE
    
-   COLLECTION\_INFO
    
-   SIMILARITY\_SEARCH
    





 |  | QdrantAction |
| **configuration** (producer) | The configuration that the endpoints of this component start from: each endpoint gets a copy of it, and its own options override the copy. |  | QdrantConfiguration |
| **host** (producer) | The host name or IP address of the Qdrant server. Not used when the client option is set. | localhost | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxResults** (producer) | The maximum number of points that SIMILARITY\_SEARCH returns (the limit of the query). The CamelQdrantMaxResults header, when set, wins over this option. | 3 | int |
| **port** (producer) | The gRPC port of the Qdrant server (the REST port 6333 does not work). Not used when the client option is set. | 6334 | int |
| **timeout** (producer) | The deadline of each gRPC request, such as 5s or PT5S (a plain number is milliseconds). A request that takes longer fails with DEADLINE\_EXCEEDED. If not set, the requests have no deadline. When the client option is set, it applies only to SIMILARITY\_SEARCH. |  | Duration |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **client** (advanced) | **Autowired** The Qdrant client to use, for example a QdrantClient that the application creates and configures. When set, the connection options (host, port, tls and apiKey) are not used, the timeout option applies only to SIMILARITY\_SEARCH, and Camel does not close the client when the endpoint stops. |  | QdrantClient |
| **filter** (advanced) | **Autowired** The Filter that the points must match in SIMILARITY\_SEARCH, such as conditions on payload fields. The other actions do not use it. If the registry has a single Filter bean, it is used automatically (autowired). |  | Filter |
| **apiKey** (security) | The API key that the client sends in the api-key metadata of each gRPC request to authenticate with Qdrant. If not set, the client sends no credentials. Not used when the client option is set. |  | String |
| **tls** (security) | Whether to connect to the Qdrant server with TLS. The client trusts the certificate authorities of the JVM. If false, the connection is plaintext, and the API key is sent in clear text. Not used when the client option is set. | false | boolean |

## Message Headers

The Qdrant component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelQdrantAction** (producer) Constant: [`ACTION`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#ACTION) | 
The action to perform. It wins over the action option.

Enum values:

-   CREATE\_COLLECTION
    
-   DELETE\_COLLECTION
    
-   UPSERT
    
-   RETRIEVE
    
-   DELETE
    
-   COLLECTION\_INFO
    
-   SIMILARITY\_SEARCH
    





 |  | String |
| **CamelQdrantPointsPayloadSelector** (producer) Constant: [`PAYLOAD_SELECTOR`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#PAYLOAD_SELECTOR) | The WithPayloadSelector that chooses which payload fields RETRIEVE and SIMILARITY\_SEARCH return, such as only some fields. When set, the CamelQdrantWithPayload header is not used. |  | Points$WithPayloadSelector |
| **CamelQdrantOperationID** (producer) Constant: [`OPERATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#OPERATION_ID) | The id of the update operation, from the UpdateResult of UPSERT and DELETE. |  | long |
| **CamelQdrantOperationStatus** (producer) Constant: [`OPERATION_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#OPERATION_STATUS) | The status of the update operation of UPSERT and DELETE, as the name of the UpdateStatus, such as Completed. The producer waits until the operation is applied. |  | String |
| **CamelQdrantOperationStatusValue** (producer) Constant: [`OPERATION_STATUS_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#OPERATION_STATUS_VALUE) | The status of the update operation of UPSERT and DELETE, as the number of the UpdateStatus (2 for Completed). |  | int |
| **CamelQdrantReadConsistency** (producer) Constant: [`READ_CONSISTENCY`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#READ_CONSISTENCY) | The ReadConsistency of RETRIEVE: how many replicas must return the points (a type such as Majority, or a factor). If not set, Qdrant uses its default. SIMILARITY\_SEARCH does not use it. |  | Points$ReadConsistency |
| **CamelQdrantWithPayload** (producer) Constant: [`INCLUDE_PAYLOAD`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#INCLUDE_PAYLOAD) | Whether RETRIEVE and SIMILARITY\_SEARCH return the payload of the points. Not used when the CamelQdrantPointsPayloadSelector header is set. | true | boolean |
| **CamelQdrantWithVectors** (producer) Constant: [`INCLUDE_VECTORS`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#INCLUDE_VECTORS) | Whether RETRIEVE and SIMILARITY\_SEARCH return the vectors of the points. | false | boolean |
| **CamelQdrantSize** (producer) Constant: [`SIZE`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#SIZE) | The number of points in the result of RETRIEVE or SIMILARITY\_SEARCH. |  | int |
| **CamelQdrantPointId** (producer) Constant: [`POINT_ID`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#POINT_ID) | The id of the point that the qdrant:embeddings transformer builds: a PointId, a Long, an Integer or a UUID, or a String with a number or a UUID. If not set, the transformer uses a random UUID. The producer does not read it. |  | int |
| **CamelQdrantMaxResults** (producer) Constant: [`MAX_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-qdrant/latest/org/apache/camel/component/qdrant/QdrantHeaders.html#MAX_RESULTS) | The maximum number of points that SIMILARITY\_SEARCH returns. It wins over the maxResults option. |  | int |

## Message Body

The message body at each side of the Qdrant component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo`, `list` or `null` | 
By the action in the action option or the CamelQdrantAction header: a VectorParams for CREATE\_COLLECTION, a PointStruct or a List of them for UPSERT, a PointId or a List of them for RETRIEVE, a PointsSelector, PointId, Filter or Condition for DELETE, and the query vector as a List of Float, a float array or a PointStruct for SIMILARITY\_SEARCH. DELETE\_COLLECTION and COLLECTION\_INFO do not read the body. Another body fails, such as a number as the id (use PointIdFactory.id) or a List of Double. The qdrant:embeddings data type transformer builds the PointStruct from the output of langchain4j-embeddings.

-   With `action=CREATE_COLLECTION`: `pojo` (`io.qdrant.client.grpc.Collections.VectorParams`)
    
-   With `action=DELETE_COLLECTION`: `any`
    
-   With `action=UPSERT`: `pojo` or `list`
    
-   With `action=RETRIEVE`: `pojo` or `list`
    
-   With `action=DELETE`: `pojo`
    
-   With `action=SIMILARITY_SEARCH`: `list` or `pojo`
    
-   With `action=COLLECTION_INFO`: `any`
    





 |
| **Producer output** | `list`, `pojo` or `unchanged` | 

By the action: a List of RetrievedPoint for RETRIEVE, a List of ScoredPoint for SIMILARITY\_SEARCH and a CollectionInfo for COLLECTION\_INFO. The other actions keep the body, UPSERT and DELETE with the operation id and status in headers.

-   With `action=CREATE_COLLECTION`: `unchanged`
    
-   With `action=DELETE_COLLECTION`: `unchanged`
    
-   With `action=UPSERT`: `unchanged`
    
-   With `action=RETRIEVE`: `list` (`java.util.List<io.qdrant.client.grpc.Points.RetrievedPoint>`)
    
-   With `action=DELETE`: `unchanged`
    
-   With `action=SIMILARITY_SEARCH`: `list` (`java.util.List<io.qdrant.client.grpc.Points.ScoredPoint>`)
    
-   With `action=COLLECTION_INFO`: `pojo` (`io.qdrant.client.grpc.Collections.CollectionInfo`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).