# Registry

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Routes, components and options refer to Java objects by name: `bean:myService`, `#bean:myFilter`, `ref: myProcessor`. The registry is where Camel finds these objects. With Spring Boot and Quarkus, Camel looks for beans there first, and then in its own registry.

## Example

This class adds itself to the registry, with the name `greeter`:

```java
import org.apache.camel.BindToRegistry;

@BindToRegistry("greeter")
public class Greeter {
    public String hello(String name) {
        return "Hello " + name;
    }
}
```

A route calls it by that name:

**Java**

```java
from("direct:start")
    .to("bean:greeter")
    .log("${body}");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <to uri="bean:greeter"/>
    <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: bean:greeter
        - log:
            message: "${body}"
```

## Add a Bean

 
| Where | How |
| --- | --- |
| Camel CLI, Camel Main | `@BindToRegistry` on a class, or on a method or a field of a `RouteBuilder` or a configuration class |
| YAML and XML files | `beans`, see below |
| `application.properties` with Camel CLI, Camel Main or Quarkus | `camel.beans.greeter = #class:com.acme.Greeter`. Spring Boot does not have `camel.beans` |
| Spring Boot | `@Component("greeter")` on the class, or a method with `@Bean` |
| Quarkus | `@Named("greeter")` and `@ApplicationScoped` on the class, or a method with `@Produces` and `@Named`. |
| Java code | `camelContext.getRegistry().bind("greeter", new Greeter())` |
| Classic Spring XML | Any `<bean>`, see [Spring XML](spring-xml-extensions.md) |

In a YAML or an XML file, with a value for a setter and an init method:

**XML**

```xml
<camel>
    <bean name="pool" type="com.acme.Pool" initMethod="open" destroyMethod="shut">
        <properties>
            <property key="size" value="10"/>
        </properties>
    </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: pool
      type: com.acme.Pool
      initMethod: open
      destroyMethod: shut
      properties:
        size: 10
```

A bean can use another bean with `"#bean:name"`, wherever that one comes from: the same file, another file, `application.properties` or a Java class. For example, with the connection in `application.properties`, so that it can be different in each environment:

```properties
camel.beans.orderDb = #class:org.postgresql.ds.PGSimpleDataSource
camel.beans.orderDb.url = jdbc:postgresql://localhost:5432/orders
camel.beans.orderDb.user = camel
camel.beans.orderDb.password = {{env:ORDER_DB_PASSWORD}}
```

and the bean that uses it in the YAML file:

```yaml
- beans:
    - name: seenOrders
      type: org.apache.camel.processor.idempotent.jdbc.JdbcMessageIdRepository
      constructors:
        0: "#bean:orderDb"
        1: orders
```

This does not work in both directions at once. Camel creates `seenOrders` when it loads the routes, as it has to wait for `orderDb`. That is after the components are configured, so an option in `application.properties` cannot refer to `seenOrders`.

> **Important**
> `bind` adds the bean to the registry of Camel only. `@Autowired` of Spring Boot and `@Inject` of Quarkus do not find it.

## The Options of @BindToRegistry

 
| Option | What it does |
| --- | --- |
| `value` | The name. Without it, this is the name of the method or the field, or the name of the class: `Greeter`, with a capital G. |
| `initMethod`, `destroyMethod` | Methods to call after the bean is created, and when Camel stops. Without them, Camel calls `start` and `stop` of a Camel `Service`, and `close` of a `Closeable`. |
| `lazy` | With `true`, the bean is created when something asks for it. The init and destroy methods are not used then. |
| `beanPostProcess` | With `true`, Camel also fills in the fields with `@BeanInject` and `@PropertyInject` |

```java
public class MyRoutes extends RouteBuilder {

    @BindToRegistry(initMethod = "open", destroyMethod = "shut")
    public Pool ordersPool() {
        return new Pool(10);
    }

    @Override
    public void configure() {
        from("direct:start").to("bean:ordersPool");
    }
}
```

## Add and Remove Beans in Java

```java
Registry registry = camelContext.getRegistry();

// one object for all
registry.bind("pool", new Pool(10));

// with methods to call now, and when Camel stops
registry.bind("pool2", new Pool(10), "open", "shut");

// created when something asks for it, then the same one for all
registry.bind("pool3", Pool.class, () -> new Pool(10));

// a new object each time that something asks for it
registry.bindAsPrototype("pool4", Pool.class, () -> new Pool(10));

registry.unbind("pool");
```

> **Note**
> The registry keeps the name _and_ the type. When you bind an object of another class with a name that exists, both are there, and `lookupByName` still returns the first one. Call `unbind` before.

## Find a Bean in Java

 
| Method of the registry | Returns |
| --- | --- |
| `lookupByName("greeter")` | The bean, or `null` |
| `lookupByNameAndType("greeter", Greeter.class)` | The bean, with its type, or `null` |
| `findSingleByType(Greeter.class)` | The bean, when there is _exactly_ one of this type, otherwise `null` |
| `findByType(Greeter.class)` | All beans of this type |
| `findByTypeWithName(Greeter.class)` | All beans of this type in a `Map`, with their names |

In your own classes, let the bean be injected instead: `@Autowired` with Spring Boot, `@Inject` with Quarkus, and `@BeanInject` with the Camel CLI and Camel Main. See [Bean Integration](bean-integration.md).

Many components also look for a bean by its type: when there is exactly one `DataSource` in the registry, the SQL component uses it, without any configuration. This is called _autowiring_. To turn it off for one component, set for example `camel.component.sql.autowired-enabled = false`.

## See the Beans

`camel get bean` lists the beans in the registry of a running application. To see the values of their properties, add `--properties`.

## See Also

-   [Bean Binding](bean-binding.md), how Camel chooses the method and its parameters
    
-   [Bean Integration](bean-integration.md), the annotations of Camel in Java classes
    
-   [Bean component](../components/4.22.x/bean-component.md)