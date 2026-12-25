# Bean

**Since Camel 1.0**

**Only producer is supported**

The Bean component binds beans to Camel message exchanges.

## URI format

bean:beanName\[?options\]

Where `beanName` can be any string used to look up the bean in the Registry

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The Bean component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **scope** (producer) | 
The scope that the endpoints use when they do not set their own scope option. Singleton looks up or creates the bean once per endpoint, so it must be thread-safe. Request uses one instance per exchange, and Prototype looks up or creates the bean on each call.

Enum values:

-   Singleton
    
-   Request
    
-   Prototype
    





 | Singleton | BeanScope |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **beanInfoCacheSize** (advanced) | The maximum number of entries in the cache of bean introspection results (the methods that Camel finds by reflection on a bean class). The cache of the bean component is also used by the class component and the bean language. A value of 0 or less disables the cache. | 1000 | int |

## Endpoint Options

The Bean endpoint is configured using URI syntax:

bean:beanName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **beanName** (common) | **Required** The name of the bean to invoke. The bean component looks it up in the Camel registry and, when no bean has that name, takes it as a class name and creates an instance. The class component takes it as the fully qualified class name. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **method** (common) | The name of the method to invoke on the bean. When not set, Camel chooses the method with the bean binding rules, for example the method annotated with @Handler or the method whose parameter matches the message body. Parameters can follow in parentheses, as types to choose among overloaded methods, such as foo(String), or as values to bind, such as foo(${body}, true). |  | String |
| **scope** (common) | 
How long a bean instance is reused. Singleton: the bean is looked up or created once and used for the lifetime of the endpoint, so it must be thread-safe. Request: one instance per exchange, so the bean can keep state while the same exchange calls it several times. Prototype: the bean is looked up or created on each call, and a bean from a registry such as Spring or CDI is a new instance only when that registry creates one.

Enum values:

-   Singleton
    
-   Request
    
-   Prototype
    





 | Singleton | BeanScope |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **parameters** (advanced) | Properties to set on the bean, each given with the bean. prefix: bean.timeout=5000 calls setTimeout(5000) on the bean. The properties are set each time the bean is looked up or created, once for Singleton scope, so a bean from the registry is changed for every user of it. This is a multi-value option with prefix: bean. |  | Map |

## Message Body

The message body at each side of the Bean component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The first parameter of the method gets the body, converted to its type: a String parameter gets a Map or a POJO as its toString(), so marshal it first. |
| **Producer output** | `unknown` | What the method returns, also when it returns null. A void method leaves the body unchanged. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Examples

A **bean:** endpoint cannot be defined as the input to the route; i.e., you cannot consume from it, you can only route from some inbound message Endpoint to the bean endpoint as output, such as the **direct** endpoint as input.

Suppose you have the following POJO class to be used by Camel

_Java-only: POJO bean class used by the route_

```java
package com.foo;

public class MyBean {

    public String saySomething(String input) {
        return "Hello " + input;
    }
}
```

Then the bean can be called in a Camel route by the fully qualified class name:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:hello")
   .to("bean:com.foo.MyBean");
```

```xml
<route>
   <from uri="direct:hello"/>
   <to uri="bean:com.foo.MyBean"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:hello
      steps:
        - to:
            uri: bean:com.foo.MyBean
```

What happens is that when the exchange is routed to the MyBean, then Camel will use the Bean Binding to invoke the bean, in this case the _saySomething_ method, by converting the `Exchange` in body to the `String` type and storing the output of the method back to the Exchange again.

When no bean has that name in the registry, Camel creates an instance of the class with the injector of the `CamelContext`, which needs a public no-argument constructor (with Spring, the constructor can be autowired). For a class that needs constructor arguments, declare it as a bean with its arguments (such as the `constructors` of a bean in the YAML DSL, or a Spring `<bean>` with `<constructor-arg>`), and call it by its id, such as `bean:myBean?method=doSomething`.

> **Tip**
> The bean component can also call a bean by _bean id_ by looking up the bean in the [Registry](../../manual/registry.md) instead of using the class name.

### Java DSL specific bean syntax

Java DSL comes with syntactic sugar for the [Bean](#) component. Instead of specifying the bean explicitly as the endpoint (i.e., `to("bean:beanName")`) you can use the following syntax:

_Java-only: `.bean()` DSL shorthand for bean invocation_

```java
from("direct:start").bean("beanName");

from("direct:start").bean("beanName", "methodName");
```

Instead of passing the name of the reference to the bean (so that Camel will look up for it in the [Registry](../../manual/registry.md)), you can specify the bean itself:

_Java-only: `.bean()` DSL with inline bean instances and class references_

```java
from("direct:start").bean(new ExampleBean());

from("direct:start").bean(new ExampleBean(), "methodName");

from("direct:start").bean(ExampleBean.class);
```

This bean could be a lambda if you cast the lambda to a `@FunctionalInterface`

_Java-only: lambda-based bean with \`@FunctionalInterface\`_

```java
@FunctionalInterface
public interface ExampleInterface() {
    @Handler String methodName();
}

from("direct:start")
    .bean((ExampleInterface) () -> ""))
```

## Bean Binding

The [Bean Binding](../../manual/bean-binding.md) mechanism defines how methods to be invoked are chosen (if they are not specified explicitly through the **method** parameter) and how parameter values are constructed from the Message. These are used throughout all the various [Bean Integration](../../manual/bean-integration.md) mechanisms in Camel.

See also related [Bean Language](languages/bean-language.md).