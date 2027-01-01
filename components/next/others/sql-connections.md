# SQL - Connections

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to SQL Component](../sql-component.md)

Connection pools, a database that does not answer, another database for each message, and passwords that change.

## A Connection Pool

A new connection takes time. A pool keeps some open, and your routes share them. Spring Boot and Quarkus have a pool by default. For Camel Main, add the library `com.zaxxer:HikariCP`, and this bean:

```properties
camel.beans.shopDb=#class:com.zaxxer.hikari.HikariDataSource
camel.beans.shopDb.jdbcUrl=jdbc:postgresql://localhost:5432/postgres
camel.beans.shopDb.username=test
camel.beans.shopDb.password=test
camel.beans.shopDb.maximumPoolSize=10
```

The pool must have a connection for each message that uses the database at the same time. `camel get datasource` shows how many are in use.

## When the Database Does Not Answer

> **Warning**
> By default, most JDBC drivers wait for ever. When the network between your application and the database is lost, a route can hang without an error, and the health check stays `UP`.

Set a timeout in the address of the database, such as `jdbc:postgresql://db:5432/orders?socketTimeout=30`. It must be longer than your slowest statement. After the timeout, the step fails, and the error handler can try again. A consumer tries again at its next poll.

  
| Driver | Property | Unit |
| --- | --- | --- |
| PostgreSQL (pgjdbc) | `socketTimeout` | seconds |
| MySQL Connector/J | `socketTimeout` | milliseconds |
| MariaDB Connector/J | `socketTimeout` | milliseconds |
| Microsoft SQL Server (mssql-jdbc) | `socketTimeout` | milliseconds |
| Oracle (thin driver) | `oracle.jdbc.ReadTimeout` | milliseconds |

You can also set it in the pool:

 
| Pool | Property |
| --- | --- |
| Spring Boot with HikariCP | `spring.datasource.hikari.data-source-properties.socketTimeout=30` |
| Quarkus 3.36 or later | `quarkus.datasource.jdbc.read-timeout=30S`, for all databases |
| Older Quarkus | `quarkus.datasource.jdbc.additional-jdbc-properties.socketTimeout=30`, here for PostgreSQL |

To see in the health check that a poll hangs, set `healthCheckMaxPollDuration=10m` on the consumer. See [Detecting a poll that hangs](../../../manual/health-check.md#_detecting_a_poll_that_hangs).

### Broken Connections

After such an error, the connection is broken, and the pool must not use it again:

 
| Pool | What it does |
| --- | --- |
| HikariCP | Tests a connection that was not used for more than 500 ms, and drops it after a connection error. You need to do nothing |
| Agroal on Quarkus | Tests the connections every 2 minutes, and drops them after a connection error. It waits 5 seconds for a free one |
| Agroal without Quarkus | Nothing. A broken connection is used again, and it waits for ever for a free one. Set it up as below |
| `SingleConnectionDataSource` of Spring | It never makes a new connection. Use it only for tests |

_Java-only: an Agroal pool that drops broken PostgreSQL connections_

```java
AgroalDataSource ds = AgroalDataSource.from(new AgroalDataSourceConfigurationSupplier()
        .connectionPoolConfiguration(pool -> pool
                .maxSize(10)
                .acquisitionTimeout(Duration.ofSeconds(5))
                .connectionValidator(ConnectionValidator.defaultValidatorWithTimeout(5))
                .validationTimeout(Duration.ofMinutes(1)) // interval of the background validation
                .exceptionSorter(new PostgreSQLExceptionSorter())
                .connectionFactoryConfiguration(cf -> cf
                        .jdbcUrl("jdbc:postgresql://db:5432/orders")
                        .jdbcProperty("socketTimeout", "30")
                        .principal(new NamePrincipal("app"))
                        .credential(new SimplePassword("secret")))));
```

### The Database Is Down When You Start

With `new HikariDataSource(config)`, the application does not start when the database is down. Set `initializationFailTimeout` to `-1`, or use the constructor without arguments and the setters, as Spring Boot and `camel.beans` do. Then the pool connects when it is needed, and a consumer polls again until the database is there.

## Another Database for Each Message

The option `dataSource=#shopDb` chooses the database for an endpoint. To choose it for each message, put the `DataSource` in the header `CamelSqlDataSource`:

_Java-only: the header has the `DataSource` as an object_

```java
from("direct:report")
    .process(e -> {
        String name = e.getMessage().getHeader("country", String.class).equals("dk") ? "danishDb" : "otherDb";
        DataSource db = e.getContext().getRegistry().lookupByNameAndType(name, DataSource.class);
        e.getMessage().setHeader("CamelSqlDataSource", db);
    })
    .to("sql:SELECT count(*) FROM orders?outputType=SelectOne")
    .removeHeader("CamelSqlDataSource");
```

Remove the header afterwards. Otherwise the next SQL step uses it too.

## When the Password Changes

When a [vault](../../../manual/vaults.md) has a new password, Camel can reload. The SQL component then closes the connections of its pools, and of the pools that its endpoints use. The pools open new ones.

> **Warning**
> Camel does not give the new password to the pool. With a fixed password in the configuration, such as `spring.datasource.password`, the pool uses the old one again. You need a pool that asks for the password itself, such as with a `HikariCredentialsProvider` (HikariCP 7.0 or later) or the secrets plugin of the AWS JDBC driver.

-   **It works with** HikariCP and Agroal. Other pools replace their connections when they expire.
    
-   **Every reload closes the connections**, also one with `camel cmd reload` or JMX. This also affects other parts of your application that use the same pool.
    
-   **With a placeholder in a `camel.component.sql` option**, a reload makes a new component. Then only the `dataSource` of the component is done, and not the ones of the endpoints.
    
-   **In native mode**, register these methods for reflection: `HikariDataSource.getHikariPoolMXBean()`, `HikariPoolMXBean.softEvictConnections()` and `AgroalDataSource.flush(FlushMode)`.
    

[SQL Stored](../sql-stored-component.md) does the same.

## Secrets from a Table

A placeholder such as `{{sql:dbPassword}}` reads its value from a table. Set it up with the options `camel.vault.sql.*`, see [Vaults](../../../manual/vaults.md). Camel does not notice when a value in this table changes.