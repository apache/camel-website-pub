# PostgreSQL Event

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send and receive small messages with PostgreSQL, without a message broker. It uses the commands [NOTIFY and LISTEN](https://www.postgresql.org/docs/current/sql-notify.html).

-   **Category**: Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/pgevent.md), [Quarkus](../../camel-quarkus/next/reference/extensions/pgevent.md) (JVM and native)
-   **Secrets**: [`pass`](#_endpoint_query_option_pass), [`user`](#_endpoint_query_option_user)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-pgevent</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-pgevent-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-pgevent</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-pgevent` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

The first route sends a message to the channel `orders`, and the second one gets it:

**Java**

```java
from("platform-http:/order/{id}")
    .setBody(simple("${header.id}"))
    .to("pgevent:localhost:5432/postgres/orders?user={{pg.user}}"
        + "&pass={{pg.password}}");

from("pgevent:localhost:5432/postgres/orders?user={{pg.user}}"
    + "&pass={{pg.password}}")
    .log("New order: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/order/{id}"/>
    <setBody>
      <simple>${header.id}</simple>
    </setBody>
    <to uri="pgevent:localhost:5432/postgres/orders?user={{pg.user}}&amp;
             pass={{pg.password}}"/>
  </route>
  <route>
    <from uri="pgevent:localhost:5432/postgres/orders?user={{pg.user}}&amp;
               pass={{pg.password}}"/>
    <log message="New order: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/order/{id}
      steps:
        - setBody:
            expression:
              simple:
                expression: "${header.id}"
        - to:
            uri: pgevent:localhost:5432/postgres/orders
            parameters:
              user: "{{pg.user}}"
              pass: "{{pg.password}}"

- route:
    from:
      uri: pgevent:localhost:5432/postgres/orders
      parameters:
        user: "{{pg.user}}"
        pass: "{{pg.password}}"
      steps:
        - log:
            message: "New order: ${body}"
```

```properties
pg.user = test
pg.password = test
```

```bash
camel infra run postgres --background
curl http://localhost:8080/order/4711
```

-   `postgres` is the database, and `orders` is the channel. You do not have to create the channel
    
-   Every application that listens gets the message. Small and large letters in the name of the channel are different
    

## Hear About Changes of a Table

The database itself can send the message, whoever changes the table:

```sql
CREATE FUNCTION order_changed() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  PERFORM pg_notify('orders', NEW.id::text);
  RETURN NEW;
END $$;

CREATE TRIGGER order_changed AFTER INSERT OR UPDATE ON orders
  FOR EACH ROW EXECUTE FUNCTION order_changed();
```

The route gets the id after the commit, and can then read the row with [SQL](sql-component.md).

## What It Cannot Do

> **Caution**
> PostgreSQL does not keep the messages. What comes while your application is not connected is lost.

-   So use it as a sign that there is something to do, and look into the table at the start too
    
-   To get every change, also later, use [PostgreSQL Replication Slot](pg-replication-slot-component.md) or [Debezium](debezium-postgres-component.md)
    
-   A message can have up to 8,000 bytes. Send an id, and not the whole order
    
-   When the connection is lost, Camel connects again by itself, after one second and then every 5 seconds (`reconnectDelay`)
    
-   When your route fails, the message does not come again
    

## With a DataSource

With `datasource`, the address is only `pgevent:///postgres/orders?datasource=#eventDb`. It must be one of the driver `pgjdbc-ng`, which comes with this component:

```properties
camel.beans.eventDb = #class:com.impossibl.postgres.jdbc.PGDataSource
camel.beans.eventDb.serverName = localhost
camel.beans.eventDb.databaseName = postgres
camel.beans.eventDb.user = test
camel.beans.eventDb.password = test
```

The usual driver of PostgreSQL does not work here. The route then does not start, with `Cannot obtain PGConnection`. This is also so for the `DataSource` that Spring Boot or Quarkus makes for `jdbc:postgresql`.

## The exact rules

The rest of the page is for looking up.

## Address and Threads

-   Without a host, it is `localhost`, and without a port, 5432. So `pgevent:postgres/orders` is the same as in the example
    
-   For `from`, the name of the channel can only have letters, digits and underscores, and does not begin with a digit
    
-   One thread handles the messages, so they stay in order. `workerPoolCoreSize` sets more
    

## URI format

```
pgevent:host:port/database/channel[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (15) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The PostgreSQL Event endpoint is configured using URI syntax:

```
pgevent:host:port/database/channel
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | The host name or IP address of the PostgreSQL server. Not used when datasource is set. | localhost | String |
| **port** (common) | The TCP port of the PostgreSQL server. Not used when datasource is set. | 5432 | Integer |
| **database** (common) | **Required** The name of the database to connect to. Not used when datasource is set. |  | String |
| **channel** (common) | **Required** The name of the channel that the consumer listens on (LISTEN) and that the producer sends the notifications to (pg\_notify). The name is case-sensitive: the consumer and the producer both use it as it is given (a NOTIFY with an unquoted name from another client is folded to lower case by PostgreSQL). The consumer accepts only letters, digits and underscores, not starting with a digit. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **reconnectDelay** (consumer (advanced)) | The interval in milliseconds between the attempts of the consumer to connect again after the driver reports that the connection to the database is lost. The first attempt is made after one second, and the attempts go on until one succeeds or the consumer stops. Notifications sent while the consumer is not connected are lost. A failure to connect when the consumer starts is not retried. | 5000 | int |
| **workerPool** (consumer (advanced)) | A custom thread pool to process the received notifications, instead of the pool that the consumer creates. Camel does not shut it down when the consumer stops. |  | ExecutorService |
| **workerPoolCoreSize** (consumer (advanced)) | The number of core threads of the worker pool that the consumer creates to process the received notifications. Not used when workerPool is set. | 1 | int |
| **workerPoolMaxSize** (consumer (advanced)) | The maximum number of threads of the worker pool that the consumer creates. Threads above the core size are only added when the task queue of the pool (1000 tasks with the default thread pool profile) is full. Not used when workerPool is set. | 10 | int |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **datasource** (advanced) | The DataSource to get the database connection from, instead of connecting to host, port and database with user and pass. It must hand out connections of the pgjdbc-ng driver (com.impossibl.postgres.api.jdbc.PGConnection, or a wrapper of one); connections of the PostgreSQL JDBC driver (org.postgresql) are not supported. The consumer and the producer each keep one connection while they run. |  | DataSource |
| **pass** (security) | The password of the user. Not used when datasource is set. |  | String |
| **user** (security) | The user name to log in to PostgreSQL with. Not used when datasource is set. | postgres | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.pgevent.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The PostgreSQL Event component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **channel** (consumer) Constant: [`HEADER_CHANNEL`](https://javadoc.io/doc/org.apache.camel/camel-pgevent/latest/org/apache/camel/component/pgevent/PgEventConstants.html#HEADER_CHANNEL) | The name of the channel that the notification was received on, as PostgreSQL reports it. |  | String |

## Message Body

The message body at each side of the PostgreSQL Event component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` (`java.lang.String`) | The payload of the notification as a String, empty when it was sent without one; the channel is in the channel header. |
| **Producer input** | `any` | The payload of the notification, converted to a String: text, or bytes, a stream or a file of it; a Map or a POJO is sent as its toString(), so marshal it first. PostgreSQL takes a payload of less than 8000 bytes, and no body sends an empty payload. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).