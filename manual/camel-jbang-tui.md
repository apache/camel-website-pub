# Camel TUI

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel TUI is a terminal dashboard for developing, prototyping and understanding Camel integrations. It finds the integrations that run on your machine and shows them in tabs: the source with inline documentation, the route topology, the messages as they flow through the processors, the history of an exchange step by step, and the JVM underneath. Deeper screens cover Kafka, SQL, memory leaks, JFR and CVE audits.

Start it with `camel tui`.

> **Note**
> Development only
>
> Camel TUI is a tool for development. It is **not** for monitoring integrations in production.
>
> It has no security and no user permissions: the developer who runs it, or an AI agent connected to it, has full control over the local Camel integrations — running and stopping them, changing their source, sending messages to them and running commands.

![The Overview with three running integrations: their state, messages per second and response times in a table, the message rate of the selected orders integration as a chart, and the end of its log](_images/jbang/camel-tui-overview.png)

## Key Features

-   **Run anything** — your own routes, the built-in examples, or an existing Spring Boot or Quarkus project ([Getting started](camel-jbang-tui-getting-started.md)).
    
-   **Write routes with help** — a [source editor](camel-jbang-tui-source-editor.md) that checks YAML, Java and XML routes as you type, completes endpoint options, fixes problems and shows the live run data of each line.
    
-   **See the integration** — the [diagram](camel-jbang-tui-diagram.md) from the architecture down to one route, with live message counts.
    
-   **Watch and troubleshoot** — [the timeline, message history, errors, traces](camel-jbang-tui-observe.md), and deep dives into Kafka, SQL, memory leaks, JFR and CVEs.
    
-   **Ask the AI** — the [AI panel](camel-jbang-tui-ai.md) (`F8`) with a hosted or a local model, and [AI coding agents](camel-jbang-tui-ai-agents.md) that see and drive the TUI over MCP and ACP.
    
-   **Make it yours** — [themes, settings](camel-jbang-tui-settings.md), the embedded shell and browser access.
    
-   **Show it** — [screenshots, captions and demo recordings](camel-jbang-tui-recording.md) as animated GIFs, scripted as a tape that you or an AI agent writes.
    

## Getting Started

```bash
camel run my-route.yaml   # in one terminal
camel tui                 # in another: finds every running integration

camel tui .               # or open a project directory and press F10 to run it
```

No route yet? Press `F2` and pick _Run an example…​_ to run one of the built-in examples on Camel Main, Spring Boot, Quarkus or JBang.

See [Camel TUI Getting Started](camel-jbang-tui-getting-started.md) for each way to start, and for connecting existing Spring Boot and Quarkus applications.

> **Tip**
> Press `F1` or `?` on any screen for context-sensitive help. Keyboard shortcuts are always shown in the footer bar.

## Tabs Overview

The TUI organizes information into tabs. Press the number keys `1` through `0` to jump directly to a tab, or `Shift+F2` to go to a tab by name.

  
| Key | Tab | What it shows |
| --- | --- | --- |
| 1 | Overview | About an integration, what it does and what has happened, or all running integrations and infrastructure services. Start here. |
| 2 | Source | File explorer and editor for your project code, with Camel checks, completion and documentation. |
| 3 | Log | The log of the integration, with search, highlights and a compact view. |
| 4 | Timeline | Per second, the errors and what each route did, and the failed, handled and slowest exchanges of a second. |
| 5 | Diagram | The architecture, the route topology and the steps of each route. |
| 6 | Routes | Route list with message counts, throughput and processing times. |
| 7 | Endpoints | All registered endpoints with usage statistics, their documentation, and the WSDL of a `cxf` endpoint. |
| 8 | Inspect | Message history and tracing — step through exchanges processor by processor. |
| 9 | Errors | Failures with stack traces and exchange context. |
| 0 | More | 40 more tabs in six groups (see below). |

An opened project that is not running yet has only the Overview, Source and Upgrade (key `3`) tabs (and Tests, once a Citrus test was run from it). The Log tab and the Overview are there for an infrastructure service.

