# Mapped Diagnostic Context (MDC)

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With many messages at the same time, the log lines of one message are mixed with those of the others. The _Mapped Diagnostic Context_ (MDC) of the logging framework puts values, such as the id of the order, on every log line, so you can search for them.

## Example

This route takes an order, sends a copy to another route with a [Wire Tap](../components/4.22.x/eips/wireTap-eip.md), and ships the order:

**Java**

```java
from("timer:orders?repeatCount=1")
    .routeId("orders")
    .setHeader("orderId", constant("ORD-1001"))
    .log("Received order")
    .wireTap("direct:audit")
    .to("direct:ship");

from("direct:ship")
    .routeId("ship")
    .log("Shipping order");

from("direct:audit")
    .routeId("audit")
    .log("Audit order");
```

**XML**

```xml
<routes>
  <route id="orders">
    <from uri="timer:orders?repeatCount=1"/>
    <setHeader name="orderId">
      <constant>ORD-1001</constant>
    </setHeader>
    <log message="Received order"/>
    <wireTap uri="direct:audit"/>
    <to uri="direct:ship"/>
  </route>
  <route id="ship">
    <from uri="direct:ship"/>
    <log message="Shipping order"/>
  </route>
  <route id="audit">
    <from uri="direct:audit"/>
    <log message="Audit order"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    id: orders
    from:
      uri: timer:orders
      parameters:
        repeatCount: 1
      steps:
        - setHeader:
            name: orderId
            expression:
              constant:
                expression: ORD-1001
        - log:
            message: Received order
        - wireTap:
            uri: direct:audit
        - to:
            uri: direct:ship
- route:
    id: ship
    from:
      uri: direct:ship
      steps:
        - log:
            message: Shipping order
- route:
    id: audit
    from:
      uri: direct:audit
      steps:
        - log:
            message: Audit order
```

Turn on MDC in `application.properties`, and name the header:

```properties
camel.mdc.enabled = true
camel.mdc.customExchangeHeaders = orderId
```

Use the values in the pattern of your logging framework. This is a `log4j2.properties` for Log4j:

```properties
appender.console.type = Console
appender.console.name = console
appender.console.layout.type = PatternLayout
appender.console.layout.pattern = %d{HH:mm:ss.SSS} %-5p [%X{camel.routeId}] [%X{camel.exchangeId}] [%X{orderId}] %m%n
rootLogger.level = INFO
rootLogger.appenderRef.console.ref = console
```

The order id is on every line, also in the other routes, and on the thread of the Wire Tap:

```text
04:46:06.124 INFO  [orders] [F25D7F2D991B15C-0000000000000000] [ORD-1001] Received order
04:46:06.128 INFO  [ship] [F25D7F2D991B15C-0000000000000000] [ORD-1001] Shipping order
04:46:06.128 INFO  [audit] [F25D7F2D991B15C-0000000000000001] [ORD-1001] Audit order
```

The Camel CLI finds the dependency by itself: `camel run orders.camel.yaml application.properties --logging-config-path=log4j2.properties`. In a Maven project, add `camel-mdc`, and with Spring Boot `camel-mdc-starter`.

## Which Log Lines Have the Values

 
| Log line | Values |
| --- | --- |
| The [Log](../components/4.22.x/eips/log-eip.md) EIP and the `log` component | Yes |
| A logger in your Java code, such as a bean or a [Processor](processor.md) that the route calls | Yes |
| The error of a failed message, _Failed delivery for …​_, with its message history | Yes |
| What Camel or a component logs outside the steps of a route, such as _Error processing exchange_ of a consumer | No |
| The start and the stop of the application | No |

Camel takes the values from the exchange, and puts them in the MDC again for each step. So they are also right after a change of the thread, such as with `seda`, a Wire Tap, or a component that answers on another thread. A value that you set with `org.slf4j.MDC.put(...)` in your own code belongs to the thread, and is not there on the next one.

## The Values That Camel Sets

With `camel.mdc.enabled = true`, the [camel-mdc](../components/4.22.x/others/mdc.md) component sets these values, when the exchange has them:

 
| MDC key | Value |
| --- | --- |
| `camel.breadcrumbId` | The breadcrumb id of the message, see [camel-mdc](../components/4.22.x/others/mdc.md) |
| `camel.exchangeId` | The id of the exchange |
| `camel.messageId` | The id of the message |
| `camel.correlationId` | The id of the exchange that this exchange was copied from, such as by the Splitter, Multicast or Wire Tap EIPs |
| `camel.routeId` | The id of the route being run |
| `camel.contextId` | The name of the CamelContext |
| `camel.threadId` | The name of the current thread |

