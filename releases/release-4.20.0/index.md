# Apache camel 4.20.0 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

This release is the new Camel 4.20.0 release.

## Security fixes in this release

This release fixes the following 7 published vulnerabilities. See the [security advisories](../../security/) for all advisories.

-   [CVE-2026-40859](../../security/CVE-2026-40859.md) Medium Camel-Vertx-Http and Camel-Netty-Http: Unsafe Java deserialization of HTTP response bodies via a raw ObjectInputStream when transferException is enabled
-   [CVE-2026-40860](../../security/CVE-2026-40860.md) High Unsafe Deserialization of JMS ObjectMessage in camel-jms, camel-sjms, camel-sjms2 and camel-amqp
-   [CVE-2026-40858](../../security/CVE-2026-40858.md) High Camel-Infinispan: Unsafe Deserialization in ProtoStream Remote Aggregation Repository
-   [CVE-2026-40473](../../security/CVE-2026-40473.md) Medium Camel-Mina: Unsafe Deserialization in MinaConverter.toObjectInput() via TCP/UDP
-   [CVE-2026-40453](../../security/CVE-2026-40453.md) Medium Incomplete fix for CVE-2025-27636 in non-HTTP HeaderFilterStrategies (camel-jms, camel-sjms, camel-coap, camel-google-pubsub) allows case-variant header injection
-   [CVE-2026-40048](../../security/CVE-2026-40048.md) High Camel-PQC: Unsafe Deserialization from FileBasedKeyLifecycleManager
-   [CVE-2026-40022](../../security/CVE-2026-40022.md) Medium Camel-Platform-HTTP-Main: Authentication Bypass on Non-Root Context Paths in camel main runtime

## Supported Java version

This version supports Java 17, 21 and 25.

## Getting the Binaries using Maven

