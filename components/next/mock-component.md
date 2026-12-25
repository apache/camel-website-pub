# Mock

**Since Camel 1.0**

**Only producer is supported**

Testing of distributed and asynchronous processing is notoriously challenging. The [Mock](#) and [DataSet](dataset-component.md) endpoints work with the Camel Testing Framework to simplify your unit and integration testing using [Enterprise Integration Patterns](eips/enterprise-integration-patterns.md) and Camel’s large range of Components together with the powerful Bean Integration.

## URI format

mock:someName\[?options\]

Where `someName` can be any string that uniquely identifies the endpoint.

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The Mock component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **log** (producer) | Whether the endpoints of this component log each received message at INFO level, as one line formatted by exchangeFormatter. The log option of an endpoint overrides it. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **exchangeFormatter** (advanced) | **Autowired** The ExchangeFormatter that formats each received message for the log line of the log option. By default, a DefaultExchangeFormatter that shows the exchange id, the body type and the body (up to 10000 characters). |  | ExchangeFormatter |

## Endpoint Options

The Mock endpoint is configured using URI syntax:

mock:name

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

## Message Body

The message body at each side of the Mock component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
 |
| **Producer output** | `unchanged` | 

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

The Mock component provides a powerful declarative testing mechanism, which is similar to [jMock](http://www.jmock.org) in that it allows declarative expectations to be created on any Mock endpoint before a test begins. Then the test is run, which typically fires messages to one or more endpoints, and finally the expectations can be asserted in a test case to ensure the system worked as expected.

This allows you to test various things like:

-   The correct number of messages is received on each endpoint.
    
-   The correct payloads are received, in the right order.
    
-   Messages arrive at an endpoint in order, using some Expression to create an order testing function.
    
-   Messages arrive match some kind of Predicate such as that specific headers have certain values, or that parts of the messages match some predicate, such as by evaluating an [XPath](languages/xpath-language.md) or [XQuery](languages/xquery-language.md) Expression.
    

> **Note**
> There is also the [DataSet Test](dataset-test-component.md) endpoint, which is a Mock endpoint, but which uses a second endpoint to provide the list of expected message bodies and automatically sets up the Mock endpoint assertions. In other words, it’s a Mock endpoint that automatically sets up its assertions from some sample messages in a File or [database](jpa-component.md), for example.

> **Caution**
> **Mock endpoints keep received Exchanges in memory indefinitely.**
>
> Remember that Mock is designed for testing. When you add Mock endpoints to a route, each Exchange sent to the endpoint will be stored (to allow for later validation) in memory until explicitly reset or the JVM is restarted. If you are sending high volume and/or large messages, this may cause excessive memory use. If your goal is to test deployable routes inline, consider using NotifyBuilder or AdviceWith in your tests instead of adding Mock endpoints to routes directly. There are two new options `retainFirst`, and `retainLast` that can be used to limit the number of messages the Mock endpoints keep in memory.

Calling `reset()` on a mock endpoint, or `MockEndpoint.resetMocks(context)` on all of them (camel-test calls it between the test methods when the CamelContext is per class), removes the received Exchanges and the expectations. The options `expectedCount`, `assertPeriod`, `resultWaitTime`, `resultMinimumWaitTime`, `sleepForEmptyTest`, `retainFirst` and `retainLast` go back to the values in the endpoint URI, or to their defaults when the URI does not set them.

In a route, a mock endpoint is the target of a `to` step. With the `log` option, the mock logs each message it receives:

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - setHeader:
            name: status
            expression:
              constant:
                expression: received
        - to:
            uri: mock:orders
            parameters:
              log: true
```

A test then sets the expectations on `mock:orders` and asserts them, as the examples below show in Java.

## Examples

### Simple Example

Here’s a simple example of Mock endpoint in use. First, the endpoint is resolved on the context. Then we set an expectation, and then, after the test has run, we assert that our expectations have been met:

_Java-only: MockEndpoint assertion API_

```java
MockEndpoint resultEndpoint = context.getEndpoint("mock:foo", MockEndpoint.class);

// set expectations
resultEndpoint.expectedMessageCount(2);

// send some messages

// now let's assert that the mock:foo endpoint received 2 messages
resultEndpoint.assertIsSatisfied();
```

You typically always call the [`assertIsSatisfied()`](https://www.javadoc.io/doc/org.apache.camel/camel-mock/latest/org/apache/camel/component/mock/MockEndpoint.html#assertIsSatisfied--) method to test that the expectations were met after running a test.

Camel will by default wait 10 seconds when the `assertIsSatisfied()` is invoked. This can be configured by setting the `setResultWaitTime(millis)` method.

### Using assertPeriod

When the assertion is satisfied then Camel will stop waiting and continue from the `assertIsSatisfied` method. That means if a new message arrives at the mock endpoint, just a bit later. That arrival will not affect the outcome of the assertion. Suppose you do want to test that no new messages arrives after a period thereafter, then you can do that by setting the `setAssertPeriod` method, for example:

_Java-only: programmatic mock expectations with assert period_

```java
MockEndpoint resultEndpoint = context.getEndpoint("mock:foo", MockEndpoint.class);
resultEndpoint.setAssertPeriod(5000);
resultEndpoint.expectedMessageCount(2);

// send some messages

// now let's assert that the mock:foo endpoint received 2 messages
resultEndpoint.assertIsSatisfied();
```

### Setting expectations

You can see from the Javadoc of [MockEndpoint](https://www.javadoc.io/doc/org.apache.camel/camel-mock/current/org/apache/camel/component/mock/MockEndpoint.md) the various helper methods you can use to set expectations. The main methods are as follows:

 
| Method | Description |
| --- | --- |
| `[expectedMessageCount(int)](https://www.javadoc.io/doc/org.apache.camel/camel-mock/current/org/apache/camel/component/mock/MockEndpoint.html#expectedMessageCount\(int\))` | To define the expected count of messages on the endpoint. |
| `[expectedMinimumMessageCount(int)](https://www.javadoc.io/doc/org.apache.camel/camel-mock/current/org/apache/camel/component/mock/MockEndpoint.html#expectedMinimumMessageCount\(int\))` | To define the minimum number of expected messages on the endpoint. |
| `[expectedBodiesReceived(…​)](https://www.javadoc.io/doc/org.apache.camel/camel-mock/latest/org/apache/camel/component/mock/MockEndpoint.html#expectedBodiesReceived\(java.util.List\))` | To define the expected bodies that should be received (in order). |
| `[expectedHeaderReceived(…​)](https://www.javadoc.io/doc/org.apache.camel/camel-mock/latest/org/apache/camel/component/mock/MockEndpoint.html#expectedHeaderReceived\(java.lang.String,java.lang.Object\))` | To define the expected header that should be received |
| `[expectsAscending(Expression)](https://www.javadoc.io/doc/org.apache.camel/camel-mock/current/org/apache/camel/component/mock/MockEndpoint.html#expectsAscending\(org.apache.camel.Expression\))` | To add an expectation that messages are received in order, using the given Expression to compare messages. |
| `[expectsDescending(Expression)](https://www.javadoc.io/doc/org.apache.camel/camel-mock/current/org/apache/camel/component/mock/MockEndpoint.html#expectsDescending\(org.apache.camel.Expression\))` | To add an expectation that messages are received in order, using the given Expression to compare messages. |
| `[expectsNoDuplicates(Expression)](https://www.javadoc.io/doc/org.apache.camel/camel-mock/current/org/apache/camel/component/mock/MockEndpoint.html#expectsNoDuplicates\(org.apache.camel.Expression\))` | To add an expectation that no duplicate messages are received; using an Expression to calculate a unique identifier for each message. This could be something like the `JMSMessageID` if using JMS, or some unique reference number within the message. |

Here’s another example:

_Java-only: MockEndpoint assertion API_

```java
resultEndpoint.expectedBodiesReceived("firstMessageBody", "secondMessageBody", "thirdMessageBody");
```

### Adding expectations to specific messages

In addition, you can use the [`message(int messageIndex)`](https://javadoc.io/doc/org.apache.camel/camel-mock/latest/org/apache/camel/component/mock/MockEndpoint.md) method to add assertions about a specific message that is received.

For example, to add expectations of the headers or body of the first message (using zero-based indexing like `java.util.List`), you can use the following code:

_Java-only: programmatic mock expectations on specific messages_

```java
resultEndpoint.message(0).header("foo").isEqualTo("bar");
```

> **Note**
> Use `message(index)` or `allMessages()` for predicates such as `isEqualTo` and `contains`. The `expectedBodyReceived()` method takes the expected body as an expression, for example `expectedBodyReceived().constant("foo")`, and fails if a predicate is added to it. It also expects exactly one message, while `message(index)` and `allMessages()` do not set the expected number of messages, so call `expectedMessageCount` as well. The `expectsAscending()`, `expectsDescending()` and `expectsNoDuplicates()` methods take only an expression too, for example `expectsAscending().header("counter")`. They fail if a predicate is added to them.

There are some examples of the Mock endpoint in use in the [`camel-core` processor tests](https://github.com/apache/camel/tree/main/core/camel-core/src/test/java/org/apache/camel/processor).

#### Using built-in language for expectations

When you want to check that a given message body or header is as expected, and the format is XML or JSon, then you can use the Camel languages to perform the validation.

This section covers the built-in support in the mock component for commonly used languages. See next section for how to use all the Camel languages using the language builder style.

You can use regular expressions as expectations, as follows:

_Java-only: mock endpoint regex expectations_

```java
mock.message(1).header("cheese").regex("value[2,3]");
mock.message(2).header("cheese").regex("value[2,3]");
// should not match
mock.message(0).header("cheese").not().regex("value[2,3]");
mock.message(3).header("cheese").not().regex("value[2,3]");
```

Here we use the _built-in_ `regex` function from the mock component, that makes coding this easier. There are a limited set of functions out of the box.

You can also use XPath as follows:

_Java-only: mock endpoint XPath expectations_

```java
String filter = "/person[@name='James']";
...
mock.message(0).header("cheese").xpath(filter).isFalse();
mock.message(1).header("cheese").xpath(filter).isTrue();
mock.message(2).header("cheese").xpath(filter).isFalse();
```

You can also use xpath to check if it matches a given value such as:

_Java-only: mock endpoint XPath value expectations_

```java
String name = "/person/@name";
...
mock.message(0).header("cheese").xpath(name).isEqualTo("Hiram");
mock.message(1).header("cheese").xpath(name).isEqualTo("James");
mock.message(2).header("cheese").xpath(name).isEqualTo("Jack");
```

There are a number of built-in languages you can use, see next section for using all the languages.

#### Using all the language for expectations using language builder

When you want to check that a given message body or header is as expected, and the format is XML or JSon, then you can use the Camel languages to perform the validation.

For example to check whether a header matches a XPath you can do as follows:

_Java-only: mock endpoint language builder expectations_

```java
// setup the xpath once
var xpath = expression().xpath("/person[@name='James']").source("header:cheese").end();

// message 0 should not match, message 1 should match, message 2 should not match
mock.message(0).predicate(not(xpath));
mock.message(1).predicate(xpath);
mock.message(2).predicate(not(xpath));
```

Notice how we can create the expectation using the `expression()` fluent builder, that allows you to use any of the many Camel languages, and to configure every option you may desire.

If you only need to use the expectation once, you can inline this directly in the mock as follows:

_Java-only: inline mock endpoint language builder expectation_

```java
mock.message(1).predicate(expression().xpath("/person[@name='James']").source("header:cheese").end());
```

Notice that the xpath language need to use `source` to refer to the value should be from the header with key cheese. By default, the source is the message body, and therefore is only needed when you refer to headers/variables etc.

To use any of the Camel languages then do as shown previously with the XPath example.

#### Using a custom inlined function

You can also use a custom `java.util.Function` as part of mock expectations. This allows you full power to use Java programming to compute the returned value.

For example, you can write a custom function that takes an int as input and return the double value. And then use this in mock as follows:

_Java-only: custom Function for mock expectations_

```java
mock.message(0).header("num").expression(o -> {
    int num = (int) o;
    return num * 2;
}).isLessThan(10);
```

This example is a bit silly, and in a real use-case you would use custom functions in advanced testing where you need to do some special coding based on business logic and data.

### Stubbing replies

A mock endpoint records the messages it receives, and by default it does not change them. It can also stand in for a real system and return a reply, or fail. Use one of these methods:

 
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

When the endpoint is mocked with `mockEndpointsAndSkip` (see below), the stub replaces the reply of the real endpoint.

### Mocking existing endpoints

Camel now allows you to automatically mock existing endpoints in your Camel routes.

> **Note**
> **How it works** The endpoints are still in action. What happens differently is that a [Mock](#) endpoint is injected and receives the message first and then delegates the message to the target endpoint. You can view this as a kind of intercept and delegate or endpoint listener.

Suppose you have the given route below:

**Route**

```java
    @Override
    protected RouteBuilder createRouteBuilder() throws Exception {
        return new RouteBuilder() {
            @Override
            public void configure() throws Exception {
                from("direct:start").routeId("start")
                        .to("direct:foo").to("log:foo").to("mock:result");

                from("direct:foo").routeId("foo")
                        .transform(constant("Bye World"));
            }
        };
    }
```

You can then use the `adviceWith` feature in Camel to mock all the endpoints in a given route from your unit test, as shown below:

**`adviceWith` mocking all endpoints**

```java
    @Test
    public void testAdvisedMockEndpoints() throws Exception {
        // advice the start route using the inlined AdviceWith lambda style route builder
        // which has extended capabilities than the regular route builder
        AdviceWith.adviceWith(context, "start", a ->
        // mock all endpoints
        a.mockEndpoints());

        getMockEndpoint("mock:direct:start").expectedBodiesReceived("Hello World");
        getMockEndpoint("mock:direct:foo").expectedBodiesReceived("Hello World");
        getMockEndpoint("mock:log:foo").expectedBodiesReceived("Bye World");
        getMockEndpoint("mock:result").expectedBodiesReceived("Bye World");

        template.sendBody("direct:start", "Hello World");

        assertMockEndpointsSatisfied();

        // additional test to ensure correct endpoints in registry
        assertNotNull(context.hasEndpoint("direct:start"));
        assertNotNull(context.hasEndpoint("direct:foo"));
        assertNotNull(context.hasEndpoint("log:foo"));
        assertNotNull(context.hasEndpoint("mock:result"));
        // all the endpoints was mocked
        assertNotNull(context.hasEndpoint("mock:direct:start"));
        assertNotNull(context.hasEndpoint("mock:direct:foo"));
        assertNotNull(context.hasEndpoint("mock:log:foo"));
    }
```

Notice that the mock endpoint is given the URI `mock:<endpoint>`, for example `mock:direct:foo`. Camel logs at `INFO` level the endpoints being mocked:

INFO  Adviced endpoint \[direct://foo\] with mock endpoint \[mock:direct:foo\]

> **Note**
> **Mocked endpoints are without parameters**  
> Endpoints which are mocked will have their parameters stripped off. For example, the endpoint `log:foo?showAll=true` will be mocked to the following endpoint `mock:log:foo`. Notice the parameters have been removed.

It’s also possible to only mock certain endpoints using a pattern. For example to mock all `log` endpoints you do as shown:

**`adviceWith` mocking only log endpoints using a pattern**

```java
    @Test
    public void testAdvisedMockEndpointsWithPattern() throws Exception {
        // advice the start route using the inlined AdviceWith lambda style route builder
        // which has extended capabilities than the regular route builder
        AdviceWith.adviceWith(context, "start", a ->
        // mock only log endpoints
        a.mockEndpoints("log*"));

        // now we can refer to log:foo as a mock and set our expectations
        getMockEndpoint("mock:log:foo").expectedBodiesReceived("Bye World");

        getMockEndpoint("mock:result").expectedBodiesReceived("Bye World");

        template.sendBody("direct:start", "Hello World");

        assertMockEndpointsSatisfied();

        // additional test to ensure correct endpoints in registry
        assertNotNull(context.hasEndpoint("direct:start"));
        assertNotNull(context.hasEndpoint("direct:foo"));
        assertNotNull(context.hasEndpoint("log:foo"));
        assertNotNull(context.hasEndpoint("mock:result"));
        // only the log:foo endpoint was mocked
        assertNotNull(context.hasEndpoint("mock:log:foo"));
        assertNull(context.hasEndpoint("mock:direct:start"));
        assertNull(context.hasEndpoint("mock:direct:foo"));
    }
```

The pattern supported can be a wildcard or a regular expression. See more details about this at Intercept as it is the same matching function used by Camel.

The auto mocking, with `adviceWith` or with the test kit (below), applies to the whole `CamelContext`, not only to the route you advice:

-   It applies to the endpoints of all routes.
    
-   It applies to messages sent with a `ProducerTemplate`, such as `template.sendBody("direct:start", …​)` in the test. With `mockEndpoints()`, this message is also received by `mock:direct:start`.
    
-   It applies to the endpoints that the routes create while they run, such as the endpoints of a `recipientList`, `routingSlip` or `toD`, when their URI matches the pattern. For example, with `mockEndpointsAndSkip("jms:*")`, a recipient list that computes `jms:queue:orders` sends to `mock:jms:queue:orders`. A `toD` to a component such as `jms` or `kafka` may use one endpoint for all the URIs it computes, see [toD](eips/toD-eip.md).
    
-   It never mocks the input of a route (`from`), so the route still consumes from the real endpoint. To replace the input endpoint, use `replaceFromWith` (see [AdviceWith](../../manual/advice-with.md)).
    

> **Note**
> Mind that mocking endpoints causes the messages to be copied when they arrive at the mock. That means Camel will use more memory. This may not be suitable when you send in a lot of messages.

### Mocking existing endpoints using the `camel-test` component

Instead of using the `adviceWith` to instruct Camel to mock endpoints, you can easily enable this behavior when using the `camel-test` Test Kit.

The same route can be tested as follows. Notice that we return `"*"` from the `isMockEndpoints` method, which tells Camel to mock all endpoints.

If you only want to mock all `log` endpoints you can return `"log*"` instead.

**`isMockEndpoints` using camel-test kit**

```java
public class IsMockEndpointsJUnit6Test extends CamelTestSupport {

    @Override
    public String isMockEndpoints() {
        // override this method and return the pattern for which endpoints to
        // mock.
        // use * to indicate all
        return "*";
    }

    @Test
    public void testMockAllEndpoints() throws Exception {
        // notice we have automatic mocked all endpoints and the name of the
        // endpoints is "mock:uri"
        getMockEndpoint("mock:direct:start").expectedBodiesReceived("Hello World");
        getMockEndpoint("mock:direct:foo").expectedBodiesReceived("Hello World");
        getMockEndpoint("mock:log:foo").expectedBodiesReceived("Bye World");
        getMockEndpoint("mock:result").expectedBodiesReceived("Bye World");

        template.sendBody("direct:start", "Hello World");

        MockEndpoint.assertIsSatisfied(context);

        // additional test to ensure correct endpoints in registry
        assertNotNull(context.hasEndpoint("direct:start"));
        assertNotNull(context.hasEndpoint("direct:foo"));
        assertNotNull(context.hasEndpoint("log:foo"));
        assertNotNull(context.hasEndpoint("mock:result"));
        // all the endpoints was mocked
        assertNotNull(context.hasEndpoint("mock:direct:start"));
        assertNotNull(context.hasEndpoint("mock:direct:foo"));
        assertNotNull(context.hasEndpoint("mock:log:foo"));
    }

    @Override
    protected RouteBuilder createRouteBuilder() {
        return new RouteBuilder() {
            @Override
            public void configure() {
                from("direct:start").to("direct:foo").to("log:foo").to("mock:result");

                from("direct:foo").transform(constant("Bye World"));
            }
        };
    }
}
```

### Mocking existing endpoints with XML DSL

If you do not use the `camel-test` component for unit testing (as shown above) you can use a different approach when using XML files for routes.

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

Then we create a new XML file as follows, where we include the `camel-route.xml` file and define a spring bean with the class `org.apache.camel.component.mock.InterceptSendToMockEndpointStrategy` which tells Camel to mock all endpoints:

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
<bean id="mockAllEndpoints" class="org.apache.camel.component.mock.InterceptSendToMockEndpointStrategy">
    <constructor-arg index="0" value="log*"/>
</bean>
```

### Mocking endpoints and skip sending to original endpoint

Sometimes you want to easily mock and skip sending to certain endpoints. So the message is detoured and send to the mock endpoint only. You can now use the `mockEndpointsAndSkip` method using AdviceWith. The example below will skip sending to the two endpoints `"direct:foo"`, and `"direct:bar"`.

**adviceWith mock and skip sending to endpoints**

```java
    @Test
    public void testAdvisedMockEndpointsWithSkip() throws Exception {
        // advice the first route using the inlined AdviceWith route builder
        // which has extended capabilities than the regular route builder
        AdviceWith.adviceWith(context.getRouteDefinitions().get(0), context, new AdviceWithRouteBuilder() {
            @Override
            public void configure() throws Exception {
                // mock sending to direct:foo and direct:bar and skip send to it
                mockEndpointsAndSkip("direct:foo", "direct:bar");
            }
        });

        getMockEndpoint("mock:result").expectedBodiesReceived("Hello World");
        getMockEndpoint("mock:direct:foo").expectedMessageCount(1);
        getMockEndpoint("mock:direct:bar").expectedMessageCount(1);

        template.sendBody("direct:start", "Hello World");

        assertMockEndpointsSatisfied();

        // the message was not send to the direct:foo route and thus not sent to
        // the seda endpoint
        SedaEndpoint seda = context.getEndpoint("seda:foo", SedaEndpoint.class);
        assertEquals(0, seda.getCurrentQueueSize());
    }
```

The same example using the Test Kit

**isMockEndpointsAndSkip using camel-test kit**

```java
public class IsMockEndpointsAndSkipJUnit6Test extends CamelTestSupport {

    @Override
    public String isMockEndpointsAndSkip() {
        // override this method and return the pattern for which endpoints to
        // mock,
        // and skip sending to the original endpoint.
        return "direct:foo";
    }

    @Test
    public void testMockEndpointAndSkip() throws Exception {
        // notice we have automatic mocked the direct:foo endpoints and the name
        // of the endpoints is "mock:uri"
        getMockEndpoint("mock:result").expectedBodiesReceived("Hello World");
        getMockEndpoint("mock:direct:foo").expectedMessageCount(1);

        template.sendBody("direct:start", "Hello World");

        MockEndpoint.assertIsSatisfied(context);

        // the message was not send to the direct:foo route and thus not sent to
        // the seda endpoint
        SedaEndpoint seda = context.getEndpoint("seda:foo", SedaEndpoint.class);
        assertEquals(0, seda.getCurrentQueueSize());
    }

    @Override
    protected RouteBuilder createRouteBuilder() {
        return new RouteBuilder() {
            @Override
            public void configure() {
                from("direct:start").to("direct:foo").to("mock:result");

                from("direct:foo").transform(constant("Bye World")).to("seda:foo");
            }
        };
    }
}
```

> **Warning**
> Use a pattern that matches only the endpoints to skip. The pattern `*` also matches `direct:start`, which the test uses to send messages to the route. The `ProducerTemplate` then sends the message only to `mock:direct:start`, and the route never receives it.

### Limiting the number of messages to keep

The [Mock](#) endpoints will by default keep a copy of every Exchange that it received. So if you test with a lot of messages, then it will consume memory.  
We have introduced two options `retainFirst` and `retainLast` that can be used to specify to only keep Nth of the first and/or last Exchanges.

For example, in the code below, we only want to retain a copy of the first five and last five Exchanges the mock receives.

_Java-only: programmatic mock expectations with retain limits_

```java
  MockEndpoint mock = getMockEndpoint("mock:data");
  mock.setRetainFirst(5);
  mock.setRetainLast(5);
  mock.expectedMessageCount(2000);

  mock.assertIsSatisfied();
```

The limits and the expected count can also be options of the endpoint in the route. The test then only asserts the mock:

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
```

Using this has some limitations. The `getExchanges()` and `getReceivedExchanges()` methods on the `MockEndpoint` will return only the retained copies of the Exchanges. So in the example above, the list will contain 10 Exchanges; the first five, and the last five.  
The `retainFirst` and `retainLast` options also have limitations on which expectation methods you can use. For example, the `expectedXXX` methods that work on message bodies, headers, etc. will only operate on the retained messages. In the example above, they can test only the expectations on the 10 retained messages.

### Testing with arrival times

The [Mock](#) endpoint stores the arrival time of the message as a property on the Exchange.

_Java-only: Exchange property access API_

```java
Date time = exchange.getProperty(Exchange.RECEIVED_TIMESTAMP, Date.class);
```

You can use this information to know when the message arrived at the mock. But it also provides foundation to know the time interval between the previous and next message arrived at the mock. You can use this to set expectations using the `arrives` DSL on the [Mock](#) endpoint.

For example, to say that the first message should arrive between 0 and 2 seconds before the next you can do:

_Java-only: mock endpoint arrival time expectations_

```java
mock.message(0).arrives().noLaterThan(2).seconds().beforeNext();
```

You can also define this as that second message (0 index based) should arrive no later than 0 and 2 seconds after the previous:

_Java-only: mock endpoint arrival time expectations_

```java
mock.message(1).arrives().noLaterThan(2).seconds().afterPrevious();
```

You can also use between to set a lower bound. For example, suppose that it should be between 1 and 4 seconds:

_Java-only: mock endpoint arrival time range expectations_

```java
mock.message(1).arrives().between(1, 4).seconds().afterPrevious();
```

You can also set the expectation on all messages, for example, to say that the gap between them should be at most 1 second:

_Java-only: mock endpoint arrival time expectations for all messages_

```java
mock.allMessages().arrives().noLaterThan(1).seconds().beforeNext();
```

> **Tip**
> **Time units**
>
> In the example above we use `seconds` as the time unit, but Camel offers `milliseconds`, and `minutes` as well.