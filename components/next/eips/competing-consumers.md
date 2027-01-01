# Competing Consumers

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

When messages come faster than one consumer can process them, let many consumers read from the same queue. Each message goes to only one of them. It is the [Competing Consumers](https://www.enterpriseintegrationpatterns.com/patterns/messaging/CompetingConsumers.html) pattern from the [EIP patterns](enterprise-integration-patterns.md).

![A sender sends messages 1, 2 and 3; each is taken by another one of three consumers, in two receivers](_images/eip/CompetingConsumers.gif)

There are two ways, and you can use both: more consumers in one application, and more instances of the application.

## Example

This route reads up to 5 messages of the queue at the same time:

**Java**

```java
from("jms:queue:orders?concurrentConsumers=5")
    .to("bean:orderService");
```

**XML**

```xml
<route>
  <from uri="jms:queue:orders?concurrentConsumers=5"/>
  <to uri="bean:orderService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders
      parameters:
        concurrentConsumers: 5
      steps:
        - to:
            uri: bean:orderService
```

> **Important**
> With many consumers, the messages are not processed in order any more. And your beans are called by many threads at the same time.

## The Option of Each Component

  
| Component | Option | Note |
| --- | --- | --- |
| [JMS](../jms-component.md), [ActiveMQ](../activemq6-component.md), [AMQP](../amqp-component.md) | `concurrentConsumers` | With `maxConcurrentConsumers`, there are more when there is much to do |
| [Kafka](../kafka-component.md) | `consumersCount` | Not more than the topic has partitions, counted over all instances. Each partition stays in order. |
| [RabbitMQ](../spring-rabbitmq-component.md) | `concurrentConsumers` |  |
| [AWS SQS](../aws2-sqs-component.md), [Google Pub/Sub](../google-pubsub-component.md) | `concurrentConsumers` |  |
| [Azure Service Bus](../azure-servicebus-component.md) | `maxConcurrentCalls` |  |
| [Pulsar](../pulsar-component.md) | `numberOfConsumers` | With the subscription type `SHARED` |
| [SEDA](../seda-component.md) | `concurrentConsumers` | A queue in the memory of one application |

## When There Is Only One Consumer

Some components only have one consumer, such as [File](../file-component.md), which reads a folder with one thread. When the processing is the slow part, hand the files over to a thread pool with [Threads](threads-eip.md). One thread finds the files, and up to 10 process them:

**Java**

```java
from("file:inbox?move=../backup")
    .threads(10)
    .to("bean:calculateBean");
```

**XML**

```xml
<route>
  <from uri="file:inbox?move=../backup"/>
  <threads poolSize="10"/>
  <to uri="bean:calculateBean"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        move: ../backup
      steps:
        - threads:
            poolSize: 10
        - to:
            uri: bean:calculateBean
```

Nothing is lost: Camel moves a file to `backup` when its thread is done with it, and not when the thread pool gets it.

## Many Instances of the Application

With a message broker, start the application more than once, and the instances share the messages. Folders, mailboxes and database tables do not do this by themselves. For them:

-   Let only one instance run the route, with [clustering](../../../manual/clustering.md).
    
-   Or let all of them run, and make sure that each file is taken once, such as with `readLock=idempotent` of the [file](../file-component.md) component and a repository that the instances share.