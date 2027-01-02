# AdviceWith

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Your route reads from a folder and sends to a queue, and you want to test it without either. AdviceWith changes a route for one test, just before it starts. The code of the route stays as it is.

## Example

This route sends urgent orders to a queue of their own:

**Java**

```java
from("file:inbox").routeId("orders")
    .choice()
        .when(simple("${body} contains 'urgent'"))
            .to("jms:queue:urgent")
        .otherwise()
            .to("jms:queue:normal");
```

**XML**

```xml
<route id="orders">
    <from uri="file:inbox"/>
    <choice>
        <when>
            <simple>${body} contains 'urgent'</simple>
            <to uri="jms:queue:urgent"/>
        </when>
        <otherwise>
            <to uri="jms:queue:normal"/>
        </otherwise>
    </choice>
</route>
```

**YAML**

```yaml
- route:
    id: orders
    from:
      uri: file:inbox
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} contains 'urgent'"
                steps:
                  - to:
                      uri: jms:queue:urgent
            otherwise:
              steps:
                - to:
                    uri: jms:queue:normal
```

The test sends a message to it, and looks at which queue it goes to. No folder and no broker are needed:

_Java-only: a test of the route_

```java
public class OrderRouteTest extends CamelTestSupport {

    public OrderRouteTest() {
        // the test starts Camel itself, after it has changed the route
        testConfiguration().withUseAdviceWith(true);
    }

    @Override
    protected RoutesBuilder createRouteBuilder() {
        return new OrderRoute();
    }

    @Test
    void urgentOrder() throws Exception {
        AdviceWith.adviceWith(context, "orders", a -> {
            a.replaceFromWith("direct:start");
            a.mockEndpointsAndSkip("jms:*");
        });
        context.start();

        getMockEndpoint("mock:jms:queue:urgent").expectedMessageCount(1);
        getMockEndpoint("mock:jms:queue:normal").expectedMessageCount(0);

        template.sendBody("direct:start", "urgent: two pens");

        MockEndpoint.assertIsSatisfied(context);
    }
}
```

-   `"orders"` is the ID of the route. With `null`, it is the first route.
    
-   `a` is an `AdviceWithRouteBuilder`, which has all the methods on this page.
    
-   When there is no such route, or no step that matches, `adviceWith` throws an exception. So a test does not pass because you made a mistake in a name.
    

## Turning It On

Change the route _before_ Camel starts. If not, the route may already have read a file before you replace its input. So tell the test that you start Camel yourself:

 
| The test | Do this |
| --- | --- |
| Extends `CamelTestSupport` or `CamelSpringTestSupport` | `testConfiguration().withUseAdviceWith(true)` in the constructor |
| Has `@CamelSpringBootTest` or `@CamelSpringTest` | Add the annotation `@UseAdviceWith` to the class |
| Has `@CamelMainTest` | Name the changes in the annotation: `@CamelMainTest(advices = @AdviceRouteMapping(route = "orders", advice = MyAdvice.class))`. Camel starts after them, so do not call `start()`. |

In the first two, call `context.start()` after `adviceWith`. See [Testing](testing.md) for the JARs to add.

> **Warning**
> A change stays in the `CamelContext`, and a second one comes on top of it. This matters when several test methods share a context, as they do in Spring tests, and with `@TestInstance(Lifecycle.PER_CLASS)`. Change the routes only once then, or add `@DirtiesContext(classMode = ClassMode.AFTER_EACH_TEST_METHOD)`.

## What You Can Change

 
| Method | What it does |
| --- | --- |
| `replaceFromWith("direct:start")` | Replaces the input of the route |
| `mockEndpointsAndSkip("jms:*")` | Sends to a mock _in place of_ the endpoints that match |
| `mockEndpoints("jms:*")` | Sends to a mock, and to the real endpoint too. Without a pattern, it is for all endpoints. |
| `weaveById("send")` | Selects the steps with this ID |
| `weaveByToUri("jms:*")` | Selects the steps that send to an endpoint that matches |
| `weaveByType(SplitDefinition.class)` | Selects all the steps of this type. The name of the class is the name of the EIP with `Definition`. |
| `weaveByToString(".*foo.*")` | Selects the steps by their text, as in the log |
| `weaveAddFirst()`, `weaveAddLast()` | Adds steps at the start or at the end of the route |

