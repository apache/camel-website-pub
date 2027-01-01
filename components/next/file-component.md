# File

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read the files of a folder, and write messages to files.

-   **Category**: File, Core
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 1.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/file.md), [Quarkus](../../camel-quarkus/next/reference/extensions/file.md) (JVM and native)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-file</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-file-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-file</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-file` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (103) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (18) | [Message Body](#_generated_body)

## Example

**Java**

```java
from("file:inbox")
    .log("${header.CamelFileName}: ${body}")
    .to("file:outbox");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <log message="${header.CamelFileName}: ${body}"/>
  <to uri="file:outbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - log:
            message: "${header.CamelFileName}: ${body}"
        - to:
            uri: file:outbox
```

Camel looks into the folder `inbox` every half second. For each file, it runs the route, and then moves the file away:

 
| Before | After |
| --- | --- |
| `inbox/order.txt` | `inbox/.camel/order.txt` |
|  | `outbox/order.txt` |

## The Folder

The address is always a **folder**, and never a file: `file:inbox`, or `file:/data/inbox` with the complete path. For one file, add its name: `file:inbox?fileName=order.txt`.

-   **Relative folders** start at the folder in which the application was started, and not at your project. When it is started from another place, such as by an IDE or in a container, Camel makes a new and empty folder there, and the route reads nothing, without an error. So use a complete path, or a placeholder such as `file:{{inbox.dir}}`.
    
-   **The folder is fixed.** It cannot have an expression such as `${header.customer}`. For writing, put the changing part in the [file name](others/file-writing.md), or use [To D](eips/toD-eip.md). For reading, use [Poll Enrich](others/file-reading.md#_reading_a_file_in_the_middle_of_a_route).
    
-   **It is not for the classpath.** `file:classpath:data` is a folder with this strange name. To read a resource, use [Language](language-component.md), such as `language:constant:resource:classpath:data/order.json`.
    
-   **Camel stays in the folder.** A file name such as `../secret.txt` fails, also when it comes from a header. To write somewhere else, use that folder as the address. Only when you are sure of all names, turn this off with `jailStartingDirectory=false`.
    

An address without a folder, such as `file://?autoCreate=false`, writes relative names to the folder in which the application was started.

## The Life of a File

![The life of a file: Camel looks into the folder every half second, gets a lock if readLock is set, moves the file if preMove is set, and runs your route. When the route works, the file is moved to .camel. When it fails, the file stays, and the next look takes it again, unless moveFailed is set](_images/file-life.svg)

 
| Option | What happens to the file |
| --- | --- |
| No option | It is moved to the folder `.camel` when the route worked |
| `delete=true` | It is deleted when the route worked |
| `move=.done` | It is moved to this folder when the route worked |
| `noop=true` | It stays. Camel remembers its name in memory, and does not read it again until the application starts again |
| `moveFailed=.error` | It is moved to this folder when the route **failed** |
> **Warning**
> Without `moveFailed`, a file that fails stays in the folder, and Camel reads it again at once, and again. So set `moveFailed`.

See [Reading Files](others/file-reading.md) for more.

> **Warning**
> When another application writes the files, Camel can read one that is not complete yet. See [Files from Other Applications](others/file-locks.md).

## What the Route Gets

The body is the file. Its content is not read yet: Camel does this when a step needs it, such as a `log` with `${body}` or an `unmarshal`. So a route from one folder to another, or to SFTP, does not load a large file into memory. For your own steps, `convertBodyTo` with `InputStream` reads it as a stream, and `String` or `byte[]` loads all of it.

> **Warning**
> To look for a text in the file, write `${bodyAs(String)} contains 'item'`, or use `convertBodyTo` first. `${body} contains 'item'` is false, as the body is the file and not its text.

The headers say more about the file, here for `inbox/2027/order.txt`:

 
| Header | Value |
| --- | --- |
| `CamelFileName` | `2027/order.txt`, the name from the folder of the address on |
| `CamelFileNameOnly` | `order.txt` |
| `CamelFileParent` | `inbox/2027` |
| `CamelFileAbsolutePath` | `/data/inbox/2027/order.txt` |
| `CamelFileLength` | The size in bytes |
| `CamelFileLastModified` | The time of the last change, in milliseconds |

