# JPA

The JPA component enables you to store and retrieve Java objects from persistent storage using EJB 3’s Java Persistence Architecture (JPA). JPA is a standard interface layer that wraps Object/Relational Mapping (ORM) products such as OpenJPA, Hibernate, TopLink, and so on.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_relational_databases) for relational databases.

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

## URI format

```
jpa:entityClassName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (51) | [Component Options](#_generated_component) (10) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

For sending to the endpoint, the _entityClassName_ is optional. If specified, it helps the [Type Converter](../../manual/type-converter.md) to ensure the body is of the correct type.

For consuming, the _entityClassName_ is mandatory.

## Usage

### Sending to the endpoint

You can store a Java entity bean in a database by sending it to a JPA producer endpoint. The body of the _In_ message is assumed to be an entity bean (that is a POJO with an [@Entity](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/entity) annotation on it) or a collection or array of entity beans.

If the body is a List or an array of entities, use `java.util.List` (or `java.lang.Object`) as the entity class name of the endpoint (`jpa:java.util.List`). With the class of the entity (`jpa:com.example.Customer`), the producer converts the body to that class, and a List or an array of entities fails with an `InvalidPayloadRuntimeException`.

If the body does not contain one of the previous listed types, put a Message Translator in front of the endpoint to perform the necessary conversion first.

You can use `query`, `namedQuery` or `nativeQuery` for the producer as well, with parameters taken from the message (see [Passing parameters to the query](#_passing_parameters_to_the_query)). Those query can be used for retrieving a set of data with using `SELECT` JPQL/SQL statement as well as executing bulk update/delete with using `UPDATE`/`DELETE` JPQL/SQL statement. Please note that you need to specify `useExecuteUpdate` to `true` if you execute `UPDATE`/`DELETE` with `namedQuery` as Camel doesn’t look into the named query unlike `query` and `nativeQuery`.

### Consuming from the endpoint

Consuming messages from a JPA consumer endpoint removes (or updates) entity beans in the database. This allows you to use a database table as a logical queue: consumers take messages from the queue and then delete/update them to logically remove them from the queue.

If you do not wish to delete the entity bean when it has been processed (and when routing is done), you can specify `consumeDelete=false` on the URI. This will result in the entity being processed in each poll.

If you would rather perform some update on the entity to mark it as processed (such as to exclude it from a future query), then you can annotate a method with `@Consumed` (org.apache.camel.component.jpa.Consumed). It will be invoked on your entity bean when the entity bean has been processed (and when routing is done).

An entity bean is only deleted (or `@Consumed` invoked) when its exchange completed successfully. If the route marks the exchange rollback only (for example with `markRollbackOnly()`), the entity bean is not consumed and stays in the table, so the next poll consumes it again, as long as it still matches the query. With `transacted=false` the other entity beans of the poll are still consumed, and so is what a `@PreConsumed` method changed before routing: an entity bean that `@PreConsumed` moved out of the query is not polled again. With `transacted=true` the whole poll is rolled back, the changes of `@PreConsumed` included.

When the route of an entity fails, with an exception that no error handler handles, the consumer stops the poll at that entity. With `transacted=false`, the entity beans routed before it are consumed and committed, and so is a change that `@PreConsumed` made to the failed entity bean. The failed entity bean and the ones after it are not routed in this poll: the next poll lists them again. So an entity bean that always fails holds back the entity beans that the query returns after it, on every poll. To go on with the next entity bean, handle the failure, such as with `onException(…​).handled(true)` (the entity bean is then consumed), mark the exchange rollback only instead of failing it (the entity bean is then skipped), or move the entity bean out of the query with `@PreConsumed`. With `transacted=true` the whole poll is rolled back.

You can use `@PreConsumed` (org.apache.camel.component.jpa.PreConsumed) which will be invoked on your entity bean before it has been processed (before routing).

A query that selects values instead of entities, such as a column (`select x.address from Customer x`), or a native query without `resultClass`, gives one message per row (a NULL column gives a message with a null body). Such a value is not locked, and it cannot be deleted or marked with `@Consumed`, so each poll delivers the same rows again: set `consumeDelete=false` and make the query exclude the rows already handled, or select the entity instead.

If you are consuming a lot of rows (100K+) and experience `OutOfMemory` problems, you should set the `maximumResults` to a sensible value.

### Transactions of the consumer

The consumer runs each poll in one transaction. It lists the entities, then locks and routes them one at a time. After the route of an entity completed, it deletes the entity (or invokes its `@Consumed` method). The changes are flushed and committed once, at the end of the poll.

This has some consequences:

-   The route works on an entity that the `EntityManager` of the poll manages. With `consumeDelete=false`, a change that the route makes to the entity in the message body is written to the database when the poll commits.
    
-   The route of an entity, its `onCompletion` included, runs in the thread of the poll and before the commit. An `onCompletion` runs before the entity is deleted (or `@Consumed` invoked), and it cannot tell whether the commit succeeds.
    
-   The locks of the entities (see below) are held until the commit, so for as long as the routes of all the entities of the poll take. Set `maximumResults` to keep a poll short.
    
-   The consumer puts its `EntityManager` in the `CamelEntityManager` header. A JPA producer in the route with `usePassedInEntityManager=true` uses it, and so works in the transaction of the poll: its changes commit or roll back with the poll. Without `usePassedInEntityManager`, the producer uses another `EntityManager`, with its own database connection. An update of an entity that the poll has locked then waits for the lock that its own poll holds, until the lock times out on the database.
    

#### Claiming the entities, and processing them after the poll

When the work on an entity takes long, let the poll only claim the entities and hand them over to another route, which does the work in its own transaction. The poll commits quickly, and it releases the locks.

In the following example, the `@Consumed` method of the entity marks it as claimed:

```java
@Entity
public class Job {
    @Id
    @GeneratedValue
    private Long id;
    private String status = "NEW";

