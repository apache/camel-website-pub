# Debezium MongoDB Connector

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Your route gets a message for each document that is added, changed or deleted in a MongoDB database. Debezium uses the change streams of MongoDB for this.

-   **Category**: Database
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/debezium-mongodb.md), [Quarkus](../../camel-quarkus/next/reference/extensions/debezium-mongodb.md) (JVM and native)
-   **Secrets**: [`mongodbPassword`](#_endpoint_query_option_mongodbPassword), [`notificationHttpAuthorization`](#_endpoint_query_option_notificationHttpAuthorization), [`mongodbSslKeystorePassword`](#_endpoint_query_option_mongodbSslKeystorePassword), [`mongodbSslTruststorePassword`](#_endpoint_query_option_mongodbSslTruststorePassword)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-debezium-mongodb</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-debezium-mongodb-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-debezium-mongodb</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-debezium-mongodb` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (128) | [Component Options](#_generated_component) (127) | [Message Headers](#_generated_headers) (8) | [Message Body](#_generated_body)

> **Tip**
> The page [Debezium](debezium-summary.md) is the same for all databases: what is in the message, how to get JSON, where the position is saved, and what happens when something goes wrong. Read it first.

## Example

This route writes each change of the collection `orders` in the database `shop` into the log:

**Java**

```java
from("debezium-mongodb:orders?collectionIncludeList=shop.orders"
    + "&offsetStorageFileName=data/orders.dat")
    .log("${header.CamelDebeziumOperation}: ${body}");
```

**XML**

```xml
<route>
  <from uri="debezium-mongodb:orders?collectionIncludeList=shop.orders&amp;
             offsetStorageFileName=data/orders.dat"/>
  <log message="${header.CamelDebeziumOperation}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: debezium-mongodb:orders
      parameters:
        collectionIncludeList: shop.orders
        offsetStorageFileName: data/orders.dat
      steps:
        - log:
            message: "${header.CamelDebeziumOperation}: ${body}"
```

How to connect goes into `application.properties`:

```properties
camel.component.debezium-mongodb.mongodb-connection-string = mongodb://localhost:27017/?replicaSet=rs0
camel.component.debezium-mongodb.mongodb-user = debezium
camel.component.debezium-mongodb.mongodb-password = {{env:DB_PASSWORD}}
camel.component.debezium-mongodb.topic-prefix = shop
```

> **Note**
> You always need a user and a password, also when your MongoDB works without them.

## Read the Document

The body is the whole document as JSON text, and not a `Struct` as with the other databases:

```json
{"_id": 9, "product": "tent", "amount": 2, "price": {"$numberDecimal": "99.95"}}
```

After a document was deleted, there is no body. So look at the operation first, before you read the JSON:

**Java**

```java
from("debezium-mongodb:orders?collectionIncludeList=shop.orders"
    + "&offsetStorageFileName=data/orders.dat")
    .filter(header("CamelDebeziumOperation").isNotEqualTo("d"))
        .unmarshal().json()
        .log("${body[product]}: ${body[amount]}");
```

**XML**

```xml
<route>
  <from uri="debezium-mongodb:orders?collectionIncludeList=shop.orders&amp;
             offsetStorageFileName=data/orders.dat"/>
  <filter>
    <simple>${header.CamelDebeziumOperation} != 'd'</simple>
    <unmarshal>
      <json/>
    </unmarshal>
    <log message="${body[product]}: ${body[amount]}"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: debezium-mongodb:orders
      parameters:
        collectionIncludeList: shop.orders
        offsetStorageFileName: data/orders.dat
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.CamelDebeziumOperation} != 'd'"
            steps:
              - unmarshal:
                  json: {}
              - log:
                  message: "${body[product]}: ${body[amount]}"
```

For a changed document, the header `CamelDebeziumUpdateDescription` is a `Map` that says what is different. `updatedFields` has the new values as JSON text, such as `{"amount": 2}`, and `removedFields` has the names of the fields that are gone.

Debezium reads the whole document a moment after the change. So when it was changed twice, you can see the second change already in the first message. And when it was deleted in the meantime, the body is empty. With `captureModePostImage=off`, Debezium does not read it, and you only get the description.

## The Document Before the Change

By default, `CamelDebeziumBefore` is empty. With MongoDB 6 or later, you can have it. Tell MongoDB to keep the old documents of the collection:

```javascript
db.runCommand({ collMod: "orders",
  changeStreamPreAndPostImages: { enabled: true } })
```

Then set `captureModePreImage=when_available` in your route. The header has the JSON text of the document as it was, also for a deleted one.

## Prepare the Database

Change streams only work with a replica set or a sharded cluster. MongoDB Atlas always has one. A single server can be a replica set too, see below. The user needs the right to read:

```javascript
db.getSiblingDB("admin").createUser({
  user: "debezium", pwd: "secret",
  roles: [ { role: "read", db: "shop" }, { role: "read", db: "local" },
           { role: "read", db: "config" } ]
})
```

MongoDB keeps the changes for some time, until its log (the _oplog_) is full. Your application must not be stopped for longer than this.

## The File

Debezium saves its position in the file of `offsetStorageFileName`. Keep it, also in a container. The folder must exist before you start. See [Where the Position Is Saved](debezium-summary.md#_where_the_position_is_saved) for what happens when it is lost, and for how to use Kafka instead.

## Try It

Start MongoDB on your machine as a replica set with one server:

```bash
docker run -d --name mongodb -p 27017:27017 mongo:8 --replSet rs0
docker exec mongodb mongosh --eval \
  'rs.initiate({_id: "rs0", members: [{_id: 0, host: "localhost:27017"}]})'

docker exec -it mongodb mongosh shop
```

Create the user from above, and the folder `data`, and run the route. Then add a document, and it comes at once:

```javascript
db.orders.insertOne({ product: "bike", amount: 1 })
```

Debezium explains all the details on its page for [MongoDB](https://debezium.io/documentation/reference/3.8/connectors/mongodb.html).

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Debezium MongoDB Connector endpoint is configured using URI syntax:

```
debezium-mongodb:name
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
| **binaryHandlingMode** (mongodb) | Specify how binary (blob, binary, etc.) columns should be represented in change events, including: 'bytes' represents binary data as byte array (default); 'base64' represents binary data as base64-encoded string; 'base64-url-safe' represents binary data as base64-url-safe-encoded string; 'hex' represents binary data as hex-encoded (base16) string. | bytes | String |
| **captureModePostImage** (mongodb) | Controls how to retrieve the full document after an update. 'off' does not request the updated document; 'lookup' (the default) uses a separate lookup; 'post\_image' requests MongoDB post-images when available; 'post\_image\_required' fails if a post-image is unavailable. Post-images require MongoDB 6.0 or newer and must be enabled on the collection. With regex filters and deployment or database capture scope, required images can be needed for events from excluded collections. When explicitly set, this property takes precedence over capture.mode and capture.mode.full.update.type. | lookup | String |
| **captureModePreImage** (mongodb) | Controls how to retrieve the document before a change. 'off' (the default) does not request pre-images; 'when\_available' requests MongoDB pre-images when available; 'required' fails if a pre-image is unavailable. Pre-images require MongoDB 6.0 or newer and must be enabled on the collection. With regex filters and deployment or database capture scope, required images can be needed for events from excluded collections. When explicitly set, this property takes precedence over capture.mode. | off | String |
| **captureScope** (mongodb) | The scope of captured changes. Options include: 'deployment' (the default) to capture changes from the entire MongoDB deployment; 'database' to capture changes from a specific MongoDB database’collection' to capture changes from a specific MongoDB collection. | deployment | String |
| **captureStartOpTime** (mongodb) | If no existing offset is detected, Debezium will start streaming from the given packed BSON timestamp. Cannot be used with capture.start.timestamp unless set to -1 (disabled). | \-1 | long |
| **captureStartTimestamp** (mongodb) | If no existing offset is detected, Debezium will start streaming from this timestamp. Accepts integer Unix seconds, ISO-8601 with a UTC offset and whole-second precision, or a BSON timestamp in Extended JSON format. Cannot be used with capture.start.op.time unless that property is set to -1 (disabled). |  | String |
| **captureTarget** (mongodb) | The target to capture changes from. For 'database' scope, this is the database name. For 'collection' scope, this is the collection name as {databaseName}.{collectionName}. |  | String |
| **collectionExcludeList** (mongodb) | A comma-separated list of regular expressions or literals that match the collection names for which changes are to be excluded. |  | String |
| **collectionIncludeList** (mongodb) | A comma-separated list of regular expressions or literals that match the collection names for which changes are to be captured. |  | String |
| **connectionValidationTimeoutMs** (mongodb) | The maximum time in milliseconds to wait for connection validation to complete. Defaults to 60 seconds. | 1m | long |
| **converters** (mongodb) | Optional list of custom converters that would be used instead of default ones. The converters are defined using '\\{converter.prefix}.type' config option and configured using options '\\{converter.prefix}.{option}'. |  | String |
| **cursorBufferMaxBytes** (mongodb) | The maximum approximate size in bytes of the change stream events that the connector prefetches from MongoDB and holds in memory before they are placed into the change event queue. The size of each event is estimated from its decoded documents. This limit applies in addition to 'cursor.buffer.max.events'. Defaults to 0, which means the feature is not enabled. | 0 | long |
| **cursorBufferMaxEvents** (mongodb) | The maximum number of change stream events that the connector prefetches from MongoDB and holds in memory before they are placed into the change event queue. Buffered events are fully decoded documents and are not counted by 'max.queue.size.in.bytes', so lowering this value limits memory usage when capturing large documents. If not set or set to '0', the value of 'max.batch.size' is used. |  | int |
| **cursorMaxAwaitTimeMs** (mongodb) | The maximum processing time in milliseconds to wait for the oplog cursor to process a single poll request. |  | int |
| **cursorOversizeHandlingMode** (mongodb) | The strategy used to handle change events for documents exceeding specified BSON size. Options include: 'fail' (the default) the connector fails if the total size of change event exceed the maximum BSON size’skip' any change events for documents exceeding the maximum size will be ignored’split' change events exceeding the maximum BSON size will be split using the $changeStreamSplitLargeEvent aggregation. | fail | String |
| **cursorOversizeSkipThreshold** (mongodb) | The maximum allowed size of the stored document for which change events are processed. This includes both, the size before and after database operation, more specifically this limits the size of fullDocument and fullDocumentBeforeChange filed of MongoDB change events. | 0 | int |
| **cursorPipeline** (mongodb) | Applies processing to change events as part of the the standard MongoDB aggregation stream pipeline. A pipeline is a MongoDB aggregation pipeline composed of instructions to the database to filter or transform data. This can be used customize the data that the connector consumes. Note that this comes after the internal pipelines used to support the connector (e.g. filtering database and collection names). |  | String |
| **cursorPipelineOrder** (mongodb) | The order used to construct the effective MongoDB aggregation stream pipeline Options include: 'internal\_first' (the default) Internal stages defined by the connector are applied first; 'user\_first' Stages defined by the 'cursor.pipeline' property are applied first; 'user\_only' Stages defined by the 'cursor.pipeline' property will replace internal stages defined by the connector;. | internal\_first | String |
| **customMetricTags** (mongodb) | A comma-separated list of key-value pairs that are appended to the MBean object name. Keys must be valid JMX ObjectName property keys. For example: k1=v1,k2=v2. |  | String |
| **customSanitizePattern** (mongodb) | Regular expression identifying configuration keys whose values should be masked. When set, this custom pattern replaces Debeziums default password masking pattern. | .\*secret$|.\*password$|.\*token$|.\*sasl\\.jaas\\.config$|.\*basic\\.auth\\.user\\.info|.\*registry\\.auth\\.client-secret|.\*credentials\\.json$|.\*connectionstring$|.\*connection\\.string$|.\*authorization$ | String |
| **databaseExcludeList** (mongodb) | A comma-separated list of regular expressions or literals that match the database names for which changes are to be excluded. |  | String |
| **databaseIncludeList** (mongodb) | A comma-separated list of regular expressions or literals that match the database names for which changes are to be captured. |  | String |
| **errorsMaxRetries** (mongodb) | The maximum number of retries on connection errors before failing (-1 = no limit, 0 = disabled, > 0 = num of retries). | \-1 | int |
| **eventConvertingFailureHandlingMode** (mongodb) | Specify how failures during converting of event should be handled, including: 'fail' throw an exception that the column of event conversion is failed with unmatched schema type, causing the connector to be stopped. it could need schema recovery to covert successfully; 'warn' (the default) the value of column of event that conversion failed will be null and be logged with warn level; 'skip' the value of column of event that conversion failed will be null and be logged with debug level. | warn | String |
| **eventProcessingFailureHandlingMode** (mongodb) | Specify how failures during processing of events (i.e. when encountering a corrupted event) should be handled, including: 'fail' (the default) an exception indicating the problematic event and its position is raised, causing the connector to be stopped; 'warn' the problematic event and its position will be logged and the event will be skipped; 'ignore' the problematic event will be skipped. | fail | String |
| **executorShutdownTimeoutMs** (mongodb) | The maximum time in milliseconds to wait for task executor to shut down. | 4s | long |
| **extendedHeadersEnabled** (mongodb) | Enable/Disable Debezium context headers that provides essential metadata for tracking and identifying the source of CDC events in downstream processing systems. | true | boolean |
| **fieldExcludeList** (mongodb) | A comma-separated list of the fully-qualified names of fields that should be excluded from change event message values. |  | String |
| **fieldNameAdjustmentMode** (mongodb) | Specify how field names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **fieldRenames** (mongodb) | A comma-separated list of the fully-qualified replacements of fields that should be used to rename fields in change event message values. Fully-qualified replacements for fields are of the form databaseName.collectionName.fieldName.nestedFieldName:newNestedFieldName, where databaseName and collectionName may contain the wildcard (\*) which matches any characters, the colon character (:) is used to determine rename mapping of field. |  | String |
| **filtersMatchMode** (mongodb) | The mode used by the aggregation pipeline to match events based on included/excluded database and collection namesOptions include: 'regex' (the default) Database and collection includes/excludes are evaluated as regular expressions; 'literal' Database and collection includes/excludes are evaluated as comma-separated list of string literals;. | regex | String |
| **guardrailCollectionsLimitAction** (mongodb) | Specify the action to take when a guardrail collections limit is exceeded: 'warn' (the default) logs a warning message and continues processing; 'fail' stops the connector with an error. | warn | String |
| **guardrailCollectionsMax** (mongodb) | The maximum number of collections or tables that can be captured by the connector. When this limit is exceeded, the action specified by 'guardrail.collections.limit.action' will be taken. Set to 0 to disable this guardrail. | 0 | int |
| **heartbeatIntervalMs** (mongodb) | Length of an interval in milli-seconds in in which the connector periodically sends heartbeat messages to a heartbeat topic. Use 0 to disable heartbeat messages. Disabled by default. | 0ms | int |
| **heartbeatTopicsPrefix** (mongodb) | The prefix that is used to name heartbeat topics.Defaults to \_\_debezium-heartbeat. | \_\_debezium-heartbeat | String |
| **incrementalSnapshotAllowSchemaChanges** (mongodb) | Detect schema change during an incremental snapshot and re-select a current chunk to avoid locking DDLs. Note that changes to a primary key are not supported and can cause incorrect results if performed during an incremental snapshot. Another limitation is that if a schema change affects only columns' default values, then the change won’t be detected until the DDL is processed from the binlog stream. This doesn’t affect the snapshot events' values, but the schema of snapshot events may have outdated defaults. | false | boolean |
| **incrementalSnapshotChunkSize** (mongodb) | The maximum size of chunk (number of documents/rows) for incremental snapshotting. | 1024 | int |
| **incrementalSnapshotWatermarkingStrategy** (mongodb) | Specify the strategy used for watermarking during an incremental snapshot: 'insert\_insert' both open and close signal is written into signal data collection (default); 'insert\_delete' only open signal is written on signal data collection, the close will delete the relative open signal;. | INSERT\_INSERT | String |
| **jsonSerializationMode** (mongodb) | Controls the Extended JSON serialization mode used for MongoDB event payload fields. Options include: 'legacy' (the default) uses MongoDB Extended JSON v1 strict mode for full document fields and MongoDB Extended JSON v2 relaxed mode for update fields. 'strict' uses MongoDB Extended JSON v1 strict mode. 'extended' uses MongoDB Extended JSON v2 canonical mode. 'relaxed' uses MongoDB Extended JSON v2 relaxed mode. | legacy | String |
| **legacySnapshotMaxThreads** (mongodb) | When enabled, uses the legacy table-per-thread parallel snapshot algorithm. When set to false (the default), tables are split into chunks and processed across all snapshot threads, allowing for higher concurrency for snapshots. | false | boolean |
| **maxBatchSize** (mongodb) | Maximum size of each batch of source records. Defaults to 2048. | 2048 | int |
| **maxQueueSize** (mongodb) | Maximum size of the queue for change events read from the database log but not yet recorded or forwarded. Defaults to 8192, and should always be larger than the maximum batch size. | 8192 | int |
| **maxQueueSizeInBytes** (mongodb) | Maximum size of the queue in bytes for change events read from the database log but not yet recorded or forwarded. Defaults to 0. Mean the feature is not enabled. | 0 | long |
| **mongodbAuthenticationClass** (mongodb) | This class must implement the 'MongoDbAuthProvider' interface and is called on each app boot to provide the MongoDB credentials from the provided config. | io.debezium.connector.mongodb.connection.DefaultMongoDbAuthProvider | String |
| **mongodbAuthsource** (mongodb) | Database containing user credentials. | admin | String |
| **mongodbConnectionString** (mongodb) | **Required** Database connection string. |  | String |
| **mongodbConnectTimeoutMs** (mongodb) | The connection timeout, given in milliseconds. Defaults to 10 seconds (10,000 ms). | 10s | int |
| **mongodbHeartbeatFrequencyMs** (mongodb) | The frequency that the cluster monitor attempts to reach each server. Defaults to 10 seconds (10,000 ms). | 10s | int |
| **mongodbPassword** (mongodb) | Password to be used when connecting to MongoDB, if necessary. |  | String |
| **mongodbPollIntervalMs** (mongodb) | Interval for looking for new, removed, or changed replica sets, given in milliseconds. Defaults to 30 seconds (30,000 ms). | 30s | long |
| **mongodbServerSelectionTimeoutMs** (mongodb) | The server selection timeout, given in milliseconds. Defaults to 10 seconds (10,000 ms). | 30s | int |
| **mongodbSocketTimeoutMs** (mongodb) | The socket timeout, given in milliseconds. Defaults to 0 ms. | 0ms | int |
| **mongodbSslEnabled** (mongodb) | Should connector use SSL to connect to MongoDB instances. | false | boolean |
| **mongodbSslInvalidHostnameAllowed** (mongodb) | Whether invalid host names are allowed when using SSL. If true the connection will not prevent man-in-the-middle attacks. | false | boolean |
| **mongodbSslKeystore** (mongodb) | The location of the key store file. This is optional and can be used for two-way authentication between the client and the MongoDB Server. |  | String |
| **mongodbSslKeystorePassword** (mongodb) | The password for the key store file. This is optional and only needed if 'mongodb.ssl.keystore' is configured. |  | String |
| **mongodbSslKeystoreType** (mongodb) | The type of key store file. This is optional and only needed if 'mongodb.ssl.keystore' is configured. | PKCS12 | String |
| **mongodbSslTruststore** (mongodb) | The location of the trust store file for the server certificate verification. |  | String |
| **mongodbSslTruststorePassword** (mongodb) | The password for the trust store file. Used to check the integrity of the truststore, and unlock the truststore. |  | String |
| **mongodbSslTruststoreType** (mongodb) | The type of trust store file. This is optional and only needed if 'mongodb.ssl.truststore' is configured. | PKCS12 | String |
| **mongodbUser** (mongodb) | Database user for connecting to MongoDB, if necessary. |  | String |
| **notificationEnabledChannels** (mongodb) | List of notification channels names that are enabled. |  | String |
| **notificationHttpAllowPrivateNetworks** (mongodb) | When true, the SSRF guard permits notification URLs that resolve to loopback, site-local or link-local addresses (e.g. an in-cluster Service). Defaults to false so only public addresses are allowed. | false | boolean |
| **notificationHttpAuthorization** (mongodb) | The complete value of the Authorization header sent with every HTTP notification request, e.g. 'Bearer {token}' or 'Basic {base64}'. Omitted when unset. |  | String |
| **notificationHttpRetries** (mongodb) | Number of retries after the first failed HTTP notification delivery attempt. Terminal notifications (COMPLETED/ABORTED/SKIPPED) are always retried at least 3 times. | 2 | int |
| **notificationHttpTimeoutMs** (mongodb) | Connect and read timeout, in milliseconds, for HTTP notification delivery. | 5s | int |
| **notificationHttpUrl** (mongodb) | The URL to which notifications are POSTed as JSON. Required when 'http' is in the list of enabled channels. |  | String |
| **notificationSinkTopicName** (mongodb) | The name of the topic for the notifications. This is required in case 'sink' is in the list of enabled channels. |  | String |
| **openlineageIntegrationConfigFilePath** (mongodb) | Path to OpenLineage file configuration. See [https://openlineage.io/docs/client/java/configuration](https://openlineage.io/docs/client/java/configuration). | ./openlineage.yml | String |
| **openlineageIntegrationDatasetKafkaBootstrapServers** (mongodb) | The Kafka bootstrap server address used as input/output namespace/. |  | String |
| **openlineageIntegrationEnabled** (mongodb) | Enable Debezium to emit data lineage metadata through OpenLineage API. | false | boolean |
| **openlineageIntegrationJobDescription** (mongodb) | The job’s description emitted by Debezium. | Debezium change data capture job | String |
| **openlineageIntegrationJobNamespace** (mongodb) | The job’s namespace emitted by Debezium. |  | String |
| **openlineageIntegrationJobOwners** (mongodb) | The job’s owners emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **openlineageIntegrationJobTags** (mongodb) | The job’s tags emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **pollIntervalMs** (mongodb) | Time to wait for new change events to appear after receiving no events, given in milliseconds. Defaults to 500 ms. Values will be capped at 5000 ms. | 500ms | long |
| **postProcessors** (mongodb) | Optional list of post processors. The processors are defined using '\\{post.processor.prefix}.type' config option and configured using options '\\{post.processor.prefix}.{option}'. |  | String |
| **provideTransactionMetadata** (mongodb) | Enables transaction metadata extraction together with event counting. | false | boolean |
| **queryFetchSize** (mongodb) | The maximum number of change stream documents returned in each batch from MongoDB. A value of '0' uses the server default batch size. | 0 | int |
| **retriableRestartConnectorWaitMs** (mongodb) | Time to wait before restarting connector after retriable exception occurs. Defaults to 10000ms. | 10s | long |
| **schemaHistoryInternalFileFilename** (mongodb) | The path to the file that will be used to record the database schema history. |  | String |
| **schemaNameAdjustmentMode** (mongodb) | Specify how schema names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **signalDataCollection** (mongodb) | The name of the data collection that is used to send signals/commands to Debezium. For multi-partition mode connectors, multiple signal data collections can be specified as a comma-separated list. Signaling is disabled when not set. |  | String |
| **signalDataCollectionValidationEnabled** (mongodb) | Enables validation of 'signal.data.collection': existence, accepted shape, and (where applicable) column count and sizing. | false | boolean |
| **signalEmitFailureBackoffMs** (mongodb) | Duration to sleep for after encountering an error emitting a window event, given in milliseconds. Defaults to 10 seconds. | 10s | long |
| **signalEmitFailureMaxRetries** (mongodb) | The maximum number of retries after encountering an error emitting a window event (-1 = no limit, 0 = disabled, > 0 = num of retries). Defaults to 0. | 0 | int |
| **signalEnabledChannels** (mongodb) | List of channels names that are enabled. Source channel is enabled by default. | source | String |
| **signalPollIntervalMs** (mongodb) | Interval for looking for new signals in registered channels, given in milliseconds. Defaults to 5 seconds. | 5s | long |
| **skipMessagesWithoutChange** (mongodb) | Enable to skip publishing messages when there is no change in included columns.This would essentially filter messages to be sent when there is no change in columns included as per column.include.list/column.exclude.list.For Postgres - this would require REPLICA IDENTITY of table to be FULL. | false | boolean |
| **skippedOperations** (mongodb) | The comma-separated list of operations to skip during streaming, defined as: 'c' for inserts/create; 'u' for updates; 'd' for deletes, 't' for truncates, and 'none' to indicate nothing skipped. By default, only truncate operations will be skipped. | t | String |
| **snapshotCollectionFilterOverrides** (mongodb) | This property contains a comma-separated list of {dbName}.{collectionName}, for which the initial snapshot may be a subset of data present in the data source. The subset would be defined by mongodb filter query specified as value for property snapshot.collection.filter.override.{dbname}.{collectionName}. |  | String |
| **snapshotDelayMs** (mongodb) | A delay period before a snapshot will begin, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **snapshotFetchSize** (mongodb) | The maximum number of records that should be loaded into memory while performing a snapshot. |  | int |
| **snapshotIncludeCollectionList** (mongodb) | This setting must be set to specify a list of tables/collections whose snapshot must be taken on creating or restarting the connector. |  | String |
| **snapshotMaxThreads** (mongodb) | The maximum number of threads used to perform the snapshot. Defaults to 1. | 1 | int |
| **snapshotMaxThreadsMultiplier** (mongodb) | The factor used to scale the number of snapshot chunks per table. The default behavior is to take 'row\_count/snapshot.max.threads' to compute the number of rows per chunks. This may not be ideal for larger tables, and using the multiplier, the formula is adjusted to increase the number of chunks by using 'row\_count/(snapshot.max.threads \* snapshot.max.threads.multiplier). | 1 | int |
| **snapshotMode** (mongodb) | The criteria for running a snapshot upon startup of the connector. Select one of the following snapshot options: 'initial' (default): If the connector does not detect any offsets for the logical server name, it runs a snapshot that captures the current full state of the configured tables. After the snapshot completes, the connector begins to stream changes from the oplog. 'never': The connector does not run a snapshot. Upon first startup, the connector immediately begins reading from the beginning of the oplog. | initial | String |
| **snapshotModeConfigurationBasedSnapshotData** (mongodb) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnDataError** (mongodb) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnSchemaError** (mongodb) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotSchema** (mongodb) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedStartStream** (mongodb) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the stream should start or not after snapshot. | false | boolean |
| **snapshotModeCustomName** (mongodb) | When 'snapshot.mode' is set as custom, this setting must be set to specify a the name of the custom implementation provided in the 'name()' method. The implementations must implement the 'Snapshotter' interface and is called on each app boot to determine whether to do a snapshot. |  | String |
| **sourceinfoStructMaker** (mongodb) | The name of the SourceInfoStructMaker class that returns SourceInfo schema and struct. | io.debezium.connector.mongodb.MongoDbSourceInfoStructMaker | String |
| **statisticsMetricsEnabled** (mongodb) | Enable to collect various kind of statistics, like latencies in record processing, and derived data like quantiles. By default collecting statistics is enabled. | true | boolean |
| **streamingDelayMs** (mongodb) | A delay period after the snapshot is completed and the streaming begins, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **tombstonesOnDelete** (mongodb) | Whether delete operations should be represented by a delete event and a subsequent tombstone event (true) or only by a delete event (false). Emitting the tombstone event (the default behavior) allows Kafka to completely delete all events pertaining to the given key once the source record got deleted. | false | boolean |
| **topicNamingStrategy** (mongodb) | The name of the TopicNamingStrategy class that should be used to determine the topic name for data change, schema change, transaction, heartbeat event etc. | io.debezium.schema.DefaultTopicNamingStrategy | String |
| **topicPrefix** (mongodb) | **Required** Topic prefix that identifies and provides a namespace for the particular database server/cluster is capturing changes. The topic prefix should be unique across all other connectors, since it is used as a prefix for all Kafka topic names that receive events emitted by this connector. Only alphanumeric characters, hyphens, dots and underscores must be accepted. |  | String |
| **transactionMetadataFactory** (mongodb) | Class to make transaction context & transaction struct/schemas. | io.debezium.pipeline.txmetadata.DefaultTransactionMetadataFactory | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.debezium-mongodb.`

All 127 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **additionalProperties** (consumer) | Properties for the Debezium engine and connector that have no option of their own, such as the Kafka brokers of the KafkaOffsetBackingStore or single message transformations, for example additionalProperties.bootstrap.servers=localhost:9092. This is a multi-value option with prefix: additionalProperties. |  | Map |
| **breakOnFirstError** (consumer) | Whether to stop at a change event that the route failed to process, without saving its position. The Debezium engine then stops with a failure. With restartOnFailure, a new engine gets the same event again after restartDelay, so an event that always fails is tried again and again, and the events after it wait. Without it, the route receives no more events until it is restarted, and then gets the same event again. An exception that the error handler has handled, such as by a dead letter channel, is not a failure. When false, the exception handler gets the exception, and the consumer continues with the next event. | false | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **configuration** (consumer) | A shared configuration with the default connector options of all the endpoints of this component. Each endpoint uses a copy, which its own options override. |  | MongoDbConnectorEmbeddedDebeziumConfiguration |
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
| **binaryHandlingMode** (mongodb) | Specify how binary (blob, binary, etc.) columns should be represented in change events, including: 'bytes' represents binary data as byte array (default); 'base64' represents binary data as base64-encoded string; 'base64-url-safe' represents binary data as base64-url-safe-encoded string; 'hex' represents binary data as hex-encoded (base16) string. | bytes | String |
| **captureModePostImage** (mongodb) | Controls how to retrieve the full document after an update. 'off' does not request the updated document; 'lookup' (the default) uses a separate lookup; 'post\_image' requests MongoDB post-images when available; 'post\_image\_required' fails if a post-image is unavailable. Post-images require MongoDB 6.0 or newer and must be enabled on the collection. With regex filters and deployment or database capture scope, required images can be needed for events from excluded collections. When explicitly set, this property takes precedence over capture.mode and capture.mode.full.update.type. | lookup | String |
| **captureModePreImage** (mongodb) | Controls how to retrieve the document before a change. 'off' (the default) does not request pre-images; 'when\_available' requests MongoDB pre-images when available; 'required' fails if a pre-image is unavailable. Pre-images require MongoDB 6.0 or newer and must be enabled on the collection. With regex filters and deployment or database capture scope, required images can be needed for events from excluded collections. When explicitly set, this property takes precedence over capture.mode. | off | String |
| **captureScope** (mongodb) | The scope of captured changes. Options include: 'deployment' (the default) to capture changes from the entire MongoDB deployment; 'database' to capture changes from a specific MongoDB database’collection' to capture changes from a specific MongoDB collection. | deployment | String |
| **captureStartOpTime** (mongodb) | If no existing offset is detected, Debezium will start streaming from the given packed BSON timestamp. Cannot be used with capture.start.timestamp unless set to -1 (disabled). | \-1 | long |
| **captureStartTimestamp** (mongodb) | If no existing offset is detected, Debezium will start streaming from this timestamp. Accepts integer Unix seconds, ISO-8601 with a UTC offset and whole-second precision, or a BSON timestamp in Extended JSON format. Cannot be used with capture.start.op.time unless that property is set to -1 (disabled). |  | String |
| **captureTarget** (mongodb) | The target to capture changes from. For 'database' scope, this is the database name. For 'collection' scope, this is the collection name as {databaseName}.{collectionName}. |  | String |
| **collectionExcludeList** (mongodb) | A comma-separated list of regular expressions or literals that match the collection names for which changes are to be excluded. |  | String |
| **collectionIncludeList** (mongodb) | A comma-separated list of regular expressions or literals that match the collection names for which changes are to be captured. |  | String |
| **connectionValidationTimeoutMs** (mongodb) | The maximum time in milliseconds to wait for connection validation to complete. Defaults to 60 seconds. | 1m | long |
| **converters** (mongodb) | Optional list of custom converters that would be used instead of default ones. The converters are defined using '\\{converter.prefix}.type' config option and configured using options '\\{converter.prefix}.{option}'. |  | String |
| **cursorBufferMaxBytes** (mongodb) | The maximum approximate size in bytes of the change stream events that the connector prefetches from MongoDB and holds in memory before they are placed into the change event queue. The size of each event is estimated from its decoded documents. This limit applies in addition to 'cursor.buffer.max.events'. Defaults to 0, which means the feature is not enabled. | 0 | long |
| **cursorBufferMaxEvents** (mongodb) | The maximum number of change stream events that the connector prefetches from MongoDB and holds in memory before they are placed into the change event queue. Buffered events are fully decoded documents and are not counted by 'max.queue.size.in.bytes', so lowering this value limits memory usage when capturing large documents. If not set or set to '0', the value of 'max.batch.size' is used. |  | int |
| **cursorMaxAwaitTimeMs** (mongodb) | The maximum processing time in milliseconds to wait for the oplog cursor to process a single poll request. |  | int |
| **cursorOversizeHandlingMode** (mongodb) | The strategy used to handle change events for documents exceeding specified BSON size. Options include: 'fail' (the default) the connector fails if the total size of change event exceed the maximum BSON size’skip' any change events for documents exceeding the maximum size will be ignored’split' change events exceeding the maximum BSON size will be split using the $changeStreamSplitLargeEvent aggregation. | fail | String |
| **cursorOversizeSkipThreshold** (mongodb) | The maximum allowed size of the stored document for which change events are processed. This includes both, the size before and after database operation, more specifically this limits the size of fullDocument and fullDocumentBeforeChange filed of MongoDB change events. | 0 | int |
| **cursorPipeline** (mongodb) | Applies processing to change events as part of the the standard MongoDB aggregation stream pipeline. A pipeline is a MongoDB aggregation pipeline composed of instructions to the database to filter or transform data. This can be used customize the data that the connector consumes. Note that this comes after the internal pipelines used to support the connector (e.g. filtering database and collection names). |  | String |
| **cursorPipelineOrder** (mongodb) | The order used to construct the effective MongoDB aggregation stream pipeline Options include: 'internal\_first' (the default) Internal stages defined by the connector are applied first; 'user\_first' Stages defined by the 'cursor.pipeline' property are applied first; 'user\_only' Stages defined by the 'cursor.pipeline' property will replace internal stages defined by the connector;. | internal\_first | String |
| **customMetricTags** (mongodb) | A comma-separated list of key-value pairs that are appended to the MBean object name. Keys must be valid JMX ObjectName property keys. For example: k1=v1,k2=v2. |  | String |
| **customSanitizePattern** (mongodb) | Regular expression identifying configuration keys whose values should be masked. When set, this custom pattern replaces Debeziums default password masking pattern. | .\*secret$|.\*password$|.\*token$|.\*sasl\\.jaas\\.config$|.\*basic\\.auth\\.user\\.info|.\*registry\\.auth\\.client-secret|.\*credentials\\.json$|.\*connectionstring$|.\*connection\\.string$|.\*authorization$ | String |
| **databaseExcludeList** (mongodb) | A comma-separated list of regular expressions or literals that match the database names for which changes are to be excluded. |  | String |
| **databaseIncludeList** (mongodb) | A comma-separated list of regular expressions or literals that match the database names for which changes are to be captured. |  | String |
| **errorsMaxRetries** (mongodb) | The maximum number of retries on connection errors before failing (-1 = no limit, 0 = disabled, > 0 = num of retries). | \-1 | int |
| **eventConvertingFailureHandlingMode** (mongodb) | Specify how failures during converting of event should be handled, including: 'fail' throw an exception that the column of event conversion is failed with unmatched schema type, causing the connector to be stopped. it could need schema recovery to covert successfully; 'warn' (the default) the value of column of event that conversion failed will be null and be logged with warn level; 'skip' the value of column of event that conversion failed will be null and be logged with debug level. | warn | String |
| **eventProcessingFailureHandlingMode** (mongodb) | Specify how failures during processing of events (i.e. when encountering a corrupted event) should be handled, including: 'fail' (the default) an exception indicating the problematic event and its position is raised, causing the connector to be stopped; 'warn' the problematic event and its position will be logged and the event will be skipped; 'ignore' the problematic event will be skipped. | fail | String |
| **executorShutdownTimeoutMs** (mongodb) | The maximum time in milliseconds to wait for task executor to shut down. | 4s | long |
| **extendedHeadersEnabled** (mongodb) | Enable/Disable Debezium context headers that provides essential metadata for tracking and identifying the source of CDC events in downstream processing systems. | true | boolean |
| **fieldExcludeList** (mongodb) | A comma-separated list of the fully-qualified names of fields that should be excluded from change event message values. |  | String |
| **fieldNameAdjustmentMode** (mongodb) | Specify how field names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **fieldRenames** (mongodb) | A comma-separated list of the fully-qualified replacements of fields that should be used to rename fields in change event message values. Fully-qualified replacements for fields are of the form databaseName.collectionName.fieldName.nestedFieldName:newNestedFieldName, where databaseName and collectionName may contain the wildcard (\*) which matches any characters, the colon character (:) is used to determine rename mapping of field. |  | String |
| **filtersMatchMode** (mongodb) | The mode used by the aggregation pipeline to match events based on included/excluded database and collection namesOptions include: 'regex' (the default) Database and collection includes/excludes are evaluated as regular expressions; 'literal' Database and collection includes/excludes are evaluated as comma-separated list of string literals;. | regex | String |
| **guardrailCollectionsLimitAction** (mongodb) | Specify the action to take when a guardrail collections limit is exceeded: 'warn' (the default) logs a warning message and continues processing; 'fail' stops the connector with an error. | warn | String |
| **guardrailCollectionsMax** (mongodb) | The maximum number of collections or tables that can be captured by the connector. When this limit is exceeded, the action specified by 'guardrail.collections.limit.action' will be taken. Set to 0 to disable this guardrail. | 0 | int |
| **heartbeatIntervalMs** (mongodb) | Length of an interval in milli-seconds in in which the connector periodically sends heartbeat messages to a heartbeat topic. Use 0 to disable heartbeat messages. Disabled by default. | 0ms | int |
| **heartbeatTopicsPrefix** (mongodb) | The prefix that is used to name heartbeat topics.Defaults to \_\_debezium-heartbeat. | \_\_debezium-heartbeat | String |
| **incrementalSnapshotAllowSchemaChanges** (mongodb) | Detect schema change during an incremental snapshot and re-select a current chunk to avoid locking DDLs. Note that changes to a primary key are not supported and can cause incorrect results if performed during an incremental snapshot. Another limitation is that if a schema change affects only columns' default values, then the change won’t be detected until the DDL is processed from the binlog stream. This doesn’t affect the snapshot events' values, but the schema of snapshot events may have outdated defaults. | false | boolean |
| **incrementalSnapshotChunkSize** (mongodb) | The maximum size of chunk (number of documents/rows) for incremental snapshotting. | 1024 | int |
| **incrementalSnapshotWatermarkingStrategy** (mongodb) | Specify the strategy used for watermarking during an incremental snapshot: 'insert\_insert' both open and close signal is written into signal data collection (default); 'insert\_delete' only open signal is written on signal data collection, the close will delete the relative open signal;. | INSERT\_INSERT | String |
| **jsonSerializationMode** (mongodb) | Controls the Extended JSON serialization mode used for MongoDB event payload fields. Options include: 'legacy' (the default) uses MongoDB Extended JSON v1 strict mode for full document fields and MongoDB Extended JSON v2 relaxed mode for update fields. 'strict' uses MongoDB Extended JSON v1 strict mode. 'extended' uses MongoDB Extended JSON v2 canonical mode. 'relaxed' uses MongoDB Extended JSON v2 relaxed mode. | legacy | String |
| **legacySnapshotMaxThreads** (mongodb) | When enabled, uses the legacy table-per-thread parallel snapshot algorithm. When set to false (the default), tables are split into chunks and processed across all snapshot threads, allowing for higher concurrency for snapshots. | false | boolean |
| **maxBatchSize** (mongodb) | Maximum size of each batch of source records. Defaults to 2048. | 2048 | int |
| **maxQueueSize** (mongodb) | Maximum size of the queue for change events read from the database log but not yet recorded or forwarded. Defaults to 8192, and should always be larger than the maximum batch size. | 8192 | int |
| **maxQueueSizeInBytes** (mongodb) | Maximum size of the queue in bytes for change events read from the database log but not yet recorded or forwarded. Defaults to 0. Mean the feature is not enabled. | 0 | long |
| **mongodbAuthenticationClass** (mongodb) | This class must implement the 'MongoDbAuthProvider' interface and is called on each app boot to provide the MongoDB credentials from the provided config. | io.debezium.connector.mongodb.connection.DefaultMongoDbAuthProvider | String |
| **mongodbAuthsource** (mongodb) | Database containing user credentials. | admin | String |
| **mongodbConnectionString** (mongodb) | **Required** Database connection string. |  | String |
| **mongodbConnectTimeoutMs** (mongodb) | The connection timeout, given in milliseconds. Defaults to 10 seconds (10,000 ms). | 10s | int |
| **mongodbHeartbeatFrequencyMs** (mongodb) | The frequency that the cluster monitor attempts to reach each server. Defaults to 10 seconds (10,000 ms). | 10s | int |
| **mongodbPassword** (mongodb) | Password to be used when connecting to MongoDB, if necessary. |  | String |
| **mongodbPollIntervalMs** (mongodb) | Interval for looking for new, removed, or changed replica sets, given in milliseconds. Defaults to 30 seconds (30,000 ms). | 30s | long |
| **mongodbServerSelectionTimeoutMs** (mongodb) | The server selection timeout, given in milliseconds. Defaults to 10 seconds (10,000 ms). | 30s | int |
| **mongodbSocketTimeoutMs** (mongodb) | The socket timeout, given in milliseconds. Defaults to 0 ms. | 0ms | int |
| **mongodbSslEnabled** (mongodb) | Should connector use SSL to connect to MongoDB instances. | false | boolean |
| **mongodbSslInvalidHostnameAllowed** (mongodb) | Whether invalid host names are allowed when using SSL. If true the connection will not prevent man-in-the-middle attacks. | false | boolean |
| **mongodbSslKeystore** (mongodb) | The location of the key store file. This is optional and can be used for two-way authentication between the client and the MongoDB Server. |  | String |
| **mongodbSslKeystorePassword** (mongodb) | The password for the key store file. This is optional and only needed if 'mongodb.ssl.keystore' is configured. |  | String |
| **mongodbSslKeystoreType** (mongodb) | The type of key store file. This is optional and only needed if 'mongodb.ssl.keystore' is configured. | PKCS12 | String |
| **mongodbSslTruststore** (mongodb) | The location of the trust store file for the server certificate verification. |  | String |
| **mongodbSslTruststorePassword** (mongodb) | The password for the trust store file. Used to check the integrity of the truststore, and unlock the truststore. |  | String |
| **mongodbSslTruststoreType** (mongodb) | The type of trust store file. This is optional and only needed if 'mongodb.ssl.truststore' is configured. | PKCS12 | String |
| **mongodbUser** (mongodb) | Database user for connecting to MongoDB, if necessary. |  | String |
| **notificationEnabledChannels** (mongodb) | List of notification channels names that are enabled. |  | String |
| **notificationHttpAllowPrivateNetworks** (mongodb) | When true, the SSRF guard permits notification URLs that resolve to loopback, site-local or link-local addresses (e.g. an in-cluster Service). Defaults to false so only public addresses are allowed. | false | boolean |
| **notificationHttpAuthorization** (mongodb) | The complete value of the Authorization header sent with every HTTP notification request, e.g. 'Bearer {token}' or 'Basic {base64}'. Omitted when unset. |  | String |
| **notificationHttpRetries** (mongodb) | Number of retries after the first failed HTTP notification delivery attempt. Terminal notifications (COMPLETED/ABORTED/SKIPPED) are always retried at least 3 times. | 2 | int |
| **notificationHttpTimeoutMs** (mongodb) | Connect and read timeout, in milliseconds, for HTTP notification delivery. | 5s | int |
| **notificationHttpUrl** (mongodb) | The URL to which notifications are POSTed as JSON. Required when 'http' is in the list of enabled channels. |  | String |
| **notificationSinkTopicName** (mongodb) | The name of the topic for the notifications. This is required in case 'sink' is in the list of enabled channels. |  | String |
| **openlineageIntegrationConfigFilePath** (mongodb) | Path to OpenLineage file configuration. See [https://openlineage.io/docs/client/java/configuration](https://openlineage.io/docs/client/java/configuration). | ./openlineage.yml | String |
| **openlineageIntegrationDatasetKafkaBootstrapServers** (mongodb) | The Kafka bootstrap server address used as input/output namespace/. |  | String |
| **openlineageIntegrationEnabled** (mongodb) | Enable Debezium to emit data lineage metadata through OpenLineage API. | false | boolean |
| **openlineageIntegrationJobDescription** (mongodb) | The job’s description emitted by Debezium. | Debezium change data capture job | String |
| **openlineageIntegrationJobNamespace** (mongodb) | The job’s namespace emitted by Debezium. |  | String |
| **openlineageIntegrationJobOwners** (mongodb) | The job’s owners emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **openlineageIntegrationJobTags** (mongodb) | The job’s tags emitted by Debezium. A comma-separated list of key-value pairs.For example: k1=v1,k2=v2. |  | String |
| **pollIntervalMs** (mongodb) | Time to wait for new change events to appear after receiving no events, given in milliseconds. Defaults to 500 ms. Values will be capped at 5000 ms. | 500ms | long |
| **postProcessors** (mongodb) | Optional list of post processors. The processors are defined using '\\{post.processor.prefix}.type' config option and configured using options '\\{post.processor.prefix}.{option}'. |  | String |
| **provideTransactionMetadata** (mongodb) | Enables transaction metadata extraction together with event counting. | false | boolean |
| **queryFetchSize** (mongodb) | The maximum number of change stream documents returned in each batch from MongoDB. A value of '0' uses the server default batch size. | 0 | int |
| **retriableRestartConnectorWaitMs** (mongodb) | Time to wait before restarting connector after retriable exception occurs. Defaults to 10000ms. | 10s | long |
| **schemaHistoryInternalFileFilename** (mongodb) | The path to the file that will be used to record the database schema history. |  | String |
| **schemaNameAdjustmentMode** (mongodb) | Specify how schema names should be adjusted for compatibility with the message converter used by the connector, including: 'avro' replaces the characters that cannot be used in the Avro type name with underscore; 'avro\_unicode' replaces the underscore or characters that cannot be used in the Avro type name with corresponding unicode like \_uxxxx. Note: \_ is an escape sequence like backslash in Java;'none' does not apply any adjustment (default). | none | String |
| **signalDataCollection** (mongodb) | The name of the data collection that is used to send signals/commands to Debezium. For multi-partition mode connectors, multiple signal data collections can be specified as a comma-separated list. Signaling is disabled when not set. |  | String |
| **signalDataCollectionValidationEnabled** (mongodb) | Enables validation of 'signal.data.collection': existence, accepted shape, and (where applicable) column count and sizing. | false | boolean |
| **signalEmitFailureBackoffMs** (mongodb) | Duration to sleep for after encountering an error emitting a window event, given in milliseconds. Defaults to 10 seconds. | 10s | long |
| **signalEmitFailureMaxRetries** (mongodb) | The maximum number of retries after encountering an error emitting a window event (-1 = no limit, 0 = disabled, > 0 = num of retries). Defaults to 0. | 0 | int |
| **signalEnabledChannels** (mongodb) | List of channels names that are enabled. Source channel is enabled by default. | source | String |
| **signalPollIntervalMs** (mongodb) | Interval for looking for new signals in registered channels, given in milliseconds. Defaults to 5 seconds. | 5s | long |
| **skipMessagesWithoutChange** (mongodb) | Enable to skip publishing messages when there is no change in included columns.This would essentially filter messages to be sent when there is no change in columns included as per column.include.list/column.exclude.list.For Postgres - this would require REPLICA IDENTITY of table to be FULL. | false | boolean |
| **skippedOperations** (mongodb) | The comma-separated list of operations to skip during streaming, defined as: 'c' for inserts/create; 'u' for updates; 'd' for deletes, 't' for truncates, and 'none' to indicate nothing skipped. By default, only truncate operations will be skipped. | t | String |
| **snapshotCollectionFilterOverrides** (mongodb) | This property contains a comma-separated list of {dbName}.{collectionName}, for which the initial snapshot may be a subset of data present in the data source. The subset would be defined by mongodb filter query specified as value for property snapshot.collection.filter.override.{dbname}.{collectionName}. |  | String |
| **snapshotDelayMs** (mongodb) | A delay period before a snapshot will begin, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **snapshotFetchSize** (mongodb) | The maximum number of records that should be loaded into memory while performing a snapshot. |  | int |
| **snapshotIncludeCollectionList** (mongodb) | This setting must be set to specify a list of tables/collections whose snapshot must be taken on creating or restarting the connector. |  | String |
| **snapshotMaxThreads** (mongodb) | The maximum number of threads used to perform the snapshot. Defaults to 1. | 1 | int |
| **snapshotMaxThreadsMultiplier** (mongodb) | The factor used to scale the number of snapshot chunks per table. The default behavior is to take 'row\_count/snapshot.max.threads' to compute the number of rows per chunks. This may not be ideal for larger tables, and using the multiplier, the formula is adjusted to increase the number of chunks by using 'row\_count/(snapshot.max.threads \* snapshot.max.threads.multiplier). | 1 | int |
| **snapshotMode** (mongodb) | The criteria for running a snapshot upon startup of the connector. Select one of the following snapshot options: 'initial' (default): If the connector does not detect any offsets for the logical server name, it runs a snapshot that captures the current full state of the configured tables. After the snapshot completes, the connector begins to stream changes from the oplog. 'never': The connector does not run a snapshot. Upon first startup, the connector immediately begins reading from the beginning of the oplog. | initial | String |
| **snapshotModeConfigurationBasedSnapshotData** (mongodb) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnDataError** (mongodb) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the data should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotOnSchemaError** (mongodb) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not in case of error. | false | boolean |
| **snapshotModeConfigurationBasedSnapshotSchema** (mongodb) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the schema should be snapshotted or not. | false | boolean |
| **snapshotModeConfigurationBasedStartStream** (mongodb) | When 'snapshot.mode' is set as configuration\_based, this setting permits to specify whenever the stream should start or not after snapshot. | false | boolean |
| **snapshotModeCustomName** (mongodb) | When 'snapshot.mode' is set as custom, this setting must be set to specify a the name of the custom implementation provided in the 'name()' method. The implementations must implement the 'Snapshotter' interface and is called on each app boot to determine whether to do a snapshot. |  | String |
| **sourceinfoStructMaker** (mongodb) | The name of the SourceInfoStructMaker class that returns SourceInfo schema and struct. | io.debezium.connector.mongodb.MongoDbSourceInfoStructMaker | String |
| **statisticsMetricsEnabled** (mongodb) | Enable to collect various kind of statistics, like latencies in record processing, and derived data like quantiles. By default collecting statistics is enabled. | true | boolean |
| **streamingDelayMs** (mongodb) | A delay period after the snapshot is completed and the streaming begins, given in milliseconds. Defaults to 0 ms. | 0ms | long |
| **tombstonesOnDelete** (mongodb) | Whether delete operations should be represented by a delete event and a subsequent tombstone event (true) or only by a delete event (false). Emitting the tombstone event (the default behavior) allows Kafka to completely delete all events pertaining to the given key once the source record got deleted. | false | boolean |
| **topicNamingStrategy** (mongodb) | The name of the TopicNamingStrategy class that should be used to determine the topic name for data change, schema change, transaction, heartbeat event etc. | io.debezium.schema.DefaultTopicNamingStrategy | String |
| **topicPrefix** (mongodb) | **Required** Topic prefix that identifies and provides a namespace for the particular database server/cluster is capturing changes. The topic prefix should be unique across all other connectors, since it is used as a prefix for all Kafka topic names that receive events emitted by this connector. Only alphanumeric characters, hyphens, dots and underscores must be accepted. |  | String |
| **transactionMetadataFactory** (mongodb) | Class to make transaction context & transaction struct/schemas. | io.debezium.pipeline.txmetadata.DefaultTransactionMetadataFactory | String |

## Message Headers

The Debezium MongoDB Connector component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDebeziumSourceMetadata** (consumer) Constant: [`HEADER_SOURCE_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mongodb/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_SOURCE_METADATA) | The source block of the change event as a Map: the connector name, the database, schema and table names, the position in the database log, and so on. Its fields depend on the connector, see the Debezium documentation of the connector. |  | Map |
| **CamelDebeziumIdentifier** (consumer) Constant: [`HEADER_IDENTIFIER`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mongodb/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_IDENTIFIER) | The Kafka topic name that Debezium gives the event: for a row change the topic prefix, the database or schema name and the table name, for example dbserver1.inventory.customers. |  | String |
| **CamelDebeziumKey** (consumer) Constant: [`HEADER_KEY`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mongodb/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_KEY) | The key of the event as a Kafka Connect Struct, usually the primary key columns of the row. Null for a table without a primary key. |  | Struct |
| **CamelDebeziumOperation** (consumer) Constant: [`HEADER_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mongodb/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_OPERATION) | The operation of the change event: c for create (insert), u for update, d for delete, r for a read of a snapshot, and t (truncate) or m (message) on the connectors that send them. Not set for an event without an operation, such as a schema change event. |  | String |
| **CamelDebeziumTimestamp** (consumer) Constant: [`HEADER_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mongodb/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_TIMESTAMP) | The time in milliseconds since the epoch at which the connector processed the event, from the system clock of its JVM (the ts\_ms field of the event). Also set as the CamelMessageTimestamp header. |  | Long |
| **CamelDebeziumBefore** (consumer) Constant: [`HEADER_BEFORE`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mongodb/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_BEFORE) | The row before the change as a Kafka Connect Struct, for an update or a delete when the connector provides it. Null for an insert and a snapshot read. |  | Struct |
| **CamelDebeziumDdlSQL** (consumer) Constant: [`HEADER_DDL_SQL`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mongodb/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_DDL_SQL) | The DDL statement of a schema change event. Not set for a row change. |  | String |
| **CamelDebeziumUpdateDescription** (consumer) Constant: [`HEADER_UPDATE_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-debezium-mongodb/latest/org/apache/camel/component/debezium/DebeziumConstants.html#HEADER_UPDATE_DESCRIPTION) | If presents, the description of an update: `updatedFields` (the changed fields as a JSON String), `removedFields` (the names of the removed fields) and `truncatedArrays` (the arrays that were truncated, with their `field` and new `size`). |  | Map |

## Message Body

The message body at each side of the Debezium MongoDB Connector component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` or `null` (`java.lang.String`), as json | The document after the change as a JSON String (MongoDB extended JSON): unmarshal it to work with its fields. No body for a delete or a tombstone, nor for an update when captureModePostImage is off or the document is gone by then; the operation and the key are in headers, and the changed fields of an update in the CamelDebeziumUpdateDescription header.
Not known when `additionalProperties` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).