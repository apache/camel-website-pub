# Java DSL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With the Java DSL, you write routes as Java code. Your IDE completes the steps and shows mistakes while you type, and you can call your own Java classes and lambdas from a route.

## Example

A class that extends `RouteBuilder` has the routes in its method `configure`. This one reads XML files from the folder `inbox`, and sorts them by city:

_Java-only: a RouteBuilder with one route_

```java
import org.apache.camel.builder.RouteBuilder;

public class MyRouteBuilder extends RouteBuilder {

    @Override
    public void configure() {
        from("file:inbox?noop=true") (1)
            .choice() (2)
                .when(xpath("/person/city = 'London'")) (3)
                    .to("file:outbox/uk")
                .otherwise()
                    .to("file:outbox/others");
    }
}
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Each route starts with <code>from</code> and the <a href="endpoint.html" class="xref page">URI</a> of an endpoint. With <code>noop=true</code>, the files stay in the folder.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>Then the steps follow, such as a <a href="../components/4.22.x/eips/choice-eip.html" class="xref page">Choice</a>.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td><code>xpath</code> makes a condition. There is such a method for each <a href="languages.html" class="xref page">language</a>, and <code>header("city")</code> and <code>body()</code> for the parts of the message.</td></tr></tbody></table>

Save it as `MyRouteBuilder.java`, and run it with the [Camel CLI](camel-jbang.md):

```bash
camel run MyRouteBuilder.java
```

A class can have many routes. Write one `from` after the other.

## How Camel Finds Your Routes

 
| Runtime | `RouteBuilder` classes that are used |
| --- | --- |
| Camel CLI | The ones in the Java files that you give to `camel run` |
| Camel Main | The ones in the packages of `camel.main.basePackageScan`, or the ones listed in `camel.main.routesBuilderClasses` |
| Spring Boot | The ones that are beans, so annotate the class with `@Component` |
| Quarkus | All of the application, without an annotation |
| Plain `CamelContext` | The ones that you add with `context.addRoutes(new MyRouteBuilder())` |

## Values That Are the Same for Every Message

This is a common mistake. `configure` runs **once**, when the application starts. It does not run for each message, it only describes the route. So all Java code in the arguments runs once, too:

_Java-only: wrong, every message gets the same time and the same object_

```java
from("direct:a")
    .setHeader("time", constant(System.currentTimeMillis()))
    .setBody(constant(new Order()));
```

For a new value per message, use a [Simple](../components/4.22.x/languages/simple-language.md) function or a lambda:

_Java-only: right, each message gets its own time and its own object_

```java
from("direct:a")
    .setHeader("time", simple("${date:millis}"))
    .setBody(e -> new Order());
```

For the same reason, a Java `if` in `configure` decides which steps the route has, and not where a message goes. For that, use `choice`.

## Long URIs

Write a URI with many options as a text block. Camel removes the line breaks and the spaces around them:

_Java-only: a text block for a long URI_

```java
from("""
        debezium-postgres:customerEvents
        ?databasePassword={{myPassword}}
        &databaseDbname=myDB
        &databaseHostname=myHost
        &pollIntervalMs=2000
        &queryFetchSize=100
    """)
    .to("kafka:customers");
```

Or use the [Endpoint DSL](Endpoint-dsl.md), which has a method for each option.

## A Route as a Lambda

For a short route, you do not need a class of its own. A method returns it as a `LambdaRouteBuilder`, with one route each:

_Java-only: a route as a lambda_

```java
@BindToRegistry
public class MyConfiguration {

    @BindToRegistry
    public LambdaRouteBuilder orders() {
        return rb -> rb.from("kafka:orders").to("jms:queue:orders");
    }
}
```

Camel finds the method by its annotation: `@BindToRegistry` with Camel Main, `@Bean` with Spring Boot, and `@Produces` with Quarkus. The Camel CLI does not find these methods, so use a `RouteBuilder` there.

### With the Endpoint DSL

With the [Endpoint DSL](Endpoint-dsl.md), the lambda is a `LambdaEndpointRouteBuilder`. Camel does not find it in the [Registry](registry.md), so add it yourself:

_Java-only: a lambda with the Endpoint DSL_

```java
EndpointRouteBuilder.addEndpointRoutes(context,
    rb -> rb.from(rb.kafka("orders").clientId("myClient").batching(true))
            .to(rb.jms("queue:orders")));
```

## How It Works

The methods of the DSL do not process anything. They build a description of the route, which is called the _model_: `from` returns a `RouteDefinition`, and `filter` adds a `FilterDefinition` to it. When a route starts, Camel makes the endpoints and the processors from the model.

The [YAML DSL](../components/4.22.x/others/yaml-dsl.md) and the [XML DSL](../components/4.22.x/others/java-xml-io-dsl.md) build the same model. So all DSLs have the same steps, and run equally fast.

## See Also

-   [Type-Safe Builders](java-dsl-builders.md) for endpoints, components, data formats and languages
    
-   [Processor](processor.md), for your own Java code in a route
    
-   [Routes](routes.md)
    
-   [All DSLs](dsl.md)