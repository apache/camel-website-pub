# Convert Body To

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Converts the message body to another Java type, with the [type converters](../../../manual/type-converter.md) of Camel. To turn JSON or XML into a Java object, use [Unmarshal](unmarshal-eip.md).

## Example

A file is not read before something needs its content. This reads it into memory as text:

**Java**

```java
from("file:inbox")
    .convertBodyTo(String.class)
    .log("The file content: ${body}");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <convertBodyTo type="String"/>
  <log message="The file content: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - convertBodyTo:
            type: String
        - log:
            message: "The file content: ${body}"
```

This is also useful for a stream, which can only be read once. See [Stream Caching](../../../manual/stream-caching.md).

 
| `type` | What it means |
| --- | --- |
| `String`, `byte[]`, `int`, `Integer`, `long`, `boolean` and other basic types | The short name is enough |
| `java.io.InputStream`, `org.w3c.dom.Document`, `com.acme.Order` | All other classes need the full name |

## When the Conversion Is Not Possible

The message fails with an `InvalidPayloadException`, such as when the body `abc` should be an `Integer`, or when there is no type converter for the two types. A body that is `null` stays `null`.

> **Caution**
> With `mandatory=false`, the body is `null` when there is no type converter, and the route goes on. The old body is lost.

## Characters That Look Wrong

When letters such as `é` look wrong, the bytes were read with the wrong character set. The default is UTF-8, or the header or exchange property `CamelCharsetName`. Set another one for this step with `charset`:

 
| Conversion | What `charset` means |
| --- | --- |
| From bytes to text, such as a file to `String` | How the bytes were written |
| From text to bytes, such as `String` to `byte[]` | How to write the bytes |

This reads files that are UTF-8, and writes them as ISO-8859-1:

**Java**

```java
from("file:inbox")
    .convertBodyTo(String.class, "UTF-8")
    .convertBodyTo(byte[].class, "ISO-8859-1")
    .to("file:outbox");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <convertBodyTo type="String" charset="UTF-8"/>
  <convertBodyTo type="byte[]" charset="ISO-8859-1"/>
  <to uri="file:outbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - convertBodyTo:
            type: String
            charset: UTF-8
        - convertBodyTo:
            type: "byte[]"
            charset: ISO-8859-1
        - to:
            uri: file:outbox
```

When the `file` endpoint has the option `charset`, this one is used to read the file.

> **Warning**
> Never convert an image, a zip file or an Excel file to `String`. It is not text in any character set, and the file is broken after it. Keep it as `byte[]` or `InputStream`.

## Options

The Convert Body To eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **type** | **Required** The java type to convert to. |  | String |
| **mandatory** | Whether the conversion is mandatory. If mandatory and conversion is not possible, a NoTypeConversionAvailableException is thrown. Setting this to false means null may be returned if conversion is not possible. | true | Boolean |
| **charset** | To use a specific charset when converting. |  | String |

## Message Body

The message body at each side of the Convert Body To EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unknown` | An object of the type the type option names; null when there is no conversion and mandatory is false.
With `type` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).