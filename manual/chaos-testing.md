# Resilience and Chaos Testing

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Most tests check that the routes work when every system answers. Resilience testing asks what happens when a system does not: a backend fails, slows down, or goes silent, a broker delivers a message twice, a route stops while it works on a message. Do the error handler, the redeliveries and the dead letter channel do what they should, or are messages lost or processed twice?

Camel has three modules for this. Each answers another question, and they work together:

-   [camel-chaos](../components/next/others/chaos.md) injects faults into the routes of a running application, and reports how the routes coped.
    
-   [camel-sanitizer](../components/next/others/sanitizer.md) checks that processors and consumers keep the contracts of the routing engine, and reports where they break them.
    
-   [camel-test-dst](../components/next/others/test-dst.md) runs the real code of a consumer under a seeded, virtual-time scheduler, to find its timing bugs.
    

> **Note**
> The three modules are in _Preview_. They are for development and tests only: chaos and the sanitizer stay off with profile `prod`, and nothing of `camel-test-dst` runs in production.

## Which one to use

   
|  | camel-chaos | camel-sanitizer | camel-test-dst |
| --- | --- | --- | --- |
| Question it answers | How do my routes cope when a system fails, slows down or duplicates messages? | Do my processors, producers and consumers keep the contracts of the routing engine? | Does this consumer lose or redeliver messages under some ordering of its threads and timers? |
| What it does | Faults by rules (`error`, `delay`, `drop`, `duplicate`, `corrupt`, `stall`, `lifecycle`) at the sends, steps, polls and routes, with expectations and a verdict. | Watches each call of a step and each commit of a consumer: a callback called twice or never, a commit that runs twice, two threads on one exchange. | Runs the thread pools of Camel on one event loop, with virtual time, and a fake of the external system that injects faults. Thousands of seeds in seconds. |
| Finds | Missing or wrong error handling, lost messages, duplicates where the receiver is not idempotent, routes that do not recover. | Bugs in a custom `AsyncProcessor`, component or bean that hang or corrupt exchanges now and then. | Timing bugs of consumers: checkpoints, commits, acknowledgements, visibility timeouts, reconnects, suspend and resume. |
| Where it runs | `camel run --chaos`, a JUnit test, a CI pipeline (the verdict is the exit code). | A JUnit test (`@CamelSanitizer`), `camel run --sanitizer`, all tests of a CI run. | A JUnit test (`@DstTest`), with a fake "world" of the external system. |
| Who uses it | Application developers. | Application and component developers. | Component developers, mostly. |

They combine: chaos rules can run in a test with the sanitizer on, so a fault that chaos raises is not mistaken for a broken contract. And in a DST run, the delays, stalls and times of the chaos rules run in virtual time, so a ten minute outage takes milliseconds, and the same seed gives the same report.

## Inject faults with camel-chaos

A chaos rule is one line: a target, a fault and its parameters, and optionally a rate, a time window and an expectation:

```none
# the stock service fails with HTTP status 503 for one minute
endpoint=http:stock* error status=503 until=1m
# 30% of the calls of step callStock take between 100 ms and 2 s
step=callStock delay duration=100ms..2s rate=0.3
# 5% of the orders are sent twice
endpoint=kafka:orders* duplicate rate=0.05
# route poller is suspended for 20 seconds
route=poller stall duration=20s
# 1% of the stock calls fail, and still route orders completes 50 exchanges within 3 minutes
endpoint=http:stock* error rate=0.01 expect=orders:50 within=3m
```

A line that starts with `#` is a comment, as in a scenario file (see below).

During development, add the dependency with `camel run --chaos`, and add rules while the application runs:

```bash
camel run * --chaos
camel cmd chaos-add --rule='endpoint=kafka:orders* error rate=0.3 until=1m'
camel get chaos myapp --report
```

`camel cmd chaos-suggest` suggests rules per route from what the routes do. Keep the rules of an experiment in a scenario file (`test/chaos/*.chaos`), and run it in a pipeline: a run with chaos ends with the verdict as its exit code.

```bash
camel run * --chaos=test/chaos/outage.chaos --max-seconds=240
```

In a test, switch chaos on with `camel.chaos.enabled=true`, add the rules, and assert on the report with `ChaosAssertions`. Here every second call of the stock service fails, the redelivery recovers it, and every order still ships:

_Java-only: a chaos rule in a CamelTestSupport test_

