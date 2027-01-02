# Notify Builder

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

In a test, you send a message and then check the result. But when is the message done? A `NotifyBuilder` waits until it is. It works with your real routes, as you do not have to add anything to them.

## Example

This route moves orders from one folder to another:

_Java-only: the route to test_

```java
public class OrderRoute extends RouteBuilder {

    @Override
    public void configure() {
        from("file:target/inbox").routeId("orders")
            .to("file:target/orders");
    }
}
```

The test writes a file into the first folder, and waits until the route is done with it:

_Java-only: a test that waits with NotifyBuilder_

```java
public class OrderRouteTest extends CamelTestSupport {

    @Override
    protected RoutesBuilder createRouteBuilder() {
        return new OrderRoute();
    }

    @Test
    void movesTheOrder() throws Exception {
        NotifyBuilder notify = new NotifyBuilder(context)
                .fromRoute("orders").whenCompleted(1)
                .create();

        Files.writeString(Path.of("target/inbox/order.txt"), "2 pens");

        assertTrue(notify.matches(10, TimeUnit.SECONDS), "The order is not done");
        assertEquals("2 pens", Files.readString(Path.of("target/orders/order.txt")));
    }
}
```

-   Create the notifier first, and then send the message. It only counts what comes after `create()`.
    
-   `matches` returns `true` as soon as the condition is met, and `false` when the time is over. Always check it.
    

## Received, Done, Completed or Failed

`NotifyBuilder` tells three outcomes of an exchange apart, and the names of its methods use them:

 
| Outcome | Meaning |
| --- | --- |
| _Done_ | The exchange is done, whether it completed or failed (`whenDone`). |
| _Completed_ | The exchange completed with success (`whenCompleted`). |
| _Failed_ | The exchange failed, for example an exception was thrown and not handled (`whenFailed`). |

_Received_ (`whenReceived`) comes earlier: a route has received the exchange, and may still be routing it.

> **Tip**
> The `when...(number)` methods match _at least_ that number, so more messages still match. Use the `whenExactly...` methods when the number must be exact.

## Conditions You Can Copy

Write these between `new NotifyBuilder(context)` and `.create()`:

 
| Wait until | Write |
| --- | --- |
| 5 messages are done | `.whenDone(5)` |
| 5 messages of an endpoint are done | `.from("direct:foo").whenDone(5)` |
| A message of any JMS queue is done | `.from("jms:*").whenDone(1)` |
| 3 messages of some routes are done | `.fromRoute("order*").whenDone(3)` |
| The first message is done | `.whenDoneByIndex(0)` |
| 5 messages with a word in them are done | `.filter(body().contains("test")).whenDone(5)` |
| Two messages have come in, in this order | `.whenBodiesReceived("Hello", "Bye")` |
| One message with a word in it has come in | `.whenAnyReceivedMatches(body().contains("Camel"))` |
| 3 messages went to a queue | `.whenDone(3).wereSentTo("jms:queue:good")` |
| 3 messages were fine, and one failed | `.whenDone(3).wereSentTo("jms:queue:good").and().whenFailed(1).wereSentTo("jms:queue:bad")` |
| 5 messages of one endpoint and 7 of another are done | `.from("direct:foo").whenDone(5).and().from("direct:bar").whenDone(7)` |

You can have more than one notifier in a test.

## With the Checks of a Mock

A [Mock](../components/4.22.x/mock-component.md) endpoint has many assertions. Combine it with `NotifyBuilder` to use them on a route that does not send to the mock:

_Java-only: combining Mock endpoint with NotifyBuilder_

```java
// mock:assert does NOT exist in the route; it is only used for its expectations
MockEndpoint mock = getMockEndpoint("mock:assert");
mock.expectedBodiesReceivedInAnyOrder("Hello World", "Bye World", "Hi World");

NotifyBuilder notify = new NotifyBuilder(context)
    .from("direct:foo").whenReceivedSatisfied(mock)
    .create();
```

