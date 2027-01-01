# Constant

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Constant Expression Language is really just a way to use a constant value or object.

> **Note**
> This is a fixed constant value (or object) that is only set once during starting up the route, do not use this if you want dynamic values during routing.

-   **Category**: Core
-   **Use it as**: Expression or predicate: `constant`
-   **Status**: Stable, since Camel 1.5
-   **Runtimes**: All: Camel Main, Spring Boot, Quarkus

The language is part of `camel-core`: there is nothing to add to your project.

Jump to: [Options](#_language_options) (3) | [Message Body](#_generated_body)

The text is used as written: a [Simple](simple-language.md) function in it, such as `${header.foo}`, is not evaluated. Camel logs a WARN for such a constant when it creates the route, and the WARN says to use `simple`. A constant in an `onException`, `onCompletion` or `intercept` that applies to several routes is logged once for each of these routes.

There is no WARN for the endpoint uris of [Enrich](../eips/enrich-eip.md), [Poll Enrich](../eips/pollEnrich-eip.md), [Recipient List](../eips/recipientList-eip.md), [Routing Slip](../eips/routingSlip-eip.md) and [Dynamic Router](../eips/dynamicRouter-eip.md), as the component may evaluate the function. There is also none for a header, property or variable with `template` in its name, such as `CamelVelocityTemplate`, as the text belongs to the template engine.

If another constant is meant to have the function, ignore the WARN, or turn it off by setting the level of the logger `org.apache.camel.reifier.AbstractReifier` to `ERROR`.

## Constant Options

The Constant language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

## Message Body

The message body at each side of the Constant language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression result** | `text` (`java.lang.String`) | The text as it is written; resource:classpath:name loads the text of the resource.
With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Example

The `setHeader` EIP can utilize a constant expression like:

**Java**

```java
from("seda:a")
  .setHeader("theHeader", constant("the value"))
  .to("mock:b");
```

**XML**

```xml
<route>
  <from uri="seda:a"/>
  <setHeader name="theHeader">
    <constant>the value</constant>
  </setHeader>
  <to uri="mock:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - setHeader:
            name: theHeader
            expression:
              constant:
                expression: the value
        - to:
            uri: mock:b
```

In this case, the message coming from the seda:a endpoint will have the header with key `theHeader` set its value as `the value` (string type).

### Specifying type of value

The option `resultType` can be used to specify the type of the value, when the value is given as a `String` value, which happens when using XML or YAML DSL:

For example to set a header with `int` type you can do:

**Java**

```java
from("seda:a")
    .setHeader("zipCode", constant(90210))
    .to("mock:b");
```

**XML**

```xml
<route>
  <from uri="seda:a"/>
  <setHeader name="zipCode">
    <constant resultType="int">90210</constant>
  </setHeader>
  <to uri="mock:b"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - setHeader:
            name: zipCode
            expression:
              constant:
                resultType: int
                expression: "90210"
        - to:
            uri: mock:b
```

## Loading constant from external resource

You can externalize the constant and have Camel load it from a resource such as `"classpath:"`, `"file:"`, or `"http:"`.  
This is done using the following syntax: `"resource:scheme:location"`, eg to set the message body to the content of a file, such as a JSON document a rest service returns, you can do:

**Java**

```java
from("direct:stock")
    .setBody(constant("resource:file:stock.json"))
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:stock"/>
  <setBody>
    <constant>resource:file:stock.json</constant>
  </setBody>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - setBody:
            expression:
              constant:
                expression: resource:file:stock.json
        - to:
            uri: mock:result
```

Use `resource:classpath:` for a file on the classpath, such as `resource:classpath:constant.txt`.