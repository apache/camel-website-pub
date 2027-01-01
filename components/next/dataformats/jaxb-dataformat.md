# JAXB

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JAXB is a Data Format which uses the JAXB XML marshalling standard to unmarshal an XML payload into Java objects or to marshal Java objects into an XML payload.

-   **Category**: XML
-   **Use it as**: `jaxb` in `marshal` and `unmarshal`
-   **Status**: Stable, since Camel 1.0
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/jaxb.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/jaxb.md) (JVM and native)

Add the data format to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jaxb</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jaxb-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jaxb</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-jaxb` when a route uses the data format.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_dataformat_options) (21) | [Message Body](#_generated_body)

## Options

The JAXB dataformat supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **contextPath** (common) |  | `String` | **Required** Package name where your JAXB classes are located. The package must have an ObjectFactory class or a jaxb.index file that lists the classes. To use a class name instead, set contextPathIsClassName to true. |
| **contextPathIsClassName** (common) | `false` | `Boolean` | This can be set to true to mark that the contextPath is referring to a classname and not a package name. |
| **schema** (common) |  | `String` | To validate against an existing schema. You can use the prefix classpath:, file: or http: to specify how the resource should be resolved. You can separate multiple schema files by using the comma character. |
| **schemaSeverityLevel** (common) | `0` | `Enum` | 
Sets the schema severity level to use when validating against a schema. The default value of 0 (warning) means that any error will trigger JAXB to stop. There are the following three levels: 0=warning, 1=error, 2=fatal error.

Enum values:

-   0
    
-   1
    
-   2
    





 |
| **prettyPrint** (common) | `true` | `Boolean` | To enable pretty printing output nicely formatted. Is by default true. |
| **objectFactory** (advanced) | `true` | `Boolean` | Whether to allow using ObjectFactory classes to create the POJO classes during marshalling. |
| **ignoreJAXBElement** (advanced) | `true` | `Boolean` | Whether to ignore JAXBElement elements - only needed to be set to false in very special use-cases. |
| **mustBeJAXBElement** (advanced) | `false` | `Boolean` | Whether marshalling must be java objects with JAXB annotations. By default, any other message body is written as it is, such as when the data is already in XML format. Set this option to true to fail with an InvalidPayloadException instead. |
| **filterNonXmlChars** (advanced) | `false` | `Boolean` | To ignore non xml characters and replace them with an empty space. |
| **encoding** (common) |  | `String` | To overrule and use a specific encoding. |
| **fragment** (advanced) | `false` | `Boolean` | To omit the XML declaration when marshalling, by setting the JAXB\_FRAGMENT property on the JAXB marshaller. To marshal or unmarshal only part of the tree, or classes without the @XmlRootElement annotation, use partClass and partNamespace instead. |
| **partClass** (advanced) |  | `String` | Name of class used for fragment parsing. |
| **partNamespace** (advanced) |  | `String` | XML namespace to use for fragment parsing. |
| **allowPartClassFromHeader** (advanced) | `false` | `Boolean` | Whether the CamelJaxbPartClass and CamelJaxbPartNamespace headers are used, when set, instead of the partClass and partNamespace options when marshalling and unmarshalling. Enable it only when the route sets these headers itself, not on routes that receive them from external systems. |
| **namespacePrefix** (advanced) |  | `Object` | When marshalling using JAXB or SOAP then the JAXB implementation will automatically assign namespace prefixes, such as ns2, ns3, ns4 etc. To control this mapping, Camel allows you to refer to a map which contains the desired mapping. |
| **xmlStreamWriterWrapper** (advanced) |  | `String` | To use a custom xml stream writer. |
| **schemaLocation** (common) |  | `String` | To set the xsi:schemaLocation attribute in the marshalled XML. This does not validate the XML; use the schema option to validate. |
| **noNamespaceSchemaLocation** (advanced) |  | `String` | To define the location of the namespaceless schema. |
| **jaxbProviderProperties** (advanced) |  | `String` | Refers to a custom java.util.Map to lookup in the registry containing custom JAXB provider properties to be used with the JAXB marshaller. |
| **contentTypeHeader** (common) | `true` | `Boolean` | Whether the data format should set the Content-Type header with the type from the data format. For example application/xml for data formats marshalling to XML, or application/json for data formats marshalling to JSON. |
| **accessExternalSchemaProtocols** (security) |  | `String` | Only in use if schema validation has been enabled. Restrict access to the protocols specified for external reference set by the schemaLocation attribute, Import and Include element. Use false or none to deny all access, a protocol such as file to allow only that protocol, or all to allow all protocols. |

## Message Body

The message body at each side of the JAXB data format: _Marshal input_ and _Unmarshal input_ are the bodies marshal and unmarshal can take, and _Marshal output_ and _Unmarshal output_ the body after them.

  
| Side | Body | Description |
| --- | --- | --- |
| **Marshal input** | `text`, `bytes`, `stream`, `file` or `pojo` | A JAXB object: a class with @XmlRootElement, a JAXBElement, or a class the ObjectFactory makes an element of. Text, bytes, a stream or a file is written as it is, as XML already, unless mustBeJAXBElement is true.
-   With `mustBeJAXBElement=true`: `pojo`
    

Not known when `partNamespace` is set.

 |
| **Marshal output** | `stream`, as xml | The XML in the stream cache, or a byte array when stream caching is off. |
| **Unmarshal input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | The XML: text, bytes, a stream, a file, a DOM Document, a DOMSource or a StreamSource. |
| **Unmarshal output** | `pojo` | The object of the root element, of a JAXB class of contextPath, or of partClass when set; a JAXBElement, where JAXB gives one, when ignoreJAXBElement is false.

With `partClass` set: an object of the class it names, or null.

-   With `ignoreJAXBElement=true`: `pojo`, or an object of the class `partClass` names when it is set
    

Not known when `ignoreJAXBElement` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

### Using the Java DSL

The following example uses a named DataFormat of `jaxb` which is configured with a Java package name to initialize the [JAXBContext](https://jakarta.ee/specifications/xml-binding/4.0/apidocs/jakarta.xml.bind/jakarta/xml/bind/JAXBContext.html).

_Java-only: Java programmatic data format instantiation_

```java
DataFormat jaxb = new JaxbDataFormat("com.acme.model");

