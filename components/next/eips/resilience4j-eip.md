# Resilience4j EIP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Resilience4j](https://resilience4j.readme.io/) is the library behind the [Circuit Breaker](circuitBreaker-eip.md) with Camel Main and Spring Boot. That page has the examples, and says what happens to a message when the service is down. This one is about what is special to Resilience4j.

## Dependencies

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-resilience4j</artifactId>
    <version>x.x.x</version> <!-- use the same version as your Camel core version -->
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-resilience4j-starter</artifactId>
    <version>x.x.x</version> <!-- use the same version as your Camel core version -->
</dependency>
```

The [Camel CLI](../../../manual/camel-jbang.md) adds it for you.

## Configuring Resilience4j

This circuit breaker looks at the last 20 calls, and a call that takes more than 2 seconds has failed:

**Java**

```java
from("direct:start")
    .circuitBreaker()
        // the last 20 calls count, and a call may take 2 seconds
        .resilience4jConfiguration()
            .slidingWindowSize(20)
            .timeoutEnabled(true).timeoutDuration(2000)
        .end()
        .log("Resilience processing start: ${threadName}")
        .to("http://fooservice.com/faulty")
        .log("Resilience processing end: ${threadName}")
    .end()
    .log("After Resilience ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <circuitBreaker>
    <resilience4jConfiguration timeoutEnabled="true" slidingWindowSize="20" timeoutDuration="2000"/>
    <log message="Resilience processing start: ${threadName}"/>
    <to uri="http://fooservice.com/faulty"/>
    <log message="Resilience processing end: ${threadName}"/>
  </circuitBreaker>
  <log message="After Resilience: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - circuitBreaker:
            resilience4jConfiguration:
              slidingWindowSize: 20
              timeoutDuration: "2000"
              timeoutEnabled: true
            steps:
              - log:
                  message: "Resilience processing start: ${threadName}"
              - to:
                  uri: http://fooservice.com/faulty
              - log:
                  message: "Resilience processing end: ${threadName}"
        - log:
            message: "After Resilience ${body}"
```

-   [Resilience4j Configuration](resilience4jConfiguration-eip.md) has all the options.
    
-   [Tuning a Circuit Breaker](../../../manual/circuit-breaker-tuning.md) helps you to choose the values.
    
-   To set the same for all circuit breakers, use `camel.resilience4j.` properties, or a configuration with a name. See [Configure all circuit breakers](../../../manual/circuit-breaker-tuning.md#_configure_all_circuit_breakers).
    

## Ignored and not recorded exceptions

The `ignoreExceptions` and `recordExceptions` options also decide whether the exchange fails:

-   An exception that matches `ignoreExceptions` is removed from the exchange. The fallback is not called, and routing continues with the current message. The exchange property `CamelCircuitBreakerResponseIgnored` is `true`.
    
-   When `recordExceptions` is set, an exception that does not match it is a successful call. It is removed from the exchange too, the fallback is not called, and `CamelCircuitBreakerSuccessfulExecution` is `true`.
    

In both cases the exception itself is gone: the Camel error handler, `onException` and `doCatch` do not see it. Resilience4j only stops counting such exceptions; Camel also removes them from the exchange. If the route must fail on an exception, do not list it in `ignoreExceptions`, and when `recordExceptions` is set, include it there.

> **Tip**
> For more information about fallback, see [onFallback](onFallback-eip.md).

## Timeouts and Threads

With `timeoutEnabled`, a call that takes longer than `timeoutDuration` fails with a `TimeoutException`, or the fallback runs. When you use `recordExceptions`, add `java.util.concurrent.TimeoutException` to it, so that timeouts count as failures.

 
| Thread pool | What runs on it |
| --- | --- |
| `CircuitBreaker` | The calls, when there is a timeout. It is made from the default thread pool profile: 10 threads, up to 20, and 1000 calls that wait. Use your own with `timeoutExecutorService`. |
| `CircuitBreakerTimeout` | The timers, with `asynchronous`: 10 threads, set with `camel.threadpool.poolSize` |
| `CircuitBreakerFallback` | The fallback and the rest of the route after a timeout, with `asynchronous` |

A call that timed out keeps its thread until the service answers. So when the service is slow, the `CircuitBreaker` pool can fill up. The next call then fails with a `RejectedExecutionException`, or the fallback runs, and the circuit breaker counts it as failed. To prevent this, limit the number of calls with the bulkhead, with a `bulkheadMaxConcurrentCalls` that is not larger than the queue of the pool.

-   With virtual threads, 1000 calls can run at once. The next one waits for up to 60 seconds, the keep alive time of the profile, and the timeout does not count this time.
    
-   When your own thread pool has the rejected policy `CallerRuns`, a call that does not fit in runs on the thread of the caller, without a timeout.
    

## Calls That Do Not Block a Thread

By default, the thread of the route waits until the call is done. With `asynchronous`, it does not. This helps when there are many calls at the same time, and the component does not block either, such as [Netty HTTP](../netty-http-component.md) or [Kafka](../kafka-component.md):

**Java**

```java
from("direct:start")
    .circuitBreaker()
        .resilience4jConfiguration()
            .asynchronous(true)
            .timeoutEnabled(true)
            .timeoutDuration(2000)
        .end()
        .to("netty-http:http://fooservice.com/faulty")
    .onFallback()
        .transform().constant("Fallback message")
    .end()
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <circuitBreaker>
    <resilience4jConfiguration asynchronous="true" timeoutEnabled="true" timeoutDuration="2000"/>
    <to uri="netty-http:http://fooservice.com/faulty"/>
    <onFallback>
      <transform>
        <constant>Fallback message</constant>
      </transform>
    </onFallback>
  </circuitBreaker>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - circuitBreaker:
            resilience4jConfiguration:
              asynchronous: true
              timeoutDuration: "2000"
              timeoutEnabled: true
            steps:
              - to:
                  uri: netty-http:http://fooservice.com/faulty
            onFallback:
              steps:
                - transform:
                    expression:
                      constant:
                        expression: Fallback message
        - to:
            uri: mock:result
```

With a timeout as well, your own `timeoutExecutorService` must be a `ScheduledExecutorService`. Otherwise, the route does not start.

## Error Handling and Redelivery

By default, the error handler of the route does not see the errors in a circuit breaker. See [Error Handling and Redelivery](circuitBreaker-eip.md#_camels_error_handler_and_circuit_breaker_eip).

## Metrics

To publish the metrics of the circuit breakers (and of the time limiters and bulkheads) to Micrometer, add `camel-resilience4j-micrometer` (`camel-resilience4j-micrometer-starter` on Spring Boot). With it on the classpath, the metrics are published by default, see [Resilience4j Micrometer](../others/resilience4j-micrometer.md).