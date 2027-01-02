# Routes

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A route takes messages from one place, does something with them, and sends them on. It has one input, `from`, and any number of steps, which run one after the other.

## Example

This route reads the files of a folder. An order that is not a test goes to a queue:

**Java**

```java
public class OrderRoute extends RouteBuilder {

    @Override
    public void configure() {
        from("file:inbox").routeId("orders")
            .filter().jq(".test != true")
                .to("jms:queue:orders")
            .end()
            .log("Done with ${file:name}");
    }
}
```

**XML**

```xml
<route id="orders">
    <from uri="file:inbox"/>
    <filter>
        <jq>.test != true</jq>
        <to uri="jms:queue:orders"/>
    </filter>
    <log message="Done with ${file:name}"/>
</route>
```

**YAML**

```yaml
- route:
    id: orders
    from:
      uri: file:inbox
      steps:
        - filter:
            expression:
              jq:
                expression: .test != true
            steps:
              - to:
                  uri: jms:queue:orders
        - log:
            message: "Done with ${file:name}"
```

The route, drawn by Camel:

![Diagram of the route: from file:inbox to a filter with jms:queue:orders in it, and then a log](_images/route-orders.png)

-   `file:inbox` and `jms:queue:orders` are [endpoints](endpoint.md). The first part is the [component](component.md).
    
-   `filter` is a step. There are many kinds of steps, the [Enterprise Integration Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md).
    
-   The same route can be written in [Java](java-dsl.md), [XML](../components/4.22.x/others/java-xml-io-dsl.md) or [YAML](../components/4.22.x/others/yaml-dsl.md), see [DSL](dsl.md).
    

## Id, Description and Note

**Java**

```java
from("file:inbox").routeId("orders")
    .routeDescription("Sends the orders of the shop to the warehouse")
    .routeNote("The folder is a network drive. Ask IT when it is away.")
    .to("jms:queue:orders");
```

**XML**

```xml
<route id="orders"
       description="Sends the orders of the shop to the warehouse"
       note="The folder is a network drive. Ask IT when it is away.">
    <from uri="file:inbox"/>
    <to uri="jms:queue:orders"/>
</route>
```

**YAML**

```yaml
- route:
    id: orders
    description: Sends the orders of the shop to the warehouse
    note: The folder is a network drive. Ask IT when it is away.
    from:
      uri: file:inbox
      steps:
        - to:
            uri: jms:queue:orders
```

-   Give each route an `id`. You see it in the log, in metrics and in tools, and you need it to stop a route or to test it. Without it, the routes are `route1`, `route2` and so on, and the numbers change when you add a route.
    
-   The `description` says what the route does, and the `note` is for the developers. Both change nothing when the route runs. Unlike a comment in the source, tools show them. Steps can have an `id`, a `description` and a `note`, too.
    

## Options of a Route

