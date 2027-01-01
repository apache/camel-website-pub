# Apache camel-kafka-connector 0.7.2 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

## Supported Java version

This version supports Java 8 and 11.

## Getting the binaries from Maven Central

We maintain a handy table linking to binary packages for the latest release on the [connector list](../../camel-kafka-connector/next/reference/index.md).

For this release you can use Maven Central Repository Search to find and download the binary packages. This search will show the packages from this release: `g:org.apache.camel.kafkaconnector AND l:package AND v:0.7.2`, or you can follow this link to the [search results](https://search.maven.org/search?q=g:org.apache.camel.kafkaconnector%20AND%20l:package%20AND%20v:0.7.2).

## Source Distribution

Source distribution contains all the artifacts Apache Camel project distributes in source form

## Apache Camel Kafka Connector

| Download | Signature and checksum |
| --- | --- |
| [camel-kafka-connector-0.7.2-src.zip](https://archive.apache.org/dist/camel/camel-kafka-connector/0.7.2/camel-kafka-connector-0.7.2-src.zip) (Sources) | [PGP Signature](https://archive.apache.org/dist/camel/camel-kafka-connector/0.7.2/camel-kafka-connector-0.7.2-src.zip.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/camel-kafka-connector/0.7.2/camel-kafka-connector-0.7.2-src.zip.sha512) |
| [Connectors download list](../../camel-kafka-connector/next/reference/index.md) |

## Git tag checkout

Release is tagged with `camel-kafka-connector0.7.2` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel-kafka-connector.git
cd camel-kafka-connector
git checkout camel-kafka-connector-0.7.2
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

[#1007](https://github.com/apache/camel-kafka-connector/pull/1007)

Fix problem when call 'context.errantRecordReporter()' will result in a NoSuchMethodException or NoClassDefFoundError when the sink connector is deployed to Connect runtimes older than Kafka 2.6

[#978](https://github.com/apache/camel-kafka-connector/issues/978)

Release 0.7.2 once Camel 3.7.2 will be released

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).