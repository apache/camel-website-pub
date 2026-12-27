# Other Components Index

Index of other Camel components.

# Miscellaneous Components

Number of Miscellaneous Components: 125 in 77 JAR artifacts (7 deprecated)

    
| Component | Artifact | Support Level | Since | Description |
| --- | --- | --- | --- | --- |
| [A2A - Consumer Guide](a2a-consumer.md) |  |  |  |  |
| [A2A - Producer Guide](a2a-producer.md) |  |  |  |  |
| [AI Observability](ai-observability.md) | camel-ai-observability | Preview | 4.23 | GenAI observability support for Camel AI components (OpenTelemetry and Micrometer) |
| [Attachments](attachments.md) | camel-attachments | Stable | 3.0 | Attachments (Jakarta Activation DataHandler) on Camel messages, as used by the mail, CXF and HTTP components, and the attachment functions of the simple language |
| [AWS Bedrock - Examples](aws-bedrock-examples.md) |  |  |  |  |
| [AWS Bedrock - Supported Models](aws-bedrock-models.md) |  |  |  | The models the Camel AWS Bedrock component supports (Amazon Titan, AI21 Jurassic-2 and Anthropic Claude), with the JSON schema of each request. |
| [AWS S3 - Consumer Examples](aws2-s3-consumer-examples.md) |  |  |  |  |
| [AWS S3 - Producer Operations](aws2-s3-producer-operations.md) |  |  |  |  |
| [AWS S3 - Streaming Upload](aws2-s3-streaming.md) |  |  |  |  |
| [Azure Schema Registry](azure-schema-registry.md) | camel-azure-schema-registry | Stable-deprecated | 4.2 | TokenCredential with a no-argument constructor that delegates to the DefaultAzureCredential of Azure Identity, so the Azure Schema Registry serializers can be given it by class name |
| [Azure Storage Blob - Consumer Examples](azure-storage-blob-consumer.md) |  |  |  |  |
| [Azure Storage Blob - Producer Operations](azure-storage-blob-operations.md) |  |  |  |  |
| [Camel YAML DSL Validator Maven Plugin](camel-yaml-dsl-validator-maven-plugin.md) |  |  |  |  |
| [Chaos](chaos.md) | camel-chaos | Preview | 4.24 | Turn on faults in a running Camel application during development, and report how the routes cope |
| [CLI Connector](cli-connector.md) | camel-cli-connector | Stable | 3.19 | Let the Camel CLI see and manage the running application (status, start and stop routes, send messages, trace, debug) through files in ~/.camel or a WebSocket |
| [CLI Debug](cli-debug.md) | camel-cli-debug | Stable | 4.17 | Turn on the Camel debugger at startup and wait for the Camel CLI to attach with camel debug --remote-attach, for development only |
| [Cloudevents](cloudevents.md) | camel-cloudevents | Stable | 3.15 | Data type transformers that turn the CloudEvent headers of a Camel message into CloudEvents HTTP binding headers or a CloudEvents JSON event (specification 1.0) |
| [CXF - Attachments](cxf-attachments.md) |  |  |  |  |
| [CXF - HTTP Transport](cxf-http.md) |  |  |  |  |
| [CXF - SOAP Headers and Faults](cxf-soap-headers-faults.md) |  |  |  |  |
| [CXF - Spring Configuration](cxf-spring.md) |  |  |  |  |
| [CXF - WS-Security](cxf-ws-security.md) |  |  |  |  |
| [CXF Platform HTTP](cxf-platform-http.md) | camel-cxf-platform-http | Preview | 4.24 | Serve the SOAP services of cxf consumers on the platform-http server (Vert.x) in Camel Main and Camel JBang |
| [CXF Transport](cxf-transport.md) | camel-cxf-transport | Stable | 2.8 | Camel Transport for Apache CXF |
| [Debug](debug.md) | camel-debug | Stable | 3.15 | Turn on the Camel debugger at startup and expose it over JMX, so IDEs such as IntelliJ IDEA, Eclipse and VS Code can debug routes, for development only |
| [Diagram](diagram.md) | camel-diagram | Stable | 4.21 | Render routes as diagrams, as PNG images or ASCII art text, for the Camel API, the Camel CLI and a developer console |
| [Docling - Asynchronous Processing](docling-async-processing.md) |  |  |  |  |
| [Docling - Batch Processing](docling-batch-processing.md) |  |  |  |  |
| [Docling - Using Docling-Serve API](docling-serve.md) |  |  |  |  |
| [DSL](dsl.md) |  |  |  | The Camel components that load routes from files in the supported DSLs, such as Java, XML and YAML. |
| [DSL Modeline](dsl-modeline.md) | camel-dsl-modeline | Stable-deprecated | 3.16 | Read the JBang //DEPS comment lines of route source files, so the Camel CLI adds these dependencies when it runs the routes |
| [IBM watsonx.ai - Examples](ibm-watsonx-ai-examples.md) |  |  |  |  |
| [Jandex](jandex.md) | camel-jandex | Stable | 4.12 | Classpath scanning that reads the META-INF/jandex.idx index of the JARs to find annotated classes and subclasses, instead of scanning the JARs |
| [Jasypt](jasypt.md) | camel-jasypt | Stable | 2.5 | Decrypt property values encrypted with Jasypt, written as ENC(…​), when Camel resolves property placeholders |
| [Java DSL (runtime compiled)](java-joor-dsl.md) | camel-java-joor-dsl | Stable | 3.9 | Compile Java DSL route files (.java) at runtime with jOOR and load their routes |
| [Jaxb XML Dsl](java-xml-jaxb-dsl.md) | camel-xml-jaxb-dsl | Stable | 3.9 | Load routes, route templates and REST DSL from XML files (.xml, .camel.xml) with JAXB, slower than the parser of camel-xml-io-dsl |
| [JFR](jfr.md) | camel-jfr | Stable | 3.8 | Diagnose Camel applications with Java Flight Recorder |
| [JMS - Consumers and Transactions](jms-consumer.md) |  |  |  |  |
| [JMS - Message Mapping](jms-message-mapping.md) |  |  |  |  |
| [JMS - Request-Reply](jms-request-reply.md) |  |  |  |  |
| [Jsoup](jsoup.md) | camel-jsoup | Stable | 4.21 | Functions of the simple language to clean, parse and decode HTML with jsoup (htmlClean, htmlParse, htmlDecode) |
| [JTA](jta.md) | camel-jta | Stable | 3.4 | Base JtaTransactionPolicy and JTA transaction error handler for transacted routes that use a JTA TransactionManager |
| [Kafka - Commits and Idempotency](kafka-commits.md) |  |  |  |  |
| [Kafka - Schema Registry](kafka-schema-registry.md) |  |  |  |  |
| [Kafka - Security](kafka-security.md) |  |  |  |  |
| [Kafka - Transactions](kafka-transactions.md) |  |  |  |  |
| [Kamelet - Writing a custom Kamelet](kamelet-custom.md) |  |  |  |  |
| [Kamelet Main](kamelet-main.md) | camel-kamelet-main | Preview | 3.11 | Main class that the Camel CLI uses to run routes and Kamelets from source files, downloading the dependencies they need at startup |
| [Kamelet Main Support](kamelet-main-support.md) | camel-kamelet-main-support | Preview | 4.19 | Stub beans, data formats, languages, transformers and EIPs that Kamelet Main uses when the Camel CLI runs or transforms routes without their real dependencies |
| [Keycloak Consumer Operations](keycloak-consumer.md) |  |  |  |  |
| [Keycloak Producer Operations](keycloak-producer.md) |  |  |  |  |
| [Keycloak Security Policies](keycloak-security.md) |  |  |  |  |
| [LangChain4j Agent - Input and Output Guardrails](langchain4j-agent-guardrails.md) |  |  |  |  |
| [LangChain4j Agent - MCP Tools Integration](langchain4j-agent-mcp.md) |  |  |  |  |
| [LangChain4j Agent - Multimodal Content Support](langchain4j-agent-multimodal.md) |  |  |  |  |
| [LangChain4j Chunker](langchain4j-chunker.md) | camel-langchain4j-chunker | Preview | 4.25 | Chunk a text or a document (such as a PDF or an Office file) into segments for embedding and retrieval-augmented generation (RAG), with the document splitters and parsers of LangChain4j |
| [LangChain4j Content Retriever](langchain4j-content-retriever.md) | camel-langchain4j-core | Preview | 4.24 | Use Camel routes as LangChain4j content retrievers for retrieval-augmented generation |
| [LangChain4j Tokenizer](langchain4j-tokenizer.md) | camel-langchain4j-tokenizer | Preview-deprecated | 4.8 | Deprecated: use camel-langchain4j-chunker, which now contains the Tokenizer EIP implementation, and its Chunk EIP |
| [LRA](lra.md) | camel-lra | Stable | 2.21 | Run the Saga EIP with a MicroProfile LRA (Long Running Actions) coordinator |
| [Mail Microsoft Oauth](mail-microsoft-oauth.md) | camel-mail-microsoft-oauth | Stable | 3.18.4 | Camel Mail OAuth2 Authenticator for Microsoft Exchange Online |
| [Main](main.md) | camel-main | Stable | 3.0 | Run Camel standalone from a Java main class, configured with camel.main.\* and other options in application.properties |
| [MCP Server](mcp-server.md) | camel-mcp-server | Preview | 4.22 | Expose ai-tool routes as MCP tools, ai-resource routes as MCP resources and ai-prompt routes as MCP prompts |
| [MDC Logging](mdc.md) | camel-mdc | Preview | 4.15 | Put the exchange, message, route, context and correlation ids, and chosen headers and exchange properties, into the logging MDC (Mapped Diagnostic Context) while Camel processes an exchange |
| [Micrometer Observability](observation.md) | camel-observation | Stable-deprecated | 3.21 | Create Micrometer Observations for the messages that Camel routes receive and send, for tracing or metrics through the ObservationRegistry |
| [Micrometer Observability 2](micrometer-observability.md) | camel-micrometer-observability | Preview | 4.15 | Trace Camel routes with Micrometer Tracing and Micrometer Observation, as an implementation of camel-telemetry |
| [Micrometer Prometheus](micrometer-prometheus.md) | camel-micrometer-prometheus | Stable | 4.3 | Serve the Micrometer metrics of Camel and the JVM in Prometheus format on the management HTTP server of Camel Main (default path /observe/metrics) |
| [Microprofile Config](microprofile-config.md) | camel-microprofile-config | Stable | 3.0 | Bridging Eclipse MicroProfile Config with Camel properties |
| [Microprofile Fault Tolerance](microprofile-fault-tolerance.md) | camel-microprofile-fault-tolerance | Stable | 3.3 | Circuit Breaker EIP using MicroProfile Fault Tolerance |
| [Microprofile Health](microprofile-health.md) | camel-microprofile-health | Stable | 3.0 | Expose Camel health checks via MicroProfile Health |
| [MINA SFTP Authentication](mina-sftp-authentication.md) |  |  |  |  |
| [MINA SFTP Migration from JSch](mina-sftp-migration.md) |  |  |  |  |
| [MINA SFTP SSH Security](mina-sftp-security.md) |  |  |  |  |
| [Oauth](oauth.md) | camel-oauth | Preview | 4.12 | Processors that authenticate requests and clients with OAuth 2.0 and OpenID Connect (authorization code, client credentials, bearer token) against an identity provider such as Keycloak |
| [Observability Services](observability-services.md) | camel-observability-services | Stable | 4.9 | Turn on health checks, Prometheus metrics and OpenTelemetry tracing with preset settings, served on the management port (default 9876) at /observe/health and /observe/metrics |
| [OpenAI - Batch API Operations](openai-batch.md) |  |  |  |  |
| [OpenAI - Compatible Providers](openai-providers.md) |  |  |  |  |
| [OpenAI - Embeddings, Moderation, Audio and Image Operations](openai-operations.md) |  |  |  |  |
| [OpenAI - MCP Tool Calling](openai-mcp.md) |  |  |  |  |
| [OpenAI - Responses API Operation](openai-responses.md) |  |  |  |  |
| [OpenAI - Webhook Events](openai-webhooks.md) |  |  |  |  |
| [Openapi Java](openapi-java.md) | camel-openapi-java | Stable | 3.1 | Generate the OpenAPI 3 specification of the Rest DSL services and serve it at the api context path of the Rest DSL |
| [Openapi Validator](openapi-validator.md) | camel-openapi-validator | Stable | 4.7 | Validate the requests and responses of Rest DSL services against the OpenAPI specification with the Atlassian Swagger Request Validator |
| [OpenTelemetry](opentelemetry.md) | camel-opentelemetry | Stable-deprecated | 3.5 | Distributed tracing using OpenTelemetry |
| [Opentelemetry2](opentelemetry2.md) | camel-opentelemetry2 | Stable | 4.11 | Trace Camel routes, processors and endpoint calls with OpenTelemetry, as an implementation of camel-telemetry |
| [Platform HTTP Jolokia](platform-http-jolokia.md) | camel-platform-http-jolokia | Stable | 4.5 | Serve Jolokia (JMX over HTTP) on the management HTTP server of Camel Main (default path /observe/jolokia) |
| [Platform Http Main](platform-http-main.md) | camel-platform-http-main | Stable | 4.0 | Embedded HTTP server (Vert.x) for Camel Main that serves the platform-http and Rest DSL routes, and the health, metrics and developer console endpoints on the management server |
| [Platform Http Vertx](platform-http-vertx.md) | camel-platform-http-vertx | Stable | 3.2 | Implementation of the Platform HTTP Engine based on Vert.x Web |
| [PQC Hybrid Cryptography](pqc-hybrid.md) |  |  |  |  |
| [PQC Key Lifecycle Management](pqc-key-lifecycle.md) |  |  |  |  |
| [Protobuf Schema](protobuf-schema.md) | camel-protobuf-schema | Preview | 4.24 | Protobuf schemas as .proto text for the protobuf data format, without generated classes |
| [Reactor](reactor.md) | camel-reactor | Stable | 2.20 | Reactor based back-end for Camel’s reactive streams component |
| [Redis](redis.md) | camel-redis | Stable | 3.5 | Aggregation repository and key-value repository that store their data in Redis with the Redisson client |
| [Resilience4j](resilience4j.md) | camel-resilience4j | Stable | 3.0 | Circuit Breaker EIP using Resilience4j |
| [Resilience4j Micrometer](resilience4j-micrometer.md) | camel-resilience4j-micrometer | Stable | 4.15 | Publish the metrics of the Resilience4j circuit breakers, time limiters and bulkheads of the Circuit Breaker EIP to Micrometer |
| [Resourceresolver Github](resourceresolver-github.md) | camel-resourceresolver-github | Stable | 3.11 | Resource resolver to load files from GitHub |
| [RxJava](rxjava.md) | camel-rxjava | Stable | 2.22 | RxJava based back-end for Camel’s reactive streams component |
| [Salesforce - Bulk API](salesforce-bulk-api.md) |  |  |  |  |
| [Salesforce - Reports API](salesforce-reports.md) |  |  |  |  |
| [Salesforce - REST API](salesforce-rest-api.md) |  |  |  |  |
| [Salesforce - Streaming and Pub/Sub](salesforce-streaming.md) |  |  |  |  |
| [Sanitizer](sanitizer.md) | camel-sanitizer | Preview | 4.24 | Check during development and tests that the processors of the routes keep the contract of AsyncProcessor and that the commits of the consumers run exactly once, and report where they break it |
| [Semantic Micrometer](semantic-micrometer.md) | camel-semantic-micrometer | Preview | 4.24 | Export semantic assessments and expert measurements with Micrometer |
| [Semantic OpenAI](semantic-openai.md) | camel-semantic-openai | Preview | 4.24 | Assess text and images with typed OpenAI Decisions through Semantic experts |
| [Semantic TypeSafe AI](semantic-typesafe-ai.md) | camel-semantic-typesafe-ai | Preview | 4.24 | Semantic expert using the TypeSafe AI decision API |
| [Semantic Wolf Defender](semantic-wolf-defender.md) | camel-semantic-wolf-defender | Preview | 4.23 | Detect prompt injection in text using local Wolf-Defender inference |
| [Shiro](shiro.md) | camel-shiro | Stable | 2.5 | Authenticate and authorize the messages of a route with Apache Shiro, with a route policy that reads the username and password from message headers or a security token |
| [Spring Cloud Config](spring-cloud-config.md) | camel-spring-cloud-config | Stable | 4.12 | Resolve property placeholders from a Spring Cloud Config server (spring-config: prefix), and reload the CamelContext when the values change |
| [Spring Main](spring-main.md) | camel-spring-main | Stable | 3.2 | Run Camel from a main class with classic Spring XML files (not Spring Boot) |
| [Spring Security](spring-security.md) | camel-spring-security | Stable | 2.3 | Role-based authorization of routes with Spring Security, with a policy that lets only a principal with the required authority run the route |
| [Spring XML](spring-xml.md) | camel-spring-xml | Stable | 3.9 | XML DSL inside Spring XML files: the camelContext element and the Camel factory beans in a beans file |
| [Springdoc](springdoc.md) | openapi-java |  | 3.14 | Springdoc Swagger UI for openapi-java in spring boot |
| [Telemetry](telemetry.md) | camel-telemetry | Preview | 4.11 | Common tracing API of camel-opentelemetry2, camel-micrometer-observability and camel-telemetry-dev, not used directly |
| [Telemetry Dev](telemetry-dev.md) | camel-telemetry-dev | Preview-deprecated | 4.11 | Write the traces of Camel routes to the application log, in default, tree or JSON format, to check tracing during development |
| [Test DST](test-dst.md) | camel-test-dst | Preview | 4.24 | Deterministic simulation testing for Camel consumers: seeded virtual-time scheduler, fault injection, invariants and seed replay |
| [Test JUnit5](test-junit5.md) | camel-test-junit5 | Stable | 3.0 | Camel unit testing with JUnit 5 |
| [Test JUnit6](test-junit6.md) | camel-test-junit6 | Stable | 4.17 | Camel unit testing with JUnit 6 |
| [Test Main JUnit5](test-main-junit5.md) | camel-test-main-junit5 | Stable | 3.16 | Camel unit testing with Main and JUnit 5 |
| [Test Main JUnit6](test-main-junit6.md) | camel-test-main-junit6 | Stable | 4.17 | Camel unit testing with Main and JUnit 6 |
| [Test Spring JUnit5](test-spring-junit5.md) | camel-test-spring-junit5 | Stable | 3.0 | Camel unit testing with Spring and JUnit 5 |
| [Test Spring JUnit6](test-spring-junit6.md) | camel-test-spring-junit6 | Stable | 4.17 | Camel unit testing with Spring and JUnit 6 |
| [Tracing](tracing.md) | camel-tracing | Stable-deprecated | 3.5 | Common tracing API of camel-opentelemetry and camel-observation, not used directly |
| [Undertow Spring Security](undertow-spring-security.md) | camel-undertow-spring-security | Stable | 3.3 | Secure the consumers of the undertow component with Spring Security bearer tokens, with Keycloak role mapping |
| [Write Ahead Log Strategy for Resume API](wal.md) | camel-wal | Stable | 3.20 | Resume strategy that keeps the records in processing and processed in a local write-ahead log, wrapping another resume strategy |
| [XML Io Dsl](java-xml-io-dsl.md) | camel-xml-io-dsl | Stable | 3.9 | Load routes, route templates, REST DSL and beans from XML files (.xml, .camel.xml) with a fast parser generated for the Camel model |
| [YAML DSL](yaml-dsl.md) | camel-yaml-dsl | Stable | 3.9 | Load routes, route templates, REST DSL and beans from YAML files (.yaml, .camel.yaml), and Kamelets from .kamelet.yaml files |