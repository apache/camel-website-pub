# GraphQL

The GraphQL component is a GraphQL client that communicates over HTTP and supports queries and mutations, but not subscriptions. It sends the requests with the [HTTP](http-component.md) component, which uses the Apache HttpClient 5 library.

-   **Category**: API
-   **Use it as**: Producer only (`to`)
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

Jump to: [Endpoint Options](#_generated_endpoint) (16) | [Component Options](#_generated_component) (5) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Connect and log in

The login is on the endpoint. The component has no options for it. Keep the token in `application.properties`, and refer to it:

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

With a wrong login, or without one, the message fails with `HTTP operation failed …​ with statusCode: 401`.

> **Note**
> Write a space between the braces at the end of the query, as here. When the endpoint also has a property placeholder, Camel takes `}}` for the end of one, and the route fails with `Missing {{ from the text`.

## Message Body

If the `query`, `queryFile` and `queryHeader` parameters are not set, the body is the query: it must be text, bytes, a stream or a file, and another body (such as a `Map`) fails with an `InvalidPayloadException`. Otherwise, if the `variables` and `variablesHeader` parameters are not set and the body is a `Map` (such as a `JsonObject`), Camel will use it for the operation’s variables. Camel will store the GraphQL response from the external server on the message body, as a `String` of the JSON response, with the `data` and `errors` of GraphQL: errors in the response do not fail the exchange.

## HTTP Headers

The headers of the message are sent as HTTP request headers (filtered by the `headerFilterStrategy`), except:

-   the headers named by the `queryHeader` and `variablesHeader` parameters, as the query and the variables are sent in the JSON body of the request;
    
-   a `Content-Encoding` header, as the request is not compressed.
    

The producer always sends the request with `Content-Type: application/json`, `Accept: application/json` and `Accept-Encoding: gzip`, whatever the headers of the message are.

After the call, the message keeps its own headers, and Camel adds the HTTP response headers (such as `CamelHttpResponseCode` and the `Content-Type` of the response). The headers the producer set for the request (`CamelHttpMethod`, `Accept` and `Accept-Encoding`) do not stay on the message: a header of the message with the same name keeps its value.

## Examples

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
| **httpUri** (producer) | **Required** The URL of the GraphQL endpoint of the server, such as [http://example.com/graphql](http://example.com/graphql) (http or https). Each request is an HTTP POST with a JSON body that holds the query, operationName and variables. Endpoint parameters that are not options of this component are added to the query string of this URL. |  | URI |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **headerFilterStrategy** (common (advanced)) | The HeaderFilterStrategy that decides which headers of the message are sent as HTTP request headers, and which HTTP response headers are set on the message. The default HttpHeaderFilterStrategy filters out the Camel headers and HTTP headers such as Content-Length and Host. |  | HeaderFilterStrategy |
| **operationName** (producer) | The name of the operation in the GraphQL document to execute, sent as the operationName field of the JSON body. GraphQL requires it when the document defines more than one operation. |  | String |
| **proxyHost** (producer) | The HTTP proxy to send the requests through, as hostname:port, such as proxy:3128. Without a port, port 80 is used. An IPv6 address is written in brackets, such as \[::1\]:3128. The connection to the proxy is plain HTTP, and an https request is tunneled through it with CONNECT. Proxy authentication cannot be configured with this option. |  | String |
| **query** (producer) | The GraphQL document to send, with the query or mutation to execute, as the query field of the JSON body. It takes precedence over queryFile, queryHeader and the message body. |  | String |
| **queryFile** (producer) | The resource with the GraphQL document to send, read once when the endpoint starts; the endpoint fails to start when the resource does not exist. A name without a prefix is loaded from the classpath; use the file: prefix for the file system, or another resource prefix such as http:. Not used when query is set; it takes precedence over queryHeader and the message body. |  | String |
| **queryHeader** (producer) | The name of a header with the GraphQL document to send, as text. Used when query and queryFile are not set, instead of the message body. The header is not sent as an HTTP header. |  | String |
| **throwExceptionOnFailure** (producer) | Whether to fail the exchange with an HttpOperationFailedException when the HTTP status code of the response is not 2xx. Set it to false to get the response body whatever the status code, with the code in the CamelHttpResponseCode header. GraphQL errors in a 2xx response do not fail the exchange. | true | boolean |
| **variables** (producer) | The variables of the operation, as a JsonObject (such as a reference to a bean in the registry), sent as the variables field of the JSON body. It takes precedence over variablesHeader and a Map body. Without variables, an empty JSON object is sent. |  | JsonObject |
| **variablesHeader** (producer) | The name of a header with the variables of the operation, as a Map such as a JsonObject. Used when variables is not set, and it takes precedence over a Map body. The header is not sent as an HTTP header. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **httpClient** (advanced) | A custom Apache HttpClient 5 (classic) to send the requests with, instead of one that the http component creates. The proxyHost, accessToken, username and password options, and the client settings of the http component, are not applied to it: configure them on the client itself. |  | HttpClient |
| **accessToken** (security) | The access token sent in the Authorization header of every request to the scheme, host and port of httpUri, as the jwtAuthorizationType followed by the token. The header is not added when the request already has an Authorization header, such as one from a header of the message. |  | String |
| **jwtAuthorizationType** (security) | The authorization scheme written before the accessToken in the Authorization header. The token does not need to be a JWT. | Bearer | String |
| **password** (security) | The password for HTTP authentication with the server, used together with username. Apache HttpClient sends the credentials only after the server answers with a 401 challenge (such as Basic or Digest), and only to the scheme, host and port of httpUri. |  | String |
| **username** (security) | The username for HTTP authentication with the server, used together with password. Apache HttpClient sends the credentials only after the server answers with a 401 challenge (such as Basic or Digest), and only to the scheme, host and port of httpUri. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.graphql.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **throwExceptionOnFailure** (producer) | Whether to fail the exchange with an HttpOperationFailedException when the HTTP status code of the response is not 2xx. Set it to false to get the response body whatever the status code, with the code in the CamelHttpResponseCode header. GraphQL errors in a 2xx response do not fail the exchange. | true | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **httpClient** (advanced) | A custom Apache HttpClient 5 (classic) to send the requests with, instead of one that the http component creates. The proxyHost, accessToken, username and password options, and the client settings of the http component, are not applied to it: configure them on the client itself. |  | HttpClient |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |

## Message Headers

The GraphQL component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelHttpResponseCode** (producer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-graphql/latest/org/apache/camel/component/graphql/GraphqlConstants.html#HTTP_RESPONSE_CODE) | The HTTP status code of the response of the GraphQL server, such as 200. It is also set when the exchange fails with an HttpOperationFailedException for a status code that is not 2xx. |  | int |
| **CamelHttpResponseText** (producer) Constant: [`HTTP_RESPONSE_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-graphql/latest/org/apache/camel/component/graphql/GraphqlConstants.html#HTTP_RESPONSE_TEXT) | The reason phrase of the HTTP response of the GraphQL server, such as OK. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-graphql/latest/org/apache/camel/component/graphql/GraphqlConstants.html#CONTENT_TYPE) | The Content-Type of the HTTP response of the GraphQL server, such as application/json, set after a call that got a response. The request is always sent as application/json, whatever this header of the message is. |  | String |
| **Authorization** (producer) Constant: [`AUTHORIZATION`](https://javadoc.io/doc/org.apache.camel/camel-graphql/latest/org/apache/camel/component/graphql/GraphqlConstants.html#AUTHORIZATION) | The HTTP Authorization header of the request, such as Bearer followed by a token. When the message has this header, it is sent as it is and the accessToken option does not add one. |  | String |

## Message Body

The message body at each side of the GraphQL component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The query, when none of query, queryFile and queryHeader is set: text, or bytes, a stream or a file of it; another body, such as a Map, fails. With one of them the body is not sent, except that a Map body, such as an org.apache.camel.util.json.JsonObject, is the variables when neither variables nor variablesHeader is set.
Not known when `query` or `queryFile` or `queryHeader` is set.

 |
| **Producer output** | `text` or `null` | The response as text, the JSON with the data and errors of GraphQL: unmarshal it to read them. Errors in the response do not fail the exchange; a status outside 2xx does, unless throwExceptionOnFailure=false, which keeps the response as text. null for a response without a body. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).