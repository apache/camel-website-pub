# HTTP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Call other HTTP services, such as a REST API.

> **Tip**
> To receive HTTP requests, use [Platform HTTP](platform-http-component.md). For the differences between the components for HTTP, see [Which one should I use](../../manual/choosing.md#_http).

-   **Category**: HTTP
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.3
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/http.md), [Quarkus](../../camel-quarkus/next/reference/extensions/http.md) (JVM and native)
-   **Secrets**: [`authBearerToken`](#_endpoint_query_option_authBearerToken), [`authPassword`](#_endpoint_query_option_authPassword), [`oauth2ClientSecret`](#_endpoint_query_option_oauth2ClientSecret), [`authUsername`](#_endpoint_query_option_authUsername) and [3 more](#_generated_endpoint)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-http</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-http-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-http</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-http` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (75) | [Component Options](#_generated_component) (53) | [Message Headers](#_generated_headers) (14) | [Message Body](#_generated_body)

## Example

Get an order, and use a value of the answer:

**Java**

```java
from("timer:order?repeatCount=1")
    .to("http://localhost:8080/orders/42?httpMethod=GET")
    .unmarshal().json()
    .log("Order ${body[id]} is ${body[status]}");
```

**XML**

```xml
<route>
  <from uri="timer:order?repeatCount=1"/>
  <to uri="http://localhost:8080/orders/42?httpMethod=GET"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="Order ${body[id]} is ${body[status]}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:order
      parameters:
        repeatCount: 1
      steps:
        - to:
            uri: http://localhost:8080/orders/42
            parameters:
              httpMethod: GET
        - unmarshal:
            json: {}
        - log:
            message: "Order ${body[id]} is ${body[status]}"
```

To send something, put it in the body, here an order as JSON:

**Java**

```java
from("direct:createOrder")
    .marshal().json()
    .to("http://localhost:8080/orders?httpMethod=POST");
```

**XML**

```xml
<route>
  <from uri="direct:createOrder"/>
  <marshal>
    <json/>
  </marshal>
  <to uri="http://localhost:8080/orders?httpMethod=POST"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createOrder
      steps:
        - marshal:
            json: {}
        - to:
            uri: http://localhost:8080/orders
            parameters:
              httpMethod: POST
```

For forms, files and other bodies, see [Request Bodies](others/http-requests.md).

## The Address

The address is the URL of the service, with `http` or `https`. Options of Camel, such as `httpMethod`, and parameters for the service can be mixed. Camel takes out its own options, and sends the rest:

 
| In your route | What is sent |
| --- | --- |
| `[http://localhost:8080/orders?status=open&httpMethod=GET](http://localhost:8080/orders?status=open&httpMethod=GET)` | `GET /orders?status=open` |

When a part of the address comes from the message, use [To D](eips/toD-eip.md):

**Java**

```java
from("direct:findOrders")
    .toD("http://localhost:8080/customers/${header.id}/orders?status=RAW(${header.status})&httpMethod=GET");
```

**XML**

```xml
<route>
  <from uri="direct:findOrders"/>
  <toD uri="http://localhost:8080/customers/${header.id}/orders?status=RAW(${header.status})&amp;httpMethod=GET"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:findOrders
      steps:
        - toD:
            uri: http://localhost:8080/customers/${header.id}/orders
            parameters:
              status: "RAW(${header.status})"
              httpMethod: GET
```

> **Warning**
> Put values of the message in `RAW()`. Then Camel encodes them, so characters such as `&` and `+` arrive as they are. Without it, a value such as `a&b` becomes two parameters.

Headers can change the address too:

 
| Header | What it does |
| --- | --- |
| `CamelHttpQuery` | The complete query, such as `status=open&lang=en`, instead of the one of the address. Camel sends it as it is, so encode it yourself |
| `CamelHttpPath` | A path that is added to the one of the address |
| `CamelHttpUri` | Another address, instead of the one of the endpoint |

A parameter without a value, such as `?execute`, is sent as `execute=`. Only `CamelHttpQuery` sends it without the `=`.

## The Method

> **Warning**
> Always set `httpMethod`. Without it, a message with a body is sent as a `POST`. This is often not what you want, as the message has a body after most steps, such as `unmarshal`, `split` or another call.

When `httpMethod` is not set, Camel uses the first of these:

1.  The header `CamelHttpMethod`, for a method that is different for each message
    
2.  `GET`, when there is a query, in the address or in a header
    
3.  `POST`, when there is a body
    
4.  `GET`
    

A `GET` and a `DELETE` are sent without the body. To change this, use `getWithBody=true` or `deleteWithBody=true`.

## What Is Sent, and What Comes Back

![What the HTTP component sends and what comes back. Before: the header CamelHttpMethod, other headers and the body. They become the method, the HTTP headers and the body of the request. After: the header CamelHttpResponseCode has the code of the answer, its HTTP headers are added to the headers of the message, and its body replaces the body](_images/http-message-flow.svg)

**Sent:** the body, and all headers of the message as HTTP headers, except those of Camel (`Camel*`) and a few of the HTTP protocol, such as `Host` and `Content-Length`. `Content-Type` is sent when there is a body. This includes headers that came from the consumer, such as the headers of a JMS message or of an HTTP request.

**After the call:** the body is the answer, and the header `CamelHttpResponseCode` has the code, such as `200`. The headers of the answer are added to the message.

 
| You want to | Use |
| --- | --- |
| Send none of the headers | `skipRequestHeaders=true` |
| Send only some of them | [Remove Headers](eips/removeHeaders-eip.md) before the call, such as `removeHeaders("*", "Content-Type")` |
| Send `Cache-Control`, `Date` or another header that Camel leaves out | [Your own header filter](others/http-requests.md#_your_own_header_filter) |
| Not get the headers of the answer | `skipResponseHeaders=true` |
| See what is sent and what comes back | `logHttpActivity=true`, see [Log Requests and Answers](others/http-connections.md#_logging_http_activity) |

## Several Calls in One Route

After the first call, the body and the headers are the ones of the first answer. So a second call sends these to the other service, also headers such as `Set-Cookie`. Remove them, but keep the `Content-Type` when you send the body on. And set the method:

**Java**

```java
from("direct:report")
    .to("http://localhost:8080/orders/42?httpMethod=GET")
    .removeHeaders("*", "Content-Type")
    .to("http://localhost:8081/reports?httpMethod=POST");
```

**XML**

```xml
<route>
  <from uri="direct:report"/>
  <to uri="http://localhost:8080/orders/42?httpMethod=GET"/>
  <removeHeaders pattern="*" excludePattern="Content-Type"/>
  <to uri="http://localhost:8081/reports?httpMethod=POST"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:report
      steps:
        - to:
            uri: http://localhost:8080/orders/42
            parameters:
              httpMethod: GET
        - removeHeaders:
            pattern: "*"
            excludePattern: Content-Type
        - to:
            uri: http://localhost:8081/reports
            parameters:
              httpMethod: POST
```

To keep your body, and only add something from the answer, use [Enrich](eips/enrich-eip.md), or `variableReceive` on the `to` step, which puts the answer in a [variable](../../manual/variables.md).

An endpoint also remembers the cookies that it gets, and sends them with the next calls, for all messages. To turn this off, use `httpClient.cookieSpec=ignore`.

## A Call in an HTTP Route

When your route starts with an HTTP request, such as with [Platform HTTP](platform-http-component.md) or Rest DSL, the message has the headers of this request: `CamelHttpMethod`, `CamelHttpPath`, `CamelHttpQuery` and `CamelHttpUri`. The next call uses them. So it has another path and another method than you wrote, or fails with `Invalid url`.

Remove these headers before the call:

**Java**

```java
from("platform-http:/shop")
    .removeHeaders("CamelHttp*")
    .to("http://localhost:8080/orders?httpMethod=GET");
```

**XML**

```xml
<route>
  <from uri="platform-http:/shop"/>
  <removeHeaders pattern="CamelHttp*"/>
  <to uri="http://localhost:8080/orders?httpMethod=GET"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/shop
      steps:
        - removeHeaders:
            pattern: "CamelHttp*"
        - to:
            uri: http://localhost:8080/orders
            parameters:
              httpMethod: GET
```

 
| You want to | Use |
| --- | --- |
| Call the address as you wrote it | `removeHeaders("CamelHttp*")` as above, or the option `skipControlHeaders=true` |
| Forward the request, with its path, query and method | `bridgeEndpoint=true`. Then only `CamelHttpUri` is not used |
| Not send the HTTP headers and query parameters of the caller, as they are headers of the message too | `removeHeaders("*")` |

## When the Call Fails

For each answer that is not `200` to `299`, the step fails with an `HttpOperationFailedException`. It has the code and the body of the answer:

**Java**

```java
onException(HttpOperationFailedException.class)
    .handled(true)
    .log("The shop answered ${exception.statusCode}: ${exception.responseBody}");

from("direct:getOrder")
    .to("http://localhost:8080/orders/42?httpMethod=GET");
```

**XML**

```xml
<route>
  <from uri="direct:getOrder"/>
  <onException>
    <exception>org.apache.camel.http.base.HttpOperationFailedException</exception>
    <handled>
      <constant>true</constant>
    </handled>
    <log message="The shop answered ${exception.statusCode}: ${exception.responseBody}"/>
  </onException>
  <to uri="http://localhost:8080/orders/42?httpMethod=GET"/>
</route>
```

**YAML**

```yaml
- onException:
    exception:
      - org.apache.camel.http.base.HttpOperationFailedException
    handled:
      constant:
        expression: "true"
    steps:
      - log:
          message: "The shop answered ${exception.statusCode}: ${exception.responseBody}"
- route:
    from:
      uri: direct:getOrder
      steps:
        - to:
            uri: http://localhost:8080/orders/42
            parameters:
              httpMethod: GET
```

 
| You want to | Use |
| --- | --- |
| No exception, and check `CamelHttpResponseCode` yourself | `throwExceptionOnFailure=false` |
| That `404` is fine too | `okStatusCodeRange=200-299,404` |
| Go to the new address after a `301`, `302`, `307` or `308` | `followRedirects=true`. By default, this is a failure, with the address in `redirectLocation` |
| Try again | The [error handler](../../manual/error-handler.md) of Camel |

When there is no answer at all, you get another exception:

 
| Exception | What is wrong |
| --- | --- |
| `HttpHostConnectException` | Nobody listens on this address and port |
| `UnknownHostException` | The name of the host is wrong |
| `ConnectTimeoutException` | No connection in the time of `connectTimeout`, by default 3 minutes |
| `SocketTimeoutException` | No answer in the time of `responseTimeout` or `soTimeout`, by default 3 minutes |
> **Warning**
> 3 minutes is long. Set the timeouts to what your service needs, such as `connectTimeout=5000&responseTimeout=10000`. See [Timeouts, Proxy and Connections](others/http-connections.md).

NOTE: When the answer is `429` or `503`, the request is sent a second time by itself, also a `POST`. See [how to turn this off](others/http-connections.md#_requests_that_are_sent_again_on_429_and_503).

## More About HTTP

 
| Page | What is on it |
| --- | --- |
| [Request Bodies](others/http-requests.md) | How each type of body is sent, forms, uploading files, the charset, `QUERY` requests, and your own header filter |
| [Authentication and TLS](others/http-security.md) | User and password, a token, OAuth2, passwords from a vault, certificates |
| [Timeouts, Proxy and Connections](others/http-connections.md) | Timeouts, the connection pool, a proxy, requests that are sent again, cookies, logging, and all settings of the Apache HttpClient |
| [HTTP Session Handling](../../manual/http-session-handling.md) | Cookies for each exchange or for an instance |
| [Poll Enrich](eips/pollEnrich-eip.md), [Timer](timer-component.md) | To call a service every few seconds, start the route with a timer |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The HTTP endpoint is configured using URI syntax:

```
http://httpUri
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **httpUri** (common) | **Required** The URL of the HTTP endpoint: the URL to call for a producer, or the URL (host, port and path) to listen on for a consumer. |  | URI |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **disableStreamCache** (common) | Whether to turn off the caching of the raw HTTP stream. By default the consumer (camel-servlet, camel-jetty) copies the request body into a stream cache, so it can be read more than once, and the producer (camel-http) does the same with the response body. When true, the message body is the raw input stream, which can only be read once: use it to stream a large payload directly to a file or another store, or in a proxy route that does not read the body. The stream caching of the route (enabled by default) still copies the raw stream into a stream cache at the next step, unless the route has streamCache=false. The producer then closes the response stream when the exchange completes. | false | boolean |
| **headerFilterStrategy** (common (advanced)) | To use a custom HeaderFilterStrategy to filter the headers that are mapped between the Camel message and the HTTP request and response. |  | HeaderFilterStrategy |
| **bridgeEndpoint** (producer) | If true, the producer ignores the CamelHttpUri header and calls the URL of the endpoint, as a proxy or bridge route needs (the CamelHttpPath and CamelHttpQuery headers still apply). It also sends the request body as is, even with a gzip Content-Encoding, does not send headers that repeat the query parameters, and keeps no cookies. Set throwExceptionOnFailure to false as well to pass every response back to the caller. On a consumer it keeps a gzip request body compressed. | false | boolean |
| **connectionClose** (producer) | Whether to add the Connection: close header to the HTTP request, so the connection is closed after the response instead of being kept for reuse. | false | boolean |
| **httpMethod** (producer) | 
The HTTP method to use. When set, the CamelHttpMethod header cannot override it. When not set, the CamelHttpMethod header is used, otherwise GET when the URL has a query string or the body is empty, and POST when there is a body.

Enum values:

-   GET
    
-   POST
    
-   PUT
    
-   DELETE
    
-   HEAD
    
-   OPTIONS
    
-   TRACE
    
-   PATCH
    
-   QUERY
    





 |  | HttpMethods |
| **logHttpActivity** (producer) | Whether to log each HTTP request and response with a LoggingHttpActivityListener, when no httpActivityListener is set. To choose what is logged, set a LoggingHttpActivityListener of your own as httpActivityListener. | false | boolean |
| **multipartUpload** (producer) | Whether to send the message body as a multipart/form-data request with a single part, named by multipartUploadName, for example to upload a file. The part is text for a String body and binary otherwise. To send several parts, set an HttpEntity built with org.apache.hc.client5.http.entity.mime.MultipartEntityBuilder as the body, which is sent as it is. | false | boolean |
| **multipartUploadName** (producer) | The name of the part in the multipart/form-data request when multipartUpload is enabled. | data | String |
| **skipControlHeaders** (producer) | Whether to ignore the Camel control headers of the message: CamelHttpUri, CamelHttpPath, CamelHttpQuery, CamelHttpRawQuery, CamelRestHttpUri, CamelRestHttpQuery, CamelHttpMethod and CamelHttpProtocolVersion. Such headers, left by a previous HTTP component, would otherwise change the URI or the method of the request. | false | boolean |
| **skipRequestHeaders** (producer) | Whether to send none of the message headers as HTTP request headers, for an HTTP service that must not receive custom headers. The Content-Type header is still used for the request body. | false | boolean |
| **skipResponseHeaders** (producer) | Whether to not map the HTTP response headers to message headers. The CamelHttpResponseCode and CamelHttpResponseText headers are still set. | false | boolean |
| **throwExceptionOnFailure** (producer) | Whether to throw an HttpOperationFailedException when the response has a status code outside okStatusCodeRange. Set it to false to get every response as the message, whatever its status code. | true | boolean |
| **clearExpiredCookies** (producer (advanced)) | Whether to remove the expired cookies from the cookieStore before each request, so that the store does not keep growing. Not done when the component has cookieManagementDisabled or the endpoint has bridgeEndpoint. | true | boolean |
| **contentTypeCharsetEnabled** (producer (advanced)) | Whether to add the charset of the CamelCharsetName header or exchange property to the Content-Type of a String message body, when the Content-Type has no charset. The body is encoded with the charset of the Content-Type, or UTF-8. When false, CamelCharsetName is not used. | true | boolean |
| **cookieHandler** (producer (advanced)) | A CookieHandler, such as InstanceCookieHandler or ExchangeCookieHandler, that stores the cookies of the responses and sends them with the next requests, to keep an HTTP session. |  | CookieHandler |
| **cookieStore** (producer (advanced)) | A custom CookieStore that keeps the cookies of the HTTP responses and sends them with the next requests. By default the endpoint uses the cookieStore of the component, or else its own BasicCookieStore, in memory, shared by all its messages. With bridgeEndpoint, a cookieHandler, or an oauthProfile that acts on behalf of the caller of the exchange (a camel-oauth token exchange profile), the endpoint keeps no cookies and does not use it. |  | CookieStore |
| **copyHeaders** (producer (advanced)) | If true, the headers of the request message are copied to the response message, apart from HTTP protocol headers such as Content-Encoding and Location, and without overriding the headers of the HTTP response. If false, the response message only has the headers of the HTTP response. | true | boolean |
| **customHostHeader** (producer (advanced)) | The value of the Host header of the request, instead of the host and port of the request URI. preserveHostHeader, when the message has a Host header, takes precedence. |  | String |
| **deleteWithBody** (producer (advanced)) | Whether an HTTP DELETE request sends the message body. By default a DELETE request has no body. | false | boolean |
| **followRedirects** (producer (advanced)) | Whether HttpClient follows redirect responses (3xx with a Location header) to the new location. By default a redirect is not followed: the redirect response is the result, which fails with HttpOperationFailedException (with the redirect location) when throwExceptionOnFailure is enabled. | false | boolean |
| **getWithBody** (producer (advanced)) | Whether an HTTP GET request sends the message body. By default a GET request has no body. | false | boolean |
| **httpActivityListener** (producer (advanced)) | A custom HttpActivityListener that is called when a request is sent and when its response is received, for example to log the HTTP traffic. It is not called with a custom httpClient. |  | HttpActivityListener |
| **ignoreResponseBody** (producer (advanced)) | If true, the producer does not read the response body: the message body is null (also in the HttpOperationFailedException), and only the status code and headers of the response are mapped. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **okStatusCodeRange** (producer (advanced)) | The status codes which are considered a success response. The values are inclusive. Multiple ranges can be defined, separated by comma, e.g. 200-204,209,301-304. Each range must be a single number or from-to with the dash included. | 200-299 | String |
| **preserveHostHeader** (producer (advanced)) | If true, the producer sets the Host header of the HTTP request to the value of the Host message header (when there is one). In a reverse proxy, the downstream server then sees the host that the client called, so it can build correct URLs for the proxied service. | false | boolean |
| **userAgent** (producer (advanced)) | The User-Agent header that HttpClient adds to the requests that do not have one already, for example from a User-Agent message header. |  | String |
| **clientBuilder** (advanced) | A custom HttpClientBuilder from which the endpoint builds its HttpClient, instead of the builder that the component creates. The settings that the component makes on its builder are then not applied: the httpClient. options, the timeouts other than soTimeout, the \*Disabled options, and the redirect handling that is off without followRedirects (HttpClient follows redirects by default). |  | HttpClientBuilder |
| **clientConnectionManager** (advanced) | A custom HttpClientConnectionManager for this endpoint, instead of the connection pool that the component creates for it. The options for the connection pool, the TLS and the sockets (such as maxTotalConnections, sslContextParameters and soTimeout) are then not applied. The endpoint closes it when it stops. |  | HttpClientConnectionManager |
| **connectionsPerRoute** (advanced) | The maximum number of connections to the same route (the scheme, host and port of the target, and the proxy) in the connection pool of this endpoint, instead of the value of the component. | 20 | int |
| **httpClient** (advanced) | A custom HttpClient for the producer, instead of the one that the endpoint builds. The options that configure the HttpClient (such as the timeouts, the connection pool, TLS, authentication, proxy, cookieStore, oauthProfile and httpActivityListener) are not applied to it. The endpoint closes it when it stops. |  | HttpClient |
| **httpClientConfigurer** (advanced) | A custom HttpClientConfigurer that is called with the HttpClientBuilder of the endpoint before the HttpClient is built, for example to configure authentication. It replaces the httpClientConfigurer of the component; the configuration for the auth, proxy and oauth2 options is still applied. |  | HttpClientConfigurer |
| **httpClientOptions** (advanced) | Options of the HttpClient as key/value pairs with the httpClient. prefix, such as httpClient.maxRedirects=5 or httpClient.expectContinueEnabled=true. Each option sets the property of that name on the HttpClientBuilder or, when it has none, on the RequestConfig.Builder. An unknown option fails the creation of the endpoint. This is a multi-value option with prefix: httpClient. |  | Map |
| **httpConnectionOptions** (advanced) | Socket options for the connections of the endpoint as key/value pairs with the httpConnection. prefix, such as httpConnection.tcpNoDelay=true or httpConnection.soKeepAlive=true. Each option sets the property of that name on the SocketConfig.Builder. Not applied with a custom clientConnectionManager. This is a multi-value option with prefix: httpConnection. |  | Map |
| **httpContext** (advanced) | A custom HttpContext, instead of the one of the component. Each request runs in a new context that has this one as parent: HttpClient reads attributes from it (such as an AuthCache, a CookieStore or a user token), but the attributes set during a request are not kept in it. |  | HttpContext |
| **maxTotalConnections** (advanced) | The maximum number of connections in the connection pool of this endpoint, instead of the value of the component. A request that finds no free connection waits up to connectionRequestTimeout. | 200 | int |
| **useSystemProperties** (advanced) | Whether HttpClient takes its defaults from the JVM system properties: the proxy (http.proxyHost, https.proxyHost and http.nonProxyHosts, through the default ProxySelector), the User-Agent (http.agent), connection reuse (http.keepAlive), the credentials of the default java.net.Authenticator and, without sslContextParameters, the key store and trust store of the TLS connections (javax.net.ssl.\*). | false | boolean |
| **nonProxyHosts** (proxy) | Comma-separated list of hosts that are called directly, not through the proxy. Supports the \* wildcard, e.g. localhost,**.example.com,192.168.**. The matching is case-insensitive. |  | String |
| **proxyAuthDomain** (proxy) | **Deprecated** The domain for NTLM authentication with the proxy server. Setting it selects NTLM credentials. |  | String |
| **proxyAuthHost** (proxy) | **Deprecated** Deprecated: use proxyHost. The host of the proxy server; it takes precedence over proxyHost. |  | String |
| **proxyAuthMethod** (proxy) | 

The proxy authentication method: Basic, Bearer or NTLM (NTLM is deprecated). This option is not used: the proxy credentials are username and password credentials, or NTLM credentials when proxyAuthDomain is set.

Enum values:

-   Basic
    
-   Bearer
    
-   NTLM
    





 |  | String |
| **proxyAuthNtHost** (proxy) | **Deprecated** The workstation name for NTLM authentication with the proxy server. |  | String |
| **proxyAuthPassword** (proxy) | The password for authentication with the proxy server. |  | String |
| **proxyAuthPort** (proxy) | **Deprecated** Deprecated: use proxyPort. The port of the proxy server; it takes precedence over proxyPort. |  | int |
| **proxyAuthScheme** (proxy) | 

Proxy server connection protocol scheme. Defaults to http regardless of the target endpoint scheme, because most corporate HTTP proxies expect a plain HTTP connection on their listener port.

Enum values:

-   http
    
-   https
    





 | http | String |
| **proxyAuthUsername** (proxy) | The username for authentication with the proxy server. It is used only together with proxyAuthPassword. |  | String |
| **proxyHost** (proxy) | The host of the HTTP proxy server. The proxy is used only when proxyPort is set too. |  | String |
| **proxyPort** (proxy) | The port of the HTTP proxy server. |  | int |
| **authBearerToken** (security) | The bearer token for Bearer authentication; it is used only when authMethod is Bearer. |  | String |
| **authDomain** (security) | **Deprecated** The domain for NTLM authentication. Setting it also selects NTLM. |  | String |
| **authenticationPreemptive** (security) | If this option is true, camel-http sends the Basic credentials or the Bearer token with the first request, without waiting for the server to ask for them with a 401 response. The request fails when no credentials are configured. | false | boolean |
| **authHost** (security) | **Deprecated** The host that the credentials are offered to, on any port. When not set, they are only offered to the scheme, host and port of the endpoint URL. With NTLM it is also the workstation name. |  | String |
| **authMethod** (security) | 

The authentication method: Basic, Bearer or NTLM (NTLM is deprecated). Bearer sends authBearerToken, NTLM uses authUsername, authPassword and authDomain, and otherwise authUsername and authPassword are used as username and password credentials. Unless authenticationPreemptive is enabled, the credentials are only sent when the server asks for them with a 401 response.

Enum values:

-   Basic
    
-   Bearer
    
-   NTLM
    





 |  | String |
| **authPassword** (security) | The password for Basic or NTLM authentication. |  | String |
| **authUsername** (security) | The username for Basic or NTLM authentication. It is used only together with authPassword. |  | String |
| **hostnameVerificationPolicy** (security) | 

How the host name in the certificate of the server is verified. CLIENT (the default) uses only x509HostnameVerifier, after the TLS handshake, so a NoopHostnameVerifier turns the check off. BUILTIN uses only the check of the JSSE provider (the JDK), during the handshake, and ignores x509HostnameVerifier. BOTH runs the JSSE check and then x509HostnameVerifier, so a NoopHostnameVerifier cannot turn the check off. BOTH is the safer choice when no custom verifier is needed.

Enum values:

-   CLIENT
    
-   BUILTIN
    
-   BOTH
    





 | CLIENT | HostnameVerificationPolicy |
| **oauth2BodyAuthentication** (security) | Whether to send the OAuth2 client ID and client secret in the body of the token request (client\_secret\_post) instead of in an HTTP Basic Authorization header (client\_secret\_basic). | false | boolean |
| **oauth2CachedTokensDefaultExpirySeconds** (security) | How long, in seconds, a cached OAuth2 token stays valid when the token response has no expires\_in field. With 0 or less such a token is not cached. | 3600 | long |
| **oauth2CachedTokensExpirationMarginSeconds** (security) | How many seconds before its expiry a cached OAuth2 token is no longer used and a new one is requested, to allow for the time a request takes to reach the server. Raise it when the token endpoint answers slowly or the tokens expire quickly: with a margin too small, the server can reject a token that expired on the way with a 4xx response. | 5 | long |
| **oauth2CachedTokensKey** (security) | 

How cached OAuth2 tokens are shared between requests when oauth2CacheTokens is enabled. FULL\_URI uses one token per request URI including the query, HOST\_AND\_PATH one per path, and HOST\_ONLY one per scheme, host and port. The token request does not depend on the request URI, so HOST\_AND\_PATH and HOST\_ONLY request fewer tokens.

Enum values:

-   HOST\_ONLY
    
-   HOST\_AND\_PATH
    
-   FULL\_URI
    





 | HOST\_ONLY | OAuth2CachedTokensKey |
| **oauth2CacheTokens** (security) | Whether to cache the OAuth2 access tokens and reuse them until they expire. When false, the producer gets a new token for every request. | false | boolean |
| **oauth2ClientId** (security) | The OAuth2 client ID. The producer gets an access token from oauth2TokenEndpoint with the client credentials grant, and sends it as a bearer token, only when oauth2ClientId, oauth2ClientSecret and oauth2TokenEndpoint are all set. |  | String |
| **oauth2ClientSecret** (security) | The OAuth2 client secret. |  | String |
| **oauth2ResourceIndicator** (security) | The OAuth2 resource indicator (RFC 8707), sent as the resource parameter of the token request. |  | String |
| **oauth2Scope** (security) | The OAuth2 scope, sent as the scope parameter of the token request. |  | String |
| **oauth2TokenEndpoint** (security) | The URL of the OAuth2 token endpoint, which the producer calls with the client credentials grant to get an access token. |  | String |
| **oauthProfile** (security) | The name of a camel-oauth profile to use for outgoing requests. When set, a bearer token is resolved per HTTP request using the named profile (properties under camel.oauth.NAME.\*) and injected as an Authorization: Bearer header. Requires camel-oauth on the classpath. The token is only attached to requests directed at the endpoint’s own authority; redirects to a different host or port do not receive it. |  | String |
| **sslContextParameters** (security) | The SSLContextParameters (key store, trust store, protocols and cipher suites) for the TLS connections of this endpoint, instead of those of the component. With it, the endpoint uses https, also when its URI starts with http. Not applied with a custom clientConnectionManager. |  | SSLContextParameters |
| **x509HostnameVerifier** (security) | The HostnameVerifier that checks the host name in the certificate of the server, after the TLS handshake, instead of the one of the component (DefaultHostnameVerifier by default). NoopHostnameVerifier turns the check off, which is insecure. Not used with hostnameVerificationPolicy BUILTIN. |  | HostnameVerifier |
| **oauth2CachedTokensKeyResolver** (security (advanced)) | To use a custom strategy to compute the key of cached OAuth2 tokens when oauth2CacheTokens is enabled. When set, oauth2CachedTokensKey is not used. |  | OAuth2CachedTokensKeyResolver |
| **connectionRequestTimeout** (timeout) | The time (in millis) to wait for a free connection of the connection pool, when maxTotalConnections or connectionsPerRoute connections are in use; the request then fails with ConnectionRequestTimeoutException. Zero does not wait: the request fails at once when no connection is free. | 180000 | long |
| **connectTimeout** (timeout) | The time (in millis) to wait until a new connection to the server, or to the proxy, is established, including its TLS handshake. Zero means no timeout. | 180000 | long |
| **responseTimeout** (timeout) | The socket timeout (in millis) while a request runs, instead of soTimeout: the maximum time to wait for data on a read. Zero (the default) means not set, so soTimeout applies. | 0 | long |
| **soTimeout** (timeout) | The socket timeout (SO\_TIMEOUT, in millis) of the connections: the maximum time to wait for data on a read, while waiting for the response and while reading it. Zero means no timeout. When responseTimeout is set, it replaces this timeout while a request runs. | 180000 | long |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.http.`

All 53 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **logHttpActivity** (producer) | Whether to log each HTTP request and response with a LoggingHttpActivityListener, when no httpActivityListener is set. To choose what is logged, set a LoggingHttpActivityListener of your own as httpActivityListener. | false | boolean |
| **skipControlHeaders** (producer) | Whether to ignore the Camel control headers of the message: CamelHttpUri, CamelHttpPath, CamelHttpQuery, CamelHttpRawQuery, CamelRestHttpUri, CamelRestHttpQuery, CamelHttpMethod and CamelHttpProtocolVersion. Such headers, left by a previous HTTP component, would otherwise change the URI or the method of the request. | false | boolean |
| **skipRequestHeaders** (producer) | Whether to send none of the message headers as HTTP request headers, for an HTTP service that must not receive custom headers. The Content-Type header is still used for the request body. | false | boolean |
| **skipResponseHeaders** (producer) | Whether to not map the HTTP response headers to message headers. The CamelHttpResponseCode and CamelHttpResponseText headers are still set. | false | boolean |
| **contentTypeCharsetEnabled** (producer (advanced)) | Whether to add the charset of the CamelCharsetName header or exchange property to the Content-Type of a String message body, when the Content-Type has no charset. The body is encoded with the charset of the Content-Type, or UTF-8. When false, CamelCharsetName is not used. | true | boolean |
| **cookieStore** (producer (advanced)) | A custom CookieStore for the endpoints that have no cookieStore of their own, instead of a BasicCookieStore (in memory) per endpoint. An endpoint with bridgeEndpoint, a cookieHandler, or an oauthProfile that acts on behalf of the caller of the exchange (a camel-oauth token exchange profile) keeps no cookies and does not use it. |  | CookieStore |
| **copyHeaders** (producer (advanced)) | Whether to copy the headers of the request message to the response message, except the HTTP protocol headers such as Content-Type and Content-Length; a header of the HTTP response with the same name wins. When false, the response message has only the headers of the HTTP response. | true | boolean |
| **followRedirects** (producer (advanced)) | Whether HttpClient follows redirect responses (3xx with a Location header) to the new location. By default a redirect is not followed: the redirect response is the result, which fails with HttpOperationFailedException (with the redirect location) when throwExceptionOnFailure is enabled. | false | boolean |
| **httpActivityListener** (producer (advanced)) | **Autowired** A custom HttpActivityListener for the endpoints that have no httpActivityListener of their own. It is called when a request is sent and when its response is received, for example to log the HTTP traffic. |  | HttpActivityListener |
| **responsePayloadStreamingThreshold** (producer (advanced)) | The maximum size in bytes, by its Content-Length, of a response body that is read into a byte array. A larger body, or one without Content-Length, is read into a stream cache. Zero or a negative value always uses the stream cache. With disableStreamCache, the body is always the response stream. | 8192 | int |
| **userAgent** (producer (advanced)) | The User-Agent header that HttpClient adds to the requests that do not have one already, for example from a User-Agent message header. |  | String |
| **allowJavaSerializedObject** (advanced) | Whether to allow Java serialization of a message body with Content-Type application/x-java-serialized-object: a consumer deserializes such a request body and can write a Java object as such a response, and the HTTP producer deserializes such a response body. When not allowed, such a body that is received is dropped (null). This is turned off by default: if you enable it, be aware that Java deserializes the data that the other side sends, which can be a security risk. | false | boolean |
| **authCachingDisabled** (advanced) | Whether to disable the authentication cache of HttpClient. After a successful authentication, the cache lets the next requests to the same host send the credentials without waiting for a 401 challenge. The cache is kept in the HTTP context of the request, which camel-http creates for each message, so it lasts for one message (its retries and redirects), unless the httpContext option holds an AuthCache. | false | boolean |
| **automaticRetriesDisabled** (advanced) | Whether to disable the automatic retries of HttpClient. By default HttpClient retries a request once: after some I/O errors (such as NoHttpResponseException, but not a timeout) when the method is idempotent, and after a 429 (Too Many Requests) or 503 (Service Unavailable) response, waiting as long as its Retry-After header asks (1 second without it). A long Retry-After can make the request appear to hang. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **clientConnectionManager** (advanced) | A shared HttpClientConnectionManager for all the endpoints of this component, instead of a connection pool per endpoint. The options for the connection pool, the TLS and the sockets (such as maxTotalConnections, connectionsPerRoute, connectionTimeToLive, sslContextParameters, x509HostnameVerifier and soTimeout) are then not applied: configure them on this connection manager. The component closes it when it stops. |  | HttpClientConnectionManager |
| **connectionIdleTimeout** (advanced) | The maximum time (in millis) a pooled connection can stay idle and still be reused. A connection idle for longer is closed when it would be reused, and the request opens a new one, whatever Keep-Alive timeout the server announced. Set it below the idle timeout of a NAT, firewall or load balancer that drops idle connections silently: the next request on such a connection would otherwise wait for the read timeout and fail. Zero (the default) or a negative value means no limit. |  | long |
| **connectionsPerRoute** (advanced) | The maximum number of connections to the same route (the scheme, host and port of the target, and the proxy) in the connection pool of an endpoint. | 20 | int |
| **connectionStateDisabled** (advanced) | Whether to disable the connection state tracking of HttpClient. By default a pooled connection that carries a user identity (the principal of an NTLM authentication or of a TLS client certificate) is reused only by a request with the same identity. camel-http starts each message with a new HTTP context, which has no identity, so such connections are not reused unless this option is enabled. | false | boolean |
| **connectionTimeToLive** (advanced) | The maximum lifetime (in millis) of a pooled connection, counted from when it was opened, whether busy or idle: an older connection is closed instead of being reused. A negative value (the default) means no limit, and zero means that a connection is never reused. |  | long |
| **contentCompressionDisabled** (advanced) | Whether to disable the content compression of HttpClient: it then sends no Accept-Encoding header and does not decompress the response body. The producer still decompresses a gzip body, unless bridgeEndpoint is enabled. | false | boolean |
| **cookieManagementDisabled** (advanced) | Whether to disable the cookie management of HttpClient: it then neither keeps the cookies of the responses nor sends the cookies of the cookie store, and clearExpiredCookies does nothing. A Cookie message header is still sent. | false | boolean |
| **defaultUserAgentDisabled** (advanced) | Whether HttpClient sends no default User-Agent header (Apache-HttpClient and its version) when the userAgent option is not set. | false | boolean |
| **httpBinding** (advanced) | To use a custom HttpBinding for the consumers of this component, which reads the HTTP servlet request into the Camel message and writes the Camel message to the HTTP servlet response. The HTTP producer (camel-http) does not use it. |  | HttpBinding |
| **httpClientConfigurer** (advanced) | The HttpClientConfigurer for the endpoints that have no httpClientConfigurer of their own. It is called with the HttpClientBuilder of the endpoint before the HttpClient is built, for example to configure authentication. |  | HttpClientConfigurer |
| **httpConfiguration** (advanced) | A shared HttpConfiguration with default options for the endpoints that this component creates; an option set on the endpoint takes precedence. Only the HTTP producer (camel-http) uses it, and only its authentication options (authMethod, which must be set, with the credentials) configure the HTTP client. The consumer components ignore it. |  | HttpConfiguration |
| **httpContext** (advanced) | A custom HttpContext for the endpoints that have no httpContext of their own. Each request runs in a new context that has this one as parent: HttpClient reads attributes from it (such as an AuthCache, a CookieStore or a user token), but the attributes set during a request are not kept in it. |  | HttpContext |
| **maxTotalConnections** (advanced) | The maximum number of connections in the connection pool of an endpoint (each endpoint has its own pool, unless clientConnectionManager is set). A request that finds no free connection waits up to connectionRequestTimeout. | 200 | int |
| **redirectHandlingDisabled** (advanced) | Whether to disable the redirect handling of HttpClient, so that redirects are never followed, even with followRedirects enabled. Without followRedirects, redirects are not followed anyway. | false | boolean |
| **useSystemProperties** (advanced) | Whether HttpClient takes its defaults from the JVM system properties: the proxy (http.proxyHost, https.proxyHost and http.nonProxyHosts, through the default ProxySelector), the User-Agent (http.agent), connection reuse (http.keepAlive), the credentials of the default java.net.Authenticator and, without sslContextParameters, the key store and trust store of the TLS connections (javax.net.ssl.\*). | false | boolean |
| **validateAfterInactivity** (advanced) | The time (in millis) a pooled connection must have been idle before it is checked, prior to its reuse, for having been closed by the server. A request sent on a connection that the server closed fails with NoHttpResponseException, and HttpClient retries it only for idempotent methods. Zero checks the connection before each reuse, at the cost of a read of up to 1 millisecond per request; a negative value disables the check. The check cannot see a connection that a NAT or firewall dropped silently: use connectionIdleTimeout for that. | 2000 | long |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **nonProxyHosts** (proxy) | Comma-separated list of hosts that should bypass the proxy. Supports wildcards, e.g., localhost,**.example.com,192.168.**. |  | String |
| **proxyAuthDomain** (proxy) | The domain for NTLM authentication with the proxy server (NTLM is deprecated). When set, the proxy credentials are NTLM credentials (NTCredentials). |  | String |
| **proxyAuthHost** (proxy) | **Deprecated** Deprecated: use proxyHost. The host name of the HTTP proxy server; when set, it takes precedence over proxyHost. |  | String |
| **proxyAuthMethod** (proxy) | 
The authentication method for the proxy server: Basic, Digest or NTLM (NTLM is deprecated). camel-http does not use this option: HttpClient uses the method that the proxy asks for in its 407 response, with NTLM credentials (NTCredentials) when proxyAuthDomain is set.

Enum values:

-   Basic
    
-   Digest
    
-   NTLM
    





 |  | String |
| **proxyAuthNtHost** (proxy) | The workstation name for NTLM authentication with the proxy server, used together with proxyAuthDomain (NTLM is deprecated). |  | String |
| **proxyAuthPassword** (proxy) | The password for authentication with the proxy server, used together with proxyAuthUsername. |  | String |
| **proxyAuthPort** (proxy) | **Deprecated** Deprecated: use proxyPort. The port of the HTTP proxy server; when set, it takes precedence over proxyPort. |  | Integer |
| **proxyAuthScheme** (proxy) | 

Proxy server connection protocol scheme. Defaults to http regardless of the target endpoint scheme, because most corporate HTTP proxies expect a plain HTTP connection on their listener port.

Enum values:

-   http
    
-   https
    





 | http | String |
| **proxyAuthUsername** (proxy) | The username for authentication with the proxy server, used together with proxyAuthPassword. |  | String |
| **proxyHost** (proxy) | The host name of the HTTP proxy server. A proxy is used only when both proxyHost and proxyPort are set. |  | String |
| **proxyPort** (proxy) | The port of the HTTP proxy server. |  | Integer |
| **deserializationFilter** (security) | Sets an ObjectInputFilter pattern (jdk.serialFilter syntax) applied when deserializing Java objects from requests or responses with Content-Type application/x-java-serialized-object (only used when allowJavaSerializedObject or transferException is enabled). When not set, the JVM-wide jdk.serialFilter is used if present; otherwise a default filter is applied that rejects java.net.**, allows java.**, javax.\* and org.apache.camel.\*, and rejects every other class. |  | String |
| **hostnameVerificationPolicy** (security) | 

How the host name in the certificate of the server is verified. CLIENT (the default) uses only x509HostnameVerifier, after the TLS handshake, so a NoopHostnameVerifier turns the check off. BUILTIN uses only the check of the JSSE provider (the JDK), during the handshake, and ignores x509HostnameVerifier. BOTH runs the JSSE check and then x509HostnameVerifier, so a NoopHostnameVerifier cannot turn the check off. BOTH is the safer choice when no custom verifier is needed.

Enum values:

-   CLIENT
    
-   BUILTIN
    
-   BOTH
    





 | CLIENT | HostnameVerificationPolicy |
| **sslContextParameters** (security) | The SSLContextParameters (key store, trust store, protocols and cipher suites) for the TLS connections of the endpoints that have no sslContextParameters of their own. An endpoint that has SSLContextParameters uses https, also when its URI starts with http. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Whether the https endpoints that have no sslContextParameters (and whose component has none) use the global SSLContextParameters of the CamelContext. | false | boolean |
| **x509HostnameVerifier** (security) | The HostnameVerifier that checks the host name in the certificate of the server, after the TLS handshake: DefaultHostnameVerifier (the default) or a custom one. NoopHostnameVerifier turns the check off, which is insecure. Not used with hostnameVerificationPolicy BUILTIN. |  | HostnameVerifier |
| **connectionRequestTimeout** (timeout) | The time (in millis) to wait for a free connection of the connection pool, when maxTotalConnections or connectionsPerRoute connections are in use; the request then fails with ConnectionRequestTimeoutException. Zero does not wait: the request fails at once when no connection is free. It can be set on the endpoint too. | 180000 | long |
| **connectTimeout** (timeout) | The time (in millis) to wait until a new connection to the server, or to the proxy, is established, including its TLS handshake. Zero means no timeout. It can be set on the endpoint too. | 180000 | long |
| **responseTimeout** (timeout) | The socket timeout (in millis) while a request runs, instead of soTimeout: the maximum time to wait for data on a read. Zero (the default) means not set, so soTimeout applies. It can be set on the endpoint too. |  | long |
| **soTimeout** (timeout) | The socket timeout (SO\_TIMEOUT, in millis) of the connections: the maximum time to wait for data on a read, while waiting for the response and while reading it. Zero means no timeout. When responseTimeout is set, it replaces this timeout while a request runs. It can be set on the endpoint too. | 180000 | long |

## Message Headers

The HTTP component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **Content-Encoding** (producer) Constant: [`CONTENT_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#CONTENT_ENCODING) | The Content-Encoding of the request body: with gzip, the producer compresses a text, byte array or stream body (not with bridgeEndpoint). On the response message, the Content-Encoding of the HTTP response, which is removed when HttpClient has decompressed the body. |  | String |
| **CamelHttpResponseCode** (producer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_RESPONSE_CODE) | The HTTP status code of the response, such as 200. It is also set when the request fails with HttpOperationFailedException. |  | int |
| **CamelHttpResponseText** (producer) Constant: [`HTTP_RESPONSE_TEXT`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_RESPONSE_TEXT) | The reason phrase of the HTTP response, such as OK. |  | String |
| **CamelHttpQuery** (producer) Constant: [`HTTP_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_QUERY) | The query string of the request, such as a=1&b=2 (without the ?), instead of the query of the endpoint URI. CamelHttpRawQuery takes precedence over it. A query string makes the method GET, unless the httpMethod option or the CamelHttpMethod header sets it. |  | String |
| **CamelHttpProtocolVersion** (producer) Constant: [`HTTP_PROTOCOL_VERSION`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_PROTOCOL_VERSION) | The HTTP protocol version of the request, such as HTTP/1.0 (HTTP/1.1 by default). |  | String |
| **Host** (producer) Constant: [`HTTP_HEADER_HOST`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_HEADER_HOST) | The Host header of the incoming request. The producer sends it as the Host header of the request only when preserveHostHeader is enabled. |  | String |
| **CamelRestHttpUri** (producer) Constant: [`REST_HTTP_URI`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#REST_HTTP_URI) | The URI to call, set by the REST producer. It takes precedence over CamelHttpUri and the endpoint URI (also with bridgeEndpoint), and the producer removes the header when it uses it. |  | String |
| **CamelHttpUri** (producer) Constant: [`HTTP_URI`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_URI) | The URI of the HTTP server to call, instead of the endpoint URI. It is only the address of the server: endpoint options in it, such as security options, are not applied. When the endpoint URI has a query, that query is used instead of the query of this URI. Ignored with bridgeEndpoint. |  | String |
| **CamelHttpPath** (producer) Constant: [`HTTP_PATH`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_PATH) | A path to append to the path of the endpoint URI (or of CamelHttpUri), before the query. A leading slash is ignored, so the path is always relative to the path of the endpoint URI. |  | String |
| **CamelRestHttpQuery** (producer) Constant: [`REST_HTTP_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#REST_HTTP_QUERY) | The query string, set by the REST producer. It takes precedence over CamelHttpRawQuery, CamelHttpQuery and the query of the endpoint URI, and the producer removes the header when it uses it. |  | String |
| **CamelHttpRawQuery** (producer) Constant: [`HTTP_RAW_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_RAW_QUERY) | The query string of the request, as for CamelHttpQuery, which this header takes precedence over. Unlike CamelHttpQuery, it does not make the method GET. |  | String |
| **CamelHttpMethod** (producer) Constant: [`HTTP_METHOD`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_METHOD) | 
The HTTP method of the request, such as GET or POST, when the httpMethod option is not set. Without both, the method is GET when there is a query string (CamelHttpQuery, or the query of CamelHttpUri or of the endpoint URI) or the message has no body, and POST otherwise.

Enum values:

-   GET
    
-   PATCH
    
-   POST
    
-   PUT
    
-   DELETE
    
-   HEAD
    
-   OPTIONS
    
-   TRACE
    
-   QUERY
    





 |  | HttpMethods |
| **CamelHttpCharacterEncoding** (producer) Constant: [`HTTP_CHARACTER_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#HTTP_CHARACTER_ENCODING) | The character encoding of a request received by an HTTP consumer, such as camel-servlet. The camel-http producer does not use it. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-http/latest/org/apache/camel/component/http/HttpConstants.html#CONTENT_TYPE) | The Content-Type of the request body, such as application/json; charset=UTF-8. On the response message, the Content-Type of the HTTP response. |  | String |

## Message Body

The message body at each side of the HTTP component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `null`, `text`, `bytes`, `stream` or `file` | The request body: text, bytes, a stream or a file. A Map or a List fails: marshal it first. Without httpMethod, no body sends a GET and a body a POST. |
| **Producer output** | `bytes`, `stream` or `null` | The response body: a byte array when its Content-Length is at most responsePayloadStreamingThreshold (8192), otherwise the stream cache (the stream itself with disableStreamCache); null for a response without a body. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).