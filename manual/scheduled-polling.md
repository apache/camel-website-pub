# Scheduled Polling

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Some systems cannot tell Camel that there is something new: a directory, an FTP server, a database table or a mailbox. The consumer of such a component _polls_: it wakes up on a schedule, looks for new messages, routes them, and sleeps again. More than 70 components work this way, among them [File](../components/4.22.x/file-component.md), [FTP](../components/4.22.x/ftp-component.md), [SQL](../components/4.22.x/sql-component.md), [Mail](../components/4.22.x/mail-component.md), [AWS S3](../components/4.22.x/aws2-s3-component.md) and [Azure Blob](../components/4.22.x/azure-storage-blob-component.md). They all have the same options for the schedule, which this page explains.

```yaml
- route:
    id: orders
    from:
      uri: file:inbox
      parameters:
        delay: 10s (1)
        maxMessagesPerPoll: 100 (2)
        greedy: true (3)
      steps:
        - log:
            message: "Order ${header.CamelFileName}"
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>Look for new files every 10 seconds, instead of twice a second.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>Route at most 100 files in one poll.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>When a poll found files, poll again at once, until there are none left.</td></tr></tbody></table>

> **Note**
> Components such as [Kafka](../components/4.22.x/kafka-component.md) and [JMS](../components/4.22.x/jms-component.md) keep a connection open and get their messages as they arrive. They do not have the options of this page. The options of a component show which kind it is: a consumer that polls has the options `delay` and `greedy`.

## What do you want to do?

 
| You want to | Use |
| --- | --- |
| Poll less often, and put less load on the other system | `delay=30s`, see [When does it poll?](#_when_does_it_poll) |
| Poll at a time of the day, such as every night at 2 | `scheduler=quartz` with a cron expression, see [Poll on a cron schedule](#_poll_on_a_cron_schedule) |
| Catch up fast when there is much to do | `greedy=true`, see [Poll more messages](#_poll_more_messages) |
| Poll less often when nothing happens, or when the other system is down | The `backoff` options, see [Back off when there is nothing to do](#_back_off_when_there_is_nothing_to_do) |
| Do something when there is nothing to do | `sendEmptyMessageWhenIdle=true`, see [When there is nothing](#_when_there_is_nothing) |
| Know that a poll hangs or fails | Health checks and `healthCheckMaxPollDuration`, see [See what a consumer does](#_see_what_a_consumer_does) |
| Poll on one instance of the application only | The Master component, see [Run more than one instance](#_run_more_than_one_instance) |
| Fetch something in the middle of a route | The [Poll Enrich](../components/4.22.x/eips/pollEnrich-eip.md) EIP, which needs no schedule |

## When does it poll?

The first poll is one second after the route started. The next poll is half a second after the previous one ended, _including the time to route the messages_. A consumer never polls while its previous poll is still running, so a slow route makes the polls less frequent.

![Four consumers with a delay of 2 seconds. By default, a poll that takes 1 second starts every 3 seconds. At a fixed rate, it starts every 2 seconds. A greedy consumer polls again at once until it finds nothing, and then every 2 seconds. A consumer with a backoff skips two polls after two polls that found nothing.](_images/scheduled-polling-timeline.svg)

  
| Option | Default | What it does |
| --- | --- | --- |
| `initialDelay` | `1000` | The time between the start of the route and the first poll. |
| `delay` | `500` | The time between the end of a poll and the start of the next one. Some components have a longer default, see below. |
| `useFixedDelay` | `true` | With `false`, the time counts from the _start_ of a poll. When a poll takes longer than the delay, the next one starts as soon as it is done. |
| `repeatCount` | `0` | Poll only this many times. `0` is without a limit. The route stays started after the last poll. To stop the application when the work is done, see [Camel Main](camel-main.md#_running_until_the_work_is_done). |
| `startScheduler` | `true` | With `false`, the route starts but does not poll. Its health check is then DOWN, as the consumer never polled. To start a route later, use [`autoStartup`](configuring-route-startup-ordering-and-autostartup.md) instead. |
| `timeUnit` | `MILLISECONDS` | The unit of `initialDelay` and `delay`, when they are only a number. |

Write the time with its unit, such as `500ms`, `30s`, `5m` or `1h`, and leave out `timeUnit`.

> **Warning**
> Do not use both. A value such as `10s` is first converted to 10000, which is then in the unit of `timeUnit`: `delay=10s&timeUnit=SECONDS` waits 10,000 seconds, almost 3 hours, and Camel does not warn about it.

### Components with a longer delay

The default of half a second is fine for a local directory, but it is often too much for a service in the cloud that limits or charges the calls: it is 172,800 calls a day. Set a `delay` that fits. These components have a longer default:

 
| Component | Default `delay` |
| --- | --- |
| [Weather](../components/4.22.x/weather-component.md) | 1 hour |
| [Mail](../components/4.22.x/mail-component.md) (IMAP and POP3), [Microsoft Teams](../components/next/microsoft-teams-component.md), [SNMP](../components/4.22.x/snmp-component.md) | 1 minute |
| Twitter ([Search](../components/4.22.x/twitter-search-component.md), [Timeline](../components/4.22.x/twitter-timeline-component.md), [Direct Message](../components/4.22.x/twitter-directmessage-component.md)) | 30 seconds |
| [Slack](../components/4.22.x/slack-component.md) | 10 seconds |
| [Jira](../components/4.22.x/jira-component.md) | 6 seconds |
| [AWS CloudTrail](../components/4.22.x/aws-cloudtrail-component.md) | 5 seconds |

## Poll on a cron schedule

To poll at fixed times, let [Quartz](../components/4.22.x/quartz-component.md) or Spring fire the polls, with the option `scheduler`. Options for the scheduler start with `scheduler.`. This route polls every night at 2:

**Java**

```java
from("file:inbox?scheduler=quartz&scheduler.cron=0+0+2+*+*+?")
    .to("direct:orders");
