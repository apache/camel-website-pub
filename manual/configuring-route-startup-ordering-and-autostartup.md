# Configuring Route Startup Order and Auto-startup

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

When Camel starts, it starts all routes, in the order in which they are defined. You can change both: which routes start, and in which order.

## Do Not Start a Route

A route with `autoStartup` set to `false` does not start with Camel. You start it later, when you need it:

**Java**

```java
from("activemq:queue:special").autoStartup(false)
  .to("file://backup");
```

**XML**

```xml
<route autoStartup="false">
   <from uri="activemq:queue:special"/>
   <to uri="file://backup"/>
</route>
```

**YAML**

```yaml
- route:
    autoStartup: false
    from:
      uri: activemq:queue:special
      steps:
        - to:
            uri: file://backup
```

 
| To not start | Use |
| --- | --- |
| One route | `autoStartup` on the route. It can be a property placeholder, such as `{{startBackup}}`, to decide it in the configuration. |
| The routes whose id matches a pattern | `camel.main.autoStartupExcludePattern = backup*` in `application.properties` |
| All routes | `camel.main.autoStartup = false` in `application.properties`, or `camelContext.setAutoStartup(false)`. No route starts then, also not one that has `autoStartup` set to `true`. |

### Start It Later

 
| From | How |
| --- | --- |
| The command line | `camel cmd start-route --id=backup` |
| A route | The [Control Bus](../components/4.22.x/controlbus-component.md): `controlbus:route?routeId=backup&action=start` |
| Java | `camelContext.getRouteController().startRoute("backup")`, or `startAllRoutes()` |
| JMX | `start` of the route, or `startAllRoutes` of the CamelContext. This needs `camel-management`. |

To start and stop a route at certain times, use a [route policy](route-policy.md).

## The Order of the Routes

Set `startupOrder` when a route needs another one that must run first. The lowest number starts first. Here, `seda:foo` can take messages before the route that sends them starts:

**Java**

```java
from("seda:foo").startupOrder(1)
    .to("mock:result");

from("direct:start").startupOrder(2)
    .to("seda:foo");
```

**XML**

```xml
<routes>
  <route startupOrder="1">
      <from uri="seda:foo"/>
      <to uri="mock:result"/>
  </route>
  <route startupOrder="2">
      <from uri="direct:start"/>
      <to uri="seda:foo"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    startupOrder: 1
    from:
      uri: seda:foo
      steps:
        - to:
            uri: mock:result
- route:
    startupOrder: 2
    from:
      uri: direct:start
      steps:
        - to:
            uri: seda:foo
```

Camel stops the routes in the reverse order, see [Graceful Shutdown](graceful-shutdown.md).

-   The numbers must be unique in the application. Otherwise, Camel does not start: `Route startup order clash`.
    
-   They do not have to follow each other: 100, 200 and 205 are fine, and leave space for more.
    
-   You only need a number for the routes where the order matters. The others get 1000, 1001 and so on, so they start after yours.
    

### Start a Route Last

To start a route after all those without a number, use a high one, from 10000:

**Java**

```java
from("direct:start").to("seda:foo");

from("seda:foo").startupOrder(1).to("mock:result");

from("direct:bar").startupOrder(12345).to("seda:bar");

from("seda:bar").to("mock:other");
```

**XML**

```xml
<routes>
      <route>
          <from uri="direct:start"/>
          <to uri="seda:foo"/>
      </route>
      <route startupOrder="1">
          <from uri="seda:foo"/>
          <to uri="mock:result"/>
      </route>
      <route startupOrder="12345">
          <from uri="direct:bar"/>
          <to uri="seda:bar"/>
      </route>
      <route>
          <from uri="seda:bar"/>
          <to uri="mock:other"/>
      </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: seda:foo
- route:
    startupOrder: 1
    from:
      uri: seda:foo
      steps:
        - to:
            uri: mock:result
- route:
    startupOrder: 12345
    from:
      uri: direct:bar
      steps:
        - to:
            uri: seda:bar
- route:
    from:
      uri: seda:bar
      steps:
        - to:
            uri: mock:other
```

These routes start in the order `seda:foo`, `direct:start`, `seda:bar`, `direct:bar`.

## See Also

-   [Route Controller](route-controller.md), for a route that cannot start
    
-   [Startup Condition](startup-condition.md), to wait for something before Camel starts any route
    
-   [Clustering](clustering.md), to run a route on only one of several instances