# Processor

The [Processor](https://www.javadoc.io/doc/org.apache.camel/camel-api/current/org/apache/camel/Processor.md) interface is used to implement consumers of message exchanges, or to implement a [Message Translator](../components/4.22.x/eips/message-translator.md), and other use-cases.

The `Processor` is a central API both internally and externally with Camel. The `Processor` has a single method `process` (see below) that for example every [EIPs](../components/4.22.x/eips/enterprise-integration-patterns.md) implements.

## Using a processor in a route

Once you have written a class which implements processor like this:

_Java-only: implementing the Processor interface_

```java
public class MyProcessor implements Processor {

    public void process(Exchange exchange) throws Exception {
        // do something...
    }

}
```

Then you can easily call this processor from Camel routes:

-   Java
    
-   XML
    
-   YAML
    

The route creates the processor with `new`. The XML and YAML routes refer to a bean named `myProcessor` in the [Registry](registry.md).

```java
from("activemq:myQueue").process(new MyProcessor());
```

```xml
<route>
  <from uri="activemq:myQueue"/>
  <process ref="myProcessor"/>
</route>
```

```yaml
- route:
    from:
      uri: activemq:myQueue
      steps:
        - process:
            ref: myProcessor
```

### Referring to beans using #class syntax

In all the Camel DSL you can also refer to the processor by its class name using `#class:` as prefix as shown:

-   Java
    
-   XML
    
-   YAML
    

```java
from("activemq:myQueue")
  .process("#class:com.acme.MyProcessor");
```

However, in Java DSL you would often use the type safe way and create the Processor directly:

```java
from("activemq:myQueue").process(new MyProcessor());
```

```xml
<route>
  <from uri="activemq:myQueue"/>
  <process ref="#class:com.acme.MyProcessor"/>
</route>
```

```yaml
- route:
    from:
      uri: activemq:myQueue
      steps:
        - process:
            ref: "#class:com.acme.MyProcessor"
```

> **Note**
> For more details about the `#class:` prefix (and others) then see [Property Binding](property-binding.md).

## Why use process when you can use to instead?

The process can be used in routes as an anonymous inner class such:

_Java-only: using an anonymous inner class as a Processor_

```java
    from("activemq:myQueue").process(new Processor() {
        public void process(Exchange exchange) throws Exception {
            String payload = exchange.getIn().getBody(String.class);
            // do something with the payload and/or exchange here
           exchange.getIn().setBody("Changed body");
       }
    }).to("activemq:myOtherQueue");
```

This is usable for quickly whirling up some code. If the code in the inner class gets a bit more complicated it is of course advised to refactor it into a separate class. This approach is better if you do not want to use this processor again. From reusability perspective, it is not recommended to use this approach with anonymous inner classes.

## Processor or bean?

Both a processor and a [bean](../components/4.22.x/eips/bean-eip.md) run your own Java code in a route.

  
|  | Processor | Bean |
| --- | --- | --- |
| Your class | Implements the Camel `Processor` interface | A plain Java class that does not need to know Camel |
| What your code gets | The whole `Exchange` | Method parameters that Camel binds from the message ([Bean Binding](bean-binding.md)) |
| The result | Your code sets it on the exchange | The return value becomes the new message body; a `void` method leaves the body as it is |
| Testing | Needs an `Exchange` | Plain Java code, without Camel |

A processor implements the Camel `Processor` API. It gets the whole `Exchange`: the message body and headers, the exchange properties, the variables, and any exception. Use a processor when the code works with the exchange itself.

A bean is a plain Java object that does not need to know Camel. Camel chooses the method, binds its parameters from the message (see [Bean Binding](bean-binding.md)), and sets the return value as the new message body. You can test a bean as plain Java code, without Camel.

In both cases, by default all exchanges share one instance, also when they run at the same time. Keep processors and beans stateless, or make them thread-safe.

Keep the state of one message on the exchange, not in fields of the processor or bean: in the message body and headers, in exchange properties, or in [variables](variables.md). Do not use a `ThreadLocal` either. The thread that routes an exchange can change at an asynchronous step, such as the [Threads](../components/4.22.x/eips/threads-eip.md) EIP, a `delay`, or an asynchronous producer. To get one bean instance per exchange, see [Bean scope](../components/4.22.x/eips/bean-eip.html#_bean_scope).