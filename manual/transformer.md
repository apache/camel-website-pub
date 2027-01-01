# Transformer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A route can declare the type of data that it takes. When a message comes in with another type, Camel looks for a _transformer_ between the two types, and runs it before the first step. The route itself has no code for the other format.

This is useful when one route gets the same data in several formats. For a transformation in one place of one route, a step such as [Unmarshal](../components/4.22.x/eips/unmarshal-eip.md) or [To](../components/4.22.x/eips/to-eip.md) with a mapping component is easier to read. [Messages and Data Transformation](message-transformation.md) compares all the ways.

## Example

A shop and a partner send orders as XML files. The partner uses its own format. The `direct:orders` route declares that it takes `xml:Order`, and that the order must be valid:

![Orders of the shop have the type xml:Order and go to the orders route as they are. Orders of the partner have the type xml:PartnerOrder, so a transformer changes them first. A validator checks both before the first step of the orders route.](_images/transformer-validator-flow.svg)

**Java**

```java
public class Orders extends RouteBuilder {
    @Override
    public void configure() {
        transformer()
            .fromType("xml:PartnerOrder")
            .toType("xml:Order")
            .withUri("xslt:partner-to-order.xsl");

        validator()
            .type("xml:Order")
            .withUri("validator:order.xsd");

        from("file:shop")
            .inputType("xml:Order")
            .to("direct:orders");

        from("file:partner")
            .inputType("xml:PartnerOrder")
            .to("direct:orders");

        from("direct:orders")
            .inputTypeWithValidate("xml:Order")
            .log("Order: ${body}");
    }
}
```

**XML**

```xml
<camel>
    <transformers>
        <endpointTransformer uri="xslt:partner-to-order.xsl" fromType="xml:PartnerOrder" toType="xml:Order"/>
    </transformers>
    <validators>
        <endpointValidator uri="validator:order.xsd" type="xml:Order"/>
    </validators>
    <route>
        <from uri="file:shop"/>
        <inputType urn="xml:Order"/>
        <to uri="direct:orders"/>
    </route>
    <route>
        <from uri="file:partner"/>
        <inputType urn="xml:PartnerOrder"/>
        <to uri="direct:orders"/>
    </route>
    <route>
        <from uri="direct:orders"/>
        <inputType urn="xml:Order" validate="true"/>
        <log message="Order: ${body}"/>
    </route>
</camel>
```

**YAML**

```yaml
- transformers:
    endpointTransformer:
      uri: xslt:partner-to-order.xsl
      fromType: xml:PartnerOrder
      toType: xml:Order
- validators:
    endpointValidator:
      uri: validator:order.xsd
      type: xml:Order
- route:
    inputType:
      urn: xml:Order
    from:
      uri: file:shop
      steps:
        - to:
            uri: direct:orders
- route:
    inputType:
      urn: xml:PartnerOrder
    from:
      uri: file:partner
      steps:
        - to:
            uri: direct:orders
- route:
    inputType:
      urn: xml:Order
      validate: true
    from:
      uri: direct:orders
      steps:
        - log:
            message: "Order: ${body}"
```

The first two routes say which type their messages have. When a message goes to `direct:orders`:

-   `<order id="6" amount="1"/>` from the shop has the right type already, so Camel only validates it.
    
-   `<purchase><number>8</number><quantity>3</quantity></purchase>` from the partner goes through the stylesheet, and arrives as `<order id="8" amount="3"/>`.
    
-   An order that is not valid, such as `<order id="7" amount="0"/>`, fails with a `ValidationException`, and the first step does not run. See [Validator](validator.md).
    

To add a second partner, add a transformer for its type, and a route that declares it. The orders route stays the same.

## Data types

