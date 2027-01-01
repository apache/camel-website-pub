# Spring RabbitMQ - Sending Messages

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Spring RabbitMQ Component](../spring-rabbitmq-component.md)

What your route sends, where it goes, and how to wait for a reply.

## What Is Sent

 
| The body is | What happens |
| --- | --- |
| Text | It is sent as `text/plain`, and the receiver gets text |
| Bytes, a file or a stream | It is sent as `application/octet-stream`, and the receiver gets a byte array |
| A `Map`, a number or your own class | **The route fails** with a `MessageConversionException`. Make JSON of it first, with [Marshal](../eips/marshal-eip.md) |
| Empty (`null`) | The route fails, unless you use `allowNullBody=true` |

The headers of the message are sent too, but not those that begin with `Camel`.

**The content type** is the one in the header `CamelSpringRabbitmqContentType`, when there is one. A received message has it. So when you receive text, make bytes of it, and send them on, remove the header. Otherwise the next receiver gets text:

**Java**

```java
from("spring-rabbitmq:orders?queues=incoming")
    .convertBodyTo(byte[].class)
    .removeHeader("CamelSpringRabbitmqContentType")
    .to("spring-rabbitmq:orders?routingKey=binary");
```

**XML**

```xml
<route>
  <from uri="spring-rabbitmq:orders?queues=incoming"/>
  <convertBodyTo type="byte[]"/>
  <removeHeader name="CamelSpringRabbitmqContentType"/>
  <to uri="spring-rabbitmq:orders?routingKey=binary"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: spring-rabbitmq:orders
      parameters:
        queues: incoming
      steps:
        - convertBodyTo:
            type: "byte[]"
        - removeHeader:
            name: CamelSpringRabbitmqContentType
        - to:
            uri: spring-rabbitmq:orders
            parameters:
              routingKey: binary
```

## Send to a Queue

RabbitMQ has an exchange without a name, which knows all queues by their name. In Camel, it is called `default`. With it, you can send to a queue:

**Java**

```java
from("direct:order")
    .to("spring-rabbitmq:default?routingKey=eu-orders");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <to uri="spring-rabbitmq:default?routingKey=eu-orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: spring-rabbitmq:default
            parameters:
              routingKey: eu-orders
```

When there is no such queue, the message is lost, without an error.

## Choose the Exchange While the Route Runs

Use [toD](../eips/toD-eip.md), with the name from the message:

**Java**

```java
from("direct:order")
    .toD("spring-rabbitmq:orders-${header.type}?routingKey=eu");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <toD uri="spring-rabbitmq:orders-${header.type}?routingKey=eu"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - toD:
            uri: "spring-rabbitmq:orders-${header.type}"
            parameters:
              routingKey: eu
```

You can also set headers, which are used instead of what is in the endpoint. This is good for many different routing keys. They are removed after the message is sent:

 
| Header | What it replaces |
| --- | --- |
| `CamelSpringRabbitmqExchangeOverrideName` | The exchange |
| `CamelSpringRabbitmqRoutingOverrideKey` | The routing key |

## Wait for a Reply

With the pattern `InOut`, your route waits for an answer. The answer is the body at the end of the other route:

**Java**

```java
from("direct:stock")
    .to(ExchangePattern.InOut,
        "spring-rabbitmq:stock?routingKey=ask")
    .log("The answer is ${body}");

from("spring-rabbitmq:stock?queues=stock-questions&routingKey=ask")
    .to("bean:warehouse?method=stockAsJson");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:stock"/>
    <to uri="spring-rabbitmq:stock?routingKey=ask" pattern="InOut"/>
    <log message="The answer is ${body}"/>
  </route>
  <route>
    <from uri="spring-rabbitmq:stock?queues=stock-questions&amp;routingKey=ask"/>
    <to uri="bean:warehouse?method=stockAsJson"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - to:
            uri: spring-rabbitmq:stock
            pattern: InOut
            parameters:
              routingKey: ask
        - log:
            message: "The answer is ${body}"
- route:
    from:
      uri: spring-rabbitmq:stock
      parameters:
        queues: stock-questions
        routingKey: ask
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: stockAsJson
```

-   **Without an answer**, the route fails after 30 seconds, with an `AmqpReplyTimeoutException`. Set `replyTimeout` for another time. This also happens when no queue gets the question.
    
-   **You may wait without wanting it.** A message from HTTP or from `requestBody` is `InOut` too, so your route waits for an answer that never comes. Use `pattern: InOnly`, or the option `disableReplyTo=true`.
    
-   **The answer must be text or bytes**, as everything that you send. With a number or a `Map`, the other route fails, and your route gets no answer.
    
-   **The content type** of the answer is the one of the question, when the answer is text. Set `CamelSpringRabbitmqContentType` for another one.
    

## Send a Message for Later

RabbitMQ 4.4 and newer can keep a message until a certain time. Here, the reminder comes 15 minutes later:

**Java**

```java
from("direct:order")
    .setHeader("CamelSpringRabbitmqDeliveryTime", simple("${date:now+15m}"))
    .to("spring-rabbitmq:orders?routingKey=reminder");

from("spring-rabbitmq:orders?routingKey=reminder&queues=reminders&arg.queue.x-queue-type=quorum")
    .to("bean:reminder");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:order"/>
    <setHeader name="CamelSpringRabbitmqDeliveryTime">
      <simple>${date:now+15m}</simple>
    </setHeader>
    <to uri="spring-rabbitmq:orders?routingKey=reminder"/>
  </route>
  <route>
    <from uri="spring-rabbitmq:orders?routingKey=reminder&amp;queues=reminders&amp;arg.queue.x-queue-type=quorum"/>
    <to uri="bean:reminder"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelSpringRabbitmqDeliveryTime
            expression:
              simple:
                expression: "${date:now+15m}"
        - to:
            uri: spring-rabbitmq:orders
            parameters:
              routingKey: reminder
- route:
    from:
      uri: spring-rabbitmq:orders
      parameters:
        routingKey: reminder
        queues: reminders
        arg.queue.x-queue-type: quorum
      steps:
        - to:
            uri: bean:reminder
```

> **Warning**
> **The queue must be a quorum queue**, as above. All other queues, and older versions of RabbitMQ, deliver the message at once, without an error.

-   **The header is a time, and not a delay.** It can be a `Date` or an `Instant`, milliseconds since 1970, or text such as `2027-01-31T18:00:00Z`. When the time is over already, the message comes at once.
    
-   **Remove the header** before your route sends something else, or that is delayed too.
    
-   **The received message** has the time in the header `x-opt-delivery-time`. When you send it on, remove this header, or it can be delayed again.
    
-   **The time to live** of a message (`CamelSpringRabbitmqExpiration`) begins when you send it. So it must be longer than the delay. The same is true for `replyTimeout`.
    

The old plugin for delayed messages, with the header `x-delay`, is no longer maintained. Its header has no effect on a quorum queue.