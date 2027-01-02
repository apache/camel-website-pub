# Testing

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

You test a route like other Java code, with JUnit. Camel starts in the test, and mock endpoints take the place of the other systems.

![Four ways to test a Camel application, from fast and isolated to realistic and slower: route unit tests with camel-test-junit6, application tests with camel-test-main-junit6 or camel-test-spring-junit6, integration tests with the test-infra services, and end-to-end tests with camel test and Citrus. Resilience testing with camel-chaos, camel-sanitizer and camel-test-dst applies at any level](_images/testing-approaches.svg)

## Your First Test

This route sends urgent orders to one queue, and all others to another:

_Java-only: the route to test_

```java
import org.apache.camel.builder.RouteBuilder;

public class OrderRoute extends RouteBuilder {

    @Override
    public void configure() {
        from("direct:orders").routeId("orders")
            .filter(body().startsWith("urgent"))
                .to("jms:queue:urgent")
                .stop()
            .end()
            .to("jms:queue:normal");
    }
}
```

The test replaces JMS with mocks, so it needs no broker:

_Java-only: a complete test_

```java
import org.apache.camel.RoutesBuilder;
import org.apache.camel.component.mock.MockEndpoint;
import org.apache.camel.test.junit6.CamelContextConfiguration;
import org.apache.camel.test.junit6.CamelTestSupport;
import org.junit.jupiter.api.Test;

public class OrderRouteTest extends CamelTestSupport {

    @Override
    protected RoutesBuilder createRouteBuilder() {
        return new OrderRoute();
    }

    @Override
    public void configureContext(CamelContextConfiguration configuration) {
        super.configureContext(configuration);
        configuration.withStubEndpoints("jms:*").withMockEndpoints("jms:*");
    }

    @Test
    void urgentOrder() throws Exception {
        getMockEndpoint("mock:jms:queue:urgent").expectedBodiesReceived("urgent: 2 pens");
        getMockEndpoint("mock:jms:queue:normal").expectedMessageCount(0);

        template.sendBody("direct:orders", "urgent: 2 pens");

        MockEndpoint.assertIsSatisfied(context);
    }
}
```

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-test-junit6</artifactId>
    <scope>test</scope>
