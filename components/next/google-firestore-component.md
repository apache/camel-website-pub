# Google Firestore

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read and write documents in Google Firestore, and get a message when one of them changes.

-   **Category**: Cloud, Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-firestore.md)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run google firestore` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-firestore</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-firestore-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-firestore` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (30) | [Component Options](#_generated_component) (14) | [Message Headers](#_generated_headers) (17) | [Message Body](#_generated_body)

## Example

This route saves a user as the document `ann` in the collection `users`:

**Java**

```java
from("direct:saveUser")
    .setBody(constant("{\"name\": \"Ann\", \"age\": 30}"))
    .to("google-firestore:users?documentId=ann")
    .log("Saved");
```

**XML**

```xml
<route>
  <from uri="direct:saveUser"/>
  <setBody>
    <constant>{"name": "Ann", "age": 30}</constant>
  </setBody>
  <to uri="google-firestore:users?documentId=ann"/>
  <log message="Saved"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:saveUser
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"name": "Ann", "age": 30}'
        - to:
            uri: google-firestore:users
            parameters:
              documentId: ann
        - log:
            message: "Saved"
```

And this one gets a message for each change in the collection, right when it happens:

**Java**

```java
from("google-firestore:users?realtimeUpdates=true")
    .log("${header.CamelGoogleFirestoreChangeType}: ${body[name]}");
```

**XML**

```xml
<route>
  <from uri="google-firestore:users?realtimeUpdates=true"/>
  <log message="${header.CamelGoogleFirestoreChangeType}: ${body[name]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: google-firestore:users
      parameters:
        realtimeUpdates: true
      steps:
        - log:
            message: "${header.CamelGoogleFirestoreChangeType}: ${body[name]}"
```

When the route starts, it first gets all documents that are there, as `ADDED`. After that, it gets only changes: `ADDED`, `MODIFIED` or `REMOVED`.

## Login

On Google Cloud, such as on GKE or Cloud Run, you need no setting. Camel takes the service account of the place where it runs. On your own machine, it takes your user, after `gcloud auth application-default login`.

Everywhere else, use the key file of a service account:

```properties
camel.component.google-firestore.service-account-key = file:/etc/camel/google-key.json
```

See [Login](google-summary.md#_login) on the Google page for more ways, such as from another cloud without a key file.

When your login does not say which project to use, set it too: `camel.component.google-firestore.project-id = my-project`. For a database other than the default one, set `databaseId`.

## Write and Read Documents

The body is the document: JSON as text, a `Map`, or a Java object. Convert a file or a stream to text first. Say which document with the option `documentId`, or with the header `CamelGoogleFirestoreDocumentId`. This route saves one document for each JSON file:

**Java**

```java
from("file:users?include=.*.json")
    .convertBodyTo(String.class)
    .setHeader("CamelGoogleFirestoreDocumentId", simple("${file:name.noext}"))
    .to("google-firestore:users");
```

**XML**

```xml
<route>
  <from uri="file:users?include=.*.json"/>
  <convertBodyTo type="String"/>
  <setHeader name="CamelGoogleFirestoreDocumentId">
    <simple>${file:name.noext}</simple>
  </setHeader>
  <to uri="google-firestore:users"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:users
      parameters:
        include: ".*.json"
      steps:
        - convertBodyTo:
            type: String
        - setHeader:
            name: CamelGoogleFirestoreDocumentId
            expression:
              simple:
                expression: "${file:name.noext}"
        - to:
            uri: google-firestore:users
```

  
| `operation` | What it does | The body after it |
| --- | --- | --- |
| `setDocument` | Writes the whole document. This is the default. **Fields that are not in the body are gone**, unless you set the header `CamelGoogleFirestoreMerge` to `true` | The result of the write, with its time |
| `createDocument` | Writes a new document, and Firestore makes its ID | As above. The ID is in the header `CamelGoogleFirestoreResponseDocumentId` |
| `updateDocument` | Changes only the fields in the body. It fails when there is no such document | The result of the write, with its time |
| `getDocumentById` | Reads one document | A `Map`, or nothing (`null`) when there is no such document |
| `deleteDocument` | Deletes one document | `true`, also when there was no such document |
| `listDocuments` | Reads **all** documents of the collection | A list of `Map` |
| `queryCollection` | Reads the documents that match. See [Find Documents](#_find_documents) | A list of `Map` |
| `listCollections` | Lists all collections, or the ones below a document | A list of names |

In the lists, each `Map` also has the ID (`_id`) and the path (`_path`) of its document.

## Find Documents

**Java**

```java
from("direct:adults")
    .setHeader("CamelGoogleFirestoreQueryField").constant("age")
    .setHeader("CamelGoogleFirestoreQueryOperator").constant(">=")
    .setHeader("CamelGoogleFirestoreQueryValue").constant(18)
    .to("google-firestore:users?operation=queryCollection")
    .split(body())
        .log("${body[name]}");
```

**XML**

```xml
<route>
  <from uri="direct:adults"/>
  <setHeader name="CamelGoogleFirestoreQueryField">
    <constant>age</constant>
  </setHeader>
  <setHeader name="CamelGoogleFirestoreQueryOperator">
    <constant>&gt;=</constant>
  </setHeader>
  <setHeader name="CamelGoogleFirestoreQueryValue">
    <constant resultType="java.lang.Integer">18</constant>
  </setHeader>
  <to uri="google-firestore:users?operation=queryCollection"/>
  <split>
    <simple>${body}</simple>
    <log message="${body[name]}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:adults
      steps:
        - setHeader:
            name: CamelGoogleFirestoreQueryField
            expression:
              constant:
                expression: age
        - setHeader:
            name: CamelGoogleFirestoreQueryOperator
            expression:
              constant:
                expression: ">="
        - setHeader:
            name: CamelGoogleFirestoreQueryValue
            expression:
              constant:
                expression: "18"
                resultType: java.lang.Integer
        - to:
            uri: google-firestore:users
            parameters:
              operation: queryCollection
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body[name]}"
```

The value must have the same type as the field. So in XML and YAML, a number needs `resultType`. A text `18` finds nothing, and there is no error.

-   **Operators** are `==`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not-in`, `array-contains` and `array-contains-any`. For the ones with `in` and `any`, the value is a list.
    
-   **The order and the number** of documents come from the headers `CamelGoogleFirestoreQueryOrderBy`, `CamelGoogleFirestoreQueryOrderDirection` (`ASCENDING` or `DESCENDING`) and `CamelGoogleFirestoreQueryLimit`.
    
-   **There is one condition.** For more, use a Firestore client in a bean.
    

## Watch a Collection

-   **Use `realtimeUpdates=true`.** Without it, Camel reads **all** documents again with each poll, and does this every half second. Google counts each one as a read that you pay. For a job that needs all documents, set a long `delay`.
    
-   **After a restart**, the route gets all documents again, as `ADDED`. So it must be able to see the same document twice.
    
-   **When your route is slower than the changes**, they wait in memory. Set `maxPendingChanges=1000` for a limit. When it is full, Camel drops the oldest ones, and logs a `WARN`.
    
-   **When Google ends the connection with an error**, such as when a right is missing, the route gets no more changes until you restart it. The error is in the log. With `bridgeErrorHandler=true`, it goes to the error handler of your route.
    

## Data Types

  
| Java Type | Firestore Type | Notes |
| --- | --- | --- |
| `String` | String | Text data |
| `Integer`, `Long` | Integer | 64-bit signed integer |
| `Double`, `Float` | Floating-point | 64-bit double precision |
| `Boolean` | Boolean | `true` or `false` |
| `Date`, `java.sql.Timestamp` | Timestamp | Converted to Firestore Timestamp |
| `com.google.cloud.Timestamp` | Timestamp | Native Firestore Timestamp |
| `List<?>` | Array | Ordered list, nested types supported |
| `Map<String, ?>` | Map | Nested document/object |
| `null` | Null | Null value |
| `byte[]` | Bytes | Binary data (max 1MB) |
| `com.google.cloud.firestore.GeoPoint` | GeoPoint | Latitude/longitude coordinates |
| `com.google.cloud.firestore.DocumentReference` | Reference | Reference to another document |

JSON has no dates, so a date from JSON is a text in Firestore.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like the one of Google. It needs Docker:

```bash
camel infra run google firestore --background
```

Make a client for it, in a file next to your route:

_Java-only: the client for the local server_

```java
import com.google.cloud.firestore.Firestore;
import com.google.cloud.firestore.FirestoreOptions;
import org.apache.camel.BindToRegistry;

public class LocalGoogle {

    @BindToRegistry
    public Firestore firestore() {
        return FirestoreOptions.newBuilder()
                .setEmulatorHost("localhost:4588")
                .setProjectId("test-project")
                .build().getService();
    }
}
```

Then add `firestoreClient=#firestore` to the endpoints, and run both files together: `camel run LocalGoogle.java orders.camel.yaml`.

In the same way, you can use a client of your own for other settings.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Firestore endpoint is configured using URI syntax:

```
google-firestore:collectionName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **collectionName** (common) | **Required** The name of the collection. The consumer reads the documents of this collection, and the CamelGoogleFirestoreCollectionName header replaces it for the producer. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **databaseId** (common) | The Firestore database ID. If not specified, the default database '(default)' will be used. |  | String |
| **firestoreClient** (common) | **Autowired** To use a custom com.google.cloud.firestore.Firestore client. When this option is set or autowired, the projectId, databaseId and serviceAccountKey options are not used. The Camel endpoint does not close a client that is set or autowired. |  | Firestore |
| **projectId** (common) | The ID of the Google Cloud project. If not set, the Firestore client takes it from the service account key, or from the environment, such as the GOOGLE\_CLOUD\_PROJECT environment variable. |  | String |
| **serviceAccountKey** (common) | The service account key file in JSON format that the Firestore client uses as credentials. It is loaded from the classpath by default, or from another location with the prefix file: or http:. If not set, the client uses Application Default Credentials. |  | String |
| **realtimeUpdates** (consumer) | Whether the consumer listens for realtime changes of the collection with a snapshot listener. The first snapshot reports every existing document as ADDED, and each poll routes the changes buffered since the previous poll. If false, each poll reads all documents of the collection, so a document is consumed again in every poll. | false | boolean |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **maxPendingChanges** (consumer (advanced)) | Maximum number of realtime document changes buffered between two polls. The changes reported by the snapshot listener are buffered until the next poll picks them up, so a collection changing faster than the route consumes it makes that buffer grow. When the buffer is full the oldest buffered change is discarded and a warning is logged. Use 0 for an unbounded buffer. Only used when realtimeUpdates is enabled. | 0 | int |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **documentId** (producer) | The ID of the document for setDocument, getDocumentById, updateDocument and deleteDocument, which fail without one. For listCollections it is the document whose subcollections are listed, and if not set the root collections are listed. The CamelGoogleFirestoreDocumentId header replaces this option. |  | String |
| **operation** (producer) | 

The operation that the producer performs. If not set, the producer performs setDocument. The CamelGoogleFirestoreOperation header replaces this option.

Enum values:

-   setDocument
    
-   getDocumentById
    
-   updateDocument
    
-   deleteDocument
    
-   queryCollection
    
-   listDocuments
    
-   listCollections
    
-   createDocument
    





 | setDocument | GoogleFirestoreOperations |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-firestore.`

All 14 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (common) | The configuration that each endpoint of this component starts from. The options of the endpoint URI override its values. |  | GoogleFirestoreConfiguration |
| **databaseId** (common) | The Firestore database ID. If not specified, the default database '(default)' will be used. |  | String |
| **firestoreClient** (common) | **Autowired** To use a custom com.google.cloud.firestore.Firestore client. When this option is set or autowired, the projectId, databaseId and serviceAccountKey options are not used. The Camel endpoint does not close a client that is set or autowired. |  | Firestore |
| **projectId** (common) | The ID of the Google Cloud project. If not set, the Firestore client takes it from the service account key, or from the environment, such as the GOOGLE\_CLOUD\_PROJECT environment variable. |  | String |
| **serviceAccountKey** (common) | The service account key file in JSON format that the Firestore client uses as credentials. It is loaded from the classpath by default, or from another location with the prefix file: or http:. If not set, the client uses Application Default Credentials. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **realtimeUpdates** (consumer) | Whether the consumer listens for realtime changes of the collection with a snapshot listener. The first snapshot reports every existing document as ADDED, and each poll routes the changes buffered since the previous poll. If false, each poll reads all documents of the collection, so a document is consumed again in every poll. | false | boolean |
| **maxPendingChanges** (consumer (advanced)) | Maximum number of realtime document changes buffered between two polls. The changes reported by the snapshot listener are buffered until the next poll picks them up, so a collection changing faster than the route consumes it makes that buffer grow. When the buffer is full the oldest buffered change is discarded and a warning is logged. Use 0 for an unbounded buffer. Only used when realtimeUpdates is enabled. | 0 | int |
| **documentId** (producer) | The ID of the document for setDocument, getDocumentById, updateDocument and deleteDocument, which fail without one. For listCollections it is the document whose subcollections are listed, and if not set the root collections are listed. The CamelGoogleFirestoreDocumentId header replaces this option. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs. If not set, the producer performs setDocument. The CamelGoogleFirestoreOperation header replaces this option.

Enum values:

-   setDocument
    
-   getDocumentById
    
-   updateDocument
    
-   deleteDocument
    
-   queryCollection
    
-   listDocuments
    
-   listCollections
    
-   createDocument
    





 | setDocument | GoogleFirestoreOperations |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The Google Firestore component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGoogleFirestoreOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   setDocument
    
-   getDocumentById
    
-   updateDocument
    
-   deleteDocument
    
-   queryCollection
    
-   listDocuments
    
-   listCollections
    
-   createDocument
    





 |  | GoogleFirestoreOperations |
| **CamelGoogleFirestoreCollectionName** (producer) Constant: [`COLLECTION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#COLLECTION_NAME) | The name of the collection that the producer uses. It replaces the collection name of the endpoint URI. |  | String |
| **CamelGoogleFirestoreDocumentId** (producer) Constant: [`DOCUMENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#DOCUMENT_ID) | The ID of the document that the producer uses. It replaces the documentId option. |  | String |
| **CamelGoogleFirestoreQueryField** (producer) Constant: [`QUERY_FIELD`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#QUERY_FIELD) | The field that queryCollection filters on. The filter is applied only when the CamelGoogleFirestoreQueryOperator and CamelGoogleFirestoreQueryValue headers are also set. |  | String |
| **CamelGoogleFirestoreQueryOperator** (producer) Constant: [`QUERY_OPERATOR`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#QUERY_OPERATOR) | The operator for query filtering: == (or eq), != (or ne), lt (less than), lte (less than or equal), gt (greater than), gte (greater than or equal), array-contains, in, array-contains-any or not-in. The lt, lte, gt and gte operators can also be given as their comparison symbols. |  | String |
| **CamelGoogleFirestoreQueryValue** (producer) Constant: [`QUERY_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#QUERY_VALUE) | The value that queryCollection compares the field with. For the in, array-contains-any and not-in operators it must be a java.util.List. |  | Object |
| **CamelGoogleFirestoreQueryLimit** (producer) Constant: [`QUERY_LIMIT`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#QUERY_LIMIT) | The maximum number of documents that queryCollection returns. If not set, or 0 or less, all matching documents are returned. |  | Integer |
| **CamelGoogleFirestoreQueryOrderBy** (producer) Constant: [`QUERY_ORDER_BY`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#QUERY_ORDER_BY) | The field that queryCollection orders the documents by. |  | String |
| **CamelGoogleFirestoreQueryOrderDirection** (producer) Constant: [`QUERY_ORDER_DIRECTION`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#QUERY_ORDER_DIRECTION) | 

The direction of the order that CamelGoogleFirestoreQueryOrderBy sets: ASCENDING (the default) or DESCENDING.

Enum values:

-   ASCENDING
    
-   DESCENDING
    





 |  | Query$Direction |
| **CamelGoogleFirestoreResponseDocumentId** (common) Constant: [`RESPONSE_DOCUMENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#RESPONSE_DOCUMENT_ID) | The ID of the document. The consumer sets it for each document, and the producer for setDocument, createDocument (the generated ID), getDocumentById, updateDocument and deleteDocument. |  | String |
| **CamelGoogleFirestoreResponseDocumentPath** (common) Constant: [`RESPONSE_DOCUMENT_PATH`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#RESPONSE_DOCUMENT_PATH) | The path of the document, such as users/alice. The consumer sets it for each document, and the producer for setDocument, createDocument, updateDocument, deleteDocument, and getDocumentById when the document exists. |  | String |
| **CamelGoogleFirestoreResponseCreateTime** (common) Constant: [`RESPONSE_CREATE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#RESPONSE_CREATE_TIME) | The time the document was created. The consumer sets it for each document, and the producer for getDocumentById when the document exists. |  | Timestamp |
| **CamelGoogleFirestoreResponseUpdateTime** (common) Constant: [`RESPONSE_UPDATE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#RESPONSE_UPDATE_TIME) | The time the document was last updated. The consumer sets it for each document, and the producer for getDocumentById when the document exists. For setDocument, createDocument, updateDocument and deleteDocument it is the time of the write. |  | Timestamp |
| **CamelGoogleFirestoreResponseReadTime** (common) Constant: [`RESPONSE_READ_TIME`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#RESPONSE_READ_TIME) | The time the document was read. The consumer sets it for each document, and the producer for getDocumentById when the document exists. |  | Timestamp |
| **CamelGoogleFirestoreChangeType** (consumer) Constant: [`CHANGE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#CHANGE_TYPE) | The type of change reported by the realtime listener: ADDED, MODIFIED or REMOVED. Only set when realtimeUpdates is enabled. |  | String |
| **CamelGoogleFirestoreMerge** (producer) Constant: [`MERGE`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#MERGE) | Whether setDocument merges the fields of the body into the existing document instead of replacing the document. | false | Boolean |
| **CamelGoogleFirestoreMergeFields** (producer) Constant: [`MERGE_FIELDS`](https://javadoc.io/doc/org.apache.camel/camel-google-firestore/latest/org/apache/camel/component/google/firestore/GoogleFirestoreConstants.html#MERGE_FIELDS) | The names of the fields that setDocument merges when CamelGoogleFirestoreMerge is true. A dotted name such as address.city is the nested field city of address; a com.google.cloud.firestore.FieldPath element is used as it is. The other fields of the body are ignored. If not set, all fields of the body are merged. |  | List |

## Message Body

The message body at each side of the Google Firestore component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `map` | The fields of the document as a Map, one message per document, with its id, path and times in headers, and with realtimeUpdates the change type. Numbers are Long or Double, a timestamp a com.google.cloud.Timestamp. |
| **Producer input** | `map` or `text` | The fields to write for setDocument (the default), createDocument and updateDocument: a Map, or JSON object text, which is parsed into a Map. Bytes, a stream, a List, a POJO or no body fail: unmarshal it first. The other operations take their input from options and headers.
Not known when `operation` is set.

 |
| **Producer output** | `map` | 

The Map of the fields written for setDocument, createDocument and updateDocument (JSON text is now the parsed Map), with the document id and path in headers. By the operation: the fields of the document or null when it does not exist for getDocumentById, true for deleteDocument, a List of Maps with \_id and \_path entries for queryCollection and listDocuments, and the collection ids for listCollections.

-   With `operation=getDocumentById`: `map` or `null`
    
-   With `operation=deleteDocument`: `value` (`java.lang.Boolean`)
    
-   With `operation=queryCollection`: `list` (`java.util.List<java.util.Map<java.lang.String, java.lang.Object>>`)
    
-   With `operation=listDocuments`: `list` (`java.util.List<java.util.Map<java.lang.String, java.lang.Object>>`)
    
-   With `operation=listCollections`: `list` (`java.util.List<java.lang.String>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).