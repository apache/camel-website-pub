# JMX

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With JMX, you look into a running application: how many messages a route has handled, how long each step takes, and what failed. You can also control it, such as stop and start a route.

> **Tip**
> For dashboards and alerts, use the metrics of [Observability](observability.md) instead. To look into an application from the terminal, use the [Camel CLI](camel-jbang-managing.md).

## Look into an Application

With Camel CLI, this opens the web console Hawtio for the running application `shop`:

```bash
$ camel hawtio shop
```

Or use JConsole, which comes with the JDK. Start `jconsole`, choose the application, and open the tab `MBeans`. The objects of Camel are under `org.apache.camel`.

In a project, add `camel-management` for this. With Spring Boot, it is `camel-management-starter`. Camel CLI has it already.

Each object is an _MBean_ with a name such as this one, for the route `orders` of the application `shop`:

```text
org.apache.camel:context=shop,type=routes,name="orders"
```

 
| `type` | What you can see and do |
| --- | --- |
| `context` | All messages of the application, its uptime and version; stop, start, send a message. See [all attributes](https://www.javadoc.io/doc/org.apache.camel/camel-management-api/latest/org/apache/camel/api/management/mbean/ManagedCamelContextMBean.html). |
| `routes` | The messages and times of a route, its state; stop, start, suspend, and print the route as XML, YAML or Java. See [all attributes](https://www.javadoc.io/doc/org.apache.camel/camel-management-api/latest/org/apache/camel/api/management/mbean/ManagedRouteMBean.html). |
| `processors` | The same for each step of a route. See [all attributes](https://www.javadoc.io/doc/org.apache.camel/camel-management-api/latest/org/apache/camel/api/management/mbean/ManagedProcessorMBean.html). |
| `endpoints` | The URI; for some, such as `seda`, also the messages that wait. See [all attributes](https://www.javadoc.io/doc/org.apache.camel/camel-management-api/latest/org/apache/camel/api/management/mbean/ManagedEndpointMBean.html). |
| `consumers`, `producers` | Their state; for a consumer that polls, also its delay and last error |
| `threadpools` | The size of a pool, and how many threads are busy. See [Threading Model](threading-model.md). |
| `components`, `dataformats` | Their name and state |
| `health`, `tracer`, `services`, `eventnotifiers` | Parts of Camel, such as the [tracer](tracer.md) and the [inflight messages](inflight-exchanges.md) |

These are the numbers that you need the most. The application, each route and each step have them:

 
| Attribute | What it is |
| --- | --- |
| `ExchangesTotal` | All messages that are done |
| `ExchangesCompleted`, `ExchangesFailed` | The ones that went well, and that failed |
| `ExchangesInflight` | The ones that are in the route now |
| `MeanProcessingTime`, `MinProcessingTime`, `MaxProcessingTime` | How long a message takes, in milliseconds |
| `LastExchangeFailureTimestamp` | When the last one failed |
| `State` | `Started`, `Stopped` or `Suspended` |

The operation `reset` sets the numbers back to zero.

## Over HTTP with Jolokia

Jolokia gives you JMX as JSON over HTTP, so scripts and other tools can use it. With Camel CLI:

```bash
$ camel jolokia shop
Started Jolokia for PID 1324831
http://127.0.0.1:8778/jolokia
```

How many orders are done?

```bash
$ URL=http://localhost:8778/jolokia
$ ROUTE='org.apache.camel:context=shop,type=routes,name=%22orders%22'

$ curl "$URL/read/$ROUTE/ExchangesCompleted"
{"request":{...},"value":32,"status":200,"timestamp":1798694204}
```

Which routes are there? Then stop one. `stop` has more than one form, so say which one with `()`:

```bash
$ curl "$URL/search/org.apache.camel:type=routes,*"

$ curl "$URL/exec/$ROUTE/stop()"
```

For an application that you start with `java`, add the [Jolokia agent](https://jolokia.org/reference/html/manual/agents.html#agents-jvm):

```bash
$ java -javaagent:jolokia-agent-jvm-javaagent.jar=host=127.0.0.1,port=8778 -jar shop.jar
```

With Camel Main, the [embedded HTTP server](../components/next/others/platform-http-main.md) can also serve it, on `/observe/jolokia`.

## From Another Machine

> **Warning**
> Who can use JMX can stop your routes, send messages, and do more than that in the JVM. Never open it, or Jolokia, to a network without a login and TLS.

A safe way is to leave it on `localhost`, and to go there through a tunnel, such as `ssh -L 8778:localhost:8778 server`, or `kubectl port-forward` for a pod.

To open JMX itself, use the options of the JVM for a port, password and TLS, see [Monitoring and Management Using JMX](https://docs.oracle.com/en/java/javase/21/management/monitoring-and-management-using-jmx-technology.html) of the JDK. For Jolokia, see [its security options](https://jolokia.org/reference/html/manual/security.html).

## Which Statistics

Set what Camel measures:

```properties
camel.main.jmx-management-statistics-level = Extended
```

 
| Level | What it measures |
| --- | --- |
| `Default` | The application, the routes and each step |
| `Extended` | More: the [percentiles](#_processing_time_percentiles), how much each endpoint is used, and the errors that a `doCatch` caught |
| `RoutesOnly` | The application and the routes, not the steps |
| `Off` | Nothing. The counters stay at `0`. |

In Java, before the application starts:

_Java-only: statistics for the routes only_

```java
context.getManagementStrategy().getManagementAgent()
    .setStatisticsLevel(ManagementStatisticsLevel.RoutesOnly);
```

> **Note**
> `camel run` uses the `dev` profile, which sets `Extended`, and also turns on the load below. In production you do not have these numbers until you set them.

### Processing Time Percentiles

The mean time hides the slow messages. With `Extended`, you also see the percentiles of the last 1024 messages, in milliseconds:

 
| Attribute | What it is |
| --- | --- |
| `ProcessingTimeP50` | Half of the messages are faster than this |
| `ProcessingTimeP95` | 95 of 100 messages are faster |
| `ProcessingTimeP99` | 99 of 100 messages are faster |

With the other levels, they are `-1`.

### Load and Throughput

These numbers need a thread that measures every second, so they are off by default:

```properties
camel.main.load-statistics-enabled = true
```

  
| Attribute | Where | What it is |
| --- | --- | --- |
| `Load01`, `Load05`, `Load15` | Application, routes | How many messages were in the route at the same time, as the average of 1, 5 and 15 minutes. It is like the load of a Unix system. |
| `Throughput` | Application, routes, steps | Messages in a second. It is an average that follows the last minute. |

They need a statistics level other than `Off`. For the size of the messages, see [Message Size](message-size.md).

## Your Own Attributes

You can add attributes and operations to your own classes. Then you see and change them while the application runs:

_Java-only: a bean with an attribute and an operation_

```java
@BindToRegistry("discount")
@ManagedResource(description = "The discount on all orders")
public class Discount {

    private volatile int percent = 10;

    @ManagedAttribute(description = "The discount in percent")
    public int getPercent() {
        return percent;
    }

    @ManagedAttribute(description = "The discount in percent")
    public void setPercent(int percent) {
        this.percent = percent;
    }

    @ManagedOperation(description = "Gives no discount")
    public void reset() {
        percent = 0;
    }

    public int price(int price) {
        return price - price * percent / 100;
    }
}
```

The annotations are in the package `org.apache.camel.api.management` of `camel-management-api`. Use the bean in a route, and give the step an id, as this is the name of the MBean:

**Java**

```java
from("direct:price")
    .bean("discount", "price").id("discount");
```

**XML**

```xml
<route>
    <from uri="direct:price"/>
    <bean id="discount" ref="discount" method="price"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - bean:
            id: discount
            ref: discount
            method: price
```

You find it as `type=processors,name="discount"`, with the statistics of the step and your attribute `Percent`. It works the same for a `Processor` of your own.

## Passwords

Camel hides passwords in the names and attributes, such as `ftp://user@localhost/in?password=xxxxxx`.

For an attribute of your own that can have a URI with a password, add `mask`:

_Java-only: hide the password in the URI_

```java
@ManagedAttribute(description = "Where the orders go", mask = true)
public String getTarget() {
    return target;
}
```

This is for URIs with options such as `password`. Do not make an attribute of a password alone.

## Which Objects

Each MBean takes memory. With many routes, you can have fewer:

```properties
camel.main.jmx-management-m-beans-level = RoutesOnly
```

 
| Level | What you see |
| --- | --- |
| `Default` | Everything |
| `RoutesOnly` | Everything but the steps |
| `ContextOnly` | The application only |

### Routes that Are Added Later

  
| Option | Default | What it does |
| --- | --- | --- |
| `registerNewRoutes` | `true` | Routes that you add after the start get MBeans too. Turn it off when you add and remove routes all the time. |
| `registerRoutesCreateByTemplate` | `true` | The same for routes from a [route template](route-template.md) |
| `registerRoutesCreateByKamelet` | `false` | The same for the routes inside a [Kamelet](../components/4.22.x/kamelet-component.md). You see a Kamelet as one step. |
| `registerAlways` | `false` | Also objects that are made while a route runs, such as the endpoints of a [Recipient List](../components/4.22.x/eips/recipientList-eip.md) |
> **Caution**
> With `registerAlways`, and endpoints that are new for each message, the number of MBeans grows all the time.

## Names

The part `context=` of a name is the name of the application. Set it, so your scripts can find the MBeans:

```properties
camel.main.name = shop
```

When there are two Camel applications with the same name in one JVM, the second one gets a number: `context=shop-1`. To have other names, use a pattern:

```properties
camel.main.jmx-management-name-pattern = #name#-app
```

 
| Token | What it is |
| --- | --- |
| `#name#`, `#camelId#` | The name of the application |
| `#counter#` | A number that goes up |

To never get a number, set the pattern in Java, with `context.getManagementNameStrategy().setNamePattern("#name#")`. A second application with the same name then does not start.

## Turn It Off

Leave `camel-management` out of the project. Or use one of these:

 
| Where | How |
| --- | --- |
| `application.properties` | `camel.main.jmx-enabled = false` |
| When you start the JVM | `-Dorg.apache.camel.jmx.disabled=true` |
| Java, before the start | `context.disableJMX()` |

## All Options

The options without a property can be set in Java on `context.getManagementStrategy().getManagementAgent()`, or on `<jmxAgent>` in [Spring XML](spring-xml-extensions.md). All but the last one also work as a system property, such as `-Dorg.apache.camel.jmx.mask=false`.

  
| Option and what it does | Property | Default |
| --- | --- | --- |
| `endpointRuntimeStatisticsEnabled` How much each endpoint is used. Always on with `Extended`. | `camel.main.endpoint-runtime-statistics-enabled` | `false` |
| `includeHostName` The host name is a part of the names |  | `false` |
| `loadStatisticsEnabled` [Load and throughput](#_performance_load_statistics) | `camel.main.load-statistics-enabled` | `false` |
| `managementNamePattern` [Names](#_management_naming_pattern) | `camel.main.jmx-management-name-pattern` | `#name#` |
| `mask` Hide [passwords](#_hiding_sensitive_information) |  | `true` |
| `mbeanObjectDomainName` The first part of all names |  | `org.apache.camel` |
| `mbeanServerDefaultDomain` The default domain of the MBean server |  | `org.apache.camel` |
| `mbeansLevel` [Which objects](#_registering_mbeans_for_specific_resources_only) | `camel.main.jmx-management-m-beans-level` | `Default` |
| `onlyRegisterProcessorWithCustomId` Only the steps that have an id of your own |  | `false` |
| `registerAlways`, `registerNewRoutes` [Routes that are added later](#_registering_new_mbeans_for_new_routes_created_by_route_templates_kamelets) |  | `false`, `true` |
| `registerRoutesCreateByKamelet` | `camel.main.jmx-management-register-routes-create-by-kamelet` | `false` |
| `registerRoutesCreateByTemplate` | `camel.main.jmx-management-register-routes-create-by-template` | `true` |
| `statisticsLevel` [Which statistics](#_configuring_performance_statistics) | `camel.main.jmx-management-statistics-level` | `Default` |
| `updateRouteEnabled` A route can be changed with JMX. Only for development. | `camel.main.jmx-update-route-enabled` | `false` |
| `usePlatformMBeanServer` Use the MBean server of the JVM |  | `true` |
| `useHostIPAddress` Deprecated, and not used |  | `false` |