```java
class OrdersChaosTest extends CamelTestSupport {

    @Override
    public void configureContext(CamelContextConfiguration config) {
        super.configureContext(config);
        Properties props = new Properties();
        props.put("camel.chaos.enabled", "true");
        props.put("camel.chaos.seed", "42");
        props.put("camel.chaos.rules", "step=callStock error rate=every:2 expect=ship:4 within=10s");
        config.withUseOverridePropertiesWithPropertiesComponent(props);
    }

    @Override
    protected RouteBuilder createRouteBuilder() {
        return new RouteBuilder() {
            @Override
            public void configure() {
                errorHandler(defaultErrorHandler().maximumRedeliveries(3).redeliveryDelay(0));
                from("direct:orders").routeId("orders")
                    .to("mock:stock").id("callStock")
                    .to("direct:ship");
                from("direct:ship").routeId("ship").to("mock:ship");
            }
        };
    }

    @Test
    void theOrdersShipWhenTheStockServiceFails() {
        for (int i = 0; i < 4; i++) {
            template.sendBody("direct:orders", "order " + i);
        }
        ChaosAssertions.assertFired(context, "r1", 2);
        ChaosAssertions.assertExpectationMet(context, "r1", Duration.ofSeconds(10));
        ChaosAssertions.assertVerdict(context, ChaosReport.PASS, Duration.ofSeconds(10));
    }
}
```

> **Tip**
> Without an expectation (`expect=`) the verdict is always PASS, as chaos makes exchanges fail on purpose. Give a rule an expectation of what must still hold, such as "route `ship` completes 4 exchanges", to get a verdict that means something.

