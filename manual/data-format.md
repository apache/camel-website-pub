# Data Format

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A data format converts the message body: from text or bytes, such as JSON, CSV or Avro, to Java objects, and back.

![A data format converts the message body in both directions: marshal turns a Java object into bytes or text such as JSON, and unmarshal turns bytes or text back into a Java object.](_images/data-format-marshal-unmarshal.svg)

-   [Unmarshal](../components/4.22.x/eips/unmarshal-eip.md) reads text or bytes, and makes a Java object, or a `Map` or a `List`.
    
-   [Marshal](../components/4.22.x/eips/marshal-eip.md) writes a Java object as text or bytes.
    

## Example

An order comes as JSON. The route makes an `Order` object of it, a Java method changes the amount, and the route makes JSON again:

**Java**

```java
from("timer:orders?repeatCount=1")
    .setBody(constant("{\"id\": \"ORD-1001\", \"amount\": 50.0}"))
    .unmarshal().json(Order.class)
    .bean("discount")
    .marshal().json()
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="timer:orders?repeatCount=1"/>
  <setBody>
    <constant>{"id": "ORD-1001", "amount": 50.0}</constant>
  </setBody>
  <unmarshal>
    <json library="Jackson" unmarshalType="Order"/>
  </unmarshal>
  <bean ref="discount"/>
  <marshal>
    <json library="Jackson"/>
  </marshal>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:orders
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"id": "ORD-1001", "amount": 50.0}'
        - unmarshal:
            json:
              library: Jackson
              unmarshalType: Order
        - bean:
            ref: discount
        - marshal:
            json:
              library: Jackson
        - log:
            message: "${body}"
```

The two Java classes know nothing of JSON:

```java
public class Order {
    private String id;
    private double amount;
    public String getId() { return id; }
    public void setId(String id) { this.id = id; }
    public double getAmount() { return amount; }
    public void setAmount(double amount) { this.amount = amount; }
}
```

```java
import org.apache.camel.BindToRegistry;

@BindToRegistry("discount")
public class Discount {

    public Order apply(Order order) {
        order.setAmount(order.getAmount() * 0.9);
        return order;
    }
}
```

The log shows the new amount:

```text
{"amount":45.0,"id":"ORD-1001"}
```

Without a class, such as `unmarshal().json()`, you get a `Map`. Then the [Simple](../components/4.22.x/languages/simple-language.md) language reads a value with `${body[amount]}`.

## Which Data Format

There are more than 50, see the [list of data formats](../components/4.22.x/dataformats/index.md). The guide [Which one should I use](choosing.md#_data_formats) compares those for the same job.

 
| The body is | Data formats |
| --- | --- |
| JSON | See the next section |
| XML | [JAXB](../components/4.22.x/dataformats/jaxb-dataformat.md), [Jackson XML](../components/4.22.x/dataformats/jacksonXml3-dataformat.md) |
| CSV, or lines with a fixed length | [CSV](../components/4.22.x/dataformats/csv-dataformat.md), [Bindy](../components/4.22.x/dataformats/bindy-dataformat.md), [Flatpack](../components/4.22.x/dataformats/flatpack-dataformat.md) |
| Binary with a schema | [Avro](../components/4.22.x/dataformats/avro-dataformat.md), [Protobuf](../components/4.22.x/dataformats/protobuf-dataformat.md) |
| Compressed | [GZip](../components/4.22.x/dataformats/gzipDeflater-dataformat.md), [Zip file](../components/4.22.x/dataformats/zipFile-dataformat.md), [Tar file](../components/4.22.x/dataformats/tarFile-dataformat.md) |
| Encrypted or signed | [PGP](../components/4.22.x/dataformats/pgp-dataformat.md), [Crypto](../components/4.22.x/dataformats/crypto-dataformat.md) |

To change one format into another, you often need no Java object: see [transforming a message](choosing.md#_transforming_a_message).

### JSON

`json()` in Java, and `json` in XML and YAML, use Jackson by default. Set `library` for another one:

  
| Data format | `library` | Dependency |
| --- | --- | --- |
| [Jackson 3](../components/4.22.x/dataformats/jackson3-dataformat.md) | `Jackson` | `camel-jackson3` |
| [Jackson 2](../components/4.22.x/dataformats/jackson2-dataformat.md) | `Jackson` | `camel-jackson` |
| [Gson](../components/4.22.x/dataformats/gson-dataformat.md) | `Gson` | `camel-gson` |
| [JSON-B](../components/4.22.x/dataformats/jsonb-dataformat.md) | `Jsonb` | `camel-jsonb` |
| [Fastjson](../components/4.22.x/dataformats/fastjson-dataformat.md) | `Fastjson` | `camel-fastjson` |

For `Jackson`, the dependency in your project decides which version you get. Use only one of the two: when both are there, Camel takes Jackson 3. `camel-jq` brings Jackson 3 too.

## Defining a data format once

A data format with options is often used in more than one place, for example to unmarshal a message and later marshal it again. Define it once, with an id, in a top-level `dataFormats` entry, and refer to it by that id with `custom`. In Java, bind a `DataFormat` bean with that id in the registry, and refer to it by its id with `unmarshal("orderJson")` and `marshal("orderJson")`. The id is looked up in the registry first, and then in the `dataFormats` entries.

**Java**

```java
JacksonDataFormat orderJson = new JacksonDataFormat();
orderJson.setPrettyPrint(true);
getContext().getRegistry().bind("orderJson", orderJson);

from("timer:tick?repeatCount=1")
    .setBody(constant("{\"orderId\": \"ORD-1001\", \"qty\": 2}"))
    .unmarshal("orderJson")
    .marshal("orderJson")
    .log("${body}");
```

**XML**

```xml
<camel>
  <dataFormats>
    <json id="orderJson" library="Jackson" prettyPrint="true"/>
  </dataFormats>
  <route>
    <from uri="timer:tick?repeatCount=1"/>
    <setBody>
      <constant>{"orderId": "ORD-1001", "qty": 2}</constant>
    </setBody>
    <unmarshal>
      <custom ref="orderJson"/>
    </unmarshal>
    <marshal>
      <custom ref="orderJson"/>
    </marshal>
    <log message="${body}"/>
  </route>
</camel>
```

**YAML**

```yaml
- dataFormats:
    - json:
        id: orderJson
        library: Jackson
        prettyPrint: true
- route:
    from:
      uri: timer:tick
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"orderId": "ORD-1001", "qty": 2}'
        - unmarshal:
            custom:
              ref: orderJson
        - marshal:
            custom:
              ref: orderJson
        - log:
            message: "${body}"
```

Both `unmarshal` and `marshal` use the same JSON data format, so the log shows the order pretty printed.

An inline data format, such as `marshal().json()` in Java or `<marshal><json/></marshal>` in XML, is a new instance with the options given there. It does not use a data format that you defined with an id.

In Camel Main, Spring Boot and Quarkus, set the options of a data format in the configuration with `camel.dataformat.<name>.<option>`, such as `camel.dataformat.jackson.auto-discover-object-mapper=true`. They apply to every use of that data format in the routes, also to an inline one such as `marshal().json()`, unless the route sets the option itself. The options under `camel.component.<name>.` are for components, not data formats.

## See Also

-   [All data formats](../components/4.22.x/dataformats/index.md)
    
-   [Data Format DSL](java-dsl-builders.md#_data_format_dsl): the options of a data format with code completion in Java
    
-   [Transformer](transformer.md): convert by the type that a route declares, without `marshal` in the route
    
-   [Type Converter](type-converter.md): convert between Java types, such as a file and a `String`