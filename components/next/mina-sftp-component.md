# MINA SFTP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read files from an SFTP server, and write files to it. SFTP works over SSH, so all is encrypted.

This component does the same as [SFTP](sftp-component.md), with another library: Apache MINA SSHD and not JSch. To change a route, write `mina-sftp:` in place of `sftp:`. It has no proxy and no Kerberos login. See [Change from SFTP to MINA SFTP](others/mina-sftp-migration.md) for the other differences.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_files_on_another_machine) for files on another machine.

-   **Category**: File
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 4.18
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/mina-sftp.md), [Quarkus](../../camel-quarkus/next/reference/extensions/mina-sftp.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`privateKey`](#_endpoint_query_option_privateKey), [`keyPair`](#_endpoint_query_option_keyPair), [`knownHosts`](#_endpoint_query_option_knownHosts) and [7 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run sftp` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-mina-sftp</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-mina-sftp-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-mina-sftp</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-mina-sftp` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (133) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (17) | [Message Body](#_generated_body)

## Example

This route reads the files in the folder `orders` of the server, and saves them in the local folder `inbox`. After that, it moves each one to the folder `done` on the server:

**Java**

```java
from("mina-sftp:localhost:2222/orders?username=admin&password=admin"
        + "&move=done")
    .log("Order ${header.CamelFileName}")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="mina-sftp:localhost:2222/orders?username=admin&amp;password=admin&amp;move=done"/>
  <log message="Order ${header.CamelFileName}"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mina-sftp:localhost:2222/orders
      parameters:
        username: admin
        password: admin
        move: done
      steps:
        - log:
            message: "Order ${header.CamelFileName}"
        - to:
            uri: file:inbox
```

And this one sends your local files to the folder `reports` of the server:

**Java**

```java
from("file:outbox")
    .to("mina-sftp:localhost:2222/reports?username=admin"
        + "&password=admin&tempPrefix=.up-");
```

**XML**

```xml
<route>
  <from uri="file:outbox"/>
  <to uri="mina-sftp:localhost:2222/reports?username=admin&amp;password=admin&amp;tempPrefix=.up-"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:outbox
      steps:
        - to:
            uri: mina-sftp:localhost:2222/reports
            parameters:
              username: admin
              password: admin
              tempPrefix: .up-
```

With `tempPrefix`, a file gets its real name when it is complete. So nobody reads half of it.

To try them, start an SFTP server with the Camel CLI. It needs no Docker:

```bash
camel infra run sftp --background
camel run orders.camel.yaml
```

Put a file into the folder `outbox`. The output of the first command says where the server has its files, as `homeDirectory`.

Reading and writing work as with [FTP](ftp-component.md): what happens to a file after your route, and which options you need. See [Reading Files](others/ftp-reading.md) for filters, large files and several instances of your application. The option `passiveMode` is not for SFTP.

## Check the Server First

> **Warning**
> By default, Camel accepts every server. Somebody between you and the server can pretend to be the server, and get your password and your files. Turn the check on in production.

Get the key of the server once, and compare it with what the owner of the server tells you:

```bash
ssh-keyscan -p 22 sftp.example.com > known_hosts
```

Then turn the check on, on **each** endpoint:

**Java**

```java
from("mina-sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/id_ed25519"
        + "&strictHostKeyChecking=yes"
        + "&knownHostsFile=/etc/camel/known_hosts")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="mina-sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/id_ed25519&amp;strictHostKeyChecking=yes&amp;knownHostsFile=/etc/camel/known_hosts"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mina-sftp:shop@sftp.example.com/orders
      parameters:
        privateKeyFile: /etc/camel/id_ed25519
        strictHostKeyChecking: yes
        knownHostsFile: /etc/camel/known_hosts
      steps:
        - to:
            uri: file:inbox
```

Now Camel only connects when the server has this key. See [The Key of the Server](others/mina-sftp-security.md#_host_key_verification) for other ways to do it.

## Log In With a Key

Most servers want a key and not a password:

**Java**

```java
from("mina-sftp:shop@sftp.example.com/orders"
        + "?privateKeyFile=/etc/camel/id_ed25519"
        + "&move=done")
    .to("file:inbox");
```

**XML**

```xml
<route>
  <from uri="mina-sftp:shop@sftp.example.com/orders?privateKeyFile=/etc/camel/id_ed25519&amp;move=done"/>
  <to uri="file:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mina-sftp:shop@sftp.example.com/orders
      parameters:
        privateKeyFile: /etc/camel/id_ed25519
        move: done
      steps:
        - to:
            uri: file:inbox
```

When the key has a password of its own, add `privateKeyPassphrase`. See [Login](others/mina-sftp-authentication.md) for keys from other places, and for certificates.

## The Address

```
mina-sftp:[user@]host[:port]/folder[?options]
```

-   **The folder** starts where the server puts you after the login. So `/orders` and `orders` are the same folder, and there are no absolute paths. Camel logs a `WARN` when you try one with `//`.
    
-   **When the folder is missing**, Camel creates it, also to read from it. So a typing mistake gives you an empty new folder, and no error. Set `autoCreate=false` to get the error.
    
-   **The port** is 22 when you leave it out.
    
-   **The password** goes into `RAW(...)`, or a plus sign and an `&` in it get lost. Better, use a property such as `RAW({{sftp.password}})`.
    
-   **The user** should always be there. Without it, Camel takes the `User` of this host from your file `~/.ssh/config`, or the user of the operating system. Without this file, the route does not start.
    

## Settings for the Connection

 
| Option | What it does |
| --- | --- |
| `compression=1` | Compresses the data, when the server can do it too. Otherwise, you get a `WARN`, and the files are sent as they are. Any number above 0 does the same. You need no other library |
| `serverAliveInterval=30000` | Sends a message every 30 seconds. So a firewall does not close the connection, and a dead one is noticed. It is off by default |
| `serverAliveCountMax=3` | How many of these messages may get no answer, before Camel gives up. The default is 1. With `0`, Camel sends them and never gives up |
| `bindAddress=192.168.1.100` | The address of your machine to connect from, when it has several. It can have a port: `192.168.1.100:5000` or `[::1]:5000` |
| `readBufferSize=65536` and `writeBufferSize` | How many bytes go in one request. Try larger ones when the server is far away. The largest is 129,536, and a higher number counts as this one |
| `filenameEncoding=GBK` | For old servers with names of files that are not in UTF-8 |

Each endpoint has its own connection, and sends one file at a time. To be faster, use several endpoints.

## Permissions, Links and Read Locks

To set the permissions of the files and folders that Camel creates, use `chmod` and `chmodDirectory`:

**Java**

```java
from("file:outbox")
    .to("mina-sftp:shop@sftp.example.com/reports"
        + "?privateKeyFile=/etc/camel/id_ed25519"
        + "&chmod=640&chmodDirectory=750");
```

**XML**

```xml
<route>
  <from uri="file:outbox"/>
  <to uri="mina-sftp:shop@sftp.example.com/reports?privateKeyFile=/etc/camel/id_ed25519&amp;chmod=640&amp;chmodDirectory=750"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:outbox
      steps:
        - to:
            uri: mina-sftp:shop@sftp.example.com/reports
            parameters:
              privateKeyFile: /etc/camel/id_ed25519
              chmod: 640
              chmodDirectory: 750
```

-   **`chmodDirectory=2770` can end as `770`.** The server drops the first digit (`setgid`) without an error, when the user is not in the group of the folder. Add the user to this group.
    
-   **A link to a place outside of your folder is skipped**, and Camel logs a `WARN` the first time. Set `jailStartingDirectory=false` to follow it. Links to files inside of your folder work.
    
-   **To leave files alone that are still being written**, use `readLock=changed` or `readLock=rename`. The default is `none`. The other ones of the [File](file-component.md) component do not work here, and the route does not start.
    
-   **When Camel checks whether a file exists**, a link counts as a file, also when its target is gone.
    

## When It Does Not Work

A route that reads logs a `WARN` that starts with `Cannot connect/login to`, and has the cause in it. A route that writes fails with a `GenericFileOperationFailedException`.

 
| Cause | What to do |
| --- | --- |
| `Connection refused`, or a timeout | Check the host, the port and the firewall |
| `No more authentication methods available` | The user, the password or the key is wrong, or the server does not know the key |
| `Server key did not validate` | The server has another key than the one in your `known_hosts`, or none there. For a port other than 22, the line must start with `[host]:port` |
| `Session is being closed` | The server does not want to talk to you. OpenSSH does this for some seconds after a few failed logins, so look for the first error in the log |
| `Cannot change directory to` | The folder does not exist. It starts at the folder of the login |
| `Unknown or unsupported cipher` | A typing mistake in `ciphers`. The message has all names that work. The same is there for the other algorithms |
| `No username specified when the session was created` | Put the user into the address: `mina-sftp:shop@...` |

-   **After a wrong password**, Camel does not try again at once, as some servers lock the user after a few tries. But the next poll and the next message do try again.
    
-   **After other failures**, Camel tries `maximumReconnectAttempts` times (3 by default), and waits `reconnectDelay` in between (1 second).
    
-   **A route that reads** hides the problem, and your health check stays green. Set `throwExceptionOnConnectFailed=true` to change this, as for [FTP](others/ftp-connections.md#_when_the_server_is_down).
    

## More About MINA SFTP

 
| Page | What is on it |
| --- | --- |
| [Login](others/mina-sftp-authentication.md) | Keys from other places, certificates, and the order of the login methods |
| [Security](others/mina-sftp-security.md) | The key of the server, and which algorithms to use |
| [Change from SFTP](others/mina-sftp-migration.md) | What is different from the `sftp` component, and how to see the log of the library |
| [Reading Files](others/ftp-reading.md) | Filters, large files, one file by its name, and several instances of your application |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The MINA SFTP endpoint is configured using URI syntax:

```
mina-sftp:host:port/directoryName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | **Required** The host name or IP address of the remote server. |  | String |
| **port** (common) | The port of the remote server. When not set, the default port of the protocol is used. |  | int |
| **directoryName** (common) | The starting directory. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **binary** (common) | Whether to transfer files in binary mode (true) or in ASCII mode (false). Only ftp and ftps use it: sftp and mina-sftp transfer the bytes of the file as they are. | false | boolean |
| **charset** (common) | The charset (encoding) of the file content, such as UTF-8. The consumer uses it when the file content is read as text, and the producer writes text with this charset. When writing, Camel may have to read the whole message into memory to convert it to the charset, so do not use it with big messages. Use it only for text files: the producer reads the body as text and encodes it with the charset, which corrupts a binary file such as an image, a zip or a PDF file. |  | String |
| **disconnect** (common) | Whether to disconnect from the remote server right after use: the consumer disconnects after each poll, and the producer after each message it writes. This only closes the current connection: to stop a consumer, stop the consumer or the route instead. | false | boolean |
| **doneFileName** (common) | The name of the done file, an empty file that marks a file as complete. Producer: after the file is written, the done file is written in the same directory. Consumer: a file is only consumed when its done file exists in the same directory, and the done file is deleted once the file is consumed (unless noop=true). The name is either a fixed name, or uses the placeholders $\\{file:name} and $\\{file:name.noext}, which are the only ones supported; the consumer supports the fixed part of the name either as a prefix or as a suffix, not both. |  | String |
| **fileName** (common) | The file name, as an expression such as the File Language. Consumer: only the file with exactly this name is consumed, as the name is not a pattern (use antInclude or include to consume the files that match a pattern); for example consume the file of today with mydata-$\\{date:now:yyyyMMdd}.txt. Producer: the name of the file to write; when set, it is used instead of the CamelFileName header, unless that header holds an org.apache.camel.Expression (a String header is used as it is, not evaluated). A String value of this option is evaluated with the File Language, and an Expression object as it is. The producer also supports the CamelOverruleFileName header, which takes precedence over the CamelFileName header and is used only once, so CamelFileName does not have to be stored and restored around the producer. |  | String |
| **jailStartingDirectory** (common) | Used for jailing (restricting) writing files to the starting directory (and sub) only. This is enabled by default to not allow Camel to write files to outside directories (to be more secured out of the box). You can turn this off to allow writing files to directories outside the starting directory, such as parent or root folders. For consumers that use a localWorkDirectory, this also restricts the downloaded files to stay within the configured localWorkDirectory. | true | boolean |
| **passiveMode** (common) | Whether to use passive mode for the data connections, in which the client connects to the server, instead of active mode (the default), in which the server connects to the client. Only ftp and ftps use it. | false | boolean |
| **separator** (common) | 
The path separator to use in the paths that Camel sends to the server: UNIX replaces each backslash with a slash, Windows replaces each slash with a backslash, and Auto leaves the separators of the path as they are.

Enum values:

-   UNIX
    
-   Windows
    
-   Auto
    





 | UNIX | PathSeparator |
| **fastExistsCheck** (common (advanced)) | Whether ftp and ftps check that a file exists by listing only that file (true), instead of listing its directory and looking for the file name (false). Some FTP servers do not support listing a file directly. The changed read lock (readLock=changed) also uses this option to get the file information. Enabling it speeds up the check when the directory holds many files. The sftp and mina-sftp components check whether a file exists, also for readLock=changed, with a single request whatever the number of files, so this option makes no difference for them. | false | boolean |
| **sendNoop** (common (advanced)) | Whether to send a noop command to check that the connection is still valid, as a pre-write check before uploading files (producer) and before each poll (consumer), and for ftp and ftps also before renaming or deleting a file on the server, such as when the consumer moves or deletes a processed file. This is enabled by default, which allows to silently re-connect if the connection was lost. However if this causes problems, you can turn this option off, and the consumer then only checks whether the client still regards itself as connected, before each poll and before each rename or delete. For ftp and ftps the client does not notice a connection that the server has closed, so it is found only when the next operation fails. After a failure caused by an I/O error, the consumer sends a noop before the next poll, and connects again if the noop fails. If the server closes idle connections and the delay between polls is longer than its idle timeout, every other poll then fails, so keep this option on for such a consumer. Likewise, when the server closes the idle connection while a long-running route processes a file, the rename or delete of that file fails, so the file stays and is polled again, unless an idempotent repository prevents that. For sftp and mina-sftp the client notices a closed connection, but not one that dropped silently. For sftp the noop is a keep-alive message that does not wait for a reply, so it does not find such a connection either. For mina-sftp such a connection is then found by the next poll, which fails before the consumer connects again. Set serverAliveInterval to let the client close such a connection itself. | true | boolean |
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
| **ignoreFileNotFoundOrPermissionError** (consumer (advanced)) | Whether the consumer ignores a directory or file that does not exist, or that it has no permission for, when it lists a directory or downloads a file. By default, an exception is thrown. | false | boolean |
| **inProgressRepository** (consumer (advanced)) | A custom org.apache.camel.spi.IdempotentRepository that keeps track of the files being consumed, so that a later poll does not pick up a file that is still in progress. By default, a memory based repository (of up to 50000 entries) is used. |  | IdempotentRepository |
| **localWorkDirectory** (consumer (advanced)) | A local directory to download the remote files into, so their content is stored in local files instead of in memory. Useful to save memory when consuming very big files. Not used by the file component. |  | String |
| **onCompletionExceptionHandler** (consumer (advanced)) | A custom org.apache.camel.spi.ExceptionHandler that handles the exceptions thrown when the consumer completes a file, by a commit or a rollback (such as moving or deleting the file). By default, the exceptions are logged at WARN level and ignored. |  | ExceptionHandler |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **processStrategy** (consumer (advanced)) | A pluggable org.apache.camel.component.file.GenericFileProcessStrategy allowing you to implement your own readLock option or similar. Can also be used when special conditions must be met before a file can be consumed, such as a special ready file exists. If this option is set then the readLock option does not apply. |  | GenericFileProcessStrategy |
| **throwExceptionOnConnectFailed** (consumer (advanced)) | Whether the consumer throws an exception when it cannot connect or log in to the server, or cannot create the starting directory. By default, the consumer logs a WARN and skips the poll. When enabled, the exception goes to the rollback method of the poll strategy (the pollStrategy option), which can handle it. | false | boolean |
| **useList** (consumer (advanced)) | Whether the consumer lists the directory on the server to find the files to download (the LIST command for ftp and ftps). Set it to false when the server does not allow listing: the consumer then only downloads the file named by the fileName option, which must be set, and the file has no meta-data such as size, timestamp and permissions, as only a listing gives them. | true | boolean |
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
| **chmod** (producer (advanced)) | The permissions to set on each file that the producer uploads, as an octal number, for example 640. |  | String |
| **chmodDirectory** (producer (advanced)) | The permissions to set on each directory that Camel creates on the server, as an octal number, for example 750. |  | String |
| **disconnectOnBatchComplete** (producer (advanced)) | Whether the producer disconnects from the remote server after the last message of a batch, which is a message whose exchange property CamelBatchComplete is true, such as the last file of a poll of a file consumer. This only closes the current connection. | false | boolean |
| **eagerDeleteTargetFile** (producer (advanced)) | Whether to delete an existing target file before the temporary file is written, when fileExist=Override is used with tempFileName or tempPrefix. Set it to false to keep the existing target file while the temporary file is written, for example when writing big files: the target file is then deleted just before the temporary file is renamed to it. With fileExist=Move, it also controls what happens when a file already exists at the name given by moveExisting: true deletes that file before the move, false fails the move with an exception. | true | boolean |
| **keepLastModified** (producer (advanced)) | Whether to set the last modified timestamp of the written file to the value of the CamelFileLastModified header (a java.util.Date or a long), for example to keep the timestamp of the source file. Nothing is set when the header is missing. Only used by the file component. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **moveExistingFileStrategy** (producer (advanced)) | A custom FileMoveExistingStrategy that moves the existing file when fileExist=Move is used. By default, the component uses its own implementation, which moves the file to the name computed by moveExisting. |  | FileMoveExistingStrategy |
| **autoCreate** (advanced) | Automatically create missing directories in the file’s pathname. For the file consumer, that means creating the starting directory. For the file producer, it means the directory the files should be written to. | true | boolean |
| **bindAddress** (advanced) | The address (host name or IP address) of the local network interface that the connection binds to. The mina-sftp component also accepts a local port, as host:port. |  | String |
| **browseLimit** (advanced) | Maximum number of messages to keep in memory available for browsing. Use 0 for unlimited. | 100 | int |
| **bulkRequests** (advanced) | For sftp, the number of requests that JSch may have outstanding at any one time during a file transfer (the JSch default is 16). Increasing this value may slightly improve the transfer speed, but uses more memory. The mina-sftp component turns it into a buffer size of this number times 32 KB. |  | Integer |
| **compression** (advanced) | Whether to compress the data with zlib, if the server supports it. 0 (the default) turns compression off. For sftp, the value is the compression level, from 1 (fastest) to 9 (best compression), and another value fails when the endpoint is created. The mina-sftp component ignores the level: any value greater than 0 enables compression. |  | int |
| **connectTimeout** (advanced) | The timeout in milliseconds for establishing the connection to the server. For sftp, mina-sftp and scp, it also applies to the SSH handshake and the login. 0 means no timeout. | 10000 | int |
| **existDirCheckUsingLs** (advanced) | **Deprecated** Deprecated: JSch-specific parameter, ignored by mina-sftp. mina-sftp checks whether a directory exists with an SFTP stat request. |  | Boolean |
| **filenameEncoding** (advanced) | The character encoding of the file names on the server, such as UTF-8 (the default). |  | String |
| **jschLoggingLevel** (advanced) | **Deprecated** Deprecated: JSch-specific parameter, ignored by mina-sftp. Configure logging via your logging framework instead. Deprecation note: This parameter is specific to the JSch-based sftp component and is ignored by mina-sftp. |  | String |
| **maximumReconnectAttempts** (advanced) | The maximum number of attempts to connect again to the remote server, reconnectDelay apart, after the first attempt failed, each time a connection is needed. So 3 means up to 4 attempts, and 0 or less means a single attempt. A login that the server rejects is not retried. Used by the ftp, ftps, sftp and mina-sftp components; the azure-files component ignores it. | 3 | int |
| **readBufferSize** (advanced) | Size in bytes of each SFTP read request sent to the server. Must be 0 (MINA SSHD default) or at least 256. Values above 129536 are capped. When not set, Apache MINA SSHD uses its own default. |  | Integer |
| **reconnectDelay** (advanced) | The delay in milliseconds between two attempts to connect to the remote server. | 1000 | long |
| **serverAliveCountMax** (advanced) | The number of keep-alive messages that may be sent without receiving anything back from the server. When this number is reached, the connection is closed. For mina-sftp, it only applies when serverAliveInterval is greater than 0, and 0 means no limit. | 1 | int |
| **serverAliveInterval** (advanced) | The interval in milliseconds for sending keep-alive messages to the server. 0 (the default) turns it off; for sftp, soTimeout then applies instead. For sftp, JSch sends a keep-alive message when the server sent nothing during this interval. For mina-sftp, a keep-alive message is sent at each interval. |  | int |
| **serverMessageLoggingLevel** (advanced) | **Deprecated** Deprecated: JSch-specific parameter, ignored by mina-sftp. Configure logging via your logging framework instead. Deprecation note: This parameter is specific to the JSch-based sftp component and is ignored by mina-sftp. |  | String |
| **soTimeout** (advanced) | The socket timeout (SO\_TIMEOUT) in milliseconds, so that a connection whose server no longer answers does not hang. For ftp and ftps, it is the read timeout of the control connection: a command whose reply does not come within this time fails. For sftp, it is the timeout of the JSch session: when the server sends nothing for this time, JSch sends a keep-alive message, and closes the connection after serverAliveCountMax such messages; it is not used when serverAliveInterval is set. The mina-sftp and scp components do not use it. 0 means no timeout. | 300000 | int |
| **stepwise** (advanced) | Whether to change directory one level at a time when traversing directories to download files, and when uploading a file to a directory. When disabled, the file operations use the full path instead, for example when the server does not allow changing directory. For ftp and ftps, stepwise cannot be used together with streamDownload. | true | boolean |
| **timeout** (advanced) | The data timeout in milliseconds. For ftp and ftps, it is the read timeout of the data connection (the data timeout of the Apache Commons Net FTPClient), and 0 means no timeout. For scp, it is the timeout of the JSch session. The sftp and mina-sftp components do not use it. | 30000 | int |
| **writeBufferSize** (advanced) | Size in bytes of each SFTP write request sent to the server. Must be 0 (MINA SSHD default) or at least 256. Values above 129536 are capped. When not set, Apache MINA SSHD uses its own default. |  | Integer |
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
| **autoCreateKnownHostsFile** (security) | If knownHostsFile does not exist, then attempt to auto-create the path and file (beware that the file will be created by the current user of the running Java process, which may not have file permission). | false | boolean |
| **certBytes** (security) | Set the OpenSSH certificate as a byte array for certificate-based authentication. |  | byte\[\] |
| **certFile** (security) | Set the OpenSSH certificate file path for certificate-based authentication. |  | String |
| **certUri** (security) | Set the OpenSSH certificate (loaded from classpath by default) for certificate-based authentication. |  | String |
| **ciphers** (security) | Comma-separated list of the ciphers to offer to the server, in order of preference, for example [aes256-gcm@openssh.com](mailto:aes256-gcm@openssh.com),[chacha20-poly1305@openssh.com](mailto:chacha20-poly1305@openssh.com),aes256-ctr. The names are those of Apache MINA SSHD; an unknown or unsupported name fails the connection. If not set, the default list of Apache MINA SSHD is used. |  | String |
| **keyExchangeProtocols** (security) | Comma-separated list of the key exchange algorithms to offer to the server, in order of preference, for example curve25519-sha256,ecdh-sha2-nistp256. The names are those of Apache MINA SSHD; an unknown or unsupported name fails the connection. If not set, the default list of Apache MINA SSHD is used, with mlkem768x25519-sha256 moved ahead of sntrup761x25519-sha512. |  | String |
| **keyPair** (security) | A key pair of the public and private key, for public key authentication. |  | KeyPair |
| **knownHosts** (security) | Sets the known\_hosts from the byte array, so that the SFTP endpoint can do host key verification. See knownHostsFile for when several known hosts options are set. |  | byte\[\] |
| **knownHostsFile** (security) | Sets the known\_hosts file, so that the SFTP endpoint can do host key verification. When several of knownHostsFile, knownHostsUri and knownHosts are set, only one is used: the sftp component uses knownHostsFile, otherwise knownHosts, otherwise knownHostsUri; the mina-sftp component uses knownHosts, otherwise knownHostsUri, otherwise knownHostsFile. |  | String |
| **knownHostsUri** (security) | Sets the known\_hosts file (loaded from classpath by default), so that the SFTP endpoint can do host key verification. See knownHostsFile for when several known hosts options are set. |  | String |
| **password** (security) | Password to use for login. |  | String |
| **preferredAuthentications** (security) | The authentication methods to try, as a comma-separated list in order of preference, for example publickey,password. When not set, the default list of the SSH library is used. |  | String |
| **privateKey** (security) | The private key as a byte array, for public key authentication. |  | byte\[\] |
| **privateKeyFile** (security) | The private key file, for public key authentication. |  | String |
| **privateKeyPassphrase** (security) | The passphrase of the private key of privateKeyFile, privateKeyUri or privateKey, when the private key is encrypted. |  | String |
| **privateKeyUri** (security) | The private key (loaded from classpath by default), for public key authentication. |  | String |
| **publicKeyAcceptedAlgorithms** (security) | The public key algorithms that are accepted for public key authentication, as a comma-separated list. When not set, the default list of the SSH library is used. |  | String |
| **serverHostKeys** (security) | Comma-separated list of the server host key algorithms to offer to the server, in order of preference, for example ssh-ed25519,rsa-sha2-512,ecdsa-sha2-nistp256. The names are those of Apache MINA SSHD; an unknown or unsupported name fails the connection. If not set, the default list of Apache MINA SSHD is used. |  | String |
| **serverKeyVerifier** (security) | Custom ServerKeyVerifier for host key verification. When provided, this verifier is used exclusively, ignoring strictHostKeyChecking, knownHostsFile, and other host key options. |  | ServerKeyVerifier |
| **strictHostKeyChecking** (security) | 

Sets whether to use strict host key checking. Setting this to 'no' (the default) disables host key verification and makes SFTP connections vulnerable to man-in-the-middle attacks. Use 'yes' in production environments.

Enum values:

-   no
    
-   yes
    





 | no | String |
| **username** (security) | The user name to log in with. For ftp and ftps, the login is anonymous when it is not set. |  | String |
| **useUserKnownHostsFile** (security) | If knownHostsFile has not been explicitly configured, then use the host file from System.getProperty(user.home)/.ssh/known\_hosts. | true | boolean |
| **shuffle** (sort) | To shuffle the list of files (sort in random order). | false | boolean |
| **sortBy** (sort) | Sorts the files with File Language expressions, such as sortBy=file:name. Separate several groups with a semicolon to sort by the next group when the previous one is equal, such as sortBy=file:modified;file:name. Prefix a group with reverse: to sort it in reverse order, and with ignoreCase: to compare text ignoring the case (reverse: comes first when both are used). |  | String |
| **sorter** (sort) | Pluggable sorter as a java.util.Comparator class that compares org.apache.camel.component.file.GenericFile objects. |  | Comparator |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.mina-sftp.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The MINA SFTP component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelFileLength** (consumer) Constant: [`FILE_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_LENGTH) | A `long` value containing the file size. |  | long |
| **CamelFileLastModified** (consumer) Constant: [`FILE_LAST_MODIFIED`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_LAST_MODIFIED) | A `Long` value containing the last modified timestamp of the file. |  | long |
| **CamelFileNameOnly** (consumer) Constant: [`FILE_NAME_ONLY`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_NAME_ONLY) | Only the file name (the name with no leading paths). |  | String |
| **CamelFileName** (common) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_NAME) | (producer) Specifies the name of the file to write (relative to the endpoint directory). This name can be a `String`; a `String` with a file or simple Language expression; or an Expression object. If it’s `null` then Camel will auto-generate a filename based on the message unique ID. (consumer) Name of the consumed file as a relative file path with offset from the starting directory configured on the endpoint. |  | String |
| **CamelFileNameConsumed** (consumer) Constant: [`FILE_NAME_CONSUMED`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_NAME_CONSUMED) | The name of the file that has been consumed. |  | String |
| **CamelFileAbsolute** (consumer) Constant: [`FILE_ABSOLUTE`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_ABSOLUTE) | Whether the path of the consumed file is absolute (`true`), or relative (`false`). |  | Boolean |
| **CamelFileAbsolutePath** (consumer) Constant: [`FILE_ABSOLUTE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_ABSOLUTE_PATH) | The absolute path to the file. For relative files this path holds the relative path instead. |  | String |
| **CamelFilePath** (consumer) Constant: [`FILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_PATH) | The file path. For relative files this is the starting directory. For absolute files this is the absolute path. |  | String |
| **CamelFileRelativePath** (consumer) Constant: [`FILE_RELATIVE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_RELATIVE_PATH) | The relative path. |  | String |
| **CamelFileParent** (common) Constant: [`FILE_PARENT`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_PARENT) | The parent path. |  | String |
| **CamelFileNameProduced** (producer) Constant: [`FILE_NAME_PRODUCED`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_NAME_PRODUCED) | The path and name of the file that the producer wrote: the starting directory of the endpoint followed by the file name. This header is set by Camel, to provide the name of the file that was written. |  | String |
| **CamelOverruleFileName** (producer) Constant: [`OVERRULE_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#OVERRULE_FILE_NAME) | Is used for overruling `CamelFileName` header and use the value instead (but only once, as the producer will remove this header after writing the file). The value can only be a String. Notice that if the option `fileName` has been configured, then this is still being evaluated. |  | Object |
| **CamelFileLocalWorkPath** (consumer) Constant: [`FILE_LOCAL_WORK_PATH`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_LOCAL_WORK_PATH) | Path to the local work file, if local work directory is used. |  | String |
| **CamelRemoteFileInputStream** (consumer) Constant: [`REMOTE_FILE_INPUT_STREAM`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#REMOTE_FILE_INPUT_STREAM) | The input stream of the remote file, when the consumer uses streamDownload=true. |  | InputStream |
| **CamelFileHost** (consumer) Constant: [`FILE_HOST`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FILE_HOST) | The remote hostname. |  | String |
| **CamelFtpReplyCode** (common) Constant: [`FTP_REPLY_CODE`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FTP_REPLY_CODE) | The reply code of the last operation on the server. For ftp and ftps, it is the reply code of the FTP server. For sftp, it is the SFTP status code, 0 when the operation succeeded. The mina-sftp component does not set it. |  | int |
| **CamelFtpReplyString** (common) Constant: [`FTP_REPLY_STRING`](https://javadoc.io/doc/org.apache.camel/camel-mina-sftp/latest/org/apache/camel/component/file/remote/FtpConstants.html#FTP_REPLY_STRING) | The reply text of the last operation on the server. For ftp and ftps, it is the reply text of the FTP server. For sftp, it is OK when the operation succeeded, or the error message. The mina-sftp component does not set it. |  | String |

## Message Body

The message body at each side of the MINA SFTP component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `file` | The file as read: a RemoteFile, which converts to text, bytes or a stream; a stream with streamDownload; with preMove its content, a byte array.
-   With `streamDownload=true`: `stream`
    
-   With `download=false`: `null`
    

Not known when `preMove` is set.

 |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 

What converts to an InputStream: text, bytes, a stream or a file. A Map or a List fails: marshal it first.

-   With `allowNullBody=true`: `null`, `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `unchanged` | 

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).