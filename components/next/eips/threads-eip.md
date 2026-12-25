# Threads

How can I decouple the continued routing of a message from the current thread?

![image](_images/eip/MessagingAdapterIcon.gif)

Submit the message to a thread pool, which then is responsible for the continued routing of the message.

In Camel, this is implemented as the Threads EIP.

## Options

The Threads eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **executorService** | To refer to a custom thread pool or use a thread pool profile (as overlay). |  | ExecutorService |
| **poolSize** | Sets the core pool size (number of threads to keep in the pool, even if idle). |  | Integer |
| **maxPoolSize** | Sets the maximum pool size (the upper bound of threads in the pool). |  | Integer |
| **keepAliveTime** | Sets the keep alive time for idle threads before they are terminated. Only applies to threads above the core pool size. |  | Long |
| **timeUnit** | 
Sets the time unit for the keep alive time. By default SECONDS is used.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 |  | TimeUnit |
| **maxQueueSize** | Sets the maximum number of tasks in the work queue. Use 0 or -1 for no work queue: each task goes directly to a thread, up to maxPoolSize threads, and then the rejected policy applies. Use Integer.MAX\_VALUE for an unbounded queue. |  | Integer |
| **allowCoreThreadTimeOut** | Whether idle core threads are allowed to timeout and therefore can shrink the pool size below the core pool size. | false | Boolean |
| **threadName** | Sets the thread name pattern to use for naming threads created by this thread pool. | Threads | String |
| **rejectedPolicy** | 

Sets the handler for tasks which cannot be executed by the thread pool.

Enum values:

-   Abort
    
-   CallerRuns
    
-   Block
    





 |  | ThreadPoolRejectedPolicy |
| **callerRunsWhenRejected** | Whether to use the caller thread as fallback when a task is rejected being added to the thread pool (when it is full). This is only used as fallback if no rejectedPolicy has been configured, or the thread pool has no configured rejection handler. | true | Boolean |

## Message Body

The message body at each side of the Threads EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Continues the routing on another thread: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Threads eip has no exchange properties.

## Using Threads EIP

The example below will add a Thread pool with a pool size of five threads before sending to `mock:result`.

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:a")
  .threads(5)
  .to("mock:result");
```

```xml
<route>
    <from uri="seda:a"/>
    <threads poolSize="5"/>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - threads:
            poolSize: 5
        - to:
            uri: mock:result
```

And to use a thread pool with a task queue of only 20 elements:

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:a")
  .threads(5).maxQueueSize(20)
  .to("mock:result");
```

```xml
<route>
    <from uri="seda:a"/>
    <threads poolSize="5" maxQueueSize="20"/>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - threads:
            poolSize: 5
            maxQueueSize: 20
        - to:
            uri: mock:result
```

And you can also use a thread pool with no queue (meaning that a task cannot be pending on a queue):

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:a")
  .threads(5).maxQueueSize(0)
  .to("mock:result");
```

```xml
<route>
    <from uri="seda:a"/>
    <threads poolSize="5" maxQueueSize="0"/>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - threads:
            poolSize: 5
            maxQueueSize: 0
        - to:
            uri: mock:result
```

### Which thread runs a route

The consumer at the start of the route decides which thread routes a message:

-   Most consumers route the message in their own thread, such as the JMS listener thread, the thread of the HTTP server, or the timer thread.
    
-   [Direct](../direct-component.md) has no thread of its own: the route runs in the thread of the caller that sends to the `direct` endpoint.
    
-   [SEDA](../seda-component.md) hands the message to the consumer threads of the SEDA endpoint.
    
-   The Threads EIP, and EIPs with `parallelProcessing` (such as [Split](split-eip.md) and [Multicast](multicast-eip.md)), hand the message to a thread pool.
    

In a transacted route, the Threads EIP does not hand off the message: the remaining steps run in the same thread, as the transaction is bound to that thread.

> **Note**
> The Threads EIP hands off the remaining steps to another thread, but a caller that waits for the message to complete still waits until these steps are done. For example, a Split or Multicast without `parallelProcessing` routes its parts one at a time: it starts the next part when the previous part is done, also when the part uses `threads`. A JMS consumer without `asyncConsumer=true` waits for the message to complete before it takes the next message, and an HTTP consumer waits for the reply to send it back to the client. To process messages at the same time, use `parallelProcessing` on the EIP, the concurrency options of the consumer (such as `concurrentConsumers` of [JMS](../jms-component.md) and SEDA), or `asyncConsumer=true` on JMS.

### About rejected tasks

The Threads EIP uses a thread pool which has a worker queue for tasks. When the worker queue is full, the pool starts more threads, up to `maxPoolSize`. When the queue is full and the pool has `maxPoolSize` threads, the task is rejected.

You can customize how to react upon this using the `rejectedPolicy` and `callerRunsWhenRejected` options. The latter is used to easily switch between the two most common and recommended settings. Either let the current caller thread execute the task (i.e. it will become synchronous), but also give time for the thread pool to process its current tasks, without adding more tasks (self throttling). This is the default behavior.

The `Abort` policy, means the task is rejected, and a `RejectedExecutionException` is thrown.

> **Important**
> The reject policy options `Discard` and `DiscardOldest` is deprecated in Camel 3.x and removed in Camel 4 onwards.

### Default values

The Threads EIP uses the default values from the default [Thread Pool Profile](../../../manual/threading-model.md). If the profile has not been altered, then the default profile is as follows:

  
| Option | Default | Description |
| --- | --- | --- |
| **poolSize** | `10` | Sets the default core pool size (minimum number of threads to keep in pool) |
| **keepAliveTime** | `60` | Sets the default keep-alive time (in seconds) for inactive threads |
| **maxPoolSize** | `20` | Sets the default maximum pool size |
| **maxQueueSize** | `1000` | Sets the default maximum number of tasks in the work queue. Use `0` or `-1` for no work queue, or `Integer.MAX_VALUE` for an unbounded queue. |
| **allowCoreThreadTimeOut** | `true` | Sets default whether to allow core threads to timeout |
| **rejectedPolicy** | `CallerRuns` | Sets the default handler for tasks which cannot be executed by the thread pool. Has three options: `Abort`, `CallerRuns`, `Block`. |

### See Also

See [Threading Model](../../../manual/threading-model.md)