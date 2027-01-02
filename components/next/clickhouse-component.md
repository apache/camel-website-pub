# ClickHouse

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Write events to [ClickHouse](https://clickhouse.com/), a database for the analysis of very many rows, and run queries on them.

-   **Category**: Database, Big Data
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.22
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/clickhouse.md)
-   **Secrets**: [`password`](#_endpoint_query_option_password)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run clickhouse` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-clickhouse</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-clickhouse-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-clickhouse` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

The first route stores the visits of a website. The second one counts them every minute:

**Java**

```java
from("platform-http:/visits?httpMethodRestrict=POST")
    .to("clickhouse:default.visits?format=JSONEachRow")
    .setBody(constant("stored"));

from("timer:report?period=60000")
    .setBody(constant("SELECT page, count() AS visits FROM visits GROUP BY page"))
    .to("clickhouse:default?operation=query&format=JSONEachRow")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/visits?httpMethodRestrict=POST"/>
    <to uri="clickhouse:default.visits?format=JSONEachRow"/>
    <setBody>
      <constant>stored</constant>
    </setBody>
  </route>
  <route>
    <from uri="timer:report?period=60000"/>
    <setBody>
      <constant>SELECT page, count() AS visits FROM visits GROUP BY page</constant>
    </setBody>
    <to uri="clickhouse:default?operation=query&amp;format=JSONEachRow"/>
    <log message="${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/visits
      parameters:
        httpMethodRestrict: POST
      steps:
        - to:
            uri: clickhouse:default.visits
            parameters:
              format: JSONEachRow
        - setBody:
            expression:
              constant:
                expression: stored

- route:
    from:
      uri: timer:report
      parameters:
        period: 60000
      steps:
        - setBody:
            expression:
              constant:
                expression: "SELECT page, count() AS visits FROM visits GROUP BY page"
        - to:
            uri: clickhouse:default
            parameters:
              operation: query
              format: JSONEachRow
        - log:
            message: "${body}"
```

```bash
camel infra run clickhouse --background
```

It prints the address and the login. Put them into `application.properties`, and make the table:

```properties
camel.component.clickhouse.server-url = http://localhost:8123
camel.component.clickhouse.username = {{env:CLICKHOUSE_USER}}
camel.component.clickhouse.password = {{env:CLICKHOUSE_PASSWORD}}
```

```sql
CREATE TABLE visits (day Date, page String, ms UInt32) ENGINE = MergeTree ORDER BY day
```

```bash
curl -H 'Content-Type: application/json' http://localhost:8080/visits \
  -d '[{"day":"2027-01-02","page":"/home","ms":120}, {"day":"2027-01-02","page":"/shop","ms":80}]'
```

It writes `{"page":"\/home","visits":1}` and a line for the other page. `\/` is the same as `/` in JSON.

-   `default.visits` is the database and the table. A query needs only the database
    
-   The body must already be in the `format`. Without this option, this is `JSONEachRow`: one or more JSON objects, or an array of them
    
-   A field without a column in the table is ignored, without an error
    

## Operations

  
| operation | What it does | The body after it |
| --- | --- | --- |
| `insert` (default) | Writes the body into the table. The body is a text, bytes, a stream or a file | Stays. The header `CamelClickHouseWrittenRows` has the number of rows |
| `query` | Runs the SQL in the body | The result in the `format`. A text for formats such as JSON and CSV, a `byte[]` for formats such as `Parquet` |
| `ping` | Looks if the server answers | `true` or `false`, and the same in the header `CamelClickHousePingOk` |

## Formats

 
| format | What it is |
| --- | --- |
| `JSONEachRow` | A JSON object on a line of its own for each row |
| `JSON` | One JSON object, with the rows and the types of the columns. Good for a query |
| `CSV`, `CSVWithNames` | Without and with the names of the columns on the first line |
| `TSV` | Like CSV, with tabs |
| `Parquet`, `Arrow`, `Avro` | Files of other tools for data |
| `RowBinary`, `Native` | The fast formats of ClickHouse itself |

So a folder with CSV files needs only one line: `from("file:visits").to("clickhouse:default.visits?format=CSVWithNames")`.

## Many Small Messages

ClickHouse is made for few inserts with many rows, and not for many inserts with one row. There are two ways to collect them.

With `asyncInsert=true`, **ClickHouse** collects the rows of all messages, and writes them together. This is the easy way:

 
| Option | What it means |
| --- | --- |
| `asyncInsert=true` | The route goes on when the rows are stored. An error comes back to the route |
| `asyncInsert=true` and `waitForAsyncInsert=false` | The route goes on at once. This is faster, but when the rows have an error, you do not hear about it |

Or **Camel** collects them, here up to 5,000 messages from Kafka or those of two seconds:

**Java**

```java
from("kafka:visits?groupId=analytics")
    .aggregate(constant(true), AggregationStrategies.string("\n"))
        .completionSize(5000).completionTimeout(2000)
        .to("clickhouse:default.visits")
        .log("${header.CamelClickHouseWrittenRows} visits stored")
    .end();
```

**XML**

```xml
<camel>
  <bean name="lines" type="org.apache.camel.processor.aggregate.StringAggregationStrategy">
    <properties>
      <property key="delimiter" value="&#10;"/>
    </properties>
  </bean>
  <route>
    <from uri="kafka:visits?groupId=analytics"/>
    <aggregate aggregationStrategy="lines" completionSize="5000" completionTimeout="2000">
      <correlationExpression>
        <constant>true</constant>
      </correlationExpression>
      <to uri="clickhouse:default.visits"/>
      <log message="${header.CamelClickHouseWrittenRows} visits stored"/>
    </aggregate>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: lines
      type: org.apache.camel.processor.aggregate.StringAggregationStrategy
      properties:
        delimiter: "\n"
- route:
    from:
      uri: kafka:visits
      parameters:
        groupId: analytics
      steps:
        - aggregate:
            aggregationStrategy: lines
            completionSize: 5000
            completionTimeout: "2000"
            correlationExpression:
              constant:
                expression: "true"
            steps:
              - to:
                  uri: clickhouse:default.visits
              - log:
                  message: "${header.CamelClickHouseWrittenRows} visits stored"
```

Each message is one JSON object, and the strategy puts a new line between them. See [Aggregate](eips/aggregate-eip.md) for what happens to the collected messages when the application stops.

## The exact rules

The rest of the page is for looking up.

## Headers That Replace an Option

-   `CamelClickHouseOperation` replaces `operation`, and `CamelClickHouseFormat` replaces `format`
    
-   `CamelClickHouseDatabase` and `CamelClickHouseTable` replace the database and the table, but only with `allowDatabaseAndTableFromHeaders=true`
    

> **Caution**
> With the operation `query`, the body is SQL. Whoever can set these headers can so run any SQL. When messages come from others, and the component that receives them does not remove headers that begin with `Camel`, do it yourself with `removeHeaders("CamelClickHouse*")`.

## Java Objects and Your Own Client

-   A `List` of Java objects works when you have registered their class with `Client.register(Class, TableSchema)`. `batchSize` then sends so many at a time. An empty `List` sends nothing
    
-   A `List` of `Map` does not work. Make JSON of it first, with `marshal`
    
-   When the registry has one `com.clickhouse.client.api.Client`, Camel uses it in place of the address and the login
    
-   The header `CamelClickHouseReadRows` says how many rows the server has read for a query. This is not the number of rows in the result
    

## Look if the Server Works

**Java**

```java
from("timer:check?period=30000")
    .to("clickhouse:default?operation=ping")
    .filter(simple("${body} == false"))
        .log("ClickHouse does not answer")
    .end();
```

**XML**

```xml
<route>
  <from uri="timer:check?period=30000"/>
  <to uri="clickhouse:default?operation=ping"/>
  <filter>
    <simple>${body} == false</simple>
    <log message="ClickHouse does not answer"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:check
      parameters:
        period: 30000
      steps:
        - to:
            uri: clickhouse:default
            parameters:
              operation: ping
        - filter:
            expression:
              simple:
                expression: "${body} == false"
            steps:
              - log:
                  message: "ClickHouse does not answer"
```

## URI format

```
clickhouse:database.table[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (14) | [Component Options](#_generated_component) (8) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The ClickHouse endpoint is configured using URI syntax:

```
clickhouse:database
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **database** (producer) | **Required** The ClickHouse database that inserts and queries run in. A table may also be given in the path, as database.table. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **asyncInsert** (producer) | Whether an insert uses the asynchronous inserts of ClickHouse (the async\_insert setting): the server buffers the data and writes it to the table later, together with the data of other inserts. | false | boolean |
| **batchSize** (producer) | The client-side batch size for insert operations when the message body is a List. When greater than 0, the list is split into batches of this size and each batch is sent as a separate insert. A value of 0 (default) inserts the whole list in a single call. | 0 | int |
| **compression** (producer) | Whether the client compresses the body of each request it sends (the data of an insert, the SQL of a query) in the ClickHouse compressed block format, with ZSTD, the default compression method of the client. Not used when a shared client is set on the component. | false | boolean |
| **format** (producer) | The ClickHouse data format of the data that an insert sends and of the result of a query, such as JSONEachRow, CSV, TSV, RowBinary or Parquet. The value is the name of a constant of the ClickHouseFormat enum of the client, and is case-sensitive. Not used when the body of an insert is a List, as the client then sends the objects as RowBinary. | JSONEachRow | String |
| **operation** (producer) | 
The operation to perform: insert writes the message body to the table, query runs the SQL statement of the message body and returns its result, and ping checks that the server answers.

Enum values:

-   INSERT
    
-   QUERY
    
-   PING
    





 | INSERT | ClickHouseOperation |
| **serverUrl** (producer) | The URL of the ClickHouse HTTP interface, with scheme and port, such as [http://localhost:8123](http://localhost:8123) (the port is required). Required unless a shared client is set on the component (or autowired from the registry), which is then used instead. |  | String |
| **table** (producer) | The table that an insert writes to. Can also be given in the path as database.table, or per message with the CamelClickHouseTable header when allowDatabaseAndTableFromHeaders is enabled. Not used by query and ping. |  | String |
| **waitForAsyncInsert** (producer) | When asyncInsert is enabled, whether the server answers the insert only after the buffered data is written to the table (the wait\_for\_async\_insert setting). When false, the server answers as soon as the data is buffered, and does not report an error that happens when the data is written later. | true | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowDatabaseAndTableFromHeaders** (security) | Whether to allow overriding the database and the table of the endpoint with the CamelClickHouseDatabase and CamelClickHouseTable headers. Disabled by default; enable it only when the header source is trusted, since it lets a message choose the database that an insert or a query runs in and the table that an insert writes to. | false | boolean |
| **password** (security) | The password of the ClickHouse user. Empty when not set. Not used when a shared client is set on the component. |  | String |
| **ssl** (security) | Whether to connect over HTTPS: the http:// scheme of serverUrl (or a URL without scheme) is changed to https://, but the port is not, so serverUrl must give the HTTPS port of the server (such as 8443). A serverUrl that starts with https:// uses HTTPS also when this option is false. The client checks the server certificate and host name against the default trust store of the JVM. Not used when a shared client is set on the component. | false | boolean |
| **username** (security) | The name of the ClickHouse user. The client sends it with the password in HTTP basic authentication on each request. Not used when a shared client is set on the component. | default | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.clickhouse.`

All 8 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **client** (producer) | **Autowired** The shared ClickHouse client (com.clickhouse.client.api.Client) that all the endpoints of this component use, for settings this component has no option for (such as a trust store or timeouts). An insert of a List body needs it, as the class of the objects must be registered on it with Client.register(Class, TableSchema). When set, the endpoints do not create their own client, and the serverUrl, username, password, ssl and compression options are not used. |  | Client |
| **compression** (producer) | Whether the client compresses the body of each request it sends (the data of an insert, the SQL of a query) in the ClickHouse compressed block format, with ZSTD, the default compression method of the client. Not used when a shared client is set. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **serverUrl** (producer) | The URL of the ClickHouse HTTP interface, with scheme and port, such as [http://localhost:8123](http://localhost:8123) (the port is required). Used by every endpoint that does not set its own serverUrl. Not used when a shared client is set. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **password** (security) | The password of the ClickHouse user. Empty when not set. Not used when a shared client is set. |  | String |
| **ssl** (security) | Whether to connect over HTTPS: the http:// scheme of serverUrl (or a URL without scheme) is changed to https://, but the port is not, so serverUrl must give the HTTPS port of the server (such as 8443). A serverUrl that starts with https:// uses HTTPS also when this option is false. The client checks the server certificate and host name against the default trust store of the JVM. Not used when a shared client is set. | false | boolean |
| **username** (security) | The name of the ClickHouse user. The client sends it with the password in HTTP basic authentication on each request. Not used when a shared client is set. | default | String |

## Message Headers

The ClickHouse component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelClickHouseOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-clickhouse/latest/org/apache/camel/component/clickhouse/ClickHouseConstants.html#OPERATION) | Overrides the operation configured on the endpoint: insert, query or ping (in any case). |  | String |
| **CamelClickHouseDatabase** (producer) Constant: [`DATABASE`](https://javadoc.io/doc/org.apache.camel/camel-clickhouse/latest/org/apache/camel/component/clickhouse/ClickHouseConstants.html#DATABASE) | Overrides the target database configured on the endpoint. This header is ignored unless the endpoint enables allowDatabaseAndTableFromHeaders=true (disabled by default). |  | String |
| **CamelClickHouseTable** (producer) Constant: [`TABLE`](https://javadoc.io/doc/org.apache.camel/camel-clickhouse/latest/org/apache/camel/component/clickhouse/ClickHouseConstants.html#TABLE) | Overrides the target table configured on the endpoint. This header is ignored unless the endpoint enables allowDatabaseAndTableFromHeaders=true (disabled by default). |  | String |
| **CamelClickHouseFormat** (producer) Constant: [`FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-clickhouse/latest/org/apache/camel/component/clickhouse/ClickHouseConstants.html#FORMAT) | Overrides the data format configured on the endpoint. The value is the name of a constant of the ClickHouseFormat enum of the client, such as JSONEachRow, and is case-sensitive. |  | String |
| **CamelClickHouseWrittenRows** (producer) Constant: [`WRITTEN_ROWS`](https://javadoc.io/doc/org.apache.camel/camel-clickhouse/latest/org/apache/camel/component/clickhouse/ClickHouseConstants.html#WRITTEN_ROWS) | The number of rows that an insert wrote, as reported by the server. When batchSize splits a List body, the sum of all the batches. |  | long |
| **CamelClickHouseReadRows** (producer) Constant: [`READ_ROWS`](https://javadoc.io/doc/org.apache.camel/camel-clickhouse/latest/org/apache/camel/component/clickhouse/ClickHouseConstants.html#READ_ROWS) | The number of rows the server read (scanned) to run a query operation. This is not the number of rows in the result: with a WHERE or a LIMIT it is usually more. |  | long |
| **CamelClickHousePingOk** (producer) Constant: [`PING_OK`](https://javadoc.io/doc/org.apache.camel/camel-clickhouse/latest/org/apache/camel/component/clickhouse/ClickHouseConstants.html#PING_OK) | The result of a ping, also set as the message body: true when the server answered a SELECT 1 query, false when the query failed for any reason (the ping does not throw an exception). |  | boolean |

## Message Body

The message body at each side of the ClickHouse component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `list` | 
The rows to insert, in the format option (JSONEachRow: one JSON object per line), as text, bytes, a stream or a file; or a List of objects whose class is registered on the Client. A Map or a List of Maps fails: marshal it first. Query takes the SQL statement.

-   With `operation=QUERY`: `text`, `bytes`, `stream` or `file`
    
-   With `operation=PING`: `any`
    





 |
| **Producer output** | `unchanged` | 

Insert leaves the body unchanged, with the count in the CamelClickHouseWrittenRows header. Query gives the result in the format option: a String for text formats (JSONEachRow: one JSON object per line), a byte\[\] for binary formats such as RowBinary, Native or Parquet. Ping gives a Boolean. The CamelClickHouseOperation header overrides the operation.

-   With `operation=QUERY`: `text` or `bytes`
    
-   With `operation=PING`: `value` (`java.lang.Boolean`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).