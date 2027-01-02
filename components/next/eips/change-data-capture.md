# Change Data Capture

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Use Change Data Capture when your route must know about each change in a database, and you cannot change the application that writes it. Each new, changed or deleted row becomes a message.

![An application writes to the table orders in a database. The database writes each change into its log. Debezium, which runs inside Camel, reads this log, and the route gets one message for each change. Debezium saves its position in a file, so that it goes on from there after a restart.](../_images/debezium-summary.svg)

## Example

Camel does this with [Debezium](https://debezium.io/). This route gets each change of the table `orders`:

**Java**

```java
from("debezium-postgres:orders?tableIncludeList=public.orders"
    + "&slotName=orders"
    + "&offsetStorageFileName=data/orders.dat")
    .log("${header.CamelDebeziumOperation}: ${body}");
```

**XML**

```xml
<route>
  <from uri="debezium-postgres:orders?tableIncludeList=public.orders&amp;
             slotName=orders&amp;
             offsetStorageFileName=data/orders.dat"/>
  <log message="${header.CamelDebeziumOperation}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: debezium-postgres:orders
      parameters:
        tableIncludeList: public.orders
        slotName: orders
        offsetStorageFileName: data/orders.dat
      steps:
        - log:
            message: "${header.CamelDebeziumOperation}: ${body}"
```

The header `CamelDebeziumOperation` is `c` for a new row, `u` for a changed one, and `d` for a deleted one. The page [Debezium](../debezium-summary.md) explains how to connect, what is in the message, and what happens when something goes wrong.

There is a component for MySQL, PostgreSQL, SQL Server, Oracle, Db2 and MongoDB. A larger example with Azure Event Hubs and Blob Storage is in [camel-examples](https://github.com/apache/camel-examples/tree/main/debezium-eventhubs-blob).

## Debezium or a Query?

You can also ask the database again and again, with the [SQL](../sql-component.md) component. This is simpler, but it sees less:

  
|  | Debezium | SQL query |
| --- | --- | --- |
| Deleted rows | Yes | No |
| Two changes shortly after each other | You get both | You only see the last one |
| The row before the change | Yes, when the database has it in its log | No |
| What the database needs | A setting of the server, and a user with more rights | A column that tells which rows are new |
| Load on the database | Small, as Debezium reads the log | A query each time |