# MongoDB GridFS

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

-   **Category**: Database, File
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.18
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/mongodb-gridfs.md), [Quarkus](../../camel-quarkus/next/reference/extensions/mongodb-gridfs.md) (JVM and native)
-   **Run it locally**: `camel infra run mongodb` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-mongodb-gridfs</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-mongodb-gridfs-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-mongodb-gridfs</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-mongodb-gridfs` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
mongodb-gridfs:connectionBean?database=databaseName&bucket=bucketName[&moreOptions...]
```

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

## Usage

### GridFS operations - producer endpoint

The `operation` option, or the `CamelGridFsOperation` header when the option is not set, chooses the operation: `create` (the default), `remove`, `findOne`, `listAll` or `count`. Another operation fails the exchange with an `IllegalArgumentException` that lists the supported operations.

#### count

Returns the total number of files in the collection, returning a Long as the message body.

_Java-only: using ProducerTemplate to invoke the count operation_

```java
// from("direct:count").to("mongodb-gridfs?database=tickets&operation=count");
Long result = template.requestBody("direct:count", "irrelevantBody", Long.class);
```

You can provide a filename header to provide a count of files matching that filename.

_Java-only: using ProducerTemplate with filename header_

```java
Map<String, Object> headers = new HashMap<String, Object>();
headers.put(Exchange.FILE_NAME, "filename.txt");
Long count = template.requestBodyAndHeaders("direct:count", "irrelevantBody", headers, Long.class);
```

#### listAll

Returns a Reader that lists all the filenames and their IDs in a tab separated stream. The ID of a file is the hex string of its ObjectId.

```
// from("direct:listAll").to("mongodb-gridfs?database=tickets&operation=listAll");
Reader result = template.requestBodyAndHeader("direct:listAll", "irrelevantBody");

filename1.txt   665f1c2e8b3e4a5d6c7b8a90
filename2.txt   665f1c2e8b3e4a5d6c7b8a91
```

#### findOne

Finds a file in the GridFS system and sets the body to an InputStream of the content. Also provides the metadata has headers. It uses `Exchange.FILE_NAME` from the incoming headers to determine the file to find.

_Java-only: using ProducerTemplate to find a file by name_

```java
// from("direct:findOne").to("mongodb-gridfs?database=tickets&operation=findOne");
Map<String, Object> headers = new HashMap<String, Object>();
headers.put(Exchange.FILE_NAME, "filename.txt");
InputStream result = template.requestBodyAndHeaders("direct:findOne", "irrelevantBody", headers);
```

#### create

Create a new file in the GridFs database. It uses the `Exchange.FILE_NAME` from the incoming headers for the name and the body contents (as an InputStream) as the content.

_Java-only: using ProducerTemplate to create a file_

```java
// from("direct:create").to("mongodb-gridfs?database=tickets&operation=create");
Map<String, Object> headers = new HashMap<String, Object>();
headers.put(Exchange.FILE_NAME, "filename.txt");
InputStream stream = ... the data for the file ...
template.requestBodyAndHeaders("direct:create", stream, headers);
```

#### remove

Removes a file from the GridFS database.

_Java-only: using ProducerTemplate to remove a file_

```java
// from("direct:remove").to("mongodb-gridfs?database=tickets&operation=remove");
Map<String, Object> headers = new HashMap<String, Object>();
headers.put(Exchange.FILE_NAME, "filename.txt");
template.requestBodyAndHeaders("direct:remove", "", headers);
```

### GridFS consumer

The consumer polls the bucket for new files, as the `queryStrategy` option chooses, and routes one message per file. The body is a stream of the content of the file, which is closed when the exchange is done. The `CamelFileName`, `CamelFileLength`, `CamelFileLastModified` (the upload date), `CamelFileContentType` and `CamelGridFsMetadata` headers describe the file.

When the exchange of a file fails, the consumer reports the failure to its exception handler (which logs it, unless the `exceptionHandler` or `bridgeErrorHandler` option is set) and leaves the file as it was, so that the next poll offers it again:

-   With a file attribute (`FileAttribute`, `TimeStampAndFileAttribute` and `PersistentTimestampAndFileAttribute`), the file is not marked as processed, and the poll goes on with the other files.
    
-   With `TimeStamp` and `PersistentTimestamp`, the files are routed in the order of their upload date, and the poll stops at the file that failed: the timestamp stays before that file, so the next poll offers it again, and then the files uploaded after it. A file that always fails holds back the files after it.
    

