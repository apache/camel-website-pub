# Dropbox

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Dropbox component allows you to treat [Dropbox](https://www.dropbox.com) remote folders as a producer or consumer of messages. Using the [Dropbox Java Core API](https://github.com/dropbox/dropbox-sdk-java), this camel component has the following features:

-   As a consumer, download files and search files by queries
    
-   As a producer, download files, move files between remote directories, delete files/dir, upload files and search files by queries
    

To work with Dropbox API, you need to obtain an **accessToken**, **expireIn**, **refreshToken**, **apiKey**, **apiSecret** and a **clientIdentifier.**  
You can refer to the [Dropbox documentation](https://dropbox.tech/developers/migrating-app-permissions-and-access-tokens) that explains how to get them.

-   **Category**: Cloud, File, API
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.14
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/dropbox.md), [Quarkus](../../camel-quarkus/next/reference/extensions/dropbox.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`apiKey`](#_endpoint_query_option_apiKey), [`apiSecret`](#_endpoint_query_option_apiSecret), [`refreshToken`](#_endpoint_query_option_refreshToken), [`expireIn`](#_endpoint_query_option_expireIn)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-dropbox</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-dropbox-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-dropbox</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-dropbox` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
dropbox://[operation]?[options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (14) | [Message Body](#_generated_body)

Where **operation** is the specific action (typically is a CRUD action) to perform on Dropbox remote folder.

## Operations

 
| Operation | Description |
| --- | --- |
| `del` | deletes files or directories on Dropbox |
| `get` | download files from Dropbox |
| `move` | move files from folders on Dropbox |
| `put` | upload files on Dropbox |
| `search` | search files on Dropbox based on string queries |

**Operations** require additional options to work. Some are mandatory for the specific operation.

## Usage

### Del operation

Delete files on Dropbox.

Works only as a Camel producer.

Below are listed the options for this operation:

  
| Property | Mandatory | Description |
| --- | --- | --- |
| `remotePath` | `true` | Folder or file to delete on Dropbox |

Deleting a folder

**Java**

```java
from("direct:start")
    .to("dropbox://del?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&remotePath=/root/folder1")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="dropbox://del?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;remotePath=/root/folder1"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: dropbox://del
            parameters:
              accessToken: XXX
              clientIdentifier: XXX
              expireIn: 1000
              refreshToken: XXXX
              apiKey: XXXXX
              apiSecret: XXXXXX
              remotePath: /root/folder1
        - to:
            uri: mock:result
```

Deleting a file

**Java**

```java
from("direct:start")
    .to("dropbox://del?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&remotePath=/root/folder1/file1.tar.gz")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="dropbox://del?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;remotePath=/root/folder1/file1.tar.gz"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: dropbox://del
            parameters:
              accessToken: XXX
              clientIdentifier: XXX
              expireIn: 1000
              refreshToken: XXXX
              apiKey: XXXXX
              apiSecret: XXXXXX
              remotePath: /root/folder1/file1.tar.gz
        - to:
            uri: mock:result
```

#### Result Message Body

The following objects are set on message body result:

 
| Object type | Description |
| --- | --- |
| `String` | name of the path deleted on dropbox |

### Get (download) operation

Download files from Dropbox.

Works as a Camel producer or Camel consumer.

Below are listed the options for this operation:

  
| Property | Mandatory | Description |
| --- | --- | --- |
| `remotePath` | `true` | Folder or file to download from Dropbox |
| `recursive` | `false` | Whether the files in all subfolders of the folder are downloaded as well (default `false`: only the files directly in the folder, its subfolders are skipped). The files are keyed by their full path on Dropbox. |

Downloading a single file

**Java**

```java
from("direct:start")
    .to("dropbox://get?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&remotePath=/root/folder1/file1.tar.gz")
    .to("file:///home/kermit/?fileName=file1.tar.gz");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="dropbox://get?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;remotePath=/root/folder1/file1.tar.gz"/>
  <to uri="file:///home/kermit/?fileName=file1.tar.gz"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: dropbox://get
            parameters:
              accessToken: XXX
              clientIdentifier: XXX
              expireIn: 1000
              refreshToken: XXXX
              apiKey: XXXXX
              apiSecret: XXXXXX
              remotePath: /root/folder1/file1.tar.gz
        - to:
            uri: "file:///home/kermit/"
            parameters:
              fileName: file1.tar.gz
```

Downloading a folder

**Java**

```java
from("direct:start")
    .to("dropbox://get?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&remotePath=/root/folder1")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="dropbox://get?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;remotePath=/root/folder1"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: dropbox://get
            parameters:
              accessToken: XXX
              clientIdentifier: XXX
              expireIn: 1000
              refreshToken: XXXX
              apiKey: XXXXX
              apiSecret: XXXXXX
              remotePath: /root/folder1
        - to:
            uri: mock:result
```

Using as a consumer to download files

**Java**

```java
from("dropbox://get?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&remotePath=/root/folder1")
    .to("file:///home/kermit/");
```

**XML**

```xml
<route>
  <from uri="dropbox://get?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;remotePath=/root/folder1"/>
  <to uri="file:///home/kermit/"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: dropbox://get
      parameters:
        accessToken: XXX
        clientIdentifier: XXX
        expireIn: 1000
        refreshToken: XXXX
        apiKey: XXXXX
        apiSecret: XXXXXX
        remotePath: /root/folder1
      steps:
        - to:
            uri: "file:///home/kermit/"
```

#### Result Message Body

The following objects are set on message body result:

 
| Object type | Description |
| --- | --- |
| `byte[]` or `CachedOutputStream` if stream caching is enabled | in case of single file download, stream represents the file downloaded |
| `Map<String, byte[]>` or `Map<String, CachedOutputStream>` if stream caching is enabled | in the case of multiple files downloaded, a map with as a key the path of the remote file downloaded and as value the stream representing the file downloaded |

### Move operation

Move files on Dropbox between one folder to another.

Works only as a Camel producer.

Below are listed the options for this operation:

  
| Property | Mandatory | Description |
| --- | --- | --- |
| `remotePath` | `true` | Original file or folder to move |
| `newRemotePath` | `true` | Destination file or folder |

Examples

**Java**

```java
from("direct:start")
    .to("dropbox://move?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&remotePath=/root/folder1&newRemotePath=/root/folder2")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="dropbox://move?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;remotePath=/root/folder1&amp;newRemotePath=/root/folder2"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: dropbox://move
            parameters:
              accessToken: XXX
              clientIdentifier: XXX
              expireIn: 1000
              refreshToken: XXXX
              apiKey: XXXXX
              apiSecret: XXXXXX
              remotePath: /root/folder1
              newRemotePath: /root/folder2
        - to:
            uri: mock:result
```

#### Result Message Body

The following objects are set on message body result:

 
| Object type | Description |
| --- | --- |
| `String` | name of the path moved on dropbox |

### Put (upload) operation

Upload files on Dropbox.

Works as a Camel producer.

Below are listed the options for this operation:

  
| Property | Mandatory | Description |
| --- | --- | --- |
| `uploadMode` | `true` | add or force this option specifies how a file should be saved on dropbox: in the case of `add`, an existing file is not overwritten (and not renamed): the upload from `localPath` fails, and the upload of the message body gives KO. In the case of `force`, if a file with the same name already exists on dropbox, this will be overwritten. |
| `localPath` | `false` | Folder or file to upload on Dropbox from the local filesystem. If this option has been configured, then it takes precedence over uploading as a single file with content from the Camel message body (the message body is converted into a byte array). The `CamelDropboxLocalPath` header overrides this option only when the endpoint sets `allowLocalPathFromHeader=true`; otherwise a put with this header fails. |
| `remotePath` | `false` | Folder destination on Dropbox. If the property is not set, the component will upload the file on a remote path equal to the local path. With Windows or without an absolute localPath you may run into an exception like the following: Caused by: java.lang.IllegalArgumentException: 'path': bad path: must start with "/": "C:/My/File" OR Caused by: java.lang.IllegalArgumentException: 'path': bad path: must start with "/": "MyFile" |

Uploading from local path

**Java**

```java
from("direct:start")
    .to("dropbox://put?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&uploadMode=add&localPath=/root/folder1")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="dropbox://put?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;uploadMode=add&amp;localPath=/root/folder1"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: dropbox://put
            parameters:
              accessToken: XXX
              clientIdentifier: XXX
              expireIn: 1000
              refreshToken: XXXX
              apiKey: XXXXX
              apiSecret: XXXXXX
              uploadMode: add
              localPath: /root/folder1
        - to:
            uri: mock:result
```

Uploading to a specific remote path

**Java**

```java
from("direct:start")
    .to("dropbox://put?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&uploadMode=add&localPath=/root/folder1&remotePath=/root/folder2")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="dropbox://put?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;uploadMode=add&amp;localPath=/root/folder1&amp;remotePath=/root/folder2"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: dropbox://put
            parameters:
              accessToken: XXX
              clientIdentifier: XXX
              expireIn: 1000
              refreshToken: XXXX
              apiKey: XXXXX
              apiSecret: XXXXXX
              uploadMode: add
              localPath: /root/folder1
              remotePath: /root/folder2
        - to:
            uri: mock:result
```

And to upload a single file with content from the message body

**Java**

```java
from("direct:start")
    .setHeader("CamelDropboxPutFileName", constant("myfile.txt"))
    .to("dropbox://put?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&uploadMode=add&remotePath=/root/folder2")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelDropboxPutFileName">
    <constant>myfile.txt</constant>
  </setHeader>
  <to uri="dropbox://put?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;uploadMode=add&amp;remotePath=/root/folder2"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelDropboxPutFileName
            expression:
              constant:
                expression: myfile.txt
        - to:
            uri: dropbox://put
            parameters:
              accessToken: XXX
              clientIdentifier: XXX
              expireIn: 1000
              refreshToken: XXXX
              apiKey: XXXXX
              apiSecret: XXXXXX
              uploadMode: add
              remotePath: /root/folder2
        - to:
            uri: mock:result
```

The name of the file can be provided in the header `CamelDropboxPutFileName` or `CamelFileName` in that order of precedence. If no header has been provided then the message id (uuid) is used as the file name.

#### Result Message Body

The following objects are set on message body result:

 
| Object type | Description |
| --- | --- |
| `String` | in case of single file upload, result of the upload operation, OK or KO |
| `Map<String, DropboxResultCode>` | in the case of multiple files upload, a map with as a key the path of the remote file uploaded and as value the result of the upload operation, OK or KO |

### Search operation

Search inside a remote Dropbox folder including its subdirectories.

Works as Camel producer and as Camel consumer.

Below are listed the options for this operation:

  
| Property | Mandatory | Description |
| --- | --- | --- |
| `remotePath` | `false` | Folder on Dropbox where to search in, with its subfolders. Required by the producer; when not set, a search consumer searches the whole Dropbox. |
| `query` | `true` | The text to search for, as the query of the Dropbox search (at most 1000 characters). The query is required to be provided in either the endpoint configuration or as a header `CamelDropboxQuery` on the Camel message. |

Searching with a query in the URI

**Java**

```java
from("dropbox://search?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&remotePath=/XXX&query=XXX")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="dropbox://search?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;remotePath=/XXX&amp;query=XXX"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: dropbox://search
      parameters:
        accessToken: XXX
        clientIdentifier: XXX
        expireIn: 1000
        refreshToken: XXXX
        apiKey: XXXXX
        apiSecret: XXXXXX
        remotePath: /XXX
        query: XXX
      steps:
        - to:
            uri: mock:result
```

Searching with a query set via header

**Java**

```java
from("direct:start")
    .setHeader("CamelDropboxQuery", constant("XXX"))
    .to("dropbox://search?accessToken=XXX&clientIdentifier=XXX&expireIn=1000&refreshToken=XXXX&apiKey=XXXXX&apiSecret=XXXXXX&remotePath=/XXX")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelDropboxQuery">
    <constant>XXX</constant>
  </setHeader>
  <to uri="dropbox://search?accessToken=XXX&amp;clientIdentifier=XXX&amp;expireIn=1000&amp;refreshToken=XXXX&amp;apiKey=XXXXX&amp;apiSecret=XXXXXX&amp;remotePath=/XXX"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelDropboxQuery
            expression:
              constant:
                expression: XXX
        - to:
            uri: dropbox://search
            parameters:
              accessToken: XXX
              clientIdentifier: XXX
              expireIn: 1000
              refreshToken: XXXX
              apiKey: XXXXX
              apiSecret: XXXXXX
              remotePath: /XXX
        - to:
            uri: mock:result
```

#### Result Message Body

The following objects are set on message body result:

 
| Object type | Description |
| --- | --- |
| `List<com.dropbox.core.v2.files.SearchMatchV2>` | list of the file path found. For more information on this object, refer to [Dropbox documentation](https://javadoc.io/doc/com.dropbox.core/dropbox-core-sdk/latest/com/dropbox/core/v2/files/SearchMatchV2.html). |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Dropbox endpoint is configured using URI syntax:

```
dropbox:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operation** (common) | 
**Required** The operation to perform: put uploads, get downloads, del deletes, move moves and search searches files and folders on Dropbox. The consumer supports only get and search, and runs it at each poll.

Enum values:

-   put
    
-   del
    
-   search
    
-   get
    
-   move
    





 |  | DropboxOperation |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clientIdentifier** (common) | The client identifier that the Dropbox SDK sends as the HTTP User-Agent header of each request (DbxRequestConfig), typically the name and version of the app such as MyApp/1.0. When not set, the value of the clientIdentifier key of the dropbox.properties file on the classpath is used. |  | String |
| **query** (common) | The text to search for with the search operation, the query of the Dropbox search (files/search\_v2), at most 1000 characters. Required by search: without a query a search consumer fails to start, and a search producer fails the exchange. The CamelDropboxQuery header overrides it for the producer. |  | String |
| **recursive** (common) | Whether the get operation, when remotePath is a folder, downloads the files in all its subfolders as well (the recursive listing of the Dropbox list\_folder API). When false, only the files directly in the folder are downloaded and its subfolders are skipped. The downloaded files are keyed by their full path on Dropbox, so files with the same name in different subfolders are told apart. | false | boolean |
| **remotePath** (common) | The path on Dropbox, starting with /. put: where to upload to, by default the localPath; when the path does not exist yet and ends with /, the name of the local file is appended (for the message body the CamelDropboxPutFileName or CamelFileName header, else the message id). get: the file to download, or the folder whose files are downloaded (only the files directly in it, unless recursive is enabled). del: the file or folder to delete, a folder with all its content. move: the file or folder to move. search: the folder to search in, with its subfolders (required by the search producer; when not set, a search consumer searches the whole Dropbox). The CamelDropboxRemotePath header overrides it for the producer. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **localPath** (producer) | A file or folder on the local file system that the put operation uploads to Dropbox; it must exist. A folder is uploaded with all the files in it and in its subfolders. When neither this option nor the CamelDropboxLocalPath header (see allowLocalPathFromHeader) is set, put uploads the message body instead. When remotePath is not set, this path is the Dropbox path as well, so it must then be an absolute path with / as separator. The component only reads local files, it never writes them. |  | String |
| **newRemotePath** (producer) | The path on Dropbox, starting with /, that the move operation moves the file or folder of remotePath to. Dropbox does not overwrite an existing file or folder at this path. The CamelDropboxNewRemotePath header overrides it. |  | String |
| **uploadMode** (producer) | 

How the put operation treats a file that already exists on Dropbox: force overwrites it (WriteMode.OVERWRITE); add (WriteMode.ADD, without autorename) never overwrites it: an upload from localPath fails when the remote path exists, and for the message body Dropbox rejects the upload and the result is KO. Required by put; the CamelDropboxUploadMode header overrides it.

Enum values:

-   add
    
-   force
    





 |  | DropboxUploadMode |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | An existing Dropbox client (DbxClientV2) to use. The endpoint then does not create its own client from the token, app and clientIdentifier options, although these options must still be set. |  | DbxClientV2 |
| **accessToken** (security) | **Required** The OAuth 2 access token of the Dropbox user, which the Dropbox SDK sends with each API request. Dropbox access tokens are short-lived: the SDK gets a new one with refreshToken, apiKey and apiSecret when it expires (see expireIn). |  | String |
| **allowLocalPathFromHeader** (security) | Whether the put operation may take the local file or folder to upload from the CamelDropboxLocalPath header, instead of the localPath option. Disabled by default, and then a put with this header fails. Enable it only when the source of the header is trusted, since it lets a message choose the local file or folder that is uploaded. | false | boolean |
| **apiKey** (security) | **Required** The app key of the Dropbox app (from the Dropbox App Console), which the Dropbox SDK uses with apiSecret and refreshToken to refresh the access token. |  | String |
| **apiSecret** (security) | **Required** The app secret of the Dropbox app (from the Dropbox App Console), which the Dropbox SDK uses with apiKey and refreshToken to refresh the access token. |  | String |
| **expireIn** (security) | **Required** The time at which accessToken expires, in milliseconds since the epoch (1970-01-01 UTC), not a duration: it is the expiresAt of the Dropbox SDK DbxCredential. Before a request the SDK refreshes the access token when it expires in less than 5 minutes, so a time in the past (such as 1000) makes it refresh the token before the first request. Must be greater than 0. |  | Long |
| **refreshToken** (security) | **Required** The OAuth 2 refresh token of the Dropbox user, which the Dropbox SDK uses with apiKey and apiSecret to get a new access token when accessToken expires. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.dropbox.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Dropbox component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDropboxRemotePath** (all) Constant: [`HEADER_REMOTE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#HEADER_REMOTE_PATH) | The path on Dropbox, starting with /, to use instead of the remotePath option. |  | String |
| **CamelDropboxNewRemotePath** (move) Constant: [`HEADER_NEW_REMOTE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#HEADER_NEW_REMOTE_PATH) | The path on Dropbox to move to, used instead of the newRemotePath option. |  | String |
| **CamelDropboxLocalPath** (put) Constant: [`HEADER_LOCAL_PATH`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#HEADER_LOCAL_PATH) | The file or folder on the local file system to upload, used instead of the localPath option. It is used only when the allowLocalPathFromHeader option is true; otherwise a put with this header fails. |  | String |
| **CamelDropboxUploadMode** (put) Constant: [`HEADER_UPLOAD_MODE`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#HEADER_UPLOAD_MODE) | The upload mode, add or force, used instead of the uploadMode option. |  | String |
| **CamelDropboxQuery** (search) Constant: [`HEADER_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#HEADER_QUERY) | The text to search for, used instead of the query option. |  | String |
| **CamelDropboxPutFileName** (put) Constant: [`HEADER_PUT_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#HEADER_PUT_FILE_NAME) | The file name that put appends to a remote path that ends with / and does not exist yet, when it uploads the message body. When not set, the CamelFileName header is used, else the message id. |  | String |
| **CamelFileName** (put) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#FILE_NAME) | The file name that put appends to a remote path that ends with / and does not exist yet, when it uploads the message body and the CamelDropboxPutFileName header is not set. When neither is set, the message id is used. |  | String |
| **DOWNLOADED\_FILE** (get) Constant: [`DOWNLOADED_FILE`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#DOWNLOADED_FILE) | The Dropbox path of the downloaded file, when get returns exactly one file (the body is then its content). |  | String |
| **DOWNLOADED\_FILES** (get) Constant: [`DOWNLOADED_FILES`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#DOWNLOADED_FILES) | The Dropbox paths of the downloaded files, one per line, when get returns no file or more than one file (the body is then a Map of path to content). |  | String |
| **UPLOADED\_FILE** (put) Constant: [`UPLOADED_FILE`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#UPLOADED_FILE) | The Dropbox path of the uploaded file, when put uploads exactly one file (the body is then its result, OK or KO). |  | String |
| **UPLOADED\_FILES** (put) Constant: [`UPLOADED_FILES`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#UPLOADED_FILES) | The Dropbox paths of the uploaded files, one per line, when put uploads a folder with more than one file (the body is then a Map of path to result). |  | String |
| **FOUND\_FILES** (search) Constant: [`FOUND_FILES`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#FOUND_FILES) | The files and folders found, one per line as the name, a dash and the Dropbox path. |  | String |
| **DELETED\_PATH** (del) Constant: [`DELETED_PATH`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#DELETED_PATH) | The Dropbox path that was deleted. |  | String |
| **MOVED\_PATH** (move) Constant: [`MOVED_PATH`](https://javadoc.io/doc/org.apache.camel/camel-dropbox/latest/org/apache/camel/component/dropbox/util/DropboxConstants.html#MOVED_PATH) | The Dropbox path that was moved from; the body holds the new path. |  | String |

## Message Body

The message body at each side of the Dropbox component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unknown` | 
One message per poll. get: the content of the file in remotePath as a stream cache (a byte array when stream caching is off), or for a folder a Map of the path to the content of each file. search: a List of SearchMatchV2.

-   With `operation=get`: `stream`, `bytes` or `map`
    
-   With `operation=search`: `list` (`java.util.List<com.dropbox.core.v2.files.SearchMatchV2>`)
    





 |
| **Producer input** | `any` | Only put reads the body, unless localPath or the CamelDropboxLocalPath header names a local file or folder to upload: the content to upload, as text, bytes, a stream or a file. A Map or a List is not uploaded, and the result is KO without an error: marshal it first. |
| **Producer output** | `unknown` | 

put: OK or KO, a DropboxResultCode, or for a local folder of several files a Map of each remote path to its result. get: the content of the file as a stream cache (a byte array when stream caching is off), or a Map of the path to the content of each file of a folder. del: the path deleted. move: the new path. search: a List of SearchMatchV2.

-   With `operation=put`: `value` or `map`
    
-   With `operation=get`: `stream`, `bytes` or `map`
    
-   With `operation=del`: `text` (`java.lang.String`)
    
-   With `operation=move`: `text` (`java.lang.String`)
    
-   With `operation=search`: `list` (`java.util.List<com.dropbox.core.v2.files.SearchMatchV2>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).