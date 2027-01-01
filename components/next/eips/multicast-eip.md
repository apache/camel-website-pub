# Multicast

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A Multicast sends the same message to several places. Each gets its own copy, and the route goes on when all are done. The places are fixed in the route.

![The icon of the Recipient List pattern: one message goes to three receivers](_images/eip/RecipientListIcon.gif)

 
| Use | When |
| --- | --- |
| Multicast | The places are always the same. |
| [Recipient List](recipientList-eip.md) | The places depend on the message. |
| [Wire Tap](wireTap-eip.md) | The route must not wait, and needs no reply. |
| [Split](split-eip.md) | Each place or thread gets another part of the message. |

## Example

The message goes to `direct:b`, then to `direct:c`, then to `direct:d`. When the three are done, the route goes on with `mock:result`:

**Java**

```java
from("direct:a")
    .multicast()
        .to("direct:b")
        .to("direct:c")
        .to("direct:d")
    .end()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <multicast>
        <to uri="direct:b"/>
        <to uri="direct:c"/>
        <to uri="direct:d"/>
    </multicast>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - multicast:
            steps:
              - to:
                  uri: direct:b
              - to:
                  uri: direct:c
              - to:
                  uri: direct:d
        - to:
            uri: mock:result
```

In Java, `end()` says where the Multicast ends. Without it, `mock:result` is a fourth place in the block.

The route above, drawn by Camel:

![Diagram: from direct:a to a multicast with direct:b, direct:c and direct:d next to each other, and then to mock:result](_images/eip/route-multicast.png)

