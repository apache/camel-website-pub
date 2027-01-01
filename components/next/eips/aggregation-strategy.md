# Aggregation Strategies

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An aggregation strategy says how two messages become one. Camel calls it again and again: with the result so far, and the next message. Six EIPs use it:

  
| EIP | Joins | Without a strategy |
| --- | --- | --- |
| [Aggregate](aggregate-eip.md) | The messages of a group | Does not start |
| [Split](split-eip.md) | The results of the parts | The route goes on with the original message |
| [Multicast](multicast-eip.md), [Recipient List](recipientList-eip.md) | The replies of the endpoints | The route goes on with the last reply |
| [Enrich](enrich-eip.md), [Poll Enrich](pollEnrich-eip.md) | Your message and the one from the other endpoint | The body of the other message replaces yours |

## Ready-Made Strategies

These cover most cases. Without another package in the table, they are in `org.apache.camel.processor.aggregate`:

 
| Class | The result |
| --- | --- |
| `GroupedBodyAggregationStrategy` | A list with all the bodies |
| `StringAggregationStrategy` | The bodies as one text, with a `delimiter` between them |
| `GroupedMessageAggregationStrategy` | A list with all the messages, with their headers |
| `GroupedExchangeAggregationStrategy` | A list with all the exchanges. The headers are only in the list. |
| `UseLatestAggregationStrategy` | The last message |
| `UseOriginalAggregationStrategy` | The message from before the Split or Multicast. Not for Aggregate. |
| `ZipAggregationStrategy`, `TarAggregationStrategy` | One file with all the messages as entries, see [Zip File](../dataformats/zipFile-dataformat.md) and [Tar File](../dataformats/tarFile-dataformat.md) |
| `XsltAggregationStrategy` | One XML document, made by a stylesheet, see [XSLT](../xslt-component.md) |
| `ElasticsearchBulkRequestAggregationStrategy`, `OpensearchBulkRequestAggregationStrategy` | One bulk request, see [Elasticsearch](../elasticsearch-component.md) and [OpenSearch](../opensearch-component.md) |

This example joins the replies of two endpoints with a line break:

**Java**

```java
from("direct:report")
    .multicast(AggregationStrategies.string("\n"))
        .to("direct:sales")
        .to("direct:stock")
    .end()
    .to("direct:mail");
```

**XML**

```xml
<camel>

  <bean name="joinLines"
        type="org.apache.camel.processor.aggregate.StringAggregationStrategy">
    <properties>
      <property key="delimiter" value="&#10;"/>
    </properties>
  </bean>

  <route>
    <from uri="direct:report"/>
    <multicast aggregationStrategy="joinLines">
      <to uri="direct:sales"/>
      <to uri="direct:stock"/>
    </multicast>
    <to uri="direct:mail"/>
  </route>

</camel>
```

**YAML**

```yaml
- beans:
    - name: joinLines
      type: org.apache.camel.processor.aggregate.StringAggregationStrategy
      properties:
        delimiter: "\n"
- route:
    from:
      uri: direct:report
      steps:
        - multicast:
            aggregationStrategy: joinLines
            steps:
              - to:
                  uri: direct:sales
              - to:
                  uri: direct:stock
        - to:
            uri: direct:mail
```

When the strategy needs no options, you can also use the class name with `#class:` in XML and YAML, and leave the bean out.

In Java, `AggregationStrategies` makes all of these, such as `AggregationStrategies.groupedBody()`. With `flexible()`, it can also collect a single value of each message, here the `price`:

_Java-only: collecting a value of each message_

```java
.split(body())
    .aggregationStrategy(AggregationStrategies.flexible(Integer.class)
        .pick(simple("${header.price}"))
        .accumulateInCollection(ArrayList.class))
```

## Your Own, as a Bean

For your own logic, write a method that takes the two bodies, and returns the new one. It needs no class of Camel. This one adds up prices:

_Java-only: a bean that adds up prices_

```java
@BindToRegistry("prices")
public class Prices {

    public int add(int total, int price) {
        return total + price;
    }
}
```

**Java**

```java
from("direct:prices")
    .split(body(), AggregationStrategies.bean(Prices.class, "add"))
        .to("direct:price")
    .end()
    .log("The total is ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:prices"/>
  <split aggregationStrategy="prices" aggregationStrategyMethodName="add">
    <simple>${body}</simple>
    <to uri="direct:price"/>
  </split>
  <log message="The total is ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:prices
      steps:
        - split:
            aggregationStrategy: prices
            aggregationStrategyMethodName: add
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: direct:price
        - log:
            message: "The total is ${body}"
```

For the first message, there is nothing to join, so Camel does not call the method, and the first body is the first result. You can leave the name of the method out when the class has only one.

