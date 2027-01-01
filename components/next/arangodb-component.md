# ArangoDb

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The ArangoDb component is client for ArangoDb that uses the [arango java driver](https://github.com/arangodb/arangodb-java-driver) to perform queries on collections and graphs in the ArangoDb database.

-   **Category**: Database
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/arangodb.md), [Quarkus](../../camel-quarkus/next/reference/extensions/arangodb.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`user`](#_endpoint_query_option_user)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run arangodb` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-arangodb</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-arangodb-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-arangodb</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-arangodb` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
arangodb:database[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (13) | [Component Options](#_generated_component) (14) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

The `operation` option must be set, on the endpoint or on the component configuration: there is no default operation, and a route that sends to an arangodb endpoint without it fails to start.

## Examples

### Producer Examples

#### Save document on a collection

**Java**

```java
from("direct:insert")
    .to("arangodb:testDb?documentCollection=collection&operation=SAVE_DOCUMENT");
```

**XML**

```xml
<route>
  <from uri="direct:insert"/>
  <to uri="arangodb:testDb?documentCollection=collection&amp;operation=SAVE_DOCUMENT"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:insert
      steps:
        - to:
            uri: arangodb:testDb
            parameters:
              documentCollection: collection
              operation: SAVE_DOCUMENT
```

And you can set as body a BaseDocument class

```
BaseDocument myObject = new BaseDocument();
myObject.addAttribute("a", "Foo");
myObject.addAttribute("b", 42);
```

A `Collection` body, such as a `List` of documents, saves each of them as a document, with or without the `CamelArangoDbMultiInsert` header, and the body after the operation is a `MultiDocumentEntity`.

#### Query a collection

**Java**

```java
from("direct:query")
    .to("arangodb:testDb?operation=AQL_QUERY");
```

**XML**

```xml
<route>
  <from uri="direct:query"/>
  <to uri="arangodb:testDb?operation=AQL_QUERY"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:query
      steps:
        - to:
            uri: arangodb:testDb
            parameters:
              operation: AQL_QUERY
```

And you can invoke an AQL Query in this way

_Java-only: ProducerTemplate with AQL query parameters and string concatenation_

```java
String query = "FOR t IN " + COLLECTION_NAME + " FILTER t.value == @value";
Map<String, Object> bindVars = new MapBuilder().put("value", "hello")
        .get();

Exchange result = template.request("direct:query", exchange -> {
    exchange.getMessage().setHeader(AQL_QUERY, query);
    exchange.getMessage().setHeader(AQL_QUERY_BIND_PARAMETERS, bindVars);
});
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The ArangoDb endpoint is configured using URI syntax:

```
arangodb:database
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **database** (producer) | **Required** The name of the ArangoDB database that the producer works on. The producer does not create the database. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **documentCollection** (producer) | The name of the document collection for the operations SAVE\_DOCUMENT, FIND\_DOCUMENT\_BY\_KEY, UPDATE\_DOCUMENT and DELETE\_DOCUMENT. The producer does not create the collection. |  | String |
| **edgeCollection** (producer) | The name of the edge collection of the graph for the operations SAVE\_EDGE, FIND\_EDGE\_BY\_KEY, UPDATE\_EDGE and DELETE\_EDGE. The graph option must be set as well. |  | String |
| **graph** (producer) | The name of the named graph for the vertex and edge operations, such as SAVE\_VERTEX and SAVE\_EDGE. Use it with vertexCollection for the vertex operations, and with edgeCollection for the edge operations. |  | String |
| **host** (producer) | The host name or IP address of the ArangoDB server. Must be set together with port, unless the arangoDB option sets a client, in which case it is not used. |  | String |
| **operation** (producer) | 
The operation that the producer performs. Required: the producer fails to start without it, and no header replaces it. AQL\_QUERY needs only the database, not a collection or a graph.

Enum values:

-   SAVE\_DOCUMENT
    
-   FIND\_DOCUMENT\_BY\_KEY
    
-   UPDATE\_DOCUMENT
    
-   DELETE\_DOCUMENT
    
-   AQL\_QUERY
    
-   SAVE\_VERTEX
    
-   FIND\_VERTEX\_BY\_KEY
    
-   UPDATE\_VERTEX
    
-   DELETE\_VERTEX
    
-   SAVE\_EDGE
    
-   FIND\_EDGE\_BY\_KEY
    
-   UPDATE\_EDGE
    
-   DELETE\_EDGE
    





 |  | ArangoDbOperation |
| **port** (producer) | The port of the ArangoDB server, for example 8529, the default port of ArangoDB. Must be set together with host, unless the arangoDB option sets a client, in which case it is not used. |  | int |
| **vertexCollection** (producer) | The name of the vertex collection of the graph for the operations SAVE\_VERTEX, FIND\_VERTEX\_BY\_KEY, UPDATE\_VERTEX and DELETE\_VERTEX. The graph option must be set as well. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **arangoDB** (advanced) | To use a custom com.arangodb.ArangoDB client. When it is set, or set on the component, the host, port, user, password and vertx options are not used, and the endpoint does not shut the client down. |  | ArangoDB |
| **vertx** (advanced) | To use a custom io.vertx.core.Vertx instance for the HTTP connections of the ArangoDB client that the endpoint creates. If not set, the ArangoDB driver creates its own Vert.x instance. Not used when the arangoDB option sets a client. |  | Vertx |
| **password** (security) | The password of the user that the ArangoDB client logs in with. Only used when user is set as well. Not used when the arangoDB option sets a client. |  | String |
| **user** (security) | The name of the user that the ArangoDB client logs in with. Only used when password is set as well. If either is not set, the ArangoDB driver logs in as the user root with no password. Not used when the arangoDB option sets a client. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.arangodb.`

All 14 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The shared configuration of the endpoints. Each endpoint starts from a copy of it, and the options of the endpoint URI replace its values. |  | ArangoDbConfiguration |
| **documentCollection** (producer) | The name of the document collection for the operations SAVE\_DOCUMENT, FIND\_DOCUMENT\_BY\_KEY, UPDATE\_DOCUMENT and DELETE\_DOCUMENT. The producer does not create the collection. |  | String |
| **edgeCollection** (producer) | The name of the edge collection of the graph for the operations SAVE\_EDGE, FIND\_EDGE\_BY\_KEY, UPDATE\_EDGE and DELETE\_EDGE. The graph option must be set as well. |  | String |
| **graph** (producer) | The name of the named graph for the vertex and edge operations, such as SAVE\_VERTEX and SAVE\_EDGE. Use it with vertexCollection for the vertex operations, and with edgeCollection for the edge operations. |  | String |
| **host** (producer) | The host name or IP address of the ArangoDB server. Must be set together with port, unless the arangoDB option sets a client, in which case it is not used. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. Required: the producer fails to start without it, and no header replaces it. AQL\_QUERY needs only the database, not a collection or a graph.

Enum values:

-   SAVE\_DOCUMENT
    
-   FIND\_DOCUMENT\_BY\_KEY
    
-   UPDATE\_DOCUMENT
    
-   DELETE\_DOCUMENT
    
-   AQL\_QUERY
    
-   SAVE\_VERTEX
    
-   FIND\_VERTEX\_BY\_KEY
    
-   UPDATE\_VERTEX
    
-   DELETE\_VERTEX
    
-   SAVE\_EDGE
    
-   FIND\_EDGE\_BY\_KEY
    
-   UPDATE\_EDGE
    
-   DELETE\_EDGE
    





 |  | ArangoDbOperation |
| **port** (producer) | The port of the ArangoDB server, for example 8529, the default port of ArangoDB. Must be set together with host, unless the arangoDB option sets a client, in which case it is not used. |  | int |
| **vertexCollection** (producer) | The name of the vertex collection of the graph for the operations SAVE\_VERTEX, FIND\_VERTEX\_BY\_KEY, UPDATE\_VERTEX and DELETE\_VERTEX. The graph option must be set as well. |  | String |
| **arangoDB** (advanced) | **Autowired** To use a custom com.arangodb.ArangoDB client for all the endpoints of the component. When it is set or autowired, the host, port, user, password and vertx options are not used, and the endpoints do not shut the client down. |  | ArangoDB |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **vertx** (advanced) | **Autowired** To use a custom io.vertx.core.Vertx instance for the HTTP connections of the ArangoDB clients that the endpoints create. If not set, the ArangoDB driver creates its own Vert.x instance. Not used when the arangoDB option sets a client. |  | Vertx |
| **password** (security) | The password of the user that the ArangoDB client logs in with. Only used when user is set as well. Not used when the arangoDB option sets a client. |  | String |
| **user** (security) | The name of the user that the ArangoDB client logs in with. Only used when password is set as well. If either is not set, the ArangoDB driver logs in as the user root with no password. Not used when the arangoDB option sets a client. |  | String |

## Message Headers

The ArangoDb component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelArangoDbMultiUpdate** (producer) Constant: [`MULTI_UPDATE`](https://javadoc.io/doc/org.apache.camel/camel-arangodb/latest/org/apache/camel/component/arangodb/ArangoDbConstants.html#MULTI_UPDATE) | Whether UPDATE\_DOCUMENT updates several documents. If true, the body must be a Collection of documents that each have their \_key, and the CamelArangoDbKey header is not used. | false | Boolean |
| **CamelArangoDbMultiInsert** (producer) Constant: [`MULTI_INSERT`](https://javadoc.io/doc/org.apache.camel/camel-arangodb/latest/org/apache/camel/component/arangodb/ArangoDbConstants.html#MULTI_INSERT) | Whether SAVE\_DOCUMENT saves several documents. If true, the body must be a Collection of documents. A Collection body is saved as several documents even when this header is not set. | false | Boolean |
| **CamelArangoDbMultiDelete** (producer) Constant: [`MULTI_DELETE`](https://javadoc.io/doc/org.apache.camel/camel-arangodb/latest/org/apache/camel/component/arangodb/ArangoDbConstants.html#MULTI_DELETE) | Whether DELETE\_DOCUMENT deletes several documents. If true, the body must be a Collection of the keys of the documents. If false, the body is the key of one document. | false | Boolean |
| **CamelArangoDbKey** (producer) Constant: [`ARANGO_KEY`](https://javadoc.io/doc/org.apache.camel/camel-arangodb/latest/org/apache/camel/component/arangodb/ArangoDbConstants.html#ARANGO_KEY) | The key, as a String, of the document, vertex or edge that UPDATE\_DOCUMENT, UPDATE\_VERTEX and UPDATE\_EDGE update. The find and delete operations take the key from the body instead. |  | String |
| **CamelArangoDbResultClassType** (producer) Constant: [`RESULT_CLASS_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-arangodb/latest/org/apache/camel/component/arangodb/ArangoDbConstants.html#RESULT_CLASS_TYPE) | The java.lang.Class that FIND\_DOCUMENT\_BY\_KEY, FIND\_VERTEX\_BY\_KEY, FIND\_EDGE\_BY\_KEY and AQL\_QUERY convert each result to. A class name as text is not accepted. If not set, BaseEdgeDocument is used for FIND\_EDGE\_BY\_KEY and BaseDocument for the other operations. | BaseDocument.class or BaseEdgeDocument.class | Class |
| **CamelArangoDbAqlQuery** (producer) Constant: [`AQL_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-arangodb/latest/org/apache/camel/component/arangodb/ArangoDbConstants.html#AQL_QUERY) | The AQL query that AQL\_QUERY runs. If not set, the body is the query. |  | String |
| **CamelArangoDbAqlParameters** (producer) Constant: [`AQL_QUERY_BIND_PARAMETERS`](https://javadoc.io/doc/org.apache.camel/camel-arangodb/latest/org/apache/camel/component/arangodb/ArangoDbConstants.html#AQL_QUERY_BIND_PARAMETERS) | The bind parameters of the AQL query of AQL\_QUERY, as a Map from the name of each bind parameter to its value, for example foo for @foo in the query. |  | Map |
| **CamelArangoDbAqlOptions** (advanced) Constant: [`AQL_QUERY_OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-arangodb/latest/org/apache/camel/component/arangodb/ArangoDbConstants.html#AQL_QUERY_OPTIONS) | The com.arangodb.model.AqlQueryOptions of the AQL query of AQL\_QUERY, such as its batch size. If not set, the query runs with the default options. |  | AqlQueryOptions |

## Message Body

The message body at each side of the ArangoDb component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `map`, `pojo` or `list` | 
By the operation: the document to save or update as a Map or a POJO (a Collection of them saves several, with or without the CamelArangoDbMultiInsert header, and a List of them with the CamelArangoDbMultiUpdate header updates several), the key as text to find or delete (a List of keys with CamelArangoDbMultiDelete), and the AQL query as text unless the CamelArangoDbAqlQuery header has it. JSON text, bytes or a stream is not a document: unmarshal it to a Map first. The key of an update is the CamelArangoDbKey header.

-   With `operation=FIND_DOCUMENT_BY_KEY`: `text`
    
-   With `operation=DELETE_DOCUMENT`: `text` or `list`
    
-   With `operation=AQL_QUERY`: `text`
    
-   With `operation=SAVE_VERTEX`: `map` or `pojo`
    
-   With `operation=UPDATE_VERTEX`: `map` or `pojo`
    
-   With `operation=FIND_VERTEX_BY_KEY`: `text`
    
-   With `operation=DELETE_VERTEX`: `text`
    
-   With `operation=SAVE_EDGE`: `map` or `pojo`
    
-   With `operation=UPDATE_EDGE`: `map` or `pojo`
    
-   With `operation=FIND_EDGE_BY_KEY`: `text`
    
-   With `operation=DELETE_EDGE`: `text`
    





 |
| **Producer output** | `unknown` | 

By the operation, which must be set (the producer fails to start without it): the result entity of the ArangoDB driver (DocumentCreateEntity, DocumentUpdateEntity, DocumentDeleteEntity, or a MultiDocumentEntity for the multi headers and a Collection saved) for the document writes; the document found as a BaseDocument (or BaseEdgeDocument), or of the class in the CamelArangoDbResultClassType header, or null when there is none; a List of the AQL results, empty for a query that returns nothing; and true for a delete of a vertex or edge.

-   With `operation=SAVE_DOCUMENT`: `pojo`
    
-   With `operation=FIND_DOCUMENT_BY_KEY`: `pojo` or `null`
    
-   With `operation=UPDATE_DOCUMENT`: `pojo`
    
-   With `operation=DELETE_DOCUMENT`: `pojo`
    
-   With `operation=AQL_QUERY`: `list`
    
-   With `operation=SAVE_VERTEX`: `pojo` (`com.arangodb.entity.VertexEntity`)
    
-   With `operation=FIND_VERTEX_BY_KEY`: `pojo` or `null`
    
-   With `operation=UPDATE_VERTEX`: `pojo` (`com.arangodb.entity.VertexUpdateEntity`)
    
-   With `operation=DELETE_VERTEX`: `value` (`java.lang.Boolean`)
    
-   With `operation=SAVE_EDGE`: `pojo` (`com.arangodb.entity.EdgeEntity`)
    
-   With `operation=FIND_EDGE_BY_KEY`: `pojo` or `null`
    
-   With `operation=UPDATE_EDGE`: `pojo` (`com.arangodb.entity.EdgeUpdateEntity`)
    
-   With `operation=DELETE_EDGE`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).