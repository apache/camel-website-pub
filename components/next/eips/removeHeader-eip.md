# Remove Header

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Removes one header of the message. To remove all headers that match a pattern, use [Remove Headers](removeHeaders-eip.md).

## Example

**Java**

```java
from("seda:b")
    .removeHeader("myHeader")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <removeHeader name="myHeader"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - removeHeader:
            name: myHeader
        - to:
            uri: mock:result
```

Upper and lower case do not matter. When there is no such header, nothing happens.

Related: [Remove Header](#), [Remove Headers](removeHeaders-eip.md), [Remove Property](removeProperty-eip.md), [Remove Properties](removeProperties-eip.md) and [Remove Variable](removeVariable-eip.md).

## Options

The Remove Header eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **name** | **Required** Name of header to remove. |  | String |

## Message Body

The message body at each side of the Remove Header EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Removes a header: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).