# Apache Camel: The Open Source Integration Framework

Latest 4.24.0 · LTS 4.22.3 · Apache License 2.0

Connect anything. Route everything. 350+ connectors, written in Java, YAML, or XML, deployed on Spring Boot, Quarkus, or standalone with the Camel CLI.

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

## Project activity

[In production at 100+ known organizations](https://camel.apache.org/community/user-stories/index.md).

- 88,000+ commits
- 1,500+ contributors
- 350+ components
- 280+ releases

## Route messages from Kafka to a database

The same route, in your choice of syntax. No boilerplate.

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

### Java

```java
from("kafka:orders")
    .unmarshal().json()
    .to("sql:INSERT INTO orders (id, amount) "
      + "VALUES (:#id, :#amount)");
```

Run it with `camel run KafkaToDb.java`.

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

## Built for real integration work

- **Connectors out of the box** (350+): Kafka, REST, JDBC, AWS, Azure, GCP, SAP, Salesforce. Connect to anything, all out of the box.
- **Write it your way** (3 DSL): Java DSL, YAML, or XML. The same routes, your choice of syntax, mixed and matched across a project.
- **AI-ready integration** (AI): 20+ AI components for agents, tools, MCP and A2A. An MCP server helps AI coding assistants write correct routes. [Read more](https://camel.apache.org/components/latest/ai-summary.md)
- **Battle-tested routing** (EIP): Route, transform, filter, split, and aggregate with the Enterprise Integration Patterns catalog, in production since 2007.
- **Standard build** (CI): Export to Maven and deploy with any CI/CD pipeline. A standard Java app, no special runtime.
- **Open source** (OSS): Apache License 2.0, 1,500+ contributors. Fully open community, no vendor lock-in.

[Why teams trust Camel in production](https://camel.apache.org/trust/index.md)

## What else Camel gives you

The framework underneath the runtimes above, and the projects built around it.

- [Camel Core](https://camel.apache.org/camel-core/index.md): The integration framework itself: routing engine, EIPs, and the component model.
- [Camel Kamelets](https://camel.apache.org/camel-kamelets/latest/): Reusable, high-level connectors that snap together to build routes with minimal configuration.
- [Camel K](https://camel.apache.org/camel-k/latest/): A lightweight integration framework that runs natively on Kubernetes, built for serverless workloads.
- [Camel Karavan](https://github.com/apache/camel-karavan): A low-code, visual data-integration platform for designing and managing Camel routes.
- [Camel Kit](https://camel.apache.org/camel-kit/next/index.md): Guides AI coding agents through the Camel integration lifecycle, from design to verified routes, with every component checked against the catalog.
- [Camel Kafka Connector](https://camel.apache.org/camel-kafka-connector/latest/): Runs Camel Kamelets as Kafka Connect source and sink connectors.
- [Camel Karaf](https://camel.apache.org/camel-karaf/latest/): Runs Camel inside the Apache Karaf OSGi container for modular deployments.

[Explore all Camel projects](https://camel.apache.org/projects/)

## Latest from Camel


- 11 December 2026: [Camel K 2.12.0](https://camel.apache.org/blog/2026/12/camel-k-2-12/index.md)
- 10 December 2026: [Kamelets 4.24: documented, tested, and with data types that fit together](https://camel.apache.org/blog/2026/12/kamelets-424/index.md)
- 9 December 2026: [Round 5: a new local model, and one week from 74 to 93 percent](https://camel.apache.org/blog/2026/12/camel-local-model-benchmark-round-5/index.md)
- 9 December 2026: [CVE audit in Camel 4.24: which version fixes it, and do my routes even use it?](https://camel.apache.org/blog/2026/12/camel-cve-audit/index.md)
- 8 December 2026: [Chaos in Camel 4.24, part 2: let there be chaos, an AI that breaks your routes on purpose](https://camel.apache.org/blog/2026/12/let-there-be-chaos/index.md)
- 8 December 2026: [Chaos in Camel 4.24, part 1: break your routes on purpose, before production does](https://camel.apache.org/blog/2026/12/camel-chaos/index.md)

[Read the blog](https://camel.apache.org/blog/)

## Camel is your project

An Apache Software Foundation project under the Apache v2 license. A complete open community, always listening to proposals, comments, and contributions.

- [Be involved](https://camel.apache.org/community/)
- [How to contribute](https://camel.apache.org/community/contributing/index.md)

