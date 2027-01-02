# Mock

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Test a route without the other systems. A mock takes the place of an endpoint: it records the messages that it gets, and checks them against what you expect.

> **Tip**
> New to testing with Camel? Start with the [Testing](../../manual/testing.md) guide. It shows a complete test of a route that uses JMS.

-   **Category**: Core, Testing
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 1.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/mock.md), [Quarkus](../../camel-quarkus/next/reference/extensions/mock.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-mock</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-mock-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-mock</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-mock` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (14) | [Component Options](#_generated_component) (4) | [Message Body](#_generated_body)

## Example

_Java-only: a complete test with a mock_

```java
import org.apache.camel.RoutesBuilder;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.component.mock.MockEndpoint;
import org.apache.camel.test.junit6.CamelTestSupport;
import org.junit.jupiter.api.Test;

class OrderTest extends CamelTestSupport {

    @Override
    protected RoutesBuilder createRouteBuilder() {
        return new RouteBuilder() {
            @Override
            public void configure() {
                from("direct:order")
                    .setHeader("priority", constant("high"))
                    .setBody(simple("Order: ${body}"))
                    .to("mock:orders");
            }
        };
    }

    @Test
    void orderIsSent() throws Exception {
        // 1. what you expect
        MockEndpoint orders = getMockEndpoint("mock:orders");
        orders.expectedBodiesReceived("Order: 2 pens");
        orders.expectedHeaderReceived("priority", "high");

        // 2. send a message
        template.sendBody("direct:order", "2 pens");

        // 3. check
        orders.assertIsSatisfied();
    }
}
```

Say what you expect **before** you send the message. `assertIsSatisfied` waits up to 10 seconds for the messages, so a test needs no `Thread.sleep`. `MockEndpoint.assertIsSatisfied(context)` checks all mocks of the test.

When something is different, the test fails and says what:

```text
mock://orders Body of message: 0. Expected: <Order: 2 pens> but was: <Order: 3 pens>
```

> **Warning**
> A mock keeps all messages in memory, so use it only in tests. See [Many Messages](#_limiting_the_number_of_messages_to_keep).

## What You Can Check

 
| You want to check | Use |
| --- | --- |
| The number of messages | `expectedMessageCount(2)` |
| At least this number | `expectedMinimumMessageCount(2)` |
| No message came | `expectedMessageCount(0)`, see also [Time](#_using_assertperiod) |
| The bodies, in this order | `expectedBodiesReceived("a", "b")` |
| The bodies, in any order | `expectedBodiesReceivedInAnyOrder("a", "b")` |
| A header, a variable or an exchange property | `expectedHeaderReceived("priority", "high")`, `expectedVariableReceived(...)`, `expectedPropertyReceived(...)` |
| The messages are sorted | `expectsAscending(header("number"))`, `expectsDescending(...)` |
| No message came twice | `expectsNoDuplicates(header("id"))` |
| A file was written | `expectedFileExists("target/out/order.txt", "Order: 2 pens")` |
| The first message | `message(0).header("priority").isEqualTo("high")`. The first one has the number 0 |
| All messages | `allMessages().body().contains("pens")` |

`message` and `allMessages` do not check how many messages there are. So use `expectedMessageCount` too: without a message, `allMessages` finds nothing wrong.

All methods are in the [Javadoc of MockEndpoint](https://www.javadoc.io/doc/org.apache.camel/camel-mock/latest/org/apache/camel/component/mock/MockEndpoint.html).

### Look Into a Message

After `message(0)` or `allMessages()`, choose the body, a header, a variable or an exchange property, and then the check:

_Java-only: checks for one message_

```java
mock.message(0).body().startsWith("Order");
mock.message(0).header("number").regex("[0-9]+");
mock.message(0).header("number").not().regex("[a-z]+");
mock.message(0).body().xpath("/order/@item").isEqualTo("Mug");
```

The check with `xpath` needs the dependency `camel-xpath`.

With `predicate`, you can use any Camel language, here [JSONPath](languages/jsonpath-language.md) for the body and XPath for a header, with the dependencies `camel-jsonpath` and `camel-xpath`:

_Java-only: checks with a Camel language_

```java
mock.message(0).predicate(expression().jsonpath("$[?(@.item == 'Mug')]").end());
mock.message(0).predicate(expression().xpath("/person[@name='James']").source("header:customer").end());
```

Or compute the value with Java:

_Java-only: a check with a function_

```java
mock.message(0).header("price").expression(price -> (int) price * 2).isLessThan(100);
```

You can also read the messages after the check, such as with the assertions of JUnit: `mock.getReceivedExchanges().get(0).getMessage().getBody(String.class)`.

> **Note**
> `expectedBodyReceived()`, and `expectsAscending()` without an argument, need an expression for the value, such as `expectedBodyReceived().constant("foo")`. They fail with a check such as `isEqualTo`. For a check, use `message(0)`.

## Mock the Real Endpoints of a Route

A route for production has no `mock:` in it. The test can put mocks in front of its endpoints, or in place of them:

_Java-only: a mock in place of every Kafka endpoint_

```java
@Override
public void configureContext(CamelContextConfiguration configuration) {
    super.configureContext(configuration);
    configuration.withMockEndpointsAndSkip("kafka:*");
}
```

 
| Method | What it does |
| --- | --- |
| `withMockEndpointsAndSkip("kafka:*")` | The message goes only to the mock. The real endpoint gets nothing |
| `withMockEndpoints("kafka:*")` | The message goes to the mock, and then to the real endpoint |

The name of the mock is `mock:` and the address without its options. So for `to("kafka:orders?brokers=...")`, use `getMockEndpoint("mock:kafka:orders")`.

The pattern is an address, one with a `*` at the end, or a regular expression.

> **Warning**
> Do not skip all endpoints with `*`. It also matches the `direct:order` to which your test sends its message, so the route would never get it.

Other ways to do the same:

 
| Where | How |
| --- | --- |
| In one test method | [AdviceWith](../../manual/advice-with.md), with `mockEndpoints("kafka:*")` or `mockEndpointsAndSkip("kafka:*")` |
| Spring and Spring Boot | The annotations `@MockEndpoints` and `@MockEndpointsAndSkip` of [Test Spring JUnit6](../4.22.x/others/test-spring-junit6.md) |
| Camel CLI | `camel run --stub=kafka`, which uses [Stub](stub-component.md) |

Good to know:

-   The mocks are for all routes of the `CamelContext`, and for the messages that the test sends with its `ProducerTemplate`.
    
-   They are also for the endpoints that the routes create while they run, such as the endpoints of a `recipientList`, `routingSlip` or `toD`, when their URI matches the pattern. For example, with `mockEndpointsAndSkip("jms:*")`, a recipient list that computes `jms:queue:orders` sends to `mock:jms:queue:orders`. A `toD` to a component such as `jms` or `kafka` may use one endpoint for all the URIs it computes, see [toD](eips/toD-eip.md).
    
-   The input of a route (`from`) is never mocked, so the route still reads from the real endpoint. To replace the input endpoint, use `replaceFromWith` (see [AdviceWith](../../manual/advice-with.md)).
    

### With Spring XML Files

When your routes are in Spring XML files, a bean can do the same.

The solution is to create a new XML file used by the unit test and then include the intended XML file which has the route you want to test.

Suppose we have the route in the `camel-route.xml` file:

**camel-route.xml**

```xml
    <!-- this camel route is in the camel-route.xml file -->
    <camelContext xmlns="http://camel.apache.org/schema/spring">
    <jmxAgent id="jmx" disabled="true"/>

        <route>
            <from uri="direct:start"/>
            <to uri="direct:foo"/>
            <to uri="log:foo"/>
            <to uri="mock:result"/>
        </route>

        <route>
            <from uri="direct:foo"/>
            <transform>
                <constant>Bye World</constant>
            </transform>
        </route>

    </camelContext>
```

Then we create a new XML file as follows, where we include the `camel-route.xml` file and define a bean with the class `org.apache.camel.component.mock.InterceptSendToMockEndpointStrategy` which tells Camel to mock all endpoints:

**test-camel-route.xml**

```xml
    <!-- the Camel route is defined in another XML file -->
    <import resource="camel-route.xml"/>

    <!-- bean which enables mocking all endpoints -->
    <bean id="mockAllEndpoints" class="org.apache.camel.component.mock.InterceptSendToMockEndpointStrategy"/>
```

Then in your unit test you load the new XML file (`test-camel-route.xml`) instead of `camel-route.xml`.

To only mock all [Log](log-component.md) endpoints, you can define the pattern in the constructor for the bean:

```xml
<bean name="mockAllEndpoints" type="org.apache.camel.component.mock.InterceptSendToMockEndpointStrategy">
  <constructors>
    <constructor index="0" value="log*"/>
  </constructors>
</bean>
```

## Answer Like the Real System, or Fail

By default, a mock does not change the message. It can also give an answer, or fail, to test the error handling of your route:

 
| Method | Description |
| --- | --- |
| `whenAnyExchangeReceived(Processor)` | Calls the processor for every message received. |
| `whenExchangeReceived(int, Processor)` | Calls the processor only for the message with the given index. The index starts at 1 for the first message. It takes precedence over the processor of the other methods. |
| `returnReplyBody(Expression)` | Sets the message body to the result of the expression. |
| `returnReplyHeader(String, Expression)` | Sets the header to the result of the expression. |

The processor works on the exchange of the route, so the reply is what the next step of the route, or the caller, gets. The mock records a copy of the message before the processor runs, so the expectations check the message as it arrived. An exception thrown by the processor is set on the exchange, which lets you test the error handling of the route.

`whenAnyExchangeReceived`, `returnReplyBody` and `returnReplyHeader` all set the same processor, so the last call wins. To set both the body and a header, use a single `whenAnyExchangeReceived` processor. Calling `reset()` on the mock endpoint removes the processors.

The example below tests the route `from("direct:start").to("mock:inventory")`. The first call to the stub fails, and the next calls get a reply:

_Java-only: stubbing replies on a mock endpoint_

```java
@Test
public void testStubReplies() throws Exception {
    MockEndpoint inventory = getMockEndpoint("mock:inventory");
    inventory.expectedMessageCount(2);
    inventory.whenExchangeReceived(1, exchange -> {
        throw new IOException("Inventory system is down");
    });
    inventory.whenAnyExchangeReceived(exchange -> {
        exchange.getMessage().setBody("In stock");
        exchange.getMessage().setHeader("quantity", 5);
    });

    assertThrows(CamelExecutionException.class,
            () -> template.requestBody("direct:start", "Camel", String.class));
    String reply = template.requestBody("direct:start", "Camel", String.class);
    assertEquals("In stock", reply);

    MockEndpoint.assertIsSatisfied(context);
}
```

To return a fixed or computed body, use `returnReplyBody` with an expression from `org.apache.camel.builder.Builder`:

_Java-only: returning a reply body_

```java
getMockEndpoint("mock:inventory").returnReplyBody(simple("${body} is in stock"));
```

This also works for the mocks that take the place of real endpoints.

## Time

 
| You want to | Use |
| --- | --- |
| Wait longer than 10 seconds for a slow route | `mock.setResultWaitTime(30000)` |
| Be sure that no more messages come | `mock.setAssertPeriod(1000)`, which checks again after one second. Without it, `expectedMessageCount(2)` is satisfied as soon as there are two |
| Check the time between messages | `mock.message(1).arrives().between(1, 4).seconds().afterPrevious()` |
| Check this for all messages | `mock.allMessages().arrives().noLaterThan(1).seconds().beforeNext()` |

The units are `millis`, `seconds` and `minutes`. The time when a message came is also in the exchange property `Exchange.RECEIVED_TIMESTAMP`.

## Many Messages

For a test with many or large messages, keep only some of them in memory:

_Java-only: keep the first 5 and the last 5 of 2000 messages_

```java
MockEndpoint mock = getMockEndpoint("mock:data");
mock.setRetainFirst(5);
mock.setRetainLast(5);
mock.expectedMessageCount(2000);
```

All messages are counted, but `getReceivedExchanges()` and the checks for bodies and headers see only the 10 that were kept.

These can also be options in the route, and `log=true` writes each message to the log:

```yaml
- route:
    from:
      uri: direct:data
      steps:
        - to:
            uri: mock:data
            parameters:
              retainFirst: 5
              retainLast: 5
              expectedCount: 2000
              log: true
```

### Use the Same Mock Again

`mock.reset()` removes the messages and what you expect, and `MockEndpoint.resetMocks(context)` does it for all mocks. The options go back to the values of the address. In `CamelTestSupport`, each test method has a new `CamelContext`, so you need this only when you set up one for the class.

## See Also

-   [Testing](../../manual/testing.md) and [Test JUnit6](../4.22.x/others/test-junit6.md)
    
-   [Tests in YAML](../../manual/camel-jbang-test.md) with the Camel CLI, without Java code
    
-   [Stub](stub-component.md), which keeps the messages in a queue, and has no checks
    
-   [DataSet](dataset-component.md) sends many messages for a load test, and [DataSet Test](dataset-test-component.md) takes the expected messages from another endpoint, such as a file
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Mock endpoint is configured using URI syntax:

```
mock:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (producer) | **Required** The name of the mock endpoint. Each name is a separate endpoint with its own expectations and received messages. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **assertPeriod** (producer) | The time in milliseconds that assertIsSatisfied() waits after the expectations are met, before it checks them all again. The first check passes as soon as the expected number of messages arrived, so a period is needed to detect messages that arrive afterwards, for example to assert that exactly 5 messages arrive, or with expectedCount 0 that none arrive. 0 checks only once. |  | long |
| **expectedCount** (producer) | The number of messages that this endpoint must receive. assertIsSatisfied() waits up to resultWaitTime for them, and then checks that exactly this number arrived; a message that arrives after the check is not seen, unless assertPeriod is set. With 0, the check runs at once, so set sleepForEmptyTest or assertPeriod to give messages time to arrive. -1 sets no expectation on the number of messages. Expectations that set the messages, such as expectedBodiesReceived(), replace this value, and a dataset endpoint replaces it with the size of its DataSet. | \-1 | int |
| **copyOnExchange** (producer (advanced)) | Whether to keep a copy of each received Exchange, instead of the Exchange itself. The copy has its own message, headers and exchange properties (the body object is shared), so changes that the route makes after this endpoint do not affect the received Exchanges and the expectations. Set to false to save memory. A dataset endpoint turns it off unless set. | true | boolean |
| **failFast** (producer (advanced)) | Whether to check the expectations on each message as it arrives (the expectations that check each message, such as on bodies and headers), so that assertIsSatisfied() fails at the first failed expectation without waiting for the remaining messages. When false, assertIsSatisfied() waits for all the expected messages (up to resultWaitTime) and then checks the expectations. | true | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **log** (producer (advanced)) | Whether to log each received message at INFO level, as one line formatted by the exchangeFormatter of the component. | false | boolean |
| **reportGroup** (producer (advanced)) | The size of the groups for throughput logging: after each group of this many received messages, the endpoint logs at INFO level, with the logger org.apache.camel.component.mock:name, the number of messages received so far and the message rate. Must be a positive number. The components that extend mock apply it too, with their own logger name (dataset and dataset-test log with the endpoint URI); on a dataset endpoint it replaces the throughput logging by the reportCount of the DataSet. |  | int |
| **resultMinimumWaitTime** (producer (advanced)) | The minimum time in milliseconds that assertIsSatisfied() must wait for the expected number of messages: the assertion fails when they arrive sooner. It is checked only when the messages had not all arrived yet when assertIsSatisfied() was called. 0 turns it off. |  | long |
| **resultWaitTime** (producer (advanced)) | The maximum time in milliseconds that assertIsSatisfied() waits for the expected number of messages to arrive, before it checks the expectations. 0 waits 10 seconds. MockEndpoint.assertIsSatisfied(context, timeout, unit) sets this option on each mock endpoint. |  | long |
| **retainFirst** (producer (advanced)) | The number of the first received Exchanges that this endpoint keeps, to save memory in tests with many messages. The endpoint still counts every message, so expectedCount works, but the expectations on the content of the messages (such as bodies and headers) look up the kept Exchanges by position, so they can only check the kept ones. Together with retainLast, the endpoint keeps the first and the last Exchanges; alone, it keeps none after the first ones. 0 keeps none. -1 sets no limit, and the endpoint keeps every Exchange when retainLast is -1 as well. A dataset endpoint keeps no Exchanges, so it ignores this option. | \-1 | int |
| **retainLast** (producer (advanced)) | The number of the last received Exchanges that this endpoint keeps, to save memory in tests with many messages. The endpoint still counts every message, so expectedCount works, but the expectations on the content of the messages (such as bodies and headers) look up the kept Exchanges by position, so they can only check the kept ones. Together with retainFirst, the endpoint keeps the first and the last Exchanges; alone, it keeps only the last ones. 0 keeps none. -1 sets no limit, and the endpoint keeps every Exchange when retainFirst is -1 as well. A dataset endpoint keeps no Exchanges, so it ignores this option. | \-1 | int |
| **sleepForEmptyTest** (producer (advanced)) | The time in milliseconds that assertIsSatisfied() waits, when expectedCount is 0, before it checks that no message arrived. 0 checks at once. |  | long |
| **browseLimit** (advanced) | **Deprecated** Has no effect on this endpoint: it does not limit the Exchanges that it keeps by this option (use retainFirst and retainLast). The value is only reported as the browse limit, for example in JMX. Deprecation note: Has no effect on this endpoint. Use retainFirst and retainLast to limit the Exchanges that it keeps. | 100 | int |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.mock.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **log** (producer) | Whether the endpoints of this component log each received message at INFO level, as one line formatted by exchangeFormatter. The log option of an endpoint overrides it. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **exchangeFormatter** (advanced) | **Autowired** The ExchangeFormatter that formats each received message for the log line of the log option. By default, a DefaultExchangeFormatter that shows the exchange id, the body type and the body (up to 10000 characters). |  | ExchangeFormatter |

## Message Body

The message body at each side of the Mock component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
 |
| **Producer output** | `unchanged` | 

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).