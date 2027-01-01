# Message Bus

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports the [Message Bus](https://www.enterpriseintegrationpatterns.com/MessageBus.html) from the [EIP patterns](enterprise-integration-patterns.md). You could view Camel as a Message Bus itself as it allows producers and consumers to be decoupled.

![image](_images/eip/MessageBusSolution.gif)

A messaging system such as Apache ActiveMQ can be used as a Message Bus.

## Example

The following demonstrates how the Camel message bus can be used to ingest a message into the bus with the [JMS](../jms-component.md) component.

**Java**

```java
from("file:inbox")
    .to("jms:inbox");
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <to uri="jms:inbox"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - to:
            uri: jms:inbox
```