    @Consumed
    public void claimed() {
        status = "CLAIMED";
    }

    // getters and setters
}
```

The consumer polls the new jobs, without deleting them (`consumeDelete=false`), and sends their ids to a SEDA queue. The second route loads each job, does the work in the `jobService` bean, which sets the status to `DONE`, and stores the job:

**Java**

```java
from("jpa:com.example.Job?consumeDelete=false&maximumResults=10&query=select j from Job j where j.status = 'NEW'")
    .setBody(simple("${body.id}"))
    .to("seda:jobs");

from("seda:jobs")
    .to("jpa:com.example.Job?findEntity=true")
    .to("bean:jobService")
    .to("jpa:com.example.Job");
```

**XML**

```xml
<route>
    <from uri="jpa:com.example.Job?consumeDelete=false&amp;maximumResults=10&amp;query=select j from Job j where j.status = 'NEW'"/>
    <setBody>
        <simple>${body.id}</simple>
    </setBody>
    <to uri="seda:jobs"/>
</route>

<route>
    <from uri="seda:jobs"/>
    <to uri="jpa:com.example.Job?findEntity=true"/>
    <to uri="bean:jobService"/>
    <to uri="jpa:com.example.Job"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jpa:com.example.Job
      parameters:
        consumeDelete: false
        maximumResults: 10
        query: "select j from Job j where j.status = 'NEW'"
      steps:
        - setBody:
            expression:
              simple:
                expression: "${body.id}"
        - to:
            uri: seda:jobs
- route:
    from:
      uri: seda:jobs
      steps:
        - to:
            uri: jpa:com.example.Job
            parameters:
              findEntity: true
        - to:
            uri: bean:jobService
        - to:
            uri: jpa:com.example.Job
