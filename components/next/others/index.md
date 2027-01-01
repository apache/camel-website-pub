# Other Components Index

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Index of other Camel components.

# Miscellaneous Components

Number of Miscellaneous Components: 76 in 76 JAR artifacts (7 deprecated)

  
| Component | Description | Status |
| --- | --- | --- |
| [AI Observability](ai-observability.md) `camel-ai-observability` | GenAI observability support for Camel AI components (OpenTelemetry and Micrometer) (AI) | Preview, since 4.23 |
| [Attachments](attachments.md) `camel-attachments` | Attachments (Jakarta Activation DataHandler) on Camel messages, as used by the mail, CXF and HTTP components, and the attachment functions of the simple language (Core) | Stable, since 3.0 |
| [Azure Schema Registry](azure-schema-registry.md) `camel-azure-schema-registry` | TokenCredential with a no-argument constructor that delegates to the DefaultAzureCredential of Azure Identity, so the Azure Schema Registry serializers can be given it by class name (Core) | Stable, deprecated, since 4.2 |
| [Chaos](chaos.md) `camel-chaos` | Turn on faults in a running Camel application during development, and report how the routes cope (Tooling, Testing) | Preview, since 4.24 |
| [CLI Connector](cli-connector.md) `camel-cli-connector` | Let the Camel CLI see and manage the running application (status, start and stop routes, send messages, trace, debug) through files in ~/.camel or a WebSocket (Tooling) | Stable, since 3.19 |
| [CLI Debug](cli-debug.md) `camel-cli-debug` | Turn on the Camel debugger at startup and wait for the Camel CLI to attach with camel debug --remote-attach, for development only (Tooling) | Stable, since 4.17 |
| [Cloudevents](cloudevents.md) `camel-cloudevents` | Data type transformers that turn the CloudEvent headers of a Camel message into CloudEvents HTTP binding headers or a CloudEvents JSON event (specification 1.0) (Cloud, Messaging) | Stable, since 3.15 |
| [CXF Platform HTTP](cxf-platform-http.md) `camel-cxf-platform-http` | Serve the SOAP services of cxf consumers on the platform-http server (Vert.x) in Camel Main and Camel JBang (SOAP, Web Service, HTTP) | Preview, since 4.24 |
| [CXF Transport](cxf-transport.md) `camel-cxf-transport` | Camel Transport for Apache CXF (SOAP, Web Service) | Stable, since 2.8 |
| [Debug](debug.md) `camel-debug` | Turn on the Camel debugger at startup and expose it over JMX, so IDEs such as IntelliJ IDEA, Eclipse and VS Code can debug routes, for development only (Tooling) | Stable, since 3.15 |
| [Diagram](diagram.md) `camel-diagram` | Render routes as diagrams, as PNG images or ASCII art text, for the Camel API, the Camel CLI and a developer console (Tooling) | Stable, since 4.21 |
| [DSL Modeline](dsl-modeline.md) `camel-dsl-modeline` | Read the JBang //DEPS comment lines of route source files, so the Camel CLI adds these dependencies when it runs the routes (DSL) | Stable, deprecated, since 3.16 |
| [Jandex](jandex.md) `camel-jandex` | Classpath scanning that reads the META-INF/jandex.idx index of the JARs to find annotated classes and subclasses, instead of scanning the JARs (Core) | Stable, since 4.12 |
| [Jasypt](jasypt.md) `camel-jasypt` | Decrypt property values encrypted with Jasypt, written as ENC(…​), when Camel resolves property placeholders (Security) | Stable, since 2.5 |
| [Java DSL (runtime compiled)](java-joor-dsl.md) `camel-java-joor-dsl` | Compile Java DSL route files (.java) at runtime with jOOR and load their routes (DSL) | Stable, since 3.9 |
| [Jaxb XML Dsl](java-xml-jaxb-dsl.md) `camel-xml-jaxb-dsl` | Load routes, route templates and REST DSL from XML files (.xml, .camel.xml) with JAXB, slower than the parser of camel-xml-io-dsl (DSL, XML) | Stable, since 3.9 |
| [JFR](jfr.md) `camel-jfr` | Diagnose Camel applications with Java Flight Recorder (Monitoring) | Stable, since 3.8 |
| [Jsoup](jsoup.md) `camel-jsoup` | Functions of the simple language to clean, parse and decode HTML with jsoup (htmlClean, htmlParse, htmlDecode) (Transformation) | Stable, since 4.21 |
| [JTA](jta.md) `camel-jta` | Base JtaTransactionPolicy and JTA transaction error handler for transacted routes that use a JTA TransactionManager (Database) | Stable, since 3.4 |
| [Kamelet Main](kamelet-main.md) `camel-kamelet-main` | Main class that the Camel CLI uses to run routes and Kamelets from source files, downloading the dependencies they need at startup (JBang) | Preview, since 3.11 |
| [Kamelet Main Support](kamelet-main-support.md) `camel-kamelet-main-support` | Stub beans, data formats, languages, transformers and EIPs that Kamelet Main uses when the Camel CLI runs or transforms routes without their real dependencies (JBang) | Preview, since 4.19 |
| [LangChain4j Chunker](langchain4j-chunker.md) `camel-langchain4j-chunker` | Chunk a text or a document (such as a PDF or an Office file) into segments for embedding and retrieval-augmented generation (RAG), with the document splitters and parsers of LangChain4j (AI) | Preview, since 4.25 |
| [LangChain4j Content Retriever](langchain4j-content-retriever.md) `camel-langchain4j-core` | Use Camel routes as LangChain4j content retrievers for retrieval-augmented generation (AI) | Preview, since 4.24 |
| [LangChain4j Tokenizer](langchain4j-tokenizer.md) `camel-langchain4j-tokenizer` | Deprecated: use camel-langchain4j-chunker, which now contains the Tokenizer EIP implementation, and its Chunk EIP (AI) | Preview, deprecated, since 4.8 |
| [LRA](lra.md) `camel-lra` | Run the Saga EIP with a MicroProfile LRA (Long Running Actions) coordinator (Microservice) | Stable, since 2.21 |
| [Mail Microsoft Oauth](mail-microsoft-oauth.md) `camel-mail-microsoft-oauth` | Camel Mail OAuth2 Authenticator for Microsoft Exchange Online (Mail, Security, Cloud) | Stable, since 3.18.4 |
| [Main](main.md) `camel-main` | Run Camel standalone from a Java main class, configured with camel.main.\* and other options in application.properties (Core) | Stable, since 3.0 |
| [MCP Server](mcp-server.md) `camel-mcp-server` | Expose ai-tool routes as MCP tools, ai-resource routes as MCP resources and ai-prompt routes as MCP prompts (AI) | Preview, since 4.22 |
| [MDC Logging](mdc.md) `camel-mdc` | Put the exchange, message, route, context and correlation ids, and chosen headers and exchange properties, into the logging MDC (Mapped Diagnostic Context) while Camel processes an exchange (Logging) | Preview, since 4.15 |
| [Micrometer Observability](observation.md) `camel-observation` | Create Micrometer Observations for the messages that Camel routes receive and send, for tracing or metrics through the ObservationRegistry (Monitoring, Microservice) | Stable, deprecated, since 3.21 |
| [Micrometer Observability 2](micrometer-observability.md) `camel-micrometer-observability` | Trace Camel routes with Micrometer Tracing and Micrometer Observation, as an implementation of camel-telemetry (Monitoring, Microservice) | Preview, since 4.15 |
| [Micrometer Prometheus](micrometer-prometheus.md) `camel-micrometer-prometheus` | Serve the Micrometer metrics of Camel and the JVM in Prometheus format on the management HTTP server of Camel Main (default path /observe/metrics) (Monitoring, Cloud) | Stable, since 4.3 |
| [Microprofile Config](microprofile-config.md) `camel-microprofile-config` | Bridging Eclipse MicroProfile Config with Camel properties (Microservice) | Stable, since 3.0 |
| [Microprofile Fault Tolerance](microprofile-fault-tolerance.md) `camel-microprofile-fault-tolerance` | Circuit Breaker EIP using MicroProfile Fault Tolerance (EIP, Microservice) | Stable, since 3.3 |
| [Microprofile Health](microprofile-health.md) `camel-microprofile-health` | Expose Camel health checks via MicroProfile Health (Microservice) | Stable, since 3.0 |
| [Oauth](oauth.md) `camel-oauth` | Processors that authenticate requests and clients with OAuth 2.0 and OpenID Connect (authorization code, client credentials, bearer token) against an identity provider such as Keycloak (Security, HTTP) | Preview, since 4.12 |
| [Observability Services](observability-services.md) `camel-observability-services` | Turn on health checks, Prometheus metrics and OpenTelemetry tracing with preset settings, served on the management port (default 9876) at /observe/health and /observe/metrics (Monitoring) | Stable, since 4.9 |
| [Openapi Java](openapi-java.md) `camel-openapi-java` | Generate the OpenAPI 3 specification of the Rest DSL services and serve it at the api context path of the Rest DSL (REST, API) | Stable, since 3.1 |
| [Openapi Validator](openapi-validator.md) `camel-openapi-validator` | Validate the requests and responses of Rest DSL services against the OpenAPI specification with the Atlassian Swagger Request Validator (REST, API) | Stable, since 4.7 |
| [OpenTelemetry](opentelemetry.md) `camel-opentelemetry` | Distributed tracing using OpenTelemetry (Monitoring, Microservice) | Stable, deprecated, since 3.5 |
| [Opentelemetry2](opentelemetry2.md) `camel-opentelemetry2` | Trace Camel routes, processors and endpoint calls with OpenTelemetry, as an implementation of camel-telemetry (Monitoring, Microservice) | Stable, since 4.11 |
| [Platform HTTP Jolokia](platform-http-jolokia.md) `camel-platform-http-jolokia` | Serve Jolokia (JMX over HTTP) on the management HTTP server of Camel Main (default path /observe/jolokia) (HTTP, Monitoring) | Stable, since 4.5 |
| [Platform Http Main](platform-http-main.md) `camel-platform-http-main` | Embedded HTTP server (Vert.x) for Camel Main that serves the platform-http and Rest DSL routes, and the health, metrics and developer console endpoints on the management server (HTTP) | Stable, since 4.0 |
| [Platform Http Vertx](platform-http-vertx.md) `camel-platform-http-vertx` | Implementation of the Platform HTTP Engine based on Vert.x Web (HTTP) | Stable, since 3.2 |
| [Protobuf Schema](protobuf-schema.md) `camel-protobuf-schema` | Protobuf schemas as .proto text for the protobuf data format, without generated classes (Data Format, Transformation) | Preview, since 4.24 |
| [Reactor](reactor.md) `camel-reactor` | Reactor based back-end for Camel’s reactive streams component (Reactive, Streams) | Stable, since 2.20 |
| [Redis](redis.md) `camel-redis` | Aggregation repository and key-value repository that store their data in Redis with the Redisson client (Database) | Stable, since 3.5 |
| [Resilience4j](resilience4j.md) `camel-resilience4j` | Circuit Breaker EIP using Resilience4j (EIP, Microservice) | Stable, since 3.0 |
| [Resilience4j Micrometer](resilience4j-micrometer.md) `camel-resilience4j-micrometer` | Publish the metrics of the Resilience4j circuit breakers, time limiters and bulkheads of the Circuit Breaker EIP to Micrometer (EIP, Microservice) | Stable, since 4.15 |
| [Resourceresolver Github](resourceresolver-github.md) `camel-resourceresolver-github` | Resource resolver to load files from GitHub (Core) | Stable, since 3.11 |
| [RxJava](rxjava.md) `camel-rxjava` | RxJava based back-end for Camel’s reactive streams component (Reactive, Streams) | Stable, since 2.22 |
| [Sanitizer](sanitizer.md) `camel-sanitizer` | Check during development and tests that the processors of the routes keep the contract of AsyncProcessor and that the commits of the consumers run exactly once, and report where they break it (Tooling, Testing) | Preview, since 4.24 |
| [Semantic Micrometer](semantic-micrometer.md) `camel-semantic-micrometer` | Export semantic assessments and expert measurements with Micrometer (AI, Monitoring) | Preview, since 4.24 |
| [Semantic OpenAI](semantic-openai.md) `camel-semantic-openai` | Assess text and images with typed OpenAI Decisions through Semantic experts (AI) | Preview, since 4.24 |
| [Semantic TypeSafe AI](semantic-typesafe-ai.md) `camel-semantic-typesafe-ai` | Semantic expert using the TypeSafe AI decision API (AI) | Preview, since 4.24 |
| [Semantic Wolf Defender](semantic-wolf-defender.md) `camel-semantic-wolf-defender` | Detect prompt injection in text using local Wolf-Defender inference (AI) | Preview, since 4.23 |
| [Shiro](shiro.md) `camel-shiro` | Authenticate and authorize the messages of a route with Apache Shiro, with a route policy that reads the username and password from message headers or a security token (Security) | Stable, since 2.5 |
| [Spring Cloud Config](spring-cloud-config.md) `camel-spring-cloud-config` | Resolve property placeholders from a Spring Cloud Config server (spring-config: prefix), and reload the CamelContext when the values change (Spring, Cloud) | Stable, since 4.12 |
| [Spring Main](spring-main.md) `camel-spring-main` | Run Camel from a main class with classic Spring XML files (not Spring Boot) (Spring) | Stable, since 3.2 |
| [Spring Security](spring-security.md) `camel-spring-security` | Role-based authorization of routes with Spring Security, with a policy that lets only a principal with the required authority run the route (Security, Spring) | Stable, since 2.3 |
| [Spring XML](spring-xml.md) `camel-spring-xml` | XML DSL inside Spring XML files: the camelContext element and the Camel factory beans in a beans file (Spring) | Stable, since 3.9 |
| [Springdoc](springdoc.md) `openapi-java` | Springdoc Swagger UI for openapi-java in spring boot (HTTP, REST, Spring) | since 3.14 |
| [Telemetry](telemetry.md) `camel-telemetry` | Common tracing API of camel-opentelemetry2, camel-micrometer-observability and camel-telemetry-dev, not used directly (Monitoring, Microservice) | Preview, since 4.11 |
| [Telemetry Dev](telemetry-dev.md) `camel-telemetry-dev` | Write the traces of Camel routes to the application log, in default, tree or JSON format, to check tracing during development (Monitoring, Microservice) | Preview, deprecated, since 4.11 |
| [Test DST](test-dst.md) `camel-test-dst` | Deterministic simulation testing for Camel consumers: seeded virtual-time scheduler, fault injection, invariants and seed replay (Testing, Java) | Preview, since 4.24 |
| [Test JUnit5](test-junit5.md) `camel-test-junit5` | Camel unit testing with JUnit 5 (Testing, Java) | Stable, since 3.0 |
| [Test JUnit6](test-junit6.md) `camel-test-junit6` | Camel unit testing with JUnit 6 (Testing, Java) | Stable, since 4.17 |
| [Test Main JUnit5](test-main-junit5.md) `camel-test-main-junit5` | Camel unit testing with Main and JUnit 5 (Testing, Java) | Stable, since 3.16 |
| [Test Main JUnit6](test-main-junit6.md) `camel-test-main-junit6` | Camel unit testing with Main and JUnit 6 (Testing, Java) | Stable, since 4.17 |
| [Test Spring JUnit5](test-spring-junit5.md) `camel-test-spring-junit5` | Camel unit testing with Spring and JUnit 5 (Testing, Java, Spring) | Stable, since 3.0 |
| [Test Spring JUnit6](test-spring-junit6.md) `camel-test-spring-junit6` | Camel unit testing with Spring and JUnit 6 (Testing, Java, Spring) | Stable, since 4.17 |
| [Tracing](tracing.md) `camel-tracing` | Common tracing API of camel-opentelemetry and camel-observation, not used directly (Monitoring, Microservice) | Stable, deprecated, since 3.5 |
| [Undertow Spring Security](undertow-spring-security.md) `camel-undertow-spring-security` | Secure the consumers of the undertow component with Spring Security bearer tokens, with Keycloak role mapping (Security) | Stable, since 3.3 |
| [Write Ahead Log Strategy for Resume API](wal.md) `camel-wal` | Resume strategy that keeps the records in processing and processed in a local write-ahead log, wrapping another resume strategy (Java) | Stable, since 3.20 |
| [XML Io Dsl](java-xml-io-dsl.md) `camel-xml-io-dsl` | Load routes, route templates, REST DSL and beans from XML files (.xml, .camel.xml) with a fast parser generated for the Camel model (DSL, XML) | Stable, since 3.9 |
| [YAML DSL](yaml-dsl.md) `camel-yaml-dsl` | Load routes, route templates, REST DSL and beans from YAML files (.yaml, .camel.yaml), and Kamelets from .kamelet.yaml files (DSL) | Stable, since 3.9 |