The tab headers have badges with live counts: the number of running integrations on Overview, the routes on Routes, the endpoints on Endpoints, the kept exchanges on Inspect (`(*)` while tracing), the errors on Errors (in red), and the open circuit breakers on More (`(1 OPEN)`, in red).

### The More tabs

Key `0` opens the _More_ menu, a popup with the other tabs in six groups. Press the highlighted letter of a tab to open it; when several tabs share a letter, pressing it again moves to the next one, and `Enter` opens the selected tab. `Up`/`Down` move one entry, `PgUp`/`PgDn` to the previous or next group, and `Esc` closes the menu.

A tab is listed only when the selected integration has what it shows:

  
| Group | Tab | Listed when |
| --- | --- | --- |
| Routing | Browse Endpoints | the integration has a browsable endpoint, such as `seda` |
| Consumers | always |
| HTTP | the integration has HTTP endpoints (needs the `platform-http` dev console) |
| Inflight | always |
| Producers | the integration has producers |
| Route Controller | the integration runs the supervising route controller |
| Observability | Chaos | the integration runs with [camel-chaos](../components/next/others/chaos.md) (`camel run --chaos`) |
| Circuit Breaker | camel-resilience4j or camel-microprofile-fault-tolerance is in use |
| Health | always |
| Metrics | camel-micrometer is in use |
| Network Services | the integration talks to the network (HTTP listeners, Kafka, databases…​) |
| Exchange Events | always |
| Recovery Tasks | a component has a recovery task running, such as a reconnect |
| OTel Spans | OpenTelemetry is in use |
| JFR | camel-jfr is in use (`camel run --jfr`) |
| AI | Semantic | the integration publishes the semantic metadata of the [Semantic language](../components/next/languages/semantic-language.md) |
| Ollama | an Ollama server answers on this machine |
| Data | JDBC DataSource | the integration has a `DataSource` |
| Kafka | camel-kafka is in use |
| Secrets | the integration reads secrets from a vault (AWS, Azure, GCP, HashiCorp, IBM, Kubernetes) |
| SQL Query | the integration has a `DataSource` |
| SQL Trace | the integration has a `DataSource` |
| Transform | always, also without an integration |
| JVM | Classpath | always |
| Heap Memory Histogram | always |
| Memory Usage | always |
| Memory Leak | always |
| Process | always |
| Startup | always |
| Threads | always |
| Project | Beans | always |
| Catalog | always |
| Configuration | always |
| CVE Audit | always |
| Maven Dependencies | always |
| Replay | recorded messages were replayed (`F2`, Replay Messages) |
| Tests | a Citrus test was run from the run options form |
| Type Converters | always |
| Transformers | the integration has data type transformers |
| Upgrade | always |

See [Observing Integrations](camel-jbang-tui-observe.md) for what each tab shows, and its keys.