Use these keys in the log pattern of your logging framework. For example, with Log4j 2, the exchange id is `%X{camel.exchangeId}`. Other logging frameworks have a similar syntax, see their documentation.

## Your Own Values

Set the value as a header or as an exchange property, and name it in one of the two options:

 
| Option | Use it for |
| --- | --- |
| `camel.mdc.customExchangeHeaders` | Headers that the message has already, such as a JMS or Kafka header, or the `orderId` of the example. Camel sends a header that you add to the next system too, for example as an HTTP header. |
| `camel.mdc.customExchangeProperties` | Values for the log only. An [exchange property](exchange.md) stays in Camel. Set it with the [Set Property](../components/4.22.x/eips/setProperty-eip.md) EIP. |
> **Warning**
> A value in the MDC can be on every log line of the message. Do not use a header with a password or personal data, and name the headers instead of using `*`, which also takes headers such as `Authorization`.

Both options take a comma-separated list of names. A name can have `*` as a wildcard, which stands for any characters (also none). A name matches the whole header or property name, not a part of it:

 
| Value | Puts in the MDC |
| --- | --- |
| `orderId,customerId` | The `orderId` and `customerId` headers |
| `CAMEL_HTTP_*` | The headers whose name has `CAMEL_HTTP_` followed by any characters, such as `CAMEL_HTTP_METHOD` |
| `*_ID` | The headers whose name ends with `_ID`, such as `MY_ID` but not `MY_ID_X` |
| `*order*` | The headers whose name contains `order`, such as `orderId` and `myorder` |
| `*` | All headers |

## Trace and span ids

To log the ids of the current trace and span, use a tracer of `camel-telemetry`, such as [OpenTelemetry 2](../components/4.22.x/others/opentelemetry2.md#_mdc_logging) or Micrometer Observability, together with `camel-mdc`:

```properties
camel.opentelemetry2.enabled = true
camel.opentelemetry2.traceHeadersInclusion = true
camel.mdc.enabled = true
camel.mdc.customExchangeHeaders = CAMEL_TRACE_ID,CAMEL_SPAN_ID
```

With `traceHeadersInclusion` the tracer writes the `CAMEL_TRACE_ID` and `CAMEL_SPAN_ID` headers, and `camel-mdc` puts them in the MDC. Use `%X{CAMEL_TRACE_ID}` and `%X{CAMEL_SPAN_ID}` in the log pattern.

The tracer also keeps the ids of the current span on the exchange. When the message has lost the headers, for example after `removeHeaders("*")` or in an `onException` that uses `useOriginalMessage`, `camel-mdc` uses the kept ids.

> **Note**
> As an alternative, the MDC instrumentation of the OpenTelemetry Java agent adds `trace_id` and `span_id` to the MDC, without these headers.

## Deprecated: legacy MDC logging

> **Note**
> This feature is deprecated. Use the [camel-mdc](../components/4.22.x/others/mdc.md) component instead, and do not enable both at the same time.

The legacy MDC logging is enabled on the `CamelContext`:

**Application Properties**

```properties
camel.main.useMdcLogging = true
```

**Java**

```java
CamelContext context = ...
context.setUseMDCLogging(true);
```

It includes `camel.breadcrumbId`, `camel.exchangeId`, `camel.messageId`, `camel.correlationId`, `camel.routeId`, `camel.stepId`, `camel.contextId` and `camel.transactionKey`. The deprecated tracers built on `camel-tracing`, such as `camel-opentelemetry`, then also add `trace_id` and `span_id`.

User values are set with the low level MDC API, such as `org.slf4j.MDC.put("myKey", "myValue")`. With asynchronous components, you may need to set `camel.main.mdcLoggingKeysPattern` so Camel copies these MDC values to the thread that continues the exchange.

The differences at a glance:

  
|  | `camel-mdc` | Legacy (`camel.main.useMdcLogging`) |
| --- | --- | --- |
| Status | Current | Deprecated |
| User values | Exchange headers and properties, selected by name or wildcard | `MDC.put` in your code |
| Asynchronous routing | The values travel with the exchange | Copied by `camel.main.mdcLoggingKeysPattern` |
| Trace and span ids | `CAMEL_TRACE_ID` and `CAMEL_SPAN_ID` from the `camel-telemetry` tracers | `trace_id` and `span_id` from the `camel-tracing` tracers |