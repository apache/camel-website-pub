# Delay

The Delay EIP is used for delaying messages during routing.

> **Note**
> The `delayer` option of a route or the `CamelContext` is not the Delay EIP. It is a debugging aid that sleeps before each step of the route. See [Delayer](../../../manual/delay-interceptor.md).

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

## Exchange properties

The Delay eip has no exchange properties.

## Example

The example below will delay all messages received on **seda:b** 1 second before sending them to **mock:result**.

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:b")
  .delay(1000)
  .to("mock:result");
```

```xml
<route>
    <from uri="seda:b"/>
    <delay>
        <constant>1000</constant>
    </delay>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - delay:
            expression:
              constant: "1000"
        - to:
            uri: mock:result
```

Note that delay creates its own block, so some DSLs (including Java) require the delay block be closed:

_Java-only: closing the delay block with end() in Java DSL_

```java
from("direct:delayBlockExample")
    .to("direct:getJobState")
    .loopDoWhile(simple("${body.state} == 'NOT_DONE'"))
        .log(LoggingLevel.DEBUG, "Pausing")
        .delay(10000)
            .syncDelayed()
        .end() // we must end the delay or else the log statement will be executed in each loop iteration
        .to("direct:getJobState")
    .end()
    .log("and we're done");
```

The delayed value can be a dynamic [Expression](../../../manual/expression.md).

For example, to delay a random between 1 and 5 seconds, we can use the [Simple](../languages/simple-language.md) language:

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:b")
  .delay(simple("${random(1000,5000)}"))
  .to("mock:result");
```

```xml
<route>
    <from uri="seda:b"/>
    <delay>
        <simple>${random(1000,5000)}</simple>
    </delay>
    <to uri="mock:result"/>
</route>
```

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

You can also call a [Bean Method](../languages/bean-language.md) to compute the delayed value from Java code:

-   Java
    
-   XML
    
-   YAML
    

```java
from("activemq:foo")
  .delay().method("someBean", "computeDelay")
  .to("activemq:bar");
```

```xml
<route>
    <from uri="activemq:foo"/>
    <delay>
        <method ref="someBean" method="computeDelay"/>
    </delay>
    <to uri="activemq:bar"/>
</route>
```

```yaml
- route:
    from:
      uri: activemq
      parameters:
        destinationName: foo
      steps:
        - delay:
            expression:
              method:
                ref: someBean
                method: computeDelay
        - to:
            uri: activemq
            parameters:
              destinationName: bar
```

Then the bean would look something like this:

_Java-only: bean class to compute the delay value_

```java
public class SomeBean {
  public long computeDelay() {
     long delay = 0;
     // use java code to compute a delay value in millis
     return delay;
 }
}
```

## Asynchronous delaying

The Delayer uses non-blocking asynchronous delaying by default (`asyncDelayed=true`). Camel schedules the rest of the routing on a scheduled thread pool (`ScheduledExecutorService`), and the Delayer does not block a thread while the message waits.

The consumer thread is only free for other messages when the consumer of the route processes messages asynchronously. A consumer that waits for each message to complete still waits for the delayed message. For example, the JMS consumer does so unless `asyncConsumer=true` is set. A transacted exchange is always delayed synchronously.

You use `syncDelayed()` (`asyncDelayed=false`) to block the thread while delaying instead:

-   Java
    
-   XML
    
-   YAML
    

```java
from("activemq:queue:foo")
  .delay(1000).syncDelayed()
  .to("activemq:aDelayedQueue");
```

```xml
<route>
   <from uri="activemq:queue:foo"/>
   <delay asyncDelayed="false">
       <constant>1000</constant>
   </delay>
   <to uri="activemq:aDelayedQueue"/>
</route>
```

```yaml
- route:
    from:
      uri: activemq:queue:foo
      steps:
        - delay:
            expression:
              constant:
                expression: "1000"
            asyncDelayed: false
        - to:
            uri: activemq:aDelayedQueue
```