# JMS - Sending

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to JMS Component](../jms-component.md)

Choose the queue at run time, set a priority or an expiry, and what happens when the broker is down.

## A Queue From the Message

With [To Dynamic](../eips/toD-eip.md), the name of the queue can come from the message:

**Java**

```java
from("direct:order")
    .toD("jms:queue:orders.${header.region}");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <toD uri="jms:queue:orders.${header.region}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - toD:
            uri: "jms:queue:orders.${header.region}"
```

This is fast, also with many queues: Camel makes one endpoint for all of them, and not one for each.

You can also set the header `CamelJmsDestinationName`. It is used instead of the queue of the endpoint:

**Java**

```java
from("direct:order")
    .setHeader("CamelJmsDestinationName", simple("orders.${header.region}"))
    .to("jms:queue:any");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <setHeader name="CamelJmsDestinationName">
    <simple>orders.${header.region}</simple>
  </setHeader>
  <to uri="jms:queue:any"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: CamelJmsDestinationName
            expression:
              simple:
                expression: "orders.${header.region}"
        - to:
            uri: jms:queue:any
```

The header is removed when the message is sent, so the next JMS step is not changed by it. When you have a `jakarta.jms.Destination` object, such as from the header `JMSReplyTo`, use the header `CamelJmsDestination`. It wins over the name.

## Priority, Expiry and Persistence

For all messages of an endpoint, use its options:

 
| Option | What it does |
| --- | --- |
| `priority=9` | From 0 to 9, with 4 as the default. A message with a higher priority can overtake the others |
| `timeToLive=60000` | The broker drops the message when nobody has received it after this time, in milliseconds |
| `deliveryPersistent=false` | The broker does not write the message to its disk. It is faster, but the message is lost when the broker stops |

For a single message, use headers, and set `preserveMessageQos=true`. Without it, these headers are not used:

**Java**

```java
from("direct:urgent")
    .setHeader("JMSPriority", constant("9"))
    .to("jms:queue:orders?preserveMessageQos=true");
```

**XML**

```xml
<route>
  <from uri="direct:urgent"/>
  <setHeader name="JMSPriority">
    <constant>9</constant>
  </setHeader>
  <to uri="jms:queue:orders?preserveMessageQos=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:urgent
      steps:
        - setHeader:
            name: JMSPriority
            expression:
              constant:
                expression: "9"
        - to:
            uri: jms:queue:orders
            parameters:
              preserveMessageQos: true
```

 
| Header | Value |
| --- | --- |
| `JMSPriority` | From 0 to 9 |
| `JMSExpiration` | When the message expires, in milliseconds since 1970. It is not the time to live |
| `JMSDeliveryMode` | `PERSISTENT` or `NON_PERSISTENT` |
> **Note**
> With `preserveMessageQos=true`, the options `priority`, `deliveryPersistent` and `deliveryDelay` of the endpoint are not used ([CAMEL-27885](https://issues.apache.org/jira/browse/CAMEL-27885)).

## When the Broker Is Down

The step fails, and your error handler takes over. Camel does not keep the message for later. So choose what to do:

-   **Try again.** Set a [redelivery policy](../../../manual/exception-clause.md). With `maximumRedeliveries=-1`, Camel tries for ever. The following messages wait, and stay in order.
    
-   **Leave it where it is.** Read from a source that gives you the message again when the route fails, such as a file, a database, or a queue with `transacted=true`.
    
-   **Save it somewhere else**, such as in a file, with [Circuit Breaker](../eips/circuitBreaker-eip.md) and its fallback.
    

## Look Into a Queue

You can read the messages of a queue and leave them there. With the Camel CLI, for a running application:

```bash
camel cmd browse --endpoint=jms:queue:orders
```

Or in Java:

_Java-only: the messages that wait in a queue_

```java
BrowsableEndpoint endpoint = context.getEndpoint(
        "jms:queue:orders?browseLimit=10", BrowsableEndpoint.class);
for (Exchange exchange : endpoint.getExchanges()) {
    log.info("Waiting: {}", exchange.getMessage().getBody(String.class));
}
```

You get at most 100 messages, or as many as `browseLimit`. With a `selector`, you get only the messages that match. It does not work with topics.

## Options of IBM MQ

Some options of IBM MQ are part of the name of the queue, such as `targetClient=1` for a receiver that does not know JMS. They cannot be in the address of Camel. So set the name in a header:

**Java**

```java
// ...
.setHeader("CamelJmsDestinationName", constant("queue:///MY_QUEUE?targetClient=1"))
.to("wmq:queue:MY_QUEUE?useMessageIDAsCorrelationID=true");
```

**XML**

```xml
<!-- ... -->
<setHeader name="CamelJmsDestinationName">
  <constant>queue:///MY_QUEUE?targetClient=1</constant>
</setHeader>
<to uri="wmq:queue:MY_QUEUE?useMessageIDAsCorrelationID=true"/>
```

**YAML**

```yaml
# ...
- setHeader:
    name: CamelJmsDestinationName
    expression:
      constant:
        expression: "queue:///MY_QUEUE?targetClient=1"
- to:
    uri: wmq:queue:MY_QUEUE
    parameters:
      useMessageIDAsCorrelationID: true
```

Some versions of WMQ won’t accept this option on the destination name, and you will get an exception like:

```
com.ibm.msg.client.jms.DetailedJMSException: JMSCC0005: The specified
value 'MY_QUEUE?targetClient=1' is not allowed for
'XMSC_DESTINATION_NAME'
```

Then set a resolver, which makes the queue:

_Java-only: programmatic JMS component configuration with custom \`DestinationResolver\`_

```java
JmsComponent wmq = new JmsComponent(connectionFactory);

wmq.setDestinationResolver((session, destinationName, pubSubDomain) -> {
    return session.createQueue("queue:///" + destinationName + "?targetClient=1");
});
```

Do not cast the session to an IBM MQ class such as `MQQueueSession`. A pooled connection factory (`JmsPoolConnectionFactory`) or Spring’s `CachingConnectionFactory` hands out a wrapper or a proxy of the session, so the cast fails with a `ClassCastException`. The wrapper passes `createQueue` on to the IBM MQ session, which parses the `queue:///` name itself.