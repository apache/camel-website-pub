# Redelivery

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

When a step throws an exception, Camel can try it again before it gives up. This helps when another system is away for a moment. By default, Camel does _not_ try again.

## Example

When the call fails with an `IOException`, Camel tries it again after 1, 2 and 4 seconds. Then, it gives up, and the message goes to a queue:

**Java**

```java
onException(IOException.class)
    .maximumRedeliveries(3)
    .redeliveryDelay(1000)
    .useExponentialBackOff()
    .handled(true)
    .to("jms:queue:failed");

from("direct:order")
    .to("http://orders.acme.com/api/orders");
```

**XML**

```xml
<camel>
    <routeConfiguration>
        <onException>
            <exception>java.io.IOException</exception>
            <redeliveryPolicy maximumRedeliveries="3" redeliveryDelay="1000" useExponentialBackOff="true"/>
            <handled>
                <constant>true</constant>
            </handled>
            <to uri="jms:queue:failed"/>
        </onException>
    </routeConfiguration>

    <route>
        <from uri="direct:order"/>
        <to uri="http://orders.acme.com/api/orders"/>
    </route>
</camel>
```

**YAML**

```yaml
- onException:
    exception:
      - java.io.IOException
    redeliveryPolicy:
      maximumRedeliveries: 3
      redeliveryDelay: "1000"
      useExponentialBackOff: true
    handled:
      constant:
        expression: "true"
    steps:
      - to:
          uri: jms:queue:failed
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: http://orders.acme.com/api/orders
```

> **Note**
> Camel tries only the _step_ again that failed, and not the complete route. The steps before it do not run a second time.

## For All Exceptions or for One

Set the options on the [error handler](error-handler.md) for all exceptions, and on an [exception clause](exception-clause.md) for some of them. With 3 redeliveries on the error handler:

  
| The clause for the exception | Redeliveries | Why |
| --- | --- | --- |
| There is no clause | 3 | From the error handler |
| Only has steps | **0** | A clause with steps does not try again, unless you ask for it |
| Has steps, and any option for redelivery, such as `redeliveryDelay` | 3 | The other options come from the error handler |
| Sets `maximumRedeliveries` to 1 | 1 | The clause wins |

