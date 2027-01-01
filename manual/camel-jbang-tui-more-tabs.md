# Camel TUI More Tabs

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The tabs under _More_ (key `0`) that have no page of their own: Kafka, SQL, memory and profiling, and a table with all the others.

See [Observing Integrations](camel-jbang-tui-observe.md) for a table of all tabs.

## Kafka

The Kafka tab (under More > Data) shows the Kafka consumers of the integration and their connection state: the consumer group, the topics and partitions assigned, the offsets, and the reconnection state. `Shift+F8` asks the AI to fix the selected consumer when it has an error, does not run or is paused (see [Troubleshooting Errors](camel-jbang-tui-errors.md#_troubleshooting_errors)). When a broker connection drops, the Recovery Tasks tab shows the reconnection task with its Waiting/Attempting status, retry count, and error details.

## SQL Query and SQL Trace

When your integration includes a DataSource, two SQL tabs appear under More > Data:

-   **SQL Query** — a SQL console to run queries against a DataSource of your integration. `F5` runs the query (`Enter` is a new line, and `file:query.sql` loads it from a file), `Ctrl+E` opens the history of the queries, and `Ctrl+Left/Right` switches between the DataSources. The results are a table with the types of the columns; `Tab` moves to it, and for a simple query of one table `F4` edits a row (the primary key columns, marked `*`, stay as they are) and `F5` saves it with an UPDATE. The results are limited to 100 rows.
    
-   **SQL Trace** — the SQL statements your routes run, as they run: the query text, the execution time, and the route and source line that ran them. `F4` edits the selected statement in SQL Query, `w` wraps the text, and `Shift+F8` asks the AI about a statement that failed or is slow.
    

![A query in the SQL Query tab against the DataSource of the integration, with the key column marked](_images/jbang/camel-tui-observe-sql-query.png)

## Memory Leak Detection

The Memory Leak tab (under More > JVM) uses Java Flight Recorder (JFR) to diagnose memory leaks in your running integration. It runs two recordings one after the other and compares which objects stay alive, classifying each class as growing, stable, shrinking, new, or gone. JFR adds little overhead to the integration.

`R` starts (or restarts) the recording and `X` stops it early; `+` and `-` change how long it records, and `d` switches between one and two recordings. `v` switches between the samples and the dominators, `m` cycles the minimum size of the objects shown, and `h` writes a heap dump of the integration to analyze with a tool such as Eclipse MAT.

![Two recordings compared: byte arrays grow 133% and are flagged as a leak, with the line of code that allocates them](_images/jbang/camel-tui-observe-memory-leak.png)

## JFR Runtime Profiling

The JFR tab (under More > Observability) shows the timing data that Java Flight Recorder records about your running integration. JFR is built into the JVM and adds little overhead.

Start your integration with JFR runtime instrumentation enabled:

```bash
camel run my-route.yaml --jfr
```

The JFR tab shows the recording status and event configuration. Press `F5` to take a snapshot of the active recording: the TUI adds up the Camel events and shows them in five views, which `Space` (or a click on the name of a view) cycles through:

-   **Routes** — per-route totals, failure counts, and min/mean/max duration, with the processors of the selected route in a panel below
    
-   **Processors** — per-processor statistics with type and owning route, sorted by slowest first
    
-   **Endpoints** — per-endpoint send statistics with duration
    
-   **Failures** — recent exchange failures with exception type and message
    
-   **Redeliveries** — recent redelivery attempts with attempt and max counts
    

Press `s` to cycle the sort columns, `S` to reverse, and `Esc` to go back. A recording must be active: start one with `--jfr`, `jcmd <pid> JFR.start` or JMX.

Each snapshot is a point-in-time read — the recording keeps running, so you can press `F5` again at any time to see updated statistics as more messages flow through the system.

## Other Tabs

These tabs are also under _More_ (key `0`). Each is listed in the More menu only when the integration has what it shows (see [The More tabs](camel-jbang-tui.md#_the_more_tabs)). Press `F1` on a tab for its help, with the meaning of each column.

Most of them are tables: `Up`/`Down` select a row, `PgUp`/`PgDn` and `Home`/`End` scroll, `s` cycles the sort column and `S` reverses it. The table below lists the keys a tab has on top of those.

  
| Tab | What it shows | Keys |
| --- | --- | --- |
| Browse Endpoints | The messages waiting in browsable endpoints, such as `seda` queues, without consuming them: the endpoints with their queue size, and the exchange ID, pattern, headers and body of each message. | `Enter` browse the endpoint or view a message, `p` pretty print, `r` refresh, `Tab` switch to the detail |
| Consumers | The `from` endpoint of each route: its state (with a warning when its health check is DOWN), the number of polls of a polling consumer and its schedule, the messages received, and how long ago the last one completed or failed. | `!` chaos rules for the consumer |
| Inflight | The exchanges being processed right now, with the route and step each is at and how long it has been there (green under 1 second, yellow up to 10, red after that). Needs `--inflight-browse=true` on the integration. |  |
| Producers | The endpoints the routes send to: their state, whether they are remote, the messages sent and failed, and how long a send takes (P50/P95/P99, or MIN/MAX/MEAN). |  |
| Route Controller | With the supervising route controller: each route with its state, its restart attempts, and when the last attempt was and the next one is. A route that failed to start shows its error. |  |
| Circuit Breaker | The circuit breakers of the routes (camel-resilience4j, camel-microprofile-fault-tolerance): their state (CLOSED, OPEN, HALF\_OPEN), the calls that succeeded, failed, were rejected, timed out or went to the fallback, and the failure rate. | `Shift+F8` explain with AI |
| Metrics | The Micrometer metrics of the integration (camel-micrometer): a dashboard with the exchanges, route timers, memory, CPU, threads and GC, a table of every meter, or the raw Prometheus output. | `d` dashboard or table, `f` the meter type in the table, `r` raw Prometheus output (needs the metrics endpoint, such as with `--observe`; `F5` reloads it) |
| Network Services | The endpoints that talk to the network (HTTP listeners, Kafka, databases, brokers), with direction, protocol, hits and the service URL. The `direct`, `seda` and `log` plumbing of the Endpoints tab is left out. | `a` chart on or off |
| Exchange Events | The latest events of the event notifier, in three categories: `general` (the context, services, components), `route` (added, started, stopped, reloaded) and `exchange` (created, completed, failed). | `f` one category or all |
| Recovery Tasks | The background tasks a component runs to reconnect or retry, such as after a broker connection dropped: their status (waiting, attempting), attempts, delay, and last error. |  |
| JDBC DataSource | The connection pools of the `DataSource` beans (HikariCP, Agroal): active, idle, total and maximum connections, and the threads waiting for one. ACTIVE is red when the pool is exhausted. |  |
| Secrets | The secrets the integration reads from a vault (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager, HashiCorp Vault, IBM Secrets Manager, Kubernetes Secrets and ConfigMaps), with their age and when they were updated and checked. | `f` reload the secrets from the vaults |
| Classpath | The JARs on the classpath of the integration, as Maven coordinates and versions. | `f` scope (all, camel, other), `/` filter |
| Heap Memory Histogram | The classes on the heap with their number of live instances and bytes, as `jcmd <pid> GC.class_histogram` shows them. | `f` all, non-JDK or Camel classes, `F5` refresh |
| Memory Usage | The heap (used, committed, max), the old generation, non-heap and metaspace, the garbage collectors, and a chart of the heap over time. | `g` run a garbage collection, `h` write a heap dump |
| Startup | How the integration started: a waterfall of the startup steps, each bar as long as the step took. Needs the startup recorder, which `camel run` turns on in the `dev` profile (else `camel.main.startup-recorder=true`). | `s` slowest first or in order, `F5` reload |
| Threads | The JVM threads with their state, blocked and waited counts, and the stack trace of the selected thread. Shows the Camel threads (names with `camel`, `vertx` or `netty`) by default. | `f` Camel or all threads, `Tab` switch to the stack trace |
| Beans | The beans of the Camel registry, with their name and type. | `f` all, your own, Camel’s, or Spring’s or Quarkus’s beans, `/` filter, `Tab` switch to the detail |
| Configuration | The configuration properties of the integration with their value and source, and the documentation of the selected one. | `Enter` the detail of the property, `Tab` switch to the detail |
| Type Converters | The type converters of the integration (from type, to type, kind). | `f` all, non-JDK, custom or core, `/` filter |
| Transformers | The data type transformers of the integration, with their name and the types they convert from and to. |  |

The Ollama tab is on the [Local Models](camel-jbang-tui-local-models.md#_ollama_tab) page.