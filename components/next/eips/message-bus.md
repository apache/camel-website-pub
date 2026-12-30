# Message Bus

Camel supports the [Message Bus](https://www.enterpriseintegrationpatterns.com/MessageBus.html) from the [EIP patterns](enterprise-integration-patterns.md). You could view Camel as a Message Bus itself as it allows producers and consumers to be decoupled.

![Three applications send and receive messages over one message bus, one of them through an adapter](_images/eip/MessageBusSolution.gif)

A messaging system such as Apache ActiveMQ can be used as a Message Bus.

## Example

The following demonstrates how the Camel message bus can be used to ingest a message into the bus with the [JMS](../jms-component.md) component.

-   Java
    
-   XML
    
-   YAML
    

```java
from("file:inbox")
    .to("jms:inbox");
```

```xml
<route>
    <from uri="file:inbox"/>
    <to uri="jms:inbox"/>
</route>
```

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - to:
            uri: jms:inbox
```