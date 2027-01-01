# Scheduled Route Policy

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A scheduled route policy starts, stops, suspends or resumes a route at given times, for example to take orders from a queue only between 8:00 and 18:00. It is a [route policy](route-policy.md) of the [Quartz](../components/4.22.x/quartz-component.md) component, so add this dependency:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-quartz</artifactId>
    <version>x.x.x</version>
</dependency>
```

There are two policies, both in the package `org.apache.camel.routepolicy.quartz`:

  
| Policy | Set the times with | Use it to |
| --- | --- | --- |
| `CronScheduledRoutePolicy` | A cron expression for each action | Run a route every day or every week at the same hours |
| `SimpleScheduledRoutePolicy` | A start date, a number of repeats and an interval for each action | Start or stop a route once, at a date |
> **Note**
> A route policy only controls the route. It never creates or sends a message: while the route is started, its consumer (such as JMS or file) takes the messages. To run a task at a given time, use the [Quartz](../components/4.22.x/quartz-component.md), [Timer](../components/4.22.x/timer-component.md) or [Scheduler](../components/4.22.x/scheduler-component.md) component in the `from` of the route.

## Run a route between certain hours

This route takes messages from a JMS queue between 8:00 and 18:00, every day:

**Java**

```java
CronScheduledRoutePolicy policy = new CronScheduledRoutePolicy();
policy.setRouteStartTime("0 0 8 * * ?");
policy.setRouteStopTime("0 0 18 * * ?");

from("jms:queue:orders")
    .routeId("orders").routePolicy(policy).noAutoStartup()
    .to("log:orders");
```

**XML**

```xml
<camel>
  <bean name="policy" type="org.apache.camel.routepolicy.quartz.CronScheduledRoutePolicy">
      <properties>
          <property key="routeStartTime" value="0 0 8 * * ?"/>
          <property key="routeStopTime" value="0 0 18 * * ?"/>
      </properties>
  </bean>
  <route id="orders" routePolicyRef="policy" autoStartup="false">
      <from uri="jms:queue:orders"/>
      <to uri="log:orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
  - name: policy
    type: org.apache.camel.routepolicy.quartz.CronScheduledRoutePolicy
    properties:
      routeStartTime: "0 0 8 * * ?"
      routeStopTime: "0 0 18 * * ?"
- route:
    id: orders
    autoStartup: false
    routePolicyRef: policy
    from:
      uri: jms:queue:orders
      steps:
        - to:
            uri: log:orders
