# Tracing Messages

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Tracing shows each step that a message takes through the routes, with its body and headers at this step. Use it to see where a message goes wrong while you develop, or for a short time in production.

  
|  | What it does | Use it |
| --- | --- | --- |
| **Tracer** | Writes a line to the log for each step | when you read the log anyway |
| **Backlog Tracer** | Keeps the last steps in memory. It is what `camel trace`, the Camel TUI and Hawtio show. | when you look with a tool, or want to see the exceptions too |

For other questions, there is something better: [Error Registry](error-registry.md) for the messages that failed, and [OpenTelemetry](observability.md) to follow a message through more than one application, all the time.

> **Caution**
> The traces have the body and the headers of the messages, which can be personal data or passwords.

## With the Camel CLI

With `camel run`, both tracers are ready, but off. Turn tracing on, send a message, and look:

```bash
camel trace orders --action=start
camel trace orders --action=dump --compact
```

This message fails in the second route, as `ten` is not a number:

```text
       orders/*--> :  37 - Created
        orders/to1 :  38 - Exception (1ms)
      invoice/*--> :  39 - Routing to invoice
invoice/setHeader1 :  40 - Processed (0ms)
invoice/convertB.. :  41 - Exception (0ms)
      invoice/*<-- :  42 - Returning from invoice (1ms)
       orders/*<-- :  43 - Completed (exception) (2ms)
```

Without `--compact`, each step has the body, the headers and the exception. [Managing Integrations](camel-jbang-managing.md) shows how to filter the output, and how to save messages and send them again.

## Log each step

**Application Properties**

```properties
camel.main.tracing = true
```

**Java**

```java
context.setTracing(true);
```

Each step is a line at `INFO` level, with the arrow, the id of the route, the step, and the message. They are shortened here: the id of the exchange and the headers are in the line too.

```text
*--> [orders ] [from[timer:orders]   ] Exchange[BodyType: null]
     [orders ] [setBody[constant{t...] Exchange[BodyType: null]
     [orders ] [to[direct:invoice]   ] Exchange[BodyType: String, Body: ten]
---> [invoice] [from[direct:invoice] ] Exchange[BodyType: String, Body: ten]
     [invoice] [log                  ] Exchange[BodyType: String, Body: ten]
<--- [invoice] [from[direct:invoice] ] Exchange[BodyType: String, Body: ten]
*<-- [orders ] [from[timer:orders]   ] Exchange[BodyType: String, Body: ten]
```

The line shows the message **before** the step. An arrow with a star is where the message starts and ends. The log category is `org.apache.camel.Tracing`, or the source file and line, such as `orders.camel.yaml:9`, when [`camel.main.sourceLocationEnabled`](../components/4.22.x/others/main.md) is on, as with `camel run`.

### Wider columns

The format has the arrow, the id of the route, and the step. To see more of long names:

**Application Properties**

```properties
camel.main.tracingLoggingFormat = %-4.4s [%-30.30s] [%-50.50s]
```

**Java**

```java
context.setTracingLoggingFormat("%-4.4s [%-30.30s] [%-50.50s]");
```

