# JSONPath

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports [JSONPath](https://github.com/json-path/JsonPath/) to allow using [Expression](../../../manual/expression.md) or [Predicate](../../../manual/predicate.md) on JSON messages.

-   **Category**: JSON
-   **Use it as**: Expression or predicate: `jsonpath`
-   **Reads**: The message body, or a header, variable or exchange property with [`source`](#_language_option_source)
-   **Status**: Stable, since Camel 2.13
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/jsonpath.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/jsonpath.md) (JVM and native)
-   **Configure it**: `camel.language.jsonpath.*` in `application.properties`, see [the options](#_language_configuration)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jsonpath</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jsonpath-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jsonpath</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-jsonpath` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (10) | [Language Configuration](#_language_configuration) (6) | [Message Body](#_generated_body)

## JSONPath Options

The JSONPath language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **suppressExceptions** (common) | `false` | `Boolean` | Whether to suppress exceptions such as PathNotFoundException. |
| **allowSimple** (advanced) | `true` | `Boolean` | Whether to allow in inlined Simple exceptions in the JSONPath expression. |
| **allowEasyPredicate** (advanced) | `true` | `Boolean` | Whether to allow using the easy predicate parser to pre-parse predicates. |
| **writeAsString** (common) | `false` | `Boolean` | Whether to write the output of each row/element as a JSON String value instead of a Map/POJO value. |
| **unpackArray** (common) | `false` | `Boolean` | Whether to unpack a single element json-array into an object. |
| **option** (advanced) |  | `Enum` | 
To configure additional options on JSONPath. Multiple values can be separated by comma.

Enum values:

-   DEFAULT\_PATH\_LEAF\_TO\_NULL
    
-   ALWAYS\_RETURN\_LIST
    
-   AS\_PATH\_LIST
    
-   SUPPRESS\_EXCEPTIONS
    
-   REQUIRE\_PROPERTIES
    





 |
| **source** (common) |  | `String` | Source to use, instead of message body. You can prefix with variable:, header:, or property: to specify kind of source. Otherwise, the source is assumed to be a variable. Use empty or null to use default source, which is the message body. |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

### Configuring the language

The JSONPath language itself has the following options, which apply to all its expressions. You set them in a configuration file such as `application.properties`, with the option name after the `camel.language.jsonpath.` prefix.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **suppressExceptions** (common) | `false` | `Boolean` | Whether to suppress exceptions such as PathNotFoundException. |
| **allowSimple** (advanced) | `true` | `Boolean` | Whether to allow in inlined Simple exceptions in the JSONPath expression. |
| **allowEasyPredicate** (advanced) | `true` | `Boolean` | Whether to allow using the easy predicate parser to pre-parse predicates. |
| **writeAsString** (common) | `false` | `Boolean` | Whether to write the output of each row/element as a JSON String value instead of a Map/POJO value. |
| **unpackArray** (common) | `false` | `Boolean` | Whether to unpack a single element json-array into an object. |
| **options** (advanced) |  | `Enum` | 
To configure additional options on JSONPath. Multiple values can be separated by comma.

Enum values:

-   DEFAULT\_PATH\_LEAF\_TO\_NULL
    
-   ALWAYS\_RETURN\_LIST
    
-   AS\_PATH\_LIST
    
-   SUPPRESS\_EXCEPTIONS
    
-   REQUIRE\_PROPERTIES
    





 |

## Message Body

The message body at each side of the JSONPath language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `any` | JSON as text, bytes, a stream or a file, or parsed: a Map or a List. A POJO is read through Jackson. |
| **Expression result** | `unknown` | 
The value the path selects: a Map for an object, a List for an array or for a path with a wildcard or a filter, otherwise text, a number or a boolean.

With `resultType` set: an object of the class it names, or null.

-   With `writeAsString=true`: `text` or `list`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

### JSONPath Syntax

Using the JSONPath syntax takes some time to learn, even for basic predicates. So for example, to find out all the cheap books you have to do:

```text
$.store.book[?(@.price < 20)]
```

### Easy JSONPath Syntax

However, what if you could just write it as:

```text
store.book.price < 20
```

And you can omit the path if you just want to look at nodes with a price key:

```text
price < 20
```

To support this there is an `EasyPredicateParser` which kicks in if you have defined the predicate using a basic style with a single operator. You can also write it with a root or a deep scan, for example:

```text
$.status == 'paid'
$..price < 10
```

Regular JSONPath expressions that already contain a filter (`[?(`) or have no operator are passed through unchanged.

The easy syntax is:

```text
left OP right
```

You can use Camel simple language in the right operator, eg:

```text
store.book.price < ${header.limit}
```

See the [JSONPath](https://github.com/json-path/JsonPath) project page for more syntax examples.

### JSONPath as a predicate

When JSONPath is used as a predicate, such as in a `when` of a [Content-Based Router](../eips/choice-eip.md) or in a [Filter](../eips/filter-eip.md), its result is turned into `true` or `false`. A list is `true` when it is not empty, a `Boolean` is its value, a `String` is `false` when it is blank or `false`, and any other value is `true` when it is not null. So a filter expression such as `$[?(@.status == 'Start')]` that matches nothing gives an empty list, which is `false`. To get the matching elements, use the same expression in a `setBody`.

## Examples

For example, you can use JSONPath in a [Predicate](../../../manual/predicate.md) with the [Content-Based Router](../eips/choice-eip.md) EIP.

**Java**

```java
from("queue:books.new")
  .choice()
    .when().jsonpath("$.store.book[?(@.price < 10)]")
      .to("jms:queue:book.cheap")
    .when().jsonpath("$.store.book[?(@.price < 30)]")
      .to("jms:queue:book.average")
    .otherwise()
      .to("jms:queue:book.expensive");
```

**XML DSL**

```xml
<route>
  <from uri="direct:start"/>
  <choice>
    <when>
      <jsonpath>$.store.book[?(@.price &lt; 10)]</jsonpath>
      <to uri="mock:cheap"/>
    </when>
    <when>
      <jsonpath>$.store.book[?(@.price &lt; 30)]</jsonpath>
      <to uri="mock:average"/>
    </when>
    <otherwise>
      <to uri="mock:expensive"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - choice:
            when:
              - expression:
                  jsonpath:
                    expression: "$.store.book[?(@.price < 10)]"
                steps:
                  - to:
                      uri: mock:cheap
              - expression:
                  jsonpath:
                    expression: "$.store.book[?(@.price < 30)]"
                steps:
                  - to:
                      uri: mock:average
            otherwise:
              steps:
                - to:
                    uri: mock:expensive
```

To look up one element by a field, such as the stock item of a SKU, filter on the field and set `resultType` to `java.util.Map` (or another non-collection type). A single match is then returned as the element, and no match returns `null`, which the route answers as a 404. The `${header.sku}` in the expression is [inline Simple](#_inline_simple_expressions):

**Java**

```java
from("direct:one-sku")
    .setBody(constant("resource:file:stock.json"))
    .setBody().jsonpath("$[?(@.sku == '${header.sku}')]", Map.class)
    .choice()
        .when(body().isNull())
            .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(404))
            .setBody(simple("unknown SKU ${header.sku}"))
        .otherwise()
            .marshal().json()
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:one-sku"/>
  <setBody>
    <constant>resource:file:stock.json</constant>
  </setBody>
  <setBody>
    <jsonpath resultType="java.util.Map">$[?(@.sku == '${header.sku}')]</jsonpath>
  </setBody>
  <choice>
    <when>
      <simple>${body} == null</simple>
      <setHeader name="CamelHttpResponseCode">
        <constant>404</constant>
      </setHeader>
      <setBody>
        <simple>unknown SKU ${header.sku}</simple>
      </setBody>
    </when>
    <otherwise>
      <marshal>
        <json/>
      </marshal>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:one-sku
      steps:
        - setBody:
            expression:
              constant:
                expression: resource:file:stock.json
        - setBody:
            expression:
              jsonpath:
                expression: "$[?(@.sku == '${header.sku}')]"
                resultType: java.util.Map
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} == null"
                steps:
                  - setHeader:
                      name: CamelHttpResponseCode
                      expression:
                        constant:
                          expression: "404"
                  - setBody:
                      expression:
                        simple:
                          expression: "unknown SKU ${header.sku}"
            otherwise:
              steps:
                - marshal:
                    json: {}
```

> **Note**
> When the filter matches more than one element, a non-collection `resultType` also returns `null`, so use this form only when at most one element can match. The `unpackArray` option does not help here: it unpacks a single-element list, but leaves an empty list as an empty list.

### Supported message body types

Camel JSONPath supports message body using the following types:

 
| Type | Comment |
| --- | --- |
| `File` | Reading from files |
| `String` | Plain strings |
| `Map` | Message bodies as `java.util.Map` types |
| `List` | Message bodies as `java.util.List` types |
| `JsonNode` | A Jackson 3 (`tools.jackson`) or Jackson 2 (`com.fasterxml.jackson`) `JsonNode` |
| `POJO` | camel-jsonpath uses Jackson 3 to read the message body as POJO and convert to `java.util.Map` which is supported by JSONPath. |
| `InputStream` | If none of the above types matches, then Camel will attempt to read the message body as a `java.io.InputStream`. |

If a message body is of unsupported type, then an exception is thrown by default. However, you can configure JSONPath to suppress exceptions (see below)

### Suppressing exceptions

By default, jsonpath will throw an exception if the json payload does not have a valid path accordingly to the configured jsonpath expression. In some use-cases, you may want to ignore this in case the json payload contains optional data. Therefore, you can set the option `suppressExceptions` to `true` to ignore this as shown:

**Java**

```java
from("direct:start")
    .choice()
        // use true to suppress exceptions
        .when().jsonpath("person.middlename", true)
            .to("mock:middle")
        .otherwise()
            .to("mock:other");
```

**XML DSL**

```xml
<route>
  <from uri="direct:start"/>
  <choice>
    <when>
      <jsonpath suppressExceptions="true">person.middlename</jsonpath>
      <to uri="mock:middle"/>
    </when>
    <otherwise>
      <to uri="mock:other"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - choice:
            when:
              - expression:
                  jsonpath:
                    expression: person.middlename
                    suppressExceptions: true
                steps:
                  - to:
                      uri: mock:middle
            otherwise:
              steps:
                - to:
                    uri: mock:other
```

This option is also available on the `@JsonPath` annotation.

### Inline Simple expressions

It’s possible to inlined [Simple](simple-language.md) language in the JSONPath expression using the simple syntax `${xxx}`.

An example is shown below:

**Java**

```java
from("direct:start")
  .choice()
    .when().jsonpath("$.store.book[?(@.price < ${header.cheap})]")
      .to("mock:cheap")
    .when().jsonpath("$.store.book[?(@.price < ${header.average})]")
      .to("mock:average")
    .otherwise()
      .to("mock:expensive");
```

**XML DSL**

```xml
<route>
  <from uri="direct:start"/>
  <choice>
    <when>
      <jsonpath>$.store.book[?(@.price &lt; ${header.cheap})]</jsonpath>
      <to uri="mock:cheap"/>
    </when>
    <when>
      <jsonpath>$.store.book[?(@.price &lt; ${header.average})]</jsonpath>
      <to uri="mock:average"/>
    </when>
    <otherwise>
      <to uri="mock:expensive"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - choice:
            when:
              - expression:
                  jsonpath:
                    expression: "$.store.book[?(@.price < ${header.cheap})]"
                steps:
                  - to:
                      uri: mock:cheap
              - expression:
                  jsonpath:
                    expression: "$.store.book[?(@.price < ${header.average})]"
                steps:
                  - to:
                      uri: mock:average
            otherwise:
              steps:
                - to:
                    uri: mock:expensive
```

The inlined Simple expressions also work when the result becomes the message body, for example to filter a JSON array down to the elements matching a header, such as the path parameter of a rest service. A filter returns a list (empty when nothing matches), so set `resultType` to `java.util.List` and check its size. The element found is a `Map`, which is marshalled back to JSON:

**Java**

```java
from("direct:one-sku")
    .setBody(constant("resource:file:stock.json"))
    .setBody().jsonpath("$[?(@.sku == '${header.sku}')]", List.class)
    .choice()
        .when(simple("${body.size()} == 0"))
            .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(404))
            .setBody(simple("unknown SKU ${header.sku}"))
        .otherwise()
            .setBody(simple("${body[0]}"))
            .marshal().json()
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:one-sku"/>
  <setBody>
    <constant>resource:file:stock.json</constant>
  </setBody>
  <setBody>
    <jsonpath resultType="java.util.List">$[?(@.sku == '${header.sku}')]</jsonpath>
  </setBody>
  <choice>
    <when>
      <simple>${body.size()} == 0</simple>
      <setHeader name="CamelHttpResponseCode">
        <constant>404</constant>
      </setHeader>
      <setBody>
        <simple>unknown SKU ${header.sku}</simple>
      </setBody>
    </when>
    <otherwise>
      <setBody>
        <simple>${body[0]}</simple>
      </setBody>
      <marshal>
        <json/>
      </marshal>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:one-sku
      steps:
        - setBody:
            expression:
              constant:
                expression: resource:file:stock.json
        - setBody:
            expression:
              jsonpath:
                expression: "$[?(@.sku == '${header.sku}')]"
                resultType: java.util.List
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body.size()} == 0"
                steps:
                  - setHeader:
                      name: CamelHttpResponseCode
                      expression:
                        constant:
                          expression: "404"
                  - setBody:
                      expression:
                        simple:
                          expression: "unknown SKU ${header.sku}"
            otherwise:
              steps:
                - setBody:
                    expression:
                      simple:
                        expression: "${body[0]}"
                - marshal:
                    json: {}
```

When the filter matches on a unique key, such as the SKU, you can let JsonPath return the element itself instead of a list, with `resultType` set to `java.util.Map`: see the lookup in [Examples](#_examples).

You can turn off support for inlined Simple expression by setting the option `allowSimple` to `false` as shown:

**Java**

```java
from("direct:start")
    .choice()
        .when(expression().jsonpath("$.store.book[?(@.price < 10)]").allowSimple(false).end())
            .to("mock:cheap")
        .otherwise()
            .to("mock:expensive");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <choice>
    <when>
      <jsonpath allowSimple="false">$.store.book[?(@.price &lt; 10)]</jsonpath>
      <to uri="mock:cheap"/>
    </when>
    <otherwise>
      <to uri="mock:expensive"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - choice:
            when:
              - expression:
                  jsonpath:
                    expression: "$.store.book[?(@.price < 10)]"
                    allowSimple: false
                steps:
                  - to:
                      uri: mock:cheap
            otherwise:
              steps:
                - to:
                    uri: mock:expensive
```

### Using variables as source

By default, the message body is the source for the jsonpath evaluation. However, if you need to refer to a variable or message header instead as the body, then this is easy as shown below:

**Java**

```java
from("direct:start")
    .setVariable("cars", constant("[\"Ford\", \"BMW\", \"Fiat\"]"))
    .setBody(simple("${jsonpath(variable:cars , $.length())}"))
    .to("mock:cars");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setVariable name="cars">
    <constant>["Ford", "BMW", "Fiat"]</constant>
  </setVariable>
  <setBody>
    <simple>${jsonpath(variable:cars , $.length())}</simple>
  </setBody>
  <to uri="mock:cars"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setVariable:
            name: cars
            expression:
              constant:
                expression: '["Ford", "BMW", "Fiat"]'
        - setBody:
            expression:
              simple:
                expression: "${jsonpath(variable:cars , $.length())}"
        - to:
            uri: mock:cars
```

Here we set a variable named _cars_ with a json array of 3 cars. Then we want to count the length of the array using jsonpath length function. Notice how we use the inlined simple language, and can easily refer to the variable as the source using `variable:cars`.

### JSONPath injection

You can use [Bean Integration](../../../manual/bean-integration.md) to invoke a method on a bean and use various languages such as JSONPath (via the `@JsonPath` annotation) to extract a value from the message and bind it to a method parameter, as shown below:

_Java-only: Java annotation bean integration_

```java
public class Foo {

    @Consume("activemq:queue:books.new")
    public void doSomething(@JsonPath("$.store.book[*].author") String author, @Body String json) {
      // process the inbound message here
    }
}
```

### Encoding Detection

The encoding of the JSON document is detected automatically, if the document is encoded in unicode (UTF-8, UTF-16LE, UTF-16BE, UTF-32LE, UTF-32BE) as specified in RFC-4627. If the encoding is a non-unicode encoding, you can either make sure that you enter the document in String format to JSONPath, or you can specify the encoding in the header `CamelJsonPathJsonEncoding`.

### Split JSON data into sub rows as JSON

You can use JSONPath to split a JSON document, such as:

**Java**

```java
from("direct:start")
    .split().jsonpath("$.store.book[*]", List.class)
    .to("log:book");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <split>
    <jsonpath resultType="java.util.List">$.store.book[*]</jsonpath>
    <to uri="log:book"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - split:
            expression:
              jsonpath:
                expression: "$.store.book[*]"
                resultType: java.util.List
            steps:
              - to:
                  uri: log:book
```

> **Important**
> Notice how we specify `List.class` as the result-type. This is because if there is only a single element (only 1 book), then jsonpath will return the single entity as a `Map` instead of `List<Map>`. Therefore, we tell Camel that the result should always be a `List`, and Camel will then automatic wrap the single element into a new `List` object.

When the JSON document is an array, such as `[{"title": "book 1"}, {"title": "book 2"}]`, split it with `$[*]`.

Then each book is logged, however the message body is a `Map` instance. Sometimes you may want to output this as plain String JSON value instead, which can be done with the `writeAsString` option as shown:

**Java**

```java
from("direct:start")
    .split().jsonpathWriteAsString("$.store.book[*]", List.class)
    .to("log:book");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <split>
    <jsonpath resultType="java.util.List" writeAsString="true">$.store.book[*]</jsonpath>
    <to uri="log:book"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - split:
            expression:
              jsonpath:
                expression: "$.store.book[*]"
                resultType: java.util.List
                writeAsString: true
            steps:
              - to:
                  uri: log:book
```

Then each book is logged as a String JSON value.

### Splitting large JSON files

> **Important**
> JSONPath reads the whole JSON document into memory before it evaluates the expression. Turning on `streaming` in the Split EIP does not change this: the result of the JSONPath expression is already a complete `List` when the splitter starts. For a JSON file that is too large for memory, split it without JSONPath, as shown below.

When the file has one JSON document per line (JSON Lines, often `.jsonl`), split it by line in streaming mode, and unmarshal each line with the [Jackson](../dataformats/jackson3-dataformat.md) data format. You can also use JSONPath on each line, as each line is a small JSON document.

**Java**

```java
from("file:inbox?antInclude=*.jsonl")
    .split(body().tokenize("\n")).streaming()
        .unmarshal().json(Order.class)
        .to("direct:order")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:inbox?antInclude=*.jsonl"/>
  <split streaming="true">
    <tokenize token="\n"/>
    <unmarshal>
      <json unmarshalType="com.acme.Order"/>
    </unmarshal>
    <to uri="direct:order"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        antInclude: "*.jsonl"
      steps:
        - split:
            expression:
              tokenize:
                token: "\n"
            streaming: true
            steps:
              - unmarshal:
                  json:
                    unmarshalType: com.acme.Order
              - to:
                  uri: direct:order
```

When the file is one large JSON array, read it with a Jackson `MappingIterator` from a bean, which parses one element of the array at a time, and split the iterator in streaming mode:

_Java-only: Java bean with Jackson_

```java
import java.io.InputStream;
import java.util.Iterator;

import tools.jackson.databind.ObjectReader;
import tools.jackson.databind.json.JsonMapper;

public class OrderReader {

    private final ObjectReader reader = JsonMapper.builder().build().readerFor(Order.class);

    public Iterator<Order> read(InputStream body) {
        return reader.readValues(body);
    }
}
```

**Java**

```java
from("file:inbox")
    .split(method(OrderReader.class, "read")).streaming()
        .to("direct:order")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <split streaming="true">
    <method beanType="com.acme.OrderReader" method="read"/>
    <to uri="direct:order"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - split:
            expression:
              method:
                beanType: com.acme.OrderReader
                method: read
            streaming: true
            steps:
              - to:
                  uri: direct:order
```

The Split EIP closes the iterator when it is done.

To write the parts back as one large JSON array, append each part to the output file (`fileExist=Append`) instead of building the array in memory. Write `[` before the split, put a `,` in front of every part but the first (the `CamelSplitIndex` exchange property is `0` for the first part), and write `]` after the split. The input is kept in a variable while the route writes `[`:

**Java**

```java
from("file:inbox")
    .setVariable("input", body())
    .setBody(constant("["))
    .to("file:outbox?fileName=orders.json")
    .setBody(variable("input"))
    .split(method(OrderReader.class, "read")).streaming()
        .marshal().json()
        .filter(simple("${exchangeProperty.CamelSplitIndex} > 0"))
            .transform(simple(",${body}"))
        .end()
        .to("file:outbox?fileName=orders.json&fileExist=Append")
    .end()
    .setBody(constant("]"))
    .to("file:outbox?fileName=orders.json&fileExist=Append");
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <setVariable name="input">
    <simple>${body}</simple>
  </setVariable>
  <setBody>
    <constant>[</constant>
  </setBody>
  <to uri="file:outbox?fileName=orders.json"/>
  <setBody>
    <variable>input</variable>
  </setBody>
  <split streaming="true">
    <method beanType="com.acme.OrderReader" method="read"/>
    <marshal>
      <json/>
    </marshal>
    <filter>
      <simple>${exchangeProperty.CamelSplitIndex} &gt; 0</simple>
      <transform>
        <simple>,${body}</simple>
      </transform>
    </filter>
    <to uri="file:outbox?fileName=orders.json&amp;fileExist=Append"/>
  </split>
  <setBody>
    <constant>]</constant>
  </setBody>
  <to uri="file:outbox?fileName=orders.json&amp;fileExist=Append"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - setVariable:
            name: input
            expression:
              simple:
                expression: "${body}"
        - setBody:
            expression:
              constant:
                expression: "["
        - to:
            uri: file:outbox
            parameters:
              fileName: orders.json
        - setBody:
            expression:
              variable:
                expression: input
        - split:
            expression:
              method:
                beanType: com.acme.OrderReader
                method: read
            streaming: true
            steps:
              - marshal:
                  json: {}
              - filter:
                  expression:
                    simple:
                      expression: "${exchangeProperty.CamelSplitIndex} > 0"
                  steps:
                    - transform:
                        expression:
                          simple:
                            expression: ",${body}"
              - to:
                  uri: file:outbox
                  parameters:
                    fileName: orders.json
                    fileExist: Append
        - setBody:
            expression:
              constant:
                expression: "]"
        - to:
            uri: file:outbox
            parameters:
              fileName: orders.json
              fileExist: Append
```

### Unpack a single-element array into an object

It is possible to unpack a single-element array into an object:

**Java**

```java
from("direct:start")
    .setBody().jsonpathUnpack("$.store.book", Book.class)
    .to("log:book");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setBody>
    <jsonpath unpackArray="true" resultType="com.example.Book">$.store.book</jsonpath>
  </setBody>
  <to uri="log:book"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              jsonpath:
                expression: $.store.book
                unpackArray: true
                resultType: com.example.Book
        - to:
            uri: log:book
```

If a book array contains only one book, it will be converted into a Book object.

### Using header as input

By default, JSONPath uses the message body as the input source. However, you can also use a header as input by specifying the `source` option.

For example, to count the number of books from a JSON document that was stored in a header named `books` you can do:

**Java**

```java
from("direct:start")
    .setHeader("numberOfBooks", expression().jsonpath("$..store.book.length()").resultType(int.class)
            .source("header:books").end())
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="numberOfBooks">
    <jsonpath source="header:books" resultType="int">$..store.book.length()</jsonpath>
  </setHeader>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: numberOfBooks
            expression:
              jsonpath:
                expression: $..store.book.length()
                source: header:books
                resultType: int
        - to:
            uri: mock:result
```

Here the name of the header is `books`, and the result is converted to an integer (`resultType`).

> **Tip**
> You can also use `variable:` as source prefix to refer to an Exchange variable instead of a header.

### Transforming a JSon message

For basic JSon transformation where you have a fixed structure, you can represent with a combination of using Camel simple and JSonPath language as:

```json
{
  "company": "${jsonpath($.customer.name)}",
  "location": "${jsonpath($.customer.address.country)}",
  "gold": ${jsonpath($.customer.orders.length() > 5)}
}
```

Here we use the simple language to define the structure and use JSonPath as inlined functions via the `${jsonpath(exp)}` syntax.

This makes it possible to use simple as a template language to define a basic structure and then JSonPath to grab the data from an incoming JSon message. The output of the transformation is also JSon, but with simple you could also make it XML or plain text based:

```xml
<customer gold="${jsonpath($.customer.orders.length() > 5)}">
    <company>${jsonpath($.customer.name)}</company>
    <location>${jsonpath($.customer.address.country)}</location>
</customer>
```