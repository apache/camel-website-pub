# Java DSL

Apache Camel offers a Java-based DSL.

In the Java DSL you create a route by extending the `RouteBuilder` class, and implementing the `configure` method.

## Java DSL example

This is best illustrated by an example. In the code below we create a new class called `MyRouteBuilder` that extends the `org.apache.camel.builder.RouteBuilder` from Camel.

In the `configure` method the Java DSL is at our disposal.

_Java-only: defining a route with content-based routing using Java DSL_

```java
import org.apache.camel.builder.RouteBuilder;

/**
 * A Camel Java DSL Router
 */
public class MyRouteBuilder extends RouteBuilder {

    /**
     * Let's configure the Camel routing rules using Java code...
     */
    @Override
    public void configure() {

        // here is a sample which processes the input files
        // (leaving them in place - see the 'noop' flag)
        // then performs content based routing on the message using XPath
        from("file:src/data?noop=true")
            .choice()
                .when(xpath("/person/city = 'London'"))
                    .to("file:target/messages/uk")
                .otherwise()
                    .to("file:target/messages/others");
    }

}
```

In the `configure` method we can define Camel [Routes](routes.md).

In the example above we have a single route, which pickup files (the `from`).

_Java-only: the from endpoint that consumes files_

```java
from("file:src/data?noop=true")
```

Then we use the [Content-Based Router](../components/4.22.x/eips/choice-eip.md) EIP (the `choice`) to route the message whether the person is from London or not.

_Java-only: content-based router using choice and xpath_

```java
.choice()
    .when(xpath("/person/city = 'London'"))
        .to("file:target/messages/uk")
    .otherwise()
        .to("file:target/messages/others");
```

### How Camel finds your routes

 
| Runtime | `RouteBuilder` classes that are used |
| --- | --- |
| Camel CLI | The ones in the Java files that you give to `camel run`. |
| Camel Main | The ones in the packages of `camel.main.basePackageScan`, or the ones listed in `camel.main.routesBuilderClasses`. |
| Spring Boot | The ones that are beans, so annotate the class with `@Component`. |
| Quarkus | All of the application. No annotation is needed. |
| Plain `CamelContext` | The ones that you add with `context.addRoutes(new MyRouteBuilder())`. |

### Using Text Blocks for long URIs

If you have very long endpoint [uris](uris.md), then you can declare those in Java text blocks, instead of breaking a String into multiple added elements:

_Java-only: using text blocks for long endpoint URIs_

```java
    from("""
            debezium-postgres:customerEvents
            ?databasePassword={{myPassword}}
            &databaseDbname=myDB
            &databaseHostname=myHost
            &pollIntervalMs=2000
            &queryFetchSize=100
        """)
        .to("kafka:cheese");
```

### Routes using Java lambda style

Camel supports defining routes in Java DSL using Lambda style. This can be beneficial for microservices or serverless where you may want to quickly define a few routes.

For example, using lambda style you can define a Camel route that takes messages from Kafka and send to JMS in a single line of code:

_Java-only: defining a route using lambda style_

```java
rb -> rb.from("kafka:cheese").to("jms:queue:foo");
```

The lambda is returned by a method, as a `LambdaRouteBuilder`. Each one defines a single route. Camel finds the method by its annotation: `@BindToRegistry` with Camel Main, `@Bean` with Spring Boot, and `@Produces` with Quarkus. The Camel CLI does not find these methods, so use a `RouteBuilder` there.

_Java-only: registering a LambdaRouteBuilder with @BindToRegistry_

```java
@BindToRegistry
public class MyConfiguration {

    @BindToRegistry
    public LambdaRouteBuilder myRoute() {
        return rb -> rb.from("kafka:cheese?clientId=myClient&batching=true")
                            .to("jms:queue:foo");
    }
}
```

#### Lambda style with the Endpoint DSL

