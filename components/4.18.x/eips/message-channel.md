# Message Channel

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports the [Message Channel](http://www.enterpriseintegrationpatterns.com/MessageChannel.html) from the [EIP patterns](enterprise-integration-patterns.md).

The Message Channel is an internal implementation detail of the `Endpoint` interface, where all interactions of the channel is via the [Endpoint](https://www.javadoc.io/doc/org.apache.camel/camel-api/current/org/apache/camel/Endpoint.html).

![image](_images/eip/MessageChannelSolution.gif)

## Example

In [JMS](../jms-component.md), Message Channels are represented by topics and queues such as the following:

```text
jms:queue:foo
```

The following shows a little route snippet:

**Java**

```java
from("file:foo")
    .to("jms:queue:foo")
```

**XML**

```xml
<route>
  <from uri="file:foo"/>
  <to uri="jms:queue:foo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file
      parameters:
        directoryName: foo
      steps:
        - to:
            uri: jms
            parameters:
              destinationType: queue
              destinationName: foo
```