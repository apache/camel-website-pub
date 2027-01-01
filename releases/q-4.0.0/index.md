# Apache camel-quarkus 4.0.0 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

## Supported Java version

This version supports Java 21 and 25.

## Apache Camel Quarkus

| Download | Signature and checksum |
| --- | --- |
| [apache-camel-quarkus-4.0.0-src.zip](https://www.apache.org/dyn/closer.lua/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-src.zip) (Sources) | [PGP Signature](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-src.zip.asc), [SHA512 Checksum](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-src.zip.sha512) |
| [apache-camel-quarkus-4.0.0-sbom.xml](https://www.apache.org/dyn/closer.lua/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.xml) (SBOM, CycloneDX XML) | [PGP Signature](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.xml.asc), [SHA512 Checksum](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.xml.sha512) |
| [apache-camel-quarkus-4.0.0-sbom.json](https://www.apache.org/dyn/closer.lua/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.json) (SBOM, CycloneDX JSON) | [PGP Signature](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.json.asc), [SHA512 Checksum](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.json.sha512) |

## Git tag checkout

Release is tagged with `4.0.0` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel-quarkus.git
cd camel-quarkus
git checkout 4.0.0
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

[#9613](https://github.com/apache/camel-quarkus/issues/9613)

Skip guardrail classes without a no-arg constructor in langchain4j-ql4j

[#9611](https://github.com/apache/camel-quarkus/issues/9611)

Exclude Conscrypt from the Google extensions if possible

[#9604](https://github.com/apache/camel-quarkus/issues/9604)

Make aws-crt optional for camel-quarkus-aws2-s3

[#9599](https://github.com/apache/camel-quarkus/issues/9599)

ai-tool-langchain4j: make the Ollama tests deterministic and let them use an external Ollama

[#9587](https://github.com/apache/camel-quarkus/issues/9587)

spring-rabbitmq: native build fails when com.rabbitmq.client.ConnectionFactory is registered for reflection

[#9569](https://github.com/apache/camel-quarkus/issues/9569)

cxf-soap: Camel model classes trigger many "not in the Jandex index" warnings in native builds

[#9552](https://github.com/apache/camel-quarkus/issues/9552)

ai-tool: warn when \`@CamelAiTools\` is placed on a class that is not a \`@RegisterAiService\` interface

[#9550](https://github.com/apache/camel-quarkus/issues/9550)

Add camel-quarkus-xsd-json extension for the new camel-xsd-json data format

[#9545](https://github.com/apache/camel-quarkus/issues/9545)

ai-tool: test the Camel agent exclusion and nested argSchema through the LangChain4j bridge

[#9544](https://github.com/apache/camel-quarkus/issues/9544)

ai-tool: @CamelAiTools tag is ignored for Multi AI services called on the event loop

[#9534](https://github.com/apache/camel-quarkus/issues/9534)

ai-tool: documentation inaccuracies and gaps in usage.adoc

[#9532](https://github.com/apache/camel-quarkus/issues/9532)

Improve test coverage of the ai-tool extension

[#9529](https://github.com/apache/camel-quarkus/issues/9529)

Flaky TlsRegistryMutualTlsTest.callWithoutClientCertificateIsRejected (Broken pipe instead of TLS rejection)

[#9522](https://github.com/apache/camel-quarkus/issues/9522)

mcp-server: test and document MCP protocol version 2026-07-28 (stateless clients)

[#9515](https://github.com/apache/camel-quarkus/issues/9515)

tls-registry: improve support for components that build their own key and trust managers

[#9498](https://github.com/apache/camel-quarkus/issues/9498)

New example: secure-partner-gateway (OIDC, RBAC, tamper-evident audit)

[#9493](https://github.com/apache/camel-quarkus/issues/9493)

cyberark-vault example: tests fail to compile with Jackson 3 (Camel main)

[#9471](https://github.com/apache/camel-quarkus/issues/9471)

Add http-pqc-j25 example: post-quantum TLS without Bouncy Castle

[#9459](https://github.com/apache/camel-quarkus/issues/9459)

Add camel-quarkus-chaos extension for the new camel-chaos module (Camel 4.24)

[#9443](https://github.com/apache/camel-quarkus/issues/9443)

cxf-soap-ws-trust generate-certs.sh fails on RHEL 10 in FIPS mode with JDK 21

[#9434](https://github.com/apache/camel-quarkus/issues/9434)

Tests fail on FIPS with Red Hat JDK 25 - JVM

[#9427](https://github.com/apache/camel-quarkus/issues/9427)

langchain4j-ingest: use Camel's IngestIdFilter and align with the FILTERED answer for unknown media types

[#9421](https://github.com/apache/camel-quarkus/issues/9421)

CDI SPI beans without \`@Named\`/\`@Identifier\` are silently ignored

[#9410](https://github.com/apache/camel-quarkus/issues/9410)

Flaky native test Langchain4jIngestFilterIT (named register race)

[#9392](https://github.com/apache/camel-quarkus/issues/9392)

camel-quarkus-tika: MojibusterEncodingDetector fails to load in native mode (model resources not registered)

[#9390](https://github.com/apache/camel-quarkus/issues/9390)

Avoid eager loading of all Camel service classes at startup

[#9366](https://github.com/apache/camel-quarkus/issues/9366)

Re-enable JmsArtemisXATest.testJmsXARollback

[#9364](https://github.com/apache/camel-quarkus/issues/9364)

Re-enable jq tests

[#9363](https://github.com/apache/camel-quarkus/issues/9363)

Re-enable jms-artemis-ra tests

[#9362](https://github.com/apache/camel-quarkus/issues/9362)

Re-enable mcp-server tests

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).