# Convert Variable To

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Converts a variable to another Java type, with the [type converters](../../../manual/type-converter.md) of Camel. For the body, use [Convert Body To](convertBodyTo-eip.md).

## Example

The variable `amount` is text. After this step, it is a number:

**Java**

```java
from("seda:foo")
    .convertVariableTo("amount", Integer.class)
    .log("The amount is ${variable.amount}");
```

**XML**

```xml
<route>
  <from uri="seda:foo"/>
  <convertVariableTo name="amount" type="Integer"/>
  <log message="The amount is ${variable.amount}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:foo
      steps:
        - convertVariableTo:
            name: amount
            type: Integer
        - log:
            message: "The amount is ${variable.amount}"
```

 
| `type` | What it means |
| --- | --- |
| `String`, `byte[]`, `int`, `Integer`, `long`, `boolean` and other basic types | The short name is enough |
| `java.io.InputStream`, `org.w3c.dom.Document`, `com.acme.Order` | All other classes need the full name |

When the conversion is not possible, the message fails. When there is no such variable, nothing happens.

## Keep the Old Variable

With `toName`, the result goes to another variable, and the old one stays:

**Java**

```java
from("seda:foo")
    .convertVariableTo("amount", "number", Integer.class)
    .log("The amount is ${variable.number}");
```

**XML**

```xml
<route>
  <from uri="seda:foo"/>
  <convertVariableTo name="amount" toName="number" type="Integer"/>
  <log message="The amount is ${variable.number}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:foo
      steps:
        - convertVariableTo:
            name: amount
            toName: number
            type: Integer
        - log:
            message: "The amount is ${variable.number}"
```

## A Name That Depends on the Message

The name can be a [Simple](../languages/simple-language.md) expression. Here, the variable `region` has the value `emea`, so the variable `emea` is converted:

**Java**

```java
from("seda:foo")
    .convertVariableTo("${variable.region}", String.class)
    .log("Order from EMEA: ${variable.emea}");
```

**XML**

```xml
<route>
  <from uri="seda:foo"/>
  <convertVariableTo name="${variable.region}" type="String"/>
  <log message="Order from EMEA: ${variable.emea}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:foo
      steps:
        - convertVariableTo:
            name: "${variable.region}"
            type: String
        - log:
            message: "Order from EMEA: ${variable.emea}"
```

## Options

The Convert Variable To eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **name** | **Required** Name of variable to convert its value. The simple language can be used to define a dynamic evaluated variable name. |  | String |
| **type** | **Required** The java type to convert to. |  | String |
| **toName** | To use another variable to store the result. By default, the result is stored in the same variable. |  | String |
| **mandatory** | Whether the conversion is mandatory. If mandatory and conversion is not possible, a NoTypeConversionAvailableException is thrown. Setting this to false means null may be returned if conversion is not possible. | true | Boolean |
| **charset** | To use a specific charset when converting. |  | String |

## Message Body

The message body at each side of the Convert Variable To EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Converts a variable: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).