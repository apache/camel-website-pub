# Polling Consumer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Get a message at the moment when you want one. A route with `from` gets each message as soon as it arrives. A Polling Consumer asks for it.

It is the [Polling Consumer](https://www.enterpriseintegrationpatterns.com/patterns/messaging/PollingConsumer.html) from the [EIP patterns](enterprise-integration-patterns.md) book.

![The polling consumer of the receiver asks for a message when it is ready for one, and then gets the message of the sender](_images/eip/PollingConsumerSolution.gif)

> **Note**
> A consumer that polls on a schedule at the start of a route, such as `from("file:inbox")`, is something else: see [Scheduled Polling](../../../manual/scheduled-polling.md).

## Which One to Use

 
| Use | When |
| --- | --- |
| [Poll](poll-eip.md) | A route needs one message, and it replaces the body |
| [Poll Enrich](pollEnrich-eip.md) | A route needs one message, and merges it with the one that it has |
| [ConsumerTemplate](../../../manual/consumertemplate.md) | Java code needs a message |
| `PollingConsumer`, see below | You write a component or a framework, and want to keep the consumer yourself |

For example, this route takes one file when somebody asks for it, and waits for it at most 5 seconds:

**Java**

```java
from("direct:next-order")
    .poll("file:inbox", 5000)
    .log("Order: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:next-order"/>
  <poll uri="file:inbox" timeout="5000"/>
  <log message="Order: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:next-order
      steps:
        - poll:
            uri: file:inbox
            timeout: 5000
        - log:
            message: "Order: ${body}"
```

## The PollingConsumer Interface

Each endpoint can create one:

_Java-only: receive a file with a PollingConsumer_

```java
Endpoint endpoint = context.getEndpoint("file:inbox");
PollingConsumer consumer = endpoint.createPollingConsumer();
consumer.start();

Exchange exchange = consumer.receive(5000);
if (exchange != null) {
    String body = exchange.getMessage().getBody(String.class);
    // work with the body, and then tell Camel that the message is done
    template.doneUoW(exchange);
}

consumer.stop();
```

`template` is a [ConsumerTemplate](../../../manual/consumertemplate.md). Its method `doneUoW` ends the message. Without it, the file is not moved to the folder `.camel`, and stays locked.

### How Long to Wait

 
| Method | When there is no message |
| --- | --- |
| `receive(long)` | Waits for this time, in milliseconds, and then returns `null` |
| `receiveNoWait()` | Returns `null` at once |
| `receive()` | Waits until there is one, maybe for ever |

### The Queue in Memory

Some components get a single message when you ask for one, such as File, HTTP, JMS, JPA, SEDA, SJMS and Spring RabbitMQ.

For all others, Camel starts the normal consumer of the component and puts its messages in a queue in memory. You get them from this queue. So more messages may have left the system than you have asked for. These options of the endpoint set the queue, such as `kafka:orders?pollingConsumerQueueSize=50`:

  
| Option | Default | Description |
| --- | --- | --- |
| `pollingConsumerQueueSize` | `1000` | The number of messages in the queue |
| `pollingConsumerBlockWhenFull` | `true` | The consumer waits when the queue is full. With `false`, it fails with an exception. |
| `pollingConsumerBlockTimeout` | `0` | How long it waits, in milliseconds, before it fails with an `ExchangeTimedOutException`. `0` has no limit. |