You can also add `onException`, `onCompletion` and interceptors, but not a new route or an error handler.

### Patterns

A pattern is the exact text, a text with `*` at the end, or a regular expression such as `(foo|bar)`.

Use one with `*` for an endpoint. The pattern `jms:queue:urgent` does not match `jms:queue:urgent?concurrentConsumers=5`, and `jms:queue:urgent*` does.

## Mocking Endpoints

The name of the mock is `mock:` and the URI without its options: `jms:queue:urgent?timeToLive=5000` is `mock:jms:queue:urgent`. The log shows each of them when Camel starts. See [Mock](../components/4.22.x/mock-component.md) for what you can expect of it.

Mocks are for the whole `CamelContext`, and not only for the route that you change:

-   Other routes that send to an endpoint that matches also use the mock.
    
-   It works for endpoints that a route only knows while it runs, such as in [Recipient List](../components/4.22.x/eips/recipientList-eip.md) and [To D](../components/4.22.x/eips/toD-eip.md).
    
-   It is never the input of a route. Use `replaceFromWith` for this.
    
-   `.bean(...)` calls the bean, and has no endpoint. Replace this step, as below.
    

> **Warning**
> Do not use `mockEndpointsAndSkip("*")`. It also matches `direct:start`, so the message of the test goes to a mock, and never to the route.

## Changing Steps

First select the steps with a `weaveBy...` method, and then say what to do:

 
| Method | What it does |
| --- | --- |
| `replace()` | Puts the steps that follow in the place of the selected ones |
| `remove()` | Takes them out |
| `before()` | Adds the steps that follow before them |
| `after()` | Adds the steps that follow after them |

Such as in this test:

_Java-only: changing the steps of a route_

```java
AdviceWith.adviceWith(context, "orders", a -> {
    // a mock in place of the bean
    a.weaveByType(BeanDefinition.class).replace().to("mock:archive");

    // take out the step with the ID "slow"
    a.weaveById("slow").remove();

    // change the message before the step with the ID "send"
    a.weaveById("send").before().setHeader("test", a.constant("yes"));

    // see what comes out at the end
    a.weaveAddLast().to("mock:result");
});
```

A step has an ID when you give it one: `.to("jms:queue:orders").id("send")`. This is the safest way to find it, as it does not change when somebody changes the route.

### When Several Steps Match

All the steps that match are changed. To change only some of them, add one of these after `weaveBy...`:

 
| Method | Selects |
| --- | --- |
| `selectFirst()`, `selectLast()` | The first or the last one |
| `selectIndex(1)` | One of them, counted from 0 |
| `selectRange(0, 2)` | From this one to that one |
| `maxDeep(1)` | Only steps that are not inside another EIP. With 2, also one level deeper. |

`weaveByType(FilterDefinition.class).selectIndex(1).replace().to("mock:changed")` replaces the second Filter of a route.

## Letting a Call Fail

What does your route do when the broker is down? Let the call throw an exception, and find out:

_Java-only: the broker is down_

```java
AdviceWith.adviceWith(context, "orders", a -> {
    a.replaceFromWith("direct:start");
    a.interceptSendToEndpoint("jms:*")
        .skipSendToOriginalEndpoint()
        .throwException(new IOException("The broker is down"));
});
```

The test then checks what your [`onException`](exception-clause.md) or [error handler](error-handler.md) did with the message.

## Seeing the Changed Route

Add `camel-xml-io` to the project, with the scope `test`. Then `adviceWith` logs the route as XML, before and after the change. To turn this off for one call, pass `false`:

_Java-only: no logging of the route_

```java
AdviceWith.adviceWith(context, "orders", false, a -> a.mockEndpoints());
```