All of them are in [Message Headers](#_message_headers).

Camel takes all files of one look as a batch. Exchange properties say which one it is:

 
| Property | Value |
| --- | --- |
| `CamelBatchSize` | The number of files in the batch |
| `CamelBatchIndex` | The number of this file. The first one is `0` |
| `CamelBatchComplete` | `true` for the last one. An [Aggregate](eips/aggregate-eip.md) can use this, with `completionFromBatchConsumer`, to put all files together |

## Write a File

**Java**

```java
from("direct:report")
    .to("file:reports?fileName=report-${date:now:yyyyMMdd}.txt");
```

**XML**

```xml
<route>
  <from uri="direct:report"/>
  <to uri="file:reports?fileName=report-${date:now:yyyyMMdd}.txt"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:report
      steps:
        - to:
            uri: file:reports
            parameters:
              fileName: "report-${date:now:yyyyMMdd}.txt"
```

Without `fileName`, the name comes from the header `CamelFileName`. Without this one too, the name is the id of the message, such as `ID-MACHINENAME-2443-1211718892437-1-0`.

> **Warning**
> A file with the same name is replaced. To add to it, to keep it or to fail, use the option `fileExist`, see [Writing Files](others/file-writing.md).

## More About Files

 
| Page | What is on it |
| --- | --- |
| [Reading Files](others/file-reading.md) | What happens to a file after the route, and when it fails. Only some files. The order. Subfolders. Each file only once. A file in the middle of a route. Errors, and links to other folders |
| [Files from Other Applications](others/file-locks.md) | Do not read a file that is not complete: read locks and done files. The same folder for several instances of your application |
| [Writing Files](others/file-writing.md) | Names and subfolders, files that exist already, temporary names, done files and checksums |
| [Charsets](others/file-charset.md) | Text in another encoding than UTF-8 |
| [File Language](languages/file-language.md) | All that a name can have, such as `${file:name.noext}` and `${date:now:yyyyMMdd}` |

When something does not work, set the log level of `org.apache.camel.component.file` to `DEBUG` or `TRACE`. Then the log says why a file is skipped.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The File endpoint is configured using URI syntax:

```
file:directoryName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **directoryName** (common) | **Required** The starting directory: the consumer reads the files in it, and the producer writes the files in it (or in a subdirectory, when the file name has a path). A relative path is relative to the working directory of the JVM. The directory is fixed when the endpoint is created and cannot contain $\\{ } expressions: use the fileName option for a dynamic file name. |  | File |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **charset** (common) | The charset (encoding) of the file content, such as UTF-8. The consumer uses it when the file content is read as text, and the producer writes text with this charset. When writing, Camel may have to read the whole message into memory to convert it to the charset, so do not use it with big messages. Use it only for text files: the producer reads the body as text and encodes it with the charset, which corrupts a binary file such as an image, a zip or a PDF file. |  | String |
| **doneFileName** (common) | The name of the done file, an empty file that marks a file as complete. Producer: after the file is written, the done file is written in the same directory. Consumer: a file is only consumed when its done file exists in the same directory, and the done file is deleted once the file is consumed (unless noop=true). The name is either a fixed name, or uses the placeholders $\\{file:name} and $\\{file:name.noext}, which are the only ones supported; the consumer supports the fixed part of the name either as a prefix or as a suffix, not both. |  | String |
| **fileName** (common) | The file name, as an expression such as the File Language. Consumer: only the file with exactly this name is consumed, as the name is not a pattern (use antInclude or include to consume the files that match a pattern); for example consume the file of today with mydata-$\\{date:now:yyyyMMdd}.txt. Producer: the name of the file to write; when set, it is used instead of the CamelFileName header, unless that header holds an org.apache.camel.Expression (a String header is used as it is, not evaluated). A String value of this option is evaluated with the File Language, and an Expression object as it is. The producer also supports the CamelOverruleFileName header, which takes precedence over the CamelFileName header and is used only once, so CamelFileName does not have to be stored and restored around the producer. |  | String |
| **jailStartingDirectory** (common) | Used for jailing (restricting) writing files to the starting directory (and sub) only. This is enabled by default to not allow Camel to write files to outside directories (to be more secured out of the box). You can turn this off to allow writing files to directories outside the starting directory, such as parent or root folders. For consumers that use a localWorkDirectory, this also restricts the downloaded files to stay within the configured localWorkDirectory. | true | boolean |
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
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **directoryMustExist** (consumer (advanced)) | Whether a poll fails when the starting directory does not exist (or is not a directory). By default, the poll then finds no files. Unlike startingDirectoryMustExist, which is checked when the consumer starts, this is checked on every poll. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **extendedAttributes** (consumer (advanced)) | A comma-separated list of file attributes that the consumer reads into the CamelFileExtendedAttributes header (a Map keyed by view:name). Each entry is a java.nio.file attribute name such as posix:permissions, posix:owner or basic:lastAccessTime. An entry view:\*, such as posix:\*, reads all the attributes of the view, \* reads all the basic attributes, and a name without a view is a basic attribute. The view must be supported by the file system. |  | String |
| **includeHiddenDirs** (consumer (advanced)) | Whether the consumer also reads hidden directories: directories whose name starts with a dot, or that the file system marks as hidden (such as with the hidden attribute on Windows). By default, they are skipped, also when the starting directory itself is hidden. The .camel directory, where the consumer moves the processed files by default, is always skipped. | false | boolean |
| **includeHiddenFiles** (consumer (advanced)) | Whether the consumer also reads hidden files, which are files whose name starts with a dot. By default, they are skipped. | false | boolean |
| **inProgressRepository** (consumer (advanced)) | A custom org.apache.camel.spi.IdempotentRepository that keeps track of the files being consumed, so that a later poll does not pick up a file that is still in progress. By default, a memory based repository (of up to 50000 entries) is used. |  | IdempotentRepository |
| **localWorkDirectory** (consumer (advanced)) | A local directory to download the remote files into, so their content is stored in local files instead of in memory. Useful to save memory when consuming very big files. Not used by the file component. |  | String |
| **onCompletionExceptionHandler** (consumer (advanced)) | A custom org.apache.camel.spi.ExceptionHandler that handles the exceptions thrown when the consumer completes a file, by a commit or a rollback (such as moving or deleting the file). By default, the exceptions are logged at WARN level and ignored. |  | ExceptionHandler |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **probeContentType** (consumer (advanced)) | Whether the consumer sets the CamelFileContentType header to the content type of the file, as java.nio.file.Files.probeContentType detects it. The result depends on the platform and is usually based on the file name extension; it is null when the type cannot be determined. | false | boolean |
| **processStrategy** (consumer (advanced)) | A pluggable org.apache.camel.component.file.GenericFileProcessStrategy allowing you to implement your own readLock option or similar. Can also be used when special conditions must be met before a file can be consumed, such as a special ready file exists. If this option is set then the readLock option does not apply. |  | GenericFileProcessStrategy |
| **startingDirectoryMustExist** (consumer (advanced)) | Whether the consumer fails to start when the starting directory does not exist. The autoCreate option, which is enabled by default, creates the missing directory, so this only has an effect when autoCreate is false. The route then fails to start, so bridgeErrorHandler and onException cannot handle the missing directory: use directoryMustExist for that. | false | boolean |
| **startingDirectoryMustHaveAccess** (consumer (advanced)) | Whether the consumer fails to start when the JVM cannot read and write the starting directory. It requires startingDirectoryMustExist to be true: the consumer fails to start when only this option is set. | false | boolean |
| **appendChars** (producer) | Characters (text) to write after the content of each message, such as a new line or another separator between the messages. Only used with fileExist=Append. For a new line, carriage return or tab, use \\n, \\r or \\t (a backslash and the letter). |  | String |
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
| **moveExisting** (producer) | Expression (such as File Language) used to compute file name to use when fileExist=Move is configured. To move files into a backup subdirectory just enter backup. This option only supports the following File Language tokens: "file:name", "file:name.ext", "file:name.noext", "file:onlyname", "file:onlyname.noext", "file:ext", and "file:parent". Notice the "file:parent" is not supported by the FTP component, as the FTP component can only move any existing files to a relative directory based on current dir as base. |  | String |
| **tempFileName** (producer) | The same as tempPrefix option but offering a more fine grained control on the naming of the temporary filename as it uses the File Language. The location for tempFilename is relative to the final file location in the option 'fileName', not the target directory in the base uri. For example if option fileName includes a directory prefix: dir/finalFilename then tempFileName is relative to that subdirectory dir. |  | String |
| **tempPrefix** (producer) | This option is used to write the file using a temporary name and then, after the write is complete, rename it to the real name. Can be used to identify files being written and also avoid consumers (not using exclusive read locks) reading in progress files. Is often used by FTP when uploading big files. |  | String |
| **allowNullBody** (producer (advanced)) | Whether a message with a null body can be written. If true, an empty file is written: an existing file is truncated with fileExist=Override, and left unchanged with fileExist=Append. If false, a null body fails with a GenericFileOperationFailedException. | false | boolean |
| **chmod** (producer (advanced)) | The POSIX permissions to set on each file that the producer writes, as three octal digits such as 644. A fourth leading digit, as in 0644, is ignored. Requires a file system that supports POSIX permissions. |  | String |
| **chmodDirectory** (producer (advanced)) | The POSIX permissions to set on each directory that the component creates (missing parent directories of a file the producer writes, and the starting directory created by autoCreate), as three octal digits such as 755. A fourth leading digit, as in 0755, is ignored. The directories are then created one level at a time. Requires a file system that supports POSIX permissions. |  | String |
| **eagerDeleteTargetFile** (producer (advanced)) | Whether to delete an existing target file before the temporary file is written, when fileExist=Override is used with tempFileName or tempPrefix. Set it to false to keep the existing target file while the temporary file is written, for example when writing big files: the target file is then deleted just before the temporary file is renamed to it. With fileExist=Move, it also controls what happens when a file already exists at the name given by moveExisting: true deletes that file before the move, false fails the move with an exception. | true | boolean |
| **forceWrites** (producer (advanced)) | **Deprecated** Has no effect: the producer does not force (sync) the written data to the storage device. Deprecated, to be removed in a future release. Deprecation note: This option has had no effect since Camel 2.20 and will be removed in a future release. | false | boolean |
| **keepLastModified** (producer (advanced)) | Whether to set the last modified timestamp of the written file to the value of the CamelFileLastModified header (a java.util.Date or a long), for example to keep the timestamp of the source file. Nothing is set when the header is missing. Only used by the file component. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **moveExistingFileStrategy** (producer (advanced)) | A custom FileMoveExistingStrategy that moves the existing file when fileExist=Move is used. By default, the component uses its own implementation, which moves the file to the name computed by moveExisting. |  | FileMoveExistingStrategy |
| **autoCreate** (advanced) | Automatically create missing directories in the file’s pathname. For the file consumer, that means creating the starting directory. For the file producer, it means the directory the files should be written to. | true | boolean |
| **autoCreateStepwise** (advanced) | Whether to create missing directories one level at a time (File.mkdir for each level) instead of all levels in one call (File.mkdirs). Some file shares need this. When the chmodDirectory option is set, the directories are always created one level at a time. | false | boolean |
| **browseLimit** (advanced) | Maximum number of messages to keep in memory available for browsing. Use 0 for unlimited. | 100 | int |
| **bufferSize** (advanced) | Buffer size in bytes used for writing files (or in case of FTP for downloading and uploading files). | 131072 | int |
| **charsetErrorAction** (advanced) | 

What to do with malformed input and unmappable characters when a file is read or written with a charset. REPORT fails with a MalformedInputException or an UnmappableCharacterException. REPLACE replaces the character with the replacement of the charset (U+FFFD when reading, '?' when writing ISO-8859-1 for example). IGNORE drops the character. The consumer uses it when the file content is read as text (such as a String or a Reader), and as an InputStream or byte\[\] when the charset option is set. The producer uses it only when the charset option is set. REPLACE and IGNORE change the data, so only use them when losing these characters is acceptable.

Enum values:

-   REPORT
    
-   REPLACE
    
-   IGNORE
    





 | REPORT | CharsetErrorAction |
| **copyAndDeleteOnRenameFail** (advanced) | Whether to copy the file to the target and then delete the original when the file cannot be renamed (moved), for example when the target is on another file system. The copy is used after 3 failed rename attempts, which take about 2 seconds. Files are renamed, for example, by the move, preMove and moveFailed options of the consumer, and by the tempFileName and moveExisting options of the producer. | true | boolean |
| **renameUsingCopy** (advanced) | Whether to rename (move) files by copying them to the target and then deleting the original, instead of renaming them. Use it where the regular rename is unreliable, for example across file systems or on network shares. It takes precedence over copyAndDeleteOnRenameFail, which copies the file only after the rename attempts have failed. | false | boolean |
| **synchronous** (advanced) | Whether the consumer routes each file synchronously, so the poll waits until the route has finished with the file. By default, the consumer uses the asynchronous routing engine: when the route continues on another thread, the poll goes on with the next file. | false | boolean |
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

Used by the consumer to only pick up a file that is not in progress (being written), by first getting an exclusive read lock on it. The consumer waits until the lock is granted (see readLockTimeout). The supported read locks are: - none - No read lock is used. - markerFile - Camel creates a marker file (the file name with the .camelLock extension), and does not pick up a file that already has one. - changed - Uses the file length and modification timestamp to detect whether the file is still being written. It takes at least readLockCheckInterval to decide, so it cannot consume files as fast as the others, but it can be more reliable, as the JDK IO API cannot always detect whether another process is using a file. - fileLock - Uses java.nio.channels.FileLock. Not supported on Windows. Avoid it on a remote file system mounted as a share, unless that file system supports distributed file locks. - rename - Tries to rename the file, to test whether it can get an exclusive read lock. - idempotent - Uses the idempotentRepository as the read lock. This supports clustering if the idempotent repository implementation does. - idempotent-changed - Combines the idempotentRepository and changed as the read lock. This supports clustering if the idempotent repository implementation does. - idempotent-rename - Combines the idempotentRepository and rename as the read lock. This supports clustering if the idempotent repository implementation does. Not all read locks suit a cluster, where consumers on several nodes compete for the same files on a shared file system. markerFile creates the marker file with a close to atomic operation, but this is not guaranteed to work in a cluster. fileLock may work better, but the file system must support distributed file locks. The idempotent read locks support clustering if the idempotent repository does, such as the ones of the Hazelcast or Infinispan components.

Enum values:

-   none
    
-   markerFile
    
-   fileLock
    
-   rename
    
-   changed
    
-   idempotent
    
-   idempotent-changed
    
-   idempotent-rename
    





 | none | String |
| **readLockCheckInterval** (lock) | The interval in millis between the attempts to acquire the read lock, for the read locks that retry (changed, fileLock and rename, and also idempotent-changed and idempotent-rename of the file component). For example, set a higher interval with readLock=changed to cater for slow writes. readLockTimeout must be higher than readLockCheckInterval; as a rule of thumb, make the timeout at least 2 or 3 times the interval, so the read lock has enough time to be acquired before the timeout. | 1000 | long |
| **readLockDeleteOrphanLockFiles** (lock) | Whether to delete, when the consumer starts, the marker files (.camelLock) left in the directory, for example after the JVM crashed. Used by the markerFile, changed and fileLock read locks; the fileLock read lock only does this when readLockMarkerFile is true. If false, a file with an orphaned marker file is not picked up; such a marker file may also belong to another node that reads the same shared directory. | true | boolean |
| **readLockIdempotentReleaseAsync** (lock) | Whether the delayed release of readLockIdempotentReleaseDelay runs asynchronously on a scheduled thread pool, instead of blocking the thread for the delay. | false | boolean |
| **readLockIdempotentReleaseAsyncPoolSize** (lock) | The number of core threads of the scheduled thread pool that runs the delayed release tasks with readLockIdempotentReleaseAsync=true. Not used when readLockIdempotentReleaseExecutorService is set. Only raise it when updating the idempotent repository is slow, or there are a lot of files to process. |  | int |
| **readLockIdempotentReleaseDelay** (lock) | The delay in millis before the read lock of readLock=idempotent or idempotent-changed is released, that is, before the key of the file is removed from or confirmed in the idempotent repository on commit or rollback. In an active/active cluster with a shared idempotent repository, the delay widens the time in which the file counts as locked, so other nodes do not pick up the same file due to a race condition; this matters when the key is removed, as with readLockRemoveOnCommit=true. The delay blocks the thread, unless readLockIdempotentReleaseAsync is true or readLockIdempotentReleaseExecutorService is set. 0 (the default) means no delay. |  | int |
| **readLockIdempotentReleaseExecutorService** (lock) | A custom (for example shared) scheduled thread pool that runs the delayed release tasks of readLockIdempotentReleaseDelay; setting it makes the release asynchronous. |  | ScheduledExecutorService |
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
| **readLockMarkerFile** (lock) | Whether the changed, fileLock and rename read locks also create a marker file, to keep other processes from picking up the same files. Set it to false, for example, to not write marker files to the file system. Only used by the file component. | true | boolean |
| **readLockMinAge** (lock) | The minimum age in millis a file must have before the changed read lock (readLock=changed or idempotent-changed) acquires it, for example readLockMinAge=300s for 5 minutes. When set, the read lock acquires a file as soon as it is older than this, without waiting for its length and timestamp to stay the same, which can make it faster. | 0 | long |
| **readLockMinLength** (lock) | The minimum length in bytes a file must have before the changed read lock (readLock=changed or idempotent-changed) acquires it. The default 1 means an empty file is not consumed; set 0 to consume empty files. | 1 | long |
| **readLockRemoveOnCommit** (lock) | Used by the idempotent read locks (readLock=idempotent, idempotent-changed or idempotent-rename): whether to remove the key of the file from the idempotent repository when the file was processed successfully (commit). By default the key is kept (confirmed), so another active node does not pick up the file due to a race condition; the idempotent repository can evict the key later, if it supports eviction. See also readLockIdempotentReleaseDelay. | false | boolean |
| **readLockRemoveOnRollback** (lock) | Used by the idempotent read locks (readLock=idempotent, idempotent-changed or idempotent-rename): whether to remove the key of the file from the idempotent repository when processing the file failed (rollback), so the file can be picked up again. If false, the key is confirmed instead, as on a commit. When a stop of the route cuts off the processing of the file, the key is always removed, unless preMove is used. | true | boolean |
| **readLockTimeout** (lock) | The timeout in millis to acquire the read lock. When the lock is not granted within the timeout, the file is skipped and tried again on the next poll. 0 or lower waits forever. Used by the changed, fileLock and rename read locks (and also idempotent-changed and idempotent-rename of the file component). readLockTimeout must be higher than readLockCheckInterval; as a rule of thumb, make the timeout at least 2 or 3 times the interval, so the read lock has enough time to be acquired before the timeout. | 10000 | long |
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
| **shuffle** (sort) | To shuffle the list of files (sort in random order). | false | boolean |
| **sortBy** (sort) | Sorts the files with File Language expressions, such as sortBy=file:name. Separate several groups with a semicolon to sort by the next group when the previous one is equal, such as sortBy=file:modified;file:name. Prefix a group with reverse: to sort it in reverse order, and with ignoreCase: to compare text ignoring the case (reverse: comes first when both are used). |  | String |
| **sorter** (sort) | Pluggable sorter as a java.util.Comparator class that compares org.apache.camel.component.file.GenericFile objects. |  | Comparator |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.file.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The File component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelFileLength** (consumer) Constant: [`FILE_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_LENGTH) | The size of the file in bytes. |  | long |
| **CamelFileLastModified** (consumer) Constant: [`FILE_LAST_MODIFIED`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_LAST_MODIFIED) | The last modified time of the file, in milliseconds since the epoch (1970-01-01T00:00:00Z). With the keepLastModified option, the producer sets this time (a `Long` or a `java.util.Date`) on the file it writes. |  | long |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#MESSAGE_TIMESTAMP) | The last modified time of the consumed file, in milliseconds since the epoch: the same value as `CamelFileLastModified`. Only set when the last modified time is known. |  | long |
| **CamelFileLocalWorkPath** (producer) Constant: [`FILE_LOCAL_WORK_PATH`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_LOCAL_WORK_PATH) | The path of the local work file, which a remote file consumer (such as FTP) sets when it uses the localWorkDirectory option. When the message body is a file, the file producer moves this local work file to the target instead of copying the body. |  | String |
| **CamelFileNameOnly** (consumer) Constant: [`FILE_NAME_ONLY`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_NAME_ONLY) | Only the file name (the name with no leading paths). |  | String |
| **CamelFileName** (common) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_NAME) | Consumer: the name of the consumed file, relative to the starting directory (with the flatten option, only the file name). Producer: the name of the file to write, relative to the starting directory; it can be a `String`, which is used as is (not evaluated as an expression), or an `Expression`, which is evaluated. The fileName option takes precedence over this header, unless the header is an `Expression`. When neither is set, the producer uses the message ID as the file name. |  | String |
| **CamelFileNameConsumed** (consumer) Constant: [`FILE_NAME_CONSUMED`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_NAME_CONSUMED) | The name of the consumed file, relative to the starting directory. Unlike `CamelFileName`, it keeps this value when the route or the flatten option changes `CamelFileName`. |  | String |
| **CamelFileAbsolute** (consumer) Constant: [`FILE_ABSOLUTE`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_ABSOLUTE) | Whether the path of the consumed file is absolute, which is the case when the starting directory is an absolute path. |  | Boolean |
| **CamelFileAbsolutePath** (consumer) Constant: [`FILE_ABSOLUTE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_ABSOLUTE_PATH) | The absolute path of the consumed file, including its name. |  | String |
| **CamelFileExtendedAttributes** (consumer) Constant: [`FILE_EXTENDED_ATTRIBUTES`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_EXTENDED_ATTRIBUTES) | The file attributes read with the extendedAttributes option, as a `Map` keyed by view:name, such as posix:owner. |  | Map |
| **CamelFileContentType** (consumer) Constant: [`FILE_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_CONTENT_TYPE) | The content type of the consumed file, as java.nio.file.Files.probeContentType detects it. Only set when the probeContentType option is enabled. |  | String |
| **CamelFilePath** (consumer) Constant: [`FILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_PATH) | The path of the consumed file, including its name: the absolute path when the starting directory is absolute, otherwise the starting directory followed by the relative path of the file. |  | String |
| **CamelFileRelativePath** (consumer) Constant: [`FILE_RELATIVE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_RELATIVE_PATH) | The path of the consumed file relative to the starting directory, including its name. |  | String |
| **CamelFileParent** (common) Constant: [`FILE_PARENT`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_PARENT) | The path of the directory that holds the file. The consumer sets it for the consumed file, and the producer for the existing file when it evaluates the moveExisting option. |  | String |
| **CamelFileNameProduced** (producer) Constant: [`FILE_NAME_PRODUCED`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_NAME_PRODUCED) | The path (directory and name) of the file that the producer wrote. It is absolute when the starting directory is an absolute path. |  | String |
| **CamelOverruleFileName** (producer) Constant: [`OVERRULE_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#OVERRULE_FILE_NAME) | The name of the file to write, used instead of `CamelFileName` for one write: the producer uses it as `CamelFileName`, then removes it after writing the file and restores the previous `CamelFileName`. It can be a `String` (or a value that converts to a `String`) or an `Expression`. When the fileName option is set, it still takes precedence, unless this header is an `Expression`. |  | Object |
| **CamelFileInitialOffset** (consumer) Constant: [`INITIAL_OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#INITIAL_OFFSET) | The consumed file and the offset to resume reading it from, as an `org.apache.camel.resume.Resumable`. The offset is the one that the resume strategy of the consumer has for the file, and is null when there is none. |  | Resumable |
| **CamelFileChecksum** (producer) Constant: [`FILE_CHECKSUM`](https://javadoc.io/doc/org.apache.camel/camel-file/latest/org/apache/camel/component/file/FileConstants.html#FILE_CHECKSUM) | The checksum of the file that the producer wrote, as a hexadecimal string, computed with the algorithm of the checksumFileAlgorithm option. Only set when that option is set. |  | String |

## Message Body

The message body at each side of the File component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `file` | The file as read: a GenericFile (a java.io.File with preMove), which converts to text, bytes or a stream. |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
What converts to an InputStream: text, bytes, a stream or a file. A Map or a List fails: marshal it first.

-   With `allowNullBody=true`: `null`, `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `unchanged` | 

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).