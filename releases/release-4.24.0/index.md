# Apache camel 4.24.0 Release

## New and Noteworthy

This release is the new Camel 4.24.0 release.

## Security fixes in this release

This release fixes the following 54 published vulnerabilities. See the [security advisories](../../security/) for all advisories.

-   [CVE-2026-132172](../../security/CVE-2026-132172.md) High spring-rabbitmq Kamelets Disable TLS Certificate and Host Name Verification for amqps
-   [CVE-2026-110471](../../security/CVE-2026-110471.md) Medium Camel-PQC: shared secret confusion between concurrent exchanges - one KeyGenerator instance, and for the hybrid operations one KeyAgreement instance, was shared across concurrent key encapsulation operations without synchronization, so an operation could return the encapsulation and the secret key of another exchange
-   [CVE-2026-135919](../../security/CVE-2026-135919.md) Medium Camel-XMPP endpoint cache can deliver messages to the wrong participant or send them from the wrong account
-   [CVE-2026-135918](../../security/CVE-2026-135918.md) Medium Camel-AWS2-Kinesis endpoints reused the first endpoint's client across region and credential configurations
-   [CVE-2026-135917](../../security/CVE-2026-135917.md) Medium Camel-A2A nested agent route shares control headers between the consumer and producer, letting a remote caller alter the outbound request and the reply identity
-   [CVE-2026-135916](../../security/CVE-2026-135916.md) Medium Camel-JSch SCP producer protocol injection via a line feed or NUL character in the file name
-   [CVE-2026-135915](../../security/CVE-2026-135915.md) Medium Camel-Undertow WebSocket OAuth token validation is shared across endpoints, allowing authentication bypass
-   [CVE-2026-133005](../../security/CVE-2026-133005.md) High Camel-Redis RedisAggregationRepository deserializes Redis values with Redisson's default Kryo5Codec without a class filter
-   [CVE-2026-132829](../../security/CVE-2026-132829.md) High Camel-FTP FTPS endpoints trust any server certificate within its validity dates when no trust material is configured
-   [CVE-2026-132828](../../security/CVE-2026-132828.md) High Camel-Vertx-HTTP sends requests to an https:// address over plain HTTP when no sslContextParameters is configured
-   [CVE-2026-130612](../../security/CVE-2026-130612.md) High Camel-Core: message-supplied option values of a dynamic endpoint (toD, enrich, pollEnrich) are resolved as property placeholders and #class: references, allowing disclosure of configuration secrets and instantiation of attacker-selected classes
-   [CVE-2026-129902](../../security/CVE-2026-129902.md) High Camel-FTP command injection - a CR or LF in a file or directory name sends an extra FTP command
-   [CVE-2026-129893](../../security/CVE-2026-129893.md) Medium Camel-Main logs secret jwtKeystorePassword and camel.vault options unmasked in the startup summary
-   [CVE-2026-128984](../../security/CVE-2026-128984.md) Medium Camel-SFTP passes file names to JSch as glob patterns, so wildcards act on other files in the directory
-   [CVE-2026-128982](../../security/CVE-2026-128982.md) Medium Camel-WordPress keeps site credentials in JVM-wide shared state, so one endpoint can use another endpoint's site or credentials
-   [CVE-2026-127042](../../security/CVE-2026-127042.md) Low Camel-WhatsApp: the WhatsApp producer logs the full REST response body at INFO, exposing message recipient identifiers
-   [CVE-2026-126635](../../security/CVE-2026-126635.md) High Camel-OData can disclose configured backend authentication in HTTP response headers
-   [CVE-2026-122029](../../security/CVE-2026-122029.md) High Camel-Hazelcast hazelcast-seda consumer unmarshals a DefaultExchangeHolder without the transferExchange gate
-   [CVE-2026-121883](../../security/CVE-2026-121883.md) High Camel-Netty unmarshalls DefaultExchangeHolder without the transferExchange gate when using ObjectDecoder
-   [CVE-2026-121149](../../security/CVE-2026-121149.md) Medium Camel-JPA: String values of CamelJpaParameters header are evaluated as Simple expressions
-   [CVE-2026-120400](../../security/CVE-2026-120400.md) Medium Camel-Netty-HTTP endpoints that differ only in options share one producer, reusing another endpoint's TLS and header filter
-   [CVE-2026-120397](../../security/CVE-2026-120397.md) Medium Camel-Mina synchronous producer can return a previous request's reply to a later exchange when disconnectOnNoReply is false
-   [CVE-2026-119026](../../security/CVE-2026-119026.md) High Camel-OAuth: Missing Audience and Authorized Party Validation for Access Tokens in ServletOAuth
-   [CVE-2026-117529](../../security/CVE-2026-117529.md) Medium Camel-LRA: LRA Coordinator Start Response Allows SSRF on Join, Complete, and Compensate
-   [CVE-2026-116629](../../security/CVE-2026-116629.md) Medium Camel-CometD Cross-Origin Ambient Credential Access via Default JSONP Transport
-   [CVE-2026-116628](../../security/CVE-2026-116628.md) Medium Camel-Minio: Producer Silently Ignores Configured Server-Side Encryption Options
-   [CVE-2026-116484](../../security/CVE-2026-116484.md) Medium Camel-Shiro: Cross-Policy Authentication Bypass via JVM-Global SecurityManager
-   [CVE-2026-116379](../../security/CVE-2026-116379.md) Medium Camel-OAuth: Session Identifier Logged at Default INFO Level and Not Rotated on Authentication
-   [CVE-2026-116377](../../security/CVE-2026-116377.md) Medium Camel-Stripe: Endpoints with Different Accounts Use API Key of Last Started Producer
-   [CVE-2026-115689](../../security/CVE-2026-115689.md) Critical Camel-Netty-HTTP Endpoint Security Options Mutate Component-Shared Security Configuration
-   [CVE-2026-115674](../../security/CVE-2026-115674.md) Medium Camel-Netty-HTTP Route Dispatch Across Host Listeners on Shared Port
-   [CVE-2026-115278](../../security/CVE-2026-115278.md) High Vert.x Components Silently Discard Custom Restrictive TrustManager Configurations
-   [CVE-2026-114367](../../security/CVE-2026-114367.md) Medium Camel-AS2 Cross-Partner MDN Credential and Allow-List Confusion via Shared Per-Port Server Connection
-   [CVE-2026-113632](../../security/CVE-2026-113632.md) Medium Camel-Google-Mail, -Drive, -Calendar, -Sheets: credential confusion - the component kept one API client built from the credentials of the first endpoint and served it to every endpoint, so a route configured for one Google account read and changed the data of another account
-   [CVE-2026-112253](../../security/CVE-2026-112253.md) High Camel-XSLT-Saxon: XML external entity processing - XsltSaxonAggregationStrategy built a Saxon TransformerFactory without external-access restrictions, so an external entity or DTD in an already-Source message body being aggregated was resolved
-   [CVE-2026-112194](../../security/CVE-2026-112194.md) High Camel-Smooks XML External Entity Processing and File Disclosure via Message Bodies Already Converted to a Smooks Source (Incomplete Fix for CVE-2026-88901)
-   [CVE-2026-111580](../../security/CVE-2026-111580.md) Medium Camel-Netty Information Disclosure via Unmuted Consumer Exceptions
-   [CVE-2026-111558](../../security/CVE-2026-111558.md) Medium Camel-OpenSearch discloses configured credentials to cross-origin redirect targets
-   [CVE-2026-111557](../../security/CVE-2026-111557.md) Medium Camel-Elasticsearch-Rest-Client discloses configured credentials to cross-origin redirect targets
-   [CVE-2026-111556](../../security/CVE-2026-111556.md) Medium Camel-Elasticsearch discloses configured credentials to cross-origin redirect targets
-   [CVE-2026-111476](../../security/CVE-2026-111476.md) High Camel-Undertow: the HTTP producer decoded percent-encoded characters in the request path and query, allowing CRLF injection into the requests it sent
-   [CVE-2026-110481](../../security/CVE-2026-110481.md) High Camel-Milo OPC UA Client Does Not Validate the OPC UA Server Certificate
-   [CVE-2026-110480](../../security/CVE-2026-110480.md) Medium Camel-SSH Host Key Verification Bypass via Substring Matching of known\_hosts Entries
-   [CVE-2026-110477](../../security/CVE-2026-110477.md) Medium Camel-GraphQL follows cross-origin redirects and re-sends the configured credentials to the new origin
-   [CVE-2026-109146](../../security/CVE-2026-109146.md) High Camel-Chunk expands untrusted message data as template code, disclosing other headers and variables
-   [CVE-2026-109130](../../security/CVE-2026-109130.md) High Camel-LRA server-side request forgery through an untrusted Long-Running-Action header
-   [CVE-2026-109128](../../security/CVE-2026-109128.md) High Camel-LRA participant callbacks are unauthenticated, so a remote caller can trigger the compensation and completion steps
-   [CVE-2026-109120](../../security/CVE-2026-109120.md) Medium Camel-OAuth login cross-site request forgery because the bearer token processor was stateful and bound token request parameters to the browser session
-   [CVE-2026-109112](../../security/CVE-2026-109112.md) Medium Camel-Telegram webhook accepts unauthenticated updates on a predictable default path
-   [CVE-2026-107505](../../security/CVE-2026-107505.md) Medium Camel-Thrift: the SSL consumer does not fully apply the configured SSL settings, so the configured trust managers and the required client authentication are not enforced on the consumer
-   [CVE-2026-107489](../../security/CVE-2026-107489.md) Medium Camel-A2A derives the task owner from a shared API key or a missing token subject, exposing tasks across callers
-   [CVE-2026-107487](../../security/CVE-2026-107487.md) Medium Camel-Thrift Information Disclosure via Unmuted Consumer Exceptions
-   [CVE-2026-107486](../../security/CVE-2026-107486.md) Medium Camel-Thrift: a consumer configured for the SSL negotiation type in the default asynchronous mode started a plaintext server, and the unsupported SASL negotiation type was silently treated as plaintext on both the consumer and the producer, so a transport the operator configured to be secure transmitted in cleartext
-   [CVE-2026-107485](../../security/CVE-2026-107485.md) High Camel-Platform-HTTP-Main management server access restrictions are not applied when it shares the HTTP server port

## Supported Java version

This version supports Java 21 and 25.

## Getting the Binaries using Maven

