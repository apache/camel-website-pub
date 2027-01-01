# On Fallback

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The On Fallback EIP is the second half of the [Circuit Breaker](circuitBreaker-eip.md): the steps that run instead, when the protected steps fail, take too long, or are not called because the breaker is open. The route then goes on after the circuit breaker as if nothing went wrong, with the message that the fallback made.

## Example

The route asks a supplier for a price. When that fails, it answers with a default price:

**Java**

```java
from("direct:price")
    .circuitBreaker()
        .to("http:supplier/price")
    .onFallback()
        .setBody(constant("9.95"))
    .end()
    .log("Price: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:price"/>
  <circuitBreaker>
    <to uri="http:supplier/price"/>
    <onFallback>
      <setBody>
        <constant>9.95</constant>
      </setBody>
    </onFallback>
  </circuitBreaker>
  <log message="Price: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - circuitBreaker:
            steps:
              - to:
                  uri: http:supplier/price
            onFallback:
              steps:
                - setBody:
                    expression:
                      constant:
                        expression: "9.95"
        - log:
            message: "Price: ${body}"
```

In the fallback:

-   The message is the one that the circuit breaker got, not what the failed steps made of it.
    
-   The exception is available, for example as `${exception.message}` in the [Simple](../languages/simple-language.md) language.
    
-   The exchange properties tell whether the call failed, timed out or was never made. See [the properties of the Circuit Breaker](circuitBreaker-eip.md#_exchange_properties).
    

## Calling a backup service in the fallback

A fallback should be something that cannot fail, such as a default or the last known value. Nothing protects its steps: if the fallback fails, the exchange fails.

To try another service first, put a second circuit breaker in the fallback. The backup service then has its own timeout and its own state, and there is still a value when both are down:

**Java**

```java
from("direct:price")
    .circuitBreaker()
        .to("http:supplier/price")
    .onFallback()
        .circuitBreaker()
            .to("http:backup-supplier/price")
        .onFallback()
            .setBody(constant("9.95"))
        .end()
    .end()
    .log("Price: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:price"/>
  <circuitBreaker>
    <to uri="http:supplier/price"/>
    <onFallback>
      <circuitBreaker>
        <to uri="http:backup-supplier/price"/>
        <onFallback>
          <setBody>
            <constant>9.95</constant>
          </setBody>
        </onFallback>
      </circuitBreaker>
    </onFallback>
  </circuitBreaker>
  <log message="Price: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - circuitBreaker:
            steps:
              - to:
                  uri: http:supplier/price
            onFallback:
              steps:
                - circuitBreaker:
                    steps:
                      - to:
                          uri: http:backup-supplier/price
                    onFallback:
                      steps:
                        - setBody:
                            expression:
                              constant:
                                expression: "9.95"
        - log:
            message: "Price: ${body}"
```

> **Note**
> The older `onFallbackViaNetwork` (the option `fallbackViaNetwork`) is not supported by any circuit breaker of Camel: the route does not start with it. It is deprecated and will be removed.

## Options

The On Fallback eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **fallbackViaNetwork** | **Deprecated** Not supported by any circuit breaker implementation: the route fails to start when this is enabled. | false | Boolean |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the On Fallback EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What its steps end with. |
| **Steps** | `unchanged` | The body the circuit breaker got. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## See Also

-   [Circuit Breaker](circuitBreaker-eip.md)
    
-   [Resilience4j EIP](resilience4j-eip.md)
    
-   [Fault Tolerance EIP](fault-tolerance-eip.md)