# JPA - Idempotent Repository

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to JPA Component](../jpa-component.md)

How to leave out messages that came already, with a table in your database.

## Use It

The [Idempotent Consumer](../eips/idempotentConsumer-eip.md) remembers the id of each message, and leaves out messages with the same id. With this repository, the ids are in your database. So it works for several instances, and after a restart:

**Java**

```java
from("file:orders")
    .idempotentConsumer(header("CamelFileName"))
        .idempotentRepository("orderIds")
        .to("bean:helpDesk?method=assign")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:orders"/>
  <idempotentConsumer idempotentRepository="orderIds">
    <header>CamelFileName</header>
    <to uri="bean:helpDesk?method=assign"/>
  </idempotentConsumer>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:orders
      steps:
        - idempotentConsumer:
            idempotentRepository: orderIds
            expression:
              header:
                expression: CamelFileName
            steps:
              - to:
                  uri: bean:helpDesk
                  parameters:
                    method: assign
```

Make the repository in Java. The name (`orders`) says to which route the ids belong, so several routes can use the same table:

```java
@BindToRegistry
public IdempotentRepository orderIds(
        EntityManagerFactory entityManagerFactory) {
    return new JpaMessageIdRepository(entityManagerFactory, "orders");
}
```

JPA must also know the entity of the repository, `MessageProcessed`. So add it to your `EntityManagerFactory`, see [Set Up the Database](../jpa-component.md#_set_up_the_database):

```java
factory.setManagedTypes(PersistenceManagedTypes.of(
    "com.example.Ticket",
    "org.apache.camel.processor.idempotent.jpa.MessageProcessed"));
```

The ids stay in the table for ever. Delete the old ones regularly, such as with a job in your database. The column `createdAt` has the time.

## With Spring Boot

Spring Boot only finds the entities in the package of your application, and below it. So name the package of the repository, and also your own one:

```java
import org.springframework.boot.persistence.autoconfigure.EntityScan;

@SpringBootApplication
@EntityScan(basePackages = { "com.example", "org.apache.camel.processor.idempotent.jpa" })
public class MyApplication {

    @Bean
    public IdempotentRepository orderIds(
            EntityManagerFactory entityManagerFactory) {
        return new JpaMessageIdRepository(entityManagerFactory, "orders");
    }
}
```

Create the table of the `MessageProcessed` entity in the database, or let Hibernate create it (`spring.jpa.hibernate.ddl-auto=update`).