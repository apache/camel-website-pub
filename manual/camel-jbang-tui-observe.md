# Camel TUI Observing Integrations

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The TUI shows what a running integration is doing: every exchange as it happens, the full history of a message through the routes, the errors with their context, the traces, and the JVM underneath.

## Which Tab Do I Need?

  
| You want to know | Tab | Page |
| --- | --- | --- |
| What does this integration do, and what has happened to it? | [About](#_about) | This page |
| What does it log? | [Log](#_log) | This page |
| What happened at 10:15, and to which routes? | [Timeline](#_timeline) | This page |
| What happened to this message, step by step? | [Inspect](#_message_insight) | This page |
| Which route or step is slow, and what does it connect to? | [Routes and Endpoints](#_routes_and_endpoints), [Spans](#_opentelemetry_spans) | This page |
| Why did it fail? | [Errors](camel-jbang-tui-errors.md#_troubleshooting_errors) | [Errors and Health](camel-jbang-tui-errors.md) |
| Is it ready and live? What do its HTTP endpoints answer? | [Health](camel-jbang-tui-errors.md#_health), [HTTP](camel-jbang-tui-errors.md#_http_probe) | [Errors and Health](camel-jbang-tui-errors.md) |
| What happens when a system it uses is slow or down? | [Chaos](camel-jbang-tui-testing.md#_chaos) | [Testing](camel-jbang-tui-testing.md) |
| Do the tests pass? Does the new version give the same result? Is the mapping right? | [Tests](camel-jbang-tui-testing.md#_tests), [Replay](camel-jbang-tui-testing.md#_replay), [Transform](camel-jbang-tui-testing.md#_transform) | [Testing](camel-jbang-tui-testing.md) |
| Are there known vulnerabilities in its libraries? What changes with a new Camel version? | [CVE Audit](camel-jbang-tui-dependencies.md#_cve_audit), [Maven Dependencies](camel-jbang-tui-dependencies.md#_maven_dependencies), [Upgrade](camel-jbang-tui-dependencies.md#_upgrade) | [Dependencies and Upgrades](camel-jbang-tui-dependencies.md) |
| How far behind is a Kafka consumer? Which SQL runs? Where does the memory go? | [Kafka](camel-jbang-tui-more-tabs.md#_kafka), [SQL](camel-jbang-tui-more-tabs.md#_sql_query_and_sql_trace), [Memory Leak](camel-jbang-tui-more-tabs.md#_memory_leak_detection), [JFR](camel-jbang-tui-more-tabs.md#_jfr_runtime_profiling) | [More Tabs](camel-jbang-tui-more-tabs.md) |
| What do the AI experts of the integration decide? | [Semantic](camel-jbang-tui-semantic.md#_semantic) | [Semantic](camel-jbang-tui-semantic.md) |
| Which key does what? | `F1` in the TUI | [Keyboard Shortcuts](camel-jbang-tui-keys.md) |

## About

The Overview tab (key `1`) has two views, switched with `v`: _About_ an integration, shown when one runs, and _Integrations_, the table of all of them. About tells what an integration you have not seen before does, and what has happened to it, with no AI:

![About the circuit breaker example: its purpose, the timer it starts from, the supplier route it calls, the exchanges and errors of the last minutes, and a line per route of what happened, zoomed in on the outage of the supplier](_images/jbang/camel-tui-about.png)

-   The header has the Camel version, runtime, files, routes and uptime, and the purpose: the comment at the top of a route file (a YAML `#` comment, a Javadoc or `//` comment in Java, an XML comment), else the first paragraph of the README, else the descriptions of the routes, else the overview an AI wrote in `camel-summary.md`. `r` opens the README, and `s` the summary of the project.
    
-   **In**, _Routes_ and _Out_ say what starts it (a timer or a cron with the period or schedule of its properties, its profile applied; the operations of an OpenAPI contract the REST DSL serves, from the contract), its routes (a route called with `direct` sits under its caller with `↳`, one handed off with `seda` or a `wireTap` with `⇢`; for a running integration as its route topology has it, so a queue or topic of a broker between its own routes is `↳` for a request-reply, `⇢` for a hand-off and `on failure` for a dead letter queue, and no In or Out unless messages came from outside too) and what it talks to, with the exchanges since it started and a sparkline of the last 5 minutes. A system that a route only reads from on its way (`pollEnrich`, `poll`) is in _Out_ too, with `read by` and the route. `Up` and `Down` select a line, and `Enter` opens a route drilled down on the Diagram, or an endpoint with its details on the Endpoint tab.
    
-   **Last 5m** has the exchanges and how they ended, with the cause that happened most, and _What happened_ a strip per route over the last 5 minutes, coloured as on the Timeline, with when the worst happened. The strips are as wide as the screen allows, and on a tall screen up to two rows high, with room around the panels. `+` and `-` zoom between 5, 2 and 1 minutes (zooming in centres on the last trouble, so you see what the other routes did then), and `Left` and `Right` move a zoomed window. `4` opens the Timeline for each second.
    
-   **Watch** has the errors to look at. An integration that wrote no status for 15 seconds, while its process runs, says since when instead: its numbers are of then. Its CPU tells why: busy when its heap is full and the garbage collector runs all the time, idle when a debugger holds it. A stop may not reach it, and `F10` kills it. The Overview table shows it as `No status`.
    

`camel get about` shows the same from the command line (see [Diagnostics](camel-jbang-diagnostics.md#_about)).

The _Integrations_ view lists every running integration with its PID, name, Camel version, status, age, throughput, totals and failures, with a sparkline of the messages (`a` cycles it between all integrations, the selected one and off). `t` switches to the top mode: the processing times of each integration. `Enter` opens the selected integration on the tab of the _Select Tab_ setting (Log by default). The infrastructure services started with `camel infra run` (or `F2` > _Run Dev/Infra Service…​_) are in a panel of their own below: `Tab` moves between the two panels, and `d` shows the connection details of the selected service.

## Log

The Log tab (key `3`) shows the log of the selected integration, read from its log file. It follows the newest lines (`● live` in the title); `Space` pauses it (`‖ PAUSED`), and scrolling up pauses it too. `End` follows the newest lines again.

The log is shown in one of three views, and `c` goes to the next one:

-   **compact** (the default): the time, level, logger and message of each line, as the date, pid and thread take most of a row in a terminal. The same line logged again and again is one line with a count, such as `Hello World (x17)`.
    
-   **wide**: every line as it was logged, one by one, with the date, pid and thread.
    
-   **wide, collapsed**: the lines as they were logged, with the repeats as one line with a count.
    

The line at the top of the screen stays there when you change the view.

`/` finds a text (`n` and `N` go to the next and previous match), and `h` highlights a word. `l` changes the log level of the running integration (its root logger) to ERROR, WARN, INFO, DEBUG or TRACE: the integration logs more or less, it is not a filter of the screen.

`Ctrl+L`, on any tab, pins the log below the other tabs, so you see the log while you look at the diagram or the routes; press it again to change its height, until it is unpinned. The _Log Pin_ setting pins it at startup.

## Timeline

The Timeline tab (key `4`) shows the last minute of the selected integration on one time axis, one column per second: what went wrong on top, and what it did to the routes under it. Read from left to right, it tells the story of an outage: in the circuit breaker example the supplier refuses three calls, the circuit breaker of stock-check opens and answers from its fallback for ten seconds, and everything recovers by itself.

![The Timeline tab in an outage of the supplier: the errors per second on top, the routes under it, and the supplier route in detail](_images/jbang/camel-tui-timeline.png)

-   **Errors/s** stacks the errors per second by the kind of exception, with the HTTP status when there is one. With camel-chaos, the faults of each chaos rule are a layer of their own, marked 🎲, so an injected fault and a real one stay apart. When no exchange failed, the WARN and ERROR lines of the log are the cause instead (`log ERROR`, `log WARN`), read from the log file of the integration: something that went wrong outside an exchange, such as a consumer that cannot connect. The WARN camel-chaos logs when it is switched on is not counted. When nothing went wrong the band is one line.
    
-   **Routes** has a line per route (on a tall screen two rows high, with room around the panels and taller charts). The height is the exchanges done that second, and the colour the worst that happened to them: completed, recovered by redelivery, handled by the error handler (such as the dead letter channel), or failed. A second a chaos rule had the route down is shaded, and a mark says what happened to the route then: `▶` started, `■` stopped, `↻` reloaded, `✕` removed. A `▒` is a second a circuit breaker of the route was open (the Circuit Breaker EIP with camel-resilience4j or camel-microprofile-fault-tolerance, or the throttling exception route policy), and the route says `⚡ open 10s`: why it went quiet, or ran its fallback, without failing.
    

![The Timeline of the circuit breaker example: the supplier fails three times, then the circuit breaker of stock-check is open for 10 seconds](_images/jbang/camel-tui-timeline-circuit-breaker.png)

-   The selected route is shown in detail: its outcomes stacked per second, its mean processing time with the p95 and max of its slowest second, its exchanges in flight, its redelivery attempts and its slowest remote calls. The screen opens on the route that had the worst time.
    

`w` switches the window between 1, 2 and 5 minutes, and `Space` pauses so a moment does not scroll away. Paused, `Left` and `Right` move a cursor over the seconds (`Shift` with them goes back and forth in the 5 minutes kept), and `Enter` lists the exchanges of the second at the cursor: the failed, handled and recovered ones and the 3 slowest, with their outcome, time and slowest call. `Enter` again shows the selected exchange with the remote calls it made and its exception, or for a recovered one the failure it was redelivered for.

![The exchanges of a second of the error handling example: one order recovered by redelivery, and one handled by the error handler and parked as a file](_images/jbang/camel-tui-timeline-exchanges.png)

`Shift+F8` asks the AI to explain what happened, as a story of cause and effect.

The integration records the timeline itself, for the last 5 minutes, with the `timeline` dev console, which is on in the `dev` profile of `camel run`. With camel-chaos it records the faults of the chaos rules and the seconds they had a route down too, and the seconds a circuit breaker was open. So the tab opens with the last minutes, also when the TUI started after the integration, and `camel get timeline` shows the same from the command line (see [Diagnostics](camel-jbang-diagnostics.md#_timeline)).

## Message Insight

The Inspect tab (key `8`) lets you step through an exchange processor by processor, like scrubbing through a video of the message’s journey, to see what Camel does with your data at every step.

![Inspect tab showing message history and exchange details](_images/jbang/camel-tui-inspect.png)

### History of Last Exchange

When you open the Inspect tab, it shows the last completed message: the exchange that finished last, with the steps of the routes it reached downstream (over direct, seda, kafka, and so on). Only that one message is kept: the next one that completes replaces it. `f` keeps the message shown instead of following the last one, and `f` again follows again. To see many recent exchanges, turn on tracing (see [Live Tracing](#_live_tracing)).

The top panel lists every processing step with:

-   **Step number** and direction (-→ or ←-)
    
-   **Route** and _Node ID_ of the processor
    
-   **BHPV** change indicators — letters light up in yellow when Body, Headers, Properties, or Variables changed at that step
    
-   **Elapsed** time per step
    

Select a step with arrow keys, and the detail panel below shows the full exchange state: body content, headers, properties, and variables at that exact point in the processing chain.

### Controlling What You See

Toggle sections of the detail view:

-   `b` — show/hide message body
    
-   `h` — show/hide headers
    
-   `p` — show/hide exchange properties
    
-   `v` — show/hide exchange variables
    
-   `w` — toggle word wrap
    
-   `n` — toggle description/processor labels
    

Press `t` on a step to try its message in the [Transform](camel-jbang-tui-testing.md#_transform) tab: the body at that step is the sample there, with its headers and variables, so a mapping is worked out on the message the route really has.

### Waterfall View

Press `g` to switch to the waterfall view — a horizontal bar chart showing how long each processor took, so the slow steps show as long bars. The selected step is highlighted with `>>` and processing times are color-coded from green (fast) to red (slow).

![The steps of an exchange as bars: the long ones show where the time went](_images/jbang/camel-tui-observe-waterfall.png)

### Replay on the Diagram

Press `d` to overlay the message path on the route topology diagram, and replay the message step by step:

-   The diagram highlights which route and processor handled the message at each step
    
-   Use `Up/Down` arrows to step forward and backward through the path
    
-   An _Info panel_ on the left shows the exchange state (body, headers, properties, variables) at the current step — values that changed from the previous step are highlighted in yellow
    
-   Step through the entire exchange to watch how the message payload transforms as it flows through processors, filters, and content-based routers
    
-   Press `Enter` on a route node to drill down into its internal EIP structure while replaying
    
-   Press `Esc` to go back, `t` to return to the topology view
    
-   Press `i` to cycle the info panel size (narrow / wide / full)
    

This helps to follow a flow over several routes, where messages are routed through direct, seda, or kafka endpoints between routes.

### Live Tracing

Run your integration with backlog tracing enabled:

```bash
camel run my-route.yaml --backlog-trace
```

Or turn tracing on (and off) for an integration that is already running:

```bash
camel trace --action=start
camel trace --action=stop
```

> **Note**
> `camel run --trace` is not the same: it only logs each step to the console, and the Inspect tab does not show those traces.

The Inspect tab gains a live trace panel showing the recent exchanges as they flow through the system: many of them, not just the last one (up to 200 trace steps across them; the oldest go first). Each exchange is listed with its timestamp, starting route, status (Processing/Done/Failed), elapsed time, and step count. Press `Enter` to drill into an exchange and see every processor step — the same step-by-step view and diagram replay work here too.

Use `s` to cycle sort order (time, route, elapsed, exchange) and `S` to reverse. Press `F5` to clear captured traces.

### Recording Messages

Press `r` on the Inspect tab to record the messages of a route, for a [replay](camel-jbang-tui-testing.md#_replay) after you changed it. The form has the route of the selected exchange, a new folder named after it (such as `recordings/orders`), the number of messages after which the recording ends (20), and whether to mask the values of sensitive headers. `Enter` starts it:

![The Inspect tab while it records: the traced exchanges of the orders route, and at the bottom of the list Recording orders: 3 of 20](_images/jbang/camel-tui-record.png)

-   Each message is saved with the answer of the route, and the calls the route made to external systems, as `camel trace --save --with-reply` does it (see [Replaying recorded messages and comparing the answers](camel-jbang-replay.md#_replaying_recorded_messages_and_comparing_the_answers)).
    
-   You do not need to turn tracing on: when it is off, the recording turns it on, and off again at the end. When it is on already, the messages traced so far are recorded too.
    
-   The recording goes on while you use other tabs. Press `r` again to end it, which takes a few seconds, as the last traces are on their way.
    

The messages are real data: they may hold personal data and secrets, so keep the folder out of version control. The mask hides the values of headers such as `Authorization`, but not the data in a body.

## Routes and Endpoints

The Routes tab (key `6`) lists the routes of the integration: where each starts from, its state, its messages per second (or minute, see the _Rate per_ setting), its totals and failures with how long ago the last one was, and its processing times (MIN/MEAN/MAX, or P50/P95/P99 with `camel.main.load-statistics-enabled=true`). Below the routes are the steps of the selected route with the same numbers, the source line of each step, and the redeliveries (REDEL) and handled failures (HAND) of the error handler.

-   `p` stops or starts the selected route, and `P` suspends or resumes it.
    
-   `Enter` opens the route on a diagram (the same as on the [Diagram](camel-jbang-tui-diagram.md) tab), and `c` its source.
    
-   `t` switches to the top mode, with the processing times of each route, and `n` shows the descriptions of the routes instead of their ids.
    
-   `Shift+F8` asks the AI to fix a route whose exchanges fail, or to explain where the time of a route goes (see [Troubleshooting Errors](camel-jbang-tui-errors.md#_troubleshooting_errors)).
    

The Endpoints tab (key `7`) lists every endpoint with its component, route, direction (`in`, `out`), hits, average body and header size, whether it is stubbed, and its scope: `remote` for an external system, `internal` for Camel plumbing such as `direct` and `seda`, and `local` for one that runs code or reads files on this host. `f` filters the rows to all, remote, or remote and stubbed endpoints. The panel at the top shows one of three views, picked with `d` and `w`:

-   **Chart** — the components the integration consumes from and sends to, and the messages in and out per second (`a` shows the chart for all endpoints, the selected one, or none).
    
-   **Detail** — the options of the selected endpoint, looked up in the Camel catalog of the integration’s Camel version: the value, description, type, default and allowed values of each.
    
-   **WSDL** — for a `cxf` endpoint (a SOAP service or client) with a `wsdlURL`, `w` shows the WSDL: the services and ports with the SOAP version and address of each port, and the operations with their request, response and fault elements. A `file:` or `classpath:` WSDL is looked up in the folder of the integration and its `src/main/resources`; an `http(s)` URL is read from its server with the rules of `camel generate wsdl` (imports only from its host). The panel ends with the `camel generate wsdl …​ --samples` command that writes sample messages for the operations. `w` again goes back.
    

`!` on an endpoint opens the known chaos rules for it, when chaos is on (see [Chaos](camel-jbang-tui-testing.md#_chaos)).

## OpenTelemetry Spans

The OTel Spans tab (under More > Observability) shows the OpenTelemetry traces collected from your running integration. It shows every span with trace ID, span name, kind, status, duration, and Camel-specific context (route ID, processor ID).

Run your integration with OpenTelemetry enabled:

```bash
camel run my-route.yaml --dep=camel:opentelemetry
```

Features:

-   **Waterfall view** — spans displayed as a timeline showing parent-child relationships and duration bars, color-coded from green (fast) to red (slow)
    
-   **Trace grouping** — spans grouped by trace ID so you can follow a complete request across multiple routes and components
    
-   **Camel-only filter** — `c` shows only the spans of Camel, hiding framework and library spans, and `p` shows or hides the spans of the processors
    
-   **Sort and search** — `s` sorts by trace ID, route, status, duration, or span count, `S` reverses; `/` filters with a text, and `F5` refreshes
    
-   **Error highlighting** — failed spans (status ERROR) are highlighted in red
    
-   **AI agent runs** — GenAI spans are labelled in the waterfall: an agent run (◆), a model call (●) with its tokens and finish reason, and a tool call (⚙) with its arguments. The detail panel of an agent run shows its model and provider, the number of model and tool calls, the tokens, how its time splits into model calls, tool calls and the rest, and the steps one by one. Agent runs are recorded from the GenAI observability level `detailed` on (`camel.aiObservability.level=detailed`).
    
-   **AI conversations** — on a GenAI span (a model call, an agent run or a tool call), press `t` to read its conversation: the system instructions, the user and assistant messages, and each tool call with its arguments and result. An agent run shows the input and output of its last model call, which hold the whole run. The messages are recorded at the GenAI observability level `full` (`camel.aiObservability.level=full`); at a lower level the detail panel says so
    

This helps to understand the latency of an integration with several routes, and to relate Camel processing to the calls to external services (HTTP, database, messaging).

![An agent run in the waterfall: two model calls and a tool call, with the steps, tokens and time of the run in the detail panel](_images/jbang/camel-tui-spans-agent-run.png)

![The conversation of an agent run: the question, the call of a route tool with its result, and the answer](_images/jbang/camel-tui-spans-conversation.png)