# Milvus

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store texts and other data in the [Milvus](https://milvus.io) vector database, and find them by their meaning.

-   **Category**: Database, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/milvus.md), [Quarkus](../../camel-quarkus/next/reference/extensions/milvus.md) (JVM and native)
-   **Secrets**: [`token`](#_endpoint_query_option_token)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run milvus` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-milvus</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-milvus-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-milvus</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-milvus` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (14) | [Component Options](#_generated_component) (15) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

> **Tip**
> Most actions take request objects of the Java library of Milvus. When you only want to store and find texts, the [LangChain4j Embedding Store](langchain4j-embeddingstore-component.md) component is easier. It works with Milvus too.

## Example

The first route stores a text, and the second one finds the three texts that are closest to a question:

**Java**

```java
from("direct:store")
    .to("langchain4j-embeddings:docs")
    .setHeader("CamelMilvusAction", constant("INSERT"))
    .setHeader("CamelMilvusCollectionName", constant("docs"))
    .transformDataType("milvus:embeddings")
    .to("milvus:docs");

from("direct:search")
    .to("langchain4j-embeddings:docs")
    .process(e -> {
        Embedding question = e.getMessage().getHeader(
            "CamelLangChain4jEmbeddingsEmbedding", Embedding.class);
        e.getMessage().setBody(SearchSimpleParam.newBuilder()
            .withCollectionName("docs")
            .withVectors(question.vectorAsList())
            .withOutputFields(List.of("text"))
            .withLimit(3L)
            .build());
    })
    .to("milvus:docs?action=SEARCH")
    .split(simple("${body.getRowRecords(0)}"))
        .log("${body.get('score')}: ${body.get('text')}")
    .end();
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:store"/>
    <to uri="langchain4j-embeddings:docs"/>
    <setHeader name="CamelMilvusAction">
      <constant>INSERT</constant>
    </setHeader>
    <setHeader name="CamelMilvusCollectionName">
      <constant>docs</constant>
    </setHeader>
    <transformDataType toType="milvus:embeddings"/>
    <to uri="milvus:docs"/>
  </route>
  <route>
    <from uri="direct:search"/>
    <to uri="langchain4j-embeddings:docs"/>
    <setBody>
      <groovy>
        import io.milvus.param.highlevel.dml.SearchSimpleParam

        SearchSimpleParam.newBuilder()
          .withCollectionName('docs')
          .withVectors(header.CamelLangChain4jEmbeddingsEmbedding.vectorAsList())
          .withOutputFields(['text'])
          .withLimit(3L)
          .build()
      </groovy>
    </setBody>
    <to uri="milvus:docs?action=SEARCH"/>
    <split>
      <simple>${body.getRowRecords(0)}</simple>
      <log message="${body.get('score')}: ${body.get('text')}"/>
    </split>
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
        - setHeader:
            name: CamelMilvusAction
            expression:
              constant:
                expression: INSERT
        - setHeader:
            name: CamelMilvusCollectionName
            expression:
              constant:
                expression: docs
        - transformDataType:
            toType: milvus:embeddings
        - to:
            uri: milvus:docs

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - setBody:
            expression:
              groovy:
                expression: |
                  import io.milvus.param.highlevel.dml.SearchSimpleParam

                  SearchSimpleParam.newBuilder()
                    .withCollectionName('docs')
                    .withVectors(header.CamelLangChain4jEmbeddingsEmbedding.vectorAsList())
                    .withOutputFields(['text'])
                    .withLimit(3L)
                    .build()
        - to:
            uri: milvus:docs
            parameters:
              action: SEARCH
        - split:
            expression:
              simple:
                expression: "${body.getRowRecords(0)}"
            steps:
              - log:
                  message: "${body.get('score')}: ${body.get('text')}"
```

Send _"Parcels are delivered within three days"_ to the first route. Then _"How long does shipping take?"_ finds it, although the two have no word in common.

The [LangChain4j Embeddings](langchain4j-embeddings-component.md) component turns a text into numbers, its _vector_. Texts that mean the same have vectors that are close to each other, and this is what the database searches for.

Set the database and the embedding model in `application.properties`. This uses a free model on your own machine, after `ollama pull all-minilm`:

```properties
camel.component.langchain4j-embeddings.provider = ollama
camel.component.langchain4j-embeddings.model-name = all-minilm
camel.component.langchain4j-embeddings.base-url = http://localhost:11434
camel.component.milvus.host = localhost
```

`camel infra run milvus` starts the database. The collection must exist before you store the first text. Create it once, with the size of the vectors of your model:

```bash
curl http://localhost:19530/v2/vectordb/collections/create \
  -H 'Content-Type: application/json' \
  -d '{
    "collectionName": "docs",
    "schema": {
      "autoID": true,
      "fields": [
        {"fieldName": "id", "dataType": "Int64", "isPrimary": true},
        {"fieldName": "text", "dataType": "VarChar",
         "elementTypeParams": {"max_length": "5000"}},
        {"fieldName": "vector", "dataType": "FloatVector",
         "elementTypeParams": {"dim": "384"}}
      ]
    },
    "indexParams": [
      {"fieldName": "vector", "indexName": "vector",
       "indexType": "AUTOINDEX", "metricType": "COSINE"}
    ]
  }'
```

The sizes are 384 for `all-minilm`, 768 for `nomic-embed-text` and 1536 for `text-embedding-3-small`. This also creates the index, without which Milvus cannot search.

> **Warning**
> The collection must have the field `text`. Without it, Milvus stores the vector, and drops the text without an error.

> **Important**
> Store and search with the same embedding model. The vectors of two models do not fit together. When you change the model, store all texts again.

`SEARCH` always gives you the closest texts, also when nothing fits to the question. With `COSINE`, a score near 1 is very close, so filter on the score.

## Actions

```
milvus:collection[?options]
```

The request in the body names the collection, and not the URI. Use the same name for both.

  
| Action | Message body | What you get |
| --- | --- | --- |
| `CREATE_COLLECTION` | `CreateCollectionParam` | `RpcStatus` |
| `CREATE_INDEX` | `CreateIndexParam` | `RpcStatus` |
| `INSERT` | `InsertParam`, which `milvus:embeddings` makes | `MutationResult` |
| `UPSERT` | `UpsertParam`, which `milvus:embeddings` makes | `MutationResult`. A row with the same key is replaced |
| `SEARCH` | `SearchSimpleParam` | `SearchResponse`, with the rows in `${body.getRowRecords(0)}` |
| `QUERY` | `QueryParam`, with a condition and no vector | `QueryResults` |
| `DELETE` | `DeleteParam`, with a condition | `MutationResult` |

Set the action with the option `action`, or with the header `CamelMilvusAction`. `SEARCH`, `QUERY` and `DELETE` load the collection into the memory of Milvus first.

> **Caution**
> The header wins over the option, and it stays on the message. So it also changes the next call to Milvus in the route.

## Create a Collection

To choose the fields yourself, create the collection in a route. `SEARCH` needs an index on the vector:

**Java**

```java
from("direct:create")
    .setBody(constant(CreateCollectionParam.newBuilder()
        .withCollectionName("products")
        .addFieldType(FieldType.newBuilder().withName("id")
            .withDataType(DataType.Int64).withPrimaryKey(true).build())
        .addFieldType(FieldType.newBuilder().withName("text")
            .withDataType(DataType.VarChar).withMaxLength(5000).build())
        .addFieldType(FieldType.newBuilder().withName("vector")
            .withDataType(DataType.FloatVector).withDimension(384).build())
        .build()))
    .to("milvus:products?action=CREATE_COLLECTION")
    .setBody(constant(CreateIndexParam.newBuilder()
        .withCollectionName("products")
        .withFieldName("vector")
        .withIndexType(IndexType.AUTOINDEX)
        .withMetricType(MetricType.COSINE)
        .build()))
    .to("milvus:products?action=CREATE_INDEX");
```

**XML**

```xml
<route>
  <from uri="direct:create"/>
  <setBody>
    <groovy>
      import io.milvus.grpc.DataType
      import io.milvus.param.collection.*

      CreateCollectionParam.newBuilder()
        .withCollectionName('products')
        .addFieldType(FieldType.newBuilder().withName('id')
          .withDataType(DataType.Int64).withPrimaryKey(true).build())
        .addFieldType(FieldType.newBuilder().withName('text')
          .withDataType(DataType.VarChar).withMaxLength(5000).build())
        .addFieldType(FieldType.newBuilder().withName('vector')
          .withDataType(DataType.FloatVector).withDimension(384).build())
        .build()
    </groovy>
  </setBody>
  <to uri="milvus:products?action=CREATE_COLLECTION"/>
  <setBody>
    <groovy>
      import io.milvus.param.*
      import io.milvus.param.index.CreateIndexParam

      CreateIndexParam.newBuilder()
        .withCollectionName('products')
        .withFieldName('vector')
        .withIndexType(IndexType.AUTOINDEX)
        .withMetricType(MetricType.COSINE)
        .build()
    </groovy>
  </setBody>
  <to uri="milvus:products?action=CREATE_INDEX"/>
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
                  import io.milvus.grpc.DataType
                  import io.milvus.param.collection.*

                  CreateCollectionParam.newBuilder()
                    .withCollectionName('products')
                    .addFieldType(FieldType.newBuilder().withName('id')
                      .withDataType(DataType.Int64).withPrimaryKey(true).build())
                    .addFieldType(FieldType.newBuilder().withName('text')
                      .withDataType(DataType.VarChar).withMaxLength(5000).build())
                    .addFieldType(FieldType.newBuilder().withName('vector')
                      .withDataType(DataType.FloatVector).withDimension(384).build())
                    .build()
        - to:
            uri: milvus:products
            parameters:
              action: CREATE_COLLECTION
        - setBody:
            expression:
              groovy:
                expression: |
                  import io.milvus.param.*
                  import io.milvus.param.index.CreateIndexParam

                  CreateIndexParam.newBuilder()
                    .withCollectionName('products')
                    .withFieldName('vector')
                    .withIndexType(IndexType.AUTOINDEX)
                    .withMetricType(MetricType.COSINE)
                    .build()
        - to:
            uri: milvus:products
            parameters:
              action: CREATE_INDEX
```

## Replace a Text

In this collection you choose the key, so storing a product again replaces it. Set the key in the header `CamelMilvusKeyValue`, as a `Long` for this collection:

**Java**

```java
from("direct:storeProduct")
    .to("langchain4j-embeddings:docs")
    .setHeader("CamelMilvusAction", constant("UPSERT"))
    .setHeader("CamelMilvusCollectionName", constant("products"))
    .setHeader("CamelMilvusKeyValue", simple("${header.productId}", Long.class))
    .transformDataType("milvus:embeddings")
    .to("milvus:products");
```

**XML**

```xml
<route>
  <from uri="direct:storeProduct"/>
  <to uri="langchain4j-embeddings:docs"/>
  <setHeader name="CamelMilvusAction">
    <constant>UPSERT</constant>
  </setHeader>
  <setHeader name="CamelMilvusCollectionName">
    <constant>products</constant>
  </setHeader>
  <setHeader name="CamelMilvusKeyValue">
    <simple resultType="Long">${header.productId}</simple>
  </setHeader>
  <transformDataType toType="milvus:embeddings"/>
  <to uri="milvus:products"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:storeProduct
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - setHeader:
            name: CamelMilvusAction
            expression:
              constant:
                expression: UPSERT
        - setHeader:
            name: CamelMilvusCollectionName
            expression:
              constant:
                expression: products
        - setHeader:
            name: CamelMilvusKeyValue
            expression:
              simple:
                expression: "${header.productId}"
                resultType: Long
        - transformDataType:
            toType: milvus:embeddings
        - to:
            uri: milvus:products
```

The transformer `milvus:embeddings` reads only headers, and not the options or the URI:

  
| Header | Default | What it is |
| --- | --- | --- |
| `CamelMilvusAction` | None | `INSERT` or `UPSERT` |
| `CamelMilvusCollectionName` | `embeddings` | The collection. Without the header, the text goes to `embeddings`, whatever the URI says |
| `CamelMilvusTextFieldName` | `text` | The field for the text |
| `CamelMilvusVectorFieldName` | `vector` | The field for the vector |
| `CamelMilvusKeyName` | `id` | The field of the key |
| `CamelMilvusKeyValue` | None | The key. Leave it out when Milvus makes the keys |

## Read and Delete Rows

`QUERY` and `DELETE` take a [condition](https://milvus.io/docs/boolean.md), such as `id in [7, 8]` or `text like "Parcels%"`:

**Java**

```java
from("direct:read")
    .setBody(constant(QueryParam.newBuilder()
        .withCollectionName("products")
        .withExpr("id in [7]")
        .withOutFields(List.of("text"))
        .build()))
    .to("milvus:products?action=QUERY")
    .log("${body}");

from("direct:delete")
    .setBody(constant(DeleteParam.newBuilder()
        .withCollectionName("products")
        .withExpr("id in [7]")
        .build()))
    .to("milvus:products?action=DELETE");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:read"/>
    <setBody>
      <groovy>
        import io.milvus.param.dml.QueryParam

        QueryParam.newBuilder()
          .withCollectionName('products')
          .withExpr('id in [7]')
          .withOutFields(['text'])
          .build()
      </groovy>
    </setBody>
    <to uri="milvus:products?action=QUERY"/>
    <log message="${body}"/>
  </route>
  <route>
    <from uri="direct:delete"/>
    <setBody>
      <groovy>
        import io.milvus.param.dml.DeleteParam

        DeleteParam.newBuilder()
          .withCollectionName('products')
          .withExpr('id in [7]')
          .build()
      </groovy>
    </setBody>
    <to uri="milvus:products?action=DELETE"/>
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
              groovy:
                expression: |
                  import io.milvus.param.dml.QueryParam

                  QueryParam.newBuilder()
                    .withCollectionName('products')
                    .withExpr('id in [7]')
                    .withOutFields(['text'])
                    .build()
        - to:
            uri: milvus:products
            parameters:
              action: QUERY
        - log:
            message: "${body}"

- route:
    from:
      uri: direct:delete
      steps:
        - setBody:
            expression:
              groovy:
                expression: |
                  import io.milvus.param.dml.DeleteParam

                  DeleteParam.newBuilder()
                    .withCollectionName('products')
                    .withExpr('id in [7]')
                    .build()
        - to:
            uri: milvus:products
            parameters:
              action: DELETE
```

> **Caution**
> Do not put a text from a user into the condition as it is. It could change the condition, and delete other rows.

## Connect and Log In

Set the server and the login once, in `application.properties`. All endpoints use them:

```properties
camel.component.milvus.host = milvus.example.com
camel.component.milvus.token = {{env:MILVUS_TOKEN}}
camel.component.milvus.secure = true
```

The token is a user and a password, such as `root:secret`, or an API key of Zilliz Cloud.

### TLS

Without TLS, the token goes over the network in clear text.

 
| Your server | Set |
| --- | --- |
| Has a certificate that Java knows, such as Zilliz Cloud | `secure=true` |
| Has a certificate of your own | `serverPemPath`, the PEM file with this certificate, or with the authority that signed it |
| Also asks for a certificate of the client | `caPemPath`, `clientPemPath` and `clientKeyPath`, always all three. The key is in PKCS#8 format |
| Has another name in its certificate than in `host` | `serverName` too |

-   The options with a file switch TLS on by themselves, so you do not need `secure`
    
-   When options are missing, or do not fit together, the route does not start
    
-   The component has no option `sslContextParameters`, as the Java library of Milvus reads the files itself. For other settings, create a `MilvusServiceClient` and set it with the option `client`. Camel then ignores the other connection options
    

## When Something Goes Wrong

The message of the exception has the reason:

 
| Message | What to do |
| --- | --- |
| `can't find collection` | Create the collection first. When the name is `embeddings`, the header `CamelMilvusCollectionName` is missing |
| `index not found` | Use `CREATE_INDEX` on the field with the vector |
| `vector dimension mismatch` | The collection was made for another model. Create a new one with the right size |
| `Type mismatch for field 'id'` | The header `CamelMilvusKeyValue` has another type than the key, often a `String` in place of a `Long` |

The requests have no time limit. The option `timeout` is only for the connection.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Milvus endpoint is configured using URI syntax:

```
milvus:collection
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **collection** (producer) | **Required** The name of the collection, which identifies the endpoint. The request in the message body names the collection that the action works on, and before SEARCH, QUERY and DELETE the producer loads that collection into memory. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action to perform. The CamelMilvusAction header, when set, wins over this option.

Enum values:

-   CREATE\_COLLECTION
    
-   CREATE\_INDEX
    
-   UPSERT
    
-   INSERT
    
-   SEARCH
    
-   QUERY
    
-   DELETE
    





 |  | MilvusAction |
| **host** (producer) | The host name or IP address of the Milvus server. Not used when the client option is set. | localhost | String |
| **port** (producer) | The gRPC port of the Milvus server. Not used when the client option is set. | 19530 | int |
| **timeout** (producer) | The timeout in milliseconds for connecting to the Milvus server. The value must be greater than 0. It is not a timeout of each request: the requests have no deadline. Not used when the client option is set. | 10000 | long |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | **Autowired** The Milvus client to use, for example a MilvusServiceClient that the application creates and configures. When set, the connection options (host, port, token, timeout and the TLS options) are not used, and Camel does not close the client when the endpoint stops. |  | MilvusClient |
| **caPemPath** (security) | The path of a PEM file with the certificate authority that the client trusts for mutual TLS. Set it together with clientPemPath and clientKeyPath; for one-way TLS use serverPemPath instead. Not used when the client option is set. |  | String |
| **clientKeyPath** (security) | The path of a PEM file with the private key (PKCS#8) of the client for mutual TLS. Set it together with caPemPath and clientPemPath. Not used when the client option is set. |  | String |
| **clientPemPath** (security) | The path of a PEM file with the certificate of the client for mutual TLS. Set it together with caPemPath and clientKeyPath. Not used when the client option is set. |  | String |
| **secure** (security) | Whether to connect to the Milvus server with TLS. If not set, the connection is plaintext, and the token is sent in clear text, unless serverPemPath, or caPemPath with clientPemPath and clientKeyPath, is set. Without these options, the client trusts the certificate authorities of the JVM. Not used when the client option is set. | false | boolean |
| **serverName** (security) | The name that the client expects in the certificate of the Milvus server (the authority of the gRPC channel), when it differs from the host. Only used with serverPemPath, where the host is used if not set, or with mutual TLS. Not used when the client option is set. |  | String |
| **serverPemPath** (security) | The path of a PEM file with the certificate of the Milvus server, or of the certificate authority that signed it, that the client trusts for one-way TLS. Setting it connects with TLS. Not used when the client option is set. |  | String |
| **token** (security) | The token that the client sends to authenticate with Milvus: a user name and password joined by a colon, or an API key of Zilliz Cloud. If not set, the client sends no credentials. Not used when the client option is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.milvus.`

All 15 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **action** (producer) | 
The action to perform. The CamelMilvusAction header, when set, wins over this option.

Enum values:

-   CREATE\_COLLECTION
    
-   CREATE\_INDEX
    
-   UPSERT
    
-   INSERT
    
-   SEARCH
    
-   QUERY
    
-   DELETE
    





 |  | MilvusAction |
| **configuration** (producer) | The configuration that the endpoints start from. Each endpoint gets a copy, and its options replace the values of the copy. It also holds the MilvusClient that MilvusConfiguration.setClient() sets, which the endpoints share. |  | MilvusConfiguration |
| **host** (producer) | The host name or IP address of the Milvus server. Not used when the client option is set. | localhost | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **port** (producer) | The gRPC port of the Milvus server. Not used when the client option is set. | 19530 | int |
| **timeout** (producer) | The timeout in milliseconds for connecting to the Milvus server. The value must be greater than 0. It is not a timeout of each request: the requests have no deadline. Not used when the client option is set. | 10000 | long |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **client** (advanced) | **Autowired** The Milvus client to use, for example a MilvusServiceClient that the application creates and configures. When set, the connection options (host, port, token, timeout and the TLS options) are not used, and Camel does not close the client when the endpoint stops. |  | MilvusClient |
| **caPemPath** (security) | The path of a PEM file with the certificate authority that the client trusts for mutual TLS. Set it together with clientPemPath and clientKeyPath; for one-way TLS use serverPemPath instead. Not used when the client option is set. |  | String |
| **clientKeyPath** (security) | The path of a PEM file with the private key (PKCS#8) of the client for mutual TLS. Set it together with caPemPath and clientPemPath. Not used when the client option is set. |  | String |
| **clientPemPath** (security) | The path of a PEM file with the certificate of the client for mutual TLS. Set it together with caPemPath and clientKeyPath. Not used when the client option is set. |  | String |
| **secure** (security) | Whether to connect to the Milvus server with TLS. If not set, the connection is plaintext, and the token is sent in clear text, unless serverPemPath, or caPemPath with clientPemPath and clientKeyPath, is set. Without these options, the client trusts the certificate authorities of the JVM. Not used when the client option is set. | false | boolean |
| **serverName** (security) | The name that the client expects in the certificate of the Milvus server (the authority of the gRPC channel), when it differs from the host. Only used with serverPemPath, where the host is used if not set, or with mutual TLS. Not used when the client option is set. |  | String |
| **serverPemPath** (security) | The path of a PEM file with the certificate of the Milvus server, or of the certificate authority that signed it, that the client trusts for one-way TLS. Setting it connects with TLS. Not used when the client option is set. |  | String |
| **token** (security) | The token that the client sends to authenticate with Milvus: a user name and password joined by a colon, or an API key of Zilliz Cloud. If not set, the client sends no credentials. Not used when the client option is set. |  | String |

## Message Headers

The Milvus component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelMilvusAction** (producer) Constant: [`ACTION`](https://javadoc.io/doc/org.apache.camel/camel-milvus/latest/org/apache/camel/component/milvus/MilvusHeaders.html#ACTION) | 
The action that the producer performs. It wins over the action option. The milvus:embeddings transformer reads it too, and accepts only INSERT and UPSERT.

Enum values:

-   CREATE\_COLLECTION
    
-   CREATE\_INDEX
    
-   UPSERT
    
-   INSERT
    
-   SEARCH
    
-   QUERY
    
-   DELETE
    





 |  | String |
| **CamelMilvusOperationStatus** (producer) Constant: [`OPERATION_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-milvus/latest/org/apache/camel/component/milvus/MilvusHeaders.html#OPERATION_STATUS) | The status code of the response of Milvus. The producer sets it only after an action that succeeded, so it is always 0. When Milvus returns another code, the producer fails the exchange. |  | Integer |
| **CamelMilvusOperationStatusValue** (producer) Constant: [`OPERATION_STATUS_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-milvus/latest/org/apache/camel/component/milvus/MilvusHeaders.html#OPERATION_STATUS_VALUE) | **Deprecated** The status code of the response of Milvus as an int, the same value as the CamelMilvusOperationStatus header. Deprecation note: A duplicate of the CamelMilvusOperationStatus header, which has the same value: use CamelMilvusOperationStatus instead. |  | int |
| **CamelMilvusTextFieldName** (producer) Constant: [`TEXT_FIELD_NAME`](https://javadoc.io/doc/org.apache.camel/camel-milvus/latest/org/apache/camel/component/milvus/MilvusHeaders.html#TEXT_FIELD_NAME) | The name of the field for the text of the TextSegment, in the InsertParam or UpsertParam that the milvus:embeddings transformer builds. The default is text. |  | String |
| **CamelMilvusVectorFieldName** (producer) Constant: [`VECTOR_FIELD_NAME`](https://javadoc.io/doc/org.apache.camel/camel-milvus/latest/org/apache/camel/component/milvus/MilvusHeaders.html#VECTOR_FIELD_NAME) | The name of the field for the embedding vector, in the InsertParam or UpsertParam that the milvus:embeddings transformer builds. The default is vector. |  | String |
| **CamelMilvusCollectionName** (producer) Constant: [`COLLECTION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-milvus/latest/org/apache/camel/component/milvus/MilvusHeaders.html#COLLECTION_NAME) | The name of the collection, in the InsertParam or UpsertParam that the milvus:embeddings transformer builds. The default is embeddings: the transformer does not use the collection of the endpoint. |  | String |
| **CamelMilvusKeyName** (producer) Constant: [`KEY_NAME`](https://javadoc.io/doc/org.apache.camel/camel-milvus/latest/org/apache/camel/component/milvus/MilvusHeaders.html#KEY_NAME) | The name of the primary key field, in the InsertParam or UpsertParam that the milvus:embeddings transformer builds. The default is id. The transformer adds the key field only when the CamelMilvusKeyValue header is set. |  | String |
| **CamelMilvusKeyValue** (producer) Constant: [`KEY_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-milvus/latest/org/apache/camel/component/milvus/MilvusHeaders.html#KEY_VALUE) | The value of the primary key, in the InsertParam or UpsertParam that the milvus:embeddings transformer builds. If not set, the transformer adds no key field, as for a collection whose primary key has autoID enabled. The value is passed to Milvus as is, so its type must match the type of the key field, for example a Long for an Int64 key or a String for a VarChar key. |  | Object |

## Message Body

The message body at each side of the Milvus component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo` | 
The request of the Milvus SDK for the action in the action option or the CamelMilvusAction header: a CreateCollectionParam, CreateIndexParam, InsertParam, UpsertParam, SearchSimpleParam, QueryParam or DeleteParam. Another body fails, a vector as a List too: the milvus:embeddings data type transformer builds the InsertParam or UpsertParam from the output of langchain4j-embeddings.

-   With `action=CREATE_COLLECTION`: `pojo` (`io.milvus.param.collection.CreateCollectionParam`)
    
-   With `action=CREATE_INDEX`: `pojo` (`io.milvus.param.index.CreateIndexParam`)
    
-   With `action=UPSERT`: `pojo` (`io.milvus.param.dml.UpsertParam`)
    
-   With `action=INSERT`: `pojo` (`io.milvus.param.dml.InsertParam`)
    
-   With `action=SEARCH`: `pojo` (`io.milvus.param.highlevel.dml.SearchSimpleParam`)
    
-   With `action=QUERY`: `pojo` (`io.milvus.param.dml.QueryParam`)
    
-   With `action=DELETE`: `pojo` (`io.milvus.param.dml.DeleteParam`)
    





 |
| **Producer output** | `pojo` | 

The result of the Milvus SDK for the action: an RpcStatus for CREATE\_COLLECTION and CREATE\_INDEX, a MutationResult for INSERT, UPSERT and DELETE, a SearchResponse for SEARCH and a QueryResults for QUERY.

-   With `action=CREATE_COLLECTION`: `pojo` (`io.milvus.param.RpcStatus`)
    
-   With `action=CREATE_INDEX`: `pojo` (`io.milvus.param.RpcStatus`)
    
-   With `action=UPSERT`: `pojo` (`io.milvus.grpc.MutationResult`)
    
-   With `action=INSERT`: `pojo` (`io.milvus.grpc.MutationResult`)
    
-   With `action=SEARCH`: `pojo` (`io.milvus.param.highlevel.dml.response.SearchResponse`)
    
-   With `action=QUERY`: `pojo` (`io.milvus.grpc.QueryResults`)
    
-   With `action=DELETE`: `pojo` (`io.milvus.grpc.MutationResult`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).