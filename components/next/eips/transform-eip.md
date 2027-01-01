# Transform

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Transform replaces the body of the message with the result of an [expression](../../../manual/expression.md). The headers stay as they are. It is one way to write a [Message Translator](message-translator.md) from the [EIP patterns](enterprise-integration-patterns.md).

![A translator receives an incoming message and sends on the same data in another format](_images/eip/MessageTranslator.gif)

## Example

This route puts Hello before the text in the body:

**Java**

```java
from("direct:cheese")
    .transform(simple("Hello ${body}"))
    .to("log:hello");
```

**XML**

```xml
<route>
    <from uri="direct:cheese"/>
    <transform>
        <simple>Hello ${body}</simple>
    </transform>
    <to uri="log:hello"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:cheese
      steps:
        - transform:
            expression:
              simple:
                expression: "Hello ${body}"
        - to:
            uri: log:hello
```

## Transform or Set Body?

In a route, both do the same. Most people use Set Body, as the name says what it does, and it goes well with [Set Header](setHeader-eip.md) and [Set Variable](setVariable-eip.md).

## Other Ways to Change the Message

 
| Use | To |
| --- | --- |
| [Set Body](setBody-eip.md), [Transform](#) | Set the body with one expression, in Simple, Groovy, JQ, XPath and so on |
| [Data formats](../../../manual/data-format.md) with [Marshal](marshal-eip.md) and [Unmarshal](unmarshal-eip.md) | Go from JSON, XML, CSV or Avro to Java objects, and back |
| [Templates](../../../manual/template-engines.md), such as [Freemarker](../freemarker-component.md), and [XSLT](../xslt-component.md) | Write a text or an XML document with values of the message in it |
| A [bean](../../../manual/bean-integration.md) or a [Processor](../../../manual/processor.md) | Do it in Java |
| [Transform Data Type](transformDataType-eip.md) | Go from one named data type to another |

## Options

The Transform eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression whose result replaces the message body. |  | ExpressionDefinition |

## Message Body

The message body at each side of the Transform EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | what its expression reads | 
 |
| **EIP output** | the result of its expression | The result of the expression, in the language of the expression. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).