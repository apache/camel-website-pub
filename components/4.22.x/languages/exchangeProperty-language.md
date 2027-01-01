# ExchangeProperty

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 2.0**

The ExchangeProperty Expression Language allows you to extract values of named exchange properties.

## Exchange Property Options

The ExchangeProperty language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |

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

## Dependencies

The ExchangeProperty language is part of **camel-core**.