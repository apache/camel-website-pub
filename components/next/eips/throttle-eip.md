# Throttle

How can I throttle messages to ensure that a specific endpoint does not get overloaded, or we don’t exceed an agreed SLA with some external service?

![image](_images/eip/MessagingAdapterIcon.gif)

Use a Throttler that controls the rate of how many or fast messages are flowing to the endpoint.

## Options

The Throttle eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression to set the maximum request count (for TotalRequests mode) or the maximum number of concurrent requests (for ConcurrentRequests mode). |  | ExpressionDefinition |
| **mode** | 
Sets the throttling mode. TotalRequests limits the total number of requests within a time period. ConcurrentRequests uses a leaky-bucket algorithm to limit the number of concurrent requests being processed at the same time.

Enum values:

-   TotalRequests
    
-   ConcurrentRequests
    





 | TotalRequests | ThrottlingMode |
| **correlationExpression** | The correlation expression to use for throttle grouping. Exchanges with the same correlation key are throttled together. |  | ExpressionSubElementDefinition |
| **executorService** | To use a custom thread pool (ScheduledExecutorService) by the throttler. |  | ExecutorService |
| **asyncDelayed** | Enables asynchronous delay which means the thread will not block while delaying. | false | Boolean |
| **callerRunsWhenRejected** | Whether or not the caller should run the task when it was rejected by the thread pool. | true | Boolean |
| **rejectExecution** | Whether or not throttler throws the ThrottlerRejectedExecutionException when the exchange exceeds the request limit. | false | Boolean |
| **timePeriodMillis** | Sets the time period during which the maximum request count is valid for. | 1000 | String |

## Message Body

The message body at each side of the Throttle EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Waits when the limit is reached: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Throttle eip has no exchange properties.

## Using Throttle

The below example will throttle messages received on seda:a before being sent to mock:result ensuring that a maximum of 3 messages is sent during a running 10-second window slot.

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:a")
  .throttle(3).timePeriodMillis(10000)
  .to("mock:result");
```

```xml
<route>
  <from uri="seda:a"/>
  <throttle timePeriodMillis="10000">
    <constant>3</constant>
  </throttle>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - throttle:
            timePeriodMillis: "10000"
            expression:
              constant:
                expression: "3"
        - to:
            uri: mock:result
```

To use 10-seconds window, we set the `timePeriodMillis` to ten-thousand. The default value is 1000 (i.e., 1 second), meaning that setting just `throttle(3)` has the effect of setting the maximum number of requests per second.

To throttle by 50 requests per second, it would look like this:

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:a")
  .throttle(50)
  .to("seda:b");
```

```xml
<route>
  <from uri="seda:a"/>
  <throttle>
    <constant>50</constant>
  </throttle>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - throttle:
            expression:
              constant:
                expression: "50"
        - to:
            uri: seda:b
```

### Dynamically changing maximum requests per period

The Throttler uses an [Expression](../../../manual/expression.md) to configure the number of requests. In all the examples from above, we used a [constant](../../4.22.x/languages/constant-language.md). However, the expression can be dynamic, such as determined from a message header from the current `Exchange`.

At runtime Camel evaluates the expression and converts the result to a `java.lang.Long` type. In the example below, we use a header from the message to determine the maximum requests per period. If the header is absent, then the Throttler uses the old value. This allows you to only provide a header if the value is to be changed:

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:a")
  .throttle(header("throttleValue")).timePeriodMillis(500)
  .to("seda:b")
```

```xml
<route>
  <from uri="seda:a"/>
  <throttle timePeriodMillis="500">
    <!-- use a header to determine how many messages to throttle per 0.5 sec -->
    <header>throttleValue</header>
  </throttle>
  <to uri="seda:b"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - throttle:
            timePeriodMillis: "500"
            expression:
              header:
                expression: throttleValue
        - to:
            uri: seda:b
```

### Asynchronous delaying

You can let the Throttler use non-blocking asynchronous delaying, which means Camel will use a scheduler to schedule a task to be executed in the future. The task will then continue routing. This allows the caller thread to not block and be able to service other messages, etc.

You enable asynchronous delaying using `asyncDelayed` as shown:

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:a")
  .throttle(100).asyncDelayed()
  .to("seda:b");
```

```xml
<route>
  <from uri="seda:a"/>
  <throttle asyncDelayed="true">
    <constant>100</constant>
  </throttle>
  <to uri="seda:b"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - throttle:
            asyncDelayed: true
            expression:
              constant:
                expression: "100"
        - to:
            uri: seda:b
```

### Rejecting processing if rate limit hit

When a message is being _throttled_ due the maximum request per limit has been reached, then the Throttler will by default wait until there is _free space_ before continue routing the message.

Instead of waiting you can also configure the Throttler to reject the message by throwing `ThrottlerRejectedExecutionException` exception.

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:a")
  .throttle(100).rejectExecution(true)
  .to("seda:b");
