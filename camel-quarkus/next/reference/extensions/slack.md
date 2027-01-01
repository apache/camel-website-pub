# Slack

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since0.3.0 Native since0.3.0

Send messages to a Slack channel or user, and receive the new messages of a Slack conversation.

## What’s inside

-   [Slack component](../../../../components/next/slack-component.md), URI syntax: `slack:channel`
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-slack)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-slack</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## SSL in native mode

This extension auto-enables SSL support in native mode. Hence you do not need to add `quarkus.ssl.native=true` to your `application.properties` yourself. See also [Quarkus SSL guide](https://quarkus.io/guides/native-and-ssl).