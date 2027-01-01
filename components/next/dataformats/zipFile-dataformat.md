# Zip File

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Zip File Data Format is a message compression and decompression format. Messages can be marshaled (compressed) to Zip files containing a single entry, and Zip files containing a single entry can be unmarshalled (decompressed) to the original file contents. This data format supports ZIP64, as long as Java 7 or later is being used.

-   **Category**: File, Compression
-   **Use it as**: `zipFile` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.11
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/zipfile.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/zipfile.md) (JVM and native)
-   **Secrets**: [`password`](#_dataformat_option_password)  
    Keep them in [property placeholders](../../../manual/using-propertyplaceholder.md) or a [vault](../../../manual/security.md#_configuration_security_using_vaults)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-zipfile</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-zipfile-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-zipfile</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-zipfile` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (8) | [Message Body](#_generated_body)

## ZipFile Options

The Zip File dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **usingIterator** (common) | `false` | `Boolean` | If the zip file has more than one entry, the setting this option to true, allows working with the splitter EIP, to split the data using an iterator in a streaming mode. |
| **allowEmptyDirectory** (common) | `false` | `Boolean` | If the zip file has more than one entry, setting this option to true, allows to get the iterator even if the directory is empty. |
| **preservePathElements** (common) | `false` | `Boolean` | If the file name contains path elements, setting this option to true, allows the path to be maintained in the zip file. |
| **maxDecompressedSize** (advanced) | `1073741824` | `Integer` | Set the maximum decompressed size of a zip file (in bytes). The default value if not specified corresponds to 1 gigabyte. Set to -1 to disable setting a maximum decompressed size. |
| **password** (security) |  | `String` | Password used to encrypt the zip file (marshal) or to decrypt it (unmarshal). The CamelZipFilePassword header, when present, takes precedence over this option. When neither is set, the zip file is not encrypted, and an encrypted zip file cannot be read. An empty password fails. |
| **encryptionMethod** (security) | `AES` | `Enum` | 
The encryption method used to encrypt the zip file when a password is set (marshal only). ZIP\_STANDARD (ZipCrypto) is a legacy method with known weaknesses; prefer AES. When decrypting, the method is detected from the zip file. An unsupported value fails at startup.

Enum values:

-   AES
    
-   ZIP\_STANDARD
    





 |
| **aesKeyStrength** (security) | `256` | `Enum` | 

The AES key strength in bits, used when encrypting with the AES method (marshal only). When decrypting, the key strength is detected from the zip file. An unsupported value fails at startup.

Enum values:

-   128
    
-   256
    





 |
| **allowUnencrypted** (security) | `false` | `Boolean` | When a password is set, whether to unmarshal a zip file entry that is not encrypted. By default such an entry fails, so that the password makes sure the content was encrypted with it. |

## Message Body

The message body at each side of the Zip File data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream` or `file` | The content of the one entry: text in the charset of the exchange, bytes, a stream or a file. The entry name is the file name of the CamelFileName header (its whole path with preservePathElements), or the message id. |
| **Marshal output** | `stream`, as binary | The zip file in the stream cache, or a byte array when stream caching is off. The CamelFileName header is the entry name with .zip. |
| **Unmarshal input** | `bytes`, `stream` or `file`, as binary | A zip file with one entry, or with several when usingIterator. |
| **Unmarshal output** | `stream` | 
The content of the one file in the stream cache, or a byte array when stream caching is off; folder entries are skipped, and a zip with more files fails. With usingIterator, an Iterator for the split EIP: of messages with the content of one file each, in a stream cache.

-   With `usingIterator=true`: `iterator` (`org.apache.camel.dataformat.zipfile.ZipIterator`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Message Headers

The following headers are supported by this data format:

 
| Header | Description |
| --- | --- |
| `CamelZipFilePassword` | The password to encrypt (marshal) or decrypt (unmarshal) the zip file of this exchange. It takes precedence over the `password` option, and the data format removes it from the message when it reads it. See [Encryption](#_encryption). |

## Marshal

In this example, we marshal a regular text/XML payload to a compressed payload using Zip file compression, and send it to an ActiveMQ queue called MY\_QUEUE.

**Java**

```java
from("direct:start")
    .marshal().zipFile()
    .to("activemq:queue:MY_QUEUE");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <marshal>
        <zipFile/>
    </marshal>
    <to uri="activemq:queue:MY_QUEUE"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - marshal:
            zipFile: {}
        - to:
            uri: activemq:queue:MY_QUEUE
```

The name of the Zip entry inside the created Zip file is based on the incoming `CamelFileName` message header, which is the standard message header used by the file component. Additionally, the outgoing `CamelFileName` message header is automatically set to the file name of the incoming `CamelFileName` message header, without its path, with the ".zip" suffix. So, for example, if the following route finds a file named "test.txt" in the input directory, the output will be a Zip file named "test.txt.zip" containing a single Zip entry named "test.txt":

**Java**

```java
from("file:input/directory?antInclude=*/.txt")
    .marshal().zipFile()
    .to("file:output/directory");
```

**XML**

```xml
<route>
    <from uri="file:input/directory?antInclude=*/.txt"/>
    <marshal>
        <zipFile/>
    </marshal>
    <to uri="file:output/directory"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:input/directory
      parameters:
        antInclude: "*/.txt"
      steps:
        - marshal:
            zipFile: {}
        - to:
            uri: file:output/directory
```

If there is no incoming `CamelFileName` message header, (for example, if the file component is not the consumer), then the message ID is used by default. Since the message ID is normally a unique generated ID, you will end up with filenames like `ID-MACHINENAME-2443-1211718892437-1-0.zip`. If you want to override this behavior, then you can set the value of the `CamelFileName` header explicitly in your route:

**Java**

```java
from("direct:start")
    .setHeader(Exchange.FILE_NAME, constant("report.txt"))
    .marshal().zipFile()
    .to("file:output/directory");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <setHeader name="CamelFileName">
        <constant>report.txt</constant>
    </setHeader>
    <marshal>
        <zipFile/>
    </marshal>
    <to uri="file:output/directory"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelFileName
            expression:
              constant:
                expression: report.txt
        - marshal:
            zipFile: {}
        - to:
            uri: file:output/directory
```

This route would result in a Zip file named "report.txt.zip" in the output directory, containing a single Zip entry named "report.txt".

## Unmarshal

In this example we unmarshal a Zip file payload from an ActiveMQ queue called MY\_QUEUE to its original format, and write it to the `outbox` directory. The outgoing `CamelFileName` message header is set to the name of the Zip entry, without its path.

**Java**

```java
from("activemq:queue:MY_QUEUE")
    .unmarshal().zipFile()
    .to("file:outbox");
```

**XML**

```xml
<route>
    <from uri="activemq:queue:MY_QUEUE"/>
    <unmarshal>
        <zipFile/>
    </unmarshal>
    <to uri="file:outbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:queue:MY_QUEUE
      steps:
        - unmarshal:
            zipFile: {}
        - to:
            uri: file:outbox
```

This works for a Zip file with one file entry only: a Zip file with more file entries fails with an `IllegalStateException`. To read a Zip file with several entries, set the `usingIterator` option to `true`, and split the result with the Split EIP in streaming mode. Each entry then becomes a message of its own:

**Java**

```java
ZipFileDataFormat zipFile = new ZipFileDataFormat();
zipFile.setUsingIterator(true);

from("file:inbox")
    .unmarshal(zipFile)
    .split(bodyAs(Iterator.class)).streaming()
        .to("file:outbox")
    .end();
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <unmarshal>
        <zipFile usingIterator="true"/>
    </unmarshal>
    <split streaming="true">
        <simple>${body}</simple>
        <to uri="file:outbox"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - unmarshal:
            zipFile:
              usingIterator: true
        - split:
            expression:
              simple:
                expression: "${body}"
            streaming: true
            steps:
              - to:
                  uri: file:outbox
```

Each split message has:

-   the content of the entry as its body, an `InputStream`. The entry is binary data, so convert it to a `String` only when you know it is text.
    
-   the name of the entry, without its path, in the `CamelFileName` header. The `file:outbox` endpoint above writes all the entries into `outbox`, without their folders.
    
-   the full name of the entry, with its path, in the `zipFileName` header.
    
-   the size of the entry in the `CamelFileLength` header.
    

The folder entries of the Zip file are skipped, unless you set `allowEmptyDirectory` to `true`: then a folder entry is a message with an empty body.

Or you can use the `ZipSplitter` as an expression for the splitter directly, which gives the same messages:

_Java-only: Java ZipSplitter class_

```java
from("file:inbox")
    .split(new ZipSplitter()).streaming()
        .to("file:outbox")
    .end();
```

> **Important**
> You **cannot** use ZipSplitter in _parallel_ mode with the splitter.

## Encryption

When a password is set, with the `password` option or the `CamelZipFilePassword` header, the data format writes a password-protected zip file on marshal, and reads one on unmarshal. Without a password (neither the option nor the header), nothing changes: zip files are written without encryption, and reading an encrypted zip file fails. An empty password fails too, rather than writing a zip file without encryption.

Zip encryption protects the content of the file entries only: the entry names (including the folders written with `preservePathElements`), sizes and timestamps can be read without the password.

The `encryptionMethod` option selects how the entry is encrypted on marshal:

-   `AES` (default): WinZip AES encryption, with a key strength of 256 bits, or 128 bits with `aesKeyStrength=128`.
    
-   `ZIP_STANDARD`: the legacy ZIP encryption (ZipCrypto). It is weak and can be broken; use it only when the receiver cannot read AES.
    

An unsupported value of `encryptionMethod` or `aesKeyStrength` fails when the route starts, also when no password is set and when the data format only unmarshals.

On unmarshal, the method and the key strength are detected from the zip file: AES-128, AES-192 and AES-256 and ZipCrypto entries can be read, also with `usingIterator`, and `maxDecompressedSize` still applies. The PKWARE strong encryption is not supported.

With a password, a file entry that is not encrypted fails with an `IllegalStateException`: anyone can write a zip file without the password, so the password makes sure the content was encrypted with it, also for an entry added to an encrypted zip file. To read zip files with and without encryption with the same route, set `allowUnencrypted=true` (folder entries are never encrypted, and are not checked).

A wrong password fails the exchange with a `net.lingala.zip4j.exception.ZipException` of type `WRONG_PASSWORD` (with `usingIterator`, as the cause of a `RuntimeCamelException` raised while splitting). Its message tells where the password comes from, the `CamelZipFilePassword` header or the `password` option, but not the password. As ZipCrypto checks a password with only one check byte, a wrong password with `ZIP_STANDARD` is sometimes detected only at the end of the entry, as a checksum mismatch or as data that cannot be decompressed, reported with the same exception. AES checks a password with a 2-byte verifier, so about 1 in 65536 wrong passwords passes it: such a password fails at the end of the entry, where the authentication code of its data does not match, or earlier when what it decrypts to cannot be decompressed. An AES entry whose encrypted data was changed fails in the same way, so both are reported with the same `WRONG_PASSWORD` exception, which says "wrong password, or damaged data". Data that is not a zip file, an empty file, and a damaged or truncated zip file fail with an `IllegalStateException`. With a password, the zip file must end with its end of central directory record (and its comment): bytes appended after it fail with an `IllegalStateException` too, where they are ignored without a password. With `usingIterator`, the entries before the damaged one have already been split when the exchange fails.

> **Note**
> AES encrypted zip files can be opened with 7-Zip, WinZip and other tools that support the WinZip AES encryption, but not with Info-ZIP `unzip` 6.0, the `unzip` command of most Linux distributions and of macOS.

Keep the password out of the route: use a property placeholder, which can also be resolved from a vault, such as `{{aws:zip-password}}`. The data format does not log the password, but a `CamelZipFilePassword` header can be seen by tracing, and by log steps that show the headers, until the data format removes it.

**Java**

```java
from("file:input/directory")
    .marshal(dataFormat().zipFile().password("{{zip.password}}").end())
    .to("sftp:partner@example.com/upload");
```

**XML**

```xml
<route>
    <from uri="file:input/directory"/>
    <marshal>
        <zipFile password="{{zip.password}}"/>
    </marshal>
    <to uri="sftp:partner@example.com/upload"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:input/directory
      steps:
        - marshal:
            zipFile:
              password: "{{zip.password}}"
        - to:
            uri: sftp:partner@example.com/upload
```

To read an encrypted zip file with several entries, combine the password with `usingIterator`:

**Java**

```java
from("file:inbox")
    .unmarshal(dataFormat().zipFile().password("{{zip.password}}").usingIterator(true).end())
    .split(bodyAs(Iterator.class)).streaming()
        .to("file:outbox");
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <unmarshal>
        <zipFile password="{{zip.password}}" usingIterator="true"/>
    </unmarshal>
    <split streaming="true">
        <simple>${body}</simple>
        <to uri="file:outbox"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - unmarshal:
            zipFile:
              password: "{{zip.password}}"
              usingIterator: true
        - split:
            expression:
              simple:
                expression: "${body}"
            streaming: true
            steps:
              - to:
                  uri: file:outbox
```

The password can also be set per exchange with the `CamelZipFilePassword` header, which takes precedence over the `password` option. The data format removes the header from the message when it reads it, so that the password does not travel to the next endpoint. The header stays on the message when the data format does not run (a null body with `allowNullBody`), and on copies of the message made before, such as by a wire tap or a multicast.

> **Warning**
> Whoever can set the `CamelZipFilePassword` header chooses the password: on marshal, the key the zip file is encrypted with. Set it only from route code, not from data of an untrusted sender. Consumers that take headers from outside, such as HTTP or JMS, drop the `Camel*` headers they receive with their default header filter strategy; a custom strategy, or the `ClassicJmsHeaderFilterStrategy` of camel-jms, lets them in.

The `ZipSplitter` expression and the `ZipAggregationStrategy` do not support encryption. The split messages of the `ZipSplitter`, as those of `usingIterator`, do not get the `CamelZipFilePassword` header.

## Aggregate

> **Note**
> Please note that this aggregation strategy requires eager completion check to work properly.

In this example, we aggregate all text files found in the input directory into a single Zip file that is stored in the output directory.

_Java-only: Java ZipAggregationStrategy class_

```java
from("file:input/directory?antInclude=*/.txt")
    .aggregate(constant(true), new ZipAggregationStrategy())
        .completionFromBatchConsumer().eagerCheckCompletion()
        .to("file:output/directory");
```

The outgoing `CamelFileName` message header is created using java.io.File.createTempFile, with the ".zip" suffix. If you want to override this behavior, then you can set the value of the `CamelFileName` header explicitly in your route:

_Java-only: Java ZipAggregationStrategy class_

```java
from("file:input/directory?antInclude=*/.txt")
    .aggregate(constant(true), new ZipAggregationStrategy())
        .completionFromBatchConsumer().eagerCheckCompletion()
        .setHeader(Exchange.FILE_NAME, constant("reports.zip"))
        .to("file:output/directory");
```

When the zip file already has an entry with the same name, for example two files `orders.csv` from different folders of a recursive file consumer, the later entry is added with a number before its extension (`orders (1).csv`, `orders (2).csv`, …​), so no content is lost. Use `preserveFolderStructure` to keep the folders in the entry names.