# Debezium

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Your route gets a message for each row that somebody adds, changes or deletes in a database. This is called _change data capture_. You do not change the application that writes to the database, and you do not query the tables again and again.

![An application writes to the table orders in a database. The database writes each change into its log. Debezium, which runs inside Camel, reads this log, and the route gets one message for each change. Debezium saves its position in a file, so that it goes on from there after a restart.](_images/debezium-summary.svg)

[Debezium](https://debezium.io/) reads the log that the database writes for its own use, such as the binlog of MySQL. It runs inside your Camel application. You do not need Kafka or Kafka Connect.

## Choose Your Database

Each database needs a setting before Debezium can read its log. The page of each component shows the commands:

  
| Database | Component | What the database needs |
| --- | --- | --- |
| MySQL | [debezium-mysql](debezium-mysql-component.md) | A user with the right to read the binlog. MySQL 8 has the binlog by default |
| PostgreSQL | [debezium-postgres](debezium-postgres-component.md) | `wal_level=logical`, and a publication for your tables |
| SQL Server | [debezium-sqlserver](debezium-sqlserver-component.md) | Change data capture switched on, for the database and for each table |
| Oracle | [debezium-oracle](debezium-oracle-component.md) | Archive log mode, supplemental logging, and a user for LogMiner |
| Db2 | [debezium-db2](debezium-db2-component.md) | The capture agent of Db2, and each table in capture mode |
| MongoDB | [debezium-mongodb](debezium-mongodb-component.md) | A replica set, also when it has only one server |

## Example

This route writes each change of the table `orders` in a PostgreSQL database into the log. With another database, it is almost the same:

**Java**

```java
from("debezium-postgres:orders?tableIncludeList=public.orders"
    + "&offsetStorageFileName=data/orders.dat")
    .log("${header.CamelDebeziumOperation}: ${body}");
```

**XML**

```xml
<route>
  <from uri="debezium-postgres:orders?tableIncludeList=public.orders&amp;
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
        offsetStorageFileName: data/orders.dat
      steps:
        - log:
            message: "${header.CamelDebeziumOperation}: ${body}"
```

The rest goes into `application.properties`:

```properties
camel.component.debezium-postgres.database-hostname = localhost
camel.component.debezium-postgres.database-dbname = shop
camel.component.debezium-postgres.database-user = debezium
camel.component.debezium-postgres.database-password = {{env:DB_PASSWORD}}
camel.component.debezium-postgres.plugin-name = pgoutput
camel.component.debezium-postgres.publication-name = orders_pub
camel.component.debezium-postgres.topic-prefix = shop
```

Create the folder `data` before you start, as the route does not start without it.

The first start gives you all rows that are in the table, with the operation `r`. After that, you get each change when it happens:

```text
r: Struct{id=1,product=bike,amount=1}
c: Struct{id=2,product=lamp,amount=3}
u: Struct{id=1,product=bike,amount=5}
d:
```

-   `orders` after the colon is a name that you choose. Debezium saves its position under this name, so do not change it later.
    
-   `topicPrefix` is a name for the database. It is required, also without Kafka. When your application has two of these routes for the same kind of database, give each one its own `topicPrefix`. With the same one, the second route waits for about two minutes before it reads anything, as the metrics of both have the same name.
    

## What You Get

The header `CamelDebeziumOperation` tells you what has happened:

   
| Header | What has happened | Body | Old row |
| --- | --- | --- | --- |
| `c` | A new row | The row | Empty |
| `u` | A row was changed | The row after the change | The row before the change |
| `d` | A row was deleted | Empty | The row that is gone |
| `r` | The row was there at the first start | The row | Empty |
| `t` | The table was emptied with `TRUNCATE`. You only get this with `skippedOperations=none` | Empty | Empty |

The old row is in the header `CamelDebeziumBefore`. Not every database gives you this row. See the page of your database.

These headers help you too:

 
| Header | What is in it |
| --- | --- |
| `CamelDebeziumKey` | The primary key of the row, also for a deleted row. Read one column with `${header.CamelDebeziumKey.getInt32('id')}`, or with `getInt64` or `getString` when the column has another type |
| `CamelDebeziumSourceMetadata` | A `Map` with the place of the change, such as `${header.CamelDebeziumSourceMetadata[table]}` |
| `CamelDebeziumIdentifier` | The table as one text, such as `shop.public.orders` |
| `CamelDebeziumDdlSQL` | The SQL command, when somebody has changed the table itself |

MySQL, SQL Server, Oracle and Db2 also send a message when a table is created or changed. Such a message has no operation and no body, and some of them come at the first start too. Set `includeSchemaChanges=false` when you do not want them.

## Use the Row

The body is a `Struct`, a class of Kafka Connect. Convert it to a `Map` first. Then you can read a column with `${body[product]}`, or make JSON from it. This route sends each row to Kafka, and handles deleted rows on their own, as they have no body:

**Java**

```java
from("debezium-postgres:orders?tableIncludeList=public.orders"
    + "&offsetStorageFileName=data/orders.dat")
    .choice()
        .when(header("CamelDebeziumOperation").isEqualTo("d"))
            .log("Deleted: ${header.CamelDebeziumKey.getInt32('id')}")
        .otherwise()
            .convertBodyTo(Map.class)
            .marshal().json()
            .to("kafka:orders");
```

**XML**

```xml
<route>
  <from uri="debezium-postgres:orders?tableIncludeList=public.orders&amp;
             offsetStorageFileName=data/orders.dat"/>
  <choice>
    <when>
      <simple>${header.CamelDebeziumOperation} == 'd'</simple>
      <log message="Deleted: ${header.CamelDebeziumKey.getInt32('id')}"/>
    </when>
    <otherwise>
      <convertBodyTo type="java.util.Map"/>
      <marshal>
        <json/>
      </marshal>
      <to uri="kafka:orders"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: debezium-postgres:orders
      parameters:
        tableIncludeList: public.orders
        offsetStorageFileName: data/orders.dat
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelDebeziumOperation} == 'd'"
                steps:
                  - log:
                      message: "Deleted: ${header.CamelDebeziumKey.getInt32('id')}"
            otherwise:
              steps:
                - convertBodyTo:
                    type: java.util.Map
                - marshal:
                    json: {}
                - to:
                    uri: kafka:orders
```

> **Caution**
> Do not leave out the `Map`. JSON made directly from the `Struct` is `{}` for each row, and there is no error.

MongoDB is different: there, the body is JSON text already.

Numbers and dates look strange at first. These two options make them easy to read:

  
| Column | By default | With the option |
| --- | --- | --- |
| `DECIMAL`, `NUMERIC` | A `BigDecimal`, and a number in JSON | `decimalHandlingMode=string`: `"499.50"` |
| Date and time | A number, such as `1798884000000`. It counts from 1970 in days, milliseconds or microseconds, depending on the type of the column | `timePrecisionMode=isostring`: `"2027-01-02T10:00:00Z"` |

_Java-only: the types of the columns_

```java
from("debezium-postgres:orders")
    .process(exchange -> {
        Struct row = exchange.getMessage().getBody(Struct.class);
        if (row != null) {
            Schema schema = row.schema();
            log.info("Type of amount: {}", schema.field("amount").schema());
        }
    });
```

## Choose Tables and Columns

Without `tableIncludeList`, you get the changes of all tables. Name the ones that you need:

  
| Option | Example | What it does |
| --- | --- | --- |
| `tableIncludeList` | `public.orders,public.items` | Only these tables. Write the schema, or for MySQL the database, before the name |
| `tableExcludeList` | `public.log_.*` | All tables except these. All four options take regular expressions |
| `columnExcludeList` | `public.customers.password` | Leaves out a column |
| `columnIncludeList` | `public.orders.id,public.orders.amount` | Only these columns |
| `skippedOperations` | `u,d` | Does not send these operations. The default is `t`. With `none`, you get all |

For MongoDB, the options are `collectionIncludeList` and `collectionExcludeList`.

## The First Start

At the first start, Debezium reads all rows of your tables. This is called a _snapshot_, and can take long for a big table. Changes that happen in the meantime are not lost: they come after it. Set `snapshotMode` when you want something else:

 
| Mode | What it does |
| --- | --- |
| `initial` | Reads all rows at the first start, and then only the changes. This is the default |
| `no_data` | Does not read the rows, and only gives you the changes from now on |
| `always` | Reads all rows at each start |
| `initial_only` | Reads all rows, and then stops |
| `when_needed` | As `initial`, and also reads all rows when the database no longer has the log from the saved position |
| `recovery` | Makes a lost schema history file again, see below. Only for MySQL, SQL Server, Oracle and Db2 |

## Where the Position Is Saved

Debezium saves how far it has read, so that it goes on from there after a restart. There are two files:

  
| Option | What is in the file | When it is lost |
| --- | --- | --- |
| `offsetStorageFileName` | The position in the log of the database | Debezium starts as for the first time. You get all rows again, and miss the changes between |
| `schemaHistoryInternalFileFilename` | How the tables looked over time. MySQL, SQL Server, Oracle and Db2 need it | The route does not start: `The db history topic is missing`. Start it once with `snapshotMode=recovery`. This only works when no table was changed since the last saved position |

Each route needs its own files. Both are in the folder where the application runs, unless you write a full path. Camel does not create the folder of the first file, and the route fails at the start when it is missing.

> **Caution**
> In a container, the files are gone after each restart. Put them on a volume that stays, such as a persistent volume of Kubernetes, or save the position in Kafka.

To save the position in a Kafka topic, set these options:

```properties
camel.component.debezium-postgres.offset-storage = org.apache.kafka.connect.storage.KafkaOffsetBackingStore
camel.component.debezium-postgres.offset-storage-topic = orders-offsets
camel.component.debezium-postgres.offset-storage-partitions = 1
camel.component.debezium-postgres.offset-storage-replication-factor = 3
camel.component.debezium-postgres.additional-properties[bootstrap.servers] = localhost:9092
```

When your Kafka needs a login, add its settings in the same way, such as `additional-properties[security.protocol]`. Debezium does not use the options of the Kafka component. For the schema history, there is `schemaHistoryInternal=io.debezium.storage.kafka.history.KafkaSchemaHistory`, with its options `schemaHistoryInternalKafkaTopic` and `schemaHistoryInternalKafkaBootstrapServers`.

## When Something Goes Wrong

  
| What happens | What Debezium does | What you can do |
| --- | --- | --- |
| Your route fails for a change | Camel logs the error and goes on with the next change. **The failed one does not come again** | Keep it with a [Dead Letter Channel](eips/dead-letter-channel.md), and let Camel try a few times before. Or set `breakOnFirstError=true`. Then the consumer stops at this change and does not save its position. Together with `restartOnFailure=true`, it starts again and the same change comes again |
| The application is killed | It goes on from the last saved position. This is saved about once a minute, so the last changes come again | Make sure that a change can come twice, for example with an [Idempotent Consumer](eips/idempotentConsumer-eip.md) |
| You stop the application | The position is saved. A change that is just being tried again is not finished, so it comes again after the next start | Make sure that this change can come twice |
| The database is away for a while | It connects again by itself, and you get what you have missed | Nothing. `errorsMaxRetries` limits how often it tries, and `-1`, the default, has no limit |
| The application is stopped for too long | The database no longer has the log, or its disk gets full. This depends on the database | See the page of your database. Use `snapshotMode=when_needed` to read all rows again |
| The login or the setup is wrong | The route does not start, and the error has the reason | Look at the last `Caused by` in the log |
| Debezium stops with another error | Camel logs the error, and you get no more changes. The health check of the route is `DOWN` | Set `restartOnFailure=true`. Then Camel starts Debezium again after `restartDelay`, 10 seconds by default |

Work through the changes in the same thread. With [seda](seda-component.md) or another step that goes on in the background, Debezium saves the position before your work is done.

### Several Copies of Your Application

Only one copy may read the changes. Two of them do not share the work. Depending on the database, the second one stops the first one, gets nothing, or gets each change too. Use the [Master](master-component.md) component, so that only one of them runs, and the next one takes over. Then both need the same files, or the position in Kafka.

## Settings Without an Option

Debezium has more settings than Camel has options. Write `additionalProperties.` before the name. This is also how you use the _transformations_ of Debezium. Here, one of them makes a flat row out of each event, with the operation as the column `__op`:

```yaml
- route:
    from:
      uri: debezium-postgres:orders
      parameters:
        tableIncludeList: public.orders
        offsetStorageFileName: data/orders.dat
        additionalProperties.transforms: unwrap
        additionalProperties.transforms.unwrap.type: io.debezium.transforms.ExtractNewRecordState
        additionalProperties.transforms.unwrap.add.fields: op
      steps:
        - log:
            message: "${body}"
```

You seldom need this one in Camel, as the body is the row already. With it, the headers `CamelDebeziumBefore` and `CamelDebeziumSourceMetadata` are empty, and a deleted row has no operation.

Look at [Debezium Engine](https://debezium.io/documentation/reference/3.8/development/engine.html#engine-properties) for the settings of the engine, and at the page of your database for the others.

## Debezium components

See the following for usage of each component:

[Debezium DB2 Connector](debezium-db2-component.md)

Capture the row changes of tables in an IBM Db2 database with the Debezium Db2 connector.

[Debezium MongoDB Connector](debezium-mongodb-component.md)

Capture the document changes of collections in a MongoDB replica set or sharded cluster with the Debezium MongoDB connector.

[Debezium MySQL Connector](debezium-mysql-component.md)

Capture the row changes of tables in a MySQL database with the Debezium MySQL connector.

[Debezium Oracle Connector](debezium-oracle-component.md)

Capture the row changes of tables in an Oracle database with the Debezium Oracle connector.

[Debezium PostgreSQL Connector](debezium-postgres-component.md)

Capture the row changes of tables in a PostgreSQL database with the Debezium PostgreSQL connector.

[Debezium SQL Server Connector](debezium-sqlserver-component.md)

Capture the row changes of tables in a SQL Server database with the Debezium SQL Server connector.