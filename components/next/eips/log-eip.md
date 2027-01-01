# Logger

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Writes a line to the log of the application, to see what a route does.

## Example

The message is in the [Simple](../languages/simple-language.md) language, so it can have values of the message in it:

**Java**

```java
from("file:inbox").routeId("orders")
    .log("Got the file ${header.CamelFileName}")
    .to("direct:order");
```

**XML**

```xml
<route id="orders">
  <from uri="file:inbox"/>
  <log message="Got the file ${header.CamelFileName}"/>
  <to uri="direct:order"/>
</route>
```

**YAML**

```yaml
- route:
    id: orders
    from:
      uri: file:inbox
      steps:
        - log:
            message: "Got the file ${header.CamelFileName}"
        - to:
            uri: direct:order
```

The line in the log has the name of the logger, and the message:

```text
INFO orders : Got the file pen.txt
```

When the message has a stream as its body, `${body}` in the log reads it. This is fine, because [Stream Caching](../../../manual/stream-caching.md) is on by default, and the next steps can read it again.

## Which One to Use

 
| Use | When |
| --- | --- |
| Log, this page | You want one line with your own text |
| The [log](../log-component.md) component, `to("log:orders")` | You want to see the whole message, with options for what to show, or a count of the messages per second |
| `log("${logExchange}")` | The same as the component, without options |
| [Tracer](../../../manual/tracer.md) | You want to see each step that a message goes through, without a change of the route |
| [Message History](message-history.md) | You want to see these steps only when a message fails |

## The Level and the Name

The level is `INFO`. The name is the id of the route, or the file and the line when [source location](message-history.md#_enabling_source_location_information) is on, as it is with the Camel CLI. To set them:

**Java**

```java
from("direct:start")
    .log(LoggingLevel.DEBUG, "com.acme.orders", "Order ${header.orderId}")
    .to("direct:order");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <log message="Order ${header.orderId}" loggingLevel="DEBUG" logName="com.acme.orders"/>
  <to uri="direct:order"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - log:
            message: "Order ${header.orderId}"
            loggingLevel: DEBUG
            logName: com.acme.orders
        - to:
            uri: direct:order
```

To use one name for all routes:

```properties
camel.main.logName = com.acme.orders
```

> **Tip**
> You do not see the line? The name does not start with `org.apache.camel`, so a level for `org.apache.camel` does not count for it. When the level of the root logger is `WARN`, set `INFO` for the id of your route, or for the name that you gave.

## Another Language Than Simple

Set `camel.main.logLanguage=groovy`, for example. Then all messages of the Log EIP are Groovy scripts, such as `"Order: ${body.id}"` with the quotes.

## Passwords in the Log

Do not log what is secret, such as the whole body of a login. As a safety net, Camel can replace the values of known names, such as `password`, `accessToken` or `apiKey`, with `xxxxx`. This is off by default. Turn it on for all routes, and add names of your own:

```properties
camel.main.logMask = true
camel.main.additionalSensitiveKeywords = pin,customerNumber
```

Or for one route:

**Java**

```java
from("direct:start").logMask()
    .log("Processing ${id}")
    .to("direct:order");
```

**XML**

```xml
<route logMask="true">
    <from uri="direct:start"/>
    <log message="Processing ${id}"/>
    <to uri="direct:order"/>
</route>
```

**YAML**

```yaml
- route:
    logMask: true
    from:
      uri: direct:start
      steps:
        - log:
            message: "Processing ${id}"
        - to:
            uri: direct:order
```

The values are found in JSON fields, XML elements and `key=value` pairs, anywhere in the text.

It is also for the [log](../log-component.md) component. Passwords in URIs, such as `https://user:password@host`, and private keys are masked too.

For your own rules, put a `MaskingFormatter` with the name `CamelCustomLogMask` into the [Registry](../../../manual/registry.md).

## Use Your Own Logger

`logger` is the name of a bean of the type `org.slf4j.Logger`. When the [Registry](../../../manual/registry.md) has exactly one such bean, Camel uses it for all Log EIPs without a `logger`.

## Options

The Logger eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **message** | **Required** The log message to output. Supports simple language expressions. |  | String |
| **loggingLevel** | 
Sets the logging level to use for the log message. Available levels: TRACE, DEBUG, INFO, WARN, ERROR, OFF.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | INFO | LoggingLevel |
| **logName** | The logger name to use. By default the route id is used. |  | String |
| **marker** | An optional SLF4J marker to use with the log statement. |  | String |
| **logger** | Reference to a custom SLF4J logger instance to use. |  | Logger |
| **logLanguage** | The language to use for evaluating the log message, such as simple or groovy. |  | String |

## Message Body

The message body at each side of the Logger EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Logs the message: the body stays as it was, also when the message logs it. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).