To use this release in your [Apache Maven](https://maven.apache.org) `pom.xml`, import the Camel Bill of Materials (BOM) and then include the `camel-core` and any other components needed without specifying the version.

Replace the `COMPONENT` with the artifact outlined in the [component documentation](../../components/next/)

```
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-bom</artifactId>
      <version>4.24.0</version>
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
      <version>4.24.0</version>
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
| [apache-camel-4.24.0-src.zip](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.24.0/apache-camel-4.24.0-src.zip) (Sources) | [PGP Signature](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-src.zip.asc), [SHA512 Checksum](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-src.zip.sha512) |
| [apache-camel-4.24.0-sbom.xml](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.xml) (SBOM, CycloneDX XML) | [PGP Signature](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.xml.asc), [SHA512 Checksum](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.xml.sha512) |
| [apache-camel-4.24.0-sbom.json](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.json) (SBOM, CycloneDX JSON) | [PGP Signature](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.json.asc), [SHA512 Checksum](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.json.sha512) |

## Git tag checkout

Release is tagged with `camel-4.24.0` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel.git
cd camel
git checkout camel-4.24.0
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

### Bug (580)

[CAMEL-27754](https://issues.apache.org/jira/browse/CAMEL-27754)

camel-core - top-level onCompletion in YAML and Spring XML fires once per route instead of once per exchange

[CAMEL-27753](https://issues.apache.org/jira/browse/CAMEL-27753)

camel-support - PropertyBindingSupport withPlaceholder(false) and withReference(false) do not apply to values

[CAMEL-27751](https://issues.apache.org/jira/browse/CAMEL-27751)

camel-fop - apply CamelFop.Render and CamelFop.Encrypt header values as given

[CAMEL-27749](https://issues.apache.org/jira/browse/CAMEL-27749)

camel-azure-eventgrid, camel-azure-servicebus, camel-azure-eventhubs: a DefaultAzureCredential set as tokenCredential is not used

[CAMEL-27748](https://issues.apache.org/jira/browse/CAMEL-27748)

camel-minio: the scheme of the endpoint is ignored when proxyPort is set

[CAMEL-27735](https://issues.apache.org/jira/browse/CAMEL-27735)

camel-tahu: sslContextParameters and useGlobalSslContextParameters have no effect

[CAMEL-27734](https://issues.apache.org/jira/browse/CAMEL-27734)

camel-azure-key-vault: the service URL is the tenant ID instead of the vault URL

[CAMEL-27732](https://issues.apache.org/jira/browse/CAMEL-27732)

camel-azure-key-vault: autowired SecretClient rejected, no component options, metadata nits

[CAMEL-27725](https://issues.apache.org/jira/browse/CAMEL-27725)

camel-avro-rpc: shared server ignores later protocols, unused protocolLocation and uriAuthority

[CAMEL-27724](https://issues.apache.org/jira/browse/CAMEL-27724)

camel-grpc - a TLS consumer without trustCertCollectionResource accepts client certificates of any CA in the JVM trust store

[CAMEL-27722](https://issues.apache.org/jira/browse/CAMEL-27722)

camel-rest-postman - the served collection keeps credentials in headers, variables and URLs

[CAMEL-27721](https://issues.apache.org/jira/browse/CAMEL-27721)

camel-grpc - authenticationType=GOOGLE on a consumer accepts all calls

[CAMEL-27710](https://issues.apache.org/jira/browse/CAMEL-27710)

camel-fop: remove stale JDK 25 note and update FOP doc links

[CAMEL-27709](https://issues.apache.org/jira/browse/CAMEL-27709)

camel-milo - the certificateValidator option of milo-server fails the server start

[CAMEL-27708](https://issues.apache.org/jira/browse/CAMEL-27708)

camel-consul - the aclToken is sent as a query parameter, and received events are logged at INFO

[CAMEL-27702](https://issues.apache.org/jira/browse/CAMEL-27702)

camel-ssh: no-op channelOpenTimeout, idleTimeout 0, NPEs on channel open and missing key

[CAMEL-27695](https://issues.apache.org/jira/browse/CAMEL-27695)

camel-telegram - TelegramConfiguration.toString() shows the authorizationToken

[CAMEL-27694](https://issues.apache.org/jira/browse/CAMEL-27694)

camel-aws-bedrock - guardrailTrace=true switches the stream guardrail to asynchronous processing

[CAMEL-27683](https://issues.apache.org/jira/browse/CAMEL-27683)

camel-slack - webhookUrl is not marked as a secret option

[CAMEL-27671](https://issues.apache.org/jira/browse/CAMEL-27671)

camel-huggingface - the generated Python handler holds the auth token and unescaped option values

[CAMEL-27669](https://issues.apache.org/jira/browse/CAMEL-27669)

camel-rest - producer component options on the rest URI are sent as query parameters when the producer component comes from the rest configuration

[CAMEL-27668](https://issues.apache.org/jira/browse/CAMEL-27668)

camel-solr - certificatePath and sslContextParameters are ignored without enableSSL, and certificatePath accepts http URLs

[CAMEL-27667](https://issues.apache.org/jira/browse/CAMEL-27667)

camel-aws - useSessionCredentials without keys falls back to the default credentials chain

[CAMEL-27665](https://issues.apache.org/jira/browse/CAMEL-27665)

camel-geocoder - proxyAuthMethod Digest sends Basic proxy credentials

[CAMEL-27664](https://issues.apache.org/jira/browse/CAMEL-27664)

camel-weather - the CamelWeatherQuery header and the debug log contain the appid

[CAMEL-27663](https://issues.apache.org/jira/browse/CAMEL-27663)

camel-azure-iothub - the device client pool reuses a client for a connection string with another key

[CAMEL-27634](https://issues.apache.org/jira/browse/CAMEL-27634)

camel-cron: 7-part schedule fails with spring; cronService ignores unknown names and ids

[CAMEL-27632](https://issues.apache.org/jira/browse/CAMEL-27632)

camel-pgvector: embeddings transformer writes invalid JSON, dataSource not marked required

[CAMEL-27628](https://issues.apache.org/jira/browse/CAMEL-27628)

camel-iggy: streamId and stream override, consumersCount, partitioning binding, labels

[CAMEL-27627](https://issues.apache.org/jira/browse/CAMEL-27627)

camel-asterisk: producer gets all events, no port option, name unset, no security label

[CAMEL-27626](https://issues.apache.org/jira/browse/CAMEL-27626)

camel-xchange: currencyPair option not validated, doc promises trading, no API key options

[CAMEL-27625](https://issues.apache.org/jira/browse/CAMEL-27625)

camel-ibm-watson-speech-to-text: health check options unused, unused label, header metadata

[CAMEL-27624](https://issues.apache.org/jira/browse/CAMEL-27624)

camel-arangodb: endpoint shuts down a shared client, host without port uses port 0

[CAMEL-27623](https://issues.apache.org/jira/browse/CAMEL-27623)

camel-aws2-ecs: operation required despite header, header labels, unused label path

[CAMEL-27621](https://issues.apache.org/jira/browse/CAMEL-27621)

camel-scheduler: doc page says timer exchange properties are set without includeMetadata

[CAMEL-27620](https://issues.apache.org/jira/browse/CAMEL-27620)

camel-browse: filter also hides messages from the consumer; browse keeps live exchanges

[CAMEL-27619](https://issues.apache.org/jira/browse/CAMEL-27619)

camel-jsch: known\_hosts default fails, keyboard-interactive, global logger, chmod, metadata

[CAMEL-27618](https://issues.apache.org/jira/browse/CAMEL-27618)

camel-azure-cosmosdb: unchecked item partition key, no-op option, headers missing in metadata

[CAMEL-27617](https://issues.apache.org/jira/browse/CAMEL-27617)

camel-elasticsearch: scroll with disconnect, skipped cleanup on failure, sniffer delay unused

[CAMEL-27616](https://issues.apache.org/jira/browse/CAMEL-27616)

camel-spring-redis: ZREMRANGEBYSCORE Long score range, syntax typo, required flags, labels

[CAMEL-27615](https://issues.apache.org/jira/browse/CAMEL-27615)

camel-aws2-redshift: no paging, listStatements filters, missing headers, metadata gaps

[CAMEL-27614](https://issues.apache.org/jira/browse/CAMEL-27614)

camel-printer: NPE with sendToPrinter=false, silent doc flavor fallback, missing defaults

[CAMEL-27613](https://issues.apache.org/jira/browse/CAMEL-27613)

camel-mustache: single delimiter option ignored, wrong delimiter defaults, stale Javadoc

[CAMEL-27612](https://issues.apache.org/jira/browse/CAMEL-27612)

camel-weather: consumer polls every 500 ms, httpClient closed on stop, weatherApi, metadata

[CAMEL-27611](https://issues.apache.org/jira/browse/CAMEL-27611)

camel-bonita: login per request, processName search, missing required flags, fixed path

[CAMEL-27610](https://issues.apache.org/jira/browse/CAMEL-27610)

camel-spring: a spring-event component not created by SpringCamelContext gets no events

[CAMEL-27609](https://issues.apache.org/jira/browse/CAMEL-27609)

camel-ldif: non-URL body with allowUrlBody gives a raw IllegalArgumentException; doc path name

[CAMEL-27608](https://issues.apache.org/jira/browse/CAMEL-27608)

camel-langchain4j-web-search: no component options, required options that have defaults

[CAMEL-27607](https://issues.apache.org/jira/browse/CAMEL-27607)

camel-jsonata: stream leak with header template, expression reparsed, unused options

[CAMEL-27606](https://issues.apache.org/jira/browse/CAMEL-27606)

camel-influxdb2: PING creates org/bucket, writePrecision ignored for Point, metadata fixes

[CAMEL-27605](https://issues.apache.org/jira/browse/CAMEL-27605)

camel-infinispan-embedded: unused eventTypes, endpoint options ignored, header metadata

[CAMEL-27604](https://issues.apache.org/jira/browse/CAMEL-27604)

camel-google-firestore: realtime listener errors lost, nested merge fields, metadata gaps

[CAMEL-27603](https://issues.apache.org/jira/browse/CAMEL-27603)

camel-file-watch: events parsing, pollThreads re-hashes tree, recursive=false, metadata gaps

[CAMEL-27602](https://issues.apache.org/jira/browse/CAMEL-27602)

camel-event: backpressurePolicy=Fail only drops; ExchangeAsyncProcessingStarted never fires

[CAMEL-27601](https://issues.apache.org/jira/browse/CAMEL-27601)

camel-cassandraql: unused clusterName, limit\_n case, silent extraTypeCodecs, metadata gaps

[CAMEL-27600](https://issues.apache.org/jira/browse/CAMEL-27600)

camel-azure-iothub: HTTPS always fails, fixed UTF-8 encoding, client open ignores sendTimeout

[CAMEL-27599](https://issues.apache.org/jira/browse/CAMEL-27599)

camel-ai-prompt: endpoint argument.\* options replace the component arguments

[CAMEL-27592](https://issues.apache.org/jira/browse/CAMEL-27592)

camel-cluster - ClusteredRoutePolicy: a route added while the node loses the leadership keeps running on a node that is not the leader, and after a CamelContext stop and start the leader never starts its routes

[CAMEL-27591](https://issues.apache.org/jira/browse/CAMEL-27591)

camel-jms, camel-sjms - a request timeout handed to the timeout executor after the reply manager stopped is dropped, and the exchange never completes

[CAMEL-27590](https://issues.apache.org/jira/browse/CAMEL-27590)

camel-redis - RedisAggregationRepository with optimistic=true never completes a stored group, and cannot add to it with a strategy that changes the old exchange

[CAMEL-27589](https://issues.apache.org/jira/browse/CAMEL-27589)

camel-core - Aggregate EIP with optimistic locking and closeCorrelationKeyOnCompletion can still start a group for a closed key, and send it as a second aggregate

[CAMEL-27588](https://issues.apache.org/jira/browse/CAMEL-27588)

camel-jms - a temporary reply queue refresh that races the consumer's resolve leaves replyTo null for good, and every InOut request fails until the next connection failure

[CAMEL-27587](https://issues.apache.org/jira/browse/CAMEL-27587)

camel-master - a start of the delegated consumer that finishes after the master consumer was stopped and started again replaces the new delegated consumer, which then runs on after the leadership is lost

[CAMEL-27586](https://issues.apache.org/jira/browse/CAMEL-27586)

camel-kafka - asynchronous manual commit: a commit() of a record polled before a rebalance is made after the partition is assigned back, and a late commit callback moves the offset repository back

[CAMEL-27585](https://issues.apache.org/jira/browse/CAMEL-27585)

camel-kubernetes - a cluster view stopped while it takes an empty lease leaves the lease naming its pod, so no other pod leads while that pod stays ready

[CAMEL-27584](https://issues.apache.org/jira/browse/CAMEL-27584)

camel-file - idempotent read lock: with readLockIdempotentReleaseAsync and a delay over 30 seconds, a release pending at stop is dropped and the file is never picked up again

[CAMEL-27583](https://issues.apache.org/jira/browse/CAMEL-27583)

camel-core - RebalancingCamelClusterService: one failed rebalancing pass ends the rebalancing for good, and each stop and start of the service adds another chain of passes

[CAMEL-27582](https://issues.apache.org/jira/browse/CAMEL-27582)

camel-thrift - the producer ignores the key managers of sslContextParameters, so it cannot authenticate with a client certificate

[CAMEL-27578](https://issues.apache.org/jira/browse/CAMEL-27578)

camel-exe - CamelExeBootstrapTest fails every Windows build that does not build the native exe

[CAMEL-27576](https://issues.apache.org/jira/browse/CAMEL-27576)

camel-ai-resource: uriTemplate matcher fails on long path-segment values

[CAMEL-27575](https://issues.apache.org/jira/browse/CAMEL-27575)

camel-ibm-watsonx-data - the oauthProfile token is sent to IBM Cloud IAM as an API key and never renewed

[CAMEL-27570](https://issues.apache.org/jira/browse/CAMEL-27570)

camel-ibm-watsonx-ai - the tool calling loop drops the conversation, oauthProfile sends its token to IAM, forecast drops its parameters, and three headers are never read

[CAMEL-27569](https://issues.apache.org/jira/browse/CAMEL-27569)

sendTimeout is ignored for String and Reader websocket messages

[CAMEL-27567](https://issues.apache.org/jira/browse/CAMEL-27567)

camel-file - FileLockClusterView: a lock file open that timed out leaves a file open that releases the leader's lock when the garbage collector closes it, so a member in another JVM can become a second leader

[CAMEL-27566](https://issues.apache.org/jira/browse/CAMEL-27566)

camel-file - FileLockClusterView: a member that lost the leadership and failed one attempt to take it back backs off for good, so a cluster with no other member stays without a leader

[CAMEL-27564](https://issues.apache.org/jira/browse/CAMEL-27564)

camel-mcp-server - an ai-tool whose schema is not a valid JSON Schema fails the startup, is hidden or is served, depending on the protocol era

[CAMEL-27563](https://issues.apache.org/jira/browse/CAMEL-27563)

camel-ai-resource - a uriTemplate variable matches a dot segment that is percent-encoded or followed by path parameters

[CAMEL-27542](https://issues.apache.org/jira/browse/CAMEL-27542)

camel-core - when the InMemorySagaService stops, a caller that waits for the outcome of a saga finalization that is still running waits until the shutdown timeout

[CAMEL-27537](https://issues.apache.org/jira/browse/CAMEL-27537)

camel-xmpp - a route stopped while the consumer's delayed start waits for the account's connection is started again by that delayed start, and keeps the connection open

[CAMEL-27536](https://issues.apache.org/jira/browse/CAMEL-27536)

camel-kafka - a suspended route with the pausable EIP keeps consuming: the consumer listener resumes the paused partitions on the next poll

[CAMEL-27534](https://issues.apache.org/jira/browse/CAMEL-27534)

camel-jms - with asyncStartListener=true, a consumer suspended or resumed before its listener container started keeps consuming, or runs it with doubled consumers

[CAMEL-27533](https://issues.apache.org/jira/browse/CAMEL-27533)

camel-hazelcast - ReplicatedHazelcastAggregationRepository with optimistic=true never updates or completes a stored group, and loses a message when two members start the same group

[CAMEL-27531](https://issues.apache.org/jira/browse/CAMEL-27531)

camel-mail - the mail of an exchange that completes after the poll (pollEnrich, ConsumerTemplate) is not marked with disconnect=true, or another mail is marked when the folder is closed in between

[CAMEL-27530](https://issues.apache.org/jira/browse/CAMEL-27530)

camel-mllp - the producer adds an idle check chain on every reconnect and on every restart, and process() on a stopped producer leaves a connection open with no idle check

[CAMEL-27529](https://issues.apache.org/jira/browse/CAMEL-27529)

camel-mail - consumers that share an idempotent repository route the same mail twice with the default idempotentRepositoryRemoveOnCommit=true

[CAMEL-27528](https://issues.apache.org/jira/browse/CAMEL-27528)

camel-disruptor - a thread interrupted while it waits for the event handlers to start or stop loops forever and floods the log

[CAMEL-27527](https://issues.apache.org/jira/browse/CAMEL-27527)

camel-disruptor - when a consumer is added or removed, producers that publish at that moment can lose their messages or wait forever, and the backlog of a queue without consumer is partly dropped

[CAMEL-27519](https://issues.apache.org/jira/browse/CAMEL-27519)

camel-disruptor - when the new Disruptor of a reconfiguration fails to start, every producer of the queue waits forever, also with a timeout

[CAMEL-27518](https://issues.apache.org/jira/browse/CAMEL-27518)

camel-netty - with a TimeoutCorrelationManagerSupport, a request whose correlation id is used by another request that waits for its reply leaves that request waiting forever

[CAMEL-27517](https://issues.apache.org/jira/browse/CAMEL-27517)

camel-netty - a TimeoutCorrelationManagerSupport bean used by two producers is stopped when one of them stops, so the requests of the other never time out or are completed by that stop

[CAMEL-27514](https://issues.apache.org/jira/browse/CAMEL-27514)

camel-jbang - the AI commands reject an OpenAI-compatible --url that ends with /v1 or needs the API key on /v1/models

[CAMEL-27513](https://issues.apache.org/jira/browse/CAMEL-27513)

camel-jbang - camel explain prints no explanation with an OpenAI-compatible or Gemini provider

[CAMEL-27510](https://issues.apache.org/jira/browse/CAMEL-27510)

camel-azure-servicebus - the Camel lock renewer shares the timer thread of the period task scheduler: a slow periodic task lets message locks expire, and every consumer start leaves one more renewer task registered

[CAMEL-27509](https://issues.apache.org/jira/browse/CAMEL-27509)

camel-infinispan - a stopping cluster view keeps the leadership while it waits for its leadership thread, and the stop can take twice the shutdown timeout

[CAMEL-27507](https://issues.apache.org/jira/browse/CAMEL-27507)

camel-vertx-websocket - the route continues on the Vert.x event loop after a send, and a producer that must connect there deadlocks

[CAMEL-27506](https://issues.apache.org/jira/browse/CAMEL-27506)

camel-xmpp - with testConnectionOnStartup=false the consumer stops trying to start after one failed login or room entry, and the route stays Started without consuming

[CAMEL-27503](https://issues.apache.org/jira/browse/CAMEL-27503)

camel-milo - a value that a replaced connection still had queued is delivered after the loss report of its replacement, so the node shows Good while communication is lost

[CAMEL-27502](https://issues.apache.org/jira/browse/CAMEL-27502)

camel-hazelcast - stopping a transacted hazelcast-seda route rolls back an exchange that is still being routed, so its message is consumed again

[CAMEL-27501](https://issues.apache.org/jira/browse/CAMEL-27501)

camel-core - Wire Tap EIP: on a thread pool that is shut down every tap is lost silently and counted as pending for ever

[CAMEL-27499](https://issues.apache.org/jira/browse/CAMEL-27499)

camel-core - Threads EIP: an exchange handed to a thread pool that is shut down is dropped, and its caller waits for ever

[CAMEL-27497](https://issues.apache.org/jira/browse/CAMEL-27497)

camel-elasticsearch / camel-opensearch - apiKey fails when user is set without a password

[CAMEL-27496](https://issues.apache.org/jira/browse/CAMEL-27496)

camel-google-pubsub - a subscriber loop that ends with an error (non-retryable error, Error, async credentials failure) is never started again while the route and its health check stay UP

[CAMEL-27495](https://issues.apache.org/jira/browse/CAMEL-27495)

camel-google-pubsub - with synchronousPull, a pull that fails at once (credentials that cannot be loaded) is retried in a tight loop, with a stack trace in the log for each attempt

[CAMEL-27494](https://issues.apache.org/jira/browse/CAMEL-27494)

camel-google-secret-manager - a Pub/Sub subscriber of the secret refresh task that fails once is never started again, so later secret rotations no longer reload the CamelContext

[CAMEL-27493](https://issues.apache.org/jira/browse/CAMEL-27493)

camel-ibm-secrets-manager - one failed poll of IBM Event Streams ends the secret refresh task for good, without a log line, so later secret rotations no longer reload the CamelContext

[CAMEL-27492](https://issues.apache.org/jira/browse/CAMEL-27492)

camel-smpp - a session lost while another reconnect still holds the lock is never reconnected, and a reconnect attempt that outlives a stop closes the session of the next start

[CAMEL-27491](https://issues.apache.org/jira/browse/CAMEL-27491)

camel-smpp - a bind the SMSC rejects while the consumer or producer starts runs the reconnect inside start(): the start does not return and a stop waits for it

[CAMEL-27490](https://issues.apache.org/jira/browse/CAMEL-27490)

camel-aws-secrets-manager - a CloudTrail or SQS call of the refresh task that does not get an answer holds the thread of every periodic task of the CamelContext

[CAMEL-27489](https://issues.apache.org/jira/browse/CAMEL-27489)

camel-core - two context reloads at the same time leave a copy of every route in the CamelContext

[CAMEL-27488](https://issues.apache.org/jira/browse/CAMEL-27488)

camel-aws-secrets-manager, camel-hashicorp-vault - a failed reload after a secret update is never tried again, and the routes that did not start stay stopped

[CAMEL-27487](https://issues.apache.org/jira/browse/CAMEL-27487)

ScheduledPollConsumer stops polling after a java.lang.Error, but the route stays Started and the health check stays UP

[CAMEL-27482](https://issues.apache.org/jira/browse/CAMEL-27482)

camel-vertx-websocket - a RAW value in the query of a remote WebSocket URI is sent decoded, so + becomes a space and & splits the value

[CAMEL-27481](https://issues.apache.org/jira/browse/CAMEL-27481)

camel-vertx-websocket - a consumeAsClient consumer passes the received messages to the route out of order

[CAMEL-27478](https://issues.apache.org/jira/browse/CAMEL-27478)

camel-ftp - the health checks of two producers to the same host have the same id: stopping one removes the check of the other, and the checks then connect the stopped producer

[CAMEL-27477](https://issues.apache.org/jira/browse/CAMEL-27477)

camel-ftp - the producer health check waits for the whole upload in progress, so readiness times out during a long but healthy upload

[CAMEL-27476](https://issues.apache.org/jira/browse/CAMEL-27476)

camel-jbang - camel run --kamelets-version does not win over the camel-kamelets jar of the launcher

[CAMEL-27460](https://issues.apache.org/jira/browse/CAMEL-27460)

camel-azure-iothub - a device client is closed as idle after a long send or a slow open, so a slow hub gets a new connection for every message

[CAMEL-27459](https://issues.apache.org/jira/browse/CAMEL-27459)

camel-aws2-kinesis - an Error in one run of the shard monitor stops it for good, without a log line: shards created by a later split or merge are never read

[CAMEL-27458](https://issues.apache.org/jira/browse/CAMEL-27458)

camel-aws2-kinesis - the consumer is reported ready and healthy while ListShards fails, and reads nothing

[CAMEL-27457](https://issues.apache.org/jira/browse/CAMEL-27457)

camel-aws2-s3 - streaming upload: after a stop and start of the same producer the next exchange is added to the completed upload and lost, and a stop that fails on S3 leaves the timeout task running

[CAMEL-27456](https://issues.apache.org/jira/browse/CAMEL-27456)

camel-aws2-s3 - streaming upload with timestampGroupingEnabled mixes the bytes of exchanges sent concurrently in one object, and the timeout flush can cut an exchange into two objects

[CAMEL-27455](https://issues.apache.org/jira/browse/CAMEL-27455)

camel-aws2-s3 - streaming upload: a failed streamingUploadTimeout upload drops acknowledged data, and a failed exchange is stored twice after redelivery

[CAMEL-27453](https://issues.apache.org/jira/browse/CAMEL-27453)

camel-file - starting directory check: normalize paths without special prefixes

[CAMEL-27452](https://issues.apache.org/jira/browse/CAMEL-27452)

camel-package-maven-plugin - option and header descriptions lose the text between angle brackets in the catalog, the docs and the endpoint DSL

[CAMEL-27449](https://issues.apache.org/jira/browse/CAMEL-27449)

camel-crypto-pgp - decrypt OCB (AEAD) messages of current GnuPG, which are integrity protected

[CAMEL-27445](https://issues.apache.org/jira/browse/CAMEL-27445)

camel-resilience4j - a call that times out while it waits for a thread still runs later, in asynchronous mode and in synchronous mode with a bulkhead

[CAMEL-27444](https://issues.apache.org/jira/browse/CAMEL-27444)

camel-resilience4j - in asynchronous mode, when 1000 timeouts are pending, a call fails with RejectedExecutionException after it was submitted, and still runs

[CAMEL-27443](https://issues.apache.org/jira/browse/CAMEL-27443)

camel-resilience4j - Circuit Breaker EIP: in synchronous mode with a timeout, a full thread pool runs the call on the route thread, where the timeout never fires

[CAMEL-27439](https://issues.apache.org/jira/browse/CAMEL-27439)

camel-core - Aggregate EIP: a route stop and start resets the redelivery count of recovered exchanges, so they get more than maximumRedeliveries attempts

[CAMEL-27438](https://issues.apache.org/jira/browse/CAMEL-27438)

camel-core - ThrottlingExceptionRoutePolicy: when resuming the consumer fails in the half open check, the circuit stays open for good

[CAMEL-27437](https://issues.apache.org/jira/browse/CAMEL-27437)

camel-core - ThrottlingInflightRoutePolicy resumes the consumer while the circuit of a ThrottlingExceptionRoutePolicy on the same route is open

[CAMEL-27436](https://issues.apache.org/jira/browse/CAMEL-27436)

camel-sql - JdbcOrphanLockAwareIdempotentRepository: after another instance took a key over, the old holder removes and keeps alive the lease of the new holder

[CAMEL-27435](https://issues.apache.org/jira/browse/CAMEL-27435)

camel-sjms - connection recovery can leave the consumer without JMS consumers, leak a connection after stop, and stop working after an Error

[CAMEL-27434](https://issues.apache.org/jira/browse/CAMEL-27434)

camel-salesforce - Pub/Sub consumer: a route stop during a resubscribe leaves the subscription open, and a stream ended by the server is not resubscribed

[CAMEL-27433](https://issues.apache.org/jira/browse/CAMEL-27433)

camel-kafka - KafkaChangelog.stop() closes the consumer while the background thread is in poll(), so the stop fails and leaks the producer

[CAMEL-27432](https://issues.apache.org/jira/browse/CAMEL-27432)

camel-kafka - KafkaIdempotentRepository applies an older record of a key over a newer local add or remove, so a redelivery is dropped or a duplicate accepted

[CAMEL-27431](https://issues.apache.org/jira/browse/CAMEL-27431)

camel-azure-eventhubs - with an asynchronous route a checkpoint can pass an event still being processed (lost after a stop or rebalance), and the stored checkpoint can move backwards

[CAMEL-27430](https://issues.apache.org/jira/browse/CAMEL-27430)

camel-support - FileIdempotentRepository: a remove or a trunk rewrites the file store in place, so a JVM stop or an I/O error during the rewrite loses the stored keys

[CAMEL-27423](https://issues.apache.org/jira/browse/CAMEL-27423)

camel-support - the body origin of a split item names the split, not the consumer

[CAMEL-27422](https://issues.apache.org/jira/browse/CAMEL-27422)

camel-core - Aggregate EIP: when a recoverable repository throws while confirming a discarded group, the recover task sends the discarded group

[CAMEL-27419](https://issues.apache.org/jira/browse/CAMEL-27419)

camel-kafka - with batching, a resume keeps the records held for an incomplete batch and the offset recorded before it, and the committed offset can move back

[CAMEL-27418](https://issues.apache.org/jira/browse/CAMEL-27418)

camel-wal - WriteAheadResumeStrategy.start() truncates the log before the carried unconfirmed entries are written again, so a crash, an error or a power loss in start() loses them

[CAMEL-27417](https://issues.apache.org/jira/browse/CAMEL-27417)

camel-core - in-memory saga: compensate() and complete() report success while another compensation or completion is still running, which then fails

[CAMEL-27416](https://issues.apache.org/jira/browse/CAMEL-27416)

camel-base-engine - AsyncProcessorAwaitManager: interrupt can fail an exchange that already returned as done, and a second thread waiting for the same exchange hides the first

[CAMEL-27415](https://issues.apache.org/jira/browse/CAMEL-27415)

camel-mongodb - the change streams consumer retries a resume token that the oplog no longer has for as long as the route runs, and the route cannot start with it

[CAMEL-27414](https://issues.apache.org/jira/browse/CAMEL-27414)

camel-core - Supervising route controller: a route removed while its last restart attempt is marked exhausted stays exhausted, and the controller unhealthy, for ever

[CAMEL-27413](https://issues.apache.org/jira/browse/CAMEL-27413)

camel-seda - a SedaConsumer stopped and started again while its threads process exchanges runs more threads than concurrentConsumers, can be shut down while a thread processes an exchange, and can leave a thread spinning

[CAMEL-27412](https://issues.apache.org/jira/browse/CAMEL-27412)

camel-core - Aggregate EIP: a recover check that ends during a route restart can clear the snapshot of the new check, which then sends an exchange in progress again

[CAMEL-27411](https://issues.apache.org/jira/browse/CAMEL-27411)

camel-core - parallel Multicast, Split, Recipient List: the exchange can complete before the last part is aggregated, and a timeout can report the wrong index to the AggregationStrategy

[CAMEL-27410](https://issues.apache.org/jira/browse/CAMEL-27410)

camel-package-maven-plugin: the Endpoint DSL has no method for an option with both the consumer and the producer label

[CAMEL-27408](https://issues.apache.org/jira/browse/CAMEL-27408)

camel-groovy: testMarshalDOM of GroovyXmlDataFormatTest fails on Windows

[CAMEL-27407](https://issues.apache.org/jira/browse/CAMEL-27407)

camel-cxf: synchronous has the label producer in cxf and cxfrs, but the consumer uses it too

[CAMEL-27406](https://issues.apache.org/jira/browse/CAMEL-27406)

camel-alibaba-mns: the labels of operation, topicName, waitSeconds and CamelAlibabaMnsPriority do not match the code

[CAMEL-27401](https://issues.apache.org/jira/browse/CAMEL-27401)

camel-groovy: the index of a script validation error depends on the line separator of the platform

[CAMEL-27394](https://issues.apache.org/jira/browse/CAMEL-27394)

camel-xsd-json - an unknown JSON field can fail with the Woodstox error 'Trying to write END\_DOCUMENT when document has no root', and the real error is only suppressed

[CAMEL-27393](https://issues.apache.org/jira/browse/CAMEL-27393)

camel-catalog: the validation rejects a spring-ws producer URI whose address has a port

[CAMEL-27392](https://issues.apache.org/jira/browse/CAMEL-27392)

camel-spring-ws: three labels do not match the code, and the catalog lists type values that the endpoint URI does not take

[CAMEL-27390](https://issues.apache.org/jira/browse/CAMEL-27390)

camel-package-maven-plugin: on Windows the generated ModelWriter of camel-xml-io writes onFallback before the outputs of the circuit breaker

[CAMEL-27388](https://issues.apache.org/jira/browse/CAMEL-27388)

camel-alibaba-oss: region, accessKey and secretKey are marked as required, OSSHeaders lacks six producer headers, and labels do not match the code

[CAMEL-27385](https://issues.apache.org/jira/browse/CAMEL-27385)

camel-core - Scheduled poll consumer: a poll that runs over a stop and start can mark the restarted consumer ready or cancel its schedule

[CAMEL-27384](https://issues.apache.org/jira/browse/CAMEL-27384)

camel-file - with recursive=true and a done file with a fixed name, a poll deletes only the done file of the directory of its last file, and the next files of the other directories are consumed without a done file

[CAMEL-27383](https://issues.apache.org/jira/browse/CAMEL-27383)

camel-vertx-mqtt - the consumer stops reading after a restart on the connection of its producer, drops the messages a kept session sends right after the CONNACK, and does not redeliver a message that failed on two connections

[CAMEL-27382](https://issues.apache.org/jira/browse/CAMEL-27382)

camel-file - a done file with a fixed name kept for the files a poll left is deleted while the last file of that poll still routes: when the consumer stops, and with recursive=true when the next poll does not list a file in progress

[CAMEL-27378](https://issues.apache.org/jira/browse/CAMEL-27378)

camel-aws2-eventbridge - deleteQueueOnShutdown=false leaves an auto-created queue that is never used again

[CAMEL-27372](https://issues.apache.org/jira/browse/CAMEL-27372)

camel-cxf - a consumer in PAYLOAD mode does not treat a soap:Fault String body as a fault

[CAMEL-27370](https://issues.apache.org/jira/browse/CAMEL-27370)

camel-smb - when the server goes away, the next poll hangs in disconnect and blocks shutdown

[CAMEL-27368](https://issues.apache.org/jira/browse/CAMEL-27368)

camel-smb - sortBy with reverse: or ignoreCase: fails, and move with delete does not fail at startup

[CAMEL-27367](https://issues.apache.org/jira/browse/CAMEL-27367)

camel-smb - NullPointerException when no password is set

[CAMEL-27366](https://issues.apache.org/jira/browse/CAMEL-27366)

camel-mllp - the charset of a message: the producer ignores MSH-18, the CamelCharsetName exchange property wins over charsetName, and the CamelMllpCharset header is not MSH-18

[CAMEL-27365](https://issues.apache.org/jira/browse/CAMEL-27365)

camel-jbang - camel validate reports an invalid regular expression for an option value that is a property placeholder, such as RAW({{?include}})

[CAMEL-27364](https://issues.apache.org/jira/browse/CAMEL-27364)

camel-jbang - the dependencies of a Kamelet are resolved after the routes that use it, so a route that refers to a class of that dependency fails

[CAMEL-27363](https://issues.apache.org/jira/browse/CAMEL-27363)

camel-jbang - camel validate normalize turns setBody: constant: "" into constant: {}, so the expression is lost

[CAMEL-27362](https://issues.apache.org/jira/browse/CAMEL-27362)

camel-yaml-dsl - endpoint parameters: keys with a dash are turned into camelCase, which breaks map options such as cxf properties.\*

[CAMEL-27361](https://issues.apache.org/jira/browse/CAMEL-27361)

camel-core - an optional property placeholder {{?x}} in an endpoint path makes EndpointUriFactorySupport add the query with & instead of ?

[CAMEL-27360](https://issues.apache.org/jira/browse/CAMEL-27360)

camel-aws2-eventbridge - the SQS queue the consumer creates should only accept messages from its own EventBridge rule (aws:SourceArn condition)

[CAMEL-27358](https://issues.apache.org/jira/browse/CAMEL-27358)

camel-nats - the JetStream push consumer can skip messages after it subscribes again: old-stream messages still dispatched after the stream was created again, and an unsettled message forgotten before the new consumer delivered it

[CAMEL-27357](https://issues.apache.org/jira/browse/CAMEL-27357)

camel-a2a - the consumer loses task permits (maxConcurrentTasks) and leaves queued tasks waiting: a follow-up message on a running task, an async timeout as the task completes, a task queued while another ends

[CAMEL-27356](https://issues.apache.org/jira/browse/CAMEL-27356)

camel-resilience4j - in asynchronous mode, a blocking fallback after a timeout holds a timeout thread, and with 10 of them held the next timeouts do not fire

[CAMEL-27355](https://issues.apache.org/jira/browse/CAMEL-27355)

camel-rocketmq - an InOut request whose send succeeds while the producer stops is never completed, and a request that passed the running check creates a reply manager after the stop

[CAMEL-27354](https://issues.apache.org/jira/browse/CAMEL-27354)

camel-netty - with reuseChannel=true a failed exchange never gives its channel back to the producer pool

[CAMEL-27353](https://issues.apache.org/jira/browse/CAMEL-27353)

camel-kubernetes - a stopped cluster view closes the KubernetesClient set on the configuration, which the other views and the user still use

[CAMEL-27350](https://issues.apache.org/jira/browse/CAMEL-27350)

camel-alibaba-mns: the producer requires the AccessKey pair when the mnsClient option is set

[CAMEL-27349](https://issues.apache.org/jira/browse/CAMEL-27349)

camel-core - Idempotent Consumer: an exchange redelivered by the error handler of a calling route is dropped as a duplicate of itself, so the message is lost

[CAMEL-27341](https://issues.apache.org/jira/browse/CAMEL-27341)

camel-jbang - camel dependency list and camel export fail with the test plugin in a directory with Citrus tests

[CAMEL-27339](https://issues.apache.org/jira/browse/CAMEL-27339)

camel-jms, camel-sjms - a request that passed the running check before the producer stopped creates a reply manager after the stop, which is never stopped

[CAMEL-27338](https://issues.apache.org/jira/browse/CAMEL-27338)

camel-netty - a request that fails while it is set up on its pooled channel (before it is sent) never gives the channel back to the producer pool

[CAMEL-27337](https://issues.apache.org/jira/browse/CAMEL-27337)

camel-jgroups-raft - the cluster views of the namespaces of a node do not share the RaftHandle correctly: a late namespace never leads, stopping one disconnects the others, and without a configured handle a second namespace cannot start

[CAMEL-27336](https://issues.apache.org/jira/browse/CAMEL-27336)

camel-core - an evicted singleton producer (and the endpoint of a toD) is stopped while it is in use, and a stale eviction entry of ServicePool stops the wrong producer

[CAMEL-27335](https://issues.apache.org/jira/browse/CAMEL-27335)

camel-netty - stopping a producer that uses a TimeoutCorrelationManagerSupport correlation manager leaves its pending exchanges uncompleted

[CAMEL-27334](https://issues.apache.org/jira/browse/CAMEL-27334)

camel-netty - an exception on a pooled channel that no request uses yet keeps the next request on it from ever completing, even with requestTimeout

[CAMEL-27333](https://issues.apache.org/jira/browse/CAMEL-27333)

camel-sjms - after the temporary reply queue's connection fails, an InOut request waits for the new queue with no timeout, and for ever when the producer stops

[CAMEL-27332](https://issues.apache.org/jira/browse/CAMEL-27332)

camel-mllp - a connection accepted just before the consumer stops is served after the stop, and answers every message with a NACK

[CAMEL-27331](https://issues.apache.org/jira/browse/CAMEL-27331)

camel-core - Resequence EIP: batch mode loses the exchanges waiting for the current batch when the route is stopped and started

[CAMEL-27330](https://issues.apache.org/jira/browse/CAMEL-27330)

camel-mllp - maxConcurrentConsumers no longer limits the connections: extra connections are served instead of reset

[CAMEL-27326](https://issues.apache.org/jira/browse/CAMEL-27326)

camel-jbang - transient runs at the same time fail with InstanceAlreadyExistsException for the JMX name transform

[CAMEL-27325](https://issues.apache.org/jira/browse/CAMEL-27325)

camel-kafka - the Confluent protobuf deserializer fails with Kafka 4.4.0: upgrade the Confluent serializers to 8.4.1

[CAMEL-27324](https://issues.apache.org/jira/browse/CAMEL-27324)

camel-hazelcast - HazelcastIdempotentRepository without a Hazelcast instance cannot be started again: a route added again or a restarted CamelContext fails to start

[CAMEL-27323](https://issues.apache.org/jira/browse/CAMEL-27323)

camel-ignite - a route from one ignite-messaging topic to another sends each message back to the topic it came from, for ever

[CAMEL-27322](https://issues.apache.org/jira/browse/CAMEL-27322)

camel-file - a FileLockClusterView follower in the same JVM releases the leader's file lock, so a member in another JVM can become a second leader

[CAMEL-27321](https://issues.apache.org/jira/browse/CAMEL-27321)

camel-jms, camel-sjms - an InOut request registered or timed out around the reply manager stop is never completed (follow-up of CAMEL-24124)

[CAMEL-27320](https://issues.apache.org/jira/browse/CAMEL-27320)

camel-file - the idempotent read locks release another key when the route changes CamelFileName, so a rolled back file is never picked up again

[CAMEL-27319](https://issues.apache.org/jira/browse/CAMEL-27319)

camel-core - Throttle EIP: after the throttler was idle, a message without the limit header fails instead of using the old value

[CAMEL-27318](https://issues.apache.org/jira/browse/CAMEL-27318)

camel-kubernetes - each setDisabled change adds a chain of leadership refreshes, so the API server is polled more often after every rebalance

[CAMEL-27317](https://issues.apache.org/jira/browse/CAMEL-27317)

camel-kafka - an offset kept in the OffsetCache after a partition was lost, or after its commit failed on a revoke, is committed later and moves back the committed offset

[CAMEL-27316](https://issues.apache.org/jira/browse/CAMEL-27316)

camel-kafka - with batching, the records held for an incomplete batch are committed after their partition was revoked, which moves back the new owner's offset

[CAMEL-27315](https://issues.apache.org/jira/browse/CAMEL-27315)

camel-kubernetes - a lease holder that is not ready gives up the leadership and then reports itself as leader again on every poll

[CAMEL-27308](https://issues.apache.org/jira/browse/CAMEL-27308)

camel-kafka - ManualCommit logs under the BatchManualCommit logger

[CAMEL-27305](https://issues.apache.org/jira/browse/CAMEL-27305)

camel-kafka-share - the share consumer stops without logging an error when its poll fails with an Error

[CAMEL-27304](https://issues.apache.org/jira/browse/CAMEL-27304)

camel-tika - parse with tikaParseOutputFormat=html fails on a document without a title on JDK 21+

[CAMEL-27302](https://issues.apache.org/jira/browse/CAMEL-27302)

camel-jackson - SchemaHelper.isPojo counts a file body as a POJO

[CAMEL-27301](https://issues.apache.org/jira/browse/CAMEL-27301)

camel-jackson3 - converting a JsonNode to a Map fails with a NullPointerException when no exchange is given

[CAMEL-27300](https://issues.apache.org/jira/browse/CAMEL-27300)

camel-protobuf - protobuf-java 4.35.1 is older than the runtime that the Apicurio Registry 3.3.4 protobuf serde was generated for

[CAMEL-27298](https://issues.apache.org/jira/browse/CAMEL-27298)

camel-kafka - the consumer stops reading without logging an error when the value deserializer fails with an Error

[CAMEL-27297](https://issues.apache.org/jira/browse/CAMEL-27297)

camel-core - Aggregate EIP with optimistic locking and closeCorrelationKeyOnCompletion can start a new group for a key that is being closed

[CAMEL-27296](https://issues.apache.org/jira/browse/CAMEL-27296)

camel-kubernetes - a stopped KubernetesClusterView keeps reporting the leadership and keeps the lease, so no other pod can lead

[CAMEL-27294](https://issues.apache.org/jira/browse/CAMEL-27294)

camel-knative-http and camel-vertx-websocket - the route no longer holds a Vert.x worker thread while it waits for another thread

[CAMEL-27290](https://issues.apache.org/jira/browse/CAMEL-27290)

camel-kamelet - with the Kamelet EIP, the output data type of an action Kamelet is applied after the rest of the route

[CAMEL-27289](https://issues.apache.org/jira/browse/CAMEL-27289)

camel-core - the transformer registry uses the transformer of the from data type when the transformer of the to data type is not loaded yet

[CAMEL-27288](https://issues.apache.org/jira/browse/CAMEL-27288)

camel-atom - with the default options the consumer skips new entries for good: entries published before an edited entry, and entries with the same date

[CAMEL-27287](https://issues.apache.org/jira/browse/CAMEL-27287)

camel-quartz - with durableJob=true a route that was removed cannot be added again, and with a persistent job store the application does not start a second time

[CAMEL-27286](https://issues.apache.org/jira/browse/CAMEL-27286)

camel-consul - a route from a key/value or event consumer to a producer with another key writes, deletes or fires the key it came from

[CAMEL-27285](https://issues.apache.org/jira/browse/CAMEL-27285)

camel-spring - after a nested PROPAGATION\_REQUIRES\_NEW route of the same policy, the rest of the calling route runs as not transacted

[CAMEL-27284](https://issues.apache.org/jira/browse/CAMEL-27284)

camel-jpa - JpaMessageIdRepository: a concurrent add of the same message id fails instead of returning false on PostgreSQL and SQL Server

[CAMEL-27283](https://issues.apache.org/jira/browse/CAMEL-27283)

camel-core - Dynamic Router: an exception of the router expression after the second step is lost and the message goes on as a success

[CAMEL-27282](https://issues.apache.org/jira/browse/CAMEL-27282)

camel-kafka - with offsetRepository a consumer that gets a partition back writes its old offset when the partition is revoked again

[CAMEL-27266](https://issues.apache.org/jira/browse/CAMEL-27266)

camel-core - the body types of the binary and text-plain data types say a null body fails, but it stays null

[CAMEL-27265](https://issues.apache.org/jira/browse/CAMEL-27265)

camel-netty-http - chunked requests get no response on the shared HTTP server, and with disableStreamCache when the route does not read the body

[CAMEL-27264](https://issues.apache.org/jira/browse/CAMEL-27264)

camel-ftp - files polled with pollEnrich from sftp stay in the in-progress repository and are skipped until restart when the enriched exchange completes on another thread

[CAMEL-27261](https://issues.apache.org/jira/browse/CAMEL-27261)

camel-kamelet - Kamelet EIPs with the same name and options share one callback, so a message runs the nested steps of another route

[CAMEL-27260](https://issues.apache.org/jira/browse/CAMEL-27260)

camel-salesforce - NoClassDefFoundError com/google/protobuf/RuntimeVersion$RuntimeDomain outside the Camel build (protobuf-java 3.x from grpc)

[CAMEL-27259](https://issues.apache.org/jira/browse/CAMEL-27259)

camel-mongodb - insert of a byte\[\] body fails with ClassCastException

[CAMEL-27258](https://issues.apache.org/jira/browse/CAMEL-27258)

camel-kamelet - the output data type of a source Kamelet is applied after the consuming route instead of before it

[CAMEL-27255](https://issues.apache.org/jira/browse/CAMEL-27255)

camel-mllp - the initial read of a connection logs the data it received although logPhi is false

[CAMEL-27253](https://issues.apache.org/jira/browse/CAMEL-27253)

camel-ai-tool: documentation and error message inaccuracies (tags default pool, langchain4j-tools hint, mcp-server hints)

[CAMEL-27249](https://issues.apache.org/jira/browse/CAMEL-27249)

camel-openai, camel-spring-ai-chat - the description of the mcpServer option loses its <name> placeholders

[CAMEL-27248](https://issues.apache.org/jira/browse/CAMEL-27248)

camel-openai, camel-spring-ai-chat - the path of the mcpServer url is ignored, so an MCP server on another path is not reached

[CAMEL-27240](https://issues.apache.org/jira/browse/CAMEL-27240)

Fix flaky test KubernetesInformerLoopTest

[CAMEL-27239](https://issues.apache.org/jira/browse/CAMEL-27239)

camel-jpa: JpaConsumer.lockSkipLocked calls EntityManager.createQuery(CriteriaQuery), which does not exist in Jakarta Persistence 4.0

[CAMEL-27237](https://issues.apache.org/jira/browse/CAMEL-27237)

camel-jbang - export to camel-main turns on the health check without adding camel-health, so an exported platform-http application does not start

[CAMEL-27236](https://issues.apache.org/jira/browse/CAMEL-27236)

camel-platform-http-vertx - a form field whose name is not a valid header name fails the response with 500, after the route has run

[CAMEL-27235](https://issues.apache.org/jira/browse/CAMEL-27235)

camel-http-common - a form-urlencoded body with a field without = fails the request with 500 ("expected to be a pair"), for example on Spring Boot platform-http

[CAMEL-27233](https://issues.apache.org/jira/browse/CAMEL-27233)

camel-http - with OAuth2, a token endpoint on the same host and port as the API shuts down the connection pool, and the request fails

[CAMEL-27229](https://issues.apache.org/jira/browse/CAMEL-27229)

camel-ftp - ftps checks the server certificate against the JVM trust store when no trust store is configured

[CAMEL-27228](https://issues.apache.org/jira/browse/CAMEL-27228)

camel-vertx-http - an https:// address is called with TLS also when no sslContextParameters is configured

[CAMEL-27226](https://issues.apache.org/jira/browse/CAMEL-27226)

camel-google-drive, camel-google-mail - the OAuth access token is sent only in the Authorization header

[CAMEL-27224](https://issues.apache.org/jira/browse/CAMEL-27224)

camel-snmp - the trap consumer should apply snmpVersion and the SNMPv3 user and security level of its endpoint

[CAMEL-27220](https://issues.apache.org/jira/browse/CAMEL-27220)

camel-google-sheets - the x-struct transformer writes to the configured spreadsheet, and the access token is sent only in the Authorization header

[CAMEL-27219](https://issues.apache.org/jira/browse/CAMEL-27219)

camel-ai-tool - a configuration bean replaces the options set on the component or the endpoint, such as authorizationPolicy

[CAMEL-27218](https://issues.apache.org/jira/browse/CAMEL-27218)

camel-mongodb - the tls and tlsAllowInvalidHostnames options are not applied to the client created from hosts or connectionUriString

[CAMEL-27217](https://issues.apache.org/jira/browse/CAMEL-27217)

camel-platform-http-vertx - a route that calls vertx-http on the same Vert.x hangs for good once as many requests are in flight as worker threads

[CAMEL-27216](https://issues.apache.org/jira/browse/CAMEL-27216)

camel-cassandraql - stopping an idempotent, aggregation or key-value repository closes the CqlSession it was given

[CAMEL-27215](https://issues.apache.org/jira/browse/CAMEL-27215)

camel-jcache - an idempotent, aggregation or key-value repository that opens its cache from its configuration uses the closed cache after it is started again (route reload)

[CAMEL-27214](https://issues.apache.org/jira/browse/CAMEL-27214)

camel-ftp - the delete or move of a file that the route handed over to another thread (seda) runs on the connection of the consumer while the consumer uses it

[CAMEL-27213](https://issues.apache.org/jira/browse/CAMEL-27213)

camel-seda - a request-reply message that the producer discards (discardIfNoConsumers, discardWhenFull) waits for the timeout, or for ever with timeout=0

[CAMEL-27212](https://issues.apache.org/jira/browse/CAMEL-27212)

camel-resilience4j - Circuit Breaker EIP: in asynchronous mode a timeout does not fire while the calls block every thread of the pool, and after a route restart the calls with a timeout do not run

[CAMEL-27211](https://issues.apache.org/jira/browse/CAMEL-27211)

camel-tahu - a tahu-host consumer created again for the same host id (route reloaded or added again, another CamelContext) receives no message: the host application of the first consumer is reused

[CAMEL-27210](https://issues.apache.org/jira/browse/CAMEL-27210)

camel-box - the events consumer stops receiving events for good after Box could not be reached once, and routes an exchange without a body on every poll

[CAMEL-27209](https://issues.apache.org/jira/browse/CAMEL-27209)

camel-stream - a stream:http consumer with scanStream stops reading for good when the HTTP server cannot be reached or the connection is lost, also with retry=true

[CAMEL-27208](https://issues.apache.org/jira/browse/CAMEL-27208)

camel-grpc - a producer with streamRepliesTo completes a failed call as a success, so the error is lost

[CAMEL-27205](https://issues.apache.org/jira/browse/CAMEL-27205)

camel-spring-rabbitmq - maximumRetryAttempts doc wrong; DLQ needs routing key

[CAMEL-27204](https://issues.apache.org/jira/browse/CAMEL-27204)

camel-rest-openapi - spaces in consumes/produces turn into '+' in Accept

[CAMEL-27202](https://issues.apache.org/jira/browse/CAMEL-27202)

camel-docling - ocrLanguage ignored with docling-serve unless doOcr is set

[CAMEL-27200](https://issues.apache.org/jira/browse/CAMEL-27200)

camel-geocoder - language option is never used; reverse lookup lon not trimmed

[CAMEL-27199](https://issues.apache.org/jira/browse/CAMEL-27199)

camel-mail - searchTerm date pattern uses SS (milliseconds) instead of ss

[CAMEL-27198](https://issues.apache.org/jira/browse/CAMEL-27198)

camel-nats - JetStream producer ignores requestTimeout and jetstreamName

[CAMEL-27197](https://issues.apache.org/jira/browse/CAMEL-27197)

camel-pulsar - batcherBuilder cannot be set from a String (DEFAULT, KEY\_BASED)

[CAMEL-27194](https://issues.apache.org/jira/browse/CAMEL-27194)

camel-mongodb - insert with a byte\[\] body fails with a ClassCastException

[CAMEL-27193](https://issues.apache.org/jira/browse/CAMEL-27193)

camel-mongodb - readPreference and other connection options are never applied

[CAMEL-27192](https://issues.apache.org/jira/browse/CAMEL-27192)

camel-google-pubsub - publisher cache ignores ordering, no resumePublish

[CAMEL-27191](https://issues.apache.org/jira/browse/CAMEL-27191)

camel-google-bigquery - useAsInsertId fails on a non-String field

[CAMEL-27189](https://issues.apache.org/jira/browse/CAMEL-27189)

camel-google-storage - no type converter from String to StorageClass

[CAMEL-27188](https://issues.apache.org/jira/browse/CAMEL-27188)

camel-google-vertexai - resolves protobuf-java 3.25.5, endpoint fails to start

[CAMEL-27187](https://issues.apache.org/jira/browse/CAMEL-27187)

camel-google - OAuth login fails when scopes are set (calendar-stream always)

[CAMEL-27186](https://issues.apache.org/jira/browse/CAMEL-27186)

camel-azure-servicebus - enableDeadLettering description is wrong

[CAMEL-27185](https://issues.apache.org/jira/browse/CAMEL-27185)

camel-azure-servicebus - scheduledEnqueueTime option cannot be set from a URI

[CAMEL-27184](https://issues.apache.org/jira/browse/CAMEL-27184)

camel-azure-cosmosdb - producer ignores the create\*IfNotExists endpoint options

[CAMEL-27182](https://issues.apache.org/jira/browse/CAMEL-27182)

camel-azure-storage-datalake - missing fileName logs a WARN at every poll

[CAMEL-27180](https://issues.apache.org/jira/browse/CAMEL-27180)

camel-aws2-kinesis - shardClosed=fail fails every poll after a reshard, forever

[CAMEL-27173](https://issues.apache.org/jira/browse/CAMEL-27173)

camel-netty - an error or a message on an idle pooled channel is set on the exchange of the last request of that channel

[CAMEL-27172](https://issues.apache.org/jira/browse/CAMEL-27172)

camel-netty - requestTimeout is lost after the first reply on a channel used without the producer pool (producerPoolEnabled=false, reuseChannel=true)

[CAMEL-27171](https://issues.apache.org/jira/browse/CAMEL-27171)

camel-quartz - the Quartz poll scheduler fails to start when its trigger is already in the scheduler with the same cron

[CAMEL-27170](https://issues.apache.org/jira/browse/CAMEL-27170)

camel-core - Supervising route controller: stopRouteGroup and startRouteGroup bypass the supervisor, so a stopped route is restarted by its back-off task

[CAMEL-27169](https://issues.apache.org/jira/browse/CAMEL-27169)

camel-sql - onConsumeBatchComplete runs after a batch that a stopping consumer cut short, so it updates or deletes the rows that were not routed

[CAMEL-27168](https://issues.apache.org/jira/browse/CAMEL-27168)

camel-google-mail - the stream consumer marks as read the mail of the CamelGoogleMailId header as the route left it, so a route that removes the headers consumes the same mail at every poll

[CAMEL-27167](https://issues.apache.org/jira/browse/CAMEL-27167)

camel-alibaba-oss, camel-huaweicloud-obs - the consumers delete or move the object named by the headers as the route left them, not the one they consumed

[CAMEL-27166](https://issues.apache.org/jira/browse/CAMEL-27166)

camel-google-pubsub - with synchronousPull the consumer acks the ack id of the header as the route left it, so a route that removes or changes the headers never acks the message

[CAMEL-27165](https://issues.apache.org/jira/browse/CAMEL-27165)

camel-mongodb - connectionUriString is not marked secret, though it can hold a password

[CAMEL-27164](https://issues.apache.org/jira/browse/CAMEL-27164)

camel-core - with camel-jackson and camel-jackson3 on the classpath, an option on the jackson data format fails with a ClassCastException

[CAMEL-27160](https://issues.apache.org/jira/browse/CAMEL-27160)

camel-core - treat dynamic endpoint option values from the message as literals

[CAMEL-27159](https://issues.apache.org/jira/browse/CAMEL-27159)

camel-opa - avoid repeatedly validating unchanged malformed WASM data during polling

[CAMEL-27153](https://issues.apache.org/jira/browse/CAMEL-27153)

camel-jbang - the check for a direct: endpoint that no route consumes also runs in a folder under a parent project

[CAMEL-27152](https://issues.apache.org/jira/browse/CAMEL-27152)

camel-ai-tool - a tool call in flight fails when its route stops

[CAMEL-27149](https://issues.apache.org/jira/browse/CAMEL-27149)

camel-jbang - camel stop <pid> of the process that launched an integration fails with exit code 3, which breaks Citrus

[CAMEL-27146](https://issues.apache.org/jira/browse/CAMEL-27146)

camel-jbang - the AI write check for a returned resource: text reads only the script, not the other keys of the language

[CAMEL-27138](https://issues.apache.org/jira/browse/CAMEL-27138)

camel-alibaba-sls: the headers CamelAlibabaSlsLogStoreName and CamelAlibabaSlsLogstoreName are one header by default

[CAMEL-27137](https://issues.apache.org/jira/browse/CAMEL-27137)

camel-spring-ws: four WS-Addressing consumer test classes do not run, because their names end in Tests

[CAMEL-27132](https://issues.apache.org/jira/browse/CAMEL-27132)

camel-ai-observability-starter - the options are thread-local and do not reach the AI producers

[CAMEL-27119](https://issues.apache.org/jira/browse/CAMEL-27119)

camel-jms, camel-sjms - the consumer ignores exceptionHandler, and the errors of a request timeout and of a missing connection factory do not say why

[CAMEL-27114](https://issues.apache.org/jira/browse/CAMEL-27114)

camel-core - Rest DSL: bindingMode json starts without a JSON data format, and a missing HTTP component or data format is reported without the artifact to add

[CAMEL-27111](https://issues.apache.org/jira/browse/CAMEL-27111)

camel-kamelet - an unset optional placeholder among the Kamelet parameters makes the other parameters URL-encoded

[CAMEL-27104](https://issues.apache.org/jira/browse/CAMEL-27104)

camel-azure-files - a starting directory the share refuses to create, or a refused connection, fails the route start

[CAMEL-27103](https://issues.apache.org/jira/browse/CAMEL-27103)

camel-main - typeConverterStatisticsEnabled may have no effect, as the context is built before the option is applied

[CAMEL-27102](https://issues.apache.org/jira/browse/CAMEL-27102)

camel-alibaba-fc: with region and without endpoint, the client uses the host account-id.<region>.fc.aliyuncs.com

[CAMEL-27101](https://issues.apache.org/jira/browse/CAMEL-27101)

CloudEvent data type transformers - the source of azure-storage-queue, azure-storage-blob, google-pubsub and google-calendar-stream events is a value of each message

[CAMEL-27098](https://issues.apache.org/jira/browse/CAMEL-27098)

camel-pinecone - the pinecone:embeddings transformer sets the index name header to embeddings, which overrides the indexName option

[CAMEL-27097](https://issues.apache.org/jira/browse/CAMEL-27097)

Body types page - the application-json example still says the transformer takes any body

[CAMEL-27096](https://issues.apache.org/jira/browse/CAMEL-27096)

camel-main - camel.vault.cyberark.verifySsl is documented with the default false, and has no insecure:ssl marker

[CAMEL-27092](https://issues.apache.org/jira/browse/CAMEL-27092)

camel-alibaba-fc: region is marked as required, FCHeaders has no operation header, and FCProperties has unused texts

[CAMEL-27091](https://issues.apache.org/jira/browse/CAMEL-27091)

camel-mongodb-gridfs - each stop of the consumer leaves a thread waiting for ever for the polls

[CAMEL-27090](https://issues.apache.org/jira/browse/CAMEL-27090)

camel-smpp - a consumer or producer stopped while it waits to reconnect leaves the thread of the lost session waiting for ever

[CAMEL-27089](https://issues.apache.org/jira/browse/CAMEL-27089)

camel-core - parallel Multicast, Split and Recipient List: an exchange waiting for a part when its route is removed after a forced stop is never completed, and its caller waits for ever

[CAMEL-27088](https://issues.apache.org/jira/browse/CAMEL-27088)

camel-core - Delay, Throttle (asyncDelayed) and Threads EIP: an exchange queued in the thread pool when its route is removed after a forced stop is never completed, and its caller waits for ever

[CAMEL-27087](https://issues.apache.org/jira/browse/CAMEL-27087)

camel-coap - every stop of an observe consumer (observe=true) leaks the endpoint of its client: a bound UDP socket and its threads

[CAMEL-27086](https://issues.apache.org/jira/browse/CAMEL-27086)

camel-zookeeper - a consumer that is stopped and started again (route policy, JMX) never consumes again

[CAMEL-27085](https://issues.apache.org/jira/browse/CAMEL-27085)

camel-core - the inflight count of a route goes negative when it is removed while an exchange is still in flight and added again with the same id, so its next graceful stop does not wait

[CAMEL-27084](https://issues.apache.org/jira/browse/CAMEL-27084)

camel-jira - when the search for the latest issue fails at startup, the newIssues consumer routes the existing issues as new ones

[CAMEL-27083](https://issues.apache.org/jira/browse/CAMEL-27083)

camel-scheduler - a consumer that is stopped and started again never polls, and its stop can shut down the thread pool of the other routes of the same scheduler

[CAMEL-27081](https://issues.apache.org/jira/browse/CAMEL-27081)

camel-spring-boot - camel.main options that Camel moved, and unknown camel.main options, are ignored without a log line

[CAMEL-27080](https://issues.apache.org/jira/browse/CAMEL-27080)

camel-smb - a starting directory the server refuses to create fails the route start

[CAMEL-27079](https://issues.apache.org/jira/browse/CAMEL-27079)

camel-core - removeHeaders/removeProperties: excludePattern is described as comma separated, and the Java exclude patterns are lost when the route is dumped

[CAMEL-27078](https://issues.apache.org/jira/browse/CAMEL-27078)

camel-smb - a starting directory that cannot be created is logged as a failure to connect, or not at all

[CAMEL-27077](https://issues.apache.org/jira/browse/CAMEL-27077)

camel-quartz - a scheduler from the registry that is already running (spring-boot-starter-quartz) fails the jobs that fire before the CamelContext is fully started

[CAMEL-27076](https://issues.apache.org/jira/browse/CAMEL-27076)

camel-mdc - camel.routeId is the route that created the exchange, not the route being run

[CAMEL-27075](https://issues.apache.org/jira/browse/CAMEL-27075)

camel-kafka - a group.id set in additionalProperties is replaced by a generated group id

[CAMEL-27073](https://issues.apache.org/jira/browse/CAMEL-27073)

camel-main, camel-mdc - camel.mdc.customExchangeHeaders and camel.mdc.customExchangeProperties fail startup

[CAMEL-27072](https://issues.apache.org/jira/browse/CAMEL-27072)

camel-kamelet-main: Detect bundled Kamelets versions outside java.class.path

[CAMEL-27071](https://issues.apache.org/jira/browse/CAMEL-27071)

camel-micrometer / camel-opentelemetry-metrics - Both route policies on one route fail with ClassCastException, as they share an exchange property name

[CAMEL-27069](https://issues.apache.org/jira/browse/CAMEL-27069)

camel-main - an environment variable with underscores between the words of an option, such as CAMEL\_VAULT\_GCP\_SERVICE\_ACCOUNT\_KEY, fails the startup

[CAMEL-27067](https://issues.apache.org/jira/browse/CAMEL-27067)

camel-stream - a consumer with scanStream=true and readLine=false reads the stream but never routes the data

[CAMEL-27066](https://issues.apache.org/jira/browse/CAMEL-27066)

camel-azure-servicebus - the Camel lock renewer retries a failed renewal only on its next run, which can come after the lock expired

[CAMEL-27065](https://issues.apache.org/jira/browse/CAMEL-27065)

camel-core - a to with a Simple expression in its endpoint uri sends to the literal endpoint without any warning

[CAMEL-27064](https://issues.apache.org/jira/browse/CAMEL-27064)

camel-google-storage, camel-minio, camel-alibaba-mns - the consumers delete or move the object named by the headers as the route left them, not the one they consumed

[CAMEL-27063](https://issues.apache.org/jira/browse/CAMEL-27063)

camel-jms - a topic consumer with concurrentConsumers > 1 and no shared subscription processes every message once per consumer, with no warning

[CAMEL-27062](https://issues.apache.org/jira/browse/CAMEL-27062)

camel-cxf, camel-cxfrs - the producers ignore the former operationName header without a hint, and send it as an HTTP header

[CAMEL-27061](https://issues.apache.org/jira/browse/CAMEL-27061)

camel-spring-boot - properties under the removed camel.springboot. and camel.component.servlet.mapping. prefixes are ignored without a log line

[CAMEL-27060](https://issues.apache.org/jira/browse/CAMEL-27060)

camel-file, camel-ftp, camel-smb - idempotentRepository and idempotentKey are ignored without idempotent=true, and nothing says so

[CAMEL-27059](https://issues.apache.org/jira/browse/CAMEL-27059)

camel-kafka - a consumer without groupId joins a new generated consumer group at each start, and logs nothing about it

[CAMEL-27058](https://issues.apache.org/jira/browse/CAMEL-27058)

camel-bindy - fixed-length trim removes the value 0 of a number padded with '0', so it unmarshals to null or MIN\_VALUE

[CAMEL-27057](https://issues.apache.org/jira/browse/CAMEL-27057)

camel-jpa - skipLockedEntity does not skip a locked entity on PostgreSQL: the poll is rolled back and its entities are routed again

[CAMEL-27056](https://issues.apache.org/jira/browse/CAMEL-27056)

camel-mongodb - connectionUriString without hosts is not used: the endpoint connects with the MongoClient of the component or registry instead

[CAMEL-27054](https://issues.apache.org/jira/browse/CAMEL-27054)

camel-ftp - refuse a file or directory name with a carriage return or line feed

[CAMEL-27051](https://issues.apache.org/jira/browse/CAMEL-27051)

camel-sjms - pollEnrich and ConsumerTemplate read the body after the JMS session is closed, so an Artemis large message cannot be read

[CAMEL-27049](https://issues.apache.org/jira/browse/CAMEL-27049)

camel-main - mask the server and vault options flagged secret

[CAMEL-27047](https://issues.apache.org/jira/browse/CAMEL-27047)

camel-core - UnitOfWorkProducer (injected producers and @Produce proxies): a producer that throws before it calls the callback leaves the exchange in the inflight repository

[CAMEL-27046](https://issues.apache.org/jira/browse/CAMEL-27046)

camel-alibaba-eventbridge: region is marked as required instead of endpoint, and AlibabaEventBridgeHeaders has no operation header

[CAMEL-27044](https://issues.apache.org/jira/browse/CAMEL-27044)

camel-core - starting a route that is already started starts its consumer again without RoutePolicy.onStart, so a MasterRoutePolicy slave can consume

[CAMEL-27043](https://issues.apache.org/jira/browse/CAMEL-27043)

camel-paho-mqtt5 - manualAcksEnabled: the reconnect after a failed message hangs while another message is still in a synchronous route, and on Artemis the consumer ends up connected but idle, with messages lost

[CAMEL-27042](https://issues.apache.org/jira/browse/CAMEL-27042)

camel-paho-mqtt5 - a subscription the broker refuses (SUBACK reason code 0x80 or higher) is taken as a success, so the route starts and never receives a message

[CAMEL-27041](https://issues.apache.org/jira/browse/CAMEL-27041)

camel-paho-mqtt5 - a stop while the client connects fails to close it (32110), and the left-over client takes the session from the client of the next start

[CAMEL-27040](https://issues.apache.org/jira/browse/CAMEL-27040)

camel-paho-mqtt5 - manualAcksEnabled: an exchange that completes after the consumer stopped fails with a NullPointerException, or acknowledges a packet id on the client of the next start

[CAMEL-27039](https://issues.apache.org/jira/browse/CAMEL-27039)

camel-core - EventNotifierProducer (injected producers and @Produce proxies): a producer that calls the callback and then throws completes the exchange twice

[CAMEL-27038](https://issues.apache.org/jira/browse/CAMEL-27038)

camel-core - a route whose endpoint failed to create the consumer cannot be started again ("services" is null), and a further start starts it without a consumer

[CAMEL-27037](https://issues.apache.org/jira/browse/CAMEL-27037)

camel-zookeeper-master - a group closed while the client is disconnected, or while it waits for the answer of a create, leaves its znode in the group as long as the session lives

[CAMEL-27036](https://issues.apache.org/jira/browse/CAMEL-27036)

camel-alibaba-sms: region is marked as required, SMSHeaders has no operation header, and SMSProperties has unused texts

[CAMEL-27035](https://issues.apache.org/jira/browse/CAMEL-27035)

camel-alibaba-kms: a Map or POJO in the plaintext header is encrypted as its toString(), and an invalid numberOfBytes header fails every operation

[CAMEL-27034](https://issues.apache.org/jira/browse/CAMEL-27034)

camel-spring-ws: outputAction and faultAction have the label producer, but only the consumer uses them

[CAMEL-27033](https://issues.apache.org/jira/browse/CAMEL-27033)

camel-alibaba-mns: the producer and the consumer read the client again after initClient and can get null

[CAMEL-27032](https://issues.apache.org/jira/browse/CAMEL-27032)

camel-alibaba-eventbridge: a JSON text body or a Map body without an id fails with "Field id is required"

[CAMEL-27031](https://issues.apache.org/jira/browse/CAMEL-27031)

camel-mina-sftp - a rejected login is retried maximumReconnectAttempts times, so a wrong password is sent 3 to 6 times per poll

[CAMEL-27028](https://issues.apache.org/jira/browse/CAMEL-27028)

\[camel-jbang\] Log4J shutdownHook export not honored in main

[CAMEL-27027](https://issues.apache.org/jira/browse/CAMEL-27027)

camel-core: Message history fails with a NullPointerException when a body's class has no canonical name

[CAMEL-27023](https://issues.apache.org/jira/browse/CAMEL-27023)

camel-core - route templates: an aggregate completionSize, completionTimeout or completionPredicate, or an onException handled or retryWhile, given as an expression is shared by every route created from the template

[CAMEL-27022](https://issues.apache.org/jira/browse/CAMEL-27022)

camel-kafka - with consumersCount greater than 1, every consumer gets the same groupInstanceId and they fence each other

[CAMEL-27021](https://issues.apache.org/jira/browse/CAMEL-27021)

camel-core - transacted uses a new local JdbcTransactionManager when the registry has two or more transaction managers

[CAMEL-27019](https://issues.apache.org/jira/browse/CAMEL-27019)

camel-sftp - a wrong password is sent up to 18 times per poll, and the WARN does not say the login failed

[CAMEL-27018](https://issues.apache.org/jira/browse/CAMEL-27018)

camel-sftp - CamelContext.stop() can wait until the server answers again when a download hangs: after the interrupt, the poll changes back to its directory with the SftpOperations lock, and the consumer stop waits for that lock

[CAMEL-27017](https://issues.apache.org/jira/browse/CAMEL-27017)

camel-http - endpoint options authMethod=Bearer and authBearerToken never send the token, and authMethod=NTLM is ignored without authDomain

[CAMEL-27016](https://issues.apache.org/jira/browse/CAMEL-27016)

camel-mina-sftp - CamelContext.stop() waits until a hung upload ends: the producer stop waits for the MinaSftpOperations lock that the upload holds, also after the shutdown timeout

[CAMEL-27015](https://issues.apache.org/jira/browse/CAMEL-27015)

camel-aws2-s3, camel-azure-storage-blob, camel-aws2-sqs - the consumers delete or move the object named by the headers as the route left them, not the one they consumed

[CAMEL-27014](https://issues.apache.org/jira/browse/CAMEL-27014)

camel-jms - pollEnrich and ConsumerTemplate read the body after the JMS session is closed, so an Artemis large message cannot be read

[CAMEL-27013](https://issues.apache.org/jira/browse/CAMEL-27013)

camel-sql - JdbcOrphanLockAwareIdempotentRepository: after a database outage longer than lockMaxAgeMillis, an instance takes over the keys it still processes, so their messages are processed twice

[CAMEL-27011](https://issues.apache.org/jira/browse/CAMEL-27011)

camel-jdbc / camel-sql - outputType=StreamList with outputClass: a row that cannot be mapped is skipped by a redelivered split

[CAMEL-27010](https://issues.apache.org/jira/browse/CAMEL-27010)

camel-mongodb - stopping the tailable or change streams consumer waits without bound for its thread when that thread is blocked reading from a server that stopped answering

[CAMEL-27009](https://issues.apache.org/jira/browse/CAMEL-27009)

camel-core, camel-jms, camel-spring-rabbitmq - a consumer suspend or stop that blocks makes the stop outlast the shutdown timeout: name the consumer in the WARN, bound the listener container suspend/stop

[CAMEL-27008](https://issues.apache.org/jira/browse/CAMEL-27008)

camel-core - Aggregate EIP: when a recoverable repository throws while confirming an exchange that the recover task moved to the dead letter channel, it is moved there again

[CAMEL-27004](https://issues.apache.org/jira/browse/CAMEL-27004)

camel-jbang - outbound network calls, the rest: response bodies without a deadline, infra run --background output, camel debug, Vertex AI token, Quarkus offline cache

[CAMEL-27003](https://issues.apache.org/jira/browse/CAMEL-27003)

camel-alibaba-mns, camel-alibaba-oss: initClient can create two clients, and only one of them is closed

[CAMEL-27001](https://issues.apache.org/jira/browse/CAMEL-27001)

camel-sftp - CamelContext.stop() waits until a hung upload ends: the producer stop waits for the SftpOperations lock that the upload holds, also after the shutdown timeout

[CAMEL-27000](https://issues.apache.org/jira/browse/CAMEL-27000)

camel-ftp - after a read timeout the consumer keeps using the dead connection for the rest of the batch: every remaining file waits soTimeout and fails

[CAMEL-26999](https://issues.apache.org/jira/browse/CAMEL-26999)

camel-ftp - disconnecting waits up to soTimeout (5 minutes by default) for the reply to QUIT: CamelContext.stop() hangs when the FTP server stopped answering, and a failed poll waits once more before it connects again

[CAMEL-26997](https://issues.apache.org/jira/browse/CAMEL-26997)

camel-jdbc - outputType=StreamList with a fetch size fails on PostgreSQL: the producer commits before the route reads the stream, which closes the cursor

[CAMEL-26996](https://issues.apache.org/jira/browse/CAMEL-26996)

camel-jdbc / camel-sql - outputType=StreamList: once reading a row has failed, the iterator looks finished, so a redelivered split succeeds with part of the rows

[CAMEL-26995](https://issues.apache.org/jira/browse/CAMEL-26995)

camel-core - Aggregate EIP: when a recoverable repository throws while confirming a processed aggregated exchange, the recover task sends it again

[CAMEL-26993](https://issues.apache.org/jira/browse/CAMEL-26993)

camel-kafka - with manual commits, a rebalance or a stop commits records the route did not commit

[CAMEL-26992](https://issues.apache.org/jira/browse/CAMEL-26992)

camel-mongodb - a change stream that the consumer opens again before any exchange completed starts at the current time and skips the changes made in between

[CAMEL-26991](https://issues.apache.org/jira/browse/CAMEL-26991)

camel-sql: outputType=StreamList ignores the route transaction and the template options

[CAMEL-26990](https://issues.apache.org/jira/browse/CAMEL-26990)

camel-spring-rabbitmq - the consumer declares exchange, queue and binding only once, at start: the route does not start while RabbitMQ is down, and a queue the broker deleted is not declared again after a reconnect

[CAMEL-26989](https://issues.apache.org/jira/browse/CAMEL-26989)

camel-spring-rabbitmq - with ignoreDeclarationExceptions=true, a failed queue declaration stops the consumer from starting with "\`destination\` cannot be null"

[CAMEL-26988](https://issues.apache.org/jira/browse/CAMEL-26988)

camel-servlet: Rest DSL consumers ignore attachmentMultipartBinding, mapHttpMessageBody, logException and fileNameExtWhitelist

[CAMEL-26987](https://issues.apache.org/jira/browse/CAMEL-26987)

camel-jpa - the producer reuses the EntityManager of an exchange after its connection broke, so every redelivery fails with "JDBC begin transaction failed"

[CAMEL-26986](https://issues.apache.org/jira/browse/CAMEL-26986)

camel-jdbc - the producer does not close a connection that already reports isClosed(), so an Agroal pool loses one connection per connection error

[CAMEL-26985](https://issues.apache.org/jira/browse/CAMEL-26985)

camel-controlbus: stopping the route that routes the exchange waits for the shutdown timeout

[CAMEL-26984](https://issues.apache.org/jira/browse/CAMEL-26984)

camel-ftp: a directory listing refused by the server (e.g. PORT refused in active mode) is treated as an empty directory, nothing is logged

[CAMEL-26983](https://issues.apache.org/jira/browse/CAMEL-26983)

camel-jms, camel-sjms: a poison message is redelivered through the first step and skips the dead letter channel

[CAMEL-26982](https://issues.apache.org/jira/browse/CAMEL-26982)

camel-core: addTypeConverters(Object) does not use the given instance for non-static @Converter methods

[CAMEL-26981](https://issues.apache.org/jira/browse/CAMEL-26981)

camel-main: camel.dataformat.\* options are not applied to the data formats of the REST DSL binding

[CAMEL-26980](https://issues.apache.org/jira/browse/CAMEL-26980)

camel-core: throwException with an exception instance gets a suppressed exception added for every failed message

[CAMEL-26979](https://issues.apache.org/jira/browse/CAMEL-26979)

camel-quartz: quartz.properties at the classpath root or set by -Dorg.quartz.properties is silently ignored

[CAMEL-26978](https://issues.apache.org/jira/browse/CAMEL-26978)

camel-kafka: an async manual commit after an aggregator fails with ConcurrentModificationException

[CAMEL-26977](https://issues.apache.org/jira/browse/CAMEL-26977)

camel-file: idempotent=true or noop=true with readLock=idempotent never consumes a file

[CAMEL-26976](https://issues.apache.org/jira/browse/CAMEL-26976)

camel-xslt: transformerFactoryConfigurationStrategy ignored for the default factory, secureProcessing ignored with a saxonConfiguration bean

[CAMEL-26975](https://issues.apache.org/jira/browse/CAMEL-26975)

camel-csv: an empty header marshals Map rows as empty lines

[CAMEL-26972](https://issues.apache.org/jira/browse/CAMEL-26972)

camel-alibaba: fc and sms fail with NoSuchFieldError because tea-openapi is managed and tea-util is not

[CAMEL-26971](https://issues.apache.org/jira/browse/CAMEL-26971)

camel-alibaba-ots: initClient can create two clients, and a failed client creation leaks SDK threads

[CAMEL-26970](https://issues.apache.org/jira/browse/CAMEL-26970)

camel-azure-servicebus - an exchange that completes during a graceful stop cannot settle its message: deferShutdown closes the receiver (SDK V2 stack)

[CAMEL-26969](https://issues.apache.org/jira/browse/CAMEL-26969)

camel-azure-servicebus - the Camel lock renewer stops renewing a message lock after one transient renewal error

[CAMEL-26968](https://issues.apache.org/jira/browse/CAMEL-26968)

camel-aws2-kinesis - iteratorType LATEST: when the iterator of a shard expires before a record of it was routed, a new LATEST iterator skips the records stored in between

[CAMEL-26967](https://issues.apache.org/jira/browse/CAMEL-26967)

camel-kafka - breakOnFirstError with synchronous manual commits: a commitSync timeout in the break skips the failed record and the rest of the poll

[CAMEL-26965](https://issues.apache.org/jira/browse/CAMEL-26965)

camel-core - interceptSendToEndpoint: process returns a value other than the one its callback is called with

[CAMEL-26964](https://issues.apache.org/jira/browse/CAMEL-26964)

camel-jbang - camel run and camel export still fail on a stored plugin built for another Camel version (NoClassDefFoundError)

[CAMEL-26962](https://issues.apache.org/jira/browse/CAMEL-26962)

camel-jbang - The AI clients send temperature to Claude, which the current Claude models reject

[CAMEL-26954](https://issues.apache.org/jira/browse/CAMEL-26954)

camel-core - BacklogDebugger: an exchange that is single-stepped into a node replaces the exchange suspended there by a node breakpoint

[CAMEL-26953](https://issues.apache.org/jira/browse/CAMEL-26953)

camel-core - SendProcessor, the sync send of the producer cache and the send hook: a producer that calls the callback and then throws completes the exchange twice

[CAMEL-26952](https://issues.apache.org/jira/browse/CAMEL-26952)

camel-core - an Error of the onPrepare processor of a split, multicast or recipient list fails the whole exchange instead of only that part

[CAMEL-26951](https://issues.apache.org/jira/browse/CAMEL-26951)

camel-support - API components: a call refused by a shut down thread pool is dropped instead of failing the exchange

[CAMEL-26945](https://issues.apache.org/jira/browse/CAMEL-26945)

camel-core - the time an inflight exchange has been at its node is garbage: MessageHistory.getElapsedSinceCreated() subtracts wall clock millis from System.nanoTime()

[CAMEL-26943](https://issues.apache.org/jira/browse/CAMEL-26943)

camel-core - dev mode: after a failed reload, the reload of the fixed file fails with a duplicate route id

[CAMEL-26934](https://issues.apache.org/jira/browse/CAMEL-26934)

camel-jbang-plugin-kubernetes - --kube-config is ignored by delete, logs loops on a finished pod, and traits are dropped for CronJob and Knative

[CAMEL-26933](https://issues.apache.org/jira/browse/CAMEL-26933)

camel-jbang - plugins and launcher: export skips the Citrus tests, test init overwrites a test, generate rest writes broken routes, and camel.bat has LF line endings

[CAMEL-26932](https://issues.apache.org/jira/browse/CAMEL-26932)

camel-jbang-mcp - runtime tools act on another integration when given name, camel\_version\_list always fails, and camel\_get\_files returns files of any size

[CAMEL-26931](https://issues.apache.org/jira/browse/CAMEL-26931)

camel-jbang - standalone commands: dependency copy mixes library versions, a local camel-cli.properties hides the global one, and plugin add stores plugins that do not exist

[CAMEL-26930](https://issues.apache.org/jira/browse/CAMEL-26930)

camel-jbang - camel run, dev and debug: background=true in application.properties starts JVMs in a loop, flags lose to application.properties, and a route that fails to start exits 70

[CAMEL-26929](https://issues.apache.org/jira/browse/CAMEL-26929)

camel-jbang - camel get, cmd and stop: get consumer and get producer fail, an exact name also matches longer names, and cmd send without a name sends nothing

[CAMEL-26928](https://issues.apache.org/jira/browse/CAMEL-26928)

camel-file - jailStartingDirectory also checks links in consumer move targets

[CAMEL-26927](https://issues.apache.org/jira/browse/CAMEL-26927)

camel-wordpress - each endpoint should use its own site URL and credentials

[CAMEL-26926](https://issues.apache.org/jira/browse/CAMEL-26926)

camel-jbang: Spring Boot/Quarkus catalogs mix requested and server versions

[CAMEL-26925](https://issues.apache.org/jira/browse/CAMEL-26925)

camel-sftp - use remote file names literally when calling JSch

[CAMEL-26924](https://issues.apache.org/jira/browse/CAMEL-26924)

camel-jbang - camel run --logging-json writes no log file, so camel log shows nothing

[CAMEL-26915](https://issues.apache.org/jira/browse/CAMEL-26915)

camel-nats - a quick stop and start of a consumer: the task of the stopped run can subscribe and take over the fields of the new run

[CAMEL-26914](https://issues.apache.org/jira/browse/CAMEL-26914)

camel-jbang - outbound network calls: GitHub errors are swallowed, fetches without timeouts, and a stalled response body hangs past the timeout

[CAMEL-26913](https://issues.apache.org/jira/browse/CAMEL-26913)

camel-jbang - CLI startup and config: a malformed config file breaks every command, the plugin config can be wiped, CDS archives are shared between installs, and --version resolves all plugins

[CAMEL-26912](https://issues.apache.org/jira/browse/CAMEL-26912)

camel-jbang - camel export: concurrent exports corrupt each other, the export directory is wiped, application.properties is mangled, and the Kamelets catalog is downloaded every time

[CAMEL-26911](https://issues.apache.org/jira/browse/CAMEL-26911)

camel-jbang - process management: camel stop can kill an unrelated process through a stale status file, and lost or torn action replies

[CAMEL-26910](https://issues.apache.org/jira/browse/CAMEL-26910)

camel-kafka - KafkaKeyValueRepository: a put or delete without a key, or a put whose value cannot be read, fails the start or drops the rest of a poll

[CAMEL-26909](https://issues.apache.org/jira/browse/CAMEL-26909)

camel-core - an Error of the supplier of a BackgroundTask leaves run() waiting forever

[CAMEL-26908](https://issues.apache.org/jira/browse/CAMEL-26908)

camel-core - an Error of an on completion skips the other on completions of the exchange and the end of its unit of work

[CAMEL-26907](https://issues.apache.org/jira/browse/CAMEL-26907)

camel-core - an Error thrown by an advice of a route (rest binding, route policy, variables) or by the result processor of a template send skips the end of the unit of work

[CAMEL-26906](https://issues.apache.org/jira/browse/CAMEL-26906)

camel-core - an Error of a timer listener or a periodic task stops TimerListenerManager, so no listener or task runs again

[CAMEL-26905](https://issues.apache.org/jira/browse/CAMEL-26905)

camel-core - an Error of the aggregation strategy of a split or multicast, or of the iterator of a streaming split, leaves the exchange inflight

[CAMEL-26904](https://issues.apache.org/jira/browse/CAMEL-26904)

camel-kafka - KafkaIdempotentRepository: a record without a value in its topic fails the start, or drops the rest of a poll

[CAMEL-26903](https://issues.apache.org/jira/browse/CAMEL-26903)

camel-hl7 - HL7 MLLP MINA decoder fails with a negative length when an end byte 1 comes right before the start byte

[CAMEL-26895](https://issues.apache.org/jira/browse/CAMEL-26895)

@BeanConfigInject binds sibling properties outside the configured prefix

[CAMEL-26891](https://issues.apache.org/jira/browse/CAMEL-26891)

camel-whatsapp - do not log the response body at INFO

[CAMEL-26888](https://issues.apache.org/jira/browse/CAMEL-26888)

camel-core - an Error of the watermark expression of a split, or of the aggregation strategy of an enrich, is not handled as an exception

[CAMEL-26887](https://issues.apache.org/jira/browse/CAMEL-26887)

camel-zookeeper-master - ZookeeperGroupSupport reuses the client it closed, closes a group factory of the registry, and ignores zookeeper.password

[CAMEL-26886](https://issues.apache.org/jira/browse/CAMEL-26886)

camel-core - Simple: the other functions with arguments drop an empty argument and split at a comma inside a nested function

[CAMEL-26885](https://issues.apache.org/jira/browse/CAMEL-26885)

camel-core - Supervising route controller: the routes and nonSupervisedRoutes sets are not thread-safe

[CAMEL-26884](https://issues.apache.org/jira/browse/CAMEL-26884)

camel-nats - the stop of a consumer or producer ends early when the flush of the connection fails, and a consumer misses a pull subscription made while it stops

[CAMEL-26883](https://issues.apache.org/jira/browse/CAMEL-26883)

camel-core - BacklogDebugger: a resumed exchange can wait on the breakpoint of another exchange

[CAMEL-26882](https://issues.apache.org/jira/browse/CAMEL-26882)

camel-core - DefaultProducerCache: an AsyncProducer that calls the callback and then throws completes the exchange twice

[CAMEL-26881](https://issues.apache.org/jira/browse/CAMEL-26881)

camel-core - Aggregate EIP: an Error of the aggregation strategy or repository stops the completion timeout, interval or recover task for good

[CAMEL-26880](https://issues.apache.org/jira/browse/CAMEL-26880)

camel-cluster - ClusteredRoutePolicy: a leadership change while the CamelContext is suspended is lost after the resume

[CAMEL-26870](https://issues.apache.org/jira/browse/CAMEL-26870)

camel-zookeeper-master - a stopped master consumer stays a connection state listener of the shared CuratorFramework

[CAMEL-26869](https://issues.apache.org/jira/browse/CAMEL-26869)

camel-cluster - a ClusteredRouteController stopped while the CamelContext runs stops the cluster service it shares with others

[CAMEL-26868](https://issues.apache.org/jira/browse/CAMEL-26868)

camel-sql - JdbcCachedMessageIdRepository: a key removed in a transaction of the caller can stay in the cache after its row is deleted

[CAMEL-26866](https://issues.apache.org/jira/browse/CAMEL-26866)

camel-core - an Error of a contract transformer or validator, or in a transacted step, does not fail the exchange

[CAMEL-26865](https://issues.apache.org/jira/browse/CAMEL-26865)

camel-cluster - ClusteredRoutePolicy: a route that fails to start when the node takes the leadership is never started again

[CAMEL-26864](https://issues.apache.org/jira/browse/CAMEL-26864)

camel-jbang - TUI: issues found walking the tabs of a running integration

[CAMEL-26863](https://issues.apache.org/jira/browse/CAMEL-26863)

camel-jbang - Every command in the shell panel fails with a NullPointerException

[CAMEL-26857](https://issues.apache.org/jira/browse/CAMEL-26857)

camel-core - after a doCatch caught the failure of a called route that was redelivered, a later error handler counts its redeliveries on from that route

[CAMEL-26856](https://issues.apache.org/jira/browse/CAMEL-26856)

camel-kafka - exactlyOnce: a Kafka send whose retry was rejected, in a route called from a doTry, is replayed after the doCatch instead of skipped

[CAMEL-26855](https://issues.apache.org/jira/browse/CAMEL-26855)

camel-jbang - embedded plugins not found when the CLI is installed in a folder with a space, and a test that never runs

[CAMEL-26853](https://issues.apache.org/jira/browse/CAMEL-26853)

camel-odata: keep internal HTTP request headers out of the mapped result

[CAMEL-26850](https://issues.apache.org/jira/browse/CAMEL-26850)

camel-jbang - camel run: a route with transacted processes no messages

[CAMEL-26848](https://issues.apache.org/jira/browse/CAMEL-26848)

camel-jbang - camel export drops a key of application.properties that the run settings repeat, such as camel.server.port=8080

[CAMEL-26830](https://issues.apache.org/jira/browse/CAMEL-26830)

camel-opa - reject queued WASM borrows after policy pool closure

[CAMEL-26828](https://issues.apache.org/jira/browse/CAMEL-26828)

camel-spiffe - define cleanup ownership for standalone SSL contexts

[CAMEL-26827](https://issues.apache.org/jira/browse/CAMEL-26827)

camel-opa/openfga - release TLS health probe clients on lifecycle stop

[CAMEL-26826](https://issues.apache.org/jira/browse/CAMEL-26826)

camel-opa - bound REST response body reading by the request deadline

[CAMEL-26824](https://issues.apache.org/jira/browse/CAMEL-26824)

camel-core - an Error of a recipientList or synchronous split expression, a data type transformer or the producer of an API component lets the route continue as if the step succeeded

[CAMEL-26816](https://issues.apache.org/jira/browse/CAMEL-26816)

camel-sql - JdbcOrphanLockAwareIdempotentRepository: confirm() is a no-op, so a processed key is taken over and processed again after its node stops

[CAMEL-26802](https://issues.apache.org/jira/browse/CAMEL-26802)

camel-zookeeper-master - MasterRoutePolicy keeps the mastership after its route is removed, and does not keep the route of a slave stopped on start or resume

[CAMEL-26801](https://issues.apache.org/jira/browse/CAMEL-26801)

camel-zookeeper - a ZooKeeper cluster service stopped and started again never takes the leadership again

[CAMEL-26800](https://issues.apache.org/jira/browse/CAMEL-26800)

camel-master - MasterConsumer gives up the leadership before its delegated consumer has stopped

[CAMEL-26799](https://issues.apache.org/jira/browse/CAMEL-26799)

camel-cluster - ClusteredRoutePolicy: a route is never started when the leadership is taken before the route can be started

[CAMEL-26798](https://issues.apache.org/jira/browse/CAMEL-26798)

camel-hazelcast - HazelcastRoutePolicy: a consumer whose start fails at takeover is never started again, and a takeover can start the consumer of a stopping route

[CAMEL-26796](https://issues.apache.org/jira/browse/CAMEL-26796)

camel-hazelcast - HazelcastAggregationRepository optimistic remove() can delete the recovery entry of the thread that won the race

[CAMEL-26794](https://issues.apache.org/jira/browse/CAMEL-26794)

camel-cli-connector - an Error in its scheduled task stops the status updates and the CLI actions for good

[CAMEL-26789](https://issues.apache.org/jira/browse/CAMEL-26789)

camel-chaos - an experiment passes while its rules lost messages at the dead letter channel

[CAMEL-26785](https://issues.apache.org/jira/browse/CAMEL-26785)

camel-management - the steps of a circuit breaker's onFallback have no processor MBean, so they are missing from the route's processors and their statistics

[CAMEL-26784](https://issues.apache.org/jira/browse/CAMEL-26784)

camel-hazelcast - HazelcastRoutePolicy keeps the leadership after its route is removed, and a follower consumes after its route is suspended and resumed

[CAMEL-26782](https://issues.apache.org/jira/browse/CAMEL-26782)

camel-spring-boot: copyConfigurationProperties drops values assigned in Java to a starter configuration bean

[CAMEL-26781](https://issues.apache.org/jira/browse/CAMEL-26781)

camel-core - Runtime endpoint registry may count the reply of an InOut consumer more than once behind a circuit breaker or with sub-exchanges

[CAMEL-26780](https://issues.apache.org/jira/browse/CAMEL-26780)

camel-core - Runtime endpoint registry counts the input hits of a route twice behind a circuit breaker, counts sub-exchanges, and never counts direct

[CAMEL-26779](https://issues.apache.org/jira/browse/CAMEL-26779)

camel-snmp - the consumer can run its first poll before it is started, and fails with a NullPointerException

[CAMEL-26775](https://issues.apache.org/jira/browse/CAMEL-26775)

Incremental CI build silently skips all tests when the PR diff has more than 300 files

[CAMEL-26770](https://issues.apache.org/jira/browse/CAMEL-26770)

camel-sql - JdbcCachedMessageIdRepository: a key added in a transaction that rolls back stays in the cache

[CAMEL-26756](https://issues.apache.org/jira/browse/CAMEL-26756)

camel-cluster - ClusteredRouteController stops the cluster service before the routes have stopped, so another node can take over while exchanges are still in flight

[CAMEL-26755](https://issues.apache.org/jira/browse/CAMEL-26755)

camel-support - AbstractCamelClusterService: a view whose start fails keeps its reference, so it is never started again and never stopped

[CAMEL-26754](https://issues.apache.org/jira/browse/CAMEL-26754)

camel-cluster - ClusteredRoutePolicy: a route added after the CamelContext started, with an initial delay, never starts

[CAMEL-26753](https://issues.apache.org/jira/browse/CAMEL-26753)

KeyValueRepository - a very large TTL wraps around, so the entry expires at once or is left out of keys()

[CAMEL-26750](https://issues.apache.org/jira/browse/CAMEL-26750)

camel-core-model - circuitBreaker: the steps of an onFallback loaded from YAML or XML have the wrong route id in the message history and the error registry

[CAMEL-26749](https://issues.apache.org/jira/browse/CAMEL-26749)

camel-jbang - doctor: an upgraded web install reports a conflict, and no installation is marked active

[CAMEL-26747](https://issues.apache.org/jira/browse/CAMEL-26747)

camel-jbang - chaos: a lost expectation counts parked messages, file endpoints get connection faults, and a cut countdown

[CAMEL-26746](https://issues.apache.org/jira/browse/CAMEL-26746)

Timer consumer drops its first fire (delay=0) when its route is started at runtime via RouteController.startRoute

[CAMEL-26745](https://issues.apache.org/jira/browse/CAMEL-26745)

camel-platform-http / camel-hazelcast - enum option default value is not one of the declared enum values

[CAMEL-26744](https://issues.apache.org/jira/browse/CAMEL-26744)

camel-grpc - GOOGLE authentication does not validate serviceAccountResource

[CAMEL-26743](https://issues.apache.org/jira/browse/CAMEL-26743)

camel-sql - JdbcOrphanLockAwareIdempotentRepository: the keep-alive deadlocks with add and remove on a small connection pool, and leases expire

[CAMEL-26741](https://issues.apache.org/jira/browse/CAMEL-26741)

camel-core - an Error thrown by a plain Processor escapes after the callback: the route continues as if it succeeded and the exchange stays inflight

[CAMEL-26740](https://issues.apache.org/jira/browse/CAMEL-26740)

camel-kafka - KafkaKeyValueRepository keys() and size() fail once an entry has expired, and putIfAbsent can report an insert that did not happen

[CAMEL-26739](https://issues.apache.org/jira/browse/CAMEL-26739)

camel-core - Aggregate EIP: a group completed by its first exchange is confirmed although it was never stored, and with JdbcAggregationRepository its id is kept for good

[CAMEL-26737](https://issues.apache.org/jira/browse/CAMEL-26737)

camel-sql - JdbcKeyValueRepository replace and delete(key, expected) match an expired entry

[CAMEL-26736](https://issues.apache.org/jira/browse/CAMEL-26736)

camel-jpa - JpaKeyValueRepository putIfAbsent: the loser of an insert race fails, two callers can win an expired entry, and reading an expired entry can delete a live one

[CAMEL-26734](https://issues.apache.org/jira/browse/CAMEL-26734)

camel-core - a step after one that was redelivered gets fewer redeliveries, as the redelivery counter stays on the message

[CAMEL-26732](https://issues.apache.org/jira/browse/CAMEL-26732)

camel-chaos - what to try, tried and test with AI: four findings from a hands-on round

[CAMEL-26729](https://issues.apache.org/jira/browse/CAMEL-26729)

camel-core - a failure seen by an onException that does not handle it counts as a redelivery

[CAMEL-26712](https://issues.apache.org/jira/browse/CAMEL-26712)

camel-management - an exchange recovered by a redelivery is not counted when the route removes the CamelRedelivered header

[CAMEL-26711](https://issues.apache.org/jira/browse/CAMEL-26711)

camel-kafka - KafkaIdempotentRepository: the rollback of a failed add also removes the same key added by a peer

[CAMEL-26710](https://issues.apache.org/jira/browse/CAMEL-26710)

camel-core - Split EIP with a resume strategy hangs when the watermark cannot be evaluated or stored

[CAMEL-26709](https://issues.apache.org/jira/browse/CAMEL-26709)

camel-kafka - SingleNodeKafkaResumeStrategy does not work after a route restart, and one bad record stops loading offsets

[CAMEL-26708](https://issues.apache.org/jira/browse/CAMEL-26708)

camel-sql - JdbcKeyValueRepository: two nodes can both win putIfAbsent, and reading an expired entry deletes a live one

[CAMEL-26707](https://issues.apache.org/jira/browse/CAMEL-26707)

camel-core - Idempotent Consumer: an exchange marked rollback only keeps its message id, so the redelivered message is dropped as a duplicate

[CAMEL-26706](https://issues.apache.org/jira/browse/CAMEL-26706)

camel-core - Aggregate EIP: an AggregationStrategy whose onCompletion throws leaves the aggregated exchange in progress, so a recoverable repository never recovers it

[CAMEL-26705](https://issues.apache.org/jira/browse/CAMEL-26705)

camel-sql - JdbcOrphanLockAwareIdempotentRepository and JdbcCachedMessageIdRepository are not restart safe

[CAMEL-26704](https://issues.apache.org/jira/browse/CAMEL-26704)

camel-sql - DefaultJdbcOptimisticLockingExceptionMapper throws NullPointerException for an SQLException without SQLState

[CAMEL-26701](https://issues.apache.org/jira/browse/CAMEL-26701)

camel-chaos - a fault caught by a circuit breaker fallback counts as failed, and a recovered fault marks later errors

[CAMEL-26697](https://issues.apache.org/jira/browse/CAMEL-26697)

camel-jbang - export for camel-main still names camel-micrometer-prometheus twice when camel.metrics.enabled is set

[CAMEL-26696](https://issues.apache.org/jira/browse/CAMEL-26696)

camel-cxf: async producer may never complete the exchange when the connection fails

[CAMEL-26693](https://issues.apache.org/jira/browse/CAMEL-26693)

camel-activemq, camel-activemq6 - with only brokerURL set, a send from a transacted route is not rolled back

[CAMEL-26692](https://issues.apache.org/jira/browse/CAMEL-26692)

camel-jms, camel-amqp, camel-activemq - a send from a transacted route is not rolled back when username/password are set

[CAMEL-26675](https://issues.apache.org/jira/browse/CAMEL-26675)

camel-chaos - report accuracy: count an exchange once per route, start the clock of startup rules at context start, cancel the expectation of a removed rule, report a fault on the dead letter channel send

[CAMEL-26674](https://issues.apache.org/jira/browse/CAMEL-26674)

camel-chaos - reject rules that cannot work: InterruptedException, component= with a colon, every:N above until, message= without a String constructor

[CAMEL-26673](https://issues.apache.org/jira/browse/CAMEL-26673)

camel-jbang - camel run and camel export ask the Quarkus Extension Registry for runtimes that do not use Quarkus, and stop when it cannot be reached

[CAMEL-26672](https://issues.apache.org/jira/browse/CAMEL-26672)

camel-jsch - the scp producer with checksumFileAlgorithm writes the file and then fails to write the checksum file

[CAMEL-26666](https://issues.apache.org/jira/browse/CAMEL-26666)

Tooling - option descriptions taken from javadoc lose {@code} text and the characters ? and \*

[CAMEL-26664](https://issues.apache.org/jira/browse/CAMEL-26664)

camel-dapr - the configuration operation validates the CamelDaprConfigKeys header but ignores it

[CAMEL-26663](https://issues.apache.org/jira/browse/CAMEL-26663)

camel-hazelcast - HazelcastAggregationRepository optimistic remove() can lose a completed group

[CAMEL-26661](https://issues.apache.org/jira/browse/CAMEL-26661)

camel-aws2-s3 - consumer with includeBody=false and maxMessagesPerPoll > 50 exhausts the HTTP pool, most exchanges fail

[CAMEL-26660](https://issues.apache.org/jira/browse/CAMEL-26660)

camel-aws2-kinesis - batch producer stops at a partly failed chunk, re-sends from record 0 on retry, no 10 MiB split

[CAMEL-26654](https://issues.apache.org/jira/browse/CAMEL-26654)

camel-azure-storage-datalake - getFile overwrites a File, Path or GenericFile body with the remote file

[CAMEL-26653](https://issues.apache.org/jira/browse/CAMEL-26653)

camel-minio - maxMessagesPerPoll only sets the listing page size: one poll lists, stats and routes the whole bucket

[CAMEL-26652](https://issues.apache.org/jira/browse/CAMEL-26652)

camel-git - the commit, tag and branch consumers mark a failed exchange as consumed and never deliver it again

[CAMEL-26651](https://issues.apache.org/jira/browse/CAMEL-26651)

camel-git - the consumer ignores the scheduler and error handler options: delay is always 500 ms

[CAMEL-26648](https://issues.apache.org/jira/browse/CAMEL-26648)

camel-mina-sftp - readLock=changed with fastExistsCheck never consumes the file, as listing errors escape unwrapped

[CAMEL-26647](https://issues.apache.org/jira/browse/CAMEL-26647)

camel-google-pubsub - manual ack of an aggregated exchange (synchronousPull) acks none of the grouped messages

[CAMEL-26646](https://issues.apache.org/jira/browse/CAMEL-26646)

camel-couchdb - maxMessagesPerPoll 0 or negative, documented as unlimited, is sent as the CouchDB \_changes limit

[CAMEL-26645](https://issues.apache.org/jira/browse/CAMEL-26645)

camel-core - Supervising route controller: route consumers do not get the application class loader as TCCL, so camel-mail loses attachments in camel run

[CAMEL-26643](https://issues.apache.org/jira/browse/CAMEL-26643)

camel-sjms - a consumer stopped and started again with asyncStopListener=true ends up started without a running listener container

[CAMEL-26642](https://issues.apache.org/jira/browse/CAMEL-26642)

camel-core - Aggregate EIP: a recover pass that outlives a route restart can send a recovered exchange twice

[CAMEL-26641](https://issues.apache.org/jira/browse/CAMEL-26641)

camel-core - Aggregate EIP with forceCompletionOnStop or completeAllOnStop completes the groups when its route is only suspended

[CAMEL-26640](https://issues.apache.org/jira/browse/CAMEL-26640)

Route level StreamCachingAdvice fails exchange with "Cannot reset stream from file" when using spooled stream cache

[CAMEL-26637](https://issues.apache.org/jira/browse/CAMEL-26637)

camel-azure-cosmosdb - createContainer does not normalize the partition key path

[CAMEL-26636](https://issues.apache.org/jira/browse/CAMEL-26636)

camel-jbang - TUI: the AI panel cuts the longest catalog answers, whose end names what they leave out

[CAMEL-26634](https://issues.apache.org/jira/browse/CAMEL-26634)

camel-core - Resequence EIP: batch mode can run two senders after a route restart

[CAMEL-26633](https://issues.apache.org/jira/browse/CAMEL-26633)

camel-core - Loop EIP with breakOnShutdown stops looping for good after its route was suspended, or stopped and started

[CAMEL-26611](https://issues.apache.org/jira/browse/CAMEL-26611)

camel-micrometer - use tags and attributes from headers as given

[CAMEL-26606](https://issues.apache.org/jira/browse/CAMEL-26606)

camel-platform-http-vertx - a failed bind of the HTTP server is only logged, so the CamelContext starts with nothing listening

[CAMEL-26605](https://issues.apache.org/jira/browse/CAMEL-26605)

camel-seda - receive() without a timeout never returns after the CamelContext, the route of a pollEnrich or the consumer template stops

[CAMEL-26604](https://issues.apache.org/jira/browse/CAMEL-26604)

camel-seda - multipleConsumers: a route that starts or stops consuming from the queue stops the other routes that consume from it

[CAMEL-26603](https://issues.apache.org/jira/browse/CAMEL-26603)

camel-core - Aggregate EIP: forceCompletionOnStop loses the messages that the consumer routes during the graceful shutdown

[CAMEL-26602](https://issues.apache.org/jira/browse/CAMEL-26602)

camel-core - suspendRoute on a stopped route marks it Suspended, and a later startRoute or resumeRoute reports it Started without starting its consumer

[CAMEL-26601](https://issues.apache.org/jira/browse/CAMEL-26601)

camel-core - Recipient list in a doTry: a producer that throws from process(exchange, callback), such as seda with a full queue, hangs the exchange

[CAMEL-26599](https://issues.apache.org/jira/browse/CAMEL-26599)

camel-aws2-kinesis - KCL consumer checkpoints past a record whose exchange failed (no at-least-once option)

[CAMEL-26598](https://issues.apache.org/jira/browse/CAMEL-26598)

camel-kafka - breakOnFirstError: a failed record is skipped when the consumer is paused in the same poll (e.g. by ThrottlingExceptionRoutePolicy) and its partition has no committed offset, also with exactlyOnce

[CAMEL-26596](https://issues.apache.org/jira/browse/CAMEL-26596)

FileConsumer calls super.doStart() twice causing duplicate scheduling

[CAMEL-26594](https://issues.apache.org/jira/browse/CAMEL-26594)

camel-yaml-dsl - a value under parameters: is cut at an & when the endpoint uri is created

[CAMEL-26589](https://issues.apache.org/jira/browse/CAMEL-26589)

Data type contract fails on byte\[\] bodies, breaking kamelets with dataTypes

[CAMEL-26588](https://issues.apache.org/jira/browse/CAMEL-26588)

camel-pqc - the stateful key claim is released by the first producer to stop, and locks the key id rather than the key

[CAMEL-26586](https://issues.apache.org/jira/browse/CAMEL-26586)

camel-google-storage - close the upload stream after a failure

[CAMEL-26585](https://issues.apache.org/jira/browse/CAMEL-26585)

camel-aws2-sns - escape string members of array attributes

[CAMEL-26584](https://issues.apache.org/jira/browse/CAMEL-26584)

camel-aws-bedrock - clear the retrieve token on the last page

[CAMEL-26583](https://issues.apache.org/jira/browse/CAMEL-26583)

camel-azure-storage-datalake - apply ranges to streaming downloads

[CAMEL-26582](https://issues.apache.org/jira/browse/CAMEL-26582)

camel-azure-storage-datalake - flush at the absolute final position

[CAMEL-26581](https://issues.apache.org/jira/browse/CAMEL-26581)

camel-google-calendar - follow all pages in stream polling

[CAMEL-26579](https://issues.apache.org/jira/browse/CAMEL-26579)

camel-core - pooled exchanges: releasing the copy a Split creates (or a part or enrich resource with shareUnitOfWork) resets the parent's unit of work, so its consumer never commits

[CAMEL-26578](https://issues.apache.org/jira/browse/CAMEL-26578)

camel-core - ProducerTemplate: the future of an async send or request never completes when the template is stopped before the task ran

[CAMEL-26577](https://issues.apache.org/jira/browse/CAMEL-26577)

camel-core - RebalancingCamelClusterService: every rebalancing pass takes a reference on the views and never releases it, so the view of a removed clustered route keeps the leadership and a released view is started again

[CAMEL-26576](https://issues.apache.org/jira/browse/CAMEL-26576)

camel-core - Split/Multicast with shareUnitOfWork: a part sent to seda takes the consumer's commit, which then runs with the outcome of the seda copy

[CAMEL-26575](https://issues.apache.org/jira/browse/CAMEL-26575)

camel-core - Multicast, Split and RecipientList: an AggregationStrategy whose onCompletion throws hangs the exchange

[CAMEL-26574](https://issues.apache.org/jira/browse/CAMEL-26574)

camel-netty - Client mode consumer: stop leaves the connection and the reconnect running with a shared worker group, and the reconnect blocks the event loop

[CAMEL-26573](https://issues.apache.org/jira/browse/CAMEL-26573)

camel-vertx-websocket - a consumer starting while the last consumer on its host and port stops keeps being served after its own stop

[CAMEL-26571](https://issues.apache.org/jira/browse/CAMEL-26571)

camel-consul - ConsulClusterView can be leader after it was stopped, and a view stopped while Consul cannot be reached never takes part in the leader election again

[CAMEL-26570](https://issues.apache.org/jira/browse/CAMEL-26570)

camel-milo - the loss report of a consumer started without a connection runs on the request pool and can deadlock the connection

[CAMEL-26569](https://issues.apache.org/jira/browse/CAMEL-26569)

camel-core - parallel Split/Multicast with shareUnitOfWork: on completion handover fails with ConcurrentModificationException

[CAMEL-26566](https://issues.apache.org/jira/browse/CAMEL-26566)

camel-groovy - a script that returns a GString gives a String

[CAMEL-26565](https://issues.apache.org/jira/browse/CAMEL-26565)

\[camel-micrometer\] Regression and reduced metrics retrieval performances

[CAMEL-26561](https://issues.apache.org/jira/browse/CAMEL-26561)

camel-opa/spiffe docs - fix the SPIFFE TLS example, add YAML for the SPIFFE beans

[CAMEL-26558](https://issues.apache.org/jira/browse/CAMEL-26558)

camel-jbang - Export to Quarkus drops camel-quarkus-microprofile-health from the pom.xml, also when it is asked for with --dep

[CAMEL-26555](https://issues.apache.org/jira/browse/CAMEL-26555)

camel-core - DefaultShutdownStrategy: a shutdown task cancelled on timeout keeps stopping the deferred consumers, on an interrupted thread, at the same time as the forced shutdown

[CAMEL-26554](https://issues.apache.org/jira/browse/CAMEL-26554)

camel-jetty - failed consumer stop leaves stale connector, port no longer accepts connections

### Dependency upgrade (10)

[CAMEL-27579](https://issues.apache.org/jira/browse/CAMEL-27579)

camel-box - Upgrade to Box Java SDK 5.x

[CAMEL-27571](https://issues.apache.org/jira/browse/CAMEL-27571)

camel-ibm-watsonx-ai - upgrade the IBM watsonx.ai Java SDK to 0.50.0

[CAMEL-27309](https://issues.apache.org/jira/browse/CAMEL-27309)

Upgrade Bouncy Castle to 1.87

[CAMEL-27273](https://issues.apache.org/jira/browse/CAMEL-27273)

Align Kafka and log4j2 with the versions of Spring Boot 4.2

[CAMEL-27241](https://issues.apache.org/jira/browse/CAMEL-27241)

Upgrade to Spring AI 2.1.0

[CAMEL-27230](https://issues.apache.org/jira/browse/CAMEL-27230)

camel-jbang - Upgrade to aesh 3.19.2 and skip its class path scan at start-up

[CAMEL-27176](https://issues.apache.org/jira/browse/CAMEL-27176)

camel-jq: Upgrade jackson-jq to 2.x

[CAMEL-26854](https://issues.apache.org/jira/browse/CAMEL-26854)

camel-jbang - Upgrade TamboUI to 0.7.0

[CAMEL-26627](https://issues.apache.org/jira/browse/CAMEL-26627)

camel-debezium - Upgrade to Debezium 3.7.0.Final

[CAMEL-26590](https://issues.apache.org/jira/browse/CAMEL-26590)

camel-spring-boot - Upgrade to SB 4.2.0

### Improvement (278)

[CAMEL-27747](https://issues.apache.org/jira/browse/CAMEL-27747)

camel-pg-replication-slot: add TLS options for the connection

[CAMEL-27723](https://issues.apache.org/jira/browse/CAMEL-27723)

camel-grpc - JWT tokens have no expiry

[CAMEL-27707](https://issues.apache.org/jira/browse/CAMEL-27707)

camel-ssh - The CamelSshUsername and CamelSshPassword headers override the configured credentials, also with key authentication

[CAMEL-27696](https://issues.apache.org/jira/browse/CAMEL-27696)

camel-jgroups-raft - document that the bundled raft.xml is for development only, and warn when it is used

[CAMEL-27682](https://issues.apache.org/jira/browse/CAMEL-27682)

camel-milvus - Add TLS options for the connection

[CAMEL-27670](https://issues.apache.org/jira/browse/CAMEL-27670)

camel-asterisk - Add TLS option for the AMI connection

[CAMEL-27666](https://issues.apache.org/jira/browse/CAMEL-27666)

camel-bonita - Add HTTPS support

[CAMEL-27577](https://issues.apache.org/jira/browse/CAMEL-27577)

camel-util - SensitiveUtils.isSensitiveHeader: recognise credential HTTP headers, including vendor headers such as X-Amz-Security-Token

[CAMEL-27574](https://issues.apache.org/jira/browse/CAMEL-27574)

camel-ibm-watsonx-ai - text extraction and classification parameters

[CAMEL-27572](https://issues.apache.org/jira/browse/CAMEL-27572)

camel-ibm-watsonx-ai - chat options of the SDK: structured output, guided decoding, reasoning, guardrails, and streaming with tools

[CAMEL-27565](https://issues.apache.org/jira/browse/CAMEL-27565)

camel-report-maven-plugin - camel-report:audit can list the vulnerabilities by artifact, as camel dependency audit --by-artifact

[CAMEL-27551](https://issues.apache.org/jira/browse/CAMEL-27551)

camel-kafka - Use the Kafka default for partitionAssignor

[CAMEL-27549](https://issues.apache.org/jira/browse/CAMEL-27549)

camel-kafka - Align option descriptions with the Kafka client documentation

[CAMEL-27546](https://issues.apache.org/jira/browse/CAMEL-27546)

Camel JBang export: let a plugin remove dependencies from the exported project

[CAMEL-27543](https://issues.apache.org/jira/browse/CAMEL-27543)

\[camel-jbang\] export should fail when trying to run an empty directory

[CAMEL-27538](https://issues.apache.org/jira/browse/CAMEL-27538)

camel-azure-files - the CloudEvent source of azure-storage-files events is the share, not the storage account host

[CAMEL-27535](https://issues.apache.org/jira/browse/CAMEL-27535)

camel-kamelet - document how a Kamelet is configured and tested

[CAMEL-27526](https://issues.apache.org/jira/browse/CAMEL-27526)

camel-base - type converters from String to OffsetDateTime, ZonedDateTime and Instant, so endpoint options of these types can be set in a URI

[CAMEL-27516](https://issues.apache.org/jira/browse/CAMEL-27516)

camel-mcp-server - mark a tool call refused by the authorization check in the result's \_meta, so that a client can tell it from a tool error

[CAMEL-27486](https://issues.apache.org/jira/browse/CAMEL-27486)

camel-core-model - xpath, xquery and xtokenize get a namespaceMappings option, for several namespaces inline in one string

[CAMEL-27485](https://issues.apache.org/jira/browse/CAMEL-27485)

camel-support - Namespaces can be created from a string of prefix=uri mappings, for namespacesRef

[CAMEL-27484](https://issues.apache.org/jira/browse/CAMEL-27484)

camel-vertx-websocket - a consumeAsClient consumer can send a message after it connects and reconnects (connectMessage)

[CAMEL-27483](https://issues.apache.org/jira/browse/CAMEL-27483)

camel-xml-jaxp - XmlConverter logs a parse error at ERROR with the stack trace, before the parser throws it anyway

[CAMEL-27475](https://issues.apache.org/jira/browse/CAMEL-27475)

camel-jbang - show the data type a Kamelet turns the body into, at the step that calls it (LinkedHashMap -> json)

[CAMEL-27468](https://issues.apache.org/jira/browse/CAMEL-27468)

camel-jbang - show the format of the body (json, xml, text, binary ...) next to its Java type, from the Content-Type each step is reached with

[CAMEL-27454](https://issues.apache.org/jira/browse/CAMEL-27454)

camel-ftp - a producer without a directory refuses absolute file names

[CAMEL-27450](https://issues.apache.org/jira/browse/CAMEL-27450)

camel-crypto-pgp - use AES-256 and SHA-256 by default, instead of CAST5 and SHA-1

[CAMEL-27448](https://issues.apache.org/jira/browse/CAMEL-27448)

camel-debezium - fail the start of the consumer when the Debezium engine cannot start

[CAMEL-27447](https://issues.apache.org/jira/browse/CAMEL-27447)

camel-jbang - download the MySQL JDBC driver for debezium-mysql, as it does for the sql and jdbc components

[CAMEL-27442](https://issues.apache.org/jira/browse/CAMEL-27442)

camel-xsd-json: the 512-level nesting limit of the JSON to XML direction is hard to reach on small thread stacks

[CAMEL-27429](https://issues.apache.org/jira/browse/CAMEL-27429)

camel-http: allow configuring the masking regex for \`logHttpActivity\` (Authorization header is logged in clear text)

[CAMEL-27427](https://issues.apache.org/jira/browse/CAMEL-27427)

camel-api - Allow KeyManagersParameters to carry a KeyManager directly

[CAMEL-27425](https://issues.apache.org/jira/browse/CAMEL-27425)

camel-jms, camel-sjms - a failed request says that no reply is sent, and the caller waits

[CAMEL-27421](https://issues.apache.org/jira/browse/CAMEL-27421)

camel-alibaba: initClient of eventbridge, fc, kms, sls and sms can create more than one client

[CAMEL-27420](https://issues.apache.org/jira/browse/CAMEL-27420)

camel-alibaba-ots, camel-alibaba-sls: the exchange property constants carry @Metadata annotations that nothing reads

[CAMEL-27409](https://issues.apache.org/jira/browse/CAMEL-27409)

camel-alibaba: the operation headers and the keySpec option of camel-alibaba-kms do not list their values

[CAMEL-27405](https://issues.apache.org/jira/browse/CAMEL-27405)

camel-ai-tool - a tool with argSchema rejects undeclared arguments, as a tool with parameter.\* does; document CamelAiToolCallId for MCP calls

[CAMEL-27404](https://issues.apache.org/jira/browse/CAMEL-27404)

camel-jbang - camel.server.mcp-enabled works from every property source, as camel.server.enabled does

[CAMEL-27403](https://issues.apache.org/jira/browse/CAMEL-27403)

camel-openai - a jsonSchemaStrict option, to have the model follow the jsonSchema exactly (strict structured outputs)

[CAMEL-27402](https://issues.apache.org/jira/browse/CAMEL-27402)

camel-openai - work without an API key, for local OpenAI-compatible servers such as Ollama

[CAMEL-27400](https://issues.apache.org/jira/browse/CAMEL-27400)

camel-debezium - depend on debezium-storage-kafka directly, as the Kafka offset store needs it

[CAMEL-27399](https://issues.apache.org/jira/browse/CAMEL-27399)

camel-debezium - DebeziumTypeConverter.toMap keeps the order of the fields of the Struct

[CAMEL-27398](https://issues.apache.org/jira/browse/CAMEL-27398)

camel-debezium - fail at startup when the folder of offsetStorageFileName does not exist or cannot be written

[CAMEL-27397](https://issues.apache.org/jira/browse/CAMEL-27397)

camel-jbang - camel generate wsdl --samples: a sample request and response, as XML and JSON, for each operation

[CAMEL-27396](https://issues.apache.org/jira/browse/CAMEL-27396)

camel-jbang-mcp - a tool for camel generate wsdl, and a TUI view of a WSDL

[CAMEL-27395](https://issues.apache.org/jira/browse/CAMEL-27395)

camel-jbang - download cxf-rt-ws-security when a cxf endpoint uses the wsSecurity options

[CAMEL-27391](https://issues.apache.org/jira/browse/CAMEL-27391)

camel-jbang - camel export to Camel Main adds the platform-http server only when a cxf consumer exists

[CAMEL-27389](https://issues.apache.org/jira/browse/CAMEL-27389)

camel-cxf-soap - serve SOAP endpoints on the platform-http server in Camel Main and Camel JBang, instead of downloading the Undertow transport

[CAMEL-27381](https://issues.apache.org/jira/browse/CAMEL-27381)

camel-cxf - the cxf consumer should not return the common HTTP request headers as response headers

[CAMEL-27380](https://issues.apache.org/jira/browse/CAMEL-27380)

camel-xslt-saxon - apply the allowed external protocols to unparsed-text(), json-doc() and the other XSLT 3.0 resource functions

[CAMEL-27379](https://issues.apache.org/jira/browse/CAMEL-27379)

camel-kafka-share - an option to start a new share group from the earliest records

[CAMEL-27377](https://issues.apache.org/jira/browse/CAMEL-27377)

camel-protobuf-schema - a clear error for an import that is not a Google well-known type

[CAMEL-27374](https://issues.apache.org/jira/browse/CAMEL-27374)

camel-cxf - a producer with wsdlURL could use the soap:address of the WSDL when no address is given

[CAMEL-27373](https://issues.apache.org/jira/browse/CAMEL-27373)

camel-cxf - first-class options for WS-Security (UsernameToken), and resolve #bean references in properties.\*

[CAMEL-27371](https://issues.apache.org/jira/browse/CAMEL-27371)

camel-csv - write a header line from the Map keys, trim the names of the header option, and a generic error for a null body

[CAMEL-27369](https://issues.apache.org/jira/browse/CAMEL-27369)

camel-smb - endpoint options for SMB encryption and timeouts, without an smbConfig bean

[CAMEL-27351](https://issues.apache.org/jira/browse/CAMEL-27351)

camel-jbang - dependency view shows outdated, overridden and conflicting dependencies, and camel dependency outdated

[CAMEL-27348](https://issues.apache.org/jira/browse/CAMEL-27348)

camel-jbang - CVE audit checks the Apache Camel security advisories online from camel-website, with the catalog as the fallback

[CAMEL-27346](https://issues.apache.org/jira/browse/CAMEL-27346)

camel-mongodb - SslAwareMongoClient: a readPreference property

[CAMEL-27342](https://issues.apache.org/jira/browse/CAMEL-27342)

camel-jbang - CVE audit connects to OSV.dev through the proxy of the Maven settings or HTTPS\_PROXY, with proxy authentication

[CAMEL-27328](https://issues.apache.org/jira/browse/CAMEL-27328)

camel-jbang - CVE Audit screen shows the version that fixes each artifact, Camel advisories and the dependency chain

[CAMEL-27327](https://issues.apache.org/jira/browse/CAMEL-27327)

camel-mongodb - read InputStream and StreamCache List bodies as text, and accept a JSON array with surrounding whitespace

[CAMEL-27314](https://issues.apache.org/jira/browse/CAMEL-27314)

camel-openai - autoToolExecution and the docs describe the tool loop for MCP servers only, but route tools (tags) run in the same loop

[CAMEL-27310](https://issues.apache.org/jira/browse/CAMEL-27310)

camel-undertow, camel-vertx-http - skip header names that are not tokens, as in CAMEL-27235

[CAMEL-27307](https://issues.apache.org/jira/browse/CAMEL-27307)

camel-aws2-cw - putMetricData with an empty collection or array body should fail with a clear message

[CAMEL-27306](https://issues.apache.org/jira/browse/CAMEL-27306)

camel-jolt - a Jackson JsonNode body gives a null result, with no error

[CAMEL-27299](https://issues.apache.org/jira/browse/CAMEL-27299)

camel-core - the binary data type keeps an InputStream body, and does not read it into a byte array

[CAMEL-27272](https://issues.apache.org/jira/browse/CAMEL-27272)

camel-jackson, avro and protobuf - the Java object data types keep a Map or a List when there is no X-Content-Class

[CAMEL-27271](https://issues.apache.org/jira/browse/CAMEL-27271)

camel-jackson, avro and protobuf - keep a more specific media type: application-json keeps a +json Content-Type, avro-binary and protobuf-binary keep bytes that are serialized already

[CAMEL-27270](https://issues.apache.org/jira/browse/CAMEL-27270)

camel-jackson and camel-jackson3 - application-json keeps a Json value given as text when the Content-Type is application/json

[CAMEL-27268](https://issues.apache.org/jira/browse/CAMEL-27268)

camel-yaml-dsl-validator - warn on parsed data before a text-plain data type, which sends it as its toString()

[CAMEL-27267](https://issues.apache.org/jira/browse/CAMEL-27267)

camel-core - the binary data type keeps a File or WrappedFile body instead of reading it into memory

[CAMEL-27263](https://issues.apache.org/jira/browse/CAMEL-27263)

camel-ftp - FTPS key store and trust store options fail with a NullPointerException when the file or a password is not set

[CAMEL-27256](https://issues.apache.org/jira/browse/CAMEL-27256)

camel-kafka - log in to the schema registry with schemaRegistryVendor (basic auth and OAuth2 for confluent and apicurio)

[CAMEL-27250](https://issues.apache.org/jira/browse/CAMEL-27250)

camel-docling - the CamelDoclingOutputFilePath header must be a relative path unless outputBaseDirectory is set

[CAMEL-27247](https://issues.apache.org/jira/browse/CAMEL-27247)

camel-spring-ai-chat - finish reason category and reasoning headers

[CAMEL-27246](https://issues.apache.org/jira/browse/CAMEL-27246)

camel-spring-ai-chat - streamableHttp transport for the MCP servers of the mcpServer option

[CAMEL-27243](https://issues.apache.org/jira/browse/CAMEL-27243)

camel-spring-ai-chat - session memory with a sessionService option, and deprecate chatMemory

[CAMEL-27242](https://issues.apache.org/jira/browse/CAMEL-27242)

camel-spring-ai-vector-store - UPSERT and vector search, to store and search with the vectors of spring-ai-embeddings

[CAMEL-27234](https://issues.apache.org/jira/browse/CAMEL-27234)

camel-rest-openapi - the camel-http login options given on the endpoint have no effect, except basic authentication after a 401

[CAMEL-27232](https://issues.apache.org/jira/browse/CAMEL-27232)

camel-jbang - generated aesh metadata for the CLI commands (aesh-processor)

[CAMEL-27227](https://issues.apache.org/jira/browse/CAMEL-27227)

camel-smpp - the system id and password headers are used only when allowSystemIdAndPasswordFromHeaders is enabled

[CAMEL-27225](https://issues.apache.org/jira/browse/CAMEL-27225)

camel-redis - RedisAggregationRepository stores exchanges in Java serialization and reads them through a deserialization filter

[CAMEL-27223](https://issues.apache.org/jira/browse/CAMEL-27223)

camel-jbang - camel get endpoint and the other listings mask the passwords in endpoint URIs

[CAMEL-27222](https://issues.apache.org/jira/browse/CAMEL-27222)

camel-platform-http-main, camel-netty-http, camel-undertow - remove the Authorization header after the login is checked

[CAMEL-27207](https://issues.apache.org/jira/browse/CAMEL-27207)

camel-pulsar - check the host name in the certificate of the broker with pulsar+ssl

[CAMEL-27206](https://issues.apache.org/jira/browse/CAMEL-27206)

camel-nats - check the host name in the certificate of the NATS server when TLS is used

[CAMEL-27196](https://issues.apache.org/jira/browse/CAMEL-27196)

camel-pulsar - add an option for a custom CA trust store file

[CAMEL-27190](https://issues.apache.org/jira/browse/CAMEL-27190)

camel-google-storage - set the storage class of uploaded objects

[CAMEL-27181](https://issues.apache.org/jira/browse/CAMEL-27181)

camel-azure-storage-datalake - consumer has no deleteAfterRead option

[CAMEL-27179](https://issues.apache.org/jira/browse/CAMEL-27179)

camel-aws2-timestream - query has no next token header, results cannot be paged

[CAMEL-27178](https://issues.apache.org/jira/browse/CAMEL-27178)

camel-aws2-lambda - invokeFunction has no option for async invocation (Event)

[CAMEL-27177](https://issues.apache.org/jira/browse/CAMEL-27177)

camel-aws-bedrock - converse and converseStream ignore a text body as prompt

[CAMEL-27174](https://issues.apache.org/jira/browse/CAMEL-27174)

camel-mcp-server-starter - serve MCP protocol version 2026-07-28 once Spring AI 2.1.0 is GA

[CAMEL-27161](https://issues.apache.org/jira/browse/CAMEL-27161)

camel-main - the security policy does not check the properties of beans defined in YAML or XML route files

[CAMEL-27155](https://issues.apache.org/jira/browse/CAMEL-27155)

camel-ai-observability: Discover the implementation through the FactoryFinder instead of reflection

[CAMEL-27154](https://issues.apache.org/jira/browse/CAMEL-27154)

camel-yaml-dsl-validator - a field read on a body of bytes is reported, as on a body of text

[CAMEL-27151](https://issues.apache.org/jira/browse/CAMEL-27151)

camel-ftp - Cannot store file says why, when the body is not file content, as camel-file does

[CAMEL-27150](https://issues.apache.org/jira/browse/CAMEL-27150)

camel-groovy - JsonSlurper.parseText reads a message body of bytes or a stream

[CAMEL-27148](https://issues.apache.org/jira/browse/CAMEL-27148)

camel-jbang - a write note when the steps of an idempotentConsumer that skips duplicates check CamelDuplicateMessage

[CAMEL-27147](https://issues.apache.org/jira/browse/CAMEL-27147)

camel-cassandraql - bind named markers (:name) from a Map body

[CAMEL-27145](https://issues.apache.org/jira/browse/CAMEL-27145)

camel-mcp-server - serve MCP protocol version 2026-07-28, and optionally without sessions

[CAMEL-27134](https://issues.apache.org/jira/browse/CAMEL-27134)

camel-platform-http-starter - document and test that spring.task.execution.propagate-context joins the route to the request's trace

[CAMEL-27133](https://issues.apache.org/jira/browse/CAMEL-27133)

camel-ai-observability-starter - bring the implementation and expose the new options

[CAMEL-27118](https://issues.apache.org/jira/browse/CAMEL-27118)

camel-sftp - a refused request does not give the SFTP status or the current directory, and preferredAuthentications is case-sensitive

[CAMEL-27117](https://issues.apache.org/jira/browse/CAMEL-27117)

camel-direct, camel-kamelet - say why no consumer is available: the route and its status, the time waited, a close name

[CAMEL-27116](https://issues.apache.org/jira/browse/CAMEL-27116)

camel-file, camel-ftp, camel-smb - noop with delete or move, a fileName with wildcards and a classpath: directory start silently, and include=\*.xml fails with only the regex parser message

[CAMEL-27115](https://issues.apache.org/jira/browse/CAMEL-27115)

camel-core - log a WARN when type converters on the classpath are not loaded (TypeConverter file with loadTypeConverters off, fat jar without the camel-base loader)

[CAMEL-27112](https://issues.apache.org/jira/browse/CAMEL-27112)

FileIdempotentRepository and FileStateRepository: accept the file name as a plain String, for YAML and low-code beans

[CAMEL-27109](https://issues.apache.org/jira/browse/CAMEL-27109)

camel-sanitizer - rule R3b: watch windows for accesses that overlap in time

[CAMEL-27100](https://issues.apache.org/jira/browse/CAMEL-27100)

camel-cyberark-vault - load the certificatePath file as a resource, so that classpath: and file: work

[CAMEL-27094](https://issues.apache.org/jira/browse/CAMEL-27094)

camel-core - removeAllRoutes() is quadratic in the number of routes

[CAMEL-27093](https://issues.apache.org/jira/browse/CAMEL-27093)

camel-ibm-watsonx-ai - the List body of embedding and rerank is cast to List<String> without checking its elements

[CAMEL-27074](https://issues.apache.org/jira/browse/CAMEL-27074)

camel-cxf - the POJO producer given the request wrapper object of an operation fails without naming the wrapped option

[CAMEL-27070](https://issues.apache.org/jira/browse/CAMEL-27070)

camel-jbang - list the Kamelets from the index in the camel-kamelets JAR

[CAMEL-27068](https://issues.apache.org/jira/browse/CAMEL-27068)

camel-main - the security policy reports the camel-main options flagged insecure:dev from the metadata

[CAMEL-27055](https://issues.apache.org/jira/browse/CAMEL-27055)

camel-jbang - camel get and camel cmd create only the sub-command that runs

[CAMEL-27053](https://issues.apache.org/jira/browse/CAMEL-27053)

camel-http - connectionIdleTimeout and validateAfterInactivity options, so the pool does not reuse a connection a NAT dropped or the server closed

[CAMEL-27052](https://issues.apache.org/jira/browse/CAMEL-27052)

camel-jaxb - use the part class and namespace headers only when allowed

[CAMEL-27050](https://issues.apache.org/jira/browse/CAMEL-27050)

camel-jbang - camel catalog component reads only the first object of each component JSON

[CAMEL-27048](https://issues.apache.org/jira/browse/CAMEL-27048)

camel-jbang - camel cmd creates only its own command, not all commands and plugins

[CAMEL-27045](https://issues.apache.org/jira/browse/CAMEL-27045)

camel-jbang - short commands open every JAR of the class path (embedded plugins, System.exit)

[CAMEL-27030](https://issues.apache.org/jira/browse/CAMEL-27030)

Migrate Undertow servlet dependencies to Undertow EE

[CAMEL-27025](https://issues.apache.org/jira/browse/CAMEL-27025)

camel-jpa - the consumer cannot bound its wait for the lock of an entity, so a transaction that does not end (lost connection) stops it

[CAMEL-27024](https://issues.apache.org/jira/browse/CAMEL-27024)

camel-spring-boot: the early resolution of AWS Secrets Manager and Google Secret Manager properties never closes its client

[CAMEL-27012](https://issues.apache.org/jira/browse/CAMEL-27012)

camel-ehcache, camel-hazelcast, camel-infinispan, camel-jcache, camel-spring - the cache repositories tell whether they keep their data only in memory

[CAMEL-27006](https://issues.apache.org/jira/browse/CAMEL-27006)

camel-core - InMemoryStrategy: a repository tells whether it keeps its data only in memory

[CAMEL-27005](https://issues.apache.org/jira/browse/CAMEL-27005)

camel-launcher - the generate plugin installs on first use instead of being bundled, so the CLI download is under 100 MB

[CAMEL-26998](https://issues.apache.org/jira/browse/CAMEL-26998)

camel-core - Polling consumers: the consumer health check stays UP while a poll hangs

[CAMEL-26974](https://issues.apache.org/jira/browse/CAMEL-26974)

camel-zookeeper-master - a DST fake world for the master consumer and the MasterRoutePolicy

[CAMEL-26973](https://issues.apache.org/jira/browse/CAMEL-26973)

camel-mongodb - a DST fake world for the change streams consumer

[CAMEL-26966](https://issues.apache.org/jira/browse/CAMEL-26966)

camel-sanitizer - rule R3a: process returns the value its callback is called with

[CAMEL-26960](https://issues.apache.org/jira/browse/CAMEL-26960)

camel-jbang - Mark the mistakes in the code of AI answers, such as unknown options

[CAMEL-26958](https://issues.apache.org/jira/browse/CAMEL-26958)

camel-paho-mqtt5 - a DST fake world for the MQTT 5 (Paho) consumer

[CAMEL-26957](https://issues.apache.org/jira/browse/CAMEL-26957)

camel-nats - a DST fake world for the NATS (JetStream) consumer

[CAMEL-26956](https://issues.apache.org/jira/browse/CAMEL-26956)

camel-azure-servicebus - a DST fake world for the Azure Service Bus consumer

[CAMEL-26955](https://issues.apache.org/jira/browse/CAMEL-26955)

camel-google-pubsub - a DST fake world for the Google Pub/Sub consumer

[CAMEL-26949](https://issues.apache.org/jira/browse/CAMEL-26949)

camel-test-dst - let a world move the wall clock apart from the monotonic clock

[CAMEL-26948](https://issues.apache.org/jira/browse/CAMEL-26948)

camel-aws2-kinesis - a DST fake world for the Kinesis consumer

[CAMEL-26947](https://issues.apache.org/jira/browse/CAMEL-26947)

camel-kafka - a DST fake world for the Kafka consumer

[CAMEL-26946](https://issues.apache.org/jira/browse/CAMEL-26946)

camel-jbang - the readme tool of the AI panel gives the AI-written summary only when asked for, and says so

[CAMEL-26944](https://issues.apache.org/jira/browse/CAMEL-26944)

camel-jbang - the Windows scripts run findstr, powershell, curl and java from the system, not from the current directory

[CAMEL-26935](https://issues.apache.org/jira/browse/CAMEL-26935)

camel-jbang - make the Camel CLI faster for AI agents

[CAMEL-26923](https://issues.apache.org/jira/browse/CAMEL-26923)

camel-duckdb - copy loads one local file unless options allow URLs or globs

[CAMEL-26922](https://issues.apache.org/jira/browse/CAMEL-26922)

camel-atmosphere-websocket - events use their connection's query parameters

[CAMEL-26921](https://issues.apache.org/jira/browse/CAMEL-26921)

camel-oaipmh - remove the CamelOaimphIgnoreSSLWarnings producer header

[CAMEL-26920](https://issues.apache.org/jira/browse/CAMEL-26920)

Validate JWT keystore configuration and document algorithm-specific aliases in Camel Main HTTP Server

[CAMEL-26919](https://issues.apache.org/jira/browse/CAMEL-26919)

camel-hashicorp-vault: the Spring Boot early resolution of hashicorp: properties logs in only with a token

[CAMEL-26918](https://issues.apache.org/jira/browse/CAMEL-26918)

Camel export with test plugin should detect all required test dependencies from Citrus YAML sources

[CAMEL-26916](https://issues.apache.org/jira/browse/CAMEL-26916)

camel-yaml-dsl-validator - an insecure opt-in that can be set on the component keeps its default when reading the body

[CAMEL-26901](https://issues.apache.org/jira/browse/CAMEL-26901)

camel-jbang - camel run: dependency resolution mixes library versions on the classpath, ignores failed downloads, and downloads jars already on the classpath

[CAMEL-26896](https://issues.apache.org/jira/browse/CAMEL-26896)

camel-openfga - preserve relationship condition on tuple write and read

[CAMEL-26894](https://issues.apache.org/jira/browse/CAMEL-26894)

camel-package-maven-plugin - no default value for java.lang.Boolean options that declare none

[CAMEL-26893](https://issues.apache.org/jira/browse/CAMEL-26893)

camel-core - adding routes with explicit ids slows quadratically

[CAMEL-26879](https://issues.apache.org/jira/browse/CAMEL-26879)

camel-keycloak, camel-shiro - add the security policy beans to the bean catalog

[CAMEL-26878](https://issues.apache.org/jira/browse/CAMEL-26878)

camel-jbang - AI tools: a write that appends messages to a file without a separator gets a note

[CAMEL-26877](https://issues.apache.org/jira/browse/CAMEL-26877)

camel-jbang - AI tools: camel\_catalog\_doc of an EIP lists the exchange properties it sets

[CAMEL-26876](https://issues.apache.org/jira/browse/CAMEL-26876)

camel-jbang - AI tools: a Citrus test that verifies a log line with regex escapes is refused with the line to write

[CAMEL-26875](https://issues.apache.org/jira/browse/CAMEL-26875)

camel-jbang - AI tools: the answer to a repeated read says what to do next

[CAMEL-26874](https://issues.apache.org/jira/browse/CAMEL-26874)

camel-jbang - AI tools: the refusal of two EIPs in one step gives the line to write

[CAMEL-26873](https://issues.apache.org/jira/browse/CAMEL-26873)

camel-langchain4j-embeddings - deprecate the CamelLangChain4jEmbeddingsFinishReason header

[CAMEL-26867](https://issues.apache.org/jira/browse/CAMEL-26867)

camel-util - TimeSource: log the install of each provider class once at INFO, and check every core module and more clock calls

[CAMEL-26862](https://issues.apache.org/jira/browse/CAMEL-26862)

camel-jbang - Remove workarounds that TamboUI 0.7.0 makes unnecessary

[CAMEL-26861](https://issues.apache.org/jira/browse/CAMEL-26861)

camel-jbang - Mouse commands in recorded tapes

[CAMEL-26860](https://issues.apache.org/jira/browse/CAMEL-26860)

camel-jbang - Use Constraint.fit() for table column widths

[CAMEL-26859](https://issues.apache.org/jira/browse/CAMEL-26859)

camel-jbang - Use TamboUI TextEditing for text input and word-wise editing

[CAMEL-26858](https://issues.apache.org/jira/browse/CAMEL-26858)

camel-jbang - Use the Kitty keyboard protocol and review the key bindings

[CAMEL-26851](https://issues.apache.org/jira/browse/CAMEL-26851)

camel-main - transacted with a local transaction manager when the application has one datasource

[CAMEL-26845](https://issues.apache.org/jira/browse/CAMEL-26845)

camel-opa/openfga/spiffe - add consistent decision observability

[CAMEL-26842](https://issues.apache.org/jira/browse/CAMEL-26842)

camel-openfga - support streamed object queries with cancellation

[CAMEL-26841](https://issues.apache.org/jira/browse/CAMEL-26841)

camel-openfga - add mutation conflict options and combined writes

[CAMEL-26840](https://issues.apache.org/jira/browse/CAMEL-26840)

camel-openfga - support native server-side BatchCheck

[CAMEL-26838](https://issues.apache.org/jira/browse/CAMEL-26838)

camel-opa - support bundle-aware server readiness checks

[CAMEL-26837](https://issues.apache.org/jira/browse/CAMEL-26837)

camel-opa - support explicit input expressions and mapper beans

[CAMEL-26836](https://issues.apache.org/jira/browse/CAMEL-26836)

camel-opa - reload validated WASM bundles atomically

[CAMEL-26834](https://issues.apache.org/jira/browse/CAMEL-26834)

camel-spiffe - support explicit local SVID identity selection

[CAMEL-26833](https://issues.apache.org/jira/browse/CAMEL-26833)

camel-spiffe - expose identity readiness, expiry and refresh status

[CAMEL-26832](https://issues.apache.org/jira/browse/CAMEL-26832)

camel-spiffe - support verified peer identity across HTTP transports

[CAMEL-26831](https://issues.apache.org/jira/browse/CAMEL-26831)

camel-spiffe - preserve request bodies during JWT-SVID validation

[CAMEL-26829](https://issues.apache.org/jira/browse/CAMEL-26829)

camel-opa - preserve per-element fail-open diagnostics in batch results

[CAMEL-26825](https://issues.apache.org/jira/browse/CAMEL-26825)

camel-jbang - AI tools: the refusal of a constant with ${...} gives the lines to write

[CAMEL-26823](https://issues.apache.org/jira/browse/CAMEL-26823)

camel-core - the route topology says whether a route waits for the answer of the route it sends to

[CAMEL-26822](https://issues.apache.org/jira/browse/CAMEL-26822)

camel-kafka - the Kafka idempotent and key-value repositories force acks=1, so a leader failover can drop acknowledged records

[CAMEL-26820](https://issues.apache.org/jira/browse/CAMEL-26820)

camel-chaos - more to try: a circuit breaker around a route call, the HTTP calls of toD, and replay of the files a file route took

[CAMEL-26817](https://issues.apache.org/jira/browse/CAMEL-26817)

camel-chaos - every suggested rule says what should hold: an expectation by default

[CAMEL-26815](https://issues.apache.org/jira/browse/CAMEL-26815)

camel-kafka - allow a per-fetcher poll exception strategy

[CAMEL-26814](https://issues.apache.org/jira/browse/CAMEL-26814)

camel-jbang - run options form: pick a chaos scenario of an example or folder

[CAMEL-26813](https://issues.apache.org/jira/browse/CAMEL-26813)

Documentation: explain error handling across routes (a calling route's onException does not run for a failure the called route's error handler dealt with)

[CAMEL-26812](https://issues.apache.org/jira/browse/CAMEL-26812)

camel-sanitizer - the stack taken at every first callback makes a route about 60 times slower with the default stackDepth=32

[CAMEL-26804](https://issues.apache.org/jira/browse/CAMEL-26804)

camel-jbang - a chaos experiment that feeds a broker run by camel infra does not warn about a real system

[CAMEL-26803](https://issues.apache.org/jira/browse/CAMEL-26803)

camel-jbang - a chaos experiment refuses a feed that does not reach the routes of its expectations

[CAMEL-26797](https://issues.apache.org/jira/browse/CAMEL-26797)

camel-chaos - an experiment does not pass while the route of its expectation failed, and a lost expectation between two routes that are not a hand-off warns

[CAMEL-26795](https://issues.apache.org/jira/browse/CAMEL-26795)

camel-jbang - a chaos experiment feeds a file route with files its filter takes, and camel cmd send --repeat numbers a CamelFileName

[CAMEL-26793](https://issues.apache.org/jira/browse/CAMEL-26793)

camel-jbang - a chaos experiment feeds a route that serves HTTP with HTTP requests, and counts the status codes the clients got

[CAMEL-26792](https://issues.apache.org/jira/browse/CAMEL-26792)

camel-jbang - a chaos experiment says why a route cannot be fed, and warns when the feed goes to a real system

[CAMEL-26791](https://issues.apache.org/jira/browse/CAMEL-26791)

camel-chaos - an expectation that can judge a duplicate fault: were the duplicates processed twice

[CAMEL-26790](https://issues.apache.org/jira/browse/CAMEL-26790)

camel-chaos - an experiment that cannot tell does not pass: a fault that never fired, failures outside its expectations, an expectation of failures in a route with a dead letter channel

[CAMEL-26788](https://issues.apache.org/jira/browse/CAMEL-26788)

camel-jbang - camel cmd chaos-explore saves its report, and a replayable scenario per failed experiment, in test/chaos

[CAMEL-26787](https://issues.apache.org/jira/browse/CAMEL-26787)

camel-jbang - let there be chaos: the playbook as an MCP prompt, and camel cmd chaos-explore with the AI of camel ask

[CAMEL-26786](https://issues.apache.org/jira/browse/CAMEL-26786)

camel-jbang - camel cmd chaos-experiment: one experiment in one call, with its traffic and the wait for its verdict

[CAMEL-26776](https://issues.apache.org/jira/browse/CAMEL-26776)

camel-support: Ensure KeyValueRepository instances isolate namespaces across components and patterns

[CAMEL-26774](https://issues.apache.org/jira/browse/CAMEL-26774)

camel-chaos - the experiments of an exploration: what each one did, and its verdict, in the journal

[CAMEL-26773](https://issues.apache.org/jira/browse/CAMEL-26773)

camel-chaos - the journal of an exploration: a budget it enforces, the baseline, and the rules tried, in the report

[CAMEL-26772](https://issues.apache.org/jira/browse/CAMEL-26772)

camel-chaos - what to try offers pairs of faults to try together: an outage while the dead letter channel fails, a slow service that also fails

[CAMEL-26771](https://issues.apache.org/jira/browse/CAMEL-26771)

camel-chaos - what to try says how to feed each route: by itself, curl, a file, or camel cmd send

[CAMEL-26769](https://issues.apache.org/jira/browse/CAMEL-26769)

camel-sanitizer - dev console, camel get sanitizer and camel run --sanitizer

[CAMEL-26768](https://issues.apache.org/jira/browse/CAMEL-26768)

camel-sanitizer - rule R2: each consumer commit runs exactly once

[CAMEL-26767](https://issues.apache.org/jira/browse/CAMEL-26767)

camel-jbang - camel cmd send: --repeat, --interval and a folder of messages, to feed a route

[CAMEL-26766](https://issues.apache.org/jira/browse/CAMEL-26766)

camel-jbang - Support custom plugin configuration path

[CAMEL-26765](https://issues.apache.org/jira/browse/CAMEL-26765)

camel-chaos - see through stub endpoints: suggestions for stubbed remote endpoints, and kept consumers

[CAMEL-26764](https://issues.apache.org/jira/browse/CAMEL-26764)

camel-jbang - Let plugins decide per-command whether to add customizations and dependencies

[CAMEL-26761](https://issues.apache.org/jira/browse/CAMEL-26761)

camel-chaos - keep chaos scenarios in test/chaos, which camel run already leaves alone

[CAMEL-26758](https://issues.apache.org/jira/browse/CAMEL-26758)

camel-jbang - AI tools: the third identical refused write gets the fix that the refusal gave

[CAMEL-26757](https://issues.apache.org/jira/browse/CAMEL-26757)

camel-chaos - test that chaos step rules and the exchange sanitizer work together

[CAMEL-26752](https://issues.apache.org/jira/browse/CAMEL-26752)

camel-util - TimeSource: a check against direct clock calls in the moved classes, and a log line for a non-default provider

[CAMEL-26751](https://issues.apache.org/jira/browse/CAMEL-26751)

camel-sanitizer - R1 still pending: warn about a step whose callback has not come

[CAMEL-26748](https://issues.apache.org/jira/browse/CAMEL-26748)

camel-jbang - self-update and web installers: switch to a nightly SNAPSHOT build of the Camel CLI

[CAMEL-26742](https://issues.apache.org/jira/browse/CAMEL-26742)

camel-core - on completion listener SPI for the exchange sanitizer

[CAMEL-26738](https://issues.apache.org/jira/browse/CAMEL-26738)

docs - Key-Value Repository pages show old table names for the JDBC, JPA and Cassandra repositories

[CAMEL-26733](https://issues.apache.org/jira/browse/CAMEL-26733)

camel-jbang - camel dirty --clean also cleans the logs of previous runs

[CAMEL-26731](https://issues.apache.org/jira/browse/CAMEL-26731)

camel-jbang - MCP and AI tools: load a chaos scenario, and what to try (chaos suggest)

[CAMEL-26730](https://issues.apache.org/jira/browse/CAMEL-26730)

camel-jbang - AI tools: a literal \\n between a value and the next key is written as a line break, and a file named as a Citrus http body goes under resource:

[CAMEL-26721](https://issues.apache.org/jira/browse/CAMEL-26721)

camel-jbang - describe the chaos you want in your own words, and the AI turns it into checked rules

[CAMEL-26720](https://issues.apache.org/jira/browse/CAMEL-26720)

camel-chaos - chaos-add --dry-run and a check tool say what a rule would hit, without adding it

[CAMEL-26719](https://issues.apache.org/jira/browse/CAMEL-26719)

camel-chaos - when= fires a rule only for the messages that meet a condition

[CAMEL-26718](https://issues.apache.org/jira/browse/CAMEL-26718)

camel-chaos - in= narrows a rule to the sends and steps of a route, and a route can fail or be slow at its entry

[CAMEL-26717](https://issues.apache.org/jira/browse/CAMEL-26717)

camel-chaos - the integration name is optional when one runs, the hooks of a rule are the ones that can fire, and a rule in plain words

[CAMEL-26715](https://issues.apache.org/jira/browse/CAMEL-26715)

camel-core - Polling consumers: keep when a poll last found something, and when it last polled

[CAMEL-26714](https://issues.apache.org/jira/browse/CAMEL-26714)

camel-sanitizer - exchange sanitizer module with rule R1 (the callback of a step is called exactly once) and a JUnit extension

[CAMEL-26713](https://issues.apache.org/jira/browse/CAMEL-26713)

camel-console - the timeline records the faults of the chaos rules and the routes they had down

[CAMEL-26703](https://issues.apache.org/jira/browse/CAMEL-26703)

camel-sql - docs: fix recoveryByInstance name, default createString and orphan lock conditions

[CAMEL-26699](https://issues.apache.org/jira/browse/CAMEL-26699)

camel-jbang - chaos screen: findings of a hands-on round (poll targets, expectation count, pick order, effect of delays and polls)

[CAMEL-26698](https://issues.apache.org/jira/browse/CAMEL-26698)

camel-console - the redeliveries and the failures handled of routes and processors, and show them in the camel-jbang Routes tab

[CAMEL-26695](https://issues.apache.org/jira/browse/CAMEL-26695)

camel-jbang - chaos screen: add, change and remove rules, add from the known rules, and chaos from the diagram

[CAMEL-26691](https://issues.apache.org/jira/browse/CAMEL-26691)

camel-jbang - a timeline of an integration: errors and route outcomes per second, with chaos rules as a layer

[CAMEL-26690](https://issues.apache.org/jira/browse/CAMEL-26690)

camel-jbang - AI tools: Citrus test refusals show the send and receive actions, column and misread messages give lines that work, an sftp login, a header read in a split, jsonpath at write time, and eval on a JSON text body

[CAMEL-26689](https://issues.apache.org/jira/browse/CAMEL-26689)

camel-chaos - a model of the chaos rules in camel-catalog: targets, hooks, faults, parameters and known rules

[CAMEL-26688](https://issues.apache.org/jira/browse/CAMEL-26688)

camel-core - step listener SPI for the exchange sanitizer

[CAMEL-26687](https://issues.apache.org/jira/browse/CAMEL-26687)

camel-spring-ldap - the authenticate operation fails fast when the password is missing or empty

[CAMEL-26685](https://issues.apache.org/jira/browse/CAMEL-26685)

camel-docker - imagepull/imagepush: use endpoint auth only for its own registry

[CAMEL-26683](https://issues.apache.org/jira/browse/CAMEL-26683)

camel-opentelemetry - OpenTelemetryTracingStrategy only recognises the correlation context processors when no other strategy wrapped them

[CAMEL-26681](https://issues.apache.org/jira/browse/CAMEL-26681)

camel-xmpp - the consumer's connection monitor reconnects outside the account's lock, and a consumer and a group chat producer of one room both re-enter it after a reconnect

[CAMEL-26679](https://issues.apache.org/jira/browse/CAMEL-26679)

camel-chaos - new faults: error or corrupt after the send, timeout, jittered delay, start offset, bursts, repeated lifecycle, more corrupt modes

[CAMEL-26678](https://issues.apache.org/jira/browse/CAMEL-26678)

camel-chaos - live state of the rules: observed rate, recent faults, the effect of each rule, and the exchange marked with the rule

[CAMEL-26677](https://issues.apache.org/jira/browse/CAMEL-26677)

camel-chaos - expectations on the error handler: handled, redeliveries and failed counts of a route

[CAMEL-26676](https://issues.apache.org/jira/browse/CAMEL-26676)

camel-chaos - feedback while adding rules: warnings for rules that match nothing, skip reasons, lifecycle state and empty output in camel get chaos

[CAMEL-26671](https://issues.apache.org/jira/browse/CAMEL-26671)

camel-mina-sftp - existsFile counts dangling links and server errors as missing; readLock=changed lists the directory

[CAMEL-26670](https://issues.apache.org/jira/browse/CAMEL-26670)

camel-aws2-kinesis - the polling consumer reads the shards and routes their records on ForkJoinPool.commonPool()

[CAMEL-26669](https://issues.apache.org/jira/browse/CAMEL-26669)

camel-aws2-kinesis - the polling consumer routes the whole GetRecords response before a stop or suspend

[CAMEL-26668](https://issues.apache.org/jira/browse/CAMEL-26668)

camel-mcp-server - polish the error responses on /mcp when a request fails

[CAMEL-26667](https://issues.apache.org/jira/browse/CAMEL-26667)

camel-chaos - findings from the hands-on round of stage 1: report accuracy, feedback on rules, live rule state, new faults

[CAMEL-26665](https://issues.apache.org/jira/browse/CAMEL-26665)

camel-mcp-server - optional allow-list for the Host header on /mcp (Camel Main engine)

[CAMEL-26662](https://issues.apache.org/jira/browse/CAMEL-26662)

camel-aws2-s3 - consumer gets every object of a poll before routing the first, and ignoreBody=true still downloads them

[CAMEL-26658](https://issues.apache.org/jira/browse/CAMEL-26658)

camel-amqp - the producer opens a new broker connection per message when the component builds the ConnectionFactory

[CAMEL-26657](https://issues.apache.org/jira/browse/CAMEL-26657)

camel-ftp, camel-sftp - stepwise cd per path segment and back, and the autoCreate directory check, on every file

[CAMEL-26656](https://issues.apache.org/jira/browse/CAMEL-26656)

camel-sftp - existsFile, fastExistsCheck and readLock=changed list the whole parent directory instead of one stat

[CAMEL-26655](https://issues.apache.org/jira/browse/CAMEL-26655)

camel-azure-storage-blob - consumer lists every page and opens every blob before routing; add maxMessagesPerPoll

[CAMEL-26650](https://issues.apache.org/jira/browse/CAMEL-26650)

camel-aws2-kinesis - consumer fetches one record per GetRecords call by default (maxResultsPerRequest=1)

[CAMEL-26649](https://issues.apache.org/jira/browse/CAMEL-26649)

camel-aws2-sqs - consumer receives one message per ReceiveMessage and deletes messages one by one by default

[CAMEL-26644](https://issues.apache.org/jira/browse/CAMEL-26644)

camel-file: getFile() and getDirectory() return inconsistent path separators on Linux/macOS

[CAMEL-26635](https://issues.apache.org/jira/browse/CAMEL-26635)

camel-mina-sftp, camel-sftp - stop listing the directory once maxMessagesPerPoll files are accepted

[CAMEL-26632](https://issues.apache.org/jira/browse/CAMEL-26632)

camel-jbang - AI tools and messages: resource: in a ternary, a header copied to itself, a condition under otherwise:, variableReceive under parameters:, a Groovy class without its import, and text after a Simple function

[CAMEL-26612](https://issues.apache.org/jira/browse/CAMEL-26612)

camel-jbang - camel eval --isolated and camel transform message do not load the plugins

[CAMEL-26609](https://issues.apache.org/jira/browse/CAMEL-26609)

docs - the component pages show their DST worlds (the dstWorlds of the catalog) in a section

[CAMEL-26608](https://issues.apache.org/jira/browse/CAMEL-26608)

camel-jbang - a chaos screen: the rules, the report and the verdict of a running integration, live

[CAMEL-26607](https://issues.apache.org/jira/browse/CAMEL-26607)

camel-chaos - stage 2: more flexible rules and conditions (errors at the route entry, a when= condition on the message, loose prompts through AI)

[CAMEL-26592](https://issues.apache.org/jira/browse/CAMEL-26592)

camel-core - the apiContextPath description says it serves the API documentation, and the pollEnrich docs read the same file again

[CAMEL-26591](https://issues.apache.org/jira/browse/CAMEL-26591)

camel-jbang - AI tools: an & in an endpoint parameter, the headers a cut answer leaves out, find with several words, and the closest option of an EIP

[CAMEL-26587](https://issues.apache.org/jira/browse/CAMEL-26587)

camel-netty: NettyPayloadHelper should check transferExchange before processing transferred exchange objects

[CAMEL-26572](https://issues.apache.org/jira/browse/CAMEL-26572)

camel-jbang - AI tools: catalog lookups find message headers and file: functions, and a filter with no match says where the option is

[CAMEL-26568](https://issues.apache.org/jira/browse/CAMEL-26568)

camel-jbang - AI tools and messages: a JMS reply that replaces the message, file as a language, ${file:noext}, parseText on bytes, and an unused placeholder

[CAMEL-26567](https://issues.apache.org/jira/browse/CAMEL-26567)

camel-jms / camel-sjms - text that is not a String is sent as a TextMessage, and the ObjectMessage error names the class of the body

[CAMEL-26564](https://issues.apache.org/jira/browse/CAMEL-26564)

camel-jbang - AI tools: check a Citrus test against the test schema of the Citrus catalog

[CAMEL-26562](https://issues.apache.org/jira/browse/CAMEL-26562)

camel-opa, camel-openfga - let the security policies use the global SSL context

[CAMEL-26560](https://issues.apache.org/jira/browse/CAMEL-26560)

camel-openfga - document how to give conditionContext typed values from YAML

[CAMEL-26559](https://issues.apache.org/jira/browse/CAMEL-26559)

camel-opa/openfga/spiffe - add the security policy beans to the bean catalog

[CAMEL-26553](https://issues.apache.org/jira/browse/CAMEL-26553)

camel-spring-ai-embeddings and camel-langchain4j-embeddings - embed bodies that have a real converter to String, such as char\[\] and ByteBuf

[CAMEL-26552](https://issues.apache.org/jira/browse/CAMEL-26552)

camel-kubernetes - custom-resources takes the namespace option before the header, unlike the other producers

### New Feature (30)

[CAMEL-27573](https://issues.apache.org/jira/browse/CAMEL-27573)

camel-ibm-watsonx-ai - detectContext and detectGenerated operations

[CAMEL-27544](https://issues.apache.org/jira/browse/CAMEL-27544)

camel-langchain4j - CamelContentRetriever Camel endpoint into a LangChain4j ContentRetriever

[CAMEL-27480](https://issues.apache.org/jira/browse/CAMEL-27480)

camel-opensearch - add an apiKey option to log in with an OpenSearch API key

[CAMEL-27479](https://issues.apache.org/jira/browse/CAMEL-27479)

camel-elasticsearch - add an apiKey option to log in with an Elasticsearch API key

[CAMEL-27386](https://issues.apache.org/jira/browse/CAMEL-27386)

camel-xsd-json-starter: add the Spring Boot starter for the camel-xsd-json data format

[CAMEL-27376](https://issues.apache.org/jira/browse/CAMEL-27376)

camel-jbang - camel generate wsdl / camel wsdl info: list the services, ports and operations of a WSDL and scaffold a route

[CAMEL-27375](https://issues.apache.org/jira/browse/CAMEL-27375)

XML <-> JSON driven by an XML Schema (XSD), for SOAP payloads without generated classes

[CAMEL-27345](https://issues.apache.org/jira/browse/CAMEL-27345)

camel-maven-plugin - camel:audit goal checks the project dependencies for CVEs in CI/CD and can fail the build

[CAMEL-27344](https://issues.apache.org/jira/browse/CAMEL-27344)

CVE audit - offline OSV database (Maven all.zip from a configurable URL) so no coordinates leave the company

[CAMEL-27340](https://issues.apache.org/jira/browse/CAMEL-27340)

camel-jbang - camel dependency audit checks the dependencies against OSV.dev and the Apache Camel security advisories

[CAMEL-27329](https://issues.apache.org/jira/browse/CAMEL-27329)

camel-protobuf - a schema option with the .proto text, to read and write a DynamicMessage without generated classes (new camel-protobuf-schema)

[CAMEL-27274](https://issues.apache.org/jira/browse/CAMEL-27274)

\[Simple\] Add new XML functions for Simple language

[CAMEL-27269](https://issues.apache.org/jira/browse/CAMEL-27269)

camel-core - add the application-x-unchanged data type, which leaves the message as it is

[CAMEL-27144](https://issues.apache.org/jira/browse/CAMEL-27144)

camel-ai-tool - allowedRoles option: a tool route names the roles its caller needs

[CAMEL-27130](https://issues.apache.org/jira/browse/CAMEL-27130)

camel-kafka - a schemaRegistryVendor option that sets up the serde classes and registry properties of a schema registry

[CAMEL-26847](https://issues.apache.org/jira/browse/CAMEL-26847)

camel-cedar - add embedded authorization producer and security policy

[CAMEL-26843](https://issues.apache.org/jira/browse/CAMEL-26843)

camel-openfga - add a change-log consumer with durable checkpoints

[CAMEL-26760](https://issues.apache.org/jira/browse/CAMEL-26760)

camel-chaos - stage 3: let there be chaos, an AI agent explores chaos rules on a project by itself and reports back

[CAMEL-26735](https://issues.apache.org/jira/browse/CAMEL-26735)

New component camel-vertx-mqtt: MQTT 3.1.1 and 5 client based on the Vert.x MQTT client

[CAMEL-26728](https://issues.apache.org/jira/browse/CAMEL-26728)

camel-chaos - what has been tried: the kinds of faults tried per route, how it went, and what is left

[CAMEL-26727](https://issues.apache.org/jira/browse/CAMEL-26727)

camel-chaos - what to try: chaos rules suggested per route from what the route does

[CAMEL-26726](https://issues.apache.org/jira/browse/CAMEL-26726)

camel-chaos - expectations on the time of a route and on the messages lost between two routes

[CAMEL-26725](https://issues.apache.org/jira/browse/CAMEL-26725)

camel-jbang - make a test of a chaos rule with AI, so a finding runs again with the same faults

[CAMEL-26724](https://issues.apache.org/jira/browse/CAMEL-26724)

camel-chaos - assertions for chaos in a test: the verdict, an expectation, and how often a rule fired

[CAMEL-26723](https://issues.apache.org/jira/browse/CAMEL-26723)

camel-jbang - make a chaos rule of a real error, to prove a fix against the same failure

[CAMEL-26722](https://issues.apache.org/jira/browse/CAMEL-26722)

camel-chaos - scenario files and a verdict as the exit code of camel run

[CAMEL-26702](https://issues.apache.org/jira/browse/CAMEL-26702)

camel-jbang - chaos screen: explain with AI what a chaos rule did, its impact, and how to cope with it

[CAMEL-26700](https://issues.apache.org/jira/browse/CAMEL-26700)

camel-jbang - an About screen in the Overview: what an integration does, at a glance and without AI

[CAMEL-26630](https://issues.apache.org/jira/browse/CAMEL-26630)

camel-core - exchange sanitizer: dev-mode checks that each exchange's callback runs exactly once and each consumer commit runs once

[CAMEL-26556](https://issues.apache.org/jira/browse/CAMEL-26556)

OpenSearchClient should be configurable at the endpoint level

### Sub-task (17)

[CAMEL-27515](https://issues.apache.org/jira/browse/CAMEL-27515)

camel-core - after a VirtualMachineError thrown by a processor, the rest of the route runs later on the next exchange of the same thread

[CAMEL-27474](https://issues.apache.org/jira/browse/CAMEL-27474)

camel-hazelcast - the hazelcast-seda consumer and the queue consumer in poll mode stop for good after an Error from the poll

[CAMEL-27473](https://issues.apache.org/jira/browse/CAMEL-27473)

camel-aws2-sqs - extendMessageVisibility: the visibility is no longer extended after one failure that is not an SdkException

[CAMEL-27470](https://issues.apache.org/jira/browse/CAMEL-27470)

camel-timer - a VirtualMachineError in a timer route stops every timer route with the same timer name

[CAMEL-27313](https://issues.apache.org/jira/browse/CAMEL-27313)

camel-ai-observability - a genai dev console with the agent runs, model calls and tool calls

[CAMEL-27312](https://issues.apache.org/jira/browse/CAMEL-27312)

camel-jbang - the MCP server shows the agent runs, model calls and tool calls of the GenAI spans

[CAMEL-27142](https://issues.apache.org/jira/browse/CAMEL-27142)

camel-openai - record the detailed and full GenAI data for the responses operation

[CAMEL-27135](https://issues.apache.org/jira/browse/CAMEL-27135)

camel-jbang - show the agent runs, tool calls and messages of the detailed and full GenAI observability levels

[CAMEL-27131](https://issues.apache.org/jira/browse/CAMEL-27131)

camel-ai-observability - observability levels with agent, tool and message data, and no double recording of calls traced by AI frameworks

[CAMEL-26963](https://issues.apache.org/jira/browse/CAMEL-26963)

camel-jbang-mcp - remove or fold the niche and stale tools that the consolidation does not cover yet

[CAMEL-26942](https://issues.apache.org/jira/browse/CAMEL-26942)

camel-jbang - design: a resident CLI daemon or a native front for the short commands

[CAMEL-26941](https://issues.apache.org/jira/browse/CAMEL-26941)

camel-jbang - camel status <name> --json: the state of an integration in one call

[CAMEL-26939](https://issues.apache.org/jira/browse/CAMEL-26939)

camel-jbang - camel dev: reload faster and let camel cmd reload wait for the outcome

[CAMEL-26938](https://issues.apache.org/jira/browse/CAMEL-26938)

camel-jbang - faster cmd actions: shorter action polls on both sides

[CAMEL-26937](https://issues.apache.org/jira/browse/CAMEL-26937)

camel-jbang - faster startup of the short commands: no JLine terminal or log4j when not needed, and C1 for the CLI JVM

[CAMEL-26936](https://issues.apache.org/jira/browse/CAMEL-26936)

camel-jbang - camel run --background and camel\_run report readiness up to 1.5 s late

[CAMEL-26557](https://issues.apache.org/jira/browse/CAMEL-26557)

camel-util - BoundedExecutorService: a task of the executor runs nested work inline with the Abort policy too

### Task (14)

[CAMEL-27548](https://issues.apache.org/jira/browse/CAMEL-27548)

camel-pqc - migrate PQC DataFormat to hybrid wire format v2

[CAMEL-27347](https://issues.apache.org/jira/browse/CAMEL-27347)

camel-catalog - keep the security advisories and known releases in sync with camel-website before each release

[CAMEL-27343](https://issues.apache.org/jira/browse/CAMEL-27343)

camel-jbang - move the CVE audit (OSV.dev client, Camel advisories) to a small tooling module for reuse by a Maven plugin

[CAMEL-27311](https://issues.apache.org/jira/browse/CAMEL-27311)

camel-ibm-watson-language - deprecate the component, as IBM deprecated Watson Natural Language Understanding

[CAMEL-27238](https://issues.apache.org/jira/browse/CAMEL-27238)

camel-netty-http - deprecate the shared HTTP server (nettySharedHttpServer)

[CAMEL-27162](https://issues.apache.org/jira/browse/CAMEL-27162)

Upgrade guide 4.24 - a section for the changes in the Kamelet catalog

[CAMEL-27082](https://issues.apache.org/jira/browse/CAMEL-27082)

camel-spring-boot - camel-core-starter still ships the camel.cloud.\*.service-discovery configuration properties of the removed Service Call EIP

[CAMEL-27002](https://issues.apache.org/jira/browse/CAMEL-27002)

camel-jbang / camel-yaml-dsl - Remove Pipe support: camel bind, .pipe.yaml files and kind: Pipe

[CAMEL-26902](https://issues.apache.org/jira/browse/CAMEL-26902)

camel-keycloak - Keycloak 26.8.2 requires the kc-admin-api client scope for Admin REST API calls

[CAMEL-26852](https://issues.apache.org/jira/browse/CAMEL-26852)

camel-jbang - upgrade to Citrus 5.2.0 and run its aesh commands in the test plugin

[CAMEL-26846](https://issues.apache.org/jira/browse/CAMEL-26846)

camel-cedar - validate embedded engine feasibility and portability

[CAMEL-26839](https://issues.apache.org/jira/browse/CAMEL-26839)

camel-opa - benchmark static WASM data preparation on every borrow

[CAMEL-26694](https://issues.apache.org/jira/browse/CAMEL-26694)

Remove Roaster from the build tooling and camel-route-parser, in four stages

[CAMEL-26580](https://issues.apache.org/jira/browse/CAMEL-26580)

Enable Docling-Serve integration tests on ppc64le

### Test (71)

[CAMEL-27643](https://issues.apache.org/jira/browse/CAMEL-27643)

Fix flaky test BoxEventsConsumerTest

[CAMEL-27642](https://issues.apache.org/jira/browse/CAMEL-27642)

Fix flaky test ZipFileDataFormatTest

[CAMEL-27596](https://issues.apache.org/jira/browse/CAMEL-27596)

Fix flaky test BacklogTracerMessageHistoryMulticastSedaTest

[CAMEL-27594](https://issues.apache.org/jira/browse/CAMEL-27594)

Fix flaky test NettyProducerStrayExceptionTest

[CAMEL-27593](https://issues.apache.org/jira/browse/CAMEL-27593)

Fix flaky test AWS2S3StreamUploadStopStartTest

[CAMEL-27568](https://issues.apache.org/jira/browse/CAMEL-27568)

Fix flaky test NettyProducerStrayExceptionTest

[CAMEL-27562](https://issues.apache.org/jira/browse/CAMEL-27562)

camel-jbang-kubernetes - tests: no fixed 2 s retry waits, no timing assertion, no shared home directory

[CAMEL-27559](https://issues.apache.org/jira/browse/CAMEL-27559)

Fix flaky test CommunicationLossTest

[CAMEL-27558](https://issues.apache.org/jira/browse/CAMEL-27558)

Fix flaky test MinaSftpConsumerMaxMessagesPerPollListingIT

[CAMEL-27555](https://issues.apache.org/jira/browse/CAMEL-27555)

Fix flaky test JMSTransactionRollbackIT

[CAMEL-27554](https://issues.apache.org/jira/browse/CAMEL-27554)

Fix flaky test PulsarSuspendRouteIT

[CAMEL-27553](https://issues.apache.org/jira/browse/CAMEL-27553)

Fix flaky test FileConsumerQuartzSchedulerStartSchedulerTest

[CAMEL-27545](https://issues.apache.org/jira/browse/CAMEL-27545)

Fix flaky test HttpClientRouteSpringTest

[CAMEL-27540](https://issues.apache.org/jira/browse/CAMEL-27540)

Fix flaky test SftpProducerStopDuringHungUploadIT

[CAMEL-27539](https://issues.apache.org/jira/browse/CAMEL-27539)

Fix flkay test AzureStorageBlobCloudEventDataTypeTransformerRouteTest

[CAMEL-27532](https://issues.apache.org/jira/browse/CAMEL-27532)

Fix flaky test MinioConsumerMaxMessagesPerPollTest

[CAMEL-27512](https://issues.apache.org/jira/browse/CAMEL-27512)

Fix flaky MongoDbConsumerStopTest

[CAMEL-27511](https://issues.apache.org/jira/browse/CAMEL-27511)

Fix flaky test OpenApiScaffoldRestOpenApiTest

[CAMEL-27505](https://issues.apache.org/jira/browse/CAMEL-27505)

Fix flaky test Camel1145RouteTest

[CAMEL-27504](https://issues.apache.org/jira/browse/CAMEL-27504)

Fix flaky test RabbitMQProducerInvalidExchangeIT

[CAMEL-27451](https://issues.apache.org/jira/browse/CAMEL-27451)

Fix flaky test SemanticConsoleTest

[CAMEL-27440](https://issues.apache.org/jira/browse/CAMEL-27440)

Fix flaky test KubernetesClusterViewStopTest

[CAMEL-27428](https://issues.apache.org/jira/browse/CAMEL-27428)

Fix flaky test XsdJsonSecurityTest

[CAMEL-27426](https://issues.apache.org/jira/browse/CAMEL-27426)

Fix very flaky test ReplyManagerStopCompletesRequestsTest

[CAMEL-27424](https://issues.apache.org/jira/browse/CAMEL-27424)

camel-groovy: two test follow-ups from the reviews of CAMEL-27401 and CAMEL-27408

[CAMEL-27303](https://issues.apache.org/jira/browse/CAMEL-27303)

Fix flaky OpenFeatureLanguageTest

[CAMEL-27293](https://issues.apache.org/jira/browse/CAMEL-27293)

Fix flaky PQCSABERGenerateEncapsulationAESNoAutowiredTest

[CAMEL-27291](https://issues.apache.org/jira/browse/CAMEL-27291)

Fix flaky test KuduClientAutowiredTest

[CAMEL-27281](https://issues.apache.org/jira/browse/CAMEL-27281)

Fix flaky QuartzInjectedSchedulerTest

[CAMEL-27279](https://issues.apache.org/jira/browse/CAMEL-27279)

Fix flaky test JettyAsyncContinuationTimeoutTest

[CAMEL-27278](https://issues.apache.org/jira/browse/CAMEL-27278)

Fix flaky test SftpSimpleConsumeNoStartingDirIT

[CAMEL-27277](https://issues.apache.org/jira/browse/CAMEL-27277)

Fix flaky test SftpSimpleProduceDisconnectIT

[CAMEL-27276](https://issues.apache.org/jira/browse/CAMEL-27276)

Fix flaky test CosmosDbContainerOperationsIT

[CAMEL-27252](https://issues.apache.org/jira/browse/CAMEL-27252)

Fix flaky test JmsInOutRoutingSlipTest

[CAMEL-27231](https://issues.apache.org/jira/browse/CAMEL-27231)

Fix flaky test VertxMqttConsumerTest

[CAMEL-27158](https://issues.apache.org/jira/browse/CAMEL-27158)

Fix flaky test WSAddressingTest

[CAMEL-27157](https://issues.apache.org/jira/browse/CAMEL-27157)

Fix flaky test KafkaConsumerGroupInstanceIdIT

[CAMEL-27156](https://issues.apache.org/jira/browse/CAMEL-27156)

Fix flaky test RouteDiagramToolsTest

[CAMEL-27108](https://issues.apache.org/jira/browse/CAMEL-27108)

Fix flaky test ForegroundTimeTaskTest

[CAMEL-27106](https://issues.apache.org/jira/browse/CAMEL-27106)

Fix flaky test SftpConsumerWrongPasswordIT

[CAMEL-27105](https://issues.apache.org/jira/browse/CAMEL-27105)

Fix flaky test ActiveMQConsumeWildcardQueuesIT

[CAMEL-27095](https://issues.apache.org/jira/browse/CAMEL-27095)

Improve test time of camel-core module - round 3

[CAMEL-27029](https://issues.apache.org/jira/browse/CAMEL-27029)

Improve test time for camel-launcher

[CAMEL-27026](https://issues.apache.org/jira/browse/CAMEL-27026)

Improve test time for camel-chaos

[CAMEL-27007](https://issues.apache.org/jira/browse/CAMEL-27007)

Improve test time of camel-core module - round 2

[CAMEL-26897](https://issues.apache.org/jira/browse/CAMEL-26897)

Improve test time of AI :: MCP Server

[CAMEL-26890](https://issues.apache.org/jira/browse/CAMEL-26890)

Fix flaky test AsyncCxfTest

[CAMEL-26871](https://issues.apache.org/jira/browse/CAMEL-26871)

camel-core - the VirtualMachineError tests of CAMEL-26741 fail with the exchange sanitizer on

[CAMEL-26835](https://issues.apache.org/jira/browse/CAMEL-26835)

camel-spiffe - test SVID rotation, agent recovery and context restart

[CAMEL-26819](https://issues.apache.org/jira/browse/CAMEL-26819)

Improve test time of http module

[CAMEL-26777](https://issues.apache.org/jira/browse/CAMEL-26777)

Fix flaky test FailOverFeatureTest

[CAMEL-26759](https://issues.apache.org/jira/browse/CAMEL-26759)

Fix very flaky test XmppProducerReconnectTest

[CAMEL-26684](https://issues.apache.org/jira/browse/CAMEL-26684)

Fix flaky GrpcRouteControlledReplyTypeTest

[CAMEL-26680](https://issues.apache.org/jira/browse/CAMEL-26680)

Fix very flaky test DisruptorMultipleConsumersOnCompletionTest

[CAMEL-26638](https://issues.apache.org/jira/browse/CAMEL-26638)

camel-hazelcast - HazelcastReliableTopicConsumerLossTest.listenerCancelledByHazelcastIsReported is flaky

[CAMEL-26631](https://issues.apache.org/jira/browse/CAMEL-26631)

Fix flaky test BatchConsumerReconnectTest

[CAMEL-26629](https://issues.apache.org/jira/browse/CAMEL-26629)

Fix flaky JettyHttpEndpointDisconnectTest

[CAMEL-26628](https://issues.apache.org/jira/browse/CAMEL-26628)

Fix flaky UndertowHttpsSpringTest

[CAMEL-26625](https://issues.apache.org/jira/browse/CAMEL-26625)

camel-google-bigquery - run the integration tests on Floci GCP

[CAMEL-26624](https://issues.apache.org/jira/browse/CAMEL-26624)

camel-google-secret-manager - run the integration tests on Floci GCP

[CAMEL-26623](https://issues.apache.org/jira/browse/CAMEL-26623)

camel-google-firestore - run the integration tests on Floci GCP

[CAMEL-26622](https://issues.apache.org/jira/browse/CAMEL-26622)

camel-google-storage - run the integration tests on Floci GCP

[CAMEL-26621](https://issues.apache.org/jira/browse/CAMEL-26621)

camel-azure-functions - run the integration tests on Floci AZ

[CAMEL-26620](https://issues.apache.org/jira/browse/CAMEL-26620)

camel-azure-eventgrid - add integration tests on Floci AZ

[CAMEL-26619](https://issues.apache.org/jira/browse/CAMEL-26619)

camel-azure-servicebus - run the integration tests on Floci AZ

[CAMEL-26618](https://issues.apache.org/jira/browse/CAMEL-26618)

camel-azure-eventhubs - run the integration tests on Floci AZ

[CAMEL-26617](https://issues.apache.org/jira/browse/CAMEL-26617)

camel-azure-key-vault - run the integration tests on Floci AZ

[CAMEL-26616](https://issues.apache.org/jira/browse/CAMEL-26616)

camel-azure-cosmosdb - run the integration tests on Floci AZ

[CAMEL-26615](https://issues.apache.org/jira/browse/CAMEL-26615)

camel-azure-storage-datalake - run the integration tests on Floci AZ

[CAMEL-26600](https://issues.apache.org/jira/browse/CAMEL-26600)

Fix flaky test CxfProducerOperationTest.testInvokingAWrongServer

[CAMEL-26593](https://issues.apache.org/jira/browse/CAMEL-26593)

Improve test time for Kafka

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).