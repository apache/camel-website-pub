# Couchbase

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The **couchbase:** component allows you to treat [Couchbase](https://www.couchbase.com/) instances as a producer or consumer of messages.

-   **Category**: Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/couchbase.md), [Quarkus](../../camel-quarkus/next/reference/extensions/couchbase.md) (JVM only)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run couchbase` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-couchbase</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-couchbase-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-couchbase</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-couchbase` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
couchbase:url
```

Jump to: [Endpoint Options](#_generated_endpoint) (53) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

## Secure connection (TLS)

When the `connectionString` option is not set, the scheme of the endpoint address selects the transport. A secure scheme connects to the cluster with TLS, a plain scheme without:

 
| Scheme | Connection |
| --- | --- |
| `couchbase` or `http` | Plain, without TLS |
| `couchbases` or `https` | TLS |

For example, `couchbase:couchbases://localhost?bucket=myBucket&username=user&password=pass` connects with TLS, while `couchbase:couchbase://localhost?bucket=myBucket&username=user&password=pass` connects without.

For full control of the connection, including a non-default port, set the `connectionString` option to a Couchbase SDK connection string (such as `couchbases://host1,host2`). It is then used instead of the scheme, `hostname`, `port` and `additionalHosts` options.

## Consuming documents

The consumer supports two query modes for polling documents from Couchbase:

### SQL++ queries (recommended, default)

Since Couchbase Server 7.0, the recommended way to query documents is using SQL++ (formerly N1QL). MapReduce Views are deprecated since Couchbase 7.0 and do not work with the Magma storage backend (default since Couchbase 8.0).

By default, the consumer uses SQL++ queries. You can either provide an explicit `statement` or let the consumer auto-generate one from the endpoint options.

#### Auto-generated queries

The simplest way to consume documents is to just use the existing endpoint options. The consumer auto-generates a SQL++ query from `bucket`, `collection`, `limit`, `skip`, `descending`, `rangeStartKey`, and `rangeEndKey`:

**Java**

```java
from("couchbase:http://localhost?bucket=myBucket&username=user&password=pass&limit=10&descending=true")
    .to("direct:result");
```

**XML**

```xml
<route>
  <from uri="couchbase:http://localhost?bucket=myBucket&amp;username=user&amp;password=pass&amp;limit=10&amp;descending=true"/>
  <to uri="direct:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: couchbase:http://localhost
      parameters:
        bucket: myBucket
        username: user
        password: pass
        limit: 10
        descending: true
      steps:
        - to:
            uri: direct:result
```

This generates: ``SELECT META().id AS \__id, * FROM \`myBucket\``.\`\_default\\\`.\`\_default\\\` AS \`myBucket\\\` ORDER BY META().id DESC LIMIT 10\`

The query runs on the scope of the endpoint (the default scope when `scope` is not set). With the `collection` option, the query reads that collection of the scope (`` FROM \`myCollection\` ``). Without it, the query reads the default collection of the bucket, which is the collection the consumer fetches the documents from. When `scope` is set, set `collection` as well: a consumer that reads the documents (`fullDocument=true`, the default) or removes them (`consumerProcessedStrategy=delete`) fails to start with `scope` but without `collection`, and so does a producer.

#### Explicit SQL++ statements

For complex queries (filters, joins, aggregations), set the `statement` option directly:

_Java-only: string concatenation in endpoint URI_

```java
from("couchbase:http://localhost?bucket=myBucket&username=user&password=pass"
    + "&statement=SELECT META().id AS __id, * FROM `_default` WHERE type = 'order' LIMIT 100")
    .to("direct:result");
