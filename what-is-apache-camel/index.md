# What is Apache Camel?

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## Apache Camel is an integration framework

It connects your applications, services, APIs, and data — whether they live in the cloud, on-premise, or both. You describe what should happen — read from Kafka, transform the data, write to a database — and Camel handles the protocols, formats, and error handling. With 350+ ready-made connectors and 65+ proven integration patterns, you write the logic once and run it on Spring Boot, Quarkus, or standalone. Routes can be written in Java, YAML, or XML — or designed visually with Kaoto or Karavan.

## Why should I care?

### You probably already have this problem

Every application eventually needs to talk to other systems — databases, message brokers, cloud services, SaaS APIs, legacy systems, files, emails. The question is how.

You can write custom integration code for each connection. Or you can use Camel and focus on the _what_, not the plumbing.

### What it looks like

You write a **route** that says: _take data from here, transform it, and send it there._

**YAML:**

```yaml
- route:
    from:
      uri: kafka:incoming-orders
      steps:
        - log:
            message: "Received order ${body}"
        - to:
            uri: sql:INSERT INTO orders(data) VALUES(:#${body})
```

**Java:**

```java
from("kafka:incoming-orders")
    .log("Received order ${body}")
    .to("sql:INSERT INTO orders(data) VALUES(:#${body})");
```

Read from Kafka, log each order, insert into a database. A few lines that describe _what_ should happen — not _how_. It reads like an architecture diagram written as code. Camel handles the Kafka consumer, the JDBC connection, and the error handling.

