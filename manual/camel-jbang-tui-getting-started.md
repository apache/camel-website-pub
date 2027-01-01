# Camel TUI Getting Started

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

There are several ways to get going with the TUI: point it at integrations that already run, run one of the built-in examples, open a project directory, or connect an existing Spring Boot or Quarkus application.

See [Camel TUI](camel-jbang-tui.md) for the tabs, the keyboard shortcuts and the other pages.

## Option 1: Your Own Route

Start a Camel integration in one terminal:

```bash
camel run my-route.yaml
```

Open the TUI in another terminal:

```bash
camel tui
```

The TUI finds every running Camel integration on your machine; there is nothing to configure.

## Option 2: Built-in Examples

No route yet? The TUI ships with a catalog of examples that run as they are. Open the TUI and press `F2`, then select _Run an example…​_:

```bash
camel tui
```

1.  Press `F2` to open the actions menu
    
2.  Select _Run an example…​_
    
3.  Browse the example catalog — type to filter by name
    
4.  Press `Enter` to launch the selected example
    

![The Quick start group of the example browser, with the legend of the icons](_images/jbang/camel-tui-example-browser.png)

### Run Options

Before launching, a run options form lets you choose how the example runs. `Up`/`Down` move between the rows, `Space` or `Left`/`Right` changes a choice, and `Enter` launches:

 
| Row | What it sets |
| --- | --- |
| Launch | Only when the example has Citrus tests: run the integration, one of its tests, or all of them (see below). |
| Name | The name of the integration (`--name`). |
| Runtime | Camel Main (the default), Spring Boot, Quarkus or JBang. Locked to the runtime of a Maven project. |
| Profile | `dev` or `prod` (`--profile`). |
| Port | The HTTP port (`--port`). |
| Init heap (-Xms), Max heap (-Xmx) | The heap of the JVM, such as `128m` or `1g`. |
| Max seconds / Max messages / Max idle secs | Stops the integration after that many seconds, messages or idle seconds; `Space` picks which. |
| Web console | The developer console of the runtime over HTTP (`--console`). |
| Dev mode (live reload) | Reloads the routes when you save them (`--dev`); not for a Maven project. |
| Observe (health + metrics) | Health checks and metrics (`--observe`). |
| Backlog trace | Traces the messages for the [Inspect](camel-jbang-tui-observe.md#_live_tracing) tab (`--backlog-trace`). |
| Stub (no Docker needed) | Replaces the remote endpoints with stubs (`--stub=remote`). Only JBang has stubs, so it picks that runtime; not for a Maven project. When the folder has recordings (`recordings/`), `Left`/`Right` picks the one whose [answers the stubs give](camel-jbang-replay.md#_developing_with_recorded_answers) (`--stub-answers`). |
| OTel Java Agent | Instruments the integration with the OpenTelemetry Java agent, exporting to the TUI or to Jaeger (`Left`/`Right`). |
| Java Flight Recorder (JFR) | Records with JFR for the [JFR](camel-jbang-tui-more-tabs.md#_jfr_runtime_profiling) tab (`--jfr`). |
| Chaos testing | Turns on camel-chaos to inject faults (`--chaos`); not with profile `prod`. |

When the example has properties, they are listed below the form, to change before it runs, and `+` adds one.

Camel Main, Spring Boot and Quarkus run the example in a separate JVM that only contains the dependencies of the example (like a production deployment). JBang runs it the way `camel run` does by default, which starts faster but has the Camel CLI on the classpath as well. This way you can try an example on each runtime without changing its code. When the port the app will listen on (the one you set, else 8080) is taken already, the form says by whom, so a second app with an HTTP server does not fail to start.

When the example or folder has chaos scenarios (`test/chaos/*.chaos`), ←→ on the chaos testing row picks one, which is run with `--chaos=test/chaos/<name>.chaos`, so its rules are added at startup. Without one (`none, add rules yourself`, the default), chaos is on with no rules, and you add them while it runs.

![The run options form of the chaos example, with chaos testing on and its payment-outage scenario picked](_images/jbang/camel-tui-run-chaos-scenario.png)

When the example or folder has [Citrus tests](camel-jbang-test.md) (`test/*.citrus.it.yaml`, marked 🍋 in the example browser), the form starts with a _Launch_ row: ←→ on it picks between running the integration, running one of the tests, or all of them. A test starts the integration itself (its `camel: cli: run:` action) and then checks it, as `camel test run <file>` does, so the other options of the form do not apply and are greyed out. The integration the test starts is selected as soon as it appears, so you can watch it on the other tabs while the test runs, and the outcome of each test is on the [Tests](camel-jbang-tui-testing.md#_tests) tab (under More > Project).

### Running the Example

The example starts running in the background. The TUI selects it as soon as it appears. From there you can explore tabs, watch messages flow, inspect the route diagram, and experiment.

If an example needs infrastructure (like Kafka or a database), the TUI starts the services it is missing in containers (Docker or Podman) before it launches the example, unless _Stub_ is on. A notification in the footer shows the progress.

The same form opens when you run a project you opened with _Open Project…​_ (F2 menu) or `camel tui <directory>` (see below). When a `pom.xml` is present, the runtime is detected and locked to match your project.

> **Tip**
> Press `F1` or `?` on any screen for context-sensitive help. Keyboard shortcuts are always shown in the footer bar.

The actions menu also has _Run Dev/Infra Service…​_, which starts an infrastructure service such as Kafka or a database in a container, as `camel infra run` does, and _Browse Recipes…​_, which shows the integration-pattern recipes of the catalog (see [Pattern Recipe Browser](camel-jbang-tui.md#_pattern_recipe_browser)).

## Option 3: Open a Project Directory

You can point the TUI directly at a project directory:

```bash
camel tui .
camel tui /path/to/my-project
```

The TUI opens the directory in the Source tab so you can browse the project files immediately. When a `pom.xml` is present, the runtime is detected (Spring Boot, Quarkus, or Camel Main). Press `F10` and pick _Run_ to run the project: the run options form opens first. Maven projects are run with `camel run pom.xml`, which launches them with the matching goal (`spring-boot:run`, `quarkus:dev`, or `camel:run`), and plain directories are run with `camel run`. Either way the application logs to `~/.camel` so the Log tab shows its logs.

Until it runs, the project is listed as _Stopped_: the Overview says what it is (runtime, Maven or route files, its folder) and the Source pane lists the routes it found and where they are, so `g` opens one. While it runs, the app takes its place under the name it gives itself, with the project’s name next to it; when the run ends, the project is back as Stopped and still selected.

This way you can explore and run a Camel project without starting it separately first. `F2` > _Open Project…​_ opens another folder from inside the TUI.

![A Quarkus project in the Source tab: its Java route and the bean of the line](_images/jbang/camel-tui-main-quarkus-source.png)

## Connecting Existing Spring Boot and Quarkus Applications

The TUI finds the integrations started with `camel run`. To monitor and control Spring Boot or Quarkus applications you start yourself, add the `camel-cli-connector` dependency to your project. This small runtime adapter lets the TUI (and the Camel CLI) communicate with your application, so the TUI works the same way whatever the runtime.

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

Once added, start your application as usual and the TUI finds it. There is nothing else to configure: the connector is picked up from the classpath and registers the application with the local Camel CLI.

> **Tip**
> When you open a Spring Boot, Quarkus or Camel Main project via `F2` > _Open Project…​_ and run it with `F10`, the CLI connector dependency is added to the build when your `pom.xml` does not have it, so the TUI can monitor the application without a change to your project.

See [Managing Integrations](camel-jbang-managing.md) for more details.