# Camel CLI - Managing Integrations

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Once your Camel integrations run, the Camel CLI manages and watches them from the terminal: list and stop them, see the state of their routes, endpoints and health, and start and stop routes.

> **Tip**
> Prefer a visual dashboard over individual commands? Just type `camel tui` — the plugin auto-installs on first use. It shows routes, messages, health, traces, and more in a single terminal view. See [Camel TUI](camel-jbang-tui.md) for details.

## Cheat sheet

 
| To | Run |
| --- | --- |
| List the running integrations | `camel ps` |
| See the state of one integration, with its problems | `camel status myapp` |
| See the routes and their counters | `camel get route` |
| See the busiest or slowest routes | `camel top route` |
| Find a `camel get` command | `camel get --help` |
| Stop, start, suspend or resume a route | `camel cmd stop-route myapp --id=orders` |
| See the messages waiting in a `seda` queue | `camel cmd browse myapp` |
| Send a message to a route | `camel cmd send myapp --endpoint=direct:price --body=Mug` |
| Tail the log | `camel log myapp` |
| Trace the messages through the routes | `camel trace myapp --action=start` |
| Stop an integration | `camel stop myapp` |

The commands take the name or the PID of an integration (`myapp` above). Most of them act on every running integration when you leave the name out. Add `--json` for output that a script reads, and `--watch` to refresh the output every two seconds, until you press Enter (or for as long as `--duration` says).

### More Commands

These have a page of their own:

 
| Page | Commands |
| --- | --- |
| [Logs, History and Tracing](camel-jbang-tracing.md) | `camel log`, `camel get history`, `camel trace`, `camel cmd logger`, `camel cmd span` |
| [Record and Replay Messages](camel-jbang-replay.md) | `camel trace --save`, `camel cmd replay`, `camel run --stub-answers` |
| [Diagnostics](camel-jbang-diagnostics.md) | Errors, blocked messages, memory leaks, heap and thread dumps, startup time, SQL and Kafka |
| [Chaos Commands](camel-jbang-chaos.md) | `camel cmd chaos-add` and the others, `camel get chaos` |
| [Semantic Commands](camel-jbang-semantic.md) | `camel semantic` |

## How the CLI reaches a running integration

An integration that `camel run` starts has the CLI connector (`camel-cli-connector`), which talks with the Camel CLI through files in the `~/.camel` directory of your home directory, named after the PID of the integration:

-   every second the integration writes its state to `<pid>-status.json` (and its traces, errors and history to files of their own): `camel ps`, `camel get`, `camel top` and the TUI read these files, so they answer at once and do not slow the integration down;
    
-   `camel cmd` writes an action, such as stop a route, to a `<pid>-action-<id>.json` file, and the integration answers in `<pid>-output-<id>.json`;
    
-   deleting the `<pid>` file stops the integration, which is what `camel stop` does.
    

The connector only works on the same machine and for the same user. It needs no port and no HTTP server.

![How the Camel CLI reaches a running integration through files in ~/.camel: the CLI connector writes the PID-status.json file every second, which camel ps, get, top and the TUI read; camel cmd writes a PID-action file that the connector reads and answers in a PID-output file; camel stop deletes the PID file, and the integration stops](_images/camel-cli-connector-files.svg)

## Controlling local Camel integrations

List running integrations with `ps`:

```bash
camel ps
  PID   NAME     READY  STATUS   AGE   TOTAL  FAIL  INFLIGHT
 92468  md-shop   1/1   Running  2m0s    119     0         0
```

TOTAL, FAIL and INFLIGHT count the exchanges of the integration: all of them, the failed ones, and the ones in progress now.

Stop by name or PID:

```bash
camel stop dude
Shutting down Camel integration (PID: 62506)
```

`camel stop` waits until the integration has stopped, up to `--timeout` (60 seconds by default). When it has not stopped in time, it exits with code `124`, and `--kill` stops it at once. Use `--no-wait` to return without waiting.

> **Note**
> The name is matched as a prefix — `camel stop d` stops all integrations starting with _d_ — unless an integration has exactly that name: with `dude` and `dude2` running, `camel stop dude` stops only `dude`, and `camel stop dude*` stops both. Append `!` to match only that name (`camel stop dude!`), or give the PID. A PID can be a running Camel integration or its launcher, such as the JBang launcher of `camel run`, whose pid test tools like Citrus keep. `camel stop` then stops the Camel integrations the launcher started, without signalling the launcher. A name or PID that matches nothing exits with code `3` (see [Exit Codes and Output](camel-jbang-exit-codes.md)).

Restart an integration (stop + re-launch):

```bash
camel restart dude
Stopping Camel integration: dude (PID: 62506)
Restarted Camel integration: dude (PID: 63010)
Log: ~/.camel/63010.log
```

`camel restart` waits until the integration has stopped, and until the new one has started, and prints the log file of the new integration (its output, the warnings and errors and what it prints otherwise, is in `~/.camel/<pid>-run.log`). When the new integration stops right away, it prints the end of the log and exits with code `1`; when it is still starting after `--timeout`, it exits with code `124` and leaves it running. An integration that `camel run` exports to run with `--runtime=camel-main`, `quarkus` or `spring-boot` is restarted by running its `camel run` again, which exports and builds the project again: give a longer `--timeout` when that takes more than a minute. When that `camel run` keeps running once the integration has stopped, as in `camel shell`, the integration itself is relaunched after 10 seconds.