from("activemq:My.Queue").
  unmarshal(jaxb).
  to("mqseries:Another.Queue");
```

You can, if you prefer, use a named reference to a data format which can then be defined in your Registry, or in the `dataFormats` of a YAML or XML file:

_Java-only: Java DSL with named data format reference_

```java
from("activemq:My.Queue").
  unmarshal("myJaxbDataType").
  to("mqseries:Another.Queue");
```

### Using the XML DSL

The following example shows how to configure the `JaxbDataFormat` and use it in multiple routes.

_XML-only: one JAXB configuration for two routes_

```xml
<camel>
  <dataFormats>
    <jaxb id="myJaxb" contextPath="org.apache.camel.example"/>
  </dataFormats>

  <route>
    <from uri="direct:start"/>
    <marshal><custom ref="myJaxb"/></marshal>
    <to uri="direct:marshalled"/>
  </route>

  <route>
    <from uri="direct:marshalled"/>
    <unmarshal><custom ref="myJaxb"/></unmarshal>
    <to uri="mock:result"/>
  </route>
</camel>
```

### Using the YAML DSL

In the YAML DSL, you configure the data format on the `marshal` and `unmarshal` steps:

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - marshal:
            jaxb:
              contextPath: org.apache.camel.example
        - to:
            uri: direct:marshalled
- route:
    from:
      uri: direct:marshalled
      steps:
        - unmarshal:
            jaxb:
              contextPath: org.apache.camel.example
        - to:
            uri: mock:result
```

To use one configuration in many routes, define the data format once in `dataFormats` and refer to it by its id, as the XML example does:

```yaml
- dataFormats:
    - jaxb:
        id: myJaxb
        contextPath: org.apache.camel.example
- route:
    from:
      uri: direct:start
      steps:
        - marshal:
            custom:
              ref: myJaxb
        - to:
            uri: direct:marshalled
- route:
    from:
      uri: direct:marshalled
      steps:
        - unmarshal:
            custom:
              ref: myJaxb
        - to:
            uri: mock:result
```

