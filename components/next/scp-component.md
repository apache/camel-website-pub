# SCP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Camel Jsch component supports the [SCP protocol](http://en.wikipedia.org/wiki/Secure_copy) using the Client API of the [Jsch](http://www.jcraft.com/jsch/) project. Jsch is already used in camel by the [FTP](ftp-component.md) component for the **sftp:** protocol.

-   **Category**: File
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.10
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/jsch.md), [Quarkus](../../camel-quarkus/next/reference/extensions/jsch.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`privateKeyBytes`](#_endpoint_query_option_privateKeyBytes), [`privateKeyFile`](#_endpoint_query_option_privateKeyFile), [`username`](#_endpoint_query_option_username), [`privateKeyFilePassphrase`](#_endpoint_query_option_privateKeyFilePassphrase)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jsch</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jsch-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jsch</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-jsch` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
scp://host[:port]/destination[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (32) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

The file name can be specified either in the <path> part of the URI or as a "CamelFileName" header on the message (`Exchange.FILE_NAME` if used in code).

## Usage

The SCP component copies the message body to a file on the remote host. In the following route, the file consumer sets the `CamelFileName` header, and each file of a local folder is copied to the `/upload` directory of the host. The host key is checked against a known hosts file:

```yaml
- route:
    from:
      uri: file:outbox
      steps:
        - to:
            uri: scp://myhost:22/upload
            parameters:
              username: "{{scp.username}}"
              password: "{{scp.password}}"
              knownHostsFile: /home/camel/.ssh/known_hosts
              strictHostKeyChecking: "yes"
```

The directory of the endpoint (`/upload` above) must exist on the remote host, as scp does not create it: when it does not exist, each file is written to a file named like the directory, and the last one wins. The sub directories in the `CamelFileName` header (such as `mysub/hello.txt`) are created in that directory.

scp sends the name of each sub directory and of the file on a protocol line that ends with a line feed, so a file name with a line feed or a NUL character is refused with a `GenericFileOperationFailedException` before anything is sent to the remote host. Any other character, such as a carriage return or a tab, is sent as is.

Without a known hosts file (`useUserKnownHostsFile=false` and no `knownHostsFile`, or the default `useUserKnownHostsFile=true` when `.ssh/known_hosts` does not exist in the home directory), no host is known, so the option `strictHostKeyChecking` decides: with `yes` the connection fails, with `no` (the default) the host key is not checked.

With the `password` option the producer can log in with the `password` and the `keyboard-interactive` authentication methods. With `keyboard-interactive`, it answers with the password when the server asks one question that is not echoed and contains `password:` (in any case), as a PAM setup does, and cancels any other question.

## OpenSSH Certificate Authentication

Camel supports OpenSSH certificate-based authentication for SCP connections, where a user’s public key is signed by a Certificate Authority (CA). This is configured using the `certFile` or `certBytes` parameters (or the deprecated `certUri`) alongside the private key:

**Java**

```java
to("scp://host/path?username=myuser"
   + "&privateKeyFile=/path/to/user_key"
   + "&certFile=/path/to/user_key-cert.pub");
```

**YAML**

```yaml
- route:
    from:
      uri: file:outbox
      steps:
        - to:
            uri: scp://host/path
            parameters:
              username: myuser
              privateKeyFile: /path/to/user_key
              certFile: /path/to/user_key-cert.pub
```

See the [SFTP component](sftp-component.md) documentation for more details on certificate authentication options.

## Limitations

Currently, camel-jsch only supports a [Producer](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/Producer.html) (i.e., copy files to another host).

The scp protocol sends the size of a file before its content. The producer takes the size from the message body when it is known without reading the body: a `java.io.File`, a file from the file consumer (unless it is read with `charset`), a `byte[]` or a stream cache. A `String` (or a `Reader`) is converted to bytes in memory first. Any other body, such as a stream of unknown length, is first copied with [stream caching](../../manual/stream-caching.md), so a large body is held in memory unless spooling to disk is enabled. See [Large payloads](../../manual/large-payloads.md).

Exactly that many bytes are sent: a body with fewer or more bytes (such as a file that changed after its size was read) fails the transfer. The remote scp keeps what it has written, so a failed transfer can leave a partial file on the remote host.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The SCP endpoint is configured using URI syntax:

```
scp:host:port/directoryName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (producer) | **Required** The host name or IP address of the remote server. |  | String |
| **port** (producer) | The port of the remote server. When not set, the default port of the protocol is used. |  | int |
| **directoryName** (producer) | The starting directory. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **disconnect** (common) | Whether to disconnect from the remote server right after use: the consumer disconnects after each poll, and the producer after each message it writes. This only closes the current connection: to stop a consumer, stop the consumer or the route instead. | false | boolean |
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
| **chmod** (producer) | The permissions of the file that the producer writes, as three octal digits, for example 644. Any other value is replaced by 664. The producer sends it in the scp protocol line of the file, and the remote scp uses it when it creates the file. The directories that the producer creates for a file name with a path get 775. | 664 | String |
| **fileName** (producer) | The file name, as an expression such as the File Language. Consumer: only the file with exactly this name is consumed, as the name is not a pattern (use antInclude or include to consume the files that match a pattern); for example consume the file of today with mydata-$\\{date:now:yyyyMMdd}.txt. Producer: the name of the file to write; when set, it is used instead of the CamelFileName header, unless that header holds an org.apache.camel.Expression (a String header is used as it is, not evaluated). A String value of this option is evaluated with the File Language, and an Expression object as it is. The producer also supports the CamelOverruleFileName header, which takes precedence over the CamelFileName header and is used only once, so CamelFileName does not have to be stored and restored around the producer. |  | String |
| **jailStartingDirectory** (common) | Used for jailing (restricting) writing files to the starting directory (and sub) only. This is enabled by default to not allow Camel to write files to outside directories (to be more secured out of the box). You can turn this off to allow writing files to directories outside the starting directory, such as parent or root folders. For consumers that use a localWorkDirectory, this also restricts the downloaded files to stay within the configured localWorkDirectory. | true | boolean |
| **checksumWriteFile** (producer) | Whether to also write the checksum to a file, when checksumFileAlgorithm is set. The checksum file is written in the same directory as the file, with the algorithm as extension (for example hello.txt.MD5 with checksumFileAlgorithm=MD5). | true | boolean |
| **flatten** (producer) | Whether to strip the leading paths from the file name, so only the name of the file is left. The consumer then sets the CamelFileName header to the name only, and the producer strips the paths from the name it writes (from the fileName option or the CamelFileName header). For example, files consumed recursively from subdirectories are then all written in a single directory. | false | boolean |
| **allowNullBody** (producer (advanced)) | Whether a message with a null body can be written. If true, an empty file is written: an existing file is truncated with fileExist=Override, and left unchanged with fileExist=Append. If false, a null body fails with a GenericFileOperationFailedException. | false | boolean |
| **disconnectOnBatchComplete** (producer (advanced)) | Whether the producer disconnects from the remote server after the last message of a batch, which is a message whose exchange property CamelBatchComplete is true, such as the last file of a poll of a file consumer. This only closes the current connection. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **moveExistingFileStrategy** (producer (advanced)) | A custom FileMoveExistingStrategy that moves the existing file when fileExist=Move is used. By default, the component uses its own implementation, which moves the file to the name computed by moveExisting. |  | FileMoveExistingStrategy |
| **browseLimit** (advanced) | Maximum number of messages to keep in memory available for browsing. Use 0 for unlimited. | 100 | int |
| **connectTimeout** (advanced) | The timeout in milliseconds for establishing the connection to the server. For sftp, mina-sftp and scp, it also applies to the SSH handshake and the login. 0 means no timeout. | 10000 | int |
| **soTimeout** (advanced) | The socket timeout (SO\_TIMEOUT) in milliseconds, so that a connection whose server no longer answers does not hang. For ftp and ftps, it is the read timeout of the control connection: a command whose reply does not come within this time fails. For sftp, it is the timeout of the JSch session: when the server sends nothing for this time, JSch sends a keep-alive message, and closes the connection after serverAliveCountMax such messages; it is not used when serverAliveInterval is set. The mina-sftp and scp components do not use it. 0 means no timeout. | 300000 | int |
| **timeout** (advanced) | The data timeout in milliseconds. For ftp and ftps, it is the read timeout of the data connection (the data timeout of the Apache Commons Net FTPClient), and 0 means no timeout. For scp, it is the timeout of the JSch session. The sftp and mina-sftp components do not use it. | 30000 | int |
| **caSignatureAlgorithms** (security) | A comma-separated list of the signature algorithms that are accepted for the CA signature of an OpenSSH host certificate, for example ssh-ed25519,rsa-sha2-512. The CA keys are the @cert-authority entries of the known hosts file. If not set, the JSch default list is used, which does not accept the SHA-1 based ssh-rsa. |  | String |
| **certBytes** (security) | The OpenSSH user certificate as a byte array, for certificate-based authentication. Only used together with privateKeyFile or privateKeyBytes, and when neither certFile nor certUri is set. |  | byte\[\] |
| **certFile** (security) | The OpenSSH user certificate file for certificate-based authentication, for example id\_ed25519-cert.pub. A path on the file system, or with the classpath: prefix a resource on the classpath. Only used together with privateKeyFile or privateKeyBytes, the private key of the certificate. Takes precedence over certUri and certBytes. |  | String |
| **certUri** (security) | **Deprecated** The OpenSSH user certificate for certificate-based authentication, loaded the same way as certFile: a path on the file system, or with the classpath: prefix a resource on the classpath. Only used together with privateKeyFile or privateKeyBytes, and when certFile is not set. Takes precedence over certBytes. Deprecation note: Use certFile, which loads the certificate in the same way and takes precedence. |  | String |
| **knownHostsFile** (security) | The known hosts file that JSch checks the key of the remote host against when the producer connects, in the OpenSSH known\_hosts format. A path on the file system, or with the classpath: prefix a resource on the classpath. An @cert-authority entry lets the producer accept an OpenSSH host certificate signed by that CA. What happens with a host that is not in the file, or whose key changed, depends on strictHostKeyChecking. |  | String |
| **password** (security) | Password to use for login. |  | String |
| **preferredAuthentications** (security) | A comma-separated list of the SSH authentication methods to try, in order of preference, for example publickey,password. JSch supports gssapi-with-mic, publickey, keyboard-interactive and password. If not set, the JSch default gssapi-with-mic,publickey,keyboard-interactive,password is used. |  | String |
| **privateKeyBytes** (security) | The private key as a byte array, for public key authentication. Only used when privateKeyFile is not set. Use privateKeyFilePassphrase for an encrypted key. |  | byte\[\] |
| **privateKeyFile** (security) | The private key file for public key authentication. A path on the file system, or with the classpath: prefix a resource on the classpath. The key must be in a format that JSch reads, such as OpenSSH, PEM or PuTTY. Takes precedence over privateKeyBytes. Use privateKeyFilePassphrase for an encrypted key. |  | String |
| **privateKeyFilePassphrase** (security) | The passphrase of an encrypted private key of privateKeyFile or privateKeyBytes. Not needed for a key that is not encrypted. |  | String |
| **strictHostKeyChecking** (security) | 

Sets whether to use strict host key checking. Setting this to 'no' (the default) disables host key verification and makes the connection vulnerable to man-in-the-middle attacks. Use 'yes' in production environments.

Enum values:

-   no
    
-   yes
    





 | no | String |
| **username** (security) | The user name to log in with. For ftp and ftps, the login is anonymous when it is not set. |  | String |
| **useUserKnownHostsFile** (security) | Whether to use the known hosts file of the user, the .ssh/known\_hosts file in the home directory (the user.home system property, or the HOME environment variable), when knownHostsFile is not set. If that file does not exist, or if false and knownHostsFile is not set, no host is known, and strictHostKeyChecking decides whether the producer connects. | true | boolean |
| **ciphers** (security (advanced)) | A comma-separated list of the ciphers for the SSH connection, in order of preference, for example aes128-ctr,aes256-ctr. The cipher names are those of JSch. If not set, the JSch default list is used. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.scp.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **verboseLogging** (advanced) | Whether to log the INFO messages of JSch at INFO level. JSch logs much at INFO level, so by default the component logs these messages at DEBUG level. The component passes the JSch log messages, with the \[JSCH\] prefix, to its own logger. | false | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |

## Message Headers

The SCP component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelFileName** (producer) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-jsch/latest/org/apache/camel/component/scp/ScpConstants.html#FILE_NAME) | The name of the file to write, relative to the directory of the endpoint, as a String or an Expression. The fileName option is used instead when it is set, unless the header is an Expression. Without either, the producer uses a name generated from the message ID. |  | String |
| **CamelOverruleFileName** (producer) Constant: [`OVERRULE_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-jsch/latest/org/apache/camel/component/scp/ScpConstants.html#OVERRULE_FILE_NAME) | A name that the producer uses instead of the CamelFileName header, as a String or an Expression, only once: the producer removes this header after writing the file. The fileName option still takes precedence over a String. |  | Object |
| **CamelFileNameProduced** (producer) Constant: [`FILE_NAME_PRODUCED`](https://javadoc.io/doc/org.apache.camel/camel-jsch/latest/org/apache/camel/component/scp/ScpConstants.html#FILE_NAME_PRODUCED) | The path and name of the file that the producer wrote: the directory of the endpoint followed by the file name. |  | String |
| **CamelFileChecksum** (producer) Constant: [`FILE_CHECKSUM`](https://javadoc.io/doc/org.apache.camel/camel-jsch/latest/org/apache/camel/component/scp/ScpConstants.html#FILE_CHECKSUM) | The checksum of the file that the producer wrote, as a hexadecimal String, computed with the algorithm of the checksumFileAlgorithm option. Only set when that option is set. |  | String |

## Message Body

The message body at each side of the SCP component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
The content of the file: text, bytes, a stream or a file. The scp protocol sends the size of the file first: a stream whose length is not known is copied with stream caching first. A Map or a List fails: marshal it first.

-   With `allowNullBody=true`: `null`, `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `unchanged` | Unchanged, with the name of the remote file in the CamelFileNameProduced header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).