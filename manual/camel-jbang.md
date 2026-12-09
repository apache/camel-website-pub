# Camel CLI

> **Note**
> Development only
>
> The Camel CLI is a development tool, for developers and AI agents. It is **not** for running or managing integrations in production.
>
> It has no security and no user permissions: anyone, or any AI agent, working as the same user on the machine has full control over the local Camel integrations — running and stopping them, changing their source, sending messages to them and running commands. To go to production, use `camel export` to generate a Spring Boot, Quarkus or Camel Main project, and build and run that as any other application.

The Camel CLI is the command-line interface for Apache Camel. It gives you a complete, terminal-native development environment for building integrations — from a first prototype to a production-ready project — without requiring an IDE, a Maven project, or boilerplate code.

Write a route in YAML, Java, or XML. Run it. Debug it. Trace messages flowing through it. Spin up the infrastructure it needs. Export it to Spring Boot or Quarkus when you are ready. All from the terminal.

## Why Camel CLI

**Zero-to-running in seconds.** Create and run an integration in three commands — no project skeleton, no POM file, no IDE. The CLI auto-detects the Camel components your route needs and downloads them on the fly.

**Full development lifecycle.** The CLI is not just a runner. It includes a built-in route debugger, a message tracer, health checks, metrics, a data-transformation prototyper, and an export command that produces a production-ready Spring Boot or Quarkus project from your prototype files.

**Terminal-native and AI-ready.** Every capability is a structured CLI command — designed for both human operators and AI coding assistants that work through terminal prompts. The [Camel CLI MCP Server](camel-jbang-mcp.md) exposes the full Camel catalog to AI tools (Claude Code, GitHub Copilot, JetBrains AI, and others), and the [Camel TUI](camel-jbang-tui.md) provides a visual dashboard in the terminal — useful over SSH, in containers, in CI, or in any environment where a browser is not available.

**350+ connectors, one CLI.** The entire Apache Camel ecosystem — Kafka, AWS, databases, REST, messaging, files, and hundreds more — is available through a single `camel run` command. No dependency management required.

**Graduated path to production.** Start with flat files for fast prototyping. When the integration is ready, use `camel export` to generate a full Maven project targeting Spring Boot, Quarkus, or standalone Camel Main. Your prototype code becomes your production code.

## Quick Start

Install the CLI with the installer script (Linux and macOS; see [Installing the Camel CLI Launcher](camel-jbang-launcher-install.md) for Windows):

```bash
curl -fsSL https://camel.apache.org/install.sh | sh
```

This installs the latest release, which can be newer than the current LTS release. To install the newest LTS release instead (`camel self-update` then keeps it on LTS releases):

```bash
curl -fsSL https://camel.apache.org/install.sh | sh -s -- --version LTS
```