```

## What happens when the application starts

The policy acts only when one of its times comes. It does not look at the current time when Camel starts. So the auto-startup of the route decides what happens until then:

![An application with a schedule of 8:00 to 18:00 is deployed at 10:00: with autoStartup false the route stays stopped until 8:00 the next day, with auto-startup it runs from 10:00 until 18:00 and again from 8:00, and with suspend and resume times it is suspended between 18:00 and 8:00](_images/scheduled-route-policy-timeline.svg)

-   With `autoStartup=false`, the route is stopped until the first start time. It never runs outside its hours, but when you deploy at 10:00, it does nothing until 8:00 the next day.
    
-   With auto-startup, which is the default, the route runs until the first stop time. It does not lose the day when you deploy at 10:00, but when you deploy at 20:00, it runs until 18:00 the next day.
    

See [Route startup ordering and autostartup](configuring-route-startup-ordering-and-autostartup.md).

## The four actions

  
| Action | What it does | When the route has another status |
| --- | --- | --- |
| Start | Starts a stopped route, or resumes a suspended one. | Nothing happens when the route is started already. |
| Stop | Stops the route. Messages that are being processed get the grace period to finish. | Logs a WARN when the route is stopped already. |
| Suspend | Suspends the consumer, so the route takes no new messages. The route is still started, and it resumes faster. A consumer that cannot be suspended is stopped. | Logs a WARN when the route is not started. |
| Resume | Resumes the consumer of a suspended route. | Logs a WARN when the route is not started, or not suspended. |

Use start and stop together, or suspend and resume together. Suspend and resume need a route that is started, so keep its auto-startup.

## CronScheduledRoutePolicy options

   
| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `routeStartTime` | `String` |  | The cron expression that starts the route |
| `routeStopTime` | `String` |  | The cron expression that stops the route |
| `routeSuspendTime` | `String` |  | The cron expression that suspends the route |
| `routeResumeTime` | `String` |  | The cron expression that resumes the route |
| `timeZone` | `String` | the time zone of the JVM | The time zone of all the cron expressions, such as `Europe/Copenhagen`. Set it when the application runs in a container, as the JVM is often in UTC there. |
| `routeStopGracePeriod` | `int` | 10000 | How long to wait for the messages that are being processed when the route stops |
| `timeUnit` | `TimeUnit` | MILLISECONDS | The time unit of the grace period |

### Cron expression format

The cron expressions use the Quartz format, which starts with seconds: `seconds minutes hours day-of-month month day-of-week [year]`. One of `day-of-month` and `day-of-week` must be `?`. For example, `0 0 8 ? * MON-FRI` is at 8:00 from Monday to Friday. A Unix cron expression with five fields, such as `* * * * *`, is invalid, and Camel fails to start. See [Using Cron Triggers](../components/4.22.x/quartz-component.md#_using_cron_triggers) in the Quartz component.

## SimpleScheduledRoutePolicy options

Each action has three options. Replace `Start` with `Stop`, `Suspend` or `Resume` for the other actions:

   
| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `routeStartDate` | `Date` |  | When the route is started |
| `routeStartRepeatCount` | `int` | 0 | How many times to repeat the action |
| `routeStartRepeatInterval` | `long` | 0 | The time between the repeats, in milliseconds |
| `routeStopGracePeriod` | `int` | 10000 | How long to wait for the messages that are being processed when the route stops |
| `timeUnit` | `TimeUnit` | MILLISECONDS | The time unit of the grace period |

For example, to start a route at a date and time, and to try it once more after three seconds:

**Java**

```java
SimpleScheduledRoutePolicy policy = new SimpleScheduledRoutePolicy();
long startTime = System.currentTimeMillis() + 3000L;
policy.setRouteStartDate(new Date(startTime));
policy.setRouteStartRepeatCount(1);
policy.setRouteStartRepeatInterval(3000);

from("file:inbox")
   .routeId("test")
   .routePolicy(policy)
   .noAutoStartup()
   .to("log:inbox");
```

**XML**

```xml
<camel>
  <bean name="startPolicy" type="org.apache.camel.routepolicy.quartz.SimpleScheduledRoutePolicy">
      <properties>
          <!-- the date and time when the bean is created -->
          <property key="routeStartDate" value="#class:java.util.Date"/>
          <property key="routeStartRepeatCount" value="1"/>
          <property key="routeStartRepeatInterval" value="3000"/>
      </properties>
  </bean>
  <route id="myroute" routePolicyRef="startPolicy" autoStartup="false">
      <from uri="file:inbox"/>
      <to uri="log:inbox"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
  - name: startPolicy
    type: org.apache.camel.routepolicy.quartz.SimpleScheduledRoutePolicy
    properties:
      # the date and time when the bean is created
      routeStartDate: "#class:java.util.Date"
      routeStartRepeatCount: 1
      routeStartRepeatInterval: 3000
- route:
    id: myroute
    autoStartup: false
    routePolicyRef: startPolicy
    from:
      uri: file:inbox
      steps:
        - to:
            uri: log:inbox
```

## The scheduler

All scheduled route policies use the scheduler of the [Quartz](../components/4.22.x/quartz-component.md) component, so its settings are for the policies too. When that scheduler is clustered, a job of the same route and action that exists already is not scheduled again by the other nodes.

## See Also

-   [RoutePolicy](route-policy.md), for the other policies
    
-   [RouteController](route-controller.md), to start and stop routes from code
    
-   [Quartz](../components/4.22.x/quartz-component.md)