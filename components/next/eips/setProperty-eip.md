# Set Property

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An exchange property keeps a value next to the message, for as long as the exchange lives. Camel uses them for the state of the EIPs, such as `CamelSplitIndex`. For your own data, a [variable](setVariable-eip.md) is the better choice. See [Headers, exchange properties or variables](../../../manual/exchange.md#_headers_exchange_properties_or_variables).

> **Note**
> These are not the [property placeholders](../../../manual/using-propertyplaceholder.md) from `application.properties`.

## Example

This sets the property to a [constant](../languages/constant-language.md) value:

**Java**

```java
from("direct:a")
    .setProperty("myProperty", constant("test"))
    .to("direct:b");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <setProperty name="myProperty">
        <constant>test</constant>
    </setProperty>
    <to uri="direct:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - setProperty:
            name: myProperty
            expression:
              constant:
                expression: test
        - to:
            uri: direct:b
```

### Setting an exchange property from another exchange property

You can also set an exchange property with the value from another exchange property.

In the example, we set the exchange property foo with the value from an existing exchange property named bar.

**Java**

```java
from("direct:a")
    .setProperty("foo", exchangeProperty("bar"))
    .to("direct:b");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <setProperty name="foo">
        <exchangeProperty>bar</exchangeProperty>
    </setProperty>
    <to uri="direct:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - setProperty:
            name: foo
            expression:
              exchangeProperty:
                expression: bar
        - to:
            uri: direct:b
```

### Setting an exchange property with the current message body

It is also possible to set an exchange property with a value from anything on the `Exchange` such as the message body, where we use the [Simple](../../4.22.x/languages/simple-language.md) language to refer to the message body:

**Java**

```java
from("direct:a")
    .setProperty("myBody", simple("${body}"))
    .to("direct:b");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <setProperty name="myBody">
        <simple>${body}</simple>
    </setProperty>
    <to uri="direct:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - setProperty:
            name: myBody
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: direct:b
```

## Options

The Set Property eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **name** | **Required** Name of exchange property to set a new value. The simple language can be used to define a dynamic evaluated property name. Otherwise a constant name will be used. |  | String |
| **expression** | **Required** The expression whose result is used as the exchange property value. |  | ExpressionDefinition |

## Message Body

The message body at each side of the Set Property EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Sets an exchange property: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).