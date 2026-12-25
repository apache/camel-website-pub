# Bean

The Bean EIP is used for invoking a method on a bean, and the returned value is the new message body.

The Bean EIP is similar to the [Bean](../bean-component.md) component which also is used for invoking beans, but in the form as a Camel component.

To choose between a bean and a processor, see [Processor or bean?](../../../manual/processor.html#_processor_or_bean).

## URI Format

bean:beanID\[?options\]

Where **beanID** can be any string used to look up the bean in the [Registry](../../../manual/registry.md).

## EIP options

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

## Exchange properties

The Bean eip has no exchange properties.

### Bean scope

When using `singleton` scope (default) the bean is created or looked up only once and reused for the lifetime of the endpoint. The bean should be thread-safe in case concurrent threads are calling the bean at the same time.

When using `request` scope the bean is created or looked up once per request (exchange). This can be used if you want to store state on a bean while processing a request, and you want to call the same bean instance multiple times while processing the request. The bean does not have to be thread-safe as the instance is only called from the same request.

Request scope keeps the bean that it gets for an exchange, but it does not always get a new one. With `ref`, it looks up the bean in the registry once per exchange, and a singleton bean of the registry (such as a Spring `@Bean`, or a bean bound in Camel Main) is the same object every time. With `beanType`, it uses the single bean of that type in the registry, if there is one. Camel creates a new instance per exchange only with `beanType`, when the registry has no bean of that type and the class has a public no-argument constructor. Otherwise, use a bean that the registry creates at each lookup (a prototype bean).

When using `prototype` scope, then the bean will be looked up or created per call. However, in case of lookup then this is delegated to the bean registry such as Spring or CDI (if in use), which depends on their configuration can act as either singleton or prototype scope. However, when using `prototype` then behaviour is dependent on the delegated registry (such as Spring, Quarkus or CDI).

## Example

The Bean EIP can be used directly in the routes as shown below:

-   Java
    
-   XML
    
-   YAML
    

```java
// lookup bean from registry and invoke the given method by the name
from("direct:foo").bean("myBean", "myMethod");

// lookup bean from registry and invoke best matching method
from("direct:bar").bean("myBean");
```

With Spring XML you can declare the bean using `<bean>` as shown:

```xml
<bean id="myBean" class="com.foo.ExampleBean"/>
```

And in XML DSL you can call this bean:

```xml
<routes>
    <route>
      <from uri="direct:foo"/>
      <bean ref="myBean" method="myMethod"/>
    </route>
    <route>
      <from uri="direct:bar"/>
      <bean ref="myBean"/>
    </route>
</routes>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - bean:
            ref: myBean
            method: myMethod
- route:
    from:
      uri: direct:start
      steps:
        - bean:
            ref: myBean
- beans:
    - name: myBean
      type: com.foo.ExampleBean
```

Instead of passing the name of the reference to the bean (so that Camel will look up for it in the registry), you can provide the bean:

-   Java
    
-   XML
    
-   YAML
    

```java
// Send a message to the given bean instance.
from("direct:foo").bean(new ExampleBean());

// Explicit selection of bean method to be invoked.
from("direct:bar").bean(new ExampleBean(), "myMethod");

// Uses the bean of this type from the registry if there is exactly one, otherwise Camel creates an instance
// and reuses it for the following calls (see scope)
from("direct:cheese").bean(ExampleBean.class);
```

```xml
<routes>
    <route>
      <from uri="direct:foo"/>
      <bean beanType="com.foo.ExampleBean" method="myMethod"/>
    </route>
    <route>
      <from uri="direct:bar"/>
      <bean beanType="com.foo.ExampleBean"/>
    </route>
    <route>
      <from uri="direct:cheese"/>
      <bean beanType="com.foo.ExampleBean"/>
    </route>
</routes>
```

```yaml
- route:
    from:
      uri: direct:foo
      steps:
        - bean:
            beanType: com.foo.ExampleBean
            method: myMethod
- route:
    from:
      uri: direct:bar
      steps:
        - bean:
            beanType: com.foo.ExampleBean
- route:
    from:
      uri: direct:cheese
      steps:
        - bean:
            beanType: com.foo.ExampleBean
```

## Keeping the message body

The Bean EIP sets the value that the method returns as the new message body. A method that returns `void` leaves the message body as it is.

To keep the message body and store the result elsewhere, call the bean with the [Bean](../languages/bean-language.md) language in a header or a variable:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start")
    .setHeader("count").method("myBean", "count")
    .setVariable("total").method("myBean", "total")
    .to("direct:next");
```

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

## Bean EIP or bean endpoint

The Bean EIP (`bean`) is a processor in the route, not an endpoint. Features that work on endpoints do not see it, such as mocking endpoints in tests (`mockEndpoints`), [interceptSendToEndpoint](intercept.md) and `weaveByToUri` of [Advice With](../../../manual/advice-with.md).

When you need an endpoint, call the bean with the [Bean](../bean-component.md) component instead, for example `to("bean:myBean?method=myMethod")`.

## Bean binding

How bean methods to be invoked are chosen (if they are not specified explicitly through the **method** parameter) and how parameter values are constructed from the [Message](message.md) are all defined by the [Bean Binding](../../../manual/bean-binding.md) mechanism. This is used throughout all the various [Bean Integration](../../../manual/bean-integration.md) mechanisms in Camel.