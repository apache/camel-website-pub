# Fault Tolerance EIP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With this library, the [Circuit Breaker](circuitBreaker-eip.md) uses [MicroProfile Fault Tolerance](../others/microprofile-fault-tolerance.md), from SmallRye. The page of the Circuit Breaker has the examples, says what happens to a message when the service is down, and compares it with [Resilience4j](resilience4j-eip.md).

It works with Camel Main and Quarkus. On Spring Boot, use Resilience4j.

## Dependencies

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-microprofile-fault-tolerance</artifactId>
    <version>x.x.x</version> <!-- use the same version as your Camel core version -->
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-microprofile-fault-tolerance</artifactId>
</dependency>
```

## Configuring Fault Tolerance

This circuit breaker looks at the last 10 calls, and a call that takes more than 2 seconds has failed:

**Java**

```java
from("direct:start")
    .circuitBreaker()
        // the last 10 calls count, and a call may take 2 seconds
        .faultToleranceConfiguration()
            .requestVolumeThreshold(10)
            .timeoutEnabled(true).timeoutDuration(2000)
        .end()
        .log("Fault Tolerance processing start: ${threadName}")
        .to("http://fooservice.com/faulty")
        .log("Fault Tolerance processing end: ${threadName}")
    .end()
    .log("After Fault Tolerance ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <circuitBreaker>
    <faultToleranceConfiguration timeoutEnabled="true" requestVolumeThreshold="10" timeoutDuration="2000"/>
    <log message="Fault Tolerance processing start: ${threadName}"/>
    <to uri="http://fooservice.com/faulty"/>
    <log message="Fault Tolerance processing end: ${threadName}"/>
  </circuitBreaker>
  <log message="After Fault Tolerance: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - circuitBreaker:
            faultToleranceConfiguration:
              requestVolumeThreshold: 10
              timeoutDuration: "2000"
              timeoutEnabled: true
            steps:
              - log:
                  message: "Fault Tolerance processing start: ${threadName}"
              - to:
                  uri: http://fooservice.com/faulty
              - log:
                  message: "Fault Tolerance processing end: ${threadName}"
        - log:
            message: "After Fault Tolerance: ${body}"
```

-   [Fault Tolerance Configuration](faultToleranceConfiguration-eip.md) has all the options.
    
-   [Tuning a Circuit Breaker](../../../manual/circuit-breaker-tuning.md#_resilience4j_or_fault_tolerance) has a table of the settings and defaults.
    
-   To set the same for all circuit breakers, use `camel.faulttolerance.` properties.
    

## Always Add a Fallback

> **Warning**
> When the circuit breaker is open and has no `onFallback`, the message goes on in the route, as if the call had worked. Fault Tolerance has no option to throw an exception instead. So always add an [On Fallback](onFallback-eip.md).

## Error Handling and Redelivery

By default, the error handler of the route does not see the errors in a circuit breaker. See [Error Handling and Redelivery](circuitBreaker-eip.md#_camels_error_handler_and_circuit_breaker_eip).

With `inheritErrorHandler` and no fallback, a message is lost without an error when the circuit breaker opens between two of its attempts. Use Resilience4j for this.

## Developer Console

The Fault Tolerance dev console (`fault-tolerance`) displays the circuit breaker state (CLOSED, OPEN, HALF\_OPEN) for each breaker in the context. Unlike the Resilience4j dev console, it does not show live metrics (success/failure counts, failure rate) because the underlying SmallRye Fault Tolerance API does not expose per-breaker metric counters.