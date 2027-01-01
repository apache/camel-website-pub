# JMS - Request-Reply

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to JMS Component](../jms-component.md)

Send a request to a queue and wait for the reply. For a first example, see [Send a Request and Wait for the Reply](../jms-component.md#_sending_a_request_and_waiting_for_the_reply).

## Does Camel Wait?

The pattern of the message decides it:

 
| When you send | What Camel does |
| --- | --- |
| The pattern is `InOnly`, such as from a timer, a file, or another queue | It sends the message, and goes on |
| The pattern is `InOut`, such as from HTTP, REST or `template.requestBody` | It sends the message, and waits for the reply |
| You set the pattern of this step, with `exchangePattern=InOnly` or `exchangePattern=InOut` | As you say | 
| When you receive | What Camel does |
| --- | --- |
| The message has a `JMSReplyTo` | At the end of your route, it sends the body to this queue |
| The message has no `JMSReplyTo` | It sends nothing |
| You set `disableReplyTo=true` | It sends nothing. You can reply yourself, see [below](#_using_jmsreplyto_for_late_replies) |

## Request-reply over JMS

Camel makes a queue for the replies. Mostly, this is what you want. When your broker does not allow temporary queues, give it a queue of your own with `replyTo`:

![The three kinds of reply queues, with two instances of an application. Temporary, the default: the broker makes a queue for each instance, which is fast. Shared, with replyTo: one queue for all, where each instance selects its own replies, so a reply can wait for a second. Exclusive, with replyTo and replyToType=Exclusive: you give each instance and each endpoint a queue of its own, which is fast, but with the same name for two instances, replies get lost](../_images/jms-reply-queues.svg)

**Java**

```java
from("direct:stock")
    .to(ExchangePattern.InOut,
        "jms:queue:stock?replyTo=replies.1&replyToType=Exclusive")
    .log("In stock: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:stock"/>
  <to uri="jms:queue:stock?replyTo=replies.1&amp;replyToType=Exclusive" pattern="InOut"/>
  <log message="In stock: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - to:
            uri: jms:queue:stock
            pattern: InOut
            parameters:
              replyTo: replies.1
              replyToType: Exclusive
        - log:
            message: "In stock: ${body}"
```

-   **Shared:** Camel looks for the replies once a second, as it must tell the broker which ones it waits for. With `receiveTimeout=250`, it looks four times a second.
    
-   **Exclusive:** each instance of your application needs a name of its own, such as with a property `replyTo=replies.{{env:HOSTNAME}}`. Two routes need two names too.
    
-   **Do not read from the queue** of the replies with a route. It would take the replies away.
    

With many requests at a time, set `replyToConcurrentConsumers=5`, so that more than one thread takes the replies. `concurrentConsumers` is only for routes that start with JMS.

### How Camel Finds the Right Reply

Each request has a `JMSCorrelationID`, and the reply must have the same one. A Camel service does this for you. Some other services, mostly with IBM MQ, take the `JMSMessageID` of the request instead. For them, set `useMessageIDAsCorrelationID=true`.

A reply with an ID that Camel does not know is logged as a warning, and not used. Your request then times out.

## Timeouts

Without a reply, the step fails after 20 seconds, with an `ExchangeTimedOutException`. Set another time with `requestTimeout`:

**Java**

```java
from("direct:stock")
    .to(ExchangePattern.InOut, "jms:queue:stock?requestTimeout=5s")
    .log("In stock: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:stock"/>
  <to uri="jms:queue:stock?requestTimeout=5s" pattern="InOut"/>
  <log message="In stock: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - to:
            uri: jms:queue:stock
            pattern: InOut
            parameters:
              requestTimeout: 5s
        - log:
            message: "In stock: ${body}"
```

For one message, set the header `CamelJmsRequestTimeout`, in milliseconds.

### The Request Is Never Received

The request also expires after this time, as nobody waits for its reply any more. But each machine uses its own clock. When the clock of the receiver is ahead, the request can have expired before it arrives. Then set the clocks right, or set `disableTimeToLive=true`, so the request never expires.

## Reply Later

Your route does not have to reply at its end. Set `disableReplyTo=true`, and send the reply yourself, when you have it:

**Java**

```java
from("jms:queue:stock?disableReplyTo=true")
    .to("bean:warehouse?method=count")
    .setHeader("CamelJmsDestination", simple("${header.JMSReplyTo}"))
    .to("jms:queue:any");
```

**XML**

```xml
<route>
  <from uri="jms:queue:stock?disableReplyTo=true"/>
  <to uri="bean:warehouse?method=count"/>
  <setHeader name="CamelJmsDestination">
    <simple>${header.JMSReplyTo}</simple>
  </setHeader>
  <to uri="jms:queue:any"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:stock
      parameters:
        disableReplyTo: true
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: count
        - setHeader:
            name: CamelJmsDestination
            expression:
              simple:
                expression: "${header.JMSReplyTo}"
        - to:
            uri: jms:queue:any
```

`CamelJmsDestination` is the queue of the reply, and is used instead of the one of the endpoint. Keep the header `JMSCorrelationID`, so the other side finds its request.

## Somebody Else Gets the Reply

To send a message and have the reply go to another queue, set the header `JMSReplyTo`, and `preserveMessageQos=true`. Otherwise Camel removes this header, as it does not wait for a reply:

**Java**

```java
from("direct:stock")
    .setHeader("JMSReplyTo", constant("answers"))
    .to("jms:queue:stock?exchangePattern=InOnly&preserveMessageQos=true");
```

**XML**

```xml
<route>
  <from uri="direct:stock"/>
  <setHeader name="JMSReplyTo">
    <constant>answers</constant>
  </setHeader>
  <to uri="jms:queue:stock?exchangePattern=InOnly&amp;preserveMessageQos=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - setHeader:
            name: JMSReplyTo
            expression:
              constant:
                expression: answers
        - to:
            uri: jms:queue:stock
            parameters:
              exchangePattern: InOnly
              preserveMessageQos: true
```