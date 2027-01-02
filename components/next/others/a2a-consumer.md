# A2A - Be an Agent

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to A2A](../a2a-component.md)

A route that starts with `a2a:` is an agent. Camel serves its card, checks who calls, keeps the tasks, and sends the answer.

## The Card

Put the card into a file. Other agents, and their models, decide by it if your agent can help. So describe well what it does. This is `card.json`:

```json
{
  "name": "Shop",
  "description": "Answers questions about orders",
  "version": "1.0.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": true
  },
  "defaultInputModes": ["text/plain"],
  "defaultOutputModes": ["text/plain"],
  "skills": [
    {
      "id": "status",
      "name": "Order status",
      "description": "Tells where an order is",
      "tags": ["orders"],
      "examples": ["Where is order 42?"]
    }
  ],
  "securitySchemes": {
    "key": {
      "apiKeySecurityScheme": { "location": "header", "name": "X-API-Key" }
    }
  },
  "securityRequirements": [
    { "schemes": { "key": { "list": [] } } }
  ]
}
```

**Java**

```java
from("a2a:classpath:card.json?apiKey={{shop.key}}")
    .setBody(simple("I will look for it: ${body}"));
```

**XML**

```xml
<route>
  <from uri="a2a:classpath:card.json?apiKey={{shop.key}}"/>
  <setBody>
    <simple>I will look for it: ${body}</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: a2a:classpath:card.json
      parameters:
        apiKey: "{{shop.key}}"
      steps:
        - setBody:
            expression:
              simple:
                expression: "I will look for it: ${body}"
```

```properties
shop.key = a-long-secret
```

-   `skills` are what the agent can do. `examples` help a model to choose
    
