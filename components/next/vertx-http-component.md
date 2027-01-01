# Vert.x HTTP Client

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The [Vert.x](https://vertx.io/) HTTP component provides the capability to produce messages to HTTP endpoints via the [Vert.x Web Client](https://vertx.io/docs/vertx-web-client/java/).

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_http) for HTTP.

-   **Category**: HTTP
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/vertx-http.md), [Quarkus](../../camel-quarkus/next/reference/extensions/vertx-http.md) (JVM and native)
-   **Secrets**: [`basicAuthPassword`](#_endpoint_query_option_basicAuthPassword), [`bearerToken`](#_endpoint_query_option_bearerToken), [`proxyPassword`](#_endpoint_query_option_proxyPassword)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-vertx-http</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-vertx-http-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-vertx-http</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-vertx-http` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
vertx-http:hostname[:port][/resourceUri][?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (32) | [Component Options](#_generated_component) (20) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

## Usage

The following example shows how to send a request to an HTTP endpoint.

You can override the URI configured on the `vertx-http` producer via headers `Exchange.HTTP_URI` and `Exchange.HTTP_PATH`.

**Java**

```java
from("direct:start")
    .to("vertx-http:https://camel.apache.org");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="vertx-http:https://camel.apache.org"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: vertx-http:https://camel.apache.org
```

### URI Parameters

The `vertx-http` producer supports URI parameters to be sent to the HTTP server. The URI parameters can either be set directly on the endpoint URI, or as a header with the key `Exchange.HTTP_QUERY` on the message.

### Response code

Camel will handle, according to the HTTP response code:

-   Response code is in the range of the `okStatusCodeRange` option (200-299 by default), Camel regards it as a success response.
    
-   Response code is in the range 300..399, Camel regards it as a redirection response and will throw a `HttpOperationFailedException` with the information. Note that the Vert.x Web Client follows redirects by default, in which case Camel only sees the response of the redirect target. See _Redirects_ below.
    
-   Response code is 400+, Camel regards it as an external server failure and will throw a `HttpOperationFailedException` with the information.
    

### Authentication

The `basicAuthUsername` and `basicAuthPassword` options send an HTTP Basic `Authorization` header, and the `bearerToken` option sends a Bearer `Authorization` header. They are sent with the request, without waiting for the server to ask for them.

The credentials are only sent to the scheme, host and port of the endpoint URI. Scheme and host are compared case-insensitively, and a URI without a port uses the default port of its scheme (80 for `http`, 443 for `https`). When the `CamelHttpUri` header sends the message to another path on the same scheme, host and port, the credentials are sent. When it names another scheme, host or port, the request is sent without them. The URI that the Rest DSL producer builds has the host of the endpoint, so it gets the credentials.

To call another host with a login, put its URL in the endpoint URI, for example with `toD`, and configure the credentials on that endpoint. Credentials set on the vertx-http component apply to every vertx-http endpoint, including the endpoints that `toD` creates, so set them on the endpoint when only some hosts should get them.

### Redirects

The Vert.x Web Client follows redirects by default. The request is re-sent to the redirect target with the headers of the message; Vert.x removes the `Authorization`, `Proxy-Authorization` and `Cookie` headers when the target is on a different origin. To handle redirects yourself, set `followRedirects` to `false` on the `WebClientOptions` given with the `webClientOptions` option: a redirection response then throws a `HttpOperationFailedException`, as described above.

After a 303 the request is re-sent as a `GET`. After a 301, 302, 307 or 308, a `GET`, a `HEAD` and a `QUERY` ([RFC 10008](https://www.rfc-editor.org/rfc/rfc10008.html)) are re-sent with the same method, and the redirection response of any other method is not followed. A `QUERY` is re-sent with its body, except for a `ReadStream` body, which can be read only once: the request to the redirect target then has no body.

### throwExceptionOnFailure

The option, `throwExceptionOnFailure`, can be set to `false` to prevent the `HttpOperationFailedException` from being thrown for failed response codes. This allows you to get any response from the remote server.

### Exceptions

`HttpOperationFailedException` exception contains the following information:

-   The HTTP status code
    
-   The HTTP status line (text of the status code)
    
-   Redirect location if server returned a redirect
    
-   Response body as a `java.lang.String`, if server provided a body as response
    

### HTTP method

The following algorithm determines the HTTP method to be used:  
1\. Use method provided as endpoint configuration (`httpMethod`).  
2\. Use method provided in header (`Exchange.HTTP_METHOD`).  
3\. `GET` if query string is provided in header.  
4\. `GET` if endpoint is configured with a query string.  
5\. `POST` if there is data to send (body is not `null`).  
6\. `GET` otherwise.

### Request body

The producer sends the message body as the request body:

-   a `java.io.File`, a `java.nio.file.Path` or a file of a file based component (such as `file` or `ftp`) is sent as the content of the file (or as a multipart upload with the `multipartUpload` option);
    
-   a `String`, or a `java.io.Reader`, is sent as its text;
    
-   a Vert.x `Buffer`, `MultiMap` (a form), `MultipartForm` or `ReadStream` is sent as is;
    
-   another body must convert to a Vert.x `Buffer`, such as a `byte[]` or an `InputStream`.
    

### HTTP form parameters

You can send HTTP form parameters in one of two ways.

1.  Set the `Exchange.CONTENT_TYPE` header to the value `application/x-www-form-urlencoded` and ensure the message body is a `String` formatted as form variables. For example `param1=value1&param2=value2`. The names and values are URL decoded (such as `a%26b` for `a&b`) and encoded again when sent, and a repeated name sends all its values.
    
2.  Set the message body as a [MultiMap](https://vertx.io/docs/apidocs/io/vertx/core/MultiMap.html) which allows you to configure form parameter names and values.
    

### Multipart form data

You can upload text or binary files by setting the message body as a [MultipartForm](https://vertx.io/docs/apidocs/io/vertx/ext/web/multipart/MultipartForm.html).

### Connection pool

Vert.x 5 uses a default maximum of 5 HTTP/1.x connections per host. The `vertx-http` producer provides endpoint options to configure the connection pool:

-   `maxPoolSize` sets the maximum number of HTTP/1.x connections per host (5 by default).
    
-   `maxWaitQueueSize` sets the maximum number of requests waiting for a free connection (-1 means no limit).
    
-   `maxPoolLifetime` sets the maximum lifetime of a pooled connection in milliseconds (0 means no limit).
    

These options are applied even when `webClientOptions` is configured. For example:

```java
from("direct:start")
    .to("vertx-http:http://localhost:8080?maxPoolSize=100");
```

### Customizing Vert.x Web Client options

When finer control of the Vert.x Web Client configuration is required, you can bind a custom [WebClientOptions](https://vertx.io/docs/apidocs/io/vertx/ext/web/client/WebClientOptions.html) instance to the registry.

_Java-only: programmatic `WebClientOptions` configuration and registry binding_

```java
WebClientOptions options = new WebClientOptions().setMaxRedirects(5)
    .setIdleTimeout(10)
    .setConnectTimeout(3);

camelContext.getRegistry().bind("clientOptions", options);
```

Then reference the options on the `vertx-http` producer.

**Java**

```java
from("direct:start")
    .to("vertx-http:http://localhost:8080?webClientOptions=#clientOptions");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="vertx-http:http://localhost:8080?webClientOptions=#clientOptions"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: vertx-http:http://localhost:8080
            parameters:
              webClientOptions: "#clientOptions"
```

### SSL

The Vert.x HTTP component supports SSL/TLS configuration through the [Camel JSSE Configuration Utility](../../manual/camel-configuration-utilities.md).

It is also possible to configure SSL options by providing a custom `WebClientOptions`.

An `https://` address is always called with TLS. When no `sslContextParameters` is configured, the server certificate is checked with the default trust store of the JVM. An `http://` address is called without TLS, also when `sslContextParameters` (or `useGlobalSslContextParameters`) is configured, and a `WARN` is then logged when the endpoint starts. The `ssl` flag of a custom `WebClientOptions` is not used either: the scheme of the address decides whether a call uses TLS.

Vert.x creates its own TLS engine from the `sslContextParameters`: the key and trust managers, the cipher suites, the protocols and the named groups (including the post-quantum preference of `SSLContextParameters`) are applied. Vert.x has no setting for the signature schemes, which are not applied, and a `WARN` is logged when they are configured.

### Session Management

Session management can be enabled via the `sessionManagement` URI option. When enabled, an in-memory cookie store is used to track cookies. This can be overridden by providing a custom `CookieStore` via the `cookieStore` URI option.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Vert.x HTTP Client endpoint is configured using URI syntax:

```
vertx-http:httpUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **httpUri** (producer) | **Required** The URI of the HTTP server to call, such as [https://example.com/api](https://example.com/api). Endpoint parameters that are not options of this component are sent as query parameters. |  | URI |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeEndpoint** (producer) | Whether to ignore the CamelHttpUri header and use the endpoint URI for the HTTP request. You may also set throwExceptionOnFailure to false to return the error response of the server back to the client. | false | boolean |
| **connectTimeout** (producer) | The time in milliseconds to wait until a connection is established. Zero means no timeout. Not applied when webClientOptions is set. | 60000 | int |
| **cookieStore** (producer) | A custom CookieStore that holds the cookies when sessionManagement is enabled. When not set, an in-memory CookieStore is used. |  | CookieStore |
| **headerFilterStrategy** (producer) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter the message headers sent as HTTP request headers, and the HTTP response headers set on the message. | VertxHttpHeaderFilterStrategy | HeaderFilterStrategy |
| **httpMethod** (producer) | 
The HTTP method to use. When set, the CamelHttpMethod header cannot override it. When not set, the CamelHttpMethod header is used, otherwise GET when the URI has a query or the body is null, and POST when there is a body.

Enum values:

-   OPTIONS
    
-   GET
    
-   HEAD
    
-   POST
    
-   PUT
    
-   DELETE
    
-   TRACE
    
-   CONNECT
    
-   PATCH
    
-   PROPFIND
    
-   PROPPATCH
    
-   MKCOL
    
-   COPY
    
-   MOVE
    
-   LOCK
    
-   UNLOCK
    
-   MKCALENDAR
    
-   VERSION\_CONTROL
    
-   REPORT
    
-   CHECKIN
    
-   CHECKOUT
    
-   UNCHECKOUT
    
-   MKWORKSPACE
    
-   UPDATE
    
-   LABEL
    
-   MERGE
    
-   BASELINE\_CONTROL
    
-   MKACTIVITY
    
-   ORDERPATCH
    
-   ACL
    
-   SEARCH
    
-   QUERY
    





 |  | HttpMethod |
| **multipartUpload** (producer) | Whether to send a file body (a java.io.File, a java.nio.file.Path or the file of a file based component) as a multipart/form-data upload with one part, named by multipartUploadName. Other bodies are sent as they are. To send several parts, set the body to an io.vertx.ext.web.multipart.MultipartForm. | false | boolean |
| **multipartUploadName** (producer) | The name of the form field of the multipart upload, when multipartUpload is enabled. It is also the file name when the name of the file is not known. | data | String |
| **okStatusCodeRange** (producer) | The status codes which are considered a success response. The values are inclusive. Multiple ranges can be defined, separated by comma, e.g. 200-204,209,301-304. Each range must be a single number or from-to with the dash included. | 200-299 | String |
| **responsePayloadAsByteArray** (producer) | Whether to set the response body as a byte\[\]. When false, the body is the io.vertx.core.buffer.Buffer of Vert.x. | true | boolean |
| **sessionManagement** (producer) | Whether to use a Vert.x WebClientSession, which keeps the cookies of the responses and sends them with the next requests. The cookies are kept in the cookieStore. | false | boolean |
| **throwExceptionOnFailure** (producer) | Whether to throw a HttpOperationFailedException when the response status code is not in okStatusCodeRange. Set it to false to get the response of the server whatever the status code. | true | boolean |
| **timeout** (producer) | The timeout in milliseconds of each request: how long to wait for a connection from the client, and how long the request may receive no data. The request then fails with a java.util.concurrent.TimeoutException. Zero or a negative value disables the timeout. | \-1 | long |
| **tracingPolicy** (producer) | 

The tracing policy used by the HTTP client when integrating with observability frameworks such as OpenTelemetry. If not specified the HTTP client applies a default tracing policy of PROPAGATE. Not applied when webClientOptions is set.

Enum values:

-   IGNORE
    
-   PROPAGATE
    
-   ALWAYS
    





 |  | TracingPolicy |
| **transferException** (producer) | Whether to deserialize a failed response (a status code not in okStatusCodeRange) with the content type application/x-java-serialized-object, and throw the exception it holds instead of HttpOperationFailedException. The server must send the exception serialized. Applies only when throwExceptionOnFailure is true. Off by default. Be aware that this deserializes the data of the response into a Java object, which can be a security risk. | false | boolean |
| **useCompression** (producer) | Whether to send an Accept-Encoding header and decompress compressed responses, such as gzip. Not applied when webClientOptions is set. | false | boolean |
| **vertxHttpBinding** (producer) | A custom VertxHttpBinding that controls how the Camel message is turned into the Vert.x HTTP request, and the HTTP response into the Camel message. When not set, the binding of the component is used. |  | VertxHttpBinding |
| **webClientOptions** (producer) | Custom options of the Vert.x WebClient. When set, the connectTimeout, useCompression, tracingPolicy and proxy options are not applied: set them on these options instead. When not set, the options of the component are used. |  | WebClientOptions |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxPoolLifetime** (producer (advanced)) | The maximum lifetime of a connection in the pool, in milliseconds; 0 disables the maximum lifetime. Applied also when webClientOptions is set. | 0 | long |
| **maxPoolSize** (producer (advanced)) | The maximum number of HTTP/1.x connections per host in the connection pool of the endpoint. More requests wait for a free connection. Applied also when webClientOptions is set. | 5 | int |
| **maxWaitQueueSize** (producer (advanced)) | The maximum number of requests that wait for a free connection of the pool, -1 for no limit. Applied also when webClientOptions is set. | \-1 | int |
| **proxyHost** (proxy) | The host name of the proxy server. The proxy options are not applied when webClientOptions is set. |  | String |
| **proxyPassword** (proxy) | The proxy server password if authentication is required. |  | String |
| **proxyPort** (proxy) | The port of the proxy server. Vert.x uses 3128 when a proxy is configured without a port. |  | Integer |
| **proxyType** (proxy) | 

The type of the proxy server. Vert.x uses HTTP when not set.

Enum values:

-   HTTP
    
-   SOCKS4
    
-   SOCKS5
    





 |  | ProxyType |
| **proxyUsername** (proxy) | The proxy server username if authentication is required. |  | String |
| **basicAuthPassword** (security) | The password to use for basic authentication. |  | String |
| **basicAuthUsername** (security) | The user name to use for basic authentication. |  | String |
| **bearerToken** (security) | The bearer token to use for bearer token authentication. |  | String |
| **deserializationFilter** (security) | Sets an ObjectInputFilter pattern (jdk.serialFilter syntax) applied when deserializing Java objects from HTTP responses with Content-Type application/x-java-serialized-object. This is used when transferException is enabled (or when allowJavaSerializedObject is enabled on the component) and the remote side returns a serialized payload. When not set, the filter configured via the JVM system property jdk.serialFilter is used when present; otherwise a conservative default filter denying java.net. and otherwise allowing java., javax. and org.apache.camel. packages is applied. |  | String |
| **sslContextParameters** (security) | To configure security using SSLContextParameters. Used for https:// addresses only: an http:// address is called without TLS. |  | SSLContextParameters |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.vertx-http.`

All 20 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **responsePayloadAsByteArray** (producer) | Whether to set the response body as a byte\[\]. When false, the body is the io.vertx.core.buffer.Buffer of Vert.x. Used as the default of the endpoints. | true | boolean |
| **allowJavaSerializedObject** (advanced) | Whether to allow Java serialization with the content type application/x-java-serialized-object: a request body with this content type is sent as a serialized Java object, and a response with this content type is deserialized into a Java object. This is disabled by default. If you enable this, be aware that Java will deserialize the data of the response, which can be a security risk. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **tracingPolicy** (advanced) | 
The tracing policy used by the HTTP client when integrating with observability frameworks such as OpenTelemetry. If not specified the HTTP client applies a default tracing policy of PROPAGATE. Used by the endpoints that do not set it. Not applied when webClientOptions is set.

Enum values:

-   IGNORE
    
-   PROPAGATE
    
-   ALWAYS
    





 |  | TracingPolicy |
| **vertx** (advanced) | To use an existing Vert.x instance. When not set, the single Vertx in the registry is used, otherwise the component creates its own instance and closes it when it stops. |  | Vertx |
| **vertxHttpBinding** (advanced) | A custom VertxHttpBinding that controls how the Camel message is turned into the Vert.x HTTP request, and the HTTP response into the Camel message. Used by the endpoints that do not set it. |  | VertxHttpBinding |
| **vertxOptions** (advanced) | The options of the Vert.x instance that the component creates, when it does not use an existing one. |  | VertxOptions |
| **webClientOptions** (advanced) | Custom options of the Vert.x WebClient, used by the endpoints that do not set them. When set, the connectTimeout, useCompression, tracingPolicy and proxy options are not applied: set them on these options instead. |  | WebClientOptions |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **proxyHost** (proxy) | The host name of the proxy server. Used by the endpoints that do not set it. The proxy options are not applied when webClientOptions is set. |  | String |
| **proxyPassword** (proxy) | The proxy server password if authentication is required. |  | String |
| **proxyPort** (proxy) | The port of the proxy server. Used by the endpoints that do not set it. Vert.x uses 3128 when a proxy is configured without a port. |  | Integer |
| **proxyType** (proxy) | 

The type of the proxy server. Used by the endpoints that do not set it. Vert.x uses HTTP when not set.

Enum values:

-   HTTP
    
-   SOCKS4
    
-   SOCKS5
    





 |  | ProxyType |
| **proxyUsername** (proxy) | The proxy server username if authentication is required. |  | String |
| **basicAuthPassword** (security) | The password to use for basic authentication. Used by the endpoints that do not set it. |  | String |
| **basicAuthUsername** (security) | The user name to use for basic authentication. Used by the endpoints that do not set it. |  | String |
| **bearerToken** (security) | The bearer token to use for bearer token authentication. Used by the endpoints that do not set it. |  | String |
| **sslContextParameters** (security) | To configure security using SSLContextParameters. Used for https:// addresses only: an http:// address is called without TLS. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Enable usage of global SSL context parameters. Used for https:// addresses only: an http:// address is called without TLS. | false | boolean |

## Message Headers

The Vert.x HTTP Client component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelHttpMethod** (producer) Constant: [`HTTP_METHOD`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#HTTP_METHOD) | The HTTP method to use, when the httpMethod option is not set. |  | HttpMethod |
| **CamelHttpResponseCode** (producer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#HTTP_RESPONSE_CODE) | The HTTP response code from the external server. |  | Integer |
| **CamelHttpResponseText** (producer) Constant: [`HTTP_RESPONSE_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#HTTP_RESPONSE_TEXT) | The HTTP response text from the external server. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#CONTENT_TYPE) | The content type of the request body, and of the response body on the response message, such as `text/html`. |  | String |
| **CamelHttpQuery** (producer) Constant: [`HTTP_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#HTTP_QUERY) | The query string of the request. It overrides the query parameters set on the endpoint URI. |  | String |
| **CamelHttpUri** (producer) Constant: [`HTTP_URI`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#HTTP_URI) | The URI of the HTTP server to call. It overrides the URI set on the endpoint. It is not a Camel endpoint URI: endpoint options, such as security, cannot be set in it. |  | String |
| **CamelHttpPath** (producer) Constant: [`HTTP_PATH`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#HTTP_PATH) | A path appended to the URI of the request (the endpoint URI or the CamelHttpUri header), before its query. |  | String |
| **Content-Encoding** (producer) Constant: [`CONTENT_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#CONTENT_ENCODING) | The content encoding of the request or response body, such as `gzip`. |  | String |
| **CamelRestHttpUri** (producer) Constant: [`REST_HTTP_URI`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#REST_HTTP_URI) | The URI to call, set by the REST producer. It takes precedence over CamelHttpUri and the endpoint URI (also with bridgeEndpoint), and the producer removes the header when it uses it. |  | String |
| **CamelRestHttpQuery** (producer) Constant: [`REST_HTTP_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#REST_HTTP_QUERY) | The query string, set by the REST producer. It takes precedence over CamelHttpQuery and the query of the URI, and the producer removes the header when it uses it. |  | String |
| **CamelFileNameOnly** (producer) Constant: [`FILE_NAME_ONLY`](https://javadoc.io/doc/org.apache.camel/camel-vertx-http/latest/org/apache/camel/component/vertx/http/VertxHttpConstants.html#FILE_NAME_ONLY) | The file name of the part of a multipart upload (multipartUpload) of a remote file, such as a file of the ftp component, whose content is in memory. If not set, the producer uses multipartUploadName. For a local file, the name of the file is used. |  | String |

## Message Body

The message body at each side of the Vert.x HTTP Client component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `null`, `text`, `bytes`, `stream` or `file` | The request body: text, bytes, a stream or a file (a file as a multipart form with multipartUpload), or a Vert.x Buffer, MultiMap (a form) or MultipartForm. A Map, a List or a POJO fails: marshal it first. Without httpMethod, a query string in the URI or no body sends a GET, and a body a POST. |
| **Producer output** | `bytes` or `null` | The response body as a byte array, or null for a response without a body. A Vert.x Buffer with responsePayloadAsByteArray=false, which stream caching turns into a stream. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).