In Java, these are methods after `from`, such as `.autoStartup(false)`.

 
| Option | What it does |
| --- | --- |
| `autoStartup` | With `false`, the route does not start with Camel, see [below](#_starting_a_route_later) |
| `startupOrder` | A number: the lowest starts first, and stops last. See [Startup Order](configuring-route-startup-ordering-and-autostartup.md). |
| `precondition` | Leave out the route, see [below](#_route_precondition) |
| `group` | A name for routes that belong together, see [Route Group](route-group.md) |
| `routeConfigurationId` | The [Route Configuration](route-configuration.md) to use |
| `errorHandler`, `errorHandlerRef` | The [Error Handler](error-handler.md) of this route |
| `routePolicyRef` | Code that runs when the route starts or stops, or for each message. See [Route Policy](route-policy.md). |
| `shutdownRoute`, `shutdownRunningTask` | How the route stops, see [Graceful Shutdown](graceful-shutdown.md) |
| `streamCache` | Whether a stream can be read again, see [Stream Caching](stream-caching.md) |
| `messageHistory`, `trace`, `logMask` | What you see in the log, see [Tracing Messages](tracer.md) |
| `inputType`, `outputType` | The type of data of the route, see [Transformer](transformer.md) |
| `nodePrefixId` | A text before the ids of all steps |

## Leave Out a Route or a Step

  
| To leave out | Use | Then |
| --- | --- | --- |
| A step | `disabled` | The message goes on to the next step |
| A route | `precondition` | The route is not there, and cannot be started later |
| The start of a route | `autoStartup` | The route is there, and you can start it later |

Set them in `application.properties`, to have other values in a test or for one customer:

**Java**

```java
from("jms:queue:orders").routeId("partner")
    .precondition("{{partner.enabled}}")
    .to("bean:audit").disabled("{{audit.off}}")
    .to("http:partner.example.com/orders");
```

**XML**

```xml
<route id="partner" precondition="{{partner.enabled}}">
    <from uri="jms:queue:orders"/>
    <to uri="bean:audit" disabled="{{audit.off}}"/>
    <to uri="http:partner.example.com/orders"/>
</route>
```

**YAML**

```yaml
- route:
    id: partner
    precondition: "{{partner.enabled}}"
    from:
      uri: jms:queue:orders
      steps:
        - to:
            uri: bean:audit
            disabled: "{{audit.off}}"
        - to:
            uri: http:partner.example.com/orders
```

A `precondition` can also compare, in the [Simple](../components/4.22.x/languages/simple-language.md) language, such as `'{{format}}' == 'xml'`.

Camel reads them only once, at the start. To decide for each message, use a [Choice](../components/4.22.x/eips/choice-eip.md) or a [Filter](../components/4.22.x/eips/filter-eip.md).

## Which Routes Are Loaded

[Camel Main](camel-main.md), which the Camel CLI uses as well, finds the routes to load in two places: route files (YAML, XML, Java source, …​) in the directories of `camel.main.routesIncludePattern`, and `RouteBuilder` classes in the registry or found by the classpath scanning of `camel.main.basePackageScan`. These options select which files, classes and routes Camel loads and starts:

  
| Options | What they select | Pattern |
| --- | --- | --- |
| `camel.main.routesIncludePattern` `camel.main.routesExcludePattern` | The route files to load. The default include is `classpath:camel/*,classpath:camel-template/*,classpath:camel-rest/*`; use `file:` for files on the file system, such as `file:routes/*.camel.yaml`. | Ant-style path of the file |
| `camel.main.javaRoutesIncludePattern` `camel.main.javaRoutesExcludePattern` | The `RouteBuilder` classes to use, from the registry or from the classpath scanning, such as `com/mycompany/foo/*` for the classes of a package. | Ant-style path of the class name, with `/` instead of `.` |
| `camel.main.routeFilterIncludePattern` `camel.main.routeFilterExcludePattern` | The routes to add, once they are loaded: a route that is filtered out is not added at all. | Route id or endpoint URI of the route input |
| `camel.main.autoStartupExcludePattern` | The routes that are added, but not started when Camel starts. You can start them later (see [Starting a route later](#_starting_a_route_later)). | Route id or endpoint URI of the route input |

In each pair the exclude pattern takes precedence over the include pattern. Separate several patterns with a comma. A pattern on the route id or endpoint URI matches exactly, with a wildcard (`kafka*`) or as a regular expression.

For example, to load only the YAML routes of a directory, and not start the routes that consume from Kafka:

```properties
camel.main.routesIncludePattern = file:routes/*.camel.yaml
camel.main.autoStartupExcludePattern = kafka*
```

## Start a Route Later

A route with `autoStartup` set to `false` waits until you start it:

**Java**

```java
from("file:archive").routeId("import").autoStartup(false)
    .to("bean:importOrder");
```

**XML**

```xml
<route id="import" autoStartup="false">
    <from uri="file:archive"/>
    <to uri="bean:importOrder"/>
</route>
```

**YAML**

```yaml
- route:
    id: import
    autoStartup: false
    from:
      uri: file:archive
      steps:
        - to:
            uri: bean:importOrder
```

 
| Start it with | How |
| --- | --- |
| The command line | `camel cmd start-route --id=import` |
| Another route | `controlbus:route?routeId=import&action=start`, see [Control Bus](../components/4.22.x/controlbus-component.md) |
| Java | `camelContext.getRouteController().startRoute("import")`, see [Route Controller](route-controller.md) |

Each way can stop a route, too. In Java, `getRouteStatus("import")` says `Started` or `Stopped`. Do not start the consumer of a route by yourself, as the route then stays `Stopped`.

## Change Routes While Camel Runs

While you develop, `camel run --dev` loads a file again when you save it, see [Route Reload](route-reload.md). In Java, you can change routes with your own code:

_Java-only: add, replace and remove a route_

```java
// add a route: it starts right away
camelContext.addRoutes(new OrderRoute());

// replace the route with the same id
String yaml = """
    - route:
        id: orders
        from:
          uri: direct:new-orders
          steps:
            - to:
                uri: log:orders
    """;
Resource resource = ResourceHelper.fromString("orders.yaml", yaml);
PluginHelper.getRoutesLoader(camelContext).updateRoutes(resource);

// remove a route: stop it first
camelContext.getRouteController().stopRoute("orders");
boolean removed = camelContext.removeRoute("orders");
```

-   `updateRoutes` finds out the DSL from the end of the file name. YAML needs `camel-yaml-dsl`.
    
-   `removeRoute` returns `false`, without an error, when the route is not stopped or not there.
    
-   This changes the routes in this JVM only. When the application runs more than once, do it in each of them.
    

## Route Checksum and Revision

Each route has a _checksum_ of the route as written, which tools such as the Camel CLI, an IDE or an AI agent use to tell which routes changed between two runs of an application, or after a reload. The same route gives the same checksum in every run.

The checksum is a short hash (12 hex characters) of the whole route: its steps, their options and expressions, with property placeholders as written. It leaves out what does not change the route:

-   the ids Camel generates (a route or step with an id of its own keeps it in the checksum), also the node prefix that a route template or a Kamelet gives the routes it creates, and the id of a Kamelet route without one of its own: the same templated route has the same checksum each time it is created;
    
-   where the route is in its source: moving the route in its file, or adding a route above it, keeps its checksum;
    
-   the parts that route configurations add to every route (their `onException`, `intercept` and `onCompletion`): a change in a shared route configuration does not change every route. The `onException` of a route itself is part of it;
    
-   the secrets in endpoint URIs, such as a password written in the URI, which are masked as in the logs.
    

Each route also has a _revision_ in the running application: it is 1 when the route is added, and one more each time the route is added again with another checksum, such as when [route reloading](route-reload.md) changed it. A reload that brings the route back as it was keeps its revision. The revision follows the route id, and starts over when the application restarts: to compare two runs, compare the checksums. Camel keeps the revisions of the 10000 route ids used last.

The checksum and revision are on the `Route` (`getChecksum()` and `getRevision()`), on the route in JMX (the `Checksum` and `Revision` attributes), in the `route` developer console, and in the Camel CLI (`camel get route --checksum`). The `route-structure` and `route-dump` developer consoles have the checksum of each route, so the facts a tool keeps per line of a route know which version of the route they belong to. The Camel CLI gives the checksum of the routes of a source file without running it (`camel cmd route-structure orders.camel.yaml`): it is the one the route has when it runs.

The checksum needs `camel-xml-io` on the classpath, which comes with `camel-core`, `camel-management` and the Camel CLI connector. Without it the routes have no checksum, and no revision.

> **Note**
> The checksum covers the route, not the code it calls: changing a Java lambda in `.process(...)`, or a bean the route calls, does not change it. Neither does a property value the route uses, which is configuration, not another route, nor an object given to an endpoint DSL option, such as a `DataSource`, which is a bean. A route without an id of its own gets an id such as `route3`, which can move to another route when routes are added to or removed from its file: match such routes by their checksum.

## See Also

-   [Your First Integration](first-integration.md)
    
-   [Route Template](route-template.md), to create many routes that are almost the same
    
-   [Route Configuration](route-configuration.md), for the same error handling in many routes
    
-   [Visual Route Diagrams](route-diagram.md)
    
-   [Testing](testing.md)