-   `capabilities` tell what the caller can use: `streaming` for [progress](#_sse_streaming_with_a2aemit), and `pushNotifications` for [long work](#_async_tasks_with_returnimmediately). Without them, such calls are refused
    
-   Camel adds the address by itself. Behind a proxy, callers need another one. Then give it in the card: `"supportedInterfaces": [{"url": "https://shop.example.com", "protocolBinding": "HTTP+JSON", "protocolVersion": "1.0"}]`
    
-   Each agent of an application needs its own `basePath`, such as `/agents/shop`. It is also in front of the address of the card
    

## Who May Call

By default, a caller must log in. The card says how, and an option of the endpoint has the secret. Without both, **all calls are refused** with the status 401. The card itself can be read by everybody.

  
| Login | Option | Scheme in the card |
| --- | --- | --- |
| A key | `apiKey` | `"key": {"apiKeySecurityScheme": {"location": "header", "name": "X-API-Key"}}` |
| A token | `bearerToken` | `"key": {"httpAuthSecurityScheme": {"scheme": "bearer"}}` |
| OAuth | `oauthProfile` | `"key": {"openIdConnectSecurityScheme": {"openIdConnectUrl": "https://login.example.com/.well-known/openid-configuration"}}` |

Also name the scheme in `securityRequirements`, as in the card above. Several entries there mean _or_, and several schemes in one entry mean _and_.

With a key or a token, all callers are the same for Camel, and can see the tasks of each other. With OAuth, each caller only sees its own tasks, and the route knows who it is: `${exchangeProperty.CamelA2AUserProfile[subject]}`.

### OAuth

Add `camel-oauth`, and set `oauthProfile=shop` on the endpoint. The profile is in `application.properties`:

```properties
camel.oauth.shop.base-uri = https://login.example.com/realms/shop
camel.oauth.shop.expected-audience = shop-agent
```

Camel checks the signature, the end time, the issuer and the audience of each token. So `expected-audience` must be the name for which the login server makes the tokens. All settings are on the page of [OAuth](oauth.md).

## An Agent with a Model

This agent lets a model answer, and keeps each conversation apart:

**Java**

```java
from("a2a:classpath:card.json?apiKey={{shop.key}}")
    .setHeader("CamelLangChain4jAgentMemoryId",
        simple("${header.CamelA2ARequestContextId}"))
    .to("langchain4j-agent:shop?agentConfiguration=#memoryConfig"
        + "&tags=orders");
```

**XML**

```xml
<route>
  <from uri="a2a:classpath:card.json?apiKey={{shop.key}}"/>
  <setHeader name="CamelLangChain4jAgentMemoryId">
    <simple>${header.CamelA2ARequestContextId}</simple>
  </setHeader>
  <to uri="langchain4j-agent:shop?agentConfiguration=#memoryConfig&amp;
           tags=orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: a2a:classpath:card.json
      parameters:
        apiKey: "{{shop.key}}"
      steps:
        - setHeader:
            name: CamelLangChain4jAgentMemoryId
            expression:
              simple:
                expression: "${header.CamelA2ARequestContextId}"
        - to:
            uri: langchain4j-agent:shop
            parameters:
              agentConfiguration: "#memoryConfig"
              tags: orders
```

`CamelA2ARequestContextId` is the ID of the conversation. The bean `memoryConfig` and the tools are explained in [LangChain4j Agent](../langchain4j-agent-component.md#_memory).

> **Caution**
> The caller chooses this ID. When callers must not see the conversations of each other, put the caller into the ID of the memory too, such as `${exchangeProperty.CamelA2AUserProfile[subject]}/${header.CamelA2ARequestContextId}`. This needs OAuth.

## Tell How Far You Are

When the work takes a while, tell the caller what you do. Each `${a2a:emit(...)}` is sent at once to callers that want progress:

**Java**

```java
from("a2a:classpath:card.json?apiKey={{shop.key}}")
    .script(simple("${a2a:emit('Looking up the order')}"))
    .delay(2000).end()
    .script(simple("${a2a:emit('Asking the warehouse')}"))
    .delay(2000).end()
    .setBody(simple("Order found for: ${body}"));
```

**XML**

```xml
<route>
  <from uri="a2a:classpath:card.json?apiKey={{shop.key}}"/>
  <script>
    <simple>${a2a:emit('Looking up the order')}</simple>
  </script>
  <delay>
    <constant>2000</constant>
  </delay>
  <script>
    <simple>${a2a:emit('Asking the warehouse')}</simple>
  </script>
  <delay>
    <constant>2000</constant>
  </delay>
  <setBody>
    <simple>Order found for: ${body}</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: a2a:classpath:card.json
      parameters:
        apiKey: "{{shop.key}}"
      steps:
        - script:
            expression:
              simple:
                expression: "${a2a:emit('Looking up the order')}"
        - delay:
            expression:
              constant:
                expression: "2000"
        - script:
            expression:
              simple:
                expression: "${a2a:emit('Asking the warehouse')}"
        - delay:
            expression:
              constant:
                expression: "2000"
        - setBody:
            expression:
              simple:
                expression: "Order found for: ${body}"
```

-   Use `script`, as it does not change the body
    
-   The card must have `"streaming": true`
    
-   Callers that do not ask for progress only get the answer
    
-   In Java, `A2AProgress.emit(exchange, "Looking up the order")` does the same
    

To report the start, the end and an error of some steps, put them into an [A2A Sub Task](../eips/a2aSubTask-eip.md):

**Java**

```java
from("a2a:classpath:card.json?apiKey={{shop.key}}")
    .a2aSubTask()
        .emitBefore("Looking up the order")
        .emitAfter("The order is found")
        .emitOnError("Not found: ${exception.message}")
        .to("direct:findOrder")
    .end()
    .setBody(simple("It is ${body}"));
```

**XML**

```xml
<route>
  <from uri="a2a:classpath:card.json?apiKey={{shop.key}}"/>
  <a2aSubTask emitBefore="Looking up the order"
              emitAfter="The order is found"
              emitOnError="Not found: ${exception.message}">
    <to uri="direct:findOrder"/>
  </a2aSubTask>
  <setBody>
    <simple>It is ${body}</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: a2a:classpath:card.json
      parameters:
        apiKey: "{{shop.key}}"
      steps:
        - a2aSubTask:
            emitBefore: "Looking up the order"
            emitAfter: "The order is found"
            emitOnError: "Not found: ${exception.message}"
            steps:
              - to:
                  uri: direct:findOrder
        - setBody:
            expression:
              simple:
                expression: "It is ${body}"
```

## Ask Back

When something is missing, ask for it. The body is the question, and the header says that the work is not done:

**Java**

```java
from("a2a:classpath:card.json?apiKey={{shop.key}}")
    .choice()
        .when(simple("${body} regex '(?s).*[0-9]+.*'"))
            .setBody(constant("It leaves the house tomorrow"))
        .otherwise()
            .setHeader("CamelA2AReplyTaskState",
                constant("TASK_STATE_INPUT_REQUIRED"))
            .setBody(constant("Which order do you mean?"))
    .end();
```

**XML**

```xml
<route>
  <from uri="a2a:classpath:card.json?apiKey={{shop.key}}"/>
  <choice>
    <when>
      <simple>${body} regex '(?s).*[0-9]+.*'</simple>
      <setBody>
        <constant>It leaves the house tomorrow</constant>
      </setBody>
    </when>
    <otherwise>
      <setHeader name="CamelA2AReplyTaskState">
        <constant>TASK_STATE_INPUT_REQUIRED</constant>
      </setHeader>
      <setBody>
        <constant>Which order do you mean?</constant>
      </setBody>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: a2a:classpath:card.json
      parameters:
        apiKey: "{{shop.key}}"
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body} regex '(?s).*[0-9]+.*'"
                steps:
                  - setBody:
                      expression:
                        constant:
                          expression: It leaves the house tomorrow
            otherwise:
              steps:
                - setHeader:
                    name: CamelA2AReplyTaskState
                    expression:
                      constant:
                        expression: TASK_STATE_INPUT_REQUIRED
                - setBody:
                    expression:
                      constant:
                        expression: "Which order do you mean?"
```

The next message of the caller starts your route again, with the new text only. It has the same `CamelA2ARequestContextId`. So keep what you need by this ID, for example in the memory of a model.

With `TASK_STATE_REJECTED`, you say that you do not do this. When the route fails, the caller gets an error.

## Work That Takes Long

With `returnImmediately=true`, the caller gets a task at once, and your route works on. The caller asks for the result later, or is called back:

**Java**

```java
from("a2a:classpath:card.json?apiKey={{shop.key}}"
    + "&returnImmediately=true&asyncTimeout=600000")
    .delay(5000).end()
    .setBody(simple("The report is ready"));
```

**XML**

```xml
<route>
  <from uri="a2a:classpath:card.json?apiKey={{shop.key}}&amp;
             returnImmediately=true&amp;asyncTimeout=600000"/>
  <delay>
    <constant>5000</constant>
  </delay>
  <setBody>
    <simple>The report is ready</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: a2a:classpath:card.json
      parameters:
        apiKey: "{{shop.key}}"
        returnImmediately: true
        asyncTimeout: 600000
      steps:
        - delay:
            expression:
              constant:
                expression: "5000"
        - setBody:
            expression:
              simple:
                expression: The report is ready
```

-   **After 5 minutes, the task fails.** Set more with `asyncTimeout`, in milliseconds
    
-   A caller can also choose this for one message, without your option
    
-   To let Camel call back, the card needs `"pushNotifications": true`. The address of the caller must be public and use `https`. For a test, `allowLocalWebhookUrls=true` also allows your own machine
    
-   Tasks are in memory. When the application stops, they are lost. See [Task Store](a2a-reference.md#_task_store)
    

## Limits

Without a limit, each call starts the route, and with it maybe a model that costs money.

  
| Option | Default | What it does |
| --- | --- | --- |
| `maxConcurrentTasks` | no limit | So many calls at the same time. More get the status 429 |
| `taskQueueSize` | `0` | So many calls wait instead, but only those with `returnImmediately` |
| `maxPayloadSize` | 6 MB | Larger calls get the status 413 |
| `maxTaskHistory` | `100` | So many messages are kept for each task |

## The exact rules

The rest of the page is for looking up.

## JSON-RPC Protocol Binding

By default, the consumer uses the REST binding (HTTP+JSON with colon-notation paths like `/message:send`). To use JSON-RPC 2.0 (single `POST /` endpoint), set `protocolBinding` to `JSONRPC`. The legacy aliases `rest` and `jsonrpc` are also accepted.

```yaml
- route:
    from:
      uri: a2a:classpath:agent-card.json
      parameters:
        protocolBinding: JSONRPC
        apiKey: "{{shop.key}}"
      steps:
        - setBody:
            expression:
              constant:
                expression: "JSON-RPC response"
```

The REST binding exposes separate HTTP routes for the operation-serving methods listed in [the table of addresses](a2a-reference.md#_consumer_rest_api_paths). The JSON-RPC binding exposes a single dispatcher and handles `SendMessage`, `SendStreamingMessage`, `GetTask`, `ListTasks`, `CancelTask`, `SubscribeToTask`, and the push notification config operations. Extended agent cards are outside the Preview scope for this first release.

REST requests and responses use `application/a2a+json`. JSON-RPC requests and responses use `application/json`. Streaming operations produce `text/event-stream`.

The REST paths use the custom-method convention of Google APIs, with a colon in the path (for example `/message:send` and `/tasks/{id}:cancel`). Before Camel 4.25, `camel-platform-http-vertx` read such a colon as the start of a path parameter, so these routes collided: `POST /message:stream` could be handled as `SendMessage`, and `POST /tasks/{id}:subscribe` as `CancelTask`. On those versions, use `protocolBinding=JSONRPC` with platform-http, or `httpServerComponent=undertow` or `httpServerComponent=jetty`.

## Caller Profile

The consumer derives the caller profile from the security schemes it validated, and sets it as the `CamelA2AUserProfile` exchange property of the exchange the route processes:

 
| Scheme | Caller profile |
| --- | --- |
| OAuth 2.0, OpenID Connect, and HTTP bearer with `oauthProfile` | The validated token: `scheme`, `subject`, `issuer`, `audience`, `scopes` and `claims`. The `OAuthTokenValidationResult` of the token is also set as the `CamelOAuthTokenValidationResult` exchange property. A token must identify the caller with its `sub` claim or, for a token without `sub`, with the `username` that a token introspection response gives, or with its `client_id` or `azp` claim, such as a client credentials token. A token that has none of these claims is rejected. |
| HTTP bearer with the static `bearerToken` option | Only the scheme (`bearer`): every caller that sends the token is the same caller. |
| API key | Only the scheme (`apiKey`): every caller that sends the key is the same caller. |

When a security requirement combines several schemes, such as an API key and an OAuth token, the caller profile is the one of the token, whatever the order of the schemes in the requirement.

Tasks and push notification configurations belong to the caller that created the task: the issuer and subject of a token, or for a token without subject the issuer and its user name, else its client. Callers that authenticate with the same API key or static bearer token share their tasks.

## Progress and Streams

From Java, `A2AProgress` can also send structured artifacts and intermediate messages:

_Java-only: emitting structured artifacts and intermediate messages with A2AProgress_

```java
// Emit a structured artifact (e.g., a generated file)
Artifact artifact = Artifact.builder()
    .artifactId("report-1")
    .name("Analysis Report")
    .parts(List.of(new TextPart("Report content...")))
    .build();
A2AProgress.emitArtifact(exchange, artifact, false, true);  // append=false, lastChunk=true

// Emit an intermediate agent message (not a status update)
Message msg = Message.builder()
    .role(Message.Role.ROLE_AGENT)
    .parts(List.of(new TextPart("Intermediate finding...")))
    .build();
A2AProgress.emitMessage(exchange, msg);
```

A task retains artifacts and records each accepted client message, messages emitted by the route, and the route reply in turn order. The consumer keeps the most recent `maxTaskHistory` messages per task (default `100`). Set it to `0` to disable history. This setting also applies when using a registry task store. Blocking callers receive the resulting task. For asynchronous calls, use `GetTask` to retrieve it after completion. If the task is canceled while the route runs, a late route reply leaves the task canceled. Sending a new message with the ID of a completed, failed, canceled, or rejected task returns `UnsupportedOperationError` before the route runs. Use the same `contextId` and omit `taskId` to start another task in that conversation. When continuing a task, omit `message.contextId` to inherit it or supply the task’s stored value. A different value returns `InvalidParamsError` before the route runs.

An accepted turn publishes `SUBMITTED` and publishes `WORKING` when its route starts. Existing subscribers receive both transitions. A send to a queued task or one whose route is still executing returns `ServerBusyError` (HTTP 429). Retry once the turn has returned and the task is ready for more input.

Active streams for a task receive its events in the same order. Custom task subscribers should return promptly because a blocked callback delays later events and stream closure for that task.

The consumer supports two SSE streaming patterns:

-   **`SendStreamingMessage`** — The stream starts with the submitted `Task`, followed by progress events from `A2AProgress` or `${a2a:emit()}`. When the route returns, the stream sends the reply message and the stored task status before closing. A non-terminal status such as `TASK_STATE_INPUT_REQUIRED` leaves the task open for another turn. Supply `message.taskId` to continue an existing non-terminal task. The first frame carries that task’s ID, context, and stored history. An unknown ID returns `TaskNotFoundError` (HTTP 404 or JSON-RPC `-32001`). Omit `taskId` to start a new task.
    
-   **`SubscribeToTask`** — Clients subscribe via `POST /tasks/{id}:subscribe` to receive real-time SSE updates for an existing non-terminal task. The component uses an Event-to-Stream Bridge (`QueueStreamEmitter` + `SseQueueInputStream`) with heartbeat comments to keep the connection alive. The stream sends the current `Task` first and ends when the task later reaches a terminal state. Subscribing to an already-terminal task returns `UnsupportedOperationError`.
    

> **Note**
> **HTTP Server Component for Streaming**
>
> Use Vert.x/platform-http, Undertow, or Jetty when clients need complete SSE events as they occur.

SSE streaming parameters:

-   `sseHeartbeatInterval` (default 15,000 ms / 15 seconds) — interval for SSE keep-alive heartbeat comments (`:` lines) sent to prevent proxies from closing idle connections. Independent from `asyncTimeout`.
    
-   `sseQueueCapacity` (default 1,000) — maximum SSE events buffered per streaming connection. When the queue is full, new events are dropped with a warning log. Prevents unbounded memory growth from slow clients.
    

## Tasks in the Background

The `asyncTimeout` parameter (default: 300,000 ms / 5 minutes) controls how long the background processing can run before the task is marked `FAILED`.

The consumer publishes `SUBMITTED` on acceptance and `WORKING` when processing starts. The task defaults to `COMPLETED` on a successful reply and becomes `FAILED` on a route error or timeout.

`returnImmediately` resolution priority (highest wins):

1.  Per-request: `configuration.returnImmediately` in the `SendMessageRequest` body
    
2.  Per-request: `configuration.blocking=false` in the `SendMessageRequest` body (typed inverse of immediate return)
    
3.  Endpoint config: `returnImmediately` URI parameter
    

The `CamelA2AReturnImmediately` header is deprecated and not used: the consumer removes the `Camel*` headers of the HTTP request before it reads the request.

`SendMessageRequest.configuration` is modeled as `SendMessageConfiguration`. The consumer interprets `returnImmediately`, `blocking`, and `historyLength`; unknown fields are retained for protocol extensions and future A2A options. `configuration.historyLength` limits history in a `SendMessage` reply or the initial `SendStreamingMessage` frame. A later `GetTask` can retrieve the retained history up to `maxTaskHistory`, or request fewer messages with its own `historyLength`.

> **Note**
> `returnImmediately` has no effect on streaming operations (`SendStreamingMessage`), as the A2A specification says: with both bindings, the consumer streams the updates of the task, also when the endpoint option or the configuration of the request sets `returnImmediately`.

## Calling Another Agent

An agent route can call an A2A producer directly. The producer uses its `operation` option, or an explicit `CamelA2AOperation` header set by the route. The incoming method does not select the downstream operation: a streaming caller can invoke a non-streaming downstream agent.

The consumer exposes its incoming method, task ID and context ID as `CamelA2ARequestOperation`, `CamelA2ARequestTaskId` and `CamelA2ARequestContextId` headers. Copies in exchange properties with the same names preserve the consumer identity for replies and `A2AProgress` / `a2aSubTask` updates, even if the route removes or changes message headers. Treat these properties as consumer-owned state. For example, `${exchangeProperty.CamelA2ARequestTaskId}` always addresses the outer task.

The existing `CamelA2ATaskId`, `CamelA2AContextId`, `CamelA2ATaskState` and `CamelA2AResponseType` headers describe the downstream operation and its result. They do not change the outer task. Set `CamelA2AReplyTaskState` to choose the stored state of a task reply for `SendMessage` or `SendStreamingMessage`. The stream’s last status update carries that state. The default is `TASK_STATE_COMPLETED`. Set `CamelA2AReplyType` to `message` for a message-only reply. The consumer assigns its own context and task identity to reply messages, including a `Message` body returned by a producer.

A message-only reply to an existing task completes that task and records the answer in its history in blocking, asynchronous, and streaming modes. A new blocking request can return a standalone `Message` without retaining a task. To ask for another turn, return a task with `CamelA2AReplyTaskState` set to `TASK_STATE_INPUT_REQUIRED`.

With `dataFormat=POJO`, forwarding the same incoming `Message` instance to a producer copies its content without the incoming task and context IDs. The original immutable message remains available in the `CamelA2ARequestMessage` exchange property; this is not a message header.

A new `Message` supplied by the route retains its task/context IDs, even when it is equal to the incoming message. This includes `Message.builder(incoming).build()` and copies with edited content. When copying or transforming a message to start a new downstream conversation, clear inherited IDs with `.taskId(null).contextId(null)`. To continue a downstream conversation, set the downstream task/context IDs on the new message, or set `CamelA2AContextId` for its context. These explicit IDs are preserved even when their values match the incoming IDs.

```yaml
- route:
    from:
      uri: a2a:classpath:orchestrator-card.json
      steps:
        - to:
            uri: a2a:https://worker.example.com
        - log:
            message: "Worker replied to outer task ${exchangeProperty.CamelA2ARequestTaskId}"
```

The worker’s result body becomes the outer reply content. Its task ID, state and response type remain available as producer results, while the outer consumer completes its own task.

## Push Notifications

Agents that use `returnImmediately` can deliver updates via webhooks. Clients register a webhook URL via `CreateTaskPushNotificationConfig`, and the component’s built-in `PushNotificationDispatcher` sends status updates to registered URLs.

Progress updates emitted via `${a2a:emit()}` or `A2AProgress.emit()` are automatically dispatched to all registered webhooks.

Push notification dispatch features:

-   **Parallel dispatch** — multiple webhooks per task are notified concurrently via `CompletableFuture`
    
-   **Auth headers** — `AuthenticationInfo` from the push config is sent as `Authorization: <scheme> <credentials>`
    
-   **Retry with exponential backoff** — configurable via `pushRetryAttempts` (default 3) and `pushRetryBackoffMs` (default 1s). Backoff formula: `delay x 2^attempt`. Only retries on 5xx/IOException — client errors (4xx) are not retried
    
-   **410 Gone auto-cleanup** — webhooks returning HTTP 410 are automatically deregistered
    
-   **SSRF protection** — webhook URLs are validated at registration time (blocks private IPs, loopback, link-local, wildcard, and cloud metadata addresses). Non-loopback webhook URLs must use HTTPS. Set `allowLocalWebhookUrls=true` to permit loopback URLs (plain HTTP allowed) for local development only
    

## Capacity Limiting

The in-memory task store uses one write lock across tasks. At capacity, finding the oldest terminal task scans the stored tasks, and eviction scans the message ID mappings. Writes to other tasks can wait for those scans.

Behavior by processing path:

-   **Synchronous** (`returnImmediately=false`): if no permit, returns `ServerBusyError` (HTTP 429)
    
-   **Asynchronous** (`returnImmediately=true`): if no permit and queue has space, task queues as `SUBMITTED`; otherwise HTTP 429
    
-   **Streaming** (`SendStreamingMessage`): same as synchronous — rejects immediately
    

The error response follows the A2A error model: REST returns HTTP 429 with `ServerBusyError`; JSON-RPC returns code `-32000` in the JSON-RPC error envelope.

On shutdown, queued tasks are marked `FAILED` and subscribers are notified.

## Calls from a Browser

```properties
camel.rest.enable-cors = true
```

Camel then adds the `Access-Control-*` headers to all answers, also for `A2A-Version` and `A2A-Extensions`, and answers the `OPTIONS` requests of the browser.

## A2A Extensions

The agent card can advertise protocol extensions in `capabilities.extensions`. For protected operation routes, clients can request extensions with the `A2A-Extensions` HTTP header as a comma-separated list of extension URIs.

The consumer validates requested extensions against the resolved agent card. If any requested URI is not advertised, or if a card extension marked `required=true` is not requested, the request fails before route processing with `UnsupportedExtensionError`. Accepted extension URIs are exposed to the route as the `CamelA2AExtensions` header and exchange property, and are echoed in the `A2A-Extensions` response header.

Routes can branch directly on `CamelA2AExtensions`. For reusable behavior, register one or more `org.apache.camel.component.a2a.extension.A2AExtensionHandler` beans in the Camel registry. A handler is matched by extension URI and is invoked before and after route processing when that extension is negotiated. The handler receives the full `AgentExtension` declaration from the agent card, including `params`.

The addresses and the errors are in the [reference](a2a-reference.md).