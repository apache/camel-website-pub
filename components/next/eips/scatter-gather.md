# Scatter-Gather

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Asks many services the same question at the same time, and makes one answer of all their answers. For example, ask three suppliers for a price, and take the lowest one.

![A quote request is broadcast to vendors A, B and C, and an aggregator picks the best quote of their answers](_images/eip/BroadcastAggregate.gif)

It is the [Scatter-Gather](https://www.enterpriseintegrationpatterns.com/patterns/messaging/BroadcastAggregate.html) from the [EIP patterns](enterprise-integration-patterns.md). Camel has no step with this name. You build it with a [Multicast](multicast-eip.md) or a [Recipient List](recipientList-eip.md).

## Example

The body is the name of a product. Each of the routes `direct:supplier-a`, `direct:supplier-b` and `direct:supplier-c` calls one supplier, and returns the price in the body, and its name in the header `supplier`:

**Java**

```java
from("direct:quote")
    .multicast(new LowestPrice()).parallelProcessing().timeout(1000)
        .to("direct:supplier-a", "direct:supplier-b", "direct:supplier-c")
    .end()
    .log("Best price is ${body} from ${header.supplier}");
```

**XML**

```xml
<route>
  <from uri="direct:quote"/>
  <multicast aggregationStrategy="#class:com.acme.LowestPrice"
             parallelProcessing="true" timeout="1000">
    <to uri="direct:supplier-a"/>
    <to uri="direct:supplier-b"/>
    <to uri="direct:supplier-c"/>
  </multicast>
  <log message="Best price is ${body} from ${header.supplier}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:quote
      steps:
        - multicast:
            aggregationStrategy: "#class:com.acme.LowestPrice"
            parallelProcessing: true
            timeout: "1000"
            steps:
              - to:
                  uri: direct:supplier-a
              - to:
                  uri: direct:supplier-b
              - to:
                  uri: direct:supplier-c
        - log:
            message: "Best price is ${body} from ${header.supplier}"
```

The route, drawn by Camel:

![Diagram: from direct:quote to a multicast with the three suppliers, and then a log](_images/eip/route-scatter-gather.png)

The [aggregation strategy](aggregate-eip.md) gets one answer after the other, and keeps the best one:

_Java-only: take the lowest price_

```java
public class LowestPrice implements AggregationStrategy {

    @Override
    public Exchange aggregate(Exchange best, Exchange answer) {
        if (answer.isFailed()) {
            return best;
        }
        if (best == null || price(answer) < price(best)) {
            return answer;
        }
        return best;
    }

    private double price(Exchange exchange) {
        return exchange.getMessage().getBody(Double.class);
    }
}
```

-   With `parallelProcessing`, all suppliers are asked at the same time. The answer takes as long as the slowest supplier, and not as long as all of them together.
    
-   With `timeout`, nobody waits for more than one second. When it is over, the route goes on with the answers that it has.
    

When the suppliers are not always the same, use a [Recipient List](recipientList-eip.md), which has the same options, and gets the endpoints from the message or from a bean.

## When a Supplier Does Not Answer

In the example, prices are 79.90 from A, 69.90 from B and 59.90 from C:

 
| What happens | The result |
| --- | --- |
| All answer | 59.90 from C |
| C takes 3 seconds | 69.90 from B, after one second. The answer of C is lost. |
| C fails | 69.90 from B, because `LowestPrice` leaves out an answer that failed |
| All fail | **The question**. The body is still the name of the product, and there is no error. |

For the last one, the route must check if there is a price, right after the Multicast:

**Java**

```java
.choice()
    .when(simple("${header.supplier} == null"))
        .throwException(new IllegalStateException("No supplier has answered"))
.end()
```

**XML**

```xml
<choice>
  <when>
    <simple>${header.supplier} == null</simple>
    <throwException exceptionType="java.lang.IllegalStateException"
                    message="No supplier has answered"/>
  </when>
</choice>
```

**YAML**

```yaml
- choice:
    when:
      - expression:
          simple:
            expression: "${header.supplier} == null"
        steps:
          - throwException:
              exceptionType: java.lang.IllegalStateException
              message: No supplier has answered
```

> **Tip**
> Give each supplier its own timeout too, such as `responseTimeout` of the HTTP component. The timeout of the Multicast does not stop a call that is running.

## When the Answers Come Later

Some answers take minutes or days, such as when each supplier sends a message back. Then nobody waits. One route sends the questions, and another one collects the answers with an [Aggregate](aggregate-eip.md):

**Java**

```java
from("direct:quote")
    .setHeader("quoteId", simple("${exchangeId}"))
    .to(ExchangePattern.InOnly, "jms:queue:supplier-a")
    .to(ExchangePattern.InOnly, "jms:queue:supplier-b")
    .to(ExchangePattern.InOnly, "jms:queue:supplier-c");

from("jms:queue:prices")
    .aggregate(header("quoteId"), new LowestPrice())
        .completionSize(3).completionTimeout(60000)
        .to("direct:best-price");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:quote"/>
    <setHeader name="quoteId">
      <simple>${exchangeId}</simple>
    </setHeader>
    <to uri="jms:queue:supplier-a" pattern="InOnly"/>
    <to uri="jms:queue:supplier-b" pattern="InOnly"/>
    <to uri="jms:queue:supplier-c" pattern="InOnly"/>
  </route>
  <route>
    <from uri="jms:queue:prices"/>
    <aggregate aggregationStrategy="#class:com.acme.LowestPrice"
               completionSize="3" completionTimeout="60000">
      <correlationExpression>
        <header>quoteId</header>
      </correlationExpression>
      <to uri="direct:best-price"/>
    </aggregate>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:quote
      steps:
        - setHeader:
            name: quoteId
            expression:
              simple:
                expression: "${exchangeId}"
        - to:
            uri: jms:queue:supplier-a
            pattern: InOnly
        - to:
            uri: jms:queue:supplier-b
            pattern: InOnly
        - to:
            uri: jms:queue:supplier-c
            pattern: InOnly
- route:
    from:
      uri: jms:queue:prices
      steps:
        - aggregate:
            aggregationStrategy: "#class:com.acme.LowestPrice"
            completionSize: 3
            completionTimeout: "60000"
            correlationExpression:
              header:
                expression: quoteId
            steps:
              - to:
                  uri: direct:best-price
```

Each supplier must send the header `quoteId` back, as it says which question the answer is for.

The best price goes on when all three have answered, or when there was no new answer for one minute.

> **Warning**
> An answer that comes after that starts a new group. So a second "best price" follows, from this answer alone. To stop this, set `closeCorrelationKeyOnCompletion` to the number of questions to remember, such as `10000`. A late answer then fails with a `ClosedCorrelationKeyException`, which you can handle with [onException](../../../manual/exception-clause.md).

The answers are kept in memory while Camel waits. To keep them when the application stops, see [Aggregate](aggregate-eip.md).

## See Also

-   [Multicast](multicast-eip.md) and [Recipient List](recipientList-eip.md), with all their options
    
-   [Enrich](enrich-eip.md), when you ask only one service
    
-   [Composed Message Processor](composed-message-processor.md), when each part of a message goes to another service