# Camel CLI - Development Tools

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Camel CLI has tools for the daily work on an integration: send messages to its routes and receive the messages it sends, keep the dependencies of a project in step with its routes, run routes as terminal scripts, and set up JDBC data sources. For Java beans and dependency injection, see [Java Beans](camel-jbang-beans.md).

For debugging, see [Debugging](camel-jbang-debugging.md). For data transformation, see [Data Transformation](camel-jbang-transforming.md).

## Sending messages via Camel

The `camel cmd send` command sends a message through a running Camel integration, reusing its existing endpoint configuration — a quick way to test routes without setting up external tooling for each protocol.

For example, given a route that consumes from an MQTT broker:

```yaml
- route:
    from:
      uri: kamelet:mqtt5-source
      parameters:
        topic: temperature
        brokerUrl: tcp://mybroker:1883
      steps:
        - transform:
            expression:
              jq:
                expression: .value
        - log:
            message: The temperature is ${body}
```

Send a message to the running integration named `mqtt` (the payload is loaded from a file):

```bash
$ camel cmd send --body=file:payload.json mqtt
```

The last argument (`mqtt`) is the integration name — you can also use its PID. With a single route, the command automatically picks the `from` endpoint and reuses its configuration. For multiple routes, filter by route id or component with `--endpoint`:

By route id:

```bash
$ camel cmd send mqtt --body=file:payload.json --endpoint=route1
```

By component:

```bash
$ camel cmd send mqtt --body=file:payload.json --endpoint=mqtt
```

> **Tip**
> Run `camel cmd send --help` for all options. For a complete MQTT example, run the built-in example `camel run --example=mqtt`, which starts a Mosquitto broker with Docker.

### Sending to a REST route

A route of the Rest DSL consumes from a `rest:` endpoint, which is not something to send to. When `--endpoint` picks such a route, by its id or otherwise, the message is sent as an HTTP request to the HTTP server of the integration that serves the route (its host and port, with the context path of the rest configuration), with the HTTP method of the route. The request goes through the REST layer, as a request of an external client does: the binding, the client request validation, and so on. The body is sent as it is, and the `Content-Type` is the one the route consumes, unless a `Content-Type` header is given. A path parameter, such as `{id}` in `/users/{id}`, takes its value from the header of that name:

```bash
$ camel cmd send shop --endpoint=getUser --header=id=123 --reply
$ camel cmd send shop --endpoint=addUser --body=file:user.json --reply
```

The send fails, naming the parameter, when a path parameter has no value, and it fails when the host and port of the HTTP server are not known: then send to the HTTP URL of the service instead, such as `--endpoint=http://localhost:8080/api/users/123`.

### Waiting for a reply

By default `camel cmd send` sends the message and does not wait for an answer (InOnly). With `--reply` it sends it as a request (InOut), waits for the reply, up to `--timeout` (20 seconds by default), and shows it:

```bash
$ camel cmd send md-shop --endpoint=direct:price --body=Mug --reply
2026-12-26 18:15:48.212  92468 ---                           direct://price : Reply received (success) (11ms)
 Endpoint  direct://price
 Exchange  (DefaultExchange)       InOut        8D297A82552E2CF-0000000000000001
 Message   (DefaultMessage)
 Header    (String)                                currency  EUR
 Body      (String) (size: 12 bytes)
 Mug costs 42
```