After the Multicast, the message is the reply of the **last** place in the block. The replies of the others are lost. To combine them, see [Combining the replies](#_aggregating). To go on with the message as it was before, see [Going on with the original message](#_continue_with_the_original_message).

## Several steps for one place

Each step in the block gets its own copy of the message, also a `setHeader`, a `setBody` or a `process`. So a header that is set in the block is not there in the next step.

When a place needs several steps, put them in a [Pipeline](pipeline-eip.md), or in a route of their own. Here, only the message to `direct:b` gets the header `priority`:

**Java**

```java
from("direct:a")
    .multicast()
        .pipeline()
            .setHeader("priority", constant("high"))
            .to("direct:b")
        .end()
        .to("direct:c")
    .end();
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <multicast>
        <pipeline>
            <setHeader name="priority">
                <constant>high</constant>
            </setHeader>
            <to uri="direct:b"/>
        </pipeline>
        <to uri="direct:c"/>
    </multicast>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - multicast:
            steps:
              - pipeline:
                  steps:
                    - setHeader:
                        name: priority
                        expression:
                          constant:
                            expression: high
                    - to:
                        uri: direct:b
              - to:
                  uri: direct:c
```

## At the same time

By default, the places get the message one after the other. With `parallelProcessing`, they get it at the same time, and the route waits for the slowest. With a `timeout`, it goes on when the time is over:

![Without options, direct:b, direct:c and direct:d run one after the other, and then the next step. With parallelProcessing, they start together and the next step runs after the slowest. With a timeout, the next step runs when the time is over, without the reply of direct:c](_images/eip/multicast-timeline.svg)

This example waits for two seconds at most:

**Java**

```java
from("direct:a")
    .multicast().parallelProcessing().timeout(2000)
        .to("direct:b")
        .to("direct:c")
        .to("direct:d")
    .end()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <multicast parallelProcessing="true" timeout="2000">
        <to uri="direct:b"/>
        <to uri="direct:c"/>
        <to uri="direct:d"/>
    </multicast>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - multicast:
            parallelProcessing: true
            timeout: 2000
            steps:
              - to:
                  uri: direct:b
              - to:
                  uri: direct:c
              - to:
                  uri: direct:d
        - to:
            uri: mock:result
```

Good to know:

-   A `timeout` needs `parallelProcessing`. Without it, the route does not start.
    
-   A place that is too late is not stopped. It runs to its end, but its reply is dropped.
    
-   The method `timeout` of an [`AggregationStrategy`](#_aggregating) is called for each place that is too late.
    
-   When no reply came in time, the route goes on with the original message, without an error.
    
-   After the Multicast, the route runs on a thread of the pool. With `synchronous=true`, it goes on with the thread that it had before.
    
-   The threads come from a pool of 10 to 20 threads. To use your own pool, set `executorService`, see [Threading Model](../../../manual/threading-model.md).
    

## Combining the replies

An `AggregationStrategy` makes one message out of the replies. Camel calls it for each reply. This one puts the replies in a list:

_Java-only: an `AggregationStrategy` that collects the replies in a list_

```java
package com.acme;

public class CollectReplies implements AggregationStrategy {

    @Override
    public Exchange aggregate(Exchange oldExchange, Exchange newExchange) {
        if (oldExchange == null) {
            // the first reply
            List<Object> replies = new ArrayList<>();
            replies.add(newExchange.getMessage().getBody());
            newExchange.getMessage().setBody(replies);
            return newExchange;
        }
        List<Object> replies = oldExchange.getMessage().getBody(List.class);
        replies.add(newExchange.getMessage().getBody());
        return oldExchange;
    }
}
```

**Java**

```java
from("direct:a")
    .multicast(new CollectReplies())
        .to("direct:b")
        .to("direct:c")
        .to("direct:d")
    .end()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <multicast aggregationStrategy="#class:com.acme.CollectReplies">
        <to uri="direct:b"/>
        <to uri="direct:c"/>
        <to uri="direct:d"/>
    </multicast>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - multicast:
            aggregationStrategy: "#class:com.acme.CollectReplies"
            steps:
              - to:
                  uri: direct:b
              - to:
                  uri: direct:c
              - to:
                  uri: direct:d
        - to:
            uri: mock:result
```

The replies come in the order of the places in the block, also with `parallelProcessing`. With `streaming=true`, they come in the order in which they are ready.

In the strategy, `newExchange` has these exchange properties:

 
| Exchange property | Value |
| --- | --- |
| `CamelMulticastIndex` | The number of the place in the block. The first is `0`. |
| `CamelToEndpoint` | The endpoint that the message was sent to. |
| `CamelFailureRouteId`, `CamelFailureEndpoint` | When the place failed: the route in which it failed, and the last endpoint that the message was sent to. |

There are more strategies that you do not need to write, such as `AggregationStrategies.groupedBody()`, see [Aggregate](aggregate-eip.md).

## Going on with the original message

To drop the replies, and go on with the message as it was before the Multicast, use the strategy `useOriginal`:

**Java**

```java
from("direct:a")
    .multicast(AggregationStrategies.useOriginal())
        .to("direct:b")
        .to("direct:c")
        .to("direct:d")
    .end()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:a"/>
    <multicast aggregationStrategy="#class:org.apache.camel.processor.aggregate.UseOriginalAggregationStrategy">
        <to uri="direct:b"/>
        <to uri="direct:c"/>
        <to uri="direct:d"/>
    </multicast>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:a
      steps:
        - multicast:
            aggregationStrategy: "#class:org.apache.camel.processor.aggregate.UseOriginalAggregationStrategy"
            steps:
              - to:
                  uri: direct:b
              - to:
                  uri: direct:c
              - to:
                  uri: direct:d
        - to:
            uri: mock:result
```

When a place fails, the message still fails. In Java, `useOriginal(false)` drops the exceptions, too.

To combine the replies with the original message, implement the method with three parameters in your strategy, `aggregate(Exchange oldExchange, Exchange newExchange, Exchange inputExchange)`. The `inputExchange` is the message that came to the Multicast.

## When a place fails

 
| The Multicast has | When one place fails |
| --- | --- |
| No option | The other places still get the message. Then the route fails with the exception, and the steps after the Multicast do not run. |
| An `AggregationStrategy` of your own | The other places still get the message. The strategy decides: `newExchange.getException()` has the exception. The route fails only when the exchange that the strategy returns has an exception. |
| `stopOnException=true` | The places after it do not get the message, and the route fails. When you use `parallelProcessing`, they may already have it. |

When the place is a route with an error handler that _handles_ the exception, such as `onException` with `handled(true)`, it counts as successful, and its message is the reply. With `stopOnException=true`, the Multicast stops then, too: the steps after it do not run, and the caller gets this message.

In this example, `MyProcessor` throws an exception. So `direct:baz` does not get the message, and neither does `mock:result`:

**Java**

```java
from("direct:start")
    .multicast().stopOnException()
        .to("direct:foo")
        .to("direct:bar")
        .to("direct:baz")
    .end()
    .to("mock:result");

from("direct:foo").to("mock:foo");

from("direct:bar").process(new MyProcessor()).to("mock:bar");

from("direct:baz").to("mock:baz");
```

**XML**

```xml
<routes>
    <route>
        <from uri="direct:start"/>
        <multicast stopOnException="true">
            <to uri="direct:foo"/>
            <to uri="direct:bar"/>
            <to uri="direct:baz"/>
        </multicast>
        <to uri="mock:result"/>
    </route>

    <route>
        <from uri="direct:foo"/>
        <to uri="mock:foo"/>
    </route>

    <route>
        <from uri="direct:bar"/>
        <process ref="myProcessor"/>
        <to uri="mock:bar"/>
    </route>

    <route>
        <from uri="direct:baz"/>
        <to uri="mock:baz"/>
    </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - multicast:
            stopOnException: true
            steps:
              - to:
                  uri: direct:foo
              - to:
                  uri: direct:bar
              - to:
                  uri: direct:baz
        - to:
            uri: mock:result
- route:
    from:
      uri: direct:foo
      steps:
        - to:
            uri: mock:foo
- route:
    from:
      uri: direct:bar
      steps:
        - process:
            ref: myProcessor
        - to:
            uri: mock:bar
- route:
    from:
      uri: direct:baz
      steps:
        - to:
            uri: mock:baz
```

## The first reply only

To ask several services and use the fastest answer, combine `parallelProcessing`, `streaming` and `timeout` with this strategy:

_Java-only: an `AggregationStrategy` that keeps the first successful reply_

```java
public class FirstReplyAggregationStrategy implements AggregationStrategy {

    @Override
    public Exchange aggregate(Exchange oldExchange, Exchange newExchange) {
        if (oldExchange == null) {
            return newExchange;
        }
        if (oldExchange.getException() != null && newExchange.getException() == null) {
            // the first reply failed, so use this one
            return newExchange;
        }
        // keep the first good reply
        return oldExchange;
    }
}
```

The route still waits until all have replied, or until the `timeout`. When all fail, the route fails with the first exception.

## When the body can change

The message is copied, but not the object in the body. When the body is a `Map`, a list or an object of your own, all places have the same one, and see the changes of the others.

To prevent this, make a copy of the body in `onPrepare`. Camel calls it for each place:

**Java**

```java
from("direct:start")
    .multicast().onPrepare(new CopyMap())
        .to("direct:b")
        .to("direct:c")
    .end();
```

**XML**

```xml
<camel>
    <bean name="copyMap" type="com.acme.CopyMap"/>

    <route>
        <from uri="direct:start"/>
        <multicast onPrepare="#copyMap">
            <to uri="direct:b"/>
            <to uri="direct:c"/>
        </multicast>
    </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: copyMap
      type: com.acme.CopyMap

- route:
    from:
      uri: direct:start
      steps:
        - multicast:
            onPrepare: "#copyMap"
            steps:
              - to:
                  uri: direct:b
              - to:
                  uri: direct:c
```

_Java-only: a Processor that copies the body_

```java
public class CopyMap implements Processor {
    @Override
    public void process(Exchange exchange) {
        Map<?, ?> body = exchange.getMessage().getBody(Map.class);
        exchange.getMessage().setBody(new HashMap<>(body));
    }
}
```

Text, numbers and other objects that cannot change need no copy.

The processor does not know for which place it makes the copy. When a place needs something of its own, use a [Pipeline](pipeline-eip.md) as shown in [Several steps for one place](#_each_step_in_the_block_is_one_output).

## Options

The Multicast eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **aggregationStrategy** | Reference to the AggregationStrategy to assemble the replies from the multicasts into a single outgoing message. By default Camel uses the last reply as the outgoing message. |  | AggregationStrategy |
| **aggregationStrategyMethodName** | The method name to use when using a POJO as the AggregationStrategy. |  | String |
| **aggregationStrategyMethodAllowNull** | If true then null is used as the oldExchange when there is no data to aggregate, when using POJOs as the AggregationStrategy. | false | Boolean |
| **parallelAggregate** | **Deprecated** If enabled then the aggregate method on AggregationStrategy can be called concurrently. Notice that this would require the implementation of AggregationStrategy to be implemented as thread-safe. By default this is false meaning that Camel synchronizes the call to the aggregate method. Though in some use-cases this can be used to achieve higher performance when the AggregationStrategy is implemented as thread-safe. | false | Boolean |
| **parallelProcessing** | If enabled then sending messages to the multicasts occurs concurrently. The caller thread still waits until all messages are fully processed before it continues. | false | Boolean |
| **synchronous** | When enabled then the same thread is used to continue routing after the multicast is complete, even if parallel processing is enabled. | false | Boolean |
| **streaming** | If enabled then Camel will process replies out-of-order, in the order they come back. If disabled, Camel will process replies in the same order as defined by the multicast. | false | Boolean |
| **stopOnException** | If enabled then stops further multicast processing if an exception or failure occurred during processing of an exchange, and the caused exception will be thrown. It also stops when the exception was handled by the error handler, such as by onException. The default behavior is to not stop but continue processing till the end. | false | Boolean |
| **timeout** | Total timeout in millis when using parallel processing. If the multicast has not been able to process all replies within the given timeframe, then the timeout triggers and the multicast breaks out and continues. Tasks that are still running when the timeout is reached may continue to run. | 0 | String |
| **executorService** | Reference to a custom thread pool to use for parallel processing. Setting this option implies parallel processing. |  | ExecutorService |
| **onPrepare** | Reference to a processor for preparing the exchange to be sent. Can be used to deep-clone messages that should be sent. |  | Processor |
| **shareUnitOfWork** | Shares the unit of work with the parent and each of the multicast exchanges. By default each multicast exchange has its own individual unit of work. | false | Boolean |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Multicast EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What the last output ends with, unless an aggregationStrategy is set.
Not known when `aggregationStrategy` is set.

 |
| **Steps** | `unchanged` | Each output gets a copy of the body. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Multicast eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelMulticastIndex** | An index counter that increases for each Exchange being multicasted. The counter starts from 0. |  | int |
| **CamelMulticastComplete** | Whether this Exchange is the last. |  | boolean |
| **CamelToEndpoint** | Endpoint URI where this Exchange is being sent to. |  | String |