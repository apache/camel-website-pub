# Cassandra CQL - Repositories

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Cassandra CQL Component](../cql-component.md)

Two EIPs need a memory. It is lost at a restart, unless you keep it in a store such as Cassandra:

-   The [Idempotent Consumer](../eips/idempotentConsumer-eip.md) remembers which messages it has seen.
    
-   The [Aggregate](../eips/aggregate-eip.md) EIP remembers the groups that are not complete yet.
    

Both need a table and a `CqlSession` bean. Camel does not make the tables. The examples on this page get the session from this class:

_Java-only: a class that makes the session_

```java
package com.foo;

import java.net.InetSocketAddress;

import com.datastax.oss.driver.api.core.CqlSession;

public class CassandraConfig {

    public static CqlSession shopSession() {
        return CqlSession.builder()
            .addContactPoint(new InetSocketAddress("localhost", 9042))
            .withLocalDatacenter("datacenter1")
            .withKeyspace("camel")
            .build();
    }
}
```

With the Camel CLI, name the component, as no route of the examples uses it:

```bash
camel run * --dep=camel-cassandraql
```

## Idempotent Repository

First make the table:

```sql
CREATE TABLE camel_idempotent (
  name varchar,
  key varchar,
  PRIMARY KEY (name, key)
) WITH compaction = {'class': 'LeveledCompactionStrategy'}
  AND gc_grace_seconds = 86400;
```

Then use the repository. This route ignores an order that comes again within a day:

**Java**

```java
import com.foo.CassandraConfig;
import com.datastax.oss.driver.api.core.CqlSession;
import org.apache.camel.BindToRegistry;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.processor.idempotent.cassandra.NamedCassandraIdempotentRepository;

public class OrderRoute extends RouteBuilder {

    @BindToRegistry("shopSession")
    public CqlSession shopSession() {
        return CassandraConfig.shopSession();
    }

    @BindToRegistry("seen")
    public NamedCassandraIdempotentRepository seen(CqlSession session) {
        var repo = new NamedCassandraIdempotentRepository(session, "orders");
        repo.setTtl(86400);
        return repo;
    }

    @Override
    public void configure() {
        from("direct:order")
            .idempotentConsumer(header("orderId")).idempotentRepository("seen")
                .log("New order: ${body}");
    }
}
```

**XML**

```xml
<camel>
  <bean name="shopSession" type="com.datastax.oss.driver.api.core.CqlSession"
    factoryBean="com.foo.CassandraConfig" factoryMethod="shopSession"/>
  <bean name="seen" type="org.apache.camel.processor.idempotent.cassandra.NamedCassandraIdempotentRepository">
    <properties>
      <property key="session" value="#bean:shopSession"/>
      <property key="name" value="orders"/>
      <property key="ttl" value="86400"/>
    </properties>
  </bean>
  <route>
    <from uri="direct:order"/>
    <idempotentConsumer idempotentRepository="seen">
      <header>orderId</header>
      <log message="New order: ${body}"/>
    </idempotentConsumer>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: shopSession
      type: com.datastax.oss.driver.api.core.CqlSession
      factoryBean: com.foo.CassandraConfig
      factoryMethod: shopSession
    - name: seen
      type: org.apache.camel.processor.idempotent.cassandra.NamedCassandraIdempotentRepository
      properties:
        session: "#bean:shopSession"
        name: orders
        ttl: 86400
- route:
    from:
      uri: direct:order
      steps:
        - idempotentConsumer:
            idempotentRepository: seen
            expression:
              header:
                expression: orderId
            steps:
              - log:
                  message: "New order: ${body}"
```

Several instances of your application can use the same table: Cassandra lets only one of them add a key. Without `ttl`, which is in seconds, the keys stay for ever.

  
| Option | Default | Description |
| --- | --- | --- |
| `session` |  | The `CqlSession`. Required |
| `name` |  | The value of the column `name`. So several routes can use one table |
| `table` | `camel_idempotent` | The table |
| `ttl` |  | How long a key stays, in seconds |
| `pkColumns` | `name, key` | The columns of the primary key. The last one has the key of the message |
| `writeConsistencyLevel` | `LOCAL_ONE` | How many nodes must confirm a write, such as `LOCAL_QUORUM` |
| `readConsistencyLevel` | `LOCAL_ONE` | How many nodes must answer a read |

`CassandraIdempotentRepository` is the same without the column `name`.

## Aggregation Repository

First make the table:

```sql
CREATE TABLE camel_aggregation (
  name varchar,
  key varchar,
  exchange_id varchar,
  exchange blob,
  PRIMARY KEY (name, key)
) WITH compaction = {'class': 'LeveledCompactionStrategy'}
  AND gc_grace_seconds = 86400;
```

