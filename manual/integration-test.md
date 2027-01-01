# Integration Test

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An integration test usually starts a complete Camel application, and verifies how it works with the systems around it: data stores, message brokers and third-party services.

Unit tests and integration tests complement each other. Unit tests check the logic of the routes quickly, in isolation; integration tests check that the application works with the real systems.

For the external systems, use the services of [Camel Test Infra](test-infra.md): they start brokers, databases and cloud services in containers, as JUnit extensions, and from the Camel CLI with `camel infra run`.

> **Tip**
> Name the classes of integration tests with the suffix `IT`, and the classes of unit tests with the suffix `Test`. Maven then runs them in the right phase: the `surefire` plugin runs the unit tests in the `test` phase, and the `failsafe` plugin runs the integration tests in the `integration-test` phase. A test class that matches neither pattern is not run at all.

## Citrus test framework

[Citrus](https://citrusframework.org) is an open source Java test framework focused on integration testing and messaging, and it integrates well with Camel.

A Citrus test prepares the test infrastructure, connects to the services that the Camel application exposes, and verifies the messages it sends, with message validation for many data formats (XML, JSON, YAML, plain text).

See the [Citrus documentation](https://citrusframework.org/citrus/reference/html/) for how to write tests for Camel applications. These sections are a good start for Camel developers and testers:

 
| Name | Description |
| --- | --- |
| [Citrus & Camel routes](https://citrusframework.org/citrus/reference/html/#camel-route-actions) | Start and stop Camel routes as part of the test. |
| [Citrus & Camel test infra](https://citrusframework.org/citrus/reference/html/#camel-infra) | Start and stop Camel test infrastructure services as part of the test. |
| [Citrus & Camel processors](https://citrusframework.org/citrus/reference/html/#camel-processor-support) | Use Camel processor, transformer and data format EIPs in Citrus tests. |
| [Citrus & Camel CLI](https://citrusframework.org/citrus/reference/html/#camel-cli) | Run Camel integrations with the Camel CLI as part of a test. |
> **Tip**
> Citrus integrates with the Camel CLI, so you can write automated tests from the prototyping phase on, without a project. See [Camel CLI testing plugin](camel-jbang-test.md).

The other way around, the [Citrus component](../components/next/citrus-component.md) (`camel-test-citrus`) brings the message validation of Citrus into Camel route tests: a route sends to a `citrus:` endpoint, which validates the message, or replies with a simulated response.

Citrus integrates with Quarkus and Spring Boot, so you can write the tests on top of concepts and libraries you know. Run the tests with JUnit Jupiter, as part of the build or from your IDE.

### Quarkus test support

With Quarkus, you most likely use JUnit Jupiter test classes annotated with `@QuarkusTest` or `@QuarkusIntegrationTest`. You can combine them with Citrus to write automated integration tests for your application.

The following example uses the Citrus Quarkus extension in a Quarkus test:

_Java-only: a Citrus test of a Camel Quarkus application_

```java
@QuarkusTest
@CitrusSupport
public class CamelDemoApplicationIT implements TestActionSupport {

    @BindToRegistry
    private final HttpClient httpClient = HttpEndpoints.http()
                .client()
                .requestUrl("http://localhost:8081")
                .build();

    @BindToRegistry
    private final KafkaEndpoint completed = new KafkaEndpointBuilder()
            .topic("completed")
            .build();

    @CitrusResource
    private TestCaseRunner t;

    @Test
    void shouldVerifyDemoApp() {
        t.given(
            http().client(httpClient)
                    .send()
                    .post("/bookings")
                    .message()
                    .body(Resources.fromClasspath("booking.json"))
        );

        t.when(
            http().client(httpClient)
                    .receive()
                    .response(HttpStatus.OK)
        );

        t.then(
            receive().endpoint(completed)
                .message()
                .body("Booking complete!")
        );
    }
}
```

The Citrus Quarkus extension provides the `@CitrusSupport` annotation. With it, the test can use the Citrus endpoint components and the Citrus Java DSL.

The `@QuarkusTest` annotation starts the Camel application as usual. The test then uses Citrus endpoints to call the HTTP service of the application: it posts the `booking.json` payload to `/bookings`. It expects a `200 OK` response, and an event message on the Kafka topic `completed`, and verifies the content of both.

### Spring Boot test support

Citrus works in Spring Boot tests too, to interact with the Camel routes that the Spring Boot application starts.

The following example uses the Citrus Spring support in a Spring Boot test:

_Java-only: a Citrus test of a Camel Spring Boot application_

```java
@SpringBootTest(classes = CamelDemoApplication.class, webEnvironment = SpringBootTest.WebEnvironment.DEFINED_PORT)
@CitrusSpringSupport
@ContextConfiguration(classes = { CitrusEndpointConfig.class })
public class CamelDemoApplicationIT implements TestActionSupport {

    @Autowired
    private HttpClient httpClient;

    @Autowired
    private KafkaEndpoint completed;

    @CitrusResource
    private TestCaseRunner t;

    @Test
    void shouldVerifyDemoApp() {
        t.given(
            http().client(httpClient)
                    .send()
                    .post("/bookings")
                    .message()
                    .body(Resources.fromClasspath("booking.json"))
        );

        t.when(
            http().client(httpClient)
                    .receive()
                    .response(HttpStatus.OK)
        );

        t.then(
            receive().endpoint(completed)
                .message()
                .body("Booking complete!")
        );
    }
}
```

With the Citrus Spring integration, you declare Citrus endpoints as Spring beans. The `@CitrusSpringSupport` annotation turns it on for the test, which can then use the Citrus endpoint components and the Citrus Java DSL.

The `@SpringBootTest` annotation starts the Camel application as usual. The test then uses the autowired Citrus endpoints to post the `booking.json` payload to `/bookings`, and expects a `200 OK` response and an event message on the Kafka topic `completed`, as in the Quarkus example.

The Spring configuration class `CitrusEndpointConfig` defines the Citrus endpoint beans:

_Java-only: the Citrus endpoints as Spring beans_

```java
@Configuration
@Import(CitrusSpringConfig.class)
public class CitrusEndpointConfig {

    @Bean
    public HttpClient httpClient() {
        return http().client()
                .requestUrl("http://localhost:8080")
                .build();
    }

    @Bean
    public KafkaEndpoint completed() {
        return kafka()
            .topic("completed")
            .build();
    }
}
```