Two panels can be opened on top of any tab: `F6` opens an [embedded shell](camel-jbang-tui-settings.md#_embedded_shell_f6) for running `camel` commands, and `F8` opens the [AI panel](camel-jbang-tui-ai.md) for asking questions about the running integrations. The panel is one of several ways to use AI with the TUI; see [Ways to Use AI](camel-jbang-tui-ai-ways.md) for how they compare.

## More about the TUI

 
| Page | What it covers |
| --- | --- |
| [Getting Started](camel-jbang-tui-getting-started.md) | Your own routes, the built-in examples, opening a project, connecting Spring Boot and Quarkus applications |
| [Source Editor](camel-jbang-tui-source-editor.md) | Reading and writing routes: checks as you type, quick fixes, fix with AI, completion, quick documentation, navigation, live run data |
| [Diagram](camel-jbang-tui-diagram.md) | The architecture, topology and route views, external endpoints, metrics |
| [Observing Integrations](camel-jbang-tui-observe.md) | Which tab answers which question; about, log, timeline, message history, live tracing, routes and endpoints, spans |
| [Errors and Health](camel-jbang-tui-errors.md) | Errors, health checks, HTTP probe, process |
| [Testing an Integration](camel-jbang-tui-testing.md) | Chaos, tests, replay, transform |
| [Dependencies and Upgrades](camel-jbang-tui-dependencies.md) | CVE audit, Maven dependencies, upgrade, catalog |
| [More Tabs](camel-jbang-tui-more-tabs.md) | Kafka, SQL, memory leaks, JFR, and a table with the other tabs |
| [Semantic](camel-jbang-tui-semantic.md) | The experts and definitions of the Semantic language |
| [Keyboard Shortcuts](camel-jbang-tui-keys.md) | The keys of each tab |
| [Ways to Use AI](camel-jbang-tui-ai-ways.md) | The AI panel, a coding agent over ACP, your agent over MCP, and `camel mcp`, side by side with a diagram |
| [AI Panel](camel-jbang-tui-ai.md) | AI providers, slash commands, project overview, AI log |
| [Local Models](camel-jbang-tui-local-models.md) | Ollama and OpenAI-compatible servers, the tool set for local models, what a question costs, the Ollama tab |
| [AI Agents](camel-jbang-tui-ai-agents.md) | MCP and ACP: what an AI agent can see and do, edits you confirm |
| [Actions, Settings and Themes](camel-jbang-tui-settings.md) | The actions menu, sending a test message, the doctor, embedded shell, themes, settings, browser access |
| [Screenshots and Demo Recordings](camel-jbang-tui-recording.md) | Screenshots, presenting, recording a demo from a tape and converting it to a GIF |

## Keyboard Shortcuts

### Global (All Tabs)

 
| Key | Action |
| --- | --- |
| `1` - `0` | Jump to a tab by number (`0` opens the More menu) |
| `Shift+F2` | Go to a tab by name |
| `F1` / `?` | Context-sensitive help of the tab (toggle) |
| `F2` | Actions menu (screenshots and recordings are under _Screen…​_), see [Actions Menu](camel-jbang-tui-settings.md#_actions_menu_f2) |
| `F3` | Switch between integrations (when more than one runs) |
| `Ctrl+F` | Browse the selected integration’s source files (the Overview tab also has plain `f`) |
| `Ctrl+L` | Pin the log below the other tabs; press again to change its height, until it is unpinned |
| `F6` / `Shift+F6` | Toggle the embedded shell panel / cycle its height |
| `F8` / `Shift+F8` | Toggle the AI prompt panel / cycle its height (while the panel is open; on a tab, `Shift+F8` is fix or explain with AI) |
| `F10` | Run menu of the selected integration, see [Run Menu](#_run_menu_f10) |
| `q` / `F2` → Quit | Quit, after a confirmation (see the _Confirm Actions_ setting) |
| `Ctrl+C` | Quit at once |
| `Esc` | Close the popup, go back, or return to the Overview tab |

The keys of each tab are in the help of the tab (`F1`), and on the pages of the tabs: [Source](camel-jbang-tui-source-editor.md#_keyboard_shortcuts), [Diagram](camel-jbang-tui-diagram.md#_keyboard_shortcuts), and [the other tabs](camel-jbang-tui-keys.md).

### Run Menu (F10)

`F10` opens a menu of what can be done with the selected integration or service. It lists only the entries that apply:

 
| Entry | What it does |
| --- | --- |
| Run | Runs an opened project that is not running yet. |
| Close Project | Closes an opened project that is not running. |
| Stop Routes / Start Routes | Stops all routes of the integration, or starts them again when none runs. |
| Restart | Restarts the integration. |
| Stop | Stops the integration or infrastructure service. |
| Kill | Kills the process. |
| Stop All | Stops all running integrations, all infrastructure services, or both (`Space` picks, `Enter` stops). |

Restart, Stop, Kill and Stop All ask first, unless the _Confirm Actions_ setting is off.

### Text Fields

The text fields (filters, forms, the AI prompt, the source editor) share the same editing keys:

 
| Key | Action |
| --- | --- |
| `Left/Right`, `Home/End` | Move the cursor |
| `Backspace` / `Delete` | Delete a character |
| `Ctrl+Left/Right` | Move a word (`Alt+Left/Right` on macOS) |
| `Ctrl+Backspace` / `Ctrl+W` | Delete the word before the cursor (`Alt+Backspace` on macOS) |
| `Ctrl+Delete` | Delete the word after the cursor (`Alt+Delete` on macOS) |

The TUI asks the terminal for the [Kitty keyboard protocol](https://sw.kovidgoyal.net/kitty/keyboard-protocol/), which Kitty, Ghostty, WezTerm, foot and iTerm2 support. It lets the terminal report keys together with their modifiers, such as `Shift+Enter` and `Ctrl+Backspace`, which a terminal without it sends as a plain `Enter` or `Backspace`. A terminal without the protocol ignores the request, and the keys that need it have an alternative (`Ctrl+W` for `Ctrl+Backspace`, `Ctrl+N` for `Shift+Enter` in the AI prompt).

## Pattern Recipe Browser

Open `F2` and choose _Browse Recipes…​_ to browse the curated integration-pattern recipes shipped in Camel Catalog. The browser keeps the searchable recipe list on the left and the selected recipe’s Markdown guide on the right. Use `Up` and `Down` to change the selection; the guide follows the selected recipe. The guide includes the problem, components and EIPs, recommended options, pitfalls, YAML route, transport variants, requirements and related examples.

-   `F6` saves the selected YAML route as `camel-recipe-<id>.yaml` in the current project directory. It never overwrites an existing file; review the recipe requirements and configure any required beans, dependencies and services.
    
-   `F7` launches the selected route through the TUI’s integration launcher. The example may need external brokers, credentials, beans or dependencies before it can start successfully.
    
-   `Esc` closes the browser. The preview can be scrolled with `Page Up` and `Page Down` or the mouse wheel.
    

## Command Line Options

  
| Option | Description | Default |
| --- | --- | --- |
| `[name|pid|directory]` | Name or PID of a running Camel integration to select, or the path of a directory. A directory opens as a project in the Source tab — you can browse the source code and run it with `F10`. When omitted, the TUI finds all running integrations. |  |
| `--mcp` | Enable the embedded MCP server for AI agent access to the TUI. See [Enabling MCP](camel-jbang-tui-ai-agents.md#_enabling_mcp). | `false` |
| `--mcp-port` | Port for the embedded MCP server. | `8123` |
| `--web` | Enable the browser-accessible terminal (WebSocket) server. Without an interactive terminal (a script, a CI job, a background shell) it serves browsers only. See [Web Browser Access](camel-jbang-tui-settings.md#_web_browser_access). | `false` |
| `--web-port` | Port for the web terminal server. | `8090` |
| `--refresh` | Screen refresh interval in milliseconds. | `100` |
| `--theme` | Color theme for this session, such as `dark`, `tokyo-night` or `catppuccin-latte`: one of the 21 themes listed in [Theme](camel-jbang-tui-settings.md#_theme). An unknown name is refused. Overrides the saved `camel.tui.theme` setting for this session. |  |
| `--panel-theme` | Color theme of the shell (`F6`) and AI (`F8`) panels for this session, or `same` for the main theme. See [Panel Theme](camel-jbang-tui-settings.md#_panel_theme). Overrides the persisted `camel.tui.panelTheme` preference when set. |  |
| `--defaults` | Start with the default settings, as a new user sees the TUI: the saved `camel.tui.*` settings are not read, and what you change lasts for the session only. See [Settings](camel-jbang-tui-settings.md#_settings). | `false` |
| `--record=<file>` | Play a `.tape` file in the TUI and record it to an Asciinema `.cast` file next to it. Cannot be combined with `--web`. See [Scripted Recording](camel-jbang-tui-recording.md#_scripted_recording) for the tape commands. |  |
| `--record-size` | Size of the recorded terminal for `--record`, as `<cols>x<rows>`. | `200x50` |
| `--record-fps` | Frames per second captured by `--record`. | `10` |
| `--record-duration` | Maximum duration in milliseconds captured by `--record`. | `120000` |