# Stop

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Stop ends the routing of a message: the steps after it do not run.

This is not an error. The message is done, as if it had reached the end of the route: a file is moved to the `.camel` folder, a message is taken from the queue, a transaction is committed, and the caller of an HTTP service gets the message as it is at the Stop. To end the route with an error, use [Throw Exception](throwException-eip.md).

## Example

A message with the word Bye goes to `mock:bye`, and stops there. All others go on after the [Choice](choice-eip.md), to `mock:result`:

**Java**

```java
from("direct:start")
    .choice()
        .when(body().contains("Hello")).to("mock:hello")
        .when(body().contains("Bye")).to("mock:bye").stop()
        .otherwise().to("mock:other")
    .end()
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <choice>
    <when>
      <simple>${body} contains 'Hello'</simple>
      <to uri="mock:hello"/>
    </when>
    <when>
      <simple>${body} contains 'Bye'</simple>
      <to uri="mock:bye"/>
      <stop/>
    </when>
    <otherwise>
      <to uri="mock:other"/>
    </otherwise>
  </choice>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} contains 'Hello'"
                steps:
                  - to:
                      uri: mock:hello
              - expression:
                  simple:
                    expression: "${body} contains 'Bye'"
                steps:
                  - to:
                      uri: mock:bye
                  - stop: {}
            otherwise:
              steps:
                - to:
                    uri: mock:other
        - to:
            uri: mock:result
```

In YAML, Stop has no options, so it is an empty node: `stop: {}`.

The route above, drawn by Camel:

![Diagram: from direct:start to a choice with three branches: Hello goes to mock:hello, Bye goes to mock:bye and then stop, and otherwise to mock:other; after the choice to mock:result](_images/eip/route-stop.png)

## What Exactly Stops?

Stop is about the whole message, and not only about the block or the route that it is in:

 
| Stop in | What stops |
| --- | --- |
| [Choice](choice-eip.md), [Filter](filter-eip.md), [Loop](loop-eip.md), [Step](step-eip.md) | The whole route, and not only the block |
| A route called with [Direct](../direct-component.md), or by an [Enrich](enrich-eip.md) | That route, **and the route that called it** |
| A route called with [Wire Tap](wireTap-eip.md), or with [SEDA](../seda-component.md) when nobody waits for the reply | Only that route, as it has a message of its own |
| A part of a [Split](split-eip.md) | Only this part. The other parts go on, and so does the route after the Split, see below. |
| One of the routes of a [Multicast](multicast-eip.md) or [Recipient List](recipientList-eip.md) | Only this route. The others go on. For the route after it, see below. |
| [Do Try](doTry-eip.md) | The whole route. The steps in `doFinally` do **not** run. |

After a Split, Multicast or Recipient List, the route goes on with the message that the [aggregation strategy](aggregation-strategy.md) returns. When that is a message that stopped, the route stops too. For example, a Multicast and a Recipient List use the last message when you do not set a strategy, so with a single recipient that stops, the calling route stops as well. Without a strategy, a Split goes on with the original message, and so never stops the route.

> **Tip**
> To leave only the route that is called, and go on in the calling route, do not use Stop. Put the steps that must not run into a [Choice](choice-eip.md) or [Filter](filter-eip.md) instead.

## Stopping From Java

A [Processor](../../../manual/processor.md) stops the message with `setRouteStop`:

_Java-only: stopping in a processor_

```java
public void process(Exchange exchange) throws Exception {
    if (exchange.getMessage().getBody() == null) {
        exchange.setRouteStop(true);
    }
}
```

## Options

The Stop eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |

## Message Body

The message body at each side of the Stop EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Stops the routing of the message: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## See Also

-   [Throw Exception](throwException-eip.md), to end with an error
    
-   [Rollback](rollback-eip.md), to roll the transaction back
    
-   [Filter](filter-eip.md), to skip some steps only