Only the first failure of a file is reported to the exception handler: when the file fails again at the next poll, the consumer logs the failure at `DEBUG`. A file is reported again when it fails after a poll that routed it or did not offer it.

A failure that the route handles, such as with a dead letter channel or `onException` with `handled(true)`, does not fail the exchange: the file is then done.

## Examples

### Example route

The following route executes the operation [**findOne**](#) on a collection.

**Get a file from GridFS**

**Java**

```java
from("direct:start")
    .to("mongodb-gridfs:mongoBean?database={{mongodb.database}}&operation=findOne")
    .to("direct:result");
```

**XML**

```xml
<route>
  <from uri="direct:start" />
  <!-- using bean 'mongoBean' defined above -->
  <to uri="mongodb-gridfs:mongoBean?database={{mongodb.database}}&amp;operation=findOne" />
  <to uri="direct:result" />
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: mongodb-gridfs:mongoBean
            parameters:
              database: "{{mongodb.database}}"
              operation: findOne
        - to:
            uri: direct:result
```

### Configuration of a database

The `mongoBean` of the examples is a `MongoClient`, made with the URL of the MongoDB instance:

**Application Properties**

```properties
camel.beans.mongoBean = #class:com.mongodb.client.MongoClients#create('mongodb://localhost:27017')
```

**XML**

```xml
<bean name="mongoBean" type="com.mongodb.client.MongoClients" factoryMethod="create" destroyMethod="close">
  <constructors>
    <constructor index="0" value="mongodb://localhost:27017"/>
  </constructors>
</bean>
```

**YAML**

```yaml
- beans:
    - name: mongoBean
      type: com.mongodb.client.MongoClients
      factoryMethod: create
      destroyMethod: close
      constructors:
        0: mongodb://localhost:27017
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The MongoDB GridFS endpoint is configured using URI syntax:

```
mongodb-gridfs:connectionBean
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **connectionBean** (common) | **Required** The name of the com.mongodb.client.MongoClient bean in the registry that connects to MongoDB. The application owns this client: the endpoint does not close it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bucket** (common) | The name of the GridFS bucket. GridFS stores the files of the bucket in the two collections named after it with the suffixes .files and .chunks, such as fs.files and fs.chunks. | fs | String |
| **database** (common) | **Required** The name of the MongoDB database that holds the GridFS bucket, and the collection of the persistent timestamp of the consumer. |  | String |
| **readPreference** (common) | The read preference for the reads of the endpoint, as a name that com.mongodb.ReadPreference.valueOf(String) accepts, such as primary, secondary or nearest. If not set, the read preference of the MongoClient is used. |  | ReadPreference |
| **writeConcern** (common) | 
The write concern for the writes of the endpoint, as the name of a constant of com.mongodb.WriteConcern. If not set, the write concern of the MongoClient is used.

Enum values:

-   ACKNOWLEDGED
    
-   W1
    
-   W2
    
-   W3
    
-   UNACKNOWLEDGED
    
-   JOURNALED
    
-   MAJORITY
    





 |  | WriteConcern |
| **delay** (consumer) | The time in milliseconds from the end of one poll to the start of the next poll. | 500 | long |
| **fileAttributeName** (consumer) | The name of the field that the strategies with a file attribute set in the document of a file: processing while the file is routed, and done after it. The consumer removes the field when the exchange fails, so that the next poll offers the file again. | camel-processed | String |
| **initialDelay** (consumer) | The time in milliseconds from the start of the consumer to its first poll. | 1000 | long |
| **persistentTSCollection** (consumer) | The name of the collection in the database that stores the timestamp of the PersistentTimestamp and PersistentTimestampAndFileAttribute strategies. | camel-timestamps | String |
| **persistentTSObject** (consumer) | The value of the id field of the document that stores the timestamp in the collection of the persistentTSCollection option. Consumers that keep separate timestamps need different values. | camel-timestamp | String |
| **query** (consumer) | A query document in JSON that the consumer combines with the query of the queryStrategy option, to route only the matching files. Its fields are those of the document of a file in the bucket, such as filename or metadata.type. |  | String |
| **queryStrategy** (consumer) | 

How the consumer finds the new files. TimeStamp routes the files uploaded after the consumer started or after the last file it routed, and PersistentTimestamp stores that timestamp in MongoDB, so that it survives a restart. FileAttribute routes the files that do not have the field of the fileAttributeName option, and the strategies ending in AndFileAttribute require both.

Enum values:

-   TimeStamp
    
-   PersistentTimestamp
    
-   FileAttribute
    
-   TimeStampAndFileAttribute
    
-   PersistentTimestampAndFileAttribute
    





 | TimeStamp | QueryStrategy |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **operation** (producer) | 

The operation that the producer performs: create (the default), remove, findOne, listAll or count. If this option is not set, the CamelGridFsOperation header chooses the operation; the header does not replace this option.

Enum values:

-   create
    
-   remove
    
-   findOne
    
-   listAll
    
-   count
    





 |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.mongodb-gridfs.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The MongoDB GridFS component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelFileContentType** (common) Constant: [`FILE_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#FILE_CONTENT_TYPE) | (producer) The content type that findOne read from the metadata of the file. (consumer) The content type of the file. |  | String |
| **CamelFileLength** (common) Constant: [`FILE_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#FILE_LENGTH) | (producer) The size of the file that findOne found. (consumer) The size of the file. |  | long |
| **CamelFileLastModified** (common) Constant: [`FILE_LAST_MODIFIED`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#FILE_LAST_MODIFIED) | (producer) The upload date of the file that findOne found. (consumer) The upload date of the file. |  | Date |
| **CamelFileName** (common) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#FILE_NAME) | (producer) The name of the file: the name that create gives the file, and the file that findOne, remove, listAll and count look for. (consumer) The name of the file that was found. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#CONTENT_TYPE) | The content type to store in the metadata of the file that create uploads. It replaces the contentType field of the CamelGridFsMetadata header. |  | String |
| **CamelFileNameProduced** (producer) Constant: [`FILE_NAME_PRODUCED`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#FILE_NAME_PRODUCED) | The name of the file that create uploaded, from the CamelFileName header. |  | String |
| **CamelGridFsMetadata** (common) Constant: [`GRIDFS_METADATA`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#GRIDFS_METADATA) | (producer) The metadata to store with the file that create uploads, as a JSON document, and the metadata of the file that findOne found. (consumer) The metadata of the file as a JSON document. |  | String |
| **CamelGridFsOperation** (producer) Constant: [`GRIDFS_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#GRIDFS_OPERATION) | The operation that the producer performs when the operation option is not set: create, remove, findOne, listAll or count. |  | String |
| **CamelGridFsChunkSize** (producer) Constant: [`GRIDFS_CHUNKSIZE`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#GRIDFS_CHUNKSIZE) | The size in bytes of the chunks of the file that create uploads. If not set, or not greater than 0, the chunk size of the bucket is used, which is 255 KiB by default. |  | Integer |
| **CamelGridFsFileId** (producer) Constant: [`GRIDFS_FILE_ID_PRODUCED`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#GRIDFS_FILE_ID_PRODUCED) | The ObjectId of the file that create uploaded. |  | ObjectId |
| **CamelGridFsObjectId** (producer) Constant: [`GRIDFS_OBJECT_ID`](https://javadoc.io/doc/org.apache.camel/camel-mongodb-gridfs/latest/org/apache/camel/component/mongodb/gridfs/GridFsConstants.html#GRIDFS_OBJECT_ID) | The ObjectId of the file. create sets it to the id of the file it uploaded, and remove deletes the file with this id. If it is not set, remove deletes the first file it finds with the name in the CamelFileName header. |  | ObjectId |

## Message Body

The message body at each side of the MongoDB GridFS component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `stream` | One message per new file: a stream of the content of the file (the stream cache when stream caching is on), closed when the exchange is done, with its name, length, upload date, content type and metadata in headers. |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
The content of the file that create, the default operation, uploads under the name in the CamelFileName header: text, bytes, a stream or a file. A Map, a POJO or no body fail. The other operations do not use the body; the CamelGridFsOperation header sets the operation when the option is not set.

-   With `operation=findOne`: `any`
    
-   With `operation=listAll`: `any`
    
-   With `operation=count`: `any`
    
-   With `operation=remove`: `any`
    





 |
| **Producer output** | `unchanged` | 

create, the default, leaves the body unchanged, with the id of the file in the CamelGridFsFileId header. findOne gives a stream of the content of the file named by CamelFileName; listAll a Reader of text, one line per file with its name and id (the hex string of an ObjectId) separated by a tab; count the number of files as a Long; remove leaves the body unchanged.

-   With `operation=findOne`: `stream`
    
-   With `operation=listAll`: `stream`
    
-   With `operation=count`: `value` (`java.lang.Long`)
    
-   With `operation=remove`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).