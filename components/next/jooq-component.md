# JOOQ

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Write SQL as Java code with [jOOQ](https://www.jooq.org/). The Java compiler then finds a wrong name of a table or a column.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_relational_databases) for relational databases.

-   **Category**: Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/jooq.md), [Quarkus](../../camel-quarkus/next/reference/extensions/jooq.md) (JVM only)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jooq</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jooq-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jooq</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-jooq` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

The first route stores an order. The second one takes each order from the table:

**Java**

```java
from("platform-http:/order/{customer}")
    .to("bean:orderQueries?method=newOrder")
    .to("jooq:com.shop.db.tables.records.OrdersRecord")
    .setBody(simple("stored: ${body.total} for ${body.customer}"));

from("jooq:com.shop.db.tables.records.OrdersRecord")
    .log("Order ${body.id} of ${body.customer}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/order/{customer}"/>
    <to uri="bean:orderQueries?method=newOrder"/>
    <to uri="jooq:com.shop.db.tables.records.OrdersRecord"/>
    <setBody>
      <simple>stored: ${body.total} for ${body.customer}</simple>
    </setBody>
  </route>
  <route>
    <from uri="jooq:com.shop.db.tables.records.OrdersRecord"/>
    <log message="Order ${body.id} of ${body.customer}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/order/{customer}
      steps:
        - to:
            uri: bean:orderQueries
            parameters:
              method: newOrder
        - to:
            uri: jooq:com.shop.db.tables.records.OrdersRecord
        - setBody:
            expression:
              simple:
                expression: "stored: ${body.total} for ${body.customer}"

- route:
    from:
      uri: jooq:com.shop.db.tables.records.OrdersRecord
      steps:
        - log:
            message: "Order ${body.id} of ${body.customer}"
```

jOOQ makes the class `OrdersRecord` from the table `orders`, with its [Maven plugin](https://www.jooq.org/doc/latest/manual/code-generation/codegen-maven/). The bean uses it:

_Java-only: the SQL of the application_

```java
package com.shop;

import com.shop.db.tables.records.OrdersRecord;
import org.apache.camel.BindToRegistry;
import org.apache.camel.Header;
import org.jooq.Query;
import org.jooq.ResultQuery;
import org.jooq.impl.DSL;
import static com.shop.db.Tables.ORDERS;

@BindToRegistry("orderQueries")
public class OrderQueries {

    public OrdersRecord newOrder(
            @Header("customer") String customer, @Header("total") int total) {
        OrdersRecord order = new OrdersRecord();
        order.setCustomer(customer);
        order.setTotal(total);
        return order;
    }

    public ResultQuery<OrdersRecord> ordersOf(@Header("customer") String customer) {
        return DSL.selectFrom(ORDERS).where(ORDERS.CUSTOMER.eq(customer));
    }

    public Query cancel(@Header("id") int id) {
        return DSL.update(ORDERS).set(ORDERS.STATUS, "CANCELLED")
                .where(ORDERS.ID.eq(id));
    }
}
```

```bash
curl 'http://localhost:8080/order/anna?total=25'
```

> **Caution**
> The consumer deletes each row after the route. Set `consumeDelete=false` to keep the rows, but then you get all of them again with each poll. [SQL](sql-component.md) can mark a row as done.

## Set It Up

jOOQ needs to know your database and its kind:

```properties
camel.beans.shopDb = #class:org.postgresql.ds.PGSimpleDataSource
camel.beans.shopDb.url = jdbc:postgresql://localhost:5432/postgres
camel.beans.shopDb.user = test
camel.beans.shopDb.password = test
camel.beans.jooqConfig = #class:org.jooq.impl.DefaultConfiguration
camel.beans.jooqConfig.dataSource = #bean:shopDb
camel.beans.jooqConfig.SQLDialect = POSTGRES
camel.component.jooq.database-configuration = #bean:jooqConfig
```

-   With Spring Boot, `spring-boot-starter-jooq` does this from `spring.datasource`. Then you need none of these lines
    
-   For a connection pool, see [Connections](others/sql-connections.md)
    
-   With the Camel CLI, add `--dep=camel:jooq`, as the bean uses jOOQ
    

## Operations

  
| operation | The body before it | The body after it |
| --- | --- | --- |
| `none` (default) | A record of the class in the address. It is stored as a new row, or changes its row | The record. A new id of the database is not in it |
| `fetch` | A `ResultQuery`, such as from `DSL.selectFrom` | A `Result`, which is a list of records |
| `execute` | A `Query`, such as from `DSL.update` or `DSL.delete` | Stays |

This finds the orders of a customer with the bean from above:

**Java**

```java
from("direct:orders")
    .to("bean:orderQueries?method=ordersOf")
    .to("jooq:com.shop.db.tables.records.OrdersRecord?operation=fetch")
    .split(simple("${body}"))
        .log("${body.id}: ${body.total}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <to uri="bean:orderQueries?method=ordersOf"/>
  <to uri="jooq:com.shop.db.tables.records.OrdersRecord?operation=fetch"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.id}: ${body.total}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - to:
            uri: bean:orderQueries
            parameters:
              method: ordersOf
        - to:
            uri: jooq:com.shop.db.tables.records.OrdersRecord
            parameters:
              operation: fetch
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.id}: ${body.total}"
```

A message without a body fails.

## Plain SQL

With the option `query`, you need neither a bean nor a generated class:

**Java**

```java
from("direct:count")
    .to("jooq:org.jooq.UpdatableRecord?operation=fetch"
        + "&query=SELECT customer, count(*) AS n FROM orders GROUP BY customer")
    .split(simple("${body}"))
        .log("${body.intoMap}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:count"/>
  <to uri="jooq:org.jooq.UpdatableRecord?operation=fetch&amp;
           query=SELECT customer, count(*) AS n FROM orders GROUP BY customer"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.intoMap}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:count
      steps:
        - to:
            uri: jooq:org.jooq.UpdatableRecord
            parameters:
              operation: fetch
              query: SELECT customer, count(*) AS n FROM orders GROUP BY customer
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.intoMap}"
```

It cannot take values from the message. For this, [SQL](sql-component.md) is the better choice.

## When the Route Fails

A row is deleted only when the route was successful. After an error, the row stays, and comes again with the next poll. A row that always fails comes again and again. To stop this, handle the error, such as with `onException` and `handled(true)`. The row is then deleted.

## URI format

```
jooq:entityType[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (26) | [Component Options](#_generated_component) (10) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The JOOQ endpoint is configured using URI syntax:

```
jooq:entityType
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **entityType** (common) | The fully qualified name of the jOOQ generated record class (an org.jooq.UpdatableRecord) of the table. The consumer reads the rows of its table, and the producer stores records of this class for the NONE operation. The operation can follow after a slash, for example jooq:com.foo.BookRecord/fetch. |  | Class |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **databaseConfiguration** (common) | The org.jooq.Configuration that the consumer and the producer use to run their queries. It holds the connection to the database (a connection provider or a data source) and the SQL dialect. |  | Configuration |
| **consumeDelete** (consumer) | Whether the consumer deletes a row from the table after its exchange is processed successfully. A row whose exchange failed or was marked rollback only is not deleted and is consumed again in the next poll. If false, every poll consumes all the rows of the table again. | true | boolean |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **operation** (producer) | 

The operation that the producer performs. NONE stores the record of the entityType in the message body (an insert or an update), EXECUTE runs a query, and FETCH runs a select query and sets its org.jooq.Result as the message body.

Enum values:

-   NONE
    
-   EXECUTE
    
-   FETCH
    





 | NONE | JooqOperation |
| **query** (producer) | A plain SQL statement that the producer runs for the EXECUTE and FETCH operations. When set, the message body is not read. The NONE operation does not use it. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.jooq.`

All 10 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (common) | The shared configuration of the endpoints. Each endpoint starts from a copy of it, and the options in the endpoint URI override the copied values. |  | JooqConfiguration |
| **databaseConfiguration** (common) | The org.jooq.Configuration that the consumer and the producer use to run their queries. It holds the connection to the database (a connection provider or a data source) and the SQL dialect. |  | Configuration |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **consumeDelete** (consumer) | Whether the consumer deletes a row from the table after its exchange is processed successfully. A row whose exchange failed or was marked rollback only is not deleted and is consumed again in the next poll. If false, every poll consumes all the rows of the table again. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. NONE stores the record of the entityType in the message body (an insert or an update), EXECUTE runs a query, and FETCH runs a select query and sets its org.jooq.Result as the message body.

Enum values:

-   NONE
    
-   EXECUTE
    
-   FETCH
    





 | NONE | JooqOperation |
| **query** (producer) | A plain SQL statement that the producer runs for the EXECUTE and FETCH operations. When set, the message body is not read. The NONE operation does not use it. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Body

The message body at each side of the JOOQ component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` | One row of the table of the entityType per message, as the jOOQ UpdatableRecord of that class. |
| **Producer input** | `pojo` | A jOOQ object, by the operation: a record of the entityType to store for NONE, an org.jooq.Query for EXECUTE, an org.jooq.ResultQuery (a select) for FETCH. Text, a Map or a List fails: there is no conversion to them. With the query option the SQL is that query and the body is not read.
Not known when `query` is set.

 |
| **Producer output** | `unchanged` | 

NONE stores the record and EXECUTE runs the query, both leave the body unchanged. FETCH gives the org.jooq.Result of the query, a List of its records, which is empty for no row.

-   With `operation=FETCH`: `list` (`org.jooq.Result`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).