# Vert.x WebSocket

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The [Vert.x](http://vertx.io/) WebSocket component provides WebSocket capabilities as a WebSocket server, or as a client to connect to an existing WebSocket.

-   **Category**: HTTP, Networking
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/vertx-websocket.md), [Quarkus](../../camel-quarkus/next/reference/extensions/vertx-websocket.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-vertx-websocket</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-vertx-websocket-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-vertx-websocket</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-vertx-websocket` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
vertx-websocket://hostname[:port][/resourceUri][?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (26) | [Component Options](#_generated_component) (12) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Usage

The following example shows how to expose a WebSocket on [http://localhost:8080/echo](http://localhost:8080/echo) and returns an '_echo_' response back to the same channel:

**Java**

```java
from("vertx-websocket:localhost:8080/echo")
    .transform().simple("Echo: ${body}")
    .to("vertx-websocket:localhost:8080/echo");
```

**XML**

```xml
<route>
  <from uri="vertx-websocket:localhost:8080/echo"/>
  <transform>
    <simple>Echo: ${body}</simple>
  </transform>
  <to uri="vertx-websocket:localhost:8080/echo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: vertx-websocket:localhost:8080/echo
      steps:
        - transform:
            expression:
              simple:
                expression: "Echo: ${body}"
        - to:
            uri: vertx-websocket:localhost:8080/echo
```

It’s also possible to configure the consumer to connect as a WebSocket client on a remote address with the `consumeAsClient` option:

**Java**

```java
from("vertx-websocket:my.websocket.com:8080/chat?consumeAsClient=true")
    .log("Got WebSocket message ${body}");
```

**XML**

```xml
<route>
  <from uri="vertx-websocket:my.websocket.com:8080/chat?consumeAsClient=true"/>
  <log message="Got WebSocket message ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: vertx-websocket:my.websocket.com:8080/chat
      parameters:
        consumeAsClient: true
      steps:
        - log:
            message: "Got WebSocket message ${body}"
```

The client consumer routes the messages of its WebSocket one after the other, in the order they are received. To route them in parallel, on the threads of the Vert.x worker pool and in any order, set `parallelProcessing=true`.

Some servers only send messages to a client that asked for them, such as a feed that needs a subscribe request. Set `connectMessage` to the text to send each time the consumer connects: when it starts and after each reconnect.

```yaml
- route:
    from:
      uri: vertx-websocket:my.websocket.com:8080/feed
      parameters:
        consumeAsClient: true
        connectMessage: '{"op":"subscribe","channel":"prices"}'
      steps:
        - log:
            message: "Got WebSocket message ${body}"
```

The query parameters of the URI that are not options of the component are sent to the remote server. Like any endpoint URI, Camel decodes the URI before the component reads it, so write a value that contains `+`, `&` or `%` (such as a token or a signature) as a raw value, for example `token=RAW(a+b/c=)`. It then reaches the server as written. See [raw values](../../manual/endpoint.md#_configuring_parameter_values_using_raw_values_such_as_passwords).

### Connecting to a remote WebSocket server

The producer and a consumer with `consumeAsClient=true` are WebSocket clients. They connect to the server at the host, port and path of the URI. Use them in place of the `camel-ahc-ws` component, which is no longer part of Camel.

-   Start the address with `wss:` to connect with TLS, such as `vertx-websocket:wss://example.com/chat`. Without a port, the client connects to port 443 with TLS, and to port 80 without TLS. See [SSL](#_ssl) for the certificates.
    
-   Add HTTP headers to the handshake request with options that have the `handshake.` prefix. `handshake.Authorization=RAW(Bearer {{api.token}})` sends an `Authorization` header with the token of the `api.token` property.
    
-   When a consumer loses its connection, it reconnects. `reconnectInitialDelay` is the delay before the first attempt, `reconnectInterval` the time between the attempts (1000 milliseconds by default), and `maxReconnectAttempts` the limit (no limit by default).
    

**Java**

```java
from("vertx-websocket:wss://example.com/feed?consumeAsClient=true&reconnectInterval=5000"
        + "&handshake.Authorization=RAW(Bearer {{api.token}})")
    .log("Got WebSocket message ${body}");

from("direct:send")
    .to("vertx-websocket:wss://example.com/chat?handshake.Authorization=RAW(Bearer {{api.token}})");
```

**XML**

```xml
<routes>
  <route>
    <from uri="vertx-websocket:wss://example.com/feed?consumeAsClient=true&amp;reconnectInterval=5000&amp;handshake.Authorization=RAW(Bearer {{api.token}})"/>
    <log message="Got WebSocket message ${body}"/>
  </route>
  <route>
    <from uri="direct:send"/>
    <to uri="vertx-websocket:wss://example.com/chat?handshake.Authorization=RAW(Bearer {{api.token}})"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: vertx-websocket:wss://example.com/feed
      parameters:
        consumeAsClient: true
        reconnectInterval: 5000
        handshake.Authorization: "RAW(Bearer {{api.token}})"
      steps:
        - log:
            message: "Got WebSocket message ${body}"
- route:
    from:
      uri: direct:send
      steps:
        - to:
            uri: vertx-websocket:wss://example.com/chat
            parameters:
              handshake.Authorization: "RAW(Bearer {{api.token}})"
```

### Path & query parameters

The WebSocket server consumer supports the configuration of parameterized paths. The path parameter value will be set as a Camel exchange header:

**Java**

```java
from("vertx-websocket:localhost:8080/chat/{user}")
    .log("New message from ${header.user} >>> ${body}")
```

**XML**

```xml
<route>
  <from uri="vertx-websocket:localhost:8080/chat/{user}"/>
  <log message="New message from ${header.user} >>> ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: vertx-websocket:localhost:8080/chat/{user}
      steps:
        - log:
            message: "New message from ${header.user} >>> ${body}"
```

Similarly, you can retrieve any query parameter values used by the WebSocket client to connect to the server endpoint:

**Java**

```java
from("direct:sendChatMessage")
    .to("vertx-websocket:localhost:8080/chat/camel?role=admin");

from("vertx-websocket:localhost:8080/chat/{user}")
    .log("New message from ${header.user} (${header.role}) >>> ${body}")
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:sendChatMessage"/>
    <to uri="vertx-websocket:localhost:8080/chat/camel?role=admin"/>
  </route>
  <route>
    <from uri="vertx-websocket:localhost:8080/chat/{user}"/>
    <log message="New message from ${header.user} (${header.role}) >>> ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:sendChatMessage
      steps:
        - to:
            uri: vertx-websocket:localhost:8080/chat/camel
            parameters:
              role: admin
- route:
    from:
      uri: vertx-websocket:localhost:8080/chat/{user}
      steps:
        - log:
            message: "New message from ${header.user} (${header.role}) >>> ${body}"
```

A message the producer sends completes on a Vert.x event loop thread. The route then continues on a thread of the Vert.x worker pool, so a step after the producer may block (such as an HTTP call, or another `vertx-websocket` producer that connects to a server) without stalling the WebSocket I/O of that event loop.

### Sending messages to peers connected to the vertx-websocket server consumer

> **Note**
> This section only applies when producing messages to a WebSocket hosted by the camel-vertx-websocket consumer. It is not relevant when producing messages to an externally hosted WebSocket.

To send a message to all peers connected to a WebSocket hosted by the vertx-websocket server consumer, use the `sendToAll=true` endpoint option, or the `CamelVertxWebsocket.sendToAll` header.

**Java**

```java
from("vertx-websocket:localhost:8080/chat")
    .log("Got WebSocket message ${body}");

from("direct:broadcastMessage")
    .setBody().constant("This is a broadcast message!")
    .to("vertx-websocket:localhost:8080/chat?sendToAll=true");
```

**XML**

```xml
<routes>
  <route>
    <from uri="vertx-websocket:localhost:8080/chat"/>
    <log message="Got WebSocket message ${body}"/>
  </route>
  <route>
    <from uri="direct:broadcastMessage"/>
    <setBody>
      <constant>This is a broadcast message!</constant>
    </setBody>
    <to uri="vertx-websocket:localhost:8080/chat?sendToAll=true"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: vertx-websocket:localhost:8080/chat
      steps:
        - log:
            message: "Got WebSocket message ${body}"
- route:
    from:
      uri: direct:broadcastMessage
      steps:
        - setBody:
            expression:
              constant:
                expression: "This is a broadcast message!"
        - to:
            uri: vertx-websocket:localhost:8080/chat
            parameters:
              sendToAll: true
```

Alternatively, you can send messages to specific peers by using the `CamelVertxWebsocket.connectionKey` header. Multiple peers can be specified as a comma separated list.

The value of the `connectionKey` can be determined whenever a peer triggers an event on the vertx-websocket consumer, where a unique key identifying the peer will be propagated via the `CamelVertxWebsocket.connectionKey` header.

If none of the peers with these keys is connected, for example because the peer has disconnected before a delayed reply, the message is not sent, and a WARN is logged. The header is only used when a vertx-websocket consumer serves the host name and port of the producer. Otherwise the producer ignores it and connects as a WebSocket client, so a route can forward the messages of a vertx-websocket consumer to an external WebSocket server.

**Java**

```java
from("vertx-websocket:localhost:8080/chat")
    .log("Got WebSocket message ${body}");

from("direct:broadcastMessage")
    .setBody().constant("This is a broadcast message!")
    .setHeader("CamelVertxWebsocket.connectionKey").constant("key-1,key-2,key-3")
    .to("vertx-websocket:localhost:8080/chat");
```

**XML**

```xml
<routes>
  <route>
    <from uri="vertx-websocket:localhost:8080/chat"/>
    <log message="Got WebSocket message ${body}"/>
  </route>
  <route>
    <from uri="direct:broadcastMessage"/>
    <setBody>
      <constant>This is a broadcast message!</constant>
    </setBody>
    <setHeader name="CamelVertxWebsocket.connectionKey">
      <constant>key-1,key-2,key-3</constant>
    </setHeader>
    <to uri="vertx-websocket:localhost:8080/chat"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: vertx-websocket:localhost:8080/chat
      steps:
        - log:
            message: "Got WebSocket message ${body}"
- route:
    from:
      uri: direct:broadcastMessage
      steps:
        - setBody:
            expression:
              constant:
                expression: "This is a broadcast message!"
        - setHeader:
            name: CamelVertxWebsocket.connectionKey
            expression:
              constant:
                expression: "key-1,key-2,key-3"
        - to:
            uri: vertx-websocket:localhost:8080/chat
```

### SSL

By default, the `ws://` protocol is used. A producer, or a consumer with `consumeAsClient=true`, connects with TLS when the address starts with `wss:`. It then trusts the server certificates that the JVM trusts by default, and needs no other setting. Set the `sslContextParameters` URI parameter, with the [Camel JSSE Configuration Utility](../../manual/camel-configuration-utilities.md), to use your own key or trust material. A client with `sslContextParameters` always connects with TLS.

A server consumer serves `wss://` only when `sslContextParameters` is set, with the key material of the server.

All consumers on the same host and port are served by one HTTP server, so they must use the same `sslContextParameters` instance. A consumer whose `sslContextParameters` differ from those of the consumers already started on its host and port fails to start.

Vert.x creates its own TLS engine from the `sslContextParameters`: the key and trust managers, the client authentication, the cipher suites, the protocols and the named groups (including the post-quantum preference of `SSLContextParameters`) are applied. Vert.x has no setting for the signature schemes, which are not applied, and a `WARN` is logged when they are configured.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Vert.x WebSocket endpoint is configured using URI syntax:

```
vertx-websocket:host:port/path
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | **Required** The host name or IP address. The server consumer binds its HTTP server to it, and the producer and a consumer with consumeAsClient=true connect to it. If the URI has no host, the defaultHost option of the component is used. |  | String |
| **port** (common) | The port number. The server consumer binds its HTTP server to it, and with 0 to a free port that the operating system picks. The producer and a consumer with consumeAsClient=true connect to it, and with 0 to port 80, or to port 443 when the connection uses TLS. If the URI has no port, the defaultPort option of the component is used. |  | int |
| **path** (common) | The path of the WebSocket. The server consumer accepts WebSocket connections on it: the path can hold parameters such as /chat/{user}, whose values the consumer sets as headers, and can end with \* to accept each path that starts with it. The producer and a consumer with consumeAsClient=true connect to it. If the URI has no path, / is used. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clientSubProtocols** (common) | A comma-separated list of the WebSocket subprotocols that the producer and a consumer with consumeAsClient=true request in the Sec-WebSocket-Protocol header of the handshake request. |  | String |
| **clientOptions** (common (advanced)) | The Vert.x WebSocketClientOptions of the WebSocket client that the producer and a consumer with consumeAsClient=true connect with. Its connect timeout also limits how long they wait for the handshake to complete. When sslContextParameters is set, its TLS settings are applied on top of these options. |  | WebSocketClientOptions |
| **allowedOriginPattern** (consumer) | A regular expression for the Origin header of the WebSocket handshake requests that the server consumer accepts. A handshake request whose Origin header does not match is rejected with status 403. If not set, the server consumer does not check the Origin header. |  | String |
| **connectMessage** (consumer) | When consumeAsClient is set to true, a text message to send to the server each time the consumer connects: when it starts and after each reconnect. For example a subscribe request, for a server that only sends messages to a client that asked for them. |  | String |
| **consumeAsClient** (consumer) | Whether the consumer connects as a WebSocket client to the server at the host, port and path, instead of starting a WebSocket server, and routes each text or binary message that the server sends. The consumer fails to start if it cannot connect. When the connection is lost later, it reconnects as set by reconnectInitialDelay, reconnectInterval and maxReconnectAttempts. | false | boolean |
| **fireWebSocketConnectionEvents** (consumer) | Whether the server consumer also routes an exchange when a peer connects, with the event OPEN and the Vert.x ServerWebSocket as body, and when a peer disconnects, with the event CLOSE and no body. The CamelVertxWebsocket.event header holds the event. A consumer with consumeAsClient=true does not use it. | false | boolean |
| **maxReconnectAttempts** (consumer) | The maximum number of failed reconnect attempts of a consumer with consumeAsClient=true, counted again for each loss of the connection. When they are used up, the consumer logs a warning and stays started without a connection. With the default 0, the consumer tries to reconnect without limit. | 0 | int |
| **reconnectInitialDelay** (consumer) | The delay in milliseconds from the loss of the connection to the first reconnect attempt, for a consumer with consumeAsClient=true. With the default 0, the first attempt is made at once. | 0 | int |
| **reconnectInterval** (consumer) | The interval in milliseconds between the reconnect attempts of a consumer with consumeAsClient=true. When an attempt is still running at the end of an interval, no other attempt starts until it ends. | 1000 | int |
| **synchronous** (consumer) | Whether the consumer routes each message synchronously. When true, the route runs on a thread of the Vert.x worker pool, which waits until the route is complete, so the size of the worker pool limits how many messages are routed at the same time. When false, the route starts on a worker thread with the asynchronous routing engine, and the worker thread is free as soon as the route continues on another thread (such as an asynchronous producer), so the worker pool no longer limits the messages in flight. Keep it false for a route that calls an asynchronous producer using the same Vert.x (such as vertx-http): with true, such messages can occupy every worker thread while their producers need a worker thread to complete, and then no message completes. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **parallelProcessing** (consumer (advanced)) | When consumeAsClient is set to true, whether the received messages are routed in parallel, on the threads of the Vert.x worker pool, in any order. By default (false), the messages of the WebSocket are routed one after the other, in the order they are received. | false | boolean |
| **router** (consumer (advanced)) | The Vert.x Router of the HTTP server of the server consumer, for example to serve other HTTP routes on the same server. All consumers on the same host and port share one HTTP server, which uses the router of the consumer that starts first. If not set, the router option of the component is used. |  | Router |
| **serverOptions** (consumer (advanced)) | The Vert.x HttpServerOptions of the HTTP server of the server consumer. All consumers on the same host and port share one HTTP server, which uses the options of the consumer that starts first. The server listens on the host and port of the endpoint, not on those of the options. |  | HttpServerOptions |
| **sendToAll** (producer) | Whether the producer sends each message to all the peers that are connected on the path of the endpoint to a server consumer of this component with the same host name and port, instead of to a remote WebSocket server. If no peer is connected, the message is not sent. The CamelVertxWebsocket.sendToAll header replaces this option for a message. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **headerFilterStrategy** (advanced) | To use a custom HeaderFilterStrategy to filter the query and path parameters of the WebSocket handshake request, which the server consumer sets as headers of each exchange. The producer does not use it. |  | HeaderFilterStrategy |
| **allowOriginHeader** (security) | Whether the producer and a consumer with consumeAsClient=true add an Origin header, derived from the host and port of the server, to the WebSocket handshake request. Set it to false for a server that rejects handshake requests with an Origin header. Not used when originHeaderUrl is set, as that Origin is always sent. | true | boolean |
| **handshakeHeaders** (security) | The HTTP headers to add to the WebSocket handshake request that the producer and a consumer with consumeAsClient=true send, such as handshake.X-Tenant=acme for an X-Tenant header. The server consumer does not use them. This is a multi-value option with prefix: handshake. |  | Map |
| **originHeaderUrl** (security) | The value of the Origin header of the WebSocket handshake request that the producer and a consumer with consumeAsClient=true send, such as [https://example.com](https://example.com). It is sent even when allowOriginHeader is false. If not set, the Origin is derived from the host and port of the server, unless allowOriginHeader is false. |  | String |
| **sslContextParameters** (security) | The TLS configuration as org.apache.camel.support.jsse.SSLContextParameters. The server consumer accepts wss connections with it, and all consumers on the same host and port must use the same instance or none, otherwise the consumer fails to start. The producer and a consumer with consumeAsClient=true connect with TLS using it. If not set and the useGlobalSslContextParameters option of the component is true, the global SSL context parameters are used. |  | SSLContextParameters |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.vertx-websocket.`

All 12 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **synchronous** (consumer) | Whether the consumers route each message synchronously, as the default for the endpoints of this component. See the synchronous endpoint option. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **defaultHost** (advanced) | The host of an endpoint whose URI has no host, such as vertx-websocket:/chat. The default 0.0.0.0 makes the server consumer bind to all network interfaces. | 0.0.0.0 | String |
| **defaultPort** (advanced) | The port of an endpoint whose URI has no port. With the default 0, the server consumer binds to a free port that the operating system picks, and the producer and a consumer with consumeAsClient=true connect to port 80, or to port 443 with TLS. | 0 | int |
| **router** (advanced) | The Vert.x Router that the HTTP servers of the server consumers use, unless the router option of the endpoint is set. The one router serves the HTTP servers of all hosts and ports. If not set, the Router bean of the registry is used when there is exactly one, and otherwise each HTTP server gets a new router. |  | Router |
| **vertx** (advanced) | To use an existing Vert.x instance instead of creating a new one. If not set, the component uses the Vertx bean of the registry when there is exactly one, and otherwise creates its own instance, which it closes when it stops. |  | Vertx |
| **vertxOptions** (advanced) | The VertxOptions of the Vert.x instance that the component creates. Not used when the component uses an existing Vert.x instance, from the vertx option or a Vertx bean of the registry. |  | VertxOptions |
| **allowOriginHeader** (security) | Whether the producer and a consumer with consumeAsClient=true add an Origin header to the WebSocket handshake request, as the default for the endpoints of this component. See the allowOriginHeader endpoint option. | true | boolean |
| **originHeaderUrl** (security) | The value of the Origin header of the WebSocket handshake request, as the default for the endpoints of this component. See the originHeaderUrl endpoint option. |  | String |
| **useGlobalSslContextParameters** (security) | Whether to use the global SSL context parameters of the CamelContext for each endpoint that the component creates and that has no sslContextParameters. See the sslContextParameters endpoint option. | false | boolean |

## Message Headers

The Vert.x WebSocket component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelVertxWebsocket.connectionKey** (common) Constant: [`CONNECTION_KEY`](https://javadoc.io/doc/org.apache.camel/camel-vertx-websocket/latest/org/apache/camel/component/vertx/websocket/VertxWebsocketConstants.html#CONNECTION_KEY) | The key of a peer connected to the server consumer. The server consumer sets it to the key of the peer that the exchange comes from, a key that it creates when the peer connects. The producer sends the message to the peer with this key, or to each peer of a comma-separated list of keys, among the peers that are connected on its path to a server consumer of this component with the same host name and port. If none of these peers is connected, the message is not sent. When no server consumer of this component serves the host name and port, the producer does not use this header, and connects as a WebSocket client. |  | String |
| **CamelVertxWebsocket.sendToAll** (producer) Constant: [`SEND_TO_ALL`](https://javadoc.io/doc/org.apache.camel/camel-vertx-websocket/latest/org/apache/camel/component/vertx/websocket/VertxWebsocketConstants.html#SEND_TO_ALL) | Whether the producer sends the message to all the peers that are connected on its path to a server consumer of this component with the same host name and port. Replaces the sendToAll option of the endpoint for this message. |  | boolean |
| **CamelVertxWebsocket.remoteAddress** (consumer) Constant: [`REMOTE_ADDRESS`](https://javadoc.io/doc/org.apache.camel/camel-vertx-websocket/latest/org/apache/camel/component/vertx/websocket/VertxWebsocketConstants.html#REMOTE_ADDRESS) | The address of the peer that the exchange comes from, as a Vert.x SocketAddress with its host and port. Set by the server consumer. |  | SocketAddress |
| **CamelVertxWebsocket.event** (consumer) Constant: [`EVENT`](https://javadoc.io/doc/org.apache.camel/camel-vertx-websocket/latest/org/apache/camel/component/vertx/websocket/VertxWebsocketConstants.html#EVENT) | 
The event that the exchange comes from: MESSAGE for a received message, and OPEN or CLOSE for a peer that connects or disconnects when fireWebSocketConnectionEvents is true. Set by the server consumer. An exchange with the event ERROR goes to the exception handler of the consumer instead of the route.

Enum values:

-   CLOSE
    
-   ERROR
    
-   MESSAGE
    
-   OPEN
    





 |  | VertxWebsocketEvent |

## Message Body

The message body at each side of the Vert.x WebSocket component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` or `bytes` | 
The message received: a String for a text frame, a byte array for a binary frame. With fireWebSocketConnectionEvents=true, the OPEN event has the Vert.x ServerWebSocket as body and the CLOSE event no body: the CamelVertxWebsocket.event header tells them apart.

-   With `fireWebSocketConnectionEvents=true`: `text`, `bytes`, `pojo` or `null`
    





 |
| **Producer input** | `null`, `text`, `bytes`, `stream` or `file` | A String is sent as a text frame and a byte array as a binary frame; any other body is converted to a String and sent as a text frame, so a stream with binary content must be converted to bytes first, and a Map or a POJO is sent as its toString: marshal it first. No body sends nothing. |
| **Producer output** | `unchanged` | 

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).