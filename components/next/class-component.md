# Class

The Class component binds beans to Camel message exchanges. It works in the same way as the [Bean](bean-component.md) component, but instead of looking up beans from a Registry, it creates the bean based on the class name.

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

## URI format

```
class:className[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (4) | [Message Body](#_generated_body)

Where `className` is the fully qualified class name to create and use as bean.

## Usage

You simply use the **class** component just as the [Bean](bean-component.md) component but by specifying the fully qualified class name instead. For example to use the `MyFooBean` you have to do as follows:

**Java**

```java
from("direct:start")
    .to("class:org.apache.camel.component.bean.MyFooBean")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="class:org.apache.camel.component.bean.MyFooBean"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: class:org.apache.camel.component.bean.MyFooBean
        - to:
            uri: mock:result
```

You can also specify which method to invoke on the `MyFooBean`, for example `hello`:

**Java**

```java
from("direct:start")
    .to("class:org.apache.camel.component.bean.MyFooBean?method=hello")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="class:org.apache.camel.component.bean.MyFooBean?method=hello"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: class:org.apache.camel.component.bean.MyFooBean
            parameters:
              method: hello
        - to:
            uri: mock:result
```

## Examples

### Setting properties on the created instance

In the endpoint uri you can specify properties to set on the created instance, for example, if it has a `setPrefix` method:

**Java**

```java
from("direct:start")
    .to("class:org.apache.camel.component.bean.MyPrefixBean?bean.prefix=Bye")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="class:org.apache.camel.component.bean.MyPrefixBean?bean.prefix=Bye"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: class:org.apache.camel.component.bean.MyPrefixBean
            parameters:
              bean.prefix: Bye
        - to:
            uri: mock:result
```

And you can also use the `#` syntax to refer to properties to be looked up in the Registry.

**Java**

```java
from("direct:start")
    .to("class:org.apache.camel.component.bean.MyPrefixBean?bean.cool=#foo")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="class:org.apache.camel.component.bean.MyPrefixBean?bean.cool=#foo"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: class:org.apache.camel.component.bean.MyPrefixBean
            parameters:
              bean.cool: "#foo"
        - to:
            uri: mock:result
```

Which will look up a bean from the Registry with the id `foo` and invoke the `setCool` method on the created instance of the `MyPrefixBean` class.

> **Tip**
> See more details on the [Bean](bean-component.md) component as the **class** component works in much the same way.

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