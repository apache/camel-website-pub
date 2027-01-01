# Delay

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Delay EIP holds a message for some time, and then the route goes on. Use it to give another system time to finish, or to wait between two tries.

## Example

The time is in milliseconds. Each message waits for one second:

**Java**

```java
from("seda:b")
    .delay(1000)
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <delay>
    <constant>1000</constant>
  </delay>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - delay:
            expression:
              constant:
                expression: "1000"
        - to:
            uri: mock:result
```

> **Note**
> Write `5000`, and not `5s`. The Delay EIP does not know the short form yet, and the message fails ([CAMEL-29083](https://issues.apache.org/jira/browse/CAMEL-29083)).

To delay every step of a route, to watch it while you test, use [the delayer](../../../manual/tracer.md#_using_delayer) instead.

## A Time That Depends on the Message

The time can be any [expression](../../../manual/expression.md). Here it is a random number between 1 and 5 seconds:

**Java**

```java
from("seda:b")
    .delay(simple("${random(1000,5000)}"))
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <delay>
    <simple>${random(1000,5000)}</simple>
  </delay>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - delay:
            expression:
              simple:
                expression: "${random(1000,5000)}"
        - to:
            uri: mock:result
```

Or a [method of a bean](../languages/bean-language.md) computes it:

**Java**

```java
from("seda:b")
    .delay().method("waiting", "millis")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <delay>
    <method ref="waiting" method="millis"/>
  </delay>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - delay:
            expression:
              method:
                ref: waiting
                method: millis
        - to:
            uri: mock:result
```

_Java-only: the bean_

```java
@BindToRegistry("waiting")
public class Waiting {

    public long millis(@Header("priority") String priority) {
        return "high".equals(priority) ? 0 : 2000;
    }
}
```

When the result is `null`, 0 or less, the message does not wait.

## Messages That Wait at the Same Time

No thread is blocked while a message waits. Camel takes the next message from the queue, and that one waits too. When five messages come at the same time, and each one waits for a second, all five are done after about a second.

This also means that they can overtake each other. To do one message after the other, use `syncDelayed` (`asyncDelayed=false`). The thread sleeps, and the five messages take five seconds:

**Java**

```java
from("seda:b")
    .delay(1000).syncDelayed()
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <delay asyncDelayed="false">
    <constant>1000</constant>
  </delay>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - delay:
            asyncDelayed: false
            expression:
              constant:
                expression: "1000"
        - to:
            uri: mock:result
```

Some consumers wait until the message is done before they take the next one, whatever the Delay EIP does. The [JMS](../jms-component.md) consumer does this, unless `asyncConsumer=true` is set. In a [transaction](transactional-client.md), the thread is always blocked.

## Long Delays

A message that waits is only in memory. When Camel stops, it waits for these messages, up to the [shutdown timeout](../../../manual/graceful-shutdown.md) of 45 seconds. When the application crashes, they are lost, unless the consumer reads them again.

So use the Delay EIP for seconds, not for hours. For a long time, let the message broker hold the message: [JMS](../jms-component.md) has the option `deliveryDelay`, and [AWS SQS](../aws2-sqs-component.md) has `delaySeconds`.

## Delay in a Loop

In Java, the steps after `delay` belong to the delay, until `end()`. In most routes this makes no difference. In a [Loop](loop-eip.md), or in another block, close the delay first. Otherwise the next `end()` closes the delay, and not the loop:

_Java-only: ask every 10 seconds until the job is done_

```java
from("direct:waitForJob")
    .to("direct:getJobState")
    .loopDoWhile(simple("${body} != 'DONE'"))
        .delay(10000).end() (1)
        .to("direct:getJobState")
    .end() (2)
    .log("The job is done");
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>The end of the delay</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>The end of the loop</td></tr></tbody></table>

## Options

The Delay eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression that determines the delay duration in milliseconds. |  | ExpressionDefinition |
| **asyncDelayed** | Enables asynchronous delay which means the thread will not block while delaying. | true | Boolean |
| **callerRunsWhenRejected** | Whether or not the caller should run the task when it was rejected by the thread pool. | true | Boolean |
| **executorService** | To use a custom thread pool if asyncDelay has been enabled. |  | ExecutorService |

## Message Body

The message body at each side of the Delay EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Waits: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).