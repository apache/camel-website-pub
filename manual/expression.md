# Expressions

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An _expression_ takes a value out of a message, such as the order number in a header or the price in a JSON body. Many steps of a route need one: `setBody` and `setHeader` for the new value, [Split](../components/4.22.x/eips/split-eip.md) for the list of parts, [Recipient List](../components/4.22.x/eips/recipientList-eip.md) for the places to send to.

When the answer is yes or no, it is a [predicate](predicate.md).

## Example

This route has three expressions, in two languages: [Simple](../components/4.22.x/languages/simple-language.md) builds a text, [jq](../components/4.22.x/languages/jq-language.md) reads the customer from the JSON body, and again the list of items:

**Java**

```java
from("direct:order")
    .setHeader("trace", simple("Order ${header.id} of ${date:now:yyyy-MM-dd}"))
    .setHeader("customer").jq(".customer.name")
    .split().jq(".items[]")
        .to("direct:item")
    .end();
```

**XML**

```xml
<route>
    <from uri="direct:order"/>
    <setHeader name="trace">
        <simple>Order ${header.id} of ${date:now:yyyy-MM-dd}</simple>
    </setHeader>
    <setHeader name="customer">
        <jq>.customer.name</jq>
    </setHeader>
    <split>
        <jq>.items[]</jq>
        <to uri="direct:item"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: trace
            expression:
              simple:
                expression: "Order ${header.id} of ${date:now:yyyy-MM-dd}"
        - setHeader:
            name: customer
            expression:
              jq:
                expression: .customer.name
        - split:
            expression:
              jq:
                expression: ".items[]"
            steps:
              - to:
                  uri: direct:item
```

## Which language

 
| Language | Use it for |
| --- | --- |
| [`constant`](../components/4.22.x/languages/constant-language.md) | A value that never changes. |
| [`simple`](../components/4.22.x/languages/simple-language.md) | Text with values in it, headers, variables, fields of Java objects, dates and conditions. Start with this one. |
| [`jq`](../components/4.22.x/languages/jq-language.md), [`jsonpath`](../components/4.22.x/languages/jsonpath-language.md) | A value from a JSON body. |
| [`xpath`](../components/4.22.x/languages/xpath-language.md) | A value from an XML body. |
| [`groovy`](../components/4.22.x/languages/groovy-language.md) | Some lines of code. |
| [`method`](../components/4.22.x/languages/bean-language.md) | A Java method of your own, that you can test without Camel. |

