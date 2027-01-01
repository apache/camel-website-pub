# Tar File

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Tar File Data Format is a message archiving format. Messages can be marshalled to Tar Files containing a single entry, and Tar Files containing a single entry can be unmarshalled to the original file contents. The Tar File is not compressed: for a `.tar.gz`, marshal it with the [gzipDeflater](gzipDeflater-dataformat.md) data format as well.

There is also an aggregation strategy that can aggregate multiple messages into a single Tar File.

-   **Category**: File, Compression
-   **Use it as**: `tarFile` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.16
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/tarfile.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/tarfile.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-tarfile</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-tarfile-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-tarfile</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-tarfile` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (4) | [Message Body](#_generated_body)

## TarFile Options

The Tar File dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **usingIterator** (common) | `false` | `Boolean` | Whether to use an iterator to split tar entries when the tar file has more than one entry, for use with the splitter EIP in streaming mode. |
| **allowEmptyDirectory** (common) | `false` | `Boolean` | Whether to allow getting the iterator even if the directory is empty, when the tar file has more than one entry. |
| **preservePathElements** (common) | `false` | `Boolean` | Whether to preserve path elements when the file name contains path elements in the tar file. |
| **maxDecompressedSize** (advanced) | `1073741824` | `Integer` | The maximum decompressed size of a tar file (in bytes). An IOException is thrown if the decompressed size exceeds this amount. Set to -1 to disable. |

## Message Body

The message body at each side of the Tar File data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream` or `file` | The content of the one entry: text, bytes, a stream or a file. The entry size is taken from the content, not from the CamelFileLength header. |
| **Marshal output** | `stream`, as binary | The tar file, not compressed, in the stream cache, or a byte array when stream caching is off. The CamelFileName header is the entry name with .tar. |
| **Unmarshal input** | `bytes`, `stream` or `file`, as binary | A tar file with one entry, or with several when usingIterator. A .tar.gz is unmarshalled with gzipDeflater first. |
| **Unmarshal output** | `stream` | 
The content of the one file in the stream cache, or a byte array when stream caching is off; folder entries are skipped, and a tar with more files fails. With usingIterator, an Iterator for the split EIP: of messages with the content of one file each, in a stream cache.

-   With `usingIterator=true`: `iterator` (`org.apache.camel.dataformat.tarfile.TarIterator`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Marshal

In this example, we marshal a regular text/XML payload to a Tar File payload, and send it to an ActiveMQ queue called MY\_QUEUE.

**Java**

```java
from("direct:start")
    .marshal().tarFile()
    .to("activemq:queue:MY_QUEUE");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <marshal>
        <tarFile/>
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
            tarFile: {}
        - to:
            uri: activemq:queue:MY_QUEUE
```

The name of the Tar entry inside the created Tar File is based on the incoming `CamelFileName` message header, which is the standard message header used by the file component. Additionally, the outgoing `CamelFileName` message header is automatically set to the file name of the incoming `CamelFileName` message header, without its path, with the ".tar" suffix. So, for example, if the following route finds a file named "test.txt" in the input directory, the output will be a Tar File named "test.txt.tar" containing a single Tar entry named "test.txt":

**Java**

```java
from("file:input/directory?antInclude=*/.txt")
    .marshal().tarFile()
    .to("file:output/directory");
```

**XML**

```xml
<route>
    <from uri="file:input/directory?antInclude=*/.txt"/>
    <marshal>
        <tarFile/>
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
            tarFile: {}
        - to:
            uri: file:output/directory
```

If there is no incoming `CamelFileName` message header (for example, if the file component is not the consumer), then the message ID is used by default, and since the message ID is normally a unique generated ID, you will end up with filenames like `ID-MACHINENAME-2443-1211718892437-1-0.tar`. If you want to override this behavior, then you can set the value of the `CamelFileName` header explicitly in your route:

**Java**

```java
from("direct:start")
    .setHeader(Exchange.FILE_NAME, constant("report.txt"))
    .marshal().tarFile()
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
        <tarFile/>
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
            tarFile: {}
        - to:
            uri: file:output/directory
```

This route would result in a Tar File named "report.txt.tar" in the output directory, containing a single Tar entry named "report.txt".

## Unmarshal

In this example we unmarshal a Tar File payload from an ActiveMQ queue called MY\_QUEUE to its original format, and write it to the `outbox` directory. The outgoing `CamelFileName` message header is set to the name of the Tar entry, without its path.

**Java**

```java
from("activemq:queue:MY_QUEUE")
    .unmarshal().tarFile()
    .to("file:outbox");
```

**XML**

```xml
<route>
    <from uri="activemq:queue:MY_QUEUE"/>
    <unmarshal>
        <tarFile/>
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
            tarFile: {}
        - to:
            uri: file:outbox
```

This works for a Tar File with one file entry only: a Tar File with more file entries fails with an `IllegalStateException`. To read a Tar File with several entries, set the `usingIterator` option to `true`, and split the result with the Split EIP in streaming mode. Each entry then becomes a message of its own:

**Java**

```java
TarFileDataFormat tarFile = new TarFileDataFormat();
tarFile.setUsingIterator(true);

from("file:inbox")
    .unmarshal(tarFile)
    .split(bodyAs(Iterator.class)).streaming()
        .to("file:outbox")
    .end();
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <unmarshal>
        <tarFile usingIterator="true"/>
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
            tarFile:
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
    
-   the full name of the entry, with its path, in the `CamelTarFileEntryName` header.
    
-   the size of the entry in the `CamelFileLength` header.
    

The folder entries of the Tar File are skipped, unless you set `allowEmptyDirectory` to `true`: then a folder entry is a message with an empty body.

Or you can use the `TarSplitter` as an expression for the splitter directly, which gives the same messages:

_Java-only: Java TarSplitter class_

```java
from("file:inbox")
    .split(new TarSplitter()).streaming()
        .to("file:outbox")
    .end();
```

> **Important**
> You cannot use TarSplitter in _parallel_ mode with the splitter.

## Aggregate

> **Note**
> Please note that this aggregation strategy requires eager completion check to work properly.

In this example, we aggregate all text files found in the input directory into a single Tar File that is stored in the output directory.

_Java-only: Java TarAggregationStrategy class_

```java
   from("file:input/directory?antInclude=*/.txt")
     .aggregate(new TarAggregationStrategy())
       .constant(true)
       .completionFromBatchConsumer()
       .eagerCheckCompletion()
   .to("file:output/directory");
```

The outgoing `CamelFileName` message header is created using java.io.File.createTempFile, with the ".tar" suffix. If you want to override this behavior, then you can set the value of the `CamelFileName` header explicitly in your route:

_Java-only: Java TarAggregationStrategy class_

```java
   from("file:input/directory?antInclude=*/.txt")
     .aggregate(new TarAggregationStrategy())
       .constant(true)
       .completionFromBatchConsumer()
       .eagerCheckCompletion()
     .setHeader(Exchange.FILE_NAME, constant("reports.tar"))
   .to("file:output/directory");
```