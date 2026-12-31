# SQL

The SQL component allows you to work with databases using JDBC queries. The difference between this component and [JDBC](jdbc-component.md) component is that in case of SQL, the query is a property of the endpoint, and it uses message payload as parameters passed to the query.

This component uses `spring-jdbc` behind the scenes for the actual SQL handling.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_relational_databases) for relational databases.

-   **Category**: Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 1.4
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/sql.md), [Quarkus](../../camel-quarkus/next/reference/extensions/sql.md) (JVM and native)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run postgres` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-sql</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-sql-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-sql</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-sql` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

The SQL component also supports:

-   A JDBC-based repository for the Idempotent Consumer EIP pattern. See further details below.
    
-   A JDBC-based repository for the Aggregator EIP pattern. See further details below.
    

## URI format

> **Tip**
> This component can be used as a [Transactional Client](eips/transactional-client.md).

The SQL component uses the following endpoint URI notation:

```
sql:select * from table where id=# order by name[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (51) | [Component Options](#_generated_component) (12) | [Message Headers](#_generated_headers) (9) | [Message Body](#_generated_body)

You can use named parameters by using `:#name_of_the_parameter` style as shown:

```
sql:select * from table where id=:#myId order by name[?options]
```

When using named parameters, Camel will look up the names in the given precedence:

1.  from a [Simple](languages/simple-language.md) expressions
    
2.  from message body if it is a `java.util.Map`
    
3.  from message headers
    
4.  from exchange variables
    

If a named parameter cannot be resolved, then an exception is thrown.

You can use [Simple](languages/simple-language.md) expressions as parameters as shown:

```
sql:select * from table where id=:#${exchangeProperty.myId} order by name[?options]
```

And the [Simple](languages/simple-language.md) can also be used with POJO message bodies, to use getters for SQL parameters such as:

```
sql:insert into project (FIRST, LAST, CONTACT_MAIL)
  values (:#${body.firstName}, :#${body.lastName}, :#${body.email})
```

> **Tip**
> See more details in [Simple](languages/simple-language.md) for more complex syntax that can be used in the SQL queries, than the small example above.

> **Important**
> Notice that the standard `?` symbol that denotes the parameters to an SQL query is substituted with the `#` symbol, because the `?` symbol is used to specify options for the endpoint. The `?` symbol replacement can be configured on an endpoint basis.

You can externalize your SQL queries to files in the classpath or file system as shown:

```
sql:classpath:sql/myquery.sql[?options]
```

And the `myquery.sql` file is in the classpath and is just a plain text

```sql
-- this is a comment
select *
from table
where
  id = :#${exchangeProperty.myId}
order by
  name
```

In the file, you can use multi-lines and format the SQL as you wish. And also use comments such as the – dash line.

## Usage

### Treatment of the message body

The SQL component tries to convert the message body to an object of `java.util.Iterator` type and then uses this iterator to fill the query parameters (where each query parameter is represented by a `#` symbol (or configured placeholder) in the endpoint URI). If the message body is not an array or collection, the conversion results in an iterator that iterates over only one object, which is the body itself.

For example, if the message body is an instance of `java.util.List`, the first item in the list is substituted into the first occurrence of `#` in the SQL query, the second item in the list is substituted into the second occurrence of `#`, and so on.

If `batch` is set to `true`, then the interpretation of the inbound message body changes slightly – instead of an iterator of parameters, the component expects an iterator that contains the parameter iterators; the size of the outer iterator determines the batch size. A single `Map` body (named parameters) is one batch item. The `CamelSqlUpdateCount` header holds the sum of the update counts of the batch items. A JDBC driver may not know the update count of an item and return `Statement.SUCCESS_NO_INFO` instead; such an item is not counted, so the header can be lower than the number of rows updated, or `0`.

You can use the option `useMessageBodyForSql` that allows to use the message body as the SQL statement. This allows the SQL component to work more dynamically as the SQL query is from the message body. The placeholder `#` is not replaced in the SQL of the body: use `?` for a positional parameter and `:?name` for a named one. The values of the positional parameters come from the `CamelSqlParameters` header (a `List` or an array). A named parameter is taken from a `Map` in that header, or else from the message headers and variables. The expression parameters in the body (`:?${…​}`) are evaluated as [Simple](languages/simple-language.md) expressions, so use this option only with SQL that the route builds itself, never with SQL that a message sender controls. Use templating (such as [Velocity](../4.22.x/velocity-component.md), [Freemarker](../4.22.x/freemarker-component.md)) for conditional processing, e.g., to include or exclude `where` clauses depending on the presence of query parameters.

### Result of the query