### Configuring the JAXBContext

JAXB needs a `JAXBContext` that knows your classes. Camel creates it once, when the route starts, and then uses it for every message. There are four ways to tell Camel which classes to use.

With none of them, the data format knows none of your classes, and Camel logs a warning when the route starts.

#### A package with an `ObjectFactory` or a `jaxb.index` file

The `contextPath` option is a Java package name, such as `com.acme.model`. JAXB accepts the package only when it has one of these:

-   an `ObjectFactory` class. `xjc` generates it, together with the classes, from an XML schema.
    
-   a `jaxb.index` file in the same package, for example `src/main/resources/com/acme/model/jaxb.index`. It lists the classes of the package, one simple class name per line:
    
    ```text
    Order
    Customer
    ```
    

Without either, the route fails to start with a `JAXBException` that names the `contextPath`.

#### One class

For a hand-written class without an `ObjectFactory` or `jaxb.index` file, set `contextPathIsClassName` to `true` and use the class name as `contextPath`. This works with one class only.

**Java**

```java
from("direct:start")
    .unmarshal(dataFormat().jaxb()
        .contextPath("com.acme.model.Order").contextPathIsClassName(true).end())
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <unmarshal>
    <jaxb contextPath="com.acme.model.Order" contextPathIsClassName="true"/>
  </unmarshal>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - unmarshal:
            jaxb:
              contextPath: com.acme.model.Order
              contextPathIsClassName: true
        - to:
            uri: mock:result
```

#### Your own `JAXBContext`

In Java, you can create the `JAXBContext` yourself, for example for several classes, and pass it to the data format:

_Java-only: Java programmatic data format instantiation_

```java
import jakarta.xml.bind.JAXBContext;
import org.apache.camel.converter.jaxb.JaxbDataFormat;

JaxbDataFormat jaxb = new JaxbDataFormat(JAXBContext.newInstance(Order.class, Customer.class));

from("direct:start")
    .unmarshal(jaxb)
    .to("mock:result");
```

Use `org.apache.camel.converter.jaxb.JaxbDataFormat` from `camel-jaxb`. The class `org.apache.camel.model.dataformat.JaxbDataFormat` has the same name, but it is the DSL model, and it has no constructor that takes a `JAXBContext`.

#### For all the routes

To use the same classes in all the routes, configure the `contextPath` once, for example in `application.properties`:

```properties
camel.dataformat.jaxb.contextPath = com.acme.model
```

A route in the Java DSL can then leave it out. In XML and YAML, `contextPath` is a required option of `jaxb`.

_Java-only: `jaxb()` without a \`contextPath\`_

```java
from("direct:start")
    .unmarshal().jaxb()
    .to("mock:result");
```

A `contextPath` that is set in the route is used instead of the global one. The other global options still apply to that route: when `contextPathIsClassName` is `true` globally, a route that uses a package must set it to `false`.

The global options are for the data formats that Camel creates from the DSL. They do not apply to an `org.apache.camel.converter.jaxb.JaxbDataFormat` that you create yourself.

#### Jakarta annotations

Camel 4 uses Jakarta XML Binding 4, which reads only the annotations from the `jakarta.xml.bind.annotation` package. Classes with annotations from `javax.xml.bind.annotation`, such as classes generated by an old `xjc`, must be changed to the `jakarta` imports or generated again.

### Multiple context paths

It is possible to use this data format with more than one context path. You can specify multiple context paths using `:` as a separator, for example `com.mycompany:com.mycompany2`.

### Partial marshalling / unmarshalling

JAXB 2 supports marshalling and unmarshalling XML tree fragments. By default, JAXB looks for the `@XmlRootElement` annotation on a given class to operate on the whole XML tree. This is useful, but not always. Sometimes the generated code does not have the `@XmlRootElement` annotation, and sometimes you need to unmarshall only part of the tree.

In that case, you can use partial unmarshalling. To enable this behavior, you need set property `partClass` on the `JaxbDataFormat`. Camel will pass this class to the JAXB unmarshaller.

For marshalling you have to add the `partNamespace` attribute with the `QName` of the destination namespace.

#### Choosing the part class with headers

To choose the part class and namespace per message, enable the `allowPartClassFromHeader` option (default `false`). Then the following exchange headers, when set, are used instead of the `partClass` and `partNamespace` options on the `JaxbDataFormat`:

-   `CamelJaxbPartClass`: the class name used instead of `partClass`, when marshalling and unmarshalling.
    
-   `CamelJaxbPartNamespace`: the namespace used instead of `partNamespace`, when marshalling.
    

When `allowPartClassFromHeader` is `false`, these headers are ignored.

While setting `partNamespace` through the `CamelJaxbPartNamespace` header, please note that you need to specify its value in the format `{namespaceUri}localPart`, as per the example below.

```java
JaxbDataFormat jaxb = new JaxbDataFormat("com.mycompany.model");
jaxb.setAllowPartClassFromHeader(true);

