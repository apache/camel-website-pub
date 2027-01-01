# Simple

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Simple Expression Language was a really simple language when it was created, but has since grown more powerful. It is primarily intended for being a very small and Camel specific scripting language used anywhere in Camel such as with [EIPs](../../4.22.x/eips/enterprise-integration-patterns.md) and [Route](../../../manual/routes.md).

The simple language is designed with intent to cover almost all the common use cases when little need for scripting in your Camel routes.

However, for much more complex use cases, then a more powerful language is recommended such as: [Groovy](groovy-language.md).

The simple language uses `${body}` placeholders for dynamic expressions and functions.

> **Tip**
> **Alternative syntax**
>
> You can also use the alternative syntax which uses `$simple{ }` as placeholders. This can be used in situations to avoid clashes when using, for example, Spring property placeholder together with Camel.

-   **Category**: Core, Java
-   **Use it as**: Expression or predicate: `simple`
-   **Status**: Stable, since Camel 1.1
-   **Runtimes**: All: Camel Main, Spring Boot, Quarkus

The language is part of `camel-core`: there is nothing to add to your project.

Jump to: [Options](#_language_options) (6) | [Message Body](#_generated_body)

## A quick Simple Language example

You often use Simple together with [EIPs](../../4.22.x/eips/enterprise-integration-patterns.md) such as [Content-Based Router](../eips/choice-eip.md) EIP.

In the example below we want to route the message depending on whether a message header with key `foo` is equal to different values:

**Java**

```java
from("direct:a")
    .choice()
        .when(simple("${header.foo} == 'bar'"))
            .to("direct:b")
        .when(simple("${header.foo} == 'cheese'"))
            .to("direct:c")
        .otherwise()
            .to("direct:d");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <choice>
        <when>
            <simple>${header.foo} == 'bar'</simple>
            <to uri="direct:b"/>
        </when>
        <when>
            <simple>${header.foo} == 'cheese'</simple>
            <to uri="direct:c"/>
        </when>
        <otherwise>
            <to uri="direct:d"/>
        </otherwise>
    </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.foo} == 'bar'"
                steps:
                  - to:
                      uri: direct:b
              - expression:
                  simple:
                    expression: "${header.foo} == 'cheese'"
                steps:
                  - to:
                      uri: direct:c
            otherwise:
              steps:
                - to:
                    uri: direct:d
```

## Using Simple from Java code

You can also evaluate Simple in Java code, such as a processor or a test. Get the language from the `CamelContext`, then create an expression or a predicate and evaluate it on an exchange:

```java
Language simple = context.resolveLanguage("simple");

String greeting = simple.createExpression("Hello ${body}").evaluate(exchange, String.class);
boolean isBar = simple.createPredicate("${header.foo} == 'bar'").matches(exchange);
```

## Simple Language options

The Simple language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **trimResult** (common) | `false` | `Boolean` | Whether to trim the returned values when this language is in use. |
| **pretty** (common) | `false` | `Boolean` | To pretty format the output (only JSon or XML supported). |
| **nested** (security) | `false` | `Boolean` | If the result is a nested simple expression should this expression be evaluated as well. |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

## Message Body

The message body at each side of the Simple language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `any` | 
 |
| **Expression result** | `unknown` | A text with functions gives text. A single function, such as ${body} or ${header.foo}, gives its value as it is.

With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Detailed Reference

For detailed documentation on each topic, see the following sub-pages:

-   [Built-in Functions](simple-functions.md) — All function categories (Core, Array/List, Boolean, Date/Time, Math, String, XML/JSON, and more)
    
-   [Built-in Operators](simple-operators.md) — Comparison, numeric, ternary, elvis, chain, and boolean operators
    
-   [OGNL Expressions](simple-ognl.md) — OGNL dot-notation for invoking methods on POJOs
    
-   [Advanced Features](simple-advanced.md) — Init blocks, EIP examples, custom functions, and JavaScript validator