# LangChain4j Agent - MCP Servers as Tools

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to LangChain4j Agent](../langchain4j-agent-component.md)

An [MCP](https://modelcontextprotocol.io) server offers tools that any AI application can use, for example to search files or to read a calendar. An agent can use these tools together with your Camel routes.

## Example

This agent uses the tools of a server at `localhost:3001`. You choose the name, here `demo`:

**Java**

```java
from("direct:ask")
    .to("langchain4j-agent:helper?mcpServer.demo.transportType=http"
        + "&mcpServer.demo.url=http://localhost:3001/mcp")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:ask"/>
  <to uri="langchain4j-agent:helper?mcpServer.demo.transportType=http&amp;
           mcpServer.demo.url=http://localhost:3001/mcp"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - to:
            uri: langchain4j-agent:helper
            parameters:
              mcpServer.demo.transportType: http
              mcpServer.demo.url: http://localhost:3001/mcp
        - log:
            message: "${body}"
```

`camel infra run mcp-everything` starts a server to play with. It has an `echo` and an `add` tool, for example. Ask `Use the add tool for 17 and 25`.

The model itself comes from `application.properties`, see [Choose the Model](../langchain4j-agent-component.md#_configuring_the_model_by_provider). When Camel starts, it connects to the server. If the server is down, the route does not start.

## Start a Program as the Server

Many servers are a program that runs on the same machine. Camel starts it, and talks to it over its input and output. The command has commas instead of spaces:

**Java**

```java
from("direct:local")
    .to("langchain4j-agent:helper?mcpServer.demo.command=docker,run,-i,--rm,tzolov/mcp-everything-server:v3");
```

**XML**

```xml
<route>
  <from uri="direct:local"/>
  <to uri="langchain4j-agent:helper?mcpServer.demo.command=docker,run,-i,--rm,tzolov/mcp-everything-server:v3"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:local
      steps:
        - to:
            uri: langchain4j-agent:helper
            parameters:
              mcpServer.demo.command: docker,run,-i,--rm,tzolov/mcp-everything-server:v3
```

> **Note**
> Some older servers stop when the client asks for the newest version of the protocol, and the route does not start. The error message tells you to set the protocol version. Do this with [a bean](#_configuring_mcp_clients), as the endpoint has no option for it yet. See [CAMEL-29159](https://issues.apache.org/jira/browse/CAMEL-29159).

> **Caution**
> The program has the rights of your application. Only use servers that you trust.

## Settings of a Server

Each one begins with `mcpServer.` and the name of the server:

  
| Property | Default | What it does |
| --- | --- | --- |
| `transportType` | `stdio` | `stdio` starts a program. `http` and `streamableHttp` both connect to a URL with Streamable HTTP. Always set it for a URL |
| `command` |  | The program and its parameters, with commas between them |
| `environment.NAME` |  | An environment variable for the program |
| `url` |  | The address of the server |
| `timeout` | `60` | How many seconds to wait for an answer |
| `oauthProfile` |  | Logs in with OAuth. [See below](#_oauth) |
| `logRequests`, `logResponses` | `false` | Writes the messages to the log, which helps to find a problem |

## Use Only Some of the Tools

A server can have tools that the model should not call, such as one that deletes files. A filter decides for each tool:

_Java-only: filter for the tools of MCP servers_

```java
getContext().getRegistry().bind("readOnly", new AgentConfiguration()
    .withChatModel(model)
    .withMcpToolProviderFilter((client, tool) ->
        tool.name().startsWith("read_") || tool.name().startsWith("list_")));

from("direct:files")
    .to("langchain4j-agent:files?agentConfiguration=#readOnly"
        + "&mcpServer.files.command=npx,-y,"
        + "@modelcontextprotocol/server-filesystem,/data/docs");
```

The filter works for all servers of the agent, no matter where you define them. Prefer a list of the tools that you allow, as a new version of a server can bring new tools.

To leave out a whole server for one message, name it in a header:

**Java**

```java
from("direct:guest")
    .filter(simple("${exchangeProperty.role} == 'guest'"))
        .setHeader("CamelLangChain4jAgentExcludeMcpServers", constant("demo"))
    .end()
    .to("langchain4j-agent:helper?mcpServer.demo.transportType=http"
        + "&mcpServer.demo.url=http://localhost:3001/mcp");
```

**XML**

```xml
<route>
  <from uri="direct:guest"/>
  <filter>
    <simple>${exchangeProperty.role} == 'guest'</simple>
    <setHeader name="CamelLangChain4jAgentExcludeMcpServers">
      <constant>demo</constant>
    </setHeader>
  </filter>
  <to uri="langchain4j-agent:helper?mcpServer.demo.transportType=http&amp;
           mcpServer.demo.url=http://localhost:3001/mcp"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:guest
      steps:
        - filter:
            expression:
              simple:
                expression: "${exchangeProperty.role} == 'guest'"
            steps:
              - setHeader:
                  name: CamelLangChain4jAgentExcludeMcpServers
                  expression:
                    constant:
                      expression: demo
        - to:
            uri: langchain4j-agent:helper
            parameters:
              mcpServer.demo.transportType: http
              mcpServer.demo.url: http://localhost:3001/mcp
```

`CamelLangChain4jAgentExcludeTags` does the same for the Camel routes with a tag. Both take a list with commas.

## Use a Bean

When you need more settings, build the client in Java. Camel does not close this client, so close it when the application stops:

_Java-only: MCP client as a bean_

```java
McpClient time = DefaultMcpClient.builder()
    .key("time")
    .protocolVersion("2025-11-25")
    .transport(StdioMcpTransport.builder()
        .command(List.of("docker", "run", "-i", "--rm", "mcp/time"))
        .build())
    .build();
getContext().getRegistry().bind("timeClient", time);

from("direct:time")
    .to("langchain4j-agent:helper?mcpClients=#timeClient");
```

The image `mcp/time` is one of the older servers, so it needs `protocolVersion`. The `key` is the name for the header above. You can also add the client to the agent configuration, with `withMcpClients`.

## Log In with OAuth

With `oauthProfile`, Camel gets a token and sends it to the server. You need the dependency `camel-oauth`:

**Java**

```java
from("direct:tools")
    .to("langchain4j-agent:helper?mcpServer.tools.transportType=http"
        + "&mcpServer.tools.url=https://mcp.example.com/mcp"
        + "&mcpServer.tools.oauthProfile=keycloak");
```

**XML**

```xml
<route>
  <from uri="direct:tools"/>
  <to uri="langchain4j-agent:helper?mcpServer.tools.transportType=http&amp;
           mcpServer.tools.url=https://mcp.example.com/mcp&amp;
           mcpServer.tools.oauthProfile=keycloak"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:tools
      steps:
        - to:
            uri: langchain4j-agent:helper
            parameters:
              mcpServer.tools.transportType: http
              mcpServer.tools.url: https://mcp.example.com/mcp
              mcpServer.tools.oauthProfile: keycloak
```

```properties
camel.oauth.keycloak.client-id = camel-client
camel.oauth.keycloak.client-secret = {{env:CLIENT_SECRET}}
camel.oauth.keycloak.token-endpoint = https://keycloak.example.com/realms/camel/protocol/openid-connect/token
```

This is a login of your application, and the same for all users. On Quarkus, the extension [quarkus-langchain4j-oidc-mcp-auth-provider](https://docs.quarkiverse.io/quarkus-langchain4j/dev/mcp.html) can send the token of the user instead. Define the clients with `quarkus.langchain4j.mcp.*` there, and name them in `mcpClients`.

To offer your own routes as an MCP server, see [AI Tool](../ai-tool-component.md).