```

```xml
<route>
  <from uri="seda:a"/>
  <throttle timePeriodMillis="100" rejectExecution="true">
    <constant>100</constant>
  </throttle>
  <to uri="seda:b"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - throttle:
            rejectExecution: true
            expression:
              constant:
                expression: "100"
        - to:
            uri: seda:b
```

### Throttling per group

The Throttler will by default throttle all messages in the same group. However, it is possible to use a _correlation expression_ to diving into multiple groups, where each group is throttled independently.

For example, you can throttle by a [message](message.md) header as shown in the following example:

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:a")
  .throttle(100).correlationExpression(header("region"))
  .to("seda:b");
```

```xml
<route>
  <from uri="seda:a"/>
  <throttle>
    <constant>100</constant>
    <correlationExpression>
      <header>region</header>
    </correlationExpression>
  </throttle>
  <to uri="seda:b"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - throttle:
            expression:
              constant:
                expression: "100"
            correlationExpression:
              header:
                expression: region
        - to:
            uri: seda:b
```

In the example above, messages are throttled by the header with name region. So suppose there are regions for US, EMEA, and ASIA. Then we have three different groups that each are throttled by 100 messages per second.

The groups are only independent when the route has threads to spare. Without `asyncDelayed`, which is off by default, the throttler delays a message by blocking the thread that routes it (see [Asynchronous delaying](#_asynchronous_delaying)). A consumer that waits until each message is done before it takes the next, such as a JMS consumer with one listener and without `asyncConsumer=true`, then holds the messages of every group behind the delayed one. Use `asyncDelayed` together with a consumer that does not wait (for JMS, `asyncConsumer=true`, which has no effect on a transacted route), or more concurrent consumers.

### One message at a time per key

To process at most one message at a time for each key, such as for each customer, use the [concurrent requests mode](#_throttling_modes) with a maximum of 1 and a correlation expression. In the following example, the `seda` consumer routes the orders with 10 threads:

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:orders?concurrentConsumers=10")
  .throttle(1).concurrentRequestsMode().correlationExpression(header("customerId"))
  .to("bean:orderService");
```

```xml
<route>
  <from uri="seda:orders?concurrentConsumers=10"/>
  <throttle mode="ConcurrentRequests">
    <constant>1</constant>
    <correlationExpression>
      <header>customerId</header>
    </correlationExpression>
  </throttle>
  <to uri="bean:orderService"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:orders
      parameters:
        concurrentConsumers: 10
      steps:
        - throttle:
            mode: ConcurrentRequests
            expression:
              constant:
                expression: "1"
            correlationExpression:
              header:
                expression: customerId
        - to:
            uri: bean:orderService
```

The orders of different customers are processed in parallel. The orders of one customer are never processed at the same time: a second order waits until the first one is done. To reject the message instead of waiting, see [Rejecting processing if rate limit hit](#_rejecting_processing_if_rate_limit_hit).

The throttler holds the permit until the exchange completes, also when it fails. Work that the route hands off to a copy of the exchange, such as with a [Wire Tap](wireTap-eip.md), is not covered: it can still run after the permit is released.

## Throttling Modes

Apache Camel comes with two distinct throttling modes to control and manage the flow of requests in their applications.

These modes address different aspects of request handling:

**Total Requests Mode**

Throttles requests based on the total number of requests made within a defined unit of time. It regulates the overall traffic flow to prevent overwhelming the system with an excessive number of requests.

**Concurrent Connections Mode**

Throttles requests by managing concurrent connections using a [leaky bucket algorithm.](https://en.wikipedia.org/wiki/Leaky_bucket) This algorithm controls the rate at which requests are processed simultaneously, preventing system overload.

### Default Mode

By default, Camel uses the **Total Requests Mode** as the default throttling mechanism.

This means that, unless specified otherwise, the framework regulates the flow of requests based on the total number of requests per unit of time.

### Choosing Throttling Mode

Users can choose their preferred throttling mode using different approaches:

**DSL Methods**

-   `totalRequestsMode()`: Sets the total requests mode.
    
-   `concurrentRequestsMode()`: Sets the concurrent connections mode.
    

**Mode DSL Method**

-   `mode(String)`: Users can specify the throttling mode by passing either `TotalRequests` or `ConcurrentRequests` as an argument.
    

For example, `mode("ConcurrentRequests")` sets the throttling mode based on concurrent connections.

These options provide users with fine-grained control over how Camel manages the flow of requests, allowing them to choose the mode that best aligns with their specific application requirements.

-   Java
    
-   XML
    
-   YAML
    

```java
from("seda:a")
  .throttle(3).concurrentRequestsMode()
  .to("mock:result");
```

```xml
<route>
    <from uri="seda:a"/>
    <throttle mode="ConcurrentRequests">
        <constant>3</constant>
    </throttle>
    <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: seda:a
      steps:
        - throttle:
            mode: ConcurrentRequests
            expression:
              constant:
                expression: "3"
        - to:
            uri: mock:result
```