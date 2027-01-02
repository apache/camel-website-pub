# SQL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read and write the rows of a database with your own SQL.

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

Jump to: [Endpoint Options](#_generated_endpoint) (51) | [Component Options](#_generated_component) (12) | [Message Headers](#_generated_headers) (9) | [Message Body](#_generated_body)

## Example

The first route writes an order. The second one looks for new orders, and marks each one as done:

**Java**

```java
from("timer:order?repeatCount=1")
    .setBody(constant("anna"))
    .to("sql:INSERT INTO orders (customer) VALUES (:#${body})");

from("sql:SELECT * FROM orders WHERE status = 'NEW'"
        + "?onConsume=UPDATE orders SET status = 'DONE' WHERE id = :#id")
    .log("Order ${body[id]} of ${body[customer]}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:order?repeatCount=1"/>
    <setBody>
      <constant>anna</constant>
    </setBody>
    <to uri="sql:INSERT INTO orders (customer) VALUES (:#${body})"/>
  </route>
  <route>
    <from uri="sql:SELECT * FROM orders WHERE status = 'NEW'?onConsume=UPDATE orders SET status = 'DONE' WHERE id = :#id"/>
    <log message="Order ${body[id]} of ${body[customer]}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:order
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: anna
        - to:
            uri: "sql:INSERT INTO orders (customer) VALUES (:#${body})"
- route:
    from:
      uri: "sql:SELECT * FROM orders WHERE status = 'NEW'"
      parameters:
        onConsume: "UPDATE orders SET status = 'DONE' WHERE id = :#id"
      steps:
        - log:
            message: "Order ${body[id]} of ${body[customer]}"
```

To try it, start PostgreSQL with the Camel CLI, which needs Docker or Podman, and make the table:

```bash
camel infra run postgres --background
docker exec camel-postgres psql -U test postgres -c \
  "CREATE TABLE orders (id SERIAL PRIMARY KEY,
    customer VARCHAR(50), status VARCHAR(10) DEFAULT 'NEW')"
```

Put the address of the database in `application.properties`. The first command has printed these lines:

```properties
camel.beans.postgresDS=#class:org.postgresql.ds.PGSimpleDataSource
camel.beans.postgresDS.url=jdbc:postgresql://localhost:5432/postgres
camel.beans.postgresDS.user=test
camel.beans.postgresDS.password=test
```

Then `camel run orders.camel.yaml application.properties` logs `Order 1 of anna`.

## The Database

Camel needs a `DataSource`, which is the connection to the database. When your application has only one, Camel finds it by itself.

 
| Your application | Where you set it |
| --- | --- |
| Spring Boot | `spring.datasource.url`, `spring.datasource.username` and `spring.datasource.password`, with `camel-sql-starter`, `spring-boot-starter-jdbc` and the JDBC driver as dependencies |
| Quarkus | `quarkus.datasource.jdbc.url`, `quarkus.datasource.username` and `quarkus.datasource.password`, with the extension of your database, such as `quarkus-jdbc-postgresql` |
| Camel CLI and Camel Main | A bean in `application.properties`, as in the example above, or in a route file |

With more than one, give the name of the bean in each address: `sql:SELECT * FROM orders?dataSource=#shopDb`.

> **Tip**
> The `DataSource` of the example makes a new connection for each statement, which is slow. Use a connection pool in production. Spring Boot and Quarkus have one already. See [Connections](others/sql-connections.md).

## Values from the Message

Put a parameter where a value of the message goes. Camel gives the value to the database apart from the SQL, so you need no quotes around it.

 
| You write | Camel takes |
| --- | --- |
| `:#qty` | The value with the name `qty` of the body, when the body is a `Map`, such as a row or JSON that is unmarshalled. Otherwise the header `qty`, and then the variable `qty` |
| `:#${body.qty}` | The result of any [Simple](languages/simple-language.md) expression |
| `:#in:ids` | Several values, for `IN`. See [IN](others/sql-queries.md#_in_with_several_values) |
| `#` | The next value of the body, when the body is a list, or a text with commas. Camel writes this sign for the `?` of JDBC, as `?` starts the options of an address |

For example, for a body such as `{"sku": "mug", "qty": 2}`:

**Java**

```java
from("direct:stock")
    .unmarshal().json()
    .to("sql:UPDATE stock SET qty = :#qty WHERE sku = :#sku");
```

**XML**

```xml
<route>
  <from uri="direct:stock"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <to uri="sql:UPDATE stock SET qty = :#qty WHERE sku = :#sku"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - unmarshal:
            json: {}
        - to:
            uri: "sql:UPDATE stock SET qty = :#qty WHERE sku = :#sku"
```

> **Warning**
> Never build SQL from the message, such as with `toD` or a template. A sender could then run SQL of their own (SQL injection). Use parameters for all values.

Some more things to know:

-   **The name must exist.** When there is no value for `:#qty`, the step fails. But for `:#${header.qty}` without this header, the database gets `NULL`.
    
-   **The type must fit.** Some databases, such as PostgreSQL, do not take the text `"2"` for a number. Convert it first, such as with `convertBodyTo`, or in the SQL with `CAST(:#qty AS INT)`.
    
-   **For `LIKE`**, put the `%` signs next to the parameter: `LIKE '%' || :#word || '%'`.
    
-   **In a consumer**, there is no message yet. Call a bean there: `:#${bean:myIds.next}`.
    

### SQL in a File

Longer SQL is easier to read in a file. Write `sql:classpath:sql/orders.sql`, or `file:` for a file that is not in your application:

```sql
-- orders of a customer, the newest first
SELECT *
FROM orders
WHERE customer = :#customer
ORDER BY id DESC
```

## The Result

A `SELECT` puts the rows in the body, as a list with one `Map` for each row. So `${body[0][customer]}` is the customer of the first row. Use the option `outputType` to change this:

 
| `outputType` | The body |
| --- | --- |
| `SelectList` | A list with all rows. It is empty when there are none. This is the default |
| `SelectOne` | Only one row. When the row has only one column, the body is its value, such as a number. It is `null` when there is no row. More than one row is an error |
| `StreamList` | The rows one by one, for a large result. See [Large Results](others/sql-queries.md#_large_results) |

With `outputClass=com.foo.Order`, each row is an object of this class instead of a `Map`.

The number of rows is in the header `CamelSqlRowCount`.

**An `INSERT`, `UPDATE` or `DELETE`** does not change the body. The header `CamelSqlUpdateCount` has the number of rows that were changed. Check it when you must know if the row was there.

To look something up and keep your body, put the result in a header:

**Java**

```java
from("direct:order")
    .to("sql:SELECT email FROM customers WHERE name = :#${body}"
            + "?outputType=SelectOne&outputHeader=email")
    .log("Send a mail about ${body} to ${header.email}");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <to uri="sql:SELECT email FROM customers WHERE name = :#${body}?outputType=SelectOne&amp;outputHeader=email"/>
  <log message="Send a mail about ${body} to ${header.email}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: "sql:SELECT email FROM customers WHERE name = :#${body}"
            parameters:
              outputType: SelectOne
              outputHeader: email
        - log:
            message: "Send a mail about ${body} to ${header.email}"
```

## Poll a Table

With `from("sql:...")`, Camel runs the query again and again, by default 500 milliseconds after the last time (`delay`). Each row is a message, with the row as a `Map` in the body.

> **Warning**
> Camel does not remember which rows it has read. So change or delete each row after it, or the next poll reads it again.

 
| Option | The SQL runs |
| --- | --- |
| `onConsume` | After a row was processed without an error. `:#id` is the column `id` of this row |
| `onConsumeFailed` | After a row has failed |
| `onConsumeBatchComplete` | Once after all rows of a poll. It has no parameters, and it does not run when a row has failed |

**Java**

```java
from("sql:SELECT * FROM orders WHERE status = 'NEW' ORDER BY id"
        + "?onConsume=UPDATE orders SET status = 'DONE' WHERE id = :#id"
        + "&onConsumeFailed=UPDATE orders SET status = 'FAILED' WHERE id = :#id")
    .to("direct:order");
```

**XML**

```xml
<route>
  <from uri="sql:SELECT * FROM orders WHERE status = 'NEW' ORDER BY id?onConsume=UPDATE orders SET status = 'DONE' WHERE id = :#id&amp;onConsumeFailed=UPDATE orders SET status = 'FAILED' WHERE id = :#id"/>
  <to uri="direct:order"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: "sql:SELECT * FROM orders WHERE status = 'NEW' ORDER BY id"
      parameters:
        onConsume: "UPDATE orders SET status = 'DONE' WHERE id = :#id"
        onConsumeFailed: "UPDATE orders SET status = 'FAILED' WHERE id = :#id"
      steps:
        - to:
            uri: direct:order
```

-   **Without `onConsumeFailed`**, a row that fails comes again at each poll, twice a second, for ever.
    
-   **A plus sign** in these options becomes a space. Put the SQL in `RAW()`: `onConsumeFailed=RAW(UPDATE orders SET tries = tries + 1 WHERE id = :#id)`.
    
-   **To see if the SQL has changed the row**, set `expectedUpdateCount=1`. When it changes another number of rows, this is an error for the exception handler of the consumer. With `breakBatchOnConsumeFail=true`, the poll ends there.
    
-   **To stop at the first row that fails**, set `transacted=true`. The other rows wait for the next poll, and `onConsumeFailed` does not run.
    

 
| You want | Use |
| --- | --- |
| All rows of a poll in one message, as a list | `useIterator=false`, and `routeEmptyResultSet=true` to get an empty list too |
| Not too many rows in a poll | `maxMessagesPerPoll=100` |
| To run the query only once | `repeatCount=1` |
| To poll at other times | The options of [Scheduled Polling](../../manual/scheduled-polling.md) |

### Several Instances of Your Application

Two instances that poll the same table both get the same rows. To avoid this, let only one of them poll, with the [Master](master-component.md) component.

With PostgreSQL, the instances can also share the rows. Use an `UPDATE` that returns the rows it has changed, so each row goes to only one instance:

**Java**

```java
from("sql:UPDATE orders SET status = 'WORK' WHERE status = 'NEW' RETURNING *"
        + "?onConsume=UPDATE orders SET status = 'DONE' WHERE id = :#id"
        + "&onConsumeFailed=UPDATE orders SET status = 'FAILED' WHERE id = :#id")
    .to("direct:order");
```

**XML**

```xml
<route>
  <from uri="sql:UPDATE orders SET status = 'WORK' WHERE status = 'NEW' RETURNING *?onConsume=UPDATE orders SET status = 'DONE' WHERE id = :#id&amp;onConsumeFailed=UPDATE orders SET status = 'FAILED' WHERE id = :#id"/>
  <to uri="direct:order"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: "sql:UPDATE orders SET status = 'WORK' WHERE status = 'NEW' RETURNING *"
      parameters:
        onConsume: "UPDATE orders SET status = 'DONE' WHERE id = :#id"
        onConsumeFailed: "UPDATE orders SET status = 'FAILED' WHERE id = :#id"
      steps:
        - to:
            uri: direct:order
```

When an instance crashes, its rows stay in `WORK`. Look for old ones, and set them to `NEW` again.

## Several Statements Together

Each step is saved in the database at once. When a later step fails, the earlier ones stay. To save all of them or none, use a transaction, see the [Transactional Client](eips/transactional-client.md).

## More About SQL

 
| Page | What is on it |
| --- | --- |
| [More Queries](others/sql-queries.md) | Insert or update, many rows at once, `IN`, the key of a new row, large results, and another table for each message |
| [Idempotent Repository](others/sql-idempotent-repository.md) | Remember in a table which messages were processed already, with a `DataSource` or a `JdbcTemplate` of your own |
| [Aggregation Repository](others/sql-aggregation-repository.md) | Keep the groups of the Aggregate EIP in tables, so they are still there after a crash |
| [Connections](others/sql-connections.md) | Connection pools and timeouts, another database for each message, new passwords, secrets from a table |
| [SQL Stored](sql-stored-component.md) | Call a stored procedure |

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