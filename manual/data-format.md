# Data Format

Camel supports a pluggable `DataFormat` to allow messages to be marshalled to and from binary or text formats to support a kind of [Message Translator](../components/4.22.x/eips/message-translator.md).

Camel has support for message transformation using several techniques. One such technique is data formats, which you use with the [Marshal](../components/4.22.x/eips/marshal-eip.md) and [Unmarshal](../components/4.22.x/eips/unmarshal-eip.md) EIPs:

-   _Marshal_ - Transforms the message body (such as Java object) into a binary or textual format, ready to be wired over the network.
    
-   _Unmarshal_ - Transforms data in some binary or textual format (such as received over the network) into a Java object; or some other representation according to the data format being used.
    

![A data format converts the message body in both directions: marshal turns a Java object into bytes or text such as JSON, and unmarshal turns bytes or text back into a Java object.](_images/data-format-marshal-unmarshal.svg)

## Supported data formats

There are more than 40 different data formats that support formats such as XML, CSV, JSON, YAML, Avro, Protobuf, and many more. See the list of [Data Formats](../components/4.22.x/dataformats/index.md). See [Which one should I use](choosing.md#_data_formats) for help to pick one.

### JSON

Camel can marshal Java objects to and from JSON with several JSON libraries, each a data format of its own:

-   [JSON Jackson 3](../components/4.22.x/dataformats/jackson3-dataformat.md)
    
-   [JSON Jackson 2](../components/4.22.x/dataformats/jackson2-dataformat.md)
    
-   [JSON Gson](../components/4.22.x/dataformats/gson-dataformat.md)
    
-   [JSON JSON-B](../components/4.22.x/dataformats/jsonb-dataformat.md)
    
-   [JSON Fastjson](../components/4.22.x/dataformats/fastjson-dataformat.md)
    

## Example

See [Marshal](../components/4.22.x/eips/marshal-eip.md) for more information and examples.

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

-   [Data Format DSL](java-dsl-builders.md#_data_format_dsl)