# Virtual Threads

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A route waits a lot: for a database, for an HTTP server, for a file. A normal thread that waits is a thread of the operating system that does nothing. A _virtual thread_ is a small object of Java instead, and it gives its thread of the operating system to others while it waits. So you can process thousands of messages at the same time.

## Example

Virtual threads are off by default. Turn them on in `application.properties`:

```properties
camel.main.virtualThreadsEnabled = true
```

This route then processes each order in its own virtual thread, and at most 500 at the same time:

**Java**

```java
from("seda:orders?virtualThreadPerTask=true&concurrentConsumers=500")
    .to("http://stock.acme.com/reserve")
    .to("http://payment.acme.com/charge");
```

**XML**

```xml
<route>
    <from uri="seda:orders?virtualThreadPerTask=true&amp;concurrentConsumers=500"/>
    <to uri="http://stock.acme.com/reserve"/>
    <to uri="http://payment.acme.com/charge"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:orders
      parameters:
        virtualThreadPerTask: true
        concurrentConsumers: 500
      steps:
        - to:
            uri: http://stock.acme.com/reserve
        - to:
            uri: http://payment.acme.com/charge
```

On Spring Boot, use `spring.threads.virtual.enabled = true` instead. It is for Spring and Camel together. In all other applications, start Java with `-Dcamel.threads.virtual.enabled=true`.

## What You Win

In this test, a SEDA queue has 1000 messages, and each message waits for one second:

   
| Options of the queue | Time | Threads of the operating system, virtual threads off | On |
| --- | --- | --- | --- |
| `concurrentConsumers=10` | 100 seconds | 25 | 28 |
| `concurrentConsumers=100` | 10 seconds | 115 | 31 |
| `virtualThreadPerTask=true` and `concurrentConsumers=500` | 2.1 seconds | 518 | 31 |
| `virtualThreadPerTask=true` | 1.1 seconds | 1017 | 31 |

There are two things to see:

-   Virtual threads do not make a route faster by themselves. The time depends on how many messages you process at the same time.
    
-   With virtual threads, it costs almost nothing to process many messages at the same time. A thread of the operating system needs up to 1 MB of memory for its stack, and a virtual thread starts with about 1 KB.
    

## When to Use Them

 
| Good | Not useful |
| --- | --- |
| Calls to HTTP services and other systems | Long calculations: they need a processor, and you do not have more of them |
| Databases, files and messaging | Routes with few messages at the same time |
| Many messages at the same time | Native code that blocks |

For calculations, use a SEDA queue with as many consumers as you have processors.

## What Runs on a Virtual Thread

When virtual threads are on, Camel uses them in its own thread pools:

 
| Virtual | Part of Camel |
| --- | --- |
| Yes | [SEDA](../components/4.22.x/seda-component.md), [File](../components/4.22.x/file-component.md), [Scheduler](../components/4.22.x/scheduler-component.md) and the other components that poll on a schedule |
| Yes | [Split](../components/4.22.x/eips/split-eip.md), [Multicast](../components/4.22.x/eips/multicast-eip.md) and the other EIPs with parallel processing, [Wire Tap](../components/4.22.x/eips/wireTap-eip.md), [Threads](../components/4.22.x/eips/threads-eip.md) and [Delay](../components/4.22.x/eips/delay-eip.md) |
| No | [Timer](../components/4.22.x/timer-component.md), which has one thread |
| No | Components that have threads of their own, such as [Platform HTTP](../components/4.22.x/platform-http-component.md), [JMS](../components/4.22.x/jms-component.md) and [Quartz](../components/4.22.x/quartz-component.md) |

A pool that runs one task at a time has a normal thread, too. A database component has no threads: it runs in the thread of the route.