The [Endpoint DSL](Endpoint-dsl.md) can also be used as a lambda route builder with the `org.apache.camel.builder.endpoint.LambdaEndpointRouteBuilder` class from the `camel-endpointdsl` JAR. Camel does not discover it in the registry, as it does a `LambdaRouteBuilder`. Add it to the `CamelContext` with `EndpointRouteBuilder.addEndpointRoutes`:

_Java-only: using LambdaEndpointRouteBuilder with type-safe endpoint DSL_

```java
EndpointRouteBuilder.addEndpointRoutes(context,
    rb -> rb.from(rb.kafka("cheese").clientId("myClient").batching(true))
                .to(rb.jms("queue:foo")));
```

The `LambdaEndpointRouteBuilder` has _type safe_ endpoints, but the endpoint name must have the prefix of the instance name (`rb`). Notice above how to select the kafka endpoint:

_Java-only: using type-safe endpoint builder with prefix_

```java
rb.from(rb.kafka("cheese"))
```

With the regular `LambdaRouteBuilder` it’s just a `String` type, so the `rb` prefix is not needed anymore:

_Java-only: using string-based endpoint URI without prefix_

```java
rb.from("kafka:cheese")
```

On the other hand then the _type safe_ endpoint DSL allows your Java IDE to show available options which can be configured. In this example we have configured the clientId and batching options. This is of great help, as the Kafka component has 100+ options.

### The Java DSL under the hood

You can use Camel’s Java DSL in a way that almost looks like a DSL. For instance:

_Java-only: example of Camel’s Java DSL_

```java
RouteBuilder builder = new RouteBuilder() {
    public void configure() {
        from("queue:a")
            .filter(header("foo").isEqualTo("bar")).to("queue:b");

        from("queue:c")
            .choice()
                .when(header("foo").isEqualTo("bar")).to("queue:d")
                .when(header("foo").isEqualTo("cheese")).to("queue:e")
                .otherwise().to("queue:f");
    }
};

CamelContext myCamelContext = new DefaultCamelContext();
myCamelContext.addRoutes(builder);
```

The first line in the above example creates an object which is an instance of an anonymous subclass of `RouteBuilder` with the specified `configure()` method.

The `CamelContext.addRoutes(RoutesBuilder builder)` method calls `builder.addRoutesToCamelContext(this)`, so the `RouteBuilder` knows which `CamelContext` it is associated with, and then invokes `configure()`. The body of `configure()` invokes methods such as `from()`, `filter()`, `choice()`, `when()`, `isEqualTo()`, `otherwise()` and `to()`.

These methods do not create the endpoints and processors. They build the route _model_: `from(String uri)` returns a `RouteDefinition`, and `filter(Predicate predicate)` adds a `FilterDefinition` with the predicate built from the `header("foo").isEqualTo("bar")` expression. When Camel starts the routes, it creates the endpoints and the processors, such as a `FilterProcessor`, from this model.

### When values in configure() are computed

The `configure()` method runs once, when the routes are added to the `CamelContext`. Java code in the arguments of a DSL method also runs then, and its result is fixed. Every message gets the same value.

For example, these routes compute the value once:

_Java-only: values computed once, when the route is built_

```java
from("direct:a")
    .setHeader("time", simple(String.valueOf(System.currentTimeMillis())))
    .setBody(constant(new Foo()))
    .log(body().toString());
```

The `time` header has the same timestamp for every message, and every message gets the same `Foo` instance. The log message is the text `body`, as `body().toString()` is the name of the expression, not the message body.

To compute a value for each message, use a Simple function or a lambda that Camel calls for each message:

_Java-only: values computed for each message_

```java
from("direct:a")
    .setHeader("time", simple("${date:millis}"))
    .setBody(e -> new Foo())
    .log("${body}");
```

`setHeader(String, Supplier)` and `setBody(Function<Exchange, R>)` also take a lambda, such as `setHeader("time", () → System.currentTimeMillis())`.

## More Information

For more details see:

-   [DSL](dsl.md)
    
-   [Routes](routes.md),
    
-   [Processor](processor.md)
    
-   [Type-Safe Builders](java-dsl-builders.md) for endpoints, components, data formats and languages