# Message Translator

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Two systems rarely use the same format. A message translator changes a message of the one into a message that the other understands. It is the [Message Translator](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageTranslator.html) from the [EIP patterns](enterprise-integration-patterns.md).

![A translator receives an incoming message and sends on the same data in another format](_images/eip/MessageTranslator.gif)

## What to Use

 
| From, and to | Use |
| --- | --- |
| JSON to other JSON | [jq](../languages/jq-language.md), [JSLT](../jslt-component.md), [DataSonnet](../languages/datasonnet-language.md) or [JSONata](../jsonata-component.md) |
| XML to other XML | [XSLT](../xslt-component.md) or [XQuery](../languages/xquery-language.md) |
| Text to objects, and back, such as CSV, JSON, XML or Avro | [Marshal](marshal-eip.md) and [Unmarshal](unmarshal-eip.md), with a [data format](../dataformats/index.md) |
| Values to a text, such as an e-mail | A [template engine](../../../manual/template-engines.md) such as Velocity or FreeMarker, or [Simple](../languages/simple-language.md) |
| An object to another object | A [bean](bean-eip.md), or [MapStruct](../mapstruct-component.md) |
| Only another Java type, such as a stream to a `String` | [Convert Body To](convertBodyTo-eip.md) |

## Example

A shop sends an order, but the warehouse has other names for the fields, and wants the total:

**Java**

```java
from("direct:order")
    .transform().jq("{ref: .orderId, total: ([.lines[].price] | add)}")
    .to("direct:warehouse");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <transform>
    <jq>{ref: .orderId, total: ([.lines[].price] | add)}</jq>
  </transform>
  <to uri="direct:warehouse"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - transform:
            expression:
              jq:
                expression: "{ref: .orderId, total: ([.lines[].price] | add)}"
        - to:
            uri: direct:warehouse
```

```json
{"orderId": 12, "lines": [{"item": "pen", "price": 2.5}, {"item": "book", "price": 20}]}
```

is then:

```json
{"ref": 12, "total": 22.5}
```

## With Your Own Java Code

A method of a [bean](bean-eip.md) gets the object, and returns the new one. It does not need any class of Camel, so you can test it alone:

_Java-only: a bean that translates an order_

```java
@BindToRegistry("translator")
public class OrderTranslator {

    public WarehouseOrder toWarehouse(ShopOrder order) {
        double total = order.lines().stream().mapToDouble(Line::price).sum();
        return new WarehouseOrder(order.orderId(), total);
    }
}
```

**Java**

```java
from("direct:order")
    .bean("translator", "toWarehouse")
    .to("direct:warehouse");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <bean ref="translator" method="toWarehouse"/>
  <to uri="direct:warehouse"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - bean:
            ref: translator
            method: toWarehouse
        - to:
            uri: direct:warehouse
```

When the code needs headers or other parts of the exchange, use a [Processor](../../../manual/processor.md).

## With a Template

For a longer text, use a template. Here, `mail.vm` is a file of [Velocity](../velocity-component.md) in the resources of your application, such as `Dear ${headers.name}, we have sent your order.`:

**Java**

```java
from("direct:sent")
    .to("velocity:mail.vm")
    .to("direct:mail");
```

**XML**

```xml
<route>
  <from uri="direct:sent"/>
  <to uri="velocity:mail.vm"/>
  <to uri="direct:mail"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:sent
      steps:
        - to:
            uri: velocity:mail.vm
        - to:
            uri: direct:mail
```