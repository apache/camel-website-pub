# Groovy

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel has support for using [Groovy](http://www.groovy-lang.org/).

For example, you can use Groovy in a [Predicate](../../../manual/predicate.md) with the [Message Filter](../eips/filter-eip.md) EIP.

_Java-only: creating a Groovy expression_

```java
groovy("someGroovyExpression")
```

-   **Category**: Script
-   **Use it as**: Expression or predicate: `groovy`
-   **Status**: Stable, since Camel 1.3
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/groovy.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/groovy.md) (JVM and native)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-groovy</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-groovy-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-groovy</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-groovy` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (3) | [Message Body](#_generated_body)

## Groovy Options

The Groovy language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

## Message Body

The message body at each side of the Groovy language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `any` | The body as it is, in the variable body. |
| **Expression result** | `unknown` | What the script returns.
With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

### Groovy Context

Camel will provide exchange information in the Groovy context (just a `Map`). The `Exchange` is transferred as:

 
| key | value |
| --- | --- |
| `body` | The message body. |
| `header` | The headers of the message. |
| `headers` | The headers of the message. |
| `variable` | The exchange variables |
| `variables` | The exchange variables |
| `exchangeProperty` | The exchange properties. |
| `exchangeProperties` | The exchange properties. |
| `exchange` | The `Exchange` itself. |
| `camelContext` | The Camel Context. |
| `exception` | If the exchange failed then this is the caused exception. |
| `message` | The message (`exchange.getMessage()`). |
| `request` | The message (the older name of `message`). |
| `response` | **Deprecated** The Out message (only for InOut message exchange pattern). |
| `attachments` | A `Map<String,jakarta.activation.DataHandler>` containing file attachments such as from HTTP file uploads, or emails containing files. |
| `log` | Can be used for logging purposes such as `log.info('Using body: {}', body)`. |
> **Note**
> `exchangeProperty` holds all the exchange properties, also those Camel sets itself, such as `CamelSplitIndex` or the `CamelSlipEndpoint` of a Dynamic Router: `exchangeProperty.CamelSlipEndpoint`. The `Map` of `exchange.properties` (`exchange.getProperties()`) holds only the properties that the routes set, so a Camel property is `null` there; `exchange.getProperty('CamelSlipEndpoint')` reads it as well.

### How to get the result from multiple statements script

As the Groovy script engine evaluate method just return a `Null` if it runs a multiple statements script. Camel now looks up the value of script result by using the key of `result` from the value set. If you have multiple statements scripts, you need to make sure you set the value of result variable as the script return value.

```groovy
bar = "baz"
// some other statements ...
// camel take the result value as the script evaluation result
result = body * 2 + 1
```

### Text with placeholders (GString)

In Groovy, a double-quoted string with placeholders, such as `"Hello ${body}"` or `"Hello $name"`, is a GString, not a `java.lang.String`. When a script returns a GString, Camel gives it as a `String`. So the body, header or variable is text: it is equal to a `String`, and components such as JMS send it as text.

### Parsing JSON in a script

`new groovy.json.JsonSlurper().parseText(body)` parses a JSON message body into a `Map` or a `List`. In Groovy, `parseText` takes only text, but many message bodies are bytes or a stream: a JMS consumer gets a `byte[]` for a `BytesMessage`, a Kafka record read with the `ByteArrayDeserializer` is a `byte[]`, and an HTTP request body can be a stream. Camel adds `parseText` for a `byte[]` and for an `InputStream`, so the same script works on all of them:

**Java**

```java
from("jms:queue:orders")
    .setHeader("orderId", groovy("new groovy.json.JsonSlurper().parseText(body).orderId"))
    .to("jms:queue:accepted");
