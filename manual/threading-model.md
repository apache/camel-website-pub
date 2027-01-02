# Threading Model

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A route runs in the thread of its consumer, from the first step to the last. Only a few steps hand the message to another thread, and they use a thread pool of Camel for this. This page shows which thread runs what, and how to set the size of the pools.

## Which Thread Runs My Route?

  
| Route or step | Runs in | The name of the thread ends with |
| --- | --- | --- |
| `from("timer:tick")`, `file`, `scheduler` | A thread of the consumer | `timer://tick` |
| `from("platform-http:/orders")` | A thread of the HTTP server | `vert.x-worker-thread-0` |
| `from("direct:orders")` | The thread of the caller | `timer://tick` |
| `from("seda:orders")` | An own thread, one for each of the `concurrentConsumers` | `seda://orders` |
| Wire Tap | A pool for the copy. The route goes on in its own thread. | `WireTap` |
| Split and Multicast with `parallelProcessing` | A pool for the parts. The route goes on in _a thread of this pool_. | `Split` |
| Threads | A pool for the rest of the route | `Threads` |
| `to("http:...")`, `to("sql:...")` and most other endpoints | The same thread, which waits for the answer |  |

The complete name is for example `Camel (my-app) thread #11 - timer://tick`. To see the names in your own application, write `${threadName}` in a log message, or run `camel cmd thread-dump`.

The picture follows one message through a parallel [Split](../components/4.22.x/eips/split-eip.md), a [Wire Tap](../components/4.22.x/eips/wireTap-eip.md) and the [Threads EIP](../components/4.22.x/eips/threads-eip.md):

![The consumer thread runs the route until a parallel split hands the items to the pool of the split; the route goes on in a thread of that pool; the wire tap runs its copy in its own pool; and the threads EIP hands the rest of the route to its pool](_images/threading-model-thread-hand-off.svg)

> **Note**
> A caller that waits for the message, such as a Split without `parallelProcessing`, still waits when the route hands the message to another thread. See the [Threads EIP](../components/4.22.x/eips/threads-eip.md) for details.

## Example: Set the Size of a Pool

This route handles the lines of a file in parallel, but not more than five at a time, as the database should not get more work. Write a _thread pool profile_ with a name in `application.properties`:

```properties
camel.threadpool.config[lines].pool-size = 5
camel.threadpool.config[lines].max-pool-size = 5
```

And use the name in the route:

**Java**

```java
from("file:inbox")
    .split(body().tokenize("\n")).streaming()
        .parallelProcessing().executorService("lines")
        .to("direct:saveLine")
    .end();
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <split streaming="true" parallelProcessing="true" executorService="lines">
        <tokenize token="\n"/>
        <to uri="direct:saveLine"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - split:
            streaming: true
            parallelProcessing: true
            executorService: lines
            expression:
              tokenize:
                token: "\n"
            steps:
              - to:
                  uri: direct:saveLine
```

`executorService` takes the name of a profile, or of an `ExecutorService` in the [registry](registry.md). Each step that uses a profile gets its own pool. Two steps that use the same `ExecutorService` share it.

## How a Pool Grows

![A pool with poolSize 2, maxQueueSize 5 and maxPoolSize 4 gets ten tasks. Tasks 1 and 2 start threads, tasks 3 to 7 wait in the queue, tasks 8 and 9 start more threads, and task 10 runs in the thread of the caller.](_images/thread-pool-growth.svg)

