# Request Reply and Event Message

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Does the sender of a message wait for an answer? That is the difference between the two patterns [Request Reply](https://www.enterpriseintegrationpatterns.com/patterns/messaging/RequestReply.html) and [Event Message](https://www.enterpriseintegrationpatterns.com/patterns/messaging/EventMessage.html) of the [EIP patterns](enterprise-integration-patterns.md).

In Camel, the [exchange pattern](../../../manual/exchange-pattern.md) says which one it is: `InOut` for request-reply, `InOnly` for an event.

![With InOnly, the route puts the message in a queue and goes on at once, and another route takes the message later. With InOut, the route puts the request in a queue and waits until the reply is there, then goes on with the reply as the message body](_images/eip/request-reply-event-sequence.svg)

## Request Reply

![A requestor sends a request message over a request channel to a replier, which sends a reply message back over a reply channel](_images/eip/RequestReply.gif)

The route sends a request, and waits for the reply. The reply becomes the message, and the route goes on with it. When no reply comes in time, the exchange fails, and the [error handler](../../../manual/error-handler.md) handles it.

## Event Message

![A subject sends an event message, such as aPriceChangedEvent, to three observers](_images/eip/EventMessageSolution.gif)

The route sends the message, and goes on at once. The message body stays as it is. The route only knows that the queue or topic has the message, not what the receivers do with it.

## Which Pattern Does My Route Have?

The consumer in `from` sets the pattern when it creates the exchange:

 
| The route starts with | Pattern |
| --- | --- |
| HTTP: [Platform HTTP](../platform-http-component.md), the [Rest DSL](../../../manual/rest-dsl.md) | `InOut`, as the client waits for a response |
| [Timer](../timer-component.md), [File](../file-component.md), [Kafka](../kafka-component.md) | `InOnly` |
| [JMS](../jms-component.md) | `InOut` when the message has the header `JMSReplyTo`, otherwise `InOnly` |
| [Direct](../direct-component.md) | The pattern of the route that calls it |
| Java code with a [ProducerTemplate](../../../manual/producertemplate.md) | `InOut` with the `request` methods, `InOnly` with the `send` methods |
> **Important**
> The pattern goes with the exchange through the whole route. In a route that starts with HTTP, a `to` with a JMS queue is a request too: it waits for a reply. When nobody replies to that queue, it fails after 20 seconds. Set the pattern of that step to `InOnly`, as below.

To see the pattern, log `${exchange.pattern}`.

## Setting the Pattern

 
| How | What it changes |
| --- | --- |
| `pattern` on `to` or `toD` | Only this step. After it, the exchange has its own pattern again. |
| `exchangePattern` in the URI of a `to`, `toD` or `recipientList` | The same. |
| `exchangePattern` in the URI of the `from` | All exchanges of the route, for a consumer that uses this option, such as JMS. |
| [`setExchangePattern`](#_using_setexchangepattern_eip) | The exchange, from this step on. |

This route is called over HTTP. It sends an event to a queue, does not wait, and answers the client:

**Java**

```java
from("platform-http:/orders")
  .to(ExchangePattern.InOnly, "jms:queue:orders")
  .setBody().constant("Accepted");
```

**XML**

```xml
<route>
    <from uri="platform-http:/orders"/>
    <to uri="jms:queue:orders" pattern="InOnly"/>
    <setBody>
        <constant>Accepted</constant>
    </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      steps:
        - to:
            uri: jms:queue:orders
            pattern: InOnly
        - setBody:
            expression:
              constant:
                expression: Accepted
```

### Using setExchangePattern EIP

With `setExchangePattern`, the exchange has the new pattern from that step on, until you change it again:

**Java**

```java
from("direct:foo")
  .setExchangePattern(ExchangePattern.InOnly)
  .to("jms:queue:one-way")
  .setExchangePattern(ExchangePattern.InOut)
  .to("jms:queue:in-and-out")
  .log("InOut MEP received ${body}");
```

**XML**

```xml
    <route>
        <from uri="direct:foo"/>
        <setExchangePattern pattern="InOnly"/>
        <to uri="jms:queue:one-way"/>
        <setExchangePattern pattern="InOut"/>
        <to uri="jms:queue:in-and-out"/>
        <log message="InOut MEP received ${body}"/>
    </route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:foo
      steps:
        - setExchangePattern:
            pattern: InOnly
        - to:
            uri: jms:queue:one-way
        - setExchangePattern:
            pattern: InOut
        - to:
            uri: jms:queue:in-and-out
        - log:
            message: "InOut MEP received ${body}"
```

## What the Components Do

Only the component of a `to` uses the pattern. The steps in the route, such as `setBody`, `process` and `bean`, do the same with both.

   
| Component | `InOnly` | `InOut` | How long it waits for the reply |
| --- | --- | --- | --- |
| [JMS](../jms-component.md), [AMQP](../amqp-component.md), [Simple JMS](../sjms-component.md) | Sends the message | Sends, and waits for the reply | `requestTimeout`, 20 seconds |
| [Spring RabbitMQ](../spring-rabbitmq-component.md) | Sends the message | Sends, and waits for the reply | `replyTimeout`, 30 seconds |
| [NATS](../nats-component.md) | Sends the message | Sends, and waits for the reply | `requestTimeout`, 20 seconds |
| [SEDA](../seda-component.md) | Puts the message in the queue | Waits until the other route is done | `timeout`, 30 seconds |
| [HTTP](../http-component.md) | Waits for the response | The same | `soTimeout`, 3 minutes without data |
| [Direct](../direct-component.md) | Runs the other route, and goes on when it is done | The same | No limit |
| [Kafka](../kafka-component.md) | Sends the message | The same: Kafka has no reply | \- |

### JMS component and InOnly vs. InOut

With `InOut`, the [JMS](../jms-component.md) producer does these steps:

1.  It makes a temporary queue for the replies, unless you set `replyTo`.
    
2.  It sends the request, with the name of that queue in the header `JMSReplyTo`, and an id in `JMSCorrelationID`.
    
3.  It waits for the reply with the same id. Many requests can wait at the same time.
    
4.  The reply becomes the message of the exchange, and the route goes on.
    

On the other side, the JMS consumer sees the header `JMSReplyTo`, and sends the message at the end of its route back as the reply.

## See Also

-   [Exchange Pattern](../../../manual/exchange-pattern.md)
    
-   [Correlation Identifier](correlation-identifier.md) and [Return Address](return-address.md)
    
-   [Enrich](enrich-eip.md), to add the reply to the message instead of replacing it
    
-   [Wire Tap](wireTap-eip.md), to send a copy of the message as an event