A route is also easy to work with for an [AI assistant](#works-with-ai): it is short, and the Camel CLI checks and runs it in seconds.

### It runs where you already run

Camel is a library, not a server. It embeds in your application:

-   **Spring Boot** — `camel-spring-boot-starter`, auto-configuration, Spring beans, dependency injection. The most popular choice for running Camel in production.
-   **Quarkus** — cloud-native, GraalVM-optimized, sub-second startup, low memory footprint. Ideal for serverless, Kubernetes, and resource-constrained environments.
-   **Standalone** — Camel Main, plain Java without a framework. The Camel CLI runs on it, so you can start with one file and no project.

You deploy Camel the same way you deploy any Java application — as a JAR, a container image, on Kubernetes, or on bare metal. No separate server to manage.

Start lightweight with the CLI, then run `camel export` to produce a standard Spring Boot, Quarkus or Camel Main project with Maven — ready for your CI/CD pipeline. No rewrite, same routes, production-ready.

### You don’t need to be a Java developer

Camel supports multiple ways to work:

-   **Java** — full IDE support, type safety, refactoring
-   **YAML** — write routes without writing Java code
-   **XML** — supported for compatibility and existing projects
-   **Visual** — [Kaoto](https://kaoto.io) and [Karavan](https://github.com/apache/camel-karavan), open-source visual designers for drag-and-drop route design
-   **CLI** — `camel run hello.yaml` to prototype in seconds

Pick the style that fits your team. Mix them in the same project if you want.

### 350+ connectors — included, not extra

Kafka, AWS (S3, SQS, Lambda, DynamoDB), Azure, GCP, Salesforce, ServiceNow, Slack, databases (JDBC, MongoDB, Cassandra), messaging (JMS, AMQP, MQTT), file protocols (FTP, SFTP), AI services, and hundreds more.

All open source. All included. No premium tiers, no per-connector fees.

[Browse the full catalog →](../components/next/index.md)

### Integration patterns built in

Camel implements the [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) — a proven vocabulary for solving integration problems:

-   **Content-Based Router** — route messages to different systems based on content
-   **Splitter** — break a batch into individual items and process each one
-   **Aggregator** — collect related messages and combine them
-   **Circuit Breaker** — protect against failing downstream services
-   **Saga** — coordinate distributed transactions across services
-   **Dead Letter Channel** — handle failures gracefully

These aren’t theoretical — they’re production-tested patterns used by [organizations in every industry](../community/user-stories/index.md).

[See all patterns →](../components/next/eips/enterprise-integration-patterns.md)

## The origin story

The example that shipped with Camel 1.0 was `from("test-jms:queue:test.queue").to("file://test")` — one line, June 2007. Nearly two decades later, that same idea powers every Camel route: take data from here, send it there. The framework grew from 19 components to 350+, from a handful of contributors to 1,600+ — but the DNA never changed.

**[Read the full origin story — Camel DNA →](../camel-dna/index.md)**

## Trusted in production

Apache Camel has been running in production for nearly two decades. [Organizations worldwide](../community/user-stories/index.md) rely on it — from startups to governments, across financial services, healthcare, aviation, energy, logistics, telecom, and every industry in between. Processing billions of messages daily.

[See who uses Apache Camel →](../community/user-stories/index.md)

## Works with AI

**Build routes with AI.** Use the assistant and the model you already have, even a local model. With the Camel CLI it looks up a component (`camel doc`), checks the route (`camel validate`), runs it (`camel run`) and tests it (`camel test run`). What changes with each release, such as versions and options, comes from Camel and not from what the model remembers. Point your assistant at [llms.txt](../llms.txt), which lists the documentation written for AI. If your tool works best with MCP, there is a [Camel MCP server](../manual/camel-jbang-mcp.md) too.

**Give AI agents your routes as tools.** An agent calls a route over MCP or A2A, and the route can add retries, access control and tracing. This is newer, and parts of it are still Preview.

[Camel and AI →](../ai/index.md)

## The numbers

| Metric | Value |
| --- | --- |
| **Connectors** | 350+ |
| **Integration patterns** | 65+ |
| **Contributors** | 1,600+ |
| **Commits** | 90,000+ |
| **In production** | Since 2007 |
| **Releases** | 280+ |
| **Median bug fix time** | 1 day ([the bug fix track record](../trust/index.md#a-proven-bug-fix-track-record)) |
| **License** | Apache License 2.0 — free, no cost, forever |

## Try it in 60 seconds

You need Java 21 or later. The latest release is **4.24.0**, and the supported LTS releases are **4.22.3** and **4.18.6**. See [Downloads](../download/index.md) for all of them.

```bash
# Install the Camel CLI (on Windows: irm https://camel.apache.org/install.ps1 | iex)
curl -fsSL https://camel.apache.org/install.sh | sh

# Create a route
camel init hello.yaml

# Run it
camel run hello.yaml

# See the messages move through it, from a second terminal
camel tui
```

Or if you already use Spring Boot or Quarkus, add Camel to your `pom.xml`:

**Spring Boot:**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-boot-starter</artifactId>
</dependency>
```

**Quarkus:**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-core</artifactId>
</dependency>
```

The versions come from the BOM of your runtime, see [Adding Camel to an existing project](../manual/getting-started.md#_adding_camel_to_an_existing_project). Then write a route — Camel auto-discovers it on startup. No CLI needed.

Or design visually: [Kaoto](https://kaoto.io) | [Karavan](https://github.com/apache/camel-karavan)

[Get started with the Camel CLI →](../manual/camel-jbang-getting-started.md)

## Go deeper

-   [When to use Apache Camel](../when-to-use/index.md) — common use cases and when Camel is the right fit
-   [Features](../features/index.md) — the parts you don’t have to write, shown with one small route, then all the features on one page
-   [Getting Started Guide](../manual/getting-started.md) — build your first integration
-   [Component Catalog](../components/next/index.md) — browse 350+ connectors
-   [Enterprise Integration Patterns](../components/next/eips/enterprise-integration-patterns.md) — the pattern library
-   [Camel on Spring Boot](../camel-spring-boot/latest/) — the most popular runtime
-   [Camel on Quarkus](../camel-quarkus/latest/) — cloud-native, fast startup
-   [Camel CLI](../manual/camel-jbang.md) — rapid prototyping from the command line
-   [Kaoto Visual Designer](https://kaoto.io) — drag-and-drop route design
-   [Karavan Visual Designer](https://github.com/apache/camel-karavan) — drag-and-drop route design

**Examples:**

-   [CLI Examples](https://github.com/apache/camel-jbang-examples) — ready-to-run YAML and script examples
-   [Standalone Examples](https://github.com/apache/camel-examples) — Camel Standalone integration examples
-   [Spring Boot Examples](https://github.com/apache/camel-spring-boot-examples) — Spring Boot integration examples
-   [Quarkus Examples](https://github.com/apache/camel-quarkus-examples) — Quarkus integration examples

## Commercial support

Apache Camel is free and open source. Commercial support with SLAs is available from multiple vendors — you choose your vendor, you’re never locked in.

[See companies offering commercial Camel support →](../manual/commercial-camel-offerings.md)

**Read next:** [When to use Apache Camel](../when-to-use/index.md), the problems it fits and when another tool is better. Part of [Why Camel](../why-camel/index.md).