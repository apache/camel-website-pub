# Camel Maven Archetypes

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Camel Maven archetypes create a new Maven project: a Camel application, or a component or data format of your own, ready to build and run. Use them when you want a Maven project to start from. To try routes without a project, the [Camel CLI](camel-jbang.md) is quicker, and `camel export` turns the routes into a Maven project later (see [Camel CLI projects](camel-jbang-projects.md)).

## The archetypes

  
| Archetype | What it creates | Required properties |
| --- | --- | --- |
| `camel-archetype-main` | A Camel application on standalone Camel Main: a Java route, a bean, `application.properties`, a test with `camel-test-main-junit6`, and the [Camel Maven Plugin](camel-maven-plugin.md) to run it. |  |
| `camel-archetype-java` | A Camel application with a Java DSL route that routes XML files by their content. |  |
| `camel-archetype-component` | A new Camel [component](../components/4.22.x/index.md), with an endpoint, a consumer, a producer, a test and the [Camel Component Maven Plugin](camel-component-maven-plugin.md). | `name`, `scheme` |
| `camel-archetype-api-component` | A new Camel component that wraps the APIs of a Java library, as a multi-module project. | `name`, `scheme` |
| `camel-archetype-dataformat` | A new Camel [data format](data-format.md). | `name`, `scheme` |

The Camel Spring Boot project has an archetype too, `camel-archetype-spring-boot`, for a Camel application on Spring Boot. It is released with Camel Spring Boot, with the same groupId.

The Maven coordinates of the archetypes:

```xml
<groupId>org.apache.camel.archetypes</groupId>
<artifactId>${archetype-name}</artifactId>
<version>${camel-version}</version>
```

## Creating a project

Run `archetype:generate` with the archetype and the coordinates of your new project:

```bash
mvn archetype:generate \
  -DarchetypeGroupId=org.apache.camel.archetypes \
  -DarchetypeArtifactId=camel-archetype-main \
  -DarchetypeVersion=4.25.0 \
  -DgroupId=com.example \
  -DartifactId=myapp \
  -Dversion=1.0-SNAPSHOT \
  -DinteractiveMode=false
```

This creates the project in the `myapp` directory:

```text
myapp/AGENTS.md
myapp/README.md
myapp/pom.xml
myapp/src/main/java/com/example/MyApplication.java
myapp/src/main/java/com/example/MyBean.java
myapp/src/main/java/com/example/MyConfiguration.java
myapp/src/main/java/com/example/MyRouteBuilder.java
myapp/src/main/resources/application.properties
myapp/src/main/resources/log4j2.properties
myapp/src/test/java/com/example/MyApplicationTest.java
```

Run it with the Camel Maven Plugin:

```bash
cd myapp
mvn compile camel:run
```

The archetypes for a component, an API component and a data format also need the name and the scheme, such as `-Dname=Acme -Dscheme=acme`. See [Writing Components](writing-components.md).

> **Tip**
> Every project has an `AGENTS.md` file, with the build commands and the conventions of the project for AI coding agents.

## Snapshot archetypes

To create a project from an archetype of an unreleased Camel version, such as `4.25.0-SNAPSHOT`, Maven must find the archetype in the Apache snapshot repository. The `maven-archetype-plugin` reads archetypes from the repositories in your Maven `settings.xml`, so add the repository there, in an active profile:

```xml
<profile>
  <id>apache-snapshots</id>
  <activation>
    <activeByDefault>true</activeByDefault>
  </activation>
  <repositories>
    <repository>
      <id>apache-snapshots</id>
      <url>https://repository.apache.org/snapshots/</url>
      <releases>
        <enabled>false</enabled>
      </releases>
      <snapshots>
        <enabled>true</enabled>
      </snapshots>
    </repository>
  </repositories>
  <pluginRepositories>
    <pluginRepository>
      <id>apache-snapshots</id>
      <url>https://repository.apache.org/snapshots/</url>
      <releases>
        <enabled>false</enabled>
      </releases>
      <snapshots>
        <enabled>true</enabled>
      </snapshots>
    </pluginRepository>
  </pluginRepositories>
</profile>
```

The plugin repository is for the SNAPSHOT versions of the Camel Maven plugins that the new project uses.