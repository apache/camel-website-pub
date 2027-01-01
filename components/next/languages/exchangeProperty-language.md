# ExchangeProperty

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The ExchangeProperty Expression Language allows you to extract values of named exchange properties.

-   **Category**: Core
-   **Use it as**: Expression or predicate: `exchangeProperty`
-   **Status**: Stable, since Camel 2.0
-   **Runtimes**: All: Camel Main, Spring Boot, Quarkus

The language is part of `camel-core`: there is nothing to add to your project.

Jump to: [Options](#_language_options) (2) | [Message Body](#_generated_body)

## Exchange Property Options

The ExchangeProperty language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

## Message Body

The message body at each side of the ExchangeProperty language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression result** | `unknown` | The value of the exchange property as it is, null when there is none. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Example

The `recipientList` EIP can utilize a exchangeProperty like:

**Java**

```java
from("direct:a").recipientList(exchangeProperty("myProperty"));
```

**XML**

```xml
<route>
  <from uri="direct:a" />
  <recipientList>
    <exchangeProperty>myProperty</exchangeProperty>
  </recipientList>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - recipientList:
            expression:
              exchangeProperty:
                expression: myProperty
```

In this case, the list of recipients are contained in the property 'myProperty'.