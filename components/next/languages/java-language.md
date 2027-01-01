# Java

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Java language (uses jOOR library to compile Java code) allows using Java code in your Camel expression, with some limitations.

The jOOR library integrates with the Java compiler and performs runtime compilation of Java code.

-   **Category**: Java, Script
-   **Use it as**: Expression or predicate: `java`
-   **Status**: Stable, since Camel 4.3
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/joor.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/joor.md) (JVM and native)
-   **Configure it**: `camel.language.java.*` in `application.properties`, see [the options](#_language_configuration)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-joor</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-joor-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-joor</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-joor` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (5) | [Language Configuration](#_language_configuration) (3) | [Message Body](#_generated_body)

## Java Options

The Java language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **preCompile** (advanced) | `true` | `Boolean` | Whether the expression should be pre compiled once during initialization phase. If this is turned off, then the expression is reloaded and compiled on each evaluation. |
| **singleQuotes** (advanced) | `true` | `Boolean` | Whether single quotes can be used as replacement for double quotes. This is convenient when you need to work with strings inside strings. |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

### Configuring the language

The Java language itself has the following options, which apply to all its expressions. You set them in a configuration file such as `application.properties`, with the option name after the `camel.language.java.` prefix.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **configResource** (advanced) | `classpath:camel-joor.properties?optional=true` | `String` | The resource with the configuration of the Java language, such as its imports and aliases. Can also be ref:name of a String bean with the configuration. |
| **preCompile** (advanced) | `true` | `Boolean` | Whether the expression should be pre compiled once during initialization phase. If this is turned off, then the expression is reloaded and compiled on each evaluation. |
| **singleQuotes** (advanced) | `true` | `Boolean` | Whether single quotes can be used as replacement for double quotes. This is convenient when you need to work with strings inside strings. |

## Message Body

The message body at each side of the Java language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `any` | The body as it is, in the variable body of type Object: bodyAs(type) converts it. |
| **Expression result** | `unknown` | What the script returns.
With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

### Variables

The Java language allows the following variables to be used in the script:

  
| Variable | Java Type | Description |
| --- | --- | --- |
| `context` | `Context` | The CamelContext |
| `exchange` | `Exchange` | The Camel Exchange |
| `message` | `Message` | The Camel message |
| `body` | `Object` | The message body |
| `optionalBody` | `Optional` | The body wrapped in `java.util.Optional`. |

### Functions

The Java language allows the following functions to be used in the script:

 
| Function | Description |
| --- | --- |
| bodyAs(type) | To convert the body to the given type. |
| headerAs(name, type) | To convert the header with the name to the given type. |
| headerAs(name, defaultValue, type) | To convert the header with the name to the given type. If no header exists, then use the given default value. |
| exchangePropertyAs(name, type) | To convert the exchange property with the name to the given type. |
| exchangePropertyAs(name, defaultValue, type) | To convert the exchange property with the name to the given type. If no exchange property exists, then use the given default value. |
| optionalBodyAs(type) | To convert the body to the given type, returned wrapped in `java.util.Optional`. |
| optionalHeaderAs(name, type) | To convert the header with the name to the given type, returned wrapped in `java.util.Optional`. |
| optionalExchangePropertyAs(name, type) | To convert the exchange property with the name to the given type, returned wrapped in `java.util.Optional`. |

These functions are convenient for getting the message body, header or exchange properties as a specific Java type.

Here we want to get the message body as a `com.foo.MyUser` type we can do as follows:

_Java-only: Java language expression using bodyAs function_

```java
var user = bodyAs(com.foo.MyUser.class);
```

You can omit _.class_ to make the function a little smaller:

_Java-only: Java language expression with simplified bodyAs syntax_

```java
var user = bodyAs(com.foo.MyUser);
```

The type must be a fully qualified class type, but that can be inconvenient to type all the time. In such a situation, you can configure an import in the `camel-joor.properties` file as shown below:

```properties
import com.foo.MyUser;
```

And then the function can be shortened:

_Java-only: Java language expression with imported type_

```java
var user = bodyAs(MyUser);
```

### Dependency Injection

The Camel Java language allows dependency injection by referring to beans by their id from the Camel registry. For optimization purposes, then the beans are injected once in the constructor and the scopes are _singleton_. This requires the injected beans to be _thread safe_ as they will be reused for all processing.

In the Java code you declare the injected beans using the syntax `#bean:beanId`.

For example, suppose we have the following bean

_Java-only: bean class used for dependency injection_

```java
public class MyEchoBean {

    public String echo(String str) {
        return str + str;
    }

    public String greet() {
        return "Hello ";
    }
}
```

And this bean is registered with the name `myEcho` in the Camel registry.

The Java code can then inject this bean directly in the script where the bean is in use:

**Java**

```java
from("direct:start")
    .transform().java("'Hello ' + #bean:myEcho.echo(bodyAs(String))")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <transform>
    <java>'Hello ' + #bean:myEcho.echo(bodyAs(String))</java>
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
              java:
                expression: '''Hello '' + #bean:myEcho.echo(bodyAs(String))'
        - to:
            uri: mock:result
```

Now this code may seem a bit magic, but what happens is that the `myEcho` bean is injected via a constructor, and then called directly in the script, so it is as fast as possible.

Under the hood, Camel Java generates the following source code compiled once:

_Java-only: generated source code showing dependency injection internals_

```java
public class JoorScript1 implements org.apache.camel.language.joor.JoorMethod {

    private MyEchoBean myEcho;

    public JoorScript1(CamelContext context) throws Exception {
        myEcho = context.getRegistry().lookupByNameAndType("myEcho", MyEchoBean.class);
    }

    @Override
    public Object evaluate(CamelContext context, Exchange exchange, Message message, Object body, Optional optionalBody) throws Exception {
        return "Hello " + myEcho.echo(bodyAs(exchange, String.class));
    }
}
```

You can also store a reference to the bean in a variable which would more resemble how you would code in Java

**Java**

```java
from("direct:start")
    .transform().java("var bean = #bean:myEcho; return 'Hello ' + bean.echo(bodyAs(String))")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <transform>
    <java>var bean = #bean:myEcho; return 'Hello ' + bean.echo(bodyAs(String))</java>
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
              java:
                expression: 'var bean = #bean:myEcho; return ''Hello '' + bean.echo(bodyAs(String))'
        - to:
            uri: mock:result
```

Notice how we declare the bean as if it is a local variable via `var bean = #bean:myEcho`. When doing this we must use a different name as `myEcho` is the variable used by the dependency injection. Therefore, we use _bean_ as name in the script.

### Auto imports

The Java language will automatically import from:

_Java-only: default auto-imported packages_

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.stream.*;
import org.apache.camel.*;
import org.apache.camel.util.*;
```

### Configuration file

You can configure the jOOR language in the `camel-joor.properties` file which by default is loaded from the root classpath. You can specify a different location with the `configResource` option on the Java language.

For example, you can add additional imports in the `camel-joor.properties` file by adding:

_Java-only: custom imports in camel-joor.properties_

```java
import com.foo.MyUser;
import com.bar.*;
import static com.foo.MyHelper.*;
```

You can also add aliases (`key=value`) where an alias will be used as a shorthand replacement in the code.

```properties
echo()=bodyAs(String) + bodyAs(String)
```

Which allows using `echo()` in the jOOR language script such as:

**Java**

```java
from("direct:hello")
    .transform().java("'Hello ' + echo()")
    .log("You said ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:hello"/>
  <transform>
    <java>'Hello ' + echo()</java>
  </transform>
  <log message="You said ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:hello
      steps:
        - transform:
            expression:
              java:
                expression: '''Hello '' + echo()'
        - log:
            message: 'You said ${body}'
```

The `echo()` alias will be replaced with its value resulting in a script as:

_Java-only: expanded alias result in Java DSL_

```java
.transform(java("'Hello ' + bodyAs(String) + bodyAs(String)"))
```

You can configure a custom configuration location for the `camel-joor.properties` file or reference to a bean in the registry:

_Java-only: programmatic language configuration_

```java
JavaLanguage joor = (JavaLanguage) context.resolveLanguage("java");
java.setConfigResource("ref:MyJoorConfig");
```

And then register a bean in the registry with id `MyJoorConfig` that is a String value with the content.

_Java-only: programmatic registry bean configuration_

```java
String config = "....";
camelContext.getRegistry().put("MyJoorConfig", config);
```

## Example

For example, to transform the message using jOOR language to the upper case

**Java**

```java
from("seda:orders")
  .transform().java("message.getBody(String.class).toUpperCase()")
  .to("seda:upper");
```

**XML**

```xml
<route>
  <from uri="seda:orders"/>
  <transform>
    <java>message.getBody(String.class).toUpperCase()</java>
  </transform>
  <to uri="seda:upper"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:orders
      steps:
        - transform:
            expression:
              java:
                expression: "message.getBody(String.class).toUpperCase()"
        - to:
            uri: seda:upper
```

### Multi statements

It is possible to include multiple statements. The code below shows an example where the `user` header is retrieved in a first statement. And then, in a second statement we return a value whether the user is `null` or not.

In Java DSL the strings inside the script must be escaped (`\"`), so it is easier to write them in single quotes, which the Java language turns into double quotes (`singleQuotes`, on by default). In XML and YAML DSL single quotes work the same:

**Java**

```java
from("seda:orders")
    .transform().java("var user = message.getHeader('user'); return user != null ? 'User: ' + user : 'No user exists';")
    .to("seda:user");
```

**XML**

```xml
<route>
  <from uri="seda:orders"/>
  <transform>
    <java>var user = message.getHeader('user'); return user != null ? 'User: ' + user : 'No user exists';</java>
  </transform>
  <to uri="seda:user"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:orders
      steps:
        - transform:
            expression:
              java:
                expression: 'var user = message.getHeader(''user''); return user != null ? ''User: '' + user : ''No user exists'';'
        - to:
            uri: seda:user
```

### Hot re-load

You can turn off pre-compilation for the Java language and then Camel will recompile an external script resource for each message (an inline script is still only compiled once, on first use, as its text cannot change). You can externalize the code into a resource file, which will be reloaded on each message as shown:

**Java**

```java
from("jms:incoming")
    .transform(expression().java("resource:file:src/main/resources/orders.java").preCompile(false).end())
    .to("jms:orders");
```

**XML**

```xml
<route>
  <from uri="jms:incoming"/>
  <transform>
    <java preCompile="false">resource:file:src/main/resources/orders.java</java>
  </transform>
  <to uri="jms:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:incoming
      steps:
        - transform:
            expression:
              java:
                expression: resource:file:src/main/resources/orders.java
                preCompile: false
        - to:
            uri: jms:orders
```

Here the Java code is externalized into the file `src/main/resources/orders.java` which allows you to edit this source file while running the Camel application and try the changes with hot-reloading. Pre-compilation can also be turned off for every script on the language, with `setPreCompile(false)` on the `JavaLanguage` (`context.resolveLanguage("java")`).

### Lambda-based AggregationStrategy

The Java language has special support for defining an `org.apache.camel.AggregationStrategy` as a lambda expression. This is useful when using EIP patterns that use aggregation such as the Aggregator, Splitter, Recipient List, Enrich, and others.

To use this, then the Java language script must be in the following syntax:

```
(e1, e2) -> { }
```

Where `e1` and `e2` are the _old_ Exchange and _new_ Exchange from the `aggregate` method in the `AggregationStrategy`. The returned value is used as the aggregated message body, or use `null` to skip this.

The lambda syntax is representing a Java util `BiFunction<Exchange, Exchange, Object>` type.

For example, to aggregate message bodies together, we can do this as shown:

_Java-only: lambda-based aggregation strategy expression_

```java
(e1, e2) -> {
  String b1 = e1.getMessage().getBody(String.class);
  String b2 = e2.getMessage().getBody(String.class);
  return b1 + ',' + b2;
}
```

### Limitations

The Java Camel language is only supported as a block of Java code that gets compiled into a Java class with a single method. The code that you can write is therefore limited to a number of Java statements.

The supported runtime is intended for Java standalone, Spring Boot, Camel Quarkus and other microservices runtimes. It is not supported on any kind of Java Application Server runtime.