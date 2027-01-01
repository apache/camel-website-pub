# Service Activator

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports the [Service Activator](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessagingAdapter.html) from the [EIP patterns](enterprise-integration-patterns.md) book.

How can an application design a service to be invoked both via various messaging technologies and via non-messaging techniques?

![A requestor sends a request message; the service activator of the replier calls the service with it, and sends the result of the service back as the reply message](_images/eip/MessagingAdapterSolution.gif)

Design a Service Activator that connects the messages on the channel to the service being accessed.

Camel has several [Components](../index.md) that support the Service Activator EIP.

Components like [Bean](../bean-component.md) and [CXF](../bean-component.md) provide a way to bind the message [Exchange](../../../manual/exchange.md) to a Java interface/service where the route defines the endpoints and wires it up to the bean.

In addition, you can use the [Bean Integration](../../../manual/bean-integration.md) to wire messages to a bean using Java annotation.

## Example

Here is a simple example of using a [Direct](../direct-component.md) endpoint to create a messaging interface to a POJO [Bean](../bean-component.md) service.

**Java**

```java
from("direct:invokeMyService")
  .to("bean:myService");
```

**XML**

```xml
<route>
  <from uri="direct:invokeMyService"/>
  <to uri="bean:myService"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:invokeMyService
      steps:
        - to:
            uri: bean:myService
```