```

**XML**

```xml
<route>
  <from uri="file:inbox?scheduler=quartz&amp;scheduler.cron=0+0+2+*+*+?"/>
  <to uri="direct:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        scheduler: quartz
        scheduler.cron: "0 0 2 * * ?"
      steps:
        - to:
            uri: direct:orders
```

-   The first field is the seconds. Write the spaces as `+` in a URI.
    
-   Add the dependency `camel-quartz` for `quartz`, or `camel-spring` for `spring`. With the Camel CLI: `camel run orders.yaml --dep=camel:quartz`.
    
-   `scheduler.timeZone` sets the time zone, such as `Europe/Copenhagen`. The default is the time zone of the JVM, which is often UTC in a container.
    
-   The scheduler decides when to poll, so `initialDelay`, `delay`, `useFixedDelay` and `timeUnit` are not used.
    

To run a route on a schedule that does not poll anything, start it with [Quartz](../components/4.22.x/quartz-component.md), [Cron](../components/4.22.x/cron-component.md) or [Timer](../components/4.22.x/timer-component.md).

## Poll more messages

A poll routes its messages one after the other on the thread of the consumer. Most components fetch several messages in one poll, see [Batch Consumer](batch-consumer.md):

-   `maxMessagesPerPoll` limits how many. Set it when there can be thousands of messages at the start, or when the messages of a poll are held in memory. Not all components have this option, and its default differs.
    
-   `greedy=true` polls again at once after a poll that found messages, and waits for the `delay` only after a poll that found nothing. It goes well with `maxMessagesPerPoll`: 10,000 files, 100 in each poll, with a `delay` of 10 seconds take more than 16 minutes of waiting alone when the consumer is not greedy.
    

When the route is the slow part, polling more often does not help. Process the messages in parallel instead, with the [Threads](../components/4.22.x/eips/threads-eip.md) EIP after `from`, or see [Performance and Clustering](performance-and-clustering.md). The messages can then overtake each other.

## When there is nothing

A poll that finds nothing routes nothing. To react to that, for example to start another job when all files are done, set `sendEmptyMessageWhenIdle=true`. The consumer then routes one message without a body for each poll that found nothing:

**Java**

```java
from("file:inbox?delay=30s&sendEmptyMessageWhenIdle=true")
    .choice()
        .when(simple("${body} == null"))
            .log("No orders")
        .otherwise()
            .to("direct:orders");
```

**XML**

```xml
<route>
  <from uri="file:inbox?delay=30s&amp;sendEmptyMessageWhenIdle=true"/>
  <choice>
    <when>
      <simple>${body} == null</simple>
      <log message="No orders"/>
    </when>
    <otherwise>
      <to uri="direct:orders"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        delay: 30s
        sendEmptyMessageWhenIdle: true
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} == null"
                steps:
                  - log:
                      message: "No orders"
            otherwise:
              steps:
                - to:
                    uri: direct:orders
