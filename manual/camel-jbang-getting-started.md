# Camel CLI - Getting Started

Three commands. That is all it takes to go from zero to a running integration.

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

See [Installing the Camel CLI Launcher](camel-jbang-launcher-install.md) for release line selectors, pinning, upgrading with `camel self-update` and switching versions.

If you use [JBang](https://www.jbang.dev/), you can install the Camel CLI with it instead:

```bash
jbang app install camel@apache/camel
```

Verify that it works:

```bash
camel version
```

That is it. No Maven project, no POM file, no IDE required.

> **Note**
> The CLI requires internet access to download dependencies on first use. Configure a proxy and mirrors in your Maven `settings.xml`, see [Maven configuration](camel-jbang-running.html#_maven_configuration).

> **Tip**
> For version-pinned installs, offline-safe setups, or container images, see [Installation Options](camel-jbang-installation.md).

## Create your first route

Use `camel init` to scaffold a new route. The file extension determines the DSL.

### YAML

```bash
camel init hello.yaml
camel run hello.yaml
```

You should see Camel start up and begin logging:

```none
... Started hello (timer://yaml)
... Hello Camel from route1
... Hello Camel from route1
```

Press `Ctrl+C` to stop.

### Java

```bash
camel init Hello.java
camel run Hello.java
```

Same workflow, same result — just a different DSL. XML works the same way (`camel init hello.xml`).

## Dev mode — edit and reload instantly

Run any route in dev mode to get live reload:

```bash
camel run hello.yaml --dev
```

Now edit the file in your editor and save. Camel detects the change and reloads the route automatically — no restart needed. This works for all DSLs (YAML, Java, XML).

> **Tip**
> Dev mode is the fastest way to prototype integrations. Keep it running while you iterate on your routes.

> **Tip**
> Want a visual overview of your running routes, message flow, and health status — right in the terminal? Just type `camel tui` — the plugin auto-installs on first use, no setup needed. See [Camel TUI](camel-jbang-tui.md) for details.

## Try a built-in example

Don’t have a route yet? The CLI ships with a catalog of ready-to-run examples:

```bash
camel run --example
```

This lists the groups of the ladder with what each is about and the names of its examples: quick start first, then run, transform and map, route, fail well, connect without a service, connect to one service, contracts and security, AI and cloud, with showcase last. Name a group to see its examples in full, what you will see when each runs, what it needs and what it teaches, with icons for bundled (works offline), Docker, Citrus tests and a local model:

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

### Running multiple files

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
> The CLI automatically picks up `application.properties` files in the same directory.

## Browse the component catalog

Discover what Camel offers — components, data formats, languages, and Kamelets:

```bash
camel catalog component
camel catalog kamelet
```

> **Tip**
> Run `camel catalog --help` to see all sub-commands.

### Component documentation

Show quick reference documentation (description + all configuration options):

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

Filter options by name, description, or group (producer, security, advanced, etc.):

```bash
camel doc kafka --filter=security
camel doc kafka --filter=timeout
```

Print YAML samples to start a route from with `--example`. They are the YAML examples of the documentation of an EIP, a component, a data format or a language, only those that validate, the same samples the MCP tool `camel_catalog_sample` gives (`--json` prints them as that tool does):

```bash
camel doc split --example
camel doc kafka --example
camel doc csv --example
camel doc jsonpath --example --json
```

For a component whose documentation has no YAML example, `--example` prints a small route generated from the endpoint syntax. When there is no sample, for example for a Kamelet, the command says so and exits with a non-zero exit code.

### Open API

Camel CLI supports contract-first REST development — each OpenAPI operation is bridged to a Camel route via `direct:<operationId>`.

See the [open-api example](https://github.com/apache/camel-kamelets-examples/tree/main/jbang/open-api) for details.

## Enable shell completion

Tab completion makes discovering commands much easier:

```bash
source <(camel completion)
```

To make it permanent:

```bash
echo 'source <(camel completion)' >> ~/.bashrc
```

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

This checks Camel and Java versions, JBang availability, Maven repository connectivity, container runtime (Docker/Podman), and disk space.

The Maven check resolves `camel-api` for the bundled Camel version using the default Maven settings and repositories. It also honours the `camel.jbang.repos`, `camel.jbang.maven-settings`, `camel.jbang.maven-settings-security`, `camel.jbang.maven-central-enabled`, `camel.jbang.maven-apache-snapshot-enabled`, `camel.jbang.download`, and `camel.jbang.fresh` JVM system properties. Additional repositories configured through `camel.extra.repos` are also used.

The command returns a non-zero exit code when a required check fails, including Maven artifact resolution. Missing optional tools, occupied ports, and low temporary disk space do not fail the command.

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
| [Running Camel](camel-jbang-running.md) | Dev mode options, profiles, properties, GitHub-hosted routes, Spring Boot and Quarkus runtimes. |
| [Dev Services](camel-jbang-dev-services.md) | Spin up databases, message brokers, and other infrastructure for your routes. |
| [Development Tools](camel-jbang-devtools.md) | Send and receive test messages, configure JDBC, set up dependency injection. |
| [Debugging](camel-jbang-debugging.md) | Step through routes with the built-in debugger or connect your IDE. |
| [Export to Maven](camel-jbang-projects.md) | Export to Spring Boot, Quarkus, or Camel Main for production. Manage dependencies and versions. |