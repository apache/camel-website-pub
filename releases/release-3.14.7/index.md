# Apache camel 3.14.7 Release

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

## New and Noteworthy

This release is the new Camel 3.14.7 LTS patch release.

## Supported Java version

This version supports Java 8 and 11.

## Getting the Binaries using Maven

To use this release in your [Apache Maven](https://maven.apache.org) `pom.xml`, import the Camel Bill of Materials (BOM) and then include the `camel-core` and any other components needed without specifying the version.

Replace the `COMPONENT` with the artifact outlined in the [component documentation](../../components/next/)

```
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.apache.camel</groupId>
      <artifactId>camel-bom</artifactId>
      <version>3.14.7</version>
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
      <version>3.14.7</version>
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
| [apache-camel-3.14.7-src.zip](https://archive.apache.org/dist/camel/apache-camel/3.14.7/apache-camel-3.14.7-src.zip) (Sources) | [PGP Signature](https://archive.apache.org/dist/camel/apache-camel/3.14.7/apache-camel-3.14.7-src.zip.asc), [SHA512 Checksum](https://archive.apache.org/dist/camel/apache-camel/3.14.7/apache-camel-3.14.7-src.zip.sha512) |

## Git tag checkout

Release is tagged with `camel-3.14.7` in the Git, to fetch it use:

```
git clone https://github.com/apache/camel.git
cd camel
git checkout camel-3.14.7
```

## Resolved issues

Here is a list of all the issues that have been resolved for this release

### Bug (3)

[CAMEL-18776](https://issues.apache.org/jira/browse/CAMEL-18776)

camel-hdfs - Fix HdfsNormalFileHandler to handle temporary file path correctly

[CAMEL-18730](https://issues.apache.org/jira/browse/CAMEL-18730)

camel-report-maven-plugin - Class missing when generating the route coverage report

[CAMEL-18713](https://issues.apache.org/jira/browse/CAMEL-18713)

Loop processor interrupted when Camel engine shutdown

### Improvement (2)

[CAMEL-18797](https://issues.apache.org/jira/browse/CAMEL-18797)

camel-sql - Conditionally execute ps.getParameterMetaData() in SqlProducer populateStatement

[CAMEL-18696](https://issues.apache.org/jira/browse/CAMEL-18696)

camel-ldap - Make filter a bit easier to use

## Keys

You can verify your download by following these [procedures](http://www.apache.org/info/verification.html) and using these [KEYS](https://www.apache.org/dist/camel/KEYS).