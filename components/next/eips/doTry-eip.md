# Do Try

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Catch an exception in the middle of a route, as `try`, `catch` and `finally` do in Java. Use it when only some steps need it. To handle errors for a whole route or for all routes, use [onException](../../../manual/exception-clause.md).

## Example

The route asks a shop for a price. When that fails, it takes a default price, and goes on:

**Java**

```java
from("direct:price")
    .doTry()
        .to("http:localhost:8085/price")
        .log("Price from the shop: ${body}")
    .doCatch(HttpOperationFailedException.class, IOException.class)
        .log("No price: ${exception.message}")
        .setBody(constant("9.95"))
    .doFinally()
        .log("Done with ${body}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:price"/>
  <doTry>
    <to uri="http:localhost:8085/price"/>
    <log message="Price from the shop: ${body}"/>
    <doCatch>
      <exception>org.apache.camel.http.base.HttpOperationFailedException</exception>
      <exception>java.io.IOException</exception>
      <log message="No price: ${exception.message}"/>
      <setBody>
        <constant>9.95</constant>
      </setBody>
    </doCatch>
    <doFinally>
      <log message="Done with ${body}"/>
    </doFinally>
  </doTry>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - doTry:
            steps:
              - to:
                  uri: http:localhost:8085/price
              - log:
                  message: "Price from the shop: ${body}"
              - doCatch:
                  exception:
                    - org.apache.camel.http.base.HttpOperationFailedException
                    - java.io.IOException
                  steps:
                    - log:
                        message: "No price: ${exception.message}"
                    - setBody:
                        expression:
                          constant:
                            expression: "9.95"
              - doFinally:
                  steps:
                    - log:
                        message: "Done with ${body}"
```

When the shop is down, the log has these lines, and the body is `9.95` after the block:

```text
No price: Connect to http://localhost:8085 failed: Connection refused (connect failed)
Done with 9.95
```

The route, drawn by Camel:

![Diagram: from direct:price to a doTry with three columns: the HTTP call and a log below each other, doCatch with a log and setBody, and doFinally with a log](_images/eip/route-doTry.png)

-   `doCatch` runs when a step in `doTry` fails with one of its exceptions. The steps of `doTry` after the one that failed do not run.
    
-   `doFinally` runs in both cases.
    
-   There must be a `doCatch` or a `doFinally`. Otherwise, the route does not start.
    

> **Warning**
> `onException`+, redelivery and the dead letter queue are **not** used for the steps in the block, also when no +`doCatch` catches the exception.

## Which doCatch Runs

Camel looks at each `doCatch` in the order of the route, and takes the first one that matches the exception **or one of its causes**. So put the special ones first, and `java.lang.Exception` last.

For example, a `RuntimeCamelException` that was caused by an `IOException` runs a `doCatch` for `IOException`, when this one comes before the `doCatch` for `RuntimeCamelException`. This is not as in `onException`, which takes the closest one of all.

