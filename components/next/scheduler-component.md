# Scheduler

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Starts a route again and again, with a pause in between. It is like the [Timer](timer-component.md) component, and can do more: several threads for each name, run again at once while there is work, and wait longer when there is none.

> **Tip**
> Not sure which one is right? See [Which one should I use](../../manual/choosing.md#_something_that_runs_again_and_again) for timers.

-   **Category**: Core, Scheduling
-   **Use it as**: Consumer only (`from`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 2.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/scheduler.md), [Quarkus](../../camel-quarkus/next/reference/extensions/scheduler.md) (JVM and native)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-scheduler</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-scheduler-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-scheduler</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-scheduler` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (24) | [Component Options](#_generated_component) (6) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## Example

This route calls the method `run` of the bean `cleanup` every 60 seconds:

**Java**

```java
from("scheduler:cleanup?delay=60000")
    .to("bean:cleanup?method=run");
```

**XML**

```xml
<route>
  <from uri="scheduler:cleanup?delay=60000"/>
  <to uri="bean:cleanup?method=run"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: scheduler:cleanup
      parameters:
        delay: 60000
      steps:
        - to:
            uri: bean:cleanup
            parameters:
              method: run
```

The first call comes one second after the start (`initialDelay`). The message has no body.

## When It Runs

 
| What you want | Options |
| --- | --- |
| Wait 60 seconds after each run | `delay=60000`. This is the default way. A slow run moves all later ones |
| Start every 60 seconds, however long a run takes | `delay=60000&useFixedDelay=false`. When a run takes longer, the next one starts right after it |
| Run again at once while there is work | `greedy=true`, see [While There Is Work](#_forcing_the_scheduler_to_trigger_immediately_when_completed) |
| Run ten times only | `repeatCount=10` |
| Run at a time of the day | The [Quartz](quartz-component.md) or [Cron](cron-component.md) component |
| Run on one instance of several | `master:cleanup:scheduler:cleanup?delay=60000`, see [One Node of a Cluster](#_firing_on_one_node_of_a_cluster) |

Other components that ask for new messages again and again, such as [File](file-component.md), have the same options. See [Scheduled Polling](../../manual/scheduled-polling.md) for all of them, with a picture.

## While There Is Work

With `greedy=true`, the next run starts at once, without the delay. The scheduler does not know whether there is more to do, so your route must say when it is done. Otherwise, it runs without a pause for ever. To do so, set the exchange property `CamelSchedulerPolledMessages` to `false`:

**Java**

```java
from("scheduler:jobs?delay=10000&greedy=true")
    .to("bean:jobs?method=next")
    .filter(simple("${body} == null"))
        .setProperty("CamelSchedulerPolledMessages", constant(false));
```

**XML**

```xml
<route>
  <from uri="scheduler:jobs?delay=10000&amp;greedy=true"/>
  <to uri="bean:jobs?method=next"/>
  <filter>
    <simple>${body} == null</simple>
    <setProperty name="CamelSchedulerPolledMessages">
      <constant>false</constant>
    </setProperty>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: scheduler:jobs
      parameters:
        delay: 10000
        greedy: true
      steps:
        - to:
            uri: bean:jobs
            parameters:
              method: next
        - filter:
            expression:
              simple:
                expression: "${body} == null"
            steps:
              - setProperty:
                  name: CamelSchedulerPolledMessages
                  expression:
                    constant:
                      expression: "false"
```

Here, the method `next` works on one job and returns it. When it returns `null`, the scheduler waits 10 seconds.

To wait longer after several runs without work, add `backoffIdleThreshold=3&backoffMultiplier=6`: after 3 such runs, the scheduler leaves out the next 6.

## Threads and Long Runs

-   **A route does not run twice at the same time.** The next run waits until the last one is done.
    
-   **Except when a step goes on in another thread**, such as a delay or an asynchronous HTTP call. Then the next run can start before. Set `synchronous=true` to wait for the whole route.
    
-   **Routes with the same name share one thread.** So a slow route holds back the other one. Use another name for each route, or set `poolSize`.
    

## One Node of a Cluster

Each instance of your application has its own scheduler, so with three pods, the job runs three times. With the [Master](master-component.md) component and a [cluster service](../../manual/clustering.md), only one of them runs it:

**Java**

```java
from("master:cleanup:scheduler:cleanup?delay=60000")
    .to("bean:cleanup?method=run");
```

**XML**

```xml
<route>
  <from uri="master:cleanup:scheduler:cleanup?delay=60000"/>
  <to uri="bean:cleanup?method=run"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: master:cleanup:scheduler:cleanup
      parameters:
        delay: 60000
      steps:
        - to:
            uri: bean:cleanup
            parameters:
              method: run
```

## The Time of the Run

With `includeMetadata=true`, the message knows when it was started:

  
| Where | Type | Value |
| --- | --- | --- |
| Exchange property `CamelTimerFiredTime` | `Date` | The time of the run |
| Header `CamelMessageTimestamp` | `long` | The same time in milliseconds |
| Exchange property `CamelTimerName` | `String` | The name of the scheduler |

## URI Format

```
scheduler:name[?options]
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Scheduler endpoint is configured using URI syntax:

```
scheduler:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (consumer) | **Required** The name of the scheduler. The consumers of all endpoints with the same name share one thread pool of the component, unless the scheduler or scheduledExecutorService option is set. The threads of that pool are named after it, and with includeMetadata the consumer sets the CamelTimerName exchange property to it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **includeMetadata** (consumer) | Whether the consumer adds the time when the scheduler fired to each message. If true, it sets the CamelTimerName exchange property to the name, the CamelTimerFiredTime exchange property to that time as a java.util.Date, and the CamelMessageTimestamp header to that time in milliseconds since the epoch. If false, the message has none of them. | false | boolean |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **synchronous** (advanced) | Whether the consumer waits until each message is fully routed before the scheduler can fire again, also when the route continues on another thread. If false, the consumer uses the asynchronous routing engine, and the scheduler can fire again while a message that continues on another thread is still being routed. | false | boolean |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **poolSize** (scheduler) | The number of core threads of the thread pool that the component creates for the name. The consumer that starts first with a name creates the pool with its poolSize, and the consumers that start later with the same name share that pool. Not used when the scheduler or scheduledExecutorService option is set. | 1 | int |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.scheduler.`

All 6 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **includeMetadata** (consumer) | Whether the consumers add the time when the scheduler fired to each message, as the CamelTimerName and CamelTimerFiredTime exchange properties and the CamelMessageTimestamp header. The default for the includeMetadata option of each endpoint that the component creates. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **poolSize** (scheduler) | The number of core threads of the thread pool that the component creates for each scheduler name. The default for the poolSize option of each endpoint that the component creates. | 1 | int |

## Message Headers

The Scheduler component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-scheduler/latest/org/apache/camel/component/scheduler/SchedulerConstants.html#MESSAGE_TIMESTAMP) | The time when the scheduler fired, in milliseconds since the epoch. Only set when includeMetadata is true. |  | long |

## Message Body

The message body at each side of the Scheduler component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `null` | No body: the message only starts the route. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).