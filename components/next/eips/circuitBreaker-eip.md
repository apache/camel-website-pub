# Circuit Breaker

The Circuit Breaker pattern is inspired by the real-world electrical circuit breaker, which is used to detect excessive current draw and fail fast to protect electrical equipment. The software-based circuit breaker works on the same notion, by encapsulating the operation and monitoring it for failures. The Circuit Breaker pattern operates in three states, as illustrated in the following figure:

![The states of a circuit breaker: closed goes to open when too many calls fail, open goes to half open after a wait, and half open goes to closed when the trial calls work or back to open when they fail](_images/eip/circuit-breaker-states.svg)

The states are as follows:

-   **Closed**: When operating successfully.
    
-   **Open**: When failure is detected, and the breaker opens to short-circuit and fails fast. In this state, the circuit breaker avoids invoking the protected operation and avoids putting the additional load on the struggling service.
    
-   **Half-Open**: After a short period in the open state, an operation is attempted to see whether it can complete successfully, and depending on the outcome, it will transfer to either open or closed state.
    

> **Important**
> With the default settings of Resilience4j, the circuit breaker opens at the earliest after 100 calls, and has no timeout. See [Tuning a Circuit Breaker](../../../manual/circuit-breaker-tuning.md) for how to choose the settings.

The Circuit Breaker eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **configuration** | Refers to a circuit breaker configuration to use for configuring the circuit breaker EIP. |  | String |
| **inheritErrorHandler** | Whether to inherit Camel error handling during circuit breaker. By default, Camel error handler is turned off. | false | Boolean |
| **resilience4jConfiguration** | Configures the circuit breaker to use Resilience4j with the given configuration. |  | Resilience4jConfigurationDefinition |
| **faultToleranceConfiguration** | Configures the circuit breaker to use MicroProfile Fault Tolerance with the given configuration. |  | FaultToleranceConfigurationDefinition |
| **onFallback** | The fallback route path to execute when the circuit breaker triggers. |  | OnFallbackDefinition |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Circuit Breaker EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What its steps end with, or what onFallback ends with when they failed or the circuit is open. |
| **Steps** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Circuit Breaker eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelCircuitBreakerSuccessfulExecution** | Whether the exchange was processed successfully by the circuit breaker. |  | boolean |
| **CamelCircuitBreakerResponseFromFallback** | Whether the exchange was processed by the onFallback by the circuit breaker. |  | boolean |
| **CamelCircuitBreakerResponseShortCircuited** | Whether the call did not complete normally and the circuit breaker short circuited the exchange, to the onFallback if there is one. This is true for a failed call, a timeout and a rejected call alike; use CamelCircuitBreakerResponseRejected to know whether the call was attempted. |  | boolean |
| **CamelCircuitBreakerResponseTimedOut** | Whether the exchange timed out during processing by the circuit breaker. |  | boolean |
| **CamelCircuitBreakerResponseRejected** | Whether the circuit breaker rejected the call without attempting it, because the breaker is open or the bulkhead is full. Also set inside the onFallback, where it tells a dead service apart from a single failed call. |  | boolean |
| **CamelCircuitBreakerResponseIgnored** | Whether the circuit breaker ignored an exception during processing. |  | boolean |
| **CamelCircuitBreakerState** | The state of the circuit breaker. |  | String |

Inside the `onFallback` these properties tell why the fallback runs. `CamelCircuitBreakerResponseFromFallback` and `CamelCircuitBreakerResponseShortCircuited` are `true` whenever the fallback runs, whatever the cause. To know what happened to the call itself:

  
| What happened | `CamelCircuitBreakerResponseRejected` | `CamelCircuitBreakerResponseTimedOut` |
| --- | --- | --- |
| The call was made and failed | `false` | not set |
| The call was made and timed out | `false` | `true` |
| The call was not attempted: the breaker is open, or the bulkhead is full | `true` | not set |

`CamelCircuitBreakerState` is the state of the breaker after the call was recorded, so the call that opens the breaker reports `OPEN` although it was attempted; use the rejected property to know whether a call was made. The caught exception is available in the fallback, for example as `${exception.message}` in the Simple language. The example under _Using the exchange properties in the fallback_ below uses these properties.

## Example

Below is an example route showing a circuit breaker endpoint that protects against slow operation by falling back to the in-lined fallback route.

In this example, the circuit breaker protects against slow operation by falling back to the in-lined fallback route.

**Java**

```java
from("direct:start")
    .circuitBreaker()
        .to("http://fooservice.com/slow")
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
    <to uri="http://fooservice.com/slow"/>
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
            steps:
              - to:
                  uri: http://fooservice.com/slow
            onFallback:
              steps:
                - transform:
                    expression:
                      constant:
                        expression: Fallback message
        - to:
            uri: mock:result
```

The route above, drawn by Camel:

![Diagram: from direct:start to a circuit breaker with the call of the slow service on the left and the onFallback branch with a transform on the right, and then to mock:result](_images/eip/route-circuitBreaker.png)

### Using the exchange properties in the fallback