The part with the message comes from a `DefaultExchangeFormatter`. Its [options](https://www.javadoc.io/doc/org.apache.camel/camel-support/latest/org/apache/camel/support/processor/DefaultExchangeFormatter.html) say what is shown.

### Long messages

A line shows at most 10,000 characters of the message. To change the limit:

```properties
camel.main.logDebugMaxChars = 500
```

With `-1`, the body is not logged. This is also the limit for the [Log](../components/4.22.x/log-component.md) component and the [error handler](error-handler.md).

## Keep messages for a tool

The Backlog Tracer keeps the last 100 steps, of all routes together:

**Application Properties**

```properties
camel.trace.enabled = true
```

**Java**

```java
context.setBacklogTracing(true);
```

This is how to read them:

 
| With | How |
| --- | --- |
| The Camel CLI or TUI | `camel trace`. An application that does not run with `camel run` needs the [CLI connector](../components/4.22.x/others/cli-connector.md). |
| HTTP | The [developer console](camel-console.md) `trace` |
| JMX | The MBean `type=tracer,name=BacklogTracer`. Its operations are [below](#BacklogTracer-Operations). |
| Java | See the next example |

```java
BacklogTracer tracer = context.getCamelContextExtension()
    .getContextPlugin(BacklogTracer.class);

for (var step : tracer.dumpTracedMessages("orders")) {
    LOG.info("{} {}", step.getToNode(), step.getMessageAsJSon());
}
```

> **Note**
> Reading removes the steps. When the Camel CLI connector is on the classpath, it reads them every second, so another reader finds nothing. To keep them, set `camel.trace.removeOnDump = false`.

## Trace only some messages

  
| To trace only | Tracer | Backlog Tracer |
| --- | --- | --- |
| Some routes or steps, by id. Separate more with a comma; `*` is a wildcard. | `camel.main.tracingPattern = invoice*` | `camel.trace.tracePattern = invoice*` |
| Some messages | \- | `camel.trace.traceFilter = ${header.orderId} == 42` |
| Routes from templates and Kamelets too | `camel.main.tracingTemplates = true` | `camel.trace.traceTemplates = true` |

The filter is in the [Simple](../components/4.22.x/languages/simple-language.md) language, and is evaluated before each step. For the filter above, the steps before the one that sets the header `orderId` are not in the trace. For another language, start with its name, such as `jq:.total > 100`.

## Turn it on while the application runs

A tracer that is off costs nothing, but cannot be turned on later. When it is on _standby_, it can. The `dev` [profile](profiles.md) does this for both tracers. For another profile:

```properties
camel.trace.standby = true
camel.main.tracingStandby = true
```

Then turn on the Backlog Tracer with `camel trace --action=start`. For both, there is the attribute `Enabled` of the MBeans `BacklogTracer` and `DefaultTracer` in JMX. This turns on the Tracer in Java:

```java
context.getTracer().setEnabled(true);
```

Turn it off again when you are done: each step of each message is copied or logged, which makes the routes slower.

## Slow the routes down

A route can be too fast to follow in the log. The delayer waits a fixed time before each step, which is handy in a demo, or while you trace a route. Do not use it in production: to delay messages there, use the [Delay](../components/4.22.x/eips/delay-eip.md) EIP.

This route waits 200 milliseconds before each step:

**Java**

```java
from("direct:start").delayer(200)
    .to("mock:result");
```

**XML**

```xml
<route delayer="200">
    <from uri="direct:start"/>
    <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    delayer: "200"
    from:
      uri: direct:start
      steps:
        - to:
            uri: mock:result
```

To delay all the routes, use `camelContext.setDelayer(200)` in Java. The `delayer` of a route overrides it.

## Bodies that are streams

Some bodies can only be read once, such as the body of an HTTP request. [Stream caching](stream-caching.md), which is on by default, makes them readable again, so they are in the trace too.

When stream caching is off, the Backlog Tracer leaves such a body out. With `camel.trace.bodyIncludeStreams = true` it reads the body, and the route may find it empty.

Stream caching is only for the body. Do not put an `InputStream` in a header: use text or `byte[]`.

## Options of the Backlog Tracer

  
| Option | Default | Description |
| --- | --- | --- |
| `camel.trace.enabled` | `false` | Keep the steps of the messages in memory. |
| `camel.trace.standby` | `false` | Make the tracer ready, so it can be enabled while the application runs. |
| `camel.trace.backlogSize` | `100` | How many steps to keep, from 1 to 1000. Older steps are dropped. |
| `camel.trace.removeOnDump` | `true` | Remove the steps that were read. |
| `camel.trace.tracePattern` |  | Only the routes and steps with this id. More than one with a comma, and `*` as wildcard. |
| `camel.trace.traceFilter` |  | Only when this predicate is true, in Simple or with the name of another language as prefix. |
| `camel.trace.traceRests` | `true` | Trace the routes of the Rest DSL. |
| `camel.trace.traceTemplates` | `false` | Trace the routes of route templates and Kamelets. |
| `camel.trace.bodyMaxChars` | `32768` | Clip a longer body. `0` is no limit, and `-1` leaves the body out. |
| `camel.trace.bodyIncludeStreams` | `false` | Include bodies that are streams also when stream caching is off. |
| `camel.trace.bodyIncludeFiles` | `true` | Include the content of files, which must be read for it. |
| `camel.trace.includeExchangeProperties` | `true` | Include the exchange properties. |
| `camel.trace.includeExchangeVariables` | `true` | Include the variables. |
| `camel.trace.includeAttachments` | `true` | Include the name, type and headers of [attachments](../components/4.22.x/others/attachments.md), and not their data. |
| `camel.trace.includeException` | `true` | Include the exception of a step that failed. |

## JMX operations of the Backlog Tracer

 
| Operation | Description |
| --- | --- |
| `dumpAllTracedMessages` | All steps |
| `dumpTracedMessages(id)` | The steps of a route or of one step, by its id |
| `dumpAllTracedMessagesAsXml`, `dumpTracedMessagesAsXml(id)` | The same as XML |
| `dumpAllTracedMessagesAsJSon`, `dumpTracedMessagesAsJSon(id)` | The same as JSON |
| `getQueueSize` | How many steps are in memory |
| `getTraceCounter`, `resetTraceCounter` | How many steps were traced so far, and start to count again |

## See also

-   [Troubleshooting](troubleshooting.md), from an error or a symptom to the cause
    
-   [Backlog Debugger](backlog-debugger.md), to stop at a step and change the message
    
-   [Message Size](message-size.md)