```

A job that fails in the second route keeps the status `CLAIMED`, and the consumer does not poll it again. Handle the failure in the second route, for example by setting the status back to `NEW`.

### Locking the consumed entities

With `consumeLockEntity=true` (the default), the consumer locks each entity before it routes it, with the `lockModeType` (by default `PESSIMISTIC_WRITE`, a `SELECT …​ FOR UPDATE` on most databases), and holds the lock until the poll commits. This keeps two consumers from consuming the same entity.

When another transaction holds the lock of an entity, the poll waits for it, as long as the database lets it. PostgreSQL, for one, has no lock timeout by default (`lock_timeout` is 0): the poll waits until the other transaction ends. A transaction that does not end then stops the consumer. This happens when a client, possibly another consumer, loses its connection without the database noticing, after a network failure or a NAT timeout: PostgreSQL keeps its session `idle in transaction`, with its locks, until TCP keepalive gives up on the client, about two hours with the defaults of Linux. A socket timeout of the JDBC driver ends the poll, but not its wait on the database: each poll leaves one more session waiting for the lock.

The consumer waits for at most `lockTimeout`, or not at all with `skipLockedEntity=true` (see below). The JPA provider applies `lockTimeout` if it can with the database: Hibernate 7.4, for one, sets `lock_timeout` for the lock on PostgreSQL, so the database itself cancels the wait.

What happens to a lock that the consumer does not get in time depends on the database:

-   When the transaction can go on, the JPA provider reports a `LockTimeoutException`: the consumer skips the entity and routes the next one.
    
-   On PostgreSQL, the failed lock aborts the transaction, and the JPA provider reports a `PessimisticLockException`: the consumer routes no more entities in this poll, and the poll is rolled back. The entities that the poll routed before the locked one are not consumed, so the next poll routes them again. This repeats on every poll for as long as the other transaction holds the lock: instead of waiting for the lock, the consumer routes the entities ahead of the locked one again and again. The route must handle these entities being routed again (be idempotent), or the transaction holding the lock must be ended (see `idle_in_transaction_session_timeout` below).
    

Either way, a later poll consumes the locked entity once its lock is released. To release the locks of a transaction that does not end, set a timeout on the database, such as `idle_in_transaction_session_timeout` on PostgreSQL, which ends such a session. Set it above the time a poll takes to route its entities: while the route runs, the session of the poll is idle in transaction too.

#### Skipping the locked entities

With `skipLockedEntity=true`, the consumer skips an entity that another transaction holds, instead of waiting for its lock, and routes the next one. This lets several consumers share the same table, with a `lockModeType` that locks the row exclusively, `PESSIMISTIC_WRITE` (the default) or `PESSIMISTIC_FORCE_INCREMENT`: each consumer skips the entities that the others are consuming. `PESSIMISTIC_READ` does not keep the consumers apart: it takes a shared lock (`FOR SHARE` on PostgreSQL), which another consumer gets too, so two consumers can route the same entity.

With Hibernate, and a pessimistic `lockModeType` (`PESSIMISTIC_WRITE`, `PESSIMISTIC_READ` or `PESSIMISTIC_FORCE_INCREMENT`), the consumer locks the entity with a select of the entity with `SKIP LOCKED` (with `PESSIMISTIC_WRITE` on PostgreSQL, `SELECT …​ FOR NO KEY UPDATE OF …​ SKIP LOCKED`), where the database supports it: PostgreSQL, MySQL, Oracle and H2, among others. The select returns no row for a locked entity, which is no error, so the poll goes on and commits the entities it consumed, also on PostgreSQL. An entity that another consumer has deleted since the poll listed it (`consumeDelete=true`, the default) is skipped too. An entity that another consumer has only updated (`consumeDelete=false`) is not skipped: its row is still there, and the select returns it once the transaction of the other consumer has ended.

Otherwise, with another JPA provider or an optimistic `lockModeType`, the consumer gives the lock the `jakarta.persistence.lock.timeout` hint `0` (`NOWAIT`), and a lock that it does not get is handled as one that times out (see above): on PostgreSQL the poll is rolled back. OpenJPA 4.1 does not apply `NOWAIT`: it applies the lock timeout as the query timeout of JDBC, where `0` sets no timeout, so on PostgreSQL its lock waits for the other transaction, as without `skipLockedEntity`. With OpenJPA, an entity that another consumer has deleted since the poll listed it fails the lock with an `OptimisticLockException`, which rolls back the poll.

### Configuring EntityManagerFactory

It’s strongly advised to configure the JPA component to use a specific `EntityManagerFactory` instance. If failed to do so each `JpaEndpoint` will auto create their own instance of `EntityManagerFactory` which most often is not what you want.

For example, you can instantiate a JPA component that references the `myEMFactory` entity manager factory, as follows:

```xml
<bean name="jpa" type="org.apache.camel.component.jpa.JpaComponent">
  <properties>
    <property key="entityManagerFactory" value="#bean:myEMFactory"/>
  </properties>
