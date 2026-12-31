# Routes

In Apache Camel, a _route_ is a set of processing steps that are applied to a message as it travels from a source to a destination. A route typically consists of a series of processing steps that are connected in a linear sequence.

A Camel _route_ is where the integration flow is defined. For example, you can write a Camel route to specify how two systems can be integrated. You can also specify how the data can be manipulated, routed, or mediated between the systems.

The routes are typically defined using a simple, declarative syntax that is easy to read and understand. Camel supports _coding_ routes in different [DSLs](dsl.md) of your choice.

For instance, you could write a _route_ to consume files from an FTP server and send them to an [ActiveMQ](http://activemq.apache.org) messaging system. A _route_ to do so, would look like this:

**Java**

```java
from("ftp:myserver/folder")
  .to("activemq:queue:cheese");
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

## Naming routes

You can assign names to your routes using the route id (`routeId` in Java DSL):

**Java**

In Java DSL you use `routeId` to declare the name/id of the route.

```java
from("ftp:myserver/folder").routeId("myRoute")
  .to("activemq:queue:cheese");
```

**XML**

In XML DSL you use `id` in the `<route>` element to declare the name/id of the route.

```xml
<route id="myRoute">
  <from uri="ftp:myserver/folder"/>
  <to uri="activemq:queue:cheese"/>
</route>
```

**YAML**

In YAML DSL you use `id` in the `- route` node to declare the name/id of the route.

```yaml
- route:
    id: myRoute
    from:
      uri: ftp:myserver/folder
      steps:
        - to:
            uri: activemq:queue:cheese
```

## Route Description and Notes

You can add a description to your routes, for example to provide a short human summary of what the route does.

**Java**

```java
from("ftp:myserver/folder").routeDescription("Routes files from the FTP server to internal messaging system")
  .to("activemq:queue:cheese");
```

**XML**

```xml
<route description="Routes files from the FTP server to internal messaging system">
  <from uri="ftp:myserver/folder"/>
  <to uri="activemq:queue:cheese"/>
</route>
```

**YAML**

```yaml
- route:
    description: "Routes files from the FTP server to internal messaging system"
    from:
      uri: ftp:myserver/folder
      steps:
        - to:
            uri: activemq:queue:cheese
```

A note on the other hand is like a _code comments_ for developers or some other kind of information you want to keep. Both the notes and descriptions has no impact at runtime but are read-only information.

**Java**

```java
from("ftp:myserver/folder").routeDescription("Routes files from the FTP server to internal messaging system")
    .routeNote("The FTP server can be offline from time to time, and if so then just restart Camel")
  .to("activemq:queue:cheese");
```

**XML**

```xml
<route description="Routes files from the FTP server to internal messaging system"
       note="The FTP server can be offline from time to time, and if so then just restart Camel">
  <from uri="ftp:myserver/folder"/>
  <to uri="activemq:queue:cheese"/>
</route>
```

**YAML**

```yaml
- route:
    description: "Routes files from the FTP server to internal messaging system"
    note: "The FTP server can be offline from time to time, and if so then just restart Camel"
    from:
      uri: ftp:myserver/folder
      steps:
        - to:
            uri: activemq:queue:cheese
```

> **Tip**
> You can also add description and notes to EIP patterns

## Writing Routes in Java using the Java DSL

You can create a route using the Java language by extending the [`RouteBuilder` class](java-dsl.md), and implementing the `configure` method.

Here’s an example:

_Java-only: anonymous RouteBuilder class_

```java
RouteBuilder builder = new RouteBuilder() {
    public void configure() {
        from("direct:a").to("direct:b");
    }
};
```

The code above is an anonymous class, and it’s more common to create your own class when using Java DSL for example we can create a class called `MyRoute` which then implements the route as follows:

_Java-only: named RouteBuilder class_

```java
import org.apache.camel.builder.RouteBuilder;

public class MyRoute extends RouteBuilder {

    @Override
    public void configure() {
        from("direct:a").to("direct:b");
    }

}
```

As you can see from the code snippet above, Camel uses [URIs](uris.md) to wire endpoints together.

We refer to this way of writing route as using the [Java DSL](java-dsl.md).

## Route Precondition

The routes can be included or not according to the result of a test. You can express the condition for the tests using the simple language. Camel evaluates this condition only once during the initialization phase.

> **Note**
> When a route is not included due to precondition, then the route is skipped by Camel, and it’s not possible to include the route later during runtime. If you want to include the route, but not start the route, then you can set `autoStartup=false` on the route. Which allows to start the route later during runtime.

Here’s an example that includes the route only if the parameter `format` has been set to `xml`:

**Java**

```java
from("direct:in").precondition("'{{format}}' == 'xml'")
   .unmarshal().jaxb()
   .to("direct:out");
```

**XML**

```xml
<route precondition="'{{format}}' == 'xml'">
  <from uri="direct:in"/>
  <unmarshal><jaxb contextPath="com.foo.model"/></unmarshal>
  <to uri="direct:out"/>
</route>
```

**YAML**

```yaml
- route:
    precondition: "'{{format}}' == 'xml'"
    from:
      uri: "direct:in"
      steps:
        - unmarshal:
            jaxb:
              contextPath: com.foo.model
        - to:
            uri: direct:out
```

## Leaving out a step, and notes on a step

Each step of a route has the options `disabled` and `note`:

**Java**

```java
from("jms:orders")
    .to("sql:insert into audit (body) values (:#${body})").note("The audit team needs this")
    .to("http:partner.example.com/orders").disabled("{{partner.off}}")
    .to("jms:done");
```

**XML**

```xml
<route>
  <from uri="jms:orders"/>
  <to uri="sql:insert into audit (body) values (:#${body})" note="The audit team needs this"/>
  <to uri="http:partner.example.com/orders" disabled="{{partner.off}}"/>
  <to uri="jms:done"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:orders
      steps:
        - to:
            uri: sql:insert into audit (body) values (:#${body})
            note: The audit team needs this
        - to:
            uri: http:partner.example.com/orders
            disabled: "{{partner.off}}"
        - to:
            uri: jms:done
```

With `partner.off=true` in `application.properties`, the application starts without this step. The value is read once, at the start. To decide for each message, use a [Choice](../components/4.22.x/eips/choice-eip.md).

 
| To leave out | Use |
| --- | --- |
| One step | `disabled` |
| A route | `precondition`, see above |
| The start of a route, to start it later | [`autoStartup`](configuring-route-startup-ordering-and-autostartup.md) |

A `note` changes nothing at runtime. It is for those who read the route. Unlike a comment in the source, tools can show it, and `camel cmd route-dump` prints it.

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
> The checksum covers the route, not the code it calls: changing a Java lambda in `.process(…​)`, or a bean the route calls, does not change it. Neither does a property value the route uses, which is configuration, not another route, nor an object given to an endpoint DSL option, such as a `DataSource`, which is a bean. A route without an id of its own gets an id such as `route3`, which can move to another route when routes are added to or removed from its file: match such routes by their checksum.

## Loading and filtering routes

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

## Managing routes at runtime

You can add, update, stop, start and remove routes while Camel is running. The routes belong to the `CamelContext` of one JVM. When you run several instances of an application, change the routes in each instance.

### Adding routes

Add routes with `addRoutes`, also after Camel has started. When Camel runs, the new routes start right away:

```java
camelContext.addRoutes(new RouteBuilder() {
    @Override
    public void configure() {
        from("direct:orders").routeId("orders")
            .to("log:orders");
    }
});
```

### Updating routes

`updateRoutes` of the `RoutesLoader` loads routes from a resource, such as a YAML or XML DSL file. A route with the id of an existing route replaces it: Camel stops and removes the old route, and starts the new one. You can create the resource from a `String` with `ResourceHelper.fromString`. The file extension of its location selects the DSL, so the YAML DSL needs `camel-yaml-dsl` on the classpath:

```java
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
```

This is also how to change the `from` endpoint of a route: load the route again with the same id. In Java, stop and remove the route, then add the new route.

### Removing routes

A route must be stopped before it can be removed. `removeRoute` does not throw an exception for a route that is not stopped: it returns `false` and leaves the route as it was. It also returns `false` when there is no route with that id.

```java
camelContext.getRouteController().stopRoute("orders");
boolean removed = camelContext.removeRoute("orders");
```

### Starting a route later

A route with `autoStartup` set to `false` does not start with Camel:

**Java**

```java
from("file:inbox").routeId("import").autoStartup(false)
    .to("log:import");
```

**XML**

```xml
<route id="import" autoStartup="false">
    <from uri="file:inbox"/>
    <to uri="log:import"/>
</route>
```

**YAML**

```yaml
- route:
    id: import
    autoStartup: false
    from:
      uri: file:inbox
      steps:
        - to:
            uri: log:import
```

You can start it, and stop it again, in several ways:

-   From Java, with the [Route Controller](route-controller.md): `camelContext.getRouteController().startRoute("import")`.
    
-   From a route, with the [Control Bus](../components/4.22.x/controlbus-component.md): `controlbus:route?routeId=import&action=start`.
    
-   From the command line, with the [Camel CLI](camel-jbang.md): `camel cmd start-route --id=import`.
    

`camelContext.getRouteController().getRouteStatus("import")` returns the status of the route, such as `Started` or `Stopped`. Start a route with one of the ways above, and not by starting its consumer (`route.getConsumer()`) yourself: the route then stays `Stopped`.

## More Information

Check the [list of supported languages](dsl.md) that you can use for writing Camel routes.