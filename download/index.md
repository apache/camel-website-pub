# Downloads

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Apache Camel is an open source integration framework for Java. A route reads from one system, transforms the message, and sends it to another, with 350+ connectors, error handling and retries. You write routes in Java, YAML or XML, and run them on Spring Boot, Quarkus or standalone.

**New to Camel?** You do not need the source archives on this page. Install the [Camel CLI](https://camel.apache.org/download/camel-cli-launcher/index.md) and follow [Getting Started](https://camel.apache.org/manual/getting-started.html) to run your first route. In a Maven or Gradle project, the build downloads Camel from Maven Central. [Why Camel](https://camel.apache.org/why-camel/index.md) says when Camel fits, and when another tool is the better choice.

**Which version?** Unless you need the latest features, consider a Long Term Support (LTS) version. It gets bug and security fixes for a longer time, up to one year.

There is a new release almost every month. We work to keep releases backward compatible, but a release can have breaking changes. [Migration and Upgrade](https://camel.apache.org/manual/migration-and-upgrade.html) in the user manual lists them, and the *What's New* posts on the [blog](https://camel.apache.org/blog/) show what is new.

To prepare for the next LTS version, test the latest release with a less critical project, or run your tests with it. Please [report any issues](https://camel.apache.org/community/contributing/index.md), so we can fix them in time for the LTS version.

This page has only the supported releases. Older releases are in the [Releases archive](https://camel.apache.org/releases/).

**Note:** Apache Camel Spring Boot is released together with Apache Camel (core) and uses the same version number.

## Install the Camel CLI

The Camel CLI is the fastest way to try Camel, build a prototype or let an AI agent help you. Install it with one command, without a package manager:

```sh
curl -fsSL https://camel.apache.org/install.sh | sh
```

On Windows: `irm https://camel.apache.org/install.ps1 | iex`. See the [installation guide](https://camel.apache.org/download/camel-cli-launcher/index.md).

## Current versions as JSON

[https://camel.apache.org/download/versions.json](https://camel.apache.org/download/versions.json) lists the latest Apache Camel release and the supported LTS releases, with their end of life, Java and Spring Boot versions, and the next releases.

## Supported releases

### Apache Camel

- **Apache Camel 4.22.3** (LTS, released Nov 2026). Supports Java 17, 21 and 25, end of life Aug 2027. [Release notes](https://camel.apache.org/releases/release-4.22.3/index.md)
  - [Source (zip)](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.22.3/apache-camel-4.22.3-src.zip) ([signature](https://downloads.apache.org/camel/apache-camel/4.22.3/apache-camel-4.22.3-src.zip.asc), [checksum](https://downloads.apache.org/camel/apache-camel/4.22.3/apache-camel-4.22.3-src.zip.sha512))
  - [SBOM (XML)](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.22.3/apache-camel-4.22.3-sbom.xml) ([signature](https://downloads.apache.org/camel/apache-camel/4.22.3/apache-camel-4.22.3-sbom.xml.asc), [checksum](https://downloads.apache.org/camel/apache-camel/4.22.3/apache-camel-4.22.3-sbom.xml.sha512))
  - [SBOM (JSON)](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.22.3/apache-camel-4.22.3-sbom.json) ([signature](https://downloads.apache.org/camel/apache-camel/4.22.3/apache-camel-4.22.3-sbom.json.asc), [checksum](https://downloads.apache.org/camel/apache-camel/4.22.3/apache-camel-4.22.3-sbom.json.sha512))

- **Apache Camel 4.18.6** (LTS, released Nov 2026). Supports Java 17 and 21, end of life Feb 2027. [Release notes](https://camel.apache.org/releases/release-4.18.6/index.md)
  - [Source (zip)](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.18.6/apache-camel-4.18.6-src.zip) ([signature](https://downloads.apache.org/camel/apache-camel/4.18.6/apache-camel-4.18.6-src.zip.asc), [checksum](https://downloads.apache.org/camel/apache-camel/4.18.6/apache-camel-4.18.6-src.zip.sha512))
  - [SBOM (XML)](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.18.6/apache-camel-4.18.6-sbom.xml) ([signature](https://downloads.apache.org/camel/apache-camel/4.18.6/apache-camel-4.18.6-sbom.xml.asc), [checksum](https://downloads.apache.org/camel/apache-camel/4.18.6/apache-camel-4.18.6-sbom.xml.sha512))
  - [SBOM (JSON)](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.18.6/apache-camel-4.18.6-sbom.json) ([signature](https://downloads.apache.org/camel/apache-camel/4.18.6/apache-camel-4.18.6-sbom.json.asc), [checksum](https://downloads.apache.org/camel/apache-camel/4.18.6/apache-camel-4.18.6-sbom.json.sha512))

- **Apache Camel 4.24.0** (latest, released Dec 2026). Supports Java 21 and 25. [Release notes](https://camel.apache.org/releases/release-4.24.0/index.md)
  - [Source (zip)](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.24.0/apache-camel-4.24.0-src.zip) ([signature](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-src.zip.asc), [checksum](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-src.zip.sha512))
  - [SBOM (XML)](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.xml) ([signature](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.xml.asc), [checksum](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.xml.sha512))
  - [SBOM (JSON)](https://www.apache.org/dyn/closer.lua/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.json) ([signature](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.json.asc), [checksum](https://downloads.apache.org/camel/apache-camel/4.24.0/apache-camel-4.24.0-sbom.json.sha512))

### Apache Camel Quarkus

- **Apache Camel Quarkus 4.0.0** (latest, released Dec 2026). Supports Java 21 and 25. [Release notes](https://camel.apache.org/releases/q-4.0.0/index.md)
  - [Source (zip)](https://www.apache.org/dyn/closer.lua/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-src.zip) ([signature](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-src.zip.asc), [checksum](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-src.zip.sha512))
  - [SBOM (XML)](https://www.apache.org/dyn/closer.lua/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.xml) ([signature](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.xml.asc), [checksum](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.xml.sha512))
  - [SBOM (JSON)](https://www.apache.org/dyn/closer.lua/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.json) ([signature](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.json.asc), [checksum](https://downloads.apache.org/camel/camel-quarkus/4.0.0/apache-camel-quarkus-4.0.0-sbom.json.sha512))

### Apache Camel K

- **Apache Camel K 2.12.0** (latest, released Dec 2026). Supports Java 17 and 21. [Release notes](https://camel.apache.org/releases/k-2.12.0/index.md)
  - [Linux AMD64 CLI](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-amd64.tar.gz) ([signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-amd64.tar.gz.asc), [checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-amd64.tar.gz.sha512))
  - [Linux ARM64 CLI](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-arm64.tar.gz) ([signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-arm64.tar.gz.asc), [checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-linux-arm64.tar.gz.sha512))
  - [Darwin AMD64 CLI](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-amd64.tar.gz) ([signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-amd64.tar.gz.asc), [checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-amd64.tar.gz.sha512))
  - [Darwin ARM64 CLI](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-arm64.tar.gz) ([signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-arm64.tar.gz.asc), [checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-darwin-arm64.tar.gz.sha512))
  - [Windows AMD64 CLI](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-client-2.12.0-windows-amd64.tar.gz) ([signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-windows-amd64.tar.gz.asc), [checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-client-2.12.0-windows-amd64.tar.gz.sha512))
  - [Source (tar.gz)](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/camel-k-sources-2.12.0.tar.gz) ([signature](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-sources-2.12.0.tar.gz.asc), [checksum](https://downloads.apache.org/camel/camel-k/2.12.0/camel-k-sources-2.12.0.tar.gz.sha512))
  - [SBOM](https://www.apache.org/dyn/closer.lua/camel/camel-k/2.12.0/sbom.json) ([signature](https://downloads.apache.org/camel/camel-k/2.12.0/sbom.json.asc), [checksum](https://downloads.apache.org/camel/camel-k/2.12.0/sbom.json.sha512))

### Apache Camel Kamelets

- **Apache Camel Kamelets 4.24.0** (latest, released Dec 2026). Supports Java 21 and 25. [Release notes](https://camel.apache.org/releases/kamelets-4.24.0/index.md)
  - [Source (tar.gz)](https://www.apache.org/dyn/closer.lua/camel/camel-kamelets/4.24.0/camel-kamelets-sources-4.24.0.tar.gz) ([signature](https://downloads.apache.org/camel/camel-kamelets/4.24.0/camel-kamelets-sources-4.24.0.tar.gz.asc), [checksum](https://downloads.apache.org/camel/camel-kamelets/4.24.0/camel-kamelets-sources-4.24.0.tar.gz.sha512))
  - [SBOM (XML)](https://www.apache.org/dyn/closer.lua/camel/camel-kamelets/4.24.0/camel-kamelets-4.24.0-sbom.xml) ([signature](https://downloads.apache.org/camel/camel-kamelets/4.24.0/camel-kamelets-4.24.0-sbom.xml.asc), [checksum](https://downloads.apache.org/camel/camel-kamelets/4.24.0/camel-kamelets-4.24.0-sbom.xml.sha512))
  - [SBOM (JSON)](https://www.apache.org/dyn/closer.lua/camel/camel-kamelets/4.24.0/camel-kamelets-4.24.0-sbom.json) ([signature](https://downloads.apache.org/camel/camel-kamelets/4.24.0/camel-kamelets-4.24.0-sbom.json.asc), [checksum](https://downloads.apache.org/camel/camel-kamelets/4.24.0/camel-kamelets-4.24.0-sbom.json.sha512))

### Apache Camel Kafka Connector

- **Apache Camel Kafka Connector 4.22.0** (latest, released Sep 2026). Supports Java 17 and 21. [Release notes](https://camel.apache.org/releases/ckc-4.22.0/index.md)
  - [Source (zip)](https://www.apache.org/dyn/closer.lua/camel/camel-kafka-connector/4.22.0/camel-kafka-connector-4.22.0-src.zip) ([signature](https://downloads.apache.org/camel/camel-kafka-connector/4.22.0/camel-kafka-connector-4.22.0-src.zip.asc), [checksum](https://downloads.apache.org/camel/camel-kafka-connector/4.22.0/camel-kafka-connector-4.22.0-src.zip.sha512))
  - [SBOM (XML)](https://www.apache.org/dyn/closer.lua/camel/camel-kafka-connector/4.22.0/camel-kafka-connector-4.22.0-sbom.xml) ([signature](https://downloads.apache.org/camel/camel-kafka-connector/4.22.0/camel-kafka-connector-4.22.0-sbom.xml.asc), [checksum](https://downloads.apache.org/camel/camel-kafka-connector/4.22.0/camel-kafka-connector-4.22.0-sbom.xml.sha512))
  - [SBOM (JSON)](https://www.apache.org/dyn/closer.lua/camel/camel-kafka-connector/4.22.0/camel-kafka-connector-4.22.0-sbom.json) ([signature](https://downloads.apache.org/camel/camel-kafka-connector/4.22.0/camel-kafka-connector-4.22.0-sbom.json.asc), [checksum](https://downloads.apache.org/camel/camel-kafka-connector/4.22.0/camel-kafka-connector-4.22.0-sbom.json.sha512))
  - [Connectors download list](https://camel.apache.org/camel-kafka-connector/next/reference/index.html)

### Apache Camel Karaf

- **Apache Camel Karaf 4.18.4** (latest, released Sep 2026). Supports Java 17 and 21. [Release notes](https://camel.apache.org/releases/karaf-4.18.4/index.md)
  - [Source (zip)](https://www.apache.org/dyn/closer.lua/camel/camel-karaf/4.18.4/camel-karaf-4.18.4-source-release.zip) ([signature](https://downloads.apache.org/camel/camel-karaf/4.18.4/camel-karaf-4.18.4-source-release.zip.asc), [checksum](https://downloads.apache.org/camel/camel-karaf/4.18.4/camel-karaf-4.18.4-source-release.zip.sha512))

### Apache Camel Upgrade Recipes

- **Apache Camel Upgrade Recipes 4.24.0** (latest, released Dec 2026). Supports Java 17, 21 and 25. [Release notes](https://camel.apache.org/releases/upgrade-recipes-4.24.0/index.md)
  - [Source (tar.gz)](https://www.apache.org/dyn/closer.lua/camel/camel-upgrade-recipes/4.24.0/camel-upgrade-recipes-sources-4.24.0.tar.gz) ([signature](https://downloads.apache.org/camel/camel-upgrade-recipes/4.24.0/camel-upgrade-recipes-sources-4.24.0.tar.gz.asc), [checksum](https://downloads.apache.org/camel/camel-upgrade-recipes/4.24.0/camel-upgrade-recipes-sources-4.24.0.tar.gz.sha512))

## SBOMs

Every release since 4.0.3 includes PGP-signed CycloneDX SBOMs (JSON and XML) listed alongside the source download above. Feed them into tools like [OWASP Dependency-Track](https://dependencytrack.org/) for automated vulnerability scanning, or see [Generating SBOMs](https://camel.apache.org/manual/sbom.html) for your own application.

## Verify your download

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).
