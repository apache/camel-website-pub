# Azure Files

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read and write files in a file share of Azure Files. A file share is a network drive that other computers can open too. When only programs use the files, [Storage Blob](azure-storage-blob-component.md) is the better and cheaper place.

-   **Category**: Cloud, File
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Preview, since Camel 3.22
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/azure-files.md), [Quarkus](../../camel-quarkus/next/reference/extensions/azure-files.md) (JVM only)
-   **Secrets**: [`sharedKey`](#_endpoint_query_option_sharedKey), [`sdd`](#_endpoint_query_option_sdd), [`se`](#_endpoint_query_option_se), [`si`](#_endpoint_query_option_si) and [9 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-files</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-files-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-azure-files</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-azure-files` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (103) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (16) | [Message Body](#_generated_body)

## Example

The first route reads the files of a folder, and the second one writes a file:

**Java**

```java
from("azure-files:myaccount/office/orders?credentialType=AZURE_IDENTITY"
        + "&move=done&moveFailed=error&delay=60000")
    .log("${header.CamelFileName} has ${header.CamelFileLength} bytes")
    .to("file:inbox");

from("direct:report")
    .setHeader("CamelFileName", simple("report-${date:now:yyyy-MM-dd}.txt"))
    .to("azure-files:myaccount/office/reports?credentialType=AZURE_IDENTITY"
        + "&tempPrefix=.up-");
```

**XML**

```xml
<routes>
  <route>
    <from uri="azure-files:myaccount/office/orders?credentialType=AZURE_IDENTITY&amp;move=done&amp;moveFailed=error&amp;delay=60000"/>
    <log message="${header.CamelFileName} has ${header.CamelFileLength} bytes"/>
    <to uri="file:inbox"/>
  </route>
  <route>
    <from uri="direct:report"/>
    <setHeader name="CamelFileName">
      <simple>report-${date:now:yyyy-MM-dd}.txt</simple>
    </setHeader>
    <to uri="azure-files:myaccount/office/reports?credentialType=AZURE_IDENTITY&amp;tempPrefix=.up-"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-files:myaccount/office/orders
      parameters:
        credentialType: AZURE_IDENTITY
        move: done
        moveFailed: error
        delay: 60000
      steps:
        - log:
            message: "${header.CamelFileName} has ${header.CamelFileLength} bytes"
        - to:
            uri: file:inbox
- route:
    from:
      uri: direct:report
      steps:
        - setHeader:
            name: CamelFileName
            expression:
              simple:
                expression: "report-${date:now:yyyy-MM-dd}.txt"
        - to:
            uri: azure-files:myaccount/office/reports
            parameters:
              credentialType: AZURE_IDENTITY
              tempPrefix: .up-
```

After the colon, you have the name of your storage account, of the file share, and of a folder in it. The share must exist. Camel creates folders that are missing, also to read from them.

With `credentialType=AZURE_IDENTITY`, Camel logs in the same way as the Azure command line. Write it into each endpoint, as you cannot set it once for all. See [Login](#_login) for the role that you need.

This component works like the [File](file-component.md) component. It has the same headers, and most of the same options. What is different is on this page.

## Read Files

Unlike the File component, this one leaves a file where it is when your route is done. So tell Camel what to do with it, or it reads the same file again at each poll, by default twice a second:

  
| Option | When your route is done | When your route fails |
| --- | --- | --- |
| None | It stays, and is read again | It stays, and is read again |
| `move=done` | It moves to the folder `done`, below the folder that you read | It stays, and is read again |
| `delete=true` | It is deleted | It stays, and is read again |
| `noop=true` | It stays. Camel remembers it, until your application stops | It stays, and is read again |

With `moveFailed=error`, a file moves to the folder `error` when your route fails.

**For large files**, choose what the body is:

  
| Option | Body | So |
| --- | --- | --- |
| None | `byte[]` | The whole file is in memory |
| `streamDownload=true` | A stream | Camel reads the file while your route works |
| `localWorkDirectory=/tmp/orders` | `java.io.File` | Camel downloads the file to this folder first, and deletes this copy at the end |

**When another program is still writing the file**, set `readLock=changed`. Camel then waits until the file no longer changes. It only looks at the time of the last change, which Azure does not always give to the second, so keep the time between two checks at 5 seconds or more, with `readLockCheckInterval=5000`. The only other read lock is `rename`. Or let the other program write a second, empty file at the end, and use [`doneFileName`](others/file-locks.md#_done_files).

**To read only some files**, use `antInclude=*.csv`, or [another filter](others/file-reading.md#_only_some_files). With `recursive=true`, Camel also reads the folders below. It leaves out files and folders whose name starts with a dot.

**To read one file by its name**, set `fileName=orders.csv`. Camel still lists the folder first, so your login must be allowed to do that.

## Write Files

The name of the file is in the header `CamelFileName`, or in the option `fileName`. It can have folders. With `tempPrefix`, the file has another name while it is written, so nobody reads half of it.

By default, a file with the same name is replaced. [Other ways](others/file-writing.md#_when_the_file_exists_already) are `fileExist=Fail`, `Ignore` and `TryRename`. You cannot add to a file, or rename the old one: with `fileExist=Append` or `Move`, the route does not start.

> **Warning**
> Azure must know the length of a file before the first byte. Camel knows it for text, bytes and files. For a stream, it takes the length from the header `CamelFileLength`. When your route has changed the body, this header is wrong, and **the file is damaged**. So turn the body into bytes first, with `convertBodyTo` and the type `byte[]`.

## Good to Know

-   **Folders** are separated by `/`, on all systems. A name that starts with `/` begins at the file share. You cannot move a file to another share.
    
-   **Only one instance** of your application should read a folder. The read locks for several instances, such as `readLock=idempotent`, do not work here.
    
-   **When Azure does not answer**, `connectTimeout` is the time for a connection, and `timeout` the one for reading, both in milliseconds. Writing a file has no time limit.
    
-   **When Camel cannot log in**, a route that reads starts anyway. It logs a `WARN`, and tries again at each poll. A route that writes starts too, and fails when it writes a file.
    
-   **To see each step**, set the log level of `org.apache.camel.component.file.azure` to `TRACE`.
    
-   **For a proxy**, see [the page of the Azure library](https://learn.microsoft.com/azure/developer/java/sdk/proxying).
    

## Login

`credentialType=AZURE_IDENTITY` works on your own machine after `az login`, and in Azure with the managed identity of the place where it runs. Your user or the identity needs the role _Storage File Data Privileged Contributor_, or _Storage File Data Privileged Reader_ when you only read. The roles with almost the same name, but without _Privileged_, are not enough. To read with `move` or `delete`, you need the first one.

Without this option, Camel wants the key of the storage account, in the option `sharedKey`, such as `sharedKey=RAW({{env:STORAGE_KEY}})`.

With a SAS token, set `credentialType=AZURE_SAS`, and add the token to the endpoint as you got it from the portal:

```text
azure-files:myaccount/office?credentialType=AZURE_SAS&sv=2022-11-02&ss=f&srt=sco&sp=rwdlc&se=2027-06-18T22:29:13Z&spr=https&sig=MPsMh8zci0v3To7IT9SK
```

See [Login](azure-summary.md#_login) on the Azure page for the details.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Azure Files endpoint is configured using URI syntax:

```
azure-files:account/share
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **account** (common) | **Required** The name of the storage account, for example myaccount, or the host name of its file service, for example myaccount.file.core.windows.net. With a name alone, the component connects to that name with the .file.core.windows.net suffix, always over HTTPS. |  | String |
| **share** (common) | **Required** The name of the file share in the storage account. A path after the share name in the endpoint URI is the directory, from the share root, that the consumer polls and that the producer writes to. Without it, the share root is used. |  | String |
| **port** (common) | The port of the remote server. When not set, the default port of the protocol is used. |  | int |
| **directoryName** (common) | The starting directory. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **credentialType** (common) | 
How the component authenticates: SHARED\_ACCOUNT\_KEY with the sharedKey option, AZURE\_SAS with the SAS token options (sv, sig, se and the others), or AZURE\_IDENTITY with the DefaultAzureCredential of the Azure Identity library and the backup intent, which needs the Storage File Data Privileged Reader or Contributor role. The connection fails when sharedKey, or sv and sig, are not set for the chosen type.

Enum values:

-   SHARED\_ACCOUNT\_KEY
    
-   AZURE\_IDENTITY
    
-   AZURE\_SAS
    





 | SHARED\_ACCOUNT\_KEY | CredentialType |
| **disconnect** (common) | Whether to disconnect from the remote server right after use: the consumer disconnects after each poll, and the producer after each message it writes. This only closes the current connection: to stop a consumer, stop the consumer or the route instead. | false | boolean |
| **doneFileName** (common) | The name of the done file, an empty file that marks a file as complete. Producer: after the file is written, the done file is written in the same directory. Consumer: a file is only consumed when its done file exists in the same directory, and the done file is deleted once the file is consumed (unless noop=true). The name is either a fixed name, or uses the placeholders $\\{file:name} and $\\{file:name.noext}, which are the only ones supported; the consumer supports the fixed part of the name either as a prefix or as a suffix, not both. |  | String |
| **fileName** (common) | The file name, as an expression such as the File Language. Consumer: only the file with exactly this name is consumed, as the name is not a pattern (use antInclude or include to consume the files that match a pattern); for example consume the file of today with mydata-$\\{date:now:yyyyMMdd}.txt. Producer: the name of the file to write; when set, it is used instead of the CamelFileName header, unless that header holds an org.apache.camel.Expression (a String header is used as it is, not evaluated). A String value of this option is evaluated with the File Language, and an Expression object as it is. The producer also supports the CamelOverruleFileName header, which takes precedence over the CamelFileName header and is used only once, so CamelFileName does not have to be stored and restored around the producer. |  | String |
| **jailStartingDirectory** (common) | Used for jailing (restricting) writing files to the starting directory (and sub) only. This is enabled by default to not allow Camel to write files to outside directories (to be more secured out of the box). You can turn this off to allow writing files to directories outside the starting directory, such as parent or root folders. For consumers that use a localWorkDirectory, this also restricts the downloaded files to stay within the configured localWorkDirectory. | true | boolean |
| **sharedKey** (common) | The access key of the storage account, for credentialType=SHARED\_ACCOUNT\_KEY. The component signs the requests with this key and the name of the account, which is the account option, or the part of the host name before the first dot. A + in the key can stay unencoded in the endpoint URI. |  | String |
| **delete** (consumer) | If true, the file is deleted after it is processed successfully. Cannot be combined with move. | false | boolean |
| **moveFailed** (consumer) | Sets the move failure expression based on Simple language. For example, to move files into a .error subdirectory use: .error. Note: When moving the files to the fail location Camel will handle the error and will not pick up the file again. |  | String |
| **noop** (consumer) | If true, the consumer leaves the file in place: it does not move or delete the file after it is processed (preMove and moveFailed still apply, and delete=true takes precedence over noop). Good for read-only data or ETL. noop=true also turns on idempotent (unless idempotent is set), so the same files are not consumed over and over again. | false | boolean |
| **preMove** (consumer) | Expression (such as File Language) used to dynamically set the filename when moving it before processing. For example to move in-progress files into the order directory set this value to order. |  | String |
| **preSort** (consumer) | 

When pre-sort is enabled then the consumer will sort the file and directory names during polling, that was retrieved from the file system. You may want to do this in case you need to operate on the files in a sorted order. The pre-sort is executed before the consumer starts to filter, and accept files to process by Camel. This option is default=false meaning disabled. The following values are supported: name (sort by file name), modified (sort by last-modified timestamp), size (sort by file size). To sort in descending (reverse) order, prefix the value with a minus sign (e.g., -modified to sort newest first). The value true is an alias for name (backward compatible).

Enum values:

-   true
    
-   false
    
-   name
    
-   \-name
    
-   modified
    
-   \-modified
    
-   size
    
-   \-size
    





 |  | String |
| **recursive** (consumer) | Whether to also consume the files in all the subdirectories of the starting directory (see minDepth and maxDepth). | false | boolean |
| **resumeDownload** (consumer) | Whether the consumer resumes a download that failed, instead of downloading the whole file again. It needs localWorkDirectory: the consumer keeps the partial .inprogress file of a failed download there and fetches only the rest of the file in the next attempt. The route fails to start if localWorkDirectory is not set. | false | boolean |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **streamDownload** (consumer) | How the consumer downloads a file when no localWorkDirectory is set. When true, the message body is the stream of the remote file, which the route reads as the file is downloaded. When false, the whole file is loaded into memory before it is sent to the route. For ftp and ftps, stepwise must then be set to false, as both cannot be enabled at the same time. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **download** (consumer (advanced)) | Whether the consumer downloads the file. When false, the message body is null, but the consumer still creates an exchange with the details of the file, such as its name and size, in the headers. | true | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **inProgressRepository** (consumer (advanced)) | A custom org.apache.camel.spi.IdempotentRepository that keeps track of the files being consumed, so that a later poll does not pick up a file that is still in progress. By default, a memory based repository (of up to 50000 entries) is used. |  | IdempotentRepository |
| **localWorkDirectory** (consumer (advanced)) | A local directory to download the remote files into, so their content is stored in local files instead of in memory. Useful to save memory when consuming very big files. Not used by the file component. |  | String |
| **onCompletionExceptionHandler** (consumer (advanced)) | A custom org.apache.camel.spi.ExceptionHandler that handles the exceptions thrown when the consumer completes a file, by a commit or a rollback (such as moving or deleting the file). By default, the exceptions are logged at WARN level and ignored. |  | ExceptionHandler |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **processStrategy** (consumer (advanced)) | A pluggable org.apache.camel.component.file.GenericFileProcessStrategy allowing you to implement your own readLock option or similar. Can also be used when special conditions must be met before a file can be consumed, such as a special ready file exists. If this option is set then the readLock option does not apply. |  | GenericFileProcessStrategy |
| **throwExceptionOnConnectFailed** (consumer (advanced)) | Whether the consumer throws an exception when it cannot connect or log in to the server, or cannot create the starting directory. By default, the consumer logs a WARN and skips the poll. When enabled, the exception goes to the rollback method of the poll strategy (the pollStrategy option), which can handle it. | false | boolean |
| **checksumFileAlgorithm** (producer) | 

The algorithm of a checksum to calculate from the content of the written file. The checksum is set in the CamelFileChecksum header (and written to a checksum file, see checksumWriteFile). The name is passed to java.security.MessageDigest, which accepts names such as MD5, SHA-1, SHA-256 or SHA3-256.

Enum values:

-   MD2
    
-   MD5
    
-   SHA\_1
    
-   SHA\_224
    
-   SHA\_256
    
-   SHA\_384
    
-   SHA\_512
    
-   SHA\_512\_224
    
-   SHA\_512\_256
    
-   SHA3\_224
    
-   SHA3\_256
    
-   SHA3\_384
    
-   SHA3\_512
    





 |  | String |
| **checksumWriteFile** (producer) | Whether to also write the checksum to a file, when checksumFileAlgorithm is set. The checksum file is written in the same directory as the file, with the algorithm as extension (for example hello.txt.MD5 with checksumFileAlgorithm=MD5). | true | boolean |
| **fileExist** (producer) | 

What to do when a file with the same name already exists: - Override - replaces the existing file (the default). - Append - adds the content to the existing file. - Fail - fails with a GenericFileOperationFailedException. - Ignore - keeps the existing file and writes nothing, without failing. - Move - moves the existing file to the name given by the moveExisting option (which must be set) before writing the file. The eagerDeleteTargetFile option controls what happens when a file already exists at that name. - TryRename - only used with tempFileName or tempPrefix: renames the temporary file to the real name without checking whether a file exists, which can be faster on some file systems and FTP servers.

Enum values:

-   Override
    
-   Append
    
-   Fail
    
-   Ignore
    
-   Move
    
-   TryRename
    





 | Override | GenericFileExist |
| **flatten** (producer) | Whether to strip the leading paths from the file name, so only the name of the file is left. The consumer then sets the CamelFileName header to the name only, and the producer strips the paths from the name it writes (from the fileName option or the CamelFileName header). For example, files consumed recursively from subdirectories are then all written in a single directory. | false | boolean |
| **tempFileName** (producer) | The same as tempPrefix option but offering a more fine grained control on the naming of the temporary filename as it uses the File Language. The location for tempFilename is relative to the final file location in the option 'fileName', not the target directory in the base uri. For example if option fileName includes a directory prefix: dir/finalFilename then tempFileName is relative to that subdirectory dir. |  | String |
| **tempPrefix** (producer) | This option is used to write the file using a temporary name and then, after the write is complete, rename it to the real name. Can be used to identify files being written and also avoid consumers (not using exclusive read locks) reading in progress files. Is often used by FTP when uploading big files. |  | String |
| **allowNullBody** (producer (advanced)) | Whether a message with a null body can be written. If true, an empty file is written: an existing file is truncated with fileExist=Override, and left unchanged with fileExist=Append. If false, a null body fails with a GenericFileOperationFailedException. | false | boolean |
| **disconnectOnBatchComplete** (producer (advanced)) | Whether the producer disconnects from the remote server after the last message of a batch, which is a message whose exchange property CamelBatchComplete is true, such as the last file of a poll of a file consumer. This only closes the current connection. | false | boolean |
| **eagerDeleteTargetFile** (producer (advanced)) | Whether to delete an existing target file before the temporary file is written, when fileExist=Override is used with tempFileName or tempPrefix. Set it to false to keep the existing target file while the temporary file is written, for example when writing big files: the target file is then deleted just before the temporary file is renamed to it. With fileExist=Move, it also controls what happens when a file already exists at the name given by moveExisting: true deletes that file before the move, false fails the move with an exception. | true | boolean |
| **keepLastModified** (producer (advanced)) | Whether to set the last modified timestamp of the written file to the value of the CamelFileLastModified header (a java.util.Date or a long), for example to keep the timestamp of the source file. Nothing is set when the header is missing. Only used by the file component. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **moveExistingFileStrategy** (producer (advanced)) | A custom FileMoveExistingStrategy that moves the existing file when fileExist=Move is used. By default, the component uses its own implementation, which moves the file to the name computed by moveExisting. |  | FileMoveExistingStrategy |
| **autoCreate** (advanced) | Automatically create missing directories in the file’s pathname. For the file consumer, that means creating the starting directory. For the file producer, it means the directory the files should be written to. | true | boolean |
| **browseLimit** (advanced) | Maximum number of messages to keep in memory available for browsing. Use 0 for unlimited. | 100 | int |
| **connectTimeout** (advanced) | The timeout in milliseconds for establishing the connection to the server. For sftp, mina-sftp and scp, it also applies to the SSH handshake and the login. 0 means no timeout. | 10000 | int |
| **maximumReconnectAttempts** (advanced) | The maximum number of attempts to connect again to the remote server, reconnectDelay apart, after the first attempt failed, each time a connection is needed. So 3 means up to 4 attempts, and 0 or less means a single attempt. A login that the server rejects is not retried. Used by the ftp, ftps, sftp and mina-sftp components; the azure-files component ignores it. | 3 | int |
| **reconnectDelay** (advanced) | The delay in milliseconds between two attempts to connect to the remote server. | 1000 | long |
| **timeout** (advanced) | The data timeout in milliseconds. For ftp and ftps, it is the read timeout of the data connection (the data timeout of the Apache Commons Net FTPClient), and 0 means no timeout. For scp, it is the timeout of the JSch session. The sftp and mina-sftp components do not use it. | 30000 | int |
| **antExclude** (filter) | Excludes the files whose path, relative to the starting directory, matches one of these Ant style patterns, such as **\*/**.bak. Separate several patterns with a comma. Takes precedence over antInclude. |  | String |
| **antFilterCaseSensitive** (filter) | Whether the antInclude and antExclude patterns are matched case sensitive. | true | boolean |
| **antInclude** (filter) | Includes only the files whose path, relative to the starting directory, matches one of these Ant style patterns, such as **\*/**.txt. Separate several patterns with a comma. |  | String |
| **eagerMaxMessagesPerPoll** (filter) | Allows for controlling whether the limit from maxMessagesPerPoll is eager or not. If eager then the limit is during the scanning of files, and the file, sftp, mina-sftp and smb consumers stop reading the directory once the limit is hit, unless preSort or doneFileName is used, as they need the whole directory. Where as false would scan all files, and then perform sorting. Setting this option to false allows for sorting all files first, and then limit the poll. Mind that this requires a higher memory usage as all file details are in memory to perform the sorting. | true | boolean |
| **exclude** (filter) | Excludes the files whose name matches this regular expression (matched ignoring the case). Takes precedence over include. It is a regular expression, not a wildcard: use antExclude for wildcards, or excludeExt to exclude files by extension. When the expression has characters such as the plus sign, set it with RAW() in an endpoint URI. |  | String |
| **excludeExt** (filter) | Excludes the files with one of these extensions (ignoring the case), separated by comma, for example excludeExt=bak,dat. A file matches when its name ends with a dot and the extension, so both excludeExt=gz and excludeExt=tar.gz match mydata.tar.gz. For more flexibility use the include and exclude options. |  | String |
| **filter** (filter) | Pluggable filter as a org.apache.camel.component.file.GenericFileFilter class. Will skip files if filter returns false in its accept() method. |  | GenericFileFilter |
| **filterDirectory** (filter) | A File Language predicate that filters the subdirectories to scan with recursive=true: only the directories for which it is true are scanned. For example, to scan only the directory of today: $\\{file:onlyname} == $\\{date:now:yyyyMMdd}. |  | String |
| **filterFile** (filter) | A File Language predicate that filters the files: only the files for which it is true are consumed. For example, to filter on the file extension: $\\{file:ext} == 'txt'. |  | String |
| **idempotent** (filter) | Option to use the Idempotent Consumer EIP pattern to let Camel skip already processed files. Will by default use a memory based LRUCache that holds 1000 entries. If noop=true then idempotent will be enabled as well to avoid consuming the same files over and over again. Setting only idempotentRepository or idempotentKey does not turn it on. | false | Boolean |
| **idempotentEager** (filter) | Sets whether to eagerly add the filename to the idempotent repository or wait until the exchange is complete. Does not apply with an idempotent read lock (readLock=idempotent, idempotent-changed or idempotent-rename), which adds the filename when it acquires the lock. | true | Boolean |
| **idempotentKey** (filter) | To use a custom idempotent key. By default the absolute path of the file is used. You can use the File Language, for example to use the file name and file size, you can do: idempotentKey=$\\{file:name}-$\\{file:size}. It is used only with idempotent=true (noop=true turns it on), or by an idempotent read lock (readLock=idempotent, idempotent-changed or idempotent-rename) of the file component. |  | String |
| **idempotentRepository** (filter) | A pluggable repository org.apache.camel.spi.IdempotentRepository which by default use MemoryIdempotentRepository if none is specified and idempotent is true. It is used only with idempotent=true (noop=true turns it on), or by an idempotent read lock (readLock=idempotent, idempotent-changed or idempotent-rename) of the file component. Set without them, it does not skip any file. |  | IdempotentRepository |
| **include** (filter) | Includes only the files whose name matches this regular expression (matched ignoring the case). It is a regular expression, not a wildcard: use antInclude for wildcards, or includeExt to include files by extension. When the expression has characters such as the plus sign, set it with RAW() in an endpoint URI. |  | String |
| **includeExt** (filter) | Includes only the files with one of these extensions (ignoring the case), separated by comma, for example includeExt=txt,xml. A file matches when its name ends with a dot and the extension, so both includeExt=gz and includeExt=tar.gz match mydata.tar.gz. For more flexibility use the include and exclude options. |  | String |
| **maxDepth** (filter) | The maximum depth to traverse when recursively processing a directory. maxDepth=1 means only the starting directory. | 2147483647 | int |
| **maxMessagesPerPoll** (filter) | The maximum number of files to consume in one poll. 0 or negative (the default) means no limit. Can be used, for example, to avoid picking up thousands of files at once when the server starts. With eagerMaxMessagesPerPoll=true (the default) the limit applies while the files are scanned, before any sorting: with 100000 files and maxMessagesPerPoll=500, the first 500 files found are taken and then sorted. Set eagerMaxMessagesPerPoll=false to scan and sort all the files first, and then take the limit. |  | int |
| **minDepth** (filter) | The minimum depth to start processing when recursively processing a directory. Using minDepth=1 means the base directory. Using minDepth=2 means the first sub directory. |  | int |
| **move** (filter) | Expression (such as Simple Language) used to dynamically set the filename when moving it after processing. To move files into a .done subdirectory just enter .done. |  | String |
| **exclusiveReadLockStrategy** (lock) | A custom org.apache.camel.component.file.GenericFileExclusiveReadLockStrategy to use as the read lock. When set, the readLock option is not used. |  | GenericFileExclusiveReadLockStrategy |
| **readLock** (lock) | 

The read lock strategy, so that the consumer only picks up a file that is not being written (in progress). The consumer waits for the read lock up to readLockTimeout. The strategies are: - none - no read lock is used. - changed - uses the length and the modification timestamp of the file to detect whether it is still being written, so files cannot be consumed as fast as with the others. The option readLockCheckInterval sets the time between two checks. - rename - tries to rename the file, to test whether the consumer can get an exclusive read lock. The other read locks of the file component (markerFile, fileLock and the idempotent read locks) are not supported, and fail when the consumer is created.

Enum values:

-   none
    
-   rename
    
-   changed
    





 | none | String |
| **readLockCheckInterval** (lock) | The interval in millis between the attempts to acquire the read lock, for the changed and rename read locks. For example, set a higher interval with readLock=changed to cater for slow writes. readLockTimeout must be higher than readLockCheckInterval; as a rule of thumb, make the timeout at least 2 or 3 times the interval, so the read lock has enough time to be acquired before the timeout. The azure-files component also uses it as the upper limit of the timeout of its requests for the metadata of a file, when it is lower than timeout. | 5000 | long |
| **readLockLoggingLevel** (lock) | 

The logging level of the message logged when a read lock cannot be acquired, for example OFF for no logging. Used by the read locks changed, fileLock, idempotent, idempotent-changed, idempotent-rename and rename.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | DEBUG | LoggingLevel |
| **readLockMinAge** (lock) | The minimum age in millis a file must have before the changed read lock (readLock=changed or idempotent-changed) acquires it, for example readLockMinAge=300s for 5 minutes. When set, the read lock acquires a file as soon as it is older than this, without waiting for its length and timestamp to stay the same, which can make it faster. | 0 | long |
| **readLockMinLength** (lock) | The minimum length in bytes a file must have before the changed read lock (readLock=changed or idempotent-changed) acquires it. The default 1 means an empty file is not consumed; set 0 to consume empty files. | 1 | long |
| **readLockTimeout** (lock) | The timeout in millis to acquire the read lock, for the changed and rename read locks. When the lock is not granted within the timeout, the file is skipped and tried again on the next poll. 0 or lower waits forever. readLockTimeout must be higher than readLockCheckInterval; as a rule of thumb, make the timeout at least 2 or 3 times the interval, so the read lock has enough time to be acquired before the timeout. | 20000 | long |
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
| **sdd** (security) | The signed directory depth (sdd) of a service SAS token for credentialType=AZURE\_SAS. The component adds it to the token as given. |  | String |
| **se** (security) | The signed expiry (se) of the SAS token for credentialType=AZURE\_SAS: the UTC time in ISO 8601 format after which the token is no longer valid, for example 2023-06-18T22:29:13Z. |  | String |
| **si** (security) | The signed identifier (si) of a service SAS token for credentialType=AZURE\_SAS: the name of a stored access policy on the share, which can hold the permissions and validity times of the token. |  | String |
| **sig** (security) | The signature (sig) of the SAS token for credentialType=AZURE\_SAS, Base64 encoded. It can be given URL-encoded, as it appears in the SAS token. |  | String |
| **sip** (security) | The signed IP (sip) of the SAS token for credentialType=AZURE\_SAS: the IP address or range of IP addresses that requests with the token must come from, for example 168.1.5.65 or 168.1.5.60-168.1.5.70. |  | String |
| **sp** (security) | The signed permissions (sp) of the SAS token for credentialType=AZURE\_SAS, for example rwdlc for read, write, delete, list and create. |  | String |
| **spr** (security) | The signed protocol (spr) of the SAS token for credentialType=AZURE\_SAS: https, or https,http. The component always connects with HTTPS. |  | String |
| **sr** (security) | The signed resource (sr) of a service SAS token for credentialType=AZURE\_SAS: s for a share or f for a file. Not used in an account SAS token. |  | String |
| **srt** (security) | The signed resource types (srt) of an account SAS token for credentialType=AZURE\_SAS: s for service, c for container (share or directory) and o for object (file), for example sco. Not used in a service SAS token. |  | String |
| **ss** (security) | The signed services (ss) of an account SAS token for credentialType=AZURE\_SAS, for example f. The value must include f, the file service. Not used in a service SAS token. |  | String |
| **st** (security) | The signed start (st) of the SAS token for credentialType=AZURE\_SAS: the UTC time in ISO 8601 format from which the token is valid. If the token has no start time, it is valid from the time that the file service receives the request. |  | String |
| **sv** (security) | The signed version (sv) of the SAS token for credentialType=AZURE\_SAS: the storage service version that signs it, for example 2022-11-02. Azure requires it in every SAS token. |  | String |
| **shuffle** (sort) | To shuffle the list of files (sort in random order). | false | boolean |
| **sortBy** (sort) | Sorts the files with File Language expressions, such as sortBy=file:name. Separate several groups with a semicolon to sort by the next group when the previous one is equal, such as sortBy=file:modified;file:name. Prefix a group with reverse: to sort it in reverse order, and with ignoreCase: to compare text ignoring the case (reverse: comes first when both are used). |  | String |
| **sorter** (sort) | Pluggable sorter as a java.util.Comparator class that compares org.apache.camel.component.file.GenericFile objects. |  | Comparator |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.azure-files.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The Azure Files component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelFileLength** (consumer) Constant: [`FILE_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_LENGTH) | The size of the file in bytes, which the consumer sets. The producer uses it as the size of the file it creates when the body is a stream of unknown length. |  | long |
| **CamelFileLastModified** (consumer) Constant: [`FILE_LAST_MODIFIED`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_LAST_MODIFIED) | The time that the file was last modified, in milliseconds since the epoch, as the file service lists it. |  | long |
| **CamelFileNameOnly** (consumer) Constant: [`FILE_NAME_ONLY`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_NAME_ONLY) | Only the file name (the name with no leading paths). |  | String |
| **CamelFileName** (common) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_NAME) | The name of the file, relative to the directory of the endpoint. The consumer sets it for the consumed file. The producer writes the file under this name, a String or an Expression, unless the fileName option is set; with neither, it uses the message ID. |  | String |
| **CamelFileNameConsumed** (consumer) Constant: [`FILE_NAME_CONSUMED`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_NAME_CONSUMED) | The name of the consumed file, relative to the directory of the endpoint. Unlike CamelFileName, it keeps this value when the route changes CamelFileName. |  | String |
| **CamelFileAbsolute** (consumer) Constant: [`FILE_ABSOLUTE`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_ABSOLUTE) | Whether the path of the consumed file in CamelFileAbsolutePath is absolute, that is, starts with / at the share root. |  | Boolean |
| **CamelFileAbsolutePath** (consumer) Constant: [`FILE_ABSOLUTE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_ABSOLUTE_PATH) | The path of the consumed file from the share root, without the share name, for example /inbox/order.xml. |  | String |
| **CamelFilePath** (consumer) Constant: [`FILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_PATH) | The path of the consumed file from the share root, the same value as CamelFileAbsolutePath. |  | String |
| **CamelFileRelativePath** (consumer) Constant: [`FILE_RELATIVE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_RELATIVE_PATH) | The path of the consumed file relative to the directory of the endpoint, for example 2026/order.xml for a file in a subdirectory with recursive=true. |  | String |
| **CamelFileParent** (common) Constant: [`FILE_PARENT`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_PARENT) | The path of the directory that holds the consumed file, from the share root, for example /inbox. |  | String |
| **CamelFileNameProduced** (producer) Constant: [`FILE_NAME_PRODUCED`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_NAME_PRODUCED) | The path of the file that the producer wrote, from the share root, for example /outbox/order.xml. |  | String |
| **CamelOverruleFileName** (producer) Constant: [`OVERRULE_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#OVERRULE_FILE_NAME) | A file name, a String or an Expression, that the producer uses instead of CamelFileName for one write only: the producer removes this header after the write. The fileName option, if set, still takes precedence. |  | Object |
| **CamelRemoteFileInputStream** (common) Constant: [`REMOTE_FILE_INPUT_STREAM`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#REMOTE_FILE_INPUT_STREAM) | The input stream of the content of the consumed file, with streamDownload=true. The consumer closes it when the exchange is done. |  | InputStream |
| **CamelFileLocalWorkPath** (common) Constant: [`FILE_LOCAL_WORK_PATH`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_LOCAL_WORK_PATH) | The path of the local file in localWorkDirectory that holds the downloaded content of the consumed file. The consumer deletes this file when the exchange is done. |  | String |
| **CamelFileHost** (common) Constant: [`FILE_HOST`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#FILE_HOST) | The host name of the file service of the storage account, for example myaccount.file.core.windows.net. The consumer sets it. |  | String |
| **CamelAzureFilesShareName** (consumer) Constant: [`SHARE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-files/latest/org/apache/camel/component/file/azure/FilesConstants.html#SHARE_NAME) | The name of the share the file was consumed from. |  | String |

## Message Body

The message body at each side of the Azure Files component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `file` | The file as read: a RemoteFile with its content loaded as bytes, which converts to text, bytes or a stream; a stream with streamDownload; with preMove its content, a byte array.
-   With `streamDownload=true`: `stream`
    
-   With `download=false`: `null`
    

Not known when `preMove` is set.

 |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 

What converts to an InputStream or a byte array: text, bytes, a stream or a file. A Map or a List fails: marshal it first.

-   With `allowNullBody=true`: `null`, `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `unchanged` | 

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).