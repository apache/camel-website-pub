# Durable Subscriber

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports the [Durable Subscriber](https://www.enterpriseintegrationpatterns.com/patterns/messaging/DurableSubscription.html) from the [EIP patterns](enterprise-integration-patterns.md) book.

Camel supports the Durable Subscriber from the EIP patterns using components, such as the [JMS](../jms-component.md) or [Kafka](../kafka-component.md) component, which supports publish & subscribe using topics with support for non-durable and durable subscribers.

![A publisher sends to a publish-subscribe channel with two receivers: a durable subscriber and a non-durable subscriber](_images/eip/DurableSubscriptionSolution.gif)

## Example

Here is a simple example of creating durable subscribers to a JMS topic:

**Java**

```java
from("direct:start")
  .to("activemq:topic:foo");

from("activemq:topic:foo?clientId=1&durableSubscriptionName=bar1")
  .to("mock:result1");

from("activemq:topic:foo?clientId=2&durableSubscriptionName=bar2")
  .to("mock:result2");
```

**XML**

```xml
<routes>
    <route>
        <from uri="direct:start"/>
        <to uri="activemq:topic:foo"/>
    </route>

    <route>
        <from uri="activemq:topic:foo?clientId=1&amp;durableSubscriptionName=bar1"/>
        <to uri="mock:result1"/>
    </route>

    <route>
        <from uri="activemq:topic:foo?clientId=2&amp;durableSubscriptionName=bar2"/>
        <to uri="mock:result2"/>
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
            uri: activemq:topic:foo
- route:
    from:
      uri: activemq:topic:foo
      parameters:
        clientId: 1
        durableSubscriptionName: bar1
      steps:
        - to:
            uri: mock:result1
- route:
    from:
      uri: activemq:topic:foo
      parameters:
        clientId: 2
        durableSubscriptionName: bar2
      steps:
        - to:
            uri: mock:result2
```

How the routes above are connected, drawn by Camel:

![Diagram: the route from direct:start leads to two routes that both consume from the topic foo, one to mock:result1 and one to mock:result2](_images/eip/route-durable-subscriber.png)