A fallback that answers differently when the service is down rather than failing once:

**Java**

```java
from("timer:stock?period=1000")
    .circuitBreaker()
        .to("direct:supplier")
    .onFallback()
        .choice()
            .when(simple("${exchangeProperty.CamelCircuitBreakerResponseRejected} == true"))
                .setBody(constant("supplier is down, using the last known stock"))
            .otherwise()
                .setBody(constant("stock check failed, will try again"))
        .end()
    .end();
```

**XML**

```xml
<route>
  <from uri="timer:stock?period=1000"/>
  <circuitBreaker>
    <to uri="direct:supplier"/>
    <onFallback>
      <choice>
        <when>
          <simple>${exchangeProperty.CamelCircuitBreakerResponseRejected} == true</simple>
          <setBody>
            <constant>supplier is down, using the last known stock</constant>
          </setBody>
        </when>
        <otherwise>
          <setBody>
            <constant>stock check failed, will try again</constant>
          </setBody>
        </otherwise>
      </choice>
    </onFallback>
  </circuitBreaker>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:stock?period=1000
      steps:
        - circuitBreaker:
            steps:
              - to:
                  uri: direct:supplier
            onFallback:
              steps:
                - choice:
                    when:
                      - expression:
                          simple:
                            expression: "${exchangeProperty.CamelCircuitBreakerResponseRejected} == true"
                        steps:
                          - setBody:
                              expression:
                                constant:
                                  expression: "supplier is down, using the last known stock"
                    otherwise:
                      steps:
                        - setBody:
                            expression:
                              constant:
                                expression: "stock check failed, will try again"
```

## Circuit breaker per endpoint in a failover load balancer

To call one of several services, and skip a service while its breaker is open, put one circuit breaker in front of each service, and let a [Failover Load Balancer](failoverLoadBalancer-eip.md) choose among them. Each circuit breaker EIP has its own breaker, so one service that is down does not open the breaker of the others.

The failover load balancer moves on to the next service only when the exchange fails. By default, an open breaker does not fail the exchange: the message continues unchanged, and the load balancer sees a success. With Resilience4j, set `throwExceptionWhenHalfOpenOrOpenState` to `true`, so a rejected call fails with an exception. Do not use `onFallback` in these circuit breakers, as a fallback also hides the failure from the load balancer.

**Java**

```java
from("direct:start")
    .loadBalance().failover()
        .to("direct:service-a")
        .to("direct:service-b")
    .end();

from("direct:service-a")
    .circuitBreaker()
        .resilience4jConfiguration().throwExceptionWhenHalfOpenOrOpenState(true).end()
        .to("http://service-a/api")
    .end();

from("direct:service-b")
    .circuitBreaker()
        .resilience4jConfiguration().throwExceptionWhenHalfOpenOrOpenState(true).end()
        .to("http://service-b/api")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <loadBalance>
    <failoverLoadBalancer/>
    <to uri="direct:service-a"/>
    <to uri="direct:service-b"/>
  </loadBalance>
</route>

<route>
  <from uri="direct:service-a"/>
  <circuitBreaker>
    <resilience4jConfiguration throwExceptionWhenHalfOpenOrOpenState="true"/>
    <to uri="http://service-a/api"/>
  </circuitBreaker>
</route>

<route>
  <from uri="direct:service-b"/>
  <circuitBreaker>
    <resilience4jConfiguration throwExceptionWhenHalfOpenOrOpenState="true"/>
    <to uri="http://service-b/api"/>
  </circuitBreaker>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - loadBalance:
            failoverLoadBalancer: {}
            steps:
              - to:
                  uri: direct:service-a
              - to:
                  uri: direct:service-b
- route:
    from:
      uri: direct:service-a
      steps:
        - circuitBreaker:
            resilience4jConfiguration:
              throwExceptionWhenHalfOpenOrOpenState: true
            steps:
              - to:
                  uri: http://service-a/api
- route:
    from:
      uri: direct:service-b
      steps:
        - circuitBreaker:
            resilience4jConfiguration:
              throwExceptionWhenHalfOpenOrOpenState: true
            steps:
              - to:
                  uri: http://service-b/api
```

The [Fault Tolerance](fault-tolerance-eip.md) implementation has no such option: an open breaker always lets the message continue unchanged. Use Resilience4j for this pattern.

> **Tip**
> To stop consuming messages while a downstream service is down, instead of skipping the calls, see the `ThrottlingExceptionRoutePolicy` in [Route Policy](../../../manual/route-policy.md).

## Route lifecycle and breaker state

When a route is stopped and started, the circuit breaker state is reset (an OPEN breaker returns to CLOSED) and any collected metrics are cleared. This is by design — a route stop/start is a full lifecycle reset, equivalent to a fresh boot.

## Circuit Breaker components

Camel provides two implementations of this pattern:

-   [Resilience4j](resilience4j-eip.md): Using the Resilience4j implementation
    
-   [Fault Tolerance](fault-tolerance-eip.md): Using the MicroProfile Fault Tolerance implementation