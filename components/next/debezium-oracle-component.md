# Debezium Oracle Connector

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Your route gets a message for each row that is added, changed or deleted in an Oracle database. Debezium reads the redo logs of Oracle for this, with LogMiner.

-   **Category**: Database
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 3.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/debezium-oracle.md), [Quarkus](../../camel-quarkus/next/reference/extensions/debezium-oracle.md) (JVM and native)
-   **Secrets**: [`databasePassword`](#_endpoint_query_option_databasePassword), [`notificationHttpAuthorization`](#_endpoint_query_option_notificationHttpAuthorization)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-debezium-oracle</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-debezium-oracle-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-debezium-oracle</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-debezium-oracle` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (178) | [Component Options](#_generated_component) (177) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

> **Tip**
> The page [Debezium](debezium-summary.md) is the same for all databases: what is in the message, how to get JSON, where the position is saved, and what happens when something goes wrong. Read it first.

## Example

This route writes each change of the table `ORDERS` in the schema `SHOP` into the log:

**Java**

```java
from("debezium-oracle:orders?tableIncludeList=SHOP.ORDERS"
    + "&offsetStorageFileName=data/orders.dat"
    + "&schemaHistoryInternalFileFilename=data/orders-history.dat")
    .log("${header.CamelDebeziumOperation}: ${body}");
```

**XML**

```xml
<route>
  <from uri="debezium-oracle:orders?tableIncludeList=SHOP.ORDERS&amp;
             offsetStorageFileName=data/orders.dat&amp;
             schemaHistoryInternalFileFilename=data/orders-history.dat"/>
  <log message="${header.CamelDebeziumOperation}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: debezium-oracle:orders
      parameters:
        tableIncludeList: SHOP.ORDERS
        offsetStorageFileName: data/orders.dat
        schemaHistoryInternalFileFilename: data/orders-history.dat
      steps:
        - log:
            message: "${header.CamelDebeziumOperation}: ${body}"
```

How to connect goes into `application.properties`:

```properties
camel.component.debezium-oracle.database-hostname = localhost
camel.component.debezium-oracle.database-port = 1521
camel.component.debezium-oracle.database-dbname = ORCLCDB
camel.component.debezium-oracle.database-pdb-name = ORCLPDB1
camel.component.debezium-oracle.database-user = c##dbzuser
camel.component.debezium-oracle.database-password = {{env:DB_PASSWORD}}
camel.component.debezium-oracle.topic-prefix = shop
camel.component.debezium-oracle.include-schema-changes = false
```

-   `databaseDbname` is the container database, and `databasePdbName` the pluggable database with your tables. Leave out the second one when your Oracle has no pluggable databases.
    
-   Write the names in capital letters, as Oracle does.
    
-   In Oracle Database Free, the two names are `FREE` and `FREEPDB1`.
    

## Prepare the Database

This needs an administrator. There are three steps:

1.  Oracle must keep its old redo logs. This is the _archive log mode_, and the database must be restarted to switch it on.
    
2.  Oracle must write all columns of your table into the log:
    
    ```sql
    ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
    ALTER TABLE SHOP.ORDERS ADD SUPPLEMENTAL LOG DATA (ALL) COLUMNS;
    ```
    
3.  Debezium needs a user of its own, with a long list of rights for LogMiner. At the first start, it creates the small table `LOG_MINING_FLUSH` for itself.
    

Debezium has the [commands for all three steps](https://debezium.io/documentation/reference/3.8/connectors/oracle.html#setting-up-oracle), also for Oracle on AWS RDS.

> **Note**
> Debezium does not read tables of the users `SYS` and `SYSTEM`. Put your table into a schema of its own, also for a test.

## The Files

Debezium saves its position in the file of `offsetStorageFileName`, and the history of the tables in the file of `schemaHistoryInternalFileFilename`. Keep both of them, also in a container. The folder must exist before you start. See [Where the Position Is Saved](debezium-summary.md#_where_the_position_is_saved) for what happens when they are lost, and for how to use Kafka instead.

## Good to Know

-   You get a change after the transaction was committed.
    
-   Your application must not be stopped for longer than Oracle keeps the archived logs.
    
-   `databaseConnectionAdapter` changes how Debezium reads the log. The default is `LogMiner`, which is part of Oracle. `XStream` needs an extra license of Oracle.
    
-   Columns of the types `CLOB` and `BLOB` are not read, unless you set `lobEnabled=true`.
    
-   The JDBC driver comes with the component.
    
-   Debezium explains all the details, such as the type of each column, on its page for [Oracle](https://debezium.io/documentation/reference/3.8/connectors/oracle.html).
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Debezium Oracle Connector endpoint is configured using URI syntax:

```
debezium-oracle:name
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
| **breakOnFirstError** (consumer) | Whether to stop at a change event that the route failed to process, without saving its position. The Debezium engine then stops with a failure. With restartOnFailure, a new engine gets the same event again after restartDelay, so an event that always fails is tried again and again, and the events after it wait. Without it, the route receives no more events until it is restarted, and then gets the same event again. An exception that the error handler has handled, such as by a dead letter channel, is not a failure. When false, the exception handler gets the exception, and the consumer continues with the next event. | false | boolean |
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
| **archiveDestinationName** (oracle) | Sets the specific archive log destination as the source for reading archive logs.When not set, the connector will automatically select the first LOCAL and VALID destination. |  | String |
| **archiveLogHours** (oracle) | The number of hours in the past from SYSDATE to mine archive logs. Using 0 mines all available archive logs. | 0 | long |
| **binaryHandlingMode** (oracle) | Specify how binary (blob, binary, etc.) columns should be represented in change events, including: 'bytes' represents binary data as byte array (default); 'base64' represents binary data as base64-encoded string; 'base64-url-safe' represents binary data as base64-url-safe-encoded string; 'hex' represents binary data as hex-encoded (base16) string. | bytes | String |
| **captureMode** (oracle) | Specifies the capture mode used to capture streaming changes from Oracle’primary' (the default) captures changes from the primary, specified by database.\* configurations, 'physical\_standby' captures changes from a read-only physical standby, specified by secondary.\* configurations, 'downstream' captures changes from a downstream real-time mining database, specified by secondary.\* configurations. | primary | String |
| **columnExcludeList** (oracle) | Regular expressions matching columns to exclude from change events. |  | String |
| **columnIncludeList** (oracle) | Regular expressions matching columns to include in change events. |  | String |
| **columnPropagateSourceType** (oracle) | A comma-separated list of regular expressions matching fully-qualified names of columns that adds the columns original type and original length as parameters to the corresponding field schemas in the emitted change records. |  | String |
| **connectionValidationTimeoutMs** (oracle) | The maximum time in milliseconds to wait for connection validation to complete. Defaults to 60 seconds. | 1m | long |
| **converters** (oracle) | Optional list of custom converters that would be used instead of default ones. The converters are defined using '\\{converter.prefix}.type' config option and configured using options '\\{converter.prefix}.{option}'. |  | String |
| **customMetricTags** (oracle) | A comma-separated list of key-value pairs that are appended to the MBean object name. Keys must be valid JMX ObjectName property keys. For example: k1=v1,k2=v2. |  | String |
| **customSanitizePattern** (oracle) | Regular expression identifying configuration keys whose values should be masked. When set, this custom pattern replaces Debeziums default password masking pattern. | .\*secret$|.\*password$|.\*token$|.\*sasl\\.jaas\\.config$|.\*basic\\.auth\\.user\\.info|.\*registry\\.auth\\.client-secret|.\*credentials\\.json$|.\*connectionstring$|.\*connection\\.string$|.\*authorization$ | String |
| **databaseConnectionAdapter** (oracle) | The adapter to use when capturing changes from the database. Options include: 'LogMiner': (the default) to capture changes using native Oracle LogMiner with buffered transactions; 'LogMiner\_Unbuffered': to capture changes using native Oracle LogMiner without buffering; 'XStream': to capture changes using Oracle XStreams; 'OLR': to capture changes using OpenLogReplicator. | LogMiner | String |
| **databaseDbname** (oracle) | The name of the database from which the connector should capture changes. |  | String |
| **databaseExcludeList** (oracle) | A comma-separated list of regular expressions that match database names to be excluded from monitoring. |  | String |
| **databaseHostname** (oracle) | Resolvable hostname or IP address of the database server. |  | String |
| **databaseIncludeList** (oracle) | The databases for which changes are to be captured. |  | String |
| **databasePassword** (oracle) | **Required** Password of the database user to be used when connecting to the database. |  | String |
| **databasePdbName** (oracle) | Name of the pluggable database when working with a multi-tenant set-up. The CDB name must be given via database.dbname in this case. |  | String |
| **databasePort** (oracle) | Port of the database server. | 1528 | int |
| **databaseQueryTimeoutMs** (oracle) | Time to wait for a query to execute, given in milliseconds. Defaults to 600 seconds (600,000 ms); zero means there is no limit. | 10m | int |
| **databaseUrl** (oracle) | Complete JDBC URL as an alternative to specifying hostname, port and database provided as a way to support alternative connection scenarios. |  | String |
| **databaseUser** (oracle) | Name of the database user to be used when connecting to the database. |  | String |
| **datatypePropagateSourceType** (oracle) | A comma-separated list of regular expressions matching the database-specific data type names that adds the data type’s original type and original length as parameters to the corresponding field schemas in the emitted change records. |  | String |
| **decimalHandlingMode** (oracle) | Specify how DECIMAL and NUMERIC columns should be represented in change events, including: 'precise' (the default) uses java.math.BigDecimal to represent values, which are encoded in the change events using a binary representation and Kafka Connect’s 'org.apache.kafka.connect.data.Decimal' type; 'string' uses string to represent values; 'double' represents values using Java’s 'double', which may not offer the precision but will be far easier to use in consumers. | precise | String |
| **errorsMaxRetries** (oracle) | The maximum number of retries on connection errors before failing (-1 = no limit, 0 = disabled, > 0 = num of retries). | \-1 | int |
| **eventConvertingFailureHandlingMode** (oracle) | Specify how failures during converting of event should be handled, including: 'fail' throw an exception that the column of event conversion is failed with unmatched schema type, causing the connector to be stopped. it could need schema recovery to covert successfully; 'warn' (the default) the value of column of event that conversion failed will be null and be logged with warn level; 'skip' the value of column of event that conversion failed will be null and be logged with debug level. | warn | String |
| **eventProcessingFailureHandlingMode** (oracle) | Specify how failures during processing of events (i.e. when encountering a corrupted event) should be handled, including: 'fail' (the default) an exception indicating the problematic event and its position is raised, causing the connector to be stopped; 'warn' the problematic event and its position will be logged and the event will be skipped; 'ignore' the problematic event will be skipped. | fail | String |
| **executorShutdownTimeoutMs** (oracle) | The maximum time in milliseconds to wait for task executor to shut down. | 4s | long |
| **extendedHeadersEnabled** (oracle) | Enable/Disable Debezium context headers that provides essential metadata for tracking and identifying the source of CDC events in downstream processing systems. | true | boolean |
| **fieldNameAdjustmentMode** (oracle) | Specify how field names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **guardrailCollectionsLimitAction** (oracle) | Specify the action to take when a guardrail collections limit is exceeded: 'warn' (the default) logs a warning message and continues processing; 'fail' stops the connector with an error. | warn | String |
| **guardrailCollectionsMax** (oracle) | The maximum number of collections or tables that can be captured by the connector. When this limit is exceeded, the action specified by 'guardrail.collections.limit.action' will be taken. Set to 0 to disable this guardrail. | 0 | int |
| **heartbeatActionQuery** (oracle) | The query executed with every heartbeat. |  | String |
| **heartbeatIntervalMs** (oracle) | Length of an interval in milli-seconds in in which the connector periodically sends heartbeat messages to a heartbeat topic. Use 0 to disable heartbeat messages. Disabled by default. | 0ms | int |
| **heartbeatTopicsPrefix** (oracle) | The prefix that is used to name heartbeat topics.Defaults to \_\_debezium-heartbeat. | \_\_debezium-heartbeat | String |
| **includeSchemaChanges** (oracle) | Whether the connector should publish changes in the database schema to a Kafka topic with the same name as the database server ID. Each schema change will be recorded using a key that contains the database name and whose value include logical description of the new schema and optionally the DDL statement(s). The default is 'true'. This is independent of how the connector internally records database schema history. | true | boolean |
| **includeSchemaComments** (oracle) | Whether the connector parse table and column’s comment to metadata object. Note: Enable this option will bring the implications on memory usage. The number and size of ColumnImpl objects is what largely impacts how much memory is consumed by the Debezium connectors, and adding a String to each of them can potentially be quite heavy. The default is 'false'. | false | boolean |
| **incrementalSnapshotAllowSchemaChanges** (oracle) | Detect schema change during an incremental snapshot and re-select a current chunk to avoid locking DDLs. Note that changes to a primary key are not supported and can cause incorrect results if performed during an incremental snapshot. Another limitation is that if a schema change affects only columns' default values, then the change won’t be detected until the DDL is processed from the binlog stream. This doesn’t affect the snapshot events' values, but the schema of snapshot events may have outdated defaults. | false | boolean |
| **incrementalSnapshotChunkSize** (oracle) | The maximum size of chunk (number of documents/rows) for incremental snapshotting. | 1024 | int |
| **incrementalSnapshotWatermarkingStrategy** (oracle) | Specify the strategy used for watermarking during an incremental snapshot: 'insert\_insert' both open and close signal is written into signal data collection (default); 'insert\_delete' only open signal is written on signal data collection, the close will delete the relative open signal;. | INSERT\_INSERT | String |
| **intervalHandlingMode** (oracle) | Specify how INTERVAL columns should be represented in change events, including: 'string' represents values as an exact ISO formatted string; 'numeric' (default) represents values using the inexact conversion into microseconds. | numeric | String |
| **legacyDecimalHandlingStrategy** (oracle) | Uses the legacy decimal handling behavior before DBZ-7882. | false | boolean |
| **legacySnapshotMaxThreads** (oracle) | When enabled, uses the legacy table-per-thread parallel snapshot algorithm. When set to false (the default), tables are split into chunks and processed across all snapshot threads, allowing for higher concurrency for snapshots. | false | boolean |
| **lobEnabled** (oracle) | When set to 'false', the default, LOB fields will not be captured nor emitted. When set to 'true', the connector will capture LOB fields and emit changes for those fields like any other column type. | false | boolean |
| **logMiningArchiveLogOnlyMode** (oracle) | When set to 'false', the default, the connector will mine both archive log and redo logs to emit change events. When set to 'true', the connector will only mine archive logs. There are circumstances where its advantageous to only mine archive logs and accept latency in event emission due to frequent revolving redo logs. | false | boolean |
| **logMiningArchiveLogOnlyScnPollIntervalMs** (oracle) | The interval in milliseconds to wait between polls checking to see if the SCN is in the archive logs. | 10s | long |
| **logMiningBufferChunkSize** (oracle) | The size in bytes of the chunks in which the transaction buffer stores the redo SQL and other values of the consecutive events of a transaction. A full chunk is compressed as log.mining.buffer.compression specifies, and stored on the heap for the memory buffer type, or in the events cache for the Ehcache and Infinispan buffer types. | 65536 | int |
| **logMiningBufferCompression** (oracle) | Specifies how the transaction buffer compresses a payload chunk once it is full. Compression reduces the space that a transaction’s redo SQL occupies, on the heap or in the events cache, at the cost of compressing each chunk while mining and decompressing it when the transaction commits. lz4 - Chunks are compressed with LZ4. none - Chunks are not compressed, for use where space is plentiful or the stored data does not compress well. | lz4 | String |
| **logMiningBufferDeferredTransactionRetentionMs** (oracle) | Duration in milliseconds to retain deferred transaction metadata for transactions that never emit a DML event. By default, deferred transaction metadata is retained for 24 hours. This is independent of log.mining.transaction.retention.ms which governs cached transactions with events. | 1d | long |
| **logMiningBufferDeferredTransactionStart** (oracle) | Controls whether transaction start events are deferred when using buffered LogMiner. When enabled, transaction start events are stored in a lightweight metadata map. Transactions are only promoted to the transaction cache when a DML event is observed. The mining window is not pinned by transactions, allowing a block-by-block sliding window. | false | boolean |
| **logMiningBufferDropOnStop** (oracle) | When set to true the underlying buffer cache is not retained when the connector is stopped. When set to false (the default), the buffer cache is left in place when the connector stops, and the connector clears it when it starts again. | false | boolean |
| **logMiningBufferEhcacheEventsConfig** (oracle) | Specifies the inner body the Ehcache 'cache' tag for the events cache, but should not include the 'key-type' nor the 'value-type' attributes as these are managed by Debezium. |  | String |
| **logMiningBufferEhcacheGlobalConfig** (oracle) | Specifies any Ehcache global configurations such as services or persistence. This cannot include 'cache' nor 'default-serializers' tags as these are managed by Debezium. |  | String |
| **logMiningBufferGrowthMax** (oracle) | The most event slots by which the transaction buffer grows the per-event arrays of a transaction at a time. The arrays double until a step reaches this value and grow by this value from then on, which bounds the unused slots of a large transaction. Every buffer type keeps these arrays on the heap. The arrays are copied each time they grow, so a lower value copies the events of a large transaction more often. The value must be at least 1024. | 65536 | int |
| **logMiningBufferInfinispanCacheEvents** (oracle) | Specifies the XML configuration for the Infinispan 'events' cache. |  | String |
| **logMiningBufferInfinispanCacheGlobal** (oracle) | Specifies the XML configuration for the Infinispan 'global' configuration. |  | String |
| **logMiningBufferMemoryLegacyTransactionStart** (oracle) | Controls whether transaction start events are deferred when using buffered LogMiner. When enabled, transaction start events are stored in a lightweight metadata map. Transactions are only promoted to the transaction cache when a DML event is observed. The mining window is not pinned by transactions, allowing a block-by-block sliding window. | false | boolean |
| **logMiningBufferRereadTransactions** (oracle) | Controls whether each mining step re-reads buffered transactions from the start of the oldest in-flight transaction while the transaction buffer is not empty. When enabled (the default), changes that LogMiner returns after a mining step with a lower SCN than rows already read are captured. When disabled, the read position advances to the last processed SCN when 'lob.enabled' is false or when 'log.mining.buffer.deferred.transaction.start' is enabled, which reduces re-reads but can silently lose changes to tables with out-of-line LOB or XML columns. | true | boolean |
| **logMiningBufferTrackClientId** (oracle) | This controls whether the 'CLIENT\_ID' column values are tracked. When set to true (the default), the 'CLIENT\_ID' values are buffered and provided in events when available. When set to false, the 'CLIENT\_ID' column is excluded from the LogMiner query and its values are not buffered, reducing both the memory footprint and query bandwidth. | true | boolean |
| **logMiningBufferTrackCommitTimestamp** (oracle) | This controls whether the 'COMMIT\_TIMESTAMP' column values are tracked. When set to true (the default), the 'COMMIT\_TIMESTAMP' values are buffered and provided in events when available. When set to false, the 'COMMIT\_TIMESTAMP' column is excluded from the LogMiner query and its values are not buffered, reducing both the memory footprint and query bandwidth. | true | boolean |
| **logMiningBufferTrackRsId** (oracle) | This controls whether the 'RS\_ID' column values are tracked. When set to true (the default), the 'RS\_ID' values are buffered and provided in events when available. When set to false, the 'RS\_ID' column is excluded from the LogMiner query and its values are not buffered, reducing both the memory footprint and query bandwidth. | true | boolean |
| **logMiningBufferTrackStartTimestamp** (oracle) | This controls whether the 'START\_TIMESTAMP' column values are tracked. When set to true (the default), the 'START\_TIMESTAMP' values are buffered and provided in events when available. When set to false, the 'START\_TIMESTAMP' column is excluded from the LogMiner query and its values are not buffered, reducing both the memory footprint and query bandwidth. | true | boolean |
| **logMiningBufferTrackUsername** (oracle) | This controls whether the 'USERNAME' column values are tracked. When set to true (the default), the 'USERNAME' values are buffered and provided in events when available. When set to false, the 'USERNAME' column is excluded from the LogMiner query and its values are not buffered, reducing both the memory footprint and query bandwidth. | true | boolean |
| **logMiningBufferTransactionEventsThreshold** (oracle) | The number of events a transaction can include before the transaction is discarded. This is useful for managing buffer memory and/or space when dealing with very large transactions. Changes undone by a rollback to a savepoint count toward the threshold until the transaction commits. Defaults to 0, meaning that no threshold is applied and transactions can have unlimited events. | 0 | long |
| **logMiningBufferType** (oracle) | The buffer type controls how the connector manages buffering transaction data. memory - Uses the JVM process' heap to buffer all transaction data. infinispan\_embedded - This option uses an embedded Infinispan cache to buffer transaction data and persist it to disk. infinispan\_remote - This option uses a remote Infinispan cluster to buffer transaction data and persist it to disk. ehcache - Use ehcache in embedded mode to buffer transaction data and persist it to disk. | memory | String |
| **logMiningClientidExcludeList** (oracle) | Comma separated list of client ids to exclude from LogMiner query. |  | String |
| **logMiningClientidIncludeList** (oracle) | Comma separated list of client ids to include from LogMiner query. |  | String |
| **logMiningFlushTableName** (oracle) | The name of the flush table used by the connector, defaults to LOG\_MINING\_FLUSH. | LOG\_MINING\_FLUSH | String |
| **logMiningIncludeRedoSql** (oracle) | When enabled, the transaction log REDO SQL will be included in the source information block. | false | boolean |
| **logMiningLogCountGrowthMax** (oracle) | Specifies the maximum number of logs per redo thread the mining window grows to automatically when a long-running transaction holds the window start in place. Defaults to 4. A 'log.mining.log.count.min' above this value takes precedence. The mining window may exceed this count when re-covering previously mined logs; the value bounds automatic growth, not the window itself. | 4 | int |
| **logMiningLogCountMin** (oracle) | Specifies the minimum number of logs to mine per redo thread. Setting this to 0 disables the cap, and all available logs are mined in a single pass. | 2 | int |
| **logMiningPathDictionary** (oracle) | This is required when using the connector against a read-only database replica. |  | String |
| **logMiningPollIntervalMs** (oracle) | The interval in milliseconds that the connector waits between each LogMiner mining pass. Increase this value to reduce how frequently the connector polls the database for changes. | 1s | long |
| **logMiningQueryFilterMode** (oracle) | Specifies how the filter configuration is applied to the LogMiner database query. none - The query does not apply any schema or table filters, all filtering is at runtime by the connector. in - The query uses SQL in-clause expressions to specify the schema or table filters. regex - The query uses Oracle REGEXP\_LIKE expressions to specify the schema or table filters. | none | String |
| **logMiningReadOnly** (oracle) | When set to 'true', the connector will not attempt to flush the LGWR buffer to disk, allowing connecting to read-only databases. | false | boolean |
| **logMiningReadonlyHostname** (oracle) | The secondary Oracle instance where changes will be streamed. |  | String |
| **logMiningRestartConnection** (oracle) | Debezium opens a database connection and keeps that connection open throughout the entire streaming phase. In some situations, this can lead to excessive SGA memory usage. By setting this option to 'true' (the default is 'false'), the connector will close and re-open a database connection after every detected log switch or if the log.mining.session.max.ms has been reached. | false | boolean |
| **logMiningSessionMaxMs** (oracle) | The maximum number of milliseconds that a LogMiner session lives for before being restarted. Defaults to 0 (indefinite until a log switch occurs). | 0ms | long |
| **logMiningStrategy** (oracle) | Defines the mining strategy and LogMiner session characteristics: 'redo\_log\_catalog' writes the data dictionary to the redo logs, is deprecated and will be removed in 3.7, 'online\_catalog' uses the existing data dictionary and operates faster than 'redo\_log\_catalog' but requires schema changes in lock-step, 'hybrid' uses the existing data dictionary, operates faster than 'redo\_log\_catalog', and supports interleaved schema changes. | online\_catalog | String |
| **logMiningTransactionRetentionMs** (oracle) | Duration in milliseconds to keep long running transactions in transaction buffer between log mining sessions. By default, all transactions are retained. | 0ms | long |
| **logMiningUsernameExcludeList** (oracle) | Comma separated list of usernames to exclude from LogMiner query. |  | String |
| **logMiningUsernameIncludeList** (oracle) | Comma separated list of usernames to include from LogMiner query. |  | String |
| **logMiningWindowMaxMs** (oracle) | The maximum number of milliseconds that the mining window can span. If a transaction remains open for longer than this duration, the mining window start SCN will be advanced to minimize the window size, preventing it from growing indefinitely. Defaults to 0 (disabled). | 0ms | long |
| **maxBatchSize** (oracle) | Maximum size of each batch of source records. Defaults to 2048. | 2048 | int |
| **maxQueueSize** (oracle) | Maximum size of the queue for change events read from the database log but not yet recorded or forwarded. Defaults to 8192, and should always be larger than the maximum batch size. | 8192 | int |
| **maxQueueSizeInBytes** (oracle) | Maximum size of the queue in bytes for change events read from the database log but not yet recorded or forwarded. Defaults to 0. Mean the feature is not enabled. | 0 | long |
| **memoryManagementSchemasClass** (oracle) | The fully-qualified class name of the storage implementation for schema metadata. The class must implement io.debezium.relational.TableMappingStorage of io.debezium.relational.TableSchema. Defaults to io.debezium.relational.ConcurrentMapTableMappingStorage for in-memory storage. | io.debezium.relational.ConcurrentMapTableMappingStorage | String |
| **memoryManagementTablesClass** (oracle) | The fully-qualified class name of the storage implementation for table metadata. The class must implement io.debezium.relational.TableMappingStorage of io.debezium.relational.Table. Defaults to io.debezium.relational.ConcurrentMapTableMappingStorage for in-memory storage. | io.debezium.relational.ConcurrentMapTableMappingStorage | String |
| **messageKeyColumns** (oracle) | A semicolon-separated list of expressions that match fully-qualified tables and column(s) to be used as message key. Each expression must match the pattern '\\{fully-qualified table name}:\\{key columns}', where the table names could be defined as (DB\_NAME.TABLE\_NAME) or (SCHEMA\_NAME.TABLE\_NAME), depending on the specific connector, and the key columns are a comma-separated list of columns representing the custom key. For any table without an explicit key configuration the table’s primary key column(s) will be used as message key. Example: dbserver1.inventory.orderlines:orderId,orderLineId;dbserver1.inventory.orders:id. |  | String |
| **notificationEnabledChannels** (oracle) | List of notification channels names that are enabled. |  | String |
| **notificationHttpAllowPrivateNetworks** (oracle) | When true, the SSRF guard permits notification URLs that resolve to loopback, site-local or link-local addresses (e.g. an in-cluster Service). Defaults to false so only public addresses are allowed. | false | boolean |
| **notificationHttpAuthorization** (oracle) | The complete value of the Authorization header sent with every HTTP notification request, e.g. 'Bearer {token}' or 'Basic {base64}'. Omitted when unset. |  | String |
| **notificationHttpRetries** (oracle) | Number of retries after the first failed HTTP notification delivery attempt. Terminal notifications (COMPLETED/ABORTED/SKIPPED) are always retried at least 3 times. | 2 | int |
| **notificationHttpTimeoutMs** (oracle) | Connect and read timeout, in milliseconds, for HTTP notification delivery. | 5s | int |
| **notificationHttpUrl** (oracle) | The URL to which notifications are POSTed as JSON. Required when 'http' is in the list of enabled channels. |  | String |
| **notificationSinkTopicName** (oracle) | The name of the topic for the notifications. This is required in case 'sink' is in the list of enabled channels. |  | String |
| **openlineageIntegrationConfigFilePath** (oracle) | Path to OpenLineage file configuration. See [https://openlineage.io/docs/client/java/configuration](https://openlineage.io/docs/client/java/configuration). | ./openlineage.yml | String |
| **openlineageIntegrationDatasetKafkaBootstrapServers** (oracle) | The Kafka bootstrap server address used as input/output namespace/. |  | String |
| **openlineageIntegrationEnabled** (oracle) | Enable Debezium to emit data lineage metadata through OpenLineage API. | false | boolean |
| **openlineageIntegrationJobDescription** (oracle) | The job’s description emitted by Debezium. | Debezium change data capture job | String |
| **openlineageIntegrationJobNamespace** (oracle) | The job’s namespace emitted by Debezium. |  | String |
| **openlineageIntegrationJobOwners** (oracle) | The job’s owners emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **openlineageIntegrationJobTags** (oracle) | The job’s tags emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **openlogreplicatorHost** (oracle) | The hostname of the OpenLogReplicator network service. |  | String |
| **openlogreplicatorPort** (oracle) | The port of the OpenLogReplicator network service. |  | int |
| **openlogreplicatorSource** (oracle) | The configured logical source name in the OpenLogReplicator configuration that is to stream changes. |  | String |
| **pollIntervalMs** (oracle) | Time to wait for new change events to appear after receiving no events, given in milliseconds. Defaults to 500 ms. Values will be capped at 5000 ms. | 500ms | long |
| **postProcessors** (oracle) | Optional list of post processors. The processors are defined using '\\{post.processor.prefix}.type' config option and configured using options '\\{post.processor.prefix}.{option}'. |  | String |
| **provideTransactionMetadata** (oracle) | Enables transaction metadata extraction together with event counting. | false | boolean |
| **queryFetchSize** (oracle) | The maximum number of records that should be loaded into memory while streaming. A value of '0' uses the default JDBC fetch size, defaults to '2000'. | 10000 | int |
| **racNodes** (oracle) | A comma-separated list of RAC node hostnames or ip addresses. |  | String |
| **retriableRestartConnectorWaitMs** (oracle) | Time to wait before restarting connector after retriable exception occurs. Defaults to 10000ms. | 10s | long |
| **schemaHistoryInternal** (oracle) | The name of the SchemaHistory class that should be used to store and recover database schema changes. The configuration properties for the history are prefixed with the 'schema.history.internal.' string. | io.debezium.storage.file.history.FileSchemaHistory | String |
| **schemaHistoryInternalFileFilename** (oracle) | The path to the file that will be used to record the database schema history. |  | String |
| **schemaHistoryInternalMemoryOptimization** (oracle) | Controls how Debezium deduplicates identical schema objects (tables, columns, attributes) in memory using an interner. | off | String |
| **schemaHistoryInternalSkipUnparseableDdl** (oracle) | Controls the action Debezium will take when it meets a DDL statement in binlog, that it cannot parse.By default the connector will stop operating but by changing the setting it can ignore the statements which it cannot parse. If skipping is enabled then Debezium can miss metadata changes. | false | boolean |
| **schemaHistoryInternalStoreOnlyCapturedDatabasesDdl** (oracle) | Controls what DDL will Debezium store in database schema history. By default (false) Debezium will store all incoming DDL statements. If set to true, then only DDL that manipulates a table from captured schema/database will be stored. | false | boolean |
| **schemaHistoryInternalStoreOnlyCapturedTablesDdl** (oracle) | Controls what DDL will Debezium store in database schema history. By default (false) Debezium will store all incoming DDL statements. If set to true, then only DDL that manipulates a captured table will be stored. | false | boolean |
| **schemaNameAdjustmentMode** (oracle) | Specify how schema names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **secondaryDbname** (oracle) | The secondary Oracle instance database name, if different from primary. |  | String |
| **secondaryHostname** (oracle) | The secondary Oracle instance where changes will be streamed. |  | String |
| **secondaryPort** (oracle) | The secondary Oracle instance port where changes will be streamed. | 1528 | int |
| **secondaryUrl** (oracle) | The secondary Oracle instance connection string URL where changes will be streamed. |  | String |
| **signalDataCollection** (oracle) | The name of the data collection that is used to send signals/commands to Debezium. For multi-partition mode connectors, multiple signal data collections can be specified as a comma-separated list. Signaling is disabled when not set. |  | String |
| **signalDataCollectionValidationEnabled** (oracle) | Enables validation of 'signal.data.collection': existence, accepted shape, and (where applicable) column count and sizing. | false | boolean |
| **signalEmitFailureBackoffMs** (oracle) | Duration to sleep for after encountering an error emitting a window event, given in milliseconds. Defaults to 10 seconds. | 10s | long |
| **signalEmitFailureMaxRetries** (oracle) | The maximum number of retries after encountering an error emitting a window event (-1 = no limit, 0 = disabled, > 0 = num of retries). Defaults to 0. | 0 | int |
| **signalEnabledChannels** (oracle) | List of channels names that are enabled. Source channel is enabled by default. | source | String |
| **signalPollIntervalMs** (oracle) | Interval for looking for new signals in registered channels, given in milliseconds. Defaults to 5 seconds. | 5s | long |
| **skipMessagesWithoutChange** (oracle) | Enable to skip publishing messages when there is no change in included columns.This would essentially filter messages to be sent when there is no change in columns included as per column.include.list/column.exclude.list.For Postgres - this would require REPLICA IDENTITY of table to be FULL. | false | boolean |
| **skippedOperations** (oracle) | The comma-separated list of operations to skip during streaming, defined as: 'c' for inserts/create; 'u' for updates; 'd' for deletes, 't' for truncates, and 'none' to indicate nothing skipped. By default, only truncate operations will be skipped. | t | String |
| **snapshotDelayMs** (oracle) | A delay period before a snapshot will begin, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **snapshotFetchSize** (oracle) | The maximum number of records that should be loaded into memory while performing a snapshot. |  | int |
| **snapshotIncludeCollectionList** (oracle) | This setting must be set to specify a list of tables/collections whose snapshot must be taken on creating or restarting the connector. |  | String |
| **snapshotLockingMode** (oracle) | Controls how the connector holds locks on tables while performing the snapshot. The default is 'shared', which means the connector will hold a ROW SHARE table lock for the duration of the snapshot. The lock allows other sessions to read and write the table and prevents most DDL on it; however, Oracle non-blocking DDL such as ALTER TABLE ADD COLUMN is still permitted and would invalidate the flashback query used to read the table data (ORA-01466). Specifying 'extended' holds a SHARE table lock instead, which prevents all DDL but also blocks writes to the table for the duration of the snapshot. In some cases it may be desirable to avoid locks entirely which can be done by specifying 'none'. This mode is only safe to use if no schema changes are happening while the snapshot is taken. | shared | String |
| **snapshotLockTimeoutMs** (oracle) | The maximum number of millis to wait for table locks at the beginning of a snapshot. If locks cannot be acquired in this time frame, the snapshot will be aborted. Defaults to 10 seconds. | 10s | long |
| **snapshotMaxThreads** (oracle) | The maximum number of threads used to perform the snapshot. Defaults to 1. | 1 | int |
| **snapshotMaxThreadsMultiplier** (oracle) | The factor used to scale the number of snapshot chunks per table. The default behavior is to take 'row\_count/snapshot.max.threads' to compute the number of rows per chunks. This may not be ideal for larger tables, and using the multiplier, the formula is adjusted to increase the number of chunks by using 'row\_count/(snapshot.max.threads \* snapshot.max.threads.multiplier). | 1 | int |
| **snapshotMode** (oracle) | The criteria for running a snapshot upon startup of the connector. Select one of the following snapshot options: 'always': The connector runs a snapshot every time that it starts. After the snapshot completes, the connector begins to stream changes from the redo logs.; 'initial' (default): If the connector does not detect any offsets for the logical server name, it runs a snapshot that captures the current full state of the configured tables. After the snapshot completes, the connector begins to stream changes from the redo logs. 'initial\_only': The connector performs a snapshot as it does for the 'initial' option, but after the connector completes the snapshot, it stops, and does not stream changes from the redo logs.; 'schema\_only': If the connector does not detect any offsets for the logical server name, it runs a snapshot that captures only the schema (table structures), but not any table data. After the snapshot completes, the connector begins to stream changes from the redo logs.; 'schema\_only\_recovery': The connector performs a snapshot that captures only the database schema history. The connector then transitions to streaming from the redo logs. Use this setting to restore a corrupted or lost database schema history topic. Do not use if the database schema was modified after the connector stopped. | initial | String |
| **snapshotModeConfigurationBasedSnapshotData** (oracle) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnDataError** (oracle) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnSchemaError** (oracle) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotSchema** (oracle) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedStartStream** (oracle) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the stream should start or not after snapshot. | false | boolean |
| **snapshotModeCustomName** (oracle) | When 'snapshot.mode' is set as custom, this setting must be set to specify a the name of the custom implementation provided in the 'name()' method. The implementations must implement the 'Snapshotter' interface and is called on each app boot to determine whether to do a snapshot. |  | String |
| **snapshotSelectStatementOverrides** (oracle) | This property contains a comma-separated list of fully-qualified tables (DB\_NAME.TABLE\_NAME) or (SCHEMA\_NAME.TABLE\_NAME), depending on the specific connectors. Select statements for the individual tables are specified in further configuration properties, one for each table, identified by the id 'snapshot.select.statement.overrides.\[DB\_NAME\].\[TABLE\_NAME\]' or 'snapshot.select.statement.overrides.\[SCHEMA\_NAME\].\[TABLE\_NAME\]', respectively. The value of those properties is the select statement to use when retrieving data from the specific table during snapshotting. A possible use case for large append-only tables is setting a specific point where to start (resume) snapshotting, in case a previous snapshotting was interrupted. |  | String |
| **snapshotTablesOrderByRowCount** (oracle) | Controls the order in which tables are processed in the initial snapshot. A `descending` value will order the tables by row count descending. A `ascending` value will order the tables by row count ascending. A value of `disabled` (the default) will disable ordering by row count. | disabled | String |
| **sourceinfoStructMaker** (oracle) | The name of the SourceInfoStructMaker class that returns SourceInfo schema and struct. | io.debezium.connector.oracle.OracleSourceInfoStructMaker | String |
| **statisticsMetricsEnabled** (oracle) | Enable to collect various kind of statistics, like latencies in record processing, and derived data like quantiles. By default collecting statistics is enabled. | true | boolean |
| **streamingDelayMs** (oracle) | A delay period after the snapshot is completed and the streaming begins, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **tableExcludeList** (oracle) | A comma-separated list of regular expressions that match the fully-qualified names of tables to be excluded from monitoring. |  | String |
| **tableFilterExcludedCacheSize** (oracle) | The maximum number of excluded tables whose filter decision is cached. Beyond it the least recently used decisions are evicted and evaluated again when asked for. The default of 0 keeps every decision, which is fastest, but takes memory in proportion to the number of excluded tables on the server. | 0 | int |
| **tableIncludeList** (oracle) | The tables for which changes are to be captured. |  | String |
| **timePrecisionMode** (oracle) | Time, date, and timestamps can be represented with different kinds of precisions, including: 'adaptive' (the default) bases the precision of time, date, and timestamp values on the database column’s precision; 'adaptive\_time\_microseconds' like 'adaptive' mode, but TIME fields always use microseconds precision; 'connect' always represents time, date, and timestamp values using Kafka Connect’s built-in representations for Time, Date, and Timestamp, which uses millisecond precision regardless of the database columns' precision; 'isostring' represents time, date, and timestamp values as ISO-8601 formatted strings at the UTC time zone; 'structured' represents time, date, timestamp, and datetime values as Kafka Connect structs with separate calendar and clock components; 'microseconds' always represents time, date, and timestamp values using microsecond precision; 'nanoseconds' always represents time, date, and timestamp values using nanosecond precision. | adaptive | String |
| **tombstonesOnDelete** (oracle) | Whether delete operations should be represented by a delete event and a subsequent tombstone event (true) or only by a delete event (false). Emitting the tombstone event (the default behavior) allows Kafka to completely delete all events pertaining to the given key once the source record got deleted. | false | boolean |
| **topicNamingStrategy** (oracle) | The name of the TopicNamingStrategy class that should be used to determine the topic name for data change, schema change, transaction, heartbeat event etc. | io.debezium.schema.SchemaTopicNamingStrategy | String |
| **topicPrefix** (oracle) | **Required** Topic prefix that identifies and provides a namespace for the particular database server/cluster is capturing changes. The topic prefix should be unique across all other connectors, since it is used as a prefix for all Kafka topic names that receive events emitted by this connector. Only alphanumeric characters, hyphens, dots and underscores must be accepted. |  | String |
| **transactionMetadataFactory** (oracle) | Class to make transaction context & transaction struct/schemas. | io.debezium.pipeline.txmetadata.DefaultTransactionMetadataFactory | String |
| **unavailableValuePlaceholder** (oracle) | Specify the constant that will be provided by Debezium to indicate that the original value is unavailable and not provided by the database. | \_\_debezium\_unavailable\_value | String |
| **xstreamOutServerName** (oracle) | Name of the XStream Outbound server to connect to. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.debezium-oracle.`

All 177 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **additionalProperties** (consumer) | Properties for the Debezium engine and connector that have no option of their own, such as the Kafka brokers of the KafkaOffsetBackingStore or single message transformations, for example additionalProperties.bootstrap.servers=localhost:9092. This is a multi-value option with prefix: additionalProperties. |  | Map |
| **breakOnFirstError** (consumer) | Whether to stop at a change event that the route failed to process, without saving its position. The Debezium engine then stops with a failure. With restartOnFailure, a new engine gets the same event again after restartDelay, so an event that always fails is tried again and again, and the events after it wait. Without it, the route receives no more events until it is restarted, and then gets the same event again. An exception that the error handler has handled, such as by a dead letter channel, is not a failure. When false, the exception handler gets the exception, and the consumer continues with the next event. | false | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **configuration** (consumer) | A shared configuration with the default connector options of all the endpoints of this component. Each endpoint uses a copy, which its own options override. |  | OracleConnectorEmbeddedDebeziumConfiguration |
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
| **archiveDestinationName** (oracle) | Sets the specific archive log destination as the source for reading archive logs.When not set, the connector will automatically select the first LOCAL and VALID destination. |  | String |
| **archiveLogHours** (oracle) | The number of hours in the past from SYSDATE to mine archive logs. Using 0 mines all available archive logs. | 0 | long |
| **binaryHandlingMode** (oracle) | Specify how binary (blob, binary, etc.) columns should be represented in change events, including: 'bytes' represents binary data as byte array (default); 'base64' represents binary data as base64-encoded string; 'base64-url-safe' represents binary data as base64-url-safe-encoded string; 'hex' represents binary data as hex-encoded (base16) string. | bytes | String |
| **captureMode** (oracle) | Specifies the capture mode used to capture streaming changes from Oracle’primary' (the default) captures changes from the primary, specified by database.\* configurations, 'physical\_standby' captures changes from a read-only physical standby, specified by secondary.\* configurations, 'downstream' captures changes from a downstream real-time mining database, specified by secondary.\* configurations. | primary | String |
| **columnExcludeList** (oracle) | Regular expressions matching columns to exclude from change events. |  | String |
| **columnIncludeList** (oracle) | Regular expressions matching columns to include in change events. |  | String |
| **columnPropagateSourceType** (oracle) | A comma-separated list of regular expressions matching fully-qualified names of columns that adds the columns original type and original length as parameters to the corresponding field schemas in the emitted change records. |  | String |
| **connectionValidationTimeoutMs** (oracle) | The maximum time in milliseconds to wait for connection validation to complete. Defaults to 60 seconds. | 1m | long |
| **converters** (oracle) | Optional list of custom converters that would be used instead of default ones. The converters are defined using '\\{converter.prefix}.type' config option and configured using options '\\{converter.prefix}.{option}'. |  | String |
| **customMetricTags** (oracle) | A comma-separated list of key-value pairs that are appended to the MBean object name. Keys must be valid JMX ObjectName property keys. For example: k1=v1,k2=v2. |  | String |
| **customSanitizePattern** (oracle) | Regular expression identifying configuration keys whose values should be masked. When set, this custom pattern replaces Debeziums default password masking pattern. | .\*secret$|.\*password$|.\*token$|.\*sasl\\.jaas\\.config$|.\*basic\\.auth\\.user\\.info|.\*registry\\.auth\\.client-secret|.\*credentials\\.json$|.\*connectionstring$|.\*connection\\.string$|.\*authorization$ | String |
| **databaseConnectionAdapter** (oracle) | The adapter to use when capturing changes from the database. Options include: 'LogMiner': (the default) to capture changes using native Oracle LogMiner with buffered transactions; 'LogMiner\_Unbuffered': to capture changes using native Oracle LogMiner without buffering; 'XStream': to capture changes using Oracle XStreams; 'OLR': to capture changes using OpenLogReplicator. | LogMiner | String |
| **databaseDbname** (oracle) | The name of the database from which the connector should capture changes. |  | String |
| **databaseExcludeList** (oracle) | A comma-separated list of regular expressions that match database names to be excluded from monitoring. |  | String |
| **databaseHostname** (oracle) | Resolvable hostname or IP address of the database server. |  | String |
| **databaseIncludeList** (oracle) | The databases for which changes are to be captured. |  | String |
| **databasePassword** (oracle) | **Required** Password of the database user to be used when connecting to the database. |  | String |
| **databasePdbName** (oracle) | Name of the pluggable database when working with a multi-tenant set-up. The CDB name must be given via database.dbname in this case. |  | String |
| **databasePort** (oracle) | Port of the database server. | 1528 | int |
| **databaseQueryTimeoutMs** (oracle) | Time to wait for a query to execute, given in milliseconds. Defaults to 600 seconds (600,000 ms); zero means there is no limit. | 10m | int |
| **databaseUrl** (oracle) | Complete JDBC URL as an alternative to specifying hostname, port and database provided as a way to support alternative connection scenarios. |  | String |
| **databaseUser** (oracle) | Name of the database user to be used when connecting to the database. |  | String |
| **datatypePropagateSourceType** (oracle) | A comma-separated list of regular expressions matching the database-specific data type names that adds the data type’s original type and original length as parameters to the corresponding field schemas in the emitted change records. |  | String |
| **decimalHandlingMode** (oracle) | Specify how DECIMAL and NUMERIC columns should be represented in change events, including: 'precise' (the default) uses java.math.BigDecimal to represent values, which are encoded in the change events using a binary representation and Kafka Connect’s 'org.apache.kafka.connect.data.Decimal' type; 'string' uses string to represent values; 'double' represents values using Java’s 'double', which may not offer the precision but will be far easier to use in consumers. | precise | String |
| **errorsMaxRetries** (oracle) | The maximum number of retries on connection errors before failing (-1 = no limit, 0 = disabled, > 0 = num of retries). | \-1 | int |
| **eventConvertingFailureHandlingMode** (oracle) | Specify how failures during converting of event should be handled, including: 'fail' throw an exception that the column of event conversion is failed with unmatched schema type, causing the connector to be stopped. it could need schema recovery to covert successfully; 'warn' (the default) the value of column of event that conversion failed will be null and be logged with warn level; 'skip' the value of column of event that conversion failed will be null and be logged with debug level. | warn | String |
| **eventProcessingFailureHandlingMode** (oracle) | Specify how failures during processing of events (i.e. when encountering a corrupted event) should be handled, including: 'fail' (the default) an exception indicating the problematic event and its position is raised, causing the connector to be stopped; 'warn' the problematic event and its position will be logged and the event will be skipped; 'ignore' the problematic event will be skipped. | fail | String |
| **executorShutdownTimeoutMs** (oracle) | The maximum time in milliseconds to wait for task executor to shut down. | 4s | long |
| **extendedHeadersEnabled** (oracle) | Enable/Disable Debezium context headers that provides essential metadata for tracking and identifying the source of CDC events in downstream processing systems. | true | boolean |
| **fieldNameAdjustmentMode** (oracle) | Specify how field names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **guardrailCollectionsLimitAction** (oracle) | Specify the action to take when a guardrail collections limit is exceeded: 'warn' (the default) logs a warning message and continues processing; 'fail' stops the connector with an error. | warn | String |
| **guardrailCollectionsMax** (oracle) | The maximum number of collections or tables that can be captured by the connector. When this limit is exceeded, the action specified by 'guardrail.collections.limit.action' will be taken. Set to 0 to disable this guardrail. | 0 | int |
| **heartbeatActionQuery** (oracle) | The query executed with every heartbeat. |  | String |
| **heartbeatIntervalMs** (oracle) | Length of an interval in milli-seconds in in which the connector periodically sends heartbeat messages to a heartbeat topic. Use 0 to disable heartbeat messages. Disabled by default. | 0ms | int |
| **heartbeatTopicsPrefix** (oracle) | The prefix that is used to name heartbeat topics.Defaults to \_\_debezium-heartbeat. | \_\_debezium-heartbeat | String |
| **includeSchemaChanges** (oracle) | Whether the connector should publish changes in the database schema to a Kafka topic with the same name as the database server ID. Each schema change will be recorded using a key that contains the database name and whose value include logical description of the new schema and optionally the DDL statement(s). The default is 'true'. This is independent of how the connector internally records database schema history. | true | boolean |
| **includeSchemaComments** (oracle) | Whether the connector parse table and column’s comment to metadata object. Note: Enable this option will bring the implications on memory usage. The number and size of ColumnImpl objects is what largely impacts how much memory is consumed by the Debezium connectors, and adding a String to each of them can potentially be quite heavy. The default is 'false'. | false | boolean |
| **incrementalSnapshotAllowSchemaChanges** (oracle) | Detect schema change during an incremental snapshot and re-select a current chunk to avoid locking DDLs. Note that changes to a primary key are not supported and can cause incorrect results if performed during an incremental snapshot. Another limitation is that if a schema change affects only columns' default values, then the change won’t be detected until the DDL is processed from the binlog stream. This doesn’t affect the snapshot events' values, but the schema of snapshot events may have outdated defaults. | false | boolean |
| **incrementalSnapshotChunkSize** (oracle) | The maximum size of chunk (number of documents/rows) for incremental snapshotting. | 1024 | int |
| **incrementalSnapshotWatermarkingStrategy** (oracle) | Specify the strategy used for watermarking during an incremental snapshot: 'insert\_insert' both open and close signal is written into signal data collection (default); 'insert\_delete' only open signal is written on signal data collection, the close will delete the relative open signal;. | INSERT\_INSERT | String |
| **intervalHandlingMode** (oracle) | Specify how INTERVAL columns should be represented in change events, including: 'string' represents values as an exact ISO formatted string; 'numeric' (default) represents values using the inexact conversion into microseconds. | numeric | String |
| **legacyDecimalHandlingStrategy** (oracle) | Uses the legacy decimal handling behavior before DBZ-7882. | false | boolean |
| **legacySnapshotMaxThreads** (oracle) | When enabled, uses the legacy table-per-thread parallel snapshot algorithm. When set to false (the default), tables are split into chunks and processed across all snapshot threads, allowing for higher concurrency for snapshots. | false | boolean |
| **lobEnabled** (oracle) | When set to 'false', the default, LOB fields will not be captured nor emitted. When set to 'true', the connector will capture LOB fields and emit changes for those fields like any other column type. | false | boolean |
| **logMiningArchiveLogOnlyMode** (oracle) | When set to 'false', the default, the connector will mine both archive log and redo logs to emit change events. When set to 'true', the connector will only mine archive logs. There are circumstances where its advantageous to only mine archive logs and accept latency in event emission due to frequent revolving redo logs. | false | boolean |
| **logMiningArchiveLogOnlyScnPollIntervalMs** (oracle) | The interval in milliseconds to wait between polls checking to see if the SCN is in the archive logs. | 10s | long |
| **logMiningBufferChunkSize** (oracle) | The size in bytes of the chunks in which the transaction buffer stores the redo SQL and other values of the consecutive events of a transaction. A full chunk is compressed as log.mining.buffer.compression specifies, and stored on the heap for the memory buffer type, or in the events cache for the Ehcache and Infinispan buffer types. | 65536 | int |
| **logMiningBufferCompression** (oracle) | Specifies how the transaction buffer compresses a payload chunk once it is full. Compression reduces the space that a transaction’s redo SQL occupies, on the heap or in the events cache, at the cost of compressing each chunk while mining and decompressing it when the transaction commits. lz4 - Chunks are compressed with LZ4. none - Chunks are not compressed, for use where space is plentiful or the stored data does not compress well. | lz4 | String |
| **logMiningBufferDeferredTransactionRetentionMs** (oracle) | Duration in milliseconds to retain deferred transaction metadata for transactions that never emit a DML event. By default, deferred transaction metadata is retained for 24 hours. This is independent of log.mining.transaction.retention.ms which governs cached transactions with events. | 1d | long |
| **logMiningBufferDeferredTransactionStart** (oracle) | Controls whether transaction start events are deferred when using buffered LogMiner. When enabled, transaction start events are stored in a lightweight metadata map. Transactions are only promoted to the transaction cache when a DML event is observed. The mining window is not pinned by transactions, allowing a block-by-block sliding window. | false | boolean |
| **logMiningBufferDropOnStop** (oracle) | When set to true the underlying buffer cache is not retained when the connector is stopped. When set to false (the default), the buffer cache is left in place when the connector stops, and the connector clears it when it starts again. | false | boolean |
| **logMiningBufferEhcacheEventsConfig** (oracle) | Specifies the inner body the Ehcache 'cache' tag for the events cache, but should not include the 'key-type' nor the 'value-type' attributes as these are managed by Debezium. |  | String |
| **logMiningBufferEhcacheGlobalConfig** (oracle) | Specifies any Ehcache global configurations such as services or persistence. This cannot include 'cache' nor 'default-serializers' tags as these are managed by Debezium. |  | String |
| **logMiningBufferGrowthMax** (oracle) | The most event slots by which the transaction buffer grows the per-event arrays of a transaction at a time. The arrays double until a step reaches this value and grow by this value from then on, which bounds the unused slots of a large transaction. Every buffer type keeps these arrays on the heap. The arrays are copied each time they grow, so a lower value copies the events of a large transaction more often. The value must be at least 1024. | 65536 | int |
| **logMiningBufferInfinispanCacheEvents** (oracle) | Specifies the XML configuration for the Infinispan 'events' cache. |  | String |
| **logMiningBufferInfinispanCacheGlobal** (oracle) | Specifies the XML configuration for the Infinispan 'global' configuration. |  | String |
| **logMiningBufferMemoryLegacyTransactionStart** (oracle) | Controls whether transaction start events are deferred when using buffered LogMiner. When enabled, transaction start events are stored in a lightweight metadata map. Transactions are only promoted to the transaction cache when a DML event is observed. The mining window is not pinned by transactions, allowing a block-by-block sliding window. | false | boolean |
| **logMiningBufferRereadTransactions** (oracle) | Controls whether each mining step re-reads buffered transactions from the start of the oldest in-flight transaction while the transaction buffer is not empty. When enabled (the default), changes that LogMiner returns after a mining step with a lower SCN than rows already read are captured. When disabled, the read position advances to the last processed SCN when 'lob.enabled' is false or when 'log.mining.buffer.deferred.transaction.start' is enabled, which reduces re-reads but can silently lose changes to tables with out-of-line LOB or XML columns. | true | boolean |
| **logMiningBufferTrackClientId** (oracle) | This controls whether the 'CLIENT\_ID' column values are tracked. When set to true (the default), the 'CLIENT\_ID' values are buffered and provided in events when available. When set to false, the 'CLIENT\_ID' column is excluded from the LogMiner query and its values are not buffered, reducing both the memory footprint and query bandwidth. | true | boolean |
| **logMiningBufferTrackCommitTimestamp** (oracle) | This controls whether the 'COMMIT\_TIMESTAMP' column values are tracked. When set to true (the default), the 'COMMIT\_TIMESTAMP' values are buffered and provided in events when available. When set to false, the 'COMMIT\_TIMESTAMP' column is excluded from the LogMiner query and its values are not buffered, reducing both the memory footprint and query bandwidth. | true | boolean |
| **logMiningBufferTrackRsId** (oracle) | This controls whether the 'RS\_ID' column values are tracked. When set to true (the default), the 'RS\_ID' values are buffered and provided in events when available. When set to false, the 'RS\_ID' column is excluded from the LogMiner query and its values are not buffered, reducing both the memory footprint and query bandwidth. | true | boolean |
| **logMiningBufferTrackStartTimestamp** (oracle) | This controls whether the 'START\_TIMESTAMP' column values are tracked. When set to true (the default), the 'START\_TIMESTAMP' values are buffered and provided in events when available. When set to false, the 'START\_TIMESTAMP' column is excluded from the LogMiner query and its values are not buffered, reducing both the memory footprint and query bandwidth. | true | boolean |
| **logMiningBufferTrackUsername** (oracle) | This controls whether the 'USERNAME' column values are tracked. When set to true (the default), the 'USERNAME' values are buffered and provided in events when available. When set to false, the 'USERNAME' column is excluded from the LogMiner query and its values are not buffered, reducing both the memory footprint and query bandwidth. | true | boolean |
| **logMiningBufferTransactionEventsThreshold** (oracle) | The number of events a transaction can include before the transaction is discarded. This is useful for managing buffer memory and/or space when dealing with very large transactions. Changes undone by a rollback to a savepoint count toward the threshold until the transaction commits. Defaults to 0, meaning that no threshold is applied and transactions can have unlimited events. | 0 | long |
| **logMiningBufferType** (oracle) | The buffer type controls how the connector manages buffering transaction data. memory - Uses the JVM process' heap to buffer all transaction data. infinispan\_embedded - This option uses an embedded Infinispan cache to buffer transaction data and persist it to disk. infinispan\_remote - This option uses a remote Infinispan cluster to buffer transaction data and persist it to disk. ehcache - Use ehcache in embedded mode to buffer transaction data and persist it to disk. | memory | String |
| **logMiningClientidExcludeList** (oracle) | Comma separated list of client ids to exclude from LogMiner query. |  | String |
| **logMiningClientidIncludeList** (oracle) | Comma separated list of client ids to include from LogMiner query. |  | String |
| **logMiningFlushTableName** (oracle) | The name of the flush table used by the connector, defaults to LOG\_MINING\_FLUSH. | LOG\_MINING\_FLUSH | String |
| **logMiningIncludeRedoSql** (oracle) | When enabled, the transaction log REDO SQL will be included in the source information block. | false | boolean |
| **logMiningLogCountGrowthMax** (oracle) | Specifies the maximum number of logs per redo thread the mining window grows to automatically when a long-running transaction holds the window start in place. Defaults to 4. A 'log.mining.log.count.min' above this value takes precedence. The mining window may exceed this count when re-covering previously mined logs; the value bounds automatic growth, not the window itself. | 4 | int |
| **logMiningLogCountMin** (oracle) | Specifies the minimum number of logs to mine per redo thread. Setting this to 0 disables the cap, and all available logs are mined in a single pass. | 2 | int |
| **logMiningPathDictionary** (oracle) | This is required when using the connector against a read-only database replica. |  | String |
| **logMiningPollIntervalMs** (oracle) | The interval in milliseconds that the connector waits between each LogMiner mining pass. Increase this value to reduce how frequently the connector polls the database for changes. | 1s | long |
| **logMiningQueryFilterMode** (oracle) | Specifies how the filter configuration is applied to the LogMiner database query. none - The query does not apply any schema or table filters, all filtering is at runtime by the connector. in - The query uses SQL in-clause expressions to specify the schema or table filters. regex - The query uses Oracle REGEXP\_LIKE expressions to specify the schema or table filters. | none | String |
| **logMiningReadOnly** (oracle) | When set to 'true', the connector will not attempt to flush the LGWR buffer to disk, allowing connecting to read-only databases. | false | boolean |
| **logMiningReadonlyHostname** (oracle) | The secondary Oracle instance where changes will be streamed. |  | String |
| **logMiningRestartConnection** (oracle) | Debezium opens a database connection and keeps that connection open throughout the entire streaming phase. In some situations, this can lead to excessive SGA memory usage. By setting this option to 'true' (the default is 'false'), the connector will close and re-open a database connection after every detected log switch or if the log.mining.session.max.ms has been reached. | false | boolean |
| **logMiningSessionMaxMs** (oracle) | The maximum number of milliseconds that a LogMiner session lives for before being restarted. Defaults to 0 (indefinite until a log switch occurs). | 0ms | long |
| **logMiningStrategy** (oracle) | Defines the mining strategy and LogMiner session characteristics: 'redo\_log\_catalog' writes the data dictionary to the redo logs, is deprecated and will be removed in 3.7, 'online\_catalog' uses the existing data dictionary and operates faster than 'redo\_log\_catalog' but requires schema changes in lock-step, 'hybrid' uses the existing data dictionary, operates faster than 'redo\_log\_catalog', and supports interleaved schema changes. | online\_catalog | String |
| **logMiningTransactionRetentionMs** (oracle) | Duration in milliseconds to keep long running transactions in transaction buffer between log mining sessions. By default, all transactions are retained. | 0ms | long |
| **logMiningUsernameExcludeList** (oracle) | Comma separated list of usernames to exclude from LogMiner query. |  | String |
| **logMiningUsernameIncludeList** (oracle) | Comma separated list of usernames to include from LogMiner query. |  | String |
| **logMiningWindowMaxMs** (oracle) | The maximum number of milliseconds that the mining window can span. If a transaction remains open for longer than this duration, the mining window start SCN will be advanced to minimize the window size, preventing it from growing indefinitely. Defaults to 0 (disabled). | 0ms | long |
| **maxBatchSize** (oracle) | Maximum size of each batch of source records. Defaults to 2048. | 2048 | int |
| **maxQueueSize** (oracle) | Maximum size of the queue for change events read from the database log but not yet recorded or forwarded. Defaults to 8192, and should always be larger than the maximum batch size. | 8192 | int |
| **maxQueueSizeInBytes** (oracle) | Maximum size of the queue in bytes for change events read from the database log but not yet recorded or forwarded. Defaults to 0. Mean the feature is not enabled. | 0 | long |
| **memoryManagementSchemasClass** (oracle) | The fully-qualified class name of the storage implementation for schema metadata. The class must implement io.debezium.relational.TableMappingStorage of io.debezium.relational.TableSchema. Defaults to io.debezium.relational.ConcurrentMapTableMappingStorage for in-memory storage. | io.debezium.relational.ConcurrentMapTableMappingStorage | String |
| **memoryManagementTablesClass** (oracle) | The fully-qualified class name of the storage implementation for table metadata. The class must implement io.debezium.relational.TableMappingStorage of io.debezium.relational.Table. Defaults to io.debezium.relational.ConcurrentMapTableMappingStorage for in-memory storage. | io.debezium.relational.ConcurrentMapTableMappingStorage | String |
| **messageKeyColumns** (oracle) | A semicolon-separated list of expressions that match fully-qualified tables and column(s) to be used as message key. Each expression must match the pattern '\\{fully-qualified table name}:\\{key columns}', where the table names could be defined as (DB\_NAME.TABLE\_NAME) or (SCHEMA\_NAME.TABLE\_NAME), depending on the specific connector, and the key columns are a comma-separated list of columns representing the custom key. For any table without an explicit key configuration the table’s primary key column(s) will be used as message key. Example: dbserver1.inventory.orderlines:orderId,orderLineId;dbserver1.inventory.orders:id. |  | String |
| **notificationEnabledChannels** (oracle) | List of notification channels names that are enabled. |  | String |
| **notificationHttpAllowPrivateNetworks** (oracle) | When true, the SSRF guard permits notification URLs that resolve to loopback, site-local or link-local addresses (e.g. an in-cluster Service). Defaults to false so only public addresses are allowed. | false | boolean |
| **notificationHttpAuthorization** (oracle) | The complete value of the Authorization header sent with every HTTP notification request, e.g. 'Bearer {token}' or 'Basic {base64}'. Omitted when unset. |  | String |
| **notificationHttpRetries** (oracle) | Number of retries after the first failed HTTP notification delivery attempt. Terminal notifications (COMPLETED/ABORTED/SKIPPED) are always retried at least 3 times. | 2 | int |
| **notificationHttpTimeoutMs** (oracle) | Connect and read timeout, in milliseconds, for HTTP notification delivery. | 5s | int |
| **notificationHttpUrl** (oracle) | The URL to which notifications are POSTed as JSON. Required when 'http' is in the list of enabled channels. |  | String |
| **notificationSinkTopicName** (oracle) | The name of the topic for the notifications. This is required in case 'sink' is in the list of enabled channels. |  | String |
| **openlineageIntegrationConfigFilePath** (oracle) | Path to OpenLineage file configuration. See [https://openlineage.io/docs/client/java/configuration](https://openlineage.io/docs/client/java/configuration). | ./openlineage.yml | String |
| **openlineageIntegrationDatasetKafkaBootstrapServers** (oracle) | The Kafka bootstrap server address used as input/output namespace/. |  | String |
| **openlineageIntegrationEnabled** (oracle) | Enable Debezium to emit data lineage metadata through OpenLineage API. | false | boolean |
| **openlineageIntegrationJobDescription** (oracle) | The job’s description emitted by Debezium. | Debezium change data capture job | String |
| **openlineageIntegrationJobNamespace** (oracle) | The job’s namespace emitted by Debezium. |  | String |
| **openlineageIntegrationJobOwners** (oracle) | The job’s owners emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **openlineageIntegrationJobTags** (oracle) | The job’s tags emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **openlogreplicatorHost** (oracle) | The hostname of the OpenLogReplicator network service. |  | String |
| **openlogreplicatorPort** (oracle) | The port of the OpenLogReplicator network service. |  | int |
| **openlogreplicatorSource** (oracle) | The configured logical source name in the OpenLogReplicator configuration that is to stream changes. |  | String |
| **pollIntervalMs** (oracle) | Time to wait for new change events to appear after receiving no events, given in milliseconds. Defaults to 500 ms. Values will be capped at 5000 ms. | 500ms | long |
| **postProcessors** (oracle) | Optional list of post processors. The processors are defined using '\\{post.processor.prefix}.type' config option and configured using options '\\{post.processor.prefix}.{option}'. |  | String |
| **provideTransactionMetadata** (oracle) | Enables transaction metadata extraction together with event counting. | false | boolean |
| **queryFetchSize** (oracle) | The maximum number of records that should be loaded into memory while streaming. A value of '0' uses the default JDBC fetch size, defaults to '2000'. | 10000 | int |
| **racNodes** (oracle) | A comma-separated list of RAC node hostnames or ip addresses. |  | String |
| **retriableRestartConnectorWaitMs** (oracle) | Time to wait before restarting connector after retriable exception occurs. Defaults to 10000ms. | 10s | long |
| **schemaHistoryInternal** (oracle) | The name of the SchemaHistory class that should be used to store and recover database schema changes. The configuration properties for the history are prefixed with the 'schema.history.internal.' string. | io.debezium.storage.file.history.FileSchemaHistory | String |
| **schemaHistoryInternalFileFilename** (oracle) | The path to the file that will be used to record the database schema history. |  | String |
| **schemaHistoryInternalMemoryOptimization** (oracle) | Controls how Debezium deduplicates identical schema objects (tables, columns, attributes) in memory using an interner. | off | String |
| **schemaHistoryInternalSkipUnparseableDdl** (oracle) | Controls the action Debezium will take when it meets a DDL statement in binlog, that it cannot parse.By default the connector will stop operating but by changing the setting it can ignore the statements which it cannot parse. If skipping is enabled then Debezium can miss metadata changes. | false | boolean |
| **schemaHistoryInternalStoreOnlyCapturedDatabasesDdl** (oracle) | Controls what DDL will Debezium store in database schema history. By default (false) Debezium will store all incoming DDL statements. If set to true, then only DDL that manipulates a table from captured schema/database will be stored. | false | boolean |
| **schemaHistoryInternalStoreOnlyCapturedTablesDdl** (oracle) | Controls what DDL will Debezium store in database schema history. By default (false) Debezium will store all incoming DDL statements. If set to true, then only DDL that manipulates a captured table will be stored. | false | boolean |
| **schemaNameAdjustmentMode** (oracle) | Specify how schema names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **secondaryDbname** (oracle) | The secondary Oracle instance database name, if different from primary. |  | String |
| **secondaryHostname** (oracle) | The secondary Oracle instance where changes will be streamed. |  | String |
| **secondaryPort** (oracle) | The secondary Oracle instance port where changes will be streamed. | 1528 | int |
| **secondaryUrl** (oracle) | The secondary Oracle instance connection string URL where changes will be streamed. |  | String |
| **signalDataCollection** (oracle) | The name of the data collection that is used to send signals/commands to Debezium. For multi-partition mode connectors, multiple signal data collections can be specified as a comma-separated list. Signaling is disabled when not set. |  | String |
| **signalDataCollectionValidationEnabled** (oracle) | Enables validation of 'signal.data.collection': existence, accepted shape, and (where applicable) column count and sizing. | false | boolean |
| **signalEmitFailureBackoffMs** (oracle) | Duration to sleep for after encountering an error emitting a window event, given in milliseconds. Defaults to 10 seconds. | 10s | long |
| **signalEmitFailureMaxRetries** (oracle) | The maximum number of retries after encountering an error emitting a window event (-1 = no limit, 0 = disabled, > 0 = num of retries). Defaults to 0. | 0 | int |
| **signalEnabledChannels** (oracle) | List of channels names that are enabled. Source channel is enabled by default. | source | String |
| **signalPollIntervalMs** (oracle) | Interval for looking for new signals in registered channels, given in milliseconds. Defaults to 5 seconds. | 5s | long |
| **skipMessagesWithoutChange** (oracle) | Enable to skip publishing messages when there is no change in included columns.This would essentially filter messages to be sent when there is no change in columns included as per column.include.list/column.exclude.list.For Postgres - this would require REPLICA IDENTITY of table to be FULL. | false | boolean |
| **skippedOperations** (oracle) | The comma-separated list of operations to skip during streaming, defined as: 'c' for inserts/create; 'u' for updates; 'd' for deletes, 't' for truncates, and 'none' to indicate nothing skipped. By default, only truncate operations will be skipped. | t | String |
| **snapshotDelayMs** (oracle) | A delay period before a snapshot will begin, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **snapshotFetchSize** (oracle) | The maximum number of records that should be loaded into memory while performing a snapshot. |  | int |
| **snapshotIncludeCollectionList** (oracle) | This setting must be set to specify a list of tables/collections whose snapshot must be taken on creating or restarting the connector. |  | String |
| **snapshotLockingMode** (oracle) | Controls how the connector holds locks on tables while performing the snapshot. The default is 'shared', which means the connector will hold a ROW SHARE table lock for the duration of the snapshot. The lock allows other sessions to read and write the table and prevents most DDL on it; however, Oracle non-blocking DDL such as ALTER TABLE ADD COLUMN is still permitted and would invalidate the flashback query used to read the table data (ORA-01466). Specifying 'extended' holds a SHARE table lock instead, which prevents all DDL but also blocks writes to the table for the duration of the snapshot. In some cases it may be desirable to avoid locks entirely which can be done by specifying 'none'. This mode is only safe to use if no schema changes are happening while the snapshot is taken. | shared | String |
| **snapshotLockTimeoutMs** (oracle) | The maximum number of millis to wait for table locks at the beginning of a snapshot. If locks cannot be acquired in this time frame, the snapshot will be aborted. Defaults to 10 seconds. | 10s | long |
| **snapshotMaxThreads** (oracle) | The maximum number of threads used to perform the snapshot. Defaults to 1. | 1 | int |
| **snapshotMaxThreadsMultiplier** (oracle) | The factor used to scale the number of snapshot chunks per table. The default behavior is to take 'row\_count/snapshot.max.threads' to compute the number of rows per chunks. This may not be ideal for larger tables, and using the multiplier, the formula is adjusted to increase the number of chunks by using 'row\_count/(snapshot.max.threads \* snapshot.max.threads.multiplier). | 1 | int |
| **snapshotMode** (oracle) | The criteria for running a snapshot upon startup of the connector. Select one of the following snapshot options: 'always': The connector runs a snapshot every time that it starts. After the snapshot completes, the connector begins to stream changes from the redo logs.; 'initial' (default): If the connector does not detect any offsets for the logical server name, it runs a snapshot that captures the current full state of the configured tables. After the snapshot completes, the connector begins to stream changes from the redo logs. 'initial\_only': The connector performs a snapshot as it does for the 'initial' option, but after the connector completes the snapshot, it stops, and does not stream changes from the redo logs.; 'schema\_only': If the connector does not detect any offsets for the logical server name, it runs a snapshot that captures only the schema (table structures), but not any table data. After the snapshot completes, the connector begins to stream changes from the redo logs.; 'schema\_only\_recovery': The connector performs a snapshot that captures only the database schema history. The connector then transitions to streaming from the redo logs. Use this setting to restore a corrupted or lost database schema history topic. Do not use if the database schema was modified after the connector stopped. | initial | String |
| **snapshotModeConfigurationBasedSnapshotData** (oracle) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnDataError** (oracle) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnSchemaError** (oracle) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotSchema** (oracle) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedStartStream** (oracle) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the stream should start or not after snapshot. | false | boolean |
| **snapshotModeCustomName** (oracle) | When 'snapshot.mode' is set as custom, this setting must be set to specify a the name of the custom implementation provided in the 'name()' method. The implementations must implement the 'Snapshotter' interface and is called on each app boot to determine whether to do a snapshot. |  | String |
| **snapshotSelectStatementOverrides** (oracle) | This property contains a comma-separated list of fully-qualified tables (DB\_NAME.TABLE\_NAME) or (SCHEMA\_NAME.TABLE\_NAME), depending on the specific connectors. Select statements for the individual tables are specified in further configuration properties, one for each table, identified by the id 'snapshot.select.statement.overrides.\[DB\_NAME\].\[TABLE\_NAME\]' or 'snapshot.select.statement.overrides.\[SCHEMA\_NAME\].\[TABLE\_NAME\]', respectively. The value of those properties is the select statement to use when retrieving data from the specific table during snapshotting. A possible use case for large append-only tables is setting a specific point where to start (resume) snapshotting, in case a previous snapshotting was interrupted. |  | String |
| **snapshotTablesOrderByRowCount** (oracle) | Controls the order in which tables are processed in the initial snapshot. A `descending` value will order the tables by row count descending. A `ascending` value will order the tables by row count ascending. A value of `disabled` (the default) will disable ordering by row count. | disabled | String |
| **sourceinfoStructMaker** (oracle) | The name of the SourceInfoStructMaker class that returns SourceInfo schema and struct. | io.debezium.connector.oracle.OracleSourceInfoStructMaker | String |
| **statisticsMetricsEnabled** (oracle) | Enable to collect various kind of statistics, like latencies in record processing, and derived data like quantiles. By default collecting statistics is enabled. | true | boolean |
| **streamingDelayMs** (oracle) | A delay period after the snapshot is completed and the streaming begins, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **tableExcludeList** (oracle) | A comma-separated list of regular expressions that match the fully-qualified names of tables to be excluded from monitoring. |  | String |
| **tableFilterExcludedCacheSize** (oracle) | The maximum number of excluded tables whose filter decision is cached. Beyond it the least recently used decisions are evicted and evaluated again when asked for. The default of 0 keeps every decision, which is fastest, but takes memory in proportion to the number of excluded tables on the server. | 0 | int |
| **tableIncludeList** (oracle) | The tables for which changes are to be captured. |  | String |
| **timePrecisionMode** (oracle) | Time, date, and timestamps can be represented with different kinds of precisions, including: 'adaptive' (the default) bases the precision of time, date, and timestamp values on the database column’s precision; 'adaptive\_time\_microseconds' like 'adaptive' mode, but TIME fields always use microseconds precision; 'connect' always represents time, date, and timestamp values using Kafka Connect’s built-in representations for Time, Date, and Timestamp, which uses millisecond precision regardless of the database columns' precision; 'isostring' represents time, date, and timestamp values as ISO-8601 formatted strings at the UTC time zone; 'structured' represents time, date, timestamp, and datetime values as Kafka Connect structs with separate calendar and clock components; 'microseconds' always represents time, date, and timestamp values using microsecond precision; 'nanoseconds' always represents time, date, and timestamp values using nanosecond precision. | adaptive | String |
| **tombstonesOnDelete** (oracle) | Whether delete operations should be represented by a delete event and a subsequent tombstone event (true) or only by a delete event (false). Emitting the tombstone event (the default behavior) allows Kafka to completely delete all events pertaining to the given key once the source record got deleted. | false | boolean |
| **topicNamingStrategy** (oracle) | The name of the TopicNamingStrategy class that should be used to determine the topic name for data change, schema change, transaction, heartbeat event etc. | io.debezium.schema.SchemaTopicNamingStrategy | String |
| **topicPrefix** (oracle) | **Required** Topic prefix that identifies and provides a namespace for the particular database server/cluster is capturing changes. The topic prefix should be unique across all other connectors, since it is used as a prefix for all Kafka topic names that receive events emitted by this connector. Only alphanumeric characters, hyphens, dots and underscores must be accepted. |  | String |
| **transactionMetadataFactory** (oracle) | Class to make transaction context & transaction struct/schemas. | io.debezium.pipeline.txmetadata.DefaultTransactionMetadataFactory | String |
| **unavailableValuePlaceholder** (oracle) | Specify the constant that will be provided by Debezium to indicate that the original value is unavailable and not provided by the database. | \_\_debezium\_unavailable\_value | String |
| **xstreamOutServerName** (oracle) | Name of the XStream Outbound server to connect to. |  | String |

## Message Headers

The Debezium Oracle Connector component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDebeziumSourceMetadata** (consumer) Constant: [`HEADER_SOURCE_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-debezium-oracle/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_SOURCE_METADATA) | The source block of the change event as a Map: the connector name, the database, schema and table names, the position in the database log, and so on. Its fields depend on the connector, see the Debezium documentation of the connector. |  | Map |
| **CamelDebeziumIdentifier** (consumer) Constant: [`HEADER_IDENTIFIER`](https://javadoc.io/doc/org.apache.camel/camel-debezium-oracle/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_IDENTIFIER) | The Kafka topic name that Debezium gives the event: for a row change the topic prefix, the database or schema name and the table name, for example dbserver1.inventory.customers. |  | String |
| **CamelDebeziumKey** (consumer) Constant: [`HEADER_KEY`](https://javadoc.io/doc/org.apache.camel/camel-debezium-oracle/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_KEY) | The key of the event as a Kafka Connect Struct, usually the primary key columns of the row. Null for a table without a primary key. |  | Struct |
| **CamelDebeziumOperation** (consumer) Constant: [`HEADER_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-debezium-oracle/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_OPERATION) | The operation of the change event: c for create (insert), u for update, d for delete, r for a read of a snapshot, and t (truncate) or m (message) on the connectors that send them. Not set for an event without an operation, such as a schema change event. |  | String |
| **CamelDebeziumTimestamp** (consumer) Constant: [`HEADER_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-debezium-oracle/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_TIMESTAMP) | The time in milliseconds since the epoch at which the connector processed the event, from the system clock of its JVM (the ts\_ms field of the event). Also set as the CamelMessageTimestamp header. |  | Long |
| **CamelDebeziumBefore** (consumer) Constant: [`HEADER_BEFORE`](https://javadoc.io/doc/org.apache.camel/camel-debezium-oracle/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_BEFORE) | The row before the change as a Kafka Connect Struct, for an update or a delete when the connector provides it. Null for an insert and a snapshot read. |  | Struct |
| **CamelDebeziumDdlSQL** (consumer) Constant: [`HEADER_DDL_SQL`](https://javadoc.io/doc/org.apache.camel/camel-debezium-oracle/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_DDL_SQL) | The DDL statement of a schema change event. Not set for a row change. |  | String |

## Message Body

The message body at each side of the Debezium Oracle Connector component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` or `null` (`org.apache.kafka.connect.data.Struct`) | The row after the change as a Kafka Connect Struct, which converts to a Map: convert it before a marshal, as its toString is not JSON. No body for a delete, a tombstone or a schema change event; the operation, the key, the row before the change and the DDL are in headers.
Not known when `additionalProperties` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).