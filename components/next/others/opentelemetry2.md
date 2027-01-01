# Opentelemetry2

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 4.11**

This module is an implementation of the common `camel-telemetry` interface based on [OpenTelemetry](https://opentelemetry.io/) technology.

It is named `camel-opentelemetry2` to differentiate it from the existing `camel-opentelemetry` component, which is based on an older Camel tracing specification. We recommend using this new component for future projects and migrating existing applications from `camel-opentelemetry`, as this component will likely become the default in a future version of Camel.

> **Note**
> This component addresses inconsistencies found in the original `camel-opentelemetry` component and offers a more robust implementation.

## Configuration

The configuration properties for the OpenTelemetry2 tracer are:

  
| Option | Default | Description |
| --- | --- | --- |
| `enabled` | false | Turn the tracing on/off. |
| `traceProcessors` | false | Trace inner custom processors (i.e., any `process` configured in the route). When disabled, custom processors are not visible from the OpenTelemetry perspective and have no active span or context. |
| `disableCoreProcessors` | false | Disable any inner core processors (any core DSL processor provided in the route, for example `bean`, `log`, …​). |
| `traceCustomIdOnly` | false | When enabled, only trace routes and processors where the author explicitly assigned a custom ID. Routes without a custom `.routeId()` are excluded entirely — no route span, no processor spans, and no endpoint send spans are created within them. Within traced routes, only processors with a custom `.id()` produce spans (requires `traceProcessors=true`). This provides intent-based filtering: name the routes and steps you care about, and only those appear in your observability tool. |
| `excludePatterns` |  | A comma-separated list of patterns (e.g., `log*,direct*,setBody*`) to exclude from tracing. Spans matching these patterns will be disabled. If nothing is specified, no processors are excluded by default. |
| `includePatterns` |  | A comma-separated list of patterns (e.g., `log*,direct*,setBody*`) to explicitly include in a trace. Spans matching these patterns will be enabled. If nothing is specified, all processors are included by default. |
| `traceHeadersInclusion` | `false` | If set to `true`, adds the generated telemetry `CAMEL_TRACE_ID` and `CAMEL_SPAN_ID` Exchange headers. The ids of the current span are also kept on the exchange, so camel-mdc still has them when the message has lost the headers. |
| `stableSemanticConventions` |  | A comma-separated list of the areas for which the spans get the attribute names of the stable OpenTelemetry semantic conventions. The supported areas are `http` and `database`. With `http`, the spans of the HTTP components have names such as `http.request.method` and `url.full` instead of `http.method` and `http.url`, see [Stable HTTP semantic conventions](telemetry.md#_stable_http_semantic_conventions). With `database`, the spans of the database components have names such as `db.system.name` instead of `db.system`, see [Stable database semantic conventions](telemetry.md#_stable_database_semantic_conventions). If nothing is specified, the attribute names do not change. |
| `exportTarget` |  | Where to export traces when using the OpenTelemetry Java Agent: `tui` (embedded OTLP receiver, default) or `jaeger` (external Jaeger collector). |

### Where the tracer comes from

Camel needs an OpenTelemetry `Tracer` to create the spans, and `ContextPropagators` to read and write the trace context in the message headers. When it starts, it looks for each of them on its own, in this order:

1.  A `Tracer` bean and a `ContextPropagators` bean in the registry.
    
2.  The OpenTelemetry Java agent, when it is active.
    
3.  An `OpenTelemetry` bean in the registry, such as an `OpenTelemetrySdk`.
    
4.  When there is no tracer yet and the Camel profile is `dev`: the in-memory exporter, with the W3C propagators.
    
5.  The global OpenTelemetry that the application sets with `GlobalOpenTelemetry.set` before Camel starts.
    

The agent goes before an `OpenTelemetry` bean, because it cannot use the spans of another SDK as a parent. For the same reason, do not define a `Tracer` bean of another SDK when you use the agent.

A bean is used when it is the only one of its type, or the primary one with Spring. With a `Tracer` bean of one SDK and an `OpenTelemetry` bean of another one, the spans go to the `Tracer` bean, and the propagators are those of the `OpenTelemetry` bean.

An `OpenTelemetry` that has a no-op tracer is skipped for the tracer. That is `OpenTelemetry.noop()`, or an SDK (1.67 or later) without a span processor, for example because the application uses it only for metrics or logs. The same applies to no-op propagators.

When nothing is found, Camel uses the no-op tracer, no spans are exported, and Camel logs a WARN. It also logs a WARN when there is a `Tracer` bean but nothing to take the propagators from. A no-op `OpenTelemetry` bean, such as that of the OpenTelemetry Spring Boot starter with `otel.sdk.disabled=true`, gives an INFO instead. When you do not need tracing, for example because `camel-observability-services` brought this component in, set `camel.opentelemetry2.enabled = false`.

### Using with Standalone Camel

When using `camel-main`, you can enable and configure OpenTelemetry declaratively in your `application.properties` file without writing any Java code.

First, add the `camel-opentelemetry2` dependency to your project `pom.xml`. Then, add configuration options to `application.properties`:

```properties
camel.opentelemetry2.enabled = true
# Other options can also be configured
# camel.opentelemetry2.traceProcessors = true
```

When starting your application, you may also need to configure OpenTelemetry SDK system properties. For example:

```bash
java -Dotel.metrics.exporter=none -Dotel.logs.exporter=none -jar my-app.jar
```

### Dev Profile (In-Memory Span Exporter)

When the Camel profile is set to `dev` (the default for Camel JBang), the component automatically configures an in-memory span exporter. This captures OTel spans locally without requiring an external collector such as Jaeger or an OpenTelemetry Collector.

This is useful during development when you want to inspect traces via the dev console or local tooling without setting up external infrastructure.

With Camel JBang, enable it with the `--observe` flag:

```bash
camel run my-route.yaml --observe
```

Use the `camel cmd span` command to see the captured spans:

```bash
# One line for each trace: route, number of spans, status and duration
camel cmd span my-route

# The spans of one trace as a waterfall (the start of the trace id is enough)
camel cmd span my-route --trace 6a264d21

# Each span on its own line, or as JSON
camel cmd span my-route --flat
camel cmd span my-route --json
```

The spans are also available over HTTP from the `opentelemetry` dev console. This needs the `--console` flag as well. With `--observe`, the dev console is on the management port (9876 by default):

```bash
camel run my-route.yaml --observe --console

# Summary (span count, capacity)
curl http://localhost:9876/q/dev/opentelemetry

# Full span data as JSON
curl http://localhost:9876/q/dev/opentelemetry?dump=true

# Limit the number of returned spans
curl "http://localhost:9876/q/dev/opentelemetry?dump=true&limit=50"
```

The in-memory exporter holds up to 500 spans with oldest-first eviction. When the buffer is full, the oldest spans are discarded to make room for new ones.

> **Note**
> The in-memory exporter is only activated when the Camel profile is `dev` and the registry has no OTel `Tracer` bean, and no `OpenTelemetry` bean that exports spans. For production deployments, configure a proper span exporter (OTLP, Jaeger, Zipkin, etc.).

### Camel JBang with OpenTelemetry Java Agent

When running with Camel JBang, you can use the `--open-telemetry-agent` flag to automatically attach the [OpenTelemetry Java Agent](https://opentelemetry.io/docs/zero-code/java/agent/) to your application. This provides deep instrumentation beyond Camel routes, including JVM metrics, HTTP clients, database drivers, and other libraries — all with zero configuration and no external collector required.

```bash
camel run my-route.yaml --open-telemetry-agent
```

This single flag handles the entire setup:

-   Downloads and attaches the OpenTelemetry Java Agent to the JVM
    
-   Adds `camel-opentelemetry2` and `camel-platform-http-main` as dependencies
    
-   Starts an embedded OTLP receiver on the Vert.x HTTP server (at `/v1/traces`)
    
-   Configures the agent to export traces to the embedded receiver
    
-   Starts an HTTP server on port 8080 (if not already specified)
    

The agent sends protobuf-encoded spans to the embedded OTLP receiver, which parses them and feeds them into the in-memory `DevSpanExporter`. The captured spans are then visible in the Camel TUI under the OTel Spans tab, or through the dev console.

#### Exporting to Jaeger

Instead of viewing traces in the TUI, you can export them to [Jaeger](https://www.jaegertracing.io/) for a full tracing UI experience. Start Jaeger first, then run your application with the `jaeger` export target:

```bash
camel infra run jaeger
camel run my-route.yaml --open-telemetry-agent --open-telemetry-agent-export=jaeger
```

This configures the Java Agent to export traces directly to Jaeger’s OTLP endpoint on port 4318. No embedded OTLP receiver is started — the agent handles all export. Open the Jaeger UI at `[http://localhost:16686](http://localhost:16686)` to browse traces for the `camel` service.

#### When to use `--observe` vs `--open-telemetry-agent` vs Jaeger

All three modes enable tracing during development, but they cover different scopes:

   
|  | `--observe` | `--open-telemetry-agent` | `--open-telemetry-agent` + Jaeger |
| --- | --- | --- | --- |
| **Instrumentation** | Camel routes only | Camel + JVM, HTTP, DB, etc. | Camel + JVM, HTTP, DB, etc. |
| **Setup** | Built-in SDK | Downloads OTel Java Agent | Downloads OTel Java Agent |
| **Collector** | Not needed | Not needed (embedded receiver) | Jaeger (via `camel infra run jaeger`) |
| **View traces** | TUI / dev console | TUI / dev console | Jaeger UI (localhost:16686) |
| **Use case** | Quick Camel route debugging | Full-stack observability in TUI | Full tracing UI with search and timeline |
> **Note**
> The embedded OTLP receiver is only activated in `dev` profile mode and is intended for local development. For production deployments, configure the OpenTelemetry Java Agent to export to an external collector such as Jaeger or an OpenTelemetry Collector.

### Using the OpenTelemetry Java Agent

To capture and export traces, your application typically needs the OpenTelemetry Java agent. The agent automatically instruments your application to collect telemetry data.

> **Note**
> Some runtimes, such as Quarkus, provide built-in OpenTelemetry integration and may not require a separate agent. Consult the documentation for your specific runtime for guidance.

To use the agent:

1.  Download the latest `opentelemetry-javaagent.jar` from the [official releases page](https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/).
    
2.  Attach the agent to your application’s JVM using the `-javaagent` flag.
    

```bash
java -javaagent:path/to/opentelemetry-javaagent.jar \
     -Dotel. ... \
     -jar myapp.jar
```

By default, the agent uses the OTLP exporter and sends data to an [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector/blob/main/receiver/otlpreceiver/README.md) at `[http://localhost:4318](http://localhost:4318)`.

You can configure the agent using Java system properties (`-D` flags) or environment variables. For a complete list of options, see the official [agent configuration documentation](https://opentelemetry.io/docs/zero-code/java/agent/configuration/).

For example, to set the service name and exporter type:

```bash
java -javaagent:path/to/opentelemetry-javaagent.jar \
     -Dotel.service.name=your-service-name \
     -Dotel.traces.exporter=otlp \
     -jar myapp.jar
```

### Collect OpenTelemetry Traces

A popular open-source choice is [Jaeger](https://www.jaegertracing.io/), an end-to-end distributed tracing system. For setup instructions, see the [Jaeger Getting Started guide](https://www.jaegertracing.io/docs/latest/getting-started/).

### Context propagation

When a route receives a message, Camel reads the trace context from the message headers with the OpenTelemetry propagators, for example the W3C `traceparent` header of a Kafka record or an HTTP request. It is the parent of the first span of the route, so the trace keeps the Trace ID of the caller (see [Telemetry](telemetry.md) for distributed tracing).

Camel then writes the context of its own span to the message headers. So the `traceparent` header in the route has the same Trace ID, but another parent id than the one that was received. When the route sends to another endpoint, such as Kafka or HTTP, the header of the span of that call is sent.

A `traceparent` that is not valid W3C Trace Context (a trace id of 32 and a span id of 16 lowercase hex digits) is ignored, and Camel starts a new trace. Without an OpenTelemetry SDK or agent, and without a `ContextPropagators` bean, the propagators are no-op, and no header is read or written.

### Errors on spans

When an exchange fails, Camel sets the span status to `ERROR` and adds these details:

-   the span attribute `error.type`: the HTTP status code (such as `503`) when the error has an HTTP response, otherwise the fully qualified class name of the exception (such as `java.net.SocketTimeoutException`). This follows the OpenTelemetry semantic conventions.
    
-   a span event `error` with the attributes `exception.type` (the fully qualified class name of the exception) and `exception.message`.
    

The HTTP status code is also found when the HTTP error is the cause of another exception. The Camel wrapper exceptions `RuntimeCamelException` and `CamelExecutionException` are skipped, so a timeout wrapped in a `RuntimeCamelException` gives `java.net.SocketTimeoutException`.

The `error.type` attribute has few different values, so it works well as a dimension when you turn spans into metrics, for example with the `spanmetrics` connector of the OpenTelemetry Collector.

### MDC Logging

To correlate logs with traces, you can include trace and span IDs in your application’s Mapped Diagnostic Context (MDC). This allows you to filter logs for a specific trace, which is invaluable for debugging.

There are two primary ways to achieve this:

Camel MDC Integration (Recommended)

This is the idiomatic approach for Camel applications.

1.  Set the `traceHeadersInclusion` option to `true`. This adds `CAMEL_TRACE_ID` and `CAMEL_SPAN_ID` to the Camel Exchange headers.
    
2.  Use the `camel-mdc` component to automatically copy these headers into the MDC. Configure it in `application.properties`:
    
    ```properties
    camel.mdc.customExchangeHeaders=CAMEL_TRACE_ID,CAMEL_SPAN_ID
    ```
    
    The tracer writes the headers when the span of a route or an endpoint begins, and the message can lose them, for example after `removeHeaders("*")` or in an `onException` that uses `useOriginalMessage()`. The tracer therefore also keeps the ids of the current span on the exchange, and camel-mdc uses them for `CAMEL_TRACE_ID` and `CAMEL_SPAN_ID` when the message has no `CAMEL_TRACE_ID` header. The kept ids are not written back into the message. A header that is present takes precedence, so `CAMEL_SPAN_ID` is the id of the span that was current when the headers were last written: after a call to an endpoint, that is the span of the endpoint call. When processors are traced (`traceProcessors=true`), the `log` EIP logs the id of its own span. Logging inside other processors (such as `process` or `bean`) gets the id of the step’s own span when the tracer was registered before camel-mdc (as Camel Main does), and the id of the enclosing span otherwise.
    

OpenTelemetry Agent MDC Instrumentation

As an alternative, you can use the agent’s built-in MDC integration.

1.  Enable the [Logger MDC auto-instrumentation](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/main/docs/logger-mdc-instrumentation.md). This automatically adds `trace_id` and `span_id` to the MDC. Camel makes the span of the exchange current while each step runs on the calling thread, so these values do not depend on the `CAMEL_TRACE_ID` and `CAMEL_SPAN_ID` headers.
    
2.  Configure your logging framework to include these MDC keys in your log format. The exact configuration depends on the logging library you use.
    

### Using the OpenTelemetry Spring Boot starter

An alternative to the OpenTelemetry agent is to use [OpenTelemetry Spring Boot starter](https://opentelemetry.io/docs/zero-code/java/spring-boot-starter/).

To ensure version alignment across all OpenTelemetry dependencies, you should import the opentelemetry-instrumentation-bom BOM.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.opentelemetry.instrumentation</groupId>
            <artifactId>opentelemetry-instrumentation-bom</artifactId>
            <version>2.34.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Note: Import the OpenTelemetry BOMs before any other BOMs in your project. For example, if you import the spring-boot-dependencies BOM, you have to declare it after the OpenTelemetry BOMs. Also make sure that the version you choose is compatible with the Opentelemetry version used by the Camel version you’re using.

Then add the following dependency for the OpenTelemetry Spring Boot starter:

```xml
<dependency>
    <groupId>io.opentelemetry.instrumentation</groupId>
    <artifactId>opentelemetry-spring-boot-starter</artifactId>
</dependency>
```

The starter auto-configures an `OpenTelemetry` bean. Camel takes its tracer and its context propagators from this bean, so no other beans are needed. Before Camel 4.25, you had to define a `Tracer` and a `ContextPropagators` bean yourself. You can still define them to use another tracer or other propagators in Camel, as they take precedence.

The instrumentation can be configured using the standard Spring Boot configuration mechanisms (e.g. using application.yml). For a complete list of options, see the official [agent configuration documentation](https://opentelemetry.io/docs/zero-code/java/agent/configuration/).

For example, to set the service name and exporter type:

```yaml
otel:
  service:
    name: your-service-name
  traces:
    exporter: otlp
```

### Span customization

When you’re working at a very low level, you may need to tweak your metrics and add some in-process custom `span` in order to trace some specific measure of your application. If you need this advanced use case, you can create it during your process by configuring an Opentelemetry Tracer object and share it to your route. For example, in Java DSL:

_Java-only: creating custom spans with the OpenTelemetry Tracer API_

```java
private Tracer otelTracer = otelExtension.getOpenTelemetry().getTracer("traceTest");
...
public void process(Exchange exchange) throws Exception {
     exchange.getIn().setHeader("operation", "fake");
     // We add a span during the processing. We need to verify this span is correctly
     // created and belong to the proper hierarchy. Important: the user has to know which is the
     // tracer, likely, setting it on the camel-telemetry Tracer component explicitly.
     Span mySpan = otelTracer.spanBuilder("mySpan").startSpan();
     // Do the work here
     mySpan.end();
}
```

#### Custom spans or third party spans hierarchy

In complex integrations it is advisable to have third party dependencies or add custom spans at a Processor level in order to get advanced telemetry information. When these spans are added at Processor level, then, you can expect the span to be nested under the specific core Processor. For example:

_Java-only: bean with @WithSpan annotation for custom span nesting_

```java
    from("direct:start")
            .bean(MyBean.class);

    class MyBean {
        @WithSpan
        public void myLogic() {
            // custom logic
        }
    }
```

You should expect your custom span "myLogic" to be nested under the Bean processor span.

If you instead call it with an endpoint producer, the process is converted to an event, and as we cannot capture the scope, then it would nest the custom span under the endpoint instead. For example:

**Java**

```java
from("direct:start")
    .to("bean:myBean");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="bean:myBean"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: bean:myBean
```

The spans produced are slightly different because now they include an additional span for the endpoint ("to" node). And, more important, as highlighted above, the custom span is going to be nested directly under the endpoint span "to" instead of the processor span ("bean").

For this reason, whenever you need to provide custom telemetry information, it is highly advisable to call directly the processors instead of the endpoints DSL. Otherwise you just have to expect the custom span to be nested under the endpoint.

### Baggage customization

`Baggage` is a way to attach key-value metadata to a request and carry it across service boundaries. In the context of OpenTelemetry, baggage travels along with the context (like trace/span), but it’s meant for custom data you define, not telemetry internals. Camel allows you to programmatically provide any `Baggage` information via Exchange property settings. Whenever the component finds a property defined as `CamelBaggage_xyz` it will consider it as a baggage variable named `xyz`. For example, in Java DSL:

_Java-only: inline Processor accessing OpenTelemetry Baggage API_

```java
                from("direct:start")
                        .setProperty("CamelBaggage_myValue", constant("1234"))
                        .routeId("start")
                        .log("A message")
                        .process(exchange -> {
                            // Baggage is available via the OpenTelemetry API
                            String val = Baggage.current().getEntryValue("myValue");
                        })
                        .to("log:info");
```

Any span executed after the `setProperty` will include a baggage variable named `myValue` with value `1234` which will be reflected in your telemetry result.

> **Note**
> any baggage setting defined externally (i.e., calling the Camel process with a context propagation) is normally going to be propagated in Camel logic.