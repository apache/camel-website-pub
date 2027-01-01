# JavaScript

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel allows [JavaScript](https://www.graalvm.org/javascript/) to be used as an [Expression](../../../manual/expression.md) or [Predicate](../../../manual/predicate.md) in Camel routes.

For example, you can use JavaScript in a [Predicate](../../../manual/predicate.md) with the [Content-Based Router](../eips/choice-eip.md) EIP.

-   **Category**: JavaScript, Script
-   **Use it as**: Expression or predicate: `js`
-   **Status**: Stable, since Camel 3.20
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/javascript.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/javascript.md) (JVM only)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-javascript</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-javascript-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-javascript</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-javascript` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (3) | [Message Body](#_generated_body)

## JavaScript Options

The JavaScript language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

## Message Body

The message body at each side of the JavaScript language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `any` | The body as it is, in the variable body: a String is a JavaScript string, and other Java objects keep their methods. |
| **Expression result** | `unknown` | What the script returns: an object as a Map, an array or a typed array as a List, a Set as a Set, an ArrayBuffer as bytes and a Date as an Instant. A function fails.
With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Variables

  
| Variable | Type | Description |
| --- | --- | --- |
| exchange | Exchange | the Exchange |
| camelContext | CamelContext | the CamelContext |
| exchangeId | String | the exchange id |
| message | Message | the message |
| request | Message | the message (same as `message`) |
| body | Object | the message body |
| header | Map | the message headers (same as `headers`) |
| headers | Map | the message headers |
| exchangeProperty | Map | the exchange properties (same as `exchangeProperties`) |
| exchangeProperties | Map | the exchange properties |
| variable | Map | the exchange variables (same as `variables`) |
| variables | Map | the exchange variables |
| exception | Exception | the exception if the exchange failed (or the caught exception in an error handler), otherwise `null` |
| context | CamelContext | **Deprecated** use `camelContext` |
| properties | Map | **Deprecated** use `exchangeProperties` |

The variables have the same names as in the [Groovy](groovy-language.md) language, except `in`, which is a reserved word in JavaScript (use `message` or `request`), and the deprecated `out` and `response`. The deprecated `context` and `properties` still work.

The `variable` and `variables` bindings are the exchange-scoped variables (for example set with the [Set Variable](../eips/setVariable-eip.md) EIP). Global and route variables, such as `global:foo`, are not in this map; use `exchange.getVariable('global:foo')` for those.

## Examples

A JavaScript predicate in a [Content-Based Router](../eips/choice-eip.md):

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - choice:
            when:
              - expression:
                  js:
                    expression: "headers.get('priority') == 'high'"
                steps:
                  - to:
                      uri: direct:fast
            otherwise:
              steps:
                - to:
                    uri: direct:normal
```

A JavaScript expression that sets the message body from the body and a header:

```yaml
- route:
    from:
      uri: direct:greet
      steps:
        - setBody:
            expression:
              js:
                expression: "'Hello ' + body + ', your priority is ' + headers.get('priority')"
        - to:
            uri: log:greeting
```