```

The query must include `META().id AS \__id` in the SELECT clause so the consumer can identify each document.

The statement runs on the scope of the endpoint (the default scope when `scope` is not set), so a single name in `FROM` is a collection of that scope: in the default scope, `` FROM \`_default` `` is the default collection of the bucket, and the bucket name alone fails with "Keyspace not found". Use the full path ``\`bucket\``.\`scope\\\`.\`collection\\\`\` for a collection of another scope.

When `fullDocument` is `true` (the default), the consumer fetches the document from the KV store by its id, and the message body is the `GetResult` of the Couchbase SDK, with the id in the `CamelCouchbaseId` header: `contentAsObject()` gives the JSON document. When `false`, the message body is the query result row as JSON text, or with views the value the view emits.

> **Note**
> SQL++ queries require a primary index or appropriate secondary index on the bucket/collection. Create one with: `` CREATE PRIMARY INDEX ON \`myBucket\` `` or via the Couchbase SDK.

### MapReduce Views (deprecated)

The consumer can also poll documents using MapReduce Views by setting `useView=true` with the `designDocumentName` and `viewName` endpoint options. This mode is deprecated and will be removed in a future release.

_Java-only: string concatenation in endpoint URI_

```java
from("couchbase:http://localhost?bucket=myBucket&username=user&password=pass"
    + "&useView=true&designDocumentName=myDoc&viewName=myView&limit=10")
    .to("direct:result");
```

Reduce views and compound keys work in view mode too. A row of a reduce view has no document ID: its value is the message body, with or without `fullDocument`, and the `CamelCouchbaseId` header is not set. A key that is not a string, such as the compound key `[2024, "orders"]`, is set in the `CamelCouchbaseKey` header as its JSON text.

### Migrating from Views to SQL++

To migrate from MapReduce Views to SQL, simply remove \`designDocumentName\` and \`viewName\` from your endpoint URI. The \`limit\`, \`skip\`, \`descending\`, \`rangeStartKey\`, and \`rangeEndKey\` options are automatically translated to SQL clauses:

 
| View option | SQL++ equivalent |
| --- | --- |
| `designDocumentName` + `viewName` | Removed (or replaced by `statement` for custom queries) |
| `limit=10` | `LIMIT 10` |
| `skip=5` | `OFFSET 5` |
| `descending=true` | `ORDER BY META().id DESC` |
| `rangeStartKey=A` / `rangeEndKey=Z` | `WHERE META().id >= 'A' AND META().id <= 'Z'` |
| `fullDocument=true` | Works the same way in both modes |

For example, a view-based consumer:

_Java-only: string concatenation in endpoint URI_

```java
from("couchbase:http://localhost?bucket=myBucket&username=user&password=pass"
    + "&useView=true&designDocumentName=myDoc&viewName=myView&limit=10&descending=true")
```

Can be migrated by simply removing the view-specific options:

_Java-only: string concatenation in endpoint URI_

```java
from("couchbase:http://localhost?bucket=myBucket&username=user&password=pass"
    + "&limit=10&descending=true")
```

Or with an explicit SQL++ statement for more control:

_Java-only: string concatenation in endpoint URI_

```java
from("couchbase:http://localhost?bucket=myBucket&username=user&password=pass"
    + "&statement=SELECT META().id AS __id, * FROM `_default` ORDER BY META().id DESC LIMIT 10")
