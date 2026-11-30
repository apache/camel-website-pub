# Apache camel 4.18.3 Release

## New and Noteworthy

This release is the new Camel 4.18.3 LTS release.

## Security fixes in this release

This release fixes the following 34 published vulnerabilities. See the [security advisories](../../security/) for all advisories.

-   [CVE-2026-43867](../../security/CVE-2026-43867.md) Medium Camel-PQC: The AWS Secrets Manager key-lifecycle manager deserializes persisted key metadata with java.io.ObjectInputStream and no ObjectInputFilter (same defect as CVE-2026-46590, reported independently)
-   [CVE-2026-43866](../../security/CVE-2026-43866.md) High Camel JMS deserialization filter bypass: a forged DefaultExchangeHolder carried in a JMS ObjectMessage passes the CVE-2026-40860 class check and is unmarshalled into the Exchange, letting an attacker who can publish an ObjectMessage inject the message body, headers, exchange properties, variables and exception
-   [CVE-2026-56140](../../security/CVE-2026-56140.md) Low Camel-AWS2-SNS: An inbound Camel-namespace filter was added to Sns2HeaderFilterStrategy to align it with sibling components; because camel-aws2-sns is producer-only (no consumer) there is no reachable inbound header-injection path, so this is a defense-in-depth hardening change related to the camel-aws2-sqs issue CVE-2026-46456
-   [CVE-2026-56139](../../security/CVE-2026-56139.md) Medium Camel-Undertow: The muteException consumer option defaulted to false, so a processing error returned the full Java stack trace in the HTTP response body, disclosing sensitive internal information to unauthenticated clients - and the option was not honoured at all for Rest DSL consumers
-   [CVE-2026-55994](../../security/CVE-2026-55994.md) High Camel-Iggy: The inbound consumer maps externally-supplied Iggy message user-headers into the Exchange without a HeaderFilterStrategy, allowing injection of Camel control headers - enabling server-side request forgery and disclosure of secrets when bridged to an HTTP producer
-   [CVE-2026-55993](../../security/CVE-2026-55993.md) High Camel-Atmosphere-Websocket: The inbound consumer maps externally-supplied WebSocket query parameters into the Exchange without a HeaderFilterStrategy, allowing injection of Camel control headers - enabling server-side request forgery and disclosure of secrets when bridged to an HTTP producer
-   [CVE-2026-53913](../../security/CVE-2026-53913.md) High Camel-Keycloak: KeycloakSecurityPolicy verifies the bearer access token only inside its role and permission checks, so in the default configuration (no required roles or permissions) the token is never verified and any non-null bearer value is accepted - a fail-open authentication bypass
-   [CVE-2026-49365](../../security/CVE-2026-49365.md) Medium Camel-Netty-HTTP: The muteException consumer option defaulted to false, so a processing error returned the full Java stack trace in the HTTP response body, disclosing sensitive internal information to unauthenticated clients
-   [CVE-2026-49099](../../security/CVE-2026-49099.md) Medium Camel-Salesforce: Non-Camel-prefixed Exchange header constants (sObjectQuery, sObjectSearch, apexUrl, ...) bypass the HTTP header filter, allowing an HTTP client to inject SOQL/SOSL queries, override the target SObject, and redirect Apex REST calls using the connected Salesforce user's permissions
-   [CVE-2026-49098](../../security/CVE-2026-49098.md) Medium Camel-Kafka: The kafka.OVERRIDE\_TOPIC (and other kafka.\*) Exchange header constants used non-Camel-prefixed names that bypass the upstream HTTP header filter, allowing an HTTP client to redirect Kafka messages to an arbitrary topic
-   [CVE-2026-49097](../../security/CVE-2026-49097.md) Medium Camel-IRC: The irc.sendTo (and other irc.\*) Exchange header constants used non-Camel-prefixed names that bypass the HTTP header filter, allowing an HTTP client to redirect outgoing IRC messages to arbitrary channels or users
-   [CVE-2026-49086](../../security/CVE-2026-49086.md) Medium Camel-Dapr: The Dapr Pub/Sub consumer copied the inbound CloudEvent's pub/sub-name and topic into producer-direction routing headers, allowing an actor who can publish to the subscribed topic to redirect the re-published message to an arbitrary Dapr Pub/Sub component and topic
-   [CVE-2026-49042](../../security/CVE-2026-49042.md) Medium Camel-Langchain4j-Tools: Tool argument headers are not filtered against declared parameters, allowing an LLM to inject arbitrary Exchange headers via tool call arguments
-   [CVE-2026-48206](../../security/CVE-2026-48206.md) Medium Camel-JIRA: A set of non-Camel-prefixed Exchange header constants (IssueKey, ProjectKey, IssueTransitionId, ...) bypass the HTTP header filter, allowing an HTTP client to drive arbitrary JIRA issue operations using the endpoint's configured credentials
-   [CVE-2026-48205](../../security/CVE-2026-48205.md) Medium Camel-DNS: The dns.\* and term Exchange header constants used non-Camel-prefixed names that bypass the HTTP header filter, allowing an HTTP client to redirect DNS queries to an attacker-controlled server (server-side request forgery) and enumerate internal hostnames
-   [CVE-2026-48204](../../security/CVE-2026-48204.md) Medium Camel-MongoDB-GridFS: The gridfs.\* control headers used non-Camel-prefixed names that bypass the HTTP header filter, allowing an HTTP client to switch the GridFS operation - including destructive file deletion - in the default configuration
-   [CVE-2026-48203](../../security/CVE-2026-48203.md) Medium Camel-Solr: The SolrParam. and SolrField. Exchange header prefixes used non-Camel-prefixed names that bypass the HTTP header filter, allowing an HTTP client to inject Solr query parameters (server-side request forgery) and document fields
-   [CVE-2026-46726](../../security/CVE-2026-46726.md) High Camel-Vertx-Websocket: The inbound consumer maps externally-supplied WebSocket query and path parameters into the Exchange without a HeaderFilterStrategy, allowing injection of Camel control headers - enabling server-side request forgery and disclosure of secrets when bridged to an HTTP producer
-   [CVE-2026-46592](../../security/CVE-2026-46592.md) Medium Camel-CXF: The SOAP operation-selection headers used non-Camel-prefixed names (operationName, operationNamespace) that bypass the HTTP header filter, allowing an HTTP client to redirect the invoked SOAP operation
-   [CVE-2026-46591](../../security/CVE-2026-46591.md) Medium Camel-Neo4j: JSON property names from the CamelNeo4jMatchProperties header are interpolated into the Cypher WHERE clause without validation, allowing Cypher injection (incomplete remediation of CVE-2025-66169)
-   [CVE-2026-46590](../../security/CVE-2026-46590.md) Medium Camel-PQC: The HashiCorp Vault and AWS Secrets Manager key-lifecycle managers deserialize persisted key metadata with java.io.ObjectInputStream and no ObjectInputFilter (incomplete remediation of CVE-2026-40048)
-   [CVE-2026-46588](../../security/CVE-2026-46588.md) Medium Camel-CouchDB: Non-Camel-prefixed Exchange headers bypass HeaderFilterStrategy allowing operation override from untrusted input
-   [CVE-2026-46587](../../security/CVE-2026-46587.md) Medium Camel-Couchbase: Non-Camel-prefixed Exchange headers bypass HeaderFilterStrategy allowing operation override from untrusted input
-   [CVE-2026-46585](../../security/CVE-2026-46585.md) Medium Camel-Lucene: The query control headers used non-Camel-prefixed names (QUERY, RETURN\_LUCENE\_DOCS) that bypass the HTTP header filter, allowing an HTTP client to inject the full-text search query
-   [CVE-2026-46584](../../security/CVE-2026-46584.md) Medium Camel-Mail: The mail producer applied attacker-supplied mail.smtp.\* / mail.smtps.\* message headers as JavaMail session properties, allowing an attacker to weaken the SMTP transport security and, on releases before 4.19.0, redirect the connection and steal the configured SMTP credentials
-   [CVE-2026-46457](../../security/CVE-2026-46457.md) Medium Camel-NATS: Inbound NATS message headers are mapped into the Exchange without a configured HeaderFilterStrategy, allowing a client that can publish to the subject to inject Camel control headers
-   [CVE-2026-46456](../../security/CVE-2026-46456.md) Medium Camel-AWS2-SQS: Inbound message attributes are mapped into the Exchange without an inbound HeaderFilterStrategy, allowing a message sender to inject Camel control headers
-   [CVE-2026-46455](../../security/CVE-2026-46455.md) Medium Camel-Keycloak: The access-token validity window is not verified because the IS\_ACTIVE check is missing from the TokenVerifier, allowing expired tokens to be accepted
-   [CVE-2026-46454](../../security/CVE-2026-46454.md) Medium Camel-Cometd: Inbound Bayeux message headers are mapped into the Exchange without a HeaderFilterStrategy, allowing unauthenticated clients to inject Camel control headers
-   [CVE-2026-46453](../../security/CVE-2026-46453.md) Medium Camel-Elasticsearch-Rest-Client: Exchange header constants without the Camel prefix bypass inbound HTTP header filtering, allowing untrusted clients to override the Elasticsearch query and operation
-   [CVE-2026-43865](../../security/CVE-2026-43865.md) Medium Camel-Hazelcast: Unsafe Java deserialization in default-configured managed Hazelcast instances enables remote code execution
-   [CVE-2026-40859](../../security/CVE-2026-40859.md) Medium Camel-Vertx-Http and Camel-Netty-Http: Unsafe Java deserialization of HTTP response bodies via a raw ObjectInputStream when transferException is enabled
-   [CVE-2026-40047](../../security/CVE-2026-40047.md) Medium Camel-Docling: Insufficient validation of custom CLI arguments enables argument injection and path traversal in DoclingProducer
-   [CVE-2026-42527](../../security/CVE-2026-42527.md) Medium Permissive default ObjectInputFilter pattern admits java.net.\*\* and enables DNS-based information disclosure

