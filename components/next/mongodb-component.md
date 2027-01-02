# MongoDB

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read and write the documents of a [MongoDB](https://www.mongodb.com/docs/manual/) database, and read its changes.

-   **Category**: Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/mongodb.md), [Quarkus](../../camel-quarkus/next/reference/extensions/mongodb.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`connectionUriString`](#_endpoint_query_option_connectionUriString), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run mongodb` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-mongodb</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-mongodb-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-mongodb</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-mongodb` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (59) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (27) | [Message Body](#_generated_body)

## Example

This route writes an order, and then looks for all orders of this customer. Both the order and the query are JSON:

**Java**

```java
from("timer:order?repeatCount=1")
    .setBody(constant("{\"customer\": \"anna\", \"item\": \"mug\"}"))
    .to("mongodb:shop?hosts=localhost:27017&database=shop"
        + "&collection=orders&operation=insert")
    .setBody(constant("{\"customer\": \"anna\"}"))
    .to("mongodb:shop?hosts=localhost:27017&database=shop"
        + "&collection=orders&operation=findAll")
    .log("Orders of anna: ${body}");
```

**XML**

```xml
<route>
  <from uri="timer:order?repeatCount=1"/>
  <setBody>
    <constant>{"customer": "anna", "item": "mug"}</constant>
  </setBody>
  <to uri="mongodb:shop?hosts=localhost:27017&amp;database=shop&amp;collection=orders&amp;operation=insert"/>
  <setBody>
    <constant>{"customer": "anna"}</constant>
  </setBody>
  <to uri="mongodb:shop?hosts=localhost:27017&amp;database=shop&amp;collection=orders&amp;operation=findAll"/>
  <log message="Orders of anna: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:order
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"customer": "anna", "item": "mug"}'
        - to:
            uri: mongodb:shop
            parameters:
              hosts: localhost:27017
              database: shop
              collection: orders
              operation: insert
        - setBody:
            expression:
              constant:
                expression: '{"customer": "anna"}'
        - to:
            uri: mongodb:shop
            parameters:
              hosts: localhost:27017
              database: shop
              collection: orders
              operation: findAll
        - log:
            message: "Orders of anna: ${body}"
```

To try it, start MongoDB with the Camel CLI, which needs Docker or Podman:

```bash
camel infra run mongodb --background
camel run orders.camel.yaml
```

`camel infra run mongodb` also starts a web page, where you can see the documents. Its address is in the output, as `uiUrl`.

## The Connection

The best way is one client for your whole application. All endpoints use it, and share its connections:

 
| Your application | How you get the client |
| --- | --- |
| Spring Boot | Set `spring.mongodb.uri`, and add `camel-mongodb-starter` and `spring-boot-starter-mongodb`. Before Spring Boot 4, it was `spring.data.mongodb.uri` |
| Quarkus | Set `quarkus.mongodb.connection-string` |
| Camel CLI and Camel Main | Add a bean in `application.properties`: `camel.beans.shop=#class:com.mongodb.client.MongoClients#create('{{mongo.uri}}')` |

The address of the database, here `mongo.uri`, is for example `mongodb://localhost:27017`, or what MongoDB Atlas shows you.

With only one client, Camel finds it by itself. With more, the name after `mongodb:` is the name of the bean. The other examples on this page need such a client.

> **Warning**
> The name after `mongodb:` is never an address. `mongodb:localhost:27017` does not connect to this computer.

**Or set the address on the endpoint**, as in the first example. This is good for a single endpoint, as each one then has its own connections. There is no `camel.component.mongodb.hosts`, so keep the values in `application.properties`:

**Java**

```java
from("direct:save")
    .to("mongodb:shop?database=shop&collection=orders&operation=insert"
        + "&hosts={{mongo.hosts}}&username={{mongo.username}}"
        + "&password=RAW({{mongo.password}})");
```

**XML**

```xml
<route>
  <from uri="direct:save"/>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=insert&amp;hosts={{mongo.hosts}}&amp;username={{mongo.username}}&amp;password=RAW({{mongo.password}})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:save
      steps:
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: insert
              hosts: "{{mongo.hosts}}"
              username: "{{mongo.username}}"
              password: "{{mongo.password}}"
```

 
| The error has | It means |
| --- | --- |
| `Authentication failed` | The user or the password is wrong. Or the user is not in the database `admin`. Then set `authSource` to its database |
| `requires authentication` | There is no user in the address |
| `No bean could be found in the registry for: shop of type: com.mongodb.client.MongoClient` | There is no client with this name, and no `hosts`. Or there is more than one client, and none has this name |

For timeouts, pools, replica sets and TLS, see [Connections](others/mongodb-connections.md).

## All Operations

The option `operation` says what the step does. You can also set it for each message, with the header `CamelMongoDbOperation`.

  
| To read | Body before | Body after |
| --- | --- | --- |
| `findById` | The `_id` | The document, or `null` |
| `findOneByQuery` | A query | The first document, or `null` |
| `findAll` | A query | A list of documents |
| `count` | A query | The number of documents |
| `findDistinct` | A query | A list with the values of one field |
| `aggregate` | The stages of a pipeline | A list of documents |  
| To write | Body before | Body after |
| --- | --- | --- |
| `insert` | A document, or a list | The same, with the new `_id` |
| `save` | A whole document | How many were changed |
| `update` | The changes, with the query in a header | How many were changed |
| `remove` | A query | How many were deleted |
| `findOneAndUpdate`, `findOneAndReplace`, `findOneAndDelete` | The changes, the document or a query | The document before the change, or `null` |
| `bulkWrite` | A list of writes, in Java | How many of each were done |  
| Other | Body before | Body after |
| --- | --- | --- |
| `getDbStats`, `getColStats` | Not used | Figures about the database, or the collection |
| `command` | A command for the database | Its answer |

Documents, queries and changes can be JSON in a text, or a `Map`. In Java, you can also use the builders of MongoDB, such as `Filters.eq("customer", "anna")`. For each operation with an example, see [Operations](others/mongodb-operations.md).

## Find Documents

The query is in the header `CamelMongoDbCriteria`, or else in the body. This route takes the name of the customer from the message:

**Java**

```java
from("direct:find")
    .setHeader("CamelMongoDbCriteria", simple("{\"customer\": ${safeQuote(${body})}}"))
    .setHeader("CamelMongoDbSortBy", constant("{\"_id\": -1}"))
    .setHeader("CamelMongoDbLimit", constant("10"))
    .to("mongodb:shop?database=shop&collection=orders&operation=findAll")
    .log("${body.size} orders, the newest first: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:find"/>
  <setHeader name="CamelMongoDbCriteria">
    <simple>{"customer": ${safeQuote(${body})}}</simple>
  </setHeader>
  <setHeader name="CamelMongoDbSortBy">
    <constant>{"_id": -1}</constant>
  </setHeader>
  <setHeader name="CamelMongoDbLimit">
    <constant>10</constant>
  </setHeader>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=findAll"/>
  <log message="${body.size} orders, the newest first: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:find
      steps:
        - setHeader:
            name: CamelMongoDbCriteria
            expression:
              simple:
                expression: '{"customer": ${safeQuote(${body})}}'
        - setHeader:
            name: CamelMongoDbSortBy
            expression:
              constant:
                expression: '{"_id": -1}'
        - setHeader:
            name: CamelMongoDbLimit
            expression:
              constant:
                expression: "10"
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: findAll
        - log:
            message: "${body.size} orders, the newest first: ${body}"
```

> **Warning**
> Always use `safeQuote` for a value from a sender. It puts quotes around the value, and makes the ones in it harmless. Without it, a sender can change the query, and read or delete other documents.

> **Warning**
> When the body is not a query, such as a plain text, and there is no header, `findAll` returns **all** documents.

More headers change what you get:

  
| Header | What it does | Example |
| --- | --- | --- |
| `CamelMongoDbSortBy` | The order. `-1` is the highest first | `{"qty": -1}` |
| `CamelMongoDbFieldsProjection` | Only some fields | `{"customer": 1, "_id": 0}` |
| `CamelMongoDbLimit` | At most this many, for `findAll` | `10` |
| `CamelMongoDbNumToSkip` | Leaves out the first ones, for `findAll` | `20` |

The headers stay on the message, so the next MongoDB step uses them too. Remove them with `removeHeaders("CamelMongoDb*")`.

### Find One by Its Id

MongoDB makes an `_id` of the type `ObjectId` when your document has none. A text, such as from a web address, is never equal to it. So convert it first. Otherwise you get `null`:

**Java**

```java
from("direct:byId")
    .convertBodyTo(ObjectId.class)
    .to("mongodb:shop?database=shop&collection=orders&operation=findById")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:byId"/>
  <convertBodyTo type="org.bson.types.ObjectId"/>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=findById"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:byId
      steps:
        - convertBodyTo:
            type: org.bson.types.ObjectId
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: findById
        - log:
            message: "${body}"
```

When your `_id` is a text or a number of your own, do not convert it.

## Change Documents

Put the query in the header, and the changes in the body:

**Java**

```java
from("direct:sent")
    .setHeader("CamelMongoDbCriteria", constant("{\"customer\": \"anna\"}"))
    .setBody(constant("{\"$set\": {\"status\": \"sent\"}, \"$inc\": {\"mails\": 1}}"))
    .to("mongodb:shop?database=shop&collection=orders&operation=update")
    .log("${header.CamelMongoDbRecordsAffected} changed");
```

**XML**

```xml
<route>
  <from uri="direct:sent"/>
  <setHeader name="CamelMongoDbCriteria">
    <constant>{"customer": "anna"}</constant>
  </setHeader>
  <setBody>
    <constant>{"$set": {"status": "sent"}, "$inc": {"mails": 1}}</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=update"/>
  <log message="${header.CamelMongoDbRecordsAffected} changed"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:sent
      steps:
        - setHeader:
            name: CamelMongoDbCriteria
            expression:
              constant:
                expression: '{"customer": "anna"}'
        - setBody:
            expression:
              constant:
                expression: '{"$set": {"status": "sent"}, "$inc": {"mails": 1}}'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: update
        - log:
            message: "${header.CamelMongoDbRecordsAffected} changed"
```

 
| To | Set |
| --- | --- |
| Change all documents that match, and not only the first one | The header `CamelMongoDbMultiUpdate` to `true` |
| Add the document when none matches | The header `CamelMongoDbUpsert` to `true` |
| Replace a whole document | The operation `save`. It finds the document by its `_id`, and adds it when there is none |
> **Warning**
> `save` removes the fields that are not in your document. Use `update` to change only some fields.

## The Result as JSON

The result is a `Document`, or a list of them. Each one is a `Map`, so `${body[0][customer]}` is a field of the first one. To make JSON, such as for a web service, use this transformer:

**Java**

```java
from("direct:json")
    .setBody(constant("{\"customer\": \"anna\"}"))
    .to("mongodb:shop?database=shop&collection=orders&operation=findAll")
    .transformDataType("mongodb:application-json")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:json"/>
  <setBody>
    <constant>{"customer": "anna"}</constant>
  </setBody>
  <to uri="mongodb:shop?database=shop&amp;collection=orders&amp;operation=findAll"/>
  <transformDataType toType="mongodb:application-json"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:json
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"customer": "anna"}'
        - to:
            uri: mongodb:shop
            parameters:
              database: shop
              collection: orders
              operation: findAll
        - transformDataType:
            toType: mongodb:application-json
        - log:
            message: "${body}"
```

It writes the `_id` as `{"$oid": "6b37..."}`, and a date as `{"$date": "2027-01-01T08:00:00Z"}`. It also sets the header `Content-Type`. Numbers, such as from `count`, stay as they are.

> **Note**
> `marshal` with Jackson does not know the types of MongoDB. It writes an `ObjectId` as a date and a number, and you cannot make the id from it again.

## Read Changes

As a consumer, Camel gets each change of a collection at once:

**Java**

```java
from("mongodb:shop?database=shop&collection=orders"
        + "&consumerType=changeStreams")
    .log("${header.CamelMongoDbStreamOperationType} of ${header._id}: ${body}");
```

**XML**

```xml
<route>
  <from uri="mongodb:shop?database=shop&amp;collection=orders&amp;consumerType=changeStreams"/>
  <log message="${header.CamelMongoDbStreamOperationType} of ${header._id}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mongodb:shop
      parameters:
        database: shop
        collection: orders
        consumerType: changeStreams
      steps:
        - log:
            message: "${header.CamelMongoDbStreamOperationType} of ${header._id}: ${body}"
```

This needs a replica set, such as in MongoDB Atlas or with `camel infra run mongodb`. The collection must be there when the route starts.

See [Read Changes](others/mongodb-changes.md) for how to go on after a restart without losing changes.

## More About MongoDB

 
| Page | What is on it |
| --- | --- |
| [Operations](others/mongodb-operations.md) | Each operation with an example, large results, and another collection for each message |
| [Read Changes](others/mongodb-changes.md) | Change streams, how to go on after a restart, and capped collections |
| [Connections](others/mongodb-connections.md) | One client for all endpoints, timeouts, replica sets and TLS |
| [MongoDB GridFS](mongodb-gridfs-component.md) | Store large files in MongoDB |
| [Key-Value Stores](eips/keyValueRepository.md) | `MongoDbKeyValueRepository`, to keep the data of the Idempotent Consumer, the Aggregate EIP and others in MongoDB |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The MongoDB endpoint is configured using URI syntax:

```
mongodb:connectionBean
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionBean** (common) | **Required** The name of the MongoClient bean to look up in the registry, used when neither hosts nor connectionUriString is set. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **collection** (common) | The name of the collection. Required, except for the getDbStats and command operations. |  | String |
| **collectionIndex** (common) | The indexes to create on the collection when the endpoint starts, as a JSON object that maps each field name to its index type, such as 1 (ascending) or -1 (descending). Each field gets an index of its own. |  | String |
| **connectionUriString** (common) | The whole MongoDB connection string of the endpoint. When set, the endpoint creates its client from it, instead of using the client of the component or the connectionBean. |  | String |
| **createCollection** (common) | Whether the endpoint may use a collection that does not exist yet: MongoDB then creates it on the first write. When false, the producer fails to start if the collection does not exist. The consumer always needs an existing collection. | true | boolean |
| **database** (common) | The name of the database. |  | String |
| **hosts** (common) | Host address of mongodb server in \[host\]:\[port\] format. It’s possible to also use more than one address, as a comma separated list of hosts: \[host1\]:\[port1\],\[host2\]:\[port2\]. If this parameter is specified, the provided connectionBean is ignored. |  | String |
| **mongoConnection** (common) | The MongoClient the endpoint uses, instead of creating a client or looking one up. |  | MongoClient |
| **operation** (common) | 
The operation the producer runs. The CamelMongoDbOperation header overrides it.

Enum values:

-   findById
    
-   findOneAndDelete
    
-   findOneAndReplace
    
-   findOneAndUpdate
    
-   findOneByQuery
    
-   findAll
    
-   findDistinct
    
-   insert
    
-   save
    
-   update
    
-   remove
    
-   bulkWrite
    
-   aggregate
    
-   getDbStats
    
-   getColStats
    
-   count
    
-   command
    





 |  | MongoDbOperation |
| **consumerType** (consumer) | 

The type of the consumer: tailable (a tailable cursor on a capped collection) or changeStreams (a change stream of the collection).

Enum values:

-   tailable
    
-   changeStreams
    





 | tailable | String |
| **persistentId** (consumer) | The id of the tail tracking document of this consumer in the tail tracking collection. Set it when persistentTailTracking is enabled, and give each consumer that shares the collection its own id. |  | String |
| **persistentTailTracking** (consumer) | Whether the tailable consumer stores the last value of tailTrackIncreasingField in the tail tracking collection, so that after a restart it goes on after the last document it routed instead of from the start of the collection. | false | boolean |
| **tailTrackCollection** (consumer) | The collection that stores the tail tracking documents. | camelTailTracking | String |
| **tailTrackDb** (consumer) | The database of the tail tracking collection. Defaults to the database of the endpoint. |  | String |
| **tailTrackField** (consumer) | The field of the tail tracking document that stores the last tracked value. | lastTrackingValue | String |
| **tailTrackIncreasingField** (consumer) | The field of the documents whose value increases with each insert, such as a sequence number or a timestamp. The tailable consumer keeps the value of the last document it routed, and opens a new cursor on the documents whose field is greater than that value. It must be a top-level field of the document (dot notation is not supported). |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **cursorRegenerationDelay** (consumer (advanced)) | The time to wait before the consumer opens a new cursor, after the server closed the previous one or opening it failed. 0 opens the new cursor at once. | 1000 | long |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **outputType** (producer) | 

The type of the result of the findAll and aggregate operations: MongoIterable gives the iterable of the driver (the query runs when the body is iterated), DocumentList (or no value) gives a List of the documents. Document has no effect.

Enum values:

-   DocumentList
    
-   Document
    
-   MongoIterable
    





 |  | MongoDbOutputType |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **appName** (advanced) | The name of the application, which the driver sends to the server, where it shows in the server logs, the slow query logs and the profile collection. |  | String |
| **compressors** (advanced) | The compression algorithms the driver offers the server for the messages between them, as a comma-separated list in order of preference: zlib, snappy or zstd. snappy and zstd need the snappy-java and zstd-jni libraries. |  | String |
| **connectTimeoutMS** (advanced) | Specifies the maximum amount of time, in milliseconds, the Java driver waits for a connection to open before timing out. A value of 0 instructs the driver to never time out while waiting for a connection to open. | 10000 | Integer |
| **directConnection** (advanced) | Whether the driver connects directly to the single host given, instead of discovering the members of the replica set or sharded cluster. Cannot be used with several hosts. | false | boolean |
| **dynamicity** (advanced) | Whether the producer reads the database and the collection from the CamelMongoDbDatabase and CamelMongoDbCollection headers, which then override the database and collection options. Off by default. | false | boolean |
| **heartbeatFrequencyMS** (advanced) | The interval, in milliseconds, between the checks of the state of each server of the deployment, counted from the end of one check to the start of the next. The driver default is 10000 (10 seconds). |  | Integer |
| **loadBalanced** (advanced) | Whether the driver connects to MongoDB through a load balancer, given as the single host. Takes precedence over directConnection. | false | boolean |
| **localThresholdMS** (advanced) | The size, in milliseconds, of the latency window for choosing among several suitable servers: only the servers whose round-trip time is within this window of the fastest one are chosen. | 15 | Integer |
| **maxConnecting** (advanced) | The maximum number of connections the connection pool may be opening at the same time. | 2 | Integer |
| **maxIdleTimeMS** (advanced) | The time, in milliseconds, a pooled connection may stay idle before the driver closes it. 0 means no limit. | 0 | Integer |
| **maxLifeTimeMS** (advanced) | The time, in milliseconds, the driver may keep a pooled connection open before it closes it. 0 means no limit. | 0 | Integer |
| **maxPoolSize** (advanced) | The maximum number of connections of the connection pool. | 100 | Integer |
| **maxStalenessSeconds** (advanced) | How stale, in seconds, a secondary may be before the driver stops reading from it. The minimum is 90 seconds, or the heartbeat frequency plus 10 seconds if that is greater. -1 means no staleness check. Needs a readPreference other than PRIMARY. | \-1 | Integer |
| **minPoolSize** (advanced) | The minimum number of connections the connection pool keeps open. | 0 | Integer |
| **readPreference** (advanced) | 

How the driver routes read operations to the members of a replica set: PRIMARY, PRIMARY\_PREFERRED, SECONDARY, SECONDARY\_PREFERRED or NEAREST.

Enum values:

-   PRIMARY
    
-   PRIMARY\_PREFERRED
    
-   SECONDARY
    
-   SECONDARY\_PREFERRED
    
-   NEAREST
    





 | PRIMARY | String |
| **readPreferenceTags** (advanced) | A representation of a tag set as a comma-separated list of colon-separated key-value pairs, e.g. dc:ny,rack:1. Spaces are stripped from the beginning and end of all keys and values. To specify a list of tag sets, separate them with semicolons, e.g. dc:ny,rack:1;dc:ny; (the form dc:ny,rack:1;readPreferenceTags=dc:ny;readPreferenceTags= of a connection string is accepted too). Note the empty tag set at the end, which means match any secondary as a last resort. Order matters when using multiple tag sets. The tag sets need a readPreference other than PRIMARY. |  | String |
| **replicaSet** (advanced) | The name of the replica set. The driver connects only to members of a replica set with this name, and discovers the other members from the hosts given. |  | String |
| **retryReads** (advanced) | Specifies that the driver must retry supported read operations if they fail due to a network error. | true | boolean |
| **retryWrites** (advanced) | Specifies that the driver must retry supported write operations if they fail due to a network error. | true | boolean |
| **serverSelectionTimeoutMS** (advanced) | How long, in milliseconds, the driver waits to find a suitable server for an operation before it throws an exception. | 30000 | Integer |
| **socketTimeoutMS** (advanced) | The time, in milliseconds, the driver waits for a read from a socket before it times out. 0 means no timeout. | 0 | Integer |
| **srvMaxHosts** (advanced) | The maximum number of hosts from the SRV DNS records the driver connects to. 0 means no limit. Only used with a mongodb+srv connection string. |  | Integer |
| **srvServiceName** (advanced) | The service name of the SRV DNS records the driver looks up to find the hosts. Only used with a mongodb+srv connection string. | mongodb | String |
| **waitQueueTimeoutMS** (advanced) | The time, in milliseconds, a thread waits for a connection of the pool to become available. | 120000 | Integer |
| **writeConcern** (advanced) | 

The write concern of the producer: the acknowledgment it requests from MongoDB for write operations. ACKNOWLEDGED uses the default write concern of the server. Possible values are ACKNOWLEDGED, W1, W2, W3, UNACKNOWLEDGED, JOURNALED or MAJORITY. When it is not set, the write concern of the client is used, such as the w option of the connectionUriString or the write concern of a MongoClient from the registry.

Enum values:

-   ACKNOWLEDGED
    
-   W1
    
-   W2
    
-   W3
    
-   UNACKNOWLEDGED
    
-   JOURNALED
    
-   MAJORITY
    





 |  | String |
| **writeResultAsHeader** (advanced) | For the insert, save, update and remove operations: keep the message body, and put the result of the operation in the CamelMongoWriteResult header instead of the body. | false | boolean |
| **zlibCompressionLevel** (advanced) | The zlib compression level, from -1 to 9: lower values compress faster, higher values compress smaller, -1 is the default level of zlib. Only used when zlib is one of the compressors. |  | Integer |
| **changeStreamToken** (changeStream) | A resume token of the change stream, as JSON text, that the change streams consumer resumes after when it starts. When changeStreamTokenRepository holds a token, the consumer resumes after that token instead, so this one is the starting point until a token has been stored. |  | String |
| **changeStreamTokenRepository** (changeStream) | The state repository where the change streams consumer stores the resume token of the last change it routed (under the key routeId/collection), to resume after it when it starts again. |  | StateRepository |
| **fullDocument** (changeStream) | 

Whether the change events of updates contain the full document: default (no), updateLookup (the current version of the document), whenAvailable (the document after the update, when the collection records it) or required (the same, and an error when it is not available). The full document is the message body.

Enum values:

-   default
    
-   updateLookup
    
-   required
    
-   whenAvailable
    





 | default | FullDocument |
| **streamFilter** (changeStream) | A JSON document with one aggregation pipeline stage, such as a $match, that the change stream applies to the change events. |  | String |
| **authSource** (security) | The name of the database that holds the credentials of the user (the authentication database). |  | String |
| **password** (security) | The password to authenticate with. |  | String |
| **sslContextParameters** (security) | SSL configuration using a Camel SSLContextParameters object. When configured, TLS is automatically enabled on the connection. |  | SSLContextParameters |
| **tls** (security) | Specifies that all communication with MongoDB instances should use TLS. Supersedes the ssl option. Applies to the client the endpoint creates from hosts or connectionUriString. | false | boolean |
| **tlsAllowInvalidHostnames** (security) | Specifies that the driver should allow invalid hostnames in the certificate for TLS connections. Supersedes sslInvalidHostNameAllowed. Has the same effect as tlsInsecure by setting tlsAllowInvalidHostnames to true. | false | boolean |
| **username** (security) | The username to authenticate with. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.mongodb.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **mongoConnection** (common) | **Autowired** Shared client used for connection. All endpoints generated from the component will share this connection client, except the endpoints that set hosts or connectionUriString, which create their own client. |  | MongoClient |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **useGlobalSslContextParameters** (security) | Enable usage of global SSL context parameters. | false | boolean |

## Message Headers

The MongoDB component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelMongoDbOperation** (producer) Constant: [`OPERATION_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#OPERATION_HEADER) | 
The operation to run, instead of the operation option.

Enum values:

-   findById
    
-   findOneAndDelete
    
-   findOneAndReplace
    
-   findOneAndUpdate
    
-   findOneByQuery
    
-   findAll
    
-   findDistinct
    
-   insert
    
-   save
    
-   update
    
-   remove
    
-   bulkWrite
    
-   aggregate
    
-   getDbStats
    
-   getColStats
    
-   count
    
-   command
    





 |  | MongoDbOperation |
| **CamelMongoDbResultTotalSize** (producer findById findOneByQuery) Constant: [`RESULT_TOTAL_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#RESULT_TOTAL_SIZE) | Set by the findById and findOneByQuery operations: 1 when they found a document, 0 otherwise. |  | Integer |
| **CamelMongoDbResultPageSize** (producer findAll findDistinct aggregate) Constant: [`RESULT_PAGE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#RESULT_PAGE_SIZE) | The number of documents that findAll or aggregate returned in a List (not with outputType=MongoIterable), or the number of values that findDistinct returned. |  | Integer |
| **CamelMongoDbCriteria** (producer) Constant: [`CRITERIA`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#CRITERIA) | The query filter of the findAll, findOneByQuery, count, update, findOneAndUpdate and findOneAndReplace operations, instead of the body (update and findOneAndUpdate then take the update from the body). For save, it is combined with the filter on the \_id, for example to give the shard key. |  | Bson |
| **CamelMongoDbFieldsProjection** (producer) Constant: [`FIELDS_PROJECTION`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#FIELDS_PROJECTION) | The projection: the fields of the documents that the find operations return. |  | Bson |
| **CamelMongoDbBatchSize** (producer findAll aggregate) Constant: [`BATCH_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#BATCH_SIZE) | The number of documents per batch that the server returns. |  | Integer |
| **CamelMongoDbNumToSkip** (producer findAll) Constant: [`NUM_TO_SKIP`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#NUM_TO_SKIP) | The number of documents that findAll skips. |  | Integer |
| **CamelMongoDbMultiUpdate** (producer update) Constant: [`MULTIUPDATE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#MULTIUPDATE) | Whether the update operation updates all the documents that match the filter, instead of the first one. |  | Boolean |
| **CamelMongoDbUpsert** (producer update) Constant: [`UPSERT`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#UPSERT) | Whether the update, findOneAndUpdate and findOneAndReplace operations insert a document when none matches the filter. |  | Boolean |
| **CamelMongoDbRecordsAffected** (producer) Constant: [`RECORDS_AFFECTED`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#RECORDS_AFFECTED) | The number of documents that update modified or remove deleted. |  | long |
| **CamelMongoDbRecordsMatched** (producer) Constant: [`RECORDS_MATCHED`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#RECORDS_MATCHED) | The number of documents that matched the filter of update. |  | long |
| **CamelMongoDbSortBy** (producer) Constant: [`SORT_BY`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#SORT_BY) | The sort order of the findAll, findOneByQuery, findOneAndDelete, findOneAndReplace and findOneAndUpdate operations. |  | Document |
| **CamelMongoDbDatabase** (common) Constant: [`DATABASE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#DATABASE) | The name of the database. The producer uses it instead of the database option when dynamicity is enabled. The consumer sets it to the database of the endpoint. |  | String |
| **CamelMongoDbCollection** (common) Constant: [`COLLECTION`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#COLLECTION) | The name of the collection. The producer uses it instead of the collection option when dynamicity is enabled. The consumer sets it to the collection of the endpoint. |  | String |
| **CamelMongoDbCollectionIndex** (producer) Constant: [`COLLECTION_INDEX`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#COLLECTION_INDEX) | The indexes to create on the collection of the CamelMongoDbCollection header, instead of those of collectionIndex. The producer creates each index once per collection, and again after it is restarted. Used only when dynamicity is enabled. |  | List |
| **CamelMongoDbLimit** (producer findAll) Constant: [`LIMIT`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#LIMIT) | The maximum number of documents that findAll returns. |  | Integer |
| **CamelMongoDbTailable** (consumer) Constant: [`FROM_TAILABLE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#FROM_TAILABLE) | Set to true by the consumer on the messages it creates. |  | Boolean |
| **CamelMongoWriteResult** (producer) Constant: [`WRITERESULT`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#WRITERESULT) | The result of the insert, save, update or remove operation, when writeResultAsHeader is enabled. |  | Object |
| **CamelMongoOid** (producer) Constant: [`OID`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#OID) | The \_id of the document that insert or save wrote, or a List of the \_id values when insert wrote a List of documents. |  | Object or List |
| **CamelMongoDbDistinctQueryField** (producer) Constant: [`DISTINCT_QUERY_FIELD`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#DISTINCT_QUERY_FIELD) | The name of the field whose distinct values findDistinct returns. |  | String |
| **CamelMongoDbAllowDiskUse** (producer findAll findById findOneByQuery aggregate) Constant: [`ALLOW_DISK_USE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#ALLOW_DISK_USE) | Whether the server may write temporary files to disk for the findAll, findById, findOneByQuery and aggregate operations (allowDiskUse). The find operations need MongoDB 4.4 or later for it. |  | Boolean |
| **CamelMongoDbBulkOrdered** (producer bulkWrite) Constant: [`BULK_ORDERED`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#BULK_ORDERED) | Whether bulkWrite runs the writes in order and stops at the first error (true), or in any order and goes on after an error (false). | TRUE | Boolean |
| **\_id** (consumer changeStreams) Constant: [`MONGO_ID`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#MONGO_ID) | The \_id of the document created or modified by the insert, replace, delete or update operation (i.e. CRUD operations). It is an org.bson.types.ObjectId when MongoDB generated the id, and otherwise the id in its natural Java type: a String, a number, or a Document for a compound key. The header is absent on the events that do not belong to a single document, such as invalidate, drop, rename and dropDatabase. |  | Object |
| **CamelMongoDbStreamOperationType** (consumer changeStreams) Constant: [`STREAM_OPERATION_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#STREAM_OPERATION_TYPE) | The type of operation that occurred. Can be any of the following values: insert, delete, replace, update, drop, rename, dropDatabase, invalidate. |  | String |
| **CamelOffset** (consumer changeStreams) Constant: [`OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#OFFSET) | The position of the event in the change stream, as an org.apache.camel.resume.Resumable whose key is the route ID and the collection, and whose offset is the resume token of the event in JSON. Set on each event that has a resume token, for the resumable EIP to store the position. |  | Resumable |
| **CamelMongoDbReturnDocumentType** (producer update one and return) Constant: [`RETURN_DOCUMENT`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#RETURN_DOCUMENT) | 

Whether findOneAndUpdate and findOneAndReplace return the document as it was before the change (BEFORE, the default) or after it (AFTER).

Enum values:

-   BEFORE
    
-   AFTER
    





 |  | ReturnDocument |
| **CamelMongoDbOperationOption** (producer update one and options) Constant: [`OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-mongodb/latest/org/apache/camel/component/mongodb/MongoDbConstants.html#OPTIONS) | The options of the driver for findOneAndUpdate, findOneAndReplace or findOneAndDelete (FindOneAndUpdateOptions, FindOneAndReplaceOptions or FindOneAndDeleteOptions). When set, the CamelMongoDbUpsert, CamelMongoDbSortBy, CamelMongoDbFieldsProjection and CamelMongoDbReturnDocumentType headers are ignored. |  | Object |

## Message Body

The message body at each side of the MongoDB component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`org.bson.Document`) | 
The document added to the capped collection; with changeStreams the full document of the change, null when the change has none (an update without fullDocument=updateLookup).

-   With `consumerType=changeStreams`: `pojo` or `null`
    





 |
| **Producer input** | `any` | A document or a query: a Document, a Map or JSON text; a List of them for insert, aggregate and update. |
| **Producer output** | `unknown` | By the operation: a Document or null for a find of one, a List for findAll, findDistinct and aggregate, a Long for count, the document added for insert, the result of the driver for the other writes, and a Document for command and the stats.

-   With `operation=findById`: `pojo` or `null` (`org.bson.Document`)
    
-   With `operation=findOneByQuery`: `pojo` or `null` (`org.bson.Document`)
    
-   With `operation=findOneAndDelete`: `pojo` or `null` (`org.bson.Document`)
    
-   With `operation=findOneAndReplace`: `pojo` or `null` (`org.bson.Document`)
    
-   With `operation=findOneAndUpdate`: `pojo` or `null` (`org.bson.Document`)
    
-   With `operation=findAll`: `list`
    
-   With `operation=findDistinct`: `list`
    
-   With `operation=aggregate`: `list`
    
-   With `operation=count`: `value` (`java.lang.Long`)
    
-   With `operation=insert`: `pojo` or `list`
    
-   With `operation=save`: `pojo`
    
-   With `operation=update`: `pojo` (`com.mongodb.client.result.UpdateResult`)
    
-   With `operation=remove`: `pojo` (`com.mongodb.client.result.DeleteResult`)
    
-   With `operation=bulkWrite`: `pojo` (`com.mongodb.bulk.BulkWriteResult`)
    
-   With `operation=command`: `pojo` (`org.bson.Document`)
    
-   With `operation=getDbStats`: `pojo` (`org.bson.Document`)
    
-   With `operation=getColStats`: `pojo` (`org.bson.Document`)
    

Not known when `outputType` or `writeResultAsHeader` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the MongoDB component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `MongoDbChangeStreamsWorld`
Fake: FakeMongo: a MongoDB collection and its change stream (resumeAfter, startAfter, drop and invalidate events, the resume of the driver), behind the MongoClient of the connectionBean option

Tests: `MongoDbChangeStreamsDstTest`

 | 

**Covers:**

-   the change streams consumer with a store of its resume token (changeStreamTokenRepository)
    
-   a dropped collection, made again by an insert
    
-   a server that cannot be reached for a while: the cursor cannot be opened, a getMore fails
    
-   route restarts (the consumer thread interrupted, then the route stopped and started), resuming after the stored token
    
-   the fullDocument option and cursorRegenerationDelay
    

**Faults:**

-   the collection is dropped
    
-   the server cannot be reached
    
-   a getMore fails
    
-   the server answers slowly
    
-   processing fails
    
-   processing is slow
    

**Invariants:**

-   the consumer uses the client as documented
    
-   the route starts once the collection exists and the server can be reached
    
-   the consumer thread runs as long as the route is started
    
-   a resume token is stored only after its exchange completed
    
-   a stored resume token never passes an event that was not routed
    
-   every exchange carries a resume token
    
-   every event is routed once the faults cleared
    





 | [CAMEL-25679](https://issues.apache.org/jira/browse/CAMEL-25679)

[CAMEL-25946](https://issues.apache.org/jira/browse/CAMEL-25946)

[CAMEL-26992](https://issues.apache.org/jira/browse/CAMEL-26992)

 |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.md#_running_the_tests) and [Writing a fake world](others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).