from("direct:start")
    .setHeader("CamelJaxbPartClass", constant("com.mycompany.model.Address"))
    .setHeader("CamelJaxbPartNamespace", constant("{http://www.camel.apache.org/jaxb/example/address/1}address"))
    .marshal(jaxb)
    .to("mock:result");
```

### Fragment

`JaxbDataFormat` has a property named `fragment` which can set the `Marshaller.JAXB_FRAGMENT` property on the JAXB Marshaller. If you don’t want the JAXB Marshaller to generate the XML declaration, you can set this option to be `true`. The default value of this property is `false`.

#### Writing a large XML file

To write a large XML file without holding all the data in memory, write the file in parts: the start tag of the root element, then each element, and then the end tag. Each element is marshalled with `fragment` enabled, so it has no XML declaration of its own, and is appended to the file. No special streaming writer is needed for this.

In the example below, the `findOrders` method of the `orderService` bean returns an `Iterator` of `Order` objects. The [Split](../eips/split-eip.md) EIP in streaming mode takes one order at a time from the iterator. The data can also come from a component that streams its result, such as the [SQL](../sql-component.md) component with `outputType=StreamList`.

**Java**

```java
JaxbDataFormat jaxb = new JaxbDataFormat("com.mycompany.model");
jaxb.setFragment(true);

from("direct:export")
    // the XML declaration and the start tag of the root element, in a new file
    .setBody(constant("<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n<orders>\n"))
    .to("file:export?fileName=orders.xml&fileExist=Override")
    // returns an Iterator of Order objects
    .to("bean:orderService?method=findOrders")
    // each order is marshalled on its own and appended to the file
    .split(body()).streaming()
        .marshal(jaxb)
        .to("file:export?fileName=orders.xml&fileExist=Append")
    .end()
    // the end tag of the root element
    .setBody(constant("</orders>\n"))
    .to("file:export?fileName=orders.xml&fileExist=Append");
```

**XML**

```xml
<route>
    <from uri="direct:export"/>
    <setBody>
        <constant><![CDATA[<?xml version="1.0" encoding="UTF-8"?><orders>]]></constant>
    </setBody>
    <to uri="file:export?fileName=orders.xml&amp;fileExist=Override"/>
    <to uri="bean:orderService?method=findOrders"/>
    <split streaming="true">
        <simple>${body}</simple>
        <marshal>
            <jaxb contextPath="com.mycompany.model" fragment="true"/>
        </marshal>
        <to uri="file:export?fileName=orders.xml&amp;fileExist=Append"/>
    </split>
    <setBody>
        <constant><![CDATA[</orders>]]></constant>
    </setBody>
    <to uri="file:export?fileName=orders.xml&amp;fileExist=Append"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:export
      steps:
        - setBody:
            expression:
              constant:
                expression: '<?xml version="1.0" encoding="UTF-8"?><orders>'
        - to:
            uri: file:export
            parameters:
              fileName: orders.xml
              fileExist: Override
        - to:
            uri: bean:orderService
            parameters:
              method: findOrders
        - split:
            streaming: true
            expression:
              simple:
                expression: "${body}"
            steps:
              - marshal:
                  jaxb:
                    contextPath: com.mycompany.model
                    fragment: true
              - to:
                  uri: file:export
                  parameters:
                    fileName: orders.xml
                    fileExist: Append
        - setBody:
            expression:
              constant:
                expression: "</orders>"
        - to:
            uri: file:export
            parameters:
              fileName: orders.xml
              fileExist: Append
