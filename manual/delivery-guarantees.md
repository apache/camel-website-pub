# Delivery Guarantees

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An application can stop at any moment: a machine fails, or Kubernetes moves the pod. What happens to the message that was in the middle of a route? It depends on one thing: **when the source forgets the message**.

![When the source forgets a message. JMS by default forgets it before the route runs, so a crash loses it. Transacted JMS, Kafka and files forget it after the route is done, so a crash repeats it. When a route hands the message to a SEDA queue, the source forgets it although the work is not done.](_images/delivery-guarantees.svg)

-   The source forgets it **before** the work is done: a crash loses the message. This is called _at most once_.
    
-   The source forgets it **after** the work is done: a crash repeats the message. This is called _at least once_.
    

There is no third option for a route that talks to two systems, because it can always stop between the two. What you can have is at least once, with steps that notice a message they have seen. The result is the same as _exactly once_.

## What each source does

   
| Source | The application crashes | A step fails | To lose nothing |
| --- | --- | --- | --- |
| JMS | **Lost** | **Lost** | `transacted=true`. The broker then delivers the message again, and moves it to its dead letter queue after some attempts. |
| Kafka | Repeated, with the records before it that were not committed yet | **Skipped**, Camel goes on with the next record | A [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md) to another topic |
| File | Repeated | Repeated, at every poll | Nothing. Use `moveFailed` for files that always fail. |
| HTTP | The caller gets no answer | The caller gets an error | The caller has to send it again |
| Timer | Lost | Lost | Read the work from a place that remembers it, such as a table |

For example, this route takes ten messages from a queue, and is killed while it works on the fourth:

  
| Route | Result after a restart | Messages |
| --- | --- | --- |
| `jms:queue:orders` | Message 4 is lost | 9 of 10 |
| `jms:queue:orders?transacted=true` | All are done once | 10 of 10 |
| `jms:queue:orders?transacted=true`, then `seda:work` | Messages 4 to 10 are lost | 3 of 10 |
| `kafka:orders` | All are done, 1 to 3 twice | 10 of 10 |

For Kafka, `breakOnFirstError=true` tries a failed record again instead of skipping it. But a record that always fails then stops all records behind it, so a dead letter topic is often the better choice.

## Do not hand over in memory

The guarantee ends where the route gives the message to another thread and does not wait. The source sees a route that is done, and forgets the message, while the work has only started. Look for these:

-   [SEDA](../components/4.22.x/seda-component.md), and the [Wire Tap](../components/4.22.x/eips/wireTap-eip.md)
    
-   `asyncConsumer=true` on JMS
    
-   the [Aggregate](../components/4.22.x/eips/aggregate-eip.md) EIP, which holds messages until a group is complete. Use a persistent repository, such as the JDBC one.
    

Use [Direct](../components/4.22.x/direct-component.md) to split a route into parts that belong together. For more messages at the same time, use the option of the consumer, such as `concurrentConsumers` on JMS or `consumersCount` on Kafka.

## Notice a message that comes twice

The simplest way is a step where twice is the same as once: write a file with the same name, set a status, or insert a row with a key that must be unique. When the step cannot do that, such as a payment or an email, put the [Idempotent Consumer](../components/4.22.x/eips/idempotentConsumer-eip.md) around it. It remembers the key of each message.

Use a key that belongs to the business, such as the order number. A message id is new when the sender sends the same order again.

> **Warning**
> By default, the key is stored _before_ the steps run. When the application crashes in between, the message comes again, but its key is already there: it is **skipped as a duplicate, and never done**. This happens with every repository that survives a restart. So do one of these:
>
> -   Store the key in the same database transaction as the work, as in the next section. After a crash, both are undone.
>     
> -   Set `eager=false`, to store the key after the steps. A crash between the two then repeats the message, and two copies that arrive at the same moment are both done.
>     
> -   Use `JdbcOrphanLockAwareIdempotentRepository`, which notices the keys of an application that crashed. See [SQL](../components/4.22.x/sql-component.md).

## Example: save an order and tell the others

An order arrives on a queue. The route has to save it in a database, and send an event to Kafka. Neither may be lost, and no order may be saved twice.

A database and Kafka cannot share a transaction. So the first route writes the event to a table, the _outbox_, in the same transaction as the order. The second route reads the table and sends the events:

**Java DSL**

