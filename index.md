# Apache Camel: The Open Source Integration Framework for applications and AI agents

Latest 4.24.0 · LTS 4.22.3 · Apache License 2.0

Connect anything with 350+ connectors and proven Enterprise Integration Patterns. Write routes in Java, YAML, or XML, run them on Spring Boot, Quarkus, or standalone with the Camel CLI, and build them with any AI assistant, even a local model.

For AI tools, [llms.txt](https://camel.apache.org/llms.txt) is the index of the documentation and its Markdown copies, and [/download/versions.json](https://camel.apache.org/download/versions.json) lists the current releases.

- [Get Started](https://camel.apache.org/manual/getting-started.md)
- [What is Camel?](https://camel.apache.org/what-is-apache-camel/index.md)

## Get Started Your Way

### Camel CLI

Zero project setup. Just YAML and a terminal, perfect for prototyping, learning, and AI-assisted workflows.

```sh
curl -fsSL https://camel.apache.org/install.sh | sh
camel init hello.yaml
camel run hello.yaml
```

[Start with Camel CLI](https://camel.apache.org/manual/camel-jbang.md)

### Spring Boot

Generate a Spring Boot project with Camel from Spring Initializr, then add starters for any of the 350+ components as you need them.

```sh
curl https://start.spring.io/starter.tgz -d dependencies=camel \
  -d type=maven-project -d baseDir=camel-app | tar -xzf -
cd camel-app && ./mvnw spring-boot:run
```

[Start with Spring Boot](https://camel.apache.org/camel-spring-boot/latest/)

### Quarkus

Cloud-native Camel with fast startup and native compilation. Add extensions to your Quarkus project.

```sh
quarkus ext add camel-quarkus-kafka
```

[Start with Quarkus](https://camel.apache.org/camel-quarkus/latest/)

### AI assistant

Any AI assistant and any tool, even a local model. Point it at llms.txt, and it checks and runs the route with the Camel CLI. Nothing else to install.

Prompt:

> Read https://camel.apache.org/llms.txt. Then write a Camel route in YAML that picks up CSV files from an inbox folder, turns each row into JSON, and writes each JSON message to an outbox folder. Validate the route with the Camel CLI, then run it with camel run.

[How AI builds with Camel](https://camel.apache.org/ai/)

## Project activity

[In production at 100+ known organizations](https://camel.apache.org/community/user-stories/index.md).

- Since 2007 in production
- 99.8% of reported bugs fixed
- 1,500+ contributors
- 350+ components

## Route messages from Kafka to a database

The same route, in your choice of syntax. No boilerplate.

### Java

```java
from("kafka:orders")
    .unmarshal().json()
    .to("sql:INSERT INTO orders (id, amount) "
      + "VALUES (:#id, :#amount)");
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
              sql:INSERT INTO orders (id, amount)
              VALUES (:#id, :#amount)
```

Run it with `camel run kafka-to-db.yaml`.

### XML

```xml
<route>
  <from uri="kafka:orders"/>
  <unmarshal><json/></unmarshal>
  <to uri="sql:INSERT INTO orders (id, amount)
           VALUES (:#id, :#amount)"/>
</route>
```

Run it with `camel run kafka-to-db.xml`.

## AI writes the routes. Agents use them.

Use the coding assistant and model you already have, even a local one. And give AI agents Camel routes as their tools to reach real systems.

### Build with AI (Coding)

Your agent writes a route, and the Camel CLI checks, runs and tests it in seconds. The agent sees what went wrong and fixes it, again and again.

- [Any AI, any tool](https://camel.apache.org/blog/2026/12/camel-local-model-benchmark-round-5/index.md)
- [The Camel CLI is all it needs](https://camel.apache.org/ai/#cli)
- [A fast feedback loop](https://camel.apache.org/blog/2026/12/camel-cli-424/index.md)
- [Tests in YAML](https://camel.apache.org/manual/camel-jbang-test.md)

### Connect AI agents to real systems (Runtime)

An agent that wires systems together on the spot has no retries, ordering, security or audit. Give it a Camel route as its tool.

- [One AI layer for every runtime](https://camel.apache.org/ai/#runtimes)
- [Routes as AI tools over MCP](https://camel.apache.org/blog/2026/08/camel-ai-tools-mcp-422/index.md)
- [Authorize each tool call](https://camel.apache.org/blog/2026/09/securing-ai-agent-tools/index.md)
- [40+ AI components](https://camel.apache.org/components/latest/ai-summary.md)

[Camel and AI](https://camel.apache.org/ai/)

## Built for real integration work

- **Connectors out of the box** (350+): Kafka, REST, JDBC, AWS, Azure, GCP, SAP, Salesforce. Connect to anything, all out of the box. [Read more](https://camel.apache.org/components/latest/index.md)
- **Write it your way** (3 DSL): Java DSL, YAML, or XML. The same routes, your choice of syntax, mixed and matched across a project. [Read more](https://camel.apache.org/manual/dsl.md)
- **Reliable by design** (QA): Over 1,200 bug fixes in Camel 4.24, and chaos testing that breaks your routes on purpose while you develop them, before production does. [Read more](https://camel.apache.org/blog/2026/12/camel424-whatsnew/index.md)
- **Battle-tested routing** (EIP): Route, transform, filter, split, and aggregate with the Enterprise Integration Patterns catalog, in production since 2007. [Read more](https://camel.apache.org/components/latest/eips/enterprise-integration-patterns.md)
- **Standard build, standard deploy** (K8s): A standard Java app on Spring Boot, Quarkus or Camel Main. Run it on Kubernetes the way you already run Spring Boot or Quarkus: no operator to install, nothing new to learn. [Read more](https://camel.apache.org/manual/camel-jbang-kubernetes.md)
- **Open source** (OSS): Apache License 2.0, 1,500+ contributors. Fully open community, no vendor lock-in. [Read more](https://camel.apache.org/community/)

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


- 28 December 2026: [Finding your way in the Camel upgrade guides](https://camel.apache.org/blog/2026/12/upgrade-guides-impact/index.md)
- 25 December 2026: [What 4,300 Stack Overflow questions taught us about Camel](https://camel.apache.org/blog/2026/12/stackoverflow-review/index.md)
- 15 December 2026: [A new search on the Camel website](https://camel.apache.org/blog/2026/12/website-search/index.md)
- 11 December 2026: [Camel K 2.12.0](https://camel.apache.org/blog/2026/12/camel-k-2-12/index.md)
- 10 December 2026: [Kamelets 4.24: documented, tested, and with data types that fit together](https://camel.apache.org/blog/2026/12/kamelets-424/index.md)
- 9 December 2026: [Round 5: a new local model, and one week from 74 to 93 percent](https://camel.apache.org/blog/2026/12/camel-local-model-benchmark-round-5/index.md)

[Read the blog](https://camel.apache.org/blog/)

## Camel is your project

An Apache Software Foundation project under the Apache v2 license. A complete open community, always listening to proposals, comments, and contributions.

- [Be involved](https://camel.apache.org/community/)
- [How to contribute](https://camel.apache.org/community/contributing/index.md)

