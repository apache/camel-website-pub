# From Kafka to a Database

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

In this tutorial, orders come in on a Kafka topic, and Camel saves each one as a row in a PostgreSQL table. You start both systems on your own computer with the Camel CLI.

You need:

-   The Camel CLI, see [Getting Started](getting-started.md)
    
-   Docker or Podman, for Kafka and PostgreSQL
    

If this is your first route, start with [Your First Integration](first-integration.md), which explains each line.

## 1\. Start Kafka and PostgreSQL

```bash
$ camel infra run kafka --background
$ camel infra run postgres --background
```

Each command waits until the service is ready, and prints how to connect to it. The first time takes longer, as the container images are downloaded.

## 2\. Write the route

Make a new folder. In it, save this file as `orders-to-db.camel.yaml`:

```yaml
- route:
    id: orders-to-db
    from:
      uri: kafka:orders
      parameters:
        groupId: orders-to-db
        autoOffsetReset: earliest
      steps:
        - unmarshal:
            json: {}
        - to:
            uri: sql:INSERT INTO orders (id, customer, total) VALUES (:#id, :#customer, :#total)
        - log:
            message: "Saved order ${body[id]} of ${body[customer]}"
```

 
| Line | What it means |
| --- | --- |
| `kafka:orders` | Read the messages of the topic `orders`, with the [Kafka](../components/4.22.x/kafka-component.md) component. |
| `groupId` | The name of the consumer group. Kafka remembers for each group what it has read, so the route goes on where it stopped when you start it again. |
| `autoOffsetReset` | Where a new group starts. With `earliest` it gets the messages that are in the topic already. |
| `unmarshal`, `json` | Turns the JSON text into a `Map`, so that the next steps can use its fields. |
| `:#id`, `:#customer`, `:#total` | The fields of the order. The [SQL](../components/4.22.x/sql-component.md) component sends them to the database as parameters, and not as part of the SQL text. So an order cannot change the SQL statement. |

## 3\. Say where Kafka and the database are

Save this file as `application.properties` in the same folder:

```properties
camel.component.kafka.brokers=localhost:9092

camel.beans.postgresDS=#class:org.postgresql.ds.PGSimpleDataSource
camel.beans.postgresDS.url=jdbc:postgresql://localhost:5432/postgres
camel.beans.postgresDS.user=test
camel.beans.postgresDS.password=test
```

These are the values that `camel infra run` printed. The four lines for PostgreSQL make a `DataSource`, which is how Java programs connect to a database. There is only one, so the SQL component finds it by itself.

> **Note**
> This user and password are for the test database on your computer. For a real one, keep them out of the file, see [Security](security.md).

## 4\. Run it

```bash
$ camel run orders-to-db.camel.yaml --dev
```

When the log says `Started orders-to-db (kafka://orders)`, go to another terminal. The database is empty, so first make the table. `camel cmd send` can do that through the running integration, which knows the database:

```bash
$ camel cmd send orders-to-db --endpoint='sql:CREATE TABLE orders (id INT PRIMARY KEY, customer VARCHAR(100), total NUMERIC(10,2))'
```

Send an order to Kafka in the same way:

```bash
$ camel cmd send orders-to-db --endpoint=kafka:orders --body='{"id": 1, "customer": "Anna", "total": 250}'
```

The log of Camel says that it is saved:

```text
Saved order 1 of Anna
```

Look in the table:

```bash
$ camel cmd send orders-to-db --endpoint='sql:SELECT * FROM orders' --reply
```

The last line of the answer is the row:

```text
[{id=1, customer=Anna, total=250.00}]
```

## 5\. Add your own logic

So far every order is saved. Now save only the orders over 100. The [Filter](../components/4.22.x/eips/filter-eip.md) runs its steps only for the messages that match. Put the two last steps in it, and save the file:

```yaml
      steps:
        - unmarshal:
            json: {}
        - filter:
            expression:
              simple:
                expression: "${body[total]} > 100"
            steps:
              - to:
                  uri: sql:INSERT INTO orders (id, customer, total) VALUES (:#id, :#customer, :#total)
              - log:
                  message: "Saved order ${body[id]} of ${body[customer]}"
```