A thread pool of Camel has no queue and no fixed size then. [Threading Model](threading-model.md#_bounded_concurrency_with_virtual_threads) says how to limit it.

### HTTP Servers

On Spring Boot, Platform HTTP uses virtual threads by itself. With Camel Main and Camel CLI, it has 20 normal threads for all requests by default. When requests wait for a slow system, move them to a virtual thread with [Threads](../components/4.22.x/eips/threads-eip.md):

**Java**

```java
from("platform-http:/orders")
    .threads()
    .to("sql:insert into orders (doc) values (:#${body})");
```

**XML**

```xml
<route>
    <from uri="platform-http:/orders"/>
    <threads/>
    <to uri="sql:insert into orders (doc) values (:#${body})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      steps:
        - threads: {}
        - to:
            uri: sql:insert into orders (doc) values (:#${body})
```

Jetty can use virtual threads for all requests:

_Java-only: virtual threads for Jetty_

```java
JettyHttpComponent jetty = context.getComponent("jetty", JettyHttpComponent.class);
jetty.setThreadPool(new VirtualThreadPool());
```

## The Two Ways of SEDA

![By default a fixed number of SEDA consumer threads each poll the queue and run the route; with virtualThreadPerTask a single coordinator thread polls the queue and starts a new task for each message](_images/virtual-threads-seda-consumer-models.svg)

  
|  | By default | `virtualThreadPerTask=true` |
| --- | --- | --- |
| Threads | As many as `concurrentConsumers`. They live as long as the route. | One for each message |
| `concurrentConsumers` | The number of threads, 1 by default | The highest number of messages at the same time. By default, there is no limit. |
| Good for | Calculations, and with one consumer, messages that must stay in order | Messages that wait for other systems |
> **Caution**
> `virtualThreadPerTask=true` also works when virtual threads are off. Camel then starts a thread of the operating system for each message.

## Do Not Overload the Next System

With a small thread pool, the pool is the limit. With virtual threads, you must set one: a database with 50 connections cannot serve 5000 messages at the same time.

-   `concurrentConsumers` limits the messages in process.
    
-   `size` limits the messages in the queue, 1000 by default.
    

When the queue is full, the sender gets an exception. With other options on the sender, it waits or drops the message:

 
| Option of the sender | When the queue is full |
| --- | --- |
| None | The sender gets an `IllegalStateException` |
| `blockWhenFull=true` | The sender waits until there is space |
| `blockWhenFull=true&offerTimeout=5000` | The sender waits for 5 seconds at most, and gets an exception then |
| `discardWhenFull=true` | The message is dropped without an error |

**Java**

```java
from("jms:queue:orders")
    .to("seda:orders?size=5000&blockWhenFull=true");
```

**XML**

```xml
<route>
    <from uri="jms:queue:orders"/>
    <to uri="seda:orders?size=5000&amp;blockWhenFull=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders
      steps:
        - to:
            uri: seda:orders
            parameters:
              size: 5000
              blockWhenFull: true
```

The messages of a SEDA queue are only in memory. See [SEDA](../components/4.22.x/seda-component.md) for what this means when the application stops.

## Find Problems

-   **Is it on?** At startup, the log has `The type of thread enabled is: VIRTUAL`.
    
-   **Which thread is it?** In a [Log](../components/4.22.x/eips/log-eip.md) step, `${threadName}` is the name of the thread, such as `Camel (shop) thread #5 - seda://orders`.
    
-   **Threads that cannot give away their thread of the operating system** are _pinned_. On Java 21 to 23, this happens when code waits inside `synchronized`. Use Java 24 or later, where [this is solved](https://openjdk.org/jeps/491), or a `ReentrantLock`. Native code pins a thread on all versions.
    

To find pinned threads, record the application with the JDK Flight Recorder, and look for the event `jdk.VirtualThreadPinned`:

```bash
java -XX:StartFlightRecording=filename=recording.jfr -jar myapp.jar
jfr print --events jdk.VirtualThreadPinned recording.jfr
```

## Values for the Code You Call: ContextValue

This is for authors of components and libraries. In a route, use a [variable](variables.md) or an exchange property instead. They go with the message, also to another thread.

Java code often keeps a value, such as the current user, in a `ThreadLocal`. With thousands of threads, this needs memory, and you must not forget to remove the value. Java 25 has `ScopedValue` for this. `ContextValue` of Camel uses it on Java 25 when virtual threads are on, and a `ThreadLocal` otherwise:

_Java-only: a value for the code that is called_

```java
private static final ContextValue<String> TENANT = ContextValue.newInstance("tenant");

public void handle() {
    // the value is there until process() has ended
    ContextValue.where(TENANT, "acme", () -> process());
}

private void process() {
    String tenant = TENANT.get();
}
```

You cannot change the value inside the scope. When you must, use `ContextValue.newThreadLocal("counter", Counter::new)`.

## See Also

-   [Threading Model](threading-model.md), for thread pools and their sizes
    
-   [Performance and Clustering](performance-and-clustering.md)