See [Rules](../components/next/others/chaos.md#_rules), [Scenarios](../components/next/others/chaos.md#_scenarios) and [Chaos in a test](../components/next/others/chaos.md#_chaos_in_a_test), and [Chaos rules](camel-jbang-chaos.md#_chaos_rules) for the commands of the Camel CLI.

## Check the contracts with camel-sanitizer

The routing engine relies on a few contracts. The callback of `AsyncProcessor.process(exchange, callback)` must be called exactly once, and `process` must not throw (R1). The commit of a consumer, such as the file consumer moving the file, must run exactly once, for the exchange that owns it (R2). And two threads must never use the same exchange at the same time (R3). A processor that breaks one of them may work in most runs, and hang or corrupt an exchange in a few.

In a test, add `camel-sanitizer` in test scope and annotate the test class. That is the only change to the test:

_Java-only: the sanitizer in a test_

```java
@CamelSanitizer
class PriceRouteTest extends CamelTestSupport {
    ...
}
```

A violation fails the test that ran when it happened, with a report that names the route, the step, the processor class and the stacks of the threads involved:

```text
Exchange sanitizer: callback called twice (R1)
  exchange 5A1B...-0000000000000001, route route1, step lookup, processor com.acme.PriceLookup
  first call of the callback: thread price-timeout-1
      at com.acme.PriceLookup.lambda$process$0(PriceLookup.java:41)
      ...
  second call of the callback: thread price-client-3
      at com.acme.PriceLookup.lambda$process$1(PriceLookup.java:47)
      ...
```

A test that breaks a rule on purpose says so with `@ExpectSanitizerViolation`, and then fails when the violation is _not_ reported:

_Java-only: a test that expects a violation_

```java
@Test
@ExpectSanitizerViolation(value = Violation.THREW_BEFORE_CALLBACK, step = "process1")
void aProcessorThatThrowsFailsTheExchange() { ... }
```

To check all the tests of a project without changing them, run them with the extension detected automatically:

```bash
mvn test -Djunit.jupiter.extensions.autodetection.enabled=true \
    -Djunit.jupiter.extensions.autodetection.include=org.apache.camel.sanitizer.junit.* \
    -Dcamel.sanitizer.enabled=true -Dsurefire.rerunFailingTestsCount=0
```

During development, `camel run --sanitizer` turns it on, and `camel get sanitizer` lists the violations.

> **Warning**
> The sanitizer costs time at each step, and only checks the paths that the tests run: it does not find untested ones.

See [In a test](../components/next/others/sanitizer.md#_in_a_test) and [In CI](../components/next/others/sanitizer.md#_in_ci), and [Exchange sanitizer](camel-jbang-managing.md#_exchange_sanitizer) for the Camel CLI.

## Find timing bugs with camel-test-dst

Some bugs of a consumer only show under one ordering of its threads and timers: a message is acknowledged after its lock expired, a checkpoint is written for a message that was not processed, a reconnect skips messages. A normal test seldom hits that ordering, and cannot repeat it.

`camel-test-dst` runs the real consumer under a deterministic scheduler. Every thread pool that Camel creates runs on one event loop, time is virtual (waiting 30 seconds costs nothing), and only the external system is a fake, which injects faults chosen by the same seed. Each seed is another ordering; a failing seed replays exactly, with `-Ddst.seed=4711` or `@DstSeed(4711)`.

_Java-only: a DST test of the SQS consumer_

```java
@DstInstrument("org.apache.camel.component.aws2.sqs")
class SqsVisibilityDstTest {

    @DstTest(seeds = 1000)
    void noMessageIsDeliveredAgainWhileTheConsumerHoldsIt(Dst dst) throws Exception {
        new SqsWorld(dst).run();
    }
}
```

The world (`SqsWorld`) builds a `CamelContext` with `DstCamel.newContext(dst)`, binds the fake SQS client, starts the route, drives the run in virtual time, and checks the invariants at the end, such as "no message is delivered again while the consumer holds it".

Writing a world is the main work, and it is for the authors of a component. The tests need the Byte Buddy agent on the command line of the test JVM.

> **Important**
> The results are only as good as the fake of the external system. Before reporting a failing seed as a bug, follow the triage step of the guide.

See [Test DST](../components/next/others/test-dst.md) for the setup, the list of the worlds in the Camel code base, and [the guide to writing a fake world](../components/next/others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).

## Resilience checklist: notice a silent backend

The worst failure is often not an error but silence: the host of the database is gone, or a firewall or NAT dropped the connection without a reset. The client then waits in a socket read, with no error and nothing logged, for as long as its timeouts allow, and some client libraries have no timeout at all by default. Meanwhile the route waits too, and a consumer may look healthy.

Set the timeouts of each client to a little more than what your system needs to answer:

  
| Component | Default when the backend goes silent | What to set |
| --- | --- | --- |
| [SQL](../components/next/others/sql-connections.md#_when_the_database_does_not_answer), [JDBC](../components/next/jdbc-component.md#_noticing_a_dead_or_silent_database) | The common JDBC drivers have no read timeout: a statement waits until the operating system gives up on the connection (on Linux about 15 minutes, or never). | The socket timeout of the driver (such as `socketTimeout` for PostgreSQL), a pool that drops broken connections, and `healthCheckMaxPollDuration` on the SQL consumer. |
| [HTTP](../components/next/others/http-connections.md#_timeouts_and_dead_or_silent_servers) | `connectTimeout`, `soTimeout` and `connectionRequestTimeout` are 3 minutes each. | Lower timeouts, such as `connectTimeout=5000&soTimeout=30000`, and `connectionIdleTimeout` below the idle timeout of a NAT or firewall. |
| [FTP and FTPS](../components/next/ftp-component.md#_noticing_a_dead_or_silent_server) | `soTimeout` is 5 minutes: each command waits that long for its reply. A consumer that cannot connect skips the poll, and its health check stays UP. | A lower `soTimeout`, and `throwExceptionOnConnectFailed=true`. |
| [SFTP](../components/next/sftp-component.md#_timeouts_and_dead_connections) | A silent connection is noticed after about twice `soTimeout`: about 10 minutes. | A lower `soTimeout` (`soTimeout=15000` notices it after about 30 seconds), and `throwExceptionOnConnectFailed=true`. |
| [Spring RabbitMQ](../components/next/spring-rabbitmq-component.md#_noticing_a_dead_or_silent_broker) | Without publisher confirms, a send on a silent connection succeeds, and the message can be lost. The heartbeat notices a silent connection after about 135 seconds. | Publisher confirms on the connection factory, and a lower heartbeat. |
| [JMS](../components/next/others/jms-consumer.md#_suspending_or_stopping_a_consumer_when_the_broker_does_not_answer) | Stopping a consumer waits for the JMS client, which may only return after its own timeout (30 seconds for ActiveMQ Artemis). | See the component page for how the consumer limits the wait. |

The durations are how the client libraries behave by default, approximately; the component pages give the details.

A consumer that polls should also report DOWN while a poll hangs: see [Detecting a poll that hangs](health-check.md#_detecting_a_poll_that_hangs).

> **Tip**
> Once the timeouts are set, test what the route does when a call times out. A chaos rule such as `endpoint=http:stock* error after=30s exception=java.net.SocketTimeoutException` waits and then fails the call as a timeout would, so you can check that the error handler, the redeliveries and the dead letter channel do the right thing. Chaos does not test the timeout of the client itself: it does not call the producer.