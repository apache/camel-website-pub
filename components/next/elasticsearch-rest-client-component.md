# Elasticsearch Low level Rest Client

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Save, read and search JSON documents in [Elasticsearch](https://www.elastic.co/elasticsearch). This component works with JSON text only: you send JSON, and you get JSON back.

> **Tip**
> The [Elasticsearch](elasticsearch-component.md) component can do much more, such as saving many documents at once, changing a part of a document, and reading large results. Use this one when six simple operations are enough. For [OpenSearch](https://opensearch.org/), there is the [OpenSearch](opensearch-component.md) component.

-   **Category**: Search
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.3
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/elasticsearch-rest-client.md), [Quarkus](../../camel-quarkus/next/reference/extensions/elasticsearch-rest-client.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`user`](#_endpoint_query_option_user)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run elasticsearch` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-elasticsearch-rest-client</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-elasticsearch-rest-client-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-elasticsearch-rest-client</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-elasticsearch-rest-client` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (15) | [Component Options](#_generated_component) (14) | [Message Headers](#_generated_headers) (5) | [Message Body](#_generated_body)

## Example

This route saves an order in the index `orders`, and reads it again:

**Java**

```java
from("timer:order?repeatCount=1")
    .setHeader("CamelElasticsearchId", constant("1"))
    .setBody(constant("{\"item\": \"mug\", \"price\": 9}"))
    .to("elasticsearch-rest-client:shop?operation=INDEX_OR_UPDATE"
        + "&indexName=orders")
    .to("elasticsearch-rest-client:shop?operation=GET_BY_ID"
        + "&indexName=orders")
    .log("Saved: ${body}");
```

**XML**

```xml
<route>
  <from uri="timer:order?repeatCount=1"/>
  <setHeader name="CamelElasticsearchId">
    <constant>1</constant>
  </setHeader>
  <setBody>
    <constant>{"item": "mug", "price": 9}</constant>
  </setBody>
  <to uri="elasticsearch-rest-client:shop?operation=INDEX_OR_UPDATE&amp;indexName=orders"/>
  <to uri="elasticsearch-rest-client:shop?operation=GET_BY_ID&amp;indexName=orders"/>
  <log message="Saved: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:order
      parameters:
        repeatCount: 1
      steps:
        - setHeader:
            name: CamelElasticsearchId
            expression:
              constant:
                expression: "1"
        - setBody:
            expression:
              constant:
                expression: '{"item": "mug", "price": 9}'
        - to:
            uri: elasticsearch-rest-client:shop
            parameters:
              operation: INDEX_OR_UPDATE
              indexName: orders
        - to:
            uri: elasticsearch-rest-client:shop
            parameters:
              operation: GET_BY_ID
              indexName: orders
        - log:
            message: "Saved: ${body}"
```

The id comes from the header `CamelElasticsearchId`. Without it, Elasticsearch makes one, and it is the new body.

The name after `elasticsearch-rest-client:`, here `shop`, has no meaning for the connection. That is in `application.properties`:

```properties
camel.component.elasticsearch-rest-client.host-addresses-list = https://localhost:9200
camel.component.elasticsearch-rest-client.certificate-path = file:/tmp/http_ca197.crt
camel.component.elasticsearch-rest-client.user = elastic
camel.component.elasticsearch-rest-client.password = s3cret
```

To try it, start Elasticsearch with the Camel CLI. It needs Docker or Podman:

```bash
camel infra run elasticsearch --background
camel run orders.camel.yaml application.properties
```

The first command prints the connection details. Copy the name of the certificate file (`certificatePath`) from there.

The second command logs `Saved: {"item":"mug","price":9}`.

## Connect and Log In

Write each address with `https://` **and the port**. Without the port, it is 443, or 80 for `http`, and not the 9200 of Elasticsearch. Several nodes have a comma between them.

For a CA of your own, set its certificate with `certificate-path`. There is no option for an API key. For a key, make an `org.elasticsearch.client.RestClient` yourself. When your application has one bean of this type, the component uses it, and the options of the connection are not needed.

## Operations

Set the operation with the option `operation`, or with the header `CamelElasticsearchOperation`, which wins. Without the option `indexName`, the index comes from the header `CamelElasticsearchIndexName`.

  
| Operation | The body you send | The new body |
| --- | --- | --- |
| `INDEX_OR_UPDATE` | The document as JSON. It **replaces** a document with the same id | The id |
| `GET_BY_ID` | The id, if there is no header `CamelElasticsearchId` | The document as JSON |
| `SEARCH` | A query, see [Search](#_search) | A JSON array with the documents |
| `DELETE` | The id, if there is no header `CamelElasticsearchId` | `true` |
| `CREATE_INDEX` | Not used | `true` |
| `DELETE_INDEX` | Not used | `true` |

The header `CamelElasticsearchId` stays in the message. In a route with several steps, remove it before you use the body as the id.

## Search

The body is the JSON of a search request:

**Java**

```java
from("direct:find")
    .setBody(simple("{\"size\": 50, \"query\": {\"match\": {\"item\": \"${escape(json,${header.item})}\"}}}"))
    .to("elasticsearch-rest-client:shop?operation=SEARCH&indexName=orders")
    .log("Found: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:find"/>
  <setBody>
    <simple>{"size": 50, "query": {"match": {"item": "${escape(json,${header.item})}"}}}</simple>
  </setBody>
  <to uri="elasticsearch-rest-client:shop?operation=SEARCH&amp;indexName=orders"/>
  <log message="Found: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:find
      steps:
        - setBody:
            expression:
              simple:
                expression: '{"size": 50, "query": {"match": {"item": "${escape(json,${header.item})}"}}}'
        - to:
            uri: elasticsearch-rest-client:shop
            parameters:
              operation: SEARCH
              indexName: orders
        - log:
            message: "Found: ${body}"
```

This logs `Found: [{"item":"mug","price":9}]`.

-   **You get 10 documents** when the query has no `size`.
    
-   **A new document is found after about one second.** `GET_BY_ID` sees it at once.
    
-   **Escape a value that comes from a user**, as with `escape(json,...)` above. Otherwise, a quote in the value changes the query.
    
-   The result has only the documents, without their ids and without the total number.
    
-   The body can also be a `Map` with the names and values of fields. A document must then match all of them. With no body, you get all documents.
    
-   `indexName` can have several names, and patterns, such as `logs-*,orders`.
    

## Create an Index

`INDEX_OR_UPDATE` creates the index when it does not exist. To set the types of the fields yourself, create it first, with the settings in a header:

**Java**

```java
from("timer:setup?repeatCount=1")
    .setHeader("CamelElasticsearchIndexSettings", constant("{\"mappings\": {\"properties\": {\"price\": {\"type\": \"double\"}}}}"))
    .to("elasticsearch-rest-client:shop?operation=CREATE_INDEX"
        + "&indexName=prices")
    .log("Created: ${body}");
```

**XML**

```xml
<route>
  <from uri="timer:setup?repeatCount=1"/>
  <setHeader name="CamelElasticsearchIndexSettings">
    <constant>{"mappings": {"properties": {"price": {"type": "double"}}}}</constant>
  </setHeader>
  <to uri="elasticsearch-rest-client:shop?operation=CREATE_INDEX&amp;indexName=prices"/>
  <log message="Created: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:setup
      parameters:
        repeatCount: 1
      steps:
        - setHeader:
            name: CamelElasticsearchIndexSettings
            expression:
              constant:
                expression: '{"mappings": {"properties": {"price": {"type": "double"}}}}'
        - to:
            uri: elasticsearch-rest-client:shop
            parameters:
              operation: CREATE_INDEX
              indexName: prices
        - log:
            message: "Created: ${body}"
```

This fails with status 400 when the index exists. The name of an index has only small letters.

## When a Document Does Not Exist

Every answer with an error status is an `org.elasticsearch.client.ResponseException`. This is also so for `GET_BY_ID` and `DELETE` when there is no document with the id: the status is 404. This service returns the order, or the status 404 and a short text:

**Java**

```java
from("platform-http:/orders/{id}?httpMethodRestrict=GET")
    .onException(ResponseException.class)
        .onWhen(simple("${exception.response.statusLine.statusCode} == 404"))
        .handled(true)
        .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(404))
        .setBody(constant("No such order"))
    .end()
    .setBody(header("id"))
    .to("elasticsearch-rest-client:shop?operation=GET_BY_ID&indexName=orders");
```

**XML**

```xml
<route>
  <from uri="platform-http:/orders/{id}?httpMethodRestrict=GET"/>
  <onException>
    <exception>org.elasticsearch.client.ResponseException</exception>
    <onWhen>
      <simple>${exception.response.statusLine.statusCode} == 404</simple>
    </onWhen>
    <handled>
      <constant>true</constant>
    </handled>
    <setHeader name="CamelHttpResponseCode">
      <constant>404</constant>
    </setHeader>
    <setBody>
      <constant>No such order</constant>
    </setBody>
  </onException>
  <setBody>
    <header>id</header>
  </setBody>
  <to uri="elasticsearch-rest-client:shop?operation=GET_BY_ID&amp;indexName=orders"/>
</route>
```

**YAML**

```yaml
- onException:
    exception:
      - org.elasticsearch.client.ResponseException
    onWhen:
      expression:
        simple:
          expression: "${exception.response.statusLine.statusCode} == 404"
    handled:
      constant:
        expression: "true"
    steps:
      - setHeader:
          name: CamelHttpResponseCode
          expression:
            constant:
              expression: "404"
      - setBody:
          expression:
            constant:
              expression: No such order
- route:
    from:
      uri: platform-http:/orders/{id}
      parameters:
        httpMethodRestrict: GET
      steps:
        - setBody:
            expression:
              header:
                expression: id
        - to:
            uri: elasticsearch-rest-client:shop
            parameters:
              operation: GET_BY_ID
              indexName: orders
```

To run the Java route with the Camel CLI, add `--dep=camel:elasticsearch-rest-client`, as it uses a class of the client.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Elasticsearch Low level Rest Client endpoint is configured using URI syntax:

```
elasticsearch-rest-client:clusterName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clusterName** (producer) | **Required** The name of the Elasticsearch cluster. It only names the endpoint: the hostAddressesList option or the restClient option sets the nodes to connect to. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionTimeout** (producer) | The connect timeout in milliseconds: the longest time that the client waits to establish the connection to a node. Zero means no timeout. Not used when the restClient option is set. | 30000 | int |
| **hostAddressesList** (producer) | The comma-separated list of the nodes to connect to, each as \[scheme://\]host\[:port\], for example [http://es1:9200,http://es2:9200](http://es1:9200,http://es2:9200). The scheme is http if not set, and the port is the default port of the scheme (80 for http, 443 for https) if not set. Required unless the restClient option is set. |  | String |
| **indexName** (producer) | The name of the index that the operation acts on. When not set, the CamelElasticsearchIndexName header is used. Either the option or the header is required. |  | String |
| **operation** (producer) | 
The operation that the producer performs. The CamelElasticsearchOperation header replaces this option. Either the option or the header is required.

Enum values:

-   INDEX\_OR\_UPDATE
    
-   GET\_BY\_ID
    
-   DELETE
    
-   CREATE\_INDEX
    
-   DELETE\_INDEX
    
-   SEARCH
    





 |  | ElasticsearchRestClientOperation |
| **socketTimeout** (producer) | The socket timeout in milliseconds: the longest time that the client waits for data from a node before the request fails. Zero means no timeout. Not used when the restClient option is set. | 30000 | int |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **enableSniffer** (advanced) | Whether to start the Sniffer of the Elasticsearch REST client, which reads the nodes of the cluster from its Nodes Info API at start and then at the snifferInterval, reads the nodes again when a request fails, and once more sniffAfterFailureDelay milliseconds later, and updates the nodes that the client sends requests to. The nodes it finds get the scheme of the hosts of hostAddressesList, which must then all use http or all use https. Not used when the restClient option is set. | false | boolean |
| **restClient** (advanced) | **Autowired** The org.elasticsearch.client.RestClient to use, instead of a client that the producer creates. When set, hostAddressesList and the timeout, security and sniffer options are not used, and the producer does not close the client when it stops. |  | RestClient |
| **sniffAfterFailureDelay** (advanced) | The delay in milliseconds of the read of the nodes that the Sniffer schedules after a failed request, when enableSniffer is set. Must be greater than 0. | 60000 | int |
| **snifferInterval** (advanced) | The interval in milliseconds between two reads of the nodes of the cluster, when enableSniffer is set. Must be greater than 0. | 60000 | int |
| **certificatePath** (security) | The CA certificate, in X.509 format, that the client trusts for HTTPS instead of the default trust store of the JVM. It is loaded from the classpath by default, or with the prefix classpath:, file: or http:. sslContextParameters takes precedence. |  | String |
| **password** (security) | The password for basic authentication. Used only when user is also set. |  | String |
| **sslContextParameters** (security) | To configure security using SSLContextParameters, which sets the protocols, cipher suites, named groups and signature schemes of the HTTPS connection. It takes precedence over certificatePath. |  | SSLContextParameters |
| **user** (security) | The user name for basic authentication. Used only when password is also set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.elasticsearch-rest-client.`

All 14 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionTimeout** (producer) | The connect timeout in milliseconds: the longest time that the client waits to establish the connection to a node. Zero means no timeout. Not used when the restClient option is set. | 30000 | int |
| **hostAddressesList** (producer) | The comma-separated list of the nodes to connect to, each as \[scheme://\]host\[:port\], for example [http://es1:9200,http://es2:9200](http://es1:9200,http://es2:9200). The scheme is http if not set, and the port is the default port of the scheme (80 for http, 443 for https) if not set. Required unless the restClient option is set. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **socketTimeout** (producer) | The socket timeout in milliseconds: the longest time that the client waits for data from a node before the request fails. Zero means no timeout. Not used when the restClient option is set. | 30000 | int |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **enableSniffer** (advanced) | Whether to start the Sniffer of the Elasticsearch REST client, which reads the nodes of the cluster from its Nodes Info API at start and then at the snifferInterval, reads the nodes again when a request fails, and once more sniffAfterFailureDelay milliseconds later, and updates the nodes that the client sends requests to. The nodes it finds get the scheme of the hosts of hostAddressesList, which must then all use http or all use https. Not used when the restClient option is set. | false | boolean |
| **restClient** (advanced) | **Autowired** The org.elasticsearch.client.RestClient to use, instead of a client that the producer creates. When set, hostAddressesList and the timeout, security and sniffer options are not used, and the producer does not close the client when it stops. |  | RestClient |
| **sniffAfterFailureDelay** (advanced) | The delay in milliseconds of the read of the nodes that the Sniffer schedules after a failed request, when enableSniffer is set. Must be greater than 0. | 60000 | int |
| **snifferInterval** (advanced) | The interval in milliseconds between two reads of the nodes of the cluster, when enableSniffer is set. Must be greater than 0. | 60000 | int |
| **certificatePath** (security) | The CA certificate, in X.509 format, that the client trusts for HTTPS instead of the default trust store of the JVM. It is loaded from the classpath by default, or with the prefix classpath:, file: or http:. sslContextParameters takes precedence. |  | String |
| **password** (security) | The password for basic authentication. Used only when user is also set. |  | String |
| **sslContextParameters** (security) | To configure security using SSLContextParameters, which sets the protocols, cipher suites, named groups and signature schemes of the HTTPS connection. It takes precedence over certificatePath. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Enable usage of global SSL context parameters. | false | boolean |
| **user** (security) | The user name for basic authentication. Used only when password is also set. |  | String |

## Message Headers

The Elasticsearch Low level Rest Client component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelElasticsearchId** (producer) Constant: [`ID`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch-rest-client/latest/org/apache/camel/component/elasticsearch/rest/client/ElasticSearchRestClientConstant.html#ID) | The id of the document to index, get or delete. INDEX\_OR\_UPDATE indexes the body under this id, or under an id that Elasticsearch generates when not set. GET\_BY\_ID and DELETE use the body as the id when this header is not set. |  | String |
| **CamelElasticsearchSearchQuery** (producer) Constant: [`SEARCH_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch-rest-client/latest/org/apache/camel/component/elasticsearch/rest/client/ElasticSearchRestClientConstant.html#SEARCH_QUERY) | The JSON query of the SEARCH operation. When not set, the body is used. |  | String |
| **CamelElasticsearchIndexSettings** (producer) Constant: [`INDEX_SETTINGS`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch-rest-client/latest/org/apache/camel/component/elasticsearch/rest/client/ElasticSearchRestClientConstant.html#INDEX_SETTINGS) | The JSON body of the CREATE\_INDEX request, with the settings, mappings or aliases of the new index. |  | String |
| **CamelElasticsearchIndexName** (producer) Constant: [`INDEX_NAME`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch-rest-client/latest/org/apache/camel/component/elasticsearch/rest/client/ElasticSearchRestClientConstant.html#INDEX_NAME) | The name of the index that the operation acts on, used when the indexName option is not set. |  | String |
| **CamelElasticsearchOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch-rest-client/latest/org/apache/camel/component/elasticsearch/rest/client/ElasticSearchRestClientConstant.html#OPERATION) | 
The operation to perform. It replaces the operation option.

Enum values:

-   INDEX\_OR\_UPDATE
    
-   GET\_BY\_ID
    
-   DELETE
    
-   CREATE\_INDEX
    
-   DELETE\_INDEX
    
-   SEARCH
    





 |  | ElasticsearchRestClientOperation |

## Message Body

The message body at each side of the Elasticsearch Low level Rest Client component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `value`, `map` or `null` | 
By the operation, set by the operation option or the CamelElasticsearchOperation header. INDEX\_OR\_UPDATE sends the body as the JSON document: text, bytes, a stream or a file of it; a Map or a POJO is sent as its toString() and fails, so marshal it to JSON first. GET\_BY\_ID and DELETE take the id of the CamelElasticsearchId header, or else the body. SEARCH takes the JSON query of the CamelElasticsearchSearchQuery header, or else the body: a Map of field names and values to match, or the JSON query as text, bytes, a stream or a file; with no body all documents match. CREATE\_INDEX and DELETE\_INDEX do not use the body: the settings of a new index are in the CamelElasticsearchIndexSettings header.

-   With `operation=INDEX_OR_UPDATE`: `text`, `bytes`, `stream` or `file`
    
-   With `operation=GET_BY_ID`: `text`, `value` or `null`
    
-   With `operation=DELETE`: `text`, `value` or `null`
    
-   With `operation=SEARCH`: `text`, `bytes`, `stream`, `file`, `map` or `null`
    
-   With `operation=CREATE_INDEX`: `any`
    
-   With `operation=DELETE_INDEX`: `any`
    





 |
| **Producer output** | `text` or `value` | 

The id of the document as text for INDEX\_OR\_UPDATE. GET\_BY\_ID gives the source of the document as JSON text, and SEARCH a JSON array of the sources of the hits as text: unmarshal them to read their fields. DELETE, CREATE\_INDEX and DELETE\_INDEX give true. A missing id or index, or an index that is already there, fails with the error of the server: a GET\_BY\_ID of a missing id fails with 404 rather than giving null.

-   With `operation=INDEX_OR_UPDATE`: `text` (`java.lang.String`)
    
-   With `operation=GET_BY_ID`: `text` (`java.lang.String`)
    
-   With `operation=SEARCH`: `text` (`java.lang.String`)
    
-   With `operation=DELETE`: `value` (`java.lang.Boolean`)
    
-   With `operation=CREATE_INDEX`: `value` (`java.lang.Boolean`)
    
-   With `operation=DELETE_INDEX`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).