# Circuit Breaker

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Circuit Breaker pattern is inspired by the real-world electrical circuit breaker, which is used to detect excessive current draw and fail fast to protect electrical equipment. The software-based circuit breaker works on the same notion, by encapsulating the operation and monitoring it for failures. The Circuit Breaker pattern operates in three states, as illustrated in the following figure:

![image](_images/eip/CircuitBreaker.png)

The states are as follows:

-   **Closed**: When operating successfully.
    
-   **Open**: When failure is detected, and the breaker opens to short-circuit and fails fast. In this state, the circuit breaker avoids invoking the protected operation and avoids putting the additional load on the struggling service.
    
-   **Half-Open**: After a short period in the open state, an operation is attempted to see whether it can complete successfully, and depending on the outcome, it will transfer to either open or closed state.
    

The Circuit Breaker eip supports 7 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | Sets the note of this node. |  | String |
| **description** | Sets the description of this node. |  | String |
| **disabled** | Disables this EIP from the route. | false | Boolean |
| **configuration** | Refers to a circuit breaker configuration (such as resillience4j, or microprofile-fault-tolerance) to use for configuring the circuit breaker EIP. |  | String |
| **inheritErrorHandler** | To turn on or off Camel error handling during circuit breaker. If this is enabled then Camel error handler will first trigger if there is an error in the circuit breaker, which allows to let Camel handle redeliveries. If all attempts is failed, then after the circuit breaker is finished, then Camel error handler can handle the error as well such as the dead letter channel. By default, Camel error handler is turned off. | false | Boolean |
| **resilience4jConfiguration** | Configures the circuit breaker to use Resilience4j with the given configuration. |  | Resilience4jConfigurationDefinition |
| **faultToleranceConfiguration** | Configures the circuit breaker to use MicroProfile Fault Tolerance with the given configuration. |  | FaultToleranceConfigurationDefinition |
| **onFallback** | The fallback route path to execute that does not go over the network. This should be a static or cached result that can immediately be returned upon failure. If the fallback requires network connection then use onFallbackViaNetwork() . |  | OnFallbackDefinition |
| **outputs** | **Required** |  | List |

## Exchange properties

The Circuit Breaker eip supports 7 exchange properties, which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelResponseSuccessfulExecution** | Whether the exchange was processed successfully by the circuit breaker. |  | boolean |
| **CamelResponseFromFallback** | Whether the exchange was processed by the onFallback by the circuit breaker. |  | boolean |
| **CamelResponseShortCircuited** | Whether the exchange was short circuited by the breaker. |  | boolean |
| **CamelResponseTimedOut** | Whether the exchange timed out during processing by the circuit breaker. |  | boolean |
| **CamelResponseRejected** | Whether the circuit breaker rejected processing the exchange. |  | boolean |
| **CamelResponseIgnored** | Whether the circuit breaker ignored an exception during processing. |  | boolean |
| **CamelResponseState** | The state of the circuit breaker. |  | String |

## Example

Below is an example route showing a circuit breaker endpoint that protects against slow operation by falling back to the in-lined fallback route.

By default, the timeout request is just \*1000ms, so the HTTP endpoint has to be fairly quick to succeed.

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
      uri: direct
      parameters:
        name: start
      steps:
        - circuitBreaker:
            onFallback:
              steps:
                - transform:
                    constant:
                      expression: Fallback message
            steps:
              - to:
                  uri: http
                  parameters:
                    httpUri: fooservice.com/slow
        - to:
            uri: mock
            parameters:
              name: result
```

## Circuit Breaker components

Camel provides two implementations of this pattern:

-   [Resilience4j](resilience4j-eip.md): Using the Resilience4j implementation
    
-   [Fault Tolerance](fault-tolerance-eip.md): Using the MicroProfile Fault Tolerance implementation