</bean>
```

The `JpaComponent` looks up automatically the `EntityManagerFactory` from the Registry which means you do not need to configure this on the `JpaComponent` as shown above. You only need to do so if there is ambiguity: when the Registry has more than one `EntityManagerFactory`, none of them is used automatically. When the `JpaComponent` has no `EntityManagerFactory`, Camel logs a WARN and each endpoint creates its own.

### Configuring TransactionStrategy

The `TransactionStrategy` is a vendor neutral abstraction that allows `camel-jpa` to easily plug in and work with Spring `TransactionManager` or Quarkus Transaction API.

When no `TransactionStrategy` is configured, the `JpaComponent` and `JpaEndpoint` use the `TransactionStrategy` from the Registry, if there is exactly one and autowiring is enabled. Otherwise, they create the Spring based `org.apache.camel.component.jpa.DefaultTransactionStrategy`, which uses the single `PlatformTransactionManager` (or `TransactionTemplate`) from the Registry, or else creates a `JpaTransactionManager` for the `EntityManagerFactory`.

The `TransactionStrategy` from the Registry is used whatever the `EntityManagerFactory` is. If it is bound to one `EntityManagerFactory`, configure the `transactionStrategy` option explicitly on a JPA component that uses another one.

If there is more than one `TransactionStrategy` in the Registry, none of them is used, and Camel logs a WARN. In such cases you might want to instantiate and explicitly configure a JPA component that references the `myTransactionStrategy` transaction strategy, as follows:

```xml
<bean name="jpa" type="org.apache.camel.component.jpa.JpaComponent">
  <properties>
    <property key="entityManagerFactory" value="#bean:myEMFactory"/>
    <property key="transactionStrategy" value="#bean:myTransactionStrategy"/>
  </properties>
