# Zip Deflater

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Zip Deflater Data Format is a message compression and decompression format. Messages marshaled using Zip compression can be unmarshalled using Zip decompression just prior to being consumed at the endpoint. The compression capability is quite useful when you deal with large XML and Text based payloads. It facilitates more optimal use of network bandwidth while incurring a small cost to compress and decompress payloads at the endpoint.

> **Note**
> This dataformat is not for working with zip files such as uncompressing and building zip files. Instead, use the [zipfile](zipFile-dataformat.md) dataformat.

-   **Category**: Compression
-   **Use it as**: `zipDeflater` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.12
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/zip-deflater.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/zip-deflater.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-zip-deflater</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-zip-deflater-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-zip-deflater</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-zip-deflater` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (2) | [Message Body](#_generated_body)

## Options

The Zip Deflater dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **compressionLevel** (common) | `-1` | `Enum` | 
Compression level to use (0-9). -1 is default compression, 0 is no compression, and 9 is the best compression.

Enum values:

-   \-1
    
-   0
    
-   1
    
-   2
    
-   3
    
-   4
    
-   5
    
-   6
    
-   7
    
-   8
    
-   9
    





 |
| **maxDecompressedSize** (advanced) | `1073741824` | `Integer` | Set the maximum decompressed size of the data (in bytes). The default value if not specified corresponds to 1 gigabyte. An IOException is thrown if the decompressed size exceeds this amount. Set to -1 to disable setting a maximum decompressed size. |

## Message Body

The message body at each side of the Zip Deflater data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream` or `file` | The data to compress: text in the charset of the exchange, bytes, a stream or a file. |
| **Marshal output** | `stream`, as binary | The deflate data in the zlib format, not a zip file, in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `bytes`, `stream` or `file`, as binary | Deflate data in the zlib format, such as marshal gives with any compressionLevel. |
| **Unmarshal output** | `stream` | The decompressed data in the stream cache, or a byte array when stream caching is off. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Marshal

In this example we marshal a regular text/XML payload to a compressed payload employing zip compression `Deflater.BEST_COMPRESSION` and send it an ActiveMQ queue called MY\_QUEUE.

_Java-only: specifying compression level via Java constant_

```java
from("direct:start").marshal().zipDeflater(Deflater.BEST_COMPRESSION).to("activemq:queue:MY_QUEUE");
```

Alternatively, if you would like to use the default setting, you could send it as

**Java**

```java
from("direct:start").marshal().zipDeflater().to("activemq:queue:MY_QUEUE");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <marshal><zipDeflater/></marshal>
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
            zipDeflater: {}
        - to:
            uri: activemq:queue:MY_QUEUE
```

## Unmarshal

In this example, we unmarshal a zipped payload from an ActiveMQ queue called MY\_QUEUE to its original format, and write it to the `outbox` directory. Unmarshal reads the data of any compression level, so the level of the marshal does not need to be set.

**Java**

```java
from("activemq:queue:MY_QUEUE").unmarshal().zipDeflater().to("file:outbox");
```

**XML**

```xml
<route>
  <from uri="activemq:queue:MY_QUEUE"/>
  <unmarshal><zipDeflater/></unmarshal>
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
            zipDeflater: {}
        - to:
            uri: file:outbox
```