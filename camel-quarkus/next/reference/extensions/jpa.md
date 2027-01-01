# JPA

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since1.0.0 Native since1.0.0

Store and retrieve Java objects from databases using Java Persistence API (JPA).

## What’s inside

-   [JPA component](../../../../components/next/jpa-component.md), URI syntax: `jpa:entityType`
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-jpa)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jpa</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Additional Camel Quarkus configuration

The extension leverages [Quarkus Hibernate ORM](https://quarkus.io/guides/hibernate-orm) to provide the JPA implementation via Hibernate.

Refer to the [Quarkus Hibernate ORM](https://quarkus.io/guides/hibernate-orm) documentation to see how to configure Hibernate and your datasource.

Also, it leverages [Quarkus TX API](https://quarkus.io/guides/transaction#programmatic-approach) to provide `TransactionStrategy` implementation.

When a single persistence unit is used, the Camel Quarkus JPA extension will automatically configure the JPA component with a `EntityManagerFactory` and `TransactionStrategy`.

### Configuring JpaMessageIdRepository

Use the `EntityManagerFactory` from the CDI container to configure the `JpaMessageIdRepository`:

```java
@Inject
EntityManagerFactory entityManagerFactory;

from("direct:idempotent")
    .idempotentConsumer(
        header("messageId"),
        new JpaMessageIdRepository(entityManagerFactory, "idempotentProcessor"));
```

When no `TransactionStrategy` is passed, `QuarkusTransactionStrategy`, based on the Quarkus TX API, is used. `JpaKeyValueRepository` falls back to the same default.

> **Note**
> Until Camel 4.25, `JpaKeyValueRepository` stores values with Java serialization. In native mode, the classes of the stored values must be registered for serialization, e.g. `@RegisterForReflection(targets = { String.class }, serialization = true)`. See [#9678](https://github.com/apache/camel-quarkus/issues/9678) for details.

> **Note**
> Since it excludes the `spring-orm` dependency, some options such as `sharedEntityManager`, `transactionManager` are not supported.