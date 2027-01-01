# JPA

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store Java objects in a database, and read them back. You write a Java class for a table, an _entity_, and JPA (Jakarta Persistence) makes the SQL.

> **Tip**
> To write the SQL yourself, use the [SQL](sql-component.md) component. See also [Which one should I use](../../manual/choosing.md#_relational_databases).

-   **Category**: Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 1.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/jpa.md), [Quarkus](../../camel-quarkus/next/reference/extensions/jpa.md) (JVM and native)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run postgres` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jpa</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jpa-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jpa</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-jpa` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (51) | [Component Options](#_generated_component) (10) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Example

This entity is a row in the table `Ticket`:

```java
@Entity
public class Ticket {

    @Id
    @GeneratedValue
    private Long id;
    private String title;
    private String status = "NEW";

    // getters and setters
}
```

The first route makes a ticket of each JSON file, and stores it. The second route reads each ticket from the table:

**Java**

```java
from("file:tickets")
    .unmarshal().json(Ticket.class)
    .to("jpa:com.example.Ticket");

from("jpa:com.example.Ticket")
    .to("bean:helpDesk?method=assign");
```

**XML**

```xml
<routes>
  <route>
    <from uri="file:tickets"/>
    <unmarshal>
      <json unmarshalType="com.example.Ticket"/>
    </unmarshal>
    <to uri="jpa:com.example.Ticket"/>
  </route>
  <route>
    <from uri="jpa:com.example.Ticket"/>
    <to uri="bean:helpDesk?method=assign"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: file:tickets
      steps:
        - unmarshal:
            json:
              unmarshalType: com.example.Ticket
        - to:
            uri: jpa:com.example.Ticket
- route:
    from:
      uri: jpa:com.example.Ticket
      steps:
        - to:
            uri: bean:helpDesk
            parameters:
              method: assign
```

> **Important**
> `from("jpa:...")` **deletes each row** when your route is done with it. The table works as a queue. To keep the rows, see [What Happens to the Rows](#_what_happens_to_the_rows).

## Set Up the Database

JPA is only an interface. You also need a JPA provider, such as Hibernate, the driver of your database, and an `EntityManagerFactory`, which connects them. Spring Boot and Quarkus make it for you:

**Spring Boot**

Add `spring-boot-starter-data-jpa` and the driver of your database to your project:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/postgres
spring.datasource.username=test
spring.datasource.password=test
```

**Quarkus**

Add `quarkus-hibernate-orm` and the driver, such as `quarkus-jdbc-postgresql`, to your project:

```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/postgres
quarkus.datasource.username=test
quarkus.datasource.password=test
```

**Camel Main and Camel CLI**

First the connection, in `application.properties`:

```properties
camel.beans.shopDb = #class:com.zaxxer.hikari.HikariDataSource
camel.beans.shopDb.driverClassName = org.postgresql.Driver
camel.beans.shopDb.jdbcUrl = jdbc:postgresql://localhost:5432/postgres
camel.beans.shopDb.username = test
camel.beans.shopDb.password = test
```

Then a Java class that makes the `EntityManagerFactory`. Name all your entities in it:

```java
public class JpaSetup {

    @BindToRegistry
    public EntityManagerFactory entityManagerFactory(DataSource shopDb) {
        var factory = new LocalContainerEntityManagerFactoryBean();
        factory.setDataSource(shopDb);
        factory.setManagedTypes(
            PersistenceManagedTypes.of("com.example.Ticket"));
        factory.setJpaVendorAdapter(new HibernateJpaVendorAdapter());
        factory.afterPropertiesSet();
        return factory.getObject();
    }
}
```

With the Camel CLI, also add the libraries to `application.properties`:

```properties
camel.jbang.dependencies = camel:jpa,\
  org.hibernate.orm:hibernate-core:7.4.18.Final,\
  org.postgresql:postgresql:42.7.15,\
  com.zaxxer:HikariCP:7.1.0
```

To try it, start a database with `camel infra run postgres`, and let Hibernate make the tables. For this, set the JPA property `hibernate.hbm2ddl.auto` to `update`. With Spring Boot, this is `spring.jpa.hibernate.ddl-auto`. Do not use this in production.

When Camel finds no `EntityManagerFactory`, it logs a warning, and then your route does not start: `No Persistence provider for EntityManager named camel`. It also uses none when there are several, see [Several Databases](others/jpa-transactions.md#_several_databases).

## What Happens to the Rows

Camel looks into the table every half a second (`delay`), and sends each row through your route, one after the other.

 
| You want | Do this |
| --- | --- |
| The row is deleted after your route | Nothing. This is the default |
| The row is marked as done | Add a method with `@Consumed` to your entity, and read only the new ones, as below |
| The row stays as it is | Use `consumeDelete=false`. Camel then reads it **on every poll**, so the query must leave out the ones that you have already |

Here, Camel calls the method `done` after the route, and stores the change:

```java
@Entity
@NamedQuery(name = "newTickets",
    query = "select t from Ticket t where t.status = 'NEW' order by t.id")
public class Ticket {

    // ...

    @Consumed
    public void done() {
        status = "DONE";
    }
}
```

**Java**

```java
from("jpa:com.example.Ticket?namedQuery=newTickets")
    .to("bean:helpDesk?method=assign");
```

**XML**

```xml
<route>
  <from uri="jpa:com.example.Ticket?namedQuery=newTickets"/>
  <to uri="bean:helpDesk?method=assign"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jpa:com.example.Ticket
      parameters:
        namedQuery: newTickets
      steps:
        - to:
            uri: bean:helpDesk
            parameters:
              method: assign
```

## When Your Route Fails

![What happens in one poll. The query finds the tickets 1, 2 and 3. Your route works on ticket 1, and Camel deletes it. Your route fails with ticket 2, so the poll ends there, and ticket 3 is not read. Then Camel commits. The next poll finds 2 and 3, and starts with 2 again](_images/jpa-poll.svg)

**One row that always fails stops all rows after it.** To go on with the next one, handle the error:

**Java**

```java
from("jpa:com.example.Ticket?namedQuery=newTickets")
    .onException(Exception.class)
        .handled(true)
        .log("Ticket ${body.id} failed: ${exception.message}")
    .end()
    .to("bean:helpDesk?method=assign");
```

**XML**

```xml
<route>
  <from uri="jpa:com.example.Ticket?namedQuery=newTickets"/>
  <onException>
    <exception>java.lang.Exception</exception>
    <handled>
      <constant>true</constant>
    </handled>
    <log message="Ticket ${body.id} failed: ${exception.message}"/>
  </onException>
  <to uri="bean:helpDesk?method=assign"/>
</route>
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
      - log:
          message: "Ticket ${body.id} failed: ${exception.message}"
- route:
    from:
      uri: jpa:com.example.Ticket
      parameters:
        namedQuery: newTickets
      steps:
        - to:
            uri: bean:helpDesk
            parameters:
              method: assign
```

The row then counts as done. So it is deleted, or its `@Consumed` method is called.

> **Tip**
> **With several instances of your application**, one instance waits for the other. Use `skipLockedEntity=true` to let them share the work. See [Several Instances](others/jpa-consumer.md#_skipping_the_locked_entities).

## More About JPA

 
| You want to | See |
| --- | --- |
| Choose what is read, run several instances, work for a long time on a row, or know about locks | [Reading Entities](others/jpa-consumer.md) |
| Store a list, find one entity, run a query, update or delete | [Storing and Queries](others/jpa-producer.md) |
| Store all or nothing, use several databases, or find out why nothing is written | [Transactions and Databases](others/jpa-transactions.md) |
| Leave out messages that came already | [Idempotent Repository](others/jpa-idempotent-repository.md) |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The JPA endpoint is configured using URI syntax:

```
jpa:entityType
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **entityType** (common) | The entity class: its fully qualified class name, or an alias from the aliases component option. The consumer polls the entities of this class when no query is set, the producer converts the message body to it, and findEntity finds an entity of this class. |  | Class |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **entityManagerFactory** (common) | The EntityManagerFactory to use. If not set, the one of the component is used, and otherwise the endpoint creates one from the persistenceUnit. |  | EntityManagerFactory |
| **joinTransaction** (common) | Whether the EntityManager joins the current transaction (EntityManager.joinTransaction()) before each operation. Turn it off only together with sharedEntityManager=true, for example for a RESOURCE\_LOCAL EntityManagerFactory that was not built by Spring: otherwise the EntityManager has no transaction. The component option sets the default of its endpoints. | true | boolean |
| **maximumResults** (common) | The maximum number of results that a query retrieves (Query.setMaxResults()), for the consumer and the producer. The default -1 (or 0) sets no limit. In the producer the CamelJpaMaximumResults header overrides it. | \-1 | int |
| **namedQuery** (common) | The name of a named query to run instead of query, such as one defined with @NamedQuery on an entity class. It takes precedence over nativeQuery. The producer runs an UPDATE or DELETE named query only with useExecuteUpdate=true. |  | String |
| **nativeQuery** (common) | The native SQL query to run instead of query or namedQuery. Each result is an Object array (or the value, with one column), unless resultClass is set. |  | String |
| **persistenceUnit** (common) | The name of the persistence unit from which the endpoint creates its own EntityManagerFactory when neither the endpoint nor the component has one. | camel | String |
| **query** (common) | The JPQL query to run. The consumer polls with it, and the producer runs it instead of storing the message body. It takes precedence over namedQuery and nativeQuery. |  | String |
| **resultClass** (common) | The class of the results of a nativeQuery (EntityManager.createNativeQuery(nativeQuery, resultClass)), usually an entity class. Without it, each result is an Object array (or the value, with one column). Only used with nativeQuery, by the consumer and the producer. |  | Class |
| **consumeDelete** (consumer) | Whether the consumer deletes each entity (EntityManager.remove()) after it has routed it successfully. Not used when the entity class has a method annotated with @Consumed, or when a deleteHandler is set. | true | boolean |
| **consumeLockEntity** (consumer) | Whether the consumer locks each entity (EntityManager.lock() with the lockModeType) before it routes it, and holds the lock until the poll commits. | true | boolean |
| **deleteHandler** (consumer) | A custom DeleteHandler that the consumer calls for each entity it has routed successfully, instead of deleting it (consumeDelete) or calling its @Consumed method. |  | DeleteHandler |
| **lockModeType** (consumer) | 
The lock mode with which the consumer locks the entities (see consumeLockEntity).

Enum values:

-   READ
    
-   WRITE
    
-   OPTIMISTIC
    
-   OPTIMISTIC\_FORCE\_INCREMENT
    
-   PESSIMISTIC\_READ
    
-   PESSIMISTIC\_WRITE
    
-   PESSIMISTIC\_FORCE\_INCREMENT
    
-   NONE
    





 | PESSIMISTIC\_WRITE | LockModeType |
| **lockTimeout** (consumer) | How long the consumer waits for the lock of an entity (see consumeLockEntity) that another transaction holds. It is given to the JPA provider as the jakarta.persistence.lock.timeout hint, which the provider applies if the database supports it: for example Hibernate on PostgreSQL sets lock\_timeout for the lock. The default 0 sets no timeout: the lock waits as long as the database lets it, which on PostgreSQL is until the other transaction ends. On PostgreSQL a lock that times out rolls back the poll: the entities that the poll routed before the locked one are routed again by each poll, for as long as the other transaction holds the lock, so the route must be idempotent. Not used with skipLockedEntity. The value is in millis, and must not be negative. | 0 | long |
| **maxMessagesPerPoll** (consumer) | The maximum number of entities that the consumer routes per poll; the query still reads all its results (maximumResults limits the query). The default 0 (or a negative value) sets no limit. |  | int |
| **preDeleteHandler** (consumer) | A custom DeleteHandler that the consumer calls for each entity after locking it and before routing it, instead of calling its @PreConsumed method. |  | DeleteHandler |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **skipLockedEntity** (consumer) | To configure whether to skip an entity that another transaction has locked, instead of waiting for its lock, so that several consumers can share a table. With Hibernate and a pessimistic lockModeType, the consumer locks the entity with SKIP LOCKED, where the database supports it: an entity that another transaction holds, or that is no longer in the database, is skipped, and the poll goes on, also on PostgreSQL. Otherwise the consumer gives the lock the timeout 0 (NOWAIT, if the JPA provider applies it), and a lock that fails is handled as one that times out with lockTimeout. | false | boolean |
| **transacted** (consumer) | Whether the consumer rolls back the whole poll when a message fails or is marked rollback only, so that none of the entities of the poll is consumed. When false (the default), the entities routed successfully are consumed, and the failed entity is not, so a later poll routes it again. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **findEntity** (producer) | Whether the producer finds one entity with EntityManager.find(), using the message body as the primary key and entityType as the entity class, instead of running a query. The result is the entity, or null when there is none. | false | boolean |
| **firstResult** (producer) | The position of the first result that a query of the producer retrieves (Query.setFirstResult()), counting from 0. The default -1 (or 0) starts at the first result. The CamelJpaFirstResult header overrides it. | \-1 | int |
| **flushOnSend** (producer) | Whether the producer flushes the EntityManager (EntityManager.flush()) after each operation: storing or removing entities, running a query or finding an entity. | true | boolean |
| **outputTarget** (producer) | The name of the header to put the result of a query or a find in, instead of the body. With the prefix property:, the result goes into the exchange property of that name. |  | String |
| **remove** (producer) | Whether the producer removes the entities in the message body (EntityManager.remove()) instead of storing them. An entity that is not managed is merged first. | false | boolean |
| **singleResult** (producer) | Whether a query or findEntity must give exactly one result. A query then gives that result instead of a List (Query.getSingleResult()), and fails with NoResultException when there is none, or NonUniqueResultException when there are several. findEntity fails with NoResultException when no entity is found. Not used with useExecuteUpdate. | false | boolean |
| **useExecuteUpdate** (producer) | Whether the producer runs the query with Query.executeUpdate(), for an UPDATE, DELETE or INSERT statement; the result is the number of updated or deleted entities, as an Integer. When not set, it is used for a query or nativeQuery that starts with INSERT, UPDATE or DELETE; a namedQuery needs it set to true. |  | Boolean |
| **usePersist** (producer) | Whether the producer stores the entity with EntityManager.persist() instead of EntityManager.merge(). persist() only inserts a new entity, and fails for a detached entity (one that needs an UPDATE). With persist() the body is left as sent; with merge() it is replaced by the managed entity that merge() returns. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **usePassedInEntityManager** (producer (advanced)) | Whether the producer uses the EntityManager in the CamelEntityManager header, such as the one a JPA consumer sets, instead of getting one from the EntityManagerFactory. | false | boolean |
| **entityManagerProperties** (advanced) | Properties given to the JPA provider when the endpoint creates its own EntityManagerFactory from the persistenceUnit (Persistence.createEntityManagerFactory()). When not set, the JVM system properties are given. This is a multi-value option with prefix: emf. |  | Map |
| **parameters** (advanced) | The parameters of the query: a Map of the names of the named parameters of the query to their values. The producer evaluates a String value as a Simple expression, so a value can come from the message body or headers; the consumer uses the values as they are. With a dynamic poll or pollEnrich, the uri is computed from the message first, so the consumer gets the computed value. This is a multi-value option with prefix: parameters. |  | Map |
| **sharedEntityManager** (advanced) | Whether to use a Spring shared EntityManager (SharedEntityManagerCreator), which uses the EntityManager of the current Spring-managed transaction, instead of creating an EntityManager. In most cases set joinTransaction to false with it, as it is not an EXTENDED EntityManager. | false | boolean |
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.jpa.`

All 10 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **aliases** (common) | Maps an alias to a JPA entity class. The alias can then be used in the endpoint URI (instead of the fully qualified class name). |  | Map |
| **entityManagerFactory** (common) | **Autowired** The EntityManagerFactory that the endpoints use. If not set, each endpoint creates its own EntityManagerFactory from its persistenceUnit, so configuring one is strongly recommended. |  | EntityManagerFactory |
| **joinTransaction** (common) | Whether the EntityManager joins the current transaction (EntityManager.joinTransaction()) before each operation. Turn it off only together with sharedEntityManager=true, for example for a RESOURCE\_LOCAL EntityManagerFactory that was not built by Spring: otherwise the EntityManager has no transaction. This sets the default of all endpoints. | true | boolean |
| **sharedEntityManager** (common) | Whether to use a Spring shared EntityManager (SharedEntityManagerCreator), which uses the EntityManager of the current Spring-managed transaction, instead of creating an EntityManager. In most cases set joinTransaction to false with it, as it is not an EXTENDED EntityManager. | false | boolean |
| **transactionStrategy** (common) | **Autowired** The TransactionStrategy that runs the operations in a transaction. If not set, the single TransactionStrategy in the registry is used (when autowiring is enabled), otherwise a Spring based DefaultTransactionStrategy. |  | TransactionStrategy |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The JPA component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelEntityManager** (common) Constant: [`ENTITY_MANAGER`](https://javadoc.io/doc/org.apache.camel/camel-jpa/latest/org/apache/camel/component/jpa/JpaConstants.html#ENTITY_MANAGER) | The EntityManager of the consumer that read the entity. The producer uses the EntityManager of this header when usePassedInEntityManager is enabled. |  | EntityManager |
| **CamelJpaParameters** (producer) Constant: [`JPA_PARAMETERS_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-jpa/latest/org/apache/camel/component/jpa/JpaConstants.html#JPA_PARAMETERS_HEADER) | Alternative way for passing query parameters as an Exchange header. The parameter values are used as-is without expression evaluation. The header is ignored when the parameters option is set on the endpoint. |  | Map |
| **CamelJpaMaximumResults** (producer) Constant: [`JPA_MAXIMUM_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-jpa/latest/org/apache/camel/component/jpa/JpaConstants.html#JPA_MAXIMUM_RESULTS) | Defines the maximum number of results to retrieve on the query; takes precedence over the value set on the endpoint, if any. |  | Integer |
| **CamelJpaFirstResult** (producer) Constant: [`JPA_FIRST_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-jpa/latest/org/apache/camel/component/jpa/JpaConstants.html#JPA_FIRST_RESULT) | Defines the position of the first result to retrieve; takes precedence over the value set on the endpoint, if any. |  | Integer |

## Message Body

The message body at each side of the JPA component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` | One entity of the entityType class per message. A query that selects columns gives one row per message: an Object array, or the value of a single column; a nativeQuery gives an Object array unless resultClass is set.
With `entityType` set: an object of the class it names, or null.

Not known when `query` or `namedQuery` or `nativeQuery` is set.

 |
| **Producer input** | `pojo` or `list` | The entity to persist, merge or remove, converted to the entityType class; a List or an array of entities needs entityType java.util.List (or java.lang.Object). Text, bytes or a Map fail. With findEntity, the primary key. With a query the body is not read: the parameters come from the parameters option or the CamelJpaParameters header.

-   With `findEntity=true`: `value` or `text`
    

Not known when `query` or `namedQuery` or `nativeQuery` is set.

 |
| **Producer output** | `pojo` or `list` | The managed entity that merge returns, or a List or array of them; usePersist leaves the body as sent. findEntity gives the entity, or null when there is none. A query gives the List of its results (entities, Object arrays or values), the one result with singleResult, or the count of an update or delete as an Integer; with outputTarget the result goes to that header (or property:name) and the body is unchanged.

-   With `usePersist=true`: `unchanged`
    
-   With `findEntity=true`: `pojo` or `null`, or an object of the class `entityType` names when it is set
    

Not known when `query` or `namedQuery` or `nativeQuery` or `outputTarget` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).