Without a name, `camel stop` stops the integration that runs. When several run, it stops none and lists them (exit code `2`): give the name or PID of the one to stop, or stop them all with `--all`:

```bash
camel stop --all
Shutting down Camel integration (PID: 61818)
Shutting down Camel integration (PID: 62506)
```

### Watch mode

Most management commands support `--watch`, which shows the output full screen and refreshes it every two seconds:

```bash
camel ps --watch
```

Press Enter to stop watching, or give how long to watch with `--duration`, such as `--duration=1m`. Without an interactive terminal (in a script, or when an AI agent runs the command), `--watch` needs `--duration`; otherwise the output is shown once.

## Controlling Spring Boot and Quarkus integrations

By default, the CLI only manages integrations started with `camel run`. To manage Spring Boot or Quarkus applications, add the CLI connector dependency.

Spring Boot:

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-cli-connector-starter</artifactId>
</dependency>
```

Quarkus:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-cli-connector</artifactId>
</dependency>
```

## Running in background

Use `--background` to run an integration as a background process (Camel Main only):

```bash
$ camel run chuck.yaml --background
Running Camel Main: chuck in background with PID: 80093 (waiting to startup)
Camel Main: chuck (state: Running)
Log: /home/user/.camel/80093.log
```

Use `camel ps` to list, `camel log` to tail output, and `camel stop` to shut down.

The command waits up to 60 seconds for the integration to start, and reports any errors before returning. Set how long with `--background-wait`, such as `--background-wait=2m`, or do not wait with `--background-wait=false`. An integration that fails to start prints its log and exits with `1`. One that is still starting after the wait exits with `124`, and is left running.

The logging of the integration goes to `~/.camel/<pid>.log`, which `camel log` reads. Its output goes to `~/.camel/<pid>-run.log`, which `camel stop` removes: the warnings and errors of the logging, and what the integration prints otherwise, such as why it cannot start.

## Getting status

The `camel get` command (equivalent to `camel get context`) shows overall status:

```bash
camel get
  PID   NAME    CAMEL   PLATFORM  PROFILE  READY  STATUS   RELOAD  AGE  ROUTE  MSG/S  TOTAL  FAIL  INFLIGHT  LAST  SINCE-LAST
 49847  cheese  4.25.0  Camel     dev       1/1   Running     0/0   7s    1/1   0.06      4     0         0     0     1s/1s/-
 49907  bar     4.25.0  Camel     dev       1/1   Running     0/0   4s    1/1   0.02      1     0         0     7     2s/2s/-
```

The _Route_ column shows the started routes and all routes. The _Reload_ column shows the reloads and the failed reloads. The _Since Last_ column shows three time-since values: started/completed/failed. For example, `0s/0s/-` means the last started and completed message just happened with no failures yet. Use `--remote` to break down TOTAL into remote/total pairs.

> **Tip**
> Use `camel get --watch` for continuous updates. To pick one integration, give its name to `camel get context`, such as `camel get context cheese`: `camel get` itself takes no name.

### The camel get commands

