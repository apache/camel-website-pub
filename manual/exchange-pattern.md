# Exchange Pattern

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The _exchange pattern_ says if someone waits for an answer:

  
| Pattern | What it means | Such as |
| --- | --- | --- |
| `InOnly` | Send the message and go on. Nobody waits. | An event, a file, a message on a queue |
| `InOut` | Send the message and wait for the answer. | An HTTP call, a question to a service over a queue |

This matters when a route gets its message from a caller that waits, and only wants to put it on a queue. This web service accepts an order and answers at once:

**Java**

```java
from("platform-http:/orders")
    .to(ExchangePattern.InOnly, "jms:queue:orders")
    .setBody(constant("Thank you"));
```

**XML**

```xml
<route>
    <from uri="platform-http:/orders"/>
    <to uri="jms:queue:orders" pattern="InOnly"/>
    <setBody>
        <constant>Thank you</constant>
    </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      steps:
        - to:
            uri: jms:queue:orders
            pattern: InOnly
        - setBody:
            expression:
              constant:
                expression: Thank you
```

> **Important**
> Without `InOnly`, the JMS endpoint waits for an answer on a reply queue, as the HTTP client does wait for one. When nobody answers, the call fails after 20 seconds with an `ExchangeTimedOutException`.

## Where the pattern comes from, and who looks at it

The start of the route sets the pattern: `InOut` for `platform-http` and others that answer their caller, and `InOnly` for a file, a timer or Kafka. It goes with the message through the whole route, also into other routes. `${exchange.pattern}` shows it in a [log](../components/4.22.x/eips/log-eip.md).

Only the endpoints that a route sends to look at it, and only the ones that can do both, such as JMS and SEDA. HTTP always waits for the answer, and Kafka never does. Steps such as `setBody`, `bean` or a [processor](processor.md) change the message in the same way with both patterns.

The page [Request Reply and Event Message](../components/4.22.x/eips/requestReply-eip.md) has the tables: which pattern each kind of consumer sets, what each component does with it, and how long it waits.

## Change the pattern

 
| For | Use |
| --- | --- |
| One step | `.to(ExchangePattern.InOnly, "jms:queue:orders")`, or `pattern` in XML and YAML. The steps after it have the pattern from before. |
| One endpoint | The option `exchangePattern`: `jms:queue:orders?exchangePattern=InOnly` |
| The rest of the route | [`setExchangePattern`](../components/next/eips/requestReply-eip.md#_using_setexchangepattern_eip) |