# YAML IO

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since3.2.0 Native since3.2.0

Camel YAML IO

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-yaml-io)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-yaml-io</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Usage

This is an auxiliary extension that provides support for Camel route dumping in YAML.

For example, to dump routes in YAML on startup, add the following configuration to `application.properties`:

```properties
camel.main.dump-routes = yaml
```