</bean>
```

#### TransactionRequiredException, or nothing is written

A `jakarta.persistence.TransactionRequiredException` (such as `No active transaction`, or `no transaction is in progress` with older Hibernate versions) means that the `EntityManager` is not in a transaction of the `TransactionStrategy`. When a JPA endpoint fails with it, the message names the `TransactionStrategy`, and the transaction manager of a `DefaultTransactionStrategy`.

The usual cause is a `RESOURCE_LOCAL` `EntityManagerFactory` that was built outside Spring, with `Persistence.createEntityManagerFactory` or the bootstrap API of Hibernate: its `EntityManager` cannot join a Spring transaction, not even one of a `JpaTransactionManager` for the same `EntityManagerFactory`. The symptom depends on the JPA provider:

-   Hibernate fails with the `TransactionRequiredException` when the `EntityManager` is flushed. With `flushOnSend=false`, the producer may not fail at all: nothing is written, and there is no exception.
    
-   OpenJPA fails with an `InvalidStateException`: `This broker is not configured to use managed transactions`.
    

To fix it, do one of the following:

-   Let Spring build the `EntityManagerFactory`, with Spring Boot, a `LocalContainerEntityManagerFactoryBean` or a `LocalEntityManagerFactoryBean`, and keep `joinTransaction=true` (the default).
    
-   Set `sharedEntityManager=true` and `joinTransaction=false`. This needs a `JpaTransactionManager` for the same `EntityManagerFactory`: with another transaction manager, such as a `DataSourceTransactionManager`, it fails too.
    

With a `RESOURCE_LOCAL` `EntityManagerFactory`, do not set only `joinTransaction=false`: without `sharedEntityManager=true`, the `EntityManager` then has no transaction.

The setup with `sharedEntityManager=true` needs a `JpaTransactionManager`, but Camel uses the single `PlatformTransactionManager` in the Registry, if there is one. If that one belongs to something else, set the `transactionStrategy` option of the component to a `DefaultTransactionStrategy` that does not look in the Registry (no `CamelContext`), and so creates a `JpaTransactionManager` for the `EntityManagerFactory`:

_Java-only: a transaction strategy that does not use the transaction manager from the Registry_

```java
jpa.setTransactionStrategy(new DefaultTransactionStrategy(null, entityManagerFactory));
```

### Entity enhancement

JPA providers such as OpenJPA need to enhance (byte-code weave) your `@Entity` classes so they can track field access and manage lazy loading. Without enhancement, you may see errors such as `ArgumentException: …​ were not enhanced at build time or at class load time with a javaagent` when the entity is first used.

OpenJPA supports enhancing entities either dynamically at runtime (for example through a `-javaagent`, or automatic class-loading hooks in a Jakarta EE/OSGi container) or at build time. [Build-time enhancement](https://openjpa.apache.org/entity-enhancement.html) is recommended: it is faster and more reliable than dynamic enhancement, which OpenJPA’s own documentation discourages for production use due to known performance and functional issues.

To enable build-time enhancement with Maven, add the `openjpa-maven-plugin` to your `pom.xml` bound to the `process-classes` phase:

```xml
<plugin>
    <groupId>org.apache.openjpa</groupId>
    <artifactId>openjpa-maven-plugin</artifactId>
    <!-- use the same version as your OpenJPA runtime dependency -->
    <version>4.1.1</version>
    <executions>
        <execution>
            <id>enhancer</id>
            <phase>process-classes</phase>
            <goals>
                <goal>enhance</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

