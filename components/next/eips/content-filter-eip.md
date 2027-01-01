# Content Filter

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A message often has more data than the next system needs or may see. A content filter removes the rest. It is the [Content Filter](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ContentFilter.html) from the [EIP patterns](enterprise-integration-patterns.md).

![A content filter receives a message with three parts and sends on a message with only one of them](_images/eip/ContentFilter.gif)

To drop whole messages, use [Filter](filter-eip.md) instead.

## What to Use

 
| To keep a part of | Use |
| --- | --- |
| JSON | [jq](../languages/jq-language.md), or [JSONPath](../languages/jsonpath-language.md) for a single value |
| XML | [XPath](../languages/xpath-language.md) for some elements, or [XSLT](../xslt-component.md) for a new document |
| Headers | [Remove Headers](removeHeaders-eip.md) |
| A Java object | A method of a [bean](bean-eip.md) |

## Example with JSON

The other system only needs the number and the city of a customer:

**Java**

```java
from("direct:customer")
    .transform().jq("{id: .id, city: .address.city}")
    .to("direct:statistics");
```

**XML**

```xml
<route>
  <from uri="direct:customer"/>
  <transform>
    <jq>{id: .id, city: .address.city}</jq>
  </transform>
  <to uri="direct:statistics"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:customer
      steps:
        - transform:
            expression:
              jq:
                expression: "{id: .id, city: .address.city}"
        - to:
            uri: direct:statistics
```

```json
{
  "id": 7,
  "name": "Ann",
  "email": "ann@acme.com",
  "address": {"street": "Main St", "city": "Oslo"}
}
```

is then:

```json
{"id": 7, "city": "Oslo"}
```

The `transform` changes the message for all steps after it. To keep the complete one for later, put it into a [variable](../../../manual/variables.md) first, or send a copy to another route with [Wire Tap](wireTap-eip.md).

## Example with XML

This keeps only the address of an order:

**Java**

```java
from("direct:order")
    .transform().xpath("/order/address")
    .convertBodyTo(String.class)
    .to("direct:shipping");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <transform>
    <xpath>/order/address</xpath>
  </transform>
  <convertBodyTo type="String"/>
  <to uri="direct:shipping"/>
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
              xpath:
                expression: /order/address
        - convertBodyTo:
            type: String
        - to:
            uri: direct:shipping
```

## Example with Java

A method gets the complete object, and returns the smaller one:

_Java-only: a bean that makes a smaller object_

```java
@BindToRegistry("customerFilter")
public class CustomerFilter {

    public CustomerCity onlyCity(Customer customer) {
        return new CustomerCity(customer.id(), customer.address().city());
    }
}
```

**Java**

```java
from("direct:customer")
    .bean("customerFilter", "onlyCity")
    .to("direct:statistics");
```

**XML**

```xml
<route>
  <from uri="direct:customer"/>
  <bean ref="customerFilter" method="onlyCity"/>
  <to uri="direct:statistics"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:customer
      steps:
        - bean:
            ref: customerFilter
            method: onlyCity
        - to:
            uri: direct:statistics
```