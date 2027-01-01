# Core Concepts and Architecture

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The following diagram shows a high-level view of the main concepts that make up Camel’s architecture.

![Routes written in a DSL are loaded into the CamelContext, which runs in Camel Main, Spring Boot or Quarkus. A route is a consumer, processors and a producer that connect to other systems, and the CamelContext holds the components, endpoints, type converters, languages, data formats and the registry.](_images/architecture-overview.svg)

At the center of the diagram is the _heart_ of Apache Camel, the [CamelContext](camelcontext.md). The `CamelContext` is the Camel runtime: it contains and holds everything together. It runs inside [Camel Main](camel-main.md), Spring Boot or Quarkus.

[Routes](routes.md) are defined using one of Camel’s [DSLs](dsl.md). [Processors](processor.md) are used to transform and manipulate messages during routing as well as to implement all the [EIP](../components/4.22.x/eips/enterprise-integration-patterns.md)s, which have corresponding names in the DSLs. [Components](component.md) are the extension points in Camel for adding connectivity to other systems. To expose these systems to the rest of Camel, components provide an [endpoint](endpoint.md) interface.

## Routes 101

You use Camel for integration, and a key concept in Camel is [routes](routes.md) which tells Camel how messages should be routed between systems.

A route has exactly one input [endpoint](endpoint.md), and 0, 1 or more output [endpoints](endpoint.md).

You use Camel [DSL](dsl.md) to _code_ the [routes](routes.md). For example the route below can be coded in [Java DSL](java-dsl.md), [XML DSL](../components/4.22.x/others/java-xml-io-dsl.md), or [YAML DSL](../components/4.22.x/others/yaml-dsl.md):

**Java**

```java
public class MyRoute extends RouteBuilder {

    public void configure() throws Exception {
        from("ftp:myserver/folder")
            .to("activemq:queue:cheese");
    }
}
```

**XML**

```xml
<route>
    <from uri="ftp:myserver/folder"/>
    <to uri="activemq:queue:cheese"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ftp:myserver/folder
      steps:
        - to:
            uri: activemq:queue:cheese
```

## The concepts

 
| Concept | What it is |
| --- | --- |
| [CamelContext](camelcontext.md) | The Camel runtime. It holds the routes, components and everything else, and starts and stops them. |
| [Component](component.md) | Connects Camel to one kind of system, such as Kafka or a file system, and creates the endpoints for it. |
| [Endpoint](endpoint.md) | One place to read messages from or send them to, such as a topic or a directory. A [URI](endpoint.md) describes it. |
| [Exchange](exchange.md) | The message that travels through a route, with its body, headers, properties and variables, and the exception when a step fails. The [exchange pattern](exchange-pattern.md) says whether the sender waits for a reply. |
| [Processor](processor.md) | A step of a route. The EIPs are processors, and you can write your own in Java. |
| [Registry](registry.md) | Where Camel looks up beans, such as a `DataSource`. On Spring Boot and Quarkus, it finds the beans of the application. |

## Where to go next

-   [Routes and DSLs](dsl.md): write routes.
    
-   [Messages and Data Transformation](message-transformation.md): change what is in a message.
    
-   [Error Handling](error-handler.md): what happens when a step fails.
    
-   [Runtimes and Deployment](runtimes-and-deployment.md): where Camel runs.