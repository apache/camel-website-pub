Apache Camel features

# The parts you don't have to write

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Moving data from one system to another takes a few lines. What follows takes the time: retries, duplicates, services that are down, and knowing what happened. Camel has those parts ready.

[Get started](../manual/camel-jbang-getting-started.md) [See all the features](#all-features)

Java YAML XML

```java
from("kafka:orders?groupId=shop")
    .unmarshal().json()
    .to("sql:insert into orders values (:#id, :#item)");
```

```yaml
- route:
    from:
      uri: kafka:orders?groupId=shop
      steps:
        - unmarshal:
            json: {}
        - to:
            uri: "sql:insert into orders values (:#id, :#item)"
```

```xml
<route>
    <from uri="kafka:orders?groupId=shop"/>
    <unmarshal><json/></unmarshal>
    <to uri="sql:insert into orders values (:#id, :#item)"/>
</route>
```

Orders come in from Kafka and end up in a database. That is all the code. Rather YAML or XML? Switch the tab, and the whole page follows.

## Then real life happens

The first version of an integration is easy. The work is in everything that comes after. Here is what that takes with Camel.

1.  ### The database is down for a moment
    
    Camel tries again, and waits longer each time. An order that still fails goes to a topic of its own, just as it arrived, so you can send it again. [Error handling](../manual/exception-clause.md)
    
    Java YAML XML
    
    ```java
    onException(Exception.class)
        .maximumRedeliveries(3).useExponentialBackOff()
        .handled(true).useOriginalMessage()
        .to("kafka:orders-failed");
    ```
    
    ```yaml
    - onException:
        exception:
          - java.lang.Exception
        redeliveryPolicy:
          maximumRedeliveries: 3
          useExponentialBackOff: true
        handled:
          constant:
            expression: "true"
        useOriginalMessage: true
        steps:
          - to:
              uri: kafka:orders-failed
    ```
    
    ```xml
    <onException useOriginalMessage="true">
        <exception>java.lang.Exception</exception>
        <redeliveryPolicy maximumRedeliveries="3" useExponentialBackOff="true"/>
        <handled><constant>true</constant></handled>
        <to uri="kafka:orders-failed"/>
    </onException>
    ```
    
2.  ### The same order arrives twice
    
    Camel remembers the orders it has handled and skips the second one. It keeps the list in your database, so it still knows after a restart. [Idempotent consumer](../components/next/eips/idempotentConsumer-eip.md)
    
    Java YAML XML
    
    ```java
    .idempotentConsumer(jsonpath("$.id"))
        .idempotentRepository("seen")
    ```
    
    ```yaml
    - idempotentConsumer:
        expression:
          jsonpath:
            expression: $.id
        idempotentRepository: seen
        steps:
          # the rest of the route
    ```
    
    ```xml
    <idempotentConsumer idempotentRepository="seen">
        <jsonpath>$.id</jsonpath>
        <!-- the rest of the route -->
    </idempotentConsumer>
    ```
    
3.  ### The carrier's service stops answering
    
    The order goes through anyway, with a delivery date that follows later. If the carrier keeps failing, Camel stops calling it for a while. [Circuit breaker](../components/next/eips/circuitBreaker-eip.md)
    
    Java YAML XML
    
    ```java
    .circuitBreaker()
        .toV("http:{{carrier}}", null, "eta")
        .convertVariableTo("eta", String.class)
    .onFallback()
        .setVariable("eta", constant("to be confirmed"))
    .end()
    ```
    
    ```yaml
    - circuitBreaker:
        steps:
          - to:
              uri: http:{{carrier}}
              variableReceive: eta
          - convertVariableTo:
              name: eta
              type: String
        onFallback:
          steps:
            - setVariable:
                name: eta
                expression:
                  constant:
                    expression: to be confirmed
    ```
    
    ```xml
    <circuitBreaker>
        <to uri="http:{{carrier}}" variableReceive="eta"/>
        <convertVariableTo name="eta" type="String"/>
        <onFallback>
            <setVariable name="eta">
                <constant>to be confirmed</constant>
            </setVariable>
        </onFallback>
    </circuitBreaker>
    ```
    
4.  ### Somebody asks if it is working
    
    Health checks and Prometheus metrics for every route, with one option and no code. Or watch the messages move through the route, in your terminal. [Observability](../components/next/others/observability-services.md), [Camel TUI](../manual/camel-jbang-tui.md)
    
    ```shell
    camel run * --observe
    camel tui
    ```
    
    [![The orders route in the Camel TUI, with the number of messages at each step and dots for the messages that move between them](../features/orders-route-tui.png)](../features/orders-route-tui.png)
    
5.  ### Somebody asks if it will survive production
    
    Break it on purpose. Here one database write in five fails for 20 seconds, and Camel checks that no order was given up on. [Chaos testing](../components/next/others/chaos.md)
    
    ```shell
    $ cat outage.chaos
    endpoint=sql:* error rate=0.2 until=20s expect=orders:handled<=0
    
    $ camel run * --chaos=outage.chaos --max-seconds=40
    Chaos verdict: PASS (1 expectation met)
    ```
    
6.  ### It has to run where everything else runs
    
    Export the same route as a Spring Boot or Quarkus project, and deploy it as you deploy the rest. [Export](../manual/camel-jbang-projects.md)
    
    ```shell
    camel export * --runtime=spring-boot --gav=com.acme:orders:1.0
    ```
    

## And this is all of it

Retries, a place for failed orders, no duplicates, and a carrier that may be down: one route that you can still read from top to bottom.

Java YAML XML

```java
onException(Exception.class)
    .maximumRedeliveries(3).useExponentialBackOff()
    .handled(true).useOriginalMessage()
    .to("kafka:orders-failed");

from("kafka:orders?groupId=shop")
    .routeId("orders")
    .idempotentConsumer(jsonpath("$.id"))
        .idempotentRepository("seen")
    .circuitBreaker()
        .toV("http:{{carrier}}", null, "eta")
        .convertVariableTo("eta", String.class)
    .onFallback()
        .setVariable("eta", constant("to be confirmed"))
    .end()
    .unmarshal().json()
    .to("sql:insert into orders values (:#id, :#item, :#${variable.eta})");
```

```yaml
- onException:
    exception:
      - java.lang.Exception
    redeliveryPolicy:
      maximumRedeliveries: 3
      useExponentialBackOff: true
    handled:
      constant:
        expression: "true"
    useOriginalMessage: true
    steps:
      - to:
          uri: kafka:orders-failed

- route:
    id: orders
    from:
      uri: kafka:orders?groupId=shop
      steps:
        - idempotentConsumer:
            expression:
              jsonpath:
                expression: $.id
            idempotentRepository: seen
            steps:
              - circuitBreaker:
                  steps:
                    - to:
                        uri: http:{{carrier}}
                        variableReceive: eta
                    - convertVariableTo:
                        name: eta
                        type: String
                  onFallback:
                    steps:
                      - setVariable:
                          name: eta
                          expression:
                            constant:
                              expression: to be confirmed
              - unmarshal:
                  json: {}
              - to:
                  uri: "sql:insert into orders values (:#id, :#item, :#${variable.eta})"
```

```xml
<route id="orders">
    <from uri="kafka:orders?groupId=shop"/>
    <onException useOriginalMessage="true">
        <exception>java.lang.Exception</exception>
        <redeliveryPolicy maximumRedeliveries="3" useExponentialBackOff="true"/>
        <handled><constant>true</constant></handled>
        <to uri="kafka:orders-failed"/>
    </onException>
    <idempotentConsumer idempotentRepository="seen">
        <jsonpath>$.id</jsonpath>
        <circuitBreaker>
            <to uri="http:{{carrier}}" variableReceive="eta"/>
            <convertVariableTo name="eta" type="String"/>
            <onFallback>
                <setVariable name="eta">
                    <constant>to be confirmed</constant>
                </setVariable>
            </onFallback>
        </circuitBreaker>
        <unmarshal><json/></unmarshal>
        <to uri="sql:insert into orders values (:#id, :#item, :#${variable.eta})"/>
    </idempotentConsumer>
</route>
```

[![A diagram of the orders route with the number of messages at each step: 52 from Kafka, 48 past the duplicate check, 43 answers and 5 failures from the carrier, 48 into the database](../features/orders-route-diagram.png)](../features/orders-route-diagram.png)

The same route while it runs, drawn by the Camel CLI with [`camel cmd route-diagram`](../manual/camel-jbang-managing.md#_visualizing_routes). 52 orders came in, 4 were duplicates, the carrier failed for 5, and 48 are in the database.

What is left is a few lines of settings: where Kafka, the database and the carrier are.

Java, YAML, XML

## One Camel, in the language you like

The examples on this page do the same in all three, with the same connectors, patterns and tools. Pick one for your team, or mix them in one application.

-   ### [Java](../manual/java-dsl.md)
    
    Your IDE completes it, the compiler checks it, and your own code is one method call away.
    
-   ### [YAML](../components/next/others/yaml-dsl.md)
    
    No Java to write and nothing to compile. Visual designers use it too: drag and drop with [Kaoto](https://kaoto.io) or [Camel Karavan](https://github.com/apache/camel-karavan).
    
-   ### [XML](../components/next/others/java-xml-io-dsl.md)
    
    For teams that know it well, or have routes in it already. It runs without Spring, too.
    

Camel CLI + AI

## Your AI agent can do this too

A route is short to read, short to write, and it tells what it did. That suits you, and it suits an AI agent: it writes the route, runs it, reads what happened and fixes it.

1.  ### [Write](../manual/camel-jbang-mcp.md)
    
    `camel mcp`
    
    Your AI assistant writes the route, with the Camel catalog at hand.
    
2.  ### [Run](../manual/camel-jbang-running.md#_dev_mode_with_live_reload)
    
    `camel run --dev`
    
    Runs it, and reloads it every time you save.
    
3.  ### [Watch](../manual/camel-jbang-tui.md)
    
    `camel tui`
    
    Messages, logs and a live route diagram.
    
4.  ### [Ask](../manual/camel-jbang-ai.md)
    
    `camel ask`
    
    An AI that sees the running integration tells you why it fails.
    
5.  ### [Test](../manual/camel-jbang-test.md)
    
    `camel test run`
    
    End-to-end tests with Citrus.
    
6.  ### [Ship](../manual/camel-jbang-projects.md)
    
    `camel export`
    
    A Maven project for Spring Boot, Quarkus or Camel Main.
    

-   **~100 ms** for a Camel CLI command, so an agent can try again and again. [The CLI in Camel 4.24](../blog/2026/12/camel-cli-424/index.md)
-   **74 → 93%** on our benchmark after one week of fixes in Camel, for a new model that runs on a laptop. [Local model benchmark](../blog/2026/12/camel-local-model-benchmark-round-5/index.md)

## And a lot more

What most integrations need sooner or later. Each links to its documentation.

### Connect

-   [350+ connectors](../components/next/index.md): brokers, databases, files, APIs, cloud and SaaS
-   [Kafka](../components/next/kafka-component.md): produce to and consume from topics
-   [Message brokers](../components/next/jms-component.md): JMS, [AMQP](../components/next/amqp-component.md), [RabbitMQ](../components/next/spring-rabbitmq-component.md), [MQTT](../components/next/paho-mqtt5-component.md)
-   [Files](../components/next/file-component.md): on disk, or over [FTP and SFTP](../components/next/ftp-component.md)
-   [HTTP](../components/next/platform-http-component.md): serve it, and [call it](../components/next/http-component.md)
-   [Databases](../components/next/sql-component.md): SQL, JDBC, JPA, MongoDB and more
-   [Cloud](../components/next/aws-summary.md): AWS, [Azure](../components/next/azure-summary.md), [Google Cloud](../components/next/google-summary.md)
-   [Kamelets](../camel-kamelets/next/index.md): ready-made snippets for common sources and targets
-   [Change data capture](../components/next/debezium-summary.md): database changes as messages, with Debezium

### Route

-   [Routes](../manual/routes.md): from here, to there, step by step
-   [65+ integration patterns](../components/next/eips/enterprise-integration-patterns.md): from the book, ready to use
-   [Content-based router](../components/next/eips/choice-eip.md): if and else for messages
-   [Split](../components/next/eips/split-eip.md): make one message many, and [aggregate](../components/next/eips/aggregate-eip.md) them again
-   [Route templates](../manual/route-template.md): write once, reuse with parameters
-   [Timers](../components/next/timer-component.md): every few seconds, or on a [cron](../components/next/cron-component.md) schedule

### Transform

-   [Data formats](../components/next/dataformats/index.md): JSON, XML, CSV, Avro, Protobuf and more
-   [Simple](../components/next/languages/simple-language.md): a small expression language, one of [many](../components/next/languages/index.md)
-   [Your own Java](../components/next/eips/bean-eip.md): call any method from a route

### Survive failure

-   [Retries and dead letters](../manual/error-handler.md): try again, or set it aside
-   [Circuit breaker](../components/next/eips/circuitBreaker-eip.md): keep one outage from spreading
-   [Idempotent consumer](../components/next/eips/idempotentConsumer-eip.md): handle each message once
-   [Transactions](../components/next/eips/transactional-client.md): all or nothing, or a [saga](../components/next/eips/saga-eip.md) across services
-   [Chaos testing](../components/next/others/chaos.md): break it before production does New in 4.24

### Stay secure

-   [Security policy](../manual/security-policy.md): finds insecure settings at startup, and with the prod profile refuses to start
-   [Vaults](../manual/security.md#_configuration_security_using_vaults): secrets from AWS, Azure, Google, HashiCorp and more
-   [Access control](../manual/security.md#_route_security): who may run a route, with OPA, Keycloak or OpenFGA
-   [Post-quantum cryptography](../manual/security.md#_post_quantum_cryptography): in TLS, and to encrypt and sign messages
-   [Signed SBOMs](../manual/sbom.md): every dependency of every release

### Write it your way

-   [YAML](../components/next/others/yaml-dsl.md): routes with no Java code
-   [Java](../manual/java-dsl.md): your IDE and compiler help
-   [XML](../components/next/others/java-xml-io-dsl.md): the same routes, in XML files
-   [Visual designers](../tooling/index.md): [Kaoto](https://kaoto.io) and [Camel Karavan](https://github.com/apache/camel-karavan)
-   [REST DSL](../manual/rest-dsl.md): REST services next to your routes
-   [Contract-first REST](../manual/rest-dsl-openapi.md): start from an OpenAPI file New in 4.6

### Develop fast

-   [Camel CLI](../manual/camel-jbang.md): run a route with no project
-   [Live reload](../manual/camel-jbang-running.md#_dev_mode_with_live_reload): save, and it runs the change
-   [Camel TUI](../manual/camel-jbang-tui.md): see what runs, in your terminal New in 4.20
-   [Dev Services](../manual/camel-jbang-dev-services.md): brokers and databases, started for you
-   [Debugging](../manual/camel-jbang-debugging.md): breakpoints in a route
-   [Testing](../manual/testing.md): JUnit, mocks and [containers](../manual/test-infra.md)
-   [AI help](../manual/camel-jbang-ai.md): ask why it fails, with hosted or [local models](../manual/camel-jbang-ai-providers.md)
-   [MCP server](../manual/camel-jbang-mcp.md): Camel knowledge for coding assistants

### Integrate AI

-   [Chat with LLMs](../components/next/openai-component.md): OpenAI and compatible, or [LangChain4j](../components/next/langchain4j-chat-component.md) New in 4.5
-   [AI patterns](../components/next/eips/ai-patterns.md): RAG, tools, agents and guardrails
-   [Routes as MCP tools](../components/next/others/mcp-server.md): your systems, for AI agents New in 4.22
-   [A2A](../components/next/a2a-component.md): agents that talk to each other New in 4.21
-   [Governed agents](../manual/governed-ai-agents.md): authorize and trace every tool call

### Run anywhere

-   [Spring Boot](../camel-spring-boot/next/index.md): a starter for each connector
-   [Quarkus](../camel-quarkus/next/index.md): fast startup and native images
-   [Camel Main](../components/next/others/main.md): plain Java, no framework
-   [Kubernetes](../manual/camel-jbang-kubernetes.md): deployed with one command

### Operate

-   [Health checks](../manual/health-check.md): ready for Kubernetes probes
-   [Metrics and tracing](../components/next/others/observability-services.md): Prometheus and OpenTelemetry in one dependency New in 4.9

Used Camel a while ago? Read [Apache Camel 4.24 What's New](../blog/2026/12/camel424-whatsnew/index.md).

## Run your first route

Install the Camel CLI. A couple of minutes later you have a route running.

```shell
curl -fsSL https://camel.apache.org/install.sh | sh
camel init hello.yaml
camel run hello.yaml
```

[Get started with the Camel CLI](../manual/camel-jbang-getting-started.md) [Secure by default](../secure-by-default/index.md)