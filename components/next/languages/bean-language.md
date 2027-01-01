# Bean Method

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Bean language is used for calling a method on an existing Java bean.

Camel adapts to the method being called via [Bean Binding](../../../manual/bean-binding.md). The binding process will, for example, automatically convert the message payload to the parameter of type of the first parameter in the method. The binding process has a lot more features, so it is recommended to read the [Bean Binding](../../../manual/bean-binding.md) documentation for more details.

-   **Category**: Core, Java
-   **Use it as**: Expression or predicate: `method`
-   **Status**: Stable, since Camel 1.3
-   **Runtimes**: Camel Main, [Spring Boot](../../../camel-spring-boot/next/starters/bean.md), [Quarkus](../../../camel-quarkus/next/reference/extensions/bean.md) (JVM and native)
-   **Configure it**: `camel.language.bean.*` in `application.properties`, see [the options](#_language_configuration)

Add the language to your project:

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

Nothing to add. [`camel run`](../../../manual/camel-jbang-running.md) downloads `camel-bean` when a route uses the language.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Options](#_language_options) (8) | [Language Configuration](#_language_configuration) (1) | [Message Body](#_generated_body)

## Bean Method options

The Bean Method language supports the following options which are listed below.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **ref** (common) |  | `String` | Reference to an existing bean (bean id) to lookup in the registry. |
| **method** (common) |  | `String` | Name of method to call. |
| **beanType** (common) |  | `String` | Class name (fully qualified) of the bean to use. Will lookup in registry and if there is a single instance of the same type, then the existing bean is used, otherwise a new bean is created (requires a default no-arg constructor). |
| **scope** (advanced) | `Singleton` | `Enum` | 
Scope of bean. When using singleton scope (default) the bean is created or looked up only once and reused for the lifetime of the endpoint. A singleton bean must be thread-safe. Request scope creates or looks up the bean once per exchange, and prototype scope on every call (a lookup then depends on the bean registry).

Enum values:

-   Singleton
    
-   Request
    
-   Prototype
    





 |
| **validate** (advanced) | `true` | `Boolean` | Whether to validate the bean has the configured method. |
| **resultType** (common) |  | `String` | The class of the result type (type from output). |
| **trim** (advanced) | `true` | `Boolean` | Whether to trim the source code to remove leading and trailing whitespaces and line breaks. |
| **resolveResource** (advanced) | `false` | `Boolean` | Whether a result of the expression that is a String starting with resource: is loaded as a resource and its content becomes the result, e.g. a script that returns resource:templates/order.json. The name has no scheme and is loaded from the classpath: camel run puts the files given on the command line on the classpath and export puts them in src/main/resources, so the same name works in both. A name with a scheme (file:, http: …​) or with .. fails. Let the route choose the name, such as a fixed folder with a name picked by the route, and do not take it straight from the message. Off by default; the resource: prefix on the expression text itself is always resolved. Applies to the expression used as a value, not as a predicate. |

### Configuring the language

The Bean Method language itself has the following options, which apply to all its expressions. You set them in a configuration file such as `application.properties`, with the option name after the `camel.language.bean.` prefix.

   
| Name | Default | Java Type | Description |
| --- | --- | --- | --- |
| **validate** (advanced) | `true` | `Boolean` | Whether to validate the bean has the configured method. |

## Message Body

The message body at each side of the Bean Method language: _Expression input_ is the body its expressions can read, and _Expression result_ what they return.

  
| Side | Body | Description |
| --- | --- | --- |
| **Expression input** | `any` | The first parameter of the method gets the body, converted to its type. |
| **Expression result** | `unknown` | What the method returns; null for a void method.
With `resultType` set: an object of the class it names, or null.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Examples

In the given route below, we call a Java Bean Method with `method`, where "myBean" is the id of the bean to use (lookup from [Registry](../../../manual/registry.md)), and "isGoldCustomer" is the name of the method to call.

**Java**

```java
from("activemq:topic:OrdersTopic")
  .filter().method("myBean", "isGoldCustomer")
    .to("activemq:BigSpendersQueue");
```

> **Tip**
> It is also possible to omit the method name. In this case, then Camel would choose the best suitable method to use. This process is complex, so it is good practice to specify the method name.

**XML**

```xml
<route>
  <from uri="activemq:topic:OrdersTopic"/>
  <filter>
    <method ref="myBean" method="isGoldCustomer"/>
    <to uri="activemq:BigSpendersQueue"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:topic:OrdersTopic
      steps:
        - filter:
            expression:
              method:
                ref: myBean
                method: isGoldCustomer
            steps:
              - to:
                  uri: activemq:BigSpendersQueue
```

The bean could be implemented as follows:

_Java-only: bean class implementation with Exchange parameter_

```java
public class MyBean {
  public boolean isGoldCustomer(Exchange exchange) {
     // ...
  }
}
```

How this method uses `Exchange` in the method signature. You would often not do that, and use non-Camel types. For example, by using `String` then Camel will automatically convert the message body to this type when calling the method:

_Java-only: bean method with automatic type conversion_

```java
public boolean isGoldCustomer(String body) {...}
```

### Using Annotations for bean integration

You can also use the [Bean Integration](../../../manual/bean-integration.md) annotations, such as `@Header`, `@Body`, `@Variable` etc

_Java-only: using bean integration annotations for parameter binding_

```java
public boolean isGoldCustomer(@Header(name = "foo") Integer fooHeader) {...}
```

So you can bind parameters of the method to the `Exchange`, the [Message](../eips/messaging-concepts.md#_message) or individual headers, properties, the body or other expressions.

### Non-Registry Beans

The Bean Method Language also supports invoking beans that are not registered in the [Registry](../../../manual/registry.md).

Camel can instantiate the bean of a given type and invoke the method or invoke the method on an already existing instance.

**Java**

```java
from("activemq:topic:OrdersTopic")
  .filter().method(MyBean.class, "isGoldCustomer")
  .to("activemq:BigSpendersQueue");
```

**XML**

```xml
<route>
  <from uri="activemq:topic:OrdersTopic"/>
  <filter>
    <method beanType="com.foo.MyBean" method="isGoldCustomer"/>
    <to uri="activemq:BigSpendersQueue"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:topic:OrdersTopic
      steps:
        - filter:
            expression:
              method:
                beanType: com.foo.MyBean
                method: isGoldCustomer
            steps:
              - to:
                  uri: activemq:BigSpendersQueue
```

The first parameter can also be an existing instance of a Bean such as:

_Java-only: invoking a method on an existing bean instance_

```java
private MyBean my = ...;

from("activemq:topic:OrdersTopic")
  .filter().method(my, "isGoldCustomer")
  .to("activemq:BigSpendersQueue");
```