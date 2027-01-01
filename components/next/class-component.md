# Class

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Create an object of a Java class, and call one of its methods. The method gets the message body, and what it returns is the new body.

This is the same as the [Bean](bean-component.md) component with the name of a class, such as `bean:com.foo.PriceService`. The only difference: `class:` never looks for a bean with that name in the [Registry](../../manual/registry.md).

> **Tip**
> In most routes, the [Bean EIP](eips/bean-eip.md) is the shorter way to do the same.

-   **Category**: Core, Script
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.4
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/bean.md), [Quarkus](../../camel-quarkus/next/reference/extensions/bean.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-bean</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-bean-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-bean</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-bean` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (4) | [Message Body](#_generated_body)

## Example

_Java-only: the class with your code_

```java
package com.foo;

public class PriceService {

    private String currency = "EUR";

    public void setCurrency(String currency) {
        this.currency = currency;
    }

    public String quote(String item) {
        return item + " costs 9.95 " + currency;
    }
}
```

The route names the class with its package, and the method:

**Java**

```java
from("direct:quote")
    .to("class:com.foo.PriceService?method=quote")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:quote"/>
  <to uri="class:com.foo.PriceService?method=quote"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:quote
      steps:
        - to:
            uri: class:com.foo.PriceService
            parameters:
              method: quote
        - log:
            message: "${body}"
```

For the body `Mug`, the log has `Mug costs 9.95 EUR`.

The class needs a public constructor without parameters. Name the method when the class has more than one.

## Set Properties

An option with the prefix `bean.` calls a setter of the new object, here `setCurrency("DKK")`:

**Java**

```java
from("direct:quote")
    .to("class:com.foo.PriceService?method=quote&bean.currency=DKK")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:quote"/>
  <to uri="class:com.foo.PriceService?method=quote&amp;bean.currency=DKK"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:quote
      steps:
        - to:
            uri: class:com.foo.PriceService
            parameters:
              method: quote
              bean.currency: DKK
        - log:
            message: "${body}"
```

Now the log has `Mug costs 9.95 DKK`. To set another bean, write its name after `#`, such as `bean.rates=#ratesBean`.

## One Object for All Messages

Camel creates one object for each different address in your routes. All messages use it, at the same time. So do not keep data of a message in its fields. With `scope=Prototype`, each call gets a new object.

For the parameters of the method and for `scope`, see [Bean](bean-component.md#_bean_binding), as both components work in the same way.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Class endpoint is configured using URI syntax:

```
class:beanName
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.class.`

All 4 component options

   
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

## Message Body

The message body at each side of the Class component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The first parameter of the method gets the body, converted to its type: a String parameter gets a Map or a POJO as its toString(), so marshal it first. |
| **Producer output** | `unknown` | What the method returns, also when it returns null. A void method leaves the body unchanged. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).