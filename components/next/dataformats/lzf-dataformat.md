# LZF Deflate Compression

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The LZF [Data Format](../../../manual/data-format.md) is a message compression and decompression format. It uses the LZF deflate algorithm. Messages marshalled using LZF compression can be unmarshalled using LZF decompression just prior to being consumed at the endpoint. The compression capability is quite useful when you deal with large XML and text-based payloads or when you read messages previously compressed using LZF algorithm.

-   **Category**: Compression
-   **Use it as**: `lzf` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.17
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/lzf.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/lzf.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-lzf</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-lzf-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-lzf</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-lzf` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (1) | [Message Body](#_generated_body)

## Options

The LZF Deflate Compression dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **usingParallelCompression** (common) | `false` | `Boolean` | Whether to enable encoding (compress) using multiple processing cores. |

## Message Body

The message body at each side of the LZF Deflate Compression data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream` or `file` | The data to compress: text in the charset of the exchange, bytes, a stream or a file. |
| **Marshal output** | `stream`, as binary | The LZF data in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `bytes`, `stream` or `file`, as binary | LZF data, such as marshal gives, with or without usingParallelCompression. |
| **Unmarshal output** | `stream` | The decompressed data in the stream cache, or a byte array when stream caching is off. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Marshal

In this example, we marshal a regular text/XML payload to a compressed payload employing LZF compression format and send it an ActiveMQ queue called MY\_QUEUE.

**Java**

```java
from("direct:start").marshal().lzf().to("activemq:queue:MY_QUEUE");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <marshal><lzf/></marshal>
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
            lzf: {}
        - to:
            uri: activemq:queue:MY_QUEUE
```

## Unmarshal

In this example we unmarshal a LZF payload from an ActiveMQ queue called MY\_QUEUE to its original format, and forward it for processing to the `UnGZippedMessageProcessor`.

**Java**

```java
from("activemq:queue:MY_QUEUE").unmarshal().lzf().process(new UnCompressedMessageProcessor());
```

**XML**

```xml
<route>
  <from uri="activemq:queue:MY_QUEUE"/>
  <unmarshal><lzf/></unmarshal>
  <process ref="unCompressedMessageProcessor"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:queue:MY_QUEUE
      steps:
        - unmarshal:
            lzf: {}
        - process:
            ref: unCompressedMessageProcessor
```