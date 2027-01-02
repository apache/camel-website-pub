# Hibernate

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read and write Java objects in a database with [Hibernate](https://hibernate.org/orm/) 8. Each object is a row of a table.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_relational_databases) for relational databases.

> **Note**
> Most applications should use [JPA](jpa-component.md), which also works with Hibernate. Use this component for what only Hibernate itself has: `StatelessSession`, upsert, natural ids, filters and tenants. With Spring Boot, it needs [other versions of Hibernate](#hibernate-spring-boot).

-   **Category**: Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Preview, since Camel 4.24
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/hibernate.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-hibernate</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-hibernate-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-hibernate` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

The first route gets an order as JSON and stores it. The second one takes each order from the table:

**Java**

```java
from("platform-http:/orders?httpMethodRestrict=POST")
    .unmarshal().json(ShopOrder.class)
    .to("hibernate:com.shop.ShopOrder?statelessOperation=insert")
    .setBody(constant("stored"));

from("hibernate:com.shop.ShopOrder?selectionQuery=from ShopOrder")
    .log("Order ${body.id} of ${body.customer}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/orders?httpMethodRestrict=POST"/>
    <unmarshal>
      <json unmarshalType="com.shop.ShopOrder"/>
    </unmarshal>
    <to uri="hibernate:com.shop.ShopOrder?statelessOperation=insert"/>
    <setBody>
      <constant>stored</constant>
    </setBody>
  </route>
  <route>
    <from uri="hibernate:com.shop.ShopOrder?selectionQuery=from ShopOrder"/>
    <log message="Order ${body.id} of ${body.customer}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: POST
      steps:
        - unmarshal:
            json:
              unmarshalType: com.shop.ShopOrder
        - to:
            uri: hibernate:com.shop.ShopOrder
            parameters:
              statelessOperation: insert
        - setBody:
            expression:
              constant:
                expression: stored

- route:
    from:
      uri: hibernate:com.shop.ShopOrder
      parameters:
        selectionQuery: from ShopOrder
      steps:
        - log:
            message: "Order ${body.id} of ${body.customer}"
```

The class `ShopOrder` says how a row looks:

_Java-only: the entity_

```java
package com.shop;

import jakarta.persistence.*;

@Entity
@Table(name = "shop_order")
public class ShopOrder {

    @Id
    @GeneratedValue
    private Long id;
    private String customer;
    private String status = "NEW";

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getCustomer() { return customer; }
    public void setCustomer(String customer) { this.customer = customer; }
    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }
}
```

```bash
curl -H 'Content-Type: application/json' -d '{"customer":"anna"}' http://localhost:8080/orders
```

It writes `Order 1 of anna`.

> **Caution**
> The consumer deletes each row after the route. To keep them, see [Poll and Keep the Rows](#_poll_and_keep_the_rows).

## Set It Up

Hibernate must know your classes. This works for routes in Java, XML and YAML:

_Java-only: the component with its classes_

```java
package com.shop;

import org.apache.camel.BindToRegistry;
import org.apache.camel.Configuration;
import org.apache.camel.component.hibernate.HibernateComponent;

@Configuration
public class HibernateSetup {

    @BindToRegistry
    public HibernateComponent hibernate() {
        HibernateComponent hibernate = new HibernateComponent();
        hibernate.setDataSource("shopDb");
        hibernate.setEntityClasses(new Class[] { ShopOrder.class });
        hibernate.setSchemaAction("update");
        return hibernate;
    }
}
```

`shopDb` is the name of a `DataSource`:

```properties
camel.beans.shopDb = #class:org.postgresql.ds.PGSimpleDataSource
camel.beans.shopDb.url = jdbc:postgresql://localhost:5432/postgres
camel.beans.shopDb.user = test
camel.beans.shopDb.password = test
```

-   For a connection pool, see [Connections](others/sql-connections.md)
    
-   With the Camel CLI, add `--dep=camel:hibernate`, as the class uses Hibernate
    
-   `schemaAction=update` makes the tables and adds new columns. This is for development. In production, use `validate`, which looks if the tables fit, or `none`, which is the default. `create`, `create-drop` and `drop` delete the tables with all data
    
-   To set properties of Hibernate, such as `hibernate.show_sql`, call `setHibernateProperties` with a `Map`
    

### With Your Own SessionFactory

When your application has a `SessionFactory` already, put it into the registry. Then you need no setup for Camel. Camel does not close it.

## Operations

An endpoint with `to` has one of these options:

  
| Option | What it does | The body after it |
| --- | --- | --- |
| `selectionQuery` | Finds objects with HQL, which is SQL with the names of classes and fields | A `List` of the objects |
| `mutationQuery` | Changes or deletes rows with HQL, without loading them | The number of rows |
| `naturalId.field` | Finds the one object with this value, such as an email address | The object, or empty |
| `statelessOperation=insert` | Stores the object in the body as a new row | The object |
| `statelessOperation=upsert` | Stores the object in the body as a new row, or changes the row with the same id | The object |

## Values from the Message

A name with a colon takes its value from the `Map` in the header `CamelHibernateParameters`. This route finds the orders of a customer:

**Java**

```java
from("platform-http:/orders/{customer}?httpMethodRestrict=GET")
    .setHeader("CamelHibernateParameters")
        .groovy("[customer: headers.customer]")
    .to("hibernate:com.shop.ShopOrder"
        + "?selectionQuery=from ShopOrder where customer = :customer")
    .marshal().json();
```

**XML**

```xml
<route>
  <from uri="platform-http:/orders/{customer}?httpMethodRestrict=GET"/>
  <setHeader name="CamelHibernateParameters">
    <groovy>[customer: headers.customer]</groovy>
  </setHeader>
  <to uri="hibernate:com.shop.ShopOrder?selectionQuery=from ShopOrder where customer = :customer"/>
  <marshal>
    <json/>
  </marshal>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders/{customer}
      parameters:
        httpMethodRestrict: GET
      steps:
        - setHeader:
            name: CamelHibernateParameters
            expression:
              groovy:
                expression: "[customer: headers.customer]"
        - to:
            uri: hibernate:com.shop.ShopOrder
            parameters:
              selectionQuery: from ShopOrder where customer = :customer
        - marshal:
            json: {}
```

It works the same for `mutationQuery`:

**Java**

```java
from("direct:cancel")
    .setHeader("CamelHibernateParameters")
        .groovy("[id: headers.orderId as Long]")
    .to("hibernate:com.shop.ShopOrder"
        + "?mutationQuery=update ShopOrder set status = 'CANCELLED' where id = :id")
    .log("${body} order cancelled");
```

**XML**

```xml
<route>
  <from uri="direct:cancel"/>
  <setHeader name="CamelHibernateParameters">
    <groovy>[id: headers.orderId as Long]</groovy>
  </setHeader>
  <to uri="hibernate:com.shop.ShopOrder?mutationQuery=update ShopOrder set status = 'CANCELLED' where id = :id"/>
  <log message="${body} order cancelled"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:cancel
      steps:
        - setHeader:
            name: CamelHibernateParameters
            expression:
              groovy:
                expression: "[id: headers.orderId as Long]"
        - to:
            uri: hibernate:com.shop.ShopOrder
            parameters:
              mutationQuery: update ShopOrder set status = 'CANCELLED' where id = :id
        - log:
            message: "${body} order cancelled"
```

The value must have the type of the field. The query itself cannot come from a message, for your safety.

## Find by a Natural Id

A natural id is a field that is different for each object, and that means something, such as an email address. In your class, it has the annotation `@NaturalId`:

**Java**

```java
from("direct:findCustomer")
    .to("hibernate:com.shop.Customer?naturalId.email=${header.email}")
    .log("Found ${body.name}");
```

**XML**

```xml
<route>
  <from uri="direct:findCustomer"/>
  <to uri="hibernate:com.shop.Customer?naturalId.email=${header.email}"/>
  <log message="Found ${body.name}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:findCustomer
      steps:
        - to:
            uri: hibernate:com.shop.Customer
            parameters:
              naturalId.email: "${header.email}"
        - log:
            message: "Found ${body.name}"
```

The value is always a text. For a number, put it into the header `CamelHibernateParameters`, as in [Values from the Message](#_values_from_the_message).

## Poll and Keep the Rows

With `consumeDelete=false`, the rows stay. Then mark each one as done. Otherwise, you get it again with the next poll:

**Java**

```java
from("hibernate:com.shop.ShopOrder"
    + "?selectionQuery=from ShopOrder where status = 'NEW'"
    + "&consumeDelete=false&maximumResults=100")
    .log("Order ${body.id}")
    .setHeader("CamelHibernateParameters")
        .groovy("[id: body.id]")
    .to("hibernate:com.shop.ShopOrder"
        + "?mutationQuery=update ShopOrder set status = 'DONE' where id = :id");
```

**XML**

```xml
<route>
  <from uri="hibernate:com.shop.ShopOrder?selectionQuery=from ShopOrder where status = 'NEW'&amp;
             consumeDelete=false&amp;maximumResults=100"/>
  <log message="Order ${body.id}"/>
  <setHeader name="CamelHibernateParameters">
    <groovy>[id: body.id]</groovy>
  </setHeader>
  <to uri="hibernate:com.shop.ShopOrder?mutationQuery=update ShopOrder set status = 'DONE' where id = :id"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: hibernate:com.shop.ShopOrder
      parameters:
        selectionQuery: from ShopOrder where status = 'NEW'
        consumeDelete: false
        maximumResults: 100
      steps:
        - log:
            message: "Order ${body.id}"
        - setHeader:
            name: CamelHibernateParameters
            expression:
              groovy:
                expression: "[id: body.id]"
        - to:
            uri: hibernate:com.shop.ShopOrder
            parameters:
              mutationQuery: update ShopOrder set status = 'DONE' where id = :id
```

-   Both endpoints work in the same transaction. When the route fails, the order stays `NEW`
    
-   A poll takes all orders in one transaction. When one of them fails, the whole poll is undone, and the orders before it come again. An order that always fails blocks the others, so handle its error in the route
    
-   `maximumResults` is the largest number for one poll
    

## Several Copies of Your Application

By default, each copy of your application gets the same rows. With `skipLocked=true`, a copy locks the rows that it works on, and the others take different ones. The database must support this, as PostgreSQL, MySQL 8 and Oracle do. Set `maximumResults` too, so that one copy does not take all rows.

## Many Rows

With `streaming=true`, the objects are read one after the other, and not all at once:

**Java**

```java
from("direct:export")
    .to("hibernate:com.shop.ShopOrder?selectionQuery=from ShopOrder"
        + "&streaming=true&readOnly=true")
    .split(simple("${body}")).streaming()
        .log("Order ${body.id}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:export"/>
  <to uri="hibernate:com.shop.ShopOrder?selectionQuery=from ShopOrder&amp;
           streaming=true&amp;readOnly=true"/>
  <split streaming="true">
    <simple>${body}</simple>
    <log message="Order ${body.id}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:export
      steps:
        - to:
            uri: hibernate:com.shop.ShopOrder
            parameters:
              selectionQuery: from ShopOrder
              streaming: true
              readOnly: true
        - split:
            streaming: true
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "Order ${body.id}"
```

`readOnly=true` saves memory and time when you do not change the objects.

## The exact rules

The rest of the page is for looking up.

## Using with Spring Boot

> **Warning**
> This component requires Hibernate ORM 8 and Jakarta Persistence 4.0. The Spring Boot dependency management provides Hibernate ORM 7.x and Jakarta Persistence 3.2, which are not compatible with this component: the application starts, but some operations, such as mutation queries and `skipLocked` consumers, fail at runtime with `NoSuchMethodError`.
>
> To use `camel-hibernate-starter`:
>
> -   Override the Hibernate ORM and Jakarta Persistence versions with the ones used by this Camel release (see the `camel-hibernate` dependencies).
>     
> -   Do not combine it with Spring Data JPA or with the Spring Boot JPA and Hibernate auto-configuration (for example `spring-boot-starter-data-jpa`). They do not support Hibernate ORM 8 and Jakarta Persistence 4.0 yet.
>     
>
> An application can contain only one Hibernate ORM and one Jakarta Persistence version, so the override applies to the whole application, including any other library that uses Jakarta Persistence, such as `camel-jpa`.

When the application uses `spring-boot-starter-parent`, set the version properties in the `pom.xml`:

```xml
<properties>
    <hibernate.version>8.0.0.Beta3</hibernate.version>
    <jakarta-persistence.version>4.0.0-M7</jakarta-persistence.version>
</properties>
```

When the application imports the `spring-boot-dependencies` BOM instead, declare `org.hibernate.orm:hibernate-core` and `jakarta.persistence:jakarta.persistence-api` with these versions in `dependencyManagement`, before the Spring Boot BOM.

Without the Spring Boot JPA and Hibernate auto-configuration, no `SessionFactory` is created by Spring Boot. Configure the component to bootstrap one from a `DataSource` and entity classes, or provide your own Hibernate ORM 8 `SessionFactory` bean, as described in the SessionFactory configuration section above.

## Transactions and Sessions

-   Each operation has its own transaction, which ends with the operation
    
-   In a route that begins with `hibernate`, a `to` with `hibernate` uses the session and the transaction of the consumer. This is not so for `statelessOperation`, for a copy of the message (such as in `wireTap` or `split` with threads), and when the filters or the tenant are different
    
-   When such a step fails, the whole poll is undone, even if the route handles the error
    
-   With `skipLocked=true` and different filters, the `to` opens a second session, and can wait for a lock of the first one. Use the same filters
    
-   A field that Hibernate loads later (`LAZY`) can only be read while the session is open. Read it before you send the object to `seda` or `wireTap`
    
-   A route with `transacted` needs a `SessionFactory` with JTA. Otherwise, the operation fails. Transactions of Spring are not supported
    

## Filters

A filter of Hibernate adds a condition to all queries. Your class defines it with `@FilterDef`, and the endpoint turns it on:

```text
hibernate:com.shop.ShopOrder?selectionQuery=from ShopOrder&filter.country.code=DK
```

`country` is the name of the filter, and `code` is its parameter. The value is a text. For another type, set the option `filters` in Java, or to a bean with a `Map`.

## Several Tenants

`tenantIdentifier=shop1` opens the session for this tenant. It cannot come from a header, so that nobody can read the data of others.

## What Is Not Possible

-   Camel does not search for your classes. Name each one in `setEntityClasses`
    
-   Objects must be of a class. A `Map` in place of a class (`EntityMode.MAP`) does not work
    
-   `streaming=true` does not work in a route with `transacted`
    
-   With `streaming=true`, read the result before the route ends. Camel then closes the session. When you use the `Stream` in Java, close it yourself
    

## URI format

```
hibernate:entityClassName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (33) | [Component Options](#_generated_component) (8) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Hibernate endpoint is configured using URI syntax:

```
hibernate:entityClassName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **entityClassName** (common) | **Required** The fully qualified class name of the Hibernate entity. It is the result type of the selection query and the entity type of the natural-id lookup. The mutation query and the stateless operations do not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **filters** (common) | The Hibernate filters to enable on the session, with their parameter values, for example filter.tenantFilter.tenantId=tenant-a. Values from the URI are strings; a #bean reference passes another type. The stateless operations do not use filters. This is a multi-value option with prefix: filter. |  | Map |
| **readOnly** (common) | Whether to run the selection query read-only, so that Hibernate does not track changes of the loaded entities. The session that the component opens is read-only by default too. Other operations are not affected. | false | boolean |
| **selectionQuery** (common) | The HQL selection query, for example from MyEntity where status = :status. The consumer runs it on each poll and routes one message per entity. The producer sets the result list as the body, and binds the named parameters from the CamelHibernateParameters header. |  | String |
| **tenantIdentifier** (common) | The tenant identifier of the Hibernate sessions that the consumer and the producer open, for a multi-tenant SessionFactory. If not set, the session uses no tenant identifier. |  | String |
| **consumeDelete** (consumer) | Whether the consumer deletes each entity after it is processed successfully. The deletes are committed with the poll transaction. If false, the selection query must exclude processed entities, otherwise they are consumed again in the next poll. | true | boolean |
| **maximumResults** (consumer) | The maximum number of entities that the consumer selects in one poll. The default 0 means no limit. | 0 | int |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **skipLocked** (consumer) | Whether the consumer locks the selected rows with a pessimistic write lock and skips rows that another transaction has locked (SKIP LOCKED), so that several consumers can poll the same table. The database and its Hibernate dialect must support it. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **mutationQuery** (producer) | The HQL update, delete or insert statement that the producer executes. The named parameters are bound from the CamelHibernateParameters header, and the body is set to the number of affected rows. |  | String |
| **naturalIdParameters** (producer) | The values of the natural-id attributes for a lookup by natural id, keyed by attribute name, for example naturalId.email=$\\{header.email}. String values are evaluated as Simple expressions. Entries of the CamelHibernateParameters header are added and replace values of the same name. This is a multi-value option with prefix: naturalId. |  | Map |
| **statelessOperation** (producer) | 

Insert or upsert the entity of the message body with a Hibernate StatelessSession, in its own transaction. The body is left unchanged.

Enum values:

-   INSERT
    
-   UPSERT
    





 |  | StatelessOperation |
| **streaming** (producer) | Whether the producer sets the result of the selection query as a java.util.stream.Stream instead of a List. A session that the producer opens stays open until the stream is closed or the exchange completes. The producer fails in a transacted exchange. | false | boolean |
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.hibernate.`

All 8 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **dataSource** (common) | The DataSource, or the name of a DataSource bean in the registry, that the component uses when it bootstraps the SessionFactory. If not set, the single DataSource in the registry is used. It is ignored if hibernateProperties set jakarta.persistence.jtaDataSource or jakarta.persistence.nonJtaDataSource. |  | Object |
| **entityClasses** (common) | The entity classes that the component registers when it bootstraps the SessionFactory: the class names separated by commas, or an array of classes. |  | Object |
| **hibernateProperties** (common) | Hibernate configuration properties, such as hibernate.show\_sql, that the component passes to Hibernate when it bootstraps the SessionFactory. |  | Map |
| **schemaAction** (common) | 
The schema management action (hibernate.hbm2ddl.auto) when the component bootstraps the SessionFactory. The default none leaves the schema as it is.

Enum values:

-   none
    
-   validate
    
-   update
    
-   create
    
-   create-drop
    
-   create-only
    
-   drop
    





 | none | String |
| **sessionFactory** (common) | The Hibernate SessionFactory for all endpoints. If not set, the single SessionFactory in the registry is used, otherwise the component bootstraps one. The component does not close a SessionFactory that it did not create. |  | SessionFactory |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Hibernate component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelHibernateParameters** (producer) Constant: [`HIBERNATE_PARAMETERS`](https://javadoc.io/doc/org.apache.camel/camel-hibernate/latest/org/apache/camel/component/hibernate/HibernateConstants.html#HIBERNATE_PARAMETERS) | The named parameters, as a Map, that the producer binds to the selection or mutation query. For a natural-id lookup the entries are added to the naturalId values and replace those of the same name. The values are not evaluated as expressions. |  | Map |

## Message Body

The message body at each side of the Hibernate component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` | The configured selection query emits one entity per message.
With `entityClassName` set: an object of the class it names, or null.

 |
| **Producer input** | `any` | 

Stateless insert/upsert consumes the entity in the message body. For selection and mutation queries, the body is not used; named parameters come from the CamelHibernateParameters header. Natural-id values can be configured on the endpoint or supplied in that header.

-   With `statelessOperation` set: `pojo`
    





 |
| **Producer output** | `pojo`, `list`, `value`, `null` or `unchanged` | 

The result depends on the operation: a selection query returns a list, or a java.util.stream.Stream when streaming=true; a mutation query returns the affected-row count; a natural-id lookup returns the entity or null; stateless operations leave the body unchanged.

-   With `streaming=true`: `iterator`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).