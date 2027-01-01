# Transform Data Type

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Change a message from one named data type to another, such as from the order of a partner to your own order. The route says only which types. How it is done is in a [Transformer](../../../manual/transformer.md), which you declare once for all routes.

## Example

A partner sends orders with other field names. The transformer calls a route that changes them:

**Java**

```java
transformer()
    .fromType("json:PartnerOrder")
    .toType("json:Order")
    .withUri("direct:partner-to-order");

from("direct:orders")
    .transformDataType("json:PartnerOrder", "json:Order")
    .log("${body}");

from("direct:partner-to-order")
    .setBody().jq("{id: .orderNumber, amount: .price}");
```

**XML**

```xml
<camel>
  <transformers>
    <endpointTransformer uri="direct:partner-to-order" fromType="json:PartnerOrder" toType="json:Order"/>
  </transformers>

  <route>
    <from uri="direct:orders"/>
    <transformDataType fromType="json:PartnerOrder" toType="json:Order"/>
    <log message="${body}"/>
  </route>

  <route>
    <from uri="direct:partner-to-order"/>
    <setBody>
      <jq>{id: .orderNumber, amount: .price}</jq>
    </setBody>
  </route>
</camel>
```

**YAML**

```yaml
- transformers:
    endpointTransformer:
      uri: direct:partner-to-order
      fromType: json:PartnerOrder
      toType: json:Order
- route:
    from:
      uri: direct:orders
      steps:
        - transformDataType:
            fromType: json:PartnerOrder
            toType: json:Order
        - log:
            message: "${body}"
- route:
    from:
      uri: direct:partner-to-order
      steps:
        - setBody:
            expression:
              jq:
                expression: "{id: .orderNumber, amount: .price}"
```

 
| Before | After |
| --- | --- |
| `{"orderNumber": "ORD-1001", "price": 50}` | `{"id": "ORD-1001", "amount": 50}` |

The names of the types are your own. The part before the colon is the format, and the part after it the name. See [Data types](../../../manual/transformer.md#_data_type_format).

> **Warning**
> There must be a transformer for the types. If not, the route does not start, and the error is `No transformer from: json:PartnerOrder to:json:Order`.

## Use a Transformer of Camel

Camel has transformers of its own. This one writes the body as JSON, and sets the header `Content-Type`:

**Java**

```java
from("direct:orders")
    .transformDataType("application-json")
    .to("http:example.com/orders");
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <transformDataType toType="application-json"/>
  <to uri="http:example.com/orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - transformDataType:
            toType: application-json
        - to:
            uri: http:example.com/orders
```

It needs `camel-jackson`. To see all of them, run `camel catalog transformer` with the Camel CLI, or see [Ready-made transformers](../../../manual/transformer.md#_ready_made_transformers).

## Which One to Use

 
| Use | When |
| --- | --- |
| Transform Data Type | The type changes at one step in the middle of a route |
| `inputType` and `outputType`, see [Transformer](../../../manual/transformer.md#_example) | The route takes or returns a type, and Camel changes the message when it has another one |
| [Transform](transform-eip.md), [Set Body](setBody-eip.md) | One route needs it, and one expression is enough |
| [Message Translator](message-translator.md) | You want to see all ways to change a message |

## Options

The Transform Data Type eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **fromType** | The source data type URN in the format 'scheme:name' (e.g. 'java:com.example.MyClass'). If not specified, the current message body type is used. |  | String |
| **toType** | **Required** The target data type URN in the format 'scheme:name' (e.g. 'json:JsonOrder') that the message body should be transformed into. |  | String |

## Message Body

The message body at each side of the Transform Data Type EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | what its data type transformer transforms | 
 |
| **EIP output** | what its data type transformer makes | What the data type transformer of toType makes. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).