`--reply-file=reply.json` waits for the reply too, and saves it to the file as JSON (the exchange, with the headers and the body of the reply message, pretty printed with `--pretty`) instead of showing it. The file is overwritten if it exists. It saves one reply, so it cannot be used with `--repeat`. The options that choose what is shown of the reply, such as `--show-headers=false` or `--pretty`, are listed in [What is shown of a message](camel-jbang-debugging.md#_what_is_shown_of_a_message). With `--json` the command prints the outcome as JSON: the status, the exchange id and, with `--reply`, the reply message.

### Sending many messages

`--repeat` sends the message that many times, with `--interval` between two (in millis, or a duration such as `200ms`), and prints a summary instead of each reply. It exits with `1` when a message failed. A range such as `--interval=100..500` (or `100ms..2s`, as the `duration=` of a chaos rule) draws each pause at random, so the messages do not come at a steady pace:

```bash
$ camel cmd send shop --endpoint=kafka:refunds --body=file:refund.json \
    --repeat=50 --interval=200ms
2026-11-09 12:01:14.101  58473 ---                          kafka://refunds : Sent 50 messages (48 ok, 2 failed) (10s)
  2 x IllegalStateException: Refund amount is missing
```

When the messages are repeated (or come from a folder), a `CamelFileName` header is numbered per message, so a file endpoint writes one file per message rather than the same file again: `--header=CamelFileName=order.json` writes `order-1.json`, `order-2.json` and so on.

A body of `file:<folder>` sends the files of the folder in name order, one message per file. A `.properties` file with the same name has the headers of a message: `001.properties` for `001.json`. With `--repeat` it goes round the files again, and the headers of `--header` go with every message. The answers that `camel trace --with-reply` saved (`001.reply.json`) are not sent (see [Replaying recorded messages and comparing the answers](camel-jbang-replay.md#_replaying_recorded_messages_and_comparing_the_answers)):

```bash
$ ls test/chaos/refunds-fails
001.json  001.properties  002.json  003.json
$ camel cmd send shop --endpoint=kafka:refunds --body=file:test/chaos/refunds-fails/ \
    --interval=100ms
```

The integration reads the files, as it reads the file of a single body, and sends the messages on a thread of its own, so `camel get` and the other commands keep working meanwhile. At most 10000 messages are sent at a time, with at most 60 seconds between two. A broker consumer stubbed with `camel run --stub=remote` is fed this way, which is how chaos rules can be tried on it (see [camel-chaos](../components/next/others/chaos.md)).

### Sending without a running integration

To send to a system outside the integrations, such as a broker, omit the integration name: the CLI starts a temporary Camel instance and sends directly. All configuration must be provided on the command line:

```bash
$ camel cmd send --body=file:payload.json \
    --uri='paho-mqtt5:temperature?brokerUrl=tcp://mybroker:1883'
```

For complex components (Kafka, AWS, etc.), a Kamelet is often simpler:

```bash
$ camel cmd send --body=file:payload.json \
    --uri='kamelet:mqtt5-sink?brokerUrl=tcp://mybroker:1883&topic=temperature'
```

Without a name, a message for an integration goes to the integration that runs: with no `--endpoint` (the first route), or an endpoint that only an integration has (`direct:`, `seda:`, `stub:`, a route id or pattern), such as after `camel run --stub=jms`. When several integrations run, give the name or pid of the one to send to.

### Sending to infrastructure services

Use `--infra` to send to a service started with `camel infra run`. Connection details are read automatically from the service’s JSON file in `~/.camel/`:

```bash
$ camel infra run nats
$ camel cmd send --body=file:payload.json --infra=nats
```

> **Tip**
> See [Dev Services](camel-jbang-dev-services.md) for more on infrastructure services.

#### Custom endpoint

Without `--endpoint`, a default is created from the service type (e.g., `kafka:default`). Combine `--infra` with `--endpoint` to customize the destination:

```bash
$ camel cmd send --endpoint='kafka:myTopic' --body=file:payload.json --infra=kafka
$ camel cmd send --endpoint='nats:mySubject' --body=file:payload.json --infra=nats
```

> **Note**
> Existing query parameters in the endpoint are not overridden by the service connection details.

#### Automatic credential handling

For services with authentication (artemis, ftp, sftp), credentials are appended automatically:

```bash
$ camel infra run artemis
$ camel cmd send --endpoint='jms:myQueue' --body='Hello' --infra=artemis
```

The endpoint automatically includes `username` and `password=RAW(...)` parameters.

#### Multiple service instances

If multiple instances of the same service are running, the command reports an error. Stop the unwanted instance or specify its PID.

### Polling messages

Use `--poll` to consume a message from a Kafka topic, JMS queue, FTP server, etc. (uses Camel consumer instead of producer — no body or headers are sent):

```bash
$ camel cmd send --poll --endpoint='activemq:cheese'
```

## Receiving messages via Camel

The `camel cmd receive` command consumes messages from a remote endpoint and dumps them in the terminal — a quick way to verify what an external system has received.

Receive messages from a specific endpoint:

```bash
$ camel cmd receive --endpoint='activemq:cheese'
```

You can also auto-discover endpoints from a running integration. Given this route:

_Java-only: route with FTP consumer and JMS producer_

```java
from("ftp:myserver:1234/foo")
  .to("log:order")
  .to("activemq:orders");
```

Start receiving from the first remote producer endpoint automatically:

```bash
$ camel cmd receive --action=start
```

Camel discovers the first remote producer with consumer support — in this case `activemq:orders`.

Check status:

```bash
$ camel cmd receive
 PID   NAME   AGE   STATUS    TOTAL  SINCE  ENDPOINT
  4364  foo   1m33s  Enabled     18     2s  activemq://orders
```

Dump received messages (streams continuously — press Ctrl+C to stop):

```bash
$ camel cmd receive --action=dump
```

Use `--follow=false` to dump once without tailing, `--tail=5` for the last 5 messages, `--since=10m` for the messages of the last 10 minutes, and `--grep` for the messages with a text. Stop receiving with `--action=stop`, and discard the received messages with `--action=clear`.

The options that choose what is shown of each message, such as `--show-headers=false`, `--only-body` or `--pretty`, are listed in [What is shown of a message](camel-jbang-debugging.md#_what_is_shown_of_a_message). Use `--output=json` to dump the messages as JSON.

> **Tip**
> Run `camel cmd receive --help` for all options.

## Scripting from terminal using pipes

Camel route files can run as terminal scripts with pipes and filters.

> **Note**
> Each execution starts a JVM, so this is best suited for tasks that benefit from Camel’s connectors — sending or receiving data from external systems.

Add the following line at the top of the file. The shell runs it with the `camel` command of the Camel CLI on your `PATH`, while Java sees a comment:

```text
///usr/bin/env camel script "$0" "$@" ; exit $?

import org.apache.camel.builder.RouteBuilder;

//Will upper-case the input
public class UpperCase extends RouteBuilder {

    @Override
    public void configure() throws Exception {
        from("stream:in")
                .setBody()
                .simple("${body.toUpperCase()}")
                .to("stream:out");
    }
}
```

Make it executable and use it with pipes:

```bash
chmod +x UpperCase.java
echo "Hello\nWorld" | ./UpperCase.java
```

Output:

```text
HELLO
WORLD
```

Enable logging with `--logging=true` (writes to `~/.camel/camel-script.log`).

### Using stream:in with line vs. raw mode

The [Stream component](../components/4.22.x/stream-component.md) reads from _System in_ in two modes:

-   **line mode** (default): reads single lines. Body is a `String`.
    
-   **raw mode**: reads the entire stream until EOF. Body is a `byte[]`.
    

Use `stream:in?readLine=false` for raw mode.

## Editing code in an IDE

To work on an integration in IDEA, VS Code or Eclipse, with code completion of the Camel classes, export it to a Maven project and open the project in your IDE (see [Export to Maven](camel-jbang-projects.md)):

```bash
$ camel export . --runtime=camel-main --gav=com.foo:acme:1.0-SNAPSHOT --directory=../myproject
```

### Using JBang

If you use [JBang](https://www.jbang.dev/), `jbang edit` sets up a project with the dependencies of a Java source file for your IDE. Declare the dependencies with [JBang `//DEPS` comments](https://www.jbang.dev/documentation/jbang/latest/dependencies.html) in the Java source file:

> **Tip**
> In YAML DSL, use `\#//DEPS` (YAML comment prefix).

> **Note**
> `camel run` also reads these `//DEPS` lines (modeline), but that is deprecated and will be removed in a future release. For `camel run`, declare the dependencies in `application.properties` with `camel.jbang.dependencies=groupId:artifactId:version`, or with `camel run --dep`.

Example `foo.java`:

```java
//DEPS org.apache.camel:camel-bom:4.24.0@pom
//DEPS org.apache.camel:camel-endpointdsl
//DEPS org.apache.camel:camel-http
//DEPS org.apache.camel:camel-stream

// add more dependencies here

import org.apache.camel.builder.endpoint.EndpointRouteBuilder;
import org.apache.camel.component.http.HttpConstants;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class foo extends EndpointRouteBuilder {

    private static final Logger LOG = LoggerFactory.getLogger(foo.class);

    @Override
    public void configure() {
        from(timer("trigger").period(5000).repeatCount(3))
                .to(https("random-data-api.com/api/v2/banks"))
                .process(e -> {
                    // use classes from camel-http dependency in the source code
                    // and have jbang able to generate project with the dependencies ready
                    // to use in your IDE of choice
                    int code = e.getMessage().getHeader(HttpConstants.HTTP_RESPONSE_CODE, int.class);
                    LOG.info("HTTP response code: {}", code);
                })
                .log("Found bank:")
          .to(stream("out"));
    }
}
```

The first `//DEPS` (`@pom`) sets the Camel BOM version; the rest declare individual components.

Open in your IDE:

```bash
$ jbang edit -b foo.java
```

### Editing in the terminal

To edit a Camel file in the terminal, with suggestions and diagnostics, use `camel edit` (provided by the `edit` plugin). For a quick change without suggestions, `camel nano` opens a file in a small editor like GNU nano, which the Camel CLI has built in (press Ctrl+X to exit). It needs an interactive terminal:

```bash
$ camel nano application.properties
```

## Updating dependencies

In a Maven project, `camel dependency update` scans the routes for new Camel components and adds the corresponding dependencies to `pom.xml`:

```bash
$ camel dependency update pom.xml
```

By default the command only adds dependencies: one that the routes no longer need stays in `pom.xml`. Only production code in `src/main` is scanned.

### Keeping the dependencies in step with the routes

With `--scan-routes` the command syncs the Camel dependencies with the routes: it adds the missing ones and removes the Camel dependencies (`org.apache.camel`) that no route uses. Other dependencies are left as they are:

```bash
$ camel dependency update pom.xml --scan-routes
```

With only the `pom.xml` given, the routes are the source files of the Maven project (`src/main/java` and `src/main/resources`). Give route files with the `pom.xml` to scan only those. The core dependencies of the runtime (such as `camel-main` or `camel-spring-boot-starter`), the dependencies of another scope than `compile` (such as `camel-test-junit6` in `test` scope) and the entries of `<dependencyManagement>` are never removed. A new dependency is added after the last Camel dependency of `compile` scope.

This works for the `//DEPS` lines of a Java source file too. `--scan-routes` and `--clean` cannot be used together.

### JBang //DEPS lines

The same command inserts or updates the JBang `//DEPS` lines of a Java source file, so they match the components you use:

```bash
$ camel dependency update foo.java
```

> **Tip**
> Use `--clean` to regenerate the dependency list from scratch.

## Configuring JDBC DataSources

Two approaches for JDBC connection pools:

-   **YAML/XML/Java DSL bean** — add the driver JAR and declare the data source as a bean
    
-   **Spring Boot style** — configure via `spring.datasource.*` in `application.properties` (uses Hikari)
    

### YAML DSL bean

Declare a `DataSource` bean (e.g., for PostgreSQL):

```yaml
- beans:
    - name: PostgresqlDataSource
      properties:
        databaseName: "postgres"
        password: "postgres"
        portNumber: "5432"
        serverName: localhost
        user: postgres
      type: org.postgresql.ds.PGSimpleDataSource
```

Add the JDBC driver JAR: `--dep=org.postgresql:postgresql:42.7.3`

### Spring Boot style data source

> **Note**
> The `spring.datasource.*` configuration is for prototyping and Spring Boot exports only. It is not supported when exporting to Camel Main or Quarkus.

Configure in `application.properties`:

```properties
spring.datasource.url= jdbc:sqlserver://db.example.net:1433;databaseName=test_db
spring.datasource.username=user
spring.datasource.password=password
spring.datasource.driverClassName=com.microsoft.sqlserver.jdbc.SQLServerDriver
```

The `DataSource` is registered as `springDataSource`. To use a custom name:

```properties
spring.datasource.name=myDataSourceNameHere
```

> **Tip**
> Some JDBC drivers are auto-detected. If not, add the JAR with `--dep`.

Configure the Hikari connection pool:

```properties
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.idle-timeout=600000
spring.datasource.hikari.max-lifetime=1800000
spring.datasource.hikari.pool-name=collection-pool
```

Enable Hikari debug logging to see the pool configuration:

```properties
logging.level.com.zaxxer.hikari = DEBUG
```

## Validating routes

Check routes, properties and other source files for mistakes before running them with `camel validate`. See [Validation](camel-jbang-validation.md).