To use this release in your [Apache Maven](https://maven.apache.org) `pom.xml`, import the Camel Bill of Materials (BOM) and then include the `camel-core` and any other components needed without specifying the version.

Replace the `COMPONENT` with the artifact outlined in the [component documentation](../../components/next/)

```
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-bom</artifactId>
      <version>4.20.0</version>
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
      <version>4.20.0</version>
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
| [apache-camel-4.20.0-src.zip](https://archive.apache.org/dist/camel/apache-camel/4.20.0/apache-camel-4.20.0-src.zip) (Sources) | [PGP Signature](https://archive.apache.org/dist/camel/apache-camel/4.20.0/apache-camel-4.20.0-src.zip.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/apache-camel/4.20.0/apache-camel-4.20.0-src.zip.sha512) |
| [apache-camel-4.20.0-sbom.xml](https://archive.apache.org/dist/camel/apache-camel/4.20.0/apache-camel-4.20.0-sbom.xml) (SBOM, CycloneDX XML) | [PGP Signature](https://archive.apache.org/dist/camel/apache-camel/4.20.0/apache-camel-4.20.0-sbom.xml.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/apache-camel/4.20.0/apache-camel-4.20.0-sbom.xml.sha512) |
| [apache-camel-4.20.0-sbom.json](https://archive.apache.org/dist/camel/apache-camel/4.20.0/apache-camel-4.20.0-sbom.json) (SBOM, CycloneDX JSON) | [PGP Signature](https://archive.apache.org/dist/camel/apache-camel/4.20.0/apache-camel-4.20.0-sbom.json.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/apache-camel/4.20.0/apache-camel-4.20.0-sbom.json.sha512) |

## Git tag checkout

Release is tagged with `camel-4.20.0` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel.git
cd camel
git checkout camel-4.20.0
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

### Bug (5)

[CAMEL-24244](https://issues.apache.org/jira/browse/CAMEL-24244)

camel-base-engine: DefaultStreamCachingStrategy.updateSpool calls lock() instead of unlock() in finally, blocking other threads forever

[CAMEL-23355](https://issues.apache.org/jira/browse/CAMEL-23355)

camel-jbang: export with kamelet aws-ddb-sink - transformer aws2-ddb is not working

[CAMEL-23334](https://issues.apache.org/jira/browse/CAMEL-23334)

JBang plugin resolution checks remote repositories on every CLI invocation even when artifacts are cached locally

[CAMEL-23283](https://issues.apache.org/jira/browse/CAMEL-23283)

OpenTelemetry/Micrometer traces are not correctly structured for JMS-initiated routes

[CAMEL-23192](https://issues.apache.org/jira/browse/CAMEL-23192)

jbang export to quarkus generates wrong dockerfiles

### Dependency upgrade (1)

[CAMEL-23350](https://issues.apache.org/jira/browse/CAMEL-23350)

ci jobs - Upgrade to Maven Daemon 1.0.5

### Improvement (13)

[CAMEL-23351](https://issues.apache.org/jira/browse/CAMEL-23351)

camel-oaipmh: Add custom HTTP Headers

[CAMEL-23349](https://issues.apache.org/jira/browse/CAMEL-23349)

Camel OpenTelemetry2 programmatic baggage management

[CAMEL-23348](https://issues.apache.org/jira/browse/CAMEL-23348)

camel-jbang - Custom plugins cannot use JDK ServiceLoader

[CAMEL-23325](https://issues.apache.org/jira/browse/CAMEL-23325)

camel-jbang - Only accept xxx.camel.yaml and xxx.yaml as valid YAML DSL files

[CAMEL-23324](https://issues.apache.org/jira/browse/CAMEL-23324)

camel-vertx-http, camel-netty-http - Add deserialization filtering in helper utilities

[CAMEL-23322](https://issues.apache.org/jira/browse/CAMEL-23322)

camel-infinispan: align remote aggregation repository options with sibling repos

[CAMEL-23321](https://issues.apache.org/jira/browse/CAMEL-23321)

camel-jms, camel-sjms, camel-amqp - Add deserialization filtering for ObjectMessage handling

[CAMEL-23320](https://issues.apache.org/jira/browse/CAMEL-23320)

camel-platform-http-starter - Fix binary data corruption due to Spring Boot's default UTF-8 charset

[CAMEL-23319](https://issues.apache.org/jira/browse/CAMEL-23319)

Improve error handling and add input validation in camel-mina converters

[CAMEL-23315](https://issues.apache.org/jira/browse/CAMEL-23315)

camel-exec - Optimize custom header

[CAMEL-23314](https://issues.apache.org/jira/browse/CAMEL-23314)

camel-opensearch: Add SSLContextParameters support for TLS configuration

[CAMEL-23313](https://issues.apache.org/jira/browse/CAMEL-23313)

HeaderFilter Strategies: add lowerCase where it's not present - JMS, SJMS, CoAP, Google PubSub

[CAMEL-22497](https://issues.apache.org/jira/browse/CAMEL-22497)

camel-jbang - Can we make using HTTPS easier for camel.server

### New Feature (1)

[CAMEL-23331](https://issues.apache.org/jira/browse/CAMEL-23331)

camel-azure-storage-blob - Add support for blob snapshot creation and retrieval

### Task (5)

[CAMEL-23333](https://issues.apache.org/jira/browse/CAMEL-23333)

camel-core - Add documentation for sslContextParameters added to XML and YAML DSL

[CAMEL-23290](https://issues.apache.org/jira/browse/CAMEL-23290)

Update shibboleth Maven repository

[CAMEL-23164](https://issues.apache.org/jira/browse/CAMEL-23164)

camel-ftp-common - Move shared code into a common module

[CAMEL-22948](https://issues.apache.org/jira/browse/CAMEL-22948)

\[build\] ArgLine warning

[CAMEL-22555](https://issues.apache.org/jira/browse/CAMEL-22555)

\[build\] non-varargs call of varargs method with inexact argument type for last parameter

### Test (4)

[CAMEL-23366](https://issues.apache.org/jira/browse/CAMEL-23366)

VertxPlatformHttpProxyTest.testProxy test is failing

[CAMEL-23323](https://issues.apache.org/jira/browse/CAMEL-23323)

Some failing Infinispan IT tests blocked Ci during 2 hours and half

[CAMEL-23196](https://issues.apache.org/jira/browse/CAMEL-23196)

Tests fo rimpacted modules on github PRs are no more launched automatically

[CAMEL-22989](https://issues.apache.org/jira/browse/CAMEL-22989)

Fix issue related to failing test RunCommandITCase.runWithProperties

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).