# Quartz

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Start a route at fixed times, such as every weekday at 8:00, with a cron expression.

> **Tip**
> To run something every few seconds or minutes, the [Timer](timer-component.md) is enough. See also [Which one should I use](../../manual/choosing.md#_something_that_runs_again_and_again).

-   **Category**: Scheduling
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 2.12
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/quartz.md), [Quarkus](../../camel-quarkus/next/reference/extensions/quartz.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-quartz</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-quartz-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-quartz</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-quartz` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (12) | [Message Headers](#_generated_headers) (16) | [Message Body](#_generated_body)

## Example

Every weekday at 8:00 in Copenhagen:

**Java**

```java
from("quartz:reports/daily?cron=0+0+8+?+*+MON-FRI&trigger.timeZone=Europe/Copenhagen")
    .log("Time for the report. The next one is at ${header.nextFireTime}");
```

**XML**

```xml
<route>
  <from uri="quartz:reports/daily?cron=0+0+8+?+*+MON-FRI&amp;trigger.timeZone=Europe/Copenhagen"/>
  <log message="Time for the report. The next one is at ${header.nextFireTime}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: quartz:reports/daily
      parameters:
        cron: "0 0 8 ? * MON-FRI"
        trigger.timeZone: Europe/Copenhagen
      steps:
        - log:
            message: "Time for the report. The next one is at ${header.nextFireTime}"
```

The address is `quartz:group/name`, or only `quartz:name`. Each endpoint needs a name of its own. In a URI, write `+` for a space.

At the start, the log says when the route runs next. So you can check the expression at once:

```text
Job reports.daily (cron=0 0 8 ? * MON-FRI, triggerType=CronTriggerImpl, jobClass=CamelJob) is scheduled. Next fire date is 2027-01-01T08:00:00.000+0100
```

## Cron Expressions

The fields are **second**, **minute**, **hour**, **day of month**, **month** and **day of week**. A year can follow. So there is one field more than in the cron of Linux: the first one is the second.

 
| Expression | When |
| --- | --- |
| `0 0 8 ? * MON-FRI` | At 8:00 from Monday to Friday |
| `0 0/15 * * * ?` | Every 15 minutes |
| `0 0/5 12-18 ? * MON-FRI` | Every 5 minutes from 12:00 to 18:55, from Monday to Friday |
| `0 30 6 1 * ?` | At 6:30 on the first day of the month |
| `0 0 6 L * ?` | At 6:00 on the last day of the month |
| `0 0 9 ? * MON#1` | At 9:00 on the first Monday of the month |
| `0/10 * * * * ?` | Every 10 seconds |

One of **day of month** and **day of week** must be a `?`, which means "any". Otherwise, the route does not start. Use names for the weekdays: as a number, `1` is Sunday here, and not Monday.

See the [Quartz documentation](https://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/crontrigger.html) for all that an expression can have.

## Time Zone, Start and End

 
| Option | What it does |
| --- | --- |
| `trigger.timeZone=Europe/Copenhagen` | The time zone of the cron expression. The default is the one of the computer, which is often UTC in a container. A name that Java does not know means GMT, so check the time in the log |
| `trigger.startAt=2027-02-01T00:00:00UTC` | The first day. The route does not run before |
| `trigger.endAt=2027-12-31T23:59:59UTC` | The last day. The route does not run after |
| `customCalendar=#holidays` | A Quartz `Calendar` bean with the times to leave out, such as holidays |
> **Warning**
> On the day when summer time starts, an hour is missing. In Copenhagen, a job at 2:30 does not run on that day. So do not plan a daily job between 2:00 and 3:00.

## Without a Cron Expression, and at Startup

 
| Endpoint | When |
| --- | --- |
| `quartz:check?trigger.repeatInterval=60000` | At the start, and then every minute |
| `quartz:init?trigger.repeatCount=0` | Once, at the start |

A cron trigger fires only at its next scheduled time. To also fire it once when the application starts, set a negative `triggerStartDelay` of at least one period of the cron expression. The start time of the trigger is then in the past, so Quartz has missed a fire time, and the misfire instruction of the endpoint (`MISFIRE_INSTRUCTION_FIRE_ONCE_NOW`) fires it once, right away. After that, the trigger follows the cron expression. For example, a daily job at midnight that also runs at every startup (minus one day is `-86400000` milliseconds):

**Java**

```java
from("quartz://daily?cron=0+0+0+*+*+?&triggerStartDelay=-86400000")
    .to("direct:report");
```

**XML**

```xml
<route>
  <from uri="quartz://daily?cron=0+0+0+*+*+?&amp;triggerStartDelay=-86400000"/>
  <to uri="direct:report"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: quartz://daily
      parameters:
        cron: "0 0 0 * * ?"
        triggerStartDelay: -86400000
      steps:
        - to:
            uri: direct:report
```

This works when the endpoint creates its trigger at every start: with the in-memory job store (the default), or with a persistent job store and the default `deleteJob=true`. A trigger that `deleteJob=false` keeps in a persistent job store is not created again, so the negative start delay does not apply to it.

To fire only a run that was missed while the application was down, keep the trigger instead: use a persistent job store (such as the JDBC job store, see [Several Instances of the Application](#_clustering)) with `deleteJob=false` (see [Keep the Trigger](#_keeping_the_trigger_when_the_route_stops)). When the application starts again after a missed fire time, Quartz fires the trigger once (`MISFIRE_INSTRUCTION_FIRE_ONCE_NOW`). When no fire time was missed, it waits for the next one.

## When a Run Is Missed

Quartz can be late: all its threads were busy, or the application was down and the trigger is in a database. When it is more than 60 seconds late, this is a _misfire_. The option `trigger.misfireInstruction` says what to do then.

With `cron`:

 
| Value | What happens |
| --- | --- |
| `1` | The route runs once, now. Then it follows the cron expression again. This is the default, also when several runs were missed |
| `2` | Nothing. The route runs again at the next time of the expression |

Without `cron`, for a trigger with `trigger.repeatInterval`:

 
| Value | What happens |
| --- | --- |
| `1` | The route runs now. For a trigger that repeats, this is the same as `3`. This is the default |
| `2` | It runs now, and then as often as it had left. The missed runs are not taken off |
| `3` | It runs now, and then as often as it had left without the missed runs |
| `4` | It waits for the next time. The missed runs are taken off, so it may not run again at all |
| `5` | It waits for the next time. The missed runs are not taken off |

For example, a report that must not come late:

```text
quartz:reports/daily?cron=0+0+8+?+*+MON-FRI&trigger.misfireInstruction=2
```

The limit of 60 seconds is the Quartz property `org.quartz.jobStore.misfireThreshold`, see [Quartz Properties](#_configuring_quartz_properties_file).

### When a Run Takes Too Long

When it is time for the next run and the last one is not done, both run at the same time. With `stateful=true`, the next run waits until the last one is done.

## Look for Files at Fixed Times

Components that look for something again and again, such as [File](file-component.md), [FTP](ftp-component.md) or [SQL](sql-component.md), can use a cron expression too. This route reads the files at 6:00 every day:

**Java**

```java
from("file:inbox?scheduler=quartz&scheduler.cron=0+0+6+*+*+?")
    .log("File ${header.CamelFileName}");
```

**XML**

```xml
<route>
  <from uri="file:inbox?scheduler=quartz&amp;scheduler.cron=0+0+6+*+*+?"/>
  <log message="File ${header.CamelFileName}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        scheduler: quartz
        scheduler.cron: "0 0 6 * * ?"
      steps:
        - log:
            message: "File ${header.CamelFileName}"
```

It needs `camel-quartz` on the classpath. All options start with `scheduler.`:

 
| Option | What it does |
| --- | --- |
| `scheduler.cron` | The cron expression. You must set it |
| `scheduler.timeZone` | The time zone of the expression |
| `scheduler.triggerId`, `scheduler.triggerGroup` | The name and the group of the trigger. By default, the name is generated, and the group is `QuartzScheduledPollConsumerScheduler` |
| `scheduler.quartzScheduler` | Another Quartz `Scheduler`. By default, it is the one of the Quartz component |

With Spring, `scheduler=spring` does the same with the scheduler of Spring. It needs only `scheduler.cron`, and `camel-spring` on the classpath.

## Several Instances of the Application

When the application runs several times, the route runs in each of them. There are two ways to run it only once:

-   The [Master](master-component.md) component: only one instance runs the route, such as `master:myLock:quartz:reports/daily?cron=0+0+8?*+MON-FRI`. This works for any route, and needs no database. See [Clustering](../../manual/clustering.md).
    
-   A Quartz cluster: all instances run the route, and share their triggers in a database. Quartz runs each trigger in one instance only.
    

This is a Quartz cluster, in a file that you set with the option `propertiesFile` of the component:

```properties
org.quartz.scheduler.instanceName = MyScheduler
org.quartz.scheduler.instanceId = AUTO
org.quartz.threadPool.threadCount = 5
org.quartz.jobStore.class = org.quartz.impl.jdbcjobstore.JobStoreTX
org.quartz.jobStore.driverDelegateClass = org.quartz.impl.jdbcjobstore.PostgreSQLDelegate
org.quartz.jobStore.dataSource = myDS
org.quartz.jobStore.isClustered = true
org.quartz.dataSource.myDS.provider = hikaricp
org.quartz.dataSource.myDS.driver = org.postgresql.Driver
org.quartz.dataSource.myDS.URL = jdbc:postgresql://dbhost:5432/quartz
org.quartz.dataSource.myDS.user = quartz
org.quartz.dataSource.myDS.password = secret
org.quartz.dataSource.myDS.maxConnections = 5
```

The database needs the tables of Quartz, created with the SQL scripts of the Quartz distribution, and the application needs the JDBC driver and HikariCP on the classpath. Every node uses the same `instanceName`, and `instanceId = AUTO` gives each node its own id.

With `spring-boot-starter-quartz`, configure the scheduler of Spring Boot instead (see [Use Your Own Scheduler](#_using_your_own_scheduler_spring_boot_starter_quartz)), for example with `spring.quartz.job-store-type = jdbc` and `spring.quartz.properties.org.quartz.jobStore.isClustered = true`.

Use the same CamelContext name on every node: a job keeps the name of the CamelContext that scheduled it, and another node runs it only in a CamelContext with that name.

A trigger that fires only once (no `cron` and `trigger.repeatCount=0`) is removed from the job store by Quartz after it has fired. A node that starts later does not find it, and schedules it again, so it fires once more. To run such a job once for the whole cluster, use the Master component, which starts the route on one node only.

In a cluster, Camel does not pause or remove the trigger when one instance stops, so that the other ones go on with it. Camel does not check whether two endpoints have the same group and name.

## Quartz Properties

By default, the Camel Quartz component loads the `quartz.properties` file from the `org/quartz` directory of the classpath, which is the default file in the Quartz JAR. Unlike Quartz itself, it does not read a `quartz.properties` file at the root of the classpath, or the file set by the `org.quartz.properties` system property. It logs a WARN when this system property is set, or else when it finds a `quartz.properties` file at the root of the classpath. To use such a file, set the `propertiesFile` option of the component (it is not an endpoint option), for example to `classpath:quartz.properties` or `file:/etc/myapp/quartz.properties`. To keep the default file without the WARN, for example when the application keeps a `quartz.properties` file at the root of the classpath for a Quartz scheduler of its own, set `propertiesFile` to `classpath:org/quartz/quartz.properties`.

The Quartz properties are set with the component options `properties`, `propertiesRef` and `propertiesFile` (see the component options above). They are options of the component, so set them on the component, such as `camel.component.quartz.properties-file=classpath:quartz.properties`, and not in the endpoint URI. The `properties` option takes precedence over `propertiesRef`, which takes precedence over `propertiesFile`.

For example, on a `QuartzComponent` bean:

```xml
<bean name="quartz" type="org.apache.camel.component.quartz.QuartzComponent">
  <properties>
    <property key="propertiesFile" value="com/mycompany/myquartz.properties"/>
  </properties>
</bean>
```

Camel sets `org.quartz.scheduler.jmx.export` to `true`, so the scheduler is in JMX. Set the property to `false` to turn this off.

### Use Your Own Scheduler, such as the One of Spring Boot

The component uses the Quartz `Scheduler` set with its `scheduler` option, or else the single `Scheduler` of the registry, such as the scheduler of `spring-boot-starter-quartz`. It does not create a scheduler of its own then, so the options `properties`, `propertiesRef` and `propertiesFile` are not used, and it logs a WARN when one of them is set. The options `schedulerFactory`, `enableJmx`, `prefixInstanceName` and `interruptJobsOnShutdown` are not used either. Configure that scheduler instead, for example with the `spring.quartz.properties.*` properties of Spring Boot.

The component starts this scheduler once the routes have started, unless `autoStartScheduler` is `false` or the scheduler is already running. The routes add their jobs when they start, so a scheduler that is already running can fire a trigger before its route has started, and this fire is lost. The component logs a WARN when the scheduler is already running when it starts. Spring Boot starts the scheduler of `spring-boot-starter-quartz` before Camel, so let Camel start it:

```properties
spring.quartz.auto-startup=false
```

The Quartz jobs of the application that are not Camel routes then also start when Camel starts the scheduler.

## Change the Schedule While the Application Runs

The trigger of a route is created from the `cron` option of its endpoint when the endpoint starts. To change the schedule, the recommended way is a route template with the cron as a parameter: remove the route, and add it again with the new value. When the trigger still exists in the scheduler (for example, with `deleteJob=false`), the endpoint reschedules it with the new cron.

_Java-only: add the route again with a new cron_

```java
routeTemplate("reportTemplate").templateParameter("cron")
    .from("quartz://myGroup/report?cron={{cron}}")
    .to("direct:report");

// later, to change the schedule
context.getRouteController().stopRoute("report");
context.removeRoute("report");
context.addRouteFromTemplate("report", "reportTemplate", Map.of("cron", "0 0/10 * * * ?"));
```

Or reschedule the trigger with the Quartz API. The trigger key has the name and group of the endpoint URI (`quartz://groupName/timerName`):

_Java-only: reschedule the trigger of \`quartz://myGroup/report\`_

```java
Scheduler scheduler = context.getComponent("quartz", QuartzComponent.class).getScheduler();
TriggerKey key = TriggerKey.triggerKey("report", "myGroup");
Trigger trigger = TriggerBuilder.newTrigger().withIdentity(key)
    .withSchedule(CronScheduleBuilder.cronSchedule("0 0/10 * * * ?"))
    .build();
scheduler.rescheduleJob(key, trigger);
```

The new schedule is kept when the route is stopped and started again, as the route only pauses and resumes its trigger. The cron of the URI applies again when the route is added again, or when the application restarts.

## Keep the Trigger When the Route Stops

With `deleteJob=false` (also with `pauseJob=true`), the route keeps its trigger in the scheduler when it stops, and pauses it. It marks the trigger as paused by Camel, with the key `CamelQuartzTriggerPausedByCamel` in the `JobDataMap` of its job, so that a route with this trigger resumes it when it starts: the same route started again, a route that was removed and added again, or the route after a restart of the application with a persistent job store.

A trigger that was paused outside Camel (with the Quartz API or JMX, for example while the route runs) has no such mark, and stays paused when the route starts, also when the same route is stopped and started again. A pre-configured trigger that you reuse with the Camel URI is resumed only if Camel paused it. To keep a trigger that Camel paused from firing, keep the route stopped.

## See Also

-   [Cron](cron-component.md), which has the same address for several schedulers, and can use Quartz: `cron:daily?schedule=0+0+8?*+MON-FRI`
    
-   [Timer](timer-component.md) and [Scheduler](scheduler-component.md)
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Quartz endpoint is configured using URI syntax:

```
quartz:groupName/triggerName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **groupName** (consumer) | The trigger group, which is also the group of the job. The group and the trigger name identify the trigger in the scheduler, and must be unique. Without a group in the URI, the group is Camel\_ followed by the management name of the CamelContext. | Camel | String |
| **triggerName** (consumer) | **Required** The name of the trigger, which is also the name of the job. The group and the trigger name identify the trigger in the scheduler, and must be unique. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cron** (consumer) | The cron expression of a cron trigger, such as 0 0/5 12-18 ? \* MON-FRI, with the fields second, minute, hour, day of month, month, day of week and an optional year (the syntax of the Quartz CronExpression). In the endpoint URI, a + can be used instead of a space. Without a cron expression, the endpoint uses a simple trigger (see trigger.repeatInterval and trigger.repeatCount). |  | String |
| **deleteJob** (consumer) | Whether to remove the trigger from the scheduler (unschedule it) when the endpoint stops, such as when the route is removed or the CamelContext stops. Quartz then deletes the job too, unless it is durable (durableJob). With false, the trigger stays in the scheduler, paused, and the endpoint with the same group and trigger name resumes it when its route starts, also after a restart with a persistent job store. Cannot be true together with pauseJob. Not done with a clustered job store, or when the scheduler is already shut down. | true | boolean |
| **durableJob** (consumer) | Whether the job is durable: Quartz keeps it stored when no trigger points to it anymore, such as after the endpoint removed its trigger (deleteJob). A job that is not durable is deleted with its last trigger. | false | boolean |
| **pauseJob** (consumer) | Whether to pause the trigger, and keep it in the scheduler, when the endpoint stops, such as when the route is removed or the CamelContext stops. Requires deleteJob=false: the route fails to start when both are true. The consumer already pauses the trigger when the route stops, so with deleteJob=false the trigger is also kept paused without this option. Not done with a clustered job store. | false | boolean |
| **recoverableJob** (consumer) | Whether the job requests recovery: when the scheduler stops abruptly (it crashes) while the job runs, Quartz runs the job again when the scheduler starts again, or on another node of a clustered scheduler (fail-over). This needs a persistent job store, such as the JDBC job store. | false | boolean |
| **stateful** (consumer) | Whether to use a stateful job, which Quartz does not run concurrently (@DisallowConcurrentExecution) and whose JobDataMap it stores again after each run (@PersistJobDataAfterExecution): a fire waits until the previous run of the job has completed. By default, the job runs again in another thread of the scheduler when the trigger fires before the previous run has completed. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **customCalendar** (advanced) | A Quartz Calendar that excludes times from the schedule of the trigger, such as holidays: the trigger does not fire at a time that the calendar excludes. The endpoint adds it to the scheduler under the name CamelQuartzCustomCalendar\_ followed by the group, an underscore and the trigger name, and deletes it when it removes the trigger (deleteJob). |  | Calendar |
| **ignoreExpiredNextFireTime** (advanced) | Whether to start the route even if the trigger will never fire, such as a cron trigger whose cron expression only matches past times, or whose end time (trigger.endAt) has passed: the endpoint does not schedule the trigger then, and logs a WARN. By default, Quartz refuses to schedule such a trigger, and the route fails to start. | false | boolean |
| **jobParameters** (advanced) | Options of the Quartz job (the JobDetail), set as its bean properties, such as description. An option that the job does not have is ignored. This is a multi-value option with prefix: job. |  | Map |
| **prefixJobNameWithEndpointId** (advanced) | Whether to prefix the trigger name, which is also the name of the job, with the id of the endpoint and an underscore, such as endpoint3\_myTimer. The endpoint id is generated in the order the endpoints are created in the JVM, so it can differ after a restart. When not set on the endpoint, the option of the component is used. | false | boolean |
| **triggerParameters** (advanced) | Options of the Quartz trigger. A cron trigger supports timeZone (a java.util.TimeZone ID, such as Europe/Stockholm; an ID that Java does not know means GMT), startAt and endAt (a date in the format yyyy-MM-dd’T’HH:mm:ssz, such as 2026-11-30T14:00:00UTC). A simple trigger supports repeatCount (the number of times it repeats after the first fire: 0 fires once, -1, the default, repeats without limit) and repeatInterval (the time between two fires in milliseconds, 1000 by default, which must be greater than 0 when the trigger repeats). Any other option is set as a bean property of the trigger, such as misfireInstruction: the endpoint sets the misfire instruction to 1 (MISFIRE\_INSTRUCTION\_FIRE\_NOW of a simple trigger, MISFIRE\_INSTRUCTION\_FIRE\_ONCE\_NOW of a cron trigger), instead of the smart policy (0) of Quartz. An option that the trigger does not have is ignored. When the scheduler starts after the start time of the trigger, the missed fire times fire one after the other. So with a short repeatInterval, the first fires can come faster than the interval. This is a multi-value option with prefix: trigger. |  | Map |
| **usingFixedCamelContextName** (advanced) | Whether the JobDataMap of the job holds the name of the CamelContext, instead of its management name (the default). The job uses this name to find the CamelContext when it fires: the component registers the CamelContext in the scheduler context by its management name, and when no CamelContext is registered by the name of the job, the job uses the CamelContext with that name in the scheduler context. | false | boolean |
| **autoStartScheduler** (scheduler) | **Deprecated** Whether the component starts the Quartz scheduler once the CamelContext has started (and when a route is added later), unless the scheduler is already running. The scheduler is shared by the quartz endpoints: setting this option on an endpoint sets the option of the component, for all its endpoints. Deprecation note: Configure autoStartScheduler on the quartz component; the scheduler is shared by all quartz endpoints. | true | boolean |
| **triggerStartDelay** (scheduler) | The delay of the start time of the trigger (the earliest time it fires) after the endpoint schedules it, when the scheduler is already started, such as for a route added after the CamelContext has started: this lets the consumer start before the job fires. When the scheduler is not started yet, the start time is the current time, so a simple trigger fires first when the component starts the scheduler. A negative value moves the start time into the past, also when the scheduler is not started yet. With a cron trigger, trigger.startAt replaces this start time. | 500 | long |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.quartz.`

All 12 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **enableJmx** (consumer) | Whether to register the Quartz scheduler in JMX, so it can be managed from JMX: the component sets the Quartz property org.quartz.scheduler.jmx.export to true, unless the scheduler properties set it already. Only used for the scheduler that the component creates from the scheduler properties. | true | boolean |
| **prefixInstanceName** (consumer) | Whether to add the management name of the CamelContext to the instance name of the Quartz scheduler (the Quartz property org.quartz.scheduler.instanceName), such as DefaultQuartzScheduler-camel-1, so each CamelContext has a scheduler of its own. Quartz returns the scheduler it already has in the JVM for an instance name, so with false, the CamelContexts that use the same scheduler properties share one scheduler. Only used for the scheduler that the component creates from the scheduler properties. | true | boolean |
| **prefixJobNameWithEndpointId** (consumer) | Whether to prefix the trigger name, which is also the name of the job, with the id of the endpoint and an underscore, such as endpoint3\_myTimer. The endpoint id is generated in the order the endpoints are created in the JVM, so it can differ after a restart. This is the default for the endpoints, and an endpoint can set the option for itself. | false | boolean |
| **properties** (consumer) | The Quartz scheduler properties (the org.quartz. keys, such as org.quartz.threadPool.threadCount) for the scheduler that the component creates. They replace the default file org/quartz/quartz.properties of the Quartz JAR as a whole (they are not merged with it), so they must hold every setting that Quartz needs, such as the thread count of the thread pool. Takes precedence over propertiesRef and propertiesFile. |  | Map |
| **propertiesFile** (consumer) | The file with the Quartz scheduler properties, used when neither properties nor propertiesRef is set. Loaded from the classpath by default; use the file: prefix for a file on the file system. It replaces the default file org/quartz/quartz.properties as a whole. Without any of these options, the component loads org/quartz/quartz.properties from the Quartz JAR, and not a quartz.properties at the root of the classpath or the file of the org.quartz.properties system property, as Quartz itself does. |  | String |
| **propertiesRef** (consumer) | The name of a java.util.Properties or Map in the registry with the Quartz scheduler properties, used when the properties option is not set. It replaces the default file org/quartz/quartz.properties as a whole, like the properties option, and takes precedence over propertiesFile. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **scheduler** (advanced) | **Autowired** The Quartz scheduler to use, instead of the one that the component creates. When not set, the single Scheduler in the registry is used, such as the one of spring-boot-starter-quartz. The component does not configure this scheduler (the options properties, propertiesRef, propertiesFile, schedulerFactory, enableJmx, prefixInstanceName and interruptJobsOnShutdown are not used) and does not shut it down. It starts it once the routes have started, unless autoStartScheduler is false or the scheduler is already running. |  | Scheduler |
| **schedulerFactory** (advanced) | The Quartz SchedulerFactory that creates the scheduler, instead of a StdSchedulerFactory configured from the scheduler properties. The options properties, propertiesRef, propertiesFile, enableJmx and prefixInstanceName are then not used. |  | SchedulerFactory |
| **autoStartScheduler** (scheduler) | Whether the component starts the Quartz scheduler once the CamelContext has started (and when a route is added later), unless the scheduler is already running. With false, the scheduler stays in standby mode, and no trigger fires, until it is started in another way, such as with the Quartz API or JMX. | true | boolean |
| **interruptJobsOnShutdown** (scheduler) | Whether to interrupt the running jobs when the component shuts down the scheduler that it created, instead of waiting for them to complete. The component sets the Quartz property org.quartz.scheduler.interruptJobsOnShutdown and shuts the scheduler down without waiting: an interrupted job stops the routing of its exchange and fails it with a RejectedExecutionException. Use with care, as it is often better to let the jobs complete and shut down gracefully, as the scheduler does by default. | false | boolean |

## Message Headers

The Quartz component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **calendar** (consumer) Constant: [`CALENDAR`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#CALENDAR) | The Quartz Calendar that excludes times from the schedule of the trigger, or null when the trigger has none. |  | Calendar |
| **fireTime** (consumer) Constant: [`FIRE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#FIRE_TIME) | The time the trigger fired. |  | Date |
| **jobDetail** (consumer) Constant: [`JOB_DETAIL`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#JOB_DETAIL) | The Quartz JobDetail of the job that runs, with its key and JobDataMap. |  | JobDetail |
| **jobInstance** (consumer) Constant: [`JOB_INSTANCE`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#JOB_INSTANCE) | The instance of the Quartz job that runs, a CamelJob that sends the message to the route. |  | Job |
| **jobRunTime** (consumer) Constant: [`JOB_RUN_TIME`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#JOB_RUN_TIME) | The time the job ran, in milliseconds, as Quartz reports it. Quartz sets it only once the job has completed, so the route, which runs within the job, gets -1. |  | long |
| **mergedJobDataMap** (consumer) Constant: [`MERGED_JOB_DATA_MAP`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#MERGED_JOB_DATA_MAP) | The JobDataMap of the job merged with the JobDataMap of the trigger, whose values win. |  | JobDataMap |
| **nextFireTime** (consumer) Constant: [`NEXT_FIRE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#NEXT_FIRE_TIME) | The time the trigger fires next, or null when it does not fire again. |  | Date |
| **previousFireTime** (consumer) Constant: [`PREVIOUS_FIRE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#PREVIOUS_FIRE_TIME) | The time the trigger fired before this fire, or null when this is its first fire. |  | Date |
| **refireCount** (consumer) Constant: [`REFIRE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#REFIRE_COUNT) | The number of times Quartz has run this fire of the job again after a failure that asked for a refire, 0 for the first run. |  | int |
| **result** (consumer) Constant: [`RESULT`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#RESULT) | The result of the job, as Quartz holds it in the JobExecutionContext. The Camel job sets no result, so it is null. |  | Object |
| **scheduledFireTime** (consumer) Constant: [`SCHEDULED_FIRE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#SCHEDULED_FIRE_TIME) | The time the trigger was scheduled to fire. It is earlier than fireTime when the fire was delayed, such as by a misfire. |  | Date |
| **scheduler** (consumer) Constant: [`SCHEDULER`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#SCHEDULER) | The Quartz Scheduler that runs the job. |  | Scheduler |
| **trigger** (consumer) Constant: [`TRIGGER`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#TRIGGER) | The Quartz Trigger that fired. |  | Trigger |
| **triggerName** (consumer) Constant: [`TRIGGER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#TRIGGER_NAME) | The name of the trigger that fired: the triggerName of the endpoint URI, prefixed with the endpoint id when prefixJobNameWithEndpointId is enabled. |  | String |
| **triggerGroup** (consumer) Constant: [`TRIGGER_GROUP`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#TRIGGER_GROUP) | The group of the trigger that fired: the groupName of the endpoint URI, or Camel (Camel\_ and the name of the CamelContext, when it has one) when the URI has no group. |  | String |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-quartz/latest/org/apache/camel/component/quartz/QuartzConstants.html#MESSAGE_TIMESTAMP) | The time the trigger fired, in milliseconds since the epoch. |  | long |

## Message Body

The message body at each side of the Quartz component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `null` | No body: the message only starts the route. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).