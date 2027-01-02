# Jactl

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel has support for using [Jactl](https://jactl.io).

Jactl is a scripting language with syntax borrowed from Groovy with a little Perl mixed in.

It compiles to bytecode for fast execution speed while providing a secure, locked down, sandbox environment out-of-the-box.

If you need Jactl scripts to have access to Java classes you can configure which classes are permitted, to provide fine-grained control over what the scripts are allowed to do. If no security is required, users can open it up so that Jactl scripts have access to all classes.

-   **Category**: Script
-   **Use it as**: Expression or predicate: `jactl`
-   **Status**: Stable, since Camel 4.22
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/jactl.md)

Add the language to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jactl</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jactl-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-jactl` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (3) | [Message Body](#_generated_body)

## Jactl Options

The Jactl language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

## Message Body

The message body at each side of the Jactl language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `any` | The body as it is, in the variable body. Without host access a script uses text, a number, bytes, a Map or a List, not the methods of other objects: JSON text is not parsed. |
| **Expression result** | `unknown` | What the script returns.
With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Usage

**Java**

```java
import static org.apache.camel.language.jactl.JactlLanguage.jactl;

public class MyRouteBuilder extends RouteBuilder {
    @Override
    public void configure() {
        from("direct:orders")
            .filter(jactl("body.amount > 100 && body.status == 'NEW'"))
            .to("direct:big-orders");
    }
}
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <filter>
    <jactl>body.amount &gt; 100 &amp;&amp; body.status == 'NEW'</jactl>
    <to uri="direct:big-orders"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - filter:
            expression:
              jactl:
                expression: 'body.amount > 100 && body.status == ''NEW'''
            steps:
              - to:
                  uri: direct:big-orders
```

Or via the Language SPI:

```java
Language jactl = camelContext.resolveLanguage("jactl");
Predicate p    = jactl.createPredicate("body.age > 20");
Expression e   = jactl.createExpression("'Hello ' + body.name");
```

### Results

To return a result from a multi-line script, you can use `return` or, if there is no `return` statement, the result of the last expression in the script will be returned:

```groovy
def cost = body.item.count * body.item.cost
cost > 10000   // return true if high cost
```

### Standard Variables

Scripts see these variables:

  
| Variable | Type | Description |
| --- | --- | --- |
| `` `body` `` | `Object` | The message body. |
| `` `header` / `headers` `` | `Map` | The headers of the message. |
| `` `variable` / `variables` `` | `Map` | The exchange variables. |

If `withAllowContextMapAll(true)` is configured, these variables are also available:

  
| Variable | Type | Description |
| --- | --- | --- |
| `` `request` `` | `Message` | The message. |
| `` `response` `` | `Message` | **Deprecated** The Out message (only for InOut message exchange pattern). |
| `` `exception` `` | `Exception` | If failure then this has the cause. |
| `` `exchange` `` | `Exchange` | The Exchange itself. |
| `` `exchangeProperty` / `exchangeProperties` `` | `Map` | The exchange properties. |
| `` `camelContext` `` | `CamelContext` | The Camel Context. |
> **Note**
> The types of the `request`, `response`, `exception`, `exchange`, and `camelContext` variables are not standard supported types in Jactl so if you need to invoke methods on these objects you should configure this using `createWithHostAccess()` or `createWithHostAccess(predicate)`.

## Security

The sandbox security model of Jactl, by default, prevents access to any class outside the Jactl provided types. If you want to allow Jactl scripts to invoke methods on objects of other types you need to use `createWithHostAccess()` or `createWithHostAccess(predicate)`.

### `createWithHostAccess()`

If the parameterless `createWithHostAccess()` is used, it completely opens up the sandbox and any method on any object can be invoked from a Jactl script.

> **Important**
> `createWithHostAccess()` should only be used in scenarios where you have complete trust in the scripts being invoked.

### `createWithHostAccess(Predicate<String> predicate)`

When a predicate is supplied to `createWithHostAccess(Predicate<String>)` it will be invoked with the full Java classname and should return true if the class is a permitted class.

Whenever there is a method invocation in a script, the predicate is invoked twice:

1.  The classname of the runtime type (e.g. "com.acme.ApplicationContext") of the object is passed to the predicate to see if we are allowed to invoke methods on it. The predicate should return true if it is an allowed class.
    
2.  The class where the method is declared is passed to the predicate to make sure that not only the object’s class is permitted but the class in which the method is implemented is also permitted (this could be the same class, or it could be a base class if the method is inherited).
    

## Binding the Jactl Language

To configure `withAllowContextMapAll(boolean)` or `createWithHostAccess()` you should bind the `jactl` language to the configured `JactlLanguage` instance before the first usage.

For example:

```java
Predicate<String> predicate = name -> name.startsWith("com.acme.");

JactlLanguage jactl = JactlLanguage.createWithHostAccess(predicate)
                                   .withAllowContextMapAll(true);
camelContext.getRegistry().bind("jactl", jactl);
```

For more control over configuration of the `Jactl` language, pass your own [JactlContext](https://jactl.io/docs/integration-guide/jactl-context) to the `JactlLanguage` constructor:

```java
Predicate<String> predicate = name -> name.startsWith("com.acme.");

JactlContext context = JactlContext.create()
                                   ... various setters ...
                                   .build();

JactlLanguage jactl = new JactlLanguage(context);
camelContext.getRegistry().bind("jactl", jactl);
```

## Script Cache

Compiled scripts are cached by script text in a cache that defaults to 1000 entries but whose size can be overridden with the `camel-jactl.maxCacheSize` system property. Note that all scripts create Java classes which are kept by the class loader owned by the `JactlContext` so don’t keep dynamically creating new scripts as you will eventually run out of memory.

## Similarities with Groovy

Jactl and Groovy have many similarities in terms of syntax and simple scripts written in one language can often be run without change in the other.

For example, here are some of the things that are the same:

-   `//` and `/* */` style comments.
    
-   Semicolons are optional unless there are multiple statements on the same line.
    
-   Closures: `{ x,y -> x + y}`, the implicit `it` variable, and trailing closure-call syntax `list.map{ it * 2 }`.
    
-   `def` for dynamic types
    
-   Numeric literals are `int` by default unless a suffix of `L` for `long` or `D` for double is used.
    
-   Numeric literals with decimal points default to `BigDecimal` values (called `Decimal` in Jactl).
    
-   Hex values are prefixed with `0x`.
    
-   Binary values are prefixed with `0b`.
    
-   Jactl has support for the standard `boolean`, `int`, `long`, `double`, `String`, `List`, and `Map` types.
    
-   Jactl also supports `byte` values but in Jactl `byte` values are unsigned.
    
-   List literals `[1,2,3]` and Map literals `[a:1, b:2]` are the same as in Groovy.
    
-   Double-quoted interpolation strings: `"Value is ${a * a + 2 * b + c}"`.
    
-   Triple quoted strings for multi-line strings.
    
-   `/.../` is another way to delimit interpolated strings - useful when used as regex patterns.
    
-   `=~` operator for doing a regex find.
    
-   `?.` (safe navigation), `?:` (Elvis/default value), `<=>` (spaceship/comparator), `==`/`!=`, and `===`/`!==` (identity comparison) are the same.
    
-   `as` for coercion.
    
-   `in` for membership tests.
    
-   Truthiness: `0`, `null`, `''`, `[]`, and `[:]` are all false, everything else is true.
    
-   List and Map object support `` `, `-`, `<<`, `= ``, and support subscript access as well as null-safe subscript `?[`.
    

Please see the [Jactl Language Guide](https://jactl.io/docs/language-guide/introduction) for more information about Jactl, the language.