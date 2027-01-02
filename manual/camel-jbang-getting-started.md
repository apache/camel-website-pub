# Camel CLI - Getting Started

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Three commands take you from nothing to a running integration: install the Camel CLI, create a route, run it. This page shows them, and then the first things to try: dev mode, the built-in examples, the catalog and the documentation in the terminal.

```bash
curl -fsSL https://camel.apache.org/install.sh | sh
camel init hello.yaml
camel run hello.yaml
```

## Install

Install the Camel CLI with the installer script, which needs only Java 21 or later:

```bash
curl -fsSL https://camel.apache.org/install.sh | sh
```

On Windows (PowerShell):

```powershell
irm https://camel.apache.org/install.ps1 | iex
```

Both install the latest release, which can be newer than the current LTS release. To install the newest LTS release, or an exact version such as `4.22.2`, pass `--version` (`-Version` on Windows):

```bash
curl -fsSL https://camel.apache.org/install.sh | sh -s -- --version LTS
```

The `camel` command is installed in `~/.local/bin`. When that folder is not on your `PATH` yet, the installer says so: add it, and open a new terminal. On Windows, the installer adds its folder to your user `PATH`.

See [Installing the Camel CLI Launcher](camel-jbang-launcher-install.md) for release line selectors, pinning, upgrading with `camel self-update` and switching versions.

Verify that it works:

```bash
camel version
```

No Maven project, no POM file and no IDE are needed.

