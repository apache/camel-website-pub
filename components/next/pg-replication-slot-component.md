# PostgreSQL Replication Slot

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get every change of the tables in a PostgreSQL database: each new, changed and deleted row. PostgreSQL remembers how far you have read, so you also get what has changed while your application was stopped.

[Debezium](debezium-postgres-component.md) does the same with more comfort: it gives the values as a structure, and can begin with the rows that are there already. This component is small, and gives the text of PostgreSQL.

-   **Category**: Database
-   **Use it as**: Consumer only (`from`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/pg-replication-slot.md), [Quarkus](../../camel-quarkus/next/reference/extensions/pg-replication-slot.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`sslPassword`](#_endpoint_query_option_sslPassword)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-pg-replication-slot</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-pg-replication-slot-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-pg-replication-slot</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-pg-replication-slot` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

**Java**

```java
from("pg-replication-slot:localhost:5432/postgres/shop_slot:test_decoding"
    + "?user={{pg.user}}&password={{pg.password}}&greedy=true"
    + "&slotOptions.skip-empty-xacts=true"
    + "&slotOptions.include-xids=false")
    .filter(simple("${body} startsWith 'table'"))
        .log("${body}")
    .end();
```

**XML**

```xml
<route>
  <from uri="pg-replication-slot:localhost:5432/postgres/shop_slot:test_decoding?user={{pg.user}}&amp;
             password={{pg.password}}&amp;greedy=true&amp;
             slotOptions.skip-empty-xacts=true&amp;
             slotOptions.include-xids=false"/>
  <filter>
    <simple>${body} startsWith 'table'</simple>
    <log message="${body}"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: pg-replication-slot:localhost:5432/postgres/shop_slot:test_decoding
      parameters:
        user: "{{pg.user}}"
        password: "{{pg.password}}"
        greedy: true
        slotOptions.skip-empty-xacts: true
        slotOptions.include-xids: false
      steps:
        - filter:
            expression:
              simple:
                expression: "${body} startsWith 'table'"
            steps:
              - log:
                  message: "${body}"
```

PostgreSQL must run with `wal_level=logical`. This is a setting of the server, and needs a restart. To try it on your machine:

```bash
docker run -d --name shop-db -p 5432:5432 -e POSTGRES_PASSWORD=secret postgres:18 -c wal_level=logical
docker exec shop-db psql -U postgres -c "CREATE TABLE tasks (id SERIAL PRIMARY KEY, name TEXT)"
```

```properties
pg.user = postgres
pg.password = secret
```

Start the route, and then add a row:

```bash
docker exec shop-db psql -U postgres -c "INSERT INTO tasks (name) VALUES ('wash')"
```

It writes:

```text
table public.tasks: INSERT: id[integer]:1 name[text]:'wash'
```

-   `shop_slot` is the name of the slot, where PostgreSQL remembers the position. Camel makes it at the first start
    
-   `test_decoding` is the plugin that makes the text. It comes with PostgreSQL. Others are `pgoutput` (a binary format) and `wal2json` (JSON, which you have to install)
    
-   Each transaction also gives a message `BEGIN` and a message `COMMIT`, so the example has a filter
    
-   Options of the plugin begin with `slotOptions.`
    
-   The user needs the right `REPLICATION`
    

## Set greedy=true

Without `greedy`, Camel reads one change, and then waits 500 milliseconds. So you get only two changes each second. With `greedy=true`, it waits only when there is nothing more to read.

## A Slot Can Fill the Disk

> **Caution**
> PostgreSQL keeps all changes that you have not read, also when your application no longer runs. In the end, the disk is full. When you no longer need a slot, remove it. Camel never does this.

```sql
SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn))
  FROM pg_replication_slots;
SELECT pg_drop_replication_slot('shop_slot');
```

## The Same Change Twice

The changes come in their order, but after an error or a restart, one can come again. So write in a way that is right also the second time, such as with an `UPSERT` in place of an `INSERT`.

The header `CamelPgReplicationSlotLsn` has the position in the log of PostgreSQL. Several messages can have the same one, so it is not good as an id.

When the connection is lost, Camel connects again with the next poll.

## TLS

By default, the connection uses TLS when the server can do it, but nobody checks who the server is. In production, check it:

**Java**

```java
from("pg-replication-slot:db.example.com:5432/postgres/shop_slot:test_decoding"
    + "?user={{pg.user}}&password={{pg.password}}&greedy=true"
    + "&sslMode=verify-full&sslRootCert=/etc/certs/root.crt")
    .to("direct:change");
```

**XML**

```xml
<route>
  <from uri="pg-replication-slot:db.example.com:5432/postgres/shop_slot:test_decoding?user={{pg.user}}&amp;
             password={{pg.password}}&amp;greedy=true&amp;
             sslMode=verify-full&amp;sslRootCert=/etc/certs/root.crt"/>
  <to uri="direct:change"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: pg-replication-slot:db.example.com:5432/postgres/shop_slot:test_decoding
      parameters:
        user: "{{pg.user}}"
        password: "{{pg.password}}"
        greedy: true
        sslMode: verify-full
        sslRootCert: /etc/certs/root.crt
      steps:
        - to:
            uri: direct:change
```

-   `verify-full` checks the certificate and the name of the server. `verify-ca` checks only the certificate
    
-   When the server wants a certificate from you, set `sslCert` and `sslKey`, and `sslPassword` when the key has a password
    
-   The key is a PKCS-8 file (`.pk8` in DER format, or `.pem`), or a PKCS-12 file (`.p12` or `.pfx`) that has both the key and the certificate
    

## URI format

```
pg-replication-slot:host:port/database/slot:outputPlugin[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (35) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The PostgreSQL Replication Slot endpoint is configured using URI syntax:

```
pg-replication-slot:host:port/database/slot:outputPlugin
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **slot** (common) | **Required** The name of the logical replication slot to read the changes from. PostgreSQL accepts only lower case letters, digits and underscores in a slot name. |  | String |
| **host** (common) | The host name or IP address of the PostgreSQL server. In the endpoint URI an IPv6 address is in brackets, for example \[::1\]. | localhost | String |
| **port** (common) | The port of the PostgreSQL server. | 5432 | Integer |
| **database** (common) | **Required** The name of the database to connect to. A logical replication slot belongs to one database and decodes only the changes of that database. |  | String |
| **outputPlugin** (common) | **Required** The name of the logical decoding output plugin, for example test\_decoding, wal2json or pgoutput, which sets the format of the messages. The consumer uses it only when it creates the slot (see autoCreateSlot): an existing slot keeps the plugin that it was created with. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **password** (common) | The password of the database user. |  | String |
| **user** (common) | The name of the database user. The user needs the REPLICATION attribute, or must be a superuser. | postgres | String |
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
| **autoCreateSlot** (advanced) | Whether the consumer creates a logical replication slot with the outputPlugin when it connects and no slot of this name exists. If false, the slot must exist, otherwise each poll fails. The consumer never drops the slot, so PostgreSQL keeps the WAL that the slot has not confirmed, also while the route is stopped. | true | Boolean |
| **slotOptions** (advanced) | The options that the consumer passes to the output plugin when it starts reading from the slot, for example slotOptions.include-xids=false for test\_decoding, or slotOptions.proto\_version=1 and slotOptions.publication\_names=mypub for pgoutput. The plugin defines which options exist. This is a multi-value option with prefix: slotOptions. |  | Map |
| **statusInterval** (advanced) | The number of seconds between the status updates that the consumer sends to the PostgreSQL server, which report the position that it has received and flushed. While a message is routed, the consumer also sends a status update at this interval, so that the server does not close the connection when routing takes longer than wal\_sender\_timeout. Use 0 to turn the status updates off, also during routing; the server then closes the connection when no status update arrives within wal\_sender\_timeout. | 10 | Integer |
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
| **sslCert** (security) | The file of the client certificate (PEM) for a server that checks client certificates. When not set, the PostgreSQL JDBC driver reads postgresql.crt in the .postgresql folder of the home directory of the user, if it exists. |  | String |
| **sslKey** (security) | The file of the private key of the client certificate. The PostgreSQL JDBC driver accepts PKCS-8 in DER format, PKCS-8 in PEM format (a .pem file, or a file that starts with -----BEGIN PRIVATE KEY-----), or a PKCS-12 file (.p12 or .pfx) that holds the certificate and the key. When not set, the driver reads postgresql.pk8 in the .postgresql folder of the home directory of the user, if it exists. |  | String |
| **sslMode** (security) | 

The SSL mode of the connection to the PostgreSQL server: disable, allow, prefer, require, verify-ca or verify-full. When not set, the default of the PostgreSQL JDBC driver applies, which is prefer: TLS when the server offers it, without checking the server certificate, and a plain connection otherwise. Use verify-full to require TLS and check both the certificate and the host name of the server.

Enum values:

-   disable
    
-   allow
    
-   prefer
    
-   require
    
-   verify-ca
    
-   verify-full
    





 |  | String |
| **sslPassword** (security) | The password of the private key in sslKey. |  | String |
| **sslRootCert** (security) | The file of the root certificates (PEM) that the server certificate is checked against with sslMode verify-ca or verify-full. When not set, the PostgreSQL JDBC driver reads root.crt in the .postgresql folder of the home directory of the user. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.pg-replication-slot.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The PostgreSQL Replication Slot component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelPgReplicationSlotLsn** (consumer) Constant: [`LSN`](https://javadoc.io/doc/org.apache.camel/camel-pg-replication-slot/latest/org/apache/camel/component/pg/replication/slot/PgReplicationSlotConstants.html#LSN) | The log sequence number (LSN) of the message, in the text form of PostgreSQL such as 0/16B3748. Several messages can have the same LSN, for example the BEGIN and the first change of a transaction. |  | String |

## Message Body

The message body at each side of the PostgreSQL Replication Slot component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` (`byte[]`) | One message of the output plugin of the slot, as bytes: text for test\_decoding, JSON for wal2json, the binary protocol for pgoutput; convert it to a String for the text plugins. The LSN of the message is in the CamelPgReplicationSlotLsn header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).