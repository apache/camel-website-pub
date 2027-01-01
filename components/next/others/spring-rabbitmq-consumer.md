# Spring RabbitMQ - Receiving Messages

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Spring RabbitMQ Component](../spring-rabbitmq-component.md)

What happens to a message when your route fails, and how to receive faster.

## When Your Route Fails

Camel tries a message 6 times, with one second between. Then **the message is lost**, unless the queue has a dead letter queue.

Here, Camel tries 4 times, and then puts the message into the queue `failed-orders`:

**Java**

```java
from("spring-rabbitmq:orders?queues=eu-orders&routingKey=eu"
        + "&maximumRetryAttempts=3&retryDelay=2000"
        + "&deadLetterExchange=orders-dlx&deadLetterQueue=failed-orders"
        + "&deadLetterRoutingKey=eu")
    .to("bean:warehouse?method=reserve");
```

**XML**

```xml
<route>
  <from uri="spring-rabbitmq:orders?queues=eu-orders&amp;routingKey=eu&amp;maximumRetryAttempts=3&amp;retryDelay=2000&amp;deadLetterExchange=orders-dlx&amp;deadLetterQueue=failed-orders&amp;deadLetterRoutingKey=eu"/>
  <to uri="bean:warehouse?method=reserve"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: spring-rabbitmq:orders
      parameters:
        queues: eu-orders
        routingKey: eu
        maximumRetryAttempts: 3
        retryDelay: 2000
        deadLetterExchange: orders-dlx
        deadLetterQueue: failed-orders
        deadLetterRoutingKey: eu
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: reserve
```

-   **You need all three dead letter options.** RabbitMQ sends the message to a second exchange, and from there to the queue.
    
-   **The queue must be new.** RabbitMQ does not change a queue that exists, and Camel then fails to start with `PRECONDITION_FAILED`. Delete the queue first, or set the dead letter exchange in RabbitMQ with a policy.
    
-   **The attempts are made in Camel.** The thread waits between them, and other messages wait too.
    
-   **`rejectAndDontRequeue=false` loses the message**, also with a dead letter queue. So leave it as it is.
    

You can also use the [error handler](../../../manual/error-handler.md) of Camel. When it has handled the error, such as with `onException` and `handled(true)`, the message is done for RabbitMQ.

## Receive Faster

By default, Camel processes one message after the other, in their order.

 
| Option | What it does |
| --- | --- |
| `concurrentConsumers=5` | 5 messages at the same time. They are not in order anymore |
| `prefetchCount` | How many messages RabbitMQ sends in advance, 250 by default. Use a small number when your route is slow. Otherwise the messages wait in one instance, while another one has nothing to do |
| `asyncConsumer=true` | Takes the next message while the route still works on this one, on another thread. A message can then be done for RabbitMQ before your route has failed |

Several instances of your application with the same name in `queues` share the messages.

## When a Message Comes Twice

RabbitMQ keeps a message until your route is done with it. When your application crashes, or the connection breaks, it sends the message again, also when your route was almost done. So a message can come twice. Use the [Idempotent Consumer](../eips/idempotentConsumer-eip.md) when this does harm.

With `acknowledgeMode=NONE`, RabbitMQ forgets each message as soon as it has sent it. This is faster, but a crash loses messages.

## Take One Message

To take a message when you want it, use [Poll Enrich](../eips/pollEnrich-eip.md). Here, every 5 seconds:

**Java**

```java
from("timer:poll?period=5000")
    .pollEnrich("spring-rabbitmq:orders?queues=eu-orders", 1000)
    .log("Got ${body}");
```

**XML**

```xml
<route>
  <from uri="timer:poll?period=5000"/>
  <pollEnrich timeout="1000">
    <constant>spring-rabbitmq:orders?queues=eu-orders</constant>
  </pollEnrich>
  <log message="Got ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:poll
      parameters:
        period: 5000
      steps:
        - pollEnrich:
            timeout: 1000
            expression:
              constant:
                expression: spring-rabbitmq:orders?queues=eu-orders
        - log:
            message: "Got ${body}"
```

When there is no message after one second (`timeout`), the route goes on with an empty body. The queue must exist, as Camel does not make it here.

RabbitMQ forgets the message at once. So when the route fails afterwards, **the message is lost**, and the dead letter options have no effect.

## Acknowledge Messages Yourself

Normally, a message is done when your route is done. To decide this yourself, use `acknowledgeMode=MANUAL`. This needs Java:

```java
from("spring-rabbitmq:orders?queues=eu-orders&acknowledgeMode=MANUAL")
    .to("bean:warehouse?method=reserve")
    .process(exchange -> {
        Channel channel = exchange.getProperty(
            SpringRabbitMQConstants.CHANNEL, Channel.class);
        long tag = exchange.getMessage().getHeader(
            SpringRabbitMQConstants.DELIVERY_TAG, Long.class);
        channel.basicAck(tag, false);
    });
```

A message without `basicAck` stays with your application, and RabbitMQ sends it again after the connection was closed. To give it back at once, use `channel.basicNack(tag, false, true)`.

## When You Stop the Route

Camel takes no new messages, and waits for the ones that your route works on, up to the `shutdownTimeout` of the component. This is 5 seconds by default. When a message takes longer, RabbitMQ sends it again later. So for slow routes, use a longer time:

```properties
camel.component.spring-rabbitmq.shutdown-timeout = 30000
```

Do not stop or suspend a route from inside itself, such as with a route policy when a message is done. It then waits this whole time for itself, and the message comes again. When the broker does not answer, Camel goes on stopping after a while, and logs a warning, see [Graceful Shutdown](../../../manual/graceful-shutdown.md).