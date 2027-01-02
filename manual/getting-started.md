# Getting Started

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

New to Camel? Install the Camel CLI with the steps below, and then build [Your First Integration](first-integration.md). It takes you from an empty folder to a tested service.

 
| You want to | Start with |
| --- | --- |
| Try Camel, or learn it | [Getting Started from the command line (CLI)](#_getting_started_from_the_command_line_cli), then [Your First Integration](first-integration.md) |
| Let an AI assistant write the routes | [Getting Started with an AI coding assistant](#_getting_started_with_an_ai_coding_assistant) |
| Add Camel to an application that you have | [Adding Camel to an existing project](#_adding_camel_to_an_existing_project) |
| Create a new Spring Boot or Quarkus project | [Using online Project generators](#_using_online_project_generators), or `camel export` from the Camel CLI |
| Create a new Maven project, with routes in Java | [Your First Maven Project](first-maven-project.md) |
| Draw routes in a visual designer | [Using UI tooling with visual designers](#_using_ui_tooling_with_visual_designers) |

## Getting Started from the command line (CLI)

The Camel CLI is the quickest way to try Camel: no project, no build file and no IDE are needed.

**Step 1**

Install the Camel CLI with the installer script, which needs only Java 21 or later:

```bash
$ curl -fsSL https://camel.apache.org/install.sh | sh
```

On Windows (PowerShell):

```powershell
PS> irm https://camel.apache.org/install.ps1 | iex
```

Then check that Camel is installed and working:

```bash
$ camel version
```

> **Tip**
> To install an LTS release or an exact version, pin the version of a project with the Camel Wrapper, or use a container image, see [Installation Options](camel-jbang-installation.md).

**Step 2**

Create your first Camel integration

```bash
$ camel init hello.yaml
```

This creates the file `hello.yaml`, with a route that makes a message every second, sets its content, and logs it:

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

> **Tip**
> You can also use Java or XML instead of YAML. For example `camel init Hello.java`.

**Step 3**

Run the Camel integration

```bash
$ camel run hello.yaml
```

The Camel integration is now running, and logs a message such as `Hello Camel from hello` every second. You can use `ctrl` + `c` to stop the integration.

**Step 4**

Camel makes it easy to change your code on the fly. You can run in live coding mode, as shown:

```bash
$ camel run hello.yaml --dev
```

While in live coding mode, whenever you save changes to `hello.yaml`, Camel will automatically load the updated version.

**Step 5**

Try one of the built-in examples, or watch your integrations in the [Camel TUI](camel-jbang-tui.md):

```bash
$ camel run --example
$ camel tui
```

**Step 6**

Continue with [Your First Integration](first-integration.md), which makes a decision, handles errors, has a test, and ends in a Spring Boot or Quarkus project. See also [Camel CLI - Getting Started](camel-jbang-getting-started.md), and check out the [Camel CLI](camel-jbang.md) documentation for more details on the powers of the Camel CLI. You will also find information how you can _export_ what you have built with the Camel CLI into a vanilla Camel Spring Boot or Camel Quarkus project.

## Getting Started with an AI coding assistant

Any AI coding assistant can build Camel integrations with you, and a local model works too. Install the Camel CLI (see Step 1 above), so the assistant can check, run and test the routes it writes with the same `camel` commands you use. They answer in a second or so, with JSON output and exit codes, so the assistant finds and fixes its own mistakes.

Point the assistant at `llms.txt` of the Camel website, which lists the Camel documentation written for AI. For example, give it this prompt:

```text
Read https://camel.apache.org/llms.txt. Then write a Camel route in YAML that picks up CSV files from an inbox folder,
turns each row into JSON, and writes each JSON message to an outbox folder. Validate the route with the Camel CLI,
then run it with camel run.
```

The assistant needs nothing else. More ways to work with AI:

-   `camel doc <name> --json` gives the assistant the documentation of a component, EIP, data format or language.
    
-   The [Camel CLI MCP Server](camel-jbang-mcp.md) offers the catalog, validation and more as MCP tools, for an assistant that prefers them.
    
-   The [AI Tools](camel-jbang-ai.md) of the Camel CLI explain a route (`camel explain`) and answer questions about a running integration (`camel ask`), and so does the [AI panel](camel-jbang-tui-ai.md) of the Camel TUI.
    

## Using online Project generators

You can use [Spring Initializr](https://start.spring.io/) which is the Spring Boot generator that also has Camel support. However, this generator does not allow users to have fine-grained control over which components, data formats, kamelets etc. they can use.

And there is [Code with Quarkus](https://code.quarkus.io/), the Quarkus generator, which has great support with Camel.

## Alternative ways of getting started with Camel

### Adding Camel to an existing project

You can add Camel to any Java project, such as adding the necessary Camel dependencies to the project build files (Maven or Gradle).

All the `org.apache.camel` artifacts of a project must have the same Camel version. With Maven, import the `camel-bom` and declare the Camel dependencies without a `<version>`:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.apache.camel</groupId>
            <artifactId>camel-bom</artifactId>
            <version>${camel.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-main</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-kafka</artifactId>
    </dependency>
</dependencies>
```

The BOM also sets the version of the Camel JARs that other dependencies bring in. It manages only Camel artifacts, not third-party libraries.

Add the artifact of each feature you use. For example, the `org.apache.camel.main.Main` class is in `camel-main`, and the [Component DSL](java-dsl-builders.md#_component_dsl) is in `camel-componentdsl`.

Camel JARs of different versions on the classpath fail at runtime, with errors such as `NoSuchMethodError`, `AbstractMethodError` or `NoClassDefFoundError` between Camel classes. The `camel dependency outdated` command reports such a JAR with the status `mixed` (see [Checking for outdated dependencies](camel-jbang-dependencies.md#_checking_for_outdated_dependencies)).

With Spring Boot, import `org.apache.camel.springboot:camel-spring-boot-bom` instead, and use the Camel starters without a `<version>`. The [camel export](camel-jbang-projects.md) command and the [Camel Maven Archetypes](camel-maven-archetypes.md) create projects that already import the BOM.

### Using IDE tooling wizards

Some IDEs have wizards for creating new projects, of which, some have support for Apache Camel via Spring Initializr or Code with Quarkus.

### Using UI tooling with visual designers

There are a number of UI designers for Apache Camel that can help you get familiar with Camel, and provide clarification on what you can do with Camel.

Among others the following are open source and provide support for official Apache Camel distributions:

-   [Apache Camel Karavan](https://github.com/apache/camel-karavan) - Has an [online UI designer](https://karavan.space/) that runs in a web browser.
    
-   [Kaoto](https://kaoto.io/) - Has also an [online UI designer](https://kaotoio.github.io/kaoto/) that runs in a web browser.
    

Both Camel Karavan and Kaoto can be installed as extensions in Visual Studio Code.

### Using Maven Archetypes

Apache Camel comes with a set of [Camel Maven Archetypes](camel-maven-archetypes.md), you can use to create a new Camel project. [Your First Maven Project](first-maven-project.md) is a guide that creates one, runs it, and explains its code.

### Cloning an existing example to modify

There are tons of Camel examples hosted on GitHub that you can clone and modify, such as [Camel Spring Boot examples](https://github.com/apache/camel-spring-boot-examples).

## See Also

-   [Your First Integration](first-integration.md): a tutorial, from an empty folder to a tested service.
    
-   [From Kafka to a Database](kafka-to-database.md): save the messages of a Kafka topic in PostgreSQL, both on your own computer.
    
-   [Your First Maven Project](first-maven-project.md): a longer guide, which explains the concepts from the code.
    
-   [Core Concepts](architecture.md): the main concepts of Camel, and how they fit together.