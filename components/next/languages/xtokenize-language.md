# XML Tokenize

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The XML Tokenize language (xtokenize) is a tokenizer specifically designed for XML documents. Unlike the conventional [Tokenize language](tokenize-language.md), which is primarily a text-based tokenizer, XML Tokenize uses a StAX parser to interpret the XML structure while producing tokens.

The conventional Tokenize language also provides an xml option for XML-aware tokenization (xml=true). This should not be confused with XML Tokenize: xtokenize uses different tokenization semantics and is intended for different use cases.

Use xtokenize when XML structure or namespaces are important, or when you want a tokenizer specifically designed for XML documents. Use the conventional Tokenize language when you primarily need text-based tokenization and XML awareness is sufficient for your use case.

-   **Category**: Core, XML
-   **Use it as**: Expression or predicate: `xtokenize`
-   **Reads**: The message body, or a header, variable or exchange property with [`source`](#_language_option_source)
-   **Status**: Stable, since Camel 2.14
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/stax.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/stax.md) (JVM and native)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-stax</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-stax-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-stax</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-stax` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (8) | [Message Body](#_generated_body)

## XML Tokenizer Options

The XML Tokenize language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **mode** (common) | `i` | `Enum` | 
The extraction mode. The available extraction modes are: i - injecting the contextual namespace bindings into the extracted token (default), w - wrapping the extracted token in its ancestor context, u - unwrapping the extracted token to its child content, t - extracting the text content of the specified element.

Enum values:

-   i
    
-   w
    
-   u
    
-   t
    





 |
| **group** (common) |  | `Integer` | To group N parts together. |
| **namespaceMappings** (common) |  | `String` | The XML Namespaces of prefix to uri mappings in one string, such as p1=uri1,p2=uri2. The mappings are separated by commas or new lines, and the prefix and the uri by the first =. This allows to configure several namespaces from one property placeholder. |
| **namespacesRef** (advanced) |  | `String` | Reference to a org.apache.camel.support.builder.Namespaces bean in the registry to use for the XML Namespaces of prefix to uri mappings. |
| **source** (common) |  | `String` | Source to use, instead of message body. You can prefix with variable:, header:, or property: to specify kind of source. Otherwise, the source is assumed to be a variable. Use empty or null to use default source, which is the message body. |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

## Message Body

The message body at each side of the XML Tokenize language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | XML as text, bytes, a stream or a file, or a DOM.
Not known when `source` is set.

 |
| **Expression result** | `iterator` | An Iterator of the elements the path matches as XML text, read once; mode t gives their text. With group, each N elements are joined into one text. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Namespaces

The XML Tokenize language is namespace aware, so a tokenized element can be selected by its prefix. The prefix to URI mappings can be declared inline, or shared across several expressions by registering a `org.apache.camel.support.builder.Namespaces` bean and referring to it with the `namespacesRef` option:

**Java**

```java
@BindToRegistry("myNamespaces")
Namespaces myNamespaces = new Namespaces("c", "http://acme.com/cheese");

from("file:inbox")
    .split(expression().xtokenize("//c:order").namespacesRef("myNamespaces").end())
        .to("mock:result");
```

**XML**

```xml
<camel xmlns="http://camel.apache.org/schema/xml-io">

  <bean name="myNamespaces" type="org.apache.camel.support.builder.Namespaces">
    <properties>
      <property key="namespaces[c]" value="http://acme.com/cheese"/>
    </properties>
  </bean>

  <route>
    <from uri="file:inbox"/>
    <split>
      <xtokenize namespacesRef="myNamespaces">//c:order</xtokenize>
      <to uri="mock:result"/>
    </split>
  </route>

</camel>
```

**YAML**

```yaml
- beans:
    - name: myNamespaces
      type: org.apache.camel.support.builder.Namespaces
      properties:
        namespaces[c]: "http://acme.com/cheese"
- route:
    from:
      uri: "file:inbox"
      steps:
        - split:
            expression:
              xtokenize:
                expression: "//c:order"
                namespacesRef: "myNamespaces"
            steps:
              - to:
                  uri: "mock:result"
