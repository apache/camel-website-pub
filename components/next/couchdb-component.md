# CouchDB

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The **couchdb:** component allows you to treat [CouchDB](http://couchdb.apache.org/) instances as a producer or consumer of messages. Using the IBM Cloudant SDK for Java, this camel component has the following features:

-   As a consumer, monitors couch changesets for inserts, updates and deletes and publishes these as messages into camel routes.
    
-   As a producer, can save, update (with no `CamelCouchDbMethod` header, or with the `UPDATE` value), delete (by using `CamelCouchDbMethod` with `DELETE` value) documents and get documents by id (by using `CamelCouchDbMethod` with GET value) into CouchDB.
    
-   Can support as many endpoints as required, eg for multiple databases across multiple instances.
    
-   Ability to have events trigger for only deletes, only inserts/updates or all (default).
    
-   Headers set for sequenceId, document revision, document id, and HTTP method type.
    

-   **Category**: Database
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.11
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/couchdb.md), [Quarkus](../../camel-quarkus/next/reference/extensions/couchdb.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run couchdb` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-couchdb</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-couchdb-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-couchdb</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-couchdb` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
couchdb:http://hostname[:port]/database?[options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

Where **hostname** is the hostname of the running couchdb instance. Port is optional and if not specified, then defaults to 5984.

Headers are set by the consumer once the message is received. The producer will also set the headers for downstream processors once the insert/update has taken place. The producer only reads the CamelCouchDbMethod header, and the CamelCouchDbId header for the `GET` method. That means, for example, if you set CamelCouchDbId as a header, it will not be used as the id for insertion, the id of the document will still be used.

The producer saves the document of the body when the `CamelCouchDbMethod` header is not set, or is `UPDATE`; it deletes it with `DELETE`, and reads a document by id with `GET`. Any other method fails, rather than doing nothing.

The consumer sets this header to `UPDATE` or `DELETE`, and its body is the change, not the document. A route from a couchdb consumer straight to a couchdb producer therefore fails: when the consumer’s `CamelCouchDbMethod` header and its change reach the producer, it does not save or delete the change, and fails with a message that says the body is a change and not a document. To copy the document, get it first, with the `CamelCouchDbMethod` header set to `GET` and the `CamelCouchDbId` header that the consumer sets, or set the body to the document; once the body is a document, remove the `CamelCouchDbMethod` header, or set it to the method the producer must use. To store the change itself, remove the `CamelCouchDbMethod` header: the producer then saves the change as a new document with a generated id. In a route back to the database that the consumer reads, each such save is a new change in turn, so that route writes without end.

## Connect and log in

The login is on the endpoint. The component has no options for it. Keep the values in `application.properties`, and refer to them:

```properties
couchdb.username = orders
couchdb.password = {{env:COUCHDB_PASSWORD}}
```

**Java**

```java
from("direct:save")
    .to("couchdb:http://couchdb.example.com:5984/orders?username={{couchdb.username}}&password=RAW({{couchdb.password}})");
```

**XML**

```xml
<route>
    <from uri="direct:save"/>
    <to uri="couchdb:http://couchdb.example.com:5984/orders?username={{couchdb.username}}&amp;password=RAW({{couchdb.password}})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:save
      steps:
        - to:
            uri: couchdb:http://couchdb.example.com:5984/orders
            parameters:
              username: "{{couchdb.username}}"
              password: "{{couchdb.password}}"
```

For TLS, use `couchdb:https://`.

With a wrong login, the route does not start: `UnauthorizedException: unauthorized: Name or password is incorrect`. The text `You are not a server admin` means that `createDatabase` is on, and that the user (or no user) may not create a database.

## Message Body

The component will use the message body as the document to be inserted. If the body is an instance of String, then it will be marshaled into a GSON object before insert. This means that the string must be valid JSON or the insert / update will fail, with an `InvalidPayloadException` that says the body is not valid JSON and has the parse error as its cause. If the body is an instance of a `com.google.gson.JsonElement` or a `com.ibm.cloud.cloudant.v1.model.Document` then it will be inserted as is. Otherwise (such as a `Map`, bytes or a stream), the producer will throw an unsupported body type exception. The JSON must be one object: a JSON array is not saved and fails with a message that says so. To save each document of an array, split it first, for example with the Split EIP.

After an insert, update or delete the body is unchanged, and the `CamelCouchDbId` and `CamelCouchDbRev` headers hold the id and the new revision of the document. With the `CamelCouchDbMethod` header set to `GET`, the producer reads the document whose id is in the `CamelCouchDbId` header and sets it as the body, as a `com.ibm.cloud.cloudant.v1.model.Document`; the body is not read, so it can be anything, or empty. With the header set to `DELETE`, the body is the document to delete, with its `_id` and `_rev`.

The consumer creates one message per change of the database: the body is the change as a `com.google.gson.JsonObject` with its `seq`, `id`, `changes` (the revisions) and `deleted` for a deleted document. It does not hold the document itself: read it by its id with the `GET` method when needed.

> **Note**
> To update a CouchDB document, its `id` and `rev` field must be part of the json payload routed to CouchDB by Camel.

### JSON data type transformer

The `couchdb:application-json` data type transformer converts CouchDB response payloads to JSON strings. It accepts:

-   A Gson `JsonObject` or `JsonArray` body — calls `toString()` on it, which produces valid JSON.
    
-   A Cloudant `Document` body (returned by the producer’s GET method) — serialises it as compact JSON.
    
-   A `String` or `byte[]` body — passes through unchanged.
    
-   Other body types pass through unchanged without a `Content-Type` header.
    

The transformer sets the `Content-Type` header to `application/json` when it converts a body.

```yaml
- route:
    from:
      uri: couchdb:http://localhost:5984/mydb
      steps:
        - transformDataType:
            toType: couchdb:application-json
        - log:
            message: "JSON result: ${body}"
```

## Examples

For example, if you wish to consume all inserts, updates and deletes from the `mydb` database of a CouchDB instance running locally, on port 9999, then you could use the following:

**Java**

```java
from("couchdb:http://localhost:9999/mydb").process(someProcessor);
```

**XML**

```xml
<route>
    <from uri="couchdb:http://localhost:9999/mydb"/>
    <process ref="someProcessor"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: couchdb:http://localhost:9999/mydb
      steps:
        - process:
            ref: someProcessor
```

If you were only interested in deleting, then you could use the following:

**Java**

```java
from("couchdb:http://localhost:9999/mydb?updates=false").process(someProcessor);
```

**XML**

```xml
<route>
    <from uri="couchdb:http://localhost:9999/mydb?updates=false"/>
    <process ref="someProcessor"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: couchdb:http://localhost:9999/mydb
      parameters:
        updates: false
      steps:
        - process:
            ref: someProcessor
```

If you want to insert a message as a document, then the body of the exchange is used:

**Java**

```java
from("someProducingEndpoint").process(someProcessor).to("couchdb:http://localhost:9999/mydb")
```

**XML**

```xml
<route>
    <from uri="someProducingEndpoint"/>
    <process ref="someProcessor"/>
    <to uri="couchdb:http://localhost:9999/mydb"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: someProducingEndpoint
      steps:
        - process:
            ref: someProcessor
        - to:
            uri: couchdb:http://localhost:9999/mydb
```

The consumer starts at the current update sequence of the database, which it reads when it is created, and receives only the changes made after it. It does not read the older changes of the database, nor the changes made while the application was not running.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The CouchDB endpoint is configured using URI syntax:

```
couchdb:protocol:hostname:port/database
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **protocol** (common) | 
**Required** The protocol of the CouchDB server URL: http, or https for TLS.

Enum values:

-   http
    
-   https
    





 |  | String |
| **hostname** (common) | **Required** The host name or IP address of the CouchDB server. |  | String |
| **port** (common) | The port of the CouchDB server. | 5984 | int |
| **database** (common) | **Required** The name of the CouchDB database to read the changes of, or to save, get and delete the documents in. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **createDatabase** (common) | Whether to create the database when it does not exist, when the consumer or producer is created. The database is looked for in \_all\_dbs and created with a PUT request, which CouchDB allows only to a server admin user. | false | boolean |
| **deletes** (consumer) | Whether the consumer sends a message for each change that deletes a document (a change with deleted set to true). When false, these changes are skipped. | true | boolean |
| **heartbeat** (consumer) | **Deprecated** The heartbeat of the \_changes feed, in milliseconds: how often CouchDB sends a newline to keep the connection of a longpoll or continuous feed open. Not used: the consumer reads the normal feed, which returns at once, and does not send a heartbeat in its \_changes request. Deprecation note: Not used: the consumer polls the normal \_changes feed, which returns at once, and a heartbeat applies only to a longpoll or continuous feed. Use the delay option to set how often the consumer polls. | 30000 | long |
| **maxMessagesPerPoll** (consumer) | The maximum number of changes that the consumer reads in one poll, sent as the limit of its \_changes request. Changes skipped by the deletes or updates options count too. 0 or a negative number sends no limit, so one poll reads all the changes since the last one. | 10 | int |
| **since** (consumer) | The sequence of the \_changes feed after which the consumer starts to read: 0 reads all the changes of the database from the beginning, and a sequence that a previous consumer saw (the CamelCouchDbSeq header) reads the changes after it. When not set, or set to now, the consumer reads the update\_seq of the database when it starts, and receives only the changes made after that. Used only for the first start of the consumer: when it is stopped and started again, it goes on after the last change it read. |  | String |
| **style** (consumer) | 
The style of the \_changes feed: main\_only lists only the winning revision of the document in the changes of each change, all\_docs all its leaf revisions, conflicts and deleted conflicts included. Any other value fails the start of the consumer.

Enum values:

-   all\_docs
    
-   main\_only
    





 | main\_only | String |
| **updates** (consumer) | Whether the consumer sends a message for each change that creates or updates a document. When false, these changes are skipped. | true | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **password** (security) | The password for HTTP basic authentication with the CouchDB server. Used only with the username. |  | String |
| **username** (security) | The user name for HTTP basic authentication with the CouchDB server, together with the password. Without it, the requests are sent without authentication. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.couchdb.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The CouchDB component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelCouchDbDatabase** (consumer) Constant: [`HEADER_DATABASE`](https://javadoc.io/doc/org.apache.camel/camel-couchdb/latest/org/apache/camel/component/couchdb/CouchDbConstants.html#HEADER_DATABASE) | The name of the database the change came from. |  | String |
| **CamelCouchDbSeq** (consumer) Constant: [`HEADER_SEQ`](https://javadoc.io/doc/org.apache.camel/camel-couchdb/latest/org/apache/camel/component/couchdb/CouchDbConstants.html#HEADER_SEQ) | The update sequence (seq) of the change in the \_changes feed of the database. |  | String |
| **CamelCouchDbId** (common) Constant: [`HEADER_DOC_ID`](https://javadoc.io/doc/org.apache.camel/camel-couchdb/latest/org/apache/camel/component/couchdb/CouchDbConstants.html#HEADER_DOC_ID) | The document id. The consumer sets the id of the changed document. The producer reads it for the GET method, and sets the id of the document it saved or deleted. |  | String |
| **CamelCouchDbRev** (common) Constant: [`HEADER_DOC_REV`](https://javadoc.io/doc/org.apache.camel/camel-couchdb/latest/org/apache/camel/component/couchdb/CouchDbConstants.html#HEADER_DOC_REV) | The new revision (\_rev) of the document that the producer saved or deleted. The consumer does not set it: the revisions of a change are in the changes field of its body. |  | String |
| **CamelCouchDbMethod** (common) Constant: [`HEADER_METHOD`](https://javadoc.io/doc/org.apache.camel/camel-couchdb/latest/org/apache/camel/component/couchdb/CouchDbConstants.html#HEADER_METHOD) | The method. The consumer sets UPDATE for an insert or an update, and DELETE for a delete. The producer saves the document of the body without this header or with UPDATE, deletes it with DELETE, reads the document of the CamelCouchDbId header with GET, and fails with any other method. |  | String |
| **CamelCouchDbResumeAction** (consumer) Constant: [`COUCHDB_RESUME_ACTION`](https://javadoc.io/doc/org.apache.camel/camel-couchdb/latest/org/apache/camel/component/couchdb/CouchDbConstants.html#COUCHDB_RESUME_ACTION) | Not a message header: the name of the ResumeAction bean that the consumer looks up in the registry when it starts, for a resume strategy whose adapter is ResumeActionAware. |  | String |

## Message Body

The message body at each side of the CouchDB component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`com.google.gson.JsonObject`) | One message per change of the database: the change as a Gson JsonObject with its seq, id, changes (the revisions) and deleted, not the document itself. The CamelCouchDbId and CamelCouchDbMethod (UPDATE or DELETE) headers say which document and how. |
| **Producer input** | `text` or `pojo`, as json | The document to save as one JSON object: JSON text, a Gson JsonElement or a Cloudant Document, with \_id and \_rev to update it. A JSON array, text that is not valid JSON, a Map, bytes, a stream or no body fail: marshal it to JSON text first, and split an array. The change that the couchdb consumer sends is not a document, and fails too while the consumer’s CamelCouchDbMethod header is set: get the document first with the GET method, or remove the header to save the change as a new document. The CamelCouchDbMethod header UPDATE saves too; DELETE deletes the document of the body, which must hold its \_id and \_rev; GET reads the document of the CamelCouchDbId header and does not read the body; any other method fails. |
| **Producer output** | `unchanged` or `pojo` | Unchanged after a save or delete, with the id and the new revision in the CamelCouchDbId and CamelCouchDbRev headers; the document read as a Cloudant Document for the GET method. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).