`camel get` has a subcommand for each part of an integration. All of them take the name or PID of an integration (all integrations without it), `--json` and, except `camel get bean` and `camel get source`, `--watch`:

 
| Command | What it shows |
| --- | --- |
| `camel get context` | The integrations, with their Camel version, profile, routes and exchanges (same as `camel get`) |
| `camel get route` | The routes, with their counters and timings (see [Route status](#_route_status)) |
| `camel get group` | The route groups (see [Starting and stopping route groups](#_starting_and_stopping_route_groups)) |
| `camel get processor` | The steps (processors) of each route, with their counters and timings |
| `camel get endpoint` | The endpoints, how often each is used, and the size of the messages (see [Endpoints, consumers and producers](#_endpoints_consumers_and_producers)) |
| `camel get consumer` | The consumers (the `from` of the routes), with their state and polls |
| `camel get producer` | The producers (the `to` of the routes) |
| `camel get count` | The total and failed exchanges, as a number a script reads |
| `camel get rest` | The REST services of the REST DSL |
| `camel get platform-http` | The HTTP endpoints of the embedded HTTP server |
| `camel get service` | The network services the routes host or use, such as an HTTP server or a broker (see [Listing services](#_listing_services)) |
| `camel get properties` | The configuration properties, and where each comes from |
| `camel get variable` | The global and route variables |
| `camel get bean` | The beans in the registry, with their properties |
| `camel get source` | The source code of the routes |
| `camel get health` | The health checks (see [Health checks](#_health_checks)) |
| `camel get metric` | The Micrometer metrics (see [Observability with metrics](#_observability_with_metrics)) |
| `camel get circuit-breaker` | The circuit breakers (see [Circuit breaker status](#_circuit_breaker_status)) |
| `camel get history` | The steps of the last completed message (see [Message history](camel-jbang-tracing.md#_message_history)) |
| `camel get chaos` | The camel-chaos rules and report (see [Chaos rules](camel-jbang-chaos.md#_chaos_rules)) |
| `camel get sanitizer` | The violations the exchange sanitizer found (see [Exchange sanitizer](#_exchange_sanitizer)) |
| `camel get error, about, timeline, inflight, blocked, event` | Errors, what happened, inflight and blocked messages, events (see [Diagnostics](camel-jbang-diagnostics.md)) |
| `camel get startup-recorder, route-controller, internal-task, transformer, groovy` | Startup, route controller, internal tasks, data type transformers, Groovy (see [Diagnostics](camel-jbang-diagnostics.md)) |
| `camel get datasource, sql-trace, kafka, vault` | DataSources, SQL statements, Kafka consumers, vault secrets (see [Diagnostics](camel-jbang-diagnostics.md)) |

See [camel get](jbang-commands/camel-jbang-get.md) for the options of each command.

### The state of one integration in one call

`camel status` shows one integration, with what `camel get route`, `camel get health`, `camel get error` and `camel log` show, in one command. That is what an AI agent wants after it has run or changed an integration.

It starts with what is wrong, in a few words each: a route that is not started or has failed exchanges, a health check that is down, a failed reload, or a heap that is nearly full (`Problems: none` when all is well). Then it shows:

-   the state and uptime, the folder the integration was started from, and its files (the files of its routes, and the properties files it loaded)
    
-   the exchanges, and the oldest inflight one with where it is now (when the inflight exchanges are listed, as in dev mode)
    
-   each route with its counters, its file and line, and its last error
    
-   the health checks that are down
    
-   the HTTP server with its endpoints and management endpoints
    
-   the last errors
    
-   the reloads of dev mode, with the outcome of the last one
    
-   the Java version, heap, threads and garbage collections of its JVM
    
-   the end of its log
    

For example, as one JSON document:

```bash
camel status cheese --json
```

With `--json` it prints one document: `problems` is an empty list when all is well, the routes have the fields of `camel get route --json`, `uptime` is in millis, and the log records are newest first.

Without a name it shows the only integration that runs. `--log-lines` and `--errors` set how many log records and errors to show (20 and 5 by default).

## Route status

See the routes of all running integrations, with their counters and timings:

```bash
camel get route
  PID   NAME     ID      FROM                REMOTE  STATUS   AGE   COVER  MSG/S  TOTAL  FAIL  INFLIGHT  MEAN  MIN  MAX  LAST  DELTA  SINCE-LAST
 92468  md-shop  hello   rest://get:/api:/…    x     Started  4m16s    0/1   0.00      0     0         0          0    0                     -/-/-
 92468  md-shop  orders  seda://orders               Started  4m16s    1/1   0.50    128     0         0     0    0    1     0      0      1s/1s/-
 92468  md-shop  parked  seda://parked               Stopped           0/1   0.00      0     0         0          0    0                     -/-/-
 92468  md-shop  price   direct://price              Started  4m16s    2/2   0.00      1     0         0     2    2    2     2     +2  4m16s/4m16s/-
 92468  md-shop  tick    timer://tick?incl…          Started  4m16s    5/5   0.50    128     0         0     0    0    3     0      0      1s/1s/-
```

 
| Column | Meaning |
| --- | --- |
| `REMOTE` | `x` when the route starts from a remote endpoint, such as HTTP, Kafka or JMS |
| `COVER` | The steps of the route that have processed a message, of all its steps |
| `MSG/S` | The messages per second |
| `MEAN, MIN, MAX` | The processing time, in millis |
| `LAST, DELTA` | The processing time of the last message, and how much it changed from the one before |
| `SINCE-LAST` | The time since the last message started, completed and failed |

Use `--wide-uri` to show the full endpoint URIs, `--filter` to show only some routes (by id, or a pattern such as `order*`), and `--running` to show only the routes that run.

Use `--remote` to break down TOTAL, FAIL and INFLIGHT into remote/total pairs: the exchanges that came from a remote endpoint, such as Kafka or HTTP, of all the exchanges of the route. A route with a remote consumer has only remote exchanges, and a route such as `direct:audit` has the remote exchanges of the routes that call it. The same works with `camel get processor --remote` and `camel top route --remote`, and the JSON of these commands has the remote counters as `remoteTotal`, `remoteFailed` and `remoteInflight`.

Use `--checksum` to show the [checksum and revision](routes.md#_route_checksum_and_revision) of each route. The checksum is the same in every run while the route is not changed, so comparing it with an earlier run tells which routes changed; the revision counts the times a reload changed the route since the integration started. The JSON output (`--json`) always has them, as `checksum` and `revision`.

`camel get processor` shows the same for each step of the routes:

```bash
camel get processor md-shop
  PID   NAME     ID            PROCESSOR                STATUS   TOTAL  FAIL  INFLIGHT  MEAN  MIN  MAX  LAST  DELTA  SINCE-LAST
 92468  md-shop  tick          timer://tick?includeMe…  Started    132     0         0     0    0    3     0      0        2s/-
                 setVariable1    setVariable            Started    132     0         0     0    0    0     0      0        2s/-
                 setBody1        setBody                Started    132     0         0     0    0    0     0      0        2s/-
                 to1             to                     Started    132     0         0     0    0    0     0      0        2s/-
                 to2             to                     Started    132     0         0     0    0    0     0      0        2s/-
```

## Endpoints, consumers and producers

`camel get endpoint` lists the endpoints of an integration, in (consumed) and out (sent to), with how often each was used and the size of the messages. Remote endpoints, such as HTTP or Kafka, have the scope `remote`:

```bash
camel get endpoint md-shop
  PID   NAME      AGE   DIR  TOTAL  STUB  SCOPE     BODY-SIZE  HDR-SIZE  URI
 92468  md-shop  4m19s   in      0        internal          -         -  seda://parked
 92468  md-shop  4m19s  out    128        internal        8 B      81 B  seda://parked
 92468  md-shop  4m19s   in    128        internal        0 B      81 B  timer://tick?includeMetadata=true&period=2000
 92468  md-shop  4m19s   in      0        remote            -         -  platform-http:///api/hello?httpMethodRestrict=GET
 92468  md-shop  4m19s   in    128        internal        8 B      81 B  seda://orders
 92468  md-shop  4m19s  out    128        internal        8 B      81 B  seda://orders
```

Use `--filter` to show the endpoints whose URI matches, such as `--filter=kafka*`, `--filter-direction=in` or `out`, and `--verbose` for the smallest and largest message sizes. The STUB column marks the endpoints that `camel run --stub` replaced.

`camel get consumer` shows the consumers that the routes start from, with their state, the messages in progress (INFLIGHT) and, for a polling consumer, the number of polls. `camel get producer` shows the producers the routes send to:

```bash
camel get consumer md-shop
  PID   NAME      AGE   ID      STATUS   TYPE                INFLIGHT  POLL  SINCE-LAST     URI
 92468  md-shop  4m19s  tick    Started  Timer                      0   128        1s/1s/-  timer://tick?includeMetadata=true&period=2000
 92468  md-shop  4m19s  orders  Started  Seda                       0              1s/1s/-  seda://orders
 92468  md-shop  4m19s  price   Started  Direct                     0        4m16s/4m16s/-  direct://price
 92468  md-shop  4m19s  hello   Started  DefaultPlatformHt…         0                -/-/-  platform-http:///api/hello?httpMethodRestrict=GET

camel get producer md-shop
  PID   NAME      AGE   ID    STATUS   TYPE  URI
 92468  md-shop  4m19s  tick  Started  Seda  seda://orders
 92468  md-shop  4m19s  tick  Started  Seda  seda://parked
```

`camel get count` prints only the total and failed exchanges. With `--total` or `--fail` it prints just that number, for a script to read:

```bash
camel get count md-shop
  PID   NAME     AGE  TOTAL  FAIL
 88977  md-shop  19s     12     0
```

### HTTP and REST endpoints

`camel get rest` lists the REST services of the [REST DSL](rest-dsl.md), and `camel get platform-http` the HTTP endpoints of the embedded HTTP server, with the port they are served on:

```bash
camel get rest md-shop
  PID   NAME     URL                       METHOD  CONTENT-TYPE
 88977  md-shop  http://0.0.0.0/api/hello  GET

camel get platform-http md-shop
  PID   NAME     URL                             METHOD  CONTENT-TYPE
 88977  md-shop  http://0.0.0.0:57339/api/hello  GET
```

## Configuration, variables, beans and source

`camel get properties` lists the configuration properties of an integration, with the file or other place each comes from. Values that look secret, such as passwords and access keys, are masked (`--mask=false` shows them). `--startup` lists only the properties of the startup, and `--internal` adds the properties Camel sets itself:

```bash
camel get properties md-shop
  PID   NAME     LOCATION                KEY                         VALUE
 92468  md-shop  application.properties  camel.main.name             md-shop
 92468  md-shop  application.properties  shop.greeting               Hi
```

`camel get variable` lists the [variables](variables.md) in the global and route repositories (the variables of an exchange live only as long as the exchange):

```bash
camel get variable md-shop
  PID   NAME      REPO       TYPE       KEY          VALUE
 91924  md-shop  global  ….lang.String  lastOrder  Order 2
```

`camel get bean` lists the beans in the registry, with their properties. Use `--filter` to pick beans by name, `--scope=user` to leave out the beans of Camel, Spring, Quarkus and the JDK, and `--dsl` to show only the beans declared in YAML or XML:

```bash
camel get bean md-shop --dsl
```

`camel get source` prints the source code of the routes, with line numbers. `--filter` picks the files by name. To see which lines of the source are the busiest, use `camel top source` (see [Top status](#_top_status)).

## Top status

The `camel top` commands show what uses the most: memory, or processing time. Like the Linux `top` command, use `--watch` to keep them on screen.

 
| Command | What it shows |
| --- | --- |
| `camel top` | The integrations, sorted by heap memory (same as `camel top context`) |
| `camel top route` | The routes, sorted by the slowest mean processing time |
| `camel top group` | The route groups, sorted by the slowest mean processing time |
| `camel top processor` | The steps of the routes, sorted by the slowest mean processing time |
| `camel top source` | The source lines of the slowest steps, with their counters and timings |

`camel top` shows the JVM of each integration:

```bash
camel top
  PID   NAME    JAVA      CAMEL   PLATFORM  STATUS   AGE  LOAD       HEAP      NON-HEAP     GC      THREADS
 49907  bar     25.0.5.1  4.25.0  Camel     Running   4s  0/0/0  44/72/536 MB  62/64 MB  20ms (14)    22/22
 49847  cheese  25.0.5.1  4.25.0  Camel     Running   7s  0/0/0  44/78/536 MB  62/64 MB  22ms (14)    22/22
```

Columns: LOAD = the average load (inflight messages, not CPU) over 1, 5 and 15 minutes, HEAP = used/committed/max, NON-HEAP = used/committed, GC = time (runs), THREADS = current/peak.

`camel top route` shows the routes, the slowest first:

```bash
camel top route
  PID   NAME     ID      FROM                REMOTE  STATUS    AGE   LOAD   TOTAL  FAIL  INFLIGHT  MEAN  MIN  MAX  SINCE-LAST
 92468  md-shop  price   direct://price              Started  4m16s  0/0/0      1     0         0     2    2    2  4m16s/4m16s/-
 92468  md-shop  hello   rest://get:/api:/…    x     Started  4m16s  0/0/0      0     0         0          0    0          -/-/-
 92468  md-shop  orders  seda://orders               Started  4m16s  0/0/0    128     0         0     0    0    1        1s/1s/-
 92468  md-shop  parked  seda://parked               Stopped         0/0/0      0     0         0          0    0          -/-/-
 92468  md-shop  tick    timer://tick?incl…          Started  4m16s  0/0/0    128     0         0     0    0    3        1s/1s/-
```

`camel top source` shows the code of the slowest steps, with the line of each step marked by `-->`:

```text
camel top source md-shop
Route: tick	Source: file:shop.camel.yaml:19 Total: 10 Mean: 0 Max: 0 Min: 0 Last: 0
  17:                 name: count
  18:                 simple: "${exchangeProperty.CamelTimerCounter}"
  19: -->         - setBody:
  20:                 simple: "Order ${variable.count}"
  21:             - to:
```

## Visualizing routes

Render a visual diagram of routes in a running integration:

```bash
camel cmd route-diagram myApp
```

This prints a Unicode route diagram in the terminal. Use `--theme=ascii` for plain text, or `--output=diagram.png --theme=light` to save as an image. A route diagram draws the steps of each route. With `--errors`, its `onException` clauses are drawn as well, in a frame of their own below its steps, with where its failures go.

You can also render diagrams directly from source files (no running process needed):

```bash
camel cmd route-diagram my-route.yaml
```

Show how routes connect to each other and to external systems with the topology view. The routes that a route calls are drawn from left to right in the order it calls them:

```bash
camel cmd route-topology myApp
camel cmd route-topology myApp --external
```

The `--external` flag includes external systems (Kafka, databases, etc.) as nodes in the graph. They are in the order of the routes that use them, so that few lines cross. An arrow that points up, to the route, is a system that the route reads from with a `pollEnrich` or a `poll`.

With a `--theme`, the `--description` flag shows the description of a route instead of its id. An external system then has the description of the `to` (or `toD`, `wireTap`, `enrich`, `pollEnrich`, `poll`) that uses it, or of the `from` of the route, instead of its address. This helps when the address is a property placeholder:

```yaml
- route:
    id: pay
    description: Pay the order
    from:
      uri: direct:pay
      steps:
        - to:
            uri: "{{payment.url}}"
            description: Payment provider
```

In an image (`--output=topology.png`), an external system has an icon for what it is, such as HTTP, messaging or a database, and its protocol below its description.

With a `--theme`, a route that is reached only while a failure is handled (such as the target of a dead letter channel) is at the right of the other routes, marked as a warning, and says which routes its failures come from. The `--errors` flag draws these routes in a frame of their own below the others instead, and in text also how the failures are handled. With `--external` as well, the external systems only they use are in the frame too. Routes created by Kamelets are hidden, as they are an implementation detail of the Kamelet; use `--kamelets` to include them. Both commands include live metrics by default — use `--metric=false` to disable.

> **Tip**
> The [Camel TUI](camel-jbang-tui.md) shows route diagrams and topology interactively.

## Starting and stopping routes

Stop all routes in an integration:

```bash
camel cmd stop-route chuck
```

Start them again:

```bash
camel cmd start-route chuck
```

Without a name, the command applies to all integrations: `camel cmd stop-route` / `camel cmd start-route`.

Target a specific route with `--id`:

```bash
camel cmd start-route --id=route1
```

Scope to a specific integration by adding its name:

```bash
camel cmd start-route bar --id=route1
```

> **Tip**
> Separate multiple IDs with commas: `--id=route1,hello`.

A suspended route takes no new messages until it is resumed, but it is not shut down as a stopped route is. A route whose consumer cannot be suspended is stopped instead, and a route that is not started is left as it is:

```bash
camel cmd suspend-route md-shop --id=tick
camel cmd resume-route md-shop --id=tick
```

`camel get route` shows the route as `Suspended` meanwhile.

### Resetting the statistics

`camel cmd reset-stats` sets the counters and timings of the routes and their steps back to zero, for example before a load test, so that `camel get route` and `camel top` show only what happens from now on. Without a name it resets all integrations:

```bash
camel cmd reset-stats md-shop
```

## Starting and stopping route groups

Routes with the same `group` form a route group, which you can watch and start or stop as one. View the status of the groups (the sum of the routes in each group):

```bash
camel get group
  PID   NAME  GROUP   ROUTES  STATUS   AGE  COVER  TOTAL  FAIL  INFLIGHT  MEAN  MIN   MAX   LAST  DELTA  SINCE-LAST
 53173  foo   first        2  Started   8s    4/4     15     0         1   504   501   511   502     -3     0s/0s/-
 53173  foo   second       3  Started  40s    7/7      8     0         0  2260  2256  2263  2263     +6     5s/2s/-
```

Stop a group:

```bash
camel cmd stop-group foo --id=first
```

Start it again:

```bash
camel cmd start-group foo --id=first
```

Group commands work the same way as route commands (see above).

## Enabling and disabling EIPs

Disable individual processors at runtime without changing source code. List processors with `camel get processor`, then disable by id:

```bash
camel cmd disable-processor --id=log1
```

Re-enable a specific processor or all at once:

```bash
camel cmd enable-processor --id=log1
camel cmd enable-processor
```

> **Tip**
> Separate multiple IDs with commas: `--id=log1,log2,setBody2`.

## Browsing pending messages

`camel cmd browse` shows the messages that wait in the endpoints that keep them, such as the queues of `seda`: for example the messages that a stopped or slow route has not taken yet. Without `--endpoint` it lists the endpoints with the number of messages in each:

```bash
camel cmd browse md-shop
  PID   NAME      AGE   SIZE   SINCE    ENDPOINT
 92468  md-shop  4m20s     0            seda://orders
 92468  md-shop  4m20s   129  4m17s/1s  seda://parked
```

With `--endpoint` (a URI, a pattern or a route id) and `--dump` it shows the messages. `--limit` sets how many messages to show from the start (100 by default) and `--tail` how many from the end:

```bash
camel cmd browse md-shop --endpoint=seda:parked --dump --tail=1
Browse Message: (132/132)
 Endpoint  seda://parked
 Message   (DefaultMessage)
 Header    (Long)                     CamelMessageTimestamp  1798305611118 (2026-12-26 18:20:11 / 1s ago)
 Header    (Date)                       CamelTimerFiredTime  Sat Dec 26 18:20:11 CET 2026
 Body      (String) (size: 9 bytes)
 Order 132
```

Browsing does not take the messages off the queue. Use `--show-headers=false`, `--only-body` and `--pretty` to change what is shown, and `--json` for a script.

> **Tip**
> The endpoints that `camel run --stub` replaced are browsed with `camel cmd stub` (see [Tips](camel-jbang-tips.md)).

## The camel cmd commands

`camel cmd` performs an action in a running integration. The commands take the name or PID of the integration.

 
| Command | What it does |
| --- | --- |
| `camel cmd start-route, stop-route, suspend-route, resume-route` | Start, stop, suspend or resume routes (see [Starting and stopping routes](#_starting_and_stopping_routes)) |
| `camel cmd start-group, stop-group` | Start or stop route groups (see [Starting and stopping route groups](#_starting_and_stopping_route_groups)) |
| `camel cmd enable-processor, disable-processor` | Turn steps of the routes on or off (see [Enabling and disabling EIPs](#_enabling_and_disabling_eips)) |
| `camel cmd reset-stats` | Reset the counters and timings (see [Resetting the statistics](#_resetting_the_statistics)) |
| `camel cmd browse` | Show the messages waiting in endpoints (see [Browsing pending messages](#_browsing_pending_messages)) |
| `camel cmd stub` | Show the endpoints that `camel run --stub` replaced, and their messages |
| `camel cmd send, receive` | Send messages to endpoints, and receive messages from them (see [Development Tools](camel-jbang-devtools.md)) |
| `camel cmd replay` | Send recorded messages again, and compare the answers (see [Replaying recorded messages and comparing the answers](camel-jbang-replay.md#_replaying_recorded_messages_and_comparing_the_answers)) |
| `camel cmd logger` | Show or change the logging levels (see [Configuring logging levels](camel-jbang-tracing.md#_configuring_logging_levels)) |
| `camel cmd reload, load` | Reload the routes, or load more routes (see [Running](camel-jbang-running.md)) |
| `camel cmd route-diagram, route-topology` | Draw the routes, and how they connect (see [Visualizing routes](#_visualizing_routes)) |
| `camel cmd route-structure, route-dump` | Show the routes as a tree, or dump them as YAML, XML or Java (see [Diagnostics](camel-jbang-diagnostics.md)) |
| `camel cmd span` | Show the OpenTelemetry spans (see [OpenTelemetry spans](camel-jbang-tracing.md#_opentelemetry_spans)) |
| `camel cmd chaos-add, chaos-change, chaos-remove, chaos-clear, chaos-load, chaos-suggest` | Work with camel-chaos rules (see [Chaos rules](camel-jbang-chaos.md#_chaos_rules)) |
| `camel cmd chaos-explore, chaos-explore-start, chaos-explore-finish, chaos-experiment` | Explore with camel-chaos (see [Chaos explorations](camel-jbang-chaos.md#_chaos_explorations)) |
| `camel cmd thread-dump, heap-dump, heap-histogram, memory-leak, gc` | Look into the JVM (see [Diagnostics](camel-jbang-diagnostics.md)) |
| `camel cmd sql` | Run a SQL statement on a DataSource (see [Diagnostics](camel-jbang-diagnostics.md)) |

See [camel cmd](jbang-commands/camel-jbang-cmd.md) for the options of each command.

## Developer Console

Enable the web-based developer console with `--console`:

```bash
camel run hello.java --console
```

The console is accessible at [http://localhost:8080/q/dev](http://localhost:8080/q/dev) and provides insights into routes, performance, and EIP-level metrics. The endpoints support both HTTP GET and POST.

When running with [another runtime](camel-jbang-running.md#_runtimes), the console is served where that runtime puts it:

  
| Runtime | `--console` | `--console --observe` |
| --- | --- | --- |
| jbang, Camel Main | `[http://localhost:8080/q/dev](http://localhost:8080/q/dev)` | `[http://localhost:9876/q/dev](http://localhost:9876/q/dev)` (on the management port) |
| Spring Boot | `[http://localhost:8080/actuator/camel](http://localhost:8080/actuator/camel)` (the `camel` actuator endpoint) | `[http://localhost:9876/observe/camel](http://localhost:9876/observe/camel)` |
| Quarkus | `[http://localhost:8080/q/camel/dev-console](http://localhost:8080/q/camel/dev-console)` | `[http://localhost:8080/q/camel/dev-console](http://localhost:8080/q/camel/dev-console)` |

The console has no authentication, so it is meant for development only. `camel export --console` therefore includes the console dependency in the exported project, but only enables it in `application-dev.properties`, so the console is there when the project runs with the dev profile (`camel.main.profile=dev` with Camel Main, `spring.profiles.active=dev` with Spring Boot, and `quarkus:dev` with Quarkus) and not in a production build. With `camel export --profile=dev` the dev profile is flattened into `application.properties`, and so is the console.

GET with query parameters:

```bash
curl -s -H "Accept: application/json" http://0.0.0.0:8080/q/dev/top/ | jq
```

POST with a JSON body (avoids URL length limits for large payloads):

```bash
curl -s -X POST -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"language":"simple","template":"${body}","body":"hello"}' \
  http://0.0.0.0:8080/q/dev/eval-language | jq
```

## OpenAPI Swagger UI

For integrations using the [REST DSL](rest-dsl.md), you can browse the generated OpenAPI document in Swagger UI (similar to Hawtio for JMX):

```bash
camel run hello.java --openapi-ui
```

Swagger UI is served at [http://localhost:8080/q/openapi](http://localhost:8080/q/openapi). The OpenAPI JSON document is at [http://localhost:8080/q/openapi.json](http://localhost:8080/q/openapi.json) (configured automatically via `camel.rest.apiContextPath`).

You can combine this with REST routes defined in Java, YAML, or XML DSL. The flag also works on `camel run --dev` and adds `camel-openapi-java`, `camel-platform-http-main` and the `org.webjars:swagger-ui` webjar (with the Swagger UI assets) to the runtime classpath when needed.

## Health checks

View health check status:

```bash
camel get health
  PID   NAME        AGE  ID              RL  STATUS   RATE     SINCE    MESSAGE
 98231  md-metrics  47s  camel/context   RL    UP    90/86/-  0s/42s/-
```

The RL column shows whether the check is a readiness ® or liveness (L) check, or both. The RATE column shows total/success/failure counts. SINCE shows time-since for each. When a check starts failing, e.g., `77/-/3` means 77 total, 0 consecutive successes, 3 consecutive failures.

Use `--level=full` for consumer and route-level checks. Use `--trace` to show exception stack traces:

```bash
camel get health --trace
  PID   NAME      AGE   ID                                        RL  STATUS   RATE       SINCE     MESSAGE
 61038  mykafka  6m19s  camel/context                             R   UP    187/187/-  1s/6m16s/-
 61038  mykafka  6m19s  camel/kafka-consumer-kafka-not-secure...  R  DOWN   187/-/187  1s/-/6m16s  KafkaConsumer is not ready - Error: Invalid url in bootstrap.servers: value

------------------------------------------------------------------------------------------------------------------------
                                                       STACK-TRACE
------------------------------------------------------------------------------------------------------------------------
	PID: 61038
	NAME: mykafka
	AGE: 6m19s
	CHECK-ID: camel/kafka-consumer-kafka-not-secured-source-1
	STATE: DOWN
	RATE: 187
	SINCE: 6m16s
	METADATA:
		bootstrap.servers = value
		group.id = 7d8117be-41b4-4c81-b4df-cf26b928d38a
		route.id = kafka-not-secured-source-1
		topic = value
	MESSAGE: KafkaConsumer is not ready - Error: Invalid url in bootstrap.servers: value
	org.apache.kafka.common.KafkaException: Failed to construct kafka consumer
		at org.apache.kafka.clients.consumer.KafkaConsumer.<init>(KafkaConsumer.java:823)
		at org.apache.kafka.clients.consumer.KafkaConsumer.<init>(KafkaConsumer.java:664)
		at org.apache.kafka.clients.consumer.KafkaConsumer.<init>(KafkaConsumer.java:645)
		at org.apache.kafka.clients.consumer.KafkaConsumer.<init>(KafkaConsumer.java:625)
		at org.apache.camel.component.kafka.DefaultKafkaClientFactory.getConsumer(DefaultKafkaClientFactory.java:34)
		at org.apache.camel.component.kafka.KafkaFetchRecords.createConsumer(KafkaFetchRecords.java:241)
		at org.apache.camel.component.kafka.KafkaFetchRecords.createConsumerTask(KafkaFetchRecords.java:201)
		at org.apache.camel.support.task.ForegroundTask.run(ForegroundTask.java:123)
		at org.apache.camel.component.kafka.KafkaFetchRecords.run(KafkaFetchRecords.java:125)
		at java.base/java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:515)
		at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
		at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1128)
		at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:628)
		at java.base/java.lang.Thread.run(Thread.java:829)
	Caused by: org.apache.kafka.common.config.ConfigException: Invalid url in bootstrap.servers: value
		at org.apache.kafka.clients.ClientUtils.parseAndValidateAddresses(ClientUtils.java:59)
		at org.apache.kafka.clients.ClientUtils.parseAndValidateAddresses(ClientUtils.java:48)
		at org.apache.kafka.clients.consumer.KafkaConsumer.<init>(KafkaConsumer.java:730)
		... 13 more
```

> **Tip**
> Run `camel get health --help` for all options.

## Listing services

List the network services that the routes of the running integrations host or use, such as an HTTP server, a TCP server or a broker:

```bash
camel get service
  PID   NAME     COMPONENT      DIR  ROUTE  PROTOCOL  SERVICE               TOTAL  ENDPOINT
 92468  md-shop  platform-http  in   hello  http      http://0.0.0.0:57424      0  platform-http:///api/hello?httpMethodRestrict=GET
```

DIR is `in` when a route consumes from the service, such as an HTTP server the integration hosts, and `out` when a route sends to it, such as a broker. TOTAL counts the messages. Use `--metadata` to show more details of the services that have them.

> **Note**
> Components must advertise services via the [Developer Console](camel-console.md) to appear here.

## Observability with metrics

Enable Micrometer metrics with `--observe` or configure in `application.properties`:

```properties
# enable HTTP management server with metrics
camel.management.enabled=true
camel.management.metricsEnabled=true

# turn on micrometer metrics
camel.metrics.enabled=true
# include more camel details
camel.metrics.enableMessageHistory=true
# include additional out-of-the-box micrometer metrics for cpu, jvm and used file descriptors
camel.metrics.binders=processor,jvm-info,file-descriptor
```

Access metrics at [http://localhost:8080/observe/metrics](http://localhost:8080/observe/metrics) or from the CLI:

```bash
$ camel get metric --filter='camel*'
  PID   NAME        TYPE     METRIC                          ID                VALUE  MEAN  MAX  TOTAL
 98231  md-metrics  timer    camel.exchange.event.notifier   tick                 35     1   21     48
 98231  md-metrics  gauge    camel.exchanges.last.timestamp        1.798305598606E12
 98231  md-metrics  counter  camel.exchanges.succeeded                            35
 98231  md-metrics  counter  camel.exchanges.succeeded       tick                 35
 98231  md-metrics  counter  camel.exchanges.total                                35
 98231  md-metrics  counter  camel.exchanges.total           tick                 35
 98231  md-metrics  timer    camel.route.policy                                   35     1    7     26
 98231  md-metrics  timer    camel.route.policy              tick                 35     1    7     27
 98231  md-metrics  gauge    camel.routes.added                                    1
 98231  md-metrics  gauge    camel.routes.running                                  1
```

The ID column has the route (and step) of the metric, when it has one.

Use `--filter` for the metrics of a type, or with a name or tags that contain the text or match a pattern such as `timer*`, `--custom` to leave out the metrics of Camel itself, and `--all` to include the metrics that are still `0`.

## Circuit breaker status

View the state of [Circuit Breakers](../components/4.22.x/eips/circuitBreaker-eip.md):

```bash
camel get circuit-breaker
  PID   NAME  COMPONENT     ROUTE   ID               STATE      PENDING  SUCCESS  FAIL  REJECT  FALLBACK  TIMEOUT
 56033  mycb  resilience4j  route1  circuitBreaker1  HALF_OPEN        5        2     3       0         3        1
```

REJECT counts the calls the open breaker refused without calling the service, FALLBACK the calls the `onFallback` answered (failed, timed out and rejected calls alike), and TIMEOUT the calls that hit the configured timeout, which the breaker otherwise counts as plain failures. A BULKHEAD column with the calls rejected by a full bulkhead is shown when a bulkhead is configured.

> **Tip**
> Use `camel get circuit-breaker --watch` for continuous updates.

## Exchange sanitizer

With [camel-sanitizer](../components/next/others/sanitizer.md) (`camel run --sanitizer`), a running integration reports where the processors of its routes break the contract of `AsyncProcessor`, such as a callback called twice or a processor that throws instead of calling its callback (rule R1), or one that returns a value other than the one its callback is called with (rule R3), and warns about a step whose callback has not come (still pending). With `camel.sanitizer.checks=callback,commit,threads` it also reports where the commit of a consumer runs twice, never, or with the outcome of another exchange (rule R2, which is on by default only in tests, as it costs more per message):

```bash
camel run * --sanitizer
camel run * --sanitizer --prop camel.sanitizer.checks=callback,commit,threads
camel get sanitizer
camel get sanitizer myapp --report
```

`camel get sanitizer` lists the violations with their rule, kind, route, step, processor and exchange; `--report` shows the counts per rule and per kind, the commits followed (with R2), each violation with its threads and stacks, and the still pending warnings. The sanitizer is on with profile `dev`, the default of `camel run`, and never with profile `prod`. The report holds ids, names, threads, stacks and the class and message of an exception, never bodies or headers (an exception message can still carry message data).

## Using Jolokia and Hawtio

[Hawtio](https://hawt.io/) provides a web console for inspecting Camel integrations via JMX, including route visualization with live performance metrics.

Attach the Jolokia JVM agent to a running integration (by PID or name):

```bash
camel jolokia 62506
Started Jolokia for PID 62506
http://127.0.0.1:8778/jolokia/
```

Then launch Hawtio (automatically downloads and opens in browser):

```bash
camel hawtio
```

In Hawtio, click the _Discover_ tab to see all local Jolokia agents, then click the green _lightning_ icon to connect.

Or do it in one command — attach Jolokia and launch Hawtio together:

```bash
camel hawtio dude
```

Uninstall Jolokia when done:

```bash
camel jolokia 62506 --stop
```

> **Tip**
> Run `camel hawtio --help` for options.

## See Also

-   [Diagnostics](camel-jbang-diagnostics.md) — errors, memory leaks, heap and thread dumps, startup, SQL and Kafka
    
-   [Camel Kubernetes Plugin](camel-jbang-kubernetes.md) — deploy and manage Camel integrations on Kubernetes
    
-   [Camel Testing Plugin](camel-jbang-test.md) — write and run automated tests with Citrus