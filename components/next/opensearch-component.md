# OpenSearch

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Save JSON documents in [OpenSearch](https://opensearch.org/) and search them. The component uses the OpenSearch Java client, version 3.

> **Tip**
> For Elasticsearch, use the [Elasticsearch](elasticsearch-component.md) component. Both work in the same way.

-   **Category**: Search, Monitoring
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/opensearch.md), [Quarkus](../../camel-quarkus/next/reference/extensions/opensearch.md) (JVM only)
-   **Secrets**: [`apiKey`](#_component_option_apiKey), [`password`](#_component_option_password), [`user`](#_component_option_user)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run opensearch` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-opensearch</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-opensearch-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-opensearch</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-opensearch` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (24) | [Component Options](#_generated_component) (17) | [Message Headers](#_generated_headers) (9) | [Message Body](#_generated_body)

## Example

This route saves an order in the index `orders`, and reads it again:

**Java**

```java
from("timer:order?repeatCount=1")
    .setHeader("CamelOpensearchIndexId", constant("1"))
    .setBody(constant("{\"item\": \"mug\", \"price\": 9}"))
    .to("opensearch:shop?operation=Index&indexName=orders")
    .to("opensearch:shop?operation=GetById&indexName=orders")
    .log("Saved: ${body.source}");
```

**XML**

```xml
<route>
  <from uri="timer:order?repeatCount=1"/>
  <setHeader name="CamelOpensearchIndexId">
    <constant>1</constant>
  </setHeader>
  <setBody>
    <constant>{"item": "mug", "price": 9}</constant>
  </setBody>
  <to uri="opensearch:shop?operation=Index&amp;indexName=orders"/>
  <to uri="opensearch:shop?operation=GetById&amp;indexName=orders"/>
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
            name: CamelOpensearchIndexId
            expression:
              constant:
                expression: "1"
        - setBody:
            expression:
              constant:
                expression: '{"item": "mug", "price": 9}'
        - to:
            uri: opensearch:shop
            parameters:
              operation: Index
              indexName: orders
        - to:
            uri: opensearch:shop
            parameters:
              operation: GetById
              indexName: orders
        - log:
            message: "Saved: ${body.source}"
```

The body of `Index` is the JSON of the document. The id comes from the header `CamelOpensearchIndexId`; without it, OpenSearch makes one. After `Index`, the new body is the id, and this is what `GetById` needs.

The name after `opensearch:`, here `shop`, is only used in the log. The connection is in `application.properties`:

```properties
camel.component.opensearch.host-addresses = localhost:9200
```

To try it, start OpenSearch with the Camel CLI. It needs Docker or Podman:

```bash
camel infra run opensearch --background
camel run orders.camel.yaml application.properties
```

The second command logs `Saved: {"item":"mug","price":9}`.

## Connect and Log In

Set the connection once, on the component. `host-addresses` can have several nodes with a comma between them, each as `host:port` **without** `https://`:

```properties
camel.component.opensearch.host-addresses = os1:9200,os2:9200
camel.component.opensearch.enable-ssl = true
camel.component.opensearch.user = orders
camel.component.opensearch.password = {{env:SEARCH_PASSWORD}}
```

With `enable-ssl`, Java must know the CA that signed the certificate of the server. For a CA of your own, add its certificate with `certificate-path`, such as `file:/etc/certs/ca.crt`.

Since OpenSearch 3.7, the Security plugin also has API keys. Use the token that OpenSearch shows when you create it. It starts with `os_`:

```properties
camel.component.opensearch.host-addresses = os1.example.com:9200
camel.component.opensearch.enable-ssl = true
camel.component.opensearch.api-key = {{env:SEARCH_API_KEY}}
```

Use the key, or the user and password, but not both: this fails at startup. Camel sends the login only to the nodes of `host-addresses`, and to the nodes that the sniffer finds.

> **Note**
> A key that saves documents needs the cluster permission `indices:data/write/bulk`, besides the permissions for the index. OpenSearch handles each saved document as a bulk request.

To make the connection yourself, set an `org.opensearch.client.RestClient` as the option `client` of the component. The options of this section are then not used.

> **Note**
> With `enable-sniffer`, Camel asks the server for the addresses of all nodes, and then uses these. They must be reachable from your application. With a server in Docker, they are often not, and then all requests fail.

### Two Servers in One Application

An endpoint can have a client of its own, with the option `openSearchClient`. It wins over the connection of the component:

**Java**

```java
from("direct:copy")
    .to("opensearch:old?operation=GetById&indexName=orders"
        + "&openSearchClient=#oldCluster")
    .setHeader("CamelOpensearchIndexId", simple("${body.id}"))
    .setBody(simple("${body.source}"))
    .to("opensearch:new?operation=Index&indexName=orders"
        + "&openSearchClient=#newCluster");
```

**XML**

```xml
<route>
  <from uri="direct:copy"/>
  <to uri="opensearch:old?operation=GetById&amp;indexName=orders&amp;openSearchClient=#oldCluster"/>
  <setHeader name="CamelOpensearchIndexId">
    <simple>${body.id}</simple>
  </setHeader>
  <setBody>
    <simple>${body.source}</simple>
  </setBody>
  <to uri="opensearch:new?operation=Index&amp;indexName=orders&amp;openSearchClient=#newCluster"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:copy
      steps:
        - to:
            uri: opensearch:old
            parameters:
              operation: GetById
              indexName: orders
              openSearchClient: "#oldCluster"
        - setHeader:
            name: CamelOpensearchIndexId
            expression:
              simple:
                expression: "${body.id}"
        - setBody:
            expression:
              simple:
                expression: "${body.source}"
        - to:
            uri: opensearch:new
            parameters:
              operation: Index
              indexName: orders
              openSearchClient: "#newCluster"
```

`oldCluster` and `newCluster` are beans of the type `org.opensearch.client.opensearch.OpenSearchClient`:

_Java-only: the two clients_

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.PropertyInject;
import org.apache.hc.core5.http.HttpHost;
import org.opensearch.client.json.jackson.JacksonJsonpMapper;
import org.opensearch.client.opensearch.OpenSearchClient;
import org.opensearch.client.transport.httpclient5.ApacheHttpClient5TransportBuilder;

public class Clusters {

    @BindToRegistry
    public OpenSearchClient oldCluster(@PropertyInject("old.host") String host) {
        return client(host);
    }

    @BindToRegistry
    public OpenSearchClient newCluster(@PropertyInject("new.host") String host) {
        return client(host);
    }

    private OpenSearchClient client(String host) {
        return new OpenSearchClient(ApacheHttpClient5TransportBuilder
                .builder(new HttpHost("http", host, 9200))
                .setMapper(new JacksonJsonpMapper())
                .build());
    }
}
```

Camel does not close these clients. Your application does it, when it no longer needs them.

## Operations

Set the operation with the option `operation`, and the index with `indexName`. The headers `CamelOpensearchOperation` and `CamelOpensearchIndexName` win over them.

  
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
    .setHeader("CamelOpensearchIndexId", simple("${header.orderId}"))
    .setBody(constant("{\"doc\": {\"price\": 8}}"))
    .to("opensearch:shop?operation=Update&indexName=orders");
```

**XML**

```xml
<route>
  <from uri="direct:new-price"/>
  <setHeader name="CamelOpensearchIndexId">
    <simple>${header.orderId}</simple>
  </setHeader>
  <setBody>
    <constant>{"doc": {"price": 8}}</constant>
  </setBody>
  <to uri="opensearch:shop?operation=Update&amp;indexName=orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:new-price
      steps:
        - setHeader:
            name: CamelOpensearchIndexId
            expression:
              simple:
                expression: "${header.orderId}"
        - setBody:
            expression:
              constant:
                expression: '{"doc": {"price": 8}}'
        - to:
            uri: opensearch:shop
            parameters:
              operation: Update
              indexName: orders
```

The body is the same as for the Update API of OpenSearch, so it can have a script too. To send only the fields, as in `{"price": 8}`, set `camel.component.opensearch.enable-document-only-mode = true`.

`Update` fails when there is no document with this id.

## Search

The body is the JSON of a search request. The result has the number of documents, and the documents:

**Java**

```java
from("direct:find")
    .setBody(simple("""
        {"query": {"match":
          {"item": "${escape(json,${header.item})}"}}}"""))
    .to("opensearch:shop?operation=Search&indexName=orders&size=50")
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
  <to uri="opensearch:shop?operation=Search&amp;indexName=orders&amp;size=50"/>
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
            uri: opensearch:shop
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

-   **You get 10 documents** when you do not set `size`. To read on, set `from`, or read [all of them](#_all_documents_of_a_large_result). The headers `CamelOpensearchSize` and `CamelOpensearchFrom` win over the options, and these win over the query.
    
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
    .to("opensearch:shop?operation=GetById&indexName=orders")
    .transformDataType("opensearch:application-json");
```

**XML**

```xml
<route>
  <from uri="platform-http:/orders/{id}?httpMethodRestrict=GET"/>
  <setBody>
    <header>id</header>
  </setBody>
  <to uri="opensearch:shop?operation=GetById&amp;indexName=orders"/>
  <transformDataType toType="opensearch:application-json"/>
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
            uri: opensearch:shop
            parameters:
              operation: GetById
              indexName: orders
        - transformDataType:
            toType: opensearch:application-json
```

The answer is JSON with the id, the index and the document (in `_source`), and the `Content-Type` is `application/json`. It works for the results of `GetById`, `MultiGet`, `Search`, `MultiSearch` and `Bulk`. Other results, such as an id or `true`, stay as they are.

For only the document, use `${body.source}` as the body instead.

### All Documents of a Large Result

With `useScroll=true`, `Search` reads all documents, and not only the first 10. Use a [Split](eips/split-eip.md) with `streaming`, so that only a part of them is in memory:

**Java**

```java
from("direct:export")
    .setBody(constant("{\"query\": {\"match_all\": {}}}"))
    .to("opensearch:shop?operation=Search&indexName=orders"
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
  <to uri="opensearch:shop?operation=Search&amp;indexName=orders&amp;useScroll=true&amp;size=500"/>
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
            uri: opensearch:shop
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

In Java, the body is an `OpensearchScrollRequestIterator`. When you do not read it to the end, close it:

_Java-only: read some of the documents_

```java
String query = """
        {"query": {"match": {"item": "mug"}}}""";
try (var hits = template.requestBody("direct:scroll", query,
        OpensearchScrollRequestIterator.class)) {
    while (hits.hasNext()) {
        // use hits.next(), and stop when you like
    }
}
```

### Documents as Objects of Your Class

Set `documentClass=com.foo.Order` on the endpoint, and `${body.source}` is an `Order`, also in the hits of a search. Without it, it is a Jackson `ObjectNode`. To save an `Order`, use it as the body of `Index`.

The header `CamelOpensearchDocumentClass` is ignored, unless you set `allowDocumentClassFromHeader=true`. Do this only when nobody from outside can send this header.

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
        .to("opensearch:shop?operation=Bulk&indexName=orders")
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
      <to uri="opensearch:shop?operation=Bulk&amp;indexName=orders"/>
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
                  uri: opensearch:shop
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
> `Bulk` does **not** fail when OpenSearch refuses some of the documents. The route goes on, and the others are saved. So look at the `error` of each result, as above.

The documents get new ids. When the same file is read twice, the documents are saved twice. For ids of your own, or to change and delete documents too, build the list in Java:

_Java-only: save one document with an id, and delete another_

```java
import java.util.List;

import org.opensearch.client.opensearch.core.bulk.DeleteOperation;
import org.opensearch.client.opensearch.core.bulk.IndexOperation;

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

The body can also be a request of the OpenSearch Java client, or its builder, such as a `SearchRequest`. The request then sets the operation. `MultiSearch`, with several queries at once, only works this way:

_Java-only: two queries in one request_

```java
import org.apache.camel.builder.RouteBuilder;
import org.opensearch.client.opensearch.core.MsearchRequest;
import org.opensearch.client.opensearch.core.msearch.RequestItem;

public class TwoSearches extends RouteBuilder {

    @Override
    public void configure() {
        from("direct:two-searches")
            .process(e -> e.getMessage().setBody(
                new MsearchRequest.Builder()
                    .searches(find("mug"), find("pen")).build()))
            .to("opensearch:shop?operation=MultiSearch")
            .log("Mugs: ${body[0].result.hits.total.value}");
    }

    private static RequestItem find(String item) {
        return RequestItem.of(r -> r
            .header(h -> h.index("orders"))
            .body(b -> b.query(q -> q.match(
                m -> m.field("item").query(v -> v.stringValue(item))))));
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

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The OpenSearch endpoint is configured using URI syntax:

```
opensearch:clusterName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clusterName** (producer) | **Required** The name of the OpenSearch cluster. The producer uses it only in its log messages: the hostAddresses option, the client option of the component or the openSearchClient option sets the nodes to connect to. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionTimeout** (producer) | The connect timeout in milliseconds: the longest time that the client waits to establish the connection to a node. Not used when the client option of the component or the openSearchClient option is set. | 30000 | int |
| **disconnect** (producer) | Whether the producer creates the client for each exchange and closes it when the exchange is done, instead of keeping one client from its start to its stop. Not used when the client option of the component or the openSearchClient option is set. | false | boolean |
| **from** (producer) | The offset of the first hit that Search returns when the body is JSON text or a Map. It replaces the from of the body, and the CamelOpensearchFrom header replaces this option. |  | Integer |
| **hostAddresses** (producer) | The comma-separated list of the nodes to connect to, each as host:port or \[host\]:port for IPv6, for example os1:9200,os2:9200. The port is 9200 if not set, and the scheme is https when enableSSL is set. Required unless the client option of the component or the openSearchClient option is set. |  | String |
| **indexName** (producer) | The name of the index that the operation acts on. Bulk uses it as the default index of its operations, and DeleteIndex deletes this index instead of the one named by the body. The CamelOpensearchIndexName header replaces this option, and a request of the OpenSearch Java client in the body keeps its own index. |  | String |
| **maxRetryTimeout** (producer) | **Deprecated** Deprecated: this option has no effect. It was used by the old low-level REST client and is ignored by the current client. Deprecation note: This option has no effect and is ignored by the current client. | 30000 | int |
| **operation** (producer) | 
The operation that the producer performs. The CamelOpensearchOperation header replaces this option. A request of the OpenSearch Java client in the body, such as an IndexRequest or a SearchRequest, sets the operation by its type and replaces both.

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
    





 |  | OpensearchOperation |
| **scrollKeepAliveMs** (producer) | The time in milliseconds that OpenSearch keeps the search context of a scroll alive between two scroll requests, when useScroll is set. The CamelOpensearchScrollKeepAliveMs header replaces this option. | 60000 | int |
| **size** (producer) | The maximum number of hits that Search returns when the body is JSON text or a Map. It replaces the size of the body, and the CamelOpensearchSize header replaces this option. |  | Integer |
| **socketTimeout** (producer) | The socket timeout in milliseconds: the longest time that the client waits for data from a node before the request fails. Not used when the client option of the component or the openSearchClient option is set. | 30000 | int |
| **useScroll** (producer) | Whether Search reads all the hits with the scroll API. The body is then an OpensearchScrollRequestIterator of the hits, which sends the scroll requests while it is read and is to be closed after use. The CamelOpensearchUseScroll header replaces this option. | false | boolean |
| **waitForActiveShards** (producer) | The number of active shard copies that Index and Update wait for before they write. The default of 1 waits only for the primary shard. The CamelOpensearchWaitForActiveShards header replaces this option. | 1 | int |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowDocumentClassFromHeader** (advanced) | Whether the CamelOpensearchDocumentClass header, when set, is used instead of the documentClass option as the class to use when deserializing the documents. The header is ignored by default. Enable it only when the routes control the value of the header. | false | boolean |
| **documentClass** (advanced) | The class to use when deserializing the documents. The CamelOpensearchDocumentClass header replaces this option when allowDocumentClassFromHeader is enabled. | ObjectNode | Class |
| **enableSniffer** (advanced) | Whether to start the Sniffer of the OpenSearch REST client, which reads the nodes of the cluster from its Nodes Info API at an interval and updates the nodes that the client uses. The nodes it finds get the scheme of the configured hosts: https when enableSSL is set. Not used when the client option of the component or the openSearchClient option is set. | false | boolean |
| **hostnameVerifier** (advanced) | The HostnameVerifier to use for the HTTPS connections, when enableSSL is set. By default none is set, and the HTTP client checks the host name itself. |  | HostnameVerifier |
| **openSearchClient** (advanced) | **Autowired** To use an existing org.opensearch.client.opensearch.OpenSearchClient for this endpoint. It takes precedence over the client and openSearchClient options of the component. The hostAddresses, timeout, SSL, sniffer and disconnect options are then not used. The application is responsible for closing the client. |  | OpenSearchClient |
| **sniffAfterFailureDelay** (advanced) | The delay in milliseconds before the Sniffer reads the nodes of the cluster after a failed request, when enableSniffer is set. The sniffer schedules a read after the delay, in addition to its regular interval. | 60000 | int |
| **snifferInterval** (advanced) | The interval in milliseconds between two reads of the nodes of the cluster, when enableSniffer is set. It must be greater than 0. | 300000 | int |
| **certificatePath** (security) | The CA certificate, in X.509 format, that the client trusts for the HTTPS connections to the OpenSearch cluster. It is loaded from the classpath by default, or with the prefix classpath:, file: or http:. It needs enableSSL, and sslContextParameters takes precedence. |  | String |
| **enableSSL** (security) | Whether to connect to the nodes of hostAddresses with HTTPS instead of HTTP. The default SSLContext of the JVM is used unless sslContextParameters or certificatePath is set. | false | boolean |
| **sslContextParameters** (security) | To configure security using SSLContextParameters, which sets the protocols, cipher suites, named groups and signature schemes of the HTTPS connection. It takes precedence over certificatePath, and it needs enableSSL. |  | SSLContextParameters |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.opensearch.`

All 17 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionTimeout** (producer) | The connect timeout in milliseconds: the longest time that the client waits to establish the connection to a node. Not used when the client or openSearchClient option is set. | 30000 | int |
| **hostAddresses** (producer) | The comma-separated list of the nodes to connect to, each as host:port or \[host\]:port for IPv6, for example os1:9200,os2:9200. The port is 9200 if not set, and the scheme is https when enableSSL is set. Required unless the client or openSearchClient option is set. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxRetryTimeout** (producer) | **Deprecated** Deprecated: this option has no effect. It was used by the old low-level REST client and is ignored by the current client. | 30000 | int |
| **socketTimeout** (producer) | The socket timeout in milliseconds: the longest time that the client waits for data from a node before the request fails. Not used when the client or openSearchClient option is set. | 30000 | int |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **client** (advanced) | **Autowired** To use an existing org.opensearch.client.RestClient, shared by all the endpoints of the component, instead of a client that each producer creates. The hostAddresses, timeout, authentication, SSL, sniffer and disconnect options are then not used, and the producers do not close the client. The openSearchClient option takes precedence over it. |  | RestClient |
| **enableSniffer** (advanced) | Whether to start the Sniffer of the OpenSearch REST client, which reads the nodes of the cluster from its Nodes Info API at an interval and updates the nodes that the client uses. The nodes it finds get the scheme of the configured hosts: https when enableSSL is set. Not used when the client or openSearchClient option is set. | false | boolean |
| **openSearchClient** (advanced) | **Autowired** To use an existing org.opensearch.client.opensearch.OpenSearchClient, shared by all the endpoints of the component that do not set their own, instead of a client that each producer creates. It takes precedence over the client option. The hostAddresses, timeout, authentication, SSL, sniffer and disconnect options are then not used, and the producers do not close the client. |  | OpenSearchClient |
| **sniffAfterFailureDelay** (advanced) | The delay in milliseconds before the Sniffer reads the nodes of the cluster after a failed request, when enableSniffer is set. The sniffer schedules a read after the delay, in addition to its regular interval. | 60000 | int |
| **snifferInterval** (advanced) | The interval in milliseconds between two reads of the nodes of the cluster, when enableSniffer is set. It must be greater than 0. | 300000 | int |
| **apiKey** (security) | API key to authenticate with, sent in the Authorization header instead of a user and password: the token OpenSearch returns when the key is created (it starts with os\_), as is. API keys need OpenSearch 3.7 or newer. The key is only sent to the configured hosts and the nodes found by the sniffer. Not used when the client or openSearchClient option is set. |  | String |
| **enableSSL** (security) | Whether to connect to the nodes of hostAddresses with HTTPS instead of HTTP. The default SSLContext of the JVM is used unless sslContextParameters, or the certificatePath option of the endpoint, is set. | false | boolean |
| **password** (security) | The password for HTTP basic authentication to the nodes, used only together with user. Not used when the client or openSearchClient option is set. |  | String |
| **sslContextParameters** (security) | To configure security using SSLContextParameters, which sets the protocols, cipher suites, named groups and signature schemes of the HTTPS connection. It takes precedence over the certificatePath option of the endpoint, and it needs enableSSL. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Whether to use the global SSLContextParameters of the CamelContext for an endpoint that has no sslContextParameters. | false | boolean |
| **user** (security) | The user name for HTTP basic authentication to the nodes, used only together with password. It cannot be combined with apiKey. Not used when the client or openSearchClient option is set. |  | String |

## Message Headers

The OpenSearch component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelOpensearchOperation** (producer) Constant: [`PARAM_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_OPERATION) | 
The operation that the producer performs. It replaces the operation option. A request of the OpenSearch Java client in the body sets the operation by its type and replaces both.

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
    





 |  | OpensearchOperation |
