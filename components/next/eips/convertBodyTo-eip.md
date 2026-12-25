# Convert Body To

The ConvertBodyTo EIP allows you to transform the message body to a different type.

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

> **Note**
> The type is a FQN class name (fully qualified), so for example `java.lang.String`, `com.foo.MyBean` etc. However, Camel has shorthand for common Java types, most noticeable `String` can be used instead of `java.lang.String`. You can also use `byte[]` for a byte array.

## Exchange properties

The Convert Body To eip has no exchange properties.

## Example

A common use-case is for converting the message body to a `String`:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file:inbox")
  .convertBodyTo(String.class)
  .log("The file content: ${body}");
```

```xml
<route>
  <from uri="file:inbox"/>
  <convertBodyTo type="String"/>
  <log message="The file content: ${body}"/>
</route>
```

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

## Converting with a charset

The `charset` option sets the character encoding for this conversion only. Camel restores the previous charset after the conversion, so it does not affect later steps. Without a charset, Camel uses the `CamelCharsetName` header or exchange property, or else UTF-8.

The charset means different things depending on the direction of the conversion:

-   From bytes to text, such as `byte[]` or `InputStream` to `String`, the charset is the encoding of the bytes.
    
-   From text to bytes, such as `String` to `byte[]`, the charset is the encoding of the bytes created.
    

A file consumer with the `charset` option set reads the file with that charset, and not with the charset of this EIP.

For example, to read a file as UTF-8 text and write it as ISO-8859-1:

-   Java
    
-   XML
    
-   YAML
    

```java
from("file:inbox")
  .convertBodyTo(String.class, "UTF-8")
  .convertBodyTo(byte[].class, "ISO-8859-1")
  .to("file:outbox");
```

```xml
<route>
  <from uri="file:inbox"/>
  <convertBodyTo type="String" charset="UTF-8"/>
  <convertBodyTo type="byte[]" charset="ISO-8859-1"/>
  <to uri="file:outbox"/>
</route>
```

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

Only convert text to `String`. Binary content, such as images, zip files or Excel files, is not text in any charset. Converting it to `String` and back to bytes changes the content and breaks the file. Keep such a body as `byte[]` or `InputStream`.