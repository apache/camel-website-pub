# Threads

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Threads EIP hands the message to a thread pool. The next steps of the route run there, and several messages can be processed at the same time.

## Example

Five threads do the slow work. The one thread of the [SEDA](../seda-component.md) consumer only hands over the messages:

**Java**

```java
from("seda:a")
    .threads(5)
    .to("bean:slowService");
```

**XML**

```xml
<route>
  <from uri="seda:a"/>
  <threads poolSize="5"/>
  <to uri="bean:slowService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - threads:
            poolSize: 5
        - to:
            uri: bean:slowService
```

The messages can overtake each other, as they are processed at the same time.

> **Tip**
> Many consumers can do this themselves, with an option such as `concurrentConsumers`. Look there first. The Threads EIP is for a consumer without such an option, or when only the last part of the route is slow.

## Which Thread Runs a Route

The consumer at the start of the route decides which thread routes a message:

-   Most consumers route the message in their own thread, such as the JMS listener thread, the thread of the HTTP server, or the timer thread.
    
-   [Direct](../direct-component.md) has no thread of its own: the route runs in the thread of the caller that sends to the `direct` endpoint.
    
-   [SEDA](../seda-component.md) hands the message to the consumer threads of the SEDA endpoint.
    
-   The Threads EIP, and EIPs with `parallelProcessing` (such as [Split](split-eip.md) and [Multicast](multicast-eip.md)), hand the message to a thread pool.
    

In a transacted route, the Threads EIP does not hand off the message: the remaining steps run in the same thread, as the transaction is bound to that thread.

> **Note**
> The Threads EIP hands off the remaining steps to another thread, but a caller that waits for the message to complete still waits until these steps are done. For example, a Split or Multicast without `parallelProcessing` routes its parts one at a time: it starts the next part when the previous part is done, also when the part uses `threads`. A JMS consumer without `asyncConsumer=true` waits for the message to complete before it takes the next message, and an HTTP consumer waits for the reply to send it back to the client. To process messages at the same time, use `parallelProcessing` on the EIP, the concurrency options of the consumer (such as `concurrentConsumers` of [JMS](../jms-component.md) and SEDA), or `asyncConsumer=true` on JMS.

## When All Threads Are Busy

Messages wait in a queue in memory when all threads are busy. This is what happens when more and more messages come:

  
| Option | What happens | Default |
| --- | --- | --- |
| `poolSize` | Up to this number, each message gets a thread | 10 |
| `maxQueueSize` | Then the messages wait in the queue. With `0` there is no queue. | 1000 |
| `maxPoolSize` | When the queue is full, more threads start, up to this number | 20 |
| `rejectedPolicy` | When there is nothing left, the thread that brings the message does the work itself (`CallerRuns`). This slows down the consumer, and no message is lost. | `CallerRuns` |

So `threads(5)` can have more than five threads, but only when 1000 messages wait. To have never more than five, set both sizes. This pool also has a small queue:

**Java**

```java
from("seda:a")
    .threads(5).maxPoolSize(5).maxQueueSize(20)
    .to("bean:slowService");
```

**XML**

```xml
<route>
  <from uri="seda:a"/>
  <threads poolSize="5" maxPoolSize="5" maxQueueSize="20"/>
  <to uri="bean:slowService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - threads:
            poolSize: 5
            maxPoolSize: 5
            maxQueueSize: 20
        - to:
            uri: bean:slowService
```

The other values of `rejectedPolicy` are:

-   `Abort`: the message fails with a `RejectedExecutionException`, and the [error handler](../../../manual/error-handler.md) of the route handles it.
    
-   `Block`: the thread waits until there is room in the queue.
    

The policies `Discard` and `DiscardOldest` of the JDK, which drop messages without an error, are not supported.

## Name and Share a Pool

`threadName` gives the threads a name that you find in the log and in a thread dump. Without it, they are called _Threads_.

To use one pool in many routes, or to change the defaults for all of them, see the [Threading Model](../../../manual/threading-model.md). Give the id of the pool, or of the thread pool profile, as `executorService`.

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