# Publish Subscribe Channel

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports the [Publish-Subscribe Channel](http://www.enterpriseintegrationpatterns.com/PublishSubscribeChannel.html) from the [EIP patterns](enterprise-integration-patterns.md).

How can the sender broadcast an event to all interested receivers?

![A publisher sends one address changed message to a publish-subscribe channel, and each of the three subscribers gets a copy](_images/eip/PublishSubscribeSolution.gif)

Send the event on a Publish-Subscribe Channel, which delivers a copy of a particular event to each receiver.

The Publish-Subscribe Channel is supported in Camel by messaging based [Components](../index.md), such as:

-   [AMQP](../amqp-component.md) for working with AMQP Queues
    
-   [ActiveMQ](../jms-component.md), or [JMS](../jms-component.md) for working with JMS Queues
    
-   [SEDA](../seda-component.md) for internal Camel seda queue based messaging
    
-   [Spring RabbitMQ](../spring-rabbitmq-component.md) for working with AMQP Queues (RabbitMQ)
    

There is also messaging based in the cloud from cloud providers such as Amazon, Google and Azure.

> **Tip**
> See also the related [Point to Point Channel](point-to-point-channel.md) EIP

## Example

The following example demonstrates publish subscriber messaging using the [JMS](../jms-component.md) component with JMS topics:

**Java**

```java
from("direct:start")
    .to("jms:topic:cheese");

from("jms:topic:cheese")
    .to("bean:foo");

from("jms:topic:cheese")
    .to("bean:bar");
```

**XML**

```xml
<routes>
    <route>
        <from uri="direct:start"/>
        <to uri="jms:topic:cheese"/>
    </route>
    <route>
        <from uri="jms:topic:cheese"/>
        <to uri="bean:foo"/>
    </route>
    <route>
        <from uri="jms:topic:cheese"/>
        <to uri="bean:bar"/>
    </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: jms:topic:cheese
- route:
    from:
      uri: jms:topic:cheese
      steps:
        - to:
            uri: bean:foo
- route:
    from:
      uri: jms:topic:cheese
      steps:
        - to:
            uri: bean:bar
```

How the routes above are connected, drawn by Camel:

![Diagram: the route from direct:start leads to two routes that both consume from the topic cheese, one to bean foo and one to bean bar](_images/eip/route-publish-subscribe-channel.png)