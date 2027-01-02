# Processor

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A `Processor` is your own Java code as a step of a route. It gets the [exchange](exchange.md), with the message and all there is to know about it, and can change it.

## Example

This processor adds the tax to a price:

_Java-only: implementing the Processor interface_

```java
package com.acme;

@BindToRegistry("addTax")
public class AddTax implements Processor {

    @Override
    public void process(Exchange exchange) {
        Message message = exchange.getMessage();
        BigDecimal price = message.getBody(BigDecimal.class);
        if ("DK".equals(message.getHeader("country"))) {
            price = price.multiply(new BigDecimal("1.25"));
        }
        message.setBody(price);
        message.setHeader("currency", "EUR");
    }
}
```

The route calls it by the name of the bean. With `@BindToRegistry`, the Camel CLI and Camel Main find the class. With Spring Boot, use `@Component("addTax")`, and with Quarkus `@Named("addTax")`:

**Java**

```java
from("direct:price")
    .process("addTax")
    .to("direct:invoice");
```

**XML**

```xml
<route>
    <from uri="direct:price"/>
    <process ref="addTax"/>
    <to uri="direct:invoice"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - process:
            ref: addTax
        - to:
            uri: direct:invoice
```

In Java, `process(new AddTax())` works, too, and the class then needs no name.

## By class name

Without a bean, give the class name with the prefix `#class:`. Camel creates one object for this step:

**Java**

```java
from("direct:price")
    .process("#class:com.acme.AddTax")
    .to("direct:invoice");
```

**XML**

```xml
<route>
    <from uri="direct:price"/>
    <process ref="#class:com.acme.AddTax"/>
    <to uri="direct:invoice"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - process:
            ref: "#class:com.acme.AddTax"
        - to:
            uri: direct:invoice
```

[Property Binding](property-binding.md) explains this and other prefixes.

## A lambda in Java

For some lines of code, use a lambda. When it grows, move it to a class, which you can test and use again:

```java
from("direct:start")
    .process(exchange -> {
        String name = exchange.getMessage().getBody(String.class);
        exchange.getMessage().setBody("Hello " + name);
    })
    .to("direct:next");
```

## What a processor can do

 
| Task | Code |
| --- | --- |
| Read the body, converted to a type | `exchange.getMessage().getBody(Order.class)` |
| Fail when the body is missing or has the wrong type | `exchange.getMessage().getMandatoryBody(Order.class)` |
| Set the body or a header | `exchange.getMessage().setBody(...)`, `setHeader(name, ...)` |
| Keep a value for a later step | `exchange.setVariable(name, ...)`, see [Variables](variables.md) |
| Let the message fail | Throw an exception. The [error handler](error-handler.md) takes it. |
| End the route here, without an error | `exchange.setRouteStop(true)`, like the [Stop](../components/4.22.x/eips/stop-eip.md) EIP |
| Find a bean | `exchange.getContext().getRegistry().lookupByNameAndType(name, type)` |
> **Note**
> In older code you find `getIn()` and `getOut()`. Use `getMessage()`. `getOut()` is deprecated, and makes a new message without the headers.

## Processor or bean?

Both run your own Java code in a route. Use a [bean](../components/4.22.x/eips/bean-eip.md) for the logic of your application, and a processor when the code works with the exchange itself.

  
|  | Processor | Bean |
| --- | --- | --- |
| Your class | Implements the Camel `Processor` interface | A plain Java class that does not need to know Camel |
| What your code gets | The whole `Exchange` | Method parameters that Camel binds from the message ([Bean Binding](bean-binding.md)) |
| The result | Your code sets it on the exchange | The return value becomes the new message body; a `void` method leaves the body as it is |
| Testing | Needs an `Exchange` | Plain Java code, without Camel |

## More than one message at the same time

There is one object of a processor or bean, and all messages use it, also at the same time. So:

-   Do not keep the state of a message in a field. Put it in the message, in an exchange property, or in a [variable](variables.md).
    
-   Do not use a `ThreadLocal` either. The thread can change in the route, for example after a [Threads](../components/4.22.x/eips/threads-eip.md) EIP, a `delay`, or an asynchronous component.
    
-   A field with something that all messages share, such as a client or a formatter, must be thread-safe.
    

To get a new bean object for each message, see [Bean scope](../components/4.22.x/eips/bean-eip.md#_bean_scope).