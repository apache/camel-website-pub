# Messaging Bridge

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports the [Messaging Bridge](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessagingBridge.html) from the [EIP patterns](enterprise-integration-patterns.md).

How can multiple messaging systems be connected so that messages available on one are also available on the others?

![image](_images/eip/MessagingBridge.gif)

Use a Messaging Bridge, a connection between messaging systems, to replicate messages between systems.

You can use Camel to bridge different systems using Camel [Components](../index.md) and bridge the endpoints together in a [Route](../../../manual/routes.md).

Another alternative is to bridge systems using [Change Data Capture](change-data-capture.md).

## Example

A basic bridge between two messaging systems (such as WebsphereMQ and [JMS](../jms-component.md) broker) can be done with a single Camel route:

**Java**

```java
from("mq:queue:foo")
  .to("jms:queue:foo")
```

**XML**

```xml
<route>
    <from uri="mq:queue:foo"/>
    <to uri="jms:queue:foo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: mq:queue:foo
      steps:
        - to:
            uri: jms:queue:foo
```