# Performance and Clustering

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An integration spends most of its time waiting for other systems. To handle more messages, first find where it waits, then do more at the same time: in the route, in the threads, or with more instances.

## Find the slow part first

The [JMX](jmx.md) statistics have the processing time of each route and each step, and [tracing](tracer.md) and [observability](observability.md) show where a single message spent its time. With the Camel CLI, `camel top` lists the slowest routes and steps of a running integration, see [Managing Integrations](camel-jbang-managing.md).

## What to change

 
| Problem | Options |
| --- | --- |
| The route handles one message at a time | Raise the number of consumers of the component, such as `consumersCount` of [Kafka](../components/4.22.x/kafka-component.md) or `concurrentConsumers` of [JMS](../components/4.22.x/jms-component.md) |
| One message has many independent parts | `parallelProcessing` of the [Split](../components/4.22.x/eips/split-eip.md) and [Multicast](../components/4.22.x/eips/multicast-eip.md) EIPs |
| Threads are all busy waiting | Larger thread pools, see [Threading Model](threading-model.md), or [Virtual Threads](virtual-threads.md) |
| Large files fill the memory | Streaming and spooling to disk, see [Large payloads](large-payloads.md) |
| Too many messages for the system that receives them | The [Throttle](../components/4.22.x/eips/throttle-eip.md) EIP |
| One instance is not enough | Several instances, see below |
> **Note**
> Messages that are processed in parallel can overtake each other. Check that your integration does not depend on their order.

## More than one instance

Consumers of a message broker, such as Kafka and JMS queues, share the messages between the instances. Other consumers do not: a `timer` or `file` route runs in every instance.

-   To run a route in one instance only, with another instance that takes over when it fails, use the cluster services of [Clustering](clustering.md).
    
-   To process a message only once when it can arrive twice, use the [Idempotent Consumer](../components/4.22.x/eips/idempotentConsumer-eip.md) with a repository that all instances share.