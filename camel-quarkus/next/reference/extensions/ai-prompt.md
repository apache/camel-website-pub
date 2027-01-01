# AI Prompt

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since4.0.0 Native since4.0.0

Expose a Camel route as a prompt that MCP clients list and get through the Camel MCP server.

## What’s inside

-   [AI Prompt component](../../../../components/next/ai-prompt-component.md), URI syntax: `ai-prompt:promptName`
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-ai-prompt)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ai-prompt</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Usage

The `ai-prompt` component registers Camel routes as prompts in a shared `AiPromptRegistry`.

To expose tagged prompt routes over MCP, add the `camel-quarkus-mcp-server` extension. See [MCP Server](mcp-server.md).