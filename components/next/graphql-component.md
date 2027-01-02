# GraphQL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The GraphQL producer sends queries and mutations through the [HTTP](http-component.md) component, which uses Apache HttpClient 5. The consumer receives subscription events over a WebSocket using the `graphql-transport-ws` subprotocol.

-   **Category**: API
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/graphql.md), [Quarkus](../../camel-quarkus/next/reference/extensions/graphql.md) (JVM and native)
-   **Secrets**: [`accessToken`](#_endpoint_query_option_accessToken), [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-graphql</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-graphql-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-graphql</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-graphql` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (23) | [Component Options](#_generated_component) (6) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Connect and log in

Configure authentication on the endpoint. The HTTP producer accepts an access token or a user name and password. The subscription consumer sends `accessToken` in the WebSocket handshake. Use `wss` to protect the token in transit.

The following HTTP example reads the token from `application.properties`.

```properties
graphql.token = {{env:GRAPHQL_TOKEN}}
```

**Java**

```java
from("direct:books")
    .to("graphql:https://api.example.com/graphql?accessToken=RAW({{graphql.token}})&query={ books { id } }");
```

**XML**

```xml
<route>
    <from uri="direct:books"/>
    <to uri="graphql:https://api.example.com/graphql?accessToken=RAW({{graphql.token}})&amp;query={ books { id } }"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:books
      steps:
        - to:
            uri: graphql:https://api.example.com/graphql
            parameters:
              accessToken: "{{graphql.token}}"
              query: "{ books { id } }"
```

For a user name and password, set `username` and `password` in place of `accessToken`. They are sent only after the server has asked for them, so the server sees each request twice.

If the HTTP server rejects the credentials, the request fails with `HTTP operation failed ... with statusCode: 401`.

> **Note**
> Write a space between the braces at the end of the query, as here. When the endpoint also has a property placeholder, Camel takes `}}` for the end of one, and the route fails with `Missing {{ from the text`.

## Message Body

### Consumer

Each `next` message for the subscription creates one exchange. The body is the GraphQL result (the `payload` object) as a JSON string with `Content-Type: application/json`. It includes any `data`, `errors` and `extensions` returned by the server. Camel delivers events to the route in order, one exchange at a time, even when the route processes exchanges asynchronously. The WebSocket listener continues to answer pings and buffers incoming events while the route is busy.

### Producer

If the `query`, `queryFile` and `queryHeader` parameters are not set, the body is the query: it must be text, bytes, a stream or a file, and another body (such as a `Map`) fails with an `InvalidPayloadException`. Otherwise, if the `variables` and `variablesHeader` parameters are not set and the body is a `Map` (such as a `JsonObject`), Camel will use it for the operation’s variables. Camel will store the GraphQL response from the external server on the message body, as a `String` of the JSON response, with the `data` and `errors` of GraphQL: errors in the response do not fail the exchange.

## Producer HTTP Headers

The headers of the message are sent as HTTP request headers (filtered by the `headerFilterStrategy`), except:

-   the headers named by the `queryHeader` and `variablesHeader` parameters, as the query and the variables are sent in the JSON body of the request;
    
-   a `Content-Encoding` header, as the request is not compressed.
    

The producer always sends the request with `Content-Type: application/json`, `Accept: application/json` and `Accept-Encoding: gzip`, whatever the headers of the message are.

After the call, the message keeps its own headers, and Camel adds the HTTP response headers (such as `CamelHttpResponseCode` and the `Content-Type` of the response). The headers the producer set for the request (`CamelHttpMethod`, `Accept` and `Accept-Encoding`) do not stay on the message: a header of the message with the same name keeps its value.

## Examples

### Subscriptions

Use a `ws` or `wss` URL and supply a subscription document with `query` or `queryFile`. For example, put this document in `bookAdded.graphql` on the classpath.

```graphql
subscription NewBooks {
  bookAdded {
    id
    name
  }
}
```

**Java**

```java
from("graphql://wss://example.com/graphql?queryFile=bookAdded.graphql&operationName=NewBooks&connectionInitWaitTimeout=5000")
    .to("direct:processBook");
```

**XML**

```xml
<route>
  <from uri="graphql://wss://example.com/graphql?queryFile=bookAdded.graphql&amp;operationName=NewBooks&amp;connectionInitWaitTimeout=5000"/>
  <to uri="direct:processBook"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: graphql://wss://example.com/graphql
      parameters:
        queryFile: bookAdded.graphql
        operationName: NewBooks
        connectionInitWaitTimeout: 5000
      steps:
        - to:
            uri: direct:processBook
```

Use `variables` to reference a `JsonObject` in the registry when the subscription takes arguments. If you set `accessToken`, the consumer sends it in the HTTP Authorization header during the WebSocket handshake. Use `wss` to protect credentials in transit.

Each consumer opens one WebSocket and sends `connection_init`. The server must reply with `connection_ack` within `connectionInitWaitTimeout` milliseconds or the route fails to start. The example allows 5 seconds. The default is 10 seconds. `webSocketTimeout` separately limits WebSocket connection, send and close operations to 10000 milliseconds by default.

By default, up to 16 events can wait in the queue while the route processes one exchange. Set `queueSize` to adjust this limit. If the queue is full, the consumer rejects the incoming event, closes the connection and finishes delivering the events it already accepted. The consumer reports the overflow to its exception handler. `maxMessageSize` limits each incoming text message to 1048576 UTF-16 code units by default, counting all fragments together. Exceeding this limit ends the subscription.

Stopping or suspending the route cancels the subscription and closes the WebSocket. Camel allows the current exchange and queued events to finish within the route’s graceful shutdown timeout. Resuming the route opens a new WebSocket and subscribes again. Events published during suspension are not replayed.

A server `complete` message ends the subscription normally. If the server sends a terminal `error`, the connection drops unexpectedly or the consumer cannot send a GraphQL `pong`, the consumer ends the subscription and reports the failure to its exception handler. For a terminal GraphQL error, `GraphqlSubscriptionException.getErrors()` returns the server’s errors array. Treat these details as potentially sensitive. The consumer logs when the subscription ends and its health check reports `DOWN` while the route remains started. If the subscription failed, the health check also includes the cause. Restart the route to subscribe again. There is no automatic reconnection or replay.

### Queries

Simple queries can be defined directly in the URI:

**Java**

```java
from("direct:start")
    .to("graphql://http://example.com/graphql?query={books{id name}}");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="graphql://http://example.com/graphql?query={books{id name}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: graphql://http://example.com/graphql
            parameters:
              query: "{books{id name}}"
```

The body can also be used for the query:

**Java**

```java
from("direct:start")
    .setBody(constant("{books{id name}}"))
    .to("graphql://http://example.com/graphql");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setBody>
    <constant>{books{id name}}</constant>
  </setBody>
  <to uri="graphql://http://example.com/graphql"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              constant:
                expression: "{books{id name}}"
        - to:
            uri: graphql://http://example.com/graphql
```

The query can come from a header also:

**Java**

```java
from("direct:start")
    .setHeader("myQuery", constant("{books{id name}}"))
    .to("graphql://http://example.com/graphql?queryHeader=myQuery");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="myQuery">
    <constant>{books{id name}}</constant>
  </setHeader>
  <to uri="graphql://http://example.com/graphql?queryHeader=myQuery"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: myQuery
            expression:
              constant:
                expression: "{books{id name}}"
        - to:
            uri: graphql://http://example.com/graphql
            parameters:
              queryHeader: myQuery
```

More complex queries can be stored in a file and referenced in the URI:

booksQuery.graphql file:

```
query Books {
  books {
    id
    name
  }
}
```

**Java**

```java
from("direct:start")
    .to("graphql://http://example.com/graphql?queryFile=booksQuery.graphql");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="graphql://http://example.com/graphql?queryFile=booksQuery.graphql"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: graphql://http://example.com/graphql
            parameters:
              queryFile: booksQuery.graphql
```

When the query file defines multiple operations, it’s required to specify which one should be executed:

**Java**

```java
from("direct:start")
    .to("graphql://http://example.com/graphql?queryFile=multipleQueries.graphql&operationName=Books");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="graphql://http://example.com/graphql?queryFile=multipleQueries.graphql&amp;operationName=Books"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: graphql://http://example.com/graphql
            parameters:
              queryFile: multipleQueries.graphql
              operationName: Books
```

Queries with variables need to reference a JsonObject instance from the registry:

bookByIdQuery.graphql file:

```
query BookById($id: Int!) {
  bookById(id: $id) {
    id
    name
    author
  }
}
```

_Java-only: registering query variables and referencing them in the endpoint_

```java
@BindToRegistry("bookByIdQueryVariables")
public JsonObject bookByIdQueryVariables() {
    JsonObject variables = new JsonObject();
    variables.put("id", "book-1");
    return variables;
}

from("direct:start")
    .to("graphql://http://example.com/graphql?queryFile=bookByIdQuery.graphql&variables=#bookByIdQueryVariables")
```

A query that accesses variables via the variablesHeader parameter:

_Java-only: setting variables via a header with a lambda supplier_

```java
from("direct:start")
    .setHeader("myVariables", () -> {
        JsonObject variables = new JsonObject();
        variables.put("id", "book-1");
        return variables;
    })
    .to("graphql://http://example.com/graphql?queryFile=bookByIdQuery.graphql&variablesHeader=myVariables")
```

### Mutations

Mutations are like queries with variables. They specify a query and a reference to a variables' bean:

addBookMutation.graphql file:

```
mutation AddBook($bookInput: BookInput) {
  addBook(bookInput: $bookInput) {
    id
    name
    author {
      name
    }
  }
}
```

_Java-only: registering mutation variables and referencing them in the endpoint_

```java
@BindToRegistry("addBookMutationVariables")
public JsonObject addBookMutationVariables() {
    JsonObject bookInput = new JsonObject();
    bookInput.put("name", "Typee");
    bookInput.put("authorId", "author-2");
    JsonObject variables = new JsonObject();
    variables.put("bookInput", bookInput);
    return variables;
}

from("direct:start")
    .to("graphql://http://example.com/graphql?queryFile=addBookMutation.graphql&variables=#addBookMutationVariables")
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The GraphQL endpoint is configured using URI syntax:

```
graphql:httpUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **httpUri** (common) | **Required** The URL of the GraphQL server. Use http or https for queries and mutations and ws or wss for subscriptions over the graphql-transport-ws WebSocket subprotocol. Endpoint parameters that are not options of this component are added to the query string of this URL. |  | URI |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operationName** (common) | The name of the operation in the GraphQL document to execute, sent as the operationName field of the JSON body. GraphQL requires it when the document defines more than one operation. |  | String |
| **query** (common) | The GraphQL document with the query, mutation or subscription to execute. It takes precedence over queryFile, queryHeader and the message body. A consumer requires query or queryFile. |  | String |
| **queryFile** (common) | The resource with the GraphQL document to send, read once when the endpoint starts; the endpoint fails to start when the resource does not exist. A name without a prefix is loaded from the classpath; use the file: prefix for the file system, or another resource prefix such as http:. Not used when query is set; it takes precedence over queryHeader and the message body. |  | String |
| **variables** (common) | The variables of the operation, as a JsonObject (such as a reference to a bean in the registry), sent as the variables field of the JSON body. It takes precedence over variablesHeader and a Map body. Without variables, an empty JSON object is sent. |  | JsonObject |
| **connectionInitWaitTimeout** (consumer) | How long to wait in milliseconds for connection\_ack after sending connection\_init. Must be positive. | 10000 | long |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **maxMessageSize** (consumer (advanced)) | Maximum incoming WebSocket text message length in UTF-16 code units, across all fragments. Must be positive. A larger message ends the subscription. | 1048576 | int |
| **queueSize** (consumer (advanced)) | Maximum number of subscription events waiting for the current exchange to finish. Must be positive. If the queue overflows, the consumer reports an error, closes the connection and drains accepted events. | 16 | int |
| **webSocketTimeout** (consumer (advanced)) | Timeout in milliseconds for opening the WebSocket, sending a message or closing the connection. Must be positive. Camel’s graceful shutdown timeout governs delivery of accepted events. | 10000 | long |
| **proxyHost** (producer) | The HTTP proxy to send the requests through, as hostname:port, such as proxy:3128. Without a port, port 80 is used. An IPv6 address is written in brackets, such as \[::1\]:3128. The connection to the proxy is plain HTTP, and an https request is tunneled through it with CONNECT. Proxy authentication cannot be configured with this option. |  | String |
| **queryHeader** (producer) | The name of a header with the GraphQL document to send, as text. Used when query and queryFile are not set, instead of the message body. The header is not sent as an HTTP header. |  | String |
| **throwExceptionOnFailure** (producer) | Whether to fail the exchange with an HttpOperationFailedException when the HTTP status code of the response is not 2xx. Set it to false to get the response body whatever the status code, with the code in the CamelHttpResponseCode header. GraphQL errors in a 2xx response do not fail the exchange. | true | boolean |
| **variablesHeader** (producer) | The name of a header with the variables of the operation, as a Map such as a JsonObject. Used when variables is not set, and it takes precedence over a Map body. The header is not sent as an HTTP header. |  | String |
| **headerFilterStrategy** (producer (advanced)) | The HeaderFilterStrategy that decides which headers of the message are sent as HTTP request headers, and which HTTP response headers are set on the message. The default HttpHeaderFilterStrategy filters out the Camel headers and HTTP headers such as Content-Length and Host. |  | HeaderFilterStrategy |
| **httpClient** (producer (advanced)) | A custom Apache HttpClient 5 (classic) to send the requests with, instead of one that the http component creates. The proxyHost, accessToken, username and password options, and the client settings of the http component, are not applied to it: configure them on the client itself. |  | HttpClient |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **accessToken** (security) | The access token sent in the Authorization header, prefixed by jwtAuthorizationType. The consumer sends it in the WebSocket handshake. The producer sends it to the scheme, host and port of httpUri unless the request already has an Authorization header. |  | String |
| **jwtAuthorizationType** (security) | The authorization scheme written before the accessToken in the Authorization header. The token does not need to be a JWT. | Bearer | String |
| **password** (security) | The password for HTTP authentication with the server, used together with username. Apache HttpClient sends the credentials only after the server answers with a 401 challenge (such as Basic or Digest), and only to the scheme, host and port of httpUri. |  | String |
| **username** (security) | The username for HTTP authentication with the server, used together with password. Apache HttpClient sends the credentials only after the server answers with a 401 challenge (such as Basic or Digest), and only to the scheme, host and port of httpUri. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.graphql.`

All 6 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **throwExceptionOnFailure** (producer) | Whether to fail the exchange with an HttpOperationFailedException when the HTTP status code of the response is not 2xx. Set it to false to get the response body whatever the status code, with the code in the CamelHttpResponseCode header. GraphQL errors in a 2xx response do not fail the exchange. | true | boolean |
| **httpClient** (producer (advanced)) | A custom Apache HttpClient 5 (classic) to send the requests with, instead of one that the http component creates. The proxyHost, accessToken, username and password options, and the client settings of the http component, are not applied to it: configure them on the client itself. |  | HttpClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |

## Message Headers

The GraphQL component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelHttpResponseCode** (producer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-graphql/latest/org/apache/camel/component/graphql/GraphqlConstants.html#HTTP_RESPONSE_CODE) | The HTTP status code of the response of the GraphQL server, such as 200. It is also set when the exchange fails with an HttpOperationFailedException for a status code that is not 2xx. |  | int |
| **CamelHttpResponseText** (producer) Constant: [`HTTP_RESPONSE_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-graphql/latest/org/apache/camel/component/graphql/GraphqlConstants.html#HTTP_RESPONSE_TEXT) | The reason phrase of the HTTP response of the GraphQL server, such as OK. |  | String |
| **Content-Type** (common) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-graphql/latest/org/apache/camel/component/graphql/GraphqlConstants.html#CONTENT_TYPE) | The Content-Type of the HTTP response for a producer, or application/json for each subscription event. The producer always sends requests as application/json. |  | String |
| **Authorization** (producer) Constant: [`AUTHORIZATION`](https://javadoc.io/doc/org.apache.camel/camel-graphql/latest/org/apache/camel/component/graphql/GraphqlConstants.html#AUTHORIZATION) | The HTTP Authorization header of the request, such as Bearer followed by a token. When the message has this header, it is sent as it is and the accessToken option does not add one. |  | String |

## Message Body

The message body at each side of the GraphQL component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` | The GraphQL result of each subscription event as JSON text, including any data and errors. |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The query, when none of query, queryFile and queryHeader is set: text, or bytes, a stream or a file of it; another body, such as a Map, fails. With one of them the body is not sent, except that a Map body, such as an org.apache.camel.util.json.JsonObject, is the variables when neither variables nor variablesHeader is set.
Not known when `query` or `queryFile` or `queryHeader` is set.

 |
| **Producer output** | `text` or `null` | The response as text, the JSON with the data and errors of GraphQL: unmarshal it to read them. Errors in the response do not fail the exchange; a status outside 2xx does, unless throwExceptionOnFailure=false, which keeps the response as text. null for a response without a body. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).