In the `doCatch`, you have:

 
| To get | Use |
| --- | --- |
| The message of the exception | `${exception.message}` |
| The exception itself | `${exception}`, or the exchange property `CamelExceptionCaught` (`Exchange.EXCEPTION_CAUGHT`) |
| The body as it was when the step failed | `${body}` |
| The body from before the block | Keep it first: see [below](#_the_message_in_docatch_and_dofinally) |

### With a Condition

With `onWhen`, a `doCatch` runs only when the [predicate](../../../manual/predicate.md) is true. Here, the first one is for a product that the shop does not know, and the second one is for all other errors:

**Java**

```java
from("direct:price")
    .doTry()
        .to("http:localhost:8085/price")
    .doCatch(HttpOperationFailedException.class)
        .onWhen(simple("${exception.statusCode} == 404"))
        .setBody(constant("unknown product"))
    .doCatch(Exception.class)
        .setBody(constant("9.95"))
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:price"/>
  <doTry>
    <to uri="http:localhost:8085/price"/>
    <doCatch>
      <exception>org.apache.camel.http.base.HttpOperationFailedException</exception>
      <onWhen>
        <simple>${exception.statusCode} == 404</simple>
      </onWhen>
      <setBody>
        <constant>unknown product</constant>
      </setBody>
    </doCatch>
    <doCatch>
      <exception>java.lang.Exception</exception>
      <setBody>
        <constant>9.95</constant>
      </setBody>
    </doCatch>
  </doTry>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:price
      steps:
        - doTry:
            steps:
              - to:
                  uri: http:localhost:8085/price
              - doCatch:
                  exception:
                    - org.apache.camel.http.base.HttpOperationFailedException
                  onWhen:
                    expression:
                      simple:
                        expression: "${exception.statusCode} == 404"
                  steps:
                    - setBody:
                        expression:
                          constant:
                            expression: unknown product
              - doCatch:
                  exception:
                    - java.lang.Exception
                  steps:
                    - setBody:
                        expression:
                          constant:
                            expression: "9.95"
```

## Get the Original Message Back

`doCatch` and `doFinally` get the message as the steps before the error left it. When a step after an `unmarshal` fails, the body is the object, and not the JSON text that came in. To have the text again, keep it in a variable:

**Java**

```java
from("direct:orders")
    .setVariable("original", body())
    .doTry()
        .unmarshal().json()
        .to("bean:orderService")
    .doCatch(Exception.class)
        .setBody(variable("original"))
        .to("file:failed")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <setVariable name="original">
    <simple>${body}</simple>
  </setVariable>
  <doTry>
    <unmarshal>
      <json/>
    </unmarshal>
    <to uri="bean:orderService"/>
    <doCatch>
      <exception>java.lang.Exception</exception>
      <setBody>
        <variable>original</variable>
      </setBody>
      <to uri="file:failed"/>
    </doCatch>
  </doTry>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - setVariable:
            name: original
            expression:
              simple:
                expression: "${body}"
        - doTry:
            steps:
              - unmarshal:
                  json: {}
              - to:
                  uri: bean:orderService
              - doCatch:
                  exception:
                    - java.lang.Exception
                  steps:
                    - setBody:
                        expression:
                          variable:
                            expression: original
                    - to:
                        uri: file:failed
```

For files, there is an easier way: do not catch the exception, and let the option `moveFailed` of the [File](../file-component.md) component move the original file.

## When Nobody Catches It

 
| What happens | The result |
| --- | --- |
| No `doCatch` matches, or a `doCatch` throws an exception | `doFinally` runs, and then the exchange fails. The error handler of the route does not see it. When another route called this one, the error handler of the **calling** route handles it. |
| `doFinally` throws an exception too | The first exception stays. The second one is added to it as a suppressed exception. |
| A route that the block calls fails, such as with `direct` | This route uses its own error handler first, with its redelivery. `doCatch` gets the exception after that. |

So to try a step again before `doCatch` runs, put it in a route of its own. See [Catch the Error of a Called Route](../../../manual/error-handler.md#_catch_the_error_of_a_called_route).

### Stop and Rollback

-   [Stop](stop-eip.md) in a `doTry` or `doCatch` ends the message at once. `doFinally` does **not** run.
    
-   A [Rollback](rollback-eip.md) in the block can be caught, and the `doCatch` runs. But the exchange still fails after the block.
    

## The End of the Block in Java

In Java, the block ends with `end()`, after the last `doCatch` or the `doFinally`. All steps after it run in both cases, unless the exchange failed.

A `doTry` in another `doTry` needs more care, as Java does not look at the indentation. Use `endDoTry()` two times: the first one ends the `doCatch`, and the second one the inner `doTry`:

_Java-only: a doTry in another doTry_

```java
from("direct:start")
    .doTry()
        .doTry()
            .to("direct:a")
        .doCatch(Exception.class)
            .to("direct:b")
        .endDoTry()
    .endDoTry()
    .doCatch(Exception.class)
        .log("outer catch")
    .end();
```

Without them, both `doCatch` are for the inner `doTry`. The outer one then has none, and the route does not start. It is often easier to read when the inner block is in a route of its own, called with `direct`. XML and YAML do not have this problem.

## Options

The Do Try eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **outputs** | **Required** |  | List |
| **doCatch** | Catches exceptions as part of a try, catch, finally block. |  | List |
| **doFinally** | Path traversed when a try, catch, finally block exits. |  | FinallyDefinition |

## Message Body

The message body at each side of the Do Try EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What its steps end with, or what the doCatch that handled the exception ends with. |
| **Steps** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## See Also

-   [Exception Clause](../../../manual/exception-clause.md), to handle errors of a whole route or of all routes
    
-   [Error Handler](../../../manual/error-handler.md), with redelivery
    
-   [Dead Letter Channel](dead-letter-channel.md), to keep the messages that fail
    
-   [Circuit Breaker](circuitBreaker-eip.md), for a service that is down for a longer time