> **Important**
> A pool gets more than `poolSize` threads only when the queue is _full_. With the defaults, that is 10 threads until 1000 tasks are waiting. To have more work done at the same time, set a higher `poolSize`, not only a higher `maxPoolSize`.

  
| Option | Default | What it does |
| --- | --- | --- |
| `poolSize` | `10` | The threads that are started first |
| `maxQueueSize` | `1000` | How many tasks can wait. With `0` or `-1`, there is no queue: each task goes directly to a thread, up to `maxPoolSize`. With `Integer.MAX_VALUE`, the queue is never full, so the pool never has more than `poolSize` threads. |
| `maxPoolSize` | `20` | The highest number of threads |
| `rejectedPolicy` | `CallerRuns` | What happens to a task when the queue is full and all threads are busy, see [When a Pool Is Full](#rejected-policy) |
| `keepAliveTime` | `60` | After how many seconds a thread without work stops |
| `allowCoreThreadTimeOut` | `true` | If the first `poolSize` threads can stop, too |

In a scheduled thread pool, `0` or `-1` for `maxQueueSize` means that the queue has no limit.

### Change the Defaults for All Pools

A profile of your own takes the options that you do not set from the _default profile_. You can change the default profile, too:

**Application Properties**

```properties
camel.threadpool.pool-size = 5
camel.threadpool.max-pool-size = 10
```

**Java**

```java
ThreadPoolProfile profile = camelContext.getExecutorServiceManager().getDefaultThreadPoolProfile();
profile.setPoolSize(5);
profile.setMaxPoolSize(10);
```

## When a Pool Is Full

  
| `rejectedPolicy` | What happens | Good for |
| --- | --- | --- |
| `CallerRuns` | The thread that wanted to hand over the task runs it itself. While it does, it cannot take more messages. | Most routes. No task is lost, and the route slows down by itself. This is the default. |
| `Abort` | The task fails with a `RejectedExecutionException`, which the [error handler](error-handler.md) gets | HTTP services, where a fast error is better than a slow answer |
| `Block` | The thread waits until there is a place, without a time limit | Consumers of a message broker, and batch jobs |

A pool that is shut down runs no new task, whatever the policy. This happens when a route uses a pool that is shut down by its owner, for example a shared pool, or when the route is removed. The [Threads](../components/4.22.x/eips/threads-eip.md) and [Wire Tap](../components/4.22.x/eips/wireTap-eip.md) EIPs then fail the message with a `RejectedExecutionException`, so it is not lost without an error.

## Virtual Threads

With virtual threads, Camel does not need pools of a fixed size, as a virtual thread that waits costs almost nothing. To turn them on:

```properties
camel.main.virtualThreadsEnabled = true
```

You can also use the system property `-Dcamel.threads.virtual.enabled=true`. See [Virtual Threads](virtual-threads.md) for the components that support them, and for what to watch out for.

Camel still uses platform threads for pools with only one thread, for threads that are not daemon threads, and when `poolSize` is zero and there is no queue.

### Limit the Number of Virtual Threads

With virtual threads, there is no queue. `maxQueueSize` is then the highest number of tasks that run _at the same time_, 1000 by default. With `0` or `-1`, there is no limit. `poolSize` and `maxPoolSize` have no effect, but `maxPoolSize` must still not be lower than `poolSize`. Only in a scheduled pool, `poolSize` is the number of threads that run the scheduled tasks.

When the limit is reached, the `rejectedPolicy` decides:

 
| `rejectedPolicy` | What happens |
| --- | --- |
| `CallerRuns` | The caller waits for a free place, but not longer than `keepAliveTime`. Then, it runs the task itself. |
| `Abort` | The caller waits in the same way. Then, the task fails with a `RejectedExecutionException`. |
| `Block` | The caller waits until there is a place, without a time limit |

A caller that waits is blocked. This costs little for a virtual thread, but a platform thread, such as one of an HTTP server, cannot do other work.

> **Note**
> A task that gives more work to its _own_ pool, such as a parallel Split inside a parallel Split, never waits: when there is no free place, it runs this work itself at once, whatever the policy. Otherwise, it could wait for the place that it has itself. This work is not counted in the limit.

## Create a Pool in Java

  
|  | Profile | Thread pool |
| --- | --- | --- |
| What it is | The settings for pools | One pool, an `ExecutorService` |
| In a route | Each step gets its own pool | All steps share it |
| In Java | `ThreadPoolProfileBuilder` | `ThreadPoolBuilder` |

```java
// a profile
ThreadPoolProfile lines = new ThreadPoolProfileBuilder("lines")
        .poolSize(5).maxPoolSize(5).build();
getContext().getExecutorServiceManager().registerThreadPoolProfile(lines);

// one pool for two steps
ExecutorService shared = new ThreadPoolBuilder(getContext())
        .poolSize(5).maxPoolSize(5).build("shared");

from("direct:start")
    .multicast().parallelProcessing().executorService(shared)
        .to("direct:a", "direct:b")
    .end()
    .wireTap("direct:audit").executorService(shared);
```

The options that you do not set come from the default profile.

## Names of the Threads

The names are made from this pattern:

```text
Camel (#camelId#) thread ##counter# - #name#
```

 
| Placeholder | Value |
| --- | --- |
| `#camelId#` | The name of the CamelContext |
| `#counter#` | A number, different for each thread |
| `#name#` | What the thread is for, such as `seda://orders` |
| `#longName#` | The same with all options of the endpoint |

To change the pattern:

**Application Properties**

```properties
camel.main.thread-name-pattern = Riding the thread #counter#
```

**Java**

```java
camelContext.getExecutorServiceManager().setThreadNamePattern("Riding the thread #counter#");
```

## For Component Developers

Create the pools of your component with the `ExecutorServiceManager`, from `CamelContext.getExecutorServiceManager()`, and not with the JDK. The pools then use the profiles and the names of this page, can use virtual threads, are visible in [JMX](jmx.md) under `threadpools`, and are shut down when Camel stops.

To shut down a pool yourself:

 
| Method | What it does |
| --- | --- |
| `shutdown` | The pool takes no new tasks |
| `shutdownGraceful` | The same, and waits for the running tasks. After 10 seconds, or the timeout that you give, it calls `shutdownNow`, and waits for the same time again. Camel logs the progress every 2 seconds. |
| `shutdownNow` | Interrupts the running tasks |
| `awaitTermination` | Waits until all tasks are done, or for the timeout |

### Your Own Thread Pool Provider

To create the pools in another way, implement `org.apache.camel.spi.ThreadPoolFactory`. Camel Main, Spring Boot and Spring XML use a `ThreadPoolFactory` bean from the [registry](registry.md) when there is exactly one. You can also set it with `setThreadPoolFactory` on the `ExecutorServiceManager`.

## See Also

-   [Virtual Threads](virtual-threads.md)
    
-   [Threads EIP](../components/4.22.x/eips/threads-eip.md)
    
-   [SEDA component](../components/4.22.x/seda-component.md)