> **Note**
> The CLI requires internet access to download dependencies on first use. Configure a proxy and mirrors in your Maven `settings.xml`, see [Maven configuration](camel-jbang-running.md#_maven_configuration).

> **Tip**
> For version-pinned installs, the Camel Wrapper, container images, or other ways to install, see [Installation Options](camel-jbang-installation.md).

## Create your first route

`camel init` creates a new route file. The file extension selects the DSL: `.yaml`, `.java` or `.xml`.

### YAML

```bash
camel init hello.yaml
camel run hello.yaml
```

`hello.yaml` is a timer that logs a message every second:

```yaml
- route:
    id: "hello"
    from:
      uri: timer:yaml
      parameters:
        period: "1000"
      steps:
        - setBody:
            expression:
              simple:
                expression: "Hello Camel from ${routeId}"
        - log:
            message: "${body}"
```

Camel starts and logs the message (shortened):

```text
INFO ... Apache Camel 4.25.0 (hello) is starting
INFO ... Routes startup (total:1)
INFO ...     Started hello (timer://yaml)
INFO ... Apache Camel 4.25.0 (hello) started in 70ms (build:0ms init:0ms start:70ms boot:519ms)
INFO ... hello.yaml:12 : Hello Camel from hello
INFO ... hello.yaml:12 : Hello Camel from hello
```

Press `Ctrl+C` to stop.

`camel init --list` lists the templates `camel init` has: the routes of each DSL, Kamelets (source, sink and action), and a REST DSL file.

### Java

```bash
camel init Hello.java
camel run Hello.java
```

Same workflow, same result, in another DSL. XML works the same way (`camel init hello.xml`).

## Dev mode: edit and reload instantly

Run any route in dev mode to get live reload:

```bash
camel run hello.yaml --dev
```

Now edit the file in your editor and save. Camel detects the change and reloads the route, without a restart. This works for all DSLs (YAML, Java, XML). `camel dev` is a shortcut for `camel run --dev`.

> **Tip**
> Keep dev mode running while you work on your routes: it is the fastest way to prototype. For the options of dev mode, see [Running Camel](camel-jbang-running.md#_dev_mode_with_live_reload).

> **Tip**
> For a view of your running routes, the messages and the health in the terminal, type `camel tui`. The TUI comes with the Camel CLI. See [Camel TUI](camel-jbang-tui.md).

## Try a built-in example

No route yet? The Camel CLI comes with ready-to-run examples:

```bash
camel run --example
```

This lists the groups of examples, a ladder to read in order or jump into, with what each group is about and the names of its examples (shortened):

```text
Examples: 46 in 11 groups, a ladder to read in order or jump into

 1  Quick start (4)                 camel run --example=quick-start
    The first ten minutes: generic examples with no story and no service, each running in seconds.
    timer-log, routes, splitter, rest-api

 2  Run (3)                         camel run --example=run
    Running Camel: timers and cron schedules, a bean in a route, properties and profiles.
    order-generator, nightly-report, properties-and-profiles
...
11  Showcase (3)                    camel run --example=showcase
    Tooling demos outside the ladder: the TUI, a memory leak, message sizes, log analysis.
    tui-hello-world, memory-leak, message-size
```

The groups go from quick start, run, transform and map, route, fail well, and connecting to services, to contracts and security, AI and cloud. Name a group to see its examples in full: what you will see when each runs, what it needs and what it teaches, with icons for bundled (works offline), Docker, Citrus tests and a local model:

```bash
camel run --example=route
```

An example can be named by its short name or by its group, `route/aggregator`.

Run one directly:

```bash
camel run --example=timer-log
camel run --example=rest-api --dev
```

> **Tip**
> Combine with `--dev` for live reload while exploring the example.

An example runs in a folder of its own, with its files, wherever you start `camel run`. A route that reads `orders` or writes to `out/` uses the folder of the example, which `camel run` prints when it starts.

An example with a Citrus test has it in that folder too, as `test/<name>.citrus.it.yaml`. Run it there with `camel test run test/<name>.citrus.it.yaml` (see [Testing](camel-jbang-test.md)). The test starts the example itself, so stop the example first.

## Running multiple files

You can run several files together, even mixing DSLs:

```bash
camel run one.yaml Hello.java
```

Or use wildcards to run everything in a directory:

```bash
camel run *.yaml
camel run *
```

> **Tip**
> The CLI picks up the `application.properties` file of the current directory by itself.

## Browse the catalog

`camel catalog` lists what Camel offers. Each kind has a command of its own:

 
| Command | Lists |
| --- | --- |
| `camel catalog component` | Components, the connectors to other systems (Kafka, HTTP, files, databases, and many more). |
| `camel catalog dataformat` | Data formats, to marshal and unmarshal messages (JSON, CSV, Avro, …​). |
| `camel catalog language` | Expression languages, such as Simple, JsonPath, XPath and Groovy. |
| `camel catalog kamelet` | Kamelets, ready-made sources, sinks and actions. |
| `camel catalog transformer` | Data type transformers, which convert a message from one data type to another. |
| `camel catalog other` | Other modules that are not components, such as `cli-connector` or `chaos`. |
| `camel catalog dev-console` | Developer consoles, which show the state of a running integration. |
| `camel catalog recipe` | Since Camel 4.25: curated integration-pattern recipes, with recommended options, pitfalls and a YAML example. |

Filter by name or description with `--filter`, and get JSON with `--json`:

```text
$ camel catalog component --filter=kafka
 NAME         LEVEL    SINCE  DESCRIPTION
 aws2-msk     Stable     3.1  Create, describe, delete and list clusters in Amazon Managed Streaming for Apache Kafka (MSK).
 hwcloud-dms  Stable    3.12  Create, update, query, list and delete Kafka and RabbitMQ instances of Huawei Cloud Distr…
 kafka        Stable    2.13  Send and receive messages to/from an Apache Kafka broker.
 kafka-share  Preview   4.23  Consume messages from Apache Kafka topics as a queue, using a share group.
```

Other useful options are `--sort` (`name`, `support-level` or `description`), `--display-gav` for the Maven coordinates, and `--since-after`/`--since-before` to find what came with a Camel version, such as `camel catalog component --since-after=4.24`.

### Documentation in the terminal

`camel doc` shows the reference documentation of a component, data format, language, EIP or Kamelet: its description and all its options:

```bash
camel doc kafka
camel doc jackson
camel doc aws-kinesis-sink
camel doc split
```

> **Note**
> This shows catalog-level documentation with option tables, not the full website documentation.

If a component and data format share the same name, prefix with `dataformat:` (e.g., `camel doc dataformat:thrift`). The same goes for an EIP with the name of a component, such as `camel doc eip:log` for the Log EIP.

Open the online documentation in a browser with `--open-url`, or get just the URL with `--url`:

```bash
camel doc kafka --open-url
```

Filter the options by name, description, or group (producer, security, advanced, and so on):

```bash
camel doc kafka --filter=security
camel doc kafka --filter=timeout
```

The filter also finds the functions and operators of the Simple language, with their arguments and examples:

```bash
camel doc simple --filter=replace
```

Print YAML samples to start a route from with `--example`. They are the YAML examples of the documentation of an EIP, a component, a data format or a language, only those that validate, the same samples the MCP tool `camel_catalog_sample` gives (`--json` prints them as that tool does):

```bash
camel doc split --example
camel doc kafka --example
camel doc csv --example
camel doc jsonpath --example --json
```

For a component whose documentation has no YAML example, `--example` prints a small route generated from the endpoint syntax. When there is no sample, for example for a Kamelet, the command says so and exits with a non-zero exit code.

## Contract-first REST with OpenAPI

The Camel CLI supports contract-first REST: each operation of an OpenAPI specification calls the Camel route `direct:<operationId>`. Try the built-in examples, one serving an OpenAPI contract and one calling it:

```bash
camel run --example=openapi-server
camel run --example=openapi-client
```

To serve your own specification, see [Contract-first REST](camel-jbang-running.md#_contract_first_rest_from_an_openapi_specification).

## Enable shell completion

Tab completion of the commands and options makes the CLI easier to discover. `camel completion` prints a completion script for bash, which zsh can load as well.

For bash, add it to `~/.bashrc`:

```bash
echo 'source <(camel completion)' >> ~/.bashrc
```

For zsh (the default shell on macOS), turn on the bash completion of zsh first, in `~/.zshrc`:

```bash
autoload -U +X compinit && compinit
autoload -U +X bashcompinit && bashcompinit
source <(camel completion)
```

Open a new terminal to use it.

## Interactive shell

Launch an interactive shell with command history, autocompletion, and alias support:

```bash
camel shell
```

All CLI commands are available inside the shell without the `camel` prefix. The shell stores history in `~/.camel-jbang-history` and aliases in `~/.camel-jbang-aliases`.

## Check your environment

Run the doctor to verify that your environment is set up correctly:

```bash
camel doctor
```

```text
Camel CLI Doctor
==================

  Camel:       4.25.0
  Java:        25.0.5.1 (Azul Systems, Inc.) (OK)
  Maven:       Artifact resolution (OK)
  Container:   Docker running (OK, optional)
  Ollama:      Running at localhost:11434 — models: granite4:3b, llama3.2:latest
  Ports:       8080, 8443, 9090 free (OK)
  Disk Space:  121 GB free in temp dir (OK)
...
```

It checks the Camel and Java versions, the connection to the Maven repositories, a container runtime (Docker or Podman), a local model server (Ollama), the common ports 8080, 8443 and 9090, and the disk space. It also lists the Camel CLI installations it finds, so an older install (for example with SDKMAN or JBang) that is still on your `PATH` shows up.

The Maven check resolves `camel-api` for the bundled Camel version using the default Maven settings and repositories. It also honors the `camel.jbang.repos`, `camel.jbang.maven-settings`, `camel.jbang.maven-settings-security`, `camel.jbang.maven-central-enabled`, `camel.jbang.maven-apache-snapshot-enabled`, `camel.jbang.download`, and `camel.jbang.fresh` JVM system properties. Additional repositories configured through `camel.extra.repos` are also used.

The command returns a non-zero exit code when a required check fails, including Maven artifact resolution, and when more than one Camel CLI installation is found. Missing optional tools, occupied ports, and low temporary disk space do not fail the command.

## Explore commands

Every command supports `--help`:

```bash
camel run --help
camel init --help
```

In a terminal, the help has colors: the command names are bold, the option names yellow, and the values cyan. There are no colors when the output goes to a pipe or a file, or when `NO_COLOR` is set. To change the colors, set `AESH_HELP_COLORS` to `key=value` entries separated by a colon. The keys are `commands`, `options`, `parameters` (the positional arguments), `optionParams` (the values of the options) and `required`. The value is a comma-separated list of styles, such as `bold`, `underline`, a color name (`blue`, `bright-cyan`) or `#rrggbb`:

```bash
export AESH_HELP_COLORS="options=bright-blue:required=bold,red"
```

For the full list of commands, see the [Command Reference](jbang-commands/camel-jbang-commands.md).

## What’s next

 
| Next step | When to use it |
| --- | --- |
| [Camel TUI](camel-jbang-tui.md) | Watch, run and edit your integrations in the terminal, with the route diagram, message history and an AI panel. |
| [Running Camel](camel-jbang-running.md) | Dev mode options, profiles, properties, GitHub-hosted routes, Spring Boot and Quarkus runtimes. |
| [Dev Services](camel-jbang-dev-services.md) | Spin up databases, message brokers, and other infrastructure for your routes. |
| [Development Tools](camel-jbang-devtools.md) | Send and receive test messages, configure JDBC, set up dependency injection. |
| [Debugging](camel-jbang-debugging.md) | Step through routes with the built-in debugger or connect your IDE. |
| [Camel Testing Plugin](camel-jbang-test.md) | Write and run Citrus tests for your integrations. |
| [Export to Maven](camel-jbang-projects.md) | Export to Spring Boot, Quarkus, or Camel Main for production. Manage dependencies and versions. |