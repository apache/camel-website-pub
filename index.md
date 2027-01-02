# Apache Camel: The Open Source Integration Framework for applications and AI agents

Latest 4.24.0 · LTS 4.22.3 · Apache License 2.0

Every application needs to talk to other systems: databases, message brokers, cloud services, files. Camel is an open source integration framework with 350+ ready-made connectors, and it handles the protocols, data formats and errors for you. Build it yourself or with any AI assistant, and let AI agents use it too.

For AI tools, [llms.txt](https://camel.apache.org/llms.txt) is the index of the documentation and its Markdown copies, and [/download/versions.json](https://camel.apache.org/download/versions.json) lists the current releases.

- [Get Started](https://camel.apache.org/manual/getting-started.md)
- [Why Camel?](https://camel.apache.org/why-camel/index.md)

## Get Started Your Way

### Camel CLI

Write a route in one file and run it from your terminal, with no project to set up. You only need Java 21 or later.

```sh
curl -fsSL https://camel.apache.org/install.sh | sh
camel init hello.yaml
camel run hello.yaml
```

[Start with Camel CLI](https://camel.apache.org/manual/camel-jbang.md)

### Spring Boot

Generate a Spring Boot project with Camel from Spring Initializr, then add the starters of the components you need.

```sh
curl https://start.spring.io/starter.tgz -d dependencies=camel \
  -d type=maven-project -d baseDir=camel-app | tar -xzf -
cd camel-app && ./mvnw spring-boot:run
```

[Start with Spring Boot](https://camel.apache.org/camel-spring-boot/latest/)

### Quarkus

Cloud-native Camel with fast startup and native compilation. Create a project with the Quarkus CLI, then add the extensions you need.

```sh
quarkus create app com.acme:camel-app \
  -x camel-quarkus-log,camel-quarkus-timer
cd camel-app && quarkus dev
```

[Start with Quarkus](https://camel.apache.org/camel-quarkus/latest/)

### AI assistant

Any AI assistant and any tool, even a local model. Point it at llms.txt, and it checks and runs the route with the Camel CLI, which is all it needs.

Prompt:

> Read https://camel.apache.org/llms.txt. Then write a Camel route in YAML that picks up CSV files from an inbox folder, turns each row into JSON, and writes each JSON message to an outbox folder. Validate the route with the Camel CLI, then run it with camel run.

[How AI builds with Camel](https://camel.apache.org/ai/index.md)

## Project activity

- [100+ known organizations in production, such as UPS, CERN and IndiGo](https://camel.apache.org/community/user-stories/index.md)
- Since 2007 open source
- 1 day median bug fix time
- 1,600+ contributors

## Route messages from Kafka to a database

The same route, in your choice of syntax. To run it you need a Kafka broker, a database, and a few lines of settings that say where they are.

### Java

```java
import org.apache.camel.builder.RouteBuilder;

public class KafkaToDb extends RouteBuilder {
  public void configure() {
    from("kafka:orders")
      .unmarshal().json()
      .to("sql:INSERT INTO orders (id, total) "
        + "VALUES (:#id, :#total)");
  }
}
```

Run it with `camel run KafkaToDb.java`.

### YAML

```yaml
# Route messages from Kafka into a database
- route:
    from:
      uri: kafka:orders
      steps:
        - unmarshal:
            json: {}
        - to:
            uri: >-
              sql:INSERT INTO orders (id, total)
              VALUES (:#id, :#total)
```

Run it with `camel run kafka-to-db.yaml`.

### XML

```xml
<route>
  <from uri="kafka:orders"/>
  <unmarshal><json/></unmarshal>
  <to uri="sql:INSERT INTO orders (id, total)
           VALUES (:#id, :#total)"/>
</route>
```

Run it with `camel run kafka-to-db.xml`.

[Run it yourself, step by step](https://camel.apache.org/manual/kafka-to-database.md)

## Build routes with AI. Give AI agents tools you control.

Use the coding assistant and model you already have, even a local one. And give AI agents Camel routes as their tools to reach real systems.

### Build with AI (Coding)

Your agent writes a route, and the Camel CLI checks, runs and tests it in seconds. The agent sees what went wrong and fixes it, again and again.

- [Any AI, any tool](https://camel.apache.org/blog/2026/12/camel-local-model-benchmark-round-5/index.md)
- [The Camel CLI is all it needs](https://camel.apache.org/ai/index.md#cli)
- [A fast feedback loop](https://camel.apache.org/blog/2026/12/camel-cli-424/index.md)
- [Tests in YAML](https://camel.apache.org/manual/camel-jbang-test.md)

### Connect AI agents to real systems (Runtime)

An agent that wires systems together on the spot has no retries, ordering, security or audit. Give it a Camel route as its tool.

- [One AI layer for every runtime](https://camel.apache.org/ai/index.md#runtimes)
- [Routes as AI tools over MCP](https://camel.apache.org/blog/2026/08/camel-ai-tools-mcp-422/index.md)
- [Authorize each tool call](https://camel.apache.org/blog/2026/09/securing-ai-agent-tools/index.md)
- [40+ AI components](https://camel.apache.org/components/latest/ai-summary.md)

[Camel and AI](https://camel.apache.org/ai/index.md)

## Built for real integration work

- **Connectors out of the box** (350+): Kafka, REST, JDBC, AWS, Azure, GCP, SAP, Salesforce. Connect to anything, all out of the box. [Read more](https://camel.apache.org/components/latest/index.md)
- **Write it your way** (3 DSL): Java DSL, YAML, or XML. The same routes, your choice of syntax, mixed and matched across a project. [Read more](https://camel.apache.org/manual/dsl.md)
- **Reliable by design** (QA): Reported bugs are fixed within a few days. And chaos testing breaks your routes on purpose while you develop them, before production does. [Read more](https://camel.apache.org/blog/2026/12/camel424-whatsnew/index.md)
- **Battle-tested routing** (EIP): Route, transform, filter, split, and aggregate with the Enterprise Integration Patterns catalog, in production since 2007. [Read more](https://camel.apache.org/components/latest/eips/enterprise-integration-patterns.md)
- **Standard build, standard deploy** (K8s): A standard Java app on Spring Boot, Quarkus or Camel Main. Run it on Kubernetes the way you already run Spring Boot or Quarkus: no operator to install, nothing new to learn. [Read more](https://camel.apache.org/manual/camel-jbang-kubernetes.md)
- **Secure by default** (SEC): Camel filters out control headers that come from outside, the prod profile refuses insecure settings, and one command checks your dependencies for known CVEs. [Read more](https://camel.apache.org/secure-by-default/index.md)

[See all the features](https://camel.apache.org/features/index.md)

[Why teams trust Camel in production](https://camel.apache.org/trust/index.md)

## What else Camel gives you

Projects built around the framework, for the work that comes after the first route.

- [Camel Kit](https://camel.apache.org/camel-kit/next/index.md): Build integrations with your AI coding assistant. Camel Kit guides it from design to verified routes, with every component checked against the Camel catalog.
- [Camel Kamelets](https://camel.apache.org/camel-kamelets/latest/): Reusable, ready-made connectors that snap together to build routes with little configuration.
- [Design routes visually](https://camel.apache.org/tooling/index.md#visual): Kaoto and Camel Karavan are visual designers for Camel routes. Drag and drop the steps, and get a standard Camel route file.

More Camel projects: [Camel K](https://camel.apache.org/camel-k/latest/), [Camel Kafka Connector](https://camel.apache.org/camel-kafka-connector/latest/), [Camel Karaf](https://camel.apache.org/camel-karaf/latest/), [Camel Upgrade Recipes](https://camel.apache.org/manual/camel-upgrade-recipes-tool.md).

[Explore all Camel projects](https://camel.apache.org/projects/)

## Latest from Camel


- 1 January 2027: [Camel 2026 in Numbers](https://camel.apache.org/blog/2027/01/2026-numbers/index.md)
- 30 December 2026: [Taming Camel Agents: See What Your AI Agent Really Did](https://camel.apache.org/blog/2026/12/taming-camel-agents/index.md)
- 28 December 2026: [Finding your way in the Camel upgrade guides](https://camel.apache.org/blog/2026/12/upgrade-guides-impact/index.md)

[Read the blog](https://camel.apache.org/blog/)

## Camel is your project

An Apache Software Foundation project under the Apache v2 license. A complete open community, always listening to proposals, comments, and contributions.

- [Be involved](https://camel.apache.org/community/)
- [How to contribute](https://camel.apache.org/community/contributing/index.md)