```

### Ignoring Non-XML Characters

`JaxbDataFormat` supports ignoring [Non-XML Characters](https://www.w3.org/TR/xml/#NT-Char), you need to set the `filterNonXmlChars` property to `true`. The `JaxbDataFormat` will replace any non-XML character with a space character (`" "`) during message marshalling or unmarshalling. You can also set the Exchange property `Exchange.FILTER_NON_XML_CHARS`.

  
|  | JDK 1.5 | JDK 1.6+ |
| --- | --- | --- |
| Filtering in use | StAX API and implementation | No |
| Filtering not in use | StAX API only | No |

This feature has been tested with Woodstox 3.2.9 and Sun JDK 1.6 StAX implementation.

`JaxbDataFormat` now allows you to customize the `XMLStreamWriter` used to marshal the stream to XML. Using this configuration, you can add your own stream writer to completely remove, escape, or replace non-XML characters.

_Java-only: Java programmatic data format configuration_

```java
JaxbDataFormat customWriterFormat = new JaxbDataFormat("org.apache.camel.foo.bar");
customWriterFormat.setXmlStreamWriterWrapper(new TestXmlStreamWriter());
```

The following example shows this in XML, and also enables Camel’s non-XML filtering:

```xml
<camel>
  <bean name="testXmlStreamWriterWrapper" type="org.apache.camel.jaxb.TestXmlStreamWriter"/>

  <dataFormats>
    <jaxb id="myJaxb" contextPath="org.apache.camel.foo.bar" filterNonXmlChars="true" xmlStreamWriterWrapper="#testXmlStreamWriterWrapper"/>
  </dataFormats>