</dependency>
```

When your route starts with a real endpoint, such as a queue or a folder, replace its start with [AdviceWith](advice-with.md).

## Which approach to use

  
| You want to test | How | Where to read |
| --- | --- | --- |
| A route on its own, without external systems | A unit test with `CamelTestSupport`; replace the external endpoints with mock or stub endpoints | [Test JUnit6](../components/4.22.x/others/test-junit6.md), [Testing endpoints](#_testing_endpoints), [Stubbing out external systems](#_stubbing_out_external_systems) |
| A route as it goes to production, without editing it | Change the route in the test with AdviceWith, or wait for the exchanges with NotifyBuilder | [AdviceWith](advice-with.md), [NotifyBuilder](notify-builder.md) |
| The application with its real configuration | A test that starts Camel Main or Spring Boot as in production | [Test Main JUnit6](../components/4.22.x/others/test-main-junit6.md), [Test Spring JUnit6](../components/4.22.x/others/test-spring-junit6.md) |
| The routes against real systems (brokers, databases, cloud services) | An integration test with the services of Camel Test Infra, in containers | [Test Infra](test-infra.md), [Integration Test](integration-test.md) |
| The running integration as a black box | An end-to-end test with Citrus, also from the Camel CLI (`camel test`) | [Integration Test](integration-test.md), [Camel CLI Testing Plugin](camel-jbang-test.md) |
| How the routes cope with failures, and timing bugs | Fault injection, contract checks and seeded virtual time | [Resilience and Chaos Testing](chaos-testing.md) |

## Testing modules

 
| Module | Description |
| --- | --- |
| `[camel-test-junit6](../components/4.22.x/others/test-junit6.md)` | **JUnit 6**: tests Camel in standalone mode (without Spring). |
| `[camel-test-main-junit6](../components/4.22.x/others/test-main-junit6.md)` | **JUnit 6**: tests Camel in Camel Main mode. |
| `[camel-test-spring-junit6](../components/4.22.x/others/test-spring-junit6.md)` | **JUnit 6**: tests Camel with Spring or Spring Boot. |
| `[camel-test-junit5](../components/4.22.x/others/test-junit5.md)` | **JUnit 5**: tests Camel in standalone mode (without Spring). |
| `[camel-test-main-junit5](../components/4.22.x/others/test-main-junit5.md)` | **JUnit 5**: tests Camel in Camel Main mode. |
| `[camel-test-spring-junit5](../components/4.22.x/others/test-spring-junit5.md)` | **JUnit 5**: tests Camel with Spring or Spring Boot. |
| `[camel-test-infra-*](test-infra.md)` | **Test infrastructure**: modules that start the external systems a test needs (Kafka, databases, brokers, cloud services), mostly in containers with Testcontainers, as JUnit Jupiter extensions. The same services run from the Camel CLI with `camel infra run`. |
| `[camel-test-citrus](../components/next/citrus-component.md)` | **Citrus component**: validates the messages a route sends with the message validation of Citrus (JSON, XML, YAML, plain text), and replies with simulated responses, in route tests. |
| `[camel-test-dst](../components/next/others/test-dst.md)` | **Deterministic simulation testing**: runs the real code of a consumer under a seeded, virtual-time scheduler against a fake of the external system, to find timing bugs. A failing seed replays exactly. |
| `[camel-jbang-plugin-test](camel-jbang-test.md)` | **Camel CLI testing plugin**: writes and runs Citrus tests for an integration with `camel test`, without a project setup, from the first prototype on. |
> **Tip**
> The JUnit 6 and JUnit 5 modules work the same way. The JUnit 5 modules are still available, and the Camel components use the JUnit 6 modules for their own tests. To move a test from JUnit 5 to JUnit 6, change the dependency and the `org.apache.camel.test.junit5` imports to `org.apache.camel.test.junit6`, see [Test JUnit6](../components/4.22.x/others/test-junit6.md).

> **Note**
> For Camel Quarkus, see the testing chapter of the Camel Quarkus documentation.

In all approaches, the test classes look much the same, as they all use the [Camel binding and injection annotations](bean-integration.md).

## Testing endpoints

Camel has a few [endpoints](endpoint.md) made for testing:

 
| Name | Description |
| --- | --- |
| [Mock](../components/4.22.x/mock-component.md) | Records the messages it receives, and checks them against expectations that you set in the test. |
| [DataSet](../components/4.22.x/dataset-component.md) | For load and soak testing: creates large numbers of messages to send to components, and checks that they are consumed correctly. |
| [DataSet Test](../components/4.22.x/dataset-test-component.md) | Loads a set of expected messages from another endpoint, and compares them with the messages that arrive at this endpoint. |

The main one is the [Mock](../components/4.22.x/mock-component.md) endpoint: you set expectations on it, run the test, and assert at the end that the expectations are met.

### Mock essentials

A typical test sets the expectations first, then sends the messages, then asserts:

_Java-only: a test with a mock endpoint_

```java
@Test
void ordersAreRouted() throws Exception {
    MockEndpoint mock = getMockEndpoint("mock:orders");
    mock.expectedMessageCount(2);
    mock.expectedBodiesReceived("order 1", "order 2");
    mock.message(0).header("priority").isEqualTo("high");

    template.sendBodyAndHeader("direct:start", "order 1", "priority", "high");
    template.sendBody("direct:start", "order 2");

    MockEndpoint.assertIsSatisfied(context);
}
```

The most useful methods of `MockEndpoint`:

 
| Method | Expects or does |
| --- | --- |
| `expectedMessageCount(n)` | Exactly `n` messages. |
| `expectedMinimumMessageCount(n)` | At least `n` messages. |
| `expectedBodiesReceived(bodies...)` | These bodies, in this order. |
| `expectedBodiesReceivedInAnyOrder(bodies...)` | These bodies, in any order. |
| `expectedHeaderReceived(name, value)` | A header with this value. `expectedPropertyReceived` and `expectedVariableReceived` do the same for exchange properties and variables. |
| `expectedMessagesMatches(predicates...)` | Each message matches the predicate at its position. |
| `message(index)` | An assertion on one message, such as `message(0).body().contains("Camel")`. |
| `allMessages()` | An assertion on every message, such as `allMessages().header("id").isNotNull()`. |
| `expectsNoDuplicates(expression)` | No two messages with the same value of the expression, such as a header. |
| `expectsAscending(expression)` | The messages arrive in ascending order of the expression. `expectsDescending` is the opposite. |
| `setAssertPeriod(millis)` | After the expectations are met, waits this long and checks again, to catch messages that arrive later. |
| `whenAnyExchangeReceived(processor)` | Runs the processor on each message, to simulate a reply or throw an exception. |
| `returnReplyBody(expression)` | Replies with the value of the expression. |
| `getReceivedExchanges()` | The exchanges received, to check them yourself. |

To assert, call `MockEndpoint.assertIsSatisfied(context)`: it checks all the mock endpoints of the `CamelContext`, and waits up to 10 seconds for the expected messages. `assertIsSatisfied(context, 20, TimeUnit.SECONDS)` waits longer. `assertIsNotSatisfied()` checks that the expectations of one mock are _not_ met.

> **Tip**
> `expectedMessageCount(n)` passes as soon as `n` messages arrived, so a test that expects 0 messages, or exactly `n`, needs `setAssertPeriod` to notice the messages that come later.

> **Warning**
> Do not use `Thread.sleep` to wait for messages in a test: `assertIsSatisfied` already waits for the mock endpoints, and Awaitility (with an explicit `atMost`) waits for any other condition.

## Stubbing out external systems

To unit test a route without its real transports, such as a transformation route, send to and consume from in-memory endpoints instead:

 
| Name | Description |
| --- | --- |
| [Direct](../components/4.22.x/direct-component.md) | Calls the consumer directly from the producer, synchronously, in the same thread. |
| [SEDA](../components/4.22.x/seda-component.md) | Delivers messages asynchronously to the consumers via a `BlockingQueue`, which is good for testing asynchronous transports. |
| [Stub](../components/4.22.x/stub-component.md) | Works like [SEDA](../components/4.22.x/seda-component.md), but does not validate the parameters of the endpoint URI, so any URI can be stubbed as it is. |

You do not have to change the routes to use stubs. Camel can replace the endpoints that match a pattern with stub endpoints, keeping their URIs:

 
| Where | How |
| --- | --- |
| `CamelTestSupport` (camel-test-junit6, camel-test-junit5) | `withStubEndpoints("kafka:*")` in `configureContext` |
| camel-test-spring-junit6 | `@StubEndpoints("kafka:*")` on the test class |
| camel-test-main-junit6 | `@CamelMainTest(replaceEndpointsWithStub = "kafka:*")` |
| Camel CLI | `camel run --stub=kafka` (a component, an endpoint pattern, `remote` for the components that connect to remote systems, or `all`) |

_Java-only: stubbing the Kafka endpoints in CamelTestSupport_

```java
@Override
public void configureContext(CamelContextConfiguration camelContextConfiguration) {
    super.configureContext(camelContextConfiguration);
    camelContextConfiguration
            .withStubEndpoints("kafka:*")
            .withAutoStartupExcludePatterns("jms:*");
}
```

`withAutoStartupExcludePatterns` (or `@AutoStartupExclude` with Spring) keeps the routes whose route id or input endpoint matches the pattern from starting with the `CamelContext`. Separate several patterns with a comma. The test can start them later, or send to them in another way.

> **Tip**
> With the Camel CLI, a stubbed integration can still receive test messages: `camel cmd send` sends a message to a stub endpoint, see [Stub components](camel-jbang-tips.md#_stub_components).

## Testing existing routes

These features help you test a route as it is, when you cannot or will not change it to use [Mock](../components/4.22.x/mock-component.md) endpoints. For example, a production route that receives its messages from a third-party API.

 
| Name | Description |
| --- | --- |
| [NotifyBuilder](notify-builder.md) | Waits until a condition on the routed exchanges occurs, such as "the route has completed five messages". You can combine conditions. |
| [AdviceWith](advice-with.md) | Changes (_advises_) an existing route before the test, in the style of a [RouteBuilder](java-dsl.md). For example, replace the input endpoint, send to a [Mock](../components/4.22.x/mock-component.md) endpoint (or send to it instead of the real one), or remove a step. |

## Integration testing

An integration test verifies a whole application together with the systems it integrates with: message brokers, databases and third-party services. It usually starts the Camel application as a whole, with [test infrastructure](test-infra.md) for the external systems.

See [Integration Test](integration-test.md) for the details and how to master common integration testing challenges.

For integration tests, Camel users often use [Citrus](https://citrusframework.org/), a framework for automated integration tests with a wide range of message protocols and data formats.

Citrus integrates well with Camel: it can start Camel routes and test infrastructure services, run integrations with the Camel CLI, and verify the messages they send. With the [Camel CLI testing plugin](camel-jbang-test.md) you can write Citrus tests from the prototyping phase on. See [Integration Test](integration-test.md) for examples with Quarkus and Spring Boot.

## Testing for resilience

A route that works with healthy systems may still lose or duplicate messages when a system fails or slows down. [Resilience and Chaos Testing](chaos-testing.md) shows how to inject faults with `camel-chaos`, check the contracts of processors and consumers with `camel-sanitizer`, and find timing bugs of consumers with `camel-test-dst`.