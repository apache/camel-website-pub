# SQL - More Queries

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to SQL Component](../sql-component.md)

Insert or update, many rows at once, `IN`, the key of a new row, large results, and SQL that changes with the message.

## Insert or Update a Row

When the row may be there already, use one statement that inserts it or updates it. Each database has its own:

 
| Database | Statement |
| --- | --- |
| PostgreSQL, SQLite | `INSERT ... ON CONFLICT (key) DO UPDATE SET ...` |
| MySQL, MariaDB | `INSERT ... ON DUPLICATE KEY UPDATE ...` |
| SQL Server, Oracle, H2, PostgreSQL 15 or later | `MERGE INTO ...` |

Here the body is a `Map` with `sku` and `qty`. A new SKU gets a row. For a SKU that is there, the quantity is added. `EXCLUDED` is the row that the `INSERT` wanted to add:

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

## Many Rows at Once

A statement for each row is slow. With `batch=true`, the body is a list with one `Map` for each row, and Camel sends all of them together.

When each row comes as a message of its own, collect them with the [Aggregate](../eips/aggregate-eip.md) EIP first. Here it takes 100 rows, or the ones that came within a second:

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

In XML, add the class `org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy` as a bean with the name `groupedBodies`.

-   **All or nothing:** the rows are saved at the end, and when one fails, none is saved. In a transaction of your route, the transaction decides. See the option `batchAutoCommitDisabled`.
    
-   **Missing values** of a `Map` are taken from the headers.
    
-   **`CamelSqlUpdateCount`** is the number of rows of all items together. Some JDBC drivers do not know it for a batch. Then it is lower, or `0`.
    
-   **With `#`**, each item is a list with the values of one row.
    

## IN with Several Values

Write `in:` before the name, and brackets around it. The value is a list, an array, or a text with commas:

**Java**

```java
from("direct:customers")
    .setHeader("names", constant("anna,bo"))
    .to("sql:SELECT * FROM orders WHERE customer IN (:#in:names) ORDER BY id")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:customers"/>
  <setHeader name="names">
    <constant>anna,bo</constant>
  </setHeader>
  <to uri="sql:SELECT * FROM orders WHERE customer IN (:#in:names) ORDER BY id"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:customers
      steps:
        - setHeader:
            name: names
            expression:
              constant:
                expression: anna,bo
        - to:
            uri: "sql:SELECT * FROM orders WHERE customer IN (:#in:names) ORDER BY id"
        - log:
            message: "${body}"
```

For a list in the body, write `(:#in:${body})`.

## The Key of a New Row

When the database makes the key of a new row, set the header `CamelSqlRetrieveGeneratedKeys` to get it:

**Java**

```java
from("direct:order")
    .setHeader("CamelSqlRetrieveGeneratedKeys", constant(true))
    .to("sql:INSERT INTO orders (customer) VALUES (:#${body})")
    .log("New order ${header.CamelSqlGeneratedKeyRows[0][id]}");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <setHeader name="CamelSqlRetrieveGeneratedKeys">
    <constant>true</constant>
  </setHeader>
  <to uri="sql:INSERT INTO orders (customer) VALUES (:#${body})"/>
  <log message="New order ${header.CamelSqlGeneratedKeyRows[0][id]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelSqlRetrieveGeneratedKeys
            expression:
              constant:
                expression: "true"
        - to:
            uri: "sql:INSERT INTO orders (customer) VALUES (:#${body})"
        - log:
            message: "New order ${header.CamelSqlGeneratedKeyRows[0][id]}"
```

The header `CamelSqlGeneratedKeyRows` is a list with a `Map` for each new row, and `CamelSqlGeneratedKeysRowCount` is the number of them. The names in the `Map` come from the database. PostgreSQL returns all columns of the row.

Some databases, such as Oracle, must know the columns. In Java, set the header `CamelSqlGeneratedColumns` to a `String[]` with their names, or an `int[]` with their numbers. When the driver counts the parameters wrong, set `parametersCount`.

## Large Results

`outputType=StreamList` gives your route the rows one by one, and not all of them in memory. Use it with [Split](../eips/split-eip.md) and `streaming`:

**Java**

```java
from("direct:report")
    .to("sql:SELECT * FROM orders ORDER BY id?outputType=StreamList&fetchSize=500")
    .split(body()).streaming()
        .log("Order ${body[id]}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:report"/>
  <to uri="sql:SELECT * FROM orders ORDER BY id?outputType=StreamList&amp;fetchSize=500"/>
  <split streaming="true">
    <simple>${body}</simple>
    <log message="Order ${body[id]}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:report
      steps:
        - to:
            uri: "sql:SELECT * FROM orders ORDER BY id"
            parameters:
              outputType: StreamList
              fetchSize: 500
        - split:
            expression:
              simple:
                expression: "${body}"
            streaming: true
            steps:
              - log:
                  message: "Order ${body[id]}"
```

> **Warning**
> Most drivers still load all rows into memory, unless you set this up:

 
| Database | What it needs |
| --- | --- |
| PostgreSQL | A transaction (`transacted`), and `fetchSize` |
| MySQL | `fetchSize=-2147483648` for one row at a time. Or `useCursorFetch=true` in the address of the database, and a `fetchSize` above 0 |
| Oracle | It reads 10 rows at a time. Set a higher `fetchSize`, as this is slow |

-   **The connection is in use** until the message is done. In a transaction, it is free after the commit, so read the rows in the same route.
    
-   **The rows can be read only once.** When reading fails, a second try fails too, so no rows are lost without an error.
    
-   **There is no `CamelSqlRowCount`**, as Camel does not know the number of rows.
    
-   **In a consumer**, the rows can be read only while the poll runs, so not after `seda`.
    
-   **With MySQL**, the connection can run no other query until all rows are read one at a time.
    

## Another Table for Each Message

A parameter can only be a value, and not the name of a table or a column. For these, use `toD`. The parameters stay parameters:

**Java**

```java
from("direct:orders")
    .toD("sql:select * from ${header.table} where customer = :#${header.customer} order by id");
```

**XML**

```xml
<route>
    <from uri="direct:orders"/>
    <toD uri="sql:select * from ${header.table} where customer = :#${header.customer} order by id"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - toD:
            uri: "sql:select * from ${header.table} where customer = :#${header.customer} order by id"
```

> **Warning**
> The text that `toD` puts in is part of the SQL. So the name of the table must come from your route, and never from a sender.

-   A computed text can have parameters with a name (`:#name`), but not with an expression. Camel refuses that with a `ResolveEndpointFailedException`.
    
-   A file is only read when the address in your route starts with `classpath:`, `file:` or similar, such as `toD("sql:classpath:sql/${header.name}.sql")`.
    

## SQL in the Body

With `useMessageBodyForSql=true`, Camel runs the SQL that is in the body. Use it only for SQL that your route makes itself, such as with a template, and never for SQL from a sender.

 
| You write in the body | Camel takes |
| --- | --- |
| `?` | The next value of the header `CamelSqlParameters`, which is a list or an array |
| `:?name` | The value with this name, when the header `CamelSqlParameters` is a `Map`. Otherwise a header or a variable |
| `:?${...}` | The result of a [Simple](../languages/simple-language.md) expression |

## Several Statements in One Query

Some drivers allow more than one statement in a query, such as MySQL with `allowMultiQueries=true`. Camel reads the result of the first one only. So use one step for each statement.