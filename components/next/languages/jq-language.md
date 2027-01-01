# JQ

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports [JQ](https://jqlang.github.io/jq/) to allow using [Expression](../../../manual/expression.md) or [Predicate](../../../manual/predicate.md) on JSON messages.

-   **Category**: JSON, Transformation
-   **Use it as**: Expression or predicate: `jq`
-   **Reads**: The message body, or a header, variable or exchange property with [`source`](#_language_option_source)
-   **Status**: Stable, since Camel 3.18
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/jq.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/jq.md) (JVM and native)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jq</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jq-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jq</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-jq` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (4) | [Message Body](#_generated_body)

## JQ Options

The JQ language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **source** (common) |  | `String` | Source to use, instead of message body. You can prefix with variable:, header:, or property: to specify kind of source. Otherwise, the source is assumed to be a variable. Use empty or null to use default source, which is the message body. |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

## Message Body

The message body at each side of the JQ language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `text`, `bytes`, `stream`, `file` or `map`, as json | JSON as text, bytes, a stream or a file, or a Map.
Not known when `source` is set.

 |
| **Expression result** | `pojo`, `list` or `null` | A JsonNode; a List of JsonNode when the filter gives several, null when it gives none.

With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

### Message body types

Camel JQ leverages `camel-jackson3` (Jackson 3) for type conversion. To enable POJO type conversion, refer to the Camel Jackson 3 documentation. When the registry holds exactly one `tools.jackson` `ObjectMapper`, such as the `JsonMapper` of Spring Boot 4, the type converters use it, so its settings apply to how jq reads the input and converts the results.

### Using header as input

By default, JQ uses the message body as the input source. However, you can also use a header, property or variable as input by specifying the `source` option, such as `header:books`.

For example, to count the number of books from a JSON document that was stored in a header named `books` you can do:

**Java**

```java
from("direct:start")
    .setHeader("numberOfBooks",
        expression().jq(".store.books | length").resultType(int.class).source("header:books").end())
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="numberOfBooks">
    <jq source="header:books" resultType="int">.store.books | length</jq>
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
              jq:
                expression: .store.books | length
                resultType: int
                source: header:books
        - to:
            uri: mock:result
```

### Camel supplied JQ Functions

> **Note**
> JQ comes with about a hundred built-in functions, and you can see many examples from [JQ](https://jqlang.github.io/jq/) documentation.

The camel-jq adds the following functions:

-   `header`: allow accessing the Message header in a JQ expression.
    
-   `property`: allow accessing the Exchange property in a JQ expression.
    
-   `constant`: allow using a constant value as-is in a JQ expression.
    
-   `variable`: allow accessing the Exchange variable in a JQ expression.
    
-   `body`: the message body as a textual value.
    

For example, to set the property foo with the value from the Message header \`MyHeader':

**Java**

```java
from("direct:start")
    .transform()
        .jq(".foo = header(\"MyHeader\")")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <transform>
    <jq>.foo = header("MyHeader")</jq>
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
              jq:
                expression: '.foo = header("MyHeader")'
        - to:
            uri: mock:result
```

Or from the exchange property:

**Java**

```java
from("direct:start")
    .transform()
        .jq(".foo = property(\"MyProperty\")")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <transform>
    <jq>.foo = property("MyProperty")</jq>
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
              jq:
                expression: '.foo = property("MyProperty")'
        - to:
            uri: mock:result
```

And using a constant value

**Java**

```java
from("direct:start")
    .transform()
        .jq(".foo = constant(\"Hello World\")")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <transform>
    <jq>.foo = constant("Hello World")</jq>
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
              jq:
                expression: '.foo = constant("Hello World")'
        - to:
            uri: mock:result
```

Or using an exchange variable:

**Java**

```java
from("direct:start")
    .transform()
        .jq(".foo = variable(\"MyVar\")")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <transform>
    <jq>.foo = variable("MyVar")</jq>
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
              jq:
                expression: '.foo = variable("MyVar")'
        - to:
            uri: mock:result
```

The `header`, `property` and `variable` functions return a `Map`, a `List`, and a JSON object or array as JSON, so you can use them to build a message or read from them. All other values, such as numbers, are returned as text (use `tonumber` to calculate with them), and so is JSON that is stored as text (use `fromjson` to parse it).

For example, when the `student` variable holds a `Map` with the name and the city of a student:

```text
{ name: variable("student").name, student: variable("student") }
```

The functions also support returning a default value in case the key does not exist, as shown in the following:

**Java**

```java
from("direct:start")
    .transform()
        .jq(".foo = header(\"MyHeader\"; \"MyDefaultValue\")")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <transform>
    <jq>.foo = header("MyHeader"; "MyDefaultValue")</jq>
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
              jq:
                expression: '.foo = header("MyHeader"; "MyDefaultValue")'
        - to:
            uri: mock:result
```

### IN and INDEX

The jq builtins `IN` and `INDEX` are not in jackson-jq, the jq engine of camel-jq, so camel-jq adds them as jq 1.7 defines them:

-   `IN(s)`: whether the input is one of the values of `s`, such as `.country | IN("DK", "SE", "NO")`.
    
-   `IN(source; s)`: whether any value of `source` is one of the values of `s`.
    
-   `INDEX(idx_expr)` and `INDEX(stream; idx_expr)`: an object of the values keyed by `idx_expr`, such as `INDEX(.id)` on an array of orders.
    

For example, to filter the orders from four countries:

```java
from("direct:orders")
    .filter().jq(".country | IN(\"DK\", \"SE\", \"NO\", \"DE\")")
        .to("direct:nordic");
```

### Transforming a JSon message

For basic JSon transformation where you have a fixed structure, you can represent with a combination of using Camel simple and JQ language as:

```
{
  "company": "${jq(.customer.name)}",
  "location": "${jq(.customer.address.country)}",
  "gold": ${jq(.customer.orders[] | length > 5)}
}
```

Here we use the simple language to define the structure and use JQ as inlined functions via the `${jq(exp)}` syntax.

This makes it possible to use simple as a template language to define a basic structure and then JQ to grab the data from an incoming JSon message. The output of the transformation is also JSon, but with simple you could also make it XML or plain text based:

```xml
<customer gold="${jq(.customer.orders[] | length > 5)}">
    <company>${jq(.customer.name)}</company>
    <location>${jq(.customer.address.country)}</location>
</customer>
```

## Examples

For example, you can use JQ in a [Predicate](../../../manual/predicate.md) with the [Content-Based Router](../eips/choice-eip.md) EIP.

**Java**

```java
from("queue:books.new")
  .choice()
    .when().jq(".store.book.price < 10")
      .to("jms:queue:book.cheap")
    .when().jq(".store.book.price < 30")
      .to("jms:queue:book.average")
    .otherwise()
      .to("jms:queue:book.expensive");
```

**XML**

```xml
<route>
  <from uri="queue:books.new"/>
  <choice>
    <when>
      <jq>.store.book.price &lt; 10</jq>
      <to uri="jms:queue:book.cheap"/>
    </when>
    <when>
      <jq>.store.book.price &lt; 30</jq>
      <to uri="jms:queue:book.average"/>
    </when>
    <otherwise>
      <to uri="jms:queue:book.expensive"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: queue:books.new
      steps:
        - choice:
            when:
              - expression:
                  jq:
                    expression: ".store.book.price < 10"
                steps:
                  - to:
                      uri: jms:queue:book.cheap
              - expression:
                  jq:
                    expression: ".store.book.price < 30"
                steps:
                  - to:
                      uri: jms:queue:book.average
            otherwise:
              steps:
                - to:
                    uri: jms:queue:book.expensive
```