```

## Producing documents

The producer works on one document per message. The document id is the `CamelCouchbaseId` header, or the `key` option when the message has no such header. The call fails when neither gives an id, unless `autoStartIdForInserts` is enabled, which gives every document the next number as id. The producer leaves the `CamelCouchbaseId` header on the message, so a `CCB_GET` after a `CCB_PUT` in the same route reads the document the `CCB_PUT` stored.

The `operation` option is one of the following; any other value fails when the producer starts:

  
| Operation | What it does | Message body afterwards |
| --- | --- | --- |
| `CCB_PUT` (default) | Stores the message body as the document (an upsert), with the expiry of the `CamelCouchbaseTtl` header | `true` |
| `CCB_GET` | Reads the document | The `GetResult` of the SDK, for example `getBody(GetResult.class).contentAsObject()` |
| `CCB_DEL` | Removes the document | The text of the `MutationResult` of the SDK |

`CCB_PUT` stores the message body as follows:

 
| Message body | Stored as |
| --- | --- |
| Text (`String`) holding a JSON object or array | That JSON document, as it is (`RawJsonTranscoder`) |
| Other text | A JSON string |
| `byte[]` holding a JSON object or array | That JSON document, as it is (`RawJsonTranscoder`) |
| Other `byte[]` | A binary document (`RawBinaryTranscoder`); read it with `contentAsBytes()` |
| A stream (`InputStream` or stream cache) | Read as bytes, and then stored as a `byte[]` body is |
| A `Map`, a `List`, a `JsonObject`, a `JsonArray` or a POJO | A JSON document, serialized by the SDK |

## Couchbase SDK compatibility

Using collections and scopes is supported only for Couchbase Server 7.0 and later.

This component is currently using Java SDK 3.x, so it might be not compatible with older Couchbase servers anymore. Check the compatibility [page](https://docs.couchbase.com/java-sdk/current/project-docs/compatibility.html) for details.

-   The value formerly interpreted as a bucket-name is now interpreted as a username. The username must correspond to a user defined on the cluster that is being accessed.
    
-   The value formerly interpreted as a bucket-password is now interpreted as the password of the defined user.
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Couchbase endpoint is configured using URI syntax:

```
couchbase:protocol://hostname:port
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **protocol** (common) | **Required** The scheme of the endpoint address, needed to parse it. A secure scheme (couchbases or https) makes the SDK connect to the cluster with TLS; a plain scheme (couchbase or http) connects without TLS. The hostname and the additionalHosts are used with the SDK default ports; the port in the address is not used for the connection. Not used when connectionString is set. |  | String |
| **hostname** (common) | **Required** The host name of a node of the Couchbase cluster, which the SDK bootstraps the connection from, together with the additionalHosts. Not used when connectionString is set. |  | String |
| **port** (common) | The port in the endpoint address. The connection to the cluster does not use it: the SDK connects to the hostname with its default ports (11210 for key-value operations). Set connectionString to connect to other ports. | 8091 | int |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bucket** (common) | **Required** The name of the bucket that holds the documents. |  | String |
| **collection** (common) | The name of the collection, in the scope option, that holds the documents. When not set, the default collection of the bucket is used. |  | String |
| **key** (common) | The id of the document the producer puts, gets or deletes, when the message has no CamelCouchbaseId header. |  | String |
| **scope** (common) | The name of the scope of the collection option. When not set, the default scope. The consumer also runs its SQL++ queries on this scope. When scope is set, collection must be set too for the producer, and for the consumer when it reads (fullDocument=true) or removes (consumerProcessedStrategy=delete) documents: it fails to start otherwise. |  | String |
| **consumerProcessedStrategy** (consumer) | 
What the consumer does with a document after its message is processed: delete removes it from the collection when the exchange completes (a failed exchange keeps it for the next poll); none leaves it in place, so the next poll reads it again. filter does not filter anything: it behaves as none. The value is not case sensitive; another value fails when the consumer is created.

Enum values:

-   none
    
-   delete
    
-   filter
    





 | none | String |
| **consumerRetryPause** (consumer) | The delay in milliseconds between two tries when the consumer reads a document (fullDocument=true) or removes one (consumerProcessedStrategy=delete) and the SDK retries the failure. The read is not tried again after queryTimeout, the remove after the timeout of producerRetryAttempts. | 5000 | int |
| **descending** (consumer) | If true, the built SQL query orders the documents by id in descending order (ORDER BY META().id DESC), and the view query returns its rows in descending key order. If false, the SQL query has no ORDER BY and the view query returns ascending order. Not used when statement is set. | false | boolean |
| **designDocumentName** (consumer) | **Deprecated** The name of the design document that holds the view, with useView=true. Deprecated: use SQL queries, such as with the statement option, instead. Deprecation note: Use SQL queries, such as with the statement option, instead. | beer | String |
| **fullDocument** (consumer) | If true, the consumer reads each document the query finds by its id, and the message body is the GetResult of the SDK. If false, no document is read: the body is the row of the SQL++ query as JSON text, or the value the view emits. A row of a reduce view has no id, so its value is the body in both cases. | true | boolean |
| **limit** (consumer) | The most rows the built SQL++ query (LIMIT) or the view query returns in a poll; 0 or less means no limit. Not used when statement is set. | \-1 | int |
| **rangeEndKey** (consumer) | The highest document id the built SQL++ query returns (META().id ⇐ value). With useView=true the end key of the view query, which is used only together with rangeStartKey. Not used when statement is set. |  | String |
| **rangeStartKey** (consumer) | The lowest document id the built SQL++ query returns (META().id >= value). With useView=true the start key of the view query, which is used only together with rangeEndKey. Not used when statement is set. |  | String |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **skip** (consumer) | How many rows the built SQL++ query (OFFSET) or the view query skips; 0 or less skips none. Not used when statement is set. | \-1 | int |
| **statement** (consumer) | The SQL++ (N1QL) query the consumer polls with, instead of a view query or the query it builds from the options. Each row must hold the document id as _id (SELECT META().id AS_ id, …​): a row without it is skipped. The query runs on the scope (the default scope when the scope option is not set), with request\_plus scan consistency, so a single name in FROM is a collection of that scope; use bucket.scope.collection for another one. Example: SELECT META().id AS \_\_id, \* FROM \_default WHERE type = 'order' LIMIT 100. When not set and useView is false, the query is built from the collection, limit, skip, descending, rangeStartKey and rangeEndKey options. |  | String |
| **useView** (consumer) | If true, the consumer polls with the view query of designDocumentName and viewName (MapReduce views are deprecated by Couchbase). If false, it polls with a SQL++ query. Not used when statement is set. | false | boolean |
| **viewName** (consumer) | **Deprecated** The name of the view in the design document, with useView=true. Deprecated: use SQL queries, such as with the statement option, instead. Deprecation note: Use SQL queries, such as with the statement option, instead. | brewery\_beers | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **autoStartIdForInserts** (producer) | If true, the producer ignores the CamelCouchbaseId header and the key option, and uses a number as the document id, for every operation: startingIdForInsertsFrom for the first message, and one more for each next message. The counter is kept in memory, so it starts again from startingIdForInsertsFrom when the producer is created again. | false | boolean |
| **operation** (producer) | 

