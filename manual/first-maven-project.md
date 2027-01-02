# Your First Maven Project

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

This guide creates a Maven project with a Camel route in Java, runs it, and then explains the main concepts of Camel from its code.

New to Camel and just want to see it run? [Getting Started](getting-started.md) does that in a few commands with the Camel CLI, without a Maven project.

You need a [JDK](https://adoptium.net/temurin/) version 21 or newer and [Apache Maven](https://maven.apache.org/) 3.9.12 or newer. Use an LTS version of Java (21 or 25): these are the versions that Camel is tested with.

## Generate the project

Use one of the various [Maven archetypes](https://maven.apache.org/guides/introduction/introduction-to-archetypes.html) of Camel to create the project. An archetype is a template for a project.

Run this command to create your first Camel project:

```bash
mvn archetype:generate -B -DarchetypeGroupId=org.apache.camel.archetypes \
    -DarchetypeArtifactId=camel-archetype-java -DarchetypeVersion=4.24.0 \
    -Dpackage=org.apache.camel.learn -DgroupId=org.apache.camel.learn \
    -DartifactId=first-camel-integration -Dversion=1.0.0-SNAPSHOT
```

If you have never used archetypes before, the command looks lengthy. These are the relevant arguments:

-   `-DarchetypeArtifactId`: this is the ID of the archetype to use (i.e., which of the templates of Camel to use - `camel-archetype-java` in this case)
    
-   `-DarchetypeVersion`: this is the version of the archetype to use. It is also the same version of Camel to use for the example. We are using `4.24.0` in this example. Check the [Camel download page](/download/) for the latest released version.
    
-   `-Dpackage`: the package name for the project you are creating. We use `org.apache.camel.learn` in all this guide.
    
-   `-DgroupId`: the group ID for the project you are creating. We use `org.apache.camel.learn` in all this guide.
    
-   `-DartifactId`: the artifact name for the project you are creating.
    
-   `-Dversion`: the version for your project.
    

> **Tip**
> The Camel CLI is another way to start: [Getting started](getting-started.md) writes a route and runs it with `camel run`, and `camel export` turns it into a Maven project (see [Export to Maven](camel-jbang-projects.md)).

## Build and run it

Go to the folder of the project, and build it:

```bash
cd first-camel-integration
mvn clean package
```

Then run it:

```bash
mvn camel:run
```

The log shows that Camel starts, and that the route handles two files:

```bash
...
[che.camel.learn.MainApp.main()] MainSupport                    INFO  Apache Camel (Main) 4.24.0 is starting
[che.camel.learn.MainApp.main()] XPathBuilder                   INFO  Created default XPathFactory com.sun.org.apache.xpath.internal.jaxp.XPathFactoryImpl@2188c6f5
[che.camel.learn.MainApp.main()] FileEndpoint                   INFO  Endpoint is configured with noop=true so forcing endpoint to be idempotent as well
[che.camel.learn.MainApp.main()] FileEndpoint                   INFO  Using default memory based idempotent repository with cache max size: 1000
[che.camel.learn.MainApp.main()] AbstractCamelContext           INFO  Apache Camel 4.24.0 (camel-1) is starting
[che.camel.learn.MainApp.main()] AbstractCamelContext           INFO  Routes startup (total:1)
[che.camel.learn.MainApp.main()] AbstractCamelContext           INFO      Started route1 (file://src/data)
[che.camel.learn.MainApp.main()] AbstractCamelContext           INFO  Apache Camel 4.24.0 (camel-1) started in 4ms (build:0ms init:0ms start:4ms boot:125ms)
[1) thread #2 - file://src/data] route1                         INFO  Other message
[1) thread #2 - file://src/data] route1                         INFO  UK message
```

The route copied each file to a directory that depends on its content.

> **Note**
> The integration keeps running and watches the `src/data` directory for new files. To stop it, press `ctrl` + `c` in the terminal.

Look at the `target/messages` directory of the project:

```bash
find target/messages
```

It has these files:

```
target/messages
target/messages/others
target/messages/others/message2.xml
target/messages/uk
target/messages/uk/message1.xml
```

> **Note**
> The `find` command is available on Linux, macOS and \*BSDs. On Windows, use Windows Explorer or the equivalent shell command (such as `dir /s /b`).

## What the project does

The project has two Java files in `src/main/java/org/apache/camel/learn`:

-   `MyRouteBuilder.java` has the route.
    
-   `MainApp.java` starts Camel with that route.
    

The route looks at the content of the XML files in the `src/data` directory. When the element `city` is London, it copies the file to `target/messages/uk`, otherwise to `target/messages/others`:

```java
public class MyRouteBuilder extends RouteBuilder {
    public void configure() {
        from("file:src/data?noop=true")
            .choice()
                .when(xpath("/person/city = 'London'"))
                    .log("UK message")
                    .to("file:target/messages/uk")
                .otherwise()
                    .log("Other message")
                    .to("file:target/messages/others");
    }
}
```

## The concepts, from the code

### Route

A [route](routes.md) moves a message, step by step, from one source to zero or more destinations. It starts with `from`, and each call after it is a step. You write routes in a class that extends [RouteBuilder](java-dsl.md), in its `configure` method.

This route is written in the [Java DSL](java-dsl.md). The same route can be written in YAML or XML, see [DSL](dsl.md).

### Endpoint and component

`file:src/data?noop=true` and `file:target/messages/uk` are [endpoints](endpoint.md): the places a route reads messages from and sends messages to. An endpoint is written as a [URI](endpoint.md) with three parts:

```text
component:resource[?options]
```

  
| Part | In `file:src/data?noop=true` | What it is |
| --- | --- | --- |
| Component | `file` | What Camel connects to. There are more than [300 components](../components/4.22.x/index.md), such as Kafka, JMS, HTTP, databases and cloud services. |
| Resource | `src/data` | Depends on the component: a directory for [File](../components/4.22.x/file-component.md), a topic for [Kafka](../components/4.22.x/kafka-component.md). |
| Options | `noop=true` | The settings of this endpoint. Here: leave the source files where they are. |

### Enterprise Integration Patterns

`choice` is an Enterprise Integration Pattern (EIP), the [Content-Based Router](../components/4.22.x/eips/choice-eip.md): it picks the next step from the content of the message. The patterns come from the book _Enterprise Integration Patterns_ by Gregor Hohpe and Bobby Woolf, and Camel implements most of them, see [Enterprise Integration Patterns](../components/4.22.x/eips/enterprise-integration-patterns.md).

`xpath("/person/city = 'London'")` is a [predicate](predicate.md): an expression in one of the [languages](languages.md) of Camel, that is true or false for a message.

### CamelContext

`MainApp.java` starts Camel:

```java
public class MainApp {
    public static void main(String... args) throws Exception {
        Main main = new Main();
        main.configure().addRoutesBuilder(new MyRouteBuilder());
        main.run(args);
    }
}
```

[Camel Main](camel-main.md) creates the [CamelContext](camelcontext.md), adds the route to it, and runs until you stop it with `ctrl` + `c`. The `CamelContext` is the Camel runtime, which holds the routes, endpoints and components. An application normally has one. On Spring Boot and Quarkus, the runtime creates it for you.

### Exchange and message

What travels through a route is an [Exchange](exchange.md). It holds the current message, which has a _body_ (here, the file) and _headers_ (such as the file name).

### Processor

When no EIP or component does what you need, write the step in Java as a [Processor](processor.md):

```java
from("file:src/data?noop=true")
    .process(exchange -> {
        String body = exchange.getMessage().getBody(String.class);
        exchange.getMessage().setBody(body.replace("city", "town"));
    })
    .to("file:target/messages/changed");
```

`getBody(String.class)` reads the file as text: a [type converter](type-converter.md) of Camel turns the body into the type you ask for.

## Next steps

-   [Core Concepts](architecture.md): how these parts fit together.
    
-   [Routes and DSLs](dsl.md): write routes in Java, YAML or XML.
    
-   [Testing](testing.md): test your routes.
    
-   [Runtimes and Deployment](runtimes-and-deployment.md): Camel Main, Spring Boot, Quarkus and Kubernetes.
    
-   [Books](/community/books/) about Camel, such as _Camel in Action_.
    
-   The API documentation of [camel-api](https://www.javadoc.io/doc/org.apache.camel/camel-api/latest/index.html) and [camel-support](https://www.javadoc.io/doc/org.apache.camel/camel-support/latest/index.html).