For `select` operations, the result is an instance of `List<Map<String, Object>>` type, as returned by the [JdbcTemplate.queryForList()](http://static.springframework.org/spring/docs/6.0.x/api/org/springframework/jdbc/core/JdbcTemplate.html#queryForList\(java.lang.String,%20java.lang.Object%91%93\)) method. For `update` operations, the message body is not changed, and the number of updated rows is in the `CamelSqlUpdateCount` header.

When the query has several statements (where the JDBC driver allows it, such as MySQL with `allowMultiQueries=true`), only the result of the first statement is read: `CamelSqlUpdateCount` is the update count of the first statement, and the rows of a later `select` are not returned. Put the statement whose result you need first, or send the statements to separate endpoints.

By default, the result is placed in the message body. If the outputHeader parameter is set, the result is placed in the header (for an `update` or a batch there is no result, so the header is not set). This is an alternative to using a full message enrichment pattern to add headers, it provides a concise syntax for querying a sequence or some other small value into a header. It is convenient to use outputHeader and outputType together:

**Java**

```java
from("jms:order.inbox")
    .to("sql:select order_seq.nextval from dual?outputHeader=OrderId&outputType=SelectOne")
    .to("jms:order.booking");
```

**XML**

```xml
<route>
  <from uri="jms:order.inbox"/>
  <to uri="sql:select order_seq.nextval from dual?outputHeader=OrderId&amp;outputType=SelectOne"/>
  <to uri="jms:order.booking"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:order.inbox
      steps:
        - to:
            uri: "sql:select order_seq.nextval from dual"
            parameters:
              outputHeader: OrderId
              outputType: SelectOne
        - to:
            uri: jms:order.booking
```

### Consuming rows

The SQL consumer runs the query on each poll, every `delay` milliseconds (500 by default). By default, it routes each row as its own exchange, with the row as the body: a `Map` of the column names and their values. With `useIterator=false`, it routes all the rows of a poll as one exchange with a `List` body. Set `routeEmptyResultSet=true` to route an empty `List` when a poll finds no rows.

`maxMessagesPerPoll` limits the number of rows that a poll reads (it sets the JDBC `maxRows`). To run the query only once, set `repeatCount=1`. The `batch` option is for the producer only: the consumer does not use it.

The consumer does not remember which rows it has read: each poll runs the same query again. Change or delete the rows that were consumed, so that the next poll does not read them again:

-   `onConsume` runs after the exchange of a row was processed successfully. Its named parameters, such as `:#id`, take their values from the columns of the row.
    
-   `onConsumeFailed` runs after the exchange of a row failed.
    
-   `onConsumeBatchComplete` runs once after all the rows of a poll were processed. It cannot have parameters, and it does not run when the exchange of a row failed.
    

**Java**

```java
from("sql:select * from orders where status = 'NEW'"
        + "?onConsume=update orders set status = 'DONE' where id = :#id"
        + "&onConsumeFailed=update orders set status = 'FAILED' where id = :#id")
    .to("jms:queue:orders");
```

**XML**

```xml
<route>
  <from uri="sql:select * from orders where status = 'NEW'?onConsume=update orders set status = 'DONE' where id = :#id&amp;onConsumeFailed=update orders set status = 'FAILED' where id = :#id"/>
  <to uri="jms:queue:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: "sql:select * from orders where status = 'NEW'"
      parameters:
        onConsume: "update orders set status = 'DONE' where id = :#id"
        onConsumeFailed: "update orders set status = 'FAILED' where id = :#id"
      steps:
        - to:
            uri: jms:queue:orders
```

`expectedUpdateCount` makes the `onConsume` or `onConsumeFailed` query fail when it updates another number of rows. When such a query fails, the exception handler of the consumer handles the failure, and the next row is processed. With `breakBatchOnConsumeFail=true`, the failure ends the poll instead, and the remaining rows are not routed.

### Using StreamList

The producer supports `outputType=StreamList` that uses an iterator to stream the output of the query. This allows processing the data in a streaming fashion which, for example, can be used by the Splitter EIP to process each row one at a time, and load data from the database as needed. The rows can be read once: when reading a row fails (for example, the connection is lost), the iterator keeps failing instead of ending, so a split that is redelivered over it fails too, rather than succeeding with the rows read before the failure. The same applies when a row cannot be mapped to the `outputClass` (for example, a value that does not convert to the type of its property).

**Java**

```java
from("direct:withSplitModel")
    .to("sql:select * from projects order by id?outputType=StreamList&outputClass=org.apache.camel.component.sql.ProjectModel")
    .to("log:stream")
    .split(body()).streaming()
        .to("log:row")
        .to("mock:result")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:withSplitModel"/>
  <to uri="sql:select * from projects order by id?outputType=StreamList&amp;outputClass=org.apache.camel.component.sql.ProjectModel"/>
  <to uri="log:stream"/>
  <split streaming="true">
    <simple>${body}</simple>
    <to uri="log:row"/>
    <to uri="mock:result"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:withSplitModel
      steps:
        - to:
            uri: "sql:select * from projects order by id"
            parameters:
              outputType: StreamList
              outputClass: org.apache.camel.component.sql.ProjectModel
        - to:
            uri: log:stream
        - split:
            expression:
              simple:
                expression: "${body}"
            streaming: true
            steps:
              - to:
                  uri: log:row
              - to:
                  uri: mock:result
```

Outside a transaction, the iterator keeps the connection and the result set open until the exchange is complete. In a transacted route, the query runs on the connection of the transaction, and the commit at the end of the transaction releases that connection: read the rows within the transacted route (for example with the Splitter EIP), not after it (for example in a route that calls the transacted route). The query gets the `fetchSize` and `template.*` options (such as `template.maxRows` and `template.queryTimeout`) like the other output types. No `CamelSqlRowCount` header is set, as the number of rows is not known up front.

Whether the rows are loaded as needed depends on the JDBC driver. For example, the PostgreSQL driver only fetches `fetchSize` rows at a time when the connection has auto-commit off (as in a transacted route); otherwise it loads all the rows when the query is executed.

The MySQL Connector/J driver loads all the rows by default. Set `fetchSize=-2147483648` (`Integer.MIN_VALUE`) to read the rows one at a time, or add `useCursorFetch=true` to the JDBC URL and set `fetchSize` above 0. When the rows are read one at a time, the connection runs no other query until all the rows are read or the result set is closed. The Oracle driver fetches 10 rows at a time by default: set a larger `fetchSize` for a large result.

The consumer supports `outputType=StreamList` too, but its iterator can only be used while the poll runs: process it in the route of the consumer (for example with the Splitter EIP), and do not hand it over to another thread (such as a `seda` endpoint).

### Generated keys

If you insert data using SQL INSERT, then the RDBMS may support auto generated keys. You can instruct the SQL producer to return the generated keys in headers. To do that set the header `CamelSqlRetrieveGeneratedKeys=true`. Then the generated keys will be provided as headers with the keys listed in the table above. This works with `outputType=StreamList` too.

To specify which generated columns should be retrieved, set the header `CamelSqlGeneratedColumns` to a `String[]` or `int[]`, indicating the column names or indexes, respectively. Some databases require this, such as Oracle. It may also be necessary to use the `parametersCount` option if the driver cannot correctly determine the number of parameters.

You can see more details in this [unit test](https://gitbox.apache.org/repos/asf?p=camel.git;a=blob_plain;f=components/camel-sql/src/test/java/org/apache/camel/component/sql/SqlGeneratedKeysTest.java;hb=HEAD).

### DataSource

You can set a reference to a `DataSource` in the URI directly:

```text
sql:select * from table where id=# order by name?dataSource=#myDS
```

`#myDS` is the name of a bean in the registry of the CamelContext, such as `camelContext.getRegistry().bind("myDS", dataSource)`, or a Spring or Quarkus bean. The `DataSource` must be in the registry: the component does not create one.

Without the `dataSource` option, the endpoint uses the `dataSource` of the component. This option is autowired: when the registry has exactly one `DataSource`, the component uses it, so a single `DataSource` needs no option.

#### Noticing a dead or silent database

The SQL component has no network timeout of its own: how long a poll or a send waits for a database that stopped answering depends on the JDBC driver and the connection pool of the `DataSource`. The durations below describe how those libraries behave by default; they are approximate, not guarantees of Camel.

**Set the driver’s socket timeout.** The common JDBC drivers have no read timeout by default. A statement on a connection that went silent (the database host is gone, or a firewall or NAT dropped the connection without a reset) waits in a socket read, with no error and nothing logged, until the operating system gives up on the connection: on Linux about 15 minutes when the request was not acknowledged, and never when it was and TCP keep-alive is off. Meanwhile the consumer’s [health check](../../manual/health-check.md) stays UP, because by default it counts only the polls that are done. Set `healthCheckMaxPollDuration` (for example `healthCheckMaxPollDuration=10m`) to have it report DOWN while a poll has been running for longer than that: see [Detecting a poll that hangs](../../manual/health-check.md#_detecting_a_poll_that_hangs).

A socket timeout ends such a read with an error: the poll fails and is retried at the next poll, or the producer fails and the error handler can redeliver. Set it longer than your slowest statement:

   
| Driver | Property | Unit | Default |
| --- | --- | --- | --- |
| PostgreSQL (pgjdbc) | `socketTimeout` | seconds | 0 (no timeout) |
| MySQL Connector/J | `socketTimeout` | milliseconds | 0 (no timeout) |
| MariaDB Connector/J | `socketTimeout` | milliseconds | 0 (no timeout) |
| Microsoft SQL Server (mssql-jdbc) | `socketTimeout` | milliseconds | 0 (no timeout) |
| Oracle (thin driver) | `oracle.jdbc.ReadTimeout` | milliseconds | not set (no timeout) |

Set it in the JDBC URL, for example `jdbc:postgresql://db:5432/orders?socketTimeout=30`, or as a driver property of the pool:

-   Spring Boot with HikariCP: `spring.datasource.hikari.data-source-properties.socketTimeout=30`
    
-   Quarkus 3.36 or later: `quarkus.datasource.jdbc.read-timeout=30S` sets the property of the database kind; with an older Quarkus, `quarkus.datasource.jdbc.additional-jdbc-properties.socketTimeout=30` (PostgreSQL).
    

**Let the pool drop broken connections.** After a socket timeout or a reset the connection is broken, and the pool must not hand it out again:

-   HikariCP does it by default: it checks a connection with `Connection.isValid()` (bounded by `validationTimeout`, 5 seconds) when the connection is borrowed after more than 500 ms idle, and evicts a connection whose error has an SQLState of class `08` (connection exception).
    
-   Quarkus configures Agroal with a `Connection.isValid()` validator, a background validation every 2 minutes, the exception sorter of the database kind, and an acquisition timeout of 5 seconds.
    
-   Agroal used directly has no validator and no exception sorter by default: a broken connection goes back to the pool and fails each statement it is given again. Its default `acquisitionTimeout` of 0 waits forever when the pool is exhausted. Configure them:
    
    _Java-only: an Agroal pool that drops broken PostgreSQL connections_
    
    ```java
    AgroalDataSource ds = AgroalDataSource.from(new AgroalDataSourceConfigurationSupplier()
            .connectionPoolConfiguration(pool -> pool
                    .maxSize(10)
                    .acquisitionTimeout(Duration.ofSeconds(5))
                    .connectionValidator(ConnectionValidator.defaultValidatorWithTimeout(5))
                    .validationTimeout(Duration.ofMinutes(1)) // interval of the background validation
                    .exceptionSorter(new PostgreSQLExceptionSorter())
                    .connectionFactoryConfiguration(cf -> cf
                            .jdbcUrl("jdbc:postgresql://db:5432/orders")
                            .jdbcProperty("socketTimeout", "30")
                            .principal(new NamePrincipal("app"))
                            .credential(new SimplePassword("secret")))));
    ```
    
-   Spring `SingleConnectionDataSource` keeps one connection and fails every call once that connection is closed: it never recovers, so keep it for tests.
    

**Starting while the database is down.** `new HikariDataSource(hikariConfig)` opens a connection in the constructor and throws when the database cannot be reached, so the application does not start. Set `initializationFailTimeout` to `-1` on the `HikariConfig`, or create the pool with the no-argument constructor and its setters (as Spring Boot does): the pool then connects on first use, and the consumer polls again until the database is back.

### Using named parameters

In the given route below, we want to get all the projects from the `projects` table. Notice the SQL query has two named parameters, `:#lic` and `:#min`. Camel will then look up for these parameters from the message body, message headers and exchange variables.

Notice in the example above we set two headers with constant value for the named parameters:

**Java**

```java
from("direct:projects")
    .setHeader("lic", constant("ASF"))
    .setHeader("min", constant(123))
    .to("sql:select * from projects where license = :#lic and id > :#min order by id")
```

**XML**

```xml
<route>
  <from uri="direct:projects"/>
  <setHeader name="lic">
    <constant>ASF</constant>
  </setHeader>
  <setHeader name="min">
    <constant>123</constant>
  </setHeader>
  <to uri="sql:select * from projects where license = :#lic and id > :#min order by id"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:projects
      steps:
        - setHeader:
            name: lic
            expression:
              constant:
                expression: "ASF"
        - setHeader:
            name: min
            expression:
              constant:
                expression: "123"
        - to:
            uri: "sql:select * from projects where license = :#lic and id > :#min order by id"
```

Though if the message body is a `java.util.Map` then the named parameters will be taken from the body.

**Java**

```java
from("direct:projects")
    .to("sql:select * from projects where license = :#lic and id > :#min order by id")
```

**XML**

```xml
<route>
  <from uri="direct:projects"/>
  <to uri="sql:select * from projects where license = :#lic and id > :#min order by id"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:projects
      steps:
        - to:
            uri: "sql:select * from projects where license = :#lic and id > :#min order by id"
```

### Inserting a row, or updating the row that is there (upsert)

SQL has no one statement that inserts a row, or updates it when a row with the same key is there: each database has its own. The SQL component sends the query as it is, so write the statement of your database:

-   PostgreSQL and SQLite: `INSERT …​ ON CONFLICT (key column) DO UPDATE SET …​`
    
-   MySQL and MariaDB: `INSERT …​ ON DUPLICATE KEY UPDATE …​`
    
-   SQL Server, Oracle, H2, and PostgreSQL 15 or later: `MERGE INTO …​`
    

In the route below, the body is a `java.util.Map` with the keys `sku` and `qty`, such as JSON unmarshalled with Jackson. A new SKU gets a row, and the quantity of a SKU that has a row is added to it (`EXCLUDED` is the row the `INSERT` would have added). The query does not fail when the row is there already, so the route can process the same data again. After an `INSERT` or an `UPDATE` the body is the same as before, and the header `CamelSqlUpdateCount` holds the number of rows.

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - to:
            uri: "sql:INSERT INTO stock (sku, qty) VALUES (:#sku, :#qty) ON CONFLICT (sku) DO UPDATE SET qty = stock.qty + EXCLUDED.qty"
        - log:
            message: "Stock of ${body[sku]} updated"
```

**Java**

```java
from("direct:stock")
    .to("sql:INSERT INTO stock (sku, qty) VALUES (:#sku, :#qty) ON CONFLICT (sku) DO UPDATE SET qty = stock.qty + EXCLUDED.qty")
    .log("Stock of ${body[sku]} updated");
```

**XML**

```xml
<route>
  <from uri="direct:stock"/>
  <to uri="sql:INSERT INTO stock (sku, qty) VALUES (:#sku, :#qty) ON CONFLICT (sku) DO UPDATE SET qty = stock.qty + EXCLUDED.qty"/>
  <log message="Stock of ${body[sku]} updated"/>
</route>
```

### Inserting many rows in one batch

With `batch=true`, one exchange is one JDBC batch. The body is a `List` with one item per row, and the component sends all the rows with one `executeBatch()`. With named parameters, each item is a `java.util.Map` with the values of one row. A parameter that the `Map` does not have is taken from the message headers. Unless the exchange is transacted, the batch is committed at the end, or rolled back when it fails (see `batchAutoCommitDisabled`). The header `CamelSqlUpdateCount` holds the sum of the update counts, as explained in [Treatment of the message body](#_treatment_of_the_message_body).

When each row arrives as a message of its own, group the rows with the [Aggregate](eips/aggregate-eip.md) EIP first. In the route below, each body is a `Map` with the keys `sku` and `qty`. The aggregator collects the bodies in a `List`, of up to 100 rows, or the rows that arrived within one second. The SQL component then inserts each `List` in one batch.

**Java**

```java
from("direct:stock")
    .aggregate(constant(true), new GroupedBodyAggregationStrategy())
        .completionSize(100)
        .completionTimeout(1000)
        .to("sql:INSERT INTO stock (sku, qty) VALUES (:#sku, :#qty)?batch=true")
        .log("Inserted ${header.CamelSqlUpdateCount} rows");
```

**XML**

```xml
<route>
  <from uri="direct:stock"/>
  <aggregate aggregationStrategy="groupedBodies" completionSize="100" completionTimeout="1000">
    <correlationExpression>
      <constant>true</constant>
    </correlationExpression>
    <to uri="sql:INSERT INTO stock (sku, qty) VALUES (:#sku, :#qty)?batch=true"/>
    <log message="Inserted ${header.CamelSqlUpdateCount} rows"/>
  </aggregate>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - aggregate:
            correlationExpression:
              constant:
                expression: "true"
            aggregationStrategy: groupedBodies
            completionSize: 100
            completionTimeout: "1000"
            steps:
              - to:
                  uri: "sql:INSERT INTO stock (sku, qty) VALUES (:#sku, :#qty)"
                  parameters:
                    batch: true
              - log:
                  message: "Inserted ${header.CamelSqlUpdateCount} rows"
- beans:
    - name: groupedBodies
      type: org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy
```

In XML, bind a `GroupedBodyAggregationStrategy` bean with the name `groupedBodies`.

### Using expression parameters in producers

In the given route below, we want to get all the projects from the database. It uses the body of the exchange for defining the license and uses the value of a property as the second parameter.

**Java**

```java
from("direct:projects")
    .setBody(constant("ASF"))
    .setProperty("min", constant(123))
    .to("sql:select * from projects where license = :#${body} and id > :#${exchangeProperty.min} order by id");
```

**XML**

```xml
<route>
    <from uri="direct:projects"/>
    <setBody>
        <constant>ASF</constant>
    </setBody>
    <setProperty name="min">
        <constant>123</constant>
    </setProperty>
    <to uri="sql:select * from projects where license = :#${body} and id &gt; :#${exchangeProperty.min} order by id"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:projects
      steps:
        - setBody:
            expression:
              constant:
                expression: ASF
        - setProperty:
            name: min
            expression:
              constant:
                expression: "123"
        - to:
            uri: "sql:select * from projects where license = :#${body} and id > :#${exchangeProperty.min} order by id"
```

#### Using expression parameters with toD

The expression parameters (`:#${…​}`, `:#$simple{…​}` and `:#in:${…​}`) also work in a dynamic uri, such as `toD`, `enrich` and `wireTap` with a dynamic uri. They keep the text that is written in the route, and the producer binds their values for each message, as with `to`. The rest of the uri is computed from the message as usual, such as the table name in the example below:

**Java**

```java
from("direct:projects")
    .toD("sql:select * from ${header.table} where license = :#${header.lic} order by id");
```

**XML**

```xml
<route>
    <from uri="direct:projects"/>
    <toD uri="sql:select * from ${header.table} where license = :#${header.lic} order by id"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:projects
      steps:
        - toD:
            uri: "sql:select * from ${header.table} where license = :#${header.lic} order by id"
```

Text that `toD` puts into the query from the message is part of the SQL, and is not bound as a parameter. It can have named parameters (`:#name`), but not expression parameters: a computed query with an expression parameter that is not in the uri as written in the route fails with a `ResolveEndpointFailedException`. In the same way, the query is only loaded from a resource (`file:`, `classpath:`, `http:`, `ref:`, `bean:` …​) when the uri as written in the route starts with that resource, such as `toD("sql:classpath:sql/${header.name}.sql")`. Prefer `to` with parameters for the values of a query, and use `toD` only for the parts of the SQL that the route chooses.

#### Using expression parameters in consumers

When using the SQL component as consumer, you can now also use expression parameters (simple language) to build dynamic query parameters, such as calling a method on a bean to retrieve an id, date or something.

For example, in the sample below we call the nextId method on the bean myIdGenerator:

**Java**

```java
from("sql:select * from projects where id = :#${bean:myIdGenerator.nextId}")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="sql:select * from projects where id = :#${bean:myIdGenerator.nextId}"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: "sql:select * from projects where id = :#${bean:myIdGenerator.nextId}"
      steps:
        - to:
            uri: mock:result
```

And the bean has the following method:

_Java-only: bean class used as expression parameter_

```java
public static class MyIdGenerator {

    private int id = 1;

    public int nextId() {
        return id++;
    }

}
```

Notice that there is no existing `Exchange` with message body and headers, so the simple expression you can use in the consumer is most usable for calling bean methods as in this example.

### Using IN queries with dynamic values

The SQL producer allows using SQL queries with `IN` statements where the `IN` values are dynamically computed. For example, from the message body or a header, etc.

To use IN you need to:

-   prefix the parameter name with `in:`
    
-   add `( )` around the parameter
    

An example explains this better. The following query is used:

```sql
-- this is a comment
select *
from projects
where project in (:#in:names)
order by id
```

In the following route:

**Java**

```java
from("direct:query")
    .to("sql:classpath:sql/selectProjectsIn.sql")
    .to("log:query")
    .to("mock:query");
```

**XML**

```xml
<route>
  <from uri="direct:query"/>
  <to uri="sql:classpath:sql/selectProjectsIn.sql"/>
  <to uri="log:query"/>
  <to uri="mock:query"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:query
      steps:
        - to:
            uri: sql:classpath:sql/selectProjectsIn.sql
        - to:
            uri: log:query
        - to:
            uri: mock:query
```

Then the IN query can use a header with the key names with the dynamic values such as:

_Java-only: uses `ProducerTemplate` test API_

```java
// use an array
template.requestBodyAndHeader("direct:query", "Hi there!", "names", new String[]{"Camel", "AMQ"});

// use a list
List<String> names = new ArrayList<String>();
names.add("Camel");
names.add("AMQ");

template.requestBodyAndHeader("direct:query", "Hi there!", "names", names);

// use a string separated values with comma
template.requestBodyAndHeader("direct:query", "Hi there!", "names", "Camel,AMQ");
```

The query can also be specified in the endpoint instead of being externalized (notice that externalizing makes maintaining the SQL queries easier)

**Java**

```java
from("direct:query")
    .to("sql:select * from projects where project in (:#in:names) order by id")
    .to("log:query")
    .to("mock:query");
```

**XML**

```xml
<route>
  <from uri="direct:query"/>
  <to uri="sql:select * from projects where project in (:#in:names) order by id"/>
  <to uri="log:query"/>
  <to uri="mock:query"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:query
      steps:
        - to:
            uri: "sql:select * from projects where project in (:#in:names) order by id"
        - to:
            uri: log:query
        - to:
            uri: mock:query
```

If the dynamic list of values is stored in the message body, you can use `(:#in:${body})` to refer to the message body, such as:

```sql
-- this is a comment
select *
from projects
where project in (:#in:${body})
order by id
```

### Using another database / DataSource

The producer supports to use a different `javax.sql.DataSource` than the default configured on the component, to make it possible to dynamic query another database. This requires to specify a header in the `Exchange` that contains the custom data source.

For example in the code snippet below, we set the header `CamelSqlDataSource` with a custom `javax.sql.DataSource` instance.

_Java-only: requires setting a `DataSource` object reference programmatically_

```java
DataSource custom = ...

from("direct:query")
    .setHeader("CamelSqlDataSource", constant(custom))
    .to("sql:query.sql")
    .to("bean:processData");
```

> **Note**
> Remember to remove the header if you use SQL component later during routing and don’t want to keep using the custom data source.

### Using the JDBC-based idempotent repository

In this section, we will use the JDBC-based idempotent repository.

> **Tip**
> **Abstract class**
>
> There is an abstract class `org.apache.camel.processor.idempotent.jdbc.AbstractJdbcMessageIdRepository` you can extend to build custom JDBC idempotent repository.

First, we have to create the database table which will be used by the idempotent repository. We use the following schema:

```sql
CREATE TABLE CAMEL_MESSAGEPROCESSED ( processorName VARCHAR(255),
messageId VARCHAR(100), createdAt TIMESTAMP, PRIMARY KEY (processorName, messageId) )
```

> **Warning**
> The SQL Server **TIMESTAMP** type is a fixed-length binary-string type. It does not map to any of the JDBC time types: **DATE**, **TIME**, or **TIMESTAMP**.

The above SQL is consistent with most popular SQL vendors.

When working with concurrent consumers, it is crucial to create a unique constraint on the column combination of processorName and messageId. This constraint will be preventing multiple consumers from adding the same key to the repository and allow only one consumer to handle the message.

The SQL above includes the constraint by creating a primary key. If you prefer to use a different constraint, or your SQL server uses a different syntax for table creation, you can create the table yourself using the above schema as a starting point.

#### Creating the JDBC idempotency repository

The repository needs a `DataSource` and a `processorName`, which is stored with each message id, so that several repositories can share the table. Use a unique name for each repository.

You can pass them to the constructor, or create the repository with the no-arg constructor and set the `dataSource` and `processorName` properties, for example as a bean in XML, YAML or Camel Main. The repository creates its Spring `JdbcTemplate` and `TransactionTemplate` from the `dataSource` when it starts. To use a transaction manager of your own, set the `transactionTemplate` property (or pass it to the constructor) as well. When only the `jdbcTemplate` property is set, the repository creates the `TransactionTemplate` from the `DataSource` of the `jdbcTemplate`. The repository fails to start when `processorName` is not set, or when neither `dataSource` nor `jdbcTemplate` is set.

The same applies to `JdbcCachedMessageIdRepository` and `JdbcOrphanLockAwareIdempotentRepository` (whose constructors also take the `CamelContext`).

**Java DSL**

```java
import javax.sql.DataSource;

import org.apache.camel.BindToRegistry;
import org.apache.camel.processor.idempotent.jdbc.JdbcMessageIdRepository;
import org.apache.camel.spi.IdempotentRepository;

@BindToRegistry("messageIdRepository")
public IdempotentRepository messageIdRepository(DataSource myDataSource) {
    return new JdbcMessageIdRepository(myDataSource, "myProcessor");
}
```

**XML**

```xml
<bean name="messageIdRepository" type="org.apache.camel.processor.idempotent.jdbc.JdbcMessageIdRepository">
  <properties>
    <property key="dataSource" value="#bean:myDataSource"/>
    <property key="processorName" value="myProcessor"/>
  </properties>
</bean>
```

**YAML DSL**

```yaml
- beans:
    - name: messageIdRepository
      type: org.apache.camel.processor.idempotent.jdbc.JdbcMessageIdRepository
      properties:
        dataSource: "#bean:myDataSource"
        processorName: myProcessor
```

The repository is then used by its name, for example `idempotentConsumer(header("messageId")).idempotentRepository("messageIdRepository")` in the Idempotent Consumer EIP, or `idempotentRepository=#messageIdRepository` on a file consumer.

#### Customize the JDBC idempotency repository

You have a few options to tune the `org.apache.camel.processor.idempotent.jdbc.JdbcMessageIdRepository` for your needs:

  
| Parameter | Default Value | Description |
| --- | --- | --- |
| `createTableIfNotExists` | `true` | Defines whether Camel should try to create the table if it doesn’t exist. |
| `tableName` | `CAMEL_MESSAGEPROCESSED` | To use a custom table name instead of the default name: `CAMEL_MESSAGEPROCESSED`. |
| `tableExistsString` | `SELECT 1 FROM CAMEL_MESSAGEPROCESSED WHERE 1 = 0` | This query is used to figure out whether the table already exists or not. It must throw an exception to indicate the table doesn’t exist. |
| `createString` | `CREATE TABLE CAMEL_MESSAGEPROCESSED (processorName VARCHAR(255), messageId VARCHAR(100), createdAt TIMESTAMP, PRIMARY KEY (processorName, messageId))` | The statement which is used to create the table. |
| `queryString` | `SELECT COUNT(*) FROM CAMEL_MESSAGEPROCESSED WHERE processorName = ? AND messageId = ?` | The query which is used to figure out whether the message already exists in the repository (the result is not equals to '0'). It takes two parameters. This first one is the processor name (`String`) and the second one is the message id (`String`). |
| `insertString` | `INSERT INTO CAMEL_MESSAGEPROCESSED (processorName, messageId, createdAt) VALUES (?, ?, ?)` | The statement which is used to add the entry into the table. It takes three parameters. The first one is the processor name (`String`), the second one is the message id (`String`) and the third one is the timestamp (`java.sql.Timestamp`) when this entry was added to the repository. |
| `deleteString` | `DELETE FROM CAMEL_MESSAGEPROCESSED WHERE processorName = ? AND messageId = ?` | The statement which is used to delete the entry from the database. It takes two parameters. This first one is the processor name (`String`) and the second one is the message id (`String`). |
| `clearString` | `DELETE FROM CAMEL_MESSAGEPROCESSED WHERE processorName = ?` | The statement which is used to delete all the entries of the processor name from the database. It takes one parameter, the processor name (`String`). |

The option `tableName` can be used to use the default SQL queries but with a different table name. However, if you want to customize the SQL queries, then you can configure each of them individually. A statement that is set individually is kept as it is; `tableName` only changes the statements that are still the default.

#### Orphan Lock aware Jdbc IdempotentRepository

One of the limitations of `org.apache.camel.processor.idempotent.jdbc.JdbcMessageIdRepository` is that it does not handle orphan locks resulting from JVM crash or non-graceful shutdown. This can result in unprocessed files/messages if this is implementation is used with camel-file, camel-ftp etc. if you need to address orphan locks processing then use `org.apache.camel.processor.idempotent.jdbc.JdbcOrphanLockAwareIdempotentRepository`. This repository keeps track of the locks held by an instance of the application. For each lock held, the application will send keep-alive signals to the lock repository resulting in updating the createdAt column with the current Timestamp. When an application instance tries to acquire a lock, then there are three possibilities:

-   lock entry does not exist then the lock is provided using the base implementation of `JdbcMessageIdRepository`.
    
-   lock already exists and the `createdAt` >= `System.currentTimeMillis() - lockMaxAgeMillis`. In this case, it is assumed that an active instance has the lock and the lock is not provided to the new instance requesting the lock
    
-   lock already exists and the `createdAt` < `System.currentTimeMillis() - lockMaxAgeMillis`. In this case, it is assumed that there is no active instance which has the lock and the lock is provided to the requesting instance. The reason behind is that if the original instance which had the lock, if it was still running, it would have updated the Timestamp on createdAt using its keepAlive mechanism
    
-   lock already exists and its `createdAt` is null: the key was confirmed, so it is a duplicate, as in `JdbcMessageIdRepository`.
    
-   the instance requesting the lock holds it already (it added the key and has not confirmed or removed it yet): the key is a duplicate, whatever its `createdAt`.
    

A key that is confirmed (the message was processed, for example by the Idempotent Consumer, by the file consumer with `idempotent=true` and the default `idempotentEager=true`, or by the file consumer with `readLock=idempotent` (also `idempotent-changed` and `idempotent-rename`) and the default `readLockRemoveOnCommit=false`) is no longer a lock: its `createdAt` is set to null and it is no longer kept alive, so another instance does not take it over when the instance that added it stops. With these read locks, the name of every processed file then stays in the table for good; when the key only needs to lock the file while it is read, set `readLockRemoveOnCommit=true`, together with `readLockIdempotentReleaseDelay` as described in the File component, so that the key is removed once the file is processed.

A confirmed key has no age, so a purge by `createdAt` does not delete it. To purge confirmed keys by age, add a column of your own to the table, for example `insertedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP` (the repository does not write it), or set `confirmQuery` to a statement that also stores the time of the confirm in such a column, and purge by that column.

The `createdAt` column must store null. The repository checks this once when it starts, in a transaction that it rolls back: it inserts a row, confirms it with `confirmQuery`, and checks that its `createdAt` is null. When the check fails (a `NOT NULL` column, a MySQL or MariaDB `TIMESTAMP` column with `explicit_defaults_for_timestamp=OFF`, or an error of the database), it logs a WARN and does not confirm keys until the repository is started again: they stay locks, as before, and a confirm sends no statement, so it cannot fail inside the transaction of a transacted route. A confirm that fails later (for example the connection is lost) logs a WARN, and the key stays a lock; when the repository joins the transaction of a transacted route (same `DataSource`), it marks that transaction as rollback only, as a failed add or remove does.

A lock is kept alive only while its instance reaches the database. When the keep-alive fails (the database is down or cannot be reached, a failover, a connection pool with no free connection), it logs an ERROR on every round; when the instance holds keys and the keep-alive has not refreshed their locks for longer than `lockMaxAgeMillis`, it logs a WARN, as they may now be taken over, and an INFO when it refreshes them again. The instance itself keeps treating the keys it holds as duplicates, so it does not process their messages a second time, and its keep-alive refreshes their `createdAt` once the database is back. Another instance, however, cannot tell such an instance from one that crashed: when it reaches the database while the first one cannot (a network partition), or right after the outage, before the next keep-alive of the first instance, it takes these locks over, and their messages are processed twice, once on each instance. So choose a `lockMaxAgeMillis` longer than the longest database outage the application must survive without processing a message twice; the lock of an instance that really crashed is then taken over only after that time.

After such a takeover, the first instance does not touch the lock of the other instance: the remove of the key (when the processing fails, or with `readLockRemoveOnCommit=true`) and the keep-alive only match the `createdAt` that this instance wrote last, so the key is not removed while the other instance still processes its message, and a third instance does not take it while that one keeps it alive. The first instance logs a WARN then, and still treats the key as a duplicate until it is removed or confirmed. A confirm still confirms the key, as the message was processed: the other instance then no longer removes it. To tell its own lock from a lock taken over, an instance matches a `createdAt` earlier than halfway between `lockKeepAliveIntervalMillis` and `lockMaxAgeMillis` after the one it wrote last, so keep `lockMaxAgeMillis` larger than `lockKeepAliveIntervalMillis` by a few seconds at least (more than twice the rounding of the `createdAt` column, which can be a second for a column without fractional seconds). The clocks of the instances do not need to agree for this, as the other instance takes a lock over only when its `createdAt` is older than `lockMaxAgeMillis` by its own clock, and writes a `createdAt` from that clock. One case is not told apart from a takeover: when the keep-alive of an instance has failed for longer than half of `lockMaxAgeMillis` minus `lockKeepAliveIntervalMillis`, and its next round updated the locks although it failed (the connection was lost while it committed), the instance logs the WARN for its own locks and no longer keeps them alive, so another instance may take them over `lockMaxAgeMillis` later, as after a longer outage.

This repository has these additional configuration parameters

<table class="tableblock frame-all grid-all stretch"><colgroup><col> <col></colgroup><tbody><tr><td class="tableblock halign-left valign-top">Parameter</td><td class="tableblock halign-left valign-top">Description</td></tr><tr><td class="tableblock halign-left valign-top"><code>lockMaxAgeMillis</code></td><td class="tableblock halign-left valign-top">This refers to the duration after which the lock is considered orphaned, i.e., if the <code>currentTimestamp - createdAt &gt;= lockMaxAgeMillis</code> then lock is orphaned. Choose it longer than the longest database outage to survive, see above.</td></tr><tr><td class="tableblock halign-left valign-top"><code>lockKeepAliveIntervalMillis</code></td><td class="tableblock halign-left valign-top">The frequency at which keep-alive updates are done to createdAt Timestamp column.</td></tr><tr><td class="tableblock halign-left valign-top"><code>confirmQuery</code></td><td class="tableblock halign-left valign-top">The query that confirms a key by setting its <code>createdAt</code> to null; it may set other columns of the table too. It follows <code>tableName</code>; set it when the table is set through custom queries instead. Set it to null or empty to keep confirmed keys as locks. It is checked when the repository starts; a query set later is used after the next start.</td></tr></tbody></table>

#### Caching Jdbc IdempotentRepository

Some SQL implementations are not fast on a per-query basis. The `JdbcMessageIdRepository` implementation does its idempotent checks individually within SQL transactions. Checking a mere 100 keys can take minutes. The `JdbcCachedMessageIdRepository` preloads an in-memory cache on start with the entire list of keys. This cache is then checked first before passing through to the original implementation.

As with all cache implementations, there are considerations that should be made with regard to stale data and your specific usage.

In a transaction, a key is added to the cache only once the transaction that inserted its row commits, so a rolled-back add is never cached. A second add of the same key on the same node, made while the first is still uncommitted, therefore does not hit the cache: it reaches the primary key, gets a duplicate key error, and its transaction is marked rollback-only, so that exchange is rolled back once before its redelivery is filtered as a duplicate. The `JdbcMessageIdRepository`, and several nodes sharing the table, behave the same way.

A `remove` or `clear` in a transaction takes the key (or the keys) out of the cache again when that transaction commits, and an add that read the row before it was deleted does not keep the key in the cache.

### Using the JDBC based aggregation repository

`JdbcAggregationRepository` is an `AggregationRepository` which on the fly persists the aggregated messages. This ensures that you will not lose messages, as the default aggregator will use an in-memory only `AggregationRepository`. The `JdbcAggregationRepository` allows together with Camel to provide persistent support for the Aggregator.

Only when an Exchange has been successfully processed it will be marked as complete which happens when the `confirm` method is invoked on the `AggregationRepository`. This means if the same Exchange fails again, it will be kept retried until success.

You can use option `maximumRedeliveries` to limit the maximum number of redelivery attempts for a given recovered Exchange. You must also set the `deadLetterUri` option so Camel knows where to send the Exchange when the `maximumRedeliveries` was hit. Without a `deadLetterUri`, the `maximumRedeliveries` option has no effect, and the recovered Exchange is redelivered until it succeeds. The aggregator counts the redelivery attempts in memory: the count is kept when the route is stopped and started, but it starts again when the route is removed, when the CamelContext is stopped, or when the JVM is restarted. A recovered Exchange then gets up to `maximumRedeliveries` attempts again.

You can see some examples in the unit tests of camel-sql, for example `JdbcAggregateRecoverDeadLetterChannelTest.java`

#### Database

To be operational, each aggregator uses two tables: the aggregation and completed one. By convention, the completed has the same name as the aggregation one suffixed with `"_COMPLETED"`. The name must be configured in the bean with the `repositoryName` property. In the following example, aggregation will be used.

The table structure definition of both tables is identical: in both cases, a String value is used as key (**id**) whereas a Blob contains the exchange serialized in a byte array. However, one difference should be remembered: the **id** field does not have the same content depending on the table. In the aggregation table **id** holds the correlation id used by the component to aggregate the messages. In the completed table, **id** holds the id of the exchange stored in the corresponding blob field.

Here is the SQL query used to create the tables. Replace `"aggregation"` with your aggregator repository name.

```sql
CREATE TABLE aggregation (
 id varchar(255) NOT NULL,
 exchange blob NOT NULL,
 version BIGINT NOT NULL,
 constraint aggregation_pk PRIMARY KEY (id)
);
CREATE TABLE aggregation_completed (
 id varchar(255) NOT NULL,
 exchange blob NOT NULL,
 version BIGINT NOT NULL,
 constraint aggregation_completed_pk PRIMARY KEY (id)
);
```

Each message that is added to a group reads the stored exchange, and then writes the whole aggregated exchange back into the `exchange` BLOB. The bytes written for a group therefore grow with the square of its size. Databases that keep the old versions of a LOB, such as Oracle (`PCTVERSION` or `RETENTION`), can need much more space than the aggregated messages. Keep the groups small (complete them by size or time), or aggregate in memory and store only the result.

### Storing body and headers as text

You can configure the `JdbcAggregationRepository` to store message body and select(ed) headers as String in separate columns. For example, to store the body, and the following two headers `companyName` and `accountName` use the following SQL:

```sql
CREATE TABLE aggregationRepo3 (
 id varchar(255) NOT NULL,
 exchange blob NOT NULL,
 version BIGINT NOT NULL,
 body varchar(1000),
 companyName varchar(1000),
 accountName varchar(1000),
 constraint aggregationRepo3_pk PRIMARY KEY (id)
);
CREATE TABLE aggregationRepo3_completed (
 id varchar(255) NOT NULL,
 exchange blob NOT NULL,
 version BIGINT NOT NULL,
 body varchar(1000),
 companyName varchar(1000),
 accountName varchar(1000),
 constraint aggregationRepo3_completed_pk PRIMARY KEY (id)
);
```

And then configure the repository to enable this behavior as shown below:

_XML-only: bean declaration for `JdbcAggregationRepository` with text storage_

```xml
<bean name="repo3" type="org.apache.camel.processor.aggregate.jdbc.JdbcAggregationRepository">
  <properties>
    <property key="repositoryName" value="aggregationRepo3"/>
    <property key="transactionManager" value="#bean:txManager3"/>
    <property key="dataSource" value="#bean:dataSource3"/>
    <!-- configure to store the message body and following headers as text in the repo -->
    <property key="storeBodyAsText" value="true"/>
    <property key="headersToStoreAsText[0]" value="companyName"/>
    <property key="headersToStoreAsText[1]" value="accountName"/>
  </properties>
</bean>
```

The text columns are for reading and querying the repository yourself: the repository reads the exchange back only from the `exchange` column.

#### Codec (Serialization)

Since they can contain any type of payload, Exchanges are not serializable by design. It is converted into a byte array to be stored in a database BLOB field. All those conversions are handled by the `JdbcCodec` class. One detail of the code requires your attention: the `ClassLoadingAwareObjectInputStream`.

The `ClassLoadingAwareObjectInputStream` has been reused from the [Apache ActiveMQ](http://activemq.apache.org/) project. It wraps an `ObjectInputStream` and use it with the `ContextClassLoader` rather than the `currentThread` one. The benefit is to be able to load classes exposed by other bundles. This allows the exchange body and headers to have custom types object references.

While deserializing, it’s important to notice that the decode function and the unmarshallExchange method will allow only all java packages and subpackages and org.apache.camel packages and subpackages. The remaining classes will be blacklisted. So you’ll need to change the filter in case of a need. This could be accomplished by changing the deserializationFilter field in the repository.

The body and headers are stored with Java serialization. A body that is not `Serializable` is left out, with a WARN log. A stored exchange can only be read back with a compatible class: keep a fixed `serialVersionUID` and make only compatible changes to the class, or keep the body as text (such as JSON) while aggregating, and unmarshal it after the completion.

#### Transaction

A Spring `PlatformTransactionManager` is required to orchestrate transaction.

##### Service (Start/Stop)

The `start` method verify the connection of the database and the presence of the required tables. If anything is wrong, it will fail during starting.

#### Aggregator configuration

Depending on the targeted environment, the aggregator might need some configuration. As you already know, each aggregator should have its own repository (with the corresponding pair of tables created in the database) and a data source.

The `lobHandler` option is Spring’s `DefaultLobHandler` by default. It uses the standard JDBC BLOB methods and works with the current JDBC drivers, also the Oracle driver. Set your own `LobHandler` only for a driver that needs one.

#### Optimistic locking

You can turn on `optimisticLocking` and use this JDBC-based aggregation repository in a clustered environment where multiple Camel applications shared the same database for the aggregation repository. If there is a race condition there, the JDBC driver will throw a vendor-specific exception which the `JdbcAggregationRepository` can react upon. To know which caused exceptions from the JDBC driver is regarded as an optimistic locking error, we need a mapper to do this. Therefore, there is a `org.apache.camel.processor.aggregate.jdbc.JdbcOptimisticLockingExceptionMapper` allows you to implement your custom logic if needed. There is a default implementation `org.apache.camel.processor.aggregate.jdbc.DefaultJdbcOptimisticLockingExceptionMapper` which works as follows:

The following check is done:

-   If the caused exception is an `SQLException` then the SQLState is checked if starts with 23.
    
-   If the caused exception is a `DataIntegrityViolationException`
    
-   If the caused exception `class name` has _ConstraintViolation_ in its name.
    
-   Optional checking for FQN class name matches if any class names have been configured.
    

You can, in addition, add FQN class names, and if any of the caused exceptions (or any nested) equals any of the FQN class names, then it is an optimistic locking error.

Here is an example, where we define two extra FQN class names from the JDBC vendor.

_XML-only: bean declarations for `JdbcAggregationRepository` with custom optimistic locking exception mapper_

```xml
<camel>
  <!-- use the default mapper with extra FQN class names from our JDBC driver -->
  <bean name="vendorExceptions" type="java.util.Set" factoryMethod="of">
    <constructors>
      <constructor index="0" value="com.foo.sql.MyViolationException"/>
      <constructor index="1" value="com.foo.sql.MyOtherViolationException"/>
    </constructors>
  </bean>
  <bean name="myExceptionMapper" type="org.apache.camel.processor.aggregate.jdbc.DefaultJdbcOptimisticLockingExceptionMapper">
    <properties>
      <property key="classNames" value="#bean:vendorExceptions"/>
    </properties>
  </bean>

  <bean name="repo" type="org.apache.camel.processor.aggregate.jdbc.JdbcAggregationRepository">
    <properties>
      <property key="transactionManager" value="#bean:transactionManager"/>
      <property key="repositoryName" value="aggregation"/>
      <property key="dataSource" value="#bean:dataSource"/>
      <property key="jdbcOptimisticLockingExceptionMapper" value="#bean:myExceptionMapper"/>
    </properties>
  </bean>
</camel>
```

#### Propagation behavior

`JdbcAggregationRepository` uses two distinct _transaction templates_ from Spring-TX. One is read-only and one is used for read-write operations.

However, when using `JdbcAggregationRepository` within a route that itself uses `<transacted />` and there’s common `PlatformTransactionManager` used, there may be a need to configure _propagation behavior_ used by transaction templates inside `JdbcAggregationRepository`.

Here’s a way to do it:

_XML-only: bean declaration for `JdbcAggregationRepository` with propagation behavior_

```xml
<bean name="repo" type="org.apache.camel.processor.aggregate.jdbc.JdbcAggregationRepository">
  <properties>
    <property key="propagationBehaviorName" value="PROPAGATION_NESTED"/>
  </properties>
</bean>
```

Propagation is specified by constants of `org.springframework.transaction.TransactionDefinition` interface, so `propagationBehaviorName` is convenient setter that allows to use names of the constants.

#### Clustering

`JdbcAggregationRepository` does not provide recovery in a clustered environment.

You may use `ClusteredJdbcAggregationRepository` that provides a limited support for recovery in a clustered environment: recovery mechanism is dealt separately by members of the cluster, i.e., a member may only recover exchanges that it completed itself.

To enable this behavior, property `recoveryByInstance` must be set to true, and `instanceId` property must be defined using a unique identifier (a string) for each member of the cluster.

Besides, completed table must have a `instance_id VARCHAR(255)` column.

> **Note**
> Since each member is the only responsible for the recovery of its completed exchanges, if a member is stopped, its completed exchanges will not be recovered until it is restarted, unless you update completed table to affect them to another member (by changing `instance_id` for those completed exchanges).

#### PostgreSQL case

There’s a special database that may cause problems with optimistic locking used by `JdbcAggregationRepository`: PostgreSQL marks connection as invalid in case of data integrity violation exception (the one with SQLState 23505). This makes the connection effectively unusable within a nested transaction. Details can be found [in this document](https://www.postgresql.org/message-id/200609241203.59292.ralf.wiebicke%40exedio.com).

`org.apache.camel.processor.aggregate.jdbc.PostgresAggregationRepository` extends `JdbcAggregationRepository` and uses special `INSERT .. ON CONFLICT ..` statement to provide optimistic locking behavior.

This statement is (with default aggregation table definition):

```sql
INSERT INTO aggregation (exchange, id, version) VALUES (?, ?, ?) ON CONFLICT DO NOTHING
```

Details can be found [in PostgreSQL documentation](https://www.postgresql.org/docs/9.5/sql-insert.html).

When this clause is used, `java.sql.PreparedStatement.executeUpdate()` call returns `0` instead of throwing SQLException with SQLState=23505. Further handling is exactly the same as with generic `JdbcAggregationRepository`, but without marking PostgreSQL connection as invalid.

### Camel SQL Starter

A starter module is available to spring-boot users. When using the starter, the `DataSource` can be directly configured using spring-boot properties.

```properties
// Example for a mysql datasource
spring.datasource.url=jdbc:mysql://localhost/test
spring.datasource.username=dbuser
spring.datasource.password=dbpass
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
```

To use this feature, add the following dependencies to your spring boot pom.xml file:

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-sql-starter</artifactId>
    <version>${camel.version}</version> <!-- use the same version as your Camel core version -->
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
    <version>${spring-boot-version}</version>
</dependency>
```

You should also include the specific database driver, if needed.

## Reading secrets from a database table

The `sql` properties function reads property placeholders, such as `{{sql:dbPassword}}`, from a table of key/value secrets, configured with the `camel.vault.sql.*` options. See [Configuration Security using Vaults](../../manual/security.md) for how to configure it.

The `sql` properties function has no secret refresh of its own. The Secret Rotation section below is about the connection pools of the DataSources that the `sql:` endpoints use.

## Secret Rotation

The SQL component implements `SecretRotationAware`. When a secret rotation event is triggered (e.g. by a vault provider), the component evicts stale connections from its connection pools. This covers the component-level DataSource as well as any DataSources resolved by active endpoints (e.g. `sql:…​?dataSource=#myDs`), with identity-based deduplication so each pool is evicted at most once.

> **Note**
> When a `camel.component.sql.*` option uses a placeholder value, Camel Main replaces the component instance on reload. In that case the endpoint DataSources are matched against the old component instance and are skipped; only the component-level `dataSource` (if configured directly on the new component) is evicted.

> **Note**
> The eviction is triggered by any context reload (vault rotation, JMX `onReload` operation, `camel cmd reload`, load-on-demand), not only by vault secret rotation events. These pools are often shared with non-Camel code, so applications that trigger context reloads for other reasons should be aware that pool connections will be evicted. The `sql-stored:` component also implements `SecretRotationAware` with the same behaviour.

Currently HikariCP and Agroal (Quarkus default) pools are supported for active eviction. HikariCP pools are evicted via `softEvictConnections()` called through `getHikariPoolMXBean()` via reflection — JMX registration (`registerMbeans=true`) is **not** required. Agroal pools are evicted via `flush(GRACEFUL)` called on `AgroalDataSource` via reflection. Other pool implementations are not actively evicted — existing connections will be replaced as they expire or are validated by the pool.

> **Note**
> The pool eviction uses reflection to avoid compile-time dependencies on pool libraries. In GraalVM native mode (e.g. Quarkus native), the reflected classes and methods need to be registered for reflection: `HikariDataSource.getHikariPoolMXBean()`, `HikariPoolMXBean.softEvictConnections()` for HikariCP, and `AgroalDataSource.flush(FlushMode)` for Agroal.

> **Important**
> The eviction only closes existing connections — it does **not** update the pool’s credentials. For pools configured with a static password (e.g. Spring Boot `spring.datasource.password`), the pool will re-open connections using the _old_ credentials. This feature works out of the box only with pools that resolve credentials dynamically, such as `HikariCredentialsProvider` (HikariCP 7.0 or later), the AWS JDBC wrapper secrets plugin, or a custom `DataSource` that fetches credentials from a vault at connect time.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The SQL endpoint is configured using URI syntax:

```
sql:query
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **query** (common) | **Required** The SQL query to run. Use # for each positional parameter (it is replaced with the JDBC ?, as ? starts the options of the URI), :#name for a named parameter, :#${expression} for a Simple expression and :#in:name for the values of an IN list. Prefix it with file: or classpath: to load the query from a resource, where the lines that start with two dashes (--) are comments. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowNamedParameters** (common) | Whether to support named parameters in the queries: :#name, :#${expression} and :#in:name. When false, the query is used as it is, with positional parameters only. | true | boolean |
| **dataSource** (common) | **Autowired** The DataSource to use to connect to the database. It takes precedence over the DataSource of the component. |  | DataSource |
| **outputClass** (common) | The fully qualified name of a class to map each row to instead of a Map, with any outputType. By default, Spring’s BeanPropertyRowMapper creates it with its no-argument constructor and sets the properties that match the column names, ignoring case and underscores (first\_name sets firstName). |  | String |
| **outputHeader** (common) | The name of a header to store the result in instead of the message body. The producer then does not change the body; the consumer puts each row (or the List of rows) in this header and leaves the body empty. |  | String |
| **outputType** (common) | 
How the rows of a select are returned. SelectList: a List of Maps of the column names and their values (or of outputClass objects). SelectOne: a single row, as the value of its column when the query has one column (for example a Long for select count(\*)), as a Map of the column names and their values otherwise, or as an outputClass object; null when there is no row, and an SQLDataException when there is more than one. StreamList: an Iterator (ResultSetIterator) that reads the rows from the open ResultSet as it is iterated; it has no size and can only be read once, so use it with the Splitter EIP in streaming mode.

Enum values:

-   SelectOne
    
-   SelectList
    
-   StreamList
    





 | SelectList | SqlOutputType |
| **separator** (common) | The character that splits a String message body into the values of the positional parameters, when the query has more than one of them; quoted values are kept together. Named parameters do not use it, and the values of an IN list are always split on comma. | , | char |
| **breakBatchOnConsumeFail** (consumer) | Whether a failure of the onConsume, onConsumeFailed or onConsumeBatchComplete query (or an unexpected update count) ends the poll: the remaining rows are not routed and the poll fails. When false, the exception handler of the consumer handles the failure and the next row is processed. | false | boolean |
| **expectedUpdateCount** (consumer) | The update count that the onConsume or onConsumeFailed query must return; another count fails the query with an SQLException, handled as breakBatchOnConsumeFail says. -1 (the default) does not check it. | \-1 | int |
| **maxMessagesPerPoll** (consumer) | The maximum number of rows that a poll reads. When set, it is set as the maxRows of the JdbcTemplate (Statement.setMaxRows), so the database returns at most this many rows, and it replaces template.maxRows. 0 (the default) means no limit, other than template.maxRows. |  | int |
| **onConsume** (consumer) | A query to run after the exchange of a row was processed successfully, for example to mark the row as processed. Its named parameters take their values from the columns of the row, then from the headers and variables of the exchange. |  | String |
| **onConsumeBatchComplete** (consumer) | A query to run once after all the rows of a poll were processed, for example to update them in bulk. The query cannot have parameters. It does not run when the poll ended before all the rows were routed, or when the exchange of a row failed or was marked rollback only, as it cannot tell the rows apart: the next poll consumes the failed rows again. |  | String |
| **onConsumeFailed** (consumer) | A query to run after the exchange of a row failed or was marked rollback only, for example to mark the row as failed. Its named parameters take their values from the columns of the row, then from the headers and variables of the exchange. |  | String |
| **routeEmptyResultSet** (consumer) | Whether the consumer routes an exchange with an empty List body when a poll finds no rows. Only applies with useIterator=false and outputType=SelectList. | false | boolean |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **transacted** (consumer) | Whether a failed row ends the poll: when the exchange of a row fails, or is marked rollback only, the consumer does not run onConsumeFailed, does not route the remaining rows, and the poll fails with the exception, so onConsumeBatchComplete does not run either. Use it with a transacted route. | false | boolean |
| **useIterator** (consumer) | Whether the consumer routes each row as its own exchange (true), or all the rows of a poll as one exchange with a List body (false). Only applies to outputType=SelectList. | true | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **processingStrategy** (consumer (advanced)) | A custom org.apache.camel.component.sql.SqlProcessingStrategy that runs the onConsume, onConsumeFailed and onConsumeBatchComplete queries after the consumer has processed a row or all the rows of a poll. |  | SqlProcessingStrategy |
| **batch** (producer) | Whether to run the query once for each item of the message body (or of the CamelSqlParameters header with useMessageBodyForSql), as one JDBC batch (PreparedStatement.addBatch and executeBatch). The body is a List, an Iterator or an array with the parameters of each item; a single Map is one item. The body is not changed, and the CamelSqlUpdateCount header holds the sum of the update counts. | false | boolean |
| **batchAutoCommitDisabled** (producer) | Whether a batch (batch=true) turns off auto-commit on the connection, runs the batch and commits it at the end (or rolls it back when it fails), then turns auto-commit on again. This can improve the performance of a batch a lot. Not done when the exchange is transacted, as the transaction commits. | true | boolean |
| **noop** (producer) | Whether the producer leaves the message body unchanged instead of setting the result of the query in it. The headers, such as CamelSqlRowCount, are still set. Has no effect when outputHeader is set. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **alwaysPopulateStatement** (advanced) | If enabled, then the populateStatement method from org.apache.camel.component.sql.SqlPrepareStatementStrategy is always invoked, also if there are no expected parameters to be prepared. When this is false, then the populateStatement is only invoked if there are one or more expected parameters to be set; for example, this avoids reading the message body/headers for SQL queries with no parameters. | false | boolean |
| **fetchSize** (advanced) | The number of rows that the JDBC driver fetches from the database at a time when more rows are needed (Statement.setFetchSize). It is a hint that the driver may ignore: a higher value reads a large result faster at the cost of memory. 0 (the default) does not set it, so the driver default applies. A negative value is passed to the driver as well: the MySQL driver reads the rows one at a time with -2147483648 (Integer.MIN\_VALUE). Most drivers reject any other negative value. |  | int |
| **parametersCount** (advanced) | The number of parameters of the query, to use instead of asking the JDBC driver (ParameterMetaData.getParameterCount); set it when the driver does not return the right count. 0 (the default) asks the driver. Not used for the onConsume queries. |  | int |
| **placeholder** (advanced) | The character that is replaced with ? in the SQL queries, as ? starts the options of the URI. It is a regular expression for String.replaceAll, and the SQL is not parsed, so it is also replaced inside quoted strings. | # | String |
| **prepareStatementStrategy** (advanced) | A custom org.apache.camel.component.sql.SqlPrepareStatementStrategy that prepares the query (its named parameters) and sets the parameter values on the PreparedStatement. |  | SqlPrepareStatementStrategy |
| **rowMapperFactory** (advanced) | A custom RowMapperFactory that creates the Spring RowMapper of the rows. By default, a ColumnMapRowMapper (a Map of the column names and their values), or a BeanPropertyRowMapper with outputClass. |  | RowMapperFactory |
| **templateOptions** (advanced) | Properties of the Spring JdbcTemplate that runs the queries, such as template.maxRows, template.queryTimeout (in seconds) and template.fetchSize. This is a multi-value option with prefix: template. |  | Map |
| **usePlaceholder** (advanced) | Whether to replace the placeholder with ? in the queries: the query of the endpoint (also when it is loaded from a resource, such as file: or classpath:), the onConsume, onConsumeFailed and onConsumeBatchComplete queries, and the CamelSqlQuery header. | true | boolean |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |
| **allowQueryFromHeader** (security) | Whether to allow overriding the endpoint-configured SQL query with the CamelSqlQuery header. Disabled by default; enable it only when the header source is trusted, since it lets a message choose the executed SQL, and the expression parameters in it (:#$\\{…​}) are evaluated as Simple expressions. | false | boolean |
| **useMessageBodyForSql** (security) | Whether the producer runs the SQL in the message body instead of the query of the endpoint. The placeholder is not replaced in it, so use ? for a parameter and :?name for a named one; the parameter values are taken from the CamelSqlParameters header instead of the body. The expression parameters in it (:?$\\{…​} and :?in:$\\{…​}) are evaluated as Simple expressions, so enable it only when the message body is trusted, since it lets a message choose the executed SQL. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.sql.`

All 12 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **dataSource** (common) | **Autowired** The DataSource to use to connect to the database, for the endpoints that do not set their own. |  | DataSource |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **batchAutoCommitDisabled** (producer) | Whether a batch (batch=true) turns off auto-commit on the connection, runs the batch and commits it at the end (or rolls it back when it fails), then turns auto-commit on again. This can improve the performance of a batch a lot. Not done when the exchange is transacted, as the transaction commits. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **fetchSize** (advanced) | The number of rows that the JDBC driver fetches from the database at a time when more rows are needed (Statement.setFetchSize), for the endpoints that do not set their own. It is a hint that the driver may ignore: a higher value reads a large result faster at the cost of memory. 0 (the default) does not set it, so the driver default applies. A negative value is passed to the driver as well: the MySQL driver reads the rows one at a time with -2147483648 (Integer.MIN\_VALUE). Most drivers reject any other negative value. |  | int |
| **rowMapperFactory** (advanced) | **Autowired** A custom RowMapperFactory that creates the Spring RowMapper of the rows, for the endpoints that do not set their own. By default, a ColumnMapRowMapper (a Map of the column names and their values), or a BeanPropertyRowMapper with outputClass. |  | RowMapperFactory |
| **serviceLocationEnabled** (advanced) | Whether to detect the network address location of the database on startup. This information is gathered via reflection on the DataSource, and is vendor specific. This option can be used to turn this off. | true | boolean |
| **usePlaceholder** (advanced) | Whether to replace the placeholder of the endpoints (the placeholder option, # by default) with ? in their queries: the query and the onConsume, onConsumeFailed and onConsumeBatchComplete queries. This is the default for all sql endpoints and can be overridden per endpoint. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **allowQueryFromHeader** (security) | Whether to allow overriding the endpoint-configured SQL query with the CamelSqlQuery header. Disabled by default; enable it only when the header source is trusted, since it lets a message choose the executed SQL. This is the default for all sql endpoints and can be overridden per endpoint. | false | boolean |

## Message Headers

The SQL component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSqlQuery** (producer) Constant: [`SQL_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/SqlConstants.html#SQL_QUERY) | The query to run instead of the query of the endpoint. This header is ignored unless the endpoint enables allowQueryFromHeader=true (disabled by default). The placeholder is replaced with ? as in the query of the endpoint (usePlaceholder), so a parameter can be written as # or ?. |  | String |
| **CamelSqlUpdateCount** (producer) Constant: [`SQL_UPDATE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/SqlConstants.html#SQL_UPDATE_COUNT) | The number of rows updated by a query that is not a select, as an Integer (Statement.getUpdateCount). With batch=true, the sum of the update counts of the batch items; an item the JDBC driver returns no count for (Statement.SUCCESS\_NO\_INFO) is not counted, so the value can be lower than the number of rows updated, or 0. |  | Integer |
| **CamelSqlRowCount** (producer) Constant: [`SQL_ROW_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/SqlConstants.html#SQL_ROW_COUNT) | The number of rows returned for `select` operations, returned as an `Integer` object. This header is not provided when using outputType=StreamList. |  | Integer |
| **CamelSqlRetrieveGeneratedKeys** (producer) Constant: [`SQL_RETRIEVE_GENERATED_KEYS`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/SqlConstants.html#SQL_RETRIEVE_GENERATED_KEYS) | Whether to retrieve the keys that the database generates for an insert (Statement.RETURN\_GENERATED\_KEYS) into the CamelSqlGeneratedKeyRows and CamelSqlGeneratedKeysRowCount headers. | false | Boolean |
| **CamelSqlGeneratedColumns** (producer) Constant: [`SQL_GENERATED_COLUMNS`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/SqlConstants.html#SQL_GENERATED_COLUMNS) | The columns of the generated keys to retrieve: a String\[\] of column names or an int\[\] of column indexes, passed to Connection.prepareStatement. Only used with CamelSqlRetrieveGeneratedKeys=true; some databases, such as Oracle, need it. |  | String\[\] or int\[\] |
| **CamelSqlGeneratedKeysRowCount** (producer) Constant: [`SQL_GENERATED_KEYS_ROW_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/SqlConstants.html#SQL_GENERATED_KEYS_ROW_COUNT) | The number of rows of generated keys in the CamelSqlGeneratedKeyRows header. |  | Integer |
| **CamelSqlGeneratedKeyRows** (producer) Constant: [`SQL_GENERATED_KEYS_DATA`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/SqlConstants.html#SQL_GENERATED_KEYS_DATA) | The generated keys: a List with a Map of the column names and their values for each generated row; an empty List for a select. |  | List |
| **CamelSqlParameters** (producer) Constant: [`SQL_PARAMETERS`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/SqlConstants.html#SQL_PARAMETERS) | The parameter values with useMessageBodyForSql=true, used instead of the message body: a List, an array or an Iterator for the positional parameters, or a Map for the named ones. With batch=true, a List or an Iterator with such values for each item. |  | Iterator |
| **CamelSqlDataSource** (producer) Constant: [`SQL_DATA_SOURCE`](https://javadoc.io/doc/org.apache.camel/camel-sql/latest/org/apache/camel/component/sql/SqlConstants.html#SQL_DATA_SOURCE) | A DataSource to run the query on instead of the DataSource of the endpoint, for example to use another database. The template.\* options of the endpoint apply to it too. |  | DataSource |

## Message Body

The message body at each side of the SQL component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `map` (`java.util.Map<String, Object>`) | A row of the query: a Map of the column names and their values, or an object of outputClass; with useIterator=false the List of them.
With `outputClass` set: an object of the class it names, or null.

-   With `useIterator=true`: `map` (`java.util.Map<String, Object>`), or an object of the class `outputClass` names when it is set
    
-   With `useIterator=false`: `list`
    
-   With `outputType=SelectList`: `map` (`java.util.Map<String, Object>`), or an object of the class `outputClass` names when it is set
    
-   With `outputType=SelectOne`: `map` or `value`, or an object of the class `outputClass` names when it is set
    
-   With `outputType=StreamList`: `iterator`
    

Not known when `outputHeader` or `useIterator` or `outputType` is set.

 |
| **Producer input** | `any` | The parameters of the query: a Map for the named ones, a List or an array for the # ones; the query itself with useMessageBodyForSql. With batch, a List or an Iterator of such parameters, one batch item each (a single Map is one batch item). |
| **Producer output** | `list` or `unchanged` | The rows of a select: a List of Maps of the column names and their values (objects of outputClass when set). A query that is not a select leaves the body unchanged, with the count in the CamelSqlUpdateCount header.

-   With `outputType=SelectOne`: `map`, `value` or `null`, or an object of the class `outputClass` names when it is set
    
-   With `outputType=StreamList`: `iterator`
    

Not known when `outputHeader` or `noop` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).