[Which One Should I Use](choosing.md#_reading_a_value_from_a_message) compares them, and there are more than 25 [languages](../components/4.22.x/languages/index.md) in total. Except for the first two, a language can need a dependency of its own.

## The type of the result

The result is a Java object. A Simple expression with only one function, such as `${header.count}`, gives the object as it is. With other text around it, the result is a text.

To get another type, set `resultType`. Here, the header `count` has the text `10`, and `next` becomes a number:

**Java**

```java
from("direct:start")
    .setHeader("next", simple("${header.count}", Integer.class))
    .to("direct:next");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <setHeader name="next">
        <simple resultType="java.lang.Integer">${header.count}</simple>
    </setHeader>
    <to uri="direct:next"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: next
            expression:
              simple:
                expression: "${header.count}"
                resultType: java.lang.Integer
        - to:
            uri: direct:next
```

When the value cannot be converted, such as the text `abc`, the message fails with a `TypeConversionException`.

## When there is no value

 
| Expression | Result |
| --- | --- |
| `${header.region}`, and there is no such header | `null`. `setHeader` then sets the header to `null`, and `setBody` makes the body `null`. |
| `Region: ${header.region}`, and there is no such header | The text `Region:`, with nothing behind it. |
| `jq` with a path that is not in the body | `null` |
| `jsonpath` with a path that is not in the body | The message fails with a `PathNotFoundException`. Set `suppressExceptions=true` to get `null`. |
| `jq` or `jsonpath`, and the body is not JSON | The message fails. |

An expression that fails is handled like any other error in the route, see [Error Handling](error-handler.md). This is also true for an expression in a `when` or a `filter`: the message fails, and does not go to `otherwise`.

## Shortcuts in Java

A `RouteBuilder` has methods for the most common expressions. You can add to them:

```java
from("direct:start")
    .setHeader("greeting", body().prepend("Hello ").append("!"))
    .setHeader("copyOfId", header("id"))
    .setHeader("total", method("priceService", "total"))
    .split(body().tokenize(","))
        .to("direct:part")
    .end();
```

With a comparison, such as `header("type").isEqualTo("gold")`, the expression becomes a [predicate](predicate.md).

## Java functions as expressions

In the Java DSL, an EIP that takes an expression, such as `setBody()`, `setHeader(name)`, `transform()` or `split()`, also takes a Java function. Then you call your own code directly, and the compiler checks the call:

```java
from("direct:start")
    // the body, converted to the given type
    .setBody().body(UUID.class, id -> orderService.find(id))
    // the body, converted to the given type, and the headers
    .setHeader("order").body(UUID.class, (id, headers) -> orderService.find(id, (String) headers.get("region")))
    // the message
    .setHeader("code").message(m -> codeService.code(m.getHeader("order", Order.class).getCustomerId()))
    // the whole exchange
    .setHeader("total").exchange(e -> priceService.total(e.getMessage().getBody(Order.class), e.getVariable("currency", String.class)))
    .to("direct:next");
```

There are shortcuts as well: `setBody(exchange -> ...)` takes a function of the exchange, and `setHeader(name, () -> ...)` a supplier of the value.

These are Java only. In XML and YAML, call a method of a bean instead, and bind its parameters with the method option (see [Parameter binding using method option](bean-binding.md#_parameter_binding_using_method_option)).

## Loading the expression from a resource

An expression can be kept in a file instead of in the route. Prefix the expression text with `resource:` and a scheme, such as `classpath:` or `file:`, and Camel loads the text of the expression from that resource when the route is created (Simple loads it each time the expression is evaluated).

```java
from("direct:start")
    .setHeader("discount").groovy("resource:classpath:discount.groovy");
```

The languages that support this mention it on their page, see for example [Groovy](../components/4.22.x/languages/groovy-language.md).

## Loading a resource from the result

The `resolveResource` option (default `false`) works the other way around: the expression decides at runtime which resource to use. When the expression returns a `String` that starts with `resource:`, Camel loads that resource and its content becomes the result of the expression. The loaded content is used as it is; it is not evaluated again.

Use it to pick a template or a fixed payload per message, for example a JSON file to send, in any language. The option is available on every expression, in Java, XML and YAML.

**Java**

```java
from("direct:order")
    .setBody(expression().groovy()
            .expression("headers.priority == 'high' ? 'resource:templates/urgent.json' : 'resource:templates/normal.json'")
            .resolveResource(true)
            .end())
    .to("direct:send");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <setBody>
    <groovy resolveResource="true">headers.priority == 'high' ? 'resource:templates/urgent.json' : 'resource:templates/normal.json'</groovy>
  </setBody>
  <to uri="direct:send"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setBody:
            expression:
              groovy:
                expression: "headers.priority == 'high' ? 'resource:templates/urgent.json' : 'resource:templates/normal.json'"
                resolveResource: true
        - to:
            uri: direct:send
```

The rules for the returned name:

-   The name has no scheme, and it is loaded from the classpath. `camel run` puts the files given on the command line on the classpath, and `camel export` puts them in `src/main/resources`, so the same name works in both.
    
-   A name with a scheme (`resource:file:...`, `resource:classpath:...`, `resource:http:...`, `resource:ref:...`) or with `..` fails with an `IllegalArgumentException`.
    
-   A result that is not a `String` starting with `resource:` is returned unchanged.
    
-   The option applies when the expression is used as a value, not as a predicate.
    

> **Warning**
> Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take the name straight from the message.

> **Tip**
> For Simple, `resolveResource` is rarely needed: the `resource:` prefix on the expression text can already hold Simple functions, such as `resource:classpath:templates/${header.region}.json`. Simple resolves that name for each message, and evaluates the loaded text as a Simple template.

## Your own expression

Mostly, a bean method is the easiest way to use your own code. To write an expression that you can use by name, implement [`org.apache.camel.Expression`](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/Expression.html):

_Java-only: an expression with the name \`customerKey\`_

```java
@BindToRegistry("customerKey")
public class CustomerKey implements Expression {

    @Override
    public <T> T evaluate(Exchange exchange, Class<T> type) {
        String region = exchange.getMessage().getHeader("region", String.class);
        String id = exchange.getMessage().getHeader("customerId", String.class);
        String key = region + "-" + id;
        return exchange.getContext().getTypeConverter().convertTo(type, exchange, key);
    }
}
```

The [`ref`](../components/4.22.x/languages/ref-language.md) language finds it in the [Registry](registry.md):

**Java**

```java
from("direct:start")
    .setHeader("key").ref("customerKey")
    .to("direct:next");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <setHeader name="key">
        <ref>customerKey</ref>
    </setHeader>
    <to uri="direct:next"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: key
            expression:
              ref:
                expression: customerKey
        - to:
            uri: direct:next
```