See [Entity Enhancement with Maven](https://openjpa.apache.org/enhancement-with-maven.html) for the full set of plugin options (such as scoping enhancement to specific packages with `includes`/`excludes`) and for the `maven-antrun-plugin` alternative.

### Using a consumer with a named query

For consuming only selected entities, you can use the `namedQuery` URI query option. First, you have to define the named query in the JPA Entity class:

_Java-only: JPA entity class definition with @NamedQuery annotation_

```java
@Entity
@NamedQuery(name = "step1", query = "select x from MultiSteps x where x.step = 1")
public class MultiSteps {
   ...
}
```

After that, you can define a consumer uri like this one:

**Java**

```java
from("jpa://org.apache.camel.examples.MultiSteps?namedQuery=step1")
    .to("bean:myBusinessLogic");
```

**XML**

```xml
<route>
  <from uri="jpa://org.apache.camel.examples.MultiSteps?namedQuery=step1"/>
  <to uri="bean:myBusinessLogic"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jpa://org.apache.camel.examples.MultiSteps
      parameters:
        namedQuery: step1
      steps:
        - to:
            uri: bean:myBusinessLogic
```

### Using a consumer with a query

For consuming only selected entities, you can use the `query` URI query option. You only have to define the query option:

**Java**

```java
from("jpa://org.apache.camel.examples.MultiSteps?query=select o from org.apache.camel.examples.MultiSteps o where o.step = 1")
    .to("bean:myBusinessLogic");
```

**XML**

```xml
<route>
    <from uri="jpa://org.apache.camel.examples.MultiSteps?query=select o from org.apache.camel.examples.MultiSteps o where o.step = 1"/>
    <to uri="bean:myBusinessLogic"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jpa://org.apache.camel.examples.MultiSteps
      parameters:
        query: "select o from org.apache.camel.examples.MultiSteps o where o.step = 1"
      steps:
        - to:
            uri: bean:myBusinessLogic
```

### Using a consumer with a native query

For consuming only selected entities, you can use the `nativeQuery` URI query option. You only have to define the native query option:

**Java**

```java
from("jpa://org.apache.camel.examples.MultiSteps?nativeQuery=select * from MultiSteps where step = 1")
    .to("bean:myBusinessLogic");
```

**XML**

```xml
<route>
    <from uri="jpa://org.apache.camel.examples.MultiSteps?nativeQuery=select * from MultiSteps where step = 1"/>
    <to uri="bean:myBusinessLogic"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jpa://org.apache.camel.examples.MultiSteps
      parameters:
        nativeQuery: "select * from MultiSteps where step = 1"
      steps:
        - to:
            uri: bean:myBusinessLogic
```

If you use the native query option, you will receive an object array in the message body.

### Using a producer with a named query

For retrieving selected entities or execute bulk update/delete, you can use the `namedQuery` URI query option. First, you have to define the named query in the JPA Entity class:

_Java-only: JPA entity class definition with @NamedQuery annotation_

```java
@Entity
@NamedQuery(name = "step1", query = "select x from MultiSteps x where x.step = 1")
public class MultiSteps {
   ...
}
```

After that, you can define a producer uri like this one:

**Java**

```java
from("direct:namedQuery")
    .to("jpa://org.apache.camel.examples.MultiSteps?namedQuery=step1");
```

**XML**

```xml
<route>
  <from uri="direct:namedQuery"/>
  <to uri="jpa://org.apache.camel.examples.MultiSteps?namedQuery=step1"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:namedQuery
      steps:
        - to:
            uri: jpa://org.apache.camel.examples.MultiSteps
            parameters:
              namedQuery: step1
```

Note that you need to specify `useExecuteUpdate` option to `true` to execute `UPDATE`/`DELETE` statement as a named query.

### Using a producer with a query

For retrieving selected entities or execute bulk update/delete, you can use the `query` URI query option. You only have to define the query option:

**Java**

```java
from("direct:query")
    .to("jpa://org.apache.camel.examples.MultiSteps?query=select o from org.apache.camel.examples.MultiSteps o where o.step = 1");
```

**XML**

```xml
<route>
    <from uri="direct:query"/>
    <to uri="jpa://org.apache.camel.examples.MultiSteps?query=select o from org.apache.camel.examples.MultiSteps o where o.step = 1"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:query
      steps:
        - to:
            uri: jpa://org.apache.camel.examples.MultiSteps
            parameters:
              query: "select o from org.apache.camel.examples.MultiSteps o where o.step = 1"
```

### Using a producer with a native query

For retrieving selected entities or execute bulk update/delete, you can use the `nativeQuery` URI query option. You only have to define the native query option:

**Java**

```java
from("direct:nativeQuery")
    .to("jpa://org.apache.camel.examples.MultiSteps?resultClass=org.apache.camel.examples.MultiSteps&nativeQuery=select * from MultiSteps where step = 1");
```

**XML**

```xml
<route>
    <from uri="direct:nativeQuery"/>
    <to uri="jpa://org.apache.camel.examples.MultiSteps?resultClass=org.apache.camel.examples.MultiSteps&amp;nativeQuery=select * from MultiSteps where step = 1"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:nativeQuery
      steps:
        - to:
            uri: jpa://org.apache.camel.examples.MultiSteps
            parameters:
              resultClass: org.apache.camel.examples.MultiSteps
              nativeQuery: "select * from MultiSteps where step = 1"
```

If you use the native query option without specifying `resultClass`, you will receive an object array in the message body.

### Passing parameters to the query

Use named parameters in the query, such as `:name`, instead of putting values from the message into the text of the query. The values are given with the `parameters` option, or on the producer also with the `CamelJpaParameters` header.

To set the parameters one by one, use `parameters.` followed by the name of the parameter:

**Java**

```java
from("direct:byName")
    .to("jpa:com.example.Customer?query=select c from com.example.Customer c where c.name = :name&parameters.name=${header.x}");
```

**XML**

```xml
<route>
    <from uri="direct:byName"/>
    <to uri="jpa:com.example.Customer?query=select c from com.example.Customer c where c.name = :name&amp;parameters.name=${header.x}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:byName
      steps:
        - to:
            uri: jpa:com.example.Customer
            parameters:
              query: "select c from com.example.Customer c where c.name = :name"
              parameters.name: "${header.x}"
```

How a value is used depends on where it is set:

-   On the producer, a String value of the `parameters` option is evaluated as a [Simple](languages/simple-language.md) expression for each message, so `${header.x}` is the value of the header `x`.
    
-   On the consumer, the values of the `parameters` option are used as they are, as there is no message yet when the query runs: `${header.x}` is then the text `${header.x}`.
    
-   With [Poll](eips/poll-eip.md) and [Poll Enrich](eips/pollEnrich-eip.md), which use a consumer, the values of the `parameters` option are also used as they are. When their URI is dynamic, the URI is computed from the current message before the consumer gets it, so `${header.x}` is replaced with the value of the header `x` of that message. As part of a URI, the value is URL-decoded (a `+` becomes a space) and a `&` ends it: write `parameters.name=RAW(${header.x})` to keep it as it is, see [To D](eips/toD-eip.md). The value is also always a String, which the JPA provider can reject for a parameter of another type, such as a number. To keep the type of the value, or when the value comes from an untrusted sender, which could add options to the URI with it, call the endpoint as a producer, for example with [Enrich](eips/enrich-eip.md). Each different computed URI is also an endpoint of its own, and creates its own `EntityManagerFactory` when none is configured: configure one on the component, see [Configuring EntityManagerFactory](#_configuring_entitymanagerfactory).
    
-   The values of the `CamelJpaParameters` header are used as they are, also a String value such as `${header.x}`. Only the producer reads this header.
    

To give all the parameters as a `Map`, bind the `Map` in the Registry and refer to it with `parameters=#myParameters`. The same rules apply to its values: the producer evaluates the String values as Simple expressions, and the consumer does not.

To compute the parameters in the route, set them in the `CamelJpaParameters` header, as a `Map` of the parameter names to their values. The header is ignored when the `parameters` option is set on the endpoint: the two are not merged.

### Using the JPA-Based Idempotent Repository

Camel supports the Idempotent Consumer EIP, which is used to filter out duplicate messages. A JPA-based idempotent repository is provided.

To use the JPA based idempotent repository.

Procedure

1.  Set up a `persistence-unit` in the persistence.xml file:
    
    ```xml
    <persistence-unit name="idempotentDb" transaction-type="RESOURCE_LOCAL">
        <class>org.apache.camel.processor.idempotent.jpa.MessageProcessed</class>
    
        <properties>
            <property name="openjpa.ConnectionURL" value="jdbc:h2:./target/idempotentTest;DB_CLOSE_DELAY=-1"/>
            <property name="openjpa.ConnectionDriverName" value="org.h2.Driver"/>
            <property name="openjpa.jdbc.SynchronizeMappings" value="buildSchema"/>
        </properties>
    </persistence-unit>
    ```
    
2.  Configure the `org.apache.camel.processor.idempotent.jpa.JpaMessageIdRepository` bean, referencing the `EntityManagerFactory` built from that persistence unit:
    
    ```xml
    <bean name="jpaStore" type="org.apache.camel.processor.idempotent.jpa.JpaMessageIdRepository">
      <constructors>
        <!-- Here we refer to the entityManagerFactory -->
        <constructor index="0" value="#bean:entityManagerFactory"/>
        <!-- This 2nd parameter is the name (a category name).
             You can have different repositories with different names -->
        <constructor index="1" value="myProcessorName"/>
      </constructors>
    </bean>
    ```
    
    The static method `JpaMessageIdRepository.jpaMessageIdRepository(String persistenceUnit, String processorName)` creates the `EntityManagerFactory` itself, from the persistence unit of that name in `META-INF/persistence.xml`.
    
3.  Use the repository in a route:
    

**Java**

```java
from("direct:start")
    .idempotentConsumer(header("messageId")).idempotentRepository("jpaStore")
        .to("mock:result");
```

**XML**

```xml
<route id="JpaMessageIdRepositoryTest">
    <from uri="direct:start" />
    <idempotentConsumer idempotentRepository="jpaStore">
        <header>messageId</header>
        <to uri="mock:result" />
    </idempotentConsumer>
</route>
```

**YAML**

```yaml
- route:
    id: JpaMessageIdRepositoryTest
    from:
      uri: direct:start
      steps:
        - idempotentConsumer:
            idempotentRepository: "#jpaStore"
            expression:
              header:
                expression: messageId
            steps:
              - to:
                  uri: mock:result
```

#### Using the JPA-Based Idempotent Repository with Spring Boot

With Spring Boot, use the `EntityManagerFactory` that Spring Boot creates, instead of a `persistence.xml` file. Spring Boot looks for entities in the package of the application class (and below) only, so add the package of the `MessageProcessed` entity with `@EntityScan`. `@EntityScan` replaces the default package, so list the package of your own entities too:

```java
import org.springframework.boot.persistence.autoconfigure.EntityScan;

@SpringBootApplication
@EntityScan(basePackages = { "com.example", "org.apache.camel.processor.idempotent.jpa" })
public class MyApplication {

    @Bean
    public JpaMessageIdRepository jpaStore(EntityManagerFactory entityManagerFactory) {
        return new JpaMessageIdRepository(entityManagerFactory, "myProcessorName");
    }
}
```

Create the table of the `MessageProcessed` entity in the database, or let Hibernate create it (`spring.jpa.hibernate.ddl-auto=update`).

## Important Development Notes

If you run the [tests of this component](https://github.com/apache/camel/tree/main/components/camel-jpa/src/test) directly inside your IDE, and not through Maven, then you could see exceptions like these:

```
org.springframework.transaction.CannotCreateTransactionException: Could not open JPA EntityManager for transaction; nested exception is
<openjpa-2.2.1-r422266:1396819 nonfatal user error> org.apache.openjpa.persistence.ArgumentException: This configuration disallows runtime optimization,
but the following listed types were not enhanced at build time or at class load time with a javaagent: "org.apache.camel.examples.SendEmail".
    at org.springframework.orm.jpa.JpaTransactionManager.doBegin(JpaTransactionManager.java:427)
    at org.springframework.transaction.support.AbstractPlatformTransactionManager.getTransaction(AbstractPlatformTransactionManager.java:371)
    at org.springframework.transaction.support.TransactionTemplate.execute(TransactionTemplate.java:127)
    at org.apache.camel.processor.jpa.JpaRouteTest.cleanupRepository(JpaRouteTest.java:96)
    at org.apache.camel.processor.jpa.JpaRouteTest.createCamelContext(JpaRouteTest.java:67)
    at org.apache.camel.test.junit6.CamelTestSupport.doSetUp(CamelTestSupport.java:238)
    at org.apache.camel.test.junit6.CamelTestSupport.setUp(CamelTestSupport.java:208)
```

The problem here is that the source has been compiled or recompiled through your IDE and not through Maven, which would [enhance the byte-code at build time](https://github.com/apache/camel/blob/main/components/camel-jpa/pom.xml). To overcome this, you need to enable [dynamic byte-code enhancement of OpenJPA](http://openjpa.apache.org/entity-enhancement.html#dynamic-enhancement). For example, assuming the current OpenJPA version being used in Camel is 4.1.1, to run the tests inside your IDE, you would need to pass the following argument to the JVM:

```
-javaagent:<path_to_your_local_m2_cache>/org/apache/openjpa/openjpa/4.1.1/openjpa-4.1.1.jar
```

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