# Calling Java Methods

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A route can call a method of any Java class. The class needs nothing from Camel: Camel takes the parameters from the message, and the return value becomes the new body.

```java
@BindToRegistry("orders")
public class OrderService {

    public String confirm(String body, @Header("customer") String customer) {
        return "Thank you " + customer + " for: " + body;
    }
}
```

**Java**

```java
from("direct:order")
    .to("bean:orders?method=confirm")
    .to("log:mail");
```

**XML**

```xml
<route>
    <from uri="direct:order"/>
    <to uri="bean:orders?method=confirm"/>
    <to uri="log:mail"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: bean:orders
            parameters:
              method: confirm
        - to:
            uri: log:mail
```

This is called _bean binding_. It works in the same way for the [Bean](../components/4.22.x/bean-component.md) component above, the [Bean](../components/4.22.x/eips/bean-eip.md) EIP (`.bean(OrderService.class, "confirm")`), the [Bean Method](../components/4.22.x/languages/bean-language.md) language, and methods with [`@Consume`](pojo-consuming.md). The artifact is `camel-bean`.

## What each parameter gets

 
| Parameter | What it gets |
| --- | --- |
| The first one without an annotation | The body, converted to the type of the parameter |
| `@Body` | The body, when it is not the first parameter |
| `@Header("customer")` | The [header](exchange.md) with this name. `@Headers Map<String, Object>` is for all of them. |
| `@Variable("total")` | The [variable](variables.md). `@Variables Map<String, Object>` is for all of them. |
| `@ExchangeProperty("batch")` | The exchange property. `@ExchangeProperties Map<String, Object>` is for all of them. |
| `Exception`, or a subclass such as `OrderException` | The exception that `onException` or `doCatch` handles, when it is of this type or has a cause of this type. You can also write `@ExchangeException` before it. |
| `Exchange`, `Message`, `CamelContext`, `TypeConverter`, `Registry` | This object |
| `@Simple("${header.total}")`, `@XPath("/order/id")`, `@JsonPath("$.id")`, `@Groovy`, `@Bean` and others | The result of the expression. See [below](#_expressions_as_parameters). |
| Any other | `null` |
> **Warning**
> Only the first parameter gets the body. In `confirm(String body, String customer)`, `customer` is always `null`, without an error. Give it an annotation, or say it in the route as [below](#_say_the_parameters_in_the_route).

Camel converts each value to the type of the parameter with the [type converters](type-converter.md). When it cannot, the call fails. A header that is not there is `null`. For a parameter such as `int`, which cannot be `null`, this fails too. Use `Integer`.

## What happens with the result

 
| The method | What happens |
| --- | --- |
| returns a value | It becomes the body. The headers stay. |
| returns `null` | The body is `null`. |
| is `void` | The message stays as it is, unless the method changes it with an `Exchange` parameter. |
| returns a `CompletableFuture` | Camel does not block the thread. The route goes on when the result is there, and the result becomes the body. With `CompletableFuture<Void>`, or a result that is `null`, the message stays as it is. |
| throws an exception | The [error handler](error-handler.md) of the route handles it. |

A method cannot return an `Exchange`: Camel does not find such a method.

> **Caution**
> Camel waits for a `CompletableFuture` as long as it takes. Set a time limit in your code, such as with `orTimeout(30, TimeUnit.SECONDS)`. `camel get inflight` shows the messages that wait.

A method that returns a `boolean` can be a condition too, such as in a [Filter](../components/4.22.x/eips/filter-eip.md): `.filter(method(OrderService.class, "isBig"))`.

## Which method Camel calls

Best give the name of the method in the route. When someone adds a method to the class later, the route still calls the right one.

Without a name, Camel looks for one in this order:

1.  A method with the annotation `@Handler`.
    
2.  When the class is a [`Processor`](processor.md), its `process` method.
    
3.  The only method of the class.
    
4.  The only method that has a parameter with a Camel annotation, or of a type such as `Exchange`.
    
5.  The only method with parameters.
    
6.  A method whose parameter has the type of the body, or a type that the body can be converted to.
    

Getters, setters and methods without parameters do not count when there are several. When more than one method is left, the call fails with an `AmbiguousMethodCallException`.

The method must be public. When the class is not public, Camel can only call methods of its interfaces.

```java
public class OrderService {

    @Handler // the route can say only: bean:orders
    public String confirm(String body) {
        return "Thank you for: " + body;
    }

    public String cancel(String body) {
        return "Cancelled: " + body;
    }
}
```

## Say the parameters in the route

When you cannot change the class, or do not want Camel annotations in it, write the values after the method name:

**Java**

```java
from("direct:order")
    .bean(OrderService.class, "confirm(${body}, ${header.customer})")
    .to("log:mail");
```

**XML**

```xml
<route>
    <from uri="direct:order"/>
    <bean beanType="com.foo.OrderService" method="confirm(${body}, ${header.customer})"/>
    <to uri="log:mail"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - bean:
            beanType: com.foo.OrderService
            method: "confirm(${body}, ${header.customer})"
        - to:
            uri: log:mail
```

 
| Value | What the method gets |
| --- | --- |
| `${body}`, `${header.customer}`, `${body.items}` | The result of the [Simple](../components/4.22.x/languages/simple-language.md) expression, as an object and not as text |
| `*` | What it would get without this, such as the body for the first parameter |
| `'World'`, `"World"` or `World` | This text |
| `5`, `true`, `null` | The number, the boolean, or `null` |
| `{{shop.name}}` | The [property](using-propertyplaceholder.md) |
> **Note**
> Do not put quotes around an expression. `'${body}'` turns the body into text, and the call fails when the parameter is an `Order`.

Java variables do not work here, as this is only text: `"confirm(body)"` passes the word `body`.

## Several methods with the same name

Say the types of the parameters, each with `.class` at the end:

 
| Method in the route | Camel calls |
| --- | --- |
| `hello(String.class)` | `hello(String)` |
| `hello(String.class, int.class)` | `hello(String, int)`. The second parameter needs an annotation. |
| `hello(*, *)` | The one with two parameters |
| `hello()` | The one without parameters. Only `hello` calls the one that has a parameter, and gives it the body. |
| `hello(com.foo.Order.class)` | `hello(Order)`, with `Order` from this package. Without the package, any class with the name `Order` fits. |
| `hello(String.class ${header.name}, int.class 5)` | `hello(String, int)`, with these values |

## Expressions as parameters

Most [languages](languages.md) have an annotation for a parameter. This method gets two values of a JSON message, and not the message:

```java
import org.apache.camel.jsonpath.JsonPath;

public class OrderService {

    public String confirm(@JsonPath("$.customer") String customer,
                          @JsonPath("$.total") int total) {
        return customer + " pays " + total;
    }
}
```

Add the artifact of the language, here `camel-jsonpath`. Import the annotation from the package of the language: `org.apache.camel.language.simple.Simple`, `org.apache.camel.language.xpath.XPath`, `org.apache.camel.language.groovy.Groovy`.

`@Bean(ref = "ids", method = "next")` calls a method of another bean, and passes its result.