```java
import javax.sql.DataSource;

import org.apache.camel.BindToRegistry;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.processor.idempotent.jdbc.JdbcMessageIdRepository;

public class Orders extends RouteBuilder {

    @BindToRegistry
    public JdbcMessageIdRepository seenOrders(DataSource ordersDb) {
        return new JdbcMessageIdRepository(ordersDb, "orders");
    }

    @Override
    public void configure() {
        from("activemq6:queue:orders?transacted=true").routeId("save-order")
            .transacted()
            .idempotentConsumer(header("orderId")).idempotentRepository("seenOrders")
                .to("sql:insert into orders (id, content) values (:#orderId, :#${body})")
                .to("sql:insert into outbox (event) values (:#orderId)")
            .end();

        from("sql:select id, event from outbox where sent = false order by id"
             + "?onConsume=update outbox set sent = true where id = :#id").routeId("publish-event")
            .setBody(simple("${body[event]}"))
            .to("kafka:order-saved");
    }
}
```

**XML DSL**

```xml
<camel>
    <bean name="seenOrders" type="org.apache.camel.processor.idempotent.jdbc.JdbcMessageIdRepository">
        <properties>
            <property key="dataSource" value="#bean:ordersDb"/>
            <property key="processorName" value="orders"/>
        </properties>
    </bean>
    <route id="save-order">
        <from uri="activemq6:queue:orders?transacted=true"/>
        <transacted/>
        <idempotentConsumer idempotentRepository="#bean:seenOrders">
            <header>orderId</header>
            <to uri="sql:insert into orders (id, content) values (:#orderId, :#${body})"/>
            <to uri="sql:insert into outbox (event) values (:#orderId)"/>
        </idempotentConsumer>
    </route>
    <route id="publish-event">
        <from uri="sql:select id, event from outbox where sent = false order by id?onConsume=update outbox set sent = true where id = :#id"/>
        <setBody>
            <simple>${body[event]}</simple>
        </setBody>
        <to uri="kafka:order-saved"/>
    </route>
</camel>
```

**YAML DSL**

```yaml
- beans:
    - name: seenOrders
      type: org.apache.camel.processor.idempotent.jdbc.JdbcMessageIdRepository
      properties:
        dataSource: "#bean:ordersDb"
        processorName: orders
- route:
    id: save-order
    from:
      uri: activemq6:queue:orders
      parameters:
        transacted: true
      steps:
        - transacted: {}
        - idempotentConsumer:
            idempotentRepository: "#bean:seenOrders"
            expression:
              header:
                expression: orderId
            steps:
              - to:
                  uri: "sql:insert into orders (id, content) values (:#orderId, :#${body})"
              - to:
                  uri: "sql:insert into outbox (event) values (:#orderId)"
- route:
    id: publish-event
    from:
      uri: "sql:select id, event from outbox where sent = false order by id"
      parameters:
        onConsume: "update outbox set sent = true where id = :#id"
      steps:
        - setBody:
            expression:
              simple:
                expression: "${body[event]}"
        - to:
            uri: kafka:order-saved
```

What happens when the application stops at any point:

 
| It stops | Then |
| --- | --- |
| while it saves the order | The database undoes the order, the event and the key. The queue delivers the message again. |
| after the database has committed, before the queue has | The queue delivers the message again. The key is there, so it is skipped. |
| after Kafka has the event, before the row is marked as sent | The event is sent again. Its readers must notice that, by the order number. |

`transacted()` uses the transaction manager of the application. With Camel Main, Camel creates one when there is exactly one `DataSource`, here the bean `ordersDb`. The tables:

```sql
create table orders (id varchar(20) primary key, content varchar(200));
create table outbox (id serial primary key, event varchar(20), sent boolean not null default false);
```

With several instances of the application, let only one run the second route, see [Clustering](clustering.md).

Another way is [Debezium](../components/4.22.x/debezium-postgres-component.md), which reads the changes of the database instead of polling a table.

## Other ways

-   **From Kafka to Kafka**: Kafka can commit the offset and the new records together. See [Kafka Transactions](../components/next/others/kafka-transactions.md).
    
-   **A queue and a database in one transaction**: possible with XA and a JTA transaction manager. It is more to set up and to operate than the idempotent consumer above. See [Transactional Client](../components/4.22.x/eips/transactional-client.md).
    
-   **Systems without transactions**, such as a booking by HTTP: undo the earlier steps with the [Saga](../components/4.22.x/eips/saga-eip.md) EIP.
    

## Test it

Send ten messages with a number, let each take half a second, and stop the application in the middle with `kill -9`. Start it again, and count. It takes a few minutes, and shows more than any table. For failures of other systems, see [Chaos Testing](chaos-testing.md).