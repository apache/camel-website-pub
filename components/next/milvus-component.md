# Milvus

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Milvus Component provides support for interacting with the [Milvus Vector Database](https://milvus.io/).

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

## URI format

```
milvus:collection[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (14) | [Component Options](#_generated_component) (15) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

Where **collection** represents a named set of points (vectors with a payload) defined in your database.

The request in the message body names the collection that the action works on. Before `SEARCH`, `QUERY` and `DELETE`, the producer loads the collection of the request into memory, and fails when Milvus cannot load it.

The `action` option of the endpoint, or the `CamelMilvusAction` header, selects the action, such as `milvus:myCollection?action=SEARCH`. The header, when set, wins over the option, so one endpoint can also run several actions. Without either, the producer fails.

## TLS

By default, the component connects to Milvus over plaintext gRPC, and the `token` is sent in clear text. The following options of the endpoint (or of the component configuration) connect with TLS:

 
| Options | Connection |
| --- | --- |
| `secure=true` | TLS, trusting the certificate authorities of the JVM, such as a Zilliz Cloud endpoint. |
| `serverPemPath` | One-way TLS, trusting the server certificate (or the certificate authority that signed it) in the PEM file. `serverName` sets the name expected in the certificate when it differs from `host`. |
| `caPemPath`, `clientPemPath` and `clientKeyPath` | Mutual TLS: the client trusts the certificate authority in `caPemPath`, and presents the certificate in `clientPemPath` with its private key (PKCS#8) in `clientKeyPath`. The three options must be set together. `serverName` sets the name expected in the server certificate when it differs from `host`. |

The file options connect with TLS also when `secure` is not set. The component fails at startup when only some of `caPemPath`, `clientPemPath` and `clientKeyPath` are set, when `serverPemPath` is set together with them, or when `serverName` is set without them or `serverPemPath`.

```java
from("direct:search")
    .to("milvus:myCollection?action=SEARCH&host=milvus.example.com&secure=true"
        + "&serverPemPath=/etc/milvus/certs/server.pem&token=RAW({{milvus.token}})");
```

The Milvus SDK reads the certificates and the key from files and builds its own SSL context, so the component does not support `sslContextParameters`. For other TLS settings, create a `MilvusServiceClient` with your own `ConnectParam` and set it with the `client` option (a single `MilvusClient` bean in the registry is used automatically): the connection and TLS options are then not used.

## Examples

### Collection Examples

In the route below, we use the milvus component to create a collection named _test_ with the given parameters:

**Java**

```java
FieldType fieldType1 = FieldType.newBuilder()
                .withName("userID")
                .withDescription("user identification")
                .withDataType(DataType.Int64)
                .withPrimaryKey(true)
                .withAutoID(true)
                .build();

FieldType fieldType2 = FieldType.newBuilder()
                .withName("userFace")
                .withDescription("face embedding")
                .withDataType(DataType.FloatVector)
                .withDimension(64)
                .build();

FieldType fieldType3 = FieldType.newBuilder()
                .withName("userAge")
                .withDescription("user age")
                .withDataType(DataType.Int8)
                .build();

from("direct:in")
    .setHeader(Milvus.Headers.ACTION)
        .constant(MilvusAction.CREATE_COLLECTION)
    .setBody()
        .constant(
                CreateCollectionParam.newBuilder()
                    .withCollectionName("test")
                    .withDescription("customer info")
                    .withShardsNum(2)
                    .withEnableDynamicField(false)
                    .addFieldType(fieldType1)
                    .addFieldType(fieldType2)
                    .addFieldType(fieldType3)
                    .build())
    .to("milvus:test");
```

### Points Examples

#### Insert

In the route below we use the milvus component to perform insert on points in the collection named _test_:

**Java**

```java
private List<List<Float>> generateFloatVectors(int count) {
        Random ran = new Random();
        List<List<Float>> vectors = new ArrayList<>();
        for (int n = 0; n < count; ++n) {
            List<Float> vector = new ArrayList<>();
            for (int i = 0; i < 64; ++i) {
                vector.add(ran.nextFloat());
            }
            vectors.add(vector);
        }

        return vectors;
}


Random ran = new Random();
List<Integer> ages = new ArrayList<>();
for (long i = 0L; i < 2; ++i) {
    ages.add(ran.nextInt(99));
}
List<InsertParam.Field> fields = new ArrayList<>();
fields.add(new InsertParam.Field("userAge", ages));
fields.add(new InsertParam.Field("userFace", generateFloatVectors(2)));

from("direct:in")
    .setHeader(Milvus.Headers.ACTION)
        .constant(MilvusAction.INSERT)
    .setBody()
        .constant(
            InsertParam.newBuilder()
                .withCollectionName("test")
                .withFields(fields)
                .build())
    .to("milvus:test");
```

### Search

In the route below, we use the milvus component to retrieve information by query from the collection named _test_:

**Java**

```java
private List<Float> generateFloatVector() {
        Random ran = new Random();
        List<Float> vector = new ArrayList<>();
        for (int i = 0; i < 64; ++i) {
            vector.add(ran.nextFloat());
        }
        return vector;
}

from("direct:in")
    .setHeader(Milvus.Headers.ACTION)
        .constant(MilvusAction.SEARCH)
    .setBody()
        .constant(SearchSimpleParam.newBuilder()
                .withCollectionName("test")
                .withVectors(generateFloatVector())
                .withFilter("userAge>0")
                .withLimit(100L)
                .withOffset(0L)
                .withOutputFields(Lists.newArrayList("userAge"))
                .withConsistencyLevel(ConsistencyLevelEnum.STRONG)
                .build())
    .to("milvus:myCollection");
```

### Relation with Langchain4j-Embeddings component

The Milvus component provides a datatype transformer, from langchain4j-embeddings to an insert/upsert object compatible with Milvus.

As an example, you could think about these routes:

**Java**

```java
    protected RoutesBuilder createRouteBuilder() {
        return new RouteBuilder() {
            public void configure() {
                from("direct:in")
                        .to("langchain4j-embeddings:test")
                        .setHeader(Milvus.Headers.ACTION).constant(MilvusAction.INSERT)
                        .setHeader(Milvus.Headers.KEY_NAME).constant("userID")
                        .setHeader(Milvus.Headers.KEY_VALUE).constant(Long.valueOf("3"))
                        .transformDataType(new org.apache.camel.spi.DataType("milvus:embeddings"))
                        .to(MILVUS_URI);

                from("direct:up")
                        .to("langchain4j-embeddings:test")
                        .setHeader(Milvus.Headers.ACTION).constant(MilvusAction.UPSERT)
                        .setHeader(Milvus.Headers.KEY_NAME).constant("userID")
                        .setHeader(Milvus.Headers.KEY_VALUE).constant(Long.valueOf("3"))
                        .transformDataType(new org.apache.camel.spi.DataType("milvus:embeddings"))
                        .to(MILVUS_URI);
            }
        };
    }
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - to:
            uri: langchain4j-embeddings:test
        - setHeader:
            name: CamelMilvusAction
            expression:
              constant:
                expression: INSERT
        - setHeader:
            name: CamelMilvusKeyName
            expression:
              constant:
                expression: userID
        - setHeader:
            name: CamelMilvusKeyValue
            expression:
              constant:
                expression: "3"
                resultType: java.lang.Long
        - transformDataType:
            toType: milvus:embeddings
        - to:
            uri: milvus:embeddings
- route:
    from:
      uri: direct:up
      steps:
        - to:
            uri: langchain4j-embeddings:test
        - setHeader:
            name: CamelMilvusAction
            expression:
              constant:
                expression: UPSERT
        - setHeader:
            name: CamelMilvusKeyName
            expression:
              constant:
                expression: userID
        - setHeader:
            name: CamelMilvusKeyValue
            expression:
              constant:
                expression: "3"
                resultType: java.lang.Long
        - transformDataType:
            toType: milvus:embeddings
        - to:
            uri: milvus:embeddings
```

It’s important to note that Milvus SDK doesn’t support upsert for autoID fields. This means if you set a field as key, and you set the autoID to true, the upsert won’t be possible.

That’s the reason why, in the example, we are setting the userID as keyName with a keyValue of 3. This is particularly important when you design your Milvus database.

The transformer only supports insert/upsert objects, so the only operation you can set via header are INSERT and UPSERT, otherwise the transformer will fail with an error log. The transformer runs before the endpoint, so it reads the `CamelMilvusAction` header only, not the `action` option of the endpoint.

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