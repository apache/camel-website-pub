# DuckDB

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Analyze data with SQL in a database that runs inside your application: [DuckDB](https://duckdb.org/). It reads CSV, Parquet and JSON files very fast, and needs no server.

-   **Category**: Database, Big Data
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.22
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/duckdb.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-duckdb</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-duckdb-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-duckdb` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

The first route loads each CSV file of the folder `incoming` into a table. The second one sums up the sales every minute:

**Java**

```java
from("timer:init?repeatCount=1")
    .to("duckdb:shop.db"
        + "?query=CREATE TABLE IF NOT EXISTS sales (day DATE, region VARCHAR, amount INTEGER)");

from("file:incoming?includeExt=csv&initialDelay=3000")
    .to("duckdb:shop.db?operation=copy&table=sales");

from("timer:report?period=60000&delay=5000")
    .to("duckdb:shop.db?operation=query"
        + "&query=SELECT region, sum(amount) AS total FROM sales GROUP BY region")
    .split(simple("${body}"))
        .log("${body[region]}: ${body[total]}")
    .end();
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:init?repeatCount=1"/>
    <to uri="duckdb:shop.db?query=CREATE TABLE IF NOT EXISTS sales (day DATE, region VARCHAR, amount INTEGER)"/>
  </route>
  <route>
    <from uri="file:incoming?includeExt=csv&amp;initialDelay=3000"/>
    <to uri="duckdb:shop.db?operation=copy&amp;table=sales"/>
  </route>
  <route>
    <from uri="timer:report?period=60000&amp;delay=5000"/>
    <to uri="duckdb:shop.db?operation=query&amp;
             query=SELECT region, sum(amount) AS total FROM sales GROUP BY region"/>
    <split>
      <simple>${body}</simple>
      <log message="${body[region]}: ${body[total]}"/>
    </split>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:init
      parameters:
        repeatCount: 1
      steps:
        - to:
            uri: duckdb:shop.db
            parameters:
              query: CREATE TABLE IF NOT EXISTS sales (day DATE, region VARCHAR, amount INTEGER)

- route:
    from:
      uri: file:incoming
      parameters:
        includeExt: csv
        initialDelay: 3000
      steps:
        - to:
            uri: duckdb:shop.db
            parameters:
              operation: copy
              table: sales

- route:
    from:
      uri: timer:report
      parameters:
        period: 60000
        delay: 5000
      steps:
        - to:
            uri: duckdb:shop.db
            parameters:
              operation: query
              query: SELECT region, sum(amount) AS total FROM sales GROUP BY region
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body[region]}: ${body[total]}"
```

To try it, save this as `incoming/january.csv`:

```text
day,region,amount
2027-01-01,north,10
2027-01-01,south,5
2027-01-02,north,7
```

It writes `north: 17` and `south: 5`.

-   `shop.db` is a file that DuckDB makes. With `duckdb::memory:`, the data is in memory only
    
-   The names of the columns in the file are not important, but their order is
    

## Operations

  
| operation | What it does | The body after it |
| --- | --- | --- |
| `execute` (default) | Runs SQL without a result, such as `CREATE TABLE` or `UPDATE` | The number of changed rows |
| `query` | Runs a `SELECT` | A `List` with a `Map` for each row |
| `insert` | Writes the rows in the body into the `table`. The body is a `List` of `Map` | The number of rows |
| `copy` | Loads a file into the `table`. The body is the file or its path | The number of rows |
| `ping` | Looks if the database works | The header `CamelDuckDbPingOk` is `true` |

The SQL is in the option `query`. Without this option, it is the body of the message.

## Query a File Without a Table

DuckDB can read a file directly in the SQL. This gives the result as JSON:

**Java**

```java
from("platform-http:/sales")
    .to("duckdb::memory:?operation=query&resultFormat=JSON"
        + "&query=SELECT * FROM read_csv('incoming/january.csv')");
```

**XML**

```xml
<route>
  <from uri="platform-http:/sales"/>
  <to uri="duckdb::memory:?operation=query&amp;resultFormat=JSON&amp;
           query=SELECT * FROM read_csv('incoming/january.csv')"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/sales
      steps:
        - to:
            uri: "duckdb::memory:"
            parameters:
              operation: query
              resultFormat: JSON
              query: SELECT * FROM read_csv('incoming/january.csv')
```

There are also `read_parquet('...')` and `read_json('...')`.

## Insert Rows

The names in the `Map` are the names of the columns. All rows must have the same ones:

**Java**

```java
from("direct:sale")
    .setBody().groovy("""
        [[day: '2027-01-03', region: 'east', amount: 3],
         [day: '2027-01-03', region: 'west', amount: 4]]""")
    .to("duckdb:shop.db?operation=insert&table=sales");
```

**XML**

```xml
<route>
  <from uri="direct:sale"/>
  <setBody>
    <groovy>
      [[day: '2027-01-03', region: 'east', amount: 3],
       [day: '2027-01-03', region: 'west', amount: 4]]
    </groovy>
  </setBody>
  <to uri="duckdb:shop.db?operation=insert&amp;table=sales"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:sale
      steps:
        - setBody:
            expression:
              groovy:
                expression: |-
                  [[day: '2027-01-03', region: 'east', amount: 3],
                   [day: '2027-01-03', region: 'west', amount: 4]]
        - to:
            uri: duckdb:shop.db
            parameters:
              operation: insert
              table: sales
