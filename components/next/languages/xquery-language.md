# XQuery

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports [XQuery](http://www.w3.org/TR/xquery/) to allow an [Expression](../../../manual/expression.md) or [Predicate](../../../manual/predicate.md) to be used in the [DSL](../../../manual/dsl.md).

For example, you could use XQuery to create a predicate in a [Message Filter](../eips/filter-eip.md) or as an expression for a [Recipient List](../eips/recipientList-eip.md).

-   **Category**: XML, Transformation
-   **Use it as**: Expression or predicate: `xquery`
-   **Reads**: The message body, or a header, variable or exchange property with [`source`](#_language_option_source)
-   **Status**: Stable, since Camel 1.0
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/saxon.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/saxon.md) (JVM and native)
-   **Configure it**: `camel.language.xquery.*` in `application.properties`, see [the options](#_language_configuration)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-saxon</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-saxon-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-saxon</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-saxon` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (7) | [Language Configuration](#_language_configuration) (1) | [Message Body](#_generated_body)

## XQuery Language options

The XQuery language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **configurationRef** (advanced) |  | `String` | Reference to a saxon configuration instance in the registry to use for xquery (requires camel-saxon). |
| **namespaceMappings** (common) |  | `String` | The XML Namespaces of prefix to uri mappings in one string, such as p1=uri1,p2=uri2. The mappings are separated by commas or new lines, and the prefix and the uri by the first =. This allows to configure several namespaces from one property placeholder. |
| **namespacesRef** (advanced) |  | `String` | Reference to a org.apache.camel.support.builder.Namespaces bean in the registry to use for the XML Namespaces of prefix to uri mappings. |
| **source** (common) |  | `String` | Source to use, instead of message body. You can prefix with variable:, header:, or property: to specify kind of source. Otherwise, the source is assumed to be a variable. Use empty or null to use default source, which is the message body. |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

### Configuring the language

The XQuery language itself has the following options, which apply to all its expressions. You set them in a configuration file such as `application.properties`, with the option name after the `camel.language.xquery.` prefix.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **configuration** (advanced) |  | `Object` | To use an existing Saxon configuration, instead of default settings. |

## Message Body

The message body at each side of the XQuery language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `text`, `bytes`, `stream`, `file` or `pojo`, as xml | XML as text, bytes, a stream or a file, or a DOM or another javax.xml.transform.Source. A Map or no body fails.
Not known when `source` is set.

 |
| **Expression result** | `pojo` (`org.w3c.dom.Document`) | The result of the query as a DOM Document. A query that gives text, a number or more than one element fails unless resultType is java.lang.String or a java.util.Collection (such as java.util.List).

With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Variables

The message body will be set as the `contextItem`. And the following variables are available as well:

  
| Variable | Type | Description |
| --- | --- | --- |
| `exchange` | Exchange | The current Exchange |
| `in.body` | Object | The message body |
| `out.body` | Object | **deprecated** The OUT message body (if any) |
| `in.headers.*` | Object | You can access the value of exchange.in.headers with key **foo** by using the variable which name is in.headers.foo |
| `out.headers.*` | Object | **deprecated** You can access the value of `exchange.out.headers` with key **foo** by using the variable which name is `out.headers.foo` variable |
| `**key name**` | Object | Any `exchange.properties` and any additional parameters set using `setParameters(Map)`. These parameters are added with their own key name, for instance, if there is an exchange property with the key name **foo** then it is added as **foo**. Headers are only available as `in.headers.*`. |

The Java type of a variable value determines the XQuery type it is passed as:

 
| Java type | XQuery type |
| --- | --- |
| `java.lang.String`, `java.lang.Character`, `java.util.UUID`, enum | `xs:string` |
| `java.lang.Boolean` | `xs:boolean` |
| `java.lang.Byte`, `java.lang.Short`, `java.lang.Integer`, `java.lang.Long`, `java.math.BigInteger` | `xs:integer` |
| `java.math.BigDecimal` (and any other `java.lang.Number`) | `xs:decimal` |
| `java.lang.Double` | `xs:double` |
| `java.lang.Float` | `xs:float` |
| `byte[]` | `xs:base64Binary` |
| `java.util.Date` | `xs:dateTime` |
| `java.net.URI`, `java.net.URL` | `xs:anyURI` |
| `javax.xml.namespace.QName` | `xs:QName` |
| `org.w3c.dom.Node`, `javax.xml.transform.Source` | node |
| Saxon `Item`, `NodeInfo` or `XdmValue` | the value itself |
| `java.util.Collection`, array | sequence of the converted elements |
| `null` | empty sequence |
| any other type | external Java object (`ObjectValue`) |

## Example

**Java**

```java
from("queue:foo")
  .filter().xquery("//foo")
  .to("queue:bar");
```

**XML**

```xml
<route>
  <from uri="queue:foo"/>
  <filter>
    <xquery>//foo</xquery>
    <to uri="queue:bar"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: queue:foo
      steps:
        - filter:
            expression:
              xquery:
                expression: //foo
            steps:
              - to:
                  uri: queue:bar
```

You can also use functions inside your query, in which case you need an explicit type conversion, or you will get an `org.w3c.dom.DOMException: HIERARCHY_REQUEST_ERR`). You need to pass in the expected output type of the function. For example, the concat function returns a `String` which is done as shown:

**Java**

```java
from("direct:start")
  .recipientList().xquery("concat('mock:foo.', /person/@city)", String.class);
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <recipientList>
    <xquery resultType="java.lang.String">concat('mock:foo.', /person/@city)</xquery>
  </recipientList>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - recipientList:
            expression:
              xquery:
                expression: "concat('mock:foo.', /person/@city)"
                resultType: java.lang.String
```

### Using namespaces

An XQuery expression that uses a namespace prefix needs the namespace declared. In Java DSL use `org.apache.camel.support.builder.Namespaces`, which is passed to `xquery` as the second parameter. In XML DSL declare the prefix on a root element (`routes` or `route`), and in YAML DSL list the namespaces on the expression:

**Java**

```java
Namespaces ns = new Namespaces("c", "http://acme.com/cheese");

from("direct:start")
  .filter().xquery("/c:person[@name='James']", ns)
  .to("mock:result");
```

**XML**

```xml
<routes xmlns="http://camel.apache.org/schema/xml-io" xmlns:c="http://acme.com/cheese">
  <route>
    <from uri="direct:start"/>
    <filter>
      <xquery>/c:person[@name='James']</xquery>
      <to uri="mock:result"/>
    </filter>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - filter:
            expression:
              xquery:
                expression: "/c:person[@name='James']"
                namespace:
                  - key: c
                    value: http://acme.com/cheese
            steps:
              - to:
                  uri: mock:result
```

Each namespace is a key=value pair, where the prefix is the key. In the XQuery expression then the namespace is used by its prefix, e.g.:

```text
/c:person[@name='James']
```

The namespace builder supports adding multiple namespaces as shown:

_Java-only: adding multiple namespaces with the Namespaces builder_

```java
Namespaces ns = new Namespaces("c", "http://acme.com/cheese")
                     .add("w", "http://acme.com/wine")
                     .add("b", "http://acme.com/beer");
```

When using namespaces in XML DSL then it is different, as you set up the namespaces in the XML root tag (`camel` or `routes`), or in the `route` tag.

In the XML example below, the namespace is declared with `xmlns:foo="http://example.com/person"`:

_XML-only: a namespace_

```xml
<route xmlns:foo="http://example.com/person">
  <from uri="activemq:MyQueue"/>
  <filter>
    <xquery>/foo:person[@name='James']</xquery>
    <to uri="mqseries:SomeOtherQueue"/>
  </filter>
</route>
```

This namespace uses `foo` as prefix, so the `<xquery>` expression uses `foo:` to use this namespace.

Several namespaces can also be given inline in one string, with the `namespaceMappings` option, such as `namespaceMappings: "c=http://acme.com/cheese,w=http://acme.com/wine"`. See the [XPath](xpath-language.md#_several_namespaces_in_one_string) language for the syntax.

### Sharing namespaces via a registry bean

Declaring the prefixes on the XML root tag only works when the route itself is written in XML. To share one set of prefix to URI mappings across several expressions, register a `org.apache.camel.support.builder.Namespaces` bean and refer to it with the `namespacesRef` option:

**Java**

```java
@BindToRegistry("myNamespaces")
Namespaces myNamespaces = new Namespaces("c", "http://acme.com/cheese")
        .add("w", "http://acme.com/wine");

from("direct:start")
    .filter(expression().xquery("/c:person[@name='James']").namespacesRef("myNamespaces").end())
    .to("mock:result");
```

**XML**

```xml
<camel xmlns="http://camel.apache.org/schema/xml-io">

  <bean name="myNamespaces" type="org.apache.camel.support.builder.Namespaces">
    <properties>
      <property key="namespaces[c]" value="http://acme.com/cheese"/>
      <property key="namespaces[w]" value="http://acme.com/wine"/>
    </properties>
  </bean>

  <route>
    <from uri="direct:start"/>
    <filter>
      <xquery namespacesRef="myNamespaces">/c:person[@name='James']</xquery>
      <to uri="mock:result"/>
    </filter>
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
        namespaces[w]: "http://acme.com/wine"
- route:
    from:
      uri: "direct:start"
      steps:
        - filter:
            expression:
              xquery:
                expression: "/c:person[@name='James']"
                namespacesRef: "myNamespaces"
            steps:
              - to:
                  uri: "mock:result"
```

Each prefix is configured as a `namespaces[prefix]` property on the bean, with the namespace URI as the value. In Java DSL there is no need for this, as the `Namespaces` builder is passed to the expression directly, as shown above.

If an expression declares namespaces inline as well, then the inline namespaces win and `namespacesRef` is ignored.

## Using XQuery as transformation

We can do a message translation using transform or setBody in the route, as shown below:

**Java**

```java
from("direct:start").
   transform().xquery("/people/person");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <transform>
    <xquery>/people/person</xquery>
  </transform>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - transform:
            expression:
              xquery:
                expression: /people/person
```

Notice that xquery will use DOMResult by default, so if we want to grab the value of the person node, using `text()` we need to tell XQuery to use String as the result type, as shown:

**Java**

```java
from("direct:start")
    .transform().xquery("/people/person/text()", String.class);
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <transform>
    <xquery resultType="java.lang.String">/people/person/text()</xquery>
  </transform>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - transform:
            expression:
              xquery:
                expression: /people/person/text()
                resultType: java.lang.String
```

If you want to use Camel variables like headers, you have to explicitly declare them in the XQuery expression.

**Java**

```java
from("direct:start")
    .transform().xquery("declare variable $in.headers.foo external; element item {$in.headers.foo}")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <transform>
    <xquery>
        declare variable $in.headers.foo external;
        element item {$in.headers.foo}
    </xquery>
  </transform>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - transform:
            expression:
              xquery:
                expression: |
                  declare variable $in.headers.foo external;
                  element item {$in.headers.foo}
        - to:
            uri: mock:result
```

## Loading script from external resource

You can externalize the script and have Apache Camel load it from a resource such as `"classpath:"`, `"file:"`, or `"http:"`. This is done using the following syntax: `"resource:scheme:location"`, e.g., to refer to a file on the classpath you can do:

_Java-only: loading XQuery script from classpath with class literal_

```java
.setHeader("myHeader").xquery("resource:classpath:myxquery.txt", String.class)
```

## Learning XQuery

XQuery is a very powerful language for querying, searching, sorting and returning XML. For help learning XQuery, try these tutorials

-   Mike Kay’s [XQuery Primer](http://www.stylusstudio.com/xquery_primer.html)
    
-   The W3Schools [XQuery Tutorial](http://www.w3schools.com/xml/xquery_intro.asp)