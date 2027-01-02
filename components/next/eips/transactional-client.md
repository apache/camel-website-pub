# Transactional Client

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

In a transaction, all changes happen, or none of them. The most common use is a route that changes more than one row in a database, or that reads a message from a queue and stores it in a database. It is the [Transactional Client](https://www.enterpriseintegrationpatterns.com/TransactionalClient.html) from the [EIP patterns](enterprise-integration-patterns.md).

![When both updates work, the transaction commits. When the second update fails, the transaction rolls back, and the first change is gone too](_images/eip/transaction-steps.svg)

## Example

Ann sends money to Bob. Put `transacted` right after `from`, and both updates are in one transaction:

**Java**

```java
from("direct:transfer")
    .transacted()
    .to("sql:update account set balance = balance + :#amount where name = :#to")
    .to("sql:update account set balance = balance - :#amount where name = :#from");
```

**XML**

```xml
<route>
  <from uri="direct:transfer"/>
  <transacted/>
  <to uri="sql:update account set balance = balance + :#amount where name = :#to"/>
  <to uri="sql:update account set balance = balance - :#amount where name = :#from"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:transfer
      steps:
        - transacted: {}
        - to:
            uri: "sql:update account set balance = balance + :#amount where name = :#to"
        - to:
            uri: "sql:update account set balance = balance - :#amount where name = :#from"
```

When Ann does not have enough money, the second update fails, because the table has a rule that a balance is never below 0. The first update is rolled back, and the message fails with the exception.

`transacted` is for the whole route, wherever it is written. For many routes, put it in a [route configuration](../../../manual/route-configuration.md).

## Set Up the Transaction Manager

Camel does not manage the transactions itself. It uses the _transaction manager_ of Spring, or one for the standard JTA. With one database, there is little to do:

 
| Runtime | What to do |
| --- | --- |
| Camel CLI | Set up one `DataSource`, as below. Camel makes a transaction manager for it. |
| Camel Main | The same, and add `camel-spring` to `camel-sql`. |
| Spring Boot | Add `spring-boot-starter-jdbc` to `camel-sql-starter`. Spring Boot makes the `DataSource` and the transaction manager from `spring.datasource.*`. |
| Quarkus | Add `camel-quarkus-jta` to `camel-quarkus-sql`. It uses the transaction manager of Quarkus, which is Narayana. |

With the Camel CLI, this is the `DataSource` of the example:

application.properties

```properties
camel.jbang.dependencies = camel:sql,com.h2database:h2:2.4.240

camel.beans.bank = #class:org.h2.jdbcx.JdbcDataSource
camel.beans.bank.url = jdbc:h2:mem:bank;DB_CLOSE_DELAY=-1
```

Keep `camel:sql` in the dependencies, also when Camel would find it itself. Without it, the route can run without a transaction ([CAMEL-29084](https://issues.apache.org/jira/browse/CAMEL-29084)).

Look in the log at the start. A line such as _Using a local JdbcTransactionManager for transacted routes_ says that it works. The warning _the route runs without a transaction_ says that it does not.

 
| Your route changes | What you need |
| --- | --- |
| One database | The transaction manager of this database, such as `JdbcTransactionManager` or `JpaTransactionManager` |
| One message broker | Only `transacted=true` on the JMS endpoint. See [A Message Queue and a Database](#_jms_endpoints_and_transacted_routes). |
| A database and a broker, and it is fine when a message comes again | `transacted=true` on the JMS endpoint, and `transacted` in the route with the transaction manager of the database. This is enough for most applications. |
| Two databases, or a database and a broker, as one transaction | A JTA transaction manager with XA, such as [Narayana](https://www.narayana.io/) or [Atomikos](https://www.atomikos.com/). The database driver and the JMS client must support XA too. |
| Web services and other systems without transactions | A [Saga](saga-eip.md) |

With two or more transaction managers, a route with `transacted` does not start, because Camel does not choose one. With Spring, it takes the one with `@Primary`. Otherwise, give the route a [policy](#_using_different_transaction_propagations) with the right one.

## Which Components Take Part

 
| Component | In the transaction |
| --- | --- |
| [SQL](../sql-component.md), [Spring JDBC](../spring-jdbc-component.md), [JPA](../jpa-component.md) | Yes |
| [MyBatis](../mybatis-component.md) | Yes, with some [configuration](../mybatis-component.md#_participating_in_transactions) |
| [JMS](../jms-component.md), [ActiveMQ](../activemq6-component.md) | Yes, see [below](#_jms_endpoints_and_transacted_routes) |
| [Simple JMS](../sjms-component.md) | Only its own transaction with the broker |
| [Kafka](../kafka-component.md) | Only its own, see [Kafka transactions](../others/kafka-transactions.md) |
| [JDBC](../jdbc-component.md) | No. Use Spring JDBC instead. |
| Files, FTP, HTTP, cloud storage and all others | No. What they did stays, also after a rollback. |
> **Tip**
> Put a step that does not take part, such as an HTTP call, after the database steps. When it fails, the database is rolled back.

## Which Steps Are in the Transaction

A transaction belongs to one thread. So a step in another thread is not part of it:

  
| Step | In the transaction | Why |
| --- | --- | --- |
| The steps of the route | Yes | Also the ones before `transacted` |
| A route that is called with [Direct](../direct-component.md) | Yes | It runs in the same thread |
| A route that is called with [SEDA](../seda-component.md) or [Wire Tap](wireTap-eip.md) | No | It runs in another thread |
| `onCompletion` | No | It runs after the commit or the rollback |
| `interceptFrom` | No | It runs before the transaction starts |

When a route without `transacted` calls one that has it, the transaction is only for the called route. It ends when this route returns.

Keep a transaction short, because it holds a connection and locks rows. Also [Delay](delay-eip.md), [Throttle](throttle-eip.md) and [Threads](threads-eip.md) keep it open while the message waits: in a transacted route, they do not use another thread.

## When a Step Fails

> **Warning**
> An exception that you handle does not roll back. After `handled(true)` or a `doCatch`, the transaction commits, and what was done before the error stays.

To answer the caller with a message of your own _and_ roll back, add `markRollbackOnly`:

**Java**

```java
onException(Exception.class)
    .handled(true)
    .setBody(constant("The transfer is not possible"))
    .markRollbackOnly();

from("direct:transfer")
    .transacted()
    .to("sql:update account set balance = balance + :#amount where name = :#to")
    .to("sql:update account set balance = balance - :#amount where name = :#from");
```

**XML**

```xml
<camel>

  <routeConfiguration>
    <onException>
      <exception>java.lang.Exception</exception>
      <handled>
        <constant>true</constant>
      </handled>
      <setBody>
        <constant>The transfer is not possible</constant>
      </setBody>
      <rollback markRollbackOnly="true"/>
    </onException>
  </routeConfiguration>

  <route>
    <from uri="direct:transfer"/>
    <transacted/>
    <to uri="sql:update account set balance = balance + :#amount where name = :#to"/>
    <to uri="sql:update account set balance = balance - :#amount where name = :#from"/>
  </route>

</camel>
```

**YAML**

```yaml
- onException:
    exception:
      - java.lang.Exception
    handled:
      constant:
        expression: "true"
    steps:
      - setBody:
          expression:
            constant:
              expression: The transfer is not possible
      - rollback:
          markRollbackOnly: true
- route:
    from:
      uri: direct:transfer
      steps:
        - transacted: {}
        - to:
            uri: "sql:update account set balance = balance + :#amount where name = :#to"
        - to:
            uri: "sql:update account set balance = balance - :#amount where name = :#from"
```

-   The error handler and its redeliveries run in the same transaction, with the same connection. So a redelivery does not help when the connection is lost. Let the broker send the message again instead.
    
-   When the transaction itself cannot start or commit, such as when the database is down, `onException` of this route is not called. The message fails with this exception.
    

## A Message Queue and a Database

There are two settings with the same name. `transacted=true` on the JMS endpoint is for the message, and `transacted` in the route is for the database. This route has both:

**Java**

```java
from("jms:queue:orders?transacted=true")
    .transacted()
    .to("sql:insert into orders (id, item) values (:#id, :#item)")
    .to("bean:check");
```

**XML**

```xml
<route>
  <from uri="jms:queue:orders?transacted=true"/>
  <transacted/>
  <to uri="sql:insert into orders (id, item) values (:#id, :#item)"/>
  <to uri="bean:check"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders?transacted=true
      steps:
        - transacted: {}
        - to:
            uri: "sql:insert into orders (id, item) values (:#id, :#item)"
        - to:
            uri: bean:check
```

When the last step fails:

   
| On the endpoint | In the route | The row in the database | The message |
| --- | --- | --- | --- |
| yes | yes | Rolled back | Comes again |
| yes | no | Stays, and there is one more for each attempt | Comes again |
| no | yes | Rolled back | **Lost** |
| no | no | Stays | **Lost** |

After some attempts, the broker moves the message to its dead letter queue.

### Messages That the Route Sends

A message that you send in such a route should only go out when the route works. For this, give the JMS component a connection factory as a bean:

```properties
camel.beans.broker = #class:org.apache.activemq.ActiveMQConnectionFactory
camel.beans.broker.brokerURL = tcp://localhost:61616

camel.component.activemq6.connection-factory = #bean:broker
camel.component.activemq6.transacted = true
```

With `broker-url` on the ActiveMQ component instead, each endpoint has a connection factory of its own. Then the message can go out at once, and again for each attempt. See also [Enabling Transacted Consumption](../others/jms-consumer.md#_enabling_transacted_consumption).

### The Same Message Twice

There are two transactions here: the database commits first, and then the broker. When the application stops between the two, the row is there, and the message comes again. So look if the order is there already, such as with an [Idempotent Consumer](idempotentConsumer-eip.md) that uses the same database. With JTA and XA, it is one transaction, but this is slower and more to set up.

## Keep Something After a Rollback

An audit log must also have the transfers that failed. So this row needs a transaction of its own. Give the route a _policy_ with the _propagation_ `PROPAGATION_REQUIRES_NEW`:

**Java**

```java
from("direct:transfer")
    .transacted("tx")
    .to("direct:audit")
    .to("sql:update account set balance = balance + :#amount where name = :#to")
    .to("sql:update account set balance = balance - :#amount where name = :#from");

from("direct:audit")
    .transacted("txNew")
    .to("sql:insert into audit (name, amount) values (:#from, :#amount)");
```

**XML**

```xml
<camel>

  <route>
    <from uri="direct:transfer"/>
    <transacted ref="tx"/>
    <to uri="direct:audit"/>
    <to uri="sql:update account set balance = balance + :#amount where name = :#to"/>
    <to uri="sql:update account set balance = balance - :#amount where name = :#from"/>
  </route>

  <route>
    <from uri="direct:audit"/>
    <transacted ref="txNew"/>
    <to uri="sql:insert into audit (name, amount) values (:#from, :#amount)"/>
  </route>

</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:transfer
      steps:
        - transacted:
            ref: tx
        - to:
            uri: direct:audit
        - to:
            uri: "sql:update account set balance = balance + :#amount where name = :#to"
        - to:
            uri: "sql:update account set balance = balance - :#amount where name = :#from"
- route:
    from:
      uri: direct:audit
      steps:
        - transacted:
            ref: txNew
        - to:
            uri: "sql:insert into audit (name, amount) values (:#from, :#amount)"
```

The two policies are beans, here with the `DataSource` that has the name `bank`:

```properties
camel.beans.txManager = #class:org.springframework.jdbc.support.JdbcTransactionManager
camel.beans.txManager.dataSource = #bean:bank

camel.beans.tx = #class:org.apache.camel.spring.spi.SpringTransactionPolicy
camel.beans.tx.transactionManager = #bean:txManager

camel.beans.txNew = #class:org.apache.camel.spring.spi.SpringTransactionPolicy
camel.beans.txNew.transactionManager = #bean:txManager
camel.beans.txNew.propagationBehaviorName = PROPAGATION_REQUIRES_NEW
```

  
| Propagation | There is a transaction | There is none |
| --- | --- | --- |
| `PROPAGATION_REQUIRED`, the default | Takes part in it | Starts one |
| `PROPAGATION_REQUIRES_NEW` | Starts its own, and the other one waits | Starts one |
| `PROPAGATION_MANDATORY` | Takes part in it | Fails |
| `PROPAGATION_SUPPORTS` | Takes part in it | Runs without one |
| `PROPAGATION_NOT_SUPPORTED` | Runs without one, and the other one waits | Runs without one |
| `PROPAGATION_NEVER` | Fails | Runs without one |

A route has one policy. To change it, call another route with Direct, as above.

> **Caution**
> With `PROPAGATION_REQUIRES_NEW`, each message needs two connections at the same time. When all messages have one and wait for the second, nothing goes on. Make the connection pool larger than two times the number of messages at a time.

To see a transaction in the log, set the logger `org.springframework.jdbc.support.JdbcTransactionManager` to `DEBUG`. With the property `name` of the policy, its transactions have this name there.