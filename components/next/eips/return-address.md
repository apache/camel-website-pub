# Return Address

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel supports the [Return Address](http://www.enterpriseintegrationpatterns.com/ReturnAddress.html) from the [EIP patterns](enterprise-integration-patterns.md).

How does a replier know where to send the reply?

![Two requestors send requests to the same replier; each request has the channel for its reply, so each requestor gets its replies on its own channel](_images/eip/ReturnAddressSolution.gif)

The request message should contain a Return Address that indicates where to send the reply message.

Camel supports Return Address by messaging [Components](../index.md) that provides this functionality such as the [JMS](../jms-component.md) component via the `JMSReplyTo` header.

## Example

In the example below we send a message to the JMS cheese queue using `InOut` mode, this means that Camel will automatically configure the `JMSReplyTo` header with a temporary queue as the Return Address.

**Java**

```java
from("direct:foo")
  .to(ExchangePattern.InOut, "jms:queue:cheese");
```

**XML**

```xml
<route>
    <from uri="direct:foo"/>
    <to pattern="InOut" uri="jms:queue:cheese"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:foo
      steps:
        - to:
            uri: jms:queue:cheese
            pattern: InOut
```

You can also specify a named reply queue with the `replyTo` option (instead of a temporary queue). When doing so then `InOut` mode is implied:

**Java**

```java
from("direct:foo")
  .to("jms:queue:cheese?replyTo=myReplyQueue");
```

**XML**

```xml
<route>
    <from uri="direct:foo"/>
    <to uri="jms:queue:cheese?replyTo=myReplyQueue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:foo
      steps:
        - to:
            uri: jms:queue:cheese
            parameters:
              replyTo: myReplyQueue
```

## See Also

See the related [Request Reply](requestReply-eip.md) EIP.