Or, if you use [JBang](https://www.jbang.dev/download/):

```bash
jbang app install camel@apache/camel
```

Create a route and run it:

```bash
camel init hello.yaml
camel run hello.yaml
```

Run in dev mode with live reload:

```bash
camel run hello.yaml --dev
```

### Curated pattern recipes

The Camel Catalog includes curated integration-pattern recipes with recommended options, operational pitfalls, component requirements and validated YAML route examples. Search or list them from the terminal:

```bash
camel catalog recipe
camel catalog recipe kafka
camel catalog recipe --id=idempotent-consumer
camel catalog recipe --id=idempotent-consumer --json
```

The default output is Markdown. Use `--json` for structured recipe data. In the Camel TUI, open the F2 Actions menu and choose **Browse Recipes…​** to filter the same catalog and preview a complete recipe.

## What Can You Do

 
| Area | What it covers |
| --- | --- |
| [Getting Started](camel-jbang-getting-started.md) | Installation, shell completion, creating and running your first route, built-in examples. |
| [Installation Options](camel-jbang-installation.md) | Version-pinned installs, offline-safe setups, container images, the Camel CLI Launcher. |
| [Running Camel](camel-jbang-running.md) | Dev mode with hot reload, profiles, properties, dependency management, Maven repositories and settings, Kamelets, platform-http, Spring Boot and Quarkus runtimes, running a Maven project. |
| [Dev Services](camel-jbang-dev-services.md) | Start and manage local infrastructure services (databases, message brokers, etc.) for development and testing, powered by Camel test-infra and containers. |
| [Data Transformation](camel-jbang-transforming.md) | Transforming messages with live reload, using expression languages, components, data formats, and converting between route DSL formats. |
| [Development Tools](camel-jbang-devtools.md) | Sending and receiving messages, JDBC configuration, terminal scripting, IDE editing, updating dependencies. |
| [Validation](camel-jbang-validation.md) | Checking routes, properties and other source files before running them, and normalizing YAML routes. |
| [AI Tools](camel-jbang-ai.md) | Ask questions about running integrations, explain routes, a project overview, and security hardening suggestions. |
| [AI Providers and Local Models](camel-jbang-ai-providers.md) | How the LLM provider is chosen, and running a model locally with Ollama or an OpenAI-compatible server. |
| [Debugging](camel-jbang-debugging.md) | Camel route debugging from the CLI, IDE integration (VSCode, IDEA), Java-level debugging. |
| [Managing Integrations](camel-jbang-managing.md) | Listing and stopping processes, route and group control, developer console, message history, log tailing, message tracing, health checks, metrics, circuit breaker status, Jolokia and Hawtio. |
| [Diagnostics](camel-jbang-diagnostics.md) | Errors and inflight messages, memory leaks, heap and thread dumps, startup, SQL and Kafka, vault secrets. |
| [Export to Maven](camel-jbang-projects.md) | Exporting to Spring Boot / Quarkus / Camel Main, SBOM generation, plugin management, version management, automated upgrades. |
| [Java API for Export and Run](camel-jbang-java-api.md) | Exporting and running integrations from Java, for tools such as IDEs, visual designers and AI agents. |
| [Tips and Recipes](camel-jbang-tips.md) | Run from GitHub or clipboard, stub components, inline code, interactive prompts, upload via HTTP. |
| [Java Beans](camel-jbang-beans.md) | Writing and wiring Java beans into routes using Camel, Spring Boot, or Quarkus annotations. |
| [Configuration](camel-jbang-configuration.md) | CLI configuration options, config commands, configuration precedence, troubleshooting. |
| [Exit Codes and Output](camel-jbang-exit-codes.md) | The exit codes of the commands, stdout and stderr, and stack traces, for scripts, CI and AI agents. |
| [Command Reference](jbang-commands/camel-jbang-commands.md) | Complete reference for all CLI commands and their options. |

### Plugins and Extensions

 
| Extension | Description |
| --- | --- |
| [Camel CLI Launcher](camel-jbang-launcher.md) | Self-contained executable JAR — run the CLI without JBang. |
| [Kubernetes Plugin](camel-jbang-kubernetes.md) | Build and deploy Camel integrations to Kubernetes and OpenShift. |
| [Testing Plugin](camel-jbang-test.md) | Automated testing with the Citrus test framework. |
| [Camel TUI](camel-jbang-tui.md) | Terminal dashboard for developing, monitoring, and debugging Camel integrations with a source editor, route topology, message tracing, and AI integration. |
| [Camel CLI MCP Server](camel-jbang-mcp.md) | Expose the Camel catalog and tools to AI coding assistants via the Model Context Protocol. |

## How It Works

The Camel CLI is a Java application. It is installed either as the self-contained [Camel CLI Launcher](camel-jbang-launcher.md) or through [JBang](https://www.jbang.dev/). When you run `camel run`, the CLI resolves and caches the Camel JARs your routes need from Maven, and runs the routes in a JVM. The CLI communicates with running integrations through a local connector, enabling management commands (`camel ps`, `camel get`, `camel log`, `camel trace`) to inspect and control them from a separate terminal.

For Spring Boot and Quarkus applications, adding the `camel-cli-connector` dependency lets the CLI manage those applications the same way.