## Supported Java version

This version supports Java 17 and 21.

## Getting the Binaries using Maven

To use this release in your [Apache Maven](https://maven.apache.org) `pom.xml`, import the Camel Bill of Materials (BOM) and then include the `camel-core` and any other components needed without specifying the version.

Replace the `COMPONENT` with the artifact outlined in the [component documentation](../../components/next/)

```
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-bom</artifactId>
      <version>4.18.3</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-core</artifactId>
  </dependency>
  <dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-COMPONENT</artifactId>
  </dependency>
</dependencies>
```

To use this release in a Spring Boot application, use Spring Boot `spring-boot-dependencies` and Camel `camel-spring-boot-bom` Bill of Materials (BOM):

Replace the `COMPONENT` with the artifact outlined in the [component documentation](../../components/next/)

```
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version> SPRING BOOT VERSION HERE </version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
    <dependency>
      <groupId>org.apache.camel.springboot</groupId>
      <artifactId>camel-spring-boot-bom</artifactId>
      <version>4.18.3</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-COMPONENT-starter</artifactId>
  </dependency>
</dependencies>
```

## Apache Camel

| Download | Signature and checksum |
| --- | --- |
| [apache-camel-4.18.3-src.zip](https://archive.apache.org/dist/camel/apache-camel/4.18.3/apache-camel-4.18.3-src.zip) (Sources) | [PGP Signature](https://archive.apache.org/dist/camel/apache-camel/4.18.3/apache-camel-4.18.3-src.zip.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/apache-camel/4.18.3/apache-camel-4.18.3-src.zip.sha512) |
| [apache-camel-4.18.3-sbom.xml](https://archive.apache.org/dist/camel/apache-camel/4.18.3/apache-camel-4.18.3-sbom.xml) (SBOM, CycloneDX XML) | [PGP Signature](https://archive.apache.org/dist/camel/apache-camel/4.18.3/apache-camel-4.18.3-sbom.xml.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/apache-camel/4.18.3/apache-camel-4.18.3-sbom.xml.sha512) |
| [apache-camel-4.18.3-sbom.json](https://archive.apache.org/dist/camel/apache-camel/4.18.3/apache-camel-4.18.3-sbom.json) (SBOM, CycloneDX JSON) | [PGP Signature](https://archive.apache.org/dist/camel/apache-camel/4.18.3/apache-camel-4.18.3-sbom.json.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/apache-camel/4.18.3/apache-camel-4.18.3-sbom.json.sha512) |

## Git tag checkout

Release is tagged with `camel-4.18.3` in the Git, to fetch it use:

git clone https://git-wip-us.apache.org/repos/asf/camel.git
cd camel
git checkout camel-4.18.3

## Resolved issues

Here is a list of all the issues that have been resolved for this release

### Bug (33)

[CAMEL-23834](https://issues.apache.org/jira/browse/CAMEL-23834)

camel-smb forward slashes rejected on Windows System STATUS\_OBJECT\_NAME\_INVALID

[CAMEL-23828](https://issues.apache.org/jira/browse/CAMEL-23828)

camel export --quarkus-version is ignored — registry resolution overwrites the user-specified version

[CAMEL-23821](https://issues.apache.org/jira/browse/CAMEL-23821)

camel-jbang: camel validate plugin doesn't find any files

[CAMEL-23814](https://issues.apache.org/jira/browse/CAMEL-23814)

camel-core - Optional secret property placeholders in YAML DSL parameters not stripped due to RAW() wrapping

[CAMEL-23811](https://issues.apache.org/jira/browse/CAMEL-23811)

camel-micrometer: app.info gauge value uses weak reference causing NaN values

[CAMEL-23805](https://issues.apache.org/jira/browse/CAMEL-23805)

HTTP endpoint summary not logged on startup when supervised route controller is enabled

[CAMEL-23740](https://issues.apache.org/jira/browse/CAMEL-23740)

LangChain4jAgentConverter WrappedFile converter fails for FTP/SFTP GenericFile — requires manual convertBodyTo workaround

[CAMEL-23739](https://issues.apache.org/jira/browse/CAMEL-23739)

camel-openai: support WrappedFile, byte\[\], and InputStream bodies for vision models

[CAMEL-23730](https://issues.apache.org/jira/browse/CAMEL-23730)

AggregateReifier.mandatoryLookup fails during export dry-run even with lazyBean=true

[CAMEL-23729](https://issues.apache.org/jira/browse/CAMEL-23729)

camel-google-secret-manager: NoClassDefFoundError due to protobuf 3.x/4.x version mismatch

[CAMEL-23698](https://issues.apache.org/jira/browse/CAMEL-23698)

camel-rest-openapi - Producer appends trailing ? to URL when no query parameters are set

[CAMEL-23646](https://issues.apache.org/jira/browse/CAMEL-23646)

BackgroundTask callbacks return inverted boolean in sjms, pgevent, and master causing infinite retry loops after successful recovery

[CAMEL-23627](https://issues.apache.org/jira/browse/CAMEL-23627)

Exception not caught when Slack returns a response code > 299

[CAMEL-23571](https://issues.apache.org/jira/browse/CAMEL-23571)

Google PubSub component leaves orphaned channels when using PubSub emulator

[CAMEL-23547](https://issues.apache.org/jira/browse/CAMEL-23547)

camel-core - Properties component should eager start custom functions resolver

[CAMEL-23523](https://issues.apache.org/jira/browse/CAMEL-23523)

camel-kafka: batchingIntervalMs timer not reset on new accumulation cycle, causing premature single-message batches after idle periods

[CAMEL-23513](https://issues.apache.org/jira/browse/CAMEL-23513)

completeAllOnStop() does not complete aggregations when used with completionInterval()

[CAMEL-23505](https://issues.apache.org/jira/browse/CAMEL-23505)

camel-splunk-hec: align hostname verification with system default in SplunkHECProducer

[CAMEL-23504](https://issues.apache.org/jira/browse/CAMEL-23504)

camel-keycloak: KeycloakSecurityHelper.parseAndVerifyAccessToken should include the IS\_ACTIVE predicate on TokenVerifier

[CAMEL-23494](https://issues.apache.org/jira/browse/CAMEL-23494)

preparingShutdown flag not reset on error handlers after suspend/resume — causes silent transaction rollback and redelivery suppression

[CAMEL-23469](https://issues.apache.org/jira/browse/CAMEL-23469)

Infinite redelivery loop when child route with NoErrorHandler uses removeHeaders("\*")

[CAMEL-23461](https://issues.apache.org/jira/browse/CAMEL-23461)

Camel-AWS-Bedrock: applyGuardrail reads guardrail identifier from wrong header

[CAMEL-23448](https://issues.apache.org/jira/browse/CAMEL-23448)

camel-launcher jolokia fails to attach agent — JAR path unresolvable from nested Spring Boot JAR

[CAMEL-23422](https://issues.apache.org/jira/browse/CAMEL-23422)

camel-spring-rabbitmq - Exported camel-jbang project with RabbitMQ consumer not consuming messages anymore on runtime main

[CAMEL-23419](https://issues.apache.org/jira/browse/CAMEL-23419)

camel-nats - Consumer does not work in pull mode

[CAMEL-23384](https://issues.apache.org/jira/browse/CAMEL-23384)

camel-kamelet-main: camel export fails with IllegalArgumentException on kamelets using transformDataType EIP

[CAMEL-23378](https://issues.apache.org/jira/browse/CAMEL-23378)

camel-spring-boot - Block String to InputStream conversion in SpringTypeConverter

[CAMEL-23355](https://issues.apache.org/jira/browse/CAMEL-23355)

camel-jbang: export with kamelet aws-ddb-sink - transformer aws2-ddb is not working

[CAMEL-23334](https://issues.apache.org/jira/browse/CAMEL-23334)

JBang plugin resolution checks remote repositories on every CLI invocation even when artifacts are cached locally

[CAMEL-23291](https://issues.apache.org/jira/browse/CAMEL-23291)

EventHubs and Google PubSub consumers lack ShutdownAware support, causing potential message loss during graceful shutdown

[CAMEL-23192](https://issues.apache.org/jira/browse/CAMEL-23192)

jbang export to quarkus generates wrong dockerfiles

[CAMEL-23124](https://issues.apache.org/jira/browse/CAMEL-23124)

camel-docling - Fix CLI mode ProcessBuilder deadlock with sequential stream reading

[CAMEL-23120](https://issues.apache.org/jira/browse/CAMEL-23120)

camel-docling - Implement batchSize sub-batch partitioning in batch processing

### Dependency upgrade (2)

[CAMEL-23731](https://issues.apache.org/jira/browse/CAMEL-23731)

camel-spring-boot - Upgrade to SB 3.5.15

[CAMEL-23401](https://issues.apache.org/jira/browse/CAMEL-23401)

Upgrade JSch to 2.28.2 (RSA certificate authentication fix)

### Improvement (47)

[CAMEL-24877](https://issues.apache.org/jira/browse/CAMEL-24877)

Spring Boot Camel SFTP Consumer: How to apply setgid permissions to all directories created by SFTP autoCreate?

[CAMEL-23803](https://issues.apache.org/jira/browse/CAMEL-23803)

camel-jackson-avro / camel-jackson-protobuf: block unsafe polymorphic base types by default in the data format ObjectMapper

[CAMEL-23787](https://issues.apache.org/jira/browse/CAMEL-23787)

camel-jacksonxml: block unsafe polymorphic base types by default in the XmlMapper

[CAMEL-23786](https://issues.apache.org/jira/browse/CAMEL-23786)

camel-jackson: block unsafe polymorphic base types by default in the data format ObjectMapper

[CAMEL-23783](https://issues.apache.org/jira/browse/CAMEL-23783)

camel-schematron: harden the rules TransformerFactory against external entities (XXE)

[CAMEL-23782](https://issues.apache.org/jira/browse/CAMEL-23782)

camel-leveldb: apply an ObjectInputFilter to aggregation-repository key deserialization

[CAMEL-23765](https://issues.apache.org/jira/browse/CAMEL-23765)

camel-ftp/sftp/mina-sftp/azure-files/smb: contain localWorkDirectory downloads within the work directory

[CAMEL-23762](https://issues.apache.org/jira/browse/CAMEL-23762)

camel-whatsapp: support X-Hub-Signature-256 verification of inbound webhook payloads

[CAMEL-23760](https://issues.apache.org/jira/browse/CAMEL-23760)

camel-oauth: require a JWK set to verify token signatures in UserProfile

[CAMEL-23759](https://issues.apache.org/jira/browse/CAMEL-23759)

camel-spring-ws: apply a HeaderFilterStrategy to inbound SOAP headers

[CAMEL-23738](https://issues.apache.org/jira/browse/CAMEL-23738)

camel-keycloak: always verify the access token in KeycloakSecurityPolicy regardless of configured roles/permissions

[CAMEL-23726](https://issues.apache.org/jira/browse/CAMEL-23726)

camel-pqc: Use JSON instead of Java serialization for key metadata in AWS and HashiCorp Vault lifecycle managers

[CAMEL-23716](https://issues.apache.org/jira/browse/CAMEL-23716)

camel-salesforce - align Exchange header constant names with Camel naming convention

[CAMEL-23651](https://issues.apache.org/jira/browse/CAMEL-23651)

camel-netty-http and camel-undertow: align muteException default with the other HTTP components

[CAMEL-23630](https://issues.apache.org/jira/browse/CAMEL-23630)

camel-dapr - add HeaderFilterStrategy and avoid copying routing-relevant CloudEvent fields into Camel exchange headers

[CAMEL-23629](https://issues.apache.org/jira/browse/CAMEL-23629)

camel-irc - align Exchange header constant names with Camel naming convention

[CAMEL-23621](https://issues.apache.org/jira/browse/CAMEL-23621)

camel-langchain4j-tools / camel-langchain4j-agent / camel-spring-ai-tools: tool argument headers should be filtered against declared parameters

[CAMEL-23597](https://issues.apache.org/jira/browse/CAMEL-23597)

camel-solr - align Exchange header prefix constants with Camel naming convention

[CAMEL-23588](https://issues.apache.org/jira/browse/CAMEL-23588)

camel-undertow - align websocket header names with Camel naming convention (CAMEL-23532 follow-on)

[CAMEL-23584](https://issues.apache.org/jira/browse/CAMEL-23584)

camel-kafka - align Exchange header constant names with Camel naming convention

[CAMEL-23576](https://issues.apache.org/jira/browse/CAMEL-23576)

camel-jira - align Exchange header constant names with Camel naming convention

[CAMEL-23575](https://issues.apache.org/jira/browse/CAMEL-23575)

camel-mongodb-gridfs: align Exchange header constant names with Camel naming convention

[CAMEL-23574](https://issues.apache.org/jira/browse/CAMEL-23574)

camel-dns - align Exchange header constant names with Camel naming convention

[CAMEL-23532](https://issues.apache.org/jira/browse/CAMEL-23532)

camel-vertx-websocket / camel-atmosphere-websocket / camel-iggy - use dedicated HeaderFilterStrategy aligned with sibling components

[CAMEL-23528](https://issues.apache.org/jira/browse/CAMEL-23528)

camel-neo4j: validate property names when building MATCH/DELETE WHERE clause

[CAMEL-23526](https://issues.apache.org/jira/browse/CAMEL-23526)

camel-cxf: align Exchange header constant names with Camel naming convention

[CAMEL-23524](https://issues.apache.org/jira/browse/CAMEL-23524)

camel-couchdb / camel-couchbase - align Exchange header constant values with Camel naming convention

[CAMEL-23522](https://issues.apache.org/jira/browse/CAMEL-23522)

camel-mail: filter mail.smtp.\* / mail.smtps.\* namespace from producer headers

[CAMEL-23516](https://issues.apache.org/jira/browse/CAMEL-23516)

camel-xmpp - Use dedicated HeaderFilterStrategy aligned with sibling components

[CAMEL-23515](https://issues.apache.org/jira/browse/CAMEL-23515)

camel-nats - Use dedicated HeaderFilterStrategy aligned with sibling components

[CAMEL-23511](https://issues.apache.org/jira/browse/CAMEL-23511)

camel-jgroups-raft: align Exchange header constant names with Camel naming convention

[CAMEL-23510](https://issues.apache.org/jira/browse/CAMEL-23510)

camel-jgroups: align Exchange header constant names with Camel naming convention

[CAMEL-23509](https://issues.apache.org/jira/browse/CAMEL-23509)

camel-lucene: align Exchange header constant names with Camel naming convention

[CAMEL-23508](https://issues.apache.org/jira/browse/CAMEL-23508)

camel-elasticsearch-rest-client: align Exchange header constant names with Camel naming convention

[CAMEL-23507](https://issues.apache.org/jira/browse/CAMEL-23507)

camel-cometd: Integrate HeaderFilterStrategy for inbound header mapping

[CAMEL-23506](https://issues.apache.org/jira/browse/CAMEL-23506)

camel-aws2-sqs / camel-aws2-sns - align HeaderFilterStrategy with sibling components

[CAMEL-23409](https://issues.apache.org/jira/browse/CAMEL-23409)

camel-sjms - Disable ObjectMessage by default

[CAMEL-23399](https://issues.apache.org/jira/browse/CAMEL-23399)

camel-mina - Upgrade to 2.2.7

[CAMEL-23379](https://issues.apache.org/jira/browse/CAMEL-23379)

camel-core - DefaultHeaderFilterStrategy should be lower-case by default

[CAMEL-23373](https://issues.apache.org/jira/browse/CAMEL-23373)

camel-jms - Disable ObjectMessage by default

[CAMEL-23372](https://issues.apache.org/jira/browse/CAMEL-23372)

Tighten default ObjectInputFilter to deny java.net.\*\* before java.\*\*

[CAMEL-23363](https://issues.apache.org/jira/browse/CAMEL-23363)

camel-platform-http-main - NPE if you enable healt-check but lack JAR

[CAMEL-23353](https://issues.apache.org/jira/browse/CAMEL-23353)

camel-jbang: Support configurable default Maven repositories and dynamic Quarkus platform version resolution from registry

[CAMEL-23324](https://issues.apache.org/jira/browse/CAMEL-23324)

camel-vertx-http, camel-netty-http - Add deserialization filtering in helper utilities

[CAMEL-23320](https://issues.apache.org/jira/browse/CAMEL-23320)

camel-platform-http-starter - Fix binary data corruption due to Spring Boot's default UTF-8 charset

[CAMEL-23312](https://issues.apache.org/jira/browse/CAMEL-23312)

Opentelemetry2: SpanLifecycleManager.create() missing SpanKind parameter causing incorrect span types

[CAMEL-23212](https://issues.apache.org/jira/browse/CAMEL-23212)

Camel-Docling: Harden CLI argument injection validation in camel-docling

### Task (1)

[CAMEL-23414](https://issues.apache.org/jira/browse/CAMEL-23414)

camel-hazelcast: Allow customization of SerializationConfig on managed Hazelcast instances

### Test (2)

[CAMEL-23754](https://issues.apache.org/jira/browse/CAMEL-23754)

CustomJarsITCase.testCustomJars is broken on 4.18.x

[CAMEL-23725](https://issues.apache.org/jira/browse/CAMEL-23725)

CI sometimes stay blocked on InOutQueueProducerAsyncLoadTest for 4.18.x

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.md) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).