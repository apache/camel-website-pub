# Camel CLI - Testing Plugin

Write and run automated tests for Camel integrations using the [Citrus](https://citrusframework.org/) test framework.

The `camel test` commands are provided by the `test` plugin. The Camel CLI installer has it built in, and a Camel CLI installed with JBang adds it the first time you run `camel test`. To add it ahead of time:

```bash
camel plugin add test
```

> **Tip**
> Run `camel test --help` to see all available subcommands.

## Initialize tests

Create a test file as a starting point:

```bash
camel test init orders.citrus.it.yaml
```

The test is created as `test/orders.citrus.it.yaml`: tests go in a `test` folder, apart from the routes.

The end of the file name says that the file is a test, and in which language: `orders.citrus.it.yaml` (YAML), `orders.citrus.it.xml` (XML), `OrdersIT.java` (Java) or `orders.feature` (Cucumber). `camel test run` only runs a file whose name ends like that.

## Run tests

Run a test from the project folder. It runs with JUnit Jupiter, and needs no project setup:

```bash
camel test run test/orders.citrus.it.yaml
```

`camel run` does not run a test: `camel run test/orders.citrus.it.yaml` exits with code `2` and says to use `camel test run`, and a test given with routes is skipped. A test usually starts the integration itself, see [Running the Camel integration](#_running_the_camel_integration).

When a test fails, the last line of the output says why, so there is no need to read the whole log of the run: the test, the action that failed with its error, and the first cause of that error:

```text
First failure: orders-test: camel:cli:verify failed: ActionTimeoutException: Action timeout after 120000 milliseconds. (caused by CitrusRuntimeException: Failed to verify Camel integration 'orders' - has not printed message 'Started orders' after 60 attempts)
```

With `--json` the command prints only the result as JSON, for scripts and AI agents. The output of the run goes to the log file `.citrus-jbang/test-run.log`, which the JSON names. The exit code is the same as without `--json`:

```bash
camel test run test/orders.citrus.it.yaml --json
```

```json
{
  "status": "failed",
  "exitCode": 1,
  "tests": 1,
  "passes": 0,
  "failures": 1,
  "skips": 0,
  "durationMillis": 7054,
  "firstFailure": "First failure: orders-api-test: openapi:receive-response failed: ValidationException: ...",
  "results": [
    {
      "name": "orders-api-test",
      "status": "failed",
      "durationMillis": 5223,
      "action": "openapi:receive-response",
      "error": "ValidationException: OpenApi response validation failed for operation: GET_/orders/{id} (getOrder) ERROR - No response body is expected but one was found.: []"
    }
  ],
  "log": "/home/me/orders/.citrus-jbang/test-run.log"
}
```

The `status` is `passed`, `failed` (a test failed), or `error` when no test ran, such as for a test file that does not exist: then `error` says why.

## Project export

When you export a project, the test plugin automatically includes test resources as test-scoped Maven dependencies in `src/test/java` and `src/test/resources`:

```bash
camel export route.yaml --dir my-export --runtime quarkus
cd my-export
./mvnw verify
```

> **Tip**
> The export creates a JUnit Jupiter test class in `src/test/java` that you can also run from your IDE.

## Dependency management

Basic Citrus dependencies are included out of the box. Additional Citrus modules (e.g. `citrus-sql`, `citrus-kafka`) and Camel test infrastructure dependencies (e.g. `camel-test-infra-kafka`) are auto-detected from YAML, XML and Groovy test sources during project export.

For Java test sources or dependencies that cannot be auto-detected, add them in a `jbang.properties` file next to the test source:

jbang.properties

```properties
run.deps=org.citrusframework:citrus-camel:4.7.0,\
org.citrusframework:citrus-kafka:4.7.0,\
org.citrusframework:citrus-testcontainers:4.7.0,\
org.apache.camel:camel-endpointdsl:4.13.0,\
org.apache.camel:camel-aws2-s3:4.13.0

run.D=citrus.camel.jbang.dump.integration.output=true
```

> **Tip**
> Dependencies from `jbang.properties` and auto-detected dependencies are both added as test-scoped dependencies during project export.

## Writing tests with Citrus

The test plugin uses [Citrus](https://citrusframework.org/) as the underlying test framework. A typical test:

1.  Starts infrastructure (Kafka, database, etc.)
    
2.  Launches the Camel integration with test configuration
    
3.  Sends messages to trigger route logic
    
4.  Verifies the outcome
    

For full details, see the [Citrus documentation](https://citrusframework.org/citrus/reference/html/).

### Using infrastructure services

Start Camel infra services or Testcontainers as part of the test:

```yaml
actions:
  - camel:
      infra:
        run:
          service: postgres
  - testcontainers:
      start:
        kafka: {}
```

Connection settings are exposed as test variables (`CITRUS_CAMEL_INFRA_SERVICE_<NAME>_<PROP>` or `CITRUS_TESTCONTAINERS_<NAME>_<PROP>`) for use in `application.properties`:

```properties
camel.database.url=${CITRUS_CAMEL_INFRA_POSTGRES_SERVICE_ADDRESS}
camel.kafka.bootstrapServers=${CITRUS_TESTCONTAINERS_KAFKA_BOOTSTRAP_SERVERS}
```

See [Camel infra](https://citrusframework.org/citrus/reference/html/#camel-infra) and [Testcontainers](https://citrusframework.org/citrus/reference/html/#testcontainers) in the Citrus docs.

### Running the Camel integration

Launch a Camel integration as a separate process with test-specific configuration:

```yaml
actions:
  - camel:
      cli:
        run:
          integration:
            file: "../route.yaml"
            systemProperties:
              file: "application.test.properties"
```

> **Tip**
> The path uses `../` because tests are in the `test` subfolder.

See [Camel CLI support in Citrus](https://citrusframework.org/citrus/reference/html/#apache-camel).

### Sending and receiving messages

Citrus supports Kafka, HTTP, SOAP, FTP, JMS, and many more transports:

Send to Kafka

```yaml
actions:
  - send:
      endpoint: "kafka:bookings"
      message:
        body:
          data: |
            { "client": "camel-batch", "product": "Orange", "amount": 200, "price": 1.0, "status": "APPROVAL_REQUIRED" }
        headers:
          - name: "citrus_kafka_messageKey"
            value: "bookings.csv_0"
```

Verify received message

```yaml
actions:
  - receive:
      endpoint: "kafka:reports"
      message:
        body:
          data: |
            { "bookings": { "completed": 1, "errors": 0 } }
```

You can also use any Camel endpoint URI directly (e.g., `camel:aws2-s3:my-bucket?amazonS3Client=#s3Client`). Bean references (`#beanName`) and Citrus test variables work in endpoint URIs.

See [send/receive actions](https://citrusframework.org/citrus/reference/html/#actions-send) and [message endpoints](https://citrusframework.org/citrus/reference/html/#endpoints) in the Citrus docs.