# Qdrant

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store texts and other data in the [Qdrant](https://qdrant.tech) vector database, and find them by their meaning.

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

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (12) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

## Example

The first route stores a text, and the second one finds the three texts that are closest to a question:

**Java**

```java
from("direct:store")
    .to("langchain4j-embeddings:docs")
    .transformDataType("qdrant:embeddings")
    .to("qdrant:docs?action=UPSERT");

from("direct:search")
    .to("langchain4j-embeddings:docs")
    .transformDataType("qdrant:embeddings")
    .to("qdrant:docs?action=SIMILARITY_SEARCH&maxResults=3")
    .transformDataType("qdrant:rag")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:store"/>
    <to uri="langchain4j-embeddings:docs"/>
    <transformDataType toType="qdrant:embeddings"/>
    <to uri="qdrant:docs?action=UPSERT"/>
  </route>
  <route>
    <from uri="direct:search"/>
    <to uri="langchain4j-embeddings:docs"/>
    <transformDataType toType="qdrant:embeddings"/>
    <to uri="qdrant:docs?action=SIMILARITY_SEARCH&amp;maxResults=3"/>
    <transformDataType toType="qdrant:rag"/>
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
            toType: qdrant:embeddings
        - to:
            uri: qdrant:docs
            parameters:
              action: UPSERT

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: qdrant:embeddings
        - to:
            uri: qdrant:docs
            parameters:
              action: SIMILARITY_SEARCH
              maxResults: 3
        - transformDataType:
            toType: qdrant:rag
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
camel.component.qdrant.host = localhost
```

`camel infra run qdrant` starts the database. The collection must exist before you store the first text. Create it once, with the size of the vectors of your model:

```bash
curl -X PUT http://localhost:6333/collections/docs \
  -H 'Content-Type: application/json' \
  -d '{"vectors": {"size": 384, "distance": "Cosine"}}'
```

The sizes are 384 for `all-minilm`, 768 for `nomic-embed-text` and 1536 for `text-embedding-3-small`. A route can create it too, see [Create a Collection](#_create_collection).

> **Important**
> Store and search with the same embedding model. The vectors of two models do not fit together. When you change the model, store all texts again.

To let a model answer with the texts that you found, see [LLM Integration Guide](ai-llm-integration-guide.md).

## Actions

```
qdrant:collection[?options]
```

A _collection_ is a set of points, like a table. A _point_ has an ID, a vector and a _payload_, which is the data that belongs to it, such as the text.

  
| Action | Message body | What you get |
| --- | --- | --- |
| `CREATE_COLLECTION` | A `VectorParams` with the size and distance | The body stays as it is |
| `UPSERT` | A `PointStruct`, or a list of them | Stored. A point with the same ID is replaced |
| `SIMILARITY_SEARCH` | A list of `Float`, or a `PointStruct` of the transformer | A list of `ScoredPoint`, the closest one first |
| `RETRIEVE` | A `PointId`, or a list of them | A list of `RetrievedPoint`. It is empty when there is none |
| `DELETE` | A `PointId`, a `Condition` or a `Filter` | Deleted. There is no error when nothing matches |
| `COLLECTION_INFO` | Not used | A `CollectionInfo`, such as `${body.pointsCount}` |
| `DELETE_COLLECTION` | Not used | The body stays as it is |

The header `CamelQdrantAction` can set the action too.

> **Caution**
> The header wins over the option, and it stays on the message. So it also changes the next call to Qdrant in the route. Prefer the option, or remove the header after the call.

## Connect and Log In

Set the server and the key once, in `application.properties`. All endpoints use them:

```properties
camel.component.qdrant.host = qdrant.example.com
camel.component.qdrant.port = 6334
camel.component.qdrant.api-key = {{env:QDRANT_API_KEY}}
camel.component.qdrant.tls = true
```

-   `port` is the gRPC port of Qdrant. The REST port `6333` does not work
    
-   Without `tls`, the key goes over the network in clear text
    
-   Without a key, the route starts, and the first message fails: `UNAUTHENTICATED: Must provide an API key or an Authorization bearer token`
    

## Create a Collection

**Java**

```java
from("direct:create")
    .setBody(constant(VectorParams.newBuilder()
        .setSize(384)
        .setDistance(Distance.Cosine)
        .build()))
    .to("qdrant:docs?action=CREATE_COLLECTION");
```

**XML**

```xml
<route>
  <from uri="direct:create"/>
  <setBody>
    <groovy>
      io.qdrant.client.grpc.Collections.VectorParams.newBuilder()
        .setSize(384)
        .setDistance(io.qdrant.client.grpc.Collections.Distance.Cosine)
        .build()
    </groovy>
  </setBody>
  <to uri="qdrant:docs?action=CREATE_COLLECTION"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:create
      steps:
        - setBody:
            expression:
              groovy:
                expression: |
                  io.qdrant.client.grpc.Collections.VectorParams.newBuilder()
                    .setSize(384)
                    .setDistance(io.qdrant.client.grpc.Collections.Distance.Cosine)
                    .build()
        - to:
            uri: qdrant:docs
            parameters:
              action: CREATE_COLLECTION
```

The Java classes are in `io.qdrant.client.grpc.Collections`. Creating a collection that exists fails with `ALREADY_EXISTS`.

## Store Texts and Data

Without an ID, each text gets a new random one. So when you store the same text again, you have it twice. Set the header `CamelQdrantPointId` to replace it. Qdrant takes a whole number or a UUID, and nothing else:

**Java**

```java
from("direct:storeProduct")
    .setHeader("CamelQdrantPointId", simple("${header.productId}"))
    .to("langchain4j-embeddings:docs")
    .transformDataType("qdrant:embeddings")
    .to("qdrant:docs?action=UPSERT");
```

**XML**

```xml
<route>
  <from uri="direct:storeProduct"/>
  <setHeader name="CamelQdrantPointId">
    <simple>${header.productId}</simple>
  </setHeader>
  <to uri="langchain4j-embeddings:docs"/>
  <transformDataType toType="qdrant:embeddings"/>
  <to uri="qdrant:docs?action=UPSERT"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:storeProduct
      steps:
        - setHeader:
            name: CamelQdrantPointId
            expression:
              simple:
                expression: "${header.productId}"
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: qdrant:embeddings
        - to:
            uri: qdrant:docs
            parameters:
              action: UPSERT
```

The text goes into the payload field `text_segment`, which `qdrant:rag` reads. To store other fields, give the body as a LangChain4j `TextSegment` with metadata, or build the point yourself:

**Java**

```java
from("direct:storeLamp")
    .to("langchain4j-embeddings:docs")
    .process(e -> {
        float[] vector = e.getMessage().getHeader(
            "CamelLangChain4jEmbeddingsVector", float[].class);
        String text = e.getMessage().getBody(String.class);
        e.getMessage().setBody(PointStruct.newBuilder()
            .setId(PointIdFactory.id(8))
            .setVectors(VectorsFactory.vectors(vector))
            .putPayload("text_segment", ValueFactory.value(text))
            .putPayload("category", ValueFactory.value("lamps"))
            .build());
    })
    .to("qdrant:docs?action=UPSERT");
```

**XML**

```xml
<route>
  <from uri="direct:storeLamp"/>
  <to uri="langchain4j-embeddings:docs"/>
  <setBody>
    <groovy>
      import static io.qdrant.client.PointIdFactory.id
      import static io.qdrant.client.ValueFactory.value
      import static io.qdrant.client.VectorsFactory.vectors

      io.qdrant.client.grpc.Points.PointStruct.newBuilder()
        .setId(id(8))
        .setVectors(vectors(header.CamelLangChain4jEmbeddingsVector))
        .putPayload('text_segment', value(body))
        .putPayload('category', value('lamps'))
        .build()
    </groovy>
  </setBody>
  <to uri="qdrant:docs?action=UPSERT"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:storeLamp
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - setBody:
            expression:
              groovy:
                expression: |
                  import static io.qdrant.client.PointIdFactory.id
                  import static io.qdrant.client.ValueFactory.value
                  import static io.qdrant.client.VectorsFactory.vectors

                  io.qdrant.client.grpc.Points.PointStruct.newBuilder()
                    .setId(id(8))
                    .setVectors(vectors(header.CamelLangChain4jEmbeddingsVector))
                    .putPayload('text_segment', value(body))
                    .putPayload('category', value('lamps'))
                    .build()
        - to:
            uri: qdrant:docs
            parameters:
              action: UPSERT
```

Long documents must be cut into pieces first. The [LangChain4j Ingest](langchain4j-ingest-component.md) component does this, and stores the pieces as well.

## Search

`qdrant:rag` keeps only the texts. Leave it out to see how close each point is:

**Java**

```java
from("direct:searchScore")
    .to("langchain4j-embeddings:docs")
    .transformDataType("qdrant:embeddings")
    .to("qdrant:docs?action=SIMILARITY_SEARCH")
    .split(body())
        .log("${body.score}: ${body.payloadMap[text_segment].stringValue}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:searchScore"/>
  <to uri="langchain4j-embeddings:docs"/>
  <transformDataType toType="qdrant:embeddings"/>
  <to uri="qdrant:docs?action=SIMILARITY_SEARCH"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.score}: ${body.payloadMap[text_segment].stringValue}"/>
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
        - transformDataType:
            toType: qdrant:embeddings
        - to:
            uri: qdrant:docs
            parameters:
              action: SIMILARITY_SEARCH
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.score}: ${body.payloadMap[text_segment].stringValue}"
```

-   **You always get the closest points**, also when nothing fits to the question. With the distance `Cosine`, a score near 1 is very close. Try some questions to find a good limit, and filter on it: `${body.score} > 0.3`
    
-   You get 3 points. Set `maxResults`, or the header `CamelQdrantMaxResults`, to get more
    
-   The header `CamelQdrantSize` has the number of points
    
-   Set the header `CamelQdrantWithVectors` to `true` to also get the vectors
    

### Search in a Part of the Points

The option `filter` takes a bean that says which points to look at:

**Java**

```java
@BindToRegistry
public Filter onlyLamps() {
    return Filter.newBuilder()
        .addMust(ConditionFactory.matchKeyword("category", "lamps"))
        .build();
}

@Override
public void configure() {
    from("direct:searchLamps")
        .to("langchain4j-embeddings:docs")
        .transformDataType("qdrant:embeddings")
        .to("qdrant:docs?action=SIMILARITY_SEARCH&filter=#onlyLamps")
        .transformDataType("qdrant:rag")
        .log("${body}");
}
```

**XML**

```xml
<camel>
  <bean name="onlyLamps" type="io.qdrant.client.grpc.Common$Filter"
        scriptLanguage="groovy">
    <script>
      io.qdrant.client.grpc.Common.Filter.newBuilder()
        .addMust(io.qdrant.client.ConditionFactory
          .matchKeyword("category", "lamps"))
        .build()
    </script>
  </bean>
  <route>
    <from uri="direct:searchLamps"/>
    <to uri="langchain4j-embeddings:docs"/>
    <transformDataType toType="qdrant:embeddings"/>
    <to uri="qdrant:docs?action=SIMILARITY_SEARCH&amp;filter=#onlyLamps"/>
    <transformDataType toType="qdrant:rag"/>
    <log message="${body}"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: onlyLamps
      type: io.qdrant.client.grpc.Common$Filter
      scriptLanguage: groovy
      script: |
        io.qdrant.client.grpc.Common.Filter.newBuilder()
          .addMust(io.qdrant.client.ConditionFactory
            .matchKeyword("category", "lamps"))
          .build()

- route:
    from:
      uri: direct:searchLamps
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: qdrant:embeddings
        - to:
            uri: qdrant:docs
            parameters:
              action: SIMILARITY_SEARCH
              filter: "#onlyLamps"
        - transformDataType:
            toType: qdrant:rag
        - log:
            message: "${body}"
```

> **Caution**
> When your application has exactly one bean of the type `Filter`, all endpoints of Qdrant use it, also those without the option.

The filter is the same for all messages. When it depends on the message, such as the customer who asks, use the [LangChain4j Embedding Store](langchain4j-embeddingstore-component.md) component, which takes the filter from a header.

## Read and Delete Points

An ID in the body must become a `PointId` first:

**Java**

```java
from("direct:read")
    .convertBodyTo(PointId.class)
    .to("qdrant:docs?action=RETRIEVE")
    .log("${body}");

from("direct:delete")
    .convertBodyTo(PointId.class)
    .to("qdrant:docs?action=DELETE");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:read"/>
    <convertBodyTo type="io.qdrant.client.grpc.Common$PointId"/>
    <to uri="qdrant:docs?action=RETRIEVE"/>
    <log message="${body}"/>
  </route>
  <route>
    <from uri="direct:delete"/>
    <convertBodyTo type="io.qdrant.client.grpc.Common$PointId"/>
    <to uri="qdrant:docs?action=DELETE"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:read
      steps:
        - convertBodyTo:
            type: io.qdrant.client.grpc.Common$PointId
        - to:
            uri: qdrant:docs
            parameters:
              action: RETRIEVE
        - log:
            message: "${body}"

- route:
    from:
      uri: direct:delete
      steps:
        - convertBodyTo:
            type: io.qdrant.client.grpc.Common$PointId
        - to:
            uri: qdrant:docs
            parameters:
              action: DELETE
```

To delete all points that have a value in the payload, give a condition:

**Java**

```java
from("direct:deleteLamps")
    .setBody(constant(
        ConditionFactory.matchKeyword("category", "lamps")))
    .to("qdrant:docs?action=DELETE");
```

**XML**

```xml
<route>
  <from uri="direct:deleteLamps"/>
  <setBody>
    <groovy>io.qdrant.client.ConditionFactory.matchKeyword('category', 'lamps')</groovy>
  </setBody>
  <to uri="qdrant:docs?action=DELETE"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deleteLamps
      steps:
        - setBody:
            expression:
              groovy:
                expression: "io.qdrant.client.ConditionFactory.matchKeyword('category', 'lamps')"
        - to:
            uri: qdrant:docs
            parameters:
              action: DELETE
```

## When Something Goes Wrong

A call that fails throws a `QdrantActionException`. Its cause is a `StatusRuntimeException` of gRPC, with the reason:

 
| Message | What to do |
| --- | --- |
| `NOT_FOUND` | The collection does not exist. Create it first |
| `INVALID_ARGUMENT` with `Vector dimension error` | The collection was made for another model. Create a new one with the right size |
| `UNAVAILABLE` | The server cannot be reached. Check `host` and `port` |
| `UNIMPLEMENTED: HTTP status code 404` | This is the REST port 6333. Set the gRPC port 6334 |
| `DEADLINE_EXCEEDED` | It took longer than the option `timeout`. Without this option, Camel waits without a limit |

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