The mock sets the expectation (three messages, in any order), and the builder says that they come in from the `direct:foo` endpoint. The builder hands the matching exchanges to the mock, as if the mock were at the end of the route. Prefer the mock for fine-grained expectations: you may know its assertions already.

## All Methods

### Which exchanges count

 
| Method | Description |
| --- | --- |
| `from(endpointUri)` | Only the exchanges that come in from this endpoint. The URI can be a pattern. |
| `fromRoute(routeId)` | Only the exchanges that this route consumed. The route id can be a pattern. |
| `fromCurrentRoute(routeId)` | Only the exchanges while they are in this route, also when another route called it, such as with `direct`. The route id can be a pattern. |
| `filter(predicate)` | Only the exchanges that match the [predicate](predicate.md). |
| `filter()` | The same, with the predicate given as an expression clause, such as `filter().simple("${body} contains 'test'")`. |
| `wereSentTo(endpointUri)` | Only the exchanges that were sent to this endpoint at least once. The URI can be a pattern. |

The patterns are matched as in [Intercept](../components/4.22.x/eips/intercept.md): an exact match first, then a wildcard (`jms:*`), then a regular expression.

### Conditions

 
| Method | Description |
| --- | --- |
| `whenReceived(number)` | At least this number of exchanges have been received. |
| `whenDone(number)` | At least this number of exchanges are done. |
| `whenCompleted(number)` | At least this number of exchanges have completed. |
| `whenFailed(number)` | At least this number of exchanges have failed. |
| `whenExactlyDone(number)` | Exactly this number of exchanges are done. |
| `whenExactlyCompleted(number)` | Exactly this number of exchanges have completed. |
| `whenExactlyFailed(number)` | Exactly this number of exchanges have failed. |
| `whenDoneByIndex(index)` | The exchange with this index (zero-based, in the order the exchanges were created) is done. |
| `whenAnyReceivedMatches(predicate)` | Any received exchange matches the predicate. |
| `whenAnyDoneMatches(predicate)` | Any done exchange matches the predicate. |
| `whenAllReceivedMatches(predicate)` | All received exchanges match the predicate. |
| `whenAllDoneMatches(predicate)` | All done exchanges match the predicate. |
| `whenBodiesReceived(bodies...)` | These bodies have been received, in this order. Additional messages are ignored. |
| `whenBodiesDone(bodies...)` | These bodies are done, in this order. Additional messages are ignored. |
| `whenExactBodiesReceived(bodies...)` | Exactly these bodies have been received, in this order, and no others. |
| `whenExactBodiesDone(bodies...)` | Exactly these bodies are done, in this order, and no others. |
| `whenReceivedSatisfied(mock)` | The mock endpoint is satisfied by the received exchanges (see the example below). |
| `whenDoneSatisfied(mock)` | The mock endpoint is satisfied by the done exchanges. |
| `whenReceivedNotSatisfied(mock)` | The mock endpoint is not satisfied by the received exchanges. |
| `whenDoneNotSatisfied(mock)` | The mock endpoint is not satisfied by the done exchanges. |

### Combining, creating and matching

 
| Method | Description |
| --- | --- |
| `and()` | Appends the next expression with the _and_ operator. |
| `or()` | Appends the next expression with the _or_ operator. |
| `not()` | Appends the next expression with the _not_ operator. |
| `waitTime(millis)` | The time that `matchesWaitTime()` waits, 10 seconds by default. |
| `create()` | Creates the notifier. Call it when the expression is complete, and before you match. |
| `matches()` | Whether the notifier matches now. It returns immediately. |
| `matches(timeout, timeUnit)` | Waits until the notifier matches, or the timeout elapses. Returns `true` when it matches, and `false` on a timeout. |
| `matchesWaitTime()` | The same as `matches(timeout, timeUnit)`, with the time of `waitTime(millis)` (10 seconds by default). |
| `reset()` | Resets the notifier, so it counts again from zero. |
| `destroy()` | Removes the notifier from the `CamelContext`. It cannot be used again. |
> **Tip**
> A test can have several `NotifyBuilder` instances, one per condition to wait for.