Dev mode loads the route again. Send a small order and a large one:

```bash
$ camel cmd send orders-to-db --endpoint=kafka:orders --body='{"id": 2, "customer": "Ben", "total": 40}'
$ camel cmd send orders-to-db --endpoint=kafka:orders --body='{"id": 3, "customer": "Cleo", "total": 120}'
```

The log says `Saved order 3 of Cleo`, and nothing about order 2. Look in the table again, with the same command as before:

```text
[{id=1, customer=Anna, total=250.00}, {id=3, customer=Cleo, total=120.00}]
```

This is the part that is yours. Camel reads from Kafka and writes to the database, and you decide what happens in between.

## 6\. Get the same order twice

Kafka can deliver a message more than once, for example when an application stops before Kafka knows that it has read the message. Send order 1 again, with the same command. Now the log has an error:

```text
ERROR: duplicate key value violates unique constraint "orders_pkey"
```

The table is right, as it has the order only once. But a message that comes twice is normal with Kafka, and not an error. PostgreSQL can skip a row it has already. Change the `uri` of the SQL step, and save the file:

```yaml
                  uri: sql:INSERT INTO orders (id, customer, total) VALUES (:#id, :#customer, :#total) ON CONFLICT (id) DO NOTHING
```

Dev mode loads the route again. Send order 1 once more: there is no error, and the table still has order 1 only once.

> **Note**
> After an error, Camel logs it and goes on with the next message, so the message is not in the database. To try again, or to keep the message somewhere else, see [Kafka errors](../components/next/others/kafka-errors.md) and the [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md).

## 7\. Stop

Press `Ctrl+C` to stop Camel. Then stop the two services, which also deletes their data:

```bash
$ camel infra stop kafka
$ camel infra stop postgres
```

## The finished route

**Java**

OrdersToDb.java

```java
import org.apache.camel.builder.RouteBuilder;

public class OrdersToDb extends RouteBuilder {

    @Override
    public void configure() {
        from("kafka:orders?groupId=orders-to-db&autoOffsetReset=earliest").routeId("orders-to-db")
            .unmarshal().json()
            .filter(simple("${body[total]} > 100"))
                .to("sql:INSERT INTO orders (id, customer, total) VALUES (:#id, :#customer, :#total)"
                    + " ON CONFLICT (id) DO NOTHING")
                .log("Saved order ${body[id]} of ${body[customer]}")
            .end();
    }
}
```

**XML**

orders-to-db.camel.xml

```xml
<camel>
  <route id="orders-to-db">
    <from uri="kafka:orders?groupId=orders-to-db&amp;autoOffsetReset=earliest"/>
    <unmarshal><json/></unmarshal>
    <filter>
      <simple>${body[total]} &gt; 100</simple>
      <to uri="sql:INSERT INTO orders (id, customer, total) VALUES (:#id, :#customer, :#total) ON CONFLICT (id) DO NOTHING"/>
      <log message="Saved order ${body[id]} of ${body[customer]}"/>
    </filter>
  </route>
</camel>
```

**YAML**

orders-to-db.camel.yaml

```yaml
- route:
    id: orders-to-db
    from:
      uri: kafka:orders
      parameters:
        groupId: orders-to-db
        autoOffsetReset: earliest
      steps:
        - unmarshal:
            json: {}
        - filter:
            expression:
              simple:
                expression: "${body[total]} > 100"
            steps:
              - to:
                  uri: sql:INSERT INTO orders (id, customer, total) VALUES (:#id, :#customer, :#total) ON CONFLICT (id) DO NOTHING
              - log:
                  message: "Saved order ${body[id]} of ${body[customer]}"
```

## Where to go next

 
| You want to | Go to |
| --- | --- |
| Know when Kafka sends a message again | [Kafka commits](../components/next/others/kafka-commits.md) |
| Read from a database, or insert many rows at once | [SQL](../components/4.22.x/sql-component.md) |
| Start other systems, or Kafka on another port | [Dev Services](camel-jbang-dev-services.md) |
| Write a test for the route | [Your First Integration](first-integration.md#_6_test_it) |
| Make a Spring Boot or Quarkus project of it | [Export a project](camel-jbang-projects.md) |