```

**XML**

```xml
<route>
    <from uri="jms:queue:orders"/>
    <setHeader name="orderId">
        <groovy>new groovy.json.JsonSlurper().parseText(body).orderId</groovy>
    </setHeader>
    <to uri="jms:queue:accepted"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders
      steps:
        - setHeader:
            name: orderId
            expression:
              groovy:
                expression: "new groovy.json.JsonSlurper().parseText(body).orderId"
        - to:
            uri: jms:queue:accepted
```

To parse the body before the script instead, use `unmarshal` with a JSON data format.

### Customizing Groovy Shell

For very special use-cases you may need to use a custom `GroovyShell` instance in your Groovy expressions. To provide the custom `GroovyShell`, add an implementation of the `org.apache.camel.language.groovy.GroovyShellFactory` SPI interface to the Camel registry.

_Java-only: implementing a custom GroovyShellFactory_

```java
public class CustomGroovyShellFactory implements GroovyShellFactory {

  public GroovyShell createGroovyShell(Exchange exchange) {
    ImportCustomizer importCustomizer = new ImportCustomizer();
    importCustomizer.addStaticStars("com.example.Utils");
    CompilerConfiguration configuration = new CompilerConfiguration();
    configuration.addCompilationCustomizers(importCustomizer);
    return new GroovyShell(configuration);
  }

}
```

Camel will then use your custom GroovyShell instance (containing your custom static imports), instead of the default one.

### Loading script from external resource

You can externalize the script and have Camel load it from a resource such as `"classpath:"`, `"file:"`, or `"http:"`. This is done using the following syntax: `"resource:scheme:location"`, e.g., to refer to a file on the classpath you can do:

_Java-only: loading a Groovy script from an external resource_

```java
.setHeader("myHeader").groovy("resource:classpath:mygroovy.groovy")
```

## Examples

In the example below, we use a groovy script as predicate in the message filter, to determine if any line items are over $100:

**Java**

```java
from("seda:foo")
    .filter(groovy("body.lineItems.any { i -> i.value > 100 }"))
        .to("seda:bar");
```

**XML**

```xml
<route>
    <from uri="seda:foo"/>
    <filter>
        <groovy>body.lineItems.any { i -> i.value &gt; 100 }</groovy>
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
              groovy:
                expression: "body.lineItems.any { i -> i.value > 100 }"
            steps:
              - to:
                  uri: seda:bar
```

## Pre compiling shared groovy scripts

**Preview** support level.

In **Camel 4.14** we have added support for loading groovy source files and pre-compile on startup. This allows to have a common set of groovy classes and functions which can be used by Camel and Java.

By default, scripts can be placed in `src/main/resources/camel-groovy` folder, but can be fully configured via ANT path style such as:

```properties
camel.main.groovyScriptPattern = myscript/*.groovy
```

Then in the `src/main/resources/camel-groovy` folder you can have groovy source files that Camel will pre-compile on startup, and make global available via a special `GroovyScriptClassLoader`.

Because this class-loader is required to be in use for being able to load the groovy pre-compiled classes, then this feature will only work via Camel which has control of classloading when used with Camel features that would support this such as in the route DSL and elsewhere.

However, there may be some features in Camel where this may not work (yet).

A compiled class with class-level annotations is handed to the ``org.apache.camel.spi.CompilePostProcessor`s with a new instance, as the Java DSL does for `.java`` sources. The processors in the Registry are used when there are any (Camel CLI registers processors that also handle the Spring and Quarkus annotations); otherwise the built-in processors for the Camel annotations are used. So in every runtime a `@BindToRegistry` class is bound in the Registry, a `@Converter` class is registered as type converters, and an `EventNotifier` class is added, and a Groovy source can provide a bean such as a custom [simple function](simple-advanced.md). Plain classes without annotations are not instantiated.

> **Important**
> This feature is only intended to include smaller groovy sources as small functions, DTOs that makes it easier to use together with Camel for low-code integrations. It is not intended to support Groovy as a general purpose programming language for Camel. For this kind then you can use groovy and Java together and follow best practices for this, such as using the joint-compilation via Maven / Gradle plugins during build.