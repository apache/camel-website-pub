# Solr

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Solr component allows you to interface with an [Apache Solr](https://solr.apache.org/) server.

-   **Category**: Search
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.8
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/solr.md), [Quarkus](../../camel-quarkus/next/reference/extensions/solr.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run solr` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-solr</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-solr-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-solr</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-solr` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
solr:host[:port][/basePath][?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (20) | [Component Options](#_generated_component) (13) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

The `host` is the host name of the Solr server, or `default` to use the `host` option of the component. Without a port, the `port` option of the component is used (8983 by default). The URI can also be written as `solr://host:port/...`, as in the examples below.

The path after the port is read in one of these forms:

-   No path, or `/solr`: the client uses the base path `/solr`.
    
-   `/solr/<collection>` or `/solr/<collection>/<requestHandler>`: the base path stays `/solr`, and the path sets the `collection` and `requestHandler` options. For example, `solr:localhost:8983/solr/products/update/json` sends the requests to the collection `products` with the request handler `/update/json`.
    
-   Any other path is the base path of the Solr server, for example `solr:localhost:8983/search`. Set the collection and the request handler with the options of the same name.
    

## Usage

### Message Operations

The following Solr operations are currently supported. Set the operation with the `CamelSolrOperation` header, or with the `operation` option of the endpoint (the header wins). Some operations also require the message body to be set. When neither is set, the body decides: a Map, a file or a collection inserts, a collection of Strings deletes by id, and the `CamelSolrQueryString` header searches. A body that is a request of SolrJ, such as a `SolrQuery` or an `UpdateRequest`, runs its own operation.

-   `INSERT`
    
-   `DELETE`
    
-   `SEARCH`
    
-   `PING`
    

  
| Operation | Message body | Description |
| --- | --- | --- |
| `INSERT` | n/a | inserts/updates a document using message headers (solr fields must be prefixed with "CamelSolrField."), or with no such headers, sends only the solr parameters (such as a commit) |
| `INSERT` | File | inserts/updates a document or documents using the given File (using ContentStreamUpdateRequest) |
| `INSERT` | SolrInputDocument or Collection<SolrInputDocument> | inserts/updates a document or documents based on the given (collection of) SolrInputDocument |
| `INSERT` | bean or Collection<bean> | inserts/updates a document or documents based on values in an [annotated bean](http://wiki.apache.org/solr/Solrj#Directly_adding_POJOs_to_Solr) |
| `INSERT` | Map or Collection<Map> | inserts/updates a document or documents with the fields of the Map |
| `INSERT` | String | inserts/updates the documents of the given JSON or XML text: a JSON array of documents, or XML documents (an `<add>` element is added when the text does not start with one) |
| `DELETE` | String or Collection<String> | delete a record by ID (or collection of ids), or by a query (or a collection of queries) when the header `CamelSolrDeleteByQuery` or the option `deleteByQuery` is true (false by default) |
| `DELETE` | n/a | sends only the solr parameters (such as a commit) |
| `PING` | n/a | Checks the health of the solr node with a `HealthCheckRequest` (the `/admin/info/health` handler); the collection is not used. A body that is a `SolrPing`, deprecated in SolrJ 10.1, is still sent as it is |
| `SEARCH` | SolrQuery | Performs a search request to the solr instance |
| `SEARCH` | QueryRequest | Performs a search request to the solr instance |
| `SEARCH` | String | Performs a search request with the body as the query |
| `SEARCH` | n/a | Performs a search request with the query of the `CamelSolrQueryString` header (or the `CamelSolrParam.q` header) |

When the message has no body and the headers do not give what the operation needs (the `CamelSolrField.` headers or solr parameters for `INSERT`, solr parameters for `DELETE`, the `CamelSolrQueryString` header for `SEARCH`), the operation fails with an `InvalidPayloadException`. An `INSERT` of a body that is not a document (such as plain text, a byte array or a bean without `@Field` annotations) fails with the same exception, also when the request has solr parameters (such as the commit the `autoCommit` option adds).

A field of a `Map` body or a `CamelSolrField.` header with a null value is left out of the document.

After each operation the message body is the response of Solr as a Map (a `SimpleOrderedMap`) with the `responseHeader`, and for a search the documents under `response` as a `SolrDocumentList`. Convert it to a `QueryResponse` to read it with SolrJ.

### JSON data type transformer

The `solr:application-json` data type transformer converts Solr search results to JSON strings. It accepts:

-   A `SolrDocument` body: serializes its fields as a JSON object.
    
-   A `SolrDocumentList` body: serializes it as a JSON object with the `numFound`, `start`, `maxScore` (when set) and `numFoundExact` (when set) metadata and the documents under `docs`, the shape that SolrJ writes.
    
-   A `QueryResponse` body: serializes the `SolrDocumentList` of its results, without the response header, facets, highlighting, grouped results, the next cursor mark or other parts of the response. A `QueryResponse` without results passes through unchanged.
    
-   The body that the producer returns after a `SEARCH`: a `NamedList` (a `SimpleOrderedMap`) with the `responseHeader` and the documents under `response` as a `SolrDocumentList`. The transformer serializes that document list as it does for a `QueryResponse`. A `NamedList` without a `response` document list (the response of a `PING`, an `INSERT` or a `DELETE`) passes through unchanged.
    
-   A `Collection` (such as a `List`) of `SolrDocument`: serializes each document and wraps them in a JSON array. An empty collection gives `[]`.
    
-   A `null`, `String` or `byte[]` body, a collection with an element that is not a `SolrDocument`, or any other body (such as the `SolrInputDocument` of an `INSERT`): passes through unchanged, and the transformer does not set a `Content-Type` header.
    

Field values are converted recursively: strings, numbers and booleans as they are, `Date` and `java.time` values (such as `Instant`) as ISO-8601 strings, `byte[]` values as Base64 strings, nested `SolrDocument`, `NamedList` and `Map` values as JSON objects, and collections and arrays as JSON arrays. Any other value is written as its string representation.

Anonymous child documents of a `SolrDocument` (from `fl=*,[child]` on a schema without `_nest_path_`) are written under `_childDocuments_`, the key that Solr’s JSON response writer uses. `maxScore` is only present when the query asks for the score (for example `fl=*,score`).

The transformer sets the `Content-Type` header to `application/json` when it converts a body.

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - setHeader:
            name: CamelSolrOperation
            expression:
              constant:
                expression: SEARCH
        - to:
            uri: solr://localhost:8983/solr/mycollection
        - transformDataType:
            toType: solr:application-json
        - log:
            message: "JSON result: ${body}"
```

For example, the search `id:1234` with `fl=*,score` produces:

```json
{"numFound":1,"start":0,"maxScore":1.0,"numFoundExact":true,"docs":[{"id":"1234","title":"Apache Camel in Action","price":39.95,"inStock":true,"categories":["integration","java"],"created":"2026-01-15T10:30:00Z"}]}
```

### Connecting with HTTPS

The client that Camel creates connects to Solr with plain HTTP unless the `enableSSL` option is enabled. Set `enableSSL=true` to connect with HTTPS, and configure the TLS of the client with the `sslContextParameters` option, or with the `certificatePath` option to trust the X.509 certificate of a certificate authority. Without either, the default trust store of the JVM is used.

When the `certificatePath` or `sslContextParameters` option (of the endpoint or the component) is set, but `enableSSL` is not enabled, the endpoint fails at startup, as the options would not be used. The global SSL context parameters (`useGlobalSslContextParameters=true`) only log a WARN in that case.

The `certificatePath` option loads the certificate from the classpath by default, or with the `classpath:`, `file:` or `https:` prefix. An `http:` URL is refused, as the certificate would be loaded over plain HTTP.

These options do not apply to a client that is set with the `solrClient` option.

```java
from("direct:search")
    .to("solr:solr.example.com:8983?enableSSL=true&certificatePath=file:/etc/solr/ca.crt&operation=SEARCH");
```

### HTTP basic authentication

The client that Camel creates sends the `username` and `password` options (of the endpoint, or else of the component) as the credentials of HTTP basic authentication. Set both options: when only one of them is set, the endpoint fails at startup, as the client would send no credentials. These options do not apply to a client that is set with the `solrClient` option.

## Example

Below is a simple `INSERT`, `DELETE` and `SEARCH` example

**Java**

```java
from("direct:insert")
    .setHeader("CamelSolrOperation", constant("INSERT"))
    .setHeader("CamelSolrField.id", body())
    .to("solr://localhost:8983/solr/mycollection");

from("direct:delete")
    .setHeader("CamelSolrOperation", constant("DELETE"))
    .to("solr://localhost:8983/solr/mycollection");

from("direct:search")
    .setHeader("CamelSolrOperation", constant("SEARCH"))
    .to("solr://localhost:8983/solr/mycollection");
```

**XML**

```xml
<routes>
  <route>
      <from uri="direct:insert"/>
      <setHeader name="CamelSolrOperation">
          <constant>INSERT</constant>
      </setHeader>
      <setHeader name="CamelSolrField.id">
          <simple>${body}</simple>
      </setHeader>
      <to uri="solr://localhost:8983/solr/mycollection"/>
  </route>
  <route>
      <from uri="direct:delete"/>
      <setHeader name="CamelSolrOperation">
          <constant>DELETE</constant>
      </setHeader>
      <to uri="solr://localhost:8983/solr/mycollection"/>
  </route>
  <route>
      <from uri="direct:search"/>
      <setHeader name="CamelSolrOperation">
          <constant>SEARCH</constant>
      </setHeader>
      <to uri="solr://localhost:8983/solr/mycollection"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:insert
      steps:
        - setHeader:
            name: CamelSolrOperation
            expression:
              constant:
                expression: INSERT
        - setHeader:
            name: CamelSolrField.id
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: solr://localhost:8983/solr/mycollection
- route:
    from:
      uri: direct:delete
      steps:
        - setHeader:
            name: CamelSolrOperation
            expression:
              constant:
                expression: DELETE
        - to:
            uri: solr://localhost:8983/solr/mycollection
- route:
    from:
      uri: direct:search
      steps:
        - setHeader:
            name: CamelSolrOperation
            expression:
              constant:
                expression: SEARCH
        - to:
            uri: solr://localhost:8983/solr/mycollection
```

A client would simply need to pass a body message to the insert or delete routes, with the `CamelSolrParam.commit` header to commit the change.

_Java-only: sending messages to Solr routes using ProducerTemplate_

```java
template.sendBodyAndHeader("direct:insert", "1234", "CamelSolrParam.commit", true);
template.sendBodyAndHeader("direct:delete", "1234", "CamelSolrParam.commit", true);
template.sendBody("direct:search", "id:1234");
```

For more information:

[Apache Solr Reference Guide](https://solr.apache.org/guide/solr/latest/)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Solr endpoint is configured using URI syntax:

```
solr:host:port/basePath
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (producer) | **Required** The host name of the Solr server. Set it to default to use the host option of the component, or localhost when that is not set. |  | String |
| **port** (producer) | The port of the Solr server. If not set, the port option of the component is used, or 8983 when that is not set. | 8983 | int |
| **basePath** (producer) | The base path of the Solr server. A path that starts with /solr/ sets the collection and the request handler instead: in /solr/products/update, products is the collection and /update the request handler. | /solr | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **async** (producer) | Whether the producer sends the requests asynchronously. This needs a client that extends HttpSolrClient, such as the HttpJdkSolrClient that Camel creates; with another client the producer sends the requests synchronously. | true | boolean |
| **autoCommit** (producer) | Whether the producer adds the commit=true parameter to each request, so that Solr commits an insert or a delete at once. | false | boolean |
| **collection** (producer) | The name of the collection that the requests go to. The CamelSolrCollection header replaces this option. If not set, the defaultCollection option of the component is used, or the default collection of the solrClient. |  | String |
| **connectionTimeout** (producer) | The time in milliseconds that the client that Camel creates waits to connect to Solr. If not set, the connectionTimeout option of the component is used. | 60000 | Long |
| **deleteByQuery** (producer) | Whether a DELETE takes the body as a query, or a collection of queries, instead of the id of the documents to delete. The CamelSolrDeleteByQuery header replaces this option. | false | boolean |
| **from** (producer) | The index of the first document that a search returns, which is the start parameter of Solr (0 by default in Solr). The CamelSolrFrom header replaces this option. Not used for a QueryRequest body. |  | Integer |
| **operation** (producer) | 
The operation that the producer performs. The CamelSolrOperation header replaces this option, and a body that is a SolrJ request, such as a SolrQuery or an UpdateRequest, replaces both. If none is set, the body and the headers decide, for example a Map body inserts a document.

Enum values:

-   DELETE
    
-   INSERT
    
-   PING
    
-   SEARCH
    





 |  | SolrOperation |
| **requestHandler** (producer) | The path of the request handler, for example /update/json. An insert or a delete sends the update request to it (/update when not set), and a search sends it as the qt parameter. The CamelSolrRequestHandler header replaces this option. |  | String |
| **requestTimeout** (producer) | The time in milliseconds that the client that Camel creates waits for the response to a request. If not set, the requestTimeout option of the component is used. | 600000 | Long |
| **size** (producer) | The maximum number of documents that a search returns, which is the rows parameter of Solr (10 by default in Solr). The CamelSolrSize header replaces this option. Not used for a QueryRequest body. |  | Integer |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **solrClient** (producer (advanced)) | To use a custom org.apache.solr.client.solrj.SolrClient. When set, the host, port, basePath, username, password, enableSSL, certificatePath, sslContextParameters, connectionTimeout and requestTimeout options do not configure the client. If not set, Camel creates an HttpJdkSolrClient for the endpoint. Camel does not close a client that is set. |  | SolrClient |
| **certificatePath** (security) | The X.509 certificate of the certificate authority that the client that Camel creates trusts for HTTPS (the enableSSL option must be enabled). It is loaded from the classpath by default, or with the classpath:, file: or https: prefix; an http: URL is refused. Not used when the sslContextParameters option is set. |  | String |
| **enableSSL** (security) | Whether the client that Camel creates connects to Solr with HTTPS instead of HTTP. It must be enabled to use the certificatePath or sslContextParameters option, otherwise the endpoint fails at startup. | false | boolean |
| **password** (security) | The password for HTTP basic authentication with Solr, used together with the username option by the client that Camel creates. When only one of the two options is set, the endpoint fails at startup. Not used when the solrClient option is set. |  | String |
| **sslContextParameters** (security) | The TLS configuration (key store, trust store, protocols, cipher suites, named groups) of the client that Camel creates, which is used when the enableSSL option is enabled. It takes precedence over the certificatePath option. If not set, the global SSL context parameters are used when the useGlobalSslContextParameters option of the component is enabled. |  | SSLContextParameters |
| **username** (security) | The user name for HTTP basic authentication with Solr, used together with the password option by the client that Camel creates. When only one of the two options is set, the endpoint fails at startup. Not used when the solrClient option is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.solr.`

All 13 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionTimeout** (producer) | The time in milliseconds that the clients that Camel creates wait to connect to Solr. The connectionTimeout option of an endpoint replaces it. | 60000 | long |
| **defaultCollection** (producer) | The name of the collection, for the endpoints that set no collection. |  | String |
| **host** (producer) | The host name of the Solr server, for the endpoints that set their host to default. If not set, these endpoints use localhost. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **port** (producer) | The port of the Solr server, for the endpoints that set no port. If not set, these endpoints use 8983. | 8983 | int |
| **requestTimeout** (producer) | The time in milliseconds that the clients that Camel creates wait for the response to a request. The requestTimeout option of an endpoint replaces it. | 600000 | long |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **solrClient** (advanced) | **Autowired** To use a custom org.apache.solr.client.solrj.SolrClient for all the endpoints, instead of a client that Camel creates for each endpoint. The solrClient option of an endpoint replaces it. Camel does not close a client that is set or autowired. |  | SolrClient |
| **enableSSL** (security) | Whether the clients that Camel creates connect to Solr with HTTPS instead of HTTP. The enableSSL option of an endpoint replaces it. | false | boolean |
| **password** (security) | The password for HTTP basic authentication with Solr, for all the endpoints. The password option of an endpoint replaces it. |  | String |
| **sslContextParameters** (security) | The TLS configuration (key store, trust store, protocols, cipher suites, named groups) of the clients that Camel creates, for all the endpoints. It is used when the enableSSL option is enabled. The sslContextParameters option of an endpoint replaces it. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Whether the endpoints use the global SSL context parameters of the CamelContext when neither the component nor the endpoint sets the sslContextParameters option. | false | boolean |
| **username** (security) | The user name for HTTP basic authentication with Solr, for all the endpoints. The username option of an endpoint replaces it. |  | String |

## Message Headers

The Solr component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSolrOperation** (producer) Constant: [`PARAM_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#PARAM_OPERATION) | The operation to perform: INSERT, DELETE, SEARCH or PING. It replaces the operation option, and a body that is a SolrJ request replaces it. Older values such as DELETE\_BY\_QUERY or COMMIT still work, and log a warning. |  | String |
| **CamelSolrCollection** (producer) Constant: [`PARAM_COLLECTION`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#PARAM_COLLECTION) | The name of the collection that the request goes to. It replaces the collection option. |  | String |
| **CamelSolrRequestHandler** (producer) Constant: [`PARAM_REQUEST_HANDLER`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#PARAM_REQUEST_HANDLER) | The path of the request handler, for example /update/json. It replaces the requestHandler option. |  | String |
| **CamelSolrQueryString** (producer) Constant: [`PARAM_QUERY_STRING`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#PARAM_QUERY_STRING) | The query of a search. It replaces a text body, but not a SolrQuery or QueryRequest body. When no operation is set, a message with this header is a search. |  | String |
| **CamelSolrSize** (producer) Constant: [`PARAM_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#PARAM_SIZE) | The maximum number of documents that a search returns, which is the rows parameter of Solr. It replaces the size option. |  | Integer |
| **CamelSolrFrom** (producer) Constant: [`PARAM_FROM`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#PARAM_FROM) | The index of the first document that a search returns, which is the start parameter of Solr. It replaces the from option. |  | Integer |
| **CamelSolrParams** (producer) Constant: [`PARAM_SOLR_PARAMS`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#PARAM_SOLR_PARAMS) | The request parameters to send to Solr with an insert, a delete or a search. The headers with the CamelSolrParam. prefix add to them. |  | SolrParams |
| **CamelSolrDeleteByQuery** (producer) Constant: [`PARAM_DELETE_BY_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#PARAM_DELETE_BY_QUERY) | Whether a DELETE takes the body as a query, or a collection of queries, instead of the id of the documents to delete. It replaces the deleteByQuery option. | false | boolean |
| **Content-Type** (producer) Constant: [`PARAM_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#PARAM_CONTENT_TYPE) | The content type of a file or text body to insert, for example application/json. If not set, it is detected from the file or the text. |  | String |
| **CamelSolrField.** (producer) Constant: [`HEADER_FIELD_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#HEADER_FIELD_PREFIX) | The prefix of the headers that carry the fields of the document to insert: the header CamelSolrField.id holds the id field. |  | Object |
| **CamelSolrParam.** (producer) Constant: [`HEADER_PARAM_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-solr/latest/org/apache/camel/component/solr/SolrConstants.html#HEADER_PARAM_PREFIX) | The prefix of the headers that carry extra request parameters: the header CamelSolrParam.commit holds the commit parameter. |  | String |

## Message Body

The message body at each side of the Solr component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
What the operation needs: INSERT a Map or a SolrInputDocument, a List of them or of @Field beans, a JSON array or XML text, or a file; DELETE the id or, with deleteByQuery=true, the query, as text or a List of text; SEARCH the query as text or a SolrQuery; PING does not use it. Convert bytes or a stream to text first. The CamelSolrField. and CamelSolrQueryString headers can replace the body.

-   With `operation=DELETE`: `text` or `list`
    





 |
| **Producer output** | `map` | The response of Solr as a Map (a SimpleOrderedMap) with the responseHeader and, for a search, the documents under response as a SolrDocumentList. Convert it to a QueryResponse or a HealthCheckResponse to read it with SolrJ. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).