# Camel CLI

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Apache Camel is an open source integration framework for Java. It connects systems: a route reads from one system, transforms the message, and sends it to another, with error handling and retries. It has 350+ connectors, such as Kafka, databases, files, HTTP and the cloud services. AI agents can write the routes for you, and can call them as tools.

The Camel CLI is the quickest way to start: write a route in YAML, Java or XML, and run it from the terminal.

> **Note**
> Development only
>
> The Camel CLI is a development tool, for developers and AI agents. It is **not** for running or managing integrations in production.
>
> It has no security and no user permissions: anyone, or any AI agent, working as the same user on the machine has full control over the local Camel integrations — running and stopping them, changing their source, sending messages to them and running commands. To go to production, use `camel export` to generate a Spring Boot, Quarkus or Camel Main project, and build and run that as any other application.

The CLI gives you a complete development environment in the terminal, from a first prototype to a project ready for production, without an IDE, a Maven project or boilerplate code. Run a route, debug it, and trace its messages. Start the infrastructure it needs, and export it to Spring Boot or Quarkus when you are ready.

New to Camel? [Getting Started](getting-started.md) takes you from the installation to your first route, and [Why Camel](/why-camel/) and [When to use Camel](/when-to-use/) tell when it fits, and when it does not.

## Why Camel CLI

**From nothing to running in seconds.** Create and run an integration with two commands: no project skeleton, no POM file, no IDE. The CLI detects the Camel components your route needs and downloads them on the fly.

**The full development lifecycle.** The CLI is not just a runner. It includes a route debugger, a message tracer, health checks, metrics, a data transformation prototyper, and an export command that turns your prototype files into a Spring Boot, Quarkus or Camel Main project.

**Made for the terminal, and for AI agents.** Every capability is a CLI command with structured output, for developers and for AI coding assistants that work in a terminal. The [Camel CLI MCP Server](camel-jbang-mcp.md) gives AI tools (Claude Code, GitHub Copilot, JetBrains AI, and others) the Camel catalog and the running integrations, and the [Camel TUI](camel-jbang-tui.md) is a visual dashboard in the terminal, which works over SSH, in containers, and wherever there is no browser.

**350+ connectors, one CLI.** The whole Apache Camel ecosystem (Kafka, AWS, databases, REST, messaging, files, and hundreds more) is available through a single `camel run` command, without managing dependencies.

**A path to production.** Start with plain files for fast prototyping. When the integration is ready, `camel export` generates a Maven project for Spring Boot, Quarkus, or Camel Main. Your prototype code becomes your production code.

## Quick Start

Install the CLI with the installer script (Linux and macOS; see [Installing the Camel CLI Launcher](camel-jbang-launcher-install.md) for Windows):

```bash
curl -fsSL https://camel.apache.org/install.sh | sh
```

This installs the latest release, which can be newer than the current LTS release. To install the newest LTS release instead (`camel self-update` then keeps it on LTS releases):

```bash
curl -fsSL https://camel.apache.org/install.sh | sh -s -- --version LTS
```