| **CamelOpensearchIndexId** (producer) Constant: [`PARAM_INDEX_ID`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_INDEX_ID) | The id of the document for Index and Update. If it is not set for Index, OpenSearch generates the id. |  | String |
| **CamelOpensearchIndexName** (producer) Constant: [`PARAM_INDEX_NAME`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_INDEX_NAME) | The name of the index that the operation acts on. It replaces the indexName option. |  | String |
| **CamelOpensearchDocumentClass** (producer) Constant: [`PARAM_DOCUMENT_CLASS`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_DOCUMENT_CLASS) | The fully qualified name of the class of the document to unmarshal. It is used only when the allowDocumentClassFromHeader option is enabled, otherwise it is ignored. | ObjectNode | Class |
| **CamelOpensearchWaitForActiveShards** (producer) Constant: [`PARAM_WAIT_FOR_ACTIVE_SHARDS`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_WAIT_FOR_ACTIVE_SHARDS) | The number of active shard copies that Index and Update wait for before they write. It replaces the waitForActiveShards option. |  | Integer |
| **CamelOpensearchScrollKeepAliveMs** (producer) Constant: [`PARAM_SCROLL_KEEP_ALIVE_MS`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_SCROLL_KEEP_ALIVE_MS) | The time in milliseconds that OpenSearch keeps the search context of a scroll alive between two scroll requests. It replaces the scrollKeepAliveMs option. |  | Integer |
| **CamelOpensearchUseScroll** (producer) Constant: [`PARAM_SCROLL`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_SCROLL) | Whether Search reads all the hits with the scroll API. It replaces the useScroll option. The body is then an OpensearchScrollRequestIterator of the hits, to be closed after use. |  | Boolean |
| **CamelOpensearchSize** (producer) Constant: [`PARAM_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_SIZE) | The maximum number of hits that Search returns when the body is JSON text or a Map. It replaces the size option. |  | Integer |
| **CamelOpensearchFrom** (producer) Constant: [`PARAM_FROM`](https://javadoc.io/doc/org.apache.camel/camel-opensearch/latest/org/apache/camel/component/opensearch/OpensearchConstants.html#PARAM_FROM) | The offset of the first hit that Search returns when the body is JSON text or a Map. It replaces the from option. |  | Integer |

## Message Body

The message body at each side of the OpenSearch component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `map`, `list` or `pojo` | 
By the operation, set by the operation option or the CamelOpensearchOperation header, or by the request of the OpenSearch client in the body. Index and Update take the document as JSON text, bytes, a stream or a file of it, or a Map or a POJO (written as JSON); text that is not JSON, a List or no body fail. Update takes the partial document, or the Update API form {"doc": {…​}}. GetById and Delete take the id as text, Bulk and MultiGet a List of documents or ids, Search the search request as JSON text or a Map, with its query, size, sort, aggregations and the rest (an object with a single member other than query is the query alone), and DeleteIndex the name of the index as text, used when neither the CamelOpensearchIndexName header nor indexName is set. Each also takes its request of the OpenSearch client, or the builder of it, which is sent as it is; MultiSearch takes only those. Exists and Ping do not use the body.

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

The id of the document as text for Index and Update. GetById gives the GetResponse of the OpenSearch client (found() is false for no document), Search the HitsMetadata of the hits, or with useScroll an OpensearchScrollRequestIterator of the hits to close after use; the source of a hit is a Jackson ObjectNode unless documentClass is set. MultiGet, MultiSearch and Bulk give a List of the response item of each document or search, Delete the Result enum (Deleted or NotFound), and DeleteIndex, Exists and Ping a Boolean.

-   With `operation=Index`: `text` (`java.lang.String`)
    
-   With `operation=Update`: `text` (`java.lang.String`)
    
-   With `operation=Bulk`: `list`
    
-   With `operation=GetById`: `pojo` (`org.opensearch.client.opensearch.core.GetResponse`)
    
-   With `operation=MultiGet`: `list`
    
-   With `operation=MultiSearch`: `list`
    
-   With `operation=Delete`: `value` (`org.opensearch.client.opensearch._types.Result`)
    
-   With `operation=DeleteIndex`: `value` (`java.lang.Boolean`)
    
-   With `operation=Search`: `pojo` or `iterator`
    
-   With `operation=Exists`: `value` (`java.lang.Boolean`)
    
-   With `operation=Ping`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).