## Options

  
| Option | Default | Description |
| --- | --- | --- |
| `maximumRedeliveries` | 0 | How many times to try again. `-1` is forever. |
| `redeliveryDelay` | 1000 | Milliseconds to wait before each attempt. |
| `useExponentialBackOff` | `false` | Wait longer each time. |
| `backOffMultiplier` | 2 | With the option above: the delay is multiplied by this each time. |
| `maximumRedeliveryDelay` | 60000 | The longest delay. |
| `useCollisionAvoidance` | `false` | Make each delay a bit longer or shorter by chance, so that many messages do not try again at the same moment. |
| `collisionAvoidanceFactor` | 0.15 | With the option above: by how much, 0.15 is 15%. |
| `delayPattern` |  | Delays by the number of the attempt, such as `0:1000;5:5000;10:30000`: 1 second, from attempt 5 on 5 seconds, from 10 on 30 seconds. It replaces the other delay options. |
| `asyncDelayedRedelivery` | `false` | Do not block the thread during the delay, see [below](#_asynchronous_delayed_redelivery). |
| `allowRedeliveryWhileStopping` | `true` | Whether to go on trying while the application stops. |
| `disableRedelivery` | `false` | The same as `maximumRedeliveries` 0. |

The delays for 4 redeliveries:

 
| Options | Waits, in milliseconds |
| --- | --- |
| `redeliveryDelay` 100 | 100, 100, 100, 100 |
| `redeliveryDelay` 100, `useExponentialBackOff`, and `maximumRedeliveryDelay` 300 | 100, 200, 300, 300 |
| `delayPattern` `0:50;3:200` | 50, 50, 200, 200 |

## Try Again While a Condition Is True

With `retryWhile`, a condition decides if Camel tries again, and not a number. `maximumRedeliveries` is then not used. The header `CamelRedeliveryCounter` has the number of the next attempt, beginning with 1:

**Java**

```java
onException(OrderException.class)
    .retryWhile(simple(
        "${header.CamelRedeliveryCounter} < 3 && ${header.urgent} == true"))
    .handled(true)
    .setBody(constant("Sorry"));
```

**XML**

```xml
<onException>
    <exception>com.acme.OrderException</exception>
    <retryWhile>
        <simple>${header.CamelRedeliveryCounter} &lt; 3 &amp;&amp; ${header.urgent} == true</simple>
    </retryWhile>
    <handled>
        <constant>true</constant>
    </handled>
    <setBody>
        <constant>Sorry</constant>
    </setBody>
</onException>
```

**YAML**

```yaml
- onException:
    exception:
      - com.acme.OrderException
    retryWhile:
      simple:
        expression: "${header.CamelRedeliveryCounter} < 3 && ${header.urgent} == true"
    handled:
      constant:
        expression: "true"
    steps:
      - setBody:
          expression:
            constant:
              expression: Sorry
```

This calls the step up to 3 times: the first call, and 2 more. For more complex conditions, call a bean, for example with `retryWhile(method("retryHandler"))`.

## Run Your Own Code

Two [processors](processor.md) can run around the attempts:

  
| Option | Runs | Good for |
| --- | --- | --- |
| `onExceptionOccurred` | Right after _each_ failure, also when there is no redelivery | Log or count the failures. An exception in this processor is logged, and ignored. |
| `onRedelivery` | After the delay, right before the next attempt | Change the message, for example to get a new token |

**Java**

```java
onException(IOException.class)
    .maximumRedeliveries(3)
    .onRedelivery(exchange -> exchange.getMessage()
        .setHeader("Authorization", tokens.renew()));
```

**XML**

```xml
<onException onRedeliveryRef="renewToken">
    <exception>java.io.IOException</exception>
    <redeliveryPolicy maximumRedeliveries="3"/>
</onException>
```

**YAML**

```yaml
- onException:
    exception:
      - java.io.IOException
    onRedeliveryRef: renewToken
    redeliveryPolicy:
      maximumRedeliveries: 3
```

In XML and YAML, `renewToken` is the name of a processor in the [registry](registry.md). Both options are also on the error handler.

## Do Not Block the Thread

During the delay, the thread of the route waits. When many messages fail at the same time, no thread is left for other messages. With `asyncDelayedRedelivery`, the thread is free for other work, and a thread of a pool goes on after the delay:

**Java**

```java
errorHandler(defaultErrorHandler()
    .maximumRedeliveries(5)
    .redeliveryDelay(10000)
    .asyncDelayedRedelivery());
```

**XML**

```xml
<routeConfiguration>
    <errorHandler>
        <defaultErrorHandler>
            <redeliveryPolicy maximumRedeliveries="5" redeliveryDelay="10000" asyncDelayedRedelivery="true"/>
        </defaultErrorHandler>
    </errorHandler>
</routeConfiguration>
```

**YAML**

```yaml
- errorHandler:
    defaultErrorHandler:
      redeliveryPolicy:
        maximumRedeliveries: 5
        redeliveryDelay: "10000"
        asyncDelayedRedelivery: true
```

To choose the pool, set `executorServiceRef` on the error handler to a [thread pool](threading-model.md) or a profile.

This option has no effect in a route with a transaction, as all its work must be in one thread.

## What Is Logged

By default, Camel logs an error with the stack trace when all attempts failed, and each attempt only at `DEBUG` level.

  
| Option | Default | Description |
| --- | --- | --- |
| `logRetryAttempted` | `true` | Whether to log each failed attempt. |
| `retryAttemptedLogLevel` | `DEBUG` | The level for it. |
| `retryAttemptedLogInterval` | 1 | Log only every so many attempts. |
| `logRetryStackTrace` | `false` | Whether to log the stack trace of each attempt. |
| `logExhausted` | `true` | Whether to log when all attempts failed. |
| `retriesExhaustedLogLevel` | `ERROR` | The level for it. |
| `logStackTrace` | `true` | Whether to log the stack trace then. |
| `logExhaustedMessageHistory` | `true` | Whether to log the steps that the message went through. |
| `logExhaustedMessageBody` | `false` | With the option above: also the body and the headers. They can have private data. |
| `logHandled` | `false` | Whether to log an exception that `onException` or a dead letter channel handles. |
| `logContinued` | `false` | The same for an exception that `onException` continues. |
| `logNewException` | `true` | Whether to log an exception that is thrown while another one is handled. |
| `exchangeFormatterRef` |  | A bean that writes the message history. |

To see that a server is away without a page of log lines for each message, log each attempt as a warning in one line, and the end without a stack trace:

**Java**

```java
errorHandler(defaultErrorHandler()
    .maximumRedeliveries(4)
    .useExponentialBackOff()
    .retryAttemptedLogLevel(LoggingLevel.WARN)
    .logStackTrace(false));
```

**XML**

```xml
<routeConfiguration>
  <errorHandler>
    <defaultErrorHandler>
      <redeliveryPolicy maximumRedeliveries="4" useExponentialBackOff="true"
                        retryAttemptedLogLevel="WARN" logStackTrace="false"/>
    </defaultErrorHandler>
  </errorHandler>
</routeConfiguration>
```

**YAML**

```yaml
- errorHandler:
    defaultErrorHandler:
      redeliveryPolicy:
        maximumRedeliveries: 4
        useExponentialBackOff: true
        retryAttemptedLogLevel: WARN
        logStackTrace: false
```

This gives a line for each attempt, and one when the last attempt failed. When nothing handles the exception, many consumers, such as `timer`, then log a warning of their own, with a stack trace. With an `onException` that handles it, or a dead letter channel, they do not.

## See Also

-   [Exception Clause](exception-clause.md), for what happens after the last attempt
    
-   [Error Handler](error-handler.md)
    
-   [Circuit Breaker](../components/4.22.x/eips/circuitBreaker-eip.md), to stop calling a system that is down
    
-   [Dead Letter Channel](../components/4.22.x/eips/dead-letter-channel.md), for messages that failed