A data type is a name with a scheme, `scheme:name`:

 
| Data type | Meaning |
| --- | --- |
| `xml:Order`, `json:Order`, `csv:Order` | A name that you choose. Camel does not look into the message to see if it is true. |
| `java:com.example.Order` | A Java class. In Java, you can also use the class: `inputType(Order.class)`. Camel converts the body with the [type converters](type-converter.md) when it has another class. |
| `aws2-s3:application-cloudevents` | A type of a component. Many components have transformers for their messages, see [Ready-made transformers](#_ready_made_transformers). |
| `xml` | Only the scheme. A transformer or validator with this type is used for all types of the scheme. |

## Where to declare the type

 
| Use | When Camel transforms the message |
| --- | --- |
| `inputType` on the route | Before the first step |
| `outputType` on the route | After the last step, when the route did not fail |
| The [Transform Data Type](../components/4.22.x/eips/transformDataType-eip.md) EIP | At that step |

Each of them also sets the type of the message. So does the [binding](rest-dsl-binding.md) of the Rest DSL.

> **Important**
> The type stays on the message when a step changes the body. After `setBody`, Camel still takes the message for the old type. When a route changes the format by itself, declare the new type with `outputType`.

## When Camel runs a transformer

It depends on the type that the message already has:

 
| Type of the message | What Camel does |
| --- | --- |
| None, such as a new message from a consumer | **No transformer runs.** The message gets the declared type. With a `java:` type, Camel converts the body to that class. |
| The declared type | Nothing. |
| Another type, and there is a transformer | Runs the transformer, and sets the new type. |
| A `java:` type, and there is no transformer | Converts the body, when the declared type is a Java class too. Otherwise, Camel takes the body as it is. |
| Another type, and there is no transformer | Fails with `No Transformer found for [from='xml:PartnerOrder', to='xml:Order']`. |

The first row is the usual surprise: with a transformer from `xml:PartnerOrder`, but no route that declares this type, the message goes on unchanged. That is why the partner route in the example has an `inputType`.

When the transformation to the `inputType` fails, no step runs, and the [error handler](error-handler.md) of the route gets the error, with its [onException](exception-clause.md). When the one to the `outputType` fails, the route has ended already, so its error handler does not run: the caller of the route gets the exception.

## How Camel finds the transformer

 
| Option | Description |
| --- | --- |
| `fromType`, `toType` | The two types. Set both, unless you use `name` or `scheme`. |
| `name` | A name for the type that the transformer makes, from any other type. |
| `scheme` | Makes all types with this scheme, from any other type. |

Camel uses the first match:

1.  The exact `fromType` and `toType`.
    
2.  The same with only the scheme for `fromType`, then for `toType`, then for both.
    
3.  The `name`, and then the `scheme`, of the declared type.
    
4.  A ready-made transformer with the name of the declared type.
    
5.  The `name`, and then the `scheme`, of the type that the message has.
    

## Kinds of transformers

   
| Transforms with | Java | XML and YAML | Options |
| --- | --- | --- | --- |
| [An endpoint](#_endpoint_transformer_options) | `withUri` | `endpointTransformer` | `uri`, or `ref` for the id of an endpoint |
| [A data format](#_dataformat_transformer_options) | `withDataFormat` | `dataFormatTransformer` | The data format |
| [Your own class](#_custom_transformer_options) | `withJava`, `withBean` | `customTransformer` | `className`, or `ref` for the id of a bean |
| [Several classes at once](#_load_transformer_options) | `scan`, `withDefaults` | `loadTransformer` | `packageScan`, `defaults` |

In YAML, each transformer has its own `- transformers:` item.

### Endpoint

Any endpoint that changes the body can be a transformer: `xslt`, `jslt`, `freemarker`, or a route of your own with `direct`:

**Java**

```java
transformer()
    .fromType("xml:PartnerOrder")
    .toType("xml:Order")
    .withUri("direct:partner-to-order");
```

**XML**

```xml
<transformers>
    <endpointTransformer uri="direct:partner-to-order" fromType="xml:PartnerOrder" toType="xml:Order"/>
</transformers>
```

**YAML**

```yaml
- transformers:
    endpointTransformer:
      uri: direct:partner-to-order
      fromType: xml:PartnerOrder
      toType: xml:Order
```

### Data format

One of the two types is a Java class: from Java, the [data format](data-format.md) marshals, and to Java, it unmarshals. For both directions, declare two transformers.

**Java**

```java
transformer()
    .fromType("json:Order")
    .toType(Order.class)
    .withDataFormat(dataFormat().json().unmarshalType(Order.class).end());
```

**XML**

```xml
<transformers>
    <dataFormatTransformer fromType="json:Order" toType="java:com.example.Order">
        <json unmarshalType="com.example.Order"/>
    </dataFormatTransformer>
</transformers>
```

**YAML**

```yaml
- transformers:
    dataFormatTransformer:
      fromType: json:Order
      toType: java:com.example.Order
      json:
        unmarshalType: com.example.Order
```

### Your own class

Extend `org.apache.camel.spi.Transformer`:

```java
public class UpperCaseTransformer extends Transformer {
    @Override
    public void transform(Message message, DataType from, DataType to) {
        message.setBody(message.getBody(String.class).toUpperCase());
    }
}
```

Then declare it with its types:

**Java**

```java
transformer()
    .fromType("text:plain")
    .toType("text:upper")
    .withJava(UpperCaseTransformer.class);
```

**XML**

```xml
<transformers>
    <customTransformer className="com.example.UpperCaseTransformer" fromType="text:plain" toType="text:upper"/>
</transformers>
```

**YAML**

```yaml
- transformers:
    customTransformer:
      className: com.example.UpperCaseTransformer
      fromType: text:plain
      toType: text:upper
```

### Several classes at once

With the `org.apache.camel.spi.DataTypeTransformer` annotation, a class declares its own types, or its name:

```java
@DataTypeTransformer(fromType = "text:plain", toType = "text:upper")
public class UpperCaseTransformer extends Transformer {
```

Camel finds these classes in a package, and in the packages below it:

**Java**

```java
transformer()
    .scan("com.example.transformers");
```

**XML**

```xml
<transformers>
    <loadTransformer packageScan="com.example.transformers"/>
</transformers>
```

**YAML**

```yaml
- transformers:
    loadTransformer:
      packageScan: com.example.transformers
```

The scan looks for class files on the classpath. So `camel run` does not find a class that is a Java source file next to your routes. Declare it with [`customTransformer`](#_custom_transformer_options), or put it in a JAR.

`withDefaults()` in Java, or `defaults` set to `true`, loads the transformers `text-plain`, `application-octet-stream` and `application-x-unchanged` at startup. Without it, Camel loads each of them when a route needs it.

## Ready-made transformers

Camel has transformers of its own, such as `application-json`, or `aws2-s3:application-cloudevents`, which turns a message from Amazon S3 into a CloudEvent. You do not declare them: use the name as the type, and have the JAR of the component on the classpath. The Camel CLI lists them:

```bash
camel catalog transformer
camel catalog transformer --filter=cloudevents
```

`camel get transformer` shows the transformers of a running integration:

```
   PID    NAME    AGE  DATA-TYPE               FROM              TO
 3193159  orders  10s                          xml:PartnerOrder  xml:Order
 3193159  orders  10s  text-plain
 3193159  orders  10s  application-x-unchanged
```

## See also

-   [Validator](validator.md): check the message against the declared type
    
-   [Transform Data Type](../components/4.22.x/eips/transformDataType-eip.md): use a transformer as a step
    
-   [Messages and Data Transformation](message-transformation.md): all the ways to change a message