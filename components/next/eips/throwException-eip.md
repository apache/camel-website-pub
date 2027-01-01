# Throw Exception

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Throw Exception makes the message fail. Use it when the route finds out that something is wrong, such as an order without a customer.

The [error handler](../../../manual/error-handler.md) then deals with the exception as with any other one: `onException`, redelivery and the dead letter queue all work. To end the route without an error, use [Stop](stop-eip.md).

## Example

A message with the word Bye goes to `mock:bye`, and fails there. Give the class of the exception, and a message, which can use the [Simple](../languages/simple-language.md) language:

**Java**

```java
from("direct:start")
    .choice()
        .when(simple("${body} contains 'Hello'")).to("mock:hello")
        .when(simple("${body} contains 'Bye'")).to("mock:bye").throwException(IllegalArgumentException.class, "Not allowed: ${body}")
        .otherwise().to("mock:other")
    .end()
.to("mock:result");
```

**XML**

In XML you specify the FQN class name via `exceptionType` and the `message` is the caused text to include in the exception.

```xml
    <route>
        <from uri="direct:start"/>
        <choice>
            <when>
                <simple>${body} contains 'Hello'</simple>
                <to uri="mock:hello"/>
            </when>
            <when>
                <simple>${body} contains 'Bye'</simple>
                <to uri="mock:bye"/>
                <throwException exceptionType="java.lang.IllegalArgumentException" message="Not Allowed"/>
            </when>
            <otherwise>
                <to uri="mock:other"/>
            </otherwise>
        </choice>
        <to uri="mock:result"/>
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
                    expression: "${body} contains 'Hello'"
                steps:
                  - to:
                      uri: mock:hello
              - expression:
                  simple:
                    expression: "${body} contains 'Bye'"
                steps:
                  - to:
                      uri: mock:bye
                  - throwException:
                      exceptionType: java.lang.IllegalArgumentException
                      message: "Not allowed: ${body}"
            otherwise:
              steps:
                - to:
                    uri: mock:other
        - to:
            uri: mock:result
```

### Exception instance or exception type

An exception instance, such as `throwException(new IllegalArgumentException("Not allowed"))` in Java, or a bean referred to with `ref`, is one object that every message fails with. So that it does not keep the exceptions of all the messages, the error handler and the EIPs do not add other exceptions to it as suppressed: the previous exception of the message (such as the one an `onException` translates) is not added, and an exception from a predicate of `onException` (such as `handled`), a `doFinally`, an `onCompletion`, a saga compensation, or the completion of the aggregation strategy of a Multicast, Recipient List or Split is logged instead.

To get a new exception for each message, give the exception type and the message instead, as `exceptionType` and `message` do in XML and YAML. The message supports the [Simple](../languages/simple-language.md) language, and the new exception has the previous exception of the message as suppressed:

```java
onException(IOException.class)
    .throwException(IllegalStateException.class, "Cannot process order ${header.orderId}");
```

## Options

The Throw Exception eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **message** | The message text for the exception to be thrown. Supports simple language expressions. |  | String |
| **exceptionType** | The fully qualified class name of the exception to throw. Used together with message. |  | String |
| **ref** | Reference to an existing exception instance to lookup from the registry and throw. |  | String |

## Message Body

The message body at each side of the Throw Exception EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Fails the exchange with the exception: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## See Also

-   [Validate](validate-eip.md), to fail when the message does not match a condition
    
-   [Stop](stop-eip.md), to end the route without an error
    
-   [Rollback](rollback-eip.md), to roll a transaction back
    
-   [Error Handling](../../../manual/error-handler.md), what happens with the exception