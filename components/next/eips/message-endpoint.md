# Message Endpoint

Camel supports the [Message Endpoint](http://www.enterpriseintegrationpatterns.com/MessageEndpoint.html) from the [EIP patterns](enterprise-integration-patterns.md) using the [Endpoint](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/Endpoint.html) interface.

How does an application connect to a messaging channel to send and receive messages?

![The message endpoint of the sender application turns data into a message and sends it to a channel; the message endpoint of the receiver application turns the message into data again](_images/eip/MessageEndpointSolution.gif)

Connect an application to a messaging channel using a Message Endpoint, a client of the messaging system that the application can then use to send or receive messages.

When using the [DSL](../../../manual/dsl.md) to create [Routes](../../../manual/routes.md), you typically refer to Message Endpoints by their [URIs](../../../manual/uris.md) rather than directly using the [Endpoint](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/Endpoint.html) interface. It’s then a responsibility of the [CamelContext](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/org/apache/camel/CamelContext.html) to create and activate the necessary `Endpoint` instances using the available [Components](../index.md).

## Example

The following example route demonstrates the use of a [File](../file-component.md) consumer endpoint and a [JMS](../jms-component.md) producer endpoint, by their [URIs](../../../manual/uris.md):

-   Java
    
-   XML
    
-   YAML
    

```java
from("file:messages/foo")
    .to("jms:queue:foo");
```

```xml
<route>
    <from uri="file:messages/foo"/>
    <to uri="jms:queue:foo"/>
</route>
```

```yaml
- route:
    from:
      uri: file:messages/foo
      steps:
        - to:
            uri: jms:queue:foo
```