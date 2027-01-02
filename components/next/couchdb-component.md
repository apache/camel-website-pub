# CouchDB

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store JSON documents in [CouchDB](https://couchdb.apache.org/), read them by their id, and hear about every change.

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

## Example

The first route stores an order. The second one gets a message for each change in the database:

**Java**

```java
from("platform-http:/orders?httpMethodRestrict=POST")
    .convertBodyTo(String.class)
    .to("couchdb:http://localhost:5984/orders"
        + "?username={{couchdb.username}}"
        + "&password={{couchdb.password}}&createDatabase=true")
    .setBody(simple("stored as ${header.CamelCouchDbId}"));

from("couchdb:http://localhost:5984/orders?username={{couchdb.username}}"
    + "&password={{couchdb.password}}")
    .log("${header.CamelCouchDbMethod} of ${header.CamelCouchDbId}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/orders?httpMethodRestrict=POST"/>
    <convertBodyTo type="String"/>
    <to uri="couchdb:http://localhost:5984/orders?username={{couchdb.username}}&amp;
             password={{couchdb.password}}&amp;createDatabase=true"/>
    <setBody>
      <simple>stored as ${header.CamelCouchDbId}</simple>
    </setBody>
  </route>
  <route>
    <from uri="couchdb:http://localhost:5984/orders?username={{couchdb.username}}&amp;
               password={{couchdb.password}}"/>
    <log message="${header.CamelCouchDbMethod} of ${header.CamelCouchDbId}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: POST
      steps:
        - convertBodyTo:
            type: String
        - to:
            uri: couchdb:http://localhost:5984/orders
            parameters:
              username: "{{couchdb.username}}"
              password: "{{couchdb.password}}"
              createDatabase: true
        - setBody:
            expression:
              simple:
                expression: "stored as ${header.CamelCouchDbId}"

- route:
    from:
      uri: couchdb:http://localhost:5984/orders
      parameters:
        username: "{{couchdb.username}}"
        password: "{{couchdb.password}}"
      steps:
        - log:
            message: "${header.CamelCouchDbMethod} of ${header.CamelCouchDbId}"
```

```properties
couchdb.username = admin
couchdb.password = {{env:COUCHDB_PASSWORD}}
```

```bash
docker run -d -p 5984:5984 -e COUCHDB_USER=admin \
  -e COUCHDB_PASSWORD=$COUCHDB_PASSWORD couchdb:3
```

```bash
curl -H 'Content-Type: application/json' http://localhost:8080/orders \
  -d '{"_id": "4711", "customer": "anna", "total": 25}'
```

It writes `UPDATE of 4711`.

-   `orders` is the database. `createDatabase=true` makes it when it does not exist. Only an administrator of CouchDB may do this
    
-   The body is one JSON object, as a text. This is why the route changes it to a `String`
    
-   `_id` is the id. Without it, CouchDB gets a new one, which is then in the header `CamelCouchDbId`
    

## Read, Change and Delete

The header `CamelCouchDbMethod` says what to do:

  
| CamelCouchDbMethod | What it needs | What you get |
| --- | --- | --- |
| none, or `UPDATE` | The document in the body | The headers `CamelCouchDbId` and `CamelCouchDbRev`. The body stays |
| `GET` | The id in the header `CamelCouchDbId` | The document in the body |
| `DELETE` | A body with `_id` and `_rev` | The headers `CamelCouchDbId` and `CamelCouchDbRev`. The body stays |

This gives an order back as JSON:

**Java**

```java
from("platform-http:/orders/{id}")
    .setHeader("CamelCouchDbId", simple("${header.id}"))
    .setHeader("CamelCouchDbMethod", constant("GET"))
    .to("couchdb:http://localhost:5984/orders"
        + "?username={{couchdb.username}}"
        + "&password={{couchdb.password}}")
    .transformDataType("couchdb:application-json");
```

**XML**

```xml
<route>
  <from uri="platform-http:/orders/{id}"/>
  <setHeader name="CamelCouchDbId">
    <simple>${header.id}</simple>
  </setHeader>
  <setHeader name="CamelCouchDbMethod">
    <constant>GET</constant>
  </setHeader>
  <to uri="couchdb:http://localhost:5984/orders?username={{couchdb.username}}&amp;
           password={{couchdb.password}}"/>
  <transformDataType toType="couchdb:application-json"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders/{id}
      steps:
        - setHeader:
            name: CamelCouchDbId
            expression:
              simple:
                expression: "${header.id}"
        - setHeader:
            name: CamelCouchDbMethod
            expression:
              constant:
                expression: GET
        - to:
            uri: couchdb:http://localhost:5984/orders
            parameters:
              username: "{{couchdb.username}}"
              password: "{{couchdb.password}}"
        - transformDataType:
            toType: couchdb:application-json
```

`couchdb:application-json` makes a JSON text of the document. An id that does not exist fails the route with a `NotFoundException`.

To change a document, its `_rev` must be in the body too. It says which version you have read. When somebody has changed the document since then, CouchDB does not take yours, and the route fails with a `ConflictException`. So read the document, change it, and store it.

## The exact rules

The rest of the page is for looking up.

## Hear About Changes

The message of `from` is the change, and not the document. This route gets the document:

**Java**

```java
from("couchdb:http://localhost:5984/orders?username={{couchdb.username}}"
    + "&password={{couchdb.password}}&deletes=false")
    .setHeader("CamelCouchDbMethod", constant("GET"))
    .to("couchdb:http://localhost:5984/orders"
        + "?username={{couchdb.username}}"
        + "&password={{couchdb.password}}")
    .transformDataType("couchdb:application-json")
    .log("Changed: ${body}");
```

**XML**

```xml
<route>
  <from uri="couchdb:http://localhost:5984/orders?username={{couchdb.username}}&amp;
             password={{couchdb.password}}&amp;deletes=false"/>
  <setHeader name="CamelCouchDbMethod">
    <constant>GET</constant>
  </setHeader>
  <to uri="couchdb:http://localhost:5984/orders?username={{couchdb.username}}&amp;
           password={{couchdb.password}}"/>
  <transformDataType toType="couchdb:application-json"/>
  <log message="Changed: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: couchdb:http://localhost:5984/orders
      parameters:
        username: "{{couchdb.username}}"
        password: "{{couchdb.password}}"
        deletes: false
      steps:
        - setHeader:
            name: CamelCouchDbMethod
            expression:
              constant:
                expression: GET
        - to:
            uri: couchdb:http://localhost:5984/orders
            parameters:
              username: "{{couchdb.username}}"
              password: "{{couchdb.password}}"
        - transformDataType:
            toType: couchdb:application-json
        - log:
            message: "Changed: ${body}"
```

The header `CamelCouchDbId` is there already.

-   `deletes=false` leaves out deleted documents, and `updates=false` gives only them
    
-   At the start, you get only what changes from now on. What has changed while your application was stopped is lost. `since=0` begins with the first change of the database, each time
    
-   The header `CamelCouchDbSeq` has the position of a change. To go on after a restart, store the last one, and use it for `since`
    

> **Caution**
> Do not write back to the same database in such a route without a condition. Each write is a new change, so this never ends.

## When the Login Fails

The login is always in the address. The component has no options for it. For TLS, use `couchdb:https://`.

-   `Name or password is incorrect`: the route does not start
    
-   `You are not a server admin`: the user may not make a database. Make it yourself, and leave `createDatabase` out
    

## URI format

```
couchdb:http://hostname:port/database[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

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