</camel>
```

### Working with the `ObjectFactory`

If you use XJC to create the java class from the schema, you will get an `ObjectFactory` for your JAXB context. Since the `ObjectFactory` uses [JAXBElement](https://jakarta.ee/specifications/xml-binding/4.0/apidocs/jakarta.xml.bind/jakarta/xml/bind/JAXBElement.html) to hold the reference of the schema and element instance value, `JaxbDataformat` will ignore the `JAXBElement` by default, and you will get the element instance value instead of the `JAXBElement` object from the unmarshaled message body.

If you want to get the `JAXBElement` object form the unmarshaled message body, you need to set the `JaxbDataFormat` `ignoreJAXBElement` property to be `false`.

### Setting the encoding

You can set the `encoding` option on the `JaxbDataFormat` to configure the `Marshaller.JAXB_ENCODING` encoding property on the JAXB Marshaller.

You can set up which encoding to use when you declare the `JaxbDataFormat`. You can also provide the encoding in the Exchange property `Exchange.CHARSET_NAME`. This property will override the encoding set on the `JaxbDataFormat`.

### Controlling namespace prefix mapping

When marshalling using [JAXB](#) or [SOAP](#) then the JAXB implementation will automatically assign namespace prefixes, such as `ns2`, `ns3`, `ns4` etc. To control this mapping, Camel allows you to refer to a map which contains the desired mapping.

For example, we can define a `Map` with the mapping as a bean. In the bean below, we map SOAP to use soap as a prefix. While our custom namespace `[http://www.mycompany.com/foo/2](http://www.mycompany.com/foo/2)` is not using any prefix.

```xml
<bean name="myMap" type="java.util.Map" factoryMethod="of">
  <constructors>
    <constructor index="0" value="http://www.w3.org/2003/05/soap-envelope"/>
    <constructor index="1" value="soap"/>
    <!-- we don't want any prefix for our namespace -->
    <constructor index="2" value="http://www.mycompany.com/foo/2"/>
    <constructor index="3" value=""/>
  </constructors>
</bean>
```

To use this in JAXB or SOAP data formats, you refer to this map, using the `namespacePrefix` attribute as shown below. Then Camel will look up in the Registry a `java.util.Map` with the id `myMap`, which was what we defined above.

```xml
<marshal>
  <soap version="1.2" contextPath="com.mycompany.foo" namespacePrefix="myMap"/>
</marshal>
```

### Schema validation

The `JaxbDataFormat` supports validation by marshalling and unmarshalling from / to XML. You can use the prefix `classpath:`, `file:` or `http:` to specify how the resource should be resolved. You can separate multiple schema files by using the `,` character.

> **Note**
> if the XSD schema files import/access other files, then you need to enable file protocol (or others to allow access)

Using the Java DSL, you can configure it in the following way:

_Java-only: Java programmatic data format configuration_

```java
JaxbDataFormat jaxbDataFormat = new JaxbDataFormat();
jaxbDataFormat.setContextPath(Person.class.getPackage().getName());
jaxbDataFormat.setSchema("classpath:person.xsd,classpath:address.xsd");
jaxbDataFormat.setAccessExternalSchemaProtocols("file");
```

You can do the same using the XML DSL:

```xml
<marshal>
    <jaxb id="jaxb" contextPath="com.acme.model" schema="classpath:person.xsd,classpath:address.xsd"
          accessExternalSchemaProtocols="file"/>
</marshal>
```

And using the YAML DSL:

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - marshal:
            jaxb:
              contextPath: com.acme.model
              schema: "classpath:person.xsd,classpath:address.xsd"
              accessExternalSchemaProtocols: file
        - to:
            uri: mock:result
```

### Schema Location

The `JaxbDataFormat` supports to specify the `SchemaLocation` when marshalling the XML.

Using the Java DSL, you can configure it in the following way:

_Java-only: Java programmatic data format configuration_

```java
JaxbDataFormat jaxbDataFormat = new JaxbDataFormat();
jaxbDataFormat.setContextPath(Person.class.getPackage().getName());
jaxbDataFormat.setSchemaLocation("schema/person.xsd");
```

You can do the same using the XML DSL:

```xml
<marshal>
    <jaxb id="jaxb" contextPath="com.acme.model" schemaLocation="schema/person.xsd"/>
</marshal>
```

### Marshal data that is already XML

The JAXB marshaller marshals a message body that is JAXB compatible, e.g., it is a `JAXBElement`, a java instance that has JAXB annotations, or extends `JAXBElement`. There can be situations where the message body is already in XML, e.g., from a `String` type.

The option `mustBeJAXBElement` is `false` by default: a message body that is not JAXB compatible (`jakarta.xml.bind.JAXBIntrospector#isElement` returns `false`) is then written as-is, as XML already. Text, bytes, a stream, a file or a DOM document can be written this way. An object that Camel cannot convert to a stream, such as a `Map`, a `List` or an object of a class without JAXB annotations, fails with an error that names its class. Set `mustBeJAXBElement` to `true` to fail with an `InvalidPayloadException` for every body that is not JAXB compatible.

To marshal your own class that has no JAXB annotations, add `@XmlRootElement` to it, use an `ObjectFactory` with a method for it, or set `partClass` and `partNamespace`. The `JAXBContext` must also know the class.

### Type conversion

`camel-jaxb` also adds a fallback [type converter](../../../manual/type-converter.md), which is used without any configuration when `camel-jaxb` is on the classpath:

-   XML as text, bytes, a stream or a `Source` converts to a class annotated with `@XmlRootElement`.
    
-   An object of a class annotated with `@XmlRootElement` converts to XML, such as a `String` or `byte[]`.
    

So `convertBodyTo(Order.class)`, `getBody(Order.class)` and a bean method with an `Order` parameter work on an XML body, without an `unmarshal` step. The converter creates a `JAXBContext` per class and keeps it. It does not use the options of a JAXB data format in your routes.

The converter marshals with pretty print. To turn it off, set the global option `CamelJaxbPrettyPrint` to `false`:

```properties
camel.main.globalOptions[CamelJaxbPrettyPrint] = false
```