Then use the repository. This route puts 3 orders of a customer together:

**Java**

```java
import com.foo.CassandraConfig;
import com.datastax.oss.driver.api.core.CqlSession;
import org.apache.camel.BindToRegistry;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy;
import org.apache.camel.processor.aggregate.cassandra.NamedCassandraAggregationRepository;

public class OrderRoute extends RouteBuilder {

    @BindToRegistry("shopSession")
    public CqlSession shopSession() {
        return CassandraConfig.shopSession();
    }

    @BindToRegistry("groups")
    public NamedCassandraAggregationRepository groups(CqlSession session) {
        var repo = new NamedCassandraAggregationRepository();
        repo.setSession(session);
        repo.setName("orders");
        return repo;
    }

    @Override
    public void configure() {
        from("direct:order")
            .aggregate(header("customer"), new GroupedBodyAggregationStrategy())
                .aggregationRepository("groups")
                .completionSize(3)
                .log("Orders: ${body}");
    }
}
```

**XML**

```xml
<camel>
  <bean name="shopSession" type="com.datastax.oss.driver.api.core.CqlSession"
    factoryBean="com.foo.CassandraConfig" factoryMethod="shopSession"/>
  <bean name="groups" type="org.apache.camel.processor.aggregate.cassandra.NamedCassandraAggregationRepository">
    <properties>
      <property key="session" value="#bean:shopSession"/>
      <property key="name" value="orders"/>
    </properties>
  </bean>
  <bean name="list" type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>
  <route>
    <from uri="direct:order"/>
    <aggregate aggregationStrategy="list" aggregationRepository="groups" completionSize="3">
      <correlationExpression>
        <header>customer</header>
      </correlationExpression>
      <log message="Orders: ${body}"/>
    </aggregate>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: shopSession
      type: com.datastax.oss.driver.api.core.CqlSession
      factoryBean: com.foo.CassandraConfig
      factoryMethod: shopSession
    - name: groups
      type: org.apache.camel.processor.aggregate.cassandra.NamedCassandraAggregationRepository
      properties:
        session: "#bean:shopSession"
        name: orders
    - name: list
      type: org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy
- route:
    from:
      uri: direct:order
      steps:
        - aggregate:
            correlationExpression:
              header:
                expression: customer
            aggregationStrategy: list
            aggregationRepository: groups
            completionSize: 3
            steps:
              - log:
                  message: "Orders: ${body}"
```

> **Warning**
> Only one instance of your application may work on a group. This repository has no locking, so with two instances, one overwrites what the other has added, and messages are lost. For several instances, use the [SQL](sql-aggregation-repository.md) repository with `optimisticLocking`.

**When the route fails after the group is complete**, the group stays in the table, and Camel tries it again every 5 seconds. Set `maximumRedeliveries` and `deadLetterUri` to stop this after some attempts. The messages of a group can so be handled twice.

  
| Option | Default | Description |
| --- | --- | --- |
| `session` |  | The `CqlSession`. Required |
| `name` | `DEFAULT` | The value of the column `name`. So several routes can use one table |
| `table` | `camel_aggregation` | The table |
| `ttl` |  | How long a row stays, in seconds. Cassandra then deletes it, also when the group is not complete. So set it much longer than a group needs |
| `useRecovery` | `true` | Whether a complete group that fails is tried again |
| `recoveryInterval` | `5000` | The time between two checks for such groups, in milliseconds |
| `maximumRedeliveries` |  | How often a group is tried again. No limit by default |
| `deadLetterUri` |  | Where the group goes after the last attempt |
| `allowSerializedHeaders` | `false` | Also store headers with your own objects. By default, only simple values such as texts and numbers are stored |
| `deserializationFilter` | `java` and `org.apache.camel` | The classes that Camel may read from the table, see below |
| `pkColumns` | `name, key` | The columns of the primary key. The last one has the key of the group |
| `exchangeIdColumn`, `exchangeColumn` | `exchange_id`, `exchange` | The other two columns |
| `writeConsistencyLevel` | `LOCAL_ONE` | How many nodes must confirm a write, such as `LOCAL_QUORUM` |
| `readConsistencyLevel` | `LOCAL_ONE` | How many nodes must answer a read |

**Your own classes** in the body must implement `Serializable`, and you must allow them, such as with `com.foo.**;java.**;org.apache.camel.**;!*` for the option `deserializationFilter`. Everybody who can write to the table can choose the objects that Camel reads. So allow only the classes that you need, and protect the table.

`CassandraAggregationRepository` is the same without the column `name`.