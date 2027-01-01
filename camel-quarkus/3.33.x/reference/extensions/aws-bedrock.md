# AWS Bedrock

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since3.10.0 Native since3.10.0

Invoke Model of AWS Bedrock service.

## What’s inside

-   [AWS Bedrock component](../../../../components/4.18.x/aws-bedrock-component.md), URI syntax: `aws-bedrock:label`
    
-   [AWS Bedrock Agent component](../../../../components/4.18.x/aws-bedrock-agent-component.md), URI syntax: `aws-bedrock-agent:label`
    
-   [AWS Bedrock Agent Runtime component](../../../../components/4.18.x/aws-bedrock-agent-runtime-component.md), URI syntax: `aws-bedrock-agent-runtime:label`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-aws-bedrock)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws-bedrock</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## SSL in native mode

This extension auto-enables SSL support in native mode. Hence you do not need to add `quarkus.ssl.native=true` to your `application.properties` yourself. See also [Quarkus SSL guide](https://quarkus.io/guides/native-and-ssl).