# Dead Letter Channel

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Moves a message that cannot be processed to another endpoint, such as a queue, a folder or a table, and goes on with the next message. You can then look at the failed messages, correct the cause, and process them again.

![The delivery of a message to its intended receiver fails, and the message is rerouted to the dead letter channel](_images/eip/DeadLetterChannelSolution.gif)

It is the [Dead Letter Channel](https://www.enterpriseintegrationpatterns.com/patterns/messaging/DeadLetterChannel.html) from the [EIP patterns](enterprise-integration-patterns.md). In Camel it is an [error handler](../../../manual/error-handler.md), and not a step of a route.

## Example

When a step fails, Camel tries again up to three times. Then it sends the order, as it was received, to the queue `failed-orders`:

**Java**

```java
errorHandler(deadLetterChannel("jms:queue:failed-orders")
    .useOriginalMessage()
    .maximumRedeliveries(3).redeliveryDelay(5000));

from("jms:queue:orders")
    .to("bean:validateOrder")
    .to("bean:storeOrder");
```

**XML**

```xml
<camel>
  <routeConfiguration>
    <errorHandler>
      <deadLetterChannel deadLetterUri="jms:queue:failed-orders"
                         useOriginalMessage="true">
        <redeliveryPolicy maximumRedeliveries="3" redeliveryDelay="5000"/>
      </deadLetterChannel>
    </errorHandler>
  </routeConfiguration>
  <route>
    <from uri="jms:queue:orders"/>
    <to uri="bean:validateOrder"/>
    <to uri="bean:storeOrder"/>
  </route>
</camel>
```

**YAML**

```yaml
- errorHandler:
    deadLetterChannel:
      deadLetterUri: jms:queue:failed-orders
      useOriginalMessage: true
      redeliveryPolicy:
        maximumRedeliveries: 3
        redeliveryDelay: "5000"
- route:
    from:
      uri: jms:queue:orders
      steps:
        - to:
            uri: bean:validateOrder
        - to:
            uri: bean:storeOrder
```

This is what happens after the last attempt:

 
| For | The result |
| --- | --- |
| The route | It ends. The steps after the one that failed do not run. |
| The caller or the consumer | It gets no exception. The queue `orders` takes the message as processed. |
| The log | Nothing is logged. To see the errors in the log too, set `logHandled` to `true` in the redelivery policy. |

-   In Java and YAML, the routes of the same class or file use it. In XML, all routes use it that have no error handler of their own. See [For Which Routes?](../../../manual/error-handler.md#_scopes)
    
-   Without redelivery options, there is only one attempt. For the options, and for delays that get longer, see [Redelivery](../../../manual/exception-redelivery.md).
    

## What Is in the Queue

By default, the message goes to the queue as it was when the step failed. The steps before may have changed it. To process it again from the start, you need the message that the route received:

  
| Option | Body | Headers |
| --- | --- | --- |
| None | At the failure | At the failure |
| `useOriginalMessage` | As received | As received |
| `useOriginalBody` | As received | At the failure, with the headers that the route has added |

For what "received" means with several routes, and in a Split, see [What Is the Original Message?](../../../manual/exception-clause.md#_boundary_of_original_message)

## Add Why It Failed

The message in the queue does **not** say why it failed. Camel knows it, but only inside the application. So send the message to a route of your own first, which adds headers with the reason:

**Java**

```java
errorHandler(deadLetterChannel("direct:failed").useOriginalMessage());

from("direct:failed")
    .errorHandler(noErrorHandler())
    .setHeader("failedBecause", simple("${exception.message}"))
    .setHeader("failedRoute", exchangeProperty("CamelFailureRouteId"))
    .setHeader("failedStep", exchangeProperty("CamelFailureNodeId"))
    .to("jms:queue:failed-orders");
```

**XML**

```xml
<camel>
  <routeConfiguration>
    <errorHandler>
      <deadLetterChannel deadLetterUri="direct:failed" useOriginalMessage="true"/>
    </errorHandler>
  </routeConfiguration>
  <route>
    <errorHandler>
      <noErrorHandler/>
    </errorHandler>
    <from uri="direct:failed"/>
    <setHeader name="failedBecause">
      <simple>${exception.message}</simple>
    </setHeader>
    <setHeader name="failedRoute">
      <exchangeProperty>CamelFailureRouteId</exchangeProperty>
    </setHeader>
    <setHeader name="failedStep">
      <exchangeProperty>CamelFailureNodeId</exchangeProperty>
    </setHeader>
    <to uri="jms:queue:failed-orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- errorHandler:
    deadLetterChannel:
      deadLetterUri: direct:failed
      useOriginalMessage: true
- route:
    errorHandler:
      noErrorHandler: {}
    from:
      uri: direct:failed
      steps:
        - setHeader:
            name: failedBecause
            expression:
              simple:
                expression: "${exception.message}"
        - setHeader:
            name: failedRoute
            expression:
              exchangeProperty:
                expression: CamelFailureRouteId
        - setHeader:
            name: failedStep
            expression:
              exchangeProperty:
                expression: CamelFailureNodeId
        - to:
            uri: jms:queue:failed-orders
```

The route has `noErrorHandler`, so that it does not use the dead letter channel for its own errors.

These exchange properties say more:

 
| Property | What it has |
| --- | --- |
| `CamelExceptionCaught` | The exception |
| `CamelFailureRouteId` | The id of the route that failed |
| `CamelFailureNodeId` | The id of the step that failed. Give your steps an `id`, to know them. |
| `CamelFailureLocation` | The file and the line, when `camel.main.sourceLocationEnabled` is `true`, as in `camel run` |
| `CamelFailureEndpoint` | The last endpoint that was used. When a step after it failed, such as a bean, it is still this endpoint. |

Instead of a route, you can use a processor, with the option `onPrepareFailure`, or `onPrepareFailureRef` in XML and YAML.

## More Than One Queue

 
| By | How |
| --- | --- |
| Message | In the route `direct:failed` above, send with [To D](toD-eip.md), such as `toD("jms:queue:failed-${header.region}")`. In `deadLetterUri` itself, `${header.region}` does not work, as Camel reads it only once. |
| Exception | Add an [onException](../../../manual/exception-clause.md) with `handled` and steps for this exception. Its steps then run **instead of** the dead letter channel. |

An `onException` without steps, for example with only redelivery options, still uses the dead letter channel.

## When the Queue Is Down

Often the same broker has both queues. When Camel cannot send to the dead letter endpoint:

 
| `deadLetterHandleNewException` | What happens |
| --- | --- |
| `true` (default) | **The message is lost.** There is only a warning in the log, and the consumer takes the message as processed. |
| `false` | The consumer gets the exception. A broker with transactions sends the message again later, and a file stays in its folder. |

So when no message may get lost, set it to `false`:

**Java**

```java
errorHandler(deadLetterChannel("jms:queue:failed-orders")
    .deadLetterHandleNewException(false));
```

**XML**

```xml
<routeConfiguration>
  <errorHandler>
    <deadLetterChannel deadLetterUri="jms:queue:failed-orders"
                       deadLetterHandleNewException="false"/>
  </errorHandler>
</routeConfiguration>
```

**YAML**

```yaml
- errorHandler:
    deadLetterChannel:
      deadLetterUri: jms:queue:failed-orders
      deadLetterHandleNewException: false
```

The same is true when a processor of `onPrepareFailure` throws an exception.

## Process the Messages Again

When the cause is corrected, move the messages back. This route does not start with the application:

**Java**

```java
from("jms:queue:failed-orders").routeId("try-again").autoStartup(false)
    .to(ExchangePattern.InOnly, "jms:queue:orders");
```

**XML**

```xml
<route id="try-again" autoStartup="false">
  <from uri="jms:queue:failed-orders"/>
  <to uri="jms:queue:orders" pattern="InOnly"/>
</route>
```

**YAML**

```yaml
- route:
    id: try-again
    autoStartup: false
    from:
      uri: jms:queue:failed-orders
      steps:
        - to:
            uri: jms:queue:orders
            pattern: InOnly
```

Start it when you need it, for example with `camel cmd start-route --id=try-again` or with JMX, and stop it when the queue is empty. Messages that still fail come back to the queue, and would go round and round.

This needs `useOriginalMessage`, so that the route gets the same message as the first time.

## Headers While Camel Tries Again

 
| Header | What it has |
| --- | --- |
| `CamelRedelivered` | `true` when this is not the first attempt |
| `CamelRedeliveryCounter` | The number of the attempt: 1 for the first redelivery |
| `CamelRedeliveryMaxCounter` | How many redeliveries there can be. It is not there with `retryWhile`, or when Camel tries for ever. |

When the step works in the end, the headers stay on the message. When the message goes to the dead letter endpoint, they are removed.

## Options

In Java, the names of the options that end with `Ref` are without it, and take the object.

 
| Option | What it does |
| --- | --- |
| `deadLetterUri` | The endpoint for the failed messages. Required. |
| `useOriginalMessage`, `useOriginalBody` | Send the message, or its body, as the route received it |
| `deadLetterHandleNewException` | Whether to ignore an error of the dead letter endpoint. Default `true`. |
| `redeliveryPolicy`, `redeliveryPolicyRef` | How often to try again, how long to wait, and what to log. See [Redelivery](../../../manual/exception-redelivery.md). |
| `retryWhileRef` | Try again while this is true |
| `onExceptionOccurredRef` | A processor that runs after each failed attempt |
| `onRedeliveryRef` | A processor that runs before each new attempt |
| `onPrepareFailureRef` | A processor that runs before the message goes to the dead letter endpoint |
| `executorServiceRef` | The thread pool for redeliveries with `asyncDelayedRedelivery` |
| `level`, `logName`, `loggerRef` | The logger for the errors |

## See Also

-   [Error Handler](../../../manual/error-handler.md), for the other error handlers, and routes that call other routes
    
-   [Redelivery](../../../manual/exception-redelivery.md)
    
-   [Exception Clause](../../../manual/exception-clause.md)
    
-   [Delivery Guarantees](../../../manual/delivery-guarantees.md)