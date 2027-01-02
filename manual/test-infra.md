# Test Infrastructure

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Test a route with the real system: a broker, a database or a cloud service. The `camel-test-infra-*` modules start it for your test, most of them in a container with [Testcontainers](https://testcontainers.com/), and stop it afterwards. There are modules for more than 70 systems. You need Docker or Podman.

## Example

This test sends an order to a Kafka topic, and receives it. JUnit starts Kafka before the test:

_Java-only: a JUnit test with a Kafka broker in a container_

```java
package com.example;

import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.component.mock.MockEndpoint;
import org.apache.camel.test.infra.kafka.services.KafkaService;
import org.apache.camel.test.infra.kafka.services.KafkaServiceFactory;
import org.apache.camel.test.junit6.CamelTestSupport;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.RegisterExtension;

class OrderKafkaTest extends CamelTestSupport {

    @RegisterExtension
    static KafkaService kafka = KafkaServiceFactory.createSingletonService();

    @Override
    protected RouteBuilder createRouteBuilder() {
        return new RouteBuilder() {
            @Override
            public void configure() {
                from("direct:orders")
                    .to("kafka:orders?brokers={{kafka.bootstrap.servers}}");

                from("kafka:orders?brokers={{kafka.bootstrap.servers}}&groupId=test&autoOffsetReset=earliest")
                    .to("mock:received");
            }
        };
    }

    @Test
    void orderIsReceived() throws Exception {
        MockEndpoint mock = getMockEndpoint("mock:received");
        mock.expectedBodiesReceived("ORD-1001");

        template.sendBody("direct:orders", "ORD-1001");

        mock.assertIsSatisfied();
    }
}
```

It needs the module of the service, and the [test module of Camel](../components/4.22.x/others/test-junit6.md):

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-test-infra-kafka</artifactId>
    <version>${camel.version}</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-test-junit6</artifactId>
    <version>${camel.version}</version>
    <scope>test</scope>
</dependency>
```

For another system, take its module. The names are always the same: `camel-test-infra-postgres` has a `PostgresServiceFactory`, which gives a `PostgresService`. See the [list of the modules](https://github.com/apache/camel/tree/main/test-infra).

## Connect the Route to the Service

The service has another port for each run. You get it in two ways:

  
|  | How | Use it for |
| --- | --- | --- |
| A property | The service sets system properties when it starts, such as `kafka.bootstrap.servers`. Camel finds them as [property placeholders](using-propertyplaceholder.md), as in the example. | Endpoint options in the route |
| A method | The service has methods, such as `kafka.getBootstrapServers()`. | Java code, such as the setup of a component or a `DataSource` |

The names of the properties are in the `...Properties` class of the module, such as `KafkaProperties`.

To keep the endpoints of your real routes as they are, set the option on the component instead:

_Java-only: set the brokers of the Kafka component for the test_

```java
@Override
protected CamelContext createCamelContext() throws Exception {
    CamelContext context = super.createCamelContext();
    context.getComponent("kafka", KafkaComponent.class)
            .getConfiguration().setBrokers(kafka.getBootstrapServers());
    return context;
}
```

## One Service for All Tests

Most service factories have a `createSingletonService()` method that returns one instance for the whole JVM. This is the **recommended** approach for integration tests: the container (or embedded service) starts once per JVM, and all test classes reuse it, instead of starting a new container for each test class.

-   **Faster test execution**: containers start once and are reused, which avoids repeated startup overhead.
    
-   **Parallel test support**: when tests run in parallel (for example with [mvnd](https://github.com/apache/maven-mvnd)), singletons keep several test classes from starting conflicting containers.
    
-   **Lower resource usage**: one container serves all test classes.
    

The singleton is created lazily, and a JVM shutdown hook stops the container when the JVM exits. The calls to `shutdown()` from the JUnit lifecycle do nothing on a singleton, so the service stays alive across test classes.

> **Warning**
> Test classes share the state of a singleton service. Use unique topic or queue names per test class (a random suffix or a UUID), or clean up the data between tests, so the tests do not interfere with each other.

Use `createService()` only when a test needs its own service instance, for example when it reconfigures the container in a way that would break other tests.

### Start Order

When you combine several test infra modules, they may have to start in a given order, for example the broker before the `CamelContext`. Use JUnit’s `@Order` annotation:

_Java-only: controlling execution order of test extensions_

```java
@Order(1)
@RegisterExtension
protected static KafkaService service = KafkaServiceFactory.createSingletonService();

@Order(2)
@RegisterExtension
protected static CamelContextExtension contextExtension = new DefaultCamelContextExtension();
```

## Use Another Instance

The system property `<name>.instance.type` selects what the test uses, without a change of the code:

 
| Value, for Kafka | The test uses |
| --- | --- |
| `local-kafka-container` | A container with Apache Kafka. This is the default. |
| `local-redpanda-container`, `local-strimzi-container`, `local-confluent-container` | A container with this product |
| `remote` | A broker that runs already, at the address in `kafka.bootstrap.servers` |

With `remote`, the tests start faster, as the container keeps running between them. For example, start the broker with the Camel CLI:

```bash
camel infra run kafka --background
mvn test -Dkafka.instance.type=remote -Dkafka.bootstrap.servers=localhost:9092
```

The topics and the data of the last run are still there then, so use new names in each test, or delete the data.

A test can also have its own implementations, with the builder of the factory:

_Java-only: creating a test service with the builder of the factory_

```java
@RegisterExtension
static KafkaService kafka = KafkaServiceFactory
    .builder()
        // -Dkafka.instance.type=local-kafka-container (the default)
        .addLocalMapping(MyTest::createKafka)
        // -Dkafka.instance.type=local-mykafka
        .addMapping("local-mykafka", MyTest::createMyKafka)
    .build();
```

## Running services from the Camel CLI

The same services run from the command line, for development and manual testing, with `camel infra`:

```bash
camel infra list                  # the services you can run
camel infra run kafka             # start a service, and print its connection details as JSON
camel infra run kafka redpanda    # start another implementation of the service
camel infra ps                    # the services that run
camel infra stop kafka            # stop a service
```

`camel infra run --background` starts the service detached from the terminal. See [Camel CLI - Dev Services](camel-jbang-dev-services.md) for the details, and [camel infra](jbang-commands/camel-jbang-infra.md) for all the options.

> **Tip**
> The list of services, with their aliases, implementations and versions, is what `camel infra list` shows. It is also in the Camel catalog, as `test-infra/metadata.json`.

## Container runtime support

Most services run in containers, so they need a container runtime. The services have been written and tested with:

-   Docker
    
-   [Podman](https://podman.io/)
    

### Podman support

Podman must be installed and configured to behave like Docker (short name resolution, resolving the `docker.io` registry, and so on). Then the only requirement is to export the `DOCKER_HOST` variable before running the tests.

#### Linux

On most systems the command looks like this:

```bash
export DOCKER_HOST=unix:///run/user/$UID/podman/podman.sock
```

#### macOS and Windows

Running the test infra with Podman on macOS and Windows works in many cases, but needs additional steps and has a few issues. It is not recommended at this time.

## Writing a new test infrastructure module

> **Note**
> This section is for Camel maintainers who write new test infra modules. End users can skip it.

The service classes (such as `JMSService` or `JDBCService`) hide both the type of the service (for example Kafka or Strimzi) and its location (remote, local container, embedded). So the same test can run against a remote JMS broker or a local broker in a container. This also makes it easier to hit edge cases and try other operating conditions, such as higher latency or slow backends.

When Testcontainers has no module for a service, the test infra can use an official image of the service. Its license must be compatible with the Apache License 2.0. When there is no official image, provide a Dockerfile to build it, and keep the image small and its resource usage low.

The container image goes in a file named `container.properties`, with the fully qualified name of the image:

```properties
opensearch.container=mirror.gcr.io/opensearchproject/opensearch:2.18.0
opensearch.container.ppc64le=icr.io/ppc64le-oss/opensearch-ppc64le:2.12.0
```

The keys follow the pattern `<name>.container`. Add the architecture (the value of the `os.arch` system property) to the key to use another image on that architecture:

-   `aarch64`: Arm
    
-   `s390x`: s390x (Linux on mainframe)
    
-   `ppc64le`: 64-bit little-endian Power
    

A system property with the same key overrides the value of the file.

> **Tip**
> Avoid images from Docker Hub; prefer `mirror.gcr.io` or `quay.io`. The image should be available for `amd64`, `ppc64le` and `s390x`, sometimes from another registry (such as `icr.io`). Otherwise disable the tests on those architectures with the `skipITs.ppc64le` and `skipITs.s390x` Maven properties.

A service can also be embedded when needed, although this usually means more code and more maintenance.

> **Note**
> Support for embedded services may be removed in future versions.

### Recommended structure

All classes (service interfaces, container implementations, JUnit extensions and service factories) go in `src/main`, so the modules are regular JAR dependencies, without `test-jar` packaging.

The infrastructure service is an interface named after the service, which extends [`InfrastructureService`](https://github.com/apache/camel/blob/main/test-infra/camel-test-infra-common/src/main/java/org/apache/camel/test/infra/common/services/InfrastructureService.java). Its implementations are annotated with `@InfraService` (with a description and the aliases), so that `camel infra` can run them and the build lists them in the catalog.

Ideally, there are two implementations of the service: one for a remote instance (if applicable) and one for the container:

```text
              MyService
                 / \
                /   \
               /     \
 MyRemoteService    MyContainerService
```

A service factory creates the service from runtime parameters and the constraints of the test. When a service offers several types or locations, select them with system properties (`-D<property.name>=<value>`): `<name>.instance.type` for the type, and `<name>.<parameter>` for other parameters. More complex services can use the builder of the factory.

The [`TestService`](https://github.com/apache/camel/blob/main/test-infra/camel-test-infra-common/src/main/java/org/apache/camel/test/infra/common/services/TestService.java) interface ties the service to the JUnit lifecycle. It implements the JUnit `BeforeAllCallback` and `AfterAllCallback` extensions, which keep the service running for a whole test class, so tests run faster and use fewer resources. Prefer them over the per-test callbacks whenever possible.

> **Note**
> According to the [JUnit 6 extension](https://docs.junit.org/6.0.3/extensions/registering-extensions.html#registration-programmatic) model, when a service is initialized depends on whether its field in the test class is static. So the code must make no assumption about when it is initialized.

### Registering properties

Every service registers the properties that give access to it with `System.setProperty`, in its `registerProperties` method, while it initializes. Tests that use Spring resolve these properties in their XML files.

_Java-only: registering service properties for test infrastructure_

```java
public void registerProperties() {
    // MyServiceProperties.MY_SERVICE_HOST is a string with value "my.service.host"
    System.setProperty(MyServiceProperties.MY_SERVICE_HOST, container.getHost());

    // MyServiceProperties.MY_SERVICE_PORT is a string with value "my.service.port"
    System.setProperty(MyServiceProperties.MY_SERVICE_PORT, String.valueOf(container.getServicePort()));

    // MyServiceProperties.MY_SERVICE_ADDRESS is a string with value "my.service.address"
    System.setProperty(MyServiceProperties.MY_SERVICE_ADDRESS, getServiceAddress());
}

public void initialize() {
    LOG.info("Trying to start the MyService container");
    container.start();

    registerProperties();
    LOG.info("MyService instance running at {}", getServiceAddress());
}
```

Camel routes and Spring XML files then refer to them as `{{my.service.host}}`, `{{my.service.port}}` and `{{my.service.address}}`.

### Packaging

The test infra modules are packaged as regular JAR artifacts. The [parent pom](https://github.com/apache/camel/blob/main/test-infra/camel-test-infra-parent) has everything needed to package them.

## Known issues and tips

### Multi-architecture support

Some services have no image for all architectures. In that case:

1.  use an alternative image from a reputable source that has an image for that architecture,
    
2.  or write a `Dockerfile` and build your own image, if the system is available on that architecture,
    
3.  or disable the tests on that architecture.