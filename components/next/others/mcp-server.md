# MCP Server

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 4.22**

Let Claude, an IDE or any other AI application use your Camel routes. They find the routes through [MCP](https://modelcontextprotocol.io), the _Model Context Protocol_, and call them as tools. You only set a few properties.

> **Note**
> This is for the routes of your own application. To help an AI assistant to _write_ Camel routes, use the [Camel CLI MCP Server](../../../manual/camel-jbang-mcp.md) with `camel mcp`.

## Example

A tool is a route that starts with [AI Tool](../ai-tool-component.md). Put it into a file, for example `shop.camel.yaml`:

**Java**

```java
from("ai-tool:orderStatus?tags=shop"
    + "&description=Gives the status of an order by its number"
    + "&parameter.orderId=integer&parameter.orderId.required=true")
    .setBody(simple("Order ${header.orderId} leaves the house tomorrow"));
```

**XML**

```xml
<route>
  <from uri="ai-tool:orderStatus?tags=shop&amp;
             description=Gives the status of an order by its number&amp;
             parameter.orderId=integer&amp;parameter.orderId.required=true"/>
  <setBody>
    <simple>Order ${header.orderId} leaves the house tomorrow</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-tool:orderStatus
      parameters:
        tags: shop
        description: Gives the status of an order by its number
        parameter.orderId: integer
        parameter.orderId.required: true
      steps:
        - setBody:
            expression:
              simple:
                expression: "Order ${header.orderId} leaves the house tomorrow"
```

Say in `application.properties` which tools clients may use, by their tags:

```properties
camel.server.mcp-enabled = true
camel.server.mcp-tags = shop
```

Start it with the Camel CLI:

```bash
camel run shop.camel.yaml application.properties
```

The server is at `http://localhost:8080/mcp`. Add it to your AI application, here to Claude Code:

```bash
claude mcp add --transport http shop http://localhost:8080/mcp
```

Then ask `What is the status of order 42 in the shop?`, and Claude calls your route.

> **Tip**
> To see the tools without a model, use the [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector): `npx @modelcontextprotocol/inspector`.

> **Caution**
> By default, everybody who reaches the port can call the tools, and the server listens on all network interfaces. For yourself alone, set `camel.server.host = 127.0.0.1`. For others, [add a login](mcp-server-security.md#_oauth_bearer_token_authentication_camel_main_camel_jbang).

## Add It to Your Application

The Camel CLI loads what it needs. In a project, add this dependency:

  
| Runtime | Dependency | Settings |
| --- | --- | --- |
| Camel Main | `org.apache.camel:camel-mcp-server` and `org.apache.camel:camel-platform-http-main` | As above, and also `camel.server.enabled = true` |
| Spring Boot | `org.apache.camel.springboot:camel-mcp-server-starter` | Uses the MCP server of Spring AI. Its address, name and login are set with `spring.ai.mcp.server.*` and Spring Security |
| Quarkus | `org.apache.camel.quarkus:camel-quarkus-mcp-server` | Uses the MCP server of Quarkus, with `quarkus.mcp.server.*` |

The tags and the time limits work the same in all of them.

## Start It from an AI Application

For a tool on your own machine, no server and no port are needed. The AI application starts Camel itself, and talks to it over its input and output. This is the configuration for most of them:

```json
{
  "mcpServers": {
    "shop": {
      "command": "camel",
      "args": [
        "run", "/home/anna/shop.camel.yaml",
        "--mcp-stdio", "--mcp-tags=shop"
      ]
    }
  }
}
```

-   For Camel Main, set `camel.server.mcp-transport = stdio`
    
-   The output belongs to MCP, so the log goes to the error output. The Camel CLI does this for you. With Camel Main, set up your logging so, for example with the file `log4j2-mcp-stdio.properties` in `camel-mcp-server`
    
-   When the AI application ends, Camel stops too
    

> **Note**
> `--mcp` is something else. It lets an AI assistant look into a running Camel, to find problems.

## Resources and Prompts

Besides tools, MCP has two more things that a route can give:

  
|  | What it is | Who decides to use it |
| --- | --- | --- |
| Tool | Does something, or looks something up | The model |
| Resource | A text or a file to read, such as the price list | The application or the user |
| Prompt | A ready question with gaps to fill in | The user, often from a menu |

**Java**

```java
from("ai-resource:prices?tags=shop&resourceUri=shop:///prices"
    + "&mimeType=text/plain&description=The price list")
    .setBody(constant("Lamp Luna: 79 euro"));

from("ai-prompt:complaint?tags=shop&description=Answers a complaint"
    + "&argument.orderId.description=The number of the order"
    + "&argument.orderId.required=true")
    .setBody(simple("Look up order ${header.orderId}, and write a friendly letter to the customer."));
```

**XML**

```xml
<routes>
  <route>
    <from uri="ai-resource:prices?tags=shop&amp;resourceUri=shop:///prices&amp;
               mimeType=text/plain&amp;description=The price list"/>
    <setBody>
      <constant>Lamp Luna: 79 euro</constant>
    </setBody>
  </route>
  <route>
    <from uri="ai-prompt:complaint?tags=shop&amp;
               description=Answers a complaint&amp;
               argument.orderId.description=The number of the order&amp;
               argument.orderId.required=true"/>
    <setBody>
      <simple>Look up order ${header.orderId}, and write a friendly letter to the customer.</simple>
    </setBody>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: ai-resource:prices
      parameters:
        tags: shop
        resourceUri: shop:///prices
        mimeType: text/plain
        description: The price list
      steps:
        - setBody:
            expression:
              constant:
                expression: "Lamp Luna: 79 euro"

- route:
    from:
      uri: ai-prompt:complaint
      parameters:
        tags: shop
        description: Answers a complaint
        argument.orderId.description: The number of the order
        argument.orderId.required: true
      steps:
        - setBody:
            expression:
              simple:
                expression: "Look up order ${header.orderId}, and write a friendly letter to the customer."
```

-   The tags work as for the tools
    
-   A resource with a gap in its address, such as `shop:///orders/{id}`, is set with `uriTemplate`. The value is in the header `CamelAiResourceTemplateVariable.id`
    
-   **Values of clients can be anything.** Check them before you use them
    
-   More is on the pages of [AI Resource](../ai-resource-component.md) and [AI Prompt](../ai-prompt-component.md)
    

## Choose What Clients See

-   `camel.server.mcp-tags = shop,mail` shows the tools with one of these tags. `shop*` means all tags that begin so, and `*` all tags
    
-   A tool without a tag is never shown
    
-   When two tools have the same name, the second one is not shown, and the log has an error
    
-   When a route starts or stops, connected clients are told about it
    
-   With [hints](../ai-tool-component.md#_mcp_tool_annotation_hints), the client knows which tools only read and which delete something
    

## Security

A client is not your friend. It can send any value, and call tools in any order.

 
| Topic | What Camel does, and what you do |
| --- | --- |
| Login | Nothing by default. Set up [OAuth](mcp-server-security.md#_oauth_bearer_token_authentication_camel_main_camel_jbang), or the login of Spring Boot or Quarkus |
| Who may call which tool | `allowedRoles` and policies on the tool, see [AI Tool - Security](ai-tool-security.md) |
| Web pages | Only pages from the same machine can call the server, see [Origins and Hosts](mcp-server-security.md#_origins_and_binding) |
| Errors | The client only gets a general text. The reason is in your log. A message about a wrong value is sent as it is |
| Time | After 20 seconds, the client gets an error. But your route goes on, so set time limits there too |
| Content | The result of a tool goes to the model. When it has text from outside, such as a mail, that text can try to give the model orders |

See also the [security model of Camel](../../../manual/security-model.md).

## Options

   
| Option | Description | Default | Owner |
| --- | --- | --- | --- |
| `camel.server.mcp-enabled` | Whether to expose ai-tool routes as MCP tools, ai-resource routes as MCP resources and ai-prompt routes as MCP prompts. | `false` | bridge |
| `camel.server.mcp-transport` | MCP transport: `http` (streamable HTTP on the embedded server, default) or `stdio` (JSON-RPC on process stdin/stdout for local agent subprocesses). Stdio exposes tools, resources (including templates) and prompts. | `http` | engine |
| `camel.server.mcp-tags` | Comma-separated list of tag patterns selecting the ai-tool, ai-resource and ai-prompt routes to expose. Patterns support exact match, wildcard prefix (`foo*`), and `*` to match all tags. Only routes registered under a matching tag are published; the untagged default pools are never exposed. When not set, nothing is published. |  | bridge |
| `camel.server.mcp-tool-timeout` | Per-call tool execution timeout in milliseconds. A call exceeding the timeout returns an error result to the MCP client; the underlying route keeps running until it completes on its own. | `20000` | bridge |
| `camel.server.mcp-resource-timeout` | Per-read resource execution timeout in milliseconds. A read exceeding the timeout returns an error to the MCP client; the underlying route keeps running until it completes on its own. | `20000` | bridge |
| `camel.server.mcp-prompt-timeout` | Per-request prompt execution timeout in milliseconds. A request exceeding the timeout returns an error to the MCP client; the underlying route may keep running until it completes. | `20000` | bridge |
| `camel.server.mcp-path` | HTTP path where the MCP endpoint is served. | `/mcp` | engine |
| `camel.server.mcp-server-name` | MCP server name advertised to clients. | CamelContext name | engine |
| `camel.server.mcp-server-title` | MCP server display title advertised to clients in `serverInfo.title`. |  | engine |
| `camel.server.mcp-server-description` | MCP server description advertised to clients in `serverInfo.description`. |  | engine |
| `camel.server.mcp-server-website-url` | MCP server website URL advertised to clients in `serverInfo.websiteUrl`. |  | engine |
| `camel.server.mcp-instructions` | Top-level MCP instructions returned to clients on initialize (not part of `serverInfo`). |  | engine |
| `camel.server.mcp-server-icons` | JSON array of MCP server icons advertised to clients in `serverInfo.icons`. Each entry must include a `src` URL and may include `mimeType`, `sizes` and `theme`. |  | engine |
| `camel.server.mcp-session-keep-alive-interval` | Keep-alive ping interval in milliseconds for MCP sessions on the Vert.x streamable transport. Dead sessions are evicted after consecutive ping failures. `0` disables keep-alive pings. | `30000` | engine |
| `camel.server.mcp-session-idle-ttl` | Idle TTL in milliseconds for MCP sessions on the Vert.x streamable transport. Sessions with no activity for longer than this interval are evicted. `0` disables idle eviction. | `300000` | engine |
| `camel.server.mcp-protocol-era` | The MCP protocol versions served: `dual` (both the versions that open with an `initialize` handshake, 2025-11-25 and earlier, and protocol version 2026-07-28, on the same endpoint), `legacy` (only the former, as before Camel 4.24) or `modern` (only 2026-07-28). Serving 2026-07-28 is a preview. See [Protocol Versions](mcp-server-protocol.md#_protocol_versions). | `dual` | engine |
| `camel.server.mcp-stateless` | Serve the clients that open with `initialize` without a session: no `Mcp-Session-Id` is returned, so a restart or a request reaching another instance does not end their session. Clients of 2026-07-28 never get a session. See [Serving without Sessions](mcp-server-protocol.md#_serving_without_sessions). | `false` | engine |
| `camel.server.mcp-allowed-origins` | Comma-separated list of origins allowed to call the MCP endpoint, such as `https://app.example.com` or `http://localhost:*` (`:*` matches any port). A request without an `Origin` header is always served; a request with an `Origin` header that is not in the list gets HTTP 403. Scheme and host are compared ignoring case, and a default port may be left out. `*` is not supported. When not set, only loopback origins are allowed. See [Origins and Hosts](mcp-server-security.md#_origins_and_binding). | loopback origins | engine |
| `camel.server.mcp-allowed-hosts` | Comma-separated list of the `Host` header values accepted by the MCP endpoint, such as `mcp.example.com` or `localhost:*` (`:*` matches any port), against DNS rebinding. A request whose `Host` header is missing or not in the list gets HTTP 421. When not set, the `Host` header is not checked. See [Origins and Hosts](mcp-server-security.md#_origins_and_binding). |  | engine |
| `camel.server.mcp-oauth-profile` | Name of the `camel-oauth` profile used to validate bearer tokens. Requires `camel-oauth` on the classpath. Supported by the Camel Main and the Camel CLI Vert.x HTTP engine. |  | engine |
| `camel.server.mcp-required-scopes` | Comma-separated OAuth scopes required to access the MCP HTTP endpoint. Requires `camel.server.mcp-oauth-profile`. |  | engine |
| `camel.server.mcp-advertised-scopes` | Comma-separated OAuth scopes advertised to clients in `scopes_supported` of the RFC 9728 metadata and in the `scope` of the `WWW-Authenticate` challenges, when the authorization server expects other scope values in the authorization request than it puts in the access token. Tokens are still checked against `camel.server.mcp-required-scopes`. Requires `camel.server.mcp-oauth-profile`. See [Advertised Scopes](mcp-server-security.md#_advertised_scopes). | the required scopes | engine |
| `camel.server.mcp-resource-uri` | Explicit public HTTPS resource identifier for the MCP endpoint, used by RFC 9728 metadata. Requires `camel.server.mcp-oauth-profile`; its path must match `camel.server.mcp-path`. It is never inferred from request headers. |  | engine |

-   An option of the `bridge` works on all runtimes
    
-   An option of the `engine` only works with Camel Main and the Camel CLI. Spring Boot and Quarkus have their own, and a warning in the log tells when an option has no effect
    

## More about the Server

[Protocol, Sessions and Several Instances](mcp-server-protocol.md) is for you when you run more than one instance, when a client has problems to connect, or when you want to know how it works inside.