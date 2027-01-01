# Exposing Routes to AI Agents

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An AI agent is only as useful as the systems it can reach. A Camel integration can offer its routes to agents, so an agent calls a route as its tool and the route does the integration work: the connection to the backend, retries, error handling, security checks and tracing, as for any other route.

This page shows the ways a Camel integration exposes its routes to AI agents, and links to the component pages for the details. To give your AI coding assistant Camel knowledge while you write routes, which is another thing, see [Camel CLI MCP Server](camel-jbang-mcp.md) instead.

> **Note**
> The components on this page are Preview: their options may still change in a minor release.

![An AI agent, as an MCP client, calls the MCP server of a Camel integration over HTTP or stdio; the server serves the tagged ai-tool, ai-resource and ai-prompt routes as tools, resources and prompts, and the routes reach the backend systems](_images/exposing-routes-to-ai-agents.svg)

## Which way to choose

  
| The agent is | Expose the route with | See |
| --- | --- | --- |
| An MCP client: an IDE, a coding agent, an AI app or another integration | `ai-tool:`, `ai-resource:` and `ai-prompt:` routes, served by the MCP server of the integration | [Routes as MCP tools, resources and prompts](#_routes_as_mcp_tools_resources_and_prompts) |
| Another agent that speaks the Agent2Agent (A2A) protocol | An `a2a:` route: the route is the agent | [A route as an A2A agent](#_a_route_as_an_a2a_agent) |
| An agent in the same integration, run by the `langchain4j-agent`, `openai` or `spring-ai-chat` component | `ai-tool:` routes, found by their tags; no MCP server is needed | [Tools for the agents of the integration](#_tools_for_the_agents_of_the_integration) |

The same `ai-tool:` route can serve an MCP client and an agent of the integration at the same time.

## Routes as MCP tools, resources and prompts

The [MCP Server](../components/next/others/mcp-server.md) (`camel-mcp-server`) serves routes over the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP). There is no route for the server itself: add the dependency, choose the tags to expose, and each route with a matching tag becomes an MCP tool, resource or prompt.

   
| Route starts with | MCP | What the route gets | What the route returns |
| --- | --- | --- | --- |
| [`ai-tool:name`](../components/next/ai-tool-component.md) | a tool (`tools/call`) | the arguments of the call, as message headers (declared with `parameter.*` or `argSchema`) | the body, as the result; JSON when the tool declares an output schema |
| [`ai-resource:name`](../components/next/ai-resource-component.md) | a resource (`resources/read`) | an empty body; with a `uriTemplate`, the template variables as headers | the body, as the content, with its `mimeType` |
| [`ai-prompt:name`](../components/next/ai-prompt-component.md) | a prompt (`prompts/get`) | the arguments, as String message headers (declared with `argument.*`) | a String body (one user message), or a List of messages |

Tags decide what is exposed. A route without tags is never exposed, and `camel.server.mcp-tags` names the tags to serve: `orders`, a prefix such as `crm*`, or `*` for every tagged route. Without `camel.server.mcp-tags` nothing is served.

### Example

A tool, a resource and a prompt for an order system, in one YAML file `orders.camel.yaml`:

```yaml
- route:
    id: order-status-tool
    from:
      uri: ai-tool:order_status
      parameters:
        tags: orders
        description: The status of an order, by its id
        parameter.orderId: string
        parameter.orderId.description: The id of the order, such as A-1001
        parameter.orderId.required: true
        readOnlyHint: true
      steps:
        - setBody:
            expression:
              simple:
                expression: "Order ${header.orderId} is shipped"
- route:
    id: shipping-policy-resource
    from:
      uri: ai-resource:shipping_policy
      parameters:
        tags: orders
        resourceUri: "orders://policy/shipping"
        description: The shipping policy
        mimeType: text/markdown
      steps:
        - setBody:
            expression:
              constant:
                expression: "# Shipping\nOrders ship within two working days."
- route:
    id: order-summary-prompt
    from:
      uri: ai-prompt:order_summary
      parameters:
        tags: orders
        description: Ask for a summary of an order
        argument.orderId.description: The id of the order
        argument.orderId.required: true
      steps:
        - setBody:
            expression:
              simple:
                expression: "Summarize order ${header.orderId}: its status and what the customer should expect next."
```

In a real integration the tool route calls the order system, for example with `sql`, `http` or `kafka`, and the resource route reads the document, for example with `pollEnrich` from `file` or with `aws2-s3`.

The arguments of a tool come from the model, so treat them as untrusted input, the same as an HTTP request body.

### Turning the MCP server on

On Camel Main and the Camel CLI the MCP server starts from configuration alone, in `application.properties`:

```properties
camel.server.mcp-enabled = true
camel.server.mcp-tags = orders
camel.server.mcp-server-name = order-tools
```

Run it with the Camel CLI:

```bash
camel run orders.camel.yaml application.properties
```

The MCP endpoint is `[http://localhost:8080/mcp](http://localhost:8080/mcp)` (streamable HTTP), on the HTTP server of the integration. Under `camel run`, `camel.server.mcp-enabled = true` turns the HTTP server on by itself and downloads `camel-mcp-server`; on Camel Main, set `camel.server.enabled = true` as well and add `camel-mcp-server` and `camel-platform-http-main`.

A client that calls the tool gets the body of the route:

```json
{"content":[{"type":"text","text":"Order A-1001 is shipped"}],"isError":false}
```

#### Stdio, for a local agent

A local IDE or coding agent can start the integration as a subprocess and talk MCP over its stdin and stdout. Use `--mcp-stdio` (or `camel.server.mcp-transport = stdio`); no HTTP port is opened, and the log goes to stderr:

```bash
camel run orders.camel.yaml --mcp-stdio --mcp-tags=orders
```

In the MCP configuration of the agent (`.mcp.json` for Claude Code, for example):

```json
{
  "mcpServers": {
    "order-tools": {
      "command": "camel",
      "args": ["run", "orders.camel.yaml", "--mcp-stdio", "--mcp-tags=orders"]
    }
  }
}
```

When the agent closes stdin, the integration stops.

### Structured output

A tool can declare the shape of its result, so the client gets typed JSON (`structuredContent`) next to the text. Declare the fields with `outputParameter.*`, or a whole JSON Schema with `outputSchema` (such as `classpath:schemas/order-status.json`), and return JSON from the route:

```yaml
- route:
    from:
      uri: ai-tool:order_status
      parameters:
        tags: orders
        description: The status of an order, by its id
        parameter.orderId: string
        parameter.orderId.required: true
        outputParameter.orderId: string
        outputParameter.status: string
      steps:
        - setBody:
            expression:
              simple:
                expression: '{"orderId": "${header.orderId}", "status": "shipped"}'
```

The tool then lists an `outputSchema`, and a call answers with `"structuredContent":{"orderId":"A-1001","status":"shipped"}`. See [Structured Tool Output](../components/next/ai-tool-component.md#_structured_tool_output_outputschema).

### Options

The main options; all of them are listed in [Camel Main](../components/4.22.x/others/main.md) and on the [MCP Server](../components/next/others/mcp-server.md#_options) page.

  
| Option | Default | Description |
| --- | --- | --- |
| `camel.server.mcp-enabled` | `false` | Serve the tagged `ai-tool`, `ai-resource` and `ai-prompt` routes over MCP. |
| `camel.server.mcp-tags` |  | The tags to serve, comma separated: exact names, a prefix such as `crm*`, or `*`. Nothing is served when not set. `--mcp-tags` of `camel run` sets it. |
| `camel.server.mcp-transport` | `http` | `http` (streamable HTTP on the HTTP server) or `stdio`. `--mcp-stdio` of `camel run` sets `stdio`. |
| `camel.server.mcp-path` | `/mcp` | The HTTP path of the MCP endpoint. |
| `camel.server.mcp-server-name` | the CamelContext name | The name the clients see; `mcp-server-title`, `mcp-server-description` and `mcp-instructions` add more. |
| `camel.server.mcp-tool-timeout` | `20000` | How long a tool call may take, in milliseconds; `mcp-resource-timeout` and `mcp-prompt-timeout` do the same for reads and prompts. The route itself keeps running. |
| `camel.server.mcp-allowed-origins` | loopback origins | The web origins that may call the endpoint. A request without an `Origin` header, as from an agent, is always served. |
| `camel.server.mcp-allowed-hosts` |  | The `Host` header values to accept, against DNS rebinding. Not checked when not set. |
| `camel.server.mcp-oauth-profile` |  | The `camel-oauth` profile that validates the bearer tokens of the callers; `mcp-required-scopes` adds the scopes a token must have. |
| `camel.server.mcp-stateless` | `false` | Keep no session for the clients that start with `initialize`, so several instances need no session affinity. |
| `camel.server.mcp-protocol-era` | `dual` | The MCP protocol versions served: `dual`, `legacy` or `modern`. |

### Spring Boot and Quarkus

The routes and their options are the same on every runtime; only the server that serves them differs:

-   Spring Boot: `camel-mcp-server-starter` serves the routes with the MCP server of Spring AI, configured with the `spring.ai.mcp.server.*` properties.
    
-   Quarkus: the Camel Quarkus `mcp-server` extension serves them with the Quarkiverse `quarkus-mcp-server`, configured with the `quarkus.mcp.server.*` properties.
    

The tag selection, the timeouts and the error handling of the routes behave the same everywhere; the HTTP endpoint, its security and the `camel.server.mcp-*` options of the endpoint belong to Camel Main and the Camel CLI. See [Runtime notes](../components/next/others/mcp-server.md#_runtime_notes).

## Who may call a tool

An MCP client is an untrusted sender under the [security model](security-model.md), and a model decides which tool to call. The checks sit below the model, on the call:

-   **Tags**: only the routes with a tag of `camel.server.mcp-tags` are served.
    
-   **Origin and host**: by default only loopback web origins may call the endpoint, and the HTTP server listens on all interfaces (`camel.server.host = 0.0.0.0`). For a server meant for the same machine only, set `camel.server.host = 127.0.0.1`.
    
-   **Authentication**: with `camel.server.mcp-oauth-profile` the endpoint accepts only valid bearer tokens. The caller’s name and roles reach the route as the exchange properties `CamelAiToolSecurityPrincipalName` and `CamelAiToolSecurityPrincipalRoles`.
    
-   **Roles**: `allowedRoles` on an `ai-tool` route names the roles its caller needs; `allRolesRequired=true` asks for all of them.
    
-   **Policies**: `authorizationPolicy` on an `ai-tool` route runs an authorization policy before the route, such as Open Policy Agent, OpenFGA or Cedar; [Governed AI Agents](governed-ai-agents.md) shows them with SPIFFE workload identity.
    

```yaml
- route:
    from:
      uri: ai-tool:refund_order
      parameters:
        tags: orders
        description: Refund an order
        parameter.orderId: string
        allowedRoles: finance
        destructiveHint: true
      steps:
        - to:
            uri: direct:refund
```

A refused call does not run the route. The client gets a short refusal as a tool error, marked in `_meta` so a client can tell it from a failure:

```json
{"content":[{"type":"text","text":"Access denied: not authorized to call tool 'refund_order'"}],"isError":true,"_meta":{"org.apache.camel/authorization":"denied"}}
```

> **Warning**
> Over stdio, and on an HTTP endpoint without authentication, no caller has roles: a tool with `allowedRoles` refuses every call. Hints such as `readOnlyHint` and `destructiveHint` only inform the client; they authorize nothing.

The roles are read from the exchange properties only, never from headers: on a tool route the headers carry the arguments the model wrote. An `ai-resource` or `ai-prompt` route has no `allowedRoles`: it checks the same properties itself. What a route returns goes to the model as it is, so data read from a source that outsiders can write may carry a prompt injection. See [Security](../components/next/others/mcp-server.md#_security) on the MCP Server page for OAuth, the origins and the sessions.

## A route as an A2A agent

The [A2A](../components/4.22.x/a2a-component.md) component speaks the [Agent2Agent protocol](https://a2a-protocol.org/). As a consumer the route is an agent: the component serves the agent card at `/.well-known/agent-card.json` and the A2A operations (`message:send`, `message:stream`, `tasks` and the others), and the body the route sets is the answer. As a producer a route calls a remote agent.

```yaml
- route:
    from:
      uri: a2a:order-agent
      parameters:
        name: Order Agent
        description: Answers questions about orders
        version: 1.0.0
        validateAuth: false
      steps:
        - setBody:
            expression:
              simple:
                expression: "You asked: ${body}"
```

`validateAuth: false` is for a local test only. An agent on a network declares its security schemes in an agent card file and checks the callers with `apiKey`, `bearerToken` or `oauthProfile`; see the [A2A Consumer Guide](../components/4.22.x/others/a2a-consumer.md). Several agents are coordinated with the patterns you already know, such as `split`, `aggregate` and retries.

## Tools for the agents of the integration

An agent that runs inside the integration, with the [LangChain4j Agent](../components/4.22.x/langchain4j-agent-component.md), [OpenAI](../components/4.22.x/openai-component.md) or [Spring AI Chat](../components/4.22.x/spring-ai-chat-component.md) component, finds the `ai-tool` routes by their tags: no MCP server is involved. Each tool call runs on a copy of the calling exchange, so a caller identity kept as an exchange property before the agent ran reaches the tool route, and `allowedRoles` and `authorizationPolicy` work the same way. See [The calling exchange](../components/next/ai-tool-component.md#_the_calling_exchange).

## Around the tools

-   **What happened**: [AI Observability](../components/next/others/ai-observability.md) records OpenTelemetry GenAI spans and Micrometer metrics for the model calls of the AI components, and `camel get genai` lists the model calls, agent runs and tool calls of a running integration. Any `camel.aiObservability.*` option, such as `camel.aiObservability.level = detailed`, makes `camel run` add `camel-ai-observability`.
    
-   **Decisions by meaning**: the [Semantic](../components/next/languages/semantic-language.md) language asks an expert a yes/no, a category or a score, for a `filter` or a `choice` in front of a tool; see [Governed AI Agents](governed-ai-agents.md#_does_this_action_make_sense_system_one_guard_decisions).
    
-   **Knowledge**: [LangChain4j Ingest](../components/next/langchain4j-ingest-component.md) splits documents, embeds them and writes them to an embedding store, for retrieval-augmented generation (RAG). A route that searches the store can then be a tool or a resource.
    

## Not to be confused with

 
| Command | What it serves |
| --- | --- |
| `camel.server.mcp-enabled` (this page) | The routes of your integration, to any MCP client, also in production. |
| `camel mcp` | The [Camel CLI MCP Server](camel-jbang-mcp.md): the Camel catalog, validation and the inspection of running integrations, for an AI coding assistant while you develop. |
| `camel run --mcp` | Development and diagnostics tools of the running integration on its management HTTP server, bound to `127.0.0.1`. Not for production. `--mcp-tags` does not apply to it. |
| `camel tui --mcp` | The MCP server of the [Camel TUI](camel-jbang-tui-ai-agents.md), so that an agent sees and drives the TUI. |