```

Each prefix is configured as a `namespaces[prefix]` property on the bean, with the namespace URI as the value.

If the expression declares namespaces inline as well, then the inline namespaces win and `namespacesRef` is ignored.

Instead of a bean, several namespaces can also be given inline in one string, with the `namespaceMappings` option, such as `namespaceMappings: "c=http://acme.com/cheese,w=http://acme.com/wine"`. See the [XPath](xpath-language.md#_several_namespaces_in_one_string) language for the syntax.

## Example

Suppose the input XML contains multiple orders:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<orders xmlns="urn:shop">
    <order>
        <id>1001</id>
        <customer>John</customer>
    </order>
    <order>
        <id>1002</id>
        <customer>Jane</customer>
    </order>
</orders>
```

The XML Tokenize language can be used with the Split EIP to split the document into one message for each `order` element.

**Java**

```java
var ns = new org.apache.camel.support.builder.Namespaces("shop", "urn:shop");

from("direct:start")
  .split()
    .xtokenize("//shop:order", 'i', ns)
      .streaming()
    .to("mock:order");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <split streaming="true">
        <xtokenize>//shop:order
            <namespace key="shop" value="urn:shop"/>
        </xtokenize>
        <to uri="mock:order"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: 'direct:start'
      steps:
        - split:
            streaming: true
            expression:
              xtokenize:
                expression: '//shop:order'
                namespace:
                  - key: shop
                    value: 'urn:shop'
            steps:
              - to:
                  uri: 'mock:order'
```

The Split EIP produces two messages. The body of the first message is:

Output message 1

```xml
<order xmlns="urn:shop">
    <id>1001</id>
    <customer>John</customer>
</order>
```

The body of the second message is:

Output message 2

```xml
<order xmlns="urn:shop">
    <id>1002</id>
    <customer>Jane</customer>
</order>
```

The `shop` namespace is mapped to `urn:shop`, allowing the XPath expression `//shop:order` to identify the namespaced `order` elements.

## Extraction modes

The `mode` option sets what each token holds:

-   `i` (default): the element, with the namespace declarations of its ancestors added to it.
    
-   `w`: the element, wrapped in its ancestor elements.
    
-   `u`: the content of the element, without the element itself.
    
-   `t`: the text content of the element.
    

The Split EIP page shows the token of each mode for one input, see [Streaming big XML payloads using XML Tokenize language](../eips/split-streaming.md#_streaming_big_xml_payloads_using_xml_tokenize_language).

## Grouping

The `group` option puts N tokens together in one token, so the Split EIP sends one message for every N elements. How the tokens of a group are put together depends on the mode:

-   `w`: the elements of the group are wrapped once in their ancestor elements. A group holds only elements of the same parent: when the parent ends, the group ends, even if it holds fewer than N elements.
    
-   `i`, `u` and `t`: the tokens of the group are wrapped in a `<group>` element, which has no namespace.
    

For example, to split the orders two at a time, and keep the `orders` root element around each pair:

**Java**

```java
var ns = new org.apache.camel.support.builder.Namespaces("shop", "urn:shop");

from("direct:start")
  .split()
    .xtokenize("//shop:order", 'w', ns, 2)
      .streaming()
    .to("mock:order");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <split streaming="true">
        <xtokenize mode="w" group="2">//shop:order
            <namespace key="shop" value="urn:shop"/>
        </xtokenize>
        <to uri="mock:order"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: 'direct:start'
      steps:
        - split:
            streaming: true
            expression:
              xtokenize:
                expression: '//shop:order'
                mode: w
                group: 2
                namespace:
                  - key: shop
                    value: 'urn:shop'
            steps:
              - to:
                  uri: 'mock:order'
```

With the two orders of the example above, the Split EIP produces one message:

Output message

```xml
<?xml version="1.0" encoding="UTF-8"?>
<orders xmlns="urn:shop">
    <order>
        <id>1001</id>
        <customer>John</customer>
    </order><order>
        <id>1002</id>
        <customer>Jane</customer>
    </order></orders>
```

In mode `i`, the same route produces `<group><order xmlns="urn:shop">...</order><order xmlns="urn:shop">...</order></group>`.

See the [Split EIP](../eips/split-eip.md) for more examples.