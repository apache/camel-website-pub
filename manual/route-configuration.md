# Route Configuration

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A route configuration has what routes have in common, such as their error handling. You write it once, and it applies to all routes of the application, or to the routes that select it. It can be in another file than the routes, in another DSL, or in a JAR that several applications use.

It can have:

-   an [Error Handler](error-handler.md)
    
-   [onException](exception-clause.md)
    
-   [onCompletion](oncompletion.md)
    
-   [intercept, interceptFrom and interceptSendToEndpoint](../components/4.22.x/eips/intercept.md)
    
-   [transacted](../components/4.22.x/eips/transactional-client.md)
    

## Example

The first configuration has no id: it is the _default_, for all routes that do not select one. The second one has the id `retryError`:

![Two route configurations and two routes. The configuration without an id is the default: the route cheese does not select a configuration, so it gets the default one and logs the error. The configuration with the id retryError is for the routes that select it: the route beer has routeConfigurationId retryError, so it tries five more times and then fails.](_images/route-configuration.svg)

**Java**

```java
public class ErrorHandling extends RouteConfigurationBuilder {

    @Override
    public void configuration() {
        routeConfiguration()
            .onException(Exception.class).handled(true)
                .log("WARN: ${exception.message}");

        routeConfiguration("retryError")
            .onException(Exception.class).maximumRedeliveries(5);
    }
}
```

**XML**

```xml
<camel>
    <routeConfiguration>
        <onException>
            <exception>java.lang.Exception</exception>
            <handled><constant>true</constant></handled>
            <log message="WARN: ${exception.message}"/>
        </onException>
    </routeConfiguration>

    <routeConfiguration id="retryError">
        <onException>
            <exception>java.lang.Exception</exception>
            <redeliveryPolicy maximumRedeliveries="5"/>
        </onException>
    </routeConfiguration>
</camel>
```

**YAML**

```yaml
- routeConfiguration:
    onException:
      - onException:
          exception:
            - java.lang.Exception
          handled:
            constant:
              expression: "true"
          steps:
            - log:
                message: "WARN: ${exception.message}"

- routeConfiguration:
    id: retryError
    onException:
      - onException:
          exception:
            - java.lang.Exception
          redeliveryPolicy:
            maximumRedeliveries: 5
```

The first of these routes gets the default configuration, and logs an error. The second one selects `retryError`: it tries to send the message five more times, and then fails.

**Java**

```java
from("file:cheese").routeId("cheese")
    .to("kafka:cheese");

from("file:beer").routeId("beer")
    .routeConfigurationId("retryError")
    .to("jms:beer");
```

**XML**

```xml
<camel>
    <route id="cheese">
        <from uri="file:cheese"/>
        <to uri="kafka:cheese"/>
    </route>

    <route id="beer" routeConfigurationId="retryError">
        <from uri="file:beer"/>
        <to uri="jms:beer"/>
    </route>
</camel>
```

**YAML**

```yaml
- route:
    id: cheese
    from:
      uri: file:cheese
      steps:
        - to:
            uri: kafka:cheese

- route:
    id: beer
    routeConfigurationId: retryError
    from:
      uri: file:beer
      steps:
        - to:
            uri: jms:beer
```

The Camel CLI finds the configuration in any of the files that you run, and Spring Boot and Quarkus find a `RouteConfigurationBuilder` as they find a `RouteBuilder`. In plain Java, add it with `camelContext.addRoutes(new ErrorHandling())`, before the routes.

> **Note**
> In Java, the method is `configuration()` and not `configure()`. For the [Endpoint DSL](Endpoint-dsl.md), extend `EndpointRouteConfigurationBuilder` from `camel-endpointdsl`.

