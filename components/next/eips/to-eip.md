# To

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The To EIP sends the message to an [endpoint](../../../manual/endpoint.md), such as a queue, a web service or another route. It is the EIP that you will use most. Its endpoint is always the same. When it depends on the message, use [To D](toD-eip.md).

## Example

This route reads files from a folder, and sends each one to a queue of [JMS](../jms-component.md):

**Java**

```java
from("file:messages/foo")
    .to("jms:queue:foo");
```

**XML**

```xml
<route>
  <from uri="file:messages/foo"/>
  <to uri="jms:queue:foo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:messages/foo
      steps:
        - to:
            uri: jms:queue:foo
```

## What Happens with the Message

Some endpoints give an answer, such as a web service, a database query or a `direct:` route. The answer becomes the message: its body replaces the body of the message. Other endpoints only take the message, such as a file or a queue. The message then stays as it is.

When the endpoint fails, the message does not go to the next step. The [error handler](../../../manual/error-handler.md) of the route handles it.

To keep the body, store the answer in a [variable](../../../manual/variables.md) with `variableReceive`:

**Java**

```java
from("direct:order")
    .toV("http:stock.acme.com/count", null, "stock")
    .log("Order ${body}, in stock: ${variable.stock}");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <to uri="http:stock.acme.com/count" variableReceive="stock"/>
  <log message="Order ${body}, in stock: ${variable.stock}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: http:stock.acme.com/count
            variableReceive: stock
        - log:
            message: "Order ${body}, in stock: ${variable.stock}"
```

Queues can work in both ways. See [Request Reply](requestReply-eip.md) for how to wait for an answer, or not to wait for one.

## To, To D or Recipient List

 
| Use | When |
| --- | --- |
| To | The endpoint is always the same. This is the normal case, and the fastest. |
| [To D](toD-eip.md) | The endpoint depends on the message, such as a queue for each region |
| [Recipient List](recipientList-eip.md) | The message goes to several endpoints, and the message says which ones |

## An Expression in the URI

A mistake that is easy to make: `to` does not evaluate a [Simple](../languages/simple-language.md) expression in the URI. This route sends every message to one template, whose name is the text `${header.template}.ftl`:

_This does not work_

```java
.to("freemarker:invoices/${header.template}.ftl")
```

Camel logs a warning when the route starts:

```text
The to in route route1 sends to
freemarker:invoices/${header.template}.ftl, whose uri has the expression
${header.template}: a to resolves its endpoint once, when the route is
created, so the expression is not evaluated for each message, and every
message goes to the endpoint named by its text. Use toD to compute the
endpoint uri for each message.
```

Use `toD` for it:

**Java**

```java
from("direct:invoice")
    .toD("freemarker:invoices/${header.template}.ftl")
    .to("jms:queue:invoices");
```

**XML**

```xml
<route>
  <from uri="direct:invoice"/>
  <toD uri="freemarker:invoices/${header.template}.ftl"/>
  <to uri="jms:queue:invoices"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:invoice
      steps:
        - toD:
            uri: "freemarker:invoices/${header.template}.ftl"
        - to:
            uri: jms:queue:invoices
```

A few components evaluate expressions themselves, so `to` is right for them: the `:#${...}` parameters of [SQL](../sql-component.md), the script of the [Language](../language-component.md) component, and the path of [SQL Stored Procedure](../sql-stored-component.md), [AWS S3](../aws2-s3-component.md) and [Micrometer](../micrometer-component.md).

> **Note**
> Camel only warns for an expression in the path of the URI, not for one in the options after the `?`.

## A URI from Parts

In Java, `toF` fills values into the URI when the route is created, as `String.format` does:

_Java-only: a URI with values_

```java
.toF("jms:queue:%s?timeToLive=%d", queueName, 60000)
```

In all DSLs, use [property placeholders](../../../manual/using-propertyplaceholder.md) such as `{{orders.queue}}` for values from the configuration.

## Options

The To eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **variableSend** | To use a variable as the source for the message body to send. This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The headers of the current message are still used. |  | String |
| **variableReceive** | To use a variable to store the received message body (only body, not headers). This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The received body is stored only in this variable, and not on the current message. |  | String |
| **uri** | **Required** The uri of the endpoint to send to. |  | String |
| **pattern** | 
Sets the optional ExchangePattern to use. If not specified the default exchange pattern is used.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |

## Message Body

The message body at each side of the To EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | what the producer of its endpoint sends | 
With variableSend the variable is sent, and the body is not read.

-   With `variableSend` set: `any`
    





 |
| **EIP output** | what the producer of its endpoint leaves | 

What the producer of the endpoint leaves. With variableReceive the reply goes into the variable, and the body stays as it was.

-   With `variableReceive` set: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The To eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelToEndpoint** | Endpoint URI where this Exchange is being sent to. |  | String |