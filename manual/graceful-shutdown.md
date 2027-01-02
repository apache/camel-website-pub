# Graceful Shutdown

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

When Camel stops, it takes no new messages, and lets the messages that are in the routes finish. This is on by default. What you must decide is how long it may take.

## What Happens When Camel Stops

1.  The routes stop taking new messages. The route that started last is the first to stop.
    
2.  Camel waits for the messages that are in the routes, and logs each second how many there are.
    
3.  When all are done, the routes stop.
    
4.  When the timeout comes first, Camel stops the routes anyway.
    

This is the log of a route that reads files, and needs two seconds for each. One file was in progress:

```log
Apache Camel 4.25.0 (orders) is shutting down (timeout:45s)
Waiting as there are still 1 inflight and pending exchanges to complete,
    timeout in 45 seconds. Inflights per route: [files = 1].
OUT f1.txt
    Stopped files (file://inbox)
Apache Camel 4.25.0 (orders) shutdown in 1s7ms (uptime:5s)
```

The files that Camel had not started with stay in the folder, for the next time.

## Set the Timeout

**Application Properties**

```properties
camel.main.shutdownTimeout = 30
```

**Java**

```java
context.getShutdownStrategy().setTimeout(30);
```

The time is in seconds, for all routes together. The default is 45, and 10 when you develop with the Camel CLI. Choose more than your slowest message needs, and less than the platform gives you, see [Kubernetes](#_graceful_shutdown_on_kubernetes).

## When the Time Is Over

Camel then stops the routes, and the messages in them fail at their next step. What happens to them depends on where they came from: a file stays in its folder, and a JMS message in a transaction goes back to the queue. A message that is only in memory is lost.

Java cannot stop a running thread. A call that waits for another system may therefore go on for longer than the timeout. So set a timeout on each client, such as a connect and a response timeout for HTTP, and limit its retries.

### See Which Messages Are Left

To see where the messages are, turn this on:

```properties
camel.main.inflightRepositoryBrowseEnabled = true
```

While it waits, Camel then also logs the step, such as `Waiting at: slow/delay1 (slow.camel.yaml:8)`. At the timeout, it lists each message:

```log
There are 1 inflight exchanges:
    InflightExchange: [exchangeId=54D185096414D47-0000000000000000,
        fromRouteId=slow, atRouteId=slow, nodeId=delay1,
        nodeSource=slow.camel.yaml:8, elapsed=4020, duration=4024]
```

`elapsed` is the time at this step, and `duration` is the time since the message came in, both in milliseconds.

With the Camel CLI, the browsing is on, and the list at the timeout is off.

### All Options

  
| Option in `camel.main` | Default | What it does |
| --- | --- | --- |
| `shutdownTimeout` | `45` | How many seconds to wait for the messages |
| `shutdownRoutesInReverseOrder` | `true` | The route that started last stops first |
| `shutdownLogInflightExchangesOnTimeout` | `true` | List the messages that are left at the timeout |
| `shutdownSuppressLoggingOnTimeout` | `false` | Log less about the messages that fail after the timeout |

You can change the timeout while Camel runs with [JMX](jmx.md), too.

## Kubernetes

Kubernetes tells the application to stop, and kills it after `terminationGracePeriodSeconds`. The default is 30 seconds, which is less than the 45 of Camel. So make this time longer, or `camel.main.shutdownTimeout` shorter:

![Timeline of a pod that stops. With the defaults, Kubernetes kills the pod after 30 seconds while Camel would wait up to 45: the connections of the callers break. With a grace period of 60 seconds, Camel completes the messages that need up to 45 seconds, and answers the callers of the rest with an error.](_images/shutdown-grace-period.svg)

From the start of the shutdown, the [health checks](health-check.md) are `DOWN`, and HTTP routes answer new requests with `503`. See also [Going to Production](production.md).

## Spring Boot

The web server stops before Camel, and each has its own timeout:

1.  The web server takes no new requests, and waits for the active ones. This takes at most `spring.lifecycle.timeout-per-shutdown-phase`, 30 seconds by default.
    
2.  Then Camel stops its routes, in at most `camel.main.shutdown-timeout`.
    

The platform must give the application the time for both.

## Options of a Route

A file consumer finds many files at once. By default, it finishes the current one and leaves the rest. With `CompleteAllTasks`, it finishes all that it has found:

**Java**

```java
from("file:inbox").routeId("files")
    .shutdownRunningTask(ShutdownRunningTask.CompleteAllTasks)
    .to("bean:importOrder");
```

**XML**

```xml
<route id="files" shutdownRunningTask="CompleteAllTasks">
    <from uri="file:inbox"/>
    <to uri="bean:importOrder"/>
</route>
```

**YAML**

```yaml
- route:
    id: files
    shutdownRunningTask: CompleteAllTasks
    from:
      uri: file:inbox
      steps:
        - to:
            uri: bean:importOrder
```

  
| Option | Value | What it does |
| --- | --- | --- |
| `shutdownRunningTask` | `CompleteCurrentTaskOnly` (default) | Finish the current message of a [batch](batch-consumer.md) |
|  | `CompleteAllTasks` | Finish the whole batch. This needs a timeout that is long enough. |
| `shutdownRoute` | `Default` | Stop taking messages right away |
|  | `Defer` | Go on taking messages until the other routes are done. Use it only for a route that gets its messages from your other routes. |

You do not need `Defer` for routes that start with `direct` or `seda`, as they already wait for the others. For the order of the routes, see [Startup Order](configuring-route-startup-ordering-and-autostartup.md).

## Stop One Route

 
| With | How |
| --- | --- |
| The command line | `camel cmd stop-route --id=orders` |
| A route | `controlbus:route?routeId=orders&action=stop`, see [Control Bus](../components/4.22.x/controlbus-component.md) |
| Java | `context.getRouteController().stopRoute("orders")`, see [Route Controller](route-controller.md) |

This waits for the messages of the route in the same way.

> **Warning**
> Do not call `stopRoute` from the route that it stops. It waits for the message that calls it, until the timeout. Use `controlbus:route?routeId=current&action=stop` in the route instead.

### Stop a Route as Failed

With an exception, the route counts as failed, and its [health check](health-check.md) is `DOWN`. Without one, the health check is `UNKNOWN`:

```java
context.getRouteController().stopRoute("orders", exception);
```

## A Consumer That Does Not Stop

The timeout is when Camel stops waiting for the inflight exchanges and switches to the forced shutdown: it does not bound the suspend or stop of a consumer. A consumer whose suspend or stop does not return, such as a client call that waits for a reply from a broker or server that stopped answering, makes the shutdown wait until the call returns, as the forced shutdown, and a later stop or start of the route, need the same consumer.

When the timeout elapses while such a call runs, Camel logs a WARN that names the route, the endpoint it consumes from, and where the call waits:

```log
WARN DefaultShutdownStrategy - The suspend of the consumer of route: route1 (consuming from: jms://queue:orders) has not returned within the timeout. Stopping or starting this route waits until it returns. The thread Camel (camel-1) thread #3 - ShutdownTask running it waits at:
	at ...
```

Set the timeouts of the client that the component uses (such as its connection, read or request timeouts) so that its calls return when the remote system stops answering. Some consumers bound such calls themselves: the [JMS](../components/4.22.x/jms-component.md) and [Spring RabbitMQ](../components/4.22.x/spring-rabbitmq-component.md) consumers wait for their listener container to stop at most the `shutdownAwaitTermination` of the `ExecutorServiceManager` (10 seconds by default; Spring RabbitMQ adds the `shutdownTimeout` of the component, in which the listener container waits for the messages in progress), and let it stop in the background after that.

That bound is per consumer: with several routes that consume from a broker that does not answer, the graceful shutdown waits for them one after the other until its own timeout elapses. Then the shutdown interrupts the suspend in progress, and the consumers that it suspends after that wait for their listener container at most 100 milliseconds.

## For Developers of Components

A consumer that has messages in memory, such as [SEDA](../components/4.22.x/seda-component.md), implements `org.apache.camel.spi.ShutdownAware`:

-   `getPendingExchangesSize` says how many messages wait in memory. Camel waits for them, too.
    
-   `deferShutdown` returns `true` when the consumer must go on until there are no more messages.
    

A [batch consumer](batch-consumer.md) needs it for `shutdownRunningTask`. See `GenericFileConsumer` for an example.

To replace all of this, implement `org.apache.camel.spi.ShutdownStrategy`, and give it to `context.setShutdownStrategy(...)`.