## Select Configurations

 
| `routeConfigurationId` | The route gets |
| --- | --- |
| not set | All configurations without an id |
| `retryError` | The one with this id |
| `retryError,audit` | Both of them |
| `java*` | All whose id starts with `java` |
| `.*error.*` | All whose id matches the regular expression |
> **Important**
> A route that selects a configuration does not get the default one, also not when the id matches _nothing_: a route with a typo in it has no error handling from any configuration. Camel logs a WARN at startup for each id or pattern of a route that matches no route configuration, so that a typo is seen then and not when the first message fails. It is a warning and not a failure, as the configuration can be optional, or have a precondition that is not met. See [Check Which Ones Are Used](#_logging_summary) for how to check which configurations a route got.

## When the Route Has Its Own

A route can also have an error handler or an `onException` of its own, or get them from its `RouteBuilder`. This is what is used:

 
|  | What the route uses |
| --- | --- |
| `onException` | The one with the class that is closest to the exception, wherever it is. When two have the same class: the one of the route, then the one of the route configuration, then the one of the `RouteBuilder`. With several configurations, the last one wins. |
| Error handler | The one of the route, then the one of the `RouteBuilder` or of the top of the YAML file, then the one of the route configuration |
| `onCompletion` | The ones of the route. Without any, all the ones of the route configurations _and_ of the `RouteBuilder` |
| `transacted` | The one of the route, then the one of the last route configuration that has it |

So a route with `onException(Exception.class)` does not turn off an `onException(IOException.class)` in the route configuration: for an `IOException`, the one in the configuration is still used.

## Transactions

Since Camel 4.25, a route configuration can also make its routes transacted:

**Java**

```java
public class Transactions extends RouteConfigurationBuilder {

    @Override
    public void configuration() {
        routeConfiguration("tx")
            .transacted("PROPAGATION_REQUIRED");
    }
}
```

**XML**

```xml
<routeConfiguration id="tx">
    <transacted ref="PROPAGATION_REQUIRED"/>
</routeConfiguration>
```

**YAML**

```yaml
- routeConfiguration:
    id: tx
    transacted:
      ref: PROPAGATION_REQUIRED
```

The routes with `routeConfigurationId("tx")` then run in a transaction, as if they started with `.transacted("PROPAGATION_REQUIRED")`. The settings are those of the [Transactional Client](../components/4.22.x/eips/transactional-client.md).

The `transacted` of a route configuration only holds settings: it cannot have steps of its own, as it wraps the steps of the routes it applies to. The rules are:

-   A route that has a `transacted` of its own keeps it, and the one of the route configuration is not used.
    
-   When several route configurations of a route have a `transacted`, the last one is used, as for the error handler.
    
-   Each route gets its own copy of the `transacted`, without the id set on the `transacted` of the route configuration, so the node ids stay unique.
    
-   Routes from the Rest DSL and routes of a Kamelet do not get the `transacted`. The route that the Rest DSL calls (for example `to("direct:hello")`) gets it, and so does the route that uses the Kamelet. When the Rest DSL inlines that route (the default), the rest route gets it with the inlined steps. For a route that starts from a Kamelet (`from("kamelet:...")`), the steps of the Kamelet itself are not wrapped. A rest verb that calls an endpoint that is not a route (for example `to("bean:...")` or `to("jms:...")`) runs without the `transacted`.
    

> **Important**
> A route configuration without an id applies to every route that does not select a route configuration of its own. With a `transacted`, that includes the routes that the Rest DSL calls (or inlines), and the routes that use a Kamelet. Give such a route configuration an id, and select it with `routeConfigurationId` on the routes that need it.

## Share Between Applications

Put the route configurations that all your applications should use in a JAR, and add it as a dependency. The routes and the configurations do not have to use the same language: YAML routes can use a configuration that is written in Java.

With classic Spring XML, they can also be in a `<routeConfigurationContext>`, see [Spring XML](spring-xml-extensions.md#_route_configurations).

## Turn On with a Property

With a precondition, a configuration is only used when a property is `true`, for example only in production. Camel evaluates it once, when it starts:

**Java**

```java
routeConfiguration().precondition("{{activate}}")
    .onException(IllegalArgumentException.class)
    .handled(true)
    .log("WARN: ${exception.message}");
```

**XML**

```xml
<routeConfiguration precondition="{{activate}}">
    <onException>
        <exception>java.lang.IllegalArgumentException</exception>
        <handled>
            <constant>true</constant>
        </handled>
        <log message="XML WARN: ${exception.message}"/>
    </onException>
</routeConfiguration>
```

**YAML**

```yaml
- routeConfiguration:
    precondition: "{{activate}}"
    onException:
    - onException:
        exception:
          - "java.lang.IllegalArgumentException"
        handled:
          constant:
            expression: "true"
        steps:
          - log:
              message: "YAML WARN ${exception.message}"
```

## Check Which Ones Are Used

Camel logs which configurations each route got, when you set in `application.properties`:

```properties
camel.main.startup-summary-level = verbose
```

The log then has a list like this one. A route that is not in the list gets no route configuration at all:

```text
Routes configuration:
    cheese (<default>)
    beer (retryError)
```

## See Also

-   [Complete example with Camel Main](https://github.com/apache/camel-examples/tree/main/routes-configuration)
    
-   [Complete example with Spring Boot](https://github.com/apache/camel-spring-boot-examples/tree/main/routes-configuration)