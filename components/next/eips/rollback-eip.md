# Rollback

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Rollback stops the message, and tells the transaction to roll back. Use it in a route with [transactions](transactional-client.md), when the route finds out by itself that the message must not be processed. When a step fails with an exception, the transaction rolls back anyway, and you do not need this EIP.

 
| Use | What happens |
| --- | --- |
| `rollback("message")` | The exchange fails with a `RollbackExchangeException` with your message. The transaction rolls back. |
| `markRollbackOnly()` | The exchange stops without an exception. The transaction rolls back. |
| `markRollbackOnlyLast()` | The same, but with a transaction in a transaction, only the inner one rolls back. See [Transactional Client](transactional-client.md). |

In all three cases, the next steps do not run, also not those of a route that calls this one with [Direct](../direct-component.md).

## Example

A message with the word error rolls back:

**Java**

```java
from("direct:start")
    .choice().when(body().contains("error"))
        .rollback("That does not work")
    .otherwise()
        .to("direct:continue");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <choice>
        <when>
            <simple>${body} contains 'error'</simple>
            <rollback message="That does not work"/>
        </when>
        <otherwise>
            <to uri="direct:continue"/>
        </otherwise>
    </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} contains 'error'"
                steps:
                  - rollback:
                      message: That does not work
            otherwise:
              steps:
                - to:
                    uri: direct:continue
```

The exchange fails with the exception `RollbackExchangeException: That does not work`.

## Rolling Back Without an Exception

With `markRollbackOnly`, there is no exception, so nothing is logged as an error, and the caller of the route does not get one:

**Java**

```java
from("direct:start")
    .choice().when(body().contains("error"))
        .markRollbackOnly()
    .otherwise()
        .to("direct:continue");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <choice>
        <when>
            <simple>${body} contains 'error'</simple>
            <rollback markRollbackOnly="true"/>
        </when>
        <otherwise>
            <to uri="direct:continue"/>
        </otherwise>
    </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} contains 'error'"
                steps:
                  - rollback:
                      markRollbackOnly: true
            otherwise:
              steps:
                - to:
                    uri: direct:continue
```

## Rollback in Do Try

In a [Do Try](doTry-eip.md), a `doCatch` for `RollbackExchangeException` runs its steps, but it does not undo the rollback: after the block, the exchange fails with the same exception.

## Options

The Rollback eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **message** | The message to set on the exception when rolling back. |  | String |
| **markRollbackOnly** | If enabled then only the current transaction is marked for rollback. No exception is thrown and the route continues to execute. | false | Boolean |
| **markRollbackOnlyLast** | If enabled then only the last sub-transaction (from the last transacted EIP) is marked for rollback. This allows partial rollbacks in nested transaction scenarios. | false | Boolean |

## Message Body

The message body at each side of the Rollback EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Marks the exchange for rollback: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## See Also

-   [Transactional Client](transactional-client.md), the guide for transactions
    
-   [Throw Exception](throwException-eip.md), to fail with an exception of your own
    
-   [Stop](stop-eip.md), to end the route without an error