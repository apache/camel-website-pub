# LangChain4j Agent

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The LangChain4j Agent component provides comprehensive AI agent capabilities by integrating with the [LangChain4j library](https://github.com/langchain4j/langchain4j). This component supports advanced AI agent patterns including tool calling, MCP (Model Context Protocol) integration, conversation memory, retrieval-augmented generation (RAG), and input/output guardrails.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Preview, since Camel 4.14
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/langchain4j-agent.md), [Quarkus](../../camel-quarkus/next/reference/extensions/langchain4j-agent.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run ollama` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-agent</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-langchain4j-agent-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-langchain4j-agent</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-langchain4j-agent` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Features

The LangChain4j Agent component offers the following key features:

-   **Agent-Based Architecture**: Flexible agent creation using the `Agent` API interface
    
-   **Tool Integration**: Seamless integration with Camel routes via the `ai-tool` component
    
-   **MCP Tools**: Integration with Model Context Protocol (MCP) tools for external system access
    
-   **Conversation Memory**: Persistent chat memory for maintaining conversation context
    
-   **RAG Support**: Integration with retrieval systems for naive and advanced RAG
    
-   **Guardrails**: Input and output validation and transformation
    
-   **Configuration Flexibility**: Centralized agent configuration using `AgentConfiguration`
    
-   **Multimodal Content**: Support for images, PDFs, audio, video, and text files from file-based Camel components
    

## Component Options

The component has been simplified to use only two main options:

-   **agent**: Reference to an `Agent` implementation registered in the Camel registry
    
-   **tags**: Tags for discovering and calling Camel route tools (optional)
    

All other configuration (chat models, memory, RAG, guardrails, custom tools, MCP clients) is now handled through the `AgentConfiguration` when creating agents.

## URI format

```none
langchain4j-agent:agentId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (27) | [Component Options](#_generated_component) (28) | [Message Headers](#_generated_headers) (18) | [Message Body](#_generated_body)

Where **agentId** is a unique identifier for the agent instance.

## OAuth Authentication

### Quarkus Runtime

When running in Quarkus, use the [quarkus-langchain4j-oidc-mcp-auth-provider](https://quarkus.io/extensions/io.quarkiverse.langchain4j/quarkus-langchain4j-oidc-mcp-auth-provider/) extension for MCP server authentication. This is the recommended approach as it integrates natively with Quarkus OIDC, supports automatic token propagation, and follows Quarkus security best practices.

```xml
<dependency>
    <groupId>io.quarkiverse.langchain4j</groupId>
    <artifactId>quarkus-langchain4j-oidc-mcp-auth-provider</artifactId>
</dependency>
```

With this extension, the authenticated user’s OIDC access token is automatically propagated to MCP servers. MCP clients are configured via `quarkus.langchain4j.mcp.*` properties and are injected as pre-built beans. Camel picks them up via the `mcpClients` parameter — no `oauthProfile` or `camel-oauth` is needed.

### camel-main and manual MCP server configuration

When running outside Quarkus (e.g., camel-main) or when manually configuring MCP servers via inline `mcpServer.<name>.*` parameters, use the `oauthProfile` option to acquire an access token via the OAuth 2.0 Client Credentials grant. The token is injected as an `Authorization: Bearer` header on HTTP-based MCP transports. This requires `camel-oauth` on the classpath.

```properties
camel.oauth.keycloak.client-id=camel-client
camel.oauth.keycloak.client-secret=camel-client-secret
camel.oauth.keycloak.token-endpoint=https://keycloak.example.com/realms/camel/protocol/openid-connect/token
```

**Java**

```java
from("direct:agent")
    .to("langchain4j-agent:myAgent?mcpServer.tools.transportType=http&mcpServer.tools.url=https://mcp.internal/mcp&mcpServer.tools.oauthProfile=keycloak");
```

**XML**

```xml
<route>
  <from uri="direct:agent"/>
  <to uri="langchain4j-agent:myAgent?mcpServer.tools.transportType=http&amp;mcpServer.tools.url=https://mcp.internal/mcp&amp;mcpServer.tools.oauthProfile=keycloak"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:agent
      steps:
        - to:
            uri: langchain4j-agent:myAgent
            parameters:
              mcpServer.tools.transportType: http
              mcpServer.tools.url: "https://mcp.internal/mcp"
              mcpServer.tools.oauthProfile: keycloak
```

### LLM Provider Authentication

The langchain4j-agent component accepts a pre-built `Agent` or `ChatModel` bean — it does not create the LLM client itself. For LLM providers that require OAuth authentication (e.g., Azure OpenAI), use `OAuthHelper` when building the bean programmatically:

_Java-only: programmatic `ChatModel` bean registration with \`OAuthHelper\`_

```java
CamelContext context = getContext();
String profile = "azure";

ChatModel chatModel = OpenAiChatModel.builder()
        .customHeaders(() -> {
            try {
                String token = OAuthHelper.resolveOAuthToken(context, profile);
                return Map.of("Authorization", "Bearer " + token);
            } catch (Exception e) {
                throw new RuntimeException("Failed to resolve OAuth token for profile: " + profile, e);
            }
        })
        .modelName("gpt-4")
        .build();

getContext().getRegistry().bind("myChatModel", chatModel);

from("direct:agent")
    .to("langchain4j-agent:myAgent");
```

> **Note**
> In Quarkus or Spring Boot, configure the ChatModel via the framework’s own properties and dependency injection instead of programmatic bean registration.

## Usage

### Configuring the model by provider

The chat model that drives the agent can be declared by its provider and the options every provider has, without a bean of the provider’s model class (since Camel 4.23). In `application.properties`, for every endpoint of the component:

```properties
camel.component.langchain4j-agent.provider = ollama
camel.component.langchain4j-agent.model-name = qwen2.5
camel.component.langchain4j-agent.base-url = http://localhost:11434
```

Or on the endpoint, where `model.` prefixes a provider-specific option of the model’s builder:

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: langchain4j-agent:assistant
            parameters:
              provider: openai
              apiKey: "{{openai.api.key}}"
              modelName: gpt-4o-mini
              timeout: 30s
              tags: support
```

The provider is one of `ollama`, `openai`, `anthropic`, `azure-openai`, `mistral`, `gemini`, `vertex-ai`, `github`, `hugging-face`, `bedrock`; a provider not in the list is set as `customProvider`, the fully qualified class name of its LangChain4j model class (any class with a `builder()`, such as `dev.langchain4j.model.jlama.JlamaChatModel`). The LangChain4j module of the provider (`dev.langchain4j:langchain4j-ollama`, `dev.langchain4j:langchain4j-open-ai`, …​) must be on the classpath; Camel JBang downloads it for the listed providers. Ollama, LocalAI, vLLM, LM Studio and the other servers that speak the OpenAI API can also be used through `provider: openai` with their `baseUrl`, which needs no module of their own. The common options are `modelName`, `baseUrl`, `apiKey`, `temperature` and `timeout`, set under the name the provider’s builder uses for them (`apiKey` is the access token of Hugging Face, `modelName` the deployment name of Azure OpenAI); an option the provider does not have (an `apiKey` for Ollama), or a `model.` property its builder does not have, is an error naming what the builder accepts.

The agent is then created as with an `AgentConfiguration` holding only that model (no memory); endpoints with the same provider options share one model instance. The provider is ignored when a model bean is configured (`agent`, `agentFactory` or `agentConfiguration`).

### Creating Custom Agents

Starting from Camel 4.14, the LangChain4j Agent component uses an agent-based architecture where agents are created by implementing the `org.apache.camel.component.langchain4j.agent.api.Agent` interface. The component provides two built-in agent implementations:

-   `AgentWithMemory` - For chat interactions with conversation history
    
-   `AgentWithoutMemory` - For stateless chat interactions
    

#### Agent Configuration

Agents are configured using the `AgentConfiguration` class which provides a fluent API for setting up:

-   Chat Model
    
-   Chat Memory Provider (for memory-enabled agents)
    
-   Retrieval Augmentor (for RAG functionality)
    
-   Input and Output Guardrails
    
-   Content moderation (`withModerationModel`)
    
-   Concurrent tool execution (`withExecuteToolsConcurrently`) for parallel Camel route tools and MCP tools within one LLM round trip
    
-   Tool-calling control: round-trip limits, hallucinated tool handling, and error compensation
    
-   AiServices builder customizer for advanced LangChain4j options
    

#### Tool-calling options

`AgentConfiguration` exposes the most common LangChain4j `AiServices` tool-calling settings as first-class fluent methods. These are applied automatically when Camel creates an agent from the configuration bean (inline agent mode or a registered `AgentWithMemory` / `AgentWithoutMemory` bean):

 
| Method | Purpose |
| --- | --- |
| `withMaxToolCallingRoundTrips(int)` | Limits how many tool-calling round trips the LLM may perform per request (`0` = unset) |
| `withHallucinatedToolNameStrategy(…​)` | Handles requests for tool names that do not exist (for example a hallucinated `task_complete` tool) |
| `withToolExecutionErrorHandler(…​)` | Converts tool execution exceptions into tool result messages for the LLM |
| `withToolArgumentsErrorHandler(…​)` | Handles invalid or unparsable tool arguments |
| `withCompensateOnToolErrors(Boolean)` | Enables compensation when tool execution fails, invoking a corresponding method annotated with `@CompensateFor` using `CompensationReason.TOOL_EXECUTION_FAILED` |
| `withExecuteToolsConcurrently()` / `withExecuteToolsConcurrently(Executor)` | Runs multiple tool calls from one LLM turn in parallel |

#### Content moderation

When `AgentConfiguration.withModerationModel(ModerationModel)` is set, Camel pre-moderates the user message before invoking the chat model. Flagged input raises `ModerationException` before tools run or memory is updated. The producer sets the `CamelLangChain4jAgentModerationFlagged` header to `true` on failure so routes can return a controlled refusal. See [Content Moderation](others/langchain4j-agent-guardrails.md#_content_moderation) for route examples. The flagged text is available via `${exception.moderation}` when handling `ModerationException`.

_Java-only: public support chatbot with moderation_

```java
AgentConfiguration configuration = new AgentConfiguration()
    .withChatModel(chatModel)
    .withModerationModel(openAiModerationModel);

context.getRegistry().bind("supportAgentConfig", configuration);

onException(ModerationException.class)
    .handled(true)
    .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(422))
    .setBody(constant("Sorry, your message violates our usage policy."));

from("platform-http:/support/chat")
    .to("langchain4j-agent:support?agentConfiguration=#supportAgentConfig&tags=orders,billing");
```

_Java-only: recover from a hallucinated tool name_

```java
AgentConfiguration configuration = new AgentConfiguration()
    .withChatModel(chatModel)
    .withMaxToolCallingRoundTrips(5)
    .withHallucinatedToolNameStrategy(request ->
        ToolExecutionResultMessage.from(request, "Unknown tool: " + request.name()));
```

Some LangChain4j builder options (for example `beforeToolExecution`, `afterToolExecution`, or `storeRetrievedContentInChatMemory`) are not wrapped individually. Use the customizer escape hatch instead:

_Java-only: configure any remaining AiServices builder option_

```java
AgentConfiguration configuration = new AgentConfiguration()
    .withChatModel(chatModel)
    .withAiServicesCustomizer(builder -> builder
        .beforeToolExecution(ctx -> log.info("Calling tool {}", ctx.toolExecutionRequest().name()))
        .afterToolExecution(exec -> log.info("Tool finished: {}", exec.result())));
```

The customizer runs in `AbstractAgent.configureBuilder()` after all standard Camel wiring (tool providers, MCP, guardrails, RAG, and the first-class tool-calling options above) and before `build()` is called. A builder option that the customizer sets can therefore replace the value that Camel set. For example, the builder keeps only one `chatRequestTransformer`: Camel uses it to send the response format of the `jsonSchema` and `outputClass` options (structured output), so a customizer that sets its own transformer replaces it, and the model no longer gets the schema.

The producer applies some endpoint options after the customizer, so they win over the same builder options set by the customizer: `guardrailTags` and `guardrailMaxRetries` (see [Route guardrails](#_route_guardrails)), and with `toolSearch=true` the `toolSearchStrategy` option, also when it keeps its default `KEYWORD`.

#### Route guardrails

With the `guardrailTags` option, Camel routes check the prompt and the answer of the agent: the routes that start from an [AI Guardrail](ai-guardrail-component.md) endpoint with one of the tags. The `input` routes run before the model is called, the `output` routes on its answer. A route passes the text (outcome `success`), replaces it (`rewrite`) or rejects it (`failure` or `fatal`, LangChain4j then throws an `InputGuardrailException` or `OutputGuardrailException`). The outcome is required: a route that sets none rejects the text, unless its endpoint sets `implicitSuccess=true`.

The option is used by agents defined in YAML or XML. Outside this component, attach the `CamelRouteInputGuardrail` and `CamelRouteOutputGuardrail` classes of `camel-langchain4j-core` to the AI service (see the [AI Guardrail](ai-guardrail-component.md) component). An agent without `guardrailTags` is not guarded by routes.

A tag may have `input` routes, `output` routes or both: once the context has started all routes, the agent checks the prompt with the tags that have an `input` route, and the answer with the tags that have an `output` route. The rules:

-   **Startup check**: a tag with no route at all fails the start of the agent route when it starts with the context, or at each start with the supervising route controller, so the agent is never silently unguarded. The startup logs one `INFO` line per tag and producer (two routes that send to the same endpoint URI each log it):
    
    ```
    ai-guardrail: agent support: tag 'support': input=1 route(s), output=0 route(s)
    ```
    
-   **Late routes**: the split by type is made once all routes are started (or at the first call of an agent route added or restarted later), and made again at the next call once a tag has a route of a type it had none of. So the guardrail routes may be defined after the agent route, or added later; one with `autoStartup=false` counts, and fails the calls closed until it starts. A call before all routes are started checks both types for every tag, so a type with no route yet fails it closed. The calls of an agent route added later fail closed until the tag has a route.
    
-   **Removed guardrail routes**: a type is not dropped while the agent endpoint exists: once all guardrail routes of a type of a tag are removed, the calls fail closed until one is added again, also after the agent route restarts.
    
-   **Removed agent route**: removing the agent route removes its endpoint: when it is added again, only the types the tags have routes of at that time are checked.
    
-   **Empty value**: an empty `guardrailTags` (for example a property placeholder that resolves to empty) fails the startup.
    
-   **Inline agents only**: the option requires `camel-ai-guardrail` on the classpath, and only works when Camel creates the agent (from `agentConfiguration` or `provider`). An endpoint with `agent`, `agentFactory` or an `Agent` bean from the registry (autowired, or looked up by the agent id) fails the startup, also when `guardrailTags` is set on the component: remove that agent, or put the guardrails into it.
    
-   **lazyStartProducer**: with `lazyStartProducer=true` these startup errors surface at the first call instead, which fails.
    

_Java DSL: reject a prompt with a US social security number_

```java
from("direct:support")
    .to("langchain4j-agent:support?agentConfiguration=#supportAgentConfig&guardrailTags=support");

from("ai-guardrail:no-ssn?type=input&tags=support")
    .choice()
        .when(body().regex("(?s).*\\b\\d{3}-\\d{2}-\\d{4}\\b.*"))
            .setHeader("CamelAiGuardrailOutcome", constant("failure"))
            .setHeader("CamelAiGuardrailMessage", constant("SSN is not allowed"))
        .otherwise()
            .setHeader("CamelAiGuardrailOutcome", constant("success"))
    .end();
```

_YAML DSL: the same agent and guardrail route_

```yaml
- route:
    from:
      uri: direct:support
      steps:
        - to:
            uri: langchain4j-agent:support
            parameters:
              agentConfiguration: "#supportAgentConfig"
              guardrailTags: support
- route:
    from:
      uri: ai-guardrail:no-ssn
      parameters:
        type: input
        tags: support
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} regex '(?s).*\\b\\d{3}-\\d{2}-\\d{4}\\b.*'"
                steps:
                  - setHeader:
                      name: CamelAiGuardrailOutcome
                      expression:
                        constant:
                          expression: failure
                  - setHeader:
                      name: CamelAiGuardrailMessage
                      expression:
                        constant:
                          expression: SSN is not allowed
            otherwise:
              steps:
                - setHeader:
                    name: CamelAiGuardrailOutcome
                    expression:
                      constant:
                        expression: success
```

The route guardrails run before the guardrail classes of the `AgentConfiguration` (`withInputGuardrailClasses`, `withOutputGuardrailClasses`), which get the rewritten text. They replace the guardrail instances that an `aiServicesCustomizer` sets, only for the types (input, output) that the tags have routes of.

An `output` route can also return `retry` or `reprompt` (text in `CamelAiGuardrailReprompt`): the agent then calls the model again (see the [AI Guardrail](ai-guardrail-component.md) component). The `guardrailMaxRetries` option sets how many times the output guardrails check an answer, the first one included: `3` allows two retries, `0` or `1` disables them. When it is not set, the value of an `aiServicesCustomizer` (`outputGuardrailsConfig`) applies, else the LangChain4j default (`2`, one retry), or on Quarkus `quarkus.langchain4j.guardrails.max-retries` (default `3`). On Quarkus, a customizer that uses `OutputGuardrailsConfig.builder()` can be overridden by `quarkus.langchain4j.guardrails.max-retries`. When it is set, it wins over both. When the retries are exhausted, the call fails with an `OutputGuardrailException`. The option also applies to the guardrail classes of the `AgentConfiguration`. It only works when Camel creates the agent (`agentConfiguration` or `provider`): with `agent`, `agentFactory` or an `Agent` bean from the registry, the producer fails to start. A negative value fails the startup.

```yaml
- route:
    from:
      uri: direct:support
      steps:
        - to:
            uri: langchain4j-agent:support
            parameters:
              agentConfiguration: "#supportAgentConfig"
              guardrailTags: support
              guardrailMaxRetries: 3
```

#### Concurrent tool execution

When the LLM requests multiple tools in a single turn, LangChain4j can invoke them in parallel via `AgentConfiguration.withExecuteToolsConcurrently()`. Camel route tools (`ai-tool:` consumers discovered through `tags`) run each invocation on an isolated exchange copy, so concurrent execution does not corrupt the producer exchange.

_Java-only: enable parallel tool calls with a managed Camel executor_

```java
AgentConfiguration configuration = new AgentConfiguration()
    .withChatModel(chatModel)
    .withExecuteToolsConcurrently();

// When created through langchain4j-agent (agentConfiguration on the endpoint),
// Camel registers a managed thread pool from ExecutorServiceManager automatically.
// Pass your own Executor with withExecuteToolsConcurrently(executor) to override.
```

Tool-route header side-effects are not merged back onto the main exchange when tools run concurrently; only the tool result text is returned to the LLM.

The same tool-calling options can also be set directly on the endpoint URI when using inline agent creation mode (`agentConfiguration` without `agent` or `agentFactory`). URI values override the same options on the `AgentConfiguration` bean:

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: "langchain4j-agent:assistant"
            parameters:
              agentConfiguration: "#myConfig"
              tags: "orders"
              maxToolCallingRoundTrips: 5
              compensateOnToolErrors: true
              executeToolsConcurrently: true
```

```java
from("direct:start")
    .to("langchain4j-agent:assistant?agentConfiguration=#myConfig&tags=orders"
        + "&maxToolCallingRoundTrips=5&compensateOnToolErrors=true&executeToolsConcurrently=true");
```

#### Tool search

`toolSearch=true` omits route tools marked `searchable=true`, and remote MCP tools that already passed the tag, server, and provider filters, from the initial model request. A route tool with `searchable=false` stays directly visible, as do `customTools`. The model finds hidden tools through one synthetic `tool_search_tool`. Route and MCP tools are ranked together. LangChain4j still executes a found tool through its original executor and restores tools found earlier from chat memory.

Enabling tool search does not skip MCP `tools/list`. It only reduces the definitions sent to the model. `toolSearch=false` (the default) sends the current combined set, and the `searchable` flag has no effect.

`toolSearchStrategy=VECTOR` requires an autowired `toolSearchEmbeddingModel` and does not fall back to keyword search. A dynamic tool provider registered outside Camel’s composite is refreshed by LangChain4j after search and is not part of this catalogue. Tool search is only applied in inline agent creation mode.

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - to:
            uri: langchain4j-agent:ops
            parameters:
              agentConfiguration: "#cfg"
              tags: erp
              toolSearch: true
              toolSearchMaxResults: 5
```

#### Creating an Agent without Memory

_Java-only: LangChain4j `AgentConfiguration` and programmatic bean registration_

```java
// Create and configure the chat model
ChatModel chatModel = OpenAiChatModel.builder()
    .apiKey(openApiKey)
    .modelName(GPT_3_5_TURBO)
    .temperature(0.3)
    .timeout(ofSeconds(3000))
    .build();

// Create agent configuration
AgentConfiguration configuration = new AgentConfiguration()
    .withChatModel(chatModel)
    .withInputGuardrailClasses(List.of())
    .withOutputGuardrailClasses(List.of());

// Create the agent
Agent simpleAgent = new AgentWithoutMemory(configuration);

// Register the agent in the Camel context
context.getRegistry().bind("simpleAgent", simpleAgent);
```

Use the agent in your Camel route:

**Java**

```java
from("direct:chat")
    .to("langchain4j-agent:test?agent=#simpleAgent")
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-agent:test?agent=#simpleAgent"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-agent:test
            parameters:
              agent: "#simpleAgent"
```

#### Creating an Agent with Memory

_Java-only: LangChain4j `ChatMemoryProvider` and `AgentConfiguration` setup_

```java
// Create chat model (same as above)
ChatModel chatModel = ...

// Create memory provider
ChatMemoryProvider memoryProvider = memoryId -> MessageWindowChatMemory.builder()
    .id(memoryId)
    .maxMessages(10)
    .chatMemoryStore(persistentStore) // Your persistent store implementation
    .build();

// Create agent configuration with memory
AgentConfiguration configuration = new AgentConfiguration()
    .withChatModel(chatModel)
    .withChatMemoryProvider(memoryProvider)
    .withInputGuardrailClasses(List.of())
    .withOutputGuardrailClasses(List.of());

// Create the agent
Agent memoryAgent = new AgentWithMemory(configuration);

// Register the agent
context.getRegistry().bind("memoryAgent", memoryAgent);
```

> **Note**
> Add the `camel-langchain4j-agent-api` dependency to access the Agent API classes in your application:
>
> ```xml
> <dependency>
>     <groupId>org.apache.camel</groupId>
>     <artifactId>camel-langchain4j-agent-api</artifactId>
>     <version>x.x.x</version>
> </dependency>
> ```

### Using AgentConfiguration Directly

Instead of manually instantiating `AgentWithoutMemory` or `AgentWithMemory`, you can register an `AgentConfiguration` bean and let Camel create the right agent implementation automatically. Camel creates an `AgentWithMemory` when a `ChatMemoryProvider` is present, or an `AgentWithoutMemory` otherwise.

#### Stateless agent

_Java-only: `AgentConfiguration` bean registration_

```java
AgentConfiguration config = new AgentConfiguration()
    .withChatModel(chatModel);

context.getRegistry().bind("myConfig", config);
```

**Java**

```java
from("direct:chat")
    .to("langchain4j-agent:assistant?agentConfiguration=#myConfig");
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-agent:assistant?agentConfiguration=#myConfig"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-agent:assistant
            parameters:
              agentConfiguration: "#myConfig"
```

#### Stateful agent (with memory)

_Java-only: `ChatMemoryProvider` and `AgentConfiguration` bean registration_

```java
ChatMemoryProvider memoryProvider = memoryId -> MessageWindowChatMemory.builder()
    .id(memoryId)
    .maxMessages(10)
    .chatMemoryStore(persistentStore)
    .build();

AgentConfiguration config = new AgentConfiguration()
    .withChatModel(chatModel)
    .withChatMemoryProvider(memoryProvider);

context.getRegistry().bind("myConfig", config);
```

**Java**

```java
from("direct:chat")
    .to("langchain4j-agent:assistant?agentConfiguration=#myConfig");
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-agent:assistant?agentConfiguration=#myConfig"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-agent:assistant
            parameters:
              agentConfiguration: "#myConfig"
```

If an `agentFactory` is also configured on the endpoint, the factory takes precedence over `agentConfiguration`.

### Basic Chat with only a userMessage

For simple chat interactions, you can use an agent without memory.

**Java**

```java
from("direct:chat")
    .to("langchain4j-agent:simple?agent=#simpleAgent")
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-agent:simple?agent=#simpleAgent"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-agent:simple
            parameters:
              agent: "#simpleAgent"
```

The body can either contain the prompt as a String, or you can create an object of type **org.apache.camel.component.langchain4j.agent.api.AiAgentBody** containing the userMessage.

_Java-only: ProducerTemplate test API_

```java
var prompt = "What is Apache Camel";

String response = template.requestBody("direct:chat", prompt, String.class);
```

_Java-only: ProducerTemplate test API with \`AiAgentBody\`_

```java
var prompt = "What is Apache Camel";
AiAgentBody body = new AiAgentBody(prompt);

String response = template.requestBody("direct:chat", body, String.class);
```

### Basic Chat with user and system messages

For chat interactions with system prompts, you can use an agent without memory.

**Java**

```java
from("direct:chat")
    .to("langchain4j-agent:simple?agent=#simpleAgent")
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-agent:simple?agent=#simpleAgent"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-agent:simple
            parameters:
              agent: "#simpleAgent"
```

The body can either contain the user prompt as a String and specifying the **CamelLangChain4jAgentSystemMessage** header for the system prompt, or you can create an object of type **org.apache.camel.component.langchain4j.agent.api.AiAgentBody** containing both **userMessage** and **systemMessage**.

_Java-only: ProducerTemplate test API_

```java
var userPrompt = "Write a short story about a lost cat.";
var systemPrompt = "You are a whimsical storyteller. Your responses should be imaginative, descriptive, and always include a touch of magic. Start every story with 'Once upon a starlit night...";

String response = template.requestBodyAndHeader("direct:chat",
                userPrompt, "CamelLangChain4jAgentSystemMessage", systemPrompt , String.class);
```

_Java-only: ProducerTemplate test API with \`AiAgentBody\`_

```java
var userPrompt = "Write a short story about a lost cat.";
var systemPrompt = "You are a whimsical storyteller. Your responses should be imaginative, descriptive, and always include a touch of magic. Start every story with 'Once upon a starlit night...";

AiAgentBody body = new AiAgentBody()
                .withUserMessage(userPrompt)
                .withSystemMessage(systemPrompt);

String response = template.requestBody("direct:chat", body, String.class);
```

### Chat with Tools

Integrate with Camel routes as tools. The LangChain4j Agent component integrates with Camel Routes defined using the `ai-tool` component via the `tags` parameter.

**Java**

```java
// Define tool routes
from("ai-tool:userDb?tags=users&description=Query user database&parameter.userId=string")
    .setBody(constant("{\"name\": \"John Doe\", \"id\": \"123\"}"));

from("ai-tool:weather?tags=weather&description=Get weather information&parameter.city=string")
    .setBody(constant("{\"weather\": \"sunny\", \"temperature\": \"22°C\"}"));

// Agent with tools (using the created agent)
from("direct:chat")
    .to("langchain4j-agent:tools?agent=#simpleAgent&tags=users,weather");
```

**XML**

```xml
<routes>
  <!-- Define tool routes -->
  <route>
    <from uri="ai-tool:userDb?tags=users&amp;description=Query user database&amp;parameter.userId=string"/>
    <setBody>
      <constant>{"name": "John Doe", "id": "123"}</constant>
    </setBody>
  </route>
  <route>
    <from uri="ai-tool:weather?tags=weather&amp;description=Get weather information&amp;parameter.city=string"/>
    <setBody>
      <constant>{"weather": "sunny", "temperature": "22°C"}</constant>
    </setBody>
  </route>
  <!-- Agent with tools -->
  <route>
    <from uri="direct:chat"/>
    <to uri="langchain4j-agent:tools?agent=#simpleAgent&amp;tags=users,weather"/>
  </route>
</routes>
```

**YAML**

```yaml
# Define tool routes
- route:
    from:
      uri: ai-tool:userDb
      parameters:
        tags: users
        description: Query user database
        parameter.userId: string
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"name": "John Doe", "id": "123"}'

- route:
    from:
      uri: ai-tool:weather
      parameters:
        tags: weather
        description: Get weather information
        parameter.city: string
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"weather": "sunny", "temperature": "22°C"}'

# Agent with tools
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-agent:tools
            parameters:
              agent: "#simpleAgent"
              tags: users,weather
```

_Java-only: ProducerTemplate test API_

```java
var userPrompt = "Can you tell me the name of user 123 and the weather in New York?";
var systemPrompt = "You are a helpful assistant that can access user database and weather information. Use the available tools to provide accurate information.";

String response = template.requestBodyAndHeader("direct:chat",
                userPrompt, "CamelLangChain4jAgentSystemMessage", systemPrompt , String.class);
```

> **Note**
> Add the `camel-ai-tool` dependency to use Camel route tools with the LangChain4j Agent component:
>
> ```xml
> <dependency>
>     <groupId>org.apache.camel</groupId>
>     <artifactId>camel-ai-tool</artifactId>
> </dependency>
> ```

### Custom LangChain4j Tools

You can also add custom LangChain4j tools using the `@Tool` annotation. These tools are passed directly to the agent via the `customTools` configuration parameter.

#### Creating Custom LangChain4j Tools

Create a class with methods annotated with `@Tool`:

_Java-only: LangChain4j `@Tool` annotated class_

```java
import dev.langchain4j.agent.tool.P;
import dev.langchain4j.agent.tool.Tool;

public class CalculatorTool {

    @Tool("Adds two numbers")
    public int add(@P("First number") int a, @P("Second number") int b) {
        return a + b;
    }

    @Tool("Multiplies two numbers")
    public int multiply(@P("First number") int a, @P("Second number") int b) {
        return a * b;
    }

    @Tool("Gets the square root of a number")
    public double sqrt(@P("Number") double x) {
        return Math.sqrt(x);
    }
}
```

#### Using Custom LangChain4j Tools with Agent

Pass your custom tool instances to the agent configuration:

_Java-only: LangChain4j `@Tool` instances and `AgentConfiguration` setup_

```java
// Create tool instances
CalculatorTool calculator = new CalculatorTool();
WeatherTool weather = new WeatherTool();

// Create agent configuration with custom tools
AgentConfiguration config = new AgentConfiguration()
    .withChatModel(chatModel)
    .withCustomTools(Arrays.asList(calculator, weather));

// Create agent
Agent agent = new AgentWithoutMemory(config);

// Register agent in Camel context
context.getRegistry().bind("customToolsAgent", agent);
```

#### Route Configuration

Use the agent with custom tools in your routes:

**Java**

```java
from("direct:chat")
    .to("langchain4j-agent:assistant?agent=#customToolsAgent")
    .to("mock:agent-response");
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-agent:assistant?agent=#customToolsAgent"/>
  <to uri="mock:agent-response"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-agent:assistant
            parameters:
              agent: "#customToolsAgent"
        - to:
            uri: mock:agent-response
```

#### Usage Example

_Java-only: ProducerTemplate test API_

```java
String response = template.requestBody("direct:chat",
    "Calculate 10 * 5 and tell me the weather in Paris", String.class);
```

> **Note**
> Custom LangChain4j tools are executed directly by the LangChain4j framework. No additional configuration or tool Executor is needed for tool execution.

### Mixed Tools (Camel Routes + Custom LangChain4j Tools)

You can combine both Camel route tools (via `tags`) and custom LangChain4j tools (via `customTools`) in the same agent:

_Java-only: LangChain4j `@Tool` instances, `AgentConfiguration`, and bean registration_

```java
// Define Camel route tools
from("ai-tool:weatherService?tags=weather&description=Get current weather information&parameter.location=string")
    .setBody(constant("{\"weather\": \"sunny\", \"location\": \"Current Location\"}"));

// Create custom tool instances
CalculatorTool calculator = new CalculatorTool();
StringTool stringTool = new StringTool();

// Create agent configuration with both types of tools
AgentConfiguration config = new AgentConfiguration()
    .withChatModel(chatModel)
    .withCustomTools(Arrays.asList(calculator, stringTool));

// Create agent
Agent agent = new AgentWithMemory(config);

// Register agent in Camel context
context.getRegistry().bind("mixedToolsAgent", agent);
```

#### Route Configuration with Mixed Tools

**Java**

```java
from("direct:chat")
    .to("langchain4j-agent:assistant?agent=#mixedToolsAgent&tags=weather")
    .to("mock:agent-response");
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-agent:assistant?agent=#mixedToolsAgent&amp;tags=weather"/>
  <to uri="mock:agent-response"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-agent:assistant
            parameters:
              agent: "#mixedToolsAgent"
              tags: weather
        - to:
            uri: mock:agent-response
```

#### Usage Example

_Java-only: ProducerTemplate test API_

```java
String response = template.requestBody("direct:chat",
    "Calculate 10 * 5 and tell me the weather in London", String.class);
```

> **Note**
> When using mixed tools, Camel route tools are discovered dynamically via the `tags` parameter, while custom LangChain4j tools are provided statically via the `customTools` configuration.

### RAG Integration

RAG (Retrieval-Augmented Generation) is supported by configuring a `RetrievalAugmentor` in the `AgentConfiguration`. Create an agent with RAG capabilities:

_Java-only: LangChain4j `RetrievalAugmentor` and `AgentConfiguration` setup_

```java
// Create the retrieval augmentor (shown below)
RetrievalAugmentor retrievalAugmentor = createRetrievalAugmentor();

// Create agent configuration with RAG
AgentConfiguration configuration = new AgentConfiguration()
    .withChatModel(chatModel)
    .withRetrievalAugmentor(retrievalAugmentor)
    .withInputGuardrailClasses(List.of())
    .withOutputGuardrailClasses(List.of());

Agent ragAgent = new AgentWithoutMemory(configuration);
context.getRegistry().bind("ragAgent", ragAgent);
```

Use the RAG agent:

**Java**

```java
from("direct:chat")
    .to("langchain4j-agent:rag?agent=#ragAgent")
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-agent:rag?agent=#ragAgent"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-agent:rag
            parameters:
              agent: "#ragAgent"
```

_Java-only: LangChain4j `EmbeddingStoreContentRetriever` and ProducerTemplate test API_

```java
// creating the retrieval Augmentor
EmbeddingStoreContentRetriever contentRetriever = EmbeddingStoreContentRetriever.builder()
                .embeddingStore(embeddingStore) // the embedding store should be defined
                .embeddingModel(embeddingModel) // the embedding model should be defined
                .maxResults(3)
                .minScore(0.6)
                .build();

RetrievalAugmentor retrievalAugmentor = DefaultRetrievalAugmentor.builder()
                .contentRetriever(contentRetriever)
                // other options or steps can be included for Advanced RAG
                .build();

// bind the retrievalAugmentor in the context
context.getRegistry().bind("retrievalAugmentor", retrievalAugmentor);

// using the producer
String response = template.requestBody("direct:chat", body, String.class);
```

### Chat with Memory

Memory functionality is supported by using `AgentWithMemory` and configuring a `ChatMemoryProvider` in the `AgentConfiguration`. The memory works for multiple users/sessions.

> **Note**
> The component requires using a Chat Memory Provider that uses a [persistent memory store](https://docs.langchain4j.dev/tutorials/chat-memory#persistence).

The memory works for multiple users/sessions. For each context window, the users needs to set the memory ID: - By setting the Header CamelLangChain4jAgentMemoryId. This supposes that user is using a body as String. - By setting the AiAgentBody.memoryId field. This supposes that that user is using a body as AiAgentBody.

Example of Route with Memory Agent

**Java**

```java
from("direct:chat")
    .to("langchain4j-agent:memory?agent=#memoryAgent")
```

**XML**

```xml
<route>
  <from uri="direct:chat"/>
  <to uri="langchain4j-agent:memory?agent=#memoryAgent"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:chat
      steps:
        - to:
            uri: langchain4j-agent:memory
            parameters:
              agent: "#memoryAgent"
```

_Java-only: `ChatMemoryProvider`, `AiAgentBody`, and ProducerTemplate test API_

```java
// Example of creating a Chat Memory Provider : Create a message window memory that keeps the last 10 messages
        ChatMemoryProvider chatMemoryProvider = memoryId -> MessageWindowChatMemory.builder()
                .id(memoryId)
                .maxMessages(10)
                .chatMemoryStore(store) // the Chat Memory store is previously created
                .build();

// bind the chat memory provider in the context
context.getRegistry().bind("chatMemoryProvider", chatMemoryProvider);


AiAgentBody request = new AiAgentBody("Hello!", null, "session-123");
String response = template.requestBody("direct:chat", request, String.class);
```

### Structured Outputs with JSON Schema

The LangChain4j Agent component supports structured outputs by enforcing a JSON schema on LLM responses. This feature is available for providers that support structured outputs including Amazon Bedrock, Azure OpenAI, Google AI Gemini, Mistral, Ollama, and OpenAI.

#### Using the jsonSchema endpoint option

The simplest way to enable structured output is to use the `jsonSchema` endpoint option. This works when using `agentConfiguration` (inline agent creation mode). The option supports classpath references, file paths, and inline JSON, the same way as the `camel-openai` component.

##### Example with classpath resource

Create a JSON schema file, for example `src/main/resources/person-schema.json`:

```json
{
    "type": "object",
    "properties": {
        "name": {"type": "string", "description": "The person's full name"},
        "age": {"type": "integer", "description": "The person's age in years"},
        "occupation": {"type": "string", "description": "The person's job"}
    },
    "required": ["name", "age", "occupation"],
    "additionalProperties": false
}
```

Then use it in a route:

_Java-only: `AgentConfiguration` bean registration_

```java
AgentConfiguration agentConfiguration = new AgentConfiguration()
        .withChatModel(chatModel);

context.getRegistry().bind("myAgentConfig", agentConfiguration);
```

**Java**

```java
from("direct:extract-person-info")
    .setBody(constant("Extract information about John Smith, a 35-year-old software engineer"))
    .to("langchain4j-agent:structured?agentConfiguration=#myAgentConfig&jsonSchema=classpath:person-schema.json")
    .unmarshal().json()
    .log("Extracted person: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:extract-person-info"/>
  <setBody>
    <constant>Extract information about John Smith, a 35-year-old software engineer</constant>
  </setBody>
  <to uri="langchain4j-agent:structured?agentConfiguration=#myAgentConfig&amp;jsonSchema=classpath:person-schema.json"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="Extracted person: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:extract-person-info
      steps:
        - setBody:
            expression:
              constant:
                expression: "Extract information about John Smith, a 35-year-old software engineer"
        - to:
            uri: langchain4j-agent:structured
            parameters:
              agentConfiguration: "#myAgentConfig"
              jsonSchema: "classpath:person-schema.json"
        - unmarshal:
            json: {}
        - log:
            message: "Extracted person: ${body}"
```

The `jsonSchema` option accepts:

-   Classpath resources: `jsonSchema=classpath:schemas/person.json`
    
-   File paths: `jsonSchema=file:///path/to/schema.json`
    
-   Inline JSON: `jsonSchema={"type":"object","properties":{"name":{"type":"string"}}}`
    
-   Property placeholders: `jsonSchema=resource:classpath:${schema.location}`
    

#### Using the outputClass endpoint option (Java Class-based Schema)

As an alternative to providing a JSON schema directly, you can use the `outputClass` endpoint option to specify a Java class. The Camel LangChain4j agent will automatically:

1.  Derive the JSON schema from the class structure
    
2.  Configure the AI model to return JSON matching that schema
    

The response body is left as a raw JSON string, consistent with the `camel-openai` component. Use Camel’s `.unmarshal().json()` in your route to convert it to a POJO.

This approach is mutually exclusive with `jsonSchema` — you can use one or the other, but not both.

##### Example with Java POJO

First, define your response class. Annotate required fields with `@JsonProperty(required = true)` so they appear in the `required` array of the generated JSON schema, ensuring the model always populates them. Use `@Description` to add semantic hints:

_Java-only: Java POJO with `@JsonProperty` and `@Description` annotations_

```java
import com.fasterxml.jackson.annotation.JsonProperty;
import dev.langchain4j.model.output.structured.Description;

public class PersonInfo {
    @JsonProperty(required = true)
    @Description("The person's full name")
    private String name;

    @JsonProperty(required = true)
    @Description("The person's age in years")
    private int age;

    @JsonProperty(required = true)
    @Description("The person's job or profession")
    private String occupation;

    // Getters and setters...
}
```

Then configure the endpoint to use this class. Use the fully qualified class name (FQCN) directly — no registry binding needed. Add `.unmarshal().json()` to convert the raw JSON response to a POJO:

_Java-only: `AgentConfiguration` bean setup, `unmarshal` with POJO class, and `process` lambda_

```java
AgentConfiguration agentConfiguration = new AgentConfiguration()
        .withChatModel(chatModel);

context.getRegistry().bind("myAgentConfig", agentConfiguration);

from("direct:extract-person-info")
    .setBody(constant("Extract information about John Smith, a 35-year-old software engineer"))
    .to("langchain4j-agent:structured?agentConfiguration=#myAgentConfig&outputClass=com.example.PersonInfo")
    .unmarshal().json(PersonInfo.class)
    .process(exchange -> {
        PersonInfo person = exchange.getIn().getBody(PersonInfo.class);
        log.info("Name: {}, Age: {}, Occupation: {}",
            person.getName(), person.getAge(), person.getOccupation());
    });
```

> **Note**
> -   Both `jsonSchema` and `outputClass` only work when using `agentConfiguration` (inline agent creation mode), without `agent` or `agentFactory` configured
>     
> -   You cannot use both options simultaneously — they are mutually exclusive
>     
> -   The AI model must support structured outputs (e.g., OpenAI GPT-4o, GPT-4o-mini, or Ollama models with JSON mode)
>     
> -   Complex nested objects and collections are fully supported with `outputClass`

#### Alternative: configuring ResponseFormat on the ChatModel

You can also define the `ResponseFormat` at the `ChatModel` level. See the [LangChain4j Structured Outputs documentation](https://docs.langchain4j.dev/tutorials/structured-outputs#using-json-schema-with-chatmodel) for details.

> **Note**
> -   The LLM response will be guaranteed to conform to the provided schema
>     
> -   No prompt engineering is needed for output formatting
>     
> -   The same schema file can be shared across `camel-openai` and `camel-langchain4j-agent` components

### Structured error exchange properties

When a LangChain4j agent call fails, Camel sets structured metadata on the exchange **before** the model exception propagates. This works even when GenAI observability is disabled.

 
| Exchange property | Meaning |
| --- | --- |
| `CamelAiErrorCategory` | Coarse category derived from the LangChain4j exception: `RATE_LIMIT`, `SERVER_ERROR`, `VALIDATION`, `AUTH`, or `UNKNOWN` |
| `CamelAiRetryAfterMillis` | Not populated for LangChain4j providers (OpenAI-only today) |

Category-based handling complements matching on LangChain4j exception types in [LangChain4j Chat error handling](langchain4j-chat-component.md#_error_handling):

```java
onException(Exception.class)
    .process(exchange -> {
        String category = exchange.getProperty("CamelAiErrorCategory", String.class);
        if ("RATE_LIMIT".equals(category)) {
            exchange.getIn().setHeader("RateLimited", true);
        }
    })
    .maximumRedeliveries(3)
    .handled(true)
    .to("direct:rate-limited");
```

See [AI LLM integration guide](ai-llm-integration-guide.md#_structured_error_exchange_properties) for a cross-component overview.

## Sub-Pages

For more details on specific features, see:

-   [Input and Output Guardrails](others/langchain4j-agent-guardrails.md) - Custom and built-in guardrails, presets, advanced configuration, and Spring Boot integration
    
-   [MCP Tools Integration](others/langchain4j-agent-mcp.md) - Model Context Protocol client configuration, tool filtering, and endpoint-level MCP setup
    
-   [Multimodal Content Support](others/langchain4j-agent-multimodal.md) - Image, PDF, audio, and video processing with automatic file conversion
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The LangChain4j Agent endpoint is configured using URI syntax:

```
langchain4j-agent:agentId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **agentId** (producer) | **Required** The id of the agent. When none of agent, agentFactory, agentConfiguration and provider is set, the producer looks up the bean of type Agent with this name in the registry. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **agent** (producer) | **Autowired** The agent that answers the messages, an org.apache.camel.component.langchain4j.agent.api.Agent. It takes precedence over agentConfiguration, and agentFactory takes precedence over it. |  | Agent |
| **agentConfiguration** (producer) | **Autowired** The settings of LangChain4j (chat model, chat memory, tools, RAG, guardrails, and so on) from which the producer creates the agent: an AgentWithMemory when a ChatMemoryProvider is set, otherwise an AgentWithoutMemory. The agent and agentFactory options take precedence over it. |  | AgentConfiguration |
| **agentFactory** (producer) | **Autowired** The factory whose createAgent method the producer calls for each message, to create the agent that answers it. It takes precedence over agent and agentConfiguration. |  | AgentFactory |
| **compensateOnToolErrors** (producer) | Whether LangChain4j runs the compensating actions when a tool fails: the methods annotated with @CompensateFor for the tools that already ran. When set, it replaces the value of the agentConfiguration. Only works when Camel creates the agent, from agentConfiguration or provider. |  | Boolean |
| **executeToolsConcurrently** (producer) | Whether LangChain4j runs the tools that the model requests in one response concurrently, on the executor of the agentConfiguration or else on a Camel thread pool; each route tool runs on a copy of the exchange. When set, it replaces the value of the agentConfiguration. Only works when Camel creates the agent, from agentConfiguration or provider. |  | Boolean |
| **guardrailMaxRetries** (producer) | The maximum number of times the output guardrails check an answer of the model, the first one included: a retry or reprompt outcome calls the model again at most this value minus one times. 0 or 1 disable retries. When not set, the max retries of the agentConfiguration (aiServicesCustomizer) apply, else the default of the AI framework: 2 (one retry) in LangChain4j, quarkus.langchain4j.guardrails.max-retries (3) on Quarkus. When set, it wins over both. Only works when Camel creates the agent, from agentConfiguration or provider: with agent, agentFactory or an Agent bean from the registry, the producer fails to start, also when the option is set on the component. A negative value is rejected. |  | Integer |
| **guardrailTags** (producer) | A comma-separated list of guardrail tags. The agent checks each message with the routes that start from an ai-guardrail endpoint with one of these tags: the input routes before the model is called, the output routes on its answer. A tag may have input routes, output routes or both. A tag without any route fails the startup when the agent starts with the context; for an agent route added later, its calls fail until the tag has a route. Requires camel-ai-guardrail on the classpath. Only works when Camel creates the agent, from agentConfiguration or provider: an endpoint with agent or agentFactory, or with an Agent bean from the registry (autowired or looked up by the agent id), fails to start, also when the option is set on the component. |  | String |
| **jsonSchema** (producer) | The JSON schema that the answer of the model must follow, inline or as a resource (classpath:, file:, …​). Camel sends it to the model as the response format, and the body is the answer as JSON text. Only works when Camel creates the agent, from agentConfiguration or provider, and not together with outputClass: otherwise the producer fails to start. |  | String |
| **maxToolCallingRoundTrips** (producer) | The maximum number of tool-calling round trips per message, each one model call and the tools that this call requests. A value above 0 replaces the value of the agentConfiguration; with 0, that value applies, or the LangChain4j default when it is not set either. Only works when Camel creates the agent, from agentConfiguration or provider. | 0 | int |
| **outputClass** (producer) | The Java class, a POJO with public fields or getters, from which Camel derives the JSON schema that the answer of the model must follow. The body is the answer as JSON text, not an instance of the class. Only works when Camel creates the agent, from agentConfiguration or provider, and not together with jsonSchema: otherwise the producer fails to start. |  | Class |
| **tags** (producer) | A comma-separated list of tags. The routes that start from an ai-tool endpoint with one of these tags are offered to the model as tools. The CamelLangChain4jAgentExcludeTags header removes tags from this list for one message. |  | String |
| **toolSearch** (producer) | Whether to leave the route tools with searchable=true and the MCP tools out of the first request to the model, and give the model one search tool (tool\_search\_tool) to find them; the other route tools and the customTools of the agentConfiguration are always sent. It controls what the model sees, not what it may call, and does not search a tool provider set outside Camel. Only works when Camel creates the agent, from agentConfiguration or provider. | false | boolean |
| **toolSearchEmbeddingModel** (producer) | **Autowired** The LangChain4j embedding model that turns the tool descriptions and the search query into vectors. Required when toolSearchStrategy is VECTOR, and not used otherwise. |  | EmbeddingModel |
| **toolSearchMaxResults** (producer) | The maximum number of tools that one call of the search tool returns, at least 1. Route tools and MCP tools are ranked together. | 5 | int |
| **toolSearchStrategy** (producer) | 
How tool search ranks route and MCP tools. 'KEYWORD' matches the tool name and description. 'VECTOR' uses cosine similarity and requires toolSearchEmbeddingModel. Vector search does not fall back to keyword search.

Enum values:

-   KEYWORD
    
-   VECTOR
    





 | KEYWORD | AiToolSearchStrategy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **mcpClients** (advanced) | The MCP (Model Context Protocol) clients, of type dev.langchain4j.mcp.client.McpClient, whose tools are offered to the model, as references to beans in the registry, for example #myMcpClient1,#myMcpClient2. The producer does not close them. |  | List |
| **mcpServer** (advanced) | The MCP servers whose tools are offered to the model, as mcpServer.myServer.myProperty=myValue, where myServer is the name of the server; the producer creates a client per server when it starts and closes it when it stops. The properties are transportType (stdio by default, or http or streamableHttp, which both use the Streamable HTTP transport), command (comma-separated, for stdio), environment.myKey=myValue (for stdio), url (for HTTP), timeout (in seconds, 60 by default), logRequests, logResponses, and oauthProfile (the camel-oauth profile that supplies a bearer token for HTTP). This is a multi-value option with prefix: mcpServer. |  | Map |
| **baseUrl** (model) | The URL of the provider’s API ([http://localhost:11434](http://localhost:11434) for a local Ollama), when the model is created from the provider. The provider’s default when not set. |  | String |
| **modelName** (model) | The name of the model at the provider (qwen2.5, gpt-4o-mini, …​), when the model is created from the provider. |  | String |
| **provider** (model) | 

The LangChain4j provider of the chat model that drives the agent, to create the model from the options here (modelName, baseUrl, apiKey, temperature, timeout, and provider-specific model.\* properties) instead of an AgentConfiguration bean. The LangChain4j module of the provider (dev.langchain4j:langchain4j-ollama, …​) must be on the classpath; the Camel CLI downloads it. Ignored when agent, agentFactory or agentConfiguration is set. For a provider not listed, set customProvider instead.

Enum values:

-   ollama
    
-   openai
    
-   anthropic
    
-   azure-openai
    
-   mistral
    
-   gemini
    
-   vertex-ai
    
-   github
    
-   hugging-face
    
-   bedrock
    





 |  | String |
| **temperature** (model) | The sampling temperature of the model, when the model is created from the provider. |  | Double |
| **timeout** (model) | The request timeout of the model (30s, 2m), when the model is created from the provider. |  | Duration |
| **customProvider** (model (advanced)) | The fully qualified class name of the LangChain4j model class of a provider that is not listed in provider (dev.langchain4j.model.jlama.JlamaChatModel), created from the options here through its builder() as a listed provider is. Set either provider or customProvider. |  | String |
| **modelProperties** (model (advanced)) | Provider-specific properties of the model, set on the model’s builder as they are (model.numPredict=512 for Ollama, model.maxTokens=1024 for OpenAI), when the model is created from the provider. This is a multi-value option with prefix: model. |  | Map |
| **apiKey** (security) | The API key or access token of the provider, when the model is created from the provider. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.langchain4j-agent.`

All 28 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **agent** (producer) | **Autowired** The agent that answers the messages, an org.apache.camel.component.langchain4j.agent.api.Agent. It takes precedence over agentConfiguration, and agentFactory takes precedence over it. |  | Agent |
| **agentConfiguration** (producer) | **Autowired** The settings of LangChain4j (chat model, chat memory, tools, RAG, guardrails, and so on) from which the producer creates the agent: an AgentWithMemory when a ChatMemoryProvider is set, otherwise an AgentWithoutMemory. The agent and agentFactory options take precedence over it. |  | AgentConfiguration |
| **agentFactory** (producer) | **Autowired** The factory whose createAgent method the producer calls for each message, to create the agent that answers it. It takes precedence over agent and agentConfiguration. |  | AgentFactory |
| **compensateOnToolErrors** (producer) | Whether LangChain4j runs the compensating actions when a tool fails: the methods annotated with @CompensateFor for the tools that already ran. When set, it replaces the value of the agentConfiguration. Only works when Camel creates the agent, from agentConfiguration or provider. |  | Boolean |
| **configuration** (producer) | The configuration shared by the endpoints. Each endpoint starts from a copy of it. |  | LangChain4jAgentConfiguration |
| **executeToolsConcurrently** (producer) | Whether LangChain4j runs the tools that the model requests in one response concurrently, on the executor of the agentConfiguration or else on a Camel thread pool; each route tool runs on a copy of the exchange. When set, it replaces the value of the agentConfiguration. Only works when Camel creates the agent, from agentConfiguration or provider. |  | Boolean |
| **guardrailMaxRetries** (producer) | The maximum number of times the output guardrails check an answer of the model, the first one included: a retry or reprompt outcome calls the model again at most this value minus one times. 0 or 1 disable retries. When not set, the max retries of the agentConfiguration (aiServicesCustomizer) apply, else the default of the AI framework: 2 (one retry) in LangChain4j, quarkus.langchain4j.guardrails.max-retries (3) on Quarkus. When set, it wins over both. Only works when Camel creates the agent, from agentConfiguration or provider: with agent, agentFactory or an Agent bean from the registry, the producer fails to start, also when the option is set on the component. A negative value is rejected. |  | Integer |
| **guardrailTags** (producer) | A comma-separated list of guardrail tags. The agent checks each message with the routes that start from an ai-guardrail endpoint with one of these tags: the input routes before the model is called, the output routes on its answer. A tag may have input routes, output routes or both. A tag without any route fails the startup when the agent starts with the context; for an agent route added later, its calls fail until the tag has a route. Requires camel-ai-guardrail on the classpath. Only works when Camel creates the agent, from agentConfiguration or provider: an endpoint with agent or agentFactory, or with an Agent bean from the registry (autowired or looked up by the agent id), fails to start, also when the option is set on the component. |  | String |
| **jsonSchema** (producer) | The JSON schema that the answer of the model must follow, inline or as a resource (classpath:, file:, …​). Camel sends it to the model as the response format, and the body is the answer as JSON text. Only works when Camel creates the agent, from agentConfiguration or provider, and not together with outputClass: otherwise the producer fails to start. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxToolCallingRoundTrips** (producer) | The maximum number of tool-calling round trips per message, each one model call and the tools that this call requests. A value above 0 replaces the value of the agentConfiguration; with 0, that value applies, or the LangChain4j default when it is not set either. Only works when Camel creates the agent, from agentConfiguration or provider. | 0 | int |
| **outputClass** (producer) | The Java class, a POJO with public fields or getters, from which Camel derives the JSON schema that the answer of the model must follow. The body is the answer as JSON text, not an instance of the class. Only works when Camel creates the agent, from agentConfiguration or provider, and not together with jsonSchema: otherwise the producer fails to start. |  | Class |
| **tags** (producer) | A comma-separated list of tags. The routes that start from an ai-tool endpoint with one of these tags are offered to the model as tools. The CamelLangChain4jAgentExcludeTags header removes tags from this list for one message. |  | String |
| **toolSearch** (producer) | Whether to leave the route tools with searchable=true and the MCP tools out of the first request to the model, and give the model one search tool (tool\_search\_tool) to find them; the other route tools and the customTools of the agentConfiguration are always sent. It controls what the model sees, not what it may call, and does not search a tool provider set outside Camel. Only works when Camel creates the agent, from agentConfiguration or provider. | false | boolean |
| **toolSearchEmbeddingModel** (producer) | **Autowired** The LangChain4j embedding model that turns the tool descriptions and the search query into vectors. Required when toolSearchStrategy is VECTOR, and not used otherwise. |  | EmbeddingModel |
| **toolSearchMaxResults** (producer) | The maximum number of tools that one call of the search tool returns, at least 1. Route tools and MCP tools are ranked together. | 5 | int |
| **toolSearchStrategy** (producer) | 
How tool search ranks route and MCP tools. 'KEYWORD' matches the tool name and description. 'VECTOR' uses cosine similarity and requires toolSearchEmbeddingModel. Vector search does not fall back to keyword search.

Enum values:

-   KEYWORD
    
-   VECTOR
    





 | KEYWORD | AiToolSearchStrategy |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **mcpClients** (advanced) | The MCP (Model Context Protocol) clients, of type dev.langchain4j.mcp.client.McpClient, whose tools are offered to the model, as references to beans in the registry, for example #myMcpClient1,#myMcpClient2. The producer does not close them. |  | List |
| **mcpServer** (advanced) | The MCP servers whose tools are offered to the model, as mcpServer.myServer.myProperty=myValue, where myServer is the name of the server; the producer creates a client per server when it starts and closes it when it stops. The properties are transportType (stdio by default, or http or streamableHttp, which both use the Streamable HTTP transport), command (comma-separated, for stdio), environment.myKey=myValue (for stdio), url (for HTTP), timeout (in seconds, 60 by default), logRequests, logResponses, and oauthProfile (the camel-oauth profile that supplies a bearer token for HTTP). This is a multi-value option with prefix: mcpServer. |  | Map |
| **baseUrl** (model) | The URL of the provider’s API ([http://localhost:11434](http://localhost:11434) for a local Ollama), when the model is created from the provider. The provider’s default when not set. |  | String |
| **modelName** (model) | The name of the model at the provider (qwen2.5, gpt-4o-mini, …​), when the model is created from the provider. |  | String |
| **provider** (model) | 

The LangChain4j provider of the chat model that drives the agent, to create the model from the options here (modelName, baseUrl, apiKey, temperature, timeout, and provider-specific model.\* properties) instead of an AgentConfiguration bean. The LangChain4j module of the provider (dev.langchain4j:langchain4j-ollama, …​) must be on the classpath; the Camel CLI downloads it. Ignored when agent, agentFactory or agentConfiguration is set. For a provider not listed, set customProvider instead.

Enum values:

-   ollama
    
-   openai
    
-   anthropic
    
-   azure-openai
    
-   mistral
    
-   gemini
    
-   vertex-ai
    
-   github
    
-   hugging-face
    
-   bedrock
    





 |  | String |
| **temperature** (model) | The sampling temperature of the model, when the model is created from the provider. |  | Double |
| **timeout** (model) | The request timeout of the model (30s, 2m), when the model is created from the provider. |  | Duration |
| **customProvider** (model (advanced)) | The fully qualified class name of the LangChain4j model class of a provider that is not listed in provider (dev.langchain4j.model.jlama.JlamaChatModel), created from the options here through its builder() as a listed provider is. Set either provider or customProvider. |  | String |
| **modelProperties** (model (advanced)) | Provider-specific properties of the model, set on the model’s builder as they are (model.numPredict=512 for Ollama, model.maxTokens=1024 for OpenAI), when the model is created from the provider. This is a multi-value option with prefix: model. |  | Map |
| **apiKey** (security) | The API key or access token of the provider, when the model is created from the provider. |  | String |

## Message Headers

The LangChain4j Agent component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelLangChain4jAgentSystemMessage** (producer) Constant: [`SYSTEM_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#SYSTEM_MESSAGE) | The system message that the agent sends to the model with the user message. Not used when the body is an AiAgentBody, which holds its own system message. |  | String |
| **CamelLangChain4jAgentMemoryId** (producer) Constant: [`MEMORY_ID`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#MEMORY_ID) | The id of the conversation in the chat memory, required by an agent with a ChatMemoryProvider and not used by an agent without one. Not used when the body is an AiAgentBody, which holds its own memory id. |  | Object |
| **CamelLangChain4jAgentUserMessage** (producer) Constant: [`USER_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#USER_MESSAGE) | The text of the user message that goes with a file, bytes or a stream in the body. With a text body, this header replaces the text of the body. Not used when the body is an AiAgentBody. |  | String |
| **CamelLangChain4jAgentMediaType** (producer) Constant: [`MEDIA_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#MEDIA_TYPE) | The media type (MIME type) of a file, bytes or a stream in the body, for example image/png. It takes precedence over the content type headers and over the file name extension. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#CONTENT_TYPE) | The content type of bytes or a stream in the body, read when the CamelLangChain4jAgentMediaType header and the content type headers of the cloud storage components (such as CamelAwsS3ContentType) are not set, before CamelFileContentType. |  | String |
| **CamelFileContentType** (producer) Constant: [`FILE_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#FILE_CONTENT_TYPE) | The content type of a file, bytes or a stream in the body, as the file components set it. Read when the CamelLangChain4jAgentMediaType header is not set, before the file name extension. |  | String |
| **CamelFileName** (producer) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#FILE_NAME) | The name of the file in the body, as the file components set it. Its extension gives the media type of a file, bytes or a stream when no content type header is set. |  | String |
| **CamelLangChain4jAgentExcludeTags** (producer) Constant: [`EXCLUDE_TAGS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#EXCLUDE_TAGS) | A comma-separated list of tags to remove from the tags option for this message. A route tool is still offered when another of its tags remains. |  | String |
| **CamelLangChain4jAgentExcludeMcpServers** (producer) Constant: [`EXCLUDE_MCP_SERVERS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#EXCLUDE_MCP_SERVERS) | A comma-separated list of MCP server names whose tools the model is not offered for this message. The name is the key of the McpClient, or myServer of the mcpServer option. |  | String |
| **CamelLangChain4jAgentFinishReason** (producer) Constant: [`FINISH_REASON`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#FINISH_REASON) | 
The reason why the model stopped generating the answer: STOP, LENGTH, TOOL\_EXECUTION, CONTENT\_FILTER, or OTHER.

Enum values:

-   STOP
    
-   LENGTH
    
-   TOOL\_EXECUTION
    
-   CONTENT\_FILTER
    
-   OTHER
    





 |  | FinishReason |
| **CamelLangChain4jAgentInputTokenCount** (producer) Constant: [`INPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#INPUT_TOKEN_COUNT) | The number of input tokens, summed over all model calls for the message. |  | int |
| **CamelLangChain4jAgentOutputTokenCount** (producer) Constant: [`OUTPUT_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#OUTPUT_TOKEN_COUNT) | The number of output tokens, summed over all model calls for the message. |  | int |
| **CamelLangChain4jAgentTotalTokenCount** (producer) Constant: [`TOTAL_TOKEN_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#TOTAL_TOKEN_COUNT) | The number of input and output tokens, summed over all model calls for the message. |  | int |
| **CamelLangChain4jAgentRequestModel** (producer) Constant: [`REQUEST_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#REQUEST_MODEL) | The name of the model that the request went to, read from the chat model of the agent, or unknown when Camel cannot read it. |  | String |
| **CamelLangChain4jAgentResponseModel** (producer) Constant: [`RESPONSE_MODEL`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#RESPONSE_MODEL) | **Deprecated** The producer does not set it, as the Result of LangChain4j does not hold it. Deprecation note: The LangChain4j agent Result does not expose the response model name; the producer never populates this header. |  | String |
| **CamelLangChain4jAgentSources** (producer) Constant: [`SOURCES`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#SOURCES) | The contents that the retrieval augmentor (RAG) of the agent retrieved for the message, if any. |  | List |
| **CamelLangChain4jAgentToolExecutions** (producer) Constant: [`TOOL_EXECUTIONS`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#TOOL_EXECUTIONS) | The tool executions, each with its request and result, that the agent ran for the message, if any. |  | List |
| **CamelLangChain4jAgentModerationFlagged** (producer) Constant: [`MODERATION_FLAGGED`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-agent/latest/org/apache/camel/component/langchain4j/agent/api/Headers.html#MODERATION_FLAGGED) | Set to true when the moderation model of the agent flags the user message, and the exchange fails with a ModerationException. Not set otherwise. |  | Boolean |

## Message Body

The message body at each side of the LangChain4j Agent component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `pojo`, `bytes`, `stream` or `file` | The user message as text, or an AiAgentBody with the user message, the system message, the memory id and a content. Bytes, a stream, a file of the file consumers, a java.io.File or a java.nio.file.Path is sent as an image, audio, video, PDF or text content (JSON, XML and YAML as text), after the text of the CamelLangChain4jAgentUserMessage header or alone without it; bytes and a stream need the CamelLangChain4jAgentMediaType or Content-Type header. A Map or another object fails, and no body fails. |
| **Producer output** | `text` | The answer of the agent as text, also with outputClass or jsonSchema: unmarshal the JSON to read its fields. The token counts, the finish reason, the sources and the tool executions are in headers. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).