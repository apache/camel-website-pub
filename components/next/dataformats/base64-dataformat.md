# Base64

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Base64 data format is used for base64 encoding and decoding.

-   **Category**: Encoding
-   **Use it as**: `base64` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 2.11
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/base64.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/base64.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-base64</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-base64-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-base64</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-base64` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (3) | [Message Body](#_generated_body)

## Options

The Base64 dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **lineLength** (common) | `76` | `Integer` | To specific a maximum line length for the encoded data. By default 76 is used. |
| **lineSeparator** (advanced) |  | `String` | The line separators to use. By default \\r\\n is used. |
| **urlSafe** (advanced) | `false` | `Boolean` | Instead of emitting + and / we emit - and \_ respectively. urlSafe is only applied to encode operations. Decoding seamlessly handles both modes. |

## Message Body

The message body at each side of the Base64 data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream` or `file` | The bytes to encode: text in the charset of the exchange, bytes, a stream or a file. |
| **Marshal output** | `stream`, as text | The Base64 text in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as text | 
 |
| **Unmarshal output** | `stream` | The decoded bytes in the stream cache, or a byte array when stream caching is off. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

In XML, define a data format with its options once in `dataFormats`:

_XML-only: a data format to use in several routes_

```xml
<camel>
  <dataFormats>
    <!-- for a newline character (\n), use the HTML entity notation coupled with the ASCII code. -->
    <base64 id="base64withNewLine" lineSeparator="&#10;"/>
    <base64 id="base64withLineLength64" lineLength="64"/>
  </dataFormats>
</camel>
```

Then you can use it later by its reference:

**Java**

```java
from("direct:startEncode")
    .marshal("base64withLineLength64")
    .to("mock:result");
```

**XML**

```xml
<route>
     <from uri="direct:startEncode" />
     <marshal>
       <custom ref="base64withLineLength64" />
     </marshal>
     <to uri="mock:result" />
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:startEncode
      steps:
        - marshal:
            custom:
              ref: base64withLineLength64
        - to:
            uri: mock:result
```

Most of the time, you won’t need to declare the data format if you use the default options. In that case, you can declare the data format inline as shown below.

## Marshal

In this example, we marshal the file content to a base64 object.

**Java**

```java
from("file://data.bin")
    .marshal().base64()
    .to("jms://myqueue");
```

**XML**

```xml
<route>
  <from uri="file://data.bin"/>
  <marshal>
    <base64/>
  </marshal>
  <to uri="jms://myqueue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file://data.bin
      steps:
        - marshal:
            base64: {}
        - to:
            uri: jms://myqueue
```

## Unmarshal

In this example, we unmarshal the payload from the JMS queue to the decoded bytes in a stream cache, before its processed by the `newOrder` processor.

**Java**

```java
from("jms://queue/order")
    .unmarshal().base64()
    .process("newOrder");
```

**XML**

```xml
<route>
  <from uri="jms://queue/order"/>
  <unmarshal>
    <base64/>
  </unmarshal>
  <to uri="bean:newOrder"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms://queue/order
      steps:
        - unmarshal:
            base64: {}
        - to:
            uri: bean:newOrder
```

## Decoding a property value

camel-base64 also adds the `base64` [property placeholder function](../../../manual/property-placeholder-functions.md), which decodes a Base64 value. Camel finds the function when camel-base64 is on the classpath.

-   `{{base64:my.key}}` looks up the property `my.key` and decodes its value.
    
-   `{{base64:decode:Q2FtZWw=}}` decodes the value as it is written (here to `Camel`).
    
-   `{{base64:?my.key}}` is an [optional](../../../manual/using-propertyplaceholder.md#_using_optional_property_placeholders) placeholder, for a property that may be missing.
    

The decoded bytes are returned as text, in the default charset of the JVM.

For example, with the password stored Base64 encoded in `application.properties`:

```properties
my.password = c2VjcmV0
```

The endpoint gets the decoded password (`secret`):

**Java**

```java
from("direct:start")
    .to("ftp://scott@myserver?password={{base64:my.password}}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="ftp://scott@myserver?password={{base64:my.password}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "ftp://scott@myserver"
            parameters:
              password: "{{base64:my.password}}"
```

The property can come from any source of the properties component, such as a [third party property source](../../../manual/using-propertyplaceholder.md#_using_third_party_property_sources) that reads the properties from a database table.