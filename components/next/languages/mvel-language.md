# MVEL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports [MVEL](http://mvel.documentnode.com/) to do message transformations using MVEL templates.

MVEL is powerful for templates, but can also be used for [Expression](../../../manual/expression.md) or [Predicate](../../../manual/predicate.md)

For example, you can use MVEL in a [Predicate](../../../manual/predicate.md) with the [Content-Based Router](../eips/choice-eip.md) EIP.

You can use MVEL dot notation to invoke operations. If you for instance have a body that contains a POJO that has a `getFamilyName` method then you can construct the syntax as follows:

```text
request.body.familyName
```

Or use similar syntax as in Java:

_Java-only: MVEL expression using Java method call syntax_

```java
getRequest().getBody().getFamilyName()
```

-   **Category**: Java
-   **Use it as**: Expression or predicate: `mvel`
-   **Status**: Stable, since Camel 2.0
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/mvel.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/mvel.md) (JVM only)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-mvel</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-mvel-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-mvel</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-mvel` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (3) | [Message Body](#_generated_body)

## MVEL Options

The MVEL language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

## Message Body

The message body at each side of the MVEL language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `any` | The body as it is, in request.body or message.body: there is no variable body. |
| **Expression result** | `unknown` | What the expression returns.
With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Variables

The following Camel related variables are made available:

  
| Variable | Type | Description |
| --- | --- | --- |
| **this** | Exchange | the Exchange is the root object |
| context | CamelContext | the CamelContext |
| exchange | Exchange | the Exchange |
| exchangeId | String | the exchange id |
| exception | Throwable | the Exchange exception (if any) |
| request | Message | the message |
| message | Message | the message |
| headers | Map | the message headers |
| getHeader(name) | Object | the message header by the given name |
| getHeader(name, type) | Type | the message header by the given name as the given type |
| properties | Map | the exchange properties |
| getProperty(name) | Object | the exchange property by the given name |
| getProperty(name, type) | Type | the exchange property by the given name as the given type |
| variables | Map | the exchange variables |
| getVariable(name) | Object | the exchange variable by the given name |
| getVariable(name, type) | Type | the exchange variable by the given name as the given type |

`getHeader`, `getProperty` and `getVariable` are methods on the root object, so they are called by their full name, as in `getHeader('foo')` or `getVariable('foo')`. The maps can be read as `headers.foo` or `variables['foo']`. `getVariable` also resolves global and route variables, such as `getVariable('global:foo')`, which are not in the `variables` map.

## Example

For example, you could use MVEL inside a [Message Filter](../eips/filter-eip.md)

**Java**

```java
from("seda:foo")
  .filter().mvel("headers.foo == 'bar'")
    .to("seda:bar");
```

**XML**

```xml
<route>
  <from uri="seda:foo"/>
  <filter>
    <mvel>headers.foo == 'bar'</mvel>
    <to uri="seda:bar"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:foo
      steps:
        - filter:
            expression:
              mvel:
                expression: headers.foo == 'bar'
            steps:
              - to:
                  uri: seda:bar
```

## Loading script from external resource

You can externalize the script and have Apache Camel load it from a resource such as `"classpath:"`, `"file:"`, or `"http:"`. This is done using the following syntax: `"resource:scheme:location"`, e.g., to refer to a file on the classpath you can do:

_Java-only: loading a MVEL script from the classpath_

```java
.setHeader("myHeader").mvel("resource:classpath:script.mvel")
```