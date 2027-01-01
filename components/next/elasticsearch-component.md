# Elasticsearch

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Save JSON documents in [Elasticsearch](https://www.elastic.co/elasticsearch) and search them. The component uses the Elasticsearch Java API Client, version 9.

> **Tip**
> For OpenSearch, use the [OpenSearch](opensearch-component.md) component. There is also the small [Elasticsearch Low level Rest Client](elasticsearch-rest-client-component.md), which gives you JSON text instead of Java objects, and has fewer operations.

-   **Category**: Search, Monitoring
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/elasticsearch.md), [Quarkus](../../camel-quarkus/next/reference/extensions/elasticsearch.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_component_option_apiKey), [`password`](#_component_option_password), [`user`](#_component_option_user)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run elasticsearch` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-elasticsearch</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-elasticsearch-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-elasticsearch</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-elasticsearch` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (23) | [Component Options](#_generated_component) (18) | [Message Headers](#_generated_headers) (10) | [Message Body](#_generated_body)

## Example

This route saves an order in the index `orders`, and reads it again:

**Java**

```java
from("timer:order?repeatCount=1")
    .setHeader("CamelElasticsearchIndexId", constant("1"))
    .setBody(constant("{\"item\": \"mug\", \"price\": 9}"))
    .to("elasticsearch:shop?operation=Index&indexName=orders")
    .to("elasticsearch:shop?operation=GetById&indexName=orders")
    .log("Saved: ${body.source}");
```

**XML**

```xml
<route>
  <from uri="timer:order?repeatCount=1"/>
  <setHeader name="CamelElasticsearchIndexId">
    <constant>1</constant>
  </setHeader>
  <setBody>
    <constant>{"item": "mug", "price": 9}</constant>
  </setBody>
  <to uri="elasticsearch:shop?operation=Index&amp;indexName=orders"/>
  <to uri="elasticsearch:shop?operation=GetById&amp;indexName=orders"/>
  <log message="Saved: ${body.source}"/>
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
            name: CamelElasticsearchIndexId
            expression:
              constant:
                expression: "1"
        - setBody:
            expression:
              constant:
                expression: '{"item": "mug", "price": 9}'
        - to:
            uri: elasticsearch:shop
            parameters:
              operation: Index
              indexName: orders
        - to:
            uri: elasticsearch:shop
            parameters:
              operation: GetById
              indexName: orders
        - log:
            message: "Saved: ${body.source}"
```

The body of `Index` is the JSON of the document. The id comes from the header `CamelElasticsearchIndexId`; without it, Elasticsearch makes one. After `Index`, the new body is the id, and this is what `GetById` needs.

The name after `elasticsearch:`, here `shop`, is only used in the log. The connection is in `application.properties`:

```properties
camel.component.elasticsearch.host-addresses = localhost:9200
camel.component.elasticsearch.enable-ssl = true
camel.component.elasticsearch.certificate-path = file:/tmp/http_ca197.crt
camel.component.elasticsearch.user = elastic
camel.component.elasticsearch.password = s3cret
```

To try it, start Elasticsearch with the Camel CLI. It needs Docker or Podman:

```bash
camel infra run elasticsearch --background
camel run orders.camel.yaml application.properties
```

The first command prints the connection details. Copy the name of the certificate file (`certificatePath`) from there.

The second command logs `Saved: {"item":"mug","price":9}`.

## Connect and Log In

Set the connection once, on the component. `host-addresses` can have several nodes with a comma between them, each as `host:port` **without** `https://`:

```properties
camel.component.elasticsearch.host-addresses = es1:9200,es2:9200
camel.component.elasticsearch.enable-ssl = true
camel.component.elasticsearch.user = orders
camel.component.elasticsearch.password = {{env:SEARCH_PASSWORD}}
```

With `enable-ssl`, Java must know the CA that signed the certificate of the server. For a CA of your own, add its certificate with `certificate-path`, such as `file:/etc/certs/ca.crt`.

Elastic recommends an API key instead of a user and password. Use the encoded key that Elasticsearch shows when you create it, or `id:key`:

```properties
camel.component.elasticsearch.host-addresses = es1.example.com:9200
camel.component.elasticsearch.enable-ssl = true
camel.component.elasticsearch.api-key = {{env:SEARCH_API_KEY}}
```

Use the key, or the user and password, but not both: this fails at startup. Camel sends the login only to the nodes of `host-addresses`, and to the nodes that the sniffer finds.

To make the connection yourself, set an `org.elasticsearch.client.RestClient` as the option `client` of the component. The options of this section are then not used.

> **Note**
> With `enable-sniffer`, Camel asks the server for the addresses of all nodes, and then uses these. They must be reachable from your application. With a server in Docker, they are often not, and then all requests fail.

## Operations

Set the operation with the option `operation`, and the index with `indexName`. The headers `CamelElasticsearchOperation` and `CamelElasticsearchIndexName` win over them.

  
| Operation | The body you send | The new body |
| --- | --- | --- |
| `Index` | The document: JSON text, a `Map`, a file, or an object of your own class. It **replaces** a document with the same id | The id |
| `Update` | The changes, see [Change a Part of a Document](#_change_a_part_of_a_document) | The id |
| `GetById` | The id | A `GetResponse`. Use `${body.source}` for the document, and `${body.found}` to see if it exists |
| `MultiGet` | A `List` of ids | A `List`. The documents are in `${body[0].result.source}` |
| `Search` | A query, see [Search](#_search) | A `HitsMetadata` with the documents |
| `MultiSearch` | Only an `MsearchRequest` of the Java client | A `List` with one result for each query |
| `Bulk` | A `List` of documents, see [Many Documents at Once](#_many_documents_at_once) | A `List` with one result for each document |
| `Delete` | The id | `Deleted`, or `NotFound` |
| `Exists` | Not used | `true` when the index exists |
| `DeleteIndex` | Any text. Without `indexName`, it is the name of the index to delete | `true` |
| `Ping` | Not used | `true` when the server answers |

An empty body (`null`) is an error for the operations that need one, and for `DeleteIndex` and `Search` too.

### Change a Part of a Document

`Index` replaces the whole document. To change only some fields, use `Update`, with the changes inside `doc`:

**Java**

```java
from("direct:new-price")
    .setHeader("CamelElasticsearchIndexId", simple("${header.orderId}"))
    .setBody(constant("{\"doc\": {\"price\": 8}}"))
    .to("elasticsearch:shop?operation=Update&indexName=orders");
```

**XML**

```xml
<route>
  <from uri="direct:new-price"/>
  <setHeader name="CamelElasticsearchIndexId">
    <simple>${header.orderId}</simple>
  </setHeader>
  <setBody>
    <constant>{"doc": {"price": 8}}</constant>
  </setBody>
  <to uri="elasticsearch:shop?operation=Update&amp;indexName=orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:new-price
      steps:
        - setHeader:
            name: CamelElasticsearchIndexId
            expression:
              simple:
                expression: "${header.orderId}"
        - setBody:
            expression:
              constant:
                expression: '{"doc": {"price": 8}}'
        - to:
            uri: elasticsearch:shop
            parameters:
              operation: Update
              indexName: orders
```

The body is the same as for the [Update API](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-update), so it can have a script too. To send only the fields, as in `{"price": 8}`, set `camel.component.elasticsearch.enable-document-only-mode = true`.

`Update` fails when there is no document with this id.

## Search

The body is the JSON of a search request. The result has the number of documents, and the documents:

**Java**

```java
from("direct:find")
    .setBody(simple("""
        {"query": {"match":
          {"item": "${escape(json,${header.item})}"}}}"""))
    .to("elasticsearch:shop?operation=Search&indexName=orders&size=50")
    .log("Found: ${body.total.value}")
    .split(simple("${body.hits}"))
        .log("${body.id}: ${body.source}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:find"/>
  <setBody>
    <simple>
      {"query": {"match":
        {"item": "${escape(json,${header.item})}"}}}
    </simple>
  </setBody>
  <to uri="elasticsearch:shop?operation=Search&amp;indexName=orders&amp;size=50"/>
  <log message="Found: ${body.total.value}"/>
  <split>
    <simple>${body.hits}</simple>
    <log message="${body.id}: ${body.source}"/>
  </split>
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
                expression: |
                  {"query": {"match":
                    {"item": "${escape(json,${header.item})}"}}}
        - to:
            uri: elasticsearch:shop
            parameters:
              operation: Search
              indexName: orders
              size: 50
        - log:
            message: "Found: ${body.total.value}"
        - split:
            expression:
              simple:
                expression: "${body.hits}"
            steps:
              - log:
                  message: "${body.id}: ${body.source}"
```

What to know:

-   **You get 10 documents** when you do not set `size`. To read on, set `from`, or read [all of them](#_all_documents_of_a_large_result). The headers `CamelElasticsearchSize` and `CamelElasticsearchFrom` win over the options, and these win over the query.
    
-   **A new document is found after about one second.** Until then, a search does not see it. `GetById` sees it at once.
    
-   **Escape a value that comes from a user**, as with `escape(json,...)` above. Otherwise, a quote in the value changes the query.
    
-   The body can also be a `Map`. A body with only the query, such as `{"match": {"item": "mug"}}`, works too.
    
-   **Aggregations are not in the result.** The new body has only the documents that were found.
    

### The Result as JSON

The results are Java objects. To return JSON, such as from a REST service, add `transformDataType`:

**Java**

```java
from("platform-http:/orders/{id}?httpMethodRestrict=GET")
    .setBody(header("id"))
    .to("elasticsearch:shop?operation=GetById&indexName=orders")
    .transformDataType("elasticsearch:application-json");
```

**XML**

```xml
<route>
  <from uri="platform-http:/orders/{id}?httpMethodRestrict=GET"/>
  <setBody>
    <header>id</header>
  </setBody>
  <to uri="elasticsearch:shop?operation=GetById&amp;indexName=orders"/>
  <transformDataType toType="elasticsearch:application-json"/>
</route>
```

**YAML**

```yaml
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
            uri: elasticsearch:shop
            parameters:
              operation: GetById
              indexName: orders
        - transformDataType:
            toType: elasticsearch:application-json
```

The answer is JSON with the id, the index and the document (in `_source`), and the `Content-Type` is `application/json`. It works for the results of `GetById`, `MultiGet`, `Search`, `MultiSearch` and `Bulk`. Other results, such as an id or `true`, stay as they are.

For only the document, use `${body.source}` as the body instead.

### All Documents of a Large Result

With `useScroll=true`, `Search` reads all documents, and not only the first 10. Use a [Split](eips/split-eip.md) with `streaming`, so that only a part of them is in memory:

**Java**

```java
from("direct:export")
    .setBody(constant("{\"query\": {\"match_all\": {}}}"))
    .to("elasticsearch:shop?operation=Search&indexName=orders"
        + "&useScroll=true&size=500")
    .split(body()).streaming()
        .log("${body.id}: ${body.source}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:export"/>
  <setBody>
    <constant>{"query": {"match_all": {}}}</constant>
  </setBody>
  <to uri="elasticsearch:shop?operation=Search&amp;indexName=orders&amp;useScroll=true&amp;size=500"/>
  <split streaming="true">
    <simple>${body}</simple>
    <log message="${body.id}: ${body.source}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:export
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"query": {"match_all": {}}}'
        - to:
            uri: elasticsearch:shop
            parameters:
              operation: Search
              indexName: orders
              useScroll: true
              size: 500
        - split:
            streaming: true
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.id}: ${body.source}"
```

Camel reads 500 documents at a time. You have one minute for these 500, before the server forgets the search. For slow work, set a longer time in milliseconds with `scrollKeepAliveMs`.

In Java, the body is an `ElasticsearchScrollRequestIterator`. When you do not read it to the end, close it:

_Java-only: read some of the documents_

```java
String query = """
        {"query": {"match": {"item": "mug"}}}""";
try (var hits = template.requestBody("direct:scroll", query,
        ElasticsearchScrollRequestIterator.class)) {
    while (hits.hasNext()) {
        // use hits.next(), and stop when you like
    }
}
```

### Documents as Objects of Your Class

Set `documentClass=com.foo.Order` on the endpoint, and `${body.source}` is an `Order`, also in the hits of a search. Without it, it is a Jackson `ObjectNode`. To save an `Order`, use it as the body of `Index`.

The header `CamelElasticsearchDocumentClass` is ignored, unless you set `allowDocumentClassFromHeader=true`. Do this only when nobody from outside can send this header.

## Many Documents at Once

`Bulk` saves a list of documents with one request, which is much faster than one request for each. This route reads a file with one JSON document on each line, and sends 1000 at a time:

**Java**

```java
from("file:inbox?include=.*.jsonl")
    .split(body().tokenize("\n")).streaming()
        .to("direct:save")
    .end();

from("direct:save")
    .aggregate(constant(true), new GroupedBodyAggregationStrategy())
        .completionSize(1000).completionTimeout(2000)
        .to("elasticsearch:shop?operation=Bulk&indexName=orders")
        .split(body())
            .filter(simple("${body.error} != null"))
                .log(LoggingLevel.WARN, "Not saved: ${body.error.reason}")
            .end()
        .end()
    .end();
```

**XML**

```xml
<routes>
  <route>
    <from uri="file:inbox?include=.*.jsonl"/>
    <split streaming="true">
      <tokenize token="\n"/>
      <to uri="direct:save"/>
    </split>
  </route>
  <route>
    <from uri="direct:save"/>
    <aggregate completionSize="1000" completionTimeout="2000"
      aggregationStrategy="#class:org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy">
      <correlationExpression>
        <constant>true</constant>
      </correlationExpression>
      <to uri="elasticsearch:shop?operation=Bulk&amp;indexName=orders"/>
      <split>
        <simple>${body}</simple>
        <filter>
          <simple>${body.error} != null</simple>
          <log loggingLevel="WARN" message="Not saved: ${body.error.reason}"/>
        </filter>
      </split>
    </aggregate>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        include: ".*.jsonl"
      steps:
        - split:
            streaming: true
            expression:
              tokenize:
                token: "\n"
            steps:
              - to:
                  uri: direct:save
- route:
    from:
      uri: direct:save
      steps:
        - aggregate:
            aggregationStrategy: "#class:org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"
            completionSize: "1000"
            completionTimeout: "2000"
            correlationExpression:
              constant:
                expression: "true"
            steps:
              - to:
                  uri: elasticsearch:shop
                  parameters:
                    operation: Bulk
                    indexName: orders
              - split:
                  expression:
                    simple:
                      expression: "${body}"
                  steps:
                    - filter:
                        expression:
                          simple:
                            expression: "${body.error} != null"
                        steps:
                          - log:
                              loggingLevel: WARN
                              message: "Not saved: ${body.error.reason}"
```

> **Important**
> `Bulk` does **not** fail when Elasticsearch refuses some of the documents. The route goes on, and the others are saved. So look at the `error` of each result, as above.

The documents get new ids. When the same file is read twice, the documents are saved twice. For ids of your own, or to change and delete documents too, build the list in Java:

_Java-only: save one document with an id, and delete another_

```java
import java.util.List;

import co.elastic.clients.elasticsearch.core.bulk.DeleteOperation;
import co.elastic.clients.elasticsearch.core.bulk.IndexOperation;

public class OrderChanges {

    public List<Object> build() {
        return List.of(
                new IndexOperation.Builder<Object>()
                        .index("orders").id("1")
                        .document(new Order("mug", 9)),
                new DeleteOperation.Builder()
                        .index("orders").id("2"));
    }

    public record Order(String item, int price) {
    }
}
```

Use it before the `Bulk` endpoint, with `.bean(OrderChanges.class)`.

## Requests of the Java Client

The body can also be a request of the Elasticsearch Java client, or its builder, such as a `SearchRequest`. The request then sets the operation. `MultiSearch`, with several queries at once, only works this way:

_Java-only: two queries in one request_

```java
import org.apache.camel.builder.RouteBuilder;
import co.elastic.clients.elasticsearch.core.MsearchRequest;
import co.elastic.clients.elasticsearch.core.msearch.RequestItem;

public class TwoSearches extends RouteBuilder {

    @Override
    public void configure() {
        from("direct:two-searches")
            .process(e -> e.getMessage().setBody(
                new MsearchRequest.Builder()
                    .searches(find("mug"), find("pen")).build()))
            .to("elasticsearch:shop?operation=MultiSearch")
            .log("Mugs: ${body[0].result.hits.total.value}");
    }

    private static RequestItem find(String item) {
        return RequestItem.of(r -> r
            .header(h -> h.index("orders"))
            .body(b -> b.query(q -> q.match(
                m -> m.field("item").query(item)))));
    }
}
```

## When It Does Not Work

An error of the server comes as a `CamelExchangeException`. The reason is in its cause.

 
| The message has | What to do |
| --- | --- |
| `index_not_found_exception` | The index does not exist yet. `Index` and `Bulk` create it with the first document |
| `document_missing_exception` | `Update` needs a document that exists. To create or replace it, use `Index` |
| `invalid_index_name_exception` | The name of an index has only small letters |
| `Wrong body type` | The body is not what the operation needs, or it is `null`. See [Operations](#_message_operations) |
| `Unknown field` in the error of an `Update` | Put the changes inside `doc` |
| `Invalid host address (contains scheme)` | Take `https://` out of `host-addresses`, and set `enable-ssl` |
| `security_exception` | The user, the password or the API key is wrong, or has no permission for this index |
| `PKIX path building failed` | Java does not know the CA of the server. Set `certificate-path` |

## On Spring Boot

Add `camel-elasticsearch-starter`, and set the same `camel.component.elasticsearch` options in `application.properties`.

The options `spring.elasticsearch.uris`, `username` and `password` are **not** for Camel. They configure the client of Spring Boot, which is a `Rest5Client`. Camel needs the older `org.elasticsearch.client.RestClient`. When your application has a bean of this type, Camel uses it, and you need no options.

Spring Boot sets the version of `elasticsearch-java`, and this can be a little older than the one of Camel. To have the same, set the Maven property `elasticsearch-client.version`. This works when `spring-boot-starter-parent` is the parent of your project.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Elasticsearch endpoint is configured using URI syntax:

```
elasticsearch:clusterName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clusterName** (producer) | **Required** The name of the Elasticsearch cluster. The producer uses it only in its log messages: the hostAddresses option or the client option of the component sets the nodes to connect to. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionTimeout** (producer) | The connect timeout in milliseconds: the longest time that the client waits to establish the connection to a node. Not used when the client option of the component is set. | 30000 | int |
| **disconnect** (producer) | Whether the producer creates the client for each exchange and closes it when the exchange is done, or with useScroll when the scroll iterator is closed, instead of keeping one client from its start to its stop. Not used when the client option of the component is set. | false | boolean |
| **enableDocumentOnlyMode** (producer) | Whether the body of Update is only the partial document to merge into the document. If false, the body is the request body of the Update API, such as \\{"doc": \\{…​}} or a script. Only JSON text, bytes, a stream, a file or a Map is read this way. The CamelElasticsearchEnableDocumentOnlyMode header replaces this option. | false | boolean |
| **from** (producer) | The offset of the first hit that Search returns when the body is JSON text or a Map. It replaces the from of the body, and the CamelElasticsearchFrom header replaces this option. |  | Integer |
| **hostAddresses** (producer) | The comma-separated list of the nodes to connect to, each as host:port, for example es1:9200,es2:9200. The port is 9200 if not set, and the scheme is https when enableSSL is set. Required unless the client option of the component is set. |  | String |
| **indexName** (producer) | The name of the index that the operation acts on. Bulk uses it as the default index of its operations, and DeleteIndex deletes this index instead of the one named by the body. The CamelElasticsearchIndexName header replaces this option, and a request of the Elasticsearch Java API Client in the body keeps its own index. |  | String |
| **maxRetryTimeout** (producer) | **Deprecated** Deprecated: this option has no effect. It was used by the old low-level REST client and is ignored by the current client. Deprecation note: This option has no effect and is ignored by the current client. | 30000 | int |
| **operation** (producer) | 
The operation that the producer performs. The CamelElasticsearchOperation header replaces this option. A request of the Elasticsearch Java API Client in the body, such as an IndexRequest or a SearchRequest, sets the operation by its type and replaces both.

Enum values:

-   Index
    
-   Update
    
-   Bulk
    
-   GetById
    
-   MultiGet
    
-   MultiSearch
    
-   Delete
    
-   DeleteIndex
    
-   Search
    
-   Exists
    
-   Ping
    





 |  | ElasticsearchOperation |
| **scrollKeepAliveMs** (producer) | The time in milliseconds that Elasticsearch keeps the search context of a scroll alive between two scroll requests, when useScroll is set. The CamelElasticsearchScrollKeepAliveMs header replaces this option. | 60000 | int |
| **size** (producer) | The maximum number of hits that Search returns when the body is JSON text or a Map. It replaces the size of the body, and the CamelElasticsearchSize header replaces this option. |  | Integer |
| **socketTimeout** (producer) | The socket timeout in milliseconds: the longest time that the client waits for data from a node before the request fails. Not used when the client option of the component is set. | 30000 | int |
| **useScroll** (producer) | Whether Search reads all the hits with the scroll API. The body is then an ElasticsearchScrollRequestIterator of the hits, which sends the scroll requests while it is read and is to be closed after use. The CamelElasticsearchUseScroll header replaces this option. | false | boolean |
| **waitForActiveShards** (producer) | The number of active shard copies that Index and Update wait for before they write. The default of 1 waits only for the primary shard. The CamelElasticsearchWaitForActiveShards header replaces this option. | 1 | int |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowDocumentClassFromHeader** (advanced) | Whether the CamelElasticsearchDocumentClass header, when set, is used instead of the documentClass option as the class to which the documents in the responses are deserialized. The header is ignored by default. Enable it only when the routes control the value of the header. | false | boolean |
| **documentClass** (advanced) | The class to which the documents in the responses of GetById, MultiGet, Search and MultiSearch are deserialized. The default is the Jackson ObjectNode. The CamelElasticsearchDocumentClass header replaces this option when allowDocumentClassFromHeader is enabled. | ObjectNode | Class |
| **enableSniffer** (advanced) | Whether to start the Sniffer of the Elasticsearch REST client, which reads the nodes of the cluster from its Nodes Info API at an interval and updates the nodes that the client uses. The nodes it finds get the scheme of the configured hosts: https when enableSSL is set. Not used when the client option of the component is set or autowired, as Spring Boot does. | false | boolean |
| **sniffAfterFailureDelay** (advanced) | The delay in milliseconds of the read of the nodes that the Sniffer schedules after a failed request, when enableSniffer is set. | 60000 | int |
| **snifferInterval** (advanced) | The interval in milliseconds between two reads of the nodes of the cluster, when enableSniffer is set. | 300000 | int |
| **certificatePath** (security) | The CA certificate, in X.509 format, that the client trusts for HTTPS instead of the default trust store of the JVM. It is loaded from the classpath by default, or with the prefix classpath:, file: or http:. It needs enableSSL, and sslContextParameters takes precedence. |  | String |
| **enableSSL** (security) | Whether to connect to the nodes of hostAddresses with HTTPS instead of HTTP. The default SSLContext of the JVM is used unless sslContextParameters or certificatePath is set. | false | boolean |
| **sslContextParameters** (security) | To configure security using SSLContextParameters, which sets the protocols, cipher suites, named groups and signature schemes of the HTTPS connection. It takes precedence over certificatePath, and it needs enableSSL. |  | SSLContextParameters |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.elasticsearch.`

All 18 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionTimeout** (producer) | The connect timeout in milliseconds: the longest time that the client waits to establish the connection to a node. Not used when the client option is set. | 30000 | int |
| **enableDocumentOnlyMode** (producer) | Whether the body of Update is only the partial document to merge into the document. If false, the body is the request body of the Update API, such as \\{"doc": \\{…​}} or a script. Only JSON text, bytes, a stream, a file or a Map is read this way. The CamelElasticsearchEnableDocumentOnlyMode header replaces this option. | false | boolean |
| **hostAddresses** (producer) | The comma-separated list of the nodes to connect to, each as host:port, for example es1:9200,es2:9200. The port is 9200 if not set, and the scheme is https when enableSSL is set. Required unless the client option is set. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxRetryTimeout** (producer) | **Deprecated** Deprecated: this option has no effect. It was used by the old low-level REST client and is ignored by the current client. | 30000 | int |
| **socketTimeout** (producer) | The socket timeout in milliseconds: the longest time that the client waits for data from a node before the request fails. Not used when the client option is set. | 30000 | int |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **client** (advanced) | **Autowired** To use an existing org.elasticsearch.client.RestClient, shared by all the endpoints of the component, instead of a client that each producer creates. The hostAddresses, timeout, authentication, SSL, sniffer and disconnect options are then not used, and the producers do not close the client. |  | RestClient |
| **enableSniffer** (advanced) | Whether to start the Sniffer of the Elasticsearch REST client, which reads the nodes of the cluster from its Nodes Info API at an interval and updates the nodes that the client uses. The nodes it finds get the scheme of the configured hosts: https when enableSSL is set. Not used when the client option is set or autowired, as Spring Boot does. | false | boolean |
| **sniffAfterFailureDelay** (advanced) | The delay in milliseconds of the read of the nodes that the Sniffer schedules after a failed request, when enableSniffer is set. | 60000 | int |
| **snifferInterval** (advanced) | The interval in milliseconds between two reads of the nodes of the cluster, when enableSniffer is set. | 300000 | int |
| **apiKey** (security) | API key to authenticate with, sent in the Authorization header instead of a user and password. Either the encoded key as Elasticsearch shows it when the key is created, or the id and the key separated by a colon (id:key). The key is only sent to the configured hosts and the nodes found by the sniffer. |  | String |
| **certificatePath** (security) | The CA certificate, in X.509 format, that the client trusts for HTTPS instead of the default trust store of the JVM. It is loaded from the classpath by default, or with the prefix classpath:, file: or http:. It needs enableSSL, and sslContextParameters takes precedence. |  | String |
| **enableSSL** (security) | Whether to connect to the nodes of hostAddresses with HTTPS instead of HTTP. The default SSLContext of the JVM is used unless sslContextParameters or certificatePath is set. | false | boolean |
| **password** (security) | The password for HTTP basic authentication to the nodes, used only together with user. Not used when the client option is set. |  | String |
| **sslContextParameters** (security) | To configure security using SSLContextParameters, which sets the protocols, cipher suites, named groups and signature schemes of the HTTPS connection. It takes precedence over certificatePath, and it needs enableSSL. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Whether to use the global SSLContextParameters of the CamelContext for an endpoint that has no sslContextParameters. | false | boolean |
| **user** (security) | The user name for HTTP basic authentication to the nodes, used only together with password. It cannot be combined with apiKey. Not used when the client option is set. |  | String |

## Message Headers

The Elasticsearch component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelElasticsearchOperation** (producer) Constant: [`PARAM_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch/latest/org/apache/camel/component/es/ElasticsearchConstants.html#PARAM_OPERATION) | 
The operation that the producer performs. It replaces the operation option. A request of the Elasticsearch Java API Client in the body sets the operation by its type and replaces both.

Enum values:

-   Index
    
-   Update
    
-   Bulk
    
-   GetById
    
-   MultiGet
    
-   MultiSearch
    
-   Delete
    
-   DeleteIndex
    
-   Search
    
-   Exists
    
-   Ping
    





 |  | ElasticsearchOperation |
| **CamelElasticsearchIndexId** (producer) Constant: [`PARAM_INDEX_ID`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch/latest/org/apache/camel/component/es/ElasticsearchConstants.html#PARAM_INDEX_ID) | The id of the document for Index and Update. If it is not set for Index, Elasticsearch generates the id. |  | String |
| **CamelElasticsearchIndexName** (producer) Constant: [`PARAM_INDEX_NAME`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch/latest/org/apache/camel/component/es/ElasticsearchConstants.html#PARAM_INDEX_NAME) | The name of the index that the operation acts on. It replaces the indexName option. |  | String |
| **CamelElasticsearchDocumentClass** (producer) Constant: [`PARAM_DOCUMENT_CLASS`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch/latest/org/apache/camel/component/es/ElasticsearchConstants.html#PARAM_DOCUMENT_CLASS) | The class to which the documents in the responses of GetById, Update, MultiGet, Search and MultiSearch are deserialized. It replaces the documentClass option. It is used only when the allowDocumentClassFromHeader option is enabled, otherwise it is ignored. | ObjectNode | Class |
| **CamelElasticsearchWaitForActiveShards** (producer) Constant: [`PARAM_WAIT_FOR_ACTIVE_SHARDS`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch/latest/org/apache/camel/component/es/ElasticsearchConstants.html#PARAM_WAIT_FOR_ACTIVE_SHARDS) | The number of active shard copies that Index and Update wait for before they write. It replaces the waitForActiveShards option. |  | Integer |
| **CamelElasticsearchScrollKeepAliveMs** (producer) Constant: [`PARAM_SCROLL_KEEP_ALIVE_MS`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch/latest/org/apache/camel/component/es/ElasticsearchConstants.html#PARAM_SCROLL_KEEP_ALIVE_MS) | The time in milliseconds that Elasticsearch keeps the search context of a scroll alive between two scroll requests. It replaces the scrollKeepAliveMs option. |  | Integer |
| **CamelElasticsearchUseScroll** (producer) Constant: [`PARAM_SCROLL`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch/latest/org/apache/camel/component/es/ElasticsearchConstants.html#PARAM_SCROLL) | Whether Search reads all the hits with the scroll API. It replaces the useScroll option. |  | Boolean |
| **CamelElasticsearchSize** (producer) Constant: [`PARAM_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch/latest/org/apache/camel/component/es/ElasticsearchConstants.html#PARAM_SIZE) | The maximum number of hits that Search returns when the body is JSON text or a Map. It replaces the size option. |  | Integer |
| **CamelElasticsearchFrom** (producer) Constant: [`PARAM_FROM`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch/latest/org/apache/camel/component/es/ElasticsearchConstants.html#PARAM_FROM) | The offset of the first hit that Search returns when the body is JSON text or a Map. It replaces the from option. |  | Integer |
| **CamelElasticsearchEnableDocumentOnlyMode** (producer) Constant: [`PARAM_DOCUMENT_MODE`](https://javadoc.io/doc/org.apache.camel/camel-elasticsearch/latest/org/apache/camel/component/es/ElasticsearchConstants.html#PARAM_DOCUMENT_MODE) | Whether the body of Update is only the partial document to merge into the document. It replaces the enableDocumentOnlyMode option. | false | Boolean |

## Message Body

The message body at each side of the Elasticsearch component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `map`, `list` or `pojo` | 
By the operation, set by the operation option or the CamelElasticsearchOperation header, or by the request of the Elasticsearch client in the body. Index and Update take the document as JSON text, bytes, a stream or a file of it, or a Map or a POJO (written as JSON); text that is not JSON, a List or no body fail. Update expects the Update API form, {"doc": {…​}}, unless enableDocumentOnlyMode is set. GetById and Delete take the id as text, Bulk and MultiGet a List of documents or ids, Search the search request as JSON text or a Map, with its query, size, sort, aggregations and the rest (an object with a single member other than query is the query alone), and DeleteIndex the name of the index as text, used when neither the CamelElasticsearchIndexName header nor indexName is set. Each also takes its request of the Elasticsearch client, or the builder of it, which is sent as it is; MultiSearch takes only those. Exists and Ping do not use the body.

-   With `operation=Index`: `text`, `bytes`, `stream`, `file`, `map` or `pojo`
    
-   With `operation=Update`: `text`, `bytes`, `stream`, `file`, `map` or `pojo`
    
-   With `operation=Bulk`: `list` or `pojo`
    
-   With `operation=GetById`: `text` or `pojo`
    
-   With `operation=MultiGet`: `list` or `pojo`
    
-   With `operation=MultiSearch`: `pojo`
    
-   With `operation=Delete`: `text` or `pojo`
    
-   With `operation=DeleteIndex`: `text` or `pojo`
    
-   With `operation=Search`: `text`, `map` or `pojo`
    
-   With `operation=Exists`: `any`
    
-   With `operation=Ping`: `any`
    





 |
| **Producer output** | `text`, `value`, `pojo`, `list` or `iterator` | 

The id of the document as text for Index and Update. GetById gives the GetResponse of the Elasticsearch client (found() is false for no document), Search the HitsMetadata of the hits, or with useScroll an ElasticsearchScrollRequestIterator of the hits to close after use; the source of a hit is a Jackson ObjectNode unless documentClass is set. MultiGet, MultiSearch and Bulk give a List of the response item of each document or search, Delete the Result enum (Deleted or NotFound), and DeleteIndex, Exists and Ping a Boolean.

-   With `operation=Index`: `text` (`java.lang.String`)
    
-   With `operation=Update`: `text` (`java.lang.String`)
    
-   With `operation=Bulk`: `list`
    
-   With `operation=GetById`: `pojo` (`co.elastic.clients.elasticsearch.core.GetResponse`)
    
-   With `operation=MultiGet`: `list`
    
-   With `operation=MultiSearch`: `list`
    
-   With `operation=Delete`: `value` (`co.elastic.clients.elasticsearch._types.Result`)
    
-   With `operation=DeleteIndex`: `value` (`java.lang.Boolean`)
    
-   With `operation=Search`: `pojo` or `iterator`
    
-   With `operation=Exists`: `value` (`java.lang.Boolean`)
    
-   With `operation=Ping`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).