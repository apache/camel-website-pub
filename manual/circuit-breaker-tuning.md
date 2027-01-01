# Tuning a Circuit Breaker

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A circuit breaker stops calling a service that is down, so your messages do not wait for it, and the service gets time to recover. The [Circuit Breaker](../components/4.22.x/eips/circuitBreaker-eip.md) EIP page shows how to add one to a route. This page is about its settings. They are the ones of [Resilience4j](../components/4.22.x/eips/resilience4j-eip.md), the default implementation. The other one, [Fault Tolerance](../components/4.22.x/eips/fault-tolerance-eip.md), is at the [end of the page](#_resilience4j_or_fault_tolerance).

> **Important**
> With the defaults, a circuit breaker opens at the earliest after **100 calls**. A route with 20 messages an hour calls a service that is down for 5 hours before the circuit breaker opens. Set `slidingWindowSize` for the number of messages that you have. A circuit breaker also has no timeout, unless you turn it on.

## When it opens and closes

![The states of a circuit breaker. Closed: every message calls the service. It opens when failureRateThreshold, 50 percent, of the last slidingWindowSize calls, 100, failed. Open: no message calls the service. After waitDurationInOpenState, 60 seconds, it is half open: a number of trial calls, permittedNumberOfCallsInHalfOpenState, 10, go to the service. It closes when they work, and opens again when they fail.](../components/next/eips/_images/eip/circuit-breaker-states.svg)

  
| Option | Default | What it does |
| --- | --- | --- |
| `slidingWindowSize` | `100` | How many of the last calls count. With `slidingWindowType` set to `TIME_BASED`, the calls of the last so many seconds. |
| `minimumNumberOfCalls` | `100` | With fewer calls than this, the circuit breaker does not open. When it is larger than a window that counts calls, the size of the window is used. |
| `failureRateThreshold` | `50` | The circuit breaker opens when at least this percentage of the calls failed. |
| `waitDurationInOpenState` | `60000` | How long it stays open. It then becomes half open with the next message. |
| `permittedNumberOfCallsInHalfOpenState` | `10` | The number of trial calls when it is half open. When all are done, it closes, or opens again when the failure rate is too high. Messages above this number are rejected until then. |

## Try it

In this route the "service" fails for the first 15 messages, and then works. Save it as `stock.camel.yaml`, and run it with `camel run stock.camel.yaml`:

```yaml
- route:
    id: stock
    from:
      uri: timer:stock
      parameters:
        period: 500
        repeatCount: 24
        includeMetadata: true
      steps:
        - circuitBreaker:
            resilience4jConfiguration:
              slidingWindowSize: 10
              minimumNumberOfCalls: 5
              waitDurationInOpenState: 3s
              permittedNumberOfCallsInHalfOpenState: 2
            steps:
              - filter:
                  expression:
                    simple:
                      expression: "${exchangeProperty.CamelTimerCounter} < 16"
                  steps:
                    - throwException:
                        exceptionType: java.io.IOException
                        message: The service is down
              - setBody:
                  expression:
                    constant:
                      expression: answer of the service
            onFallback:
              steps:
                - setBody:
                    expression:
                      constant:
                        expression: fallback
        - log:
            message: "${exchangeProperty.CamelTimerCounter}: ${exchangeProperty.CamelCircuitBreakerState}, ${body}"
```

```text
1: CLOSED, fallback                  (1)
...
5: OPEN, fallback                    (2)
6: OPEN, fallback                    (3)
...
12: HALF_OPEN, fallback              (4)
13: OPEN, fallback
...
20: HALF_OPEN, answer of the service (5)
21: CLOSED, answer of the service
22: CLOSED, answer of the service
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>The service is called and fails, so the fallback runs.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>The fifth failure is the minimum number of calls. All of them failed, so the circuit breaker opens.</td></tr><tr><td><i class="conum" data-value="3"></i><b>3</b></td><td>From here the service is not called, for 3 seconds.</td></tr><tr><td><i class="conum" data-value="4"></i><b>4</b></td><td>Two trial calls. Both fail, and it opens again.</td></tr><tr><td><i class="conum" data-value="5"></i><b>5</b></td><td>Two trial calls that work, and it closes.</td></tr></tbody></table>

## Choose the settings

Start with how many messages the route has, and how many you can lose or delay before the circuit breaker opens:

 
| You want to | Set |
| --- | --- |
| Open after a few failures, because the route has few messages | `slidingWindowSize: 10` and `minimumNumberOfCalls: 5` |
| React to the last minute, whatever the number of messages | `slidingWindowType: TIME_BASED` and `slidingWindowSize: 60`, with a `minimumNumberOfCalls` that you reach in a minute |
| Recover sooner after a short failure | A shorter `waitDurationInOpenState`, such as `10s`, and fewer trial calls |
| Open when the service is slow, not only when it fails | `slowCallDurationThreshold: 2s` and `slowCallRateThreshold: 50`. The defaults are 60 seconds and 100%, which in practice is off. |
| Not wait longer than a few seconds for an answer | A timeout, see [Set a timeout](#_set_a_timeout) |
| Not have more than so many calls at the same time | `bulkheadEnabled: true` and `bulkheadMaxConcurrentCalls: 20` |
| Fail the message when the circuit breaker is open | `throwExceptionWhenHalfOpenOrOpenState: true`, without an `onFallback` |
> **Warning**
> Without an `onFallback`, a message that an open circuit breaker rejects _continues in the route_ as if the call had worked, with the body it had before. Add an `onFallback`, or set `throwExceptionWhenHalfOpenOrOpenState`.

## Set a timeout

A service that is slow can do more harm than one that is down: each message waits, and holds a thread. The circuit breaker sees a call only when it is done.

1.  Set the timeouts of the client first. They end the call itself. For example, `responseTimeout` and `connectTimeout` of the [HTTP](../components/4.22.x/http-component.md) component, whose default is 3 minutes.
    
2.  When the client has no good timeout, or several steps must be done within a time together, let the circuit breaker stop waiting with `timeoutEnabled: true` and `timeoutDuration: 5s`. The default duration is 1 second. The call itself can still run, and keeps its thread until it is done, see [Configuring Resilience4j](../components/4.22.x/eips/resilience4j-eip.md#_configuring_resilience4j).
    

## Choose which errors count

Every exception counts as a failure. That is not always right: when a customer asks for an item that does not exist, the HTTP component throws an exception for the answer `404`. The service is fine, but enough of these open the circuit breaker for everyone.

`ignoreExceptions` and `recordExceptions` choose by the type of the exception. Use them with care, because the exceptions that do not count are also _removed_: the message continues as if the call had worked, without the fallback. See [Ignored and not recorded exceptions](../components/next/eips/resilience4j-eip.md#_ignored_and_not_recorded_exceptions).

To choose by the status code of an HTTP service, turn off its exceptions, and throw one only for the errors of the server:

**Java**

```java
from("direct:stock")
    .circuitBreaker()
        .resilience4jConfiguration().slidingWindowSize(20).end()
        .toD("http://stock.acme.com/items/${header.item}?throwExceptionOnFailure=false&responseTimeout=2000")
        .filter(simple("${header.CamelHttpResponseCode} >= 500"))
            .throwException(IOException.class, "The service answered with ${header.CamelHttpResponseCode}")
        .end()
    .endCircuitBreaker()
    .onFallback()
        .log("Fallback: ${exception.message}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:stock"/>
  <circuitBreaker>
    <resilience4jConfiguration slidingWindowSize="20"/>
    <toD uri="http://stock.acme.com/items/${header.item}?throwExceptionOnFailure=false&amp;responseTimeout=2000"/>
    <filter>
      <simple>${header.CamelHttpResponseCode} &gt;= 500</simple>
      <throwException exceptionType="java.io.IOException"
                      message="The service answered with ${header.CamelHttpResponseCode}"/>
    </filter>
    <onFallback>
      <log message="Fallback: ${exception.message}"/>
    </onFallback>
  </circuitBreaker>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:stock
      steps:
        - circuitBreaker:
            resilience4jConfiguration:
              slidingWindowSize: 20
            steps:
              - toD:
                  uri: http://stock.acme.com/items/${header.item}
                  parameters:
                    throwExceptionOnFailure: false
                    responseTimeout: 2000
              - filter:
                  expression:
                    simple:
                      expression: "${header.CamelHttpResponseCode} >= 500"
                  steps:
                    - throwException:
                        exceptionType: java.io.IOException
                        message: "The service answered with ${header.CamelHttpResponseCode}"
            onFallback:
              steps:
                - log:
                    message: "Fallback: ${exception.message}"
```

A `404` now continues in the route after the circuit breaker, with the status code in the header.

## Configure all circuit breakers

Set the defaults of all circuit breakers in `application.properties`, with Camel Main, the Camel CLI and Spring Boot:

```properties
camel.resilience4j.slidingWindowSize = 20
camel.resilience4j.minimumNumberOfCalls = 10
camel.resilience4j.waitDurationInOpenState = 10s
```

When some services need other settings, give those a name. A named configuration is a bean, that the circuit breakers refer to with `configuration`:

```yaml
- beans:
    - name: criticalService
      type: org.apache.camel.model.Resilience4jConfigurationDefinition
      properties:
        slidingWindowSize: 10
        minimumNumberOfCalls: 5

- route:
    from:
      uri: direct:pay
      steps:
        - circuitBreaker:
            configuration: criticalService
            steps:
              - to:
                  uri: http://payment.acme.com/api
```

The options of the `resilience4jConfiguration` in the route are used first, then the ones of the named configuration, and then the defaults.

> **Note**
> With the Camel CLI up to 4.24, add `--dep=camel:resilience4j` when the named configuration is a bean. Without it, the route runs without the circuit breaker _and its steps_.

## See the state

```text
$ camel get circuit-breaker
   PID    NAME   COMPONENT     ROUTE  ID               STATE      PENDING  SUCCESS  FAIL  REJECT  FALLBACK  TIMEOUT
 1616536  stock  resilience4j  stock  circuitBreaker1  HALF_OPEN        1        0     1       0        12        0
```

-   `camel get circuit-breaker --watch` keeps the list up to date, see [Circuit breaker status](camel-jbang-managing.md#_circuit_breaker_status). The [Camel TUI](camel-jbang-tui.md) shows it too.
    
-   In the route, the exchange property `CamelCircuitBreakerState` has the state, and `CamelCircuitBreakerResponseRejected` tells that the service was not called. See [Exchange properties](../components/4.22.x/eips/circuitBreaker-eip.md#_exchange_properties).
    
-   For a dashboard or an alert, publish the metrics with [Resilience4j Micrometer](../components/4.22.x/others/resilience4j-micrometer.md).
    

## Good to know

-   **One circuit breaker for each service.** When one circuit breaker has calls of two services in it, the one that is down also stops the calls of the other.
    
-   **Each instance has its own state.** With 5 instances, each one finds out by itself that the service is down. The state is also gone when the route or the application restarts.
    
-   **It is not a retry.** The error handler of the route does not redeliver a call in a circuit breaker, unless you set `inheritErrorHandler: true`. See [Error Handling and Redelivery](../components/next/eips/circuitBreaker-eip.md#_camels_error_handler_and_circuit_breaker_eip).
    
-   **Messages from a queue can wait.** When the messages do not have to be handled now, it is often better to stop consuming while the service is down than to run a fallback for each. Use the [ThrottlingExceptionRoutePolicy](route-policy.md#_throttlingexceptionroutepolicy), which is a circuit breaker for the consumer.
    

## Resilience4j or Fault Tolerance

`camel-resilience4j` is for Camel Main and Spring Boot. `camel-microprofile-fault-tolerance` is for Quarkus and Camel Main, and has fewer options, set with `faultToleranceConfiguration` or `camel.faulttolerance.` properties. The same settings have other names and defaults:

  
| Setting | Resilience4j | Fault Tolerance |
| --- | --- | --- |
| Number of the last calls that count | `slidingWindowSize`, 100 | `requestVolumeThreshold`, 20 |
| Percentage of failed calls | `failureRateThreshold`, 50 | `failureRatio`, 50 |
| Time it is open | `waitDurationInOpenState`, 60 seconds | `delay`, 5 seconds |
| Trial calls | `permittedNumberOfCallsInHalfOpenState`, 10 | `successThreshold`, 1 |
| Timeout | `timeoutDuration`, 1 second, off | `timeoutDuration`, 1 second, off |
| Calls at the same time | `bulkheadMaxConcurrentCalls`, 25, off | `bulkheadMaxConcurrentCalls`, 10, off |
| Slow calls count as failed | `slowCallRateThreshold` and `slowCallDurationThreshold` | no |
| Choose which exceptions count | `recordExceptions` and `ignoreExceptions` | no |