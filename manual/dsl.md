# DSL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

You write a [route](routes.md) in a _Domain Specific Language_ (DSL): in Java, XML or YAML. All of them have the same [Enterprise Integration Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md), components and options, and Camel runs the same route.

## The Same Route in Three DSLs

This route reads the files of a folder, and logs the orders with an amount above 100:

**Java**

```java
import org.apache.camel.builder.RouteBuilder;

public class BigOrders extends RouteBuilder {

    @Override
    public void configure() {
        from("file:orders?noop=true")
            .filter(jsonpath("$[?(@.amount > 100)]"))
                .log("Big order: ${body}")
            .end();
    }
}
```

**XML**

```xml
<route>
  <from uri="file:orders?noop=true"/>
  <filter>
    <jsonpath>$[?(@.amount > 100)]</jsonpath>
    <log message="Big order: ${body}"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:orders
      parameters:
        noop: true
      steps:
        - filter:
            expression:
              jsonpath:
                expression: $[?(@.amount > 100)]
            steps:
              - log:
                  message: "Big order: ${body}"
```

Each tab is a complete file. You can run it with the [Camel CLI](camel-jbang.md), such as `camel run big-orders.camel.yaml`.

## Which DSL to choose

Pick the one that suits your team and tools. You can also mix them in one application, such as Java beans with routes in YAML. To change your mind later, the command [`camel transform route`](camel-jbang-transforming.md#_transforming_route_dsl_format) converts the files of one DSL to another.

  
| DSL | Good for | Keep in mind |
| --- | --- | --- |
| [Java DSL](java-dsl.md) | Developers who write Java: the full Java language in the routes (processors, lambdas, beans), type-safe endpoints with the [Endpoint DSL](Endpoint-dsl.md), and code completion and refactoring in the IDE. | The routes are code: they are compiled with the application (the Camel CLI compiles `.java` route files when it loads them). |
| [YAML DSL](../components/4.22.x/others/yaml-dsl.md) | Routes as data, loaded at runtime without compiling, that tools can read and write. A JSON schema validates the routes in the IDE. Kamelets are written in YAML too. | Custom code, such as a processor or a bean, lives in Java classes that the routes refer to. |
| [XML DSL](../components/4.22.x/others/java-xml-io-dsl.md) | Routes as data in XML files (with a `<routes>` or `<camel>` root element), loaded at runtime without compiling, with an XML schema for the IDE. Teams used to XML. | It does not load classic Spring `<beans>` XML files: those need Spring XML. |
| [Spring XML](spring-xml-extensions.md) | Spring applications that already have their routes in a `<camelContext>` of a classic Spring XML file. | It needs Spring. For XML routes without Spring XML files, use the XML DSL. |

## More Than Routes

 
| DSL | Use it to |
| --- | --- |
| [Rest DSL](rest-dsl.md) | Define a REST service with its paths, in Java, XML or YAML. Each path calls a route. |
| [Rest DSL, contract first](rest-dsl-openapi.md) | Start from an OpenAPI specification, which has the paths already. You write a route for each operation. |
| [Annotations](bean-integration.md) | Receive and send messages in a Java class, such as with `@Consume` and `@Produce`, without a route. |
| [Route templates](route-template.md) | Write a route once, and create several routes from it with other parameters. |

## See Also

-   [Routes](routes.md): the parts and the options of a route
    
-   [CamelContext](camelcontext.md): what runs the routes
    
-   [Endpoint DSL](Endpoint-dsl.md): endpoints with code completion in Java, instead of URIs
    
-   [Type-Safe Builders](java-dsl-builders.md): components, data formats and languages in Java
    
-   [Java DSL Model Writer](java-dsl-model-writer.md): for tools that write routes as Java source code
    
-   [Route Diagram](route-diagram.md): a picture of your routes
    
-   [Route Reload](route-reload.md): change a route while Camel runs