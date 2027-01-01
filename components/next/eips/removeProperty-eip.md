# Remove Property

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Removes one exchange property. To remove all that match a pattern, use [Remove Properties](removeProperties-eip.md).

## Example

**Java**

```java
from("seda:b")
    .removeProperty("myProperty")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <removeProperty name="myProperty"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - removeProperty:
            name: myProperty
        - to:
            uri: mock:result
```

When there is no such property, nothing happens.

Related: [Remove Header](removeHeader-eip.md), [Remove Headers](removeHeaders-eip.md), [Remove Property](#), [Remove Properties](removeProperties-eip.md) and [Remove Variable](removeVariable-eip.md).

## Options

The Remove Property eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **name** | **Required** Name of the exchange property to remove. |  | String |

## Message Body

The message body at each side of the Remove Property EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Removes an exchange property: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).