If you use [JBang](https://www.jbang.dev/download/), you can install it with JBang instead, see [Installing with JBang](camel-jbang-installation.md#_installing_with_jbang).

Create a route and run it:

```bash
camel init hello.yaml
camel run hello.yaml
```

Run in dev mode with live reload:

```bash
camel run hello.yaml --dev
```

The [Getting Started](camel-jbang-getting-started.md) page takes it from there.

## Cheat sheet

The commands you use most:

 
| Command | What it does |
| --- | --- |
| `camel init hello.yaml` | Creates a route file (`.yaml`, `.java` or `.xml`). |
| `camel run hello.yaml --dev` | Runs the route, and reloads it when you save the file. |
| `camel run --example` | Lists the built-in examples; `camel run --example=timer-log` runs one. |
| `camel ps` | Lists the running integrations. |
| `camel log hello` | Shows the log of an integration. |
| `camel get route` | Shows the routes of the running integrations, with their status and statistics. |
| `camel cmd send hello --body=Hi` | Sends a message to an integration. |
| `camel trace hello` | Shows the messages as they go through the routes. |
| `camel stop hello` | Stops an integration. |
| `camel tui` | Opens the Camel TUI, to watch, run and edit integrations. |
| `camel doc kafka` | Shows the documentation of a component, EIP, language or data format. |
| `camel export --runtime=spring-boot hello.yaml` | Exports the integration to a Maven project. |

Every command has `--help`, and the [Command Reference](jbang-commands/camel-jbang-commands.md) lists them all.

### Curated pattern recipes

**Since Camel 4.25**

The Camel Catalog includes curated integration-pattern recipes with recommended options, operational pitfalls, component requirements and validated YAML route examples. Search or list them from the terminal:

```bash
camel catalog recipe
camel catalog recipe kafka
camel catalog recipe --id=idempotent-consumer
camel catalog recipe --id=idempotent-consumer --json
```

The default output is Markdown. Use `--json` for structured recipe data. In the Camel TUI, open the F2 Actions menu and choose **Browse Recipes…​** to filter the same catalog and preview a complete recipe.

## What can I do with the CLI

  
| Task | Command | Page |
| --- | --- | --- |
| Install, update and pin the CLI | `install.sh`, `camel self-update`, `camel wrapper` | [Installation Options](camel-jbang-installation.md) |
| Create and run a first route, browse the catalog | `camel init`, `camel run`, `camel catalog`, `camel doc` | [Getting Started](camel-jbang-getting-started.md) |
| Run with live reload, properties, profiles, dependencies and runtimes | `camel run`, `camel dev` | [Running Camel](camel-jbang-running.md) |
| Start a database, broker or other service for development | `camel infra run` | [Dev Services](camel-jbang-dev-services.md) |
| Write and wire Java beans | `camel run *.java` | [Java Beans](camel-jbang-beans.md) |
| Prototype a data transformation, convert routes between DSLs | `camel transform` | [Data Transformation](camel-jbang-transforming.md) |
| Check routes and properties before running them | `camel validate` | [Validation](camel-jbang-validation.md) |
| Send and receive messages, script, edit, update dependencies | `camel cmd send`, `camel cmd receive`, `camel script` | [Development Tools](camel-jbang-devtools.md) |
| Debug routes, step through breakpoints, attach an IDE | `camel debug`, `camel run --jvm-debug` | [Debugging](camel-jbang-debugging.md) |
| List, stop and control integrations; logs, traces, health and metrics | `camel ps`, `camel get`, `camel log`, `camel trace`, `camel stop` | [Managing Integrations](camel-jbang-managing.md) |
| Find errors, memory leaks, blocked threads, slow startups | `camel get error`, `camel cmd thread-dump`, `camel cmd heap-dump` | [Diagnostics](camel-jbang-diagnostics.md) |
| Ask about running integrations, explain routes, harden security | `camel ask`, `camel explain`, `camel harden` | [AI Tools](camel-jbang-ai.md), [AI Providers](camel-jbang-ai-providers.md) |
| Export to Spring Boot, Quarkus or Camel Main; SBOM, plugins, versions, upgrades | `camel export`, `camel sbom`, `camel plugin`, `camel update` | [Export to Maven](camel-jbang-projects.md) |
| Export and run from Java, for IDEs and other tools | Java API | [Java API for Export and Run](camel-jbang-java-api.md) |
| Run from GitHub or the clipboard, stub components, inline code | `camel run github:...`, `camel run --stub` | [Tips and Recipes](camel-jbang-tips.md) |
| Set defaults for the options, troubleshoot | `camel config`, `camel dirty` | [Configuration](camel-jbang-configuration.md) |
| Use the CLI from scripts, CI and AI agents | exit codes, `--json` | [Exit Codes and Output](camel-jbang-exit-codes.md) |
| Look up every command and option | `camel <command> --help` | [Command Reference](jbang-commands/camel-jbang-commands.md) |

### Plugins and Extensions

 
| Extension | Description |
| --- | --- |
| [Camel CLI Launcher](camel-jbang-launcher.md) | The distribution of the Camel CLI that the installer script installs: runs the CLI without JBang. |
| [Kubernetes Plugin](camel-jbang-kubernetes.md) | Build and deploy Camel integrations to Kubernetes and OpenShift. |
| [Testing Plugin](camel-jbang-test.md) | Automated testing with the Citrus test framework. |
| [Verify (Preview)](camel-jbang-verify.md) | A model check of the routes for message loss and duplicates. |
| [Camel TUI](camel-jbang-tui.md) | Terminal dashboard for developing, monitoring, and debugging Camel integrations with a source editor, route topology, message tracing, and AI integration. |
| [Camel CLI MCP Server](camel-jbang-mcp.md) | Expose the Camel catalog and tools to AI coding assistants via the Model Context Protocol. |

## How It Works

The Camel CLI is a Java application. It is installed either as the self-contained [Camel CLI Launcher](camel-jbang-launcher.md) or through [JBang](https://www.jbang.dev/). When you run `camel run`, the CLI resolves and caches the Camel JARs your routes need from Maven, and runs the routes in a JVM.

Each running integration has the CLI connector, which lets the other commands find and control it from another terminal: `camel ps`, `camel get`, `camel log`, `camel trace`, `camel cmd` and `camel stop`. The Camel TUI and the Camel CLI MCP Server reach the integrations the same way.

![How the Camel CLI fits together: your route files run with camel run --dev, which downloads the components the routes need and reloads on save; the Camel CLI (camel get, camel cmd), the Camel TUI and the MCP server manage the running integration through its CLI connector; when it works, camel export turns the same files into a Maven project for Camel Main, Spring Boot or Quarkus](_images/camel-cli-overview.svg)

For Spring Boot and Quarkus applications, adding the `camel-cli-connector` dependency lets the CLI manage those applications the same way (see [Controlling Spring Boot and Quarkus integrations](camel-jbang-managing.md#_controlling_spring_boot_and_quarkus_integrations)).