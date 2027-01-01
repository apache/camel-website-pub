# Bean

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Calls a method of a Java object. The method gets the message body, and what it returns is the new body. This is the easiest way to use your own Java code in a route, and the class needs nothing from Camel.

## Example

_Java-only: the class with your code_

```java
@BindToRegistry("greeter")
public class Greeter {

    public String hello(String name) {
        return "Hello " + name;
    }
}
```

The route calls the method by the name of the bean and the name of the method:

**Java**

```java
from("direct:start")
    .bean("greeter", "hello")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <bean ref="greeter" method="hello"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - bean:
            ref: greeter
            method: hello
        - log:
            message: "${body}"
```

With `World` in the body, this logs `Hello World`.

-   `@BindToRegistry` adds the bean with a name. With Spring Boot use `@Component`, and with Quarkus `@Named`. There are more ways, see [Registry](../../../manual/registry.md).
    
-   Camel converts the body to the type of the parameter, here a `String`.
    
-   When the class has only one method, you can leave the name of the method out. When there are several, and Camel cannot tell which one you mean, the message fails with an `AmbiguousMethodCallException`.
    

## What the Method Does to the Message

 
| The method | The message after it |
| --- | --- |
| Returns a value | Has this value as the body. The headers stay. |
| Returns `null` | Has no body any more |
| Is `void` | Is the same as before |
| Has an `Exchange` parameter | Is what the method made of it |
| Throws an exception | Goes to the [error handler](../../../manual/error-handler.md) |

### Keeping the Message Body

To put the result into a header or a variable, call the bean with the [Bean](../languages/bean-language.md) language, which is called `method` in the DSL:

**Java**

```java
from("direct:start")
    .setHeader("count").method("myBean", "count")
    .setVariable("total").method("myBean", "total")
    .to("direct:next");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <setHeader name="count">
        <method ref="myBean" method="count"/>
    </setHeader>
    <setVariable name="total">
        <method ref="myBean" method="total"/>
    </setVariable>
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
            name: count
            expression:
              method:
                ref: myBean
                method: count
        - setVariable:
            name: total
            expression:
              method:
                ref: myBean
                method: total
        - to:
            uri: direct:next
```

## Passing Parameters

By default, the first parameter is the body. For more parameters, write them behind the name of the method, with [Simple](../languages/simple-language.md) expressions, numbers, or text in quotes:

**Java**

```java
from("direct:price")
    .bean("shop", "price(${body}, ${header.country}, 5)");
```

**XML**

```xml
<route>
  <from uri="direct:price"/>
  <bean ref="shop" method="price(${body}, ${header.country}, 5)"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - bean:
            ref: shop
            method: "price(${body}, ${header.country}, 5)"
```

You can also use annotations in the class, such as `@Header("country")`. See [Bean Binding](../../../manual/bean-binding.md) for all of them, and for how Camel chooses the method.

## Without a Name

You can give the class instead of the name. When there is exactly one bean of this type in the registry, Camel uses it. Otherwise, it creates one:

**Java**

```java
from("direct:start")
    .bean(Greeter.class, "hello");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <bean beanType="com.foo.Greeter" method="hello"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - bean:
            beanType: com.foo.Greeter
            method: hello
```

In Java, you can also give the object itself, such as `.bean(new Greeter(), "hello")`.

## Scope

All messages use the same object, and many threads can call it at the same time. So do not keep the data of a message in its fields. If you need to, set `scope`:

 
| Scope | The object |
| --- | --- |
| `Singleton` | One for all messages. This is the default. |
| `Request` | One for each message. All calls for the same message get the same object. |
| `Prototype` | One for each call |
> **Important**
> Camel creates new objects only with `beanType`, when there is no bean of this type in the registry, and the class has a public constructor without parameters. A bean from the registry stays the same object, unless the registry makes new ones, such as a Spring bean with the scope `prototype`.

## Bean or bean: Endpoint

You can also call a bean with the [Bean](../bean-component.md) component:

```text
bean:greeter?method=hello
```

It does the same. The difference is that this is an endpoint. So only this one works with the features for endpoints, such as `mockEndpoints` in tests, [`interceptSendToEndpoint`](intercept.md), and `weaveByToUri` of [Advice With](../../../manual/advice-with.md).

## Options

The Bean eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **ref** | A reference to an existing bean to use, which is looked up from the registry. |  | String |
| **method** | The method name on the bean to invoke. |  | String |
| **beanType** | The class name (fully qualified) of the bean to use. |  | String |
| **scope** | 
Scope of bean. When using singleton scope (default) the bean is created or looked up only once and reused for the lifetime of the endpoint.

Enum values:

-   Singleton
    
-   Request
    
-   Prototype
    





 | Singleton | String |

## Message Body

The message body at each side of the Bean EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unknown` | The return value of the method, or the body as it was for a void method. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## See Also

-   [Processor or bean?](../../../manual/processor.md#_processor_or_bean)
    
-   [Script](script-eip.md), for a few lines of Groovy or another language in the route