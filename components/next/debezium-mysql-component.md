# Debezium MySQL Connector

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Debezium MySQL component is wrapper around [Debezium](https://debezium.io/) using [Debezium Engine](https://debezium.io/documentation/reference/1.9/development/engine.html), which enables Change Data Capture from MySQL database using Debezium without the need for Kafka or Kafka Connect.

> **Note**
> **Note on handling failures:** per [Debezium Embedded Engine](https://debezium.io/documentation/reference/1.9/development/engine.html#_handling_failures) documentation, the engines are actively recording source offsets and periodically flush these offsets to a persistent storage. Therefore, when the application is restarted or crashed, the engine will resume from the last recorded offset. This means that, at normal operation, your downstream routes will receive each event exactly once. However, in case of an application crash (not having a graceful shutdown), the application will resume from the last recorded offset, which may result in receiving duplicate events immediately after the restart. Therefore, your downstream routes should be tolerant enough of such a case and deduplicate events if needed.
>
> Before the engine starts polling, the consumer health check reports the configured initial state (`DOWN` by default). It reports `UP` once the connector tasks have started and the engine enters its polling phase, even if no change events have arrived. This does not indicate that an initial snapshot has completed.
>
> The consumer starts when the engine has started the connector tasks, which is before an initial snapshot is done, so a long snapshot does not delay the start. If the engine fails while it starts, for example because the connector cannot reach the database, the database is not set up for change data capture, or the offset store cannot be read, the consumer fails to start, and so does the route, with the error of Debezium as the cause. Debezium gives each task `internal.task.management.timeout.ms` (40 seconds by default, set with `additionalProperties.internal.task.management.timeout.ms`) to start, and the start waits that long for each task and once more for the connector; if the engine has not reported back by then, the route starts anyway, with a `WARN` in the log.
>
> If the embedded engine stops with an error later, it is not restarted by default: the route stays started but receives no further events. The failure is reported to the consumer exception handler (with `bridgeErrorHandler=true`, to the error handler of the route) and turns the route health check `DOWN`, so it can be picked up by a readiness probe.
>
> Set `restartOnFailure=true` to start a new engine `restartDelay` (10 seconds by default) after such a failure. It continues from the stored offsets, so events since the last saved offset are received again. It is tried again after each failure until it runs, or the route is stopped. Each failure is reported to the exception handler, and the health check stays `DOWN` until the new engine polls. An error while the route starts still fails the start.

-   **Category**: Database
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/debezium-mysql.md), [Quarkus](../../camel-quarkus/next/reference/extensions/debezium-mysql.md) (JVM and native)
-   **Secrets**: [`databasePassword`](#_endpoint_query_option_databasePassword), [`notificationHttpAuthorization`](#_endpoint_query_option_notificationHttpAuthorization), [`databaseSslKeystorePassword`](#_endpoint_query_option_databaseSslKeystorePassword), [`databaseSslTruststorePassword`](#_endpoint_query_option_databaseSslTruststorePassword)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-debezium-mysql</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-debezium-mysql-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-debezium-mysql</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-debezium-mysql` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
debezium-mysql:name[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (153) | [Component Options](#_generated_component) (152) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

> **Note**
> Due to licensing issues, you will need to add the dependency for `mysql-connector-j` if you are using MySQL connector, add the following to your POM file:
>
> ```xml
> <dependency>
>     <groupId>com.mysql</groupId>
>     <artifactId>mysql-connector-j</artifactId>
>     <version>8.0.15</version>
> </dependency>
> ```
>
> The Camel CLI downloads the driver by itself when a route uses this component, and `camel export` adds it to the exported project.

For more information about configuration: [https://debezium.io/documentation/reference/0.10/operations/embedded.html#engine-properties](https://debezium.io/documentation/reference/0.10/operations/embedded.html#engine-properties) [https://debezium.io/documentation/reference/0.10/connectors/mysql.html#connector-properties](https://debezium.io/documentation/reference/0.10/connectors/mysql.html#connector-properties)

## Usage

### Message body

If the message body is not `null` (in case of tombstones), it contains the state of the row after the event occurred. It is one of two formats:

-   `Struct`
    
-   `Map` (if you use the included Type Converter from `Struct` to `Map`)
    

With the Debezium `ExtractNewRecordState` single message transformation (`additionalProperties.transforms=unwrap` and `additionalProperties.transforms.unwrap.type=io.debezium.transforms.ExtractNewRecordState`), the event is flattened to the row, and the body is that row as a `Struct`. The `CamelDebeziumOperation` header is then set only when the transformation adds the operation, with `additionalProperties.transforms.unwrap.add.fields=op` or `additionalProperties.transforms.unwrap.add.headers=op` (with the default `__` prefix).

See below for more details.

## Where the position is saved

Debezium saves how far the connector got, so that after a restart it goes on from there. With the default `offsetStorage` (`org.apache.kafka.connect.storage.FileOffsetBackingStore`), the position is saved to the file of `offsetStorageFileName`. The file is created when it does not exist, but its folder must exist and be writable: the consumer fails when it starts otherwise, as without it nothing is saved and a restart sends everything again, the snapshot included. A relative name is in the folder the integration runs in, such as `data/offset-file-1.dat`.

With the file schema history (`schemaHistoryInternal=io.debezium.storage.file.history.FileSchemaHistory`), the file of `schemaHistoryInternalFileFilename` is checked as well; Debezium creates its folders when they do not exist.

To save the position in a Kafka topic instead, such as for an integration that has no lasting disk, set `offsetStorage` to `org.apache.kafka.connect.storage.KafkaOffsetBackingStore`, with `offsetStorageTopic`, `offsetStoragePartitions`, `offsetStorageReplicationFactor` and the Kafka brokers as `additionalProperties.bootstrap.servers`. The Kafka clients of the offset store take their other settings from `additionalProperties` too, such as `additionalProperties.security.protocol=SASL_SSL`, `additionalProperties.sasl.mechanism=PLAIN` and `additionalProperties.sasl.jaas.config=…​` for a broker that requires authentication. The options of the [Kafka](kafka-component.md) component (`camel.component.kafka.*`) do not apply to Debezium.

## Examples

### Consuming events

Here is a basic route that you can use to listen to Debezium events from MySQL connector.

**Java**

```java
from("debezium-mysql:dbz-test-1?offsetStorageFileName=data/offset-file-1.dat&databaseHostname=localhost&databaseUser=debezium&databasePassword=dbz&topicPrefix=my-app-connector&schemaHistoryInternalFileFilename=data/history-file-1.dat")
    .log("Event received from Debezium : ${body}")
    .log("    with this identifier ${headers.CamelDebeziumIdentifier}")
    .log("    with these source metadata ${headers.CamelDebeziumSourceMetadata}")
    .log("    the event occurred upon this operation '${headers.CamelDebeziumOperation}'")
    .log("    on this database '${headers.CamelDebeziumSourceMetadata[db]}' and this table '${headers.CamelDebeziumSourceMetadata[table]}'")
    .log("    with the key ${headers.CamelDebeziumKey}")
    .log("    the previous value is ${headers.CamelDebeziumBefore}")
    .log("    the ddl sql text is ${headers.CamelDebeziumDdlSQL}");
```

**XML**

```xml
<route>
  <from uri="debezium-mysql:dbz-test-1?offsetStorageFileName=data/offset-file-1.dat&amp;databaseHostname=localhost&amp;databaseUser=debezium&amp;databasePassword=dbz&amp;topicPrefix=my-app-connector&amp;schemaHistoryInternalFileFilename=data/history-file-1.dat"/>
  <log message="Event received from Debezium : ${body}"/>
  <log message="    with this identifier ${headers.CamelDebeziumIdentifier}"/>
  <log message="    with these source metadata ${headers.CamelDebeziumSourceMetadata}"/>
  <log message="    the event occurred upon this operation '${headers.CamelDebeziumOperation}'"/>
  <log message="    on this database '${headers.CamelDebeziumSourceMetadata[db]}' and this table '${headers.CamelDebeziumSourceMetadata[table]}'"/>
  <log message="    with the key ${headers.CamelDebeziumKey}"/>
  <log message="    the previous value is ${headers.CamelDebeziumBefore}"/>
  <log message="    the ddl sql text is ${headers.CamelDebeziumDdlSQL}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: debezium-mysql:dbz-test-1
      parameters:
        offsetStorageFileName: data/offset-file-1.dat
        databaseHostname: localhost
        databaseUser: debezium
        databasePassword: dbz
        topicPrefix: my-app-connector
        schemaHistoryInternalFileFilename: data/history-file-1.dat
      steps:
        - log:
            message: "Event received from Debezium : ${body}"
        - log:
            message: "    with this identifier ${headers.CamelDebeziumIdentifier}"
        - log:
            message: "    with these source metadata ${headers.CamelDebeziumSourceMetadata}"
        - log:
            message: "    the event occurred upon this operation '${headers.CamelDebeziumOperation}'"
        - log:
            message: "    on this database '${headers.CamelDebeziumSourceMetadata[db]}' and this table '${headers.CamelDebeziumSourceMetadata[table]}'"
        - log:
            message: "    with the key ${headers.CamelDebeziumKey}"
        - log:
            message: "    the previous value is ${headers.CamelDebeziumBefore}"
        - log:
            message: "    the ddl sql text is ${headers.CamelDebeziumDdlSQL}"
```

By default, the component will emit the events in the body and `CamelDebeziumBefore` header as [`Struct`](https://kafka.apache.org/22/javadoc/org/apache/kafka/connect/data/Struct.html) data type, the reasoning behind this, is to perceive the schema information in case is needed. However, the component as well contains a [Type Converter](../../manual/type-converter.md) that converts from default output type of [`Struct`](https://kafka.apache.org/22/javadoc/org/apache/kafka/connect/data/Struct.html) to `Map` in order to leverage Camel’s rich [Data Format](../../manual/data-format.md) types. Many of them work out of box with `Map` data type. To use it, you can either add `Map.class` type when you access the message (e.g., `exchange.getIn().getBody(Map.class)`), or you can convert the body always to `Map` from the route builder by adding `.convertBodyTo(Map.class)` to your Camel Route DSL after `from` statement.

We mentioned above the schema, which can be used in case you need to perform advance data transformation and the schema is needed for that. If you choose not to convert your body to `Map`, you can obtain the schema information as [`Schema`](https://kafka.apache.org/22/javadoc/org/apache/kafka/connect/data/Schema.html) type from `Struct` like this:

_Java-only: accessing the Struct schema from a processor_

```java
from("debezium-mysql:dbz-test")
    .process(exchange -> {
        final Struct bodyValue = exchange.getIn().getBody(Struct.class);
        final Schema schemaValue = bodyValue.schema();

        log.info("Body value is : {}", bodyValue);
        log.info("With Schema : {}", schemaValue);
        log.info("And fields of : {}", schemaValue.fields());
        log.info("Field name has `{}` type", schemaValue.field("name").schema());
    });
```

> **Important**
> This component is a thin wrapper around Debezium Engine as mentioned. Therefore, before using this component in production, you need to understand how Debezium works and how configurations can reflect the expected behavior. This is especially true in regard to [handling failures](https://debezium.io/documentation/reference/1.9/operations/embedded.html#_handling_failures).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Debezium MySQL Connector endpoint is configured using URI syntax:

```
debezium-mysql:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (consumer) | **Required** The name of the connector, which is also the name of the Debezium engine. The offsets are stored by this name: a connector with a new name starts from the beginning again, as set by its snapshot mode. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **additionalProperties** (consumer) | Properties for the Debezium engine and connector that have no option of their own, such as the Kafka brokers of the KafkaOffsetBackingStore or single message transformations, for example additionalProperties.bootstrap.servers=localhost:9092. This is a multi-value option with prefix: additionalProperties. |  | Map |
| **internalKeyConverter** (consumer) | **Deprecated** The converter class that Camel passes to Debezium as internal.key.converter. Debezium does not read this property: it always stores the keys of the offsets as JSON, so this option has no effect. Deprecation note: Debezium 3.x does not read internal.key.converter. Remove this option; there is no replacement. | org.apache.kafka.connect.json.JsonConverter | String |
| **internalValueConverter** (consumer) | **Deprecated** The converter class that Camel passes to Debezium as internal.value.converter. Debezium does not read this property: it always stores the values of the offsets as JSON, so this option has no effect. Deprecation note: Debezium 3.x does not read internal.value.converter. Remove this option; there is no replacement. | org.apache.kafka.connect.json.JsonConverter | String |
| **offsetCommitPolicy** (consumer) | The Java class that decides when the offsets are committed. It must implement io.debezium.engine.spi.OffsetCommitPolicy. The default PeriodicCommitOffsetPolicy commits every offsetFlushIntervalMs, and AlwaysCommitOffsetPolicy commits after each batch of events. | io.debezium.engine.spi.OffsetCommitPolicy$PeriodicCommitOffsetPolicy | String |
| **offsetCommitTimeoutMs** (consumer) | How long to wait for the offsets to be written to the offset store before the commit is cancelled; the offsets are then committed in a later attempt. Camel passes it to Debezium as offset.flush.timeout.ms. The default is 5 seconds. | 5000 | long |
| **offsetFlushIntervalMs** (consumer) | How often the default periodic commit policy commits the offsets. The events processed since the last commit are sent again after a crash. The default is 1 minute. | 60000 | long |
| **offsetStorage** (consumer) | The Java class of the Kafka Connect OffsetBackingStore that stores the offsets (the position of the connector in the database log), so that a restarted consumer continues where it stopped. The default FileOffsetBackingStore writes them to the offsetStorageFileName file, KafkaOffsetBackingStore to the offsetStorageTopic topic, and MemoryOffsetBackingStore keeps them in memory only. | org.apache.kafka.connect.storage.FileOffsetBackingStore | String |
| **offsetStorageFileName** (consumer) | The file that the FileOffsetBackingStore writes the offsets to. Required with the default offsetStorage: creating the endpoint fails when it is not set, or when its folder does not exist or cannot be written. |  | String |
| **offsetStoragePartitions** (consumer) | The number of partitions of the offset topic, when the KafkaOffsetBackingStore creates it. Required when offsetStorage is the KafkaOffsetBackingStore. |  | int |
| **offsetStorageReplicationFactor** (consumer) | The replication factor of the offset topic, when the KafkaOffsetBackingStore creates it. Required when offsetStorage is the KafkaOffsetBackingStore. |  | int |
| **offsetStorageTopic** (consumer) | The Kafka topic that the KafkaOffsetBackingStore writes the offsets to. Required with that offsetStorage, together with offsetStoragePartitions, offsetStorageReplicationFactor and the Kafka brokers as additionalProperties.bootstrap.servers. |  | String |
| **restartDelay** (consumer) | How long to wait before a failed engine is restarted, when restartOnFailure is true. The default is 10 seconds. | 10000 | long |
| **restartOnFailure** (consumer) | Whether to start a new Debezium engine, after restartDelay, when the engine fails after the consumer has started. It continues from the stored offsets, and is tried again until it runs or the consumer is stopped. Each failure is reported to the exception handler, and the health check is DOWN until the new engine polls. When false, the consumer receives no more events after such a failure until the route is restarted. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **bigintUnsignedHandlingMode** (mysql) | Specify how BIGINT UNSIGNED columns should be represented in change events, including: 'precise' uses java.math.BigDecimal to represent values, which are encoded in the change events using a binary representation and Kafka Connect’s 'org.apache.kafka.connect.data.Decimal' type; 'long' (the default) represents values using Java’s 'long', which may not offer the precision but will be far easier to use in consumers. | long | String |
| **binaryHandlingMode** (mysql) | Specify how binary (blob, binary, etc.) columns should be represented in change events, including: 'bytes' represents binary data as byte array (default); 'base64' represents binary data as base64-encoded string; 'base64-url-safe' represents binary data as base64-url-safe-encoded string; 'hex' represents binary data as hex-encoded (base16) string. | bytes | String |
| **binlogBufferSize** (mysql) | The size of a look-ahead buffer used by the binlog reader to decide whether the transaction in progress is going to be committed or rolled back. Use 0 to disable look-ahead buffering. Defaults to 0 (i.e. buffering is disabled. | 0 | int |
| **binlogMetadataBasedSchema** (mysql) | When 'true', the streaming table schema is reconstructed on the fly from the column metadata carried by binlog TABLE\_MAP events instead of from a persisted schema history topic. This is an opt-in mode that requires the source server to run with 'binlog\_row\_metadata=FULL' so that column names, types, charsets, enum/set values and the primary key are present in every TABLE\_MAP event. When enabled, no external schema history topic is created or required. Each captured table must have a primary key available in the binlog metadata or a matching 'message.key.columns' configuration. Defaults to 'false'. | false | boolean |
| **binlogNetReadTimeout** (mysql) | The number of seconds to wait for a read from the binlog connection to complete before the server times out. A value of 0 means use the MySQL server default. May need to be increased in high-latency network environments to prevent EOFException during streaming. | 0 | long |
| **binlogNetWriteTimeout** (mysql) | The number of seconds to wait for a write to the binlog connection to complete before the server times out. A value of 0 means use the MySQL server default. May need to be increased when large data volumes cause EOFException during streaming. | 0 | long |
| **columnExcludeList** (mysql) | Regular expressions matching columns to exclude from change events. |  | String |
| **columnIncludeList** (mysql) | Regular expressions matching columns to include in change events. |  | String |
| **columnPropagateSourceType** (mysql) | A comma-separated list of regular expressions matching fully-qualified names of columns that adds the columns original type and original length as parameters to the corresponding field schemas in the emitted change records. |  | String |
| **connectionValidationTimeoutMs** (mysql) | The maximum time in milliseconds to wait for connection validation to complete. Defaults to 60 seconds. | 1m | long |
| **connectKeepAlive** (mysql) | Whether a separate thread should be used to ensure the connection is kept alive. | true | boolean |
| **connectKeepAliveIntervalMs** (mysql) | Interval for connection checking if keep alive thread is used, given in milliseconds Defaults to 1 minute (60,000 ms). | 1m | long |
| **connectKeepAliveMaxReconnectAttempts** (mysql) | Number of consecutive attempts the keep alive thread makes to restore a lost binlog connection before the connector fails. A connection that can never be restored otherwise leaves the connector running without emitting any change events. Defaults to 0, meaning the keep alive thread retries indefinitely. | 0 | int |
| **connectTimeoutMs** (mysql) | Maximum time to wait after trying to connect to the database before timing out, given in milliseconds. Defaults to 30 seconds (30,000 ms). | 30s | int |
| **converters** (mysql) | Optional list of custom converters that would be used instead of default ones. The converters are defined using '\\{converter.prefix}.type' config option and configured using options '\\{converter.prefix}.{option}'. |  | String |
| **customMetricTags** (mysql) | A comma-separated list of key-value pairs that are appended to the MBean object name. Keys must be valid JMX ObjectName property keys. For example: k1=v1,k2=v2. |  | String |
| **customSanitizePattern** (mysql) | Regular expression identifying configuration keys whose values should be masked. When set, this custom pattern replaces Debeziums default password masking pattern. | .\*secret$|.\*password$|.\*token$|.\*sasl\\.jaas\\.config$|.\*basic\\.auth\\.user\\.info|.\*registry\\.auth\\.client-secret|.\*credentials\\.json$|.\*connectionstring$|.\*connection\\.string$|.\*authorization$ | String |
| **databaseExcludeList** (mysql) | A comma-separated list of regular expressions that match database names to be excluded from monitoring. |  | String |
| **databaseHostname** (mysql) | Resolvable hostname or IP address of the database server. |  | String |
| **databaseIncludeList** (mysql) | The databases for which changes are to be captured. |  | String |
| **databaseInitialStatements** (mysql) | A semicolon separated list of SQL statements to be executed when a JDBC connection (not binlog reading connection) to the database is established. Note that the connector may establish JDBC connections at its own discretion, so this should typically be used for configuration of session parameters only, but not for executing DML statements. Use doubled semicolon (';;') to use a semicolon as a character and not as a delimiter. |  | String |
| **databaseJdbcDriver** (mysql) | JDBC Driver class name used to connect to the MySQL database server. | com.mysql.cj.jdbc.Driver | String |
| **databasePassword** (mysql) | **Required** Password of the database user to be used when connecting to the database. |  | String |
| **databasePort** (mysql) | Port of the database server. | 3306 | int |
| **databaseProtocol** (mysql) | JDBC protocol to use with the driver. | jdbc:mysql | String |
| **databaseQueryTimeoutMs** (mysql) | Time to wait for a query to execute, given in milliseconds. Defaults to 600 seconds (600,000 ms); zero means there is no limit. | 10m | int |
| **databaseServerId** (mysql) | A numeric ID of this database client, which must be unique across all currently-running database processes in the cluster. This connector joins the database cluster as another server (with this unique ID) so it can read the binlog. |  | long |
| **databaseSslKeystore** (mysql) | The location of the key store file. This is optional and can be used for two-way authentication between the client and the database. |  | String |
| **databaseSslKeystorePassword** (mysql) | The password for the key store file. This is optional and only needed if 'database.ssl.keystore' is configured. |  | String |
| **databaseSslMode** (mysql) | Whether to use an encrypted connection to the database. Options include: 'disabled' to use an unencrypted connection; 'preferred' (the default) to establish a secure (encrypted) connection if the server supports secure connections, but fall back to an unencrypted connection otherwise; 'required' to use a secure (encrypted) connection, and fail if one cannot be established; 'verify\_ca' like 'required' but additionally verify the server TLS certificate against the configured Certificate Authority (CA) certificates, or fail if no valid matching CA certificates are found; or 'verify\_identity' like 'verify\_ca' but additionally verify that the server certificate matches the host to which the connection is attempted. | preferred | String |
| **databaseSslTruststore** (mysql) | The location of the trust store file for the server certificate verification. |  | String |
| **databaseSslTruststorePassword** (mysql) | The password for the trust store file. Used to check the integrity of the truststore, and unlock the truststore. |  | String |
| **databaseUser** (mysql) | Name of the database user to be used when connecting to the database. |  | String |
| **datatypePropagateSourceType** (mysql) | A comma-separated list of regular expressions matching the database-specific data type names that adds the data type’s original type and original length as parameters to the corresponding field schemas in the emitted change records. |  | String |
| **ddlParserType** (mysql) | Specifies which ANTLR grammar to use for parsing MySQL DDL statements. 'default' uses the Oracle MySQL grammar, which is actively maintained and supports MySQL 8.0+ features. 'legacy' uses the Positive Technologies grammar for backward compatibility with existing deployments. | default | String |
| **decimalHandlingMode** (mysql) | Specify how DECIMAL and NUMERIC columns should be represented in change events, including: 'precise' (the default) uses java.math.BigDecimal to represent values, which are encoded in the change events using a binary representation and Kafka Connect’s 'org.apache.kafka.connect.data.Decimal' type; 'string' uses string to represent values; 'double' represents values using Java’s 'double', which may not offer the precision but will be far easier to use in consumers. | precise | String |
| **enableTimeAdjuster** (mysql) | The database allows the user to insert year value as either 2-digit or 4-digit. In case of two digit the value is automatically mapped into 1970 - 2069.false - delegates the implicit conversion to the database; true - (the default) Debezium makes the conversion. | true | boolean |
| **errorsMaxRetries** (mysql) | The maximum number of retries on connection errors before failing (-1 = no limit, 0 = disabled, > 0 = num of retries). | \-1 | int |
| **eventConvertingFailureHandlingMode** (mysql) | Specify how failures during converting of event should be handled, including: 'fail' throw an exception that the column of event conversion is failed with unmatched schema type, causing the connector to be stopped. it could need schema recovery to covert successfully; 'warn' (the default) the value of column of event that conversion failed will be null and be logged with warn level; 'skip' the value of column of event that conversion failed will be null and be logged with debug level. | warn | String |
| **eventDeserializationFailureHandlingMode** (mysql) | Specify how failures during deserialization of binlog events (i.e. when encountering a corrupted event) should be handled, including: 'fail' (the default) an exception indicating the problematic event and its binlog position is raised, causing the connector to be stopped; 'warn' the problematic event and its binlog position will be logged and the event will be skipped; 'ignore' the problematic event will be skipped. | fail | String |
| **eventProcessingFailureHandlingMode** (mysql) | Specify how failures during processing of events (i.e. when encountering a corrupted event) should be handled, including: 'fail' (the default) an exception indicating the problematic event and its position is raised, causing the connector to be stopped; 'warn' the problematic event and its position will be logged and the event will be skipped; 'ignore' the problematic event will be skipped. | fail | String |
| **executorShutdownTimeoutMs** (mysql) | The maximum time in milliseconds to wait for task executor to shut down. | 4s | long |
| **extendedHeadersEnabled** (mysql) | Enable/Disable Debezium context headers that provides essential metadata for tracking and identifying the source of CDC events in downstream processing systems. | true | boolean |
| **fieldNameAdjustmentMode** (mysql) | Specify how field names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **gtidIgnoreOnRecovery** (mysql) | Whether the connector should ignore GTID during recovery and restart from the binlog file and position instead. GTID mode on the server remains enabled, and GTID tracking resumes normally after recovery. | false | boolean |
| **gtidSourceExcludes** (mysql) | The source UUIDs used to exclude GTID ranges when determine the starting position in the MySQL server’s binlog. |  | String |
| **gtidSourceFilterDmlEvents** (mysql) | When set to true, only produce DML events for transactions that were written on the server with matching GTIDs defined by the `gtid.source.includes` or `gtid.source.excludes`, if they were specified. | true | boolean |
| **gtidSourceIncludes** (mysql) | The source UUIDs used to include GTID ranges when determine the starting position in the MySQL server’s binlog. |  | String |
| **guardrailCollectionsLimitAction** (mysql) | Specify the action to take when a guardrail collections limit is exceeded: 'warn' (the default) logs a warning message and continues processing; 'fail' stops the connector with an error. | warn | String |
| **guardrailCollectionsMax** (mysql) | The maximum number of collections or tables that can be captured by the connector. When this limit is exceeded, the action specified by 'guardrail.collections.limit.action' will be taken. Set to 0 to disable this guardrail. | 0 | int |
| **heartbeatActionQuery** (mysql) | The query executed with every heartbeat. |  | String |
| **heartbeatIntervalMs** (mysql) | Length of an interval in milli-seconds in in which the connector periodically sends heartbeat messages to a heartbeat topic. Use 0 to disable heartbeat messages. Disabled by default. | 0ms | int |
| **heartbeatTopicsPrefix** (mysql) | The prefix that is used to name heartbeat topics.Defaults to \_\_debezium-heartbeat. | \_\_debezium-heartbeat | String |
| **includeQuery** (mysql) | Whether the connector should include the original SQL query that generated the change event. Note: This option requires the database to be configured using the server option binlog\_rows\_query\_log\_events (MySQL) or binlog\_annotate\_row\_events (MariaDB) set to ON.Query will not be present for events generated from snapshot. WARNING: Enabling this option may expose tables or fields explicitly excluded or masked by including the original SQL statement in the change event. For this reason the default value is 'false'. | false | boolean |
| **includeSchemaChanges** (mysql) | Whether the connector should publish changes in the database schema to a Kafka topic with the same name as the database server ID. Each schema change will be recorded using a key that contains the database name and whose value include logical description of the new schema and optionally the DDL statement(s). The default is 'true'. This is independent of how the connector internally records database schema history. | true | boolean |
| **includeSchemaComments** (mysql) | Whether the connector parse table and column’s comment to metadata object. Note: Enable this option will bring the implications on memory usage. The number and size of ColumnImpl objects is what largely impacts how much memory is consumed by the Debezium connectors, and adding a String to each of them can potentially be quite heavy. The default is 'false'. | false | boolean |
| **inconsistentSchemaHandlingMode** (mysql) | Specify how binlog events that belong to a table missing from internal schema representation (i.e. internal representation is not consistent with database) should be handled, including: 'fail' (the default) an exception indicating the problematic event and its binlog position is raised, causing the connector to be stopped; 'warn' the problematic event and its binlog position will be logged and the event will be skipped; 'skip' the problematic event will be skipped. | fail | String |
| **incrementalSnapshotAllowSchemaChanges** (mysql) | Detect schema change during an incremental snapshot and re-select a current chunk to avoid locking DDLs. Note that changes to a primary key are not supported and can cause incorrect results if performed during an incremental snapshot. Another limitation is that if a schema change affects only columns' default values, then the change won’t be detected until the DDL is processed from the binlog stream. This doesn’t affect the snapshot events' values, but the schema of snapshot events may have outdated defaults. | false | boolean |
| **incrementalSnapshotChunkSize** (mysql) | The maximum size of chunk (number of documents/rows) for incremental snapshotting. | 1024 | int |
| **incrementalSnapshotWatermarkingStrategy** (mysql) | Specify the strategy used for watermarking during an incremental snapshot: 'insert\_insert' both open and close signal is written into signal data collection (default); 'insert\_delete' only open signal is written on signal data collection, the close will delete the relative open signal;. | INSERT\_INSERT | String |
| **legacySnapshotMaxThreads** (mysql) | When enabled, uses the legacy table-per-thread parallel snapshot algorithm. When set to false (the default), tables are split into chunks and processed across all snapshot threads, allowing for higher concurrency for snapshots. | false | boolean |
| **maxBatchSize** (mysql) | Maximum size of each batch of source records. Defaults to 2048. | 2048 | int |
| **maxQueueSize** (mysql) | Maximum size of the queue for change events read from the database log but not yet recorded or forwarded. Defaults to 8192, and should always be larger than the maximum batch size. | 8192 | int |
| **maxQueueSizeInBytes** (mysql) | Maximum size of the queue in bytes for change events read from the database log but not yet recorded or forwarded. Defaults to 0. Mean the feature is not enabled. | 0 | long |
| **memoryManagementSchemasClass** (mysql) | The fully-qualified class name of the storage implementation for schema metadata. The class must implement io.debezium.relational.TableMappingStorage of io.debezium.relational.TableSchema. Defaults to io.debezium.relational.ConcurrentMapTableMappingStorage for in-memory storage. | io.debezium.relational.ConcurrentMapTableMappingStorage | String |
| **memoryManagementTablesClass** (mysql) | The fully-qualified class name of the storage implementation for table metadata. The class must implement io.debezium.relational.TableMappingStorage of io.debezium.relational.Table. Defaults to io.debezium.relational.ConcurrentMapTableMappingStorage for in-memory storage. | io.debezium.relational.ConcurrentMapTableMappingStorage | String |
| **messageKeyColumns** (mysql) | A semicolon-separated list of expressions that match fully-qualified tables and column(s) to be used as message key. Each expression must match the pattern '\\{fully-qualified table name}:\\{key columns}', where the table names could be defined as (DB\_NAME.TABLE\_NAME) or (SCHEMA\_NAME.TABLE\_NAME), depending on the specific connector, and the key columns are a comma-separated list of columns representing the custom key. For any table without an explicit key configuration the table’s primary key column(s) will be used as message key. Example: dbserver1.inventory.orderlines:orderId,orderLineId;dbserver1.inventory.orders:id. |  | String |
| **minRowCountToStreamResults** (mysql) | The number of rows a table must contain to stream results rather than pull all into memory during snapshots. Defaults to 1,000. Use 0 to stream all results and completely avoid checking the size of each table. | 1000 | int |
| **notificationEnabledChannels** (mysql) | List of notification channels names that are enabled. |  | String |
| **notificationHttpAllowPrivateNetworks** (mysql) | When true, the SSRF guard permits notification URLs that resolve to loopback, site-local or link-local addresses (e.g. an in-cluster Service). Defaults to false so only public addresses are allowed. | false | boolean |
| **notificationHttpAuthorization** (mysql) | The complete value of the Authorization header sent with every HTTP notification request, e.g. 'Bearer {token}' or 'Basic {base64}'. Omitted when unset. |  | String |
| **notificationHttpRetries** (mysql) | Number of retries after the first failed HTTP notification delivery attempt. Terminal notifications (COMPLETED/ABORTED/SKIPPED) are always retried at least 3 times. | 2 | int |
| **notificationHttpTimeoutMs** (mysql) | Connect and read timeout, in milliseconds, for HTTP notification delivery. | 5s | int |
| **notificationHttpUrl** (mysql) | The URL to which notifications are POSTed as JSON. Required when 'http' is in the list of enabled channels. |  | String |
| **notificationSinkTopicName** (mysql) | The name of the topic for the notifications. This is required in case 'sink' is in the list of enabled channels. |  | String |
| **openlineageIntegrationConfigFilePath** (mysql) | Path to OpenLineage file configuration. See [https://openlineage.io/docs/client/java/configuration](https://openlineage.io/docs/client/java/configuration). | ./openlineage.yml | String |
| **openlineageIntegrationDatasetKafkaBootstrapServers** (mysql) | The Kafka bootstrap server address used as input/output namespace/. |  | String |
| **openlineageIntegrationEnabled** (mysql) | Enable Debezium to emit data lineage metadata through OpenLineage API. | false | boolean |
| **openlineageIntegrationJobDescription** (mysql) | The job’s description emitted by Debezium. | Debezium change data capture job | String |
| **openlineageIntegrationJobNamespace** (mysql) | The job’s namespace emitted by Debezium. |  | String |
| **openlineageIntegrationJobOwners** (mysql) | The job’s owners emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **openlineageIntegrationJobTags** (mysql) | The job’s tags emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **pollIntervalMs** (mysql) | Time to wait for new change events to appear after receiving no events, given in milliseconds. Defaults to 500 ms. Values will be capped at 5000 ms. | 500ms | long |
| **postProcessors** (mysql) | Optional list of post processors. The processors are defined using '\\{post.processor.prefix}.type' config option and configured using options '\\{post.processor.prefix}.{option}'. |  | String |
| **provideTransactionMetadata** (mysql) | Enables transaction metadata extraction together with event counting. | false | boolean |
| **queryFetchSize** (mysql) | The maximum number of records that should be loaded into memory while streaming. A value of '0' uses the default JDBC fetch size. | 0 | int |
| **realHandlingMode** (mysql) | Specify how REAL columns should be represented in change events, including: 'float' represents values using single-precision (32-bit) floating-point values; 'double' (the default) represents values using double-precision (64-bit) floating-point values. | double | String |
| **resolveCreateTableLikeSchema** (mysql) | When a CREATE TABLE …​ LIKE statement reference a table whose schema is not in the internal cache(e.g., excluded by table filters), automatically fetch the reference table’s schema via SHOW CREATE TABLE and retry DDL parsing. Default: false. | false | boolean |
| **retriableRestartConnectorWaitMs** (mysql) | Time to wait before restarting connector after retriable exception occurs. Defaults to 10000ms. | 10s | long |
| **schemaHistoryInternal** (mysql) | The name of the SchemaHistory class that should be used to store and recover database schema changes. The configuration properties for the history are prefixed with the 'schema.history.internal.' string. | io.debezium.storage.file.history.FileSchemaHistory | String |
| **schemaHistoryInternalFileFilename** (mysql) | The path to the file that will be used to record the database schema history. |  | String |
| **schemaHistoryInternalMemoryOptimization** (mysql) | Controls how Debezium deduplicates identical schema objects (tables, columns, attributes) in memory using an interner. | off | String |
| **schemaHistoryInternalSkipUnparseableDdl** (mysql) | Controls the action Debezium will take when it meets a DDL statement in binlog, that it cannot parse.By default the connector will stop operating but by changing the setting it can ignore the statements which it cannot parse. If skipping is enabled then Debezium can miss metadata changes. | false | boolean |
| **schemaHistoryInternalStoreOnlyCapturedDatabasesDdl** (mysql) | Controls what DDL will Debezium store in database schema history. By default (false) Debezium will store all incoming DDL statements. If set to true, then only DDL that manipulates a table from captured schema/database will be stored. | false | boolean |
| **schemaHistoryInternalStoreOnlyCapturedTablesDdl** (mysql) | Controls what DDL will Debezium store in database schema history. By default (false) Debezium will store all incoming DDL statements. If set to true, then only DDL that manipulates a captured table will be stored. | false | boolean |
| **schemaNameAdjustmentMode** (mysql) | Specify how schema names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **signalDataCollection** (mysql) | The name of the data collection that is used to send signals/commands to Debezium. For multi-partition mode connectors, multiple signal data collections can be specified as a comma-separated list. Signaling is disabled when not set. |  | String |
| **signalDataCollectionValidationEnabled** (mysql) | Enables validation of 'signal.data.collection': existence, accepted shape, and (where applicable) column count and sizing. | false | boolean |
| **signalEmitFailureBackoffMs** (mysql) | Duration to sleep for after encountering an error emitting a window event, given in milliseconds. Defaults to 10 seconds. | 10s | long |
| **signalEmitFailureMaxRetries** (mysql) | The maximum number of retries after encountering an error emitting a window event (-1 = no limit, 0 = disabled, > 0 = num of retries). Defaults to 0. | 0 | int |
| **signalEnabledChannels** (mysql) | List of channels names that are enabled. Source channel is enabled by default. | source | String |
| **signalPollIntervalMs** (mysql) | Interval for looking for new signals in registered channels, given in milliseconds. Defaults to 5 seconds. | 5s | long |
| **skipMessagesWithoutChange** (mysql) | Enable to skip publishing messages when there is no change in included columns.This would essentially filter messages to be sent when there is no change in columns included as per column.include.list/column.exclude.list.For Postgres - this would require REPLICA IDENTITY of table to be FULL. | false | boolean |
| **skippedOperations** (mysql) | The comma-separated list of operations to skip during streaming, defined as: 'c' for inserts/create; 'u' for updates; 'd' for deletes, 't' for truncates, and 'none' to indicate nothing skipped. By default, only truncate operations will be skipped. | t | String |
| **snapshotDelayMs** (mysql) | A delay period before a snapshot will begin, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **snapshotFetchSize** (mysql) | The maximum number of records that should be loaded into memory while performing a snapshot. |  | int |
| **snapshotIncludeCollectionList** (mysql) | This setting must be set to specify a list of tables/collections whose snapshot must be taken on creating or restarting the connector. |  | String |
| **snapshotLockingMode** (mysql) | Controls how long the connector holds onto the global read lock while it is performing a snapshot. The default is 'minimal', which means the connector holds the global read lock (and thus prevents any updates) for just the initial portion of the snapshot while the database schemas and other metadata are being read. The remaining work in a snapshot involves selecting all rows from each table, and this can be done using the snapshot process' REPEATABLE READ transaction even when the lock is no longer held and other operations are updating the database. However, in some cases it may be desirable to block all writes for the entire duration of the snapshot; in such cases set this property to 'extended'. Using a value of 'none' will prevent the connector from acquiring any table locks during the snapshot process. This mode can only be used in combination with snapshot.mode values of 'schema\_only' or 'schema\_only\_recovery' and is only safe to use if no schema changes are happening while the snapshot is taken. | minimal | String |
| **snapshotLockTimeoutMs** (mysql) | The maximum number of millis to wait for table locks at the beginning of a snapshot. If locks cannot be acquired in this time frame, the snapshot will be aborted. Defaults to 10 seconds. | 10s | long |
| **snapshotMaxThreads** (mysql) | The maximum number of threads used to perform the snapshot. Defaults to 1. | 1 | int |
| **snapshotMaxThreadsMultiplier** (mysql) | The factor used to scale the number of snapshot chunks per table. The default behavior is to take 'row\_count/snapshot.max.threads' to compute the number of rows per chunks. This may not be ideal for larger tables, and using the multiplier, the formula is adjusted to increase the number of chunks by using 'row\_count/(snapshot.max.threads \* snapshot.max.threads.multiplier). | 1 | int |
| **snapshotMode** (mysql) | The criteria for running a snapshot upon startup of the connector. Select one of the following snapshot options: 'when\_needed': On startup, the connector runs a snapshot if one is needed.; 'schema\_only': If the connector does not detect any offsets for the logical server name, it runs a snapshot that captures only the schema (table structures), but not any table data. After the snapshot completes, the connector begins to stream changes from the binlog.; 'schema\_only\_recovery': The connector performs a snapshot that captures only the database schema history. The connector then transitions back to streaming. Use this setting to restore a corrupted or lost database schema history topic. Do not use if the database schema was modified after the connector stopped.; 'initial' (default): If the connector does not detect any offsets for the logical server name, it runs a snapshot that captures the current full state of the configured tables. After the snapshot completes, the connector begins to stream changes from the binlog.; 'initial\_only': The connector performs a snapshot as it does for the 'initial' option, but after the connector completes the snapshot, it stops, and does not stream changes from the binlog. | initial | String |
| **snapshotModeConfigurationBasedSnapshotData** (mysql) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnDataError** (mysql) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnSchemaError** (mysql) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotSchema** (mysql) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedStartStream** (mysql) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the stream should start or not after snapshot. | false | boolean |
| **snapshotModeCustomName** (mysql) | When 'snapshot.mode' is set as custom, this setting must be set to specify a the name of the custom implementation provided in the 'name()' method. The implementations must implement the 'Snapshotter' interface and is called on each app boot to determine whether to do a snapshot. |  | String |
| **snapshotQueryMode** (mysql) | Controls query used during the snapshot. | select\_all | String |
| **snapshotQueryModeCustomName** (mysql) | When 'snapshot.query.mode' is set as custom, this setting must be set to specify a the name of the custom implementation provided in the 'name()' method. The implementations must implement the 'SnapshotterQuery' interface and is called to determine how to build queries during snapshot. |  | String |
| **snapshotSelectStatementOverrides** (mysql) | This property contains a comma-separated list of fully-qualified tables (DB\_NAME.TABLE\_NAME) or (SCHEMA\_NAME.TABLE\_NAME), depending on the specific connectors. Select statements for the individual tables are specified in further configuration properties, one for each table, identified by the id 'snapshot.select.statement.overrides.\[DB\_NAME\].\[TABLE\_NAME\]' or 'snapshot.select.statement.overrides.\[SCHEMA\_NAME\].\[TABLE\_NAME\]', respectively. The value of those properties is the select statement to use when retrieving data from the specific table during snapshotting. A possible use case for large append-only tables is setting a specific point where to start (resume) snapshotting, in case a previous snapshotting was interrupted. |  | String |
| **snapshotTablesOrderByRowCount** (mysql) | Controls the order in which tables are processed in the initial snapshot. A `descending` value will order the tables by row count descending. A `ascending` value will order the tables by row count ascending. A value of `disabled` (the default) will disable ordering by row count. | disabled | String |
| **sourceinfoStructMaker** (mysql) | The name of the SourceInfoStructMaker class that returns SourceInfo schema and struct. | io.debezium.connector.mysql.MySqlSourceInfoStructMaker | String |
| **statisticsMetricsEnabled** (mysql) | Enable to collect various kind of statistics, like latencies in record processing, and derived data like quantiles. By default collecting statistics is enabled. | true | boolean |
| **streamingDelayMs** (mysql) | A delay period after the snapshot is completed and the streaming begins, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **tableExcludeList** (mysql) | A comma-separated list of regular expressions that match the fully-qualified names of tables to be excluded from monitoring. |  | String |
| **tableFilterExcludedCacheSize** (mysql) | The maximum number of excluded tables whose filter decision is cached. Beyond it the least recently used decisions are evicted and evaluated again when asked for. The default of 0 keeps every decision, which is fastest, but takes memory in proportion to the number of excluded tables on the server. | 0 | int |
| **tableIgnoreBuiltin** (mysql) | Flag specifying whether built-in tables should be ignored. | true | boolean |
| **tableIncludeList** (mysql) | The tables for which changes are to be captured. |  | String |
| **timePrecisionMode** (mysql) | Time, date and timestamps can be represented with different kinds of precisions, including: 'adaptive\_time\_microseconds': the precision of date and timestamp values is based the database column’s precision; but time fields always use microseconds precision; 'connect': always represents time, date and timestamp values using Kafka Connect’s built-in representations for Time, Date, and Timestamp, which uses millisecond precision regardless of the database columns' precision; 'isostring': represents time, date, and datetime values as ISO-8601 formatted strings at the UTC time zone; 'structured': represents time, date, timestamp, and datetime values as Kafka Connect structs with separate calendar and clock components. | adaptive\_time\_microseconds | String |
| **tombstonesOnDelete** (mysql) | Whether delete operations should be represented by a delete event and a subsequent tombstone event (true) or only by a delete event (false). Emitting the tombstone event (the default behavior) allows Kafka to completely delete all events pertaining to the given key once the source record got deleted. | false | boolean |
| **topicNamingStrategy** (mysql) | The name of the TopicNamingStrategy class that should be used to determine the topic name for data change, schema change, transaction, heartbeat event etc. | io.debezium.schema.SchemaTopicNamingStrategy | String |
| **topicPrefix** (mysql) | **Required** Topic prefix that identifies and provides a namespace for the particular database server/cluster is capturing changes. The topic prefix should be unique across all other connectors, since it is used as a prefix for all Kafka topic names that receive events emitted by this connector. Only alphanumeric characters, hyphens, dots and underscores must be accepted. |  | String |
| **transactionMetadataFactory** (mysql) | Class to make transaction context & transaction struct/schemas. | io.debezium.pipeline.txmetadata.DefaultTransactionMetadataFactory | String |
| **unavailableValuePlaceholder** (mysql) | Specify the constant that will be provided by Debezium to indicate that the original value is unavailable and not provided by the database. If starts with 'hex:' prefix it is expected that the rest of the string represents hexadecimal encoded octets. | \_\_debezium\_unavailable\_value | String |
| **useNongracefulDisconnect** (mysql) | Whether to use `socket.setSoLinger(true, 0)` when BinaryLogClient keepalive thread triggers a disconnect for a stale connection. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.debezium-mysql.`

All 152 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **additionalProperties** (consumer) | Properties for the Debezium engine and connector that have no option of their own, such as the Kafka brokers of the KafkaOffsetBackingStore or single message transformations, for example additionalProperties.bootstrap.servers=localhost:9092. This is a multi-value option with prefix: additionalProperties. |  | Map |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **configuration** (consumer) | A shared configuration with the default connector options of all the endpoints of this component. Each endpoint uses a copy, which its own options override. |  | MySqlConnectorEmbeddedDebeziumConfiguration |
| **internalKeyConverter** (consumer) | **Deprecated** The converter class that Camel passes to Debezium as internal.key.converter. Debezium does not read this property: it always stores the keys of the offsets as JSON, so this option has no effect. Deprecation note: Debezium 3.x does not read internal.key.converter. Remove this option; there is no replacement. | org.apache.kafka.connect.json.JsonConverter | String |
| **internalValueConverter** (consumer) | **Deprecated** The converter class that Camel passes to Debezium as internal.value.converter. Debezium does not read this property: it always stores the values of the offsets as JSON, so this option has no effect. Deprecation note: Debezium 3.x does not read internal.value.converter. Remove this option; there is no replacement. | org.apache.kafka.connect.json.JsonConverter | String |
| **offsetCommitPolicy** (consumer) | The Java class that decides when the offsets are committed. It must implement io.debezium.engine.spi.OffsetCommitPolicy. The default PeriodicCommitOffsetPolicy commits every offsetFlushIntervalMs, and AlwaysCommitOffsetPolicy commits after each batch of events. | io.debezium.engine.spi.OffsetCommitPolicy$PeriodicCommitOffsetPolicy | String |
| **offsetCommitTimeoutMs** (consumer) | How long to wait for the offsets to be written to the offset store before the commit is cancelled; the offsets are then committed in a later attempt. Camel passes it to Debezium as offset.flush.timeout.ms. The default is 5 seconds. | 5000 | long |
| **offsetFlushIntervalMs** (consumer) | How often the default periodic commit policy commits the offsets. The events processed since the last commit are sent again after a crash. The default is 1 minute. | 60000 | long |
| **offsetStorage** (consumer) | The Java class of the Kafka Connect OffsetBackingStore that stores the offsets (the position of the connector in the database log), so that a restarted consumer continues where it stopped. The default FileOffsetBackingStore writes them to the offsetStorageFileName file, KafkaOffsetBackingStore to the offsetStorageTopic topic, and MemoryOffsetBackingStore keeps them in memory only. | org.apache.kafka.connect.storage.FileOffsetBackingStore | String |
| **offsetStorageFileName** (consumer) | The file that the FileOffsetBackingStore writes the offsets to. Required with the default offsetStorage: creating the endpoint fails when it is not set, or when its folder does not exist or cannot be written. |  | String |
| **offsetStoragePartitions** (consumer) | The number of partitions of the offset topic, when the KafkaOffsetBackingStore creates it. Required when offsetStorage is the KafkaOffsetBackingStore. |  | int |
| **offsetStorageReplicationFactor** (consumer) | The replication factor of the offset topic, when the KafkaOffsetBackingStore creates it. Required when offsetStorage is the KafkaOffsetBackingStore. |  | int |
| **offsetStorageTopic** (consumer) | The Kafka topic that the KafkaOffsetBackingStore writes the offsets to. Required with that offsetStorage, together with offsetStoragePartitions, offsetStorageReplicationFactor and the Kafka brokers as additionalProperties.bootstrap.servers. |  | String |
| **restartDelay** (consumer) | How long to wait before a failed engine is restarted, when restartOnFailure is true. The default is 10 seconds. | 10000 | long |
| **restartOnFailure** (consumer) | Whether to start a new Debezium engine, after restartDelay, when the engine fails after the consumer has started. It continues from the stored offsets, and is tried again until it runs or the consumer is stopped. Each failure is reported to the exception handler, and the health check is DOWN until the new engine polls. When false, the consumer receives no more events after such a failure until the route is restarted. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **bigintUnsignedHandlingMode** (mysql) | Specify how BIGINT UNSIGNED columns should be represented in change events, including: 'precise' uses java.math.BigDecimal to represent values, which are encoded in the change events using a binary representation and Kafka Connect’s 'org.apache.kafka.connect.data.Decimal' type; 'long' (the default) represents values using Java’s 'long', which may not offer the precision but will be far easier to use in consumers. | long | String |
| **binaryHandlingMode** (mysql) | Specify how binary (blob, binary, etc.) columns should be represented in change events, including: 'bytes' represents binary data as byte array (default); 'base64' represents binary data as base64-encoded string; 'base64-url-safe' represents binary data as base64-url-safe-encoded string; 'hex' represents binary data as hex-encoded (base16) string. | bytes | String |
| **binlogBufferSize** (mysql) | The size of a look-ahead buffer used by the binlog reader to decide whether the transaction in progress is going to be committed or rolled back. Use 0 to disable look-ahead buffering. Defaults to 0 (i.e. buffering is disabled. | 0 | int |
| **binlogMetadataBasedSchema** (mysql) | When 'true', the streaming table schema is reconstructed on the fly from the column metadata carried by binlog TABLE\_MAP events instead of from a persisted schema history topic. This is an opt-in mode that requires the source server to run with 'binlog\_row\_metadata=FULL' so that column names, types, charsets, enum/set values and the primary key are present in every TABLE\_MAP event. When enabled, no external schema history topic is created or required. Each captured table must have a primary key available in the binlog metadata or a matching 'message.key.columns' configuration. Defaults to 'false'. | false | boolean |
| **binlogNetReadTimeout** (mysql) | The number of seconds to wait for a read from the binlog connection to complete before the server times out. A value of 0 means use the MySQL server default. May need to be increased in high-latency network environments to prevent EOFException during streaming. | 0 | long |
| **binlogNetWriteTimeout** (mysql) | The number of seconds to wait for a write to the binlog connection to complete before the server times out. A value of 0 means use the MySQL server default. May need to be increased when large data volumes cause EOFException during streaming. | 0 | long |
| **columnExcludeList** (mysql) | Regular expressions matching columns to exclude from change events. |  | String |
| **columnIncludeList** (mysql) | Regular expressions matching columns to include in change events. |  | String |
| **columnPropagateSourceType** (mysql) | A comma-separated list of regular expressions matching fully-qualified names of columns that adds the columns original type and original length as parameters to the corresponding field schemas in the emitted change records. |  | String |
| **connectionValidationTimeoutMs** (mysql) | The maximum time in milliseconds to wait for connection validation to complete. Defaults to 60 seconds. | 1m | long |
| **connectKeepAlive** (mysql) | Whether a separate thread should be used to ensure the connection is kept alive. | true | boolean |
| **connectKeepAliveIntervalMs** (mysql) | Interval for connection checking if keep alive thread is used, given in milliseconds Defaults to 1 minute (60,000 ms). | 1m | long |
| **connectKeepAliveMaxReconnectAttempts** (mysql) | Number of consecutive attempts the keep alive thread makes to restore a lost binlog connection before the connector fails. A connection that can never be restored otherwise leaves the connector running without emitting any change events. Defaults to 0, meaning the keep alive thread retries indefinitely. | 0 | int |
| **connectTimeoutMs** (mysql) | Maximum time to wait after trying to connect to the database before timing out, given in milliseconds. Defaults to 30 seconds (30,000 ms). | 30s | int |
| **converters** (mysql) | Optional list of custom converters that would be used instead of default ones. The converters are defined using '\\{converter.prefix}.type' config option and configured using options '\\{converter.prefix}.{option}'. |  | String |
| **customMetricTags** (mysql) | A comma-separated list of key-value pairs that are appended to the MBean object name. Keys must be valid JMX ObjectName property keys. For example: k1=v1,k2=v2. |  | String |
| **customSanitizePattern** (mysql) | Regular expression identifying configuration keys whose values should be masked. When set, this custom pattern replaces Debeziums default password masking pattern. | .\*secret$|.\*password$|.\*token$|.\*sasl\\.jaas\\.config$|.\*basic\\.auth\\.user\\.info|.\*registry\\.auth\\.client-secret|.\*credentials\\.json$|.\*connectionstring$|.\*connection\\.string$|.\*authorization$ | String |
| **databaseExcludeList** (mysql) | A comma-separated list of regular expressions that match database names to be excluded from monitoring. |  | String |
| **databaseHostname** (mysql) | Resolvable hostname or IP address of the database server. |  | String |
| **databaseIncludeList** (mysql) | The databases for which changes are to be captured. |  | String |
| **databaseInitialStatements** (mysql) | A semicolon separated list of SQL statements to be executed when a JDBC connection (not binlog reading connection) to the database is established. Note that the connector may establish JDBC connections at its own discretion, so this should typically be used for configuration of session parameters only, but not for executing DML statements. Use doubled semicolon (';;') to use a semicolon as a character and not as a delimiter. |  | String |
| **databaseJdbcDriver** (mysql) | JDBC Driver class name used to connect to the MySQL database server. | com.mysql.cj.jdbc.Driver | String |
| **databasePassword** (mysql) | **Required** Password of the database user to be used when connecting to the database. |  | String |
| **databasePort** (mysql) | Port of the database server. | 3306 | int |
| **databaseProtocol** (mysql) | JDBC protocol to use with the driver. | jdbc:mysql | String |
| **databaseQueryTimeoutMs** (mysql) | Time to wait for a query to execute, given in milliseconds. Defaults to 600 seconds (600,000 ms); zero means there is no limit. | 10m | int |
| **databaseServerId** (mysql) | A numeric ID of this database client, which must be unique across all currently-running database processes in the cluster. This connector joins the database cluster as another server (with this unique ID) so it can read the binlog. |  | long |
| **databaseSslKeystore** (mysql) | The location of the key store file. This is optional and can be used for two-way authentication between the client and the database. |  | String |
| **databaseSslKeystorePassword** (mysql) | The password for the key store file. This is optional and only needed if 'database.ssl.keystore' is configured. |  | String |
| **databaseSslMode** (mysql) | Whether to use an encrypted connection to the database. Options include: 'disabled' to use an unencrypted connection; 'preferred' (the default) to establish a secure (encrypted) connection if the server supports secure connections, but fall back to an unencrypted connection otherwise; 'required' to use a secure (encrypted) connection, and fail if one cannot be established; 'verify\_ca' like 'required' but additionally verify the server TLS certificate against the configured Certificate Authority (CA) certificates, or fail if no valid matching CA certificates are found; or 'verify\_identity' like 'verify\_ca' but additionally verify that the server certificate matches the host to which the connection is attempted. | preferred | String |
| **databaseSslTruststore** (mysql) | The location of the trust store file for the server certificate verification. |  | String |
| **databaseSslTruststorePassword** (mysql) | The password for the trust store file. Used to check the integrity of the truststore, and unlock the truststore. |  | String |
| **databaseUser** (mysql) | Name of the database user to be used when connecting to the database. |  | String |
| **datatypePropagateSourceType** (mysql) | A comma-separated list of regular expressions matching the database-specific data type names that adds the data type’s original type and original length as parameters to the corresponding field schemas in the emitted change records. |  | String |
| **ddlParserType** (mysql) | Specifies which ANTLR grammar to use for parsing MySQL DDL statements. 'default' uses the Oracle MySQL grammar, which is actively maintained and supports MySQL 8.0+ features. 'legacy' uses the Positive Technologies grammar for backward compatibility with existing deployments. | default | String |
| **decimalHandlingMode** (mysql) | Specify how DECIMAL and NUMERIC columns should be represented in change events, including: 'precise' (the default) uses java.math.BigDecimal to represent values, which are encoded in the change events using a binary representation and Kafka Connect’s 'org.apache.kafka.connect.data.Decimal' type; 'string' uses string to represent values; 'double' represents values using Java’s 'double', which may not offer the precision but will be far easier to use in consumers. | precise | String |
| **enableTimeAdjuster** (mysql) | The database allows the user to insert year value as either 2-digit or 4-digit. In case of two digit the value is automatically mapped into 1970 - 2069.false - delegates the implicit conversion to the database; true - (the default) Debezium makes the conversion. | true | boolean |
| **errorsMaxRetries** (mysql) | The maximum number of retries on connection errors before failing (-1 = no limit, 0 = disabled, > 0 = num of retries). | \-1 | int |
| **eventConvertingFailureHandlingMode** (mysql) | Specify how failures during converting of event should be handled, including: 'fail' throw an exception that the column of event conversion is failed with unmatched schema type, causing the connector to be stopped. it could need schema recovery to covert successfully; 'warn' (the default) the value of column of event that conversion failed will be null and be logged with warn level; 'skip' the value of column of event that conversion failed will be null and be logged with debug level. | warn | String |
| **eventDeserializationFailureHandlingMode** (mysql) | Specify how failures during deserialization of binlog events (i.e. when encountering a corrupted event) should be handled, including: 'fail' (the default) an exception indicating the problematic event and its binlog position is raised, causing the connector to be stopped; 'warn' the problematic event and its binlog position will be logged and the event will be skipped; 'ignore' the problematic event will be skipped. | fail | String |
| **eventProcessingFailureHandlingMode** (mysql) | Specify how failures during processing of events (i.e. when encountering a corrupted event) should be handled, including: 'fail' (the default) an exception indicating the problematic event and its position is raised, causing the connector to be stopped; 'warn' the problematic event and its position will be logged and the event will be skipped; 'ignore' the problematic event will be skipped. | fail | String |
| **executorShutdownTimeoutMs** (mysql) | The maximum time in milliseconds to wait for task executor to shut down. | 4s | long |
| **extendedHeadersEnabled** (mysql) | Enable/Disable Debezium context headers that provides essential metadata for tracking and identifying the source of CDC events in downstream processing systems. | true | boolean |
| **fieldNameAdjustmentMode** (mysql) | Specify how field names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **gtidIgnoreOnRecovery** (mysql) | Whether the connector should ignore GTID during recovery and restart from the binlog file and position instead. GTID mode on the server remains enabled, and GTID tracking resumes normally after recovery. | false | boolean |
| **gtidSourceExcludes** (mysql) | The source UUIDs used to exclude GTID ranges when determine the starting position in the MySQL server’s binlog. |  | String |
| **gtidSourceFilterDmlEvents** (mysql) | When set to true, only produce DML events for transactions that were written on the server with matching GTIDs defined by the `gtid.source.includes` or `gtid.source.excludes`, if they were specified. | true | boolean |
| **gtidSourceIncludes** (mysql) | The source UUIDs used to include GTID ranges when determine the starting position in the MySQL server’s binlog. |  | String |
| **guardrailCollectionsLimitAction** (mysql) | Specify the action to take when a guardrail collections limit is exceeded: 'warn' (the default) logs a warning message and continues processing; 'fail' stops the connector with an error. | warn | String |
| **guardrailCollectionsMax** (mysql) | The maximum number of collections or tables that can be captured by the connector. When this limit is exceeded, the action specified by 'guardrail.collections.limit.action' will be taken. Set to 0 to disable this guardrail. | 0 | int |
| **heartbeatActionQuery** (mysql) | The query executed with every heartbeat. |  | String |
| **heartbeatIntervalMs** (mysql) | Length of an interval in milli-seconds in in which the connector periodically sends heartbeat messages to a heartbeat topic. Use 0 to disable heartbeat messages. Disabled by default. | 0ms | int |
| **heartbeatTopicsPrefix** (mysql) | The prefix that is used to name heartbeat topics.Defaults to \_\_debezium-heartbeat. | \_\_debezium-heartbeat | String |
| **includeQuery** (mysql) | Whether the connector should include the original SQL query that generated the change event. Note: This option requires the database to be configured using the server option binlog\_rows\_query\_log\_events (MySQL) or binlog\_annotate\_row\_events (MariaDB) set to ON.Query will not be present for events generated from snapshot. WARNING: Enabling this option may expose tables or fields explicitly excluded or masked by including the original SQL statement in the change event. For this reason the default value is 'false'. | false | boolean |
| **includeSchemaChanges** (mysql) | Whether the connector should publish changes in the database schema to a Kafka topic with the same name as the database server ID. Each schema change will be recorded using a key that contains the database name and whose value include logical description of the new schema and optionally the DDL statement(s). The default is 'true'. This is independent of how the connector internally records database schema history. | true | boolean |
| **includeSchemaComments** (mysql) | Whether the connector parse table and column’s comment to metadata object. Note: Enable this option will bring the implications on memory usage. The number and size of ColumnImpl objects is what largely impacts how much memory is consumed by the Debezium connectors, and adding a String to each of them can potentially be quite heavy. The default is 'false'. | false | boolean |
| **inconsistentSchemaHandlingMode** (mysql) | Specify how binlog events that belong to a table missing from internal schema representation (i.e. internal representation is not consistent with database) should be handled, including: 'fail' (the default) an exception indicating the problematic event and its binlog position is raised, causing the connector to be stopped; 'warn' the problematic event and its binlog position will be logged and the event will be skipped; 'skip' the problematic event will be skipped. | fail | String |
| **incrementalSnapshotAllowSchemaChanges** (mysql) | Detect schema change during an incremental snapshot and re-select a current chunk to avoid locking DDLs. Note that changes to a primary key are not supported and can cause incorrect results if performed during an incremental snapshot. Another limitation is that if a schema change affects only columns' default values, then the change won’t be detected until the DDL is processed from the binlog stream. This doesn’t affect the snapshot events' values, but the schema of snapshot events may have outdated defaults. | false | boolean |
| **incrementalSnapshotChunkSize** (mysql) | The maximum size of chunk (number of documents/rows) for incremental snapshotting. | 1024 | int |
| **incrementalSnapshotWatermarkingStrategy** (mysql) | Specify the strategy used for watermarking during an incremental snapshot: 'insert\_insert' both open and close signal is written into signal data collection (default); 'insert\_delete' only open signal is written on signal data collection, the close will delete the relative open signal;. | INSERT\_INSERT | String |
| **legacySnapshotMaxThreads** (mysql) | When enabled, uses the legacy table-per-thread parallel snapshot algorithm. When set to false (the default), tables are split into chunks and processed across all snapshot threads, allowing for higher concurrency for snapshots. | false | boolean |
| **maxBatchSize** (mysql) | Maximum size of each batch of source records. Defaults to 2048. | 2048 | int |
| **maxQueueSize** (mysql) | Maximum size of the queue for change events read from the database log but not yet recorded or forwarded. Defaults to 8192, and should always be larger than the maximum batch size. | 8192 | int |
| **maxQueueSizeInBytes** (mysql) | Maximum size of the queue in bytes for change events read from the database log but not yet recorded or forwarded. Defaults to 0. Mean the feature is not enabled. | 0 | long |
| **memoryManagementSchemasClass** (mysql) | The fully-qualified class name of the storage implementation for schema metadata. The class must implement io.debezium.relational.TableMappingStorage of io.debezium.relational.TableSchema. Defaults to io.debezium.relational.ConcurrentMapTableMappingStorage for in-memory storage. | io.debezium.relational.ConcurrentMapTableMappingStorage | String |
| **memoryManagementTablesClass** (mysql) | The fully-qualified class name of the storage implementation for table metadata. The class must implement io.debezium.relational.TableMappingStorage of io.debezium.relational.Table. Defaults to io.debezium.relational.ConcurrentMapTableMappingStorage for in-memory storage. | io.debezium.relational.ConcurrentMapTableMappingStorage | String |
| **messageKeyColumns** (mysql) | A semicolon-separated list of expressions that match fully-qualified tables and column(s) to be used as message key. Each expression must match the pattern '\\{fully-qualified table name}:\\{key columns}', where the table names could be defined as (DB\_NAME.TABLE\_NAME) or (SCHEMA\_NAME.TABLE\_NAME), depending on the specific connector, and the key columns are a comma-separated list of columns representing the custom key. For any table without an explicit key configuration the table’s primary key column(s) will be used as message key. Example: dbserver1.inventory.orderlines:orderId,orderLineId;dbserver1.inventory.orders:id. |  | String |
| **minRowCountToStreamResults** (mysql) | The number of rows a table must contain to stream results rather than pull all into memory during snapshots. Defaults to 1,000. Use 0 to stream all results and completely avoid checking the size of each table. | 1000 | int |
| **notificationEnabledChannels** (mysql) | List of notification channels names that are enabled. |  | String |
| **notificationHttpAllowPrivateNetworks** (mysql) | When true, the SSRF guard permits notification URLs that resolve to loopback, site-local or link-local addresses (e.g. an in-cluster Service). Defaults to false so only public addresses are allowed. | false | boolean |
| **notificationHttpAuthorization** (mysql) | The complete value of the Authorization header sent with every HTTP notification request, e.g. 'Bearer {token}' or 'Basic {base64}'. Omitted when unset. |  | String |
| **notificationHttpRetries** (mysql) | Number of retries after the first failed HTTP notification delivery attempt. Terminal notifications (COMPLETED/ABORTED/SKIPPED) are always retried at least 3 times. | 2 | int |
| **notificationHttpTimeoutMs** (mysql) | Connect and read timeout, in milliseconds, for HTTP notification delivery. | 5s | int |
| **notificationHttpUrl** (mysql) | The URL to which notifications are POSTed as JSON. Required when 'http' is in the list of enabled channels. |  | String |
| **notificationSinkTopicName** (mysql) | The name of the topic for the notifications. This is required in case 'sink' is in the list of enabled channels. |  | String |
| **openlineageIntegrationConfigFilePath** (mysql) | Path to OpenLineage file configuration. See [https://openlineage.io/docs/client/java/configuration](https://openlineage.io/docs/client/java/configuration). | ./openlineage.yml | String |
| **openlineageIntegrationDatasetKafkaBootstrapServers** (mysql) | The Kafka bootstrap server address used as input/output namespace/. |  | String |
| **openlineageIntegrationEnabled** (mysql) | Enable Debezium to emit data lineage metadata through OpenLineage API. | false | boolean |
| **openlineageIntegrationJobDescription** (mysql) | The job’s description emitted by Debezium. | Debezium change data capture job | String |
| **openlineageIntegrationJobNamespace** (mysql) | The job’s namespace emitted by Debezium. |  | String |
| **openlineageIntegrationJobOwners** (mysql) | The job’s owners emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **openlineageIntegrationJobTags** (mysql) | The job’s tags emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **pollIntervalMs** (mysql) | Time to wait for new change events to appear after receiving no events, given in milliseconds. Defaults to 500 ms. Values will be capped at 5000 ms. | 500ms | long |
| **postProcessors** (mysql) | Optional list of post processors. The processors are defined using '\\{post.processor.prefix}.type' config option and configured using options '\\{post.processor.prefix}.{option}'. |  | String |
| **provideTransactionMetadata** (mysql) | Enables transaction metadata extraction together with event counting. | false | boolean |
| **queryFetchSize** (mysql) | The maximum number of records that should be loaded into memory while streaming. A value of '0' uses the default JDBC fetch size. | 0 | int |
| **realHandlingMode** (mysql) | Specify how REAL columns should be represented in change events, including: 'float' represents values using single-precision (32-bit) floating-point values; 'double' (the default) represents values using double-precision (64-bit) floating-point values. | double | String |
| **resolveCreateTableLikeSchema** (mysql) | When a CREATE TABLE …​ LIKE statement reference a table whose schema is not in the internal cache(e.g., excluded by table filters), automatically fetch the reference table’s schema via SHOW CREATE TABLE and retry DDL parsing. Default: false. | false | boolean |
| **retriableRestartConnectorWaitMs** (mysql) | Time to wait before restarting connector after retriable exception occurs. Defaults to 10000ms. | 10s | long |
| **schemaHistoryInternal** (mysql) | The name of the SchemaHistory class that should be used to store and recover database schema changes. The configuration properties for the history are prefixed with the 'schema.history.internal.' string. | io.debezium.storage.file.history.FileSchemaHistory | String |
| **schemaHistoryInternalFileFilename** (mysql) | The path to the file that will be used to record the database schema history. |  | String |
| **schemaHistoryInternalMemoryOptimization** (mysql) | Controls how Debezium deduplicates identical schema objects (tables, columns, attributes) in memory using an interner. | off | String |
| **schemaHistoryInternalSkipUnparseableDdl** (mysql) | Controls the action Debezium will take when it meets a DDL statement in binlog, that it cannot parse.By default the connector will stop operating but by changing the setting it can ignore the statements which it cannot parse. If skipping is enabled then Debezium can miss metadata changes. | false | boolean |
| **schemaHistoryInternalStoreOnlyCapturedDatabasesDdl** (mysql) | Controls what DDL will Debezium store in database schema history. By default (false) Debezium will store all incoming DDL statements. If set to true, then only DDL that manipulates a table from captured schema/database will be stored. | false | boolean |
| **schemaHistoryInternalStoreOnlyCapturedTablesDdl** (mysql) | Controls what DDL will Debezium store in database schema history. By default (false) Debezium will store all incoming DDL statements. If set to true, then only DDL that manipulates a captured table will be stored. | false | boolean |
| **schemaNameAdjustmentMode** (mysql) | Specify how schema names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **signalDataCollection** (mysql) | The name of the data collection that is used to send signals/commands to Debezium. For multi-partition mode connectors, multiple signal data collections can be specified as a comma-separated list. Signaling is disabled when not set. |  | String |
| **signalDataCollectionValidationEnabled** (mysql) | Enables validation of 'signal.data.collection': existence, accepted shape, and (where applicable) column count and sizing. | false | boolean |
| **signalEmitFailureBackoffMs** (mysql) | Duration to sleep for after encountering an error emitting a window event, given in milliseconds. Defaults to 10 seconds. | 10s | long |
| **signalEmitFailureMaxRetries** (mysql) | The maximum number of retries after encountering an error emitting a window event (-1 = no limit, 0 = disabled, > 0 = num of retries). Defaults to 0. | 0 | int |
| **signalEnabledChannels** (mysql) | List of channels names that are enabled. Source channel is enabled by default. | source | String |
| **signalPollIntervalMs** (mysql) | Interval for looking for new signals in registered channels, given in milliseconds. Defaults to 5 seconds. | 5s | long |
| **skipMessagesWithoutChange** (mysql) | Enable to skip publishing messages when there is no change in included columns.This would essentially filter messages to be sent when there is no change in columns included as per column.include.list/column.exclude.list.For Postgres - this would require REPLICA IDENTITY of table to be FULL. | false | boolean |
| **skippedOperations** (mysql) | The comma-separated list of operations to skip during streaming, defined as: 'c' for inserts/create; 'u' for updates; 'd' for deletes, 't' for truncates, and 'none' to indicate nothing skipped. By default, only truncate operations will be skipped. | t | String |
| **snapshotDelayMs** (mysql) | A delay period before a snapshot will begin, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **snapshotFetchSize** (mysql) | The maximum number of records that should be loaded into memory while performing a snapshot. |  | int |
| **snapshotIncludeCollectionList** (mysql) | This setting must be set to specify a list of tables/collections whose snapshot must be taken on creating or restarting the connector. |  | String |
| **snapshotLockingMode** (mysql) | Controls how long the connector holds onto the global read lock while it is performing a snapshot. The default is 'minimal', which means the connector holds the global read lock (and thus prevents any updates) for just the initial portion of the snapshot while the database schemas and other metadata are being read. The remaining work in a snapshot involves selecting all rows from each table, and this can be done using the snapshot process' REPEATABLE READ transaction even when the lock is no longer held and other operations are updating the database. However, in some cases it may be desirable to block all writes for the entire duration of the snapshot; in such cases set this property to 'extended'. Using a value of 'none' will prevent the connector from acquiring any table locks during the snapshot process. This mode can only be used in combination with snapshot.mode values of 'schema\_only' or 'schema\_only\_recovery' and is only safe to use if no schema changes are happening while the snapshot is taken. | minimal | String |
| **snapshotLockTimeoutMs** (mysql) | The maximum number of millis to wait for table locks at the beginning of a snapshot. If locks cannot be acquired in this time frame, the snapshot will be aborted. Defaults to 10 seconds. | 10s | long |
| **snapshotMaxThreads** (mysql) | The maximum number of threads used to perform the snapshot. Defaults to 1. | 1 | int |
| **snapshotMaxThreadsMultiplier** (mysql) | The factor used to scale the number of snapshot chunks per table. The default behavior is to take 'row\_count/snapshot.max.threads' to compute the number of rows per chunks. This may not be ideal for larger tables, and using the multiplier, the formula is adjusted to increase the number of chunks by using 'row\_count/(snapshot.max.threads \* snapshot.max.threads.multiplier). | 1 | int |
| **snapshotMode** (mysql) | The criteria for running a snapshot upon startup of the connector. Select one of the following snapshot options: 'when\_needed': On startup, the connector runs a snapshot if one is needed.; 'schema\_only': If the connector does not detect any offsets for the logical server name, it runs a snapshot that captures only the schema (table structures), but not any table data. After the snapshot completes, the connector begins to stream changes from the binlog.; 'schema\_only\_recovery': The connector performs a snapshot that captures only the database schema history. The connector then transitions back to streaming. Use this setting to restore a corrupted or lost database schema history topic. Do not use if the database schema was modified after the connector stopped.; 'initial' (default): If the connector does not detect any offsets for the logical server name, it runs a snapshot that captures the current full state of the configured tables. After the snapshot completes, the connector begins to stream changes from the binlog.; 'initial\_only': The connector performs a snapshot as it does for the 'initial' option, but after the connector completes the snapshot, it stops, and does not stream changes from the binlog. | initial | String |
| **snapshotModeConfigurationBasedSnapshotData** (mysql) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnDataError** (mysql) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnSchemaError** (mysql) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotSchema** (mysql) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedStartStream** (mysql) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the stream should start or not after snapshot. | false | boolean |
| **snapshotModeCustomName** (mysql) | When 'snapshot.mode' is set as custom, this setting must be set to specify a the name of the custom implementation provided in the 'name()' method. The implementations must implement the 'Snapshotter' interface and is called on each app boot to determine whether to do a snapshot. |  | String |
| **snapshotQueryMode** (mysql) | Controls query used during the snapshot. | select\_all | String |
| **snapshotQueryModeCustomName** (mysql) | When 'snapshot.query.mode' is set as custom, this setting must be set to specify a the name of the custom implementation provided in the 'name()' method. The implementations must implement the 'SnapshotterQuery' interface and is called to determine how to build queries during snapshot. |  | String |
| **snapshotSelectStatementOverrides** (mysql) | This property contains a comma-separated list of fully-qualified tables (DB\_NAME.TABLE\_NAME) or (SCHEMA\_NAME.TABLE\_NAME), depending on the specific connectors. Select statements for the individual tables are specified in further configuration properties, one for each table, identified by the id 'snapshot.select.statement.overrides.\[DB\_NAME\].\[TABLE\_NAME\]' or 'snapshot.select.statement.overrides.\[SCHEMA\_NAME\].\[TABLE\_NAME\]', respectively. The value of those properties is the select statement to use when retrieving data from the specific table during snapshotting. A possible use case for large append-only tables is setting a specific point where to start (resume) snapshotting, in case a previous snapshotting was interrupted. |  | String |
| **snapshotTablesOrderByRowCount** (mysql) | Controls the order in which tables are processed in the initial snapshot. A `descending` value will order the tables by row count descending. A `ascending` value will order the tables by row count ascending. A value of `disabled` (the default) will disable ordering by row count. | disabled | String |
| **sourceinfoStructMaker** (mysql) | The name of the SourceInfoStructMaker class that returns SourceInfo schema and struct. | io.debezium.connector.mysql.MySqlSourceInfoStructMaker | String |
| **statisticsMetricsEnabled** (mysql) | Enable to collect various kind of statistics, like latencies in record processing, and derived data like quantiles. By default collecting statistics is enabled. | true | boolean |
| **streamingDelayMs** (mysql) | A delay period after the snapshot is completed and the streaming begins, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **tableExcludeList** (mysql) | A comma-separated list of regular expressions that match the fully-qualified names of tables to be excluded from monitoring. |  | String |
| **tableFilterExcludedCacheSize** (mysql) | The maximum number of excluded tables whose filter decision is cached. Beyond it the least recently used decisions are evicted and evaluated again when asked for. The default of 0 keeps every decision, which is fastest, but takes memory in proportion to the number of excluded tables on the server. | 0 | int |
| **tableIgnoreBuiltin** (mysql) | Flag specifying whether built-in tables should be ignored. | true | boolean |
| **tableIncludeList** (mysql) | The tables for which changes are to be captured. |  | String |
| **timePrecisionMode** (mysql) | Time, date and timestamps can be represented with different kinds of precisions, including: 'adaptive\_time\_microseconds': the precision of date and timestamp values is based the database column’s precision; but time fields always use microseconds precision; 'connect': always represents time, date and timestamp values using Kafka Connect’s built-in representations for Time, Date, and Timestamp, which uses millisecond precision regardless of the database columns' precision; 'isostring': represents time, date, and datetime values as ISO-8601 formatted strings at the UTC time zone; 'structured': represents time, date, timestamp, and datetime values as Kafka Connect structs with separate calendar and clock components. | adaptive\_time\_microseconds | String |
| **tombstonesOnDelete** (mysql) | Whether delete operations should be represented by a delete event and a subsequent tombstone event (true) or only by a delete event (false). Emitting the tombstone event (the default behavior) allows Kafka to completely delete all events pertaining to the given key once the source record got deleted. | false | boolean |
| **topicNamingStrategy** (mysql) | The name of the TopicNamingStrategy class that should be used to determine the topic name for data change, schema change, transaction, heartbeat event etc. | io.debezium.schema.SchemaTopicNamingStrategy | String |
| **topicPrefix** (mysql) | **Required** Topic prefix that identifies and provides a namespace for the particular database server/cluster is capturing changes. The topic prefix should be unique across all other connectors, since it is used as a prefix for all Kafka topic names that receive events emitted by this connector. Only alphanumeric characters, hyphens, dots and underscores must be accepted. |  | String |
| **transactionMetadataFactory** (mysql) | Class to make transaction context & transaction struct/schemas. | io.debezium.pipeline.txmetadata.DefaultTransactionMetadataFactory | String |
| **unavailableValuePlaceholder** (mysql) | Specify the constant that will be provided by Debezium to indicate that the original value is unavailable and not provided by the database. If starts with 'hex:' prefix it is expected that the rest of the string represents hexadecimal encoded octets. | \_\_debezium\_unavailable\_value | String |
| **useNongracefulDisconnect** (mysql) | Whether to use `socket.setSoLinger(true, 0)` when BinaryLogClient keepalive thread triggers a disconnect for a stale connection. | false | boolean |

## Message Headers

The Debezium MySQL Connector component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDebeziumSourceMetadata** (consumer) Constant: [`HEADER_SOURCE_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mysql/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_SOURCE_METADATA) | The source block of the change event as a Map: the connector name, the database, schema and table names, the position in the database log, and so on. Its fields depend on the connector, see the Debezium documentation of the connector. |  | Map |
| **CamelDebeziumIdentifier** (consumer) Constant: [`HEADER_IDENTIFIER`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mysql/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_IDENTIFIER) | The Kafka topic name that Debezium gives the event: for a row change the topic prefix, the database or schema name and the table name, for example dbserver1.inventory.customers. |  | String |
| **CamelDebeziumKey** (consumer) Constant: [`HEADER_KEY`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mysql/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_KEY) | The key of the event as a Kafka Connect Struct, usually the primary key columns of the row. Null for a table without a primary key. |  | Struct |
| **CamelDebeziumOperation** (consumer) Constant: [`HEADER_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mysql/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_OPERATION) | The operation of the change event: c for create (insert), u for update, d for delete, r for a read of a snapshot, and t (truncate) or m (message) on the connectors that send them. Not set for an event without an operation, such as a schema change event. |  | String |
| **CamelDebeziumTimestamp** (consumer) Constant: [`HEADER_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mysql/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_TIMESTAMP) | The time in milliseconds since the epoch at which the connector processed the event, from the system clock of its JVM (the ts\_ms field of the event). Also set as the CamelMessageTimestamp header. |  | Long |
| **CamelDebeziumBefore** (consumer) Constant: [`HEADER_BEFORE`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mysql/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_BEFORE) | The row before the change as a Kafka Connect Struct, for an update or a delete when the connector provides it. Null for an insert and a snapshot read. |  | Struct |
| **CamelDebeziumDdlSQL** (consumer) Constant: [`HEADER_DDL_SQL`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mysql/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_DDL_SQL) | The DDL statement of a schema change event. Not set for a row change. |  | String |

## Message Body

The message body at each side of the Debezium MySQL Connector component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` or `null` (`org.apache.kafka.connect.data.Struct`) | The row after the change as a Kafka Connect Struct, which converts to a Map: convert it before a marshal, as its toString is not JSON. No body for a delete, a tombstone or a schema change event; the operation, the key, the row before the change and the DDL are in headers.
Not known when `additionalProperties` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).