With more parameters, the method also gets the headers and the exchange properties. The first half is the result so far, and the second half is the next message:

 
| Parameters | Such as |
| --- | --- |
| 2 | `String join(String body, String nextBody)` |
| 4 | `String join(String body, Map headers, String nextBody, Map nextHeaders)` |
| 6 | `String join(String body, Map headers, Map properties, String nextBody, Map nextHeaders, Map nextProperties)` |

To change the headers of the result, change the first `Map`.

### When There Is Nothing Yet

Set `aggregationStrategyMethodAllowNull` to `true` when the result has another type than the messages. Then Camel calls the method for the first message too, with `null` as the result so far:

_Java-only: a method that collects the names of users_

```java
public List<String> addName(List<String> names, User user) {
    if (names == null) {
        names = new ArrayList<>();
    }
    names.add(user.name());
    return names;
}
```

In Java, this is `AggregationStrategies.beanAllowNull(Users.class, "addName")`.

It also matters for [Poll Enrich](pollEnrich-eip.md): when there is no message before the timeout, the _second_ parameter is `null`. Without this option, Camel does not call the method then, and your message stays as it is.

## As a Java Class

Implement `org.apache.camel.AggregationStrategy` when you need more than the bodies and headers, such as the errors. This one keeps the cheapest offer:

_Java-only: a strategy that keeps the cheapest offer_

```java
@BindToRegistry("cheapest")
public class CheapestOffer implements AggregationStrategy {

    @Override
    public Exchange aggregate(Exchange oldExchange, Exchange newExchange) {
        if (newExchange.getException() != null) {
            return oldExchange != null ? oldExchange : newExchange;
        }
        if (oldExchange == null || oldExchange.getException() != null) {
            return newExchange;
        }
        int best = oldExchange.getMessage().getBody(Integer.class);
        int next = newExchange.getMessage().getBody(Integer.class);
        return next < best ? newExchange : oldExchange;
    }
}
```

-   For the first message, `oldExchange` is `null`.
    
-   Return one of the two exchanges, and not a new one.
    
-   With Split, Multicast and Recipient List, `newExchange` can have an exception, which you can ignore as above. When all fail, this strategy returns one of them, and so the route fails too.
    
-   An error that an `onException` with `handled` has handled is not there any more. Look at the exchange property `CamelExceptionCaught` then.
    
-   Keep no state in fields. All messages use the same instance of the class.
    

The interface has some more methods that you can implement:

 
| Method | Camel calls it |
| --- | --- |
| `aggregate`, with a third parameter | With the message from before the EIP, for Split, Multicast and Recipient List |
| `onCompletion` | When the last message is in. Must not throw an exception. |
| `timeout` | When the timeout of the EIP is over. Must not throw an exception. |
| `preComplete` | Before a message is added, see below |

## Deciding When a Group Is Complete

With the [Aggregate](aggregate-eip.md) EIP, the strategy can also complete groups, next to the completions of the route. This is useful when it depends on the content, such as a limit for the size.

This strategy joins texts of up to 100 characters. `preComplete` says if the group is complete _without_ the new message, which then starts the next group:

_Java-only: a strategy with a limit for the size_

```java
public class MaxLength implements AggregationStrategy {

    @Override
    public boolean canPreComplete() {
        return true;
    }

    @Override
    public boolean preComplete(Exchange oldExchange, Exchange newExchange) {
        return oldExchange != null
                && length(oldExchange) + length(newExchange) > 100;
    }

    @Override
    public Exchange aggregate(Exchange oldExchange, Exchange newExchange) {
        if (oldExchange == null) {
            return newExchange;
        }
        oldExchange.getMessage().setBody(
                oldExchange.getMessage().getBody(String.class)
                        + newExchange.getMessage().getBody(String.class));
        return oldExchange;
    }

    private static int length(Exchange exchange) {
        return exchange.getMessage().getBody(String.class).length();
    }
}
```

With such a strategy, only `completionTimeout` and `completionInterval` of the route still work. The others, such as `completionSize`, are ignored. Set one of the two, or the last group waits for ever.

To complete the group _with_ the new message, set an exchange property on the exchange that `aggregate` returns:

 
| Exchange property, set to `true` | Completes |
| --- | --- |
| `CamelAggregationCompleteCurrentGroup` | This group |
| `CamelAggregationCompleteAllGroups` | All the groups that were there before |

## See Also

-   [Aggregate](aggregate-eip.md), for the completions, and where the groups are kept
    
-   [Splitting When Parts Fail](split-errors.md)
    
-   [Scatter-Gather](scatter-gather.md), for an example with the best quote