# Guaranteed Delivery

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A message must not get lost, also when a system is down or restarts. So each side keeps the message on a disk until the next one has it. It is the [Guaranteed Delivery](https://www.enterpriseintegrationpatterns.com/patterns/messaging/GuaranteedMessaging.html) pattern from the [EIP patterns](enterprise-integration-patterns.md).

![The message is stored on the disk of the computer of the sender, then on the disk of the computer of the receiver, and only then given to the receiver](_images/eip/GuaranteedMessagingSolution.gif)

In Camel, the component does this. What you must do is to choose one that stores the messages, and to take a message only when your route is done with it.

## Example

A JMS broker stores each message on its disk by default. With `transacted`, it deletes the message only after the route has processed it. When the route fails, or the application crashes, the message is delivered again:

**Java**

```java
from("jms:queue:orders?transacted=true")
    .to("bean:orderService");
```

**XML**

```xml
<route>
  <from uri="jms:queue:orders?transacted=true"/>
  <to uri="bean:orderService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders
      parameters:
        transacted: true
      steps:
        - to:
            uri: bean:orderService
```

> **Important**
> The same message can come twice, when the application crashes after its work and before it could tell the broker. Use an [Idempotent Consumer](idempotentConsumer-eip.md) when this is a problem.

## What to Look At

 
| Component | So that no message is lost |
| --- | --- |
| [JMS](../jms-component.md) | Send with `deliveryPersistent`, which is the default. Read with `transacted=true`. |
| [Kafka](../kafka-component.md) | Send with `requestRequiredAcks=all`, which is the default, to a topic with replicas. Read with `autoCommitEnable=false`, and commit in the route, or with `breakOnFirstError`. See [Kafka commits](../others/kafka-commits.md). |
| [File](../file-component.md), [FTP](../ftp-component.md) | A file is moved or deleted only after the route is done. When the route fails, it stays, and Camel tries it again. |
| [SQL](../sql-component.md), [JPA](../jpa-component.md) | A row stays until your route has changed or deleted it. Do this in a [transaction](transactional-client.md). |
| [SEDA](../seda-component.md), [Wire Tap](wireTap-eip.md), [Threads](threads-eip.md) | **Only in memory.** The messages in the queue are lost when the application crashes. |

A route that reads from a queue and goes on with SEDA or Wire Tap tells the broker that the message is done, while it is only in memory. Use a real queue between such routes instead.

## See Also

-   [Transactional Client](transactional-client.md), for a queue and a database together
    
-   [Dead Letter Channel](dead-letter-channel.md), for messages that fail each time
    
-   [Idempotent Consumer](idempotentConsumer-eip.md), for messages that come twice