# Camel CLI MCP Server

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Camel CLI MCP Server (`camel mcp`) gives an AI coding assistant the knowledge of Apache Camel through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/): the Camel catalog (components, EIPs, data formats, languages, Kamelets and examples), validation of routes and endpoints, and tools that inspect and control the integrations running on your machine.

It serves two uses:

-   **Migration and upgrades**: the assistant reads your `pom.xml`, finds outdated and missing dependencies and known CVEs, runs the OpenRewrite recipes, searches the upgrade guides and gives the steps off WildFly or Karaf.
    
-   **Daily development**: the assistant looks up a component, writes a route, validates it, runs it with `camel run`, reads the log and the failed exchanges, and fixes what went wrong, without you copying anything between windows.
    

This page shows how to run the server and connect an assistant, and has the list of the tools. [Tools in Detail](camel-jbang-mcp-tools.md) has the arguments, answers and limits of single tools.

The server is built on [Quarkus](https://quarkus.io/) with the [quarkus-mcp-server](https://docs.quarkiverse.io/quarkus-mcp-server/dev/index.html) extension.

> **Tip**
> MCP is welcome, not required. An assistant that runs shell commands gets the same documentation from the Camel CLI: `camel doc kafka --json` answers what the `camel_catalog_doc` tool answers, and `camel catalog`, `camel validate yaml`, `camel run` and `camel get` cover most of the rest. See [Camel CLI](camel-jbang.md).

There are other MCP servers in Camel, for other purposes:

 
| Server | What it is for |
| --- | --- |
| `camel mcp` (this page) | An AI coding assistant that writes and upgrades Camel integrations. |
| `camel tui --mcp` | An agent that sees and drives the screen of the Camel TUI, with the same `camel_*` authoring tools; see [Camel TUI Ways to Use AI](camel-jbang-tui-ai-ways.md). |
| The MCP Server component (`camel.server.mcp-enabled`) | The routes of your own integration (`ai-tool:`, `ai-resource:` and `ai-prompt:`), served as MCP tools, resources and prompts to any MCP client; see [Exposing Routes to AI Agents](exposing-routes-to-ai-agents.md). |

## Getting Started

The quickest way to get started:

1.  Install the Camel CLI (one-time, see [Installation](camel-jbang-installation.md)), which needs only Java: `curl -fsSL https://camel.apache.org/install.sh | sh`
    
2.  Run `camel mcp`
    
3.  Connect your AI assistant (see [Setup](#Setup) below)
    

That’s it — the MCP server starts with STDIO transport and your AI assistant can immediately query the Camel Catalog, validate routes, and more.

## Running the MCP Server

There are three ways to run the MCP server.

### Using the Camel CLI (recommended)

The `camel mcp` command launches the MCP server as a first-class CLI command. It needs only the Camel CLI and Java:

```bash
camel mcp
```

This starts the MCP server with STDIO transport (the default). To enable HTTP transport:

```bash
camel mcp --http
camel mcp --http --port 9090
```

The MCP server is a JAR of its own (`org.apache.camel:camel-jbang-mcp`, classifier `runner`) of the same version as the Camel CLI. The first time, `camel mcp` downloads it from Maven Central into the local Maven repository (`~/.m2/repository`, about 70 MB), with the Maven settings of the Camel CLI (repositories, mirrors, proxy). Later runs use the downloaded JAR and need no network access. `camel mcp` runs the server with the Java of the Camel CLI.

> **Note**
> Before Camel 4.25, `camel mcp` ran the server with JBang, which had to be installed as well.

See [the options](#Options) for all available flags.

### Using JBang directly

If you have [JBang](https://www.jbang.dev/) installed, it can run the server without the Camel CLI:

```bash
# STDIO transport (default)
jbang org.apache.camel:camel-jbang-mcp:LATEST:runner

# HTTP transport
jbang -Dquarkus.http.host-enabled=true \
    -Dquarkus.http.port=8080 org.apache.camel:camel-jbang-mcp:LATEST:runner
```

### Using java -jar

Download the MCP server uber-JAR from Maven Central and run it directly, without the Camel CLI:

```bash
# Download (replace VERSION with the desired Camel version, e.g., 4.21.0)
curl -O https://repo1.maven.org/maven2/org/apache/camel/camel-jbang-mcp/VERSION/camel-jbang-mcp-VERSION-runner.jar

# Run with STDIO transport
java -jar camel-jbang-mcp-VERSION-runner.jar

# Run with HTTP transport
java -Dquarkus.http.host-enabled=true \
    -Dquarkus.http.port=8080 -jar camel-jbang-mcp-VERSION-runner.jar
```

## Transport

-   **STDIO** (default) — communicates over stdin/stdout. Logging goes to stderr.
    
-   **HTTP/SSE** — for web-based clients and remote/shared access. Enable with `--http` flag or `-Dquarkus.http.host-enabled=true`. Supports two variants: SSE (`/mcp/sse`, protocol `2024-11-05`) and Streamable HTTP (`/mcp`, protocol `2025-03-26`, recommended for new integrations).
    

> **Important**
> The MCP server does **not** expose REST endpoints — all communication uses JSON-RPC over the MCP protocol.

## Server instructions

The `initialize` response carries `instructions`: a short plain-text guide (under 4096 characters) that the agent host gives the model at session start, before any tool call and before any tool description is loaded. It answers the questions that no tool answers and that agents otherwise go hunting for:

-   The first line is a one-sentence summary: look components up by URI scheme and validate with `camel_validate_source` before finishing.
    
-   The Camel version of the catalog of the server, and that a project can use another one: the agent reads it from the project or asks the user, and does not guess it.
    
-   The rules, see the list below.
    
-   Which tool answers which question, by tool name: `camel_catalog_doc`, `camel_catalog_find`, `camel_catalog_sample`, `camel_catalog_examples`, `camel_dependency_for_class`, `camel_validate_source`, `camel_run`, `camel_test_run`, `camel_get_log`, `camel_get_errors`, `camel_project_overview`, `camel_cve_check` and `camel_migration_check`.
    
-   That the `optionsFilter` of `camel_catalog_doc` checks several options in one call, and that a Citrus test runs with `camel_test_run`, not with `camel_run`.
    

The rules are:

-   Use components by their URI scheme: `smtp`, not `mail`, and `platform-http` for an HTTP server.
    
-   `onException`, `errorHandler`, `routeConfiguration`, `intercept` and `onCompletion` are top-level entries, not steps. `handled` and `continued` are expressions.
    
-   Under `camel run`, `camel.server.port` (or `--port`) sets the HTTP port.
    
-   Extra jars go in `camel.jbang.dependencies` in `application.properties`, or `--dep`. The `camel_run` tool has no dependencies argument, and `//DEPS` lines in source files are deprecated.
    
-   The mail Subject, From and To headers are ignored unless `useHeaderSubject`, `useHeaderFrom` and `useHeaderRecipients` are `true`.
    
-   Remove the `Camel*` headers you did not set yourself before an http or mail producer.
    
-   `xslt` gets the headers and variables as stylesheet parameters.
    
-   A source that passes the schema can still fail at runtime, so run it and read the log.
    

The first line is self-contained, as some hosts show only that line.

To replace the text, set `quarkus.mcp.server.server-info.instructions`, for example `-Dquarkus.mcp.server.server-info.instructions="..."` with `java -jar`. When that property is set, the server sends its value instead of the built-in text.

## Setup

### Claude Code (plugin install, recommended)

```bash
claude plugin marketplace add apache/camel
claude plugin install camel-mcp@camel-marketplace
```

### Manual configuration (all AI tools)

Add the server to your MCP configuration file. The JSON is the same for all tools — only the file location differs:

 
| Tool | Configuration file |
| --- | --- |
| Claude Code | `.mcp.json` in the project root, or for all projects run `claude mcp add --scope user camel -- camel mcp` (Claude Code keeps user-scoped servers in `~/.claude.json`) |
| OpenAI Codex | MCP configuration file |
| VS Code / Copilot | `.vscode/mcp.json` (use `"servers"` instead of `"mcpServers"` as the top-level key) |
| JetBrains IDEs (Junie) | `.junie/mcp/mcp.json` in the project root, or `~/.junie/mcp/mcp.json` for all projects (Settings > Tools > Junie > MCP Settings edits this file) |

```json
{
  "mcpServers": {
    "camel": {
      "command": "camel",
      "args": [
        "mcp"
      ]
    }
  }
}
```

> **Note**
> For VS Code, the top-level key is `"servers"` instead of `"mcpServers"`.

Without the Camel CLI, run the server with JBang (`"command": "jbang"`, `"args": ["-Dquarkus.log.level=WARN", "org.apache.camel:camel-jbang-mcp:LATEST:runner"]`) or with `java -jar` (see Using java -jar above).

### Inspecting with MCP Inspector

Start the server with HTTP enabled, then:

```bash
npx @modelcontextprotocol/inspector
```

Open [http://localhost:6274/](http://localhost:6274/), set Transport Type to `SSE`, URL to `[http://localhost:8080/mcp/sse](http://localhost:8080/mcp/sse)`, Connection to `Via Proxy`.

## `camel mcp` Options

  
| Option | Default | Description |
| --- | --- | --- |
| `--http` | `false` | Enable HTTP transport (Streamable HTTP and SSE). Without this flag, the server uses STDIO transport. |
| `--port` | `8080` | HTTP server port (only used with `--http`). |
| `--log-level` | `WARN` | Log level: `ERROR`, `WARN`, `INFO`, `DEBUG`, `TRACE`. |
| `--version` | _(current Camel version)_ | Camel CLI MCP server version to use. Defaults to the version of the Camel CLI. A version that is not in the local Maven repository yet is downloaded the first time. |

## Examples

Here are example prompts you can give your AI assistant. The assistant automatically selects the right MCP tools.

### Catalog exploration

-   _"Which component talks MQTT?"_ — uses `camel_catalog_find`
    
-   _"Show me the Kafka component documentation with all options"_ — uses `camel_catalog_doc`
    
-   _"Which EIP fans a message out to several endpoints?"_ — uses `camel_catalog_find` with `kind=eip` (the EIP aliases such as `fan-out`, `dedup` and `rate-limit` match)
    
-   _"Show me the AWS source kamelets"_ — uses `camel_catalog_find` with `term=aws`, `kind=kamelet` and `type=source`
    
-   _"What options does aws-s3-source accept?"_ — uses `camel_catalog_doc`
    
-   _"Show me the quick-start examples"_ — uses `camel_catalog_examples`
    

### Building routes

Ask the assistant to build a route from requirements:

```
Build me a Camel route that generates a message every 5 seconds with a random number,
logs it, and sends it to a SEDA queue called "numbers".
```

The assistant discovers components, looks up documentation, builds a YAML route, and validates it with `camel_validate_source`. Use the `camel_build_integration` prompt for a structured multi-step workflow.

### Validation

-   _"Validate this endpoint: `kafka:myTopic?brkers=localhost:9092`"_ — detects the typo and suggests `brokers`
    
-   _"Validate this YAML route"_ — checks against the YAML DSL JSON schema, reports invalid elements
    

### Understanding and security

-   _"Explain what this route does"_ — uses `camel_project_overview` with the route as `content`
    
-   _"Analyze this route for security concerns"_ — uses `camel_security_scan` with `includeContext=true` to detect hardcoded credentials, plain-text protocols, known CVE advisories, etc.
    
-   _"Is my Camel 4.10.1 project affected by known CVEs?"_ — uses `camel_security_advisories` to match the published Apache Camel security advisories against a Camel version or component
    
-   _"Which Camel release fixes CVE-2026-54512 and CVE-2026-55831?"_ — uses `camel_cve_check`, also for the CVEs of the libraries that Camel brings
    

### Errors

-   _"Why does my integration fail?"_ — uses `camel_get_errors` for the failed exchanges of the running integration, with their stack traces, and `camel_get_log` for its log
    

### Dependencies and versions

-   _"Check my pom.xml for missing or outdated dependencies, and for known CVEs"_ — uses `camel_dependency_check`
    
-   _"What are the latest LTS versions for Spring Boot?"_ — uses `camel_version_list`
    
-   _"Which dependency do I need for org.postgresql.ds.PGSimpleDataSource, and how do I add it on Quarkus?"_ — uses `camel_dependency_for_class`
    

### Migration

-   _"Migrate my project to the latest version (here’s my pom.xml)"_ — uses `camel_dependency_check` → `camel_migration_recipes`
    
-   _"What do I need to look at to upgrade this project to Camel 4.24?"_ — uses `camel_migration_check`
    
-   _"What changed with direct-vm in Camel 4?"_ — uses `camel_migration_guide_search`
    
-   _"Migrate from WildFly to Quarkus"_ — uses `camel_migration_wildfly_karaf` for archetype commands and steps
    
-   Use the `camel_migrate_project` prompt for an orchestrated multi-step workflow
    

### OpenAPI contract-first

-   _"Validate this OpenAPI spec for Camel compatibility"_ — uses `camel_openapi_validate`
    
-   _"Generate a Camel YAML scaffold with mock mode, and tell me where the mock files go"_ — uses `camel_openapi_scaffold`
    

Combine both for a complete prototyping workflow: validate, scaffold, then implement routes one at a time while Camel mocks the rest.

### SOAP services from a WSDL

-   _"What operations does this WSDL have, and what does a getOrder request look like?"_ — uses `camel_wsdl_inspect` with `samples=true`
    
-   _"Write a Camel route that serves this WSDL"_ — uses `camel_wsdl_scaffold` with `route=consumer`
    

### Runtime introspection

Start a route with `camel run my-route.yaml`, then ask:

-   _"Show me running Camel processes and route statistics"_ — uses `camel_runtime_processes` and `camel_runtime_routes`
    
-   _"Enable tracing and show me the traced messages"_ — uses `camel_runtime_trace`
    
-   _"Send a test message to direct:start"_ — uses `camel_runtime_send`
    
-   _"Record the orders route, move the price lookup to a bean, and check that the route still answers the same"_ — uses `camel_runtime_record` and `camel_runtime_replay` (see [Recording and replaying messages](#_recording_and_replaying_messages))
    
-   _"Which processors are the slowest?"_ — uses `camel_runtime_top`
    
-   _"Browse messages in seda:numbers"_ — uses `camel_runtime_browse`
    
-   _"Fail one in ten sends to kafka for five minutes, then tell me what broke"_ — uses `camel_runtime_chaos_add` and `camel_runtime_chaos_report` (needs `camel run --chaos`)
    

### Prompts (structured workflows)

MCP clients that support prompts offer them as workflows to pick, such as `camel_build_integration` (requirements to a validated route), `camel_migrate_project` (a `pom.xml` to a migration plan) and `camel_diagnose_route` (a failing route to its cause). The six prompts are listed in [Available Prompts](#_available_prompts).

## Available Tools

The server registers 92 tools: catalog and authoring tools for building routes, tools for security, dependencies and migration, and runtime tools that inspect and control the integrations running on the machine. It also has [resources](#_available_resources) and [prompts](#_available_prompts).

The sections below have one table for each group of tools. The name of a tool is a link when [Tools in Detail](camel-jbang-mcp-tools.md) has more about it.

### All tools at a glance

**Read-only** is the `readOnlyHint` of the tool and **Destructive** its `destructiveHint`. A client that honors them can ask before it runs a tool that changes something, and the [security layer](#_security_layer) offers the tools by them.

Six of the tools that change something also set `idempotentHint`: `camel_write_file`, `camel_save_project_summary`, `camel_runtime_route_control`, `camel_runtime_route_resume`, `camel_runtime_trace` and `camel_runtime_chaos_remove`. A second call with the same arguments leaves things as the first one did, so a client that got no answer can call them again. The other tools that change something do not set it: `camel_runtime_send`, for example, sends the message twice.

   
| Tool | What it does | Read-only | Destructive |
| --- | --- | --- | --- |
| Authoring (shared with the Camel TUI) |
| `camel_catalog_doc` | Catalog documentation of a component, EIP, language, data format, Kamelet or bean; checks an endpoint URI | yes | no |
| `camel_catalog_find` | Finds components, EIPs, data formats, languages and Kamelets by a protocol, product or alias | yes | no |
| `camel_catalog_sample` | A validated YAML sample for an EIP, component or task, and the pattern recipes | yes | no |
| `camel_validate_source` | Validates YAML, Java or XML routes or `.properties` without writing | yes | no |
| `camel_get_files` | Lists the source files of a project directory, or reads one | yes | no |
| `camel_write_file` | Writes a file in the project directory, validated first | no | yes |
| `camel_edit_file` | Changes a file in the project directory by replacing a snippet | no | no |
| `camel_run` | Starts an integration with `camel run`, in dev mode by default | no | no |
| `camel_test_run` | Runs a Citrus test with `camel test run` and answers whether it passed | no | no |
| `camel_control` | Stops, kills, restarts or reloads a running integration | no | yes |
| `camel_get_log` | The recent log of a running integration | yes | no |
| `camel_get_errors` | The failed exchanges of a running integration, with stack traces | yes | no |
| `camel_eval_expression` | Evaluates an expression in the running integration, or locally | yes | no |
| `camel_eval_dataformat` | Tries a data format on a sample body | yes | no |
| `camel_dependency_for_class` | Which Maven dependency provides a class, and how to declare it | yes | no |
| `camel_project_overview` | An overview of the integrations of a project, from the route sources | yes | no |
| `camel_save_project_summary` | Saves the agent’s summary of a project in `camel-summary.md` | no | no |
| Examples |
| `camel_catalog_examples` | Lists the Camel CLI examples, grouped by level | yes | no |
| `camel_catalog_example_file` | The content of a file of an example | yes | no |
| Security, dependencies and versions |
| `camel_security_advisories` | The published Camel CVE advisories, filtered by version, component or severity | yes | no |
| `camel_cve_check` | Which Camel release fixes a CVE, also one of the libraries that Camel brings | yes | no |
| `camel_security_scan` | Scans a route for security anti-patterns | yes | no |
| `camel_dependency_check` | Checks the Camel dependencies of a `pom.xml`: outdated, missing, CVEs | yes | no |
| `camel_version_list` | The Camel versions of a runtime, with release dates, JDK and LTS | yes | no |
| Transformation, diagrams and contracts |
| `camel_transform_route` | Converts routes between the YAML, XML and Java DSLs | yes | no |
| `camel_properties_translate` | Translates configuration properties between Camel Main, Spring Boot and Quarkus | yes | no |
| `camel_render_route_diagram` | Draws a diagram of the routes of a source file | no | no |
| `camel_render_route_topology` | Draws how the routes of source files connect | no | no |
| `camel_openapi_validate` | Validates an OpenAPI specification for contract-first REST | yes | no |
| `camel_openapi_scaffold` | Generates a YAML scaffold from an OpenAPI specification | yes | no |
| `camel_wsdl_inspect` | Lists the services, ports and operations of a WSDL | yes | no |
| `camel_wsdl_scaffold` | Scaffolds a YAML route for a port of a WSDL | yes | no |
| Migration |
| `camel_migration_recipes` | Maven commands for the OpenRewrite migration recipes | yes | no |
| `camel_migration_check` | What an upgrade of a project brings, as `camel update check` | yes | no |
| `camel_migration_guide_search` | Searches the migration and upgrade guides | yes | no |
| `camel_migration_wildfly_karaf` | Migration steps for WildFly, Karaf and WAR projects | yes | no |
| Runtime: processes, context and routes |
| `camel_runtime_processes` | Lists the running Camel processes | yes | no |
| `camel_runtime_context` | The CamelContext: name, version, state, uptime, statistics | yes | no |
| `camel_runtime_routes` | The routes with their state, statistics and last error | yes | no |
| `camel_runtime_route_source` | The source code of the routes | yes | no |
| `camel_runtime_route_dump` | Dumps the routes as XML, YAML or Java DSL | yes | no |
| `camel_runtime_route_structure` | The routes as a tree of processors | yes | no |
| `camel_runtime_processor_detail` | The configured options of every processor of a route | yes | no |
| `camel_runtime_route_control` | Starts, stops, suspends or resumes a route | no | yes |
| `camel_runtime_route_resume` | Starts a stopped route or resumes a suspended one | no | no |
| `camel_runtime_route_topology` | How the routes connect to each other and to endpoints | yes | no |
| Runtime: observability and memory |
| `camel_runtime_health` | The health checks | yes | no |
| `camel_runtime_endpoints` | The endpoints with their usage statistics | yes | no |
| `camel_runtime_inflight` | The exchanges in flight | yes | no |
| `camel_runtime_blocked` | The blocked exchanges | yes | no |
| `camel_runtime_top` | The slowest and busiest processors | yes | no |
| `camel_runtime_timeline` | What happened per second in the last minutes | yes | no |
| `camel_runtime_memory` | JVM memory, garbage collection and threads | yes | no |
| `camel_runtime_heap_histogram` | Instance counts and bytes per class | yes | no |
| `camel_runtime_heap` | Writes a heap dump file, or looks for memory leaks with Java Flight Recorder | no | no |
| `camel_runtime_history` | The message history of the last completed exchange | yes | no |
| `camel_runtime_thread_dump` | A JVM thread dump | yes | no |
| Runtime: data, resilience and analysis |
| `camel_runtime_sql` | Runs a SQL statement against a datasource of the integration | no | yes |
| `camel_runtime_sql_select` | Runs one SELECT statement against a datasource of the integration | no | no |
| `camel_runtime_http_endpoints` | The HTTP endpoints the integration serves | yes | no |
| `camel_runtime_http_request` | Sends an HTTP request to the integration’s own server | no | no |
| `camel_runtime_tool_groups` | Which runtime tool groups the integration needs | yes | no |
| `camel_runtime_datasources` | The connection pools of the datasources | yes | no |
| `camel_runtime_sql_trace` | The traced SQL statements | yes | no |
| `camel_runtime_circuit_breakers` | The state of the circuit breakers | yes | no |
| `camel_runtime_metrics` | Micrometer metrics | yes | no |
| `camel_runtime_spans` | OpenTelemetry spans | yes | no |
| `camel_runtime_startup_steps` | The steps of the startup recorder | yes | no |
| Runtime: chaos |
| `camel_runtime_chaos_list` | The current chaos rules and their live state | yes | no |
| `camel_runtime_chaos_report` | The chaos report and its verdict | yes | no |
| `camel_runtime_chaos_suggest` | Chaos rules worth trying, per route | yes | no |
| `camel_runtime_chaos_check` | Checks a chaos rule without adding it | yes | no |
| `camel_runtime_chaos_add` | Adds a chaos rule | no | yes |
| `camel_runtime_chaos_change` | Changes a chaos rule | no | yes |
| `camel_runtime_chaos_remove` | Removes a chaos rule | no | no |
| `camel_runtime_chaos_clear` | Removes all chaos rules | no | no |
| `camel_runtime_chaos_load` | Loads a chaos scenario | no | yes |
| `camel_runtime_chaos_explore_start` | Starts a chaos exploration | no | no |
| `camel_runtime_chaos_experiment` | Runs one experiment of an exploration | no | yes |
| `camel_runtime_chaos_explore_finish` | Finishes an exploration and returns its journal | no | no |
| Runtime: configuration and registry |
| `camel_runtime_variables` | The exchange variables | yes | no |
| `camel_runtime_consumers` | The consumers and their statistics | yes | no |
| `camel_runtime_properties` | The configuration properties | yes | no |
| `camel_runtime_services` | The services of the service registry | yes | no |
| Runtime: interaction, tracing and AI |
| `camel_runtime_send` | Sends a test message to an endpoint | no | yes |
| `camel_runtime_trace` | Turns message tracing on or off, or dumps the traces | no | no |
| `camel_runtime_trace_dump` | Dumps the traced messages (read-only) | yes | no |
| `camel_runtime_record` | Records the messages of a route to a folder | no | no |
| `camel_runtime_replay` | Sends recorded messages to a route again, and compares | no | yes |
| `camel_runtime_browse` | Browses the messages of an endpoint, such as a `seda` queue | yes | no |
| `camel_runtime_ai_trace` | How the integration used AI: model calls, agent runs, tool calls | yes | no |
| `camel_runtime_ai_conversation` | The conversation of one agent run | yes | no |

### Authoring (shared with the Camel TUI)

The tools an agent needs to build and edit an integration are defined once, in the Camel CLI, and exposed under the same `camel_` names by this server and by `camel tui --mcp` (see [Camel TUI](camel-jbang-tui.md)). The runtime tools among them take the integration `name`, or use the only one that runs.

The file tools (`camel_validate_source`, `camel_get_files`, `camel_edit_file` and `camel_write_file`) work only inside the project `directory` that the call passes. Without `directory` they use the root of the MCP client, when the client declares exactly one. See [Project directory and files](camel-jbang-mcp-tools.md#_project_directory_and_files).

 
| Tool | Description |
| --- | --- |
| [`camel_catalog_doc`](camel-jbang-mcp-tools.md#_camel_catalog_doc) | Looks up a component, EIP, data format, language, Kamelet or bean: description, options, Maven coordinates and the parts of its page. It also checks an endpoint URI, and has the Java API for beans and scripts. |
| `camel_catalog_find` | Finds components, data formats, languages, EIPs and Kamelets by a protocol, product or alias (`mqtt`, `s3`, `csv`, `fan-out`), best match first. `kind` keeps one of them. `kind=bean` with an interface, such as `AggregationStrategy`, lists the built-in implementations. |
| [`camel_catalog_sample`](camel-jbang-mcp-tools.md#_camel_catalog_sample) | Gives a validated YAML sample of an EIP, component, data format or language, and where it goes in a file. Without a name it lists recipes for common problems, and then returns a complete one. |
| [`camel_validate_source`](camel-jbang-mcp-tools.md#_camel_validate_source) | Checks Camel YAML, Java or XML DSL, `.properties` or a Citrus test without writing it: the schema, endpoint URIs, simple expressions and `camel.*` options. Use it before you write a file. |
| [`camel_get_files`](camel-jbang-mcp-tools.md#_camel_get_files) | Lists the source files of a project directory, with the route and configuration files first. With `file`, it returns the content of one file. |
| [`camel_write_file`](camel-jbang-mcp-tools.md#_camel_write_file) | Writes the complete content of a file in the project directory. Invalid content is not written, and the errors are returned. Use it for a new file. |
| [`camel_edit_file`](camel-jbang-mcp-tools.md#_camel_edit_file) | Changes an existing file: the lines to find, and the text to put there. Several changes go in one call. The result is validated first, as for `camel_write_file`. |
| [`camel_run`](camel-jbang-mcp-tools.md#_camel_run) | Starts an integration from a project directory with `camel run`, in dev mode by default, so a changed file is reloaded. It can stub components. Returns the pid, name and log file. |
| [`camel_test_run`](camel-jbang-mcp-tools.md#_camel_test_run) | Runs a Citrus test, such as `test/orders.citrus.it.yaml`, and answers if it passed. For a failed test you get the action that failed, its error, and the log of the integration. |
| `camel_control` | Controls a running integration: `stop`, `kill`, `restart` (uses edited files without dev mode), `reload` (loads the routes from their files again, without a restart), `stop-routes`, `start-routes` and `reset-stats`. |
| [`camel_get_log`](camel-jbang-mcp-tools.md#_camel_get_log) | Returns the recent log records of a running integration, newest first, filtered by level or text. An integration that is not running gets the log of its previous run. |
| [`camel_get_errors`](camel-jbang-mcp-tools.md#_camel_get_errors) | Returns the failed exchanges of a running integration: route, exception with stack trace, body and headers. For an integration that is not running, it says how its previous run ended. |
| [`camel_eval_expression`](camel-jbang-mcp-tools.md#_camel_eval_expression) | Evaluates an expression or predicate in any language on a message you give, and returns the value or the error. Use it to check an expression before you write it into a route. |
| [`camel_eval_dataformat`](camel-jbang-mcp-tools.md#_camel_eval_dataformat) | Tries `marshal` or `unmarshal` with a data format on a sample body, and returns the output or the error. Use it when you write a mapping. |
| [`camel_dependency_for_class`](camel-jbang-mcp-tools.md#_camel_dependency_for_class) | Tells which Maven dependency has a class, and how to declare it for `camel run`, Camel Main, Spring Boot and Quarkus. It searches Maven Central only with `mavenCentral=true`. |
| [`camel_project_overview`](camel-jbang-mcp-tools.md#_camel_project_overview) | Describes the integrations of a project from their sources: routes, entry points, how routes connect, external systems and findings. Nothing has to run. With `content` it describes one route. |
| [`camel_save_project_summary`](camel-jbang-mcp-tools.md#_camel_save_project_summary) | Saves what the agent wrote about a project into `camel-summary.md`, marked as AI-assisted. Route sources are not changed. |

#### Repeated calls

The catalog lookups `camel_catalog_doc`, `camel_catalog_find` and `camel_catalog_sample` are deterministic: the same arguments always give the same answer. Both servers mark them in the tool listing with `"_meta": {"camel.apache.org/deterministic": true}`, so a client can notice repeats itself.

An agent that asks the same question again gets nothing new, and a small local model can go on with that until its tool call budget is spent. So the servers stop it, in each session:

 
| Identical call | Answer |
| --- | --- |
| The first two | The full answer |
| The third | A short note: what to do next, how many times the call was asked, and that the answer is the same each time and is in the earlier tool result. So the context is not filled with copies. |
| After the note, on `camel mcp` | A catalog lookup or an evaluation is refused, with a tool error that says what to do instead. This looks different from every answer before it, as a note with the same text each time did not stop a small model. |

The next step in the note depends on the tool:

 
| Tool | What the note says to do |
| --- | --- |
| `camel_catalog_sample` | Use the sample of the named building block to write the route. Omit `name` for the index of recipes, then use `name=recipe:<id>` for a complete route. Write the result with `camel_write_file`, which checks the file and says what to change. |
| `camel_catalog_find` | Use a match, or ask with another term, and then write the file. |
| `camel_catalog_doc` | Go on with the options it gave. When a page was cut, `docPage=<section title>` returns a section it left out. |
| `camel_validate_source` | Change the line that the error names. |
| `camel_eval_expression`, `camel_eval_dataformat` | Change the expression or the message. When the evaluation failed, the note says what the error was. |

##### Which calls count

 
| Call | Does it count? |
| --- | --- |
| A catalog lookup | Yes. A lookup with other arguments that gives the same answer counts as the earlier call. |
| `camel_validate_source` with `content` and no `directory` | Yes, as the same source gets the same answer. |
| `camel_validate_source` of a file on disk, or of `content` with a `directory` | No. The checks then read the other files of the project, which a fix can change. |
| An evaluation: the same expression or data format on the same message | Yes, also when it fails, and when it fails in the running integration. It does not count when the expression reads what changes from one call to the next: the clock, a random value, an id, a property, a bean or a file. |
| A tool that reads files, logs or the running integration | No. So reading a file again after an edit, or polling a log, keeps working. |
| A call that fails for another reason, such as a missing file argument or an integration that does not answer | No, so the model can try again. |
| A lookup with a catalog version that cannot be downloaded | Not on `camel tui --mcp`, where the call fails. On `camel mcp` it counts, as the server silently uses the built-in catalog instead. |

A session is an MCP connection of `camel mcp`, and for `camel tui --mcp` the time from one `initialize` of the client to the next.

#### Argument names

Models carry the argument names of one tool over to the next: `camel_catalog_doc` takes `name`, so a model calls `camel_catalog_find` with `name` or `query` instead of `term`. `camel mcp` takes these names for the ones the tool declares:

  
| Tool | Argument | Also accepted |
| --- | --- | --- |
| `camel_catalog_find` | `term` | `query`, `name` |
| `camel_catalog_example_file` | `example` | `name` |
| `camel_validate_source` | `file` | `path`, `filename`, `name` |
| `camel_validate_source` | `content` | `source` |

Another name is taken only when the call does not give the argument itself, and never when the tool has an argument of that name (the `name` of `camel_catalog_doc` stays its `name`). When a call gives several, the first one listed wins. A `path` is passed on as the `file`, as it is. The tool listing names the declared arguments only, and a JSON answer says which name to use the next time in its first field, `argumentNote`:

```json
{"argumentNote": "term is the argument name (got query)", "term": "activemq", "matches": [...]}
```

The note also names an argument the tool does not take, which is ignored, with the arguments the tool takes: `ignored: bogus; camel_validate_source takes directory, file (required), content, runtime, camelVersion`.

A call of any tool that misses a required argument is answered, as a tool error, with the arguments of the tool in the order it declares them and the ones the call gave, rather than with the name of the missing one only:

```
camel_validate_source takes directory, file (required), content, runtime, camelVersion; got q
```

`camel ask` (see [Camel CLI - AI Tools](camel-jbang-ai.md)) takes the same names, and adds the same note to its JSON answers.

### Kamelet Catalog

The catalog tools also answer for the Kamelets of the Kamelet Catalog:

-   `camel_catalog_find` finds them by name or description, next to components and the rest. `kind=kamelet` keeps only the Kamelets, `type` narrows them to `source`, `sink` or `action`, and without a `term` it lists them.
    
-   `camel_catalog_doc` returns a Kamelet’s properties with their types, defaults and examples, its Maven dependencies and how to write it. For a Kamelet with data types, each data type with its data type transformer and the body it takes or gives (see [Message Body Types](body-types.md)).
    

Neither takes a Kamelets version: the release is the one of the Camel CLI. A project that runs with another release sets it in `application.properties`, as `camel run` reads it:

```properties
camel.jbang.kameletsVersion=4.24.0
```

The checks of `camel_validate_source` and the file tools then look up the `kamelet:` endpoints of the project in that release, and so do `camel_catalog_doc` and `camel_catalog_find` when the client declares the project directory as its only root. A Kamelet that the release does not have is reported with the version that was looked at.

### Example Catalog

 
| Tool | Description |
| --- | --- |
| [`camel_catalog_examples`](camel-jbang-mcp-tools.md#_example_tools) | Lists the Camel CLI examples, grouped by level from `quick-start` to `showcase`. Filter them by level, or by a text in the name, description or tags. |
| [`camel_catalog_example_file`](camel-jbang-mcp-tools.md#_example_tools) | Returns the content of one file of an example. For an example that is not bundled, it returns the GitHub URL. Use `camel_catalog_examples` first to find the names. |

### Route Understanding

`camel_project_overview` describes a single route when it is given the source as `content`: the routes with their steps, and the components and EIPs they use, with their catalog descriptions. `file` names the content, and its extension (`.yaml`, `.xml` or `.java`) picks the DSL; without a known extension the DSL is taken from the content (XML, Java, else YAML). Without `content` it gives the overview of the project directory.

### Testing resources

Besides the tools, the server has MCP resources for writing tests of routes and components:

-   `camel://testing/infra-services`, and `camel://testing/infra-service/{scheme}` for one component scheme: the services of camel-test-infra (most of them based on Testcontainers), with their service class, factory class if any, the expression that creates them and its imports, and the Maven artifact; for one scheme also a usage snippet.
    
-   `camel://testing/dst-worlds`: the fake worlds of [camel-test-dst](../components/next/others/test-dst.md) by component (the same as `dstWorlds` of `camel_catalog_doc`), and the components with a consumer that have no world yet. A test of a consumer extends or copies the world of a component that is alike, following the guide "Writing a fake world" of the camel-test-dst page.
    

### Security Analysis

 
| Tool | Description |
| --- | --- |
| [`camel_security_advisories`](camel-jbang-mcp-tools.md#_camel_security_advisories) | Lists the published Apache Camel CVE advisories, filtered by CVE id, Camel version, component or severity. Use it for questions such as "is my Camel 4.10.1 project affected by known CVEs?". |
| [`camel_cve_check`](camel-jbang-mcp-tools.md#_camel_cve_check) | Tells which Camel release fixes a CVE, of Camel itself or of a library that its components bring, such as Kafka or Netty. It sends the names and versions of the libraries to OSV.dev. |
| [`camel_security_scan`](camel-jbang-mcp-tools.md#_camel_security_scan) | Scans a route, without running it, for secrets in URIs, insecure options, missing header filters and protocols without encryption. Each finding has a severity, a line number and how to fix it. |

#### Security advisory data

The advisory data ships with the Camel catalog that is bundled in the MCP server, so lookups are fully offline. It comes from the published Apache Camel security advisories (the sources of [camel.apache.org/security](/security/)), and is updated when Camel is built.

So the data is as fresh as the Camel version of the MCP server. Advisories published after that release are not included: check the web page for the very latest. Only published advisories are included.

When the catalog has no advisory data, the tools report it as unavailable. They do not return an empty list, which could be mistaken for "no known CVEs".

The advisories are also MCP resources: `camel://security/advisories` (full list) and `camel://security/advisory/{cve}` (detail for one CVE).

### Dependency Check

 
| Tool | Description |
| --- | --- |
| [`camel_dependency_check`](camel-jbang-mcp-tools.md#_camel_dependency_check) | Checks a `pom.xml`, and optionally the routes: runtime and versions, outdated Camel, missing dependencies, version conflicts and CVE advisories, with corrected snippets. It is also the first step of a migration. |

### Validation and Transformation

`camel_validate_source` (see [Authoring (shared with the Camel TUI)](#_authoring_shared_with_the_camel_tui)) also checks configuration properties, given a `.properties` file name. It finds misspelled option names and invalid values, and names the lines it could not check. See [the details](camel-jbang-mcp-tools.md#_camel_validate_source).

 
| Tool | Description |
| --- | --- |
| `camel_transform_route` | Converts routes, rests, route templates, route configurations and beans between the YAML, XML and Java DSLs, as `camel transform route` does. Nothing has to run. `notes` lists what differs. A route that cannot be converted, such as one with a processor lambda, is refused. |
| [`camel_properties_translate`](camel-jbang-mcp-tools.md#_camel_properties_translate) | Translates Camel configuration properties between Camel Main, Spring Boot and Quarkus, such as those of the HTTP server and the management endpoints. |

### Route Diagram and Topology

 
| Tool | Description |
| --- | --- |
| [`camel_render_route_diagram`](camel-jbang-mcp-tools.md#_camel_render_route_diagram) | Draws the routes of a source file (YAML, XML, Java) as a PNG image or as text. Use it to review, document or troubleshoot a route. |
| [`camel_render_route_topology`](camel-jbang-mcp-tools.md#_camel_render_route_topology) | Draws how the routes of source files connect, and the external systems they use, as JSON, text or PNG. Nothing has to run. For a running integration use `camel_runtime_route_topology`. |

### OpenAPI Contract-First

Since Camel 4.6, the recommended approach for building REST APIs from OpenAPI specifications is **contract-first**: referencing the OpenAPI spec directly at runtime via `rest:openApi` rather than generating REST DSL code. These tools help validate and scaffold that workflow, following the rules of the `rest-openapi` component.

 
| Tool | Description |
| --- | --- |
| [`camel_openapi_validate`](camel-jbang-mcp-tools.md#_camel_openapi_validate) | Checks if an OpenAPI specification works with the contract-first REST support of Camel, and returns errors, warnings and information. |
| [`camel_openapi_scaffold`](camel-jbang-mcp-tools.md#_camel_openapi_scaffold) | Generates a YAML file with a `rest:openApi` block and a route stub for each operation. With `missingOperation=mock` it also lists the mock files for the operations without a route. |

### SOAP (WSDL)

These tools do what `camel generate wsdl` does, from the content of a WSDL 1.1 document with SOAP 1.1 or 1.2 bindings. As the WSDL is given as content, they read no file and call no host: a `wsdl:import` of the WSDL is not followed but listed as a warning, and the samples of the elements in a schema that it imports are left out.

 
| Tool | Description |
| --- | --- |
| [`camel_wsdl_inspect`](camel-jbang-mcp-tools.md#_camel_wsdl_inspect) | Lists the services, ports and operations of a WSDL, with the CXF endpoint options. `samples=true` adds sample messages and a `curl` command. |
| [`camel_wsdl_scaffold`](camel-jbang-mcp-tools.md#_camel_wsdl_scaffold) | Generates a YAML route for a port of the WSDL: a SOAP service with `route=consumer`, or a SOAP client with `route=producer`. |

### Migration

 
| Tool | Description |
| --- | --- |
| [`camel_migration_recipes`](camel-jbang-mcp-tools.md#_camel_migration_recipes) | Returns the Maven commands that run the OpenRewrite recipes for an upgrade, for Camel Main, Spring Boot or Quarkus. The project must compile first. With `javaVersion` it also checks the Java version. |
| [`camel_migration_check`](camel-jbang-mcp-tools.md#_camel_migration_check) | Tells what an upgrade of a project brings, as `camel update check` does: Java version, fixed advisories, removed components, and the notes of the upgrade guides about what the project uses. It changes nothing. |
| [`camel_migration_guide_search`](camel-jbang-mcp-tools.md#_camel_migration_guide_search) | Searches the migration and upgrade guides for a component, API or other term. Use it instead of a web search for removed components, renamed APIs and breaking changes. |
| `camel_migration_wildfly_karaf` | Helps to move a project off WildFly, Karaf or a WAR. `sourceRuntime` is `wildfly` (also for a plain WAR) or `karaf`. Returns the Maven archetype command for the new project, the steps and the URLs of the guides. |

### Version Management

 
| Tool | Description |
| --- | --- |
| `camel_version_list` | Lists available Camel versions for a given runtime, including release dates, JDK requirements, and LTS status. |

### Runtime Introspection

> **Note**
> Runtime tools require a running Camel application started via `camel run`. They communicate with the application through the file-based IPC protocol in `~/.camel/`.

To choose the application, give `nameOrPid`. When you leave it out and exactly one Camel process is running, the server finds it by itself.

 
| The call | What happens |
| --- | --- |
| Gives the integration as `name`, `pid` or `integration` | It is accepted, too. |
| Gives `nameOrPid` to `camel_get_log`, `camel_get_errors`, `camel_control`, `camel_eval_expression` or `camel_eval_dataformat`, which take `name` | It is accepted, too. |
| Names the integration with another argument that the tool does not take, such as `process` or `app` | It is refused, and not run against the one integration that runs. |
| Names the pid of the MCP server itself | It is refused. The MCP server is not listed, and is not selected when no name is given. |

#### Process Discovery

 
| Tool | Description |
| --- | --- |
| `camel_runtime_processes` | List all running Camel processes that can be inspected. Returns PID, name, and context name for each discovered process. |

#### Context and Routes

 
| Tool | Description |
| --- | --- |
| `camel_runtime_context` | Get Camel context information: name, version, state, uptime, route count, exchange statistics. |
| [`camel_runtime_routes`](camel-jbang-mcp-tools.md#_camel_runtime_routes) | Lists the routes with their state, uptime, messages processed, last error and throughput. With the message history on, it also counts the steps that got different body types. |
| [`camel_runtime_route_source`](camel-jbang-mcp-tools.md#_camel_runtime_route_source) | Returns the source code of the routes, for all files or those that match a name with wildcards. Long code is cut. |
| `camel_runtime_route_dump` | Dumps route definitions in XML, YAML or Java DSL. `routeId` is a route id or a pattern such as `orders*` (all routes when omitted). `limit` is the most routes to return (all by default). |
| [`camel_runtime_route_structure`](camel-jbang-mcp-tools.md#_camel_runtime_route_structure) | Shows the routes as a tree of processors. With the message history on, each step has the body types and formats it got, so you see where a body is not what the step takes. |
| `camel_runtime_processor_detail` | Shows the type, id and configured options of every processor of a route. `includeDocs=true` adds the documentation of each EIP and endpoint option from the catalog. |
| [`camel_runtime_route_control`](camel-jbang-mcp-tools.md#_camel_runtime_route_control_and_camel_runtime_route_resume) | Starts, stops, suspends or resumes a route by its ID. It is marked destructive, as stop and suspend take the consumer of the route offline. |
| [`camel_runtime_route_resume`](camel-jbang-mcp-tools.md#_camel_runtime_route_control_and_camel_runtime_route_resume) | Starts a stopped route, or resumes a suspended one, by its ID. It is not marked destructive, so a client at the `read-write` access level can use it. |
| `camel_runtime_route_topology` | Get the inter-route topology showing how routes connect to each other and to external endpoints. Returns nodes and edges describing the route graph. |

#### Observability

 
| Tool | Description |
| --- | --- |
| `camel_runtime_health` | Get health check status for the Camel application. |
| [`camel_runtime_endpoints`](camel-jbang-mcp-tools.md#_filters_of_endpoints_properties_services_and_threads) | Lists the endpoints with their URIs and usage statistics. `filter` and `limit` narrow the list. |
| `camel_runtime_inflight` | Show currently in-flight exchanges (messages being processed). |
| `camel_runtime_blocked` | Show blocked exchanges that are stuck or waiting. |
| `camel_runtime_top` | Show top processor statistics: which processors are slowest and most active. |
| [`camel_runtime_timeline`](camel-jbang-mcp-tools.md#_camel_runtime_timeline) | Shows what happened per second in the last minutes (up to 5), for each route: exchanges, times, redeliveries, errors, open circuit breakers and chaos faults. Use it to see when a problem started. |
| `camel_runtime_memory` | Show JVM memory usage (heap/non-heap), garbage collection stats, and thread counts. |
| `camel_runtime_heap_histogram` | Get a class-level heap histogram showing instance counts and byte usage per class. Useful for diagnosing memory leaks and understanding which classes dominate heap usage. |
| [`camel_runtime_heap`](camel-jbang-mcp-tools.md#_camel_runtime_heap) | Writes a heap dump file with `view=dump`, or looks for a memory leak with Java Flight Recorder with `view=leak`. |
| [`camel_runtime_history`](camel-jbang-mcp-tools.md#_camel_runtime_history) | Shows the path of the last completed exchange: the processors visited, with headers, body and timing. `summary=true` gives only the steps. |
| [`camel_runtime_thread_dump`](camel-jbang-mcp-tools.md#_filters_of_endpoints_properties_services_and_threads) | Returns a JVM thread dump with the names, states and stack traces of the threads. `filter` (on the name) and `limit` narrow it. |

#### Data, Resilience and Analysis

 
| Tool | Description |
| --- | --- |
| [`camel_runtime_sql`](camel-jbang-mcp-tools.md#_camel_runtime_sql_and_camel_runtime_sql_select) | Runs a SQL statement against a DataSource of the application. Use it to look at the data of a route, or to try a statement. It is marked destructive, as a statement can change or drop data. |
| [`camel_runtime_sql_select`](camel-jbang-mcp-tools.md#_camel_runtime_sql_and_camel_runtime_sql_select) | Runs a single SELECT, SHOW or DESCRIBE, and refuses other statements. It is not marked destructive, so a client at the `read-write` access level can use it. It is still not a guarantee that no data changes. |
| [`camel_runtime_http_endpoints`](camel-jbang-mcp-tools.md#_camel_runtime_http_endpoints_and_camel_runtime_http_request) | Lists the HTTP endpoints that the application serves (Rest DSL and platform-http), with the base URL of the server. `includeSpec=true` adds the OpenAPI contract. |
| [`camel_runtime_http_request`](camel-jbang-mcp-tools.md#_camel_runtime_http_endpoints_and_camel_runtime_http_request) | Sends an HTTP request to the server of the application on localhost, and returns the status, headers and body. Any other host is refused. |
| `camel_runtime_tool_groups` | Which runtime tool groups (`sql`, `tracing`, `resilience`, `http`, `chaos`) the application needs, from what its status shows. See [Tool groups for local models](#_tool_groups_for_local_models). |
| `camel_runtime_datasources` | Datasource connection pool status: active, idle and total connections, max pool size and waiting threads. |
| `camel_runtime_sql_trace` | Traced SQL executions of the camel-sql and camel-jdbc components with timing, row counts, route ID and failure status. |
| `camel_runtime_circuit_breakers` | Circuit breaker state (CLOSED/OPEN/HALF\_OPEN), call counts, failure rates and not-permitted calls. |
| `camel_runtime_metrics` | Micrometer metrics: counters, gauges, timers and distributions (requires `--observe` or camel-micrometer). |
| `camel_runtime_spans` | OpenTelemetry spans with trace IDs, durations, route IDs and status (requires `--observe`). `limit` is a number (default 100; 0 or less gives the default). |
| `camel_runtime_startup_steps` | Startup recorder steps with duration, level and type (requires `camel.main.startup-recorder=backlog`). |

#### Chaos

These tools add faults to an application while it runs, and read what the faults did. They do the same as `camel cmd chaos-add`, `chaos-change`, `chaos-remove`, `chaos-clear` and `camel get chaos`.

The application needs `camel-chaos` (`camel run --chaos`), and chaos must be switched on: with the profile `dev`, the default of `camel run`, or with `camel.chaos.enabled=true`, but never with the profile `prod`.

A rule is one line in the form of `camel.chaos.rules`, such as `endpoint=kafka:orders* error rate=0.1 until=5m`. See [Chaos](../components/next/others/chaos.md).

Adding, changing, removing and clearing go through the `chaos` action of the CLI connector. A rule that is not valid is refused with the reason of the rule parser. With chaos off, every tool that changes rules is refused. The list and the report read the chaos console from the status of the application.

   
| Tool | `readOnlyHint` | `destructiveHint` | Description |
| --- | --- | --- | --- |
| [`camel_runtime_chaos_list`](camel-jbang-mcp-tools.md#_chaos_tools) | `true` | `false` | The current rules, their state and what each one has done, or why chaos is off. |
| [`camel_runtime_chaos_report`](camel-jbang-mcp-tools.md#_chaos_tools) | `true` | `false` | The report: the verdict and whether it is final, the seed, every version of every rule, the expectations, the counts per route and the last 20 faults. |
| [`camel_runtime_chaos_suggest`](camel-jbang-mcp-tools.md#_chaos_tools) | `true` | `false` | Suggests rules to try for each route, the most useful first, such as for an HTTP call without a circuit breaker. Nothing is added. |
| [`camel_runtime_chaos_check`](camel-jbang-mcp-tools.md#_chaos_tools) | `true` | `false` | Checks one or more rules without adding them, and says what they would hit now. A rule that is not valid is refused with the reason. |
| [`camel_runtime_chaos_add`](camel-jbang-mcp-tools.md#_chaos_tools) | `false` | `true` | Adds one or more rules, and returns their ids. |
| [`camel_runtime_chaos_change`](camel-jbang-mcp-tools.md#_chaos_tools) | `false` | `true` | Gives the rule with the `id` a new `rule`. |
| `camel_runtime_chaos_remove` | `false` | `false` | Removes the rule with the `id`; the report keeps what it did. |
| [`camel_runtime_chaos_clear`](camel-jbang-mcp-tools.md#_chaos_tools) | `false` | `false` | Removes all rules, and returns how many. `reset=true` also starts a new report, for a new experiment. |
| [`camel_runtime_chaos_load`](camel-jbang-mcp-tools.md#_chaos_tools) | `false` | `true` | Loads a scenario, the text of a `.chaos` file. The rules there are now are removed and the report starts again. |
| [`camel_runtime_chaos_explore_start`](camel-jbang-mcp-tools.md#_chaos_tools) | `false` | `false` | Starts an exploration: a time to try rules in (10 minutes by default). All its rules are removed at the deadline. |
| [`camel_runtime_chaos_experiment`](camel-jbang-mcp-tools.md#_chaos_tools) | `false` | `true` | Runs one experiment in the exploration: adds the rules, sends messages, waits for the expectations, and returns the verdict. |
| [`camel_runtime_chaos_explore_finish`](camel-jbang-mcp-tools.md#_chaos_tools) | `false` | `false` | Finishes the exploration before its deadline, and returns what was tried, with the verdicts. |

Who asks before a rule is added, and where the tools are not offered:

 
| Where | What happens |
| --- | --- |
| A client that honours `destructiveHint` | It asks before it adds or changes a rule, loads a scenario, or runs an experiment. These are marked destructive, as a rule makes messages fail, wait or get lost, and its `exception=` can name any exception class. Removing and clearing are not, as they only take faults away, and the report keeps the removed rules. |
| The `read-write` access level (`camel.mcp.security.access-level`) | It does not offer the destructive tools. The same is so for `camel_runtime_route_control`, `camel_runtime_sql`, `camel_runtime_send` and `camel_write_file`. |
| The `read-only` access level | It offers the list, the report, what to try, and the check. |
| `camel ask` | It has the same tools (`chaos_add` and the others). It asks you before it adds or changes a rule, or loads a scenario, and shows the rules of the scenario. It asks once for an exploration (`chaos_explore_start`), and not for each experiment in it, as camel-chaos removes their rules at its deadline. It asks for the messages of an experiment as `send_message` does. |
| `camel run --mcp`, the development MCP tools over HTTP | Only the list and the report. A rule is never added, changed, removed, checked, suggested or loaded over the HTTP server of the application. |

#### Tool groups for local models

A client that drives a small local model pays for every tool schema on every request. Rather than listing every runtime tool, it can offer the core tools plus the groups the selected application needs, which `camel_runtime_tool_groups` works out from the application’s status:

  
| Group | Loads when the application has | Tools |
| --- | --- | --- |
| `sql` | a datasource, a `sql`, `sql-stored`, `jdbc`, `spring-jdbc` or `jpa` endpoint, or traced SQL statements | `camel_runtime_sql`, `camel_runtime_sql_select`, `camel_runtime_datasources`, `camel_runtime_sql_trace` |
| `tracing` | OpenTelemetry, enabled message tracing, or Micrometer | `camel_runtime_trace`, plus `camel_runtime_spans` with OpenTelemetry and `camel_runtime_metrics` with Micrometer |
| `resilience` | a circuit breaker in a route, or circuit breakers in the Resilience4j or Fault Tolerance status | `camel_runtime_circuit_breakers` |
| `http` | Rest DSL services or platform-http endpoints, or a `platform-http`, `rest` or `rest-openapi` consumer | `camel_runtime_http_endpoints`, `camel_runtime_http_request` |
| `chaos` | `camel-chaos` (its console in the status), switched on or off; the guidance line says which | the tools of [Chaos](#_chaos); with chaos off only the list and the report |

The answer has:

-   the name of the application and its pid;
    
-   `core`: the shared `camel_*` tools that a small model should always get;
    
-   each loaded group, with its tools and one line of guidance for the system prompt, for example `SQL: datasource(s) orders (HikariCP), used by sql endpoints. Table names come from the SQL trace (camel_runtime_sql_trace); don't guess a schema.`;
    
-   `signals`: what in the status loaded each group;
    
-   `fingerprint`: it stays the same as long as the groups, the datasources, the HTTP base URL, and chaos on or off do.
    

Call the tool when the user selects an application, or when the application reloads. Rebuild the tool list and the prompt only when the fingerprint changes. The prompt then stays the same, and a local model keeps its prompt cache.

A status written by an older Camel version may lack some of the keys, which just loads fewer groups.

The Camel TUI does the same for its AI panel, see [Tool groups from the selected integration](camel-jbang-tui-local-models.md#_tool_groups_from_the_selected_integration).

#### Configuration and Registry

 
| Tool | Description |
| --- | --- |
| `camel_runtime_variables` | Show exchange variables in the Camel context. |
| `camel_runtime_consumers` | Show consumer statistics (polling consumers, event-driven consumers). |
| [`camel_runtime_properties`](camel-jbang-mcp-tools.md#_filters_of_endpoints_properties_services_and_threads) | Shows the configuration properties of the application. `filter` (on the key and the value) and `limit` narrow the list. |
| [`camel_runtime_services`](camel-jbang-mcp-tools.md#_filters_of_endpoints_properties_services_and_threads) | Shows the services of the Camel service registry. `filter` (on the component, the endpoint URI, the service URL and the route ID) and `limit` narrow the list. |

#### Interaction and Debugging

 
| Tool | Description |
| --- | --- |
| [`camel_runtime_send`](camel-jbang-mcp-tools.md#_arguments_that_many_tools_have) | Sends a test message to an endpoint of the application, with `headers` and a body. It is marked destructive, as the message runs through the routes and whatever they call. |
| [`camel_runtime_trace`](camel-jbang-mcp-tools.md#_camel_runtime_trace_and_camel_runtime_trace_dump) | Turns message tracing on or off, or dumps the traced messages. |
| [`camel_runtime_trace_dump`](camel-jbang-mcp-tools.md#_camel_runtime_trace_and_camel_runtime_trace_dump) | Dumps the traced messages, as `camel_runtime_trace` with `action=dump` does. It is read-only, so a client at the `read-only` access level can use it. |
| `camel_runtime_record` | Record the messages of a route to a new folder, to replay them after a change. See [Recording and replaying messages](#_recording_and_replaying_messages). |
| `camel_runtime_replay` | Send recorded messages to a route again, and compare what the route answers and sends with the recording. Marked destructive: the messages run through the route. See [Recording and replaying messages](#_recording_and_replaying_messages). |
| [`camel_runtime_ai_trace`](camel-jbang-mcp-tools.md#_camel_runtime_ai_trace) | Shows how the application used AI: the model calls with their tokens and times, the newest agent runs with their tool calls, and the latency of the AI components. |
| [`camel_runtime_ai_conversation`](camel-jbang-mcp-tools.md#_camel_runtime_ai_conversation) | Returns the conversation of one agent run, by the `runId` from `camel_runtime_ai_trace`. Messages are recorded only at `camel.aiObservability.level=full`, and may have data of your customers. |
| `camel_runtime_browse` | Browses the messages of an endpoint, such as those queued in a SEDA endpoint. `limit` is the most messages to return (50 by default), and `bodyMaxChars` the most characters of each body (32768 by default). |

#### Recording and replaying messages

An AI agent can work on a route with the same messages over and over again, without the real systems. `camel_runtime_record` and `camel_runtime_replay` do what `camel trace --save --with-reply` and `camel cmd replay` do (see [Replaying recorded messages and comparing the answers](camel-jbang-replay.md#_replaying_recorded_messages_and_comparing_the_answers)).

The steps:

1.  Turn tracing on with `camel_runtime_trace`, and send messages to the route with `camel_runtime_send` or `camel_runtime_http_request`.
    
2.  Record them with `camel_runtime_record`. The files are in a new folder, such as `recordings/orders`, in the directory of the integration: the messages, what the route answered, and what it sent to external systems and got back.
    
3.  Stop the integration with `camel_control`, and start it with `camel_run` and `stub`, such as `http,sql`. The stubs answer what the real systems did.
    
4.  To try the route with other messages, start it with `stubAnswers` and the folder: the stubs then give the closest recorded answer to any message.
    
5.  Change the route, and call `camel_runtime_replay`: it tells how many messages are the same and which are different, with the differences. Repeat this until the result is right.
    

`camel_runtime_record`:

-   Takes the messages traced so far, oldest first, at most `count` (20 by default).
    
-   With `seconds` (at most 120) it waits for messages that come in from outside. Tracing is turned on for that time when it is off, and then only new messages are recorded.
    
-   Masks the values of sensitive headers, such as `Authorization`, unless `mask` is `false`. The bodies are real data, which may hold personal data and secrets: do not commit the files.
    

`camel_runtime_replay`:

-   Refuses when the route calls an external system that is not stubbed, and says what to stub. The tool has no option to call the real systems: to do that is for you to decide, with `camel cmd replay --allow-remote`.
    
-   `ignore` names what is different each time, such as `/createdAt` or `header:orderTime`.
    
-   `delay=none` makes the stubs answer at once. By default they take as long as the real systems did.
    
-   The answer has the first 10 messages that are not the same, with at most 10 differences each and long values cut. `messages=003` replays that message only, and gives its differences nearly in full.
    
-   A replay ends after 60 seconds, and then says which `messages` to go on with.
    

`camel ask` has the same tools, `record_messages` and `replay_messages`. It asks you before it records.

## Available Resources

Besides the tools, the server has MCP resources: reference data that a client reads with `resources/read`, without calling a tool. All of them are read-only and answer JSON. `resources/list` lists the fixed ones, and `resources/templates/list` the templates, where the part in braces is filled in by the client.

 
| Resource | Content |
| --- | --- |
| Errors |
| `camel://error/exception-catalog` | The known Camel exceptions (such as `NoSuchEndpointException` and `FailedToCreateRouteException`) with their common causes, suggested fixes and documentation links. |
| `camel://error/exception-catalog/{version}` | The same, with the documentation links for a Camel version (`4.18.x`, or `next` for the development docs). |
| `camel://error/exception/{name}` | One exception, by its class name. |
| `camel://error/exception/{name}/{version}` | One exception, with the documentation links for a Camel version. |
| Migration |
| `camel://migration/guides` | The migration and upgrade guides (Camel 2 to 3, 3 to 4, and the minor upgrades) with title, URL and summary. |
| `camel://migration/guide/{name}` | One guide: `migration-and-upgrade`, `camel-3-migration`, `camel-4-migration`, `camel-3x-upgrade` or `camel-4x-upgrade`. |
| Dependencies |
| `camel://dependency/core-transitive-artifacts` | The artifacts that come with `camel-core` (core modules and built-in components such as `camel-direct`), which a `pom.xml` that declares `camel-core` does not need to declare. `camel-spring-boot-starter` brings the components too; `camel-main`, the other starters and Camel Quarkus do not bring them all. |
| `camel://dependency/bom-template/{runtime}` | The `dependencyManagement` snippet that imports the Camel BOM for `main`, `spring-boot` or `quarkus`. |
| Security |
| `camel://security/components` | The most common security-sensitive components by category (network, messaging, files, databases, …​), with risk level and considerations, and the names of the other components that have a secret or insecure option. |
| `camel://security/component/{name}` | One component: risk level (`unrated` without specific advice), considerations, category, its secret and insecure options, and catalog information. |
| `camel://security/best-practices` | Security best practices for routes: TLS, secrets, authentication, input validation and more. |
| `camel://security/advisories` | The published Camel CVE advisories, see [Security advisory data](#_security_advisory_data). |
| `camel://security/advisory/{cve}` | One advisory, by its CVE id: affected and fixed versions, mitigation and components. |
| Testing |
| `camel://testing/infra-services` | The services of camel-test-infra (most of them based on Testcontainers), with the component schemes they serve, their service class, factory class if any, the expression that creates them and its imports, and the Maven artifact. |
| `camel://testing/infra-service/{scheme}` | The test service for a component scheme, with a usage snippet and its imports; see [Testing resources](#_testing_resources). |
| `camel://testing/dst-worlds` | The fake worlds of camel-test-dst by component, and the components with a consumer that have none yet. |

## Available Prompts

Prompts are structured multi-step workflows that guide the LLM through orchestrating multiple tools in the correct sequence. Instead of the LLM having to discover which tools to call and in what order, a prompt provides the complete workflow as a step-by-step plan.

MCP clients that support prompts (such as Claude Desktop) expose them as selectable workflows. The LLM receives the instructions and executes each step by calling the referenced tools.

  
| Prompt | Arguments | Description |
| --- | --- | --- |
| `camel_build_integration` | `requirements` (required), `runtime` (optional) | Guided workflow to build a Camel integration from natural-language requirements. Walks through seven steps: identify components, identify EIPs, get component documentation, build the YAML route, validate it with the YAML DSL schema, run a security review, and present the final result with explanations and run instructions. |
| `camel_migrate_project` | `pomContent` (optional), `targetVersion` (optional) | Guided workflow to migrate a Camel project to a newer version. Walks through six steps: analyze the project’s `pom.xml`, determine the target version, get the replatforming guidance for WildFly/Karaf, get OpenRewrite migration recipes with the Java version check, search migration guides for breaking changes per component, and produce a structured migration summary with blockers, breaking changes, commands, and manual steps. |
| `camel_security_review` | `route` (required), `format` (optional) | Guided workflow to perform a security audit of a Camel route. Walks through three steps: analyze the route for security-sensitive components and vulnerabilities, understand the route structure and data flow, and produce an actionable audit checklist organized into critical issues, warnings, positive findings, recommendations, and compliance notes. |
| `camel_diagnose_route` | `routeId` (optional), `symptom` (optional) | Guided workflow to diagnose issues with a running Camel route: gather runtime state, errors, health, message history, and produce a root cause analysis with actionable fixes. |
| `camel_optimize_route` | `routeId` (optional), `goal` (optional) | Guided workflow to optimize a Camel application’s performance: analyze throughput, identify bottlenecks, review resource usage, and produce prioritized optimization recommendations. |
| `camel_chaos_explore` | `budget` (optional), `focus` (optional), `name` (optional) | The AI explores by itself how a running application with camel-chaos copes with faults, for the time in `budget` (10 minutes by default), and finishes with a report. |

`camel_chaos_explore` starts an exploration, runs one experiment per call (`camel_runtime_chaos_experiment`) from the suggestions, and reads each verdict. The report says what held, what broke, with the evidence and a hint, and what was not tried. The prompt asks nothing on the way and never changes the routes, and camel-chaos removes the rules at the deadline. It is the same as `camel cmd chaos-explore`.

## Security layer

The server has an optional security layer, off by default, for a server that is shared or reached over HTTP. It is configured with MicroProfile Config properties: as system properties of `java -jar` (`-Dcamel.mcp.security.enabled=true`) or as environment variables, which `camel mcp` passes on to the server (`CAMEL_MCP_SECURITY_ENABLED=true`).

  
| Property | Default | Description |
| --- | --- | --- |
| `camel.mcp.security.enabled` | `false` | Turns the security layer on. The other properties apply only when it is on. |
| `camel.mcp.security.access-level` | `admin` | Which tools the server offers: `read-only` (the read-only tools), `read-write` (all but the destructive tools) or `admin` (all tools). |
| `camel.mcp.security.audit.enabled` | `false` | Logs every tool call and its result, and the tools hidden by the access level. |
| `camel.mcp.security.audit.include-arguments` | `true` | Includes a summary of the arguments in the audit log. |
| `camel.mcp.security.redaction.enabled` | `false` | Masks secrets in tool results: the values of keys that Camel knows as sensitive, such as passwords and tokens. |
| `camel.mcp.security.redaction.patterns` |  | More regular expressions to mask, comma separated. |
| `camel.mcp.security.max-argument-length` | `10000` | The longest string argument accepted, in characters. A longer one is refused, never cut. |

A tool that the access level does not allow is left out of `tools/list`. `read-write` changes existing files with `camel_edit_file`, but cannot create one: that takes `camel_write_file`, which only `admin` offers. A tool without MCP annotations has the defaults of the MCP specification (not read-only, destructive), so only `admin` offers it.

The Read-only and Destructive columns of [All tools at a glance](#_all_tools_at_a_glance) show what each access level offers. For example, `read-write` does not offer `camel_control`, `camel_runtime_route_control`, `camel_runtime_sql`, `camel_runtime_send`, `camel_runtime_replay` and the chaos tools that add rules, and `read-only` offers no tool that writes a file.

The read-only `camel_eval_expression` tool is offered at every access level, but below `admin` it accepts only the data-navigation expression languages (`simple`, `jsonpath`, `jq`, `xpath`) and the default (`simple`, used when no language is given). A call at `read-only` or `read-write` that asks for any other language, such as `groovy`, `java`, `bean`, `python3`, `js` or `mvel`, is refused; set `camel.mcp.security.access-level=admin` for a client that must evaluate those. `camel_eval_dataformat` has no `language` argument and is not affected.

This gate removes the languages that run code outright, but `read-only` is not a hard boundary against running code: the `simple` language stays available, and it can call static methods through a bean reference such as `${bean:type:Foo?method=...}`. The gate therefore matters mainly for `read-only`, since `read-write` already offers `camel_edit_file` and `camel_run`, which run project code anyway.