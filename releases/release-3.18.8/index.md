# Apache camel 3.18.8 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

This release is the new Camel 3.18.8 LTS patch release.

## Security fixes in this release

This release fixes the following 1 published vulnerability. See the [security advisories](../../security/) for all advisories.

-   [CVE-2023-34442](../../security/CVE-2023-34442.md) Low Temporary File Local Information Disclosure in camel-jira

## Supported Java version

This version supports Java 11 and 17.

## Getting the Binaries using Maven

To use this release in your [Apache Maven](https://maven.apache.org) `pom.xml`, import the Camel Bill of Materials (BOM) and then include the `camel-core` and any other components needed without specifying the version.

Replace the `COMPONENT` with the artifact outlined in the [component documentation](../../components/next/)

```
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-bom</artifactId>
      <version>3.18.8</version>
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
      <version>3.18.8</version>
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
| [apache-camel-3.18.8-src.zip](https://archive.apache.org/dist/camel/apache-camel/3.18.8/apache-camel-3.18.8-src.zip) (Sources) | [PGP Signature](https://archive.apache.org/dist/camel/apache-camel/3.18.8/apache-camel-3.18.8-src.zip.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/apache-camel/3.18.8/apache-camel-3.18.8-src.zip.sha512) |

## Git tag checkout

Release is tagged with `camel-3.18.8` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel.git
cd camel
git checkout camel-3.18.8
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

### Bug (6)

[CAMEL-19426](https://issues.apache.org/jira/browse/CAMEL-19426)

Spring-WS syntaxt and path properties inconsistency

[CAMEL-19421](https://issues.apache.org/jira/browse/CAMEL-19421)

Camel-Jira: Use Files.createTempFile in FileConverter instead of creating File directly

[CAMEL-19415](https://issues.apache.org/jira/browse/CAMEL-19415)

camel-stax: using xtokenize might be NPE on xml default namespace

[CAMEL-19399](https://issues.apache.org/jira/browse/CAMEL-19399)

camel-cxf - Prevent storing invalid entry in Converter cache on error

[CAMEL-19387](https://issues.apache.org/jira/browse/CAMEL-19387)

camel-kafka - Cannot set custom azure credential provider

[CAMEL-18965](https://issues.apache.org/jira/browse/CAMEL-18965)

Camel-CXF: OnCompletion not working anymore

### Improvement (1)

[CAMEL-19378](https://issues.apache.org/jira/browse/CAMEL-19378)

File Changed ReadLock Strategy with minAge only looks for lastModified

### Task (1)

[CAMEL-19418](https://issues.apache.org/jira/browse/CAMEL-19418)

camel-cxf - "Description of relayHeaders option" section of CXF component page is out of date

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).