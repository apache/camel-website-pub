# A2A

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Make a route an _agent_ that other agents can find and call, or call an agent of somebody else. Both sides speak [A2A](https://a2a-protocol.org), the _Agent2Agent_ protocol, so they can be written in any language. An agent tells in a small document, its _agent card_, what it can do.

-   **Category**: AI
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Preview, since Camel 4.21
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/a2a.md), [Quarkus](../../camel-quarkus/next/reference/extensions/a2a.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey), [`bearerToken`](#_endpoint_query_option_bearerToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-a2a</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-a2a-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-a2a</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-a2a` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (38) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (28) | [Message Body](#_generated_body)

> **Note**
> This component is in Preview. Options, classes and the store for tasks can still change. It speaks version 1.0 of the protocol, without `GetExtendedAgentCard`.

## Example

This route is an agent. The body is the question, and the body at the end is the answer:

**Java**

```java
from("a2a:weather?name=Weather&description=Tells the weather of a city"
    + "&validateAuth=false")
    .setBody(simple("Sunny in ${body}, 24 degrees"));
```

**XML**

```xml
<route>
  <from uri="a2a:weather?name=Weather&amp;
             description=Tells the weather of a city&amp;
             validateAuth=false"/>
  <setBody>
    <simple>Sunny in ${body}, 24 degrees</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: a2a:weather
      parameters:
        name: Weather
        description: Tells the weather of a city
        validateAuth: false
      steps:
        - setBody:
            expression:
              simple:
                expression: "Sunny in ${body}, 24 degrees"
```

Another application asks it:

**Java**

```java
from("direct:ask")
    .to("a2a:http://localhost:8080")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:ask"/>
  <to uri="a2a:http://localhost:8080"/>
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
            uri: a2a:http://localhost:8080
        - log:
            message: "${body}"
```

Send `Rome` to the second route, and the log shows `Sunny in Rome, 24 degrees`.

-   The card of the agent is at `http://localhost:8080/.well-known/agent-card.json`. The caller reads it first, to learn how to talk to the agent
    
-   **The agent must be up when the caller starts**, as the caller reads the card at the start. To start without it, set `lazyStartProducer=true`. Camel then reads the card with the first message
    
-   `validateAuth=false` is for your own machine only. By default, an agent wants a [login](others/a2a-consumer.md#_authentication)
    

Read on, depending on what you do:

 
| Page | What is in it |
| --- | --- |
| [Be an Agent](others/a2a-consumer.md) | The card, a login, progress, long work, a question back, and limits |
| [Call an Agent](others/a2a-producer.md) | A login, a conversation, progress, long work, and several agents at once |
| [Reference](others/a2a-reference.md) | Operations, addresses, errors, classes, and your own store for tasks |

## Is A2A What You Need?

 
| You want | Use |
| --- | --- |
| Another team or company to give work to your agent, or you to theirs | A2A. The work can take long, and the agent can ask back |
| A model to call your route as a tool | [AI Tool](ai-tool-component.md), and [MCP Server](others/mcp-server.md) for models outside Camel |
| A model to answer in your own route | [LangChain4j Agent](langchain4j-agent-component.md), or another [AI component](ai-summary.md) |
| Routes of one application to call each other | [Direct](direct-component.md) |

An agent does not need a model. Often it has one, as in [An Agent with a Model](others/a2a-consumer.md#_an_agent_with_a_model).

## Add a Web Server

An agent needs a web server. The Camel CLI has one. In a project, add this, and set `httpServerComponent=platform-http` on the agent:

 
| Runtime | Dependency |
| --- | --- |
| Camel Main | `camel-platform-http-main`, and set `camel.server.enabled = true` |
| Spring Boot | `camel-platform-http-starter` |
| Quarkus | `camel-quarkus-platform-http` |

A route that only calls agents does not need it.

-   `undertow` and `jetty` also work, with `camel-undertow` or `camel-jetty`
    
-   `camel-netty-http` is not good for [progress](others/a2a-consumer.md#_sse_streaming_with_a2aemit), as it sends all at the end
    
-   For a login with OAuth, add `camel-oauth`
    

## Where the Card Comes From

 
| After `a2a:` | What it is |
| --- | --- |
| `classpath:card.json` or `file:card.json` | A file with the card. For an agent, this is the normal way, see [The Card](others/a2a-consumer.md#_the_card) |
| `weather` | A name. Camel makes a small card from `name`, `description` and `version` |
| `https://agent.example.com` | The card of a remote agent. Camel adds `/.well-known/agent-card.json` when there is no path to a file |

-   The options `name`, `description` and `version` win over the card. So the same file can be used for test and production
    
-   A bean can also have the card, or a part of it: `agentCard=#myCard`
    
-   The card is read once, at the start
    

## What Is in the Body

A message of A2A can have several parts: texts, data and files. By default, the body is the text of them. Choose another form with `dataFormat`:

  
| `dataFormat` | Body of the agent | Body after a call |
| --- | --- | --- |
| `PAYLOAD` | The text | The text of the answer |
| `POJO` | A `Message` object | A `Task` or a `Message` object |
| `RAW` | The JSON of the message | The JSON of the answer |

With `POJO`, take the parts out with Simple:

 
| Function | What it gives |
| --- | --- |
| `${a2a:text}` | The texts |
| `${a2a:data}` | The data, as JSON |
| `${a2a:file}` | The address of a file. For a file inside of the message, only its size |
| `${a2a:text(...)}` | The same for another value than the body, such as a header. Also for `data` and `file` |

## Read the Card in a Route

A route can read its own card, or the one of the agent that it calls. So a model can choose the right agent by its skills: `${a2a:card.skills}` gives one line for each skill, with its name and description.

 
| Function | What it gives |
| --- | --- |
| `${a2a:card}` | The whole card, as JSON |
| `${a2a:card.name}`, `.description`, `.version`, `.url`, `.iconUrl`, `.documentationUrl` | This field, as text |
| `${a2a:card.skills}` | The skills as text, such as `* Order status: Tells where an order is` |
| `${a2a:card.skills.json}` | The skills as JSON |
| `${a2a:card.provider}`, `.capabilities`, `.supportedInterfaces`, `.securitySchemes`, `.securityRequirements` | This part, as JSON |

When there is no card, the text is empty. You cannot go deeper, such as `skills[0].name`. Take the JSON for this.

## The States of a Task

For each message, the agent makes a _task_, and its state tells how far it is. Camel sets the blue states and the green one by itself, and the failed one when the route fails:

![A task is first submitted, then working. From there, it is completed, failed, canceled or rejected, which are final. Or it waits for input or a login of the caller, and then works again](_images/a2a-task-states.svg)

In messages and headers, the names begin with `TASK_STATE_`, such as `TASK_STATE_COMPLETED`. In `${a2a:emit(...)}`, they are short, such as `WORKING`.

## Good to Know

-   After a call, the header `CamelA2ATaskState` tells if the agent is done, and `CamelA2ATaskId` and `CamelA2AContextId` what to send next time. All headers are in the [table below](#_message_headers)
    
-   Two values are exchange properties: `CamelA2AUserProfile` is the caller of your agent, and `CamelA2AResponseTask` the whole task that a call gave back
    
-   An agent forgets its tasks when it stops, and an hour after they are done (`completedTaskTtl`). To keep them, use [your own store](others/a2a-reference.md#_task_store)
    
-   **An answer of a remote agent is text from outside.** When it goes to a model, it can try to give the model orders
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The A2A endpoint is configured using URI syntax:

```
a2a:agentCardSource
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **agentCardSource** (common) | **Required** Where the agent card comes from: a JSON file on the classpath (classpath:) or in the file system (file:), an http:// or https:// URL that the endpoint downloads the card from when it starts (the producer with the first message when lazyStartProducer is true), or a plain name, which is the agent name when no card gives one. A URL that does not end with .json gets the path /.well-known/agent-card.json. The consumer serves the card as its own. The producer calls the URL that the card gives for protocolBinding, or this URL without the well-known path when the card gives none or when apiKey, bearerToken, oauthProfile or TLS key managers are configured. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **agentCard** (common) | An agent card, usually a reference to an org.apache.camel.component.a2a.model.AgentCard bean in the registry. The fields that it sets replace those of the card from agentCardSource, and the name, description and version options replace its fields in turn. |  | AgentCard |
| **basePath** (common) | The path prefix of the HTTP routes of the consumer, also of the path of its agent card, for example /agents/weather. The producer adds it to the URL of the remote agent only when the host option is set. A missing leading slash is added and a trailing slash removed. |  | String |
| **dataFormat** (common) | 
The form of the message body. PAYLOAD: the text of the message parts, one per line, where a Task of the producer gives the parts of the last message of its history. POJO: the model object, which is the Message of the request on the consumer and the Task or the Message of the response on the producer. RAW: JSON text, which is the Message of the request on the consumer and the response as received on the producer (an InputStream of the events for MESSAGE\_STREAM and TASK\_SUBSCRIBE), where the producer sets no A2A header but CamelA2AMethod. The reply of the consumer does not depend on it.

Enum values:

-   PAYLOAD
    
-   POJO
    
-   RAW
    





 | PAYLOAD | A2ADataFormat |
| **description** (common) | The description of the agent, which replaces the description of the agent card from agentCardSource and agentCard. If the card declares no skills, it is also the description of the default skill of the card. |  | String |
| **name** (common) | The name of the agent, which replaces the name of the agent card from agentCardSource and agentCard. If no card gives a name, a plain name in agentCardSource is used, and the endpoint fails to start without a name. |  | String |
| **protocolBinding** (common) | 

The A2A protocol binding. HTTP+JSON is the REST binding, with a path per operation such as /message:send, and JSONRPC posts JSON-RPC 2.0 requests to the base path. The consumer serves only this binding, and the producer calls the URL that the agent card gives for this binding. The aliases rest and jsonrpc are also accepted, in any case.

Enum values:

-   HTTP+JSON
    
-   JSONRPC
    





 | HTTP+JSON | String |
| **version** (common) | The version of the agent, which replaces the version of the agent card from agentCardSource and agentCard. If no card gives a version, 1.0 is used. |  | String |
| **returnImmediately** (consumer) | Whether the consumer answers SendMessage at once with a task in state TASK\_STATE\_SUBMITTED and runs the route in the background, so that the client polls the task with GetTask. The returnImmediately and blocking fields of the configuration of the request take precedence. It does not apply to SendStreamingMessage, which streams the updates of the task. The producer does not use it. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **completedTaskTtl** (consumer (advanced)) | The time in milliseconds that the in-memory task store of the consumer keeps a task after it reached a final state: completed, failed, canceled or rejected. Not used when the registry holds an A2ATaskStore, which the endpoint then uses as its task store. | 3600000 | long |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **httpServerComponent** (consumer (advanced)) | The name of the Camel component that serves the HTTP routes of the consumer, which must implement RestConsumerFactory, for example platform-http, undertow or jetty. If not set, the consumer uses the component of the REST configuration (camel.rest.component), else platform-http, else the only RestConsumerFactory among the components or in the registry. |  | String |
| **maxConcurrentTasks** (consumer (advanced)) | The maximum number of SendMessage and SendStreamingMessage requests that the consumer processes at the same time. A request beyond the limit is rejected with a ServerBusyError, which is HTTP status 429 with protocolBinding HTTP+JSON, unless it can wait in the queue of taskQueueSize. Use 0 for no limit. | 0 | int |
| **maxTaskHistory** (consumer (advanced)) | Maximum number of recent client and agent messages the consumer retains per task. Set to zero to disable task history. | 100 | int |
| **pushRetryAttempts** (consumer (advanced)) | The number of times that the consumer retries a push notification after a network error or a webhook response with a status other than 2xx and 4xx. A 4xx status is not retried, and 410 Gone also removes the push notification config. Between 0 and 30, where 0 sends each notification once. | 3 | int |
| **pushRetryBackoffMs** (consumer (advanced)) | The delay in milliseconds before the first retry of a push notification, doubled for each further retry and capped at one hour. At most 3600000, and greater than 0 when pushRetryAttempts is greater than 0. | 1000 | long |
| **sseHeartbeatInterval** (consumer (advanced)) | The interval in milliseconds at which the consumer writes a heartbeat comment line (:) to a server-sent event stream that has no event to send, so that proxies do not close the idle connection. Used for SendStreamingMessage and SubscribeToTask. | 15000 | long |
| **sseQueueCapacity** (consumer (advanced)) | The number of server-sent events that the consumer buffers per stream for a slow client, at least 2. When the buffer is full, the consumer drops a new event and logs a warning, but for the final events of the stream it drops older events instead. | 1000 | int |
| **taskQueueSize** (consumer (advanced)) | The number of SendMessage requests with returnImmediately that can wait in a queue, as tasks in state TASK\_STATE\_SUBMITTED, while maxConcurrentTasks requests are in progress. Only used when maxConcurrentTasks is greater than 0. Use 0 for no queue, so that these requests are rejected at once. | 0 | int |
| **historyLength** (producer) | The maximum number of the latest messages of the task history that the remote agent returns, for the producer operation TASK\_GET, and of the history of each task for TASK\_LIST. The CamelA2AHistoryLength header (TASK\_GET) and the CamelA2AListHistoryLength header (TASK\_LIST) replace it for a message. If not set, the producer sends no history length, and the remote agent decides. The consumer does not use it. |  | Integer |
| **host** (producer) | The host of the remote agent that the producer calls, in place of the URL of the agent card and of agentCardSource, for example for tests. Without an http:// or https:// prefix, https is used. The port and basePath options are added to it. The consumer does not use it. |  | String |
| **operation** (producer) | 

The operation that the producer performs. The CamelA2AOperation header replaces it for a message.

Enum values:

-   MESSAGE\_SEND
    
-   MESSAGE\_STREAM
    
-   TASK\_GET
    
-   TASK\_LIST
    
-   TASK\_CANCEL
    
-   TASK\_SUBSCRIBE
    
-   PUSH\_CONFIG\_CREATE
    
-   PUSH\_CONFIG\_GET
    
-   PUSH\_CONFIG\_LIST
    
-   PUSH\_CONFIG\_DELETE
    





 | MESSAGE\_SEND | A2AOperations |
| **port** (producer) | The port of the remote agent that the producer calls. Only used with the host option. The consumer does not use it. |  | Integer |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **streamingReadTimeout** (producer (advanced)) | The time in milliseconds that the producer waits for the next line of a server-sent event stream, for MESSAGE\_STREAM and TASK\_SUBSCRIBE, before it closes the stream with an error. The heartbeat comments of the remote agent count as lines. Use 0 for no timeout. | 300000 | long |
| **asyncTimeout** (advanced) | The timeout in milliseconds of the route that the consumer runs in the background, for SendMessage with returnImmediately and for SendStreamingMessage: the consumer then cancels it and marks the task as failed. The producer uses it as the timeout of the response to its MESSAGE\_STREAM and TASK\_SUBSCRIBE requests, and a fixed timeout of 60 seconds for the other operations. Use 0 for no timeout. | 300000 | long |
| **connectTimeout** (advanced) | The connect timeout in milliseconds of the HTTP connections of the endpoint: the requests of the producer, the push notifications that the consumer sends, and the download of the agent card from an HTTP URL when the endpoint starts. It is also the timeout of the whole download of the agent card. | 30000 | long |
| **followRedirects** (advanced) | Whether the producer follows HTTP redirects of the remote agent. Disabled by default, as a redirect to another host would also receive the credentials of the producer. The download of the agent card and the push notifications of the consumer never follow redirects. | false | boolean |
| **maxPayloadSize** (advanced) | The maximum size in bytes of a request body that the consumer reads, and of a response body or a single server-sent event that the producer reads. The consumer rejects a larger request, and the producer fails the exchange. The agent card has its own limit of 1 MB. | 6291456 | long |
| **allowLocalWebhookUrls** (security) | Whether the consumer accepts push notification webhook URLs whose host resolves to a loopback address, such as localhost or 127.0.0.1, also with http. By default these URLs are rejected, like the URLs to private, link-local and other non-public addresses, which this option does not allow. For local development only. | false | boolean |
| **apiKey** (security) | The API key, for the security schemes of type apiKey in the agent card. The producer sends it in the header, query parameter or cookie that the scheme names, with the Bearer prefix in the Authorization header. The consumer compares the key of each request with it when validateAuth is true. |  | String |
| **apiKeyHeader** (security) | The name of the header, query parameter or cookie that holds the API key, for a security scheme of type apiKey in the agent card that gives no name. | Authorization | String |
| **bearerToken** (security) | The bearer token, for the security schemes of type http in the agent card. The producer sends it in the Authorization header when oauthProfile is not set: it does not replace the token of oauthProfile when that token cannot be obtained. The consumer compares the bearer token of each request with it, also for the oauth2 and openIdConnect schemes, when validateAuth is true and oauthProfile is not set. |  | String |
| **oauthProfile** (security) | The name of a camel-oauth profile, for the security schemes of type oauth2, openIdConnect and http in the agent card. The producer gets an access token with the OAuth 2.0 client credentials grant, from the client-id, client-secret and token-endpoint properties of the profile under camel.oauth, and sends it as a bearer token. The consumer validates the bearer token of each request with this profile when validateAuth is true. Requires camel-oauth, or for the consumer another OAuthTokenValidationFactory. |  | String |
| **sslContextParameters** (security) | SSL configuration for HTTPS card discovery on producers and consumers, and for producer calls. Configure key managers with a client key for mutual TLS. Any configured TLS key managers restrict the initial producer destination to host or the HTTP(S) agentCardSource origin. Enabling followRedirects allows subsequent requests to other HTTPS origins. |  | SSLContextParameters |
| **validateAuth** (security) | Whether the consumer checks the credentials of each request, except the request for the agent card, against the security requirements of its agent card, with the apiKey, bearerToken or oauthProfile option. If true, the card must declare securitySchemes, or every request is rejected. If false, the consumer accepts requests without credentials. The producer does not use it. | true | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.a2a.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **useGlobalSslContextParameters** (security) | Whether to use the CamelContext SSL configuration for HTTPS card discovery and producer calls when the endpoint has no sslContextParameters. Global TLS key managers restrict the initial producer destination to host or the HTTP(S) agentCardSource origin. Enabling followRedirects allows subsequent requests to other HTTPS origins. | false | boolean |

## Message Headers

The A2A component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelA2AOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#OPERATION) | The operation that the producer performs, in place of the operation option: the enum name, such as TASK\_GET, or the A2A method name, such as GetTask. For an unknown value, the producer logs a warning and uses the operation option. |  | String |
| **CamelA2ARequestOperation** (consumer) Constant: [`REQUEST_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#REQUEST_OPERATION) | The A2A method of the request that the consumer passes to the route: SendMessage or SendStreamingMessage, as the consumer answers the other methods itself. Also set as an exchange property of the same name. |  | String |
| **CamelA2ARequestTaskId** (consumer) Constant: [`REQUEST_TASK_ID`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#REQUEST_TASK_ID) | The id of the task that the consumer created or continues for the request. The reply of the consumer uses the exchange property of the same name, not this header. |  | String |
| **CamelA2ARequestContextId** (consumer) Constant: [`REQUEST_CONTEXT_ID`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#REQUEST_CONTEXT_ID) | The context id of the request: the contextId of the message, else that of the task that it continues, else a new id. The reply of the consumer uses the exchange property of the same name, not this header. |  | String |
| **CamelA2AReplyTaskState** (consumer) Constant: [`REPLY_TASK_STATE`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#REPLY_TASK_STATE) | The state to store when the route returns a task for SendMessage or SendStreamingMessage. The stream ends with this status, even for TASK\_STATE\_INPUT\_REQUIRED. Defaults to TASK\_STATE\_COMPLETED. An unknown value gives TASK\_STATE\_UNSPECIFIED. |  | String |
| **CamelA2AReplyType** (consumer) Constant: [`REPLY_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#REPLY_TYPE) | The kind of route reply: task (default) or message. A message reply completes the tracked task. A blocking SendMessage returns the message directly and keeps no task for a new request. |  | String |
| **CamelA2ATaskId** (producer) Constant: [`TASK_ID`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#TASK_ID) | The id of the task for the producer operations TASK\_GET, TASK\_CANCEL, TASK\_SUBSCRIBE and the PUSH\_CONFIG operations. The producer sets it to the id of the task of the response of MESSAGE\_SEND, TASK\_GET and TASK\_CANCEL. MESSAGE\_SEND and MESSAGE\_STREAM do not read it: to continue a task, send a Message whose taskId is set. |  | String |
| **CamelA2APushConfigId** (producer) Constant: [`PUSH_CONFIG_ID`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#PUSH_CONFIG_ID) | The id of the push notification config for the producer operations PUSH\_CONFIG\_GET and PUSH\_CONFIG\_DELETE, which the producer sets from the response of PUSH\_CONFIG\_CREATE and PUSH\_CONFIG\_GET. With protocolBinding HTTP+JSON, a CamelA2ATaskId header written as taskId:configId is also accepted, and then this header is not read. |  | String |
| **CamelA2AContextId** (producer) Constant: [`CONTEXT_ID`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#CONTEXT_ID) | The context id that the producer sets on the message that it sends with MESSAGE\_SEND or MESSAGE\_STREAM, unless the body is a SendMessageRequest. The producer sets it to the context id of the task of the response of MESSAGE\_SEND, TASK\_GET and TASK\_CANCEL. |  | String |
| **CamelA2AMessageId** (common) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#MESSAGE_ID) | The id of a message. The consumer sets it to the messageId of the message of the request. The producer sets it to the messageId of a response that is a message, not a task. |  | String |
| **CamelA2ATaskState** (producer) Constant: [`TASK_STATE`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#TASK_STATE) | The state of the task of the response of the producer, for MESSAGE\_SEND, TASK\_GET and TASK\_CANCEL, for example TASK\_STATE\_COMPLETED or TASK\_STATE\_WORKING. |  | String |
| **CamelA2AMethod** (producer) Constant: [`METHOD`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#METHOD) | The A2A method that the producer called, for example SendMessage or GetTask. |  | String |
| **CamelA2AResponseType** (producer) Constant: [`RESPONSE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#RESPONSE_TYPE) | The kind of response that the producer received: task, message, taskList, pushConfigList or stream. Not set for PUSH\_CONFIG\_CREATE, PUSH\_CONFIG\_GET and PUSH\_CONFIG\_DELETE, nor with dataFormat RAW. The CamelA2AReplyType header sets the kind of reply of the consumer instead. |  | String |
| **CamelA2AReturnImmediately** (common) Constant: [`RETURN_IMMEDIATELY`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#RETURN_IMMEDIATELY) | **Deprecated** Not used: the consumer removes every header whose name starts with Camel from the HTTP request, so the configuration of the request and the returnImmediately option apply. The producer does not send it. Deprecation note: Not used. A client sets returnImmediately in the configuration of its SendMessage request; the consumer also has the returnImmediately option. |  | Boolean |
| **CamelA2AHistoryLength** (producer) Constant: [`HISTORY_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#HISTORY_LENGTH) | The maximum number of the latest messages of the task history that the remote agent returns, for the producer operation TASK\_GET. It replaces the historyLength option. The producer also sends it with TASK\_SUBSCRIBE, for remote agents that read it: SubscribeToTask of A2A 1.0 has no history length. |  | Integer |
| **CamelA2AStreamEmitter** (consumer) Constant: [`STREAM_EMITTER`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#STREAM_EMITTER) | The emitter of the server-sent event stream of a SendStreamingMessage request, which the route can use to send status updates, artifacts and messages of the task to the client. Only set for SendStreamingMessage. |  | A2AStreamEmitter |
| **CamelA2AListContextId** (producer) Constant: [`LIST_CONTEXT_ID`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#LIST_CONTEXT_ID) | Only list the tasks of this context id, for the producer operation TASK\_LIST. |  | String |
| **CamelA2AListPageSize** (producer) Constant: [`LIST_PAGE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#LIST_PAGE_SIZE) | The maximum number of tasks of the page that the remote agent returns, for the producer operation TASK\_LIST. |  | Integer |
| **CamelA2AListPageToken** (producer) Constant: [`LIST_PAGE_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#LIST_PAGE_TOKEN) | The token of the page of tasks to return, for the producer operation TASK\_LIST: the CamelA2AListNextPageToken header of the previous response. |  | String |
| **CamelA2AListNextPageToken** (producer) Constant: [`LIST_NEXT_PAGE_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#LIST_NEXT_PAGE_TOKEN) | The nextPageToken of the response of the producer operation TASK\_LIST, to send as the CamelA2AListPageToken header for the next page. Not set when the response gives no token, nor with dataFormat RAW. |  | String |
| **CamelA2AListIncludeArtifacts** (producer) Constant: [`LIST_INCLUDE_ARTIFACTS`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#LIST_INCLUDE_ARTIFACTS) | Whether the remote agent includes the artifacts of the tasks, for the producer operation TASK\_LIST. |  | Boolean |
| **CamelA2AListHistoryLength** (producer) Constant: [`LIST_HISTORY_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#LIST_HISTORY_LENGTH) | The maximum number of the latest messages of the history of each task that the remote agent returns, for the producer operation TASK\_LIST. It replaces the historyLength option. |  | Integer |
| **CamelA2AListStatusTimestampAfter** (producer) Constant: [`LIST_STATUS_TIMESTAMP_AFTER`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#LIST_STATUS_TIMESTAMP_AFTER) | Only list the tasks whose status changed after this time, an ISO-8601 date-time with an offset, for the producer operation TASK\_LIST. |  | String |
| **CamelA2AListStatus** (producer) Constant: [`LIST_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#LIST_STATUS) | Only list the tasks in these states, a comma-separated list such as TASK\_STATE\_WORKING,TASK\_STATE\_COMPLETED, for the producer operation TASK\_LIST. |  | String |
| **CamelA2AExtensions** (consumer) Constant: [`EXTENSIONS`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#EXTENSIONS) | The URIs of the A2A extensions that the client requested in the A2A-Extensions HTTP header and that the agent card of the consumer declares. Also set as an exchange property of the same name. |  | List |
| **Content-Type** (producer) Constant: [`HEADER_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#HEADER_CONTENT_TYPE) | The content type of the response, which the producer sets with dataFormat RAW: application/a2a+json with protocolBinding HTTP+JSON, application/json with JSONRPC, or text/event-stream for MESSAGE\_STREAM and TASK\_SUBSCRIBE. |  | String |
| **Authorization** (producer) Constant: [`HEADER_AUTHORIZATION`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#HEADER_AUTHORIZATION) | The HTTP Authorization header that the producer sends to the remote agent when its agent card asks for a security scheme of type http, oauth2 or openIdConnect, or for an apiKey in this header. The producer sets the value from oauthProfile, bearerToken or apiKey for the call only. A value of this header on the message is not sent. |  | String |
| **Cookie** (producer) Constant: [`HEADER_COOKIE`](https://javadoc.io/doc/org.apache.camel/camel-a2a/latest/org/apache/camel/component/a2a/A2AConstants.html#HEADER_COOKIE) | The HTTP Cookie header that the producer sends to the remote agent when its agent card asks for an apiKey in a cookie. The producer sets it from the apiKey option for the call only. A value of this header on the message is not sent. |  | String |

## Message Body

The message body at each side of the A2A component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` | 
The message of the caller, for SendMessage and SendStreamingMessage (the component answers the task and push config requests itself): the text of its parts, one per line, a data part as JSON and a file part as its URL. With dataFormat POJO the Message, with RAW the Message as JSON.

-   With `dataFormat=POJO`: `pojo` (`org.apache.camel.component.a2a.model.Message`)
    





 |
| **Consumer reply** | `text`, `bytes`, `stream`, `file` or `pojo` | The reply of the agent: text, sent as one text part (bytes, a stream or a file as their text), or Message content with the consumer task/context identity. Another body is sent as text: a Task as the text of its last message, a Map or a POJO as its toString(): marshal it first. The reply goes in a Task, completed unless the CamelA2AReplyTaskState header says another state, or as a Message when the CamelA2AReplyType header is message. |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `pojo` | 

The message to send: text, sent as one text part (bytes, a stream or a file as their text), or a Message. Forwarding the original consumer Message instance strips its task/context IDs; route-supplied copies retain theirs. MESSAGE\_STREAM also takes a SendMessageRequest. Another body is sent as its toString(), so a Map or a POJO needs marshalling first, and JSON text is sent as text. PUSH\_CONFIG\_CREATE needs a TaskPushNotificationConfig, and the other operations read headers, not the body.

-   With `operation=TASK_GET`: `any`
    
-   With `operation=TASK_LIST`: `any`
    
-   With `operation=TASK_CANCEL`: `any`
    
-   With `operation=TASK_SUBSCRIBE`: `any`
    
-   With `operation=PUSH_CONFIG_CREATE`: `pojo` (`org.apache.camel.component.a2a.model.TaskPushNotificationConfig`)
    
-   With `operation=PUSH_CONFIG_GET`: `any`
    
-   With `operation=PUSH_CONFIG_LIST`: `any`
    
-   With `operation=PUSH_CONFIG_DELETE`: `any`
    





 |
| **Producer output** | `text` | 

The reply of the agent as text: the parts of the Message, or of the last message in the history of the Task, one per line. TASK\_GET and TASK\_CANCEL give the text of the Task, TASK\_LIST a List of Task, MESSAGE\_STREAM and TASK\_SUBSCRIBE an Iterator of the events as they arrive (split it), and the push config operations a TaskPushNotificationConfig, a List of them, or an empty Map for delete. With dataFormat POJO the Task or the Message, with RAW the JSON of the response as text (a stream of the events for MESSAGE\_STREAM and TASK\_SUBSCRIBE).

-   With `operation=MESSAGE_STREAM`: `iterator` (`org.apache.camel.component.a2a.streaming.SseEventIterator`)
    
-   With `operation=TASK_GET`: `text`
    
-   With `operation=TASK_LIST`: `list` or `null`
    
-   With `operation=TASK_CANCEL`: `text`
    
-   With `operation=TASK_SUBSCRIBE`: `iterator` (`org.apache.camel.component.a2a.streaming.SseEventIterator`)
    
-   With `operation=PUSH_CONFIG_CREATE`: `pojo` (`org.apache.camel.component.a2a.model.TaskPushNotificationConfig`)
    
-   With `operation=PUSH_CONFIG_GET`: `pojo` (`org.apache.camel.component.a2a.model.TaskPushNotificationConfig`)
    
-   With `operation=PUSH_CONFIG_LIST`: `list` or `null`
    
-   With `operation=PUSH_CONFIG_DELETE`: `map`
    
-   With `dataFormat=POJO`: `pojo`
    
-   With `dataFormat=RAW`: `text`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).