The operation to do: CCB\_PUT stores the message body as the document (upsert), CCB\_GET reads the document and CCB\_DEL removes it.

Enum values:

-   CCB\_PUT
    
-   CCB\_GET
    
-   CCB\_DEL
    





 | CCB\_PUT | String |
| **persistTo** (producer) | On how many nodes CCB\_PUT waits for the document to be persisted to disk before it returns (the observe based durability of the SDK): 0 does not wait, 1 waits for the active node, and 2 to 4 for that many nodes, the active node and replicas. Other values fail when the producer is created, and the SDK fails the upsert when the bucket has fewer replicas configured. CCB\_DEL does not use it. | 0 | int |
| **producerRetryAttempts** (producer) | Not a number of tries: producerRetryAttempts times producerRetryPause is the timeout of CCB\_PUT and CCB\_DEL (and of the remove of the consumer), or queryTimeout when that is longer. Within this timeout the SDK retries a failed operation that it considers retryable, with producerRetryPause between two tries. | 2 | int |
| **producerRetryPause** (producer) | The delay in milliseconds between two tries of a producer operation that failed with an error the SDK retries. The operation is not tried again after its timeout: queryTimeout for CCB\_GET, and the one of producerRetryAttempts for CCB\_PUT and CCB\_DEL. | 5000 | int |
| **replicateTo** (producer) | To how many replicas CCB\_PUT waits for the document to be replicated (in memory) before it returns (the observe based durability of the SDK): 0 does not wait, 1 to 3 waits for that many replicas. Other values fail when the producer is created, and the SDK fails the upsert when the bucket has fewer replicas configured. CCB\_DEL does not use it. | 0 | int |
| **startingIdForInsertsFrom** (producer) | The document id of the first message with autoStartIdForInserts=true: each next message gets this number plus one. Not used otherwise. |  | long |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **additionalHosts** (advanced) | More host names of nodes of the cluster to bootstrap the connection from, separated by commas. Not used when connectionString is set. |  | String |
| **connectionString** (advanced) | The connection string of the Couchbase SDK, such as couchbase://host1,host2 or couchbases://host for TLS, with a port when the key-value port is not 11210. When set, it is used instead of the hostname, port and additionalHosts options. |  | String |
| **connectTimeout** (advanced) | The connect timeout of the SDK in milliseconds: how long it waits to connect to a node and to open the bucket. | 30000 | long |
| **queryTimeout** (advanced) | The timeout in milliseconds of the SQL++ queries and the view queries of the consumer. 0 or not set means the SDK default (75 seconds); a negative value fails at startup. It is also the timeout of CCB\_GET and of the read of a document by the consumer, 2500 milliseconds when 0, and the shortest timeout of CCB\_PUT, CCB\_DEL and the remove of the consumer (see producerRetryAttempts). | 0 | long |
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
| **password** (security) | The password of the Couchbase user. The connection fails when it is not set. |  | String |
| **username** (security) | The name of the Couchbase user that the SDK authenticates as. The connection fails when it is not set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.couchbase.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The Couchbase component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelCouchbaseKey** (consumer) Constant: [`HEADER_KEY`](https://javadoc.io/doc/org.apache.camel/camel-couchbase/latest/org/apache/camel/component/couchbase/CouchbaseConstants.html#HEADER_KEY) | The key of the view row, as text: a key that is not a string, such as the compound key \[2024, "orders"\], as its JSON text. Only with useView=true. |  | String |
| **CamelCouchbaseId** (common) Constant: [`HEADER_ID`](https://javadoc.io/doc/org.apache.camel/camel-couchbase/latest/org/apache/camel/component/couchbase/CouchbaseConstants.html#HEADER_ID) | The id of the document. The consumer sets it on each message, except for a row of a reduce view. The producer works on the document with this id, else on the one of the key option, and leaves the header on the message. |  | String |
| **CamelCouchbaseTtl** (producer) Constant: [`HEADER_TTL`](https://javadoc.io/doc/org.apache.camel/camel-couchbase/latest/org/apache/camel/component/couchbase/CouchbaseConstants.html#HEADER_TTL) | The expiry of the document that CCB\_PUT stores, in seconds. 0, the default, means the document does not expire. |  | Integer |
| **CamelCouchbaseDesignDocumentName** (consumer) Constant: [`HEADER_DESIGN_DOCUMENT_NAME`](https://javadoc.io/doc/org.apache.camel/camel-couchbase/latest/org/apache/camel/component/couchbase/CouchbaseConstants.html#HEADER_DESIGN_DOCUMENT_NAME) | The name of the design document of the view query. Only with useView=true. |  | String |
| **CamelCouchbaseViewName** (consumer) Constant: [`HEADER_VIEWNAME`](https://javadoc.io/doc/org.apache.camel/camel-couchbase/latest/org/apache/camel/component/couchbase/CouchbaseConstants.html#HEADER_VIEWNAME) | The name of the view of the view query. Only with useView=true. |  | String |
| **CamelCqlResumeQuery** (consumer) Constant: [`COUCHBASE_RESUME_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-couchbase/latest/org/apache/camel/component/couchbase/CouchbaseConstants.html#COUCHBASE_RESUME_ACTION) | Not a message header: the name of the ResumeAction bean that the consumer looks up in the registry when it starts with a resume strategy. |  | String |

## Message Body

The message body at each side of the Couchbase component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`com.couchbase.client.java.kv.GetResult`) | 
One message per document the query finds, read by its id (the CamelCouchbaseId header) as the GetResult of the Couchbase SDK: contentAsObject() gives the JSON document. With fullDocument=false the row of the SQL++ query as JSON text, or with useView=true the value the view emits. A row of a reduce view has no id: its value is the body, also with fullDocument=true.

-   With `fullDocument=false`: `text` (`java.lang.String`)
    
-   With `useView=true`: `pojo`, `text`, `value`, `map` or `list`
    





 |
| **Producer input** | `text`, `bytes`, `stream`, `map`, `list` or `pojo` | The document that CCB\_PUT, the default, stores: text or bytes that hold a JSON object or array as that JSON document, other text as a JSON string, other bytes as a binary document, and a stream is read as bytes. A Map, a List or a POJO becomes JSON. No body fails. CCB\_GET and CCB\_DEL do not use the body: the id is the CamelCouchbaseId header, else the key option.

Not known when `operation` is set.

 |
| **Producer output** | `value` (`java.lang.Boolean`) | true for CCB\_PUT, the default; the GetResult of the Couchbase SDK for CCB\_GET, and the MutationResult as text for CCB\_DEL. The CamelCouchbaseId header stays on the message.

-   With `operation=CCB_GET`: `pojo` (`com.couchbase.client.java.kv.GetResult`)
    
-   With `operation=CCB_DEL`: `text` (`java.lang.String`)
    

Not known when `operation` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).