```

## Back off when there is nothing to do

A consumer can poll often while there is work, and less often when there is none or when the other system fails. After a number of polls in a row without messages, or with an error, it skips polls:

 
| Option | What it does |
| --- | --- |
| `backoffIdleThreshold` | Back off after this many polls in a row that found nothing. |
| `backoffErrorThreshold` | Back off after this many polls in a row that failed. |
| `backoffMultiplier` | How long to back off: the next poll is after `delay` times this number, instead of after `delay`. |

Set `backoffMultiplier` and at least one of the thresholds. For example, this consumer polls every second. After 5 polls without a message, or 3 that failed, the next poll is after 30 seconds:

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        delay: 1s
        backoffMultiplier: 30
        backoffIdleThreshold: 5
        backoffErrorThreshold: 3
      steps:
        - to:
            uri: direct:orders
```

After the pause the consumer counts from zero: if there is still nothing, it polls 5 times again before the next pause.

## When a poll fails

There are two kinds of errors:

-   The _poll_ fails, for example because the FTP server is down. There is no message yet, so the error handler of the route does not see it. Camel logs a warning, `Failed polling endpoint: ... Will try again at next poll`, and polls again after the `delay`.
    
-   The _route_ fails for a message that was polled. The [error handler](error-handler.md) of the route handles that, as for any other route.
    

To handle a failed poll in the route too, for example to send an alert, set `bridgeErrorHandler=true`. To decide in Java what happens after a failed poll, set a `pollStrategy`. See [Retry and back off in a polling consumer](error-handler.md#_retry_and_back_off_in_a_polling_consumer).

## See what a consumer does

-   **Camel CLI:** `camel get consumer` shows in `POLL` how many times each consumer polled. `SINCE-LAST` is the time since the last message started, completed and failed. When `POLL` goes up and `SINCE-LAST` stays `-/-/-`, the consumer polls but finds nothing:
    
    ```text
       PID    NAME  AGE  ID      STATUS   TYPE  INFLIGHT  POLL  SINCE-LAST  URI
     1587346  shop   9s  orders  Started  File         0     8       -/-/-  file://inbox?dela…
    ```
    
-   **Health:** the [health check](health-check.md) of a consumer is DOWN when its last poll failed. A poll that _hangs_ does not fail. Set `healthCheckMaxPollDuration`, such as `10m`, to be DOWN when a poll takes longer than that.
    
-   **Log:** `runLoggingLevel=INFO` logs a line when each poll starts and when it is done.
    

## Run more than one instance

Every instance of an application runs its own schedule, so two instances poll the same directory or table. Choose one:

-   **One instance polls:** put `master:` and a name in front of the endpoint, such as `master:orders:file:inbox`. Another instance takes over when that one stops. This needs a cluster service, see [Clustering](clustering.md).
    
-   **All instances poll, and each message is processed once:** the component must support it, such as the [AWS SQS](../components/4.22.x/aws2-sqs-component.md) queue that gives a message to one consumer, or the read lock and shared idempotent repository of the [File](../components/4.22.x/file-component.md) component.
    
-   **Duplicates do no harm:** let the [Idempotent Consumer](../components/4.22.x/eips/idempotentConsumer-eip.md) EIP drop them, with a repository that all instances share.
    

## Many routes that poll

Each consumer has its own thread, which sleeps between the polls. With hundreds of routes that poll, you can let them share a thread pool with the option `scheduledExecutorService`, which refers to a bean:

```java
ScheduledExecutorService pool = getContext().getExecutorServiceManager()
    .newScheduledThreadPool(this, "polling", 10);
getContext().getRegistry().bind("pollingPool", ScheduledExecutorService.class, pool);

from("file:inbox?scheduledExecutorService=#pollingPool")
    .to("direct:orders");
from("file:returns?scheduledExecutorService=#pollingPool")
    .to("direct:returns");
```

A poll keeps its thread until its messages are routed. When all threads of the pool are busy, the other consumers wait.

## More information

-   [Batch Consumer](batch-consumer.md): the exchange properties of a message that is part of a batch
    
-   [Threading Model](threading-model.md): the threads of a Camel application
    
-   [Polling Consumer](../components/4.22.x/eips/polling-consumer.md) EIP and [ConsumerTemplate](consumertemplate.md): fetch a message when _you_ want it