```

For many rows, `batchSize=500` sends 500 at a time.

## Many Files, and Files from the Web

`copy` loads one file from your disk, and nothing else. This is for your safety, as the path comes from the message. Allow more when you need it:

 
| Option | What it allows |
| --- | --- |
| `allowGlobCopySource` | Many files with one path, such as `sales/*.parquet` |
| `allowUrlCopySource` | Files from the web or a cloud, such as `https://...` or `s3://...` |
| `copyBaseDirectory` | The reverse: only files in this folder |

The format comes from the end of the file name: `.csv`, `.parquet`, `.json`, `.jsonl` or `.ndjson`. All but Parquet can also end with `.gz`. For another name, set `format`.

## The exact rules

The rest of the page is for looking up.

## Headers That Replace an Option

 
| Header | What it replaces |
| --- | --- |
| `CamelDuckDbOperation` | `operation`. Small and large letters are the same |
| `CamelDuckDbQuery` | `query`, and the body as the SQL |
| `CamelDuckDbTable` | `table` |
| `CamelDuckDbDatabasePath` | The database, for one message. It works only with `allowDatabasePathFromHeader=true`. DuckDB makes the file when it does not exist |
> **Caution**
> Whoever can set these headers can run any SQL. When messages come from others, and the component that receives them does not remove headers that begin with `Camel`, do it yourself with `removeHeaders("CamelDuckDb*")`.

## SQL, Names and Connections

-   `execute` fails when the SQL gives rows, and `query` fails when it gives none. The SQL has run by then
    
-   Camel puts the names of tables and columns in double quotes, so a reserved word works. A name that you have quoted yourself, such as `"MixedCase"` or `main."Events"`, stays as it is, and must be complete
    
-   Each endpoint has one connection, and its messages wait for each other. For more at the same time, give it a `DataSource`
    
-   `jdbcUrl` takes a complete address, such as `jdbc:duckdb:shop.db`, in place of the path
    
-   In JSON, a date and a time are ISO texts, a `BLOB` is Base64, a list is an array, and a struct is an object. A column of the type `JSON` is a text
    

## Access to Files

-   A `File` or `Path` whose name has one of the signs `*`, `?`, `[` or `{` needs `allowGlobCopySource` too
    
-   `copyBaseDirectory` follows symbolic links before it looks at the folder. A relative path begins in this folder
    
-   These options are only for `copy`. The SQL of `execute` and `query` can read every file. To stop this, use the settings `enable_external_access`, `allowed_directories` and `autoinstall_known_extensions` of DuckDB
    

## URI format

```
duckdb:databasePath[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (14) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The DuckDB endpoint is configured using URI syntax:

```
duckdb:databasePath
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **databasePath** (producer) | The database to use: :memory: (the default) for an in-memory database of its own, which is dropped when the endpoint stops, or the relative or absolute path of a database file, which DuckDB creates when it does not exist. Not used when jdbcUrl or a DataSource is set. | :memory: | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **batchSize** (producer) | The number of rows that the insert operation sends in one JDBC batch. 0 or less sends all the rows of the message body in one batch. | 0 | int |
| **format** (producer) | File format for copy: csv, parquet, json or auto (inferred from the file extension: .csv, .csv.gz, .parquet, .json, .json.gz, .jsonl, .jsonl.gz, .ndjson or .ndjson.gz). | auto | String |
| **jdbcUrl** (producer) | The JDBC URL of the database, such as jdbc:duckdb:/data/analytics.db, used as is instead of the URL built from databasePath. Not used when a DataSource is set on the component. |  | String |
| **operation** (producer) | 
The operation to perform: EXECUTE runs a statement that returns no rows, QUERY a statement that returns rows, INSERT inserts the rows of the message body into the table, COPY loads a file into the table, and PING runs SELECT 1. The CamelDuckDbOperation header overrides it.

Enum values:

-   EXECUTE
    
-   QUERY
    
-   INSERT
    
-   COPY
    
-   PING
    





 | EXECUTE | DuckDbOperation |
| **query** (producer) | Static SQL for the execute and query operations. When set, it is used instead of the message body; the CamelDuckDbQuery header takes precedence over it. |  | String |
| **readOnly** (producer) | Whether to open the database in read-only mode. The database file must exist, and an in-memory database cannot be opened read-only. Not used when a DataSource is set on the component. | false | boolean |
| **resultFormat** (producer) | 

The format of the message body of the query operation: LIST\_MAP for a List of Map of the column names and their values, or JSON for a String with a JSON array of objects.

Enum values:

-   LIST\_MAP
    
-   JSON
    





 | LIST\_MAP | DuckDbResultFormat |
| **table** (producer) | Target table for insert and copy operations. Can be overridden per message with the CamelDuckDbTable header. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowDatabasePathFromHeader** (security) | Whether to allow overriding the database of the endpoint with the CamelDuckDbDatabasePath header, which opens a short-lived connection to the DuckDB file at that path (DuckDB creates the file when it does not exist) instead of using the databasePath, jdbcUrl or DataSource of the endpoint. Disabled by default; enable it only when the header source is trusted, since it lets a message choose the database file. | false | boolean |
| **allowGlobCopySource** (security) | Whether the copy operation accepts a source with glob pattern characters (\*, ?, \[ or \\{), which DuckDB expands to all the matching files. Disabled by default, so copy loads a single file. | false | boolean |
| **allowUrlCopySource** (security) | Whether the copy operation accepts a source that starts with a URL scheme (such as https:// or s3://), which DuckDB reads as a remote file. Disabled by default, so copy loads a local file only; enable it only when the source of the message body is trusted. | false | boolean |
| **copyBaseDirectory** (security) | A directory that the local source of the copy operation must be inside, after resolving symbolic links. A relative source is resolved against this directory. For a glob pattern, the directory before the first glob character must be inside it. Not set by default, so copy loads a file from any directory. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.duckdb.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **databasePath** (producer) | The database of the endpoints whose URI has no database path: :memory: for an in-memory database, or the path of a database file. Not used when jdbcUrl or a DataSource is set. | :memory: | String |
| **dataSource** (producer) | **Autowired** The DataSource that all the endpoints of this component take a connection from for each message, closed after use. When set, the endpoints do not use databasePath, jdbcUrl or readOnly. Autowired when the registry has a single DataSource. |  | DataSource |
| **jdbcUrl** (producer) | The JDBC URL of the database, such as jdbc:duckdb:/data/analytics.db, that the endpoints use instead of the URL built from databasePath. The jdbcUrl option of an endpoint overrides it. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The DuckDB component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDuckDbOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-duckdb/latest/org/apache/camel/component/duckdb/DuckDbConstants.html#OPERATION) | The operation to perform for this message (execute, query, insert, copy or ping, in any case), instead of the operation option. |  | String |
| **CamelDuckDbDatabasePath** (producer) Constant: [`DATABASE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-duckdb/latest/org/apache/camel/component/duckdb/DuckDbConstants.html#DATABASE_PATH) | Overrides the database of the endpoint for one message: a short-lived connection to the DuckDB file at this path is opened, and DuckDB creates the file when it does not exist. This header is ignored unless the endpoint enables allowDatabasePathFromHeader=true (disabled by default). |  | String |
| **CamelDuckDbTable** (producer) Constant: [`TABLE`](https://javadoc.io/doc/org.apache.camel/camel-duckdb/latest/org/apache/camel/component/duckdb/DuckDbConstants.html#TABLE) | Overrides the target table configured on the endpoint. |  | String |
| **CamelDuckDbQuery** (producer) Constant: [`QUERY`](https://javadoc.io/doc/org.apache.camel/camel-duckdb/latest/org/apache/camel/component/duckdb/DuckDbConstants.html#QUERY) | Overrides the SQL for query or execute operations. Takes precedence over the query option and the message body. |  | String |
| **CamelDuckDbRowsWritten** (producer) Constant: [`ROWS_WRITTEN`](https://javadoc.io/doc/org.apache.camel/camel-duckdb/latest/org/apache/camel/component/duckdb/DuckDbConstants.html#ROWS_WRITTEN) | The number of rows written or affected by the execute, insert or copy operation. DuckDB reports -1 for a statement without a row count, such as CREATE TABLE. |  | long |
| **CamelDuckDbRowsRead** (producer) Constant: [`ROWS_READ`](https://javadoc.io/doc/org.apache.camel/camel-duckdb/latest/org/apache/camel/component/duckdb/DuckDbConstants.html#ROWS_READ) | The number of rows returned by a query. |  | long |
| **CamelDuckDbPingOk** (producer) Constant: [`PING_OK`](https://javadoc.io/doc/org.apache.camel/camel-duckdb/latest/org/apache/camel/component/duckdb/DuckDbConstants.html#PING_OK) | The result of the ping operation: true when SELECT 1 returns 1. |  | boolean |

## Message Body

The message body at each side of the DuckDB component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The SQL statement as text, or bytes, a stream or a file of it; the query option or the CamelDuckDbQuery header takes its place. Insert takes a List of Maps of the column names and their values (a Map alone fails), copy a File, a Path or the path (as text or bytes) of the csv, parquet or json file to load.
-   With `operation=INSERT`: `list`
    
-   With `operation=COPY`: `file`, `text` or `bytes`
    
-   With `operation=PING`: `any`
    

Not known when `query` is set.

 |
| **Producer output** | `value` (`java.lang.Long`) | 

The count of rows written or affected as a Long, also in the CamelDuckDbRowsWritten header. Query gives the rows as a List of Maps of the column names and their values (a JSON array String with resultFormat=JSON), ping a Boolean. The CamelDuckDbOperation header overrides the operation.

-   With `operation=QUERY`: `list` (`java.util.List<java.util.Map<String, Object>>`)
    
-   With `operation=PING`: `value` (`java.lang.Boolean`)
    
-   With `resultFormat=JSON`: `text` or `value`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).