# JPA - Transactions and Databases

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to JPA Component](../jpa-component.md)

How to store all or nothing, how to use several databases, and what to do when nothing is written.

## Store All or Nothing

Each `to("jpa:...")` has its own transaction. When the second one fails, the first row is in the database already. To store both or none, put `transacted` in front:

**Java**

```java
from("direct:order")
    .transacted()
    .to("jpa:com.example.Ticket")
    .to("bean:helpDesk?method=audit")
    .to("jpa:com.example.Audit");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <transacted/>
  <to uri="jpa:com.example.Ticket"/>
  <to uri="bean:helpDesk?method=audit"/>
  <to uri="jpa:com.example.Audit"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - transacted: {}
        - to:
            uri: jpa:com.example.Ticket
        - to:
            uri: bean:helpDesk
            parameters:
              method: audit
        - to:
            uri: jpa:com.example.Audit
```

This needs a transaction manager. Spring Boot has one. With Camel Main, add it to your Java class:

```java
@BindToRegistry
public PlatformTransactionManager transactionManager(
        EntityManagerFactory entityManagerFactory) {
    return new JpaTransactionManager(entityManagerFactory);
}
```

An error that you handle does not roll back. See [Transactional Client](../eips/transactional-client.md).

## Several Databases

Camel uses the `EntityManagerFactory` by itself only when there is exactly one. With two, make a component for each in your Java class:

```java
@BindToRegistry
public JpaComponent shop(
        @BeanInject("shopFactory") EntityManagerFactory factory) {
    var jpa = new JpaComponent();
    jpa.setEntityManagerFactory(factory);
    return jpa;
}

@BindToRegistry
public JpaComponent audit(
        @BeanInject("auditFactory") EntityManagerFactory factory) {
    var jpa = new JpaComponent();
    jpa.setEntityManagerFactory(factory);
    return jpa;
}
```

The methods `shopFactory` and `auditFactory` are as in [Set Up the Database](../jpa-component.md#_set_up_the_database). As there are two databases, write the name in front of their parameter too, such as `@BeanInject("shopDb") DataSource shopDb`.

Then use its name instead of `jpa`:

**Java**

```java
from("shop:com.example.Ticket?namedQuery=newTickets")
    .to("bean:helpDesk?method=audit")
    .to("audit:com.example.Audit");
```

**XML**

```xml
<route>
  <from uri="shop:com.example.Ticket?namedQuery=newTickets"/>
  <to uri="bean:helpDesk?method=audit"/>
  <to uri="audit:com.example.Audit"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: shop:com.example.Ticket
      parameters:
        namedQuery: newTickets
      steps:
        - to:
            uri: bean:helpDesk
            parameters:
              method: audit
        - to:
            uri: audit:com.example.Audit
```

## Which Transaction Manager Camel Uses

Camel takes the first one of these that it finds:

1.  The option `transactionStrategy` of the component or the endpoint.
    
2.  The only `TransactionStrategy` in the registry. Quarkus has one. When there are several, Camel uses none of them, and logs a warning.
    
3.  The only `PlatformTransactionManager` or `TransactionTemplate` of Spring in the registry.
    
4.  A new `JpaTransactionManager` for the `EntityManagerFactory`.
    

So a transaction manager that belongs to something else, such as JMS, can be used by mistake. Then set the option.

## Nothing Is Written, or TransactionRequiredException

The error `TransactionRequiredException: No active transaction` says that JPA is not in the transaction of Camel. With `flushOnSend=false`, you may get no error, and **nothing is written**. OpenJPA says `This broker is not configured to use managed transactions`.

Mostly, the `EntityManagerFactory` was made with `Persistence.createEntityManagerFactory`, and not by Spring. Do one of these:

-   **Let Spring make it**, with Spring Boot, or as in [Set Up the Database](../jpa-component.md#_set_up_the_database). This is the best way.
    
-   **Set both** `sharedEntityManager=true` and `joinTransaction=false`. This needs a `JpaTransactionManager` for the same `EntityManagerFactory`. With only one of the two options, it does not work.
    

When the registry has a transaction manager for something else, make one for JPA:

_Java-only: a transaction strategy that does not use the transaction manager from the Registry_

```java
jpa.setTransactionStrategy(
    new DefaultTransactionStrategy(null, entityManagerFactory));
```

## OpenJPA: Classes Were Not Enhanced

OpenJPA must change the classes of your entities (_enhance_ them). Otherwise, you get errors such as `were not enhanced at build time or at class load time with a javaagent`. Hibernate does not need this.

Let Maven do it in the build:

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

See [Entity Enhancement with Maven](https://openjpa.apache.org/enhancement-with-maven.html) for all options.

Your IDE compiles the classes without Maven, so you get the error there. Then start the application with the option `-javaagent:<path>/openjpa-4.1.1.jar` of Java.