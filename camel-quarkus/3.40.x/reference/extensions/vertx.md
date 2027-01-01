# Vert.x

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since1.0.0 Native since1.0.0

Send and receive messages to/from Vert.x Event Bus.

## What’s inside

-   [Vert.x component](../../../../components/4.22.x/vertx-component.md), URI syntax: `vertx:address`
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-vertx)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-vertx</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Additional Camel Quarkus configuration

The extension leverages [Quarkus Vert.x](https://quarkus.io/guides/vertx). Various aspects of the Vert.x runtime can be configured via the options outlined in the [configuration guide](https://quarkus.io/guides/vertx-reference#customizing-the-vert-x-configuration).