# XSD JSON

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The XSD JSON data format maps XML to JSON and back, driven by an XML Schema: an `.xsd` file, or a `.wsdl` file whose inline types are read. It is meant for the XML payloads of SOAP services, for example with camel-cxf in `PAYLOAD` mode, in low-code routes (YAML DSL and Kamelets) that have no classes generated from the schema.

A mapping without a schema, such as the one of [XJ](../xj-component.md), loses information: every value is text, one repeated element gives an object and two give an array, and going back to XML the JSON has to list its fields in the right order and the route has to know the namespaces. With the schema:

-   the values have the JSON type of their XML Schema type: numbers, booleans and strings,
    
-   an element that may repeat is always a JSON array, even with one item,
    
-   `marshal` writes the elements in the order of the schema, whatever the order of the JSON fields,
    
-   `marshal` puts every element and attribute in its namespace, following `elementFormDefault`, `attributeFormDefault` and `form`, across imported schemas. The JSON has local names only.
    

`unmarshal` reads XML into JSON text, and `marshal` writes XML from JSON (JSON text in a `String`, bytes, a stream or a file, or a `Map`). The schema is read once, when the data format starts. The module has one third-party dependency, [Apache XmlSchema](https://ws.apache.org/xmlschema/), the library that Apache CXF uses as well.

-   **Category**: XML, JSON
-   **Use it as**: `xsdJson` in `marshal` and `unmarshal`
-   **Status**: Preview, since Camel 4.24
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/xsd-json.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/xsd-json.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-xsd-json</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-xsd-json-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-xsd-json</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-xsd-json` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (7) | [Message Body](#_generated_body)

## XSD JSON Options

The XSD JSON dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **schema** (common) |  | `String` | **Required** The XML Schema to use: an .xsd file, or a .wsdl file whose types (every xs:schema in wsdl:types) are read. A resource such as classpath:orders.xsd, file:schemas/orders.wsdl or an https URL. Imports and includes are resolved relative to it, with the same scheme only. |
| **element** (common) |  | `String` | The root element: a global element of the schema, as {namespace}name or as a local name that is unique in the schema. Needed to marshal (JSON to XML) unless includeRoot is enabled. On unmarshal the XML document names its root element, and this option only restricts it. The header CamelXsdJsonElement overrides it per message. |
| **includeRoot** (common) | `false` | `Boolean` | Whether the JSON holds the root element as its single field, such as \\{getOrder: \\{…​}}, instead of the content of the root element. |
| **attributePrefix** (common) |  | `String` | A prefix for the JSON fields of XML attributes, such as \_. By default attributes and child elements share the JSON object without a prefix. |
| **textName** (common) | `value` | `String` | The JSON field of the text of an element with simple content and attributes, such as \\{currency: EUR, value: 9.95}. |
| **ignoreUnknown** (common) | `false` | `Boolean` | Whether to skip XML elements and attributes, or JSON fields, that the schema does not declare, instead of failing. |
| **prettyPrint** (common) | `false` | `Boolean` | Whether to indent the output, the JSON on unmarshal and the XML on marshal. |

## Message Body

The message body at each side of the XSD JSON data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream`, `file` or `map`, as json | The JSON to write as XML: JSON text (a String, bytes, a stream or a file), or a Map of the root element. |
| **Marshal output** | `stream`, as xml | The XML in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream` or `file`, as xml | 
 |
| **Unmarshal output** | `text`, as json | The JSON text, typed and ordered by the schema. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## The root element

The JSON is the content of the root element: `{"orderId": "42"}` for `<getOrder><orderId>42</orderId></getOrder>`. With `includeRoot` the JSON has the root element as its single field instead: `{"getOrder": {"orderId": "42"}}`.

-   `unmarshal`: the XML names its root element, which must be a global element of the schema. When `element` is set, the root element must be that one.
    
-   `marshal`: the `element` option names the root element, as `{namespace}name` or as a local name that is unique in the schema. With `includeRoot`, the single field of the JSON names it, so the option is not needed.
    

The `CamelXsdJsonElement` header overrides the `element` option for one message, for example when the reply of a SOAP service differs per operation. It may only name a global element of the schema. As a `Camel*` header, it is removed from messages that come in over HTTP by the header filter.

## Mapping

  
| XML Schema | JSON | Notes |
| --- | --- | --- |
| `xs:int`, `xs:long`, `xs:integer`, `xs:short`, `xs:byte`, the unsigned and the positive and negative integer types | number |  |
| `xs:decimal` | number | The exact value and scale: `9.950` stays `9.950`, never `9.95` or `1E-8`. |
| `xs:float`, `xs:double` | number | `INF`, `-INF` and `NaN` are not JSON numbers and stay strings. |
| `xs:boolean` | `true` / `false` | `1` and `0` are read as `true` and `false`. |
| `xs:list`, `xs:NMTOKENS` | array | The items, split on whitespace, with the type of the item type. |
| every other simple type: `xs:string`, date and time types, `xs:duration`, `xs:QName`, `xs:anyURI`, `xs:base64Binary`, unions, enumerations | string | The text as it is. A restriction maps as its base type. |
| an element with `maxOccurs` > 1, or in a repeating `xs:sequence` or `xs:choice` | array | Always an array, even with one item. On marshal a single value is accepted as an array of one, and an empty array writes no element. |
| a missing optional element | no field |  |
| an attribute | a field | Named `attributePrefix` + the attribute name, such as `currency`, or `@currency` with `attributePrefix=@`. |
| simple content with attributes | `{"currency": "EUR", "value": 9.95}` | The text is the field named by `textName`. |
| `xsi:nil="true"` | `null` | On marshal `null` writes `xsi:nil="true"` when the element is nillable, is left out when the element is optional, and fails otherwise. For an element that repeats, `null` writes no elements (the same as a missing field), and a `null` item inside the array, such as `["a", null]`, writes one `xsi:nil="true"` element. |
| `xs:sequence` | object | Marshal writes the children in the order of the sequence. Inside a repeating sequence the items are written by index: `a[0] b[0] a[1] b[1]`. |
| `xs:all` | object | Marshal keeps the order of the JSON. |
| `xs:choice` | object | Marshal writes the branch that is present, and fails when the JSON has more than one. In a repeating choice the items of each branch are written together, in the order of the branches, so the order between the branches is not kept. |
| `xs:extension`, `xs:restriction` of complex types, `xs:group`, `xs:attributeGroup`, `xs:import`, `xs:include` |  | Resolved by the schema: an extension is the content of the base type followed by its own. |

A JSON field that the schema does not declare fails, and so does an XML element or attribute, unless `ignoreUnknown` is set, which skips them. A value that does not fit its type, such as `cheap` for an `xs:decimal`, fails with a message that names the field.

Two children of one type with the same local name, or an attribute and a child element with the same name, cannot be told apart in JSON. The message names them, and for the attribute and element case the `attributePrefix` option solves it. When `element` is set, such a conflict fails when the data format starts.

## Not supported

The following constructs are not mapped. A schema that has them can still be used for the other elements; the mapping fails with a message that names the construct when a message reaches one:

-   `xs:any` content (wildcards) and elements of `xs:anyType` or without a type. An `xs:anyAttribute` is accepted, and the attributes it allows are skipped.
    
-   mixed content (`mixed="true"`),
    
-   substitution groups and abstract elements,
    
-   abstract types and `xsi:type` with another type than the declared one.
    

The data format does not validate the XML against the schema: use the [Validator](../validator-component.md) component or the schema validation of camel-cxf for that.

## Security

The schema is configuration of the route and so is trusted. Even so, the schema, the WSDL and every document they import or include are parsed with DOCTYPE declarations refused and external entities and XInclude turned off. `xs:import` and `xs:include` are resolved relative to the document that has them, and are only followed to resources with the same scheme as the `schema` option: a schema loaded from `https:` cannot pull in a `file:` or `classpath:` resource.

The message XML is read with StAX with DTDs and external entities turned off, and a document with a DOCTYPE is refused. Nothing from the message is evaluated. The size of a message is otherwise limited by the route.

The nesting of the elements that the data format maps is limited to 512 levels in both directions, and a message nested deeper fails with an `IllegalArgumentException` (unknown content skipped with `ignoreUnknown` is not counted). Two other limits can be lower:

-   The XML parser: the parser of the JDK stops at `jdk.xml.maxElementDepth`, which is 100 on JDK 25 (no limit on JDK 21). Woodstox, which CXF brings, allows more than 512.
    
-   The stack of the thread: each level of nesting takes some of it. The default stack of the JVM (1 MB or more) normally holds 512 levels, but a stack lowered with `-Xss` (such as `-Xss256k`) holds far fewer. A message nested deeper than the stack holds fails with an `IllegalArgumentException` that says the level the conversion reached.
    

## Usage

The WSDL of the following examples is a document/literal service with the operation `getOrder`:

```xml
<wsdl:types>
  <xs:schema targetNamespace="http://example.com/orders" elementFormDefault="qualified">
    <xs:complexType name="Item">
      <xs:sequence>
        <xs:element name="sku" type="xs:string"/>
        <xs:element name="quantity" type="xs:int"/>
        <xs:element name="price" type="xs:decimal"/>
      </xs:sequence>
    </xs:complexType>
    <xs:element name="getOrder">
      <xs:complexType><xs:sequence>
        <xs:element name="orderId" type="xs:string"/>
      </xs:sequence></xs:complexType>
    </xs:element>
    <xs:element name="getOrderResponse">
      <xs:complexType><xs:sequence>
        <xs:element name="orderId" type="xs:string"/>
        <xs:element name="item" type="tns:Item" maxOccurs="unbounded"/>
      </xs:sequence></xs:complexType>
    </xs:element>
  </xs:schema>
</wsdl:types>
```

The response

```xml
<getOrderResponse xmlns="http://example.com/orders">
  <orderId>42</orderId>
  <item><sku>A-1</sku><quantity>2</quantity><price>9.95</price></item>
</getOrderResponse>
```

is unmarshalled to

```json
{"orderId": "42", "item": [{"sku": "A-1", "quantity": 2, "price": 9.95}]}
```

and the JSON `{"orderId": "42"}` is marshalled with `element=getOrder` to

```xml
<?xml version="1.0" encoding="UTF-8"?><tns:getOrder xmlns:tns="http://example.com/orders"><tns:orderId>42</tns:orderId></tns:getOrder>
```

The prefix of a namespace is the one that the schema declares for it, else `ns1`, `ns2` and so on.

### XML to JSON

**Java**

```java
from("direct:reply")
    .unmarshal().xsdJson("classpath:orders.wsdl")
    .to("mock:json");
```

**XML**

```xml
<route>
  <from uri="direct:reply"/>
  <unmarshal>
    <xsdJson schema="classpath:orders.wsdl"/>
  </unmarshal>
  <to uri="mock:json"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:reply
      steps:
        - unmarshal:
            xsdJson:
              schema: classpath:orders.wsdl
        - to:
            uri: mock:json
```

### JSON to XML

**Java**

```java
from("direct:request")
    .marshal().xsdJson("classpath:orders.wsdl", "getOrder")
    .to("mock:xml");
```

**XML**

```xml
<route>
  <from uri="direct:request"/>
  <marshal>
    <xsdJson schema="classpath:orders.wsdl" element="getOrder"/>
  </marshal>
  <to uri="mock:xml"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:request
      steps:
        - marshal:
            xsdJson:
              schema: classpath:orders.wsdl
              element: getOrder
        - to:
            uri: mock:xml
```

### The element per message

```yaml
- route:
    from:
      uri: direct:request
      steps:
        - setHeader:
            name: CamelXsdJsonElement
            expression:
              simple:
                expression: "${header.operation}"
        - marshal:
            xsdJson:
              schema: classpath:orders.wsdl
```

## Samples

The Camel CLI writes a sample of each message of a WSDL, as XML and as JSON in the form of this data format, with `camel generate wsdl orders.wsdl --samples`. See [Generate Routes and Code](../../../manual/camel-jbang-generate.md#_soap_routes_from_a_wsdl).

From Java, `org.apache.camel.dataformat.xsdjson.XsdJsonSamples` gives the same samples for any global element of a schema. Every element and attribute has a value of its type (the first value of an enumeration, a date for `xs:date`, and so on), a repeating element has one item, and of an `xs:choice` only the first member is filled in. A value does not follow the other facets of its type, such as a pattern or a length.

```java
try (XsdJsonSamples samples = new XsdJsonSamples(camelContext, "classpath:orders.wsdl")) {
    String json = samples.json("getOrder");
    String xml = samples.xml("getOrder");
}
```