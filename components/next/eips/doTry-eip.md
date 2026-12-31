# Do Try

Do Try handles errors in one place of a route, as `try`, `catch` and `finally` do in Java. To handle errors for a whole route or for all routes, use `onException` and the [error handler](../../../manual/error-handler.md).

The names begin with `do`, as Java does not allow the others:

-   `doTry`
    
-   `doCatch`
    
-   `doFinally`
    
-   `end` to end the block in Java DSL
    

> **Important**
> For the steps in the block, the [error handler](../../../manual/error-handler.md) is not in use: no `onException`, no redelivery, and no dead letter queue.

## Using doTry …​ doCatch …​ doFinally

This route has all of them. For an `IOException` or `IllegalStateException`, the message goes to `mock:catch`. In every case, it goes to `mock:finally`:

**Java**

```java
from("direct:start")
    .doTry()
        .process(new ProcessorFail())
        .to("mock:result")
    .doCatch(IOException.class, IllegalStateException.class)
        .to("mock:catch")
    .doFinally()
        .to("mock:finally")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <doTry>
    <process ref="processorFail"/>
    <to uri="mock:result"/>
    <doCatch>
      <exception>java.io.IOException</exception>
      <exception>java.lang.IllegalStateException</exception>
      <to uri="mock:catch"/>
    </doCatch>
    <doFinally>
       <to uri="mock:finally"/>
    </doFinally>
  </doTry>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - doTry:
            steps:
              - process:
                  ref: processorFail
              - to:
                  uri: mock:result
              - doCatch:
                  exception:
                    - java.io.IOException
                    - java.lang.IllegalStateException
                  steps:
                    - to:
                        uri: mock:catch
              - doFinally:
                  steps:
                    - to:
                        uri: mock:finally
```

The route above, drawn by Camel:

![Diagram: from direct:start to a doTry with three columns: the process step and mock:result below each other, doCatch with mock:catch, and doFinally with mock:finally](_images/eip/route-doTry.png)

### Using onWhen with doCatch

A `doCatch` can have a [predicate](../../../manual/predicate.md), and is then only used when it is `true`. In this example, the first `doCatch` is only for an exception with the word **Damn** in its message.

**Java**

```java
from("direct:start")
    .doTry()
        .process(new ProcessorFail())
        .to("mock:result")
    .doCatch(IOException.class, IllegalStateException.class)
        .onWhen(exceptionMessage().contains("Damn"))
        .to("mock:catch")
    .doCatch(CamelExchangeException.class)
        .to("mock:catchCamel")
    .doFinally()
        .to("mock:finally")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <doTry>
    <process ref="processorFail"/>
    <to uri="mock:result"/>
    <doCatch>
      <exception>java.io.IOException</exception>
      <exception>java.lang.IllegalStateException</exception>
      <onWhen>
        <simple>${exception.message} contains 'Damn'</simple>
      </onWhen>
      <to uri="mock:catch"/>
    </doCatch>
    <doCatch>
      <exception>org.apache.camel.CamelExchangeException</exception>
      <to uri="mock:catchCamel"/>
    </doCatch>
    <doFinally>
       <to uri="mock:finally"/>
    </doFinally>
  </doTry>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - doTry:
            steps:
              - process:
                  ref: processorFail
              - to:
                  uri: mock:result
              - doCatch:
                  exception:
                    - java.io.IOException
                    - java.lang.IllegalStateException
                  onWhen:
                    expression:
                      simple:
                        expression: "${exception.message} contains 'Damn'"
                  steps:
                    - to:
                        uri: mock:catch
              - doCatch:
                  exception:
                    - org.apache.camel.CamelExchangeException
                  steps:
                    - to:
                        uri: mock:catchCamel
              - doFinally:
                  steps:
                    - to:
                        uri: mock:finally
```

### Use end() to end the block

When using Java DSL you must use `end()` to indicate where the try …​ catch …​ finally block ends. If the route has a `doFinally`, then the `end()` should be at the end of the finally block. If there is no `doFinally`, then the `end()` should be at the end of the last `doCatch`.

> **Tip**
> Instead of `end()` you can use `endDoTry()` to end and _return back_ to the try …​ catch scope.

A `doTry` must have one or more `doCatch` or `doFinally` blocks, otherwise the route fails to start.

### How doCatch matches an exception

The `doCatch` blocks are tried in the order they are defined, and the first `doCatch` that matches is used (the same as in Java). For each `doCatch`, the exception and its causes are matched (starting from the root cause and going upwards to the thrown exception), and the `onWhen` predicate (if any) must also be true.

This is different from `onException` (which selects the closest matching exception type across all its clauses). For example, if a `doCatch(IOException.class)` is defined before a `doCatch(RuntimeCamelException.class)`, then a `RuntimeCamelException` caused by an `IOException` is caught by the `doCatch(IOException.class)` block.

The `Exchange.EXCEPTION_CAUGHT` exchange property contains the thrown exception (and not the cause that matched).

### The message in doCatch and doFinally

The `doCatch` and `doFinally` blocks continue with the same exchange, and the message is as the steps of the `doTry` left it when the exception was thrown. For example, when a step after an `unmarshal` fails, the body is the unmarshalled object, not the original data. To use the original data in the `doCatch`, keep it in a variable before, such as with `setVariable("original", body())`, and set it back with `setBody(variable("original"))`. With a file consumer, you can also leave the exception unhandled (not caught by a `doCatch`), and let the `moveFailed` option of the consumer move the original file.

### Exceptions that are not caught

An exception that is not caught by any `doCatch` (or an exception that is thrown in a `doCatch` or `doFinally` block) is not handled by the route error handler: `onException`, redelivery and the dead letter channel are not in use for the steps of a `doTry …​ doCatch …​ doFinally` block. The exception is thrown from the `doTry`, and the exchange fails. When the route was called from another route, such as with `direct`, the error handler of the calling route deals with the exception, as if it failed in the calling route; see [Error handling across routes](../../../manual/error-handler.md#_error_handling_across_routes).

If an exception is thrown in the `doFinally` block while an exception from the `doTry` (or `doCatch`) block is still not handled, then the original exception is kept and the exception from the `doFinally` block is added as a suppressed exception.

### Stopping inside doTry

Using `stop()` inside the `doTry` or `doCatch` block stops routing the message, and the `doFinally` block is not executed.

A `doCatch` for the `RollbackExchangeException` of a [Rollback](rollback-eip.md) runs its steps, but the rollback stays: after the block, the exchange fails with this exception.

### Nested doTry …​ doCatch

When nesting `doTry …​ doCatch` from an outer `doTry …​ doCatch` EIP, pay extra attention when using Java DSL as the Java programming language is not _indent aware_ so you may write code that is indented in a way where you think a catch block is associated with the other doTry, but it is not.

Given the following Java DSL:

```java
from("direct:test")
    .doTry().
        doTry().
            throwException(new IllegalArgumentException("Forced by me"))
        .doCatch(Exception.class)
            .log("docatch 1")
            .throwException(new IllegalArgumentException("Second forced by me"))
    .doCatch(Exception.class)
        .log("docatch 2")
    .end();
```

Both `docatch 1` and `docatch 2` are in the inner `doTry`, and the outer `doTry` has no catch blocks (and the route fails to start, as a `doTry` must have one or more `doCatch` or `doFinally` blocks). Use `endDoTry()` to end the blocks correctly:

```java
from("direct:test")
    .doTry().
        doTry().
            throwException(new IllegalArgumentException("Forced by me"))
        .doCatch(Exception.class)
            .log("docatch 1")
            .throwException(new IllegalArgumentException("Second forced by me"))
         .endDoTry() // end this doCatch block
     .endDoTry() // end the inner doTry
    .doCatch(Exception.class)
        .log("docatch 2")
    .end();
```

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