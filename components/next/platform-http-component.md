# Platform HTTP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Start a route with an HTTP request. The route uses the HTTP server that is there already: the one of Spring Boot or Quarkus, or the one that comes with Camel.

> **Tip**
> For an API with several operations, use the [Rest DSL](../../manual/rest-dsl.md), which uses this component. To call another HTTP service, use [HTTP](http-component.md). See also [Which one should I use](../../manual/choosing.md#_http).

-   **Category**: HTTP
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 3.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/platform-http.md), [Quarkus](../../camel-quarkus/next/reference/extensions/platform-http.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-platform-http</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-platform-http-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-platform-http</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-platform-http` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (29) | [Component Options](#_generated_component) (8) | [Message Headers](#_generated_headers) (16) | [Message Body](#_generated_body)

## Example

**Java**

```java
from("platform-http:/orders/{id}?httpMethodRestrict=GET")
    .setBody(simple("Order ${header.id} is on its way (language ${header.lang})"))
    .setHeader("Content-Type", constant("text/plain"));
```

**XML**

```xml
<route>
  <from uri="platform-http:/orders/{id}?httpMethodRestrict=GET"/>
  <setBody>
    <simple>Order ${header.id} is on its way (language ${header.lang})</simple>
  </setBody>
  <setHeader name="Content-Type">
    <constant>text/plain</constant>
  </setHeader>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders/{id}
      parameters:
        httpMethodRestrict: GET
      steps:
        - setBody:
            expression:
              simple:
                expression: "Order ${header.id} is on its way (language ${header.lang})"
        - setHeader:
            name: Content-Type
            expression:
              constant:
                expression: text/plain
```

With `camel run`, the server starts by itself on port 8080. In Camel Main, turn it on with `camel.server.enabled=true`. Try it:

```text
$ curl "http://localhost:8080/orders/42?lang=da"
Order 42 is on its way (language da)
```

## Read the Request

 
| From the request | In the route |
| --- | --- |
| Path parameter, `/orders/{id}` | The header `id` |
| Query parameter, `?lang=da` | The header `lang` |
| HTTP header, such as `X-Customer` | The header with the same name |
| The body | The body, as a stream or bytes that Camel converts to text, or that an `unmarshal` reads |
| Fields of a form | The body is a `Map` of the fields, and each field is also a header |
| One uploaded file | The body, see [File Uploads](#_file_attachments_handling) |
| The method, the path, and the complete query | The headers `CamelHttpMethod`, `CamelHttpPath` and `CamelHttpQuery` |

An endpoint serves only its own path. With `matchOnUriPrefix=true`, it also serves all paths below it.

> **Warning**
> All of this comes from outside. Check a value before you use it in a file name, in an SQL statement or in the address of an endpoint.

## Send the Answer

The body at the end of the route is the answer. Its status is `200`, or `204` when there is no body. To send another one, set the header `CamelHttpResponseCode`.

> **Warning**
> All headers that the message has at the end of the route are sent back. This includes the query parameters, the form fields, the client’s own headers, and the `Content-Type` of the request. Without the `removeHeaders` in this example, the plain text would go out as `application/json`.

This route takes an order as JSON, and answers with the status `201`:

**Java**

```java
from("platform-http:/orders?httpMethodRestrict=POST&consumes=application/json")
    .unmarshal().json()
    .log("New order for ${body[item]}")
    .removeHeaders("*")
    .setHeader("CamelHttpResponseCode", constant(201))
    .setHeader("Content-Type", constant("text/plain"))
    .setBody(simple("Ordered: ${body[item]}"));
```

**XML**

```xml
<route>
  <from uri="platform-http:/orders?httpMethodRestrict=POST&amp;consumes=application/json"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="New order for ${body[item]}"/>
  <removeHeaders pattern="*"/>
  <setHeader name="CamelHttpResponseCode">
    <constant>201</constant>
  </setHeader>
  <setHeader name="Content-Type">
    <constant>text/plain</constant>
  </setHeader>
  <setBody>
    <simple>Ordered: ${body[item]}</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: POST
        consumes: application/json
      steps:
        - unmarshal:
            json: {}
        - log:
            message: "New order for ${body[item]}"
        - removeHeaders:
            pattern: "*"
        - setHeader:
            name: CamelHttpResponseCode
            expression:
              constant:
                expression: "201"
        - setHeader:
            name: Content-Type
            expression:
              constant:
                expression: text/plain
        - setBody:
            expression:
              simple:
                expression: "Ordered: ${body[item]}"
```

```text
$ curl -i -H "Content-Type: application/json" -d '{"item": "Mug"}' http://localhost:8080/orders
HTTP/1.1 201 Created
Content-Type: text/plain

Ordered: Mug
```

An object in the body, such as a `Map`, is not written as JSON by itself. Add a `marshal` as the last step, or use the [Rest DSL](../../manual/rest-dsl.md) with its binding. Otherwise, the client gets a `500`.

### When Camel Answers Itself

 
| Status | When |
| --- | --- |
| `404` | No route has this path |
| `405` | The path exists, but not for this method (`httpMethodRestrict`) |
| `406`, `415` | The client does not accept what the route `produces`, or sends something else than it `consumes` |
| `413` | The body is larger than the server allows. For Camel Main and `camel run`, see `camel.server.maxBodySize` in [Platform HTTP Main](others/platform-http-main.md#_file_uploads) |
| `500` | The route failed, and no [onException](../../manual/exception-clause.md) handled it. The body is empty |
| `503` | The route took longer than the `requestTimeout`. The route still runs to its end. By default, there is no timeout |

To send a useful error to the client, such as a `400` with a text, handle the exception as in [Exception Clause](../../manual/exception-clause.md).

With `muteException=false`, the client gets the Java stack trace. Do not use this in production.

## Server and Port

  
| Runtime | Server | Port |
| --- | --- | --- |
| `camel run` | Comes with Camel. Starts when a route needs it | `camel run --port=8090`, or `camel.server.port` |
| Camel Main | [Platform HTTP Main](others/platform-http-main.md). Add the dependency `camel-platform-http-main`, and turn it on with `camel.server.enabled=true` | `camel.server.port` |
| Spring Boot | The one of Spring Boot, such as Tomcat | `server.port` |
| Quarkus | The one of Quarkus | `quarkus.http.port` |

TLS, the largest size of a request and the login are settings of this server.

To serve some routes on another port with other settings, use a component that starts its own server, such as [Netty HTTP](netty-http-component.md), [Jetty](jetty-component.md) or [Undertow](undertow-component.md), for example `from("netty-http:http://0.0.0.0:8090/upload?chunkedMaxContentLength=104857600")`.

## File Uploads

When a client uploads one file (`multipart/form-data`), the body is the file, and these headers say more about it:

 
| Header | What it is |
| --- | --- |
| `CamelFileName` | The name of the file, without a path |
| `CamelFileContentType` | Its content type |
| `CamelFileLength` | Its size in bytes |

This route saves it in the folder `uploads`:

**Java**

```java
from("platform-http:/upload?httpMethodRestrict=POST&fileNameExtWhitelist=txt,pdf")
    .to("file:uploads")
    .removeHeaders("*")
    .setBody(constant("Thank you"));
```

**XML**

```xml
<route>
  <from uri="platform-http:/upload?httpMethodRestrict=POST&amp;fileNameExtWhitelist=txt,pdf"/>
  <to uri="file:uploads"/>
  <removeHeaders pattern="*"/>
  <setBody>
    <constant>Thank you</constant>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/upload
      parameters:
        httpMethodRestrict: POST
        fileNameExtWhitelist: txt,pdf
      steps:
        - to:
            uri: file:uploads
        - removeHeaders:
            pattern: "*"
        - setBody:
            expression:
              constant:
                expression: Thank you
```

```bash
curl -F file=@invoice.pdf http://localhost:8080/upload
```

With several files, the body is empty, and each file is an attachment of the message, by the name of its form field. When several files have the same field name, the first one is the attachment `files`, and the next ones are `files[1]`, `files[2]` and so on. The header `CamelAttachmentsSize` has the number of files, without the ones that `fileNameExtWhitelist` left out.

With `fileNameExtWhitelist`, a file with another extension is left out, and the body is then empty. In this example, the client gets a `500`, as there is nothing to save.

The files are deleted after the answer. So let the route copy what it needs later.

## OAuth Bearer Tokens

Platform HTTP consumers can validate incoming `Authorization: Bearer` tokens by setting the `oauthProfile` endpoint option. The profile is resolved through Camel’s `OAuthTokenValidationFactory` SPI. The [camel-oauth](../4.22.x/others/oauth.md) component provides the default implementation for standalone Camel applications; runtimes such as Camel Spring Boot or Camel Quarkus can provide their own implementation backed by their native security stack.

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-oauth</artifactId>
    <version>x.x.x</version>
</dependency>
```

> **Note**
> If `oauthProfile` is set but no `OAuthTokenValidationFactory` is available on the classpath, the route fails to start. Add `camel-oauth` for the default provider or include a runtime-specific provider from the platform integration.

Camel first checks whether the selected profile has a profile-specific validation factory:

```properties
camel.oauth.myprofile.validation-factory=#bean:myTokenValidationFactory
```

If this property is set, the referenced bean must exist and implement `OAuthTokenValidationFactory`. Otherwise, Camel looks for a single `OAuthTokenValidationFactory` in the registry before falling back to the classpath provider.

**Java**

```java
from("platform-http:/secure?oauthProfile=myprofile")
    .to("direct:businessLogic");
```

**XML**

```xml
<route>
  <from uri="platform-http:/secure?oauthProfile=myprofile"/>
  <to uri="direct:businessLogic"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/secure
      parameters:
        oauthProfile: myprofile
      steps:
        - to:
            uri: direct:businessLogic
```

```properties
camel.oauth.myprofile.jwks-endpoint=https://idp.example.com/.well-known/jwks.json
camel.oauth.myprofile.expected-issuer=https://idp.example.com
camel.oauth.myprofile.expected-audience=my-api
camel.oauth.myprofile.connect-timeout-seconds=5
camel.oauth.myprofile.read-timeout-seconds=10
```

See [camel-oauth](../4.22.x/others/oauth.md) for OIDC discovery and opaque-token introspection profile examples.

> **Note**
> Opaque-token introspection performs a blocking outbound HTTP call for every request. For high-traffic endpoints, prefer JWT validation with JWKS when the identity provider publishes signing keys. See [camel-oauth](../4.22.x/others/oauth.md) for timeout and validation profile options.

When `oauthProfile` is set, static profile configuration is resolved and validated at route startup. Updates to OAuth profile properties require restarting the route or Camel context before they take effect. Requests without a Bearer token or with an invalid token are rejected with HTTP 401 before the route is processed; missing credentials receive a `WWW-Authenticate: Bearer` response header and invalid tokens receive `WWW-Authenticate: Bearer error="invalid_token"`, and tokens not meeting step-up requirements (see `required-acr` and `max-auth-age-seconds` in [camel-oauth](../4.22.x/others/oauth.md)) receive `WWW-Authenticate: Bearer error="insufficient_user_authentication"`. Malformed `Authorization` headers are rejected with HTTP 400 and `WWW-Authenticate: Bearer error="invalid_request"`. Token validation infrastructure failures are rejected with HTTP 503. With the Vert.x platform-http engine, Bearer token validation runs before the request body handler, so unauthenticated requests are rejected before body buffering, form parsing, or file uploads. For valid tokens, the token validation result is stored on the exchange as the `CamelOAuthTokenValidationResult` exchange property. Route code can use the result to read the principal name, token scopes, and immutable token attributes/claims. The raw `Authorization` header is removed before the route is invoked and from OAuth rejection responses.

_Java-only: accessing OAuth token validation result in a processor_

```java
import org.apache.camel.component.platform.http.PlatformHttpConstants;
import org.apache.camel.spi.OAuthTokenValidationResult;

from("platform-http:/secure?oauthProfile=myprofile")
    .process(exchange -> {
        OAuthTokenValidationResult result = exchange.getProperty(
                "CamelOAuthTokenValidationResult",
                OAuthTokenValidationResult.class);
        exchange.getMessage().setHeader("X-Principal", result.getName());
    });
```

Configure `expected-issuer` and `expected-audience` for production resource-server routes, and use HTTPS for JWKS, OIDC discovery, and introspection endpoints. The camel-oauth provider rejects missing issuer/audience policy and plain HTTP endpoints by default; use its explicit opt-out properties only for legacy providers or local development. Do not return token validation diagnostic details directly to external clients.

## The HTTP Method QUERY

QUERY is the method of [RFC 10008](https://www.rfc-editor.org/rfc/rfc10008.html) for a request that is safe and idempotent like GET, and has a body like POST. Set `httpMethodRestrict=QUERY` for a route that serves only this method:

**Java**

```java
from("platform-http:/orders?httpMethodRestrict=QUERY&consumes=application/json")
    .to("direct:findOrders")
    .setHeader("Accept-Query", constant("application/json"));
```

**XML**

```xml
<route>
  <from uri="platform-http:/orders?httpMethodRestrict=QUERY&amp;consumes=application/json"/>
  <to uri="direct:findOrders"/>
  <setHeader name="Accept-Query">
    <constant>application/json</constant>
  </setHeader>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: QUERY
        consumes: application/json
      steps:
        - to:
            uri: direct:findOrders
        - setHeader:
            name: Accept-Query
            expression:
              constant:
                expression: application/json
```

With the `camel-platform-http-vertx` engine, a consumer without `httpMethodRestrict` accepts any method, and so QUERY too. As QUERY is safe and idempotent, a client or a proxy may repeat it, and a route that serves it should not change data.

The request body is the message body. The `camel-platform-http-vertx` engine does not support a QUERY with a form as its body, as Vert.x decodes the form of a POST, PUT, PATCH or DELETE only: by default, it answers a QUERY with an `application/x-www-form-urlencoded` or `multipart/form-data` body with a 500 response. With `consumes` set to other content types, as above, the response is 415. With `useBodyHandler=false`, the route gets the request and reads the body itself.

The RFC requires that a server rejects a QUERY without a `Content-Type`. Camel does this only for a consumer with `consumes`: the `camel-platform-http-vertx` engine then answers 415 to a request with another content type or with none, unless the `serverRequestValidation` option of the component is `false`. A request with none can still be accepted when `consumes` has a wildcard, such as `application/*`, or when the CORS of the Rest DSL is enabled. The `Accept-Query` response header tells clients which content types the resource accepts. Camel does not set it, so set it in the route.

A browser sends a CORS preflight request before a QUERY to another origin. The CORS headers that the Rest DSL sends by default do not list QUERY in `Access-Control-Allow-Methods`.

## Forward Requests to Another Server

This route sends all requests below `/shop` to another server, and the answers back. So `GET /shop/orders/42` calls `[http://backend:8081/orders/42](http://backend:8081/orders/42)`:

**Java**

```java
from("platform-http:/shop?matchOnUriPrefix=true&stripUriPrefix=true")
    .to("http://backend:8081?bridgeEndpoint=true&throwExceptionOnFailure=false");
```

**XML**

```xml
<route>
  <from uri="platform-http:/shop?matchOnUriPrefix=true&amp;stripUriPrefix=true"/>
  <to uri="http://backend:8081?bridgeEndpoint=true&amp;throwExceptionOnFailure=false"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/shop
      parameters:
        matchOnUriPrefix: true
        stripUriPrefix: true
      steps:
        - to:
            uri: http://backend:8081
            parameters:
              bridgeEndpoint: true
              throwExceptionOnFailure: false
```

 
| Option | What it does |
| --- | --- |
| `matchOnUriPrefix` | The route gets the paths below `/shop` too |
| `stripUriPrefix` | Takes `/shop` out of the header `CamelHttpPath`, which the HTTP component adds to its address. `CamelHttpUri` and `CamelHttpUrl` keep the complete address. This option is only in the HTTP server of `camel run`, Camel Main and Quarkus |
| `bridgeEndpoint` of [HTTP](http-component.md) | The address of the endpoint is used, and not the one in the headers of the request |
| `throwExceptionOnFailure=false` | The client gets the errors of the other server, such as a `404`, as they are. Otherwise, each of them is an exception in the route, and a `500` for the client |

### Proxy for Any Server

With the special name `platform-http:proxy`, the route is an HTTP proxy: the client says which server it wants, and the route gets it in headers such as `CamelHttpHost`. This is only in the HTTP server of `camel run`, Camel Main and Quarkus. See [Platform HTTP Vert.x](others/platform-http-vertx.md#_implementing_a_reverse_proxy) for an example.

> **Warning**
> Whoever can reach such a proxy can call every server that Camel can reach. Check the host in the route before you call it.

## Contract First and Unmatched Requests

When the consumer is used by the [rest-openapi](rest-openapi-component.md) component (rest-dsl contract-first), requests that do not match any operation of the OpenAPI specification are answered by the HTTP layer itself (status `404`/`405`).

Set the `unmatchedRequestHandling` endpoint option to `camel` to instead route such requests to Camel, where they are answered by the unmatched request handler (see the rest-openapi component documentation). On Camel Main and Quarkus, `camel-platform-http-vertx` registers a catch-all route per API base path; on Spring Boot, the catch-all is registered on this component and served by the platform-http starter. The catch-all is evaluated last, so it never shadows the operations of other APIs served by the same server, even when their base paths are nested under this API.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Platform HTTP endpoint is configured using URI syntax:

```
platform-http:path
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **path** (consumer) | **Required** The path under which this endpoint serves the HTTP requests, such as /orders/{id}, where a {name} segment is a path parameter whose value becomes a message header. The path proxy makes this endpoint a forward proxy that serves the requests for any host, and sets the CamelHttpHost header from the Host header of the request (currently only supported by camel-platform-http-vertx). |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **consumes** (consumer) | A comma separated list of the content types that this endpoint accepts in the Content-Type header of the request, such as application/json. With serverRequestValidation enabled on the component (the default), the HTTP server answers a request with another content type with HTTP status 415 (Unsupported Media Type) before the route is called. When not set, or set to \*/\*, any content type is accepted. With camel-platform-http-vertx it also decides whether a form body (application/x-www-form-urlencoded or multipart/form-data) is decoded into form fields, whether or not serverRequestValidation is enabled: only when consumes is not set, or contains a form content type or a wildcard (such as application/\*). Otherwise the body is not decoded, so the limits of the form decoder do not apply. |  | String |
| **cookieDomain** (consumer) | The Domain attribute of the cookies that the route adds with the cookie handler: the browser sends such a cookie to this domain and its subdomains. When not set, the cookie has no Domain attribute, and the browser sends it only to the host that set it. |  | String |
| **cookieHttpOnly** (consumer) | Whether the cookies that the route adds with the cookie handler have the HttpOnly attribute, so that scripts in the browser (such as JavaScript document.cookie) cannot read them. | false | boolean |
| **cookieMaxAge** (consumer) | The Max-Age attribute of the cookies that the route adds with the cookie handler: the number of seconds that the browser keeps the cookie; 0 or a negative value expires it at once. When not set, the cookie is a session cookie, which the browser removes when it closes. |  | Long |
| **cookiePath** (consumer) | The Path attribute of the cookies that the route adds with the cookie handler: the browser sends such a cookie only with requests to this path or a path below it. | / | String |
| **cookieSameSite** (consumer) | 
The SameSite attribute of the cookies that the route adds with the cookie handler: STRICT sends such a cookie only with requests from the same site, LAX also when the user navigates to the site from another site (such as following a link), and NONE with all cross-site requests (browsers accept NONE only together with cookieSecure=true).

Enum values:

-   STRICT
    
-   LAX
    
-   NONE
    





 | LAX | CookieSameSite |
| **cookieSecure** (consumer) | Whether the cookies that the route adds with the cookie handler have the Secure attribute, so that the browser sends them only over HTTPS. | false | boolean |
| **handleWriteResponseError** (consumer) | Whether a failure of the HTTP server while it writes the response (such as the client closing the connection) is set as the exception of the exchange, so that onCompletion and the unit of work see the exchange as failed and can access the exception. When false, the exchange completes without the exception. | false | boolean |
| **httpMethodRestrict** (consumer) | A comma separated list of the HTTP methods that this endpoint serves, such as GET,POST. Each method is trimmed and compared ignoring case. Use all, or leave the option unset, to serve all methods. A blank value fails the consumer at startup. |  | String |
| **matchOnUriPrefix** (consumer) | Whether this endpoint also serves the requests whose path starts with the path of this endpoint, such as /foo/bar for the path /foo. With camel-platform-http-vertx the HTTP server matches the endpoints in the order they started, so a prefix endpoint started before an endpoint with a longer path also receives the requests of that path. | false | boolean |
| **muteException** (consumer) | Whether to leave the stack trace out of the response when the exchange failed with an exception: when true the error response has an empty body, when false its body is the stack trace of the exception as text/plain. | true | boolean |
| **populateBodyWithForm** (consumer) | Whether to set the message body to a Map of the form fields of an application/x-www-form-urlencoded or multipart/form-data request. The form fields become message headers whether or not this is set. Has no effect when useBodyHandler is false, or with camel-platform-http-vertx when consumes accepts no form content type, as the form is then not decoded. | true | boolean |
| **produces** (consumer) | A comma separated list of the content types that this endpoint produces, such as application/json. With serverRequestValidation enabled on the component (the default), the HTTP server answers a request whose Accept header accepts none of them with HTTP status 406 (Not Acceptable) before the route is called. It does not set the Content-Type of the response. |  | String |
| **requestTimeout** (consumer) | The time in milliseconds after which a request that has no response yet is answered with HTTP status 503 (Service Unavailable). The route is not stopped, and its reply is discarded. 0 (the default) means no timeout. (currently only supported by camel-platform-http-vertx). |  | long |
| **returnHttpRequestHeaders** (consumer) | Whether to copy the common HTTP request headers (such as Accept, Authorization, Cookie, Host and User-Agent) to the HTTP response when they are still message headers at the end of the route. When false, these headers are left out of the response; the other message headers are copied as the header filter strategy allows. | false | boolean |
| **stripUriPrefix** (consumer) | Whether to remove the path of this endpoint from the start of the CamelHttpPath header, so the route sees the request path relative to this endpoint (/ for an exact match). For example, with platform-http:/reverse-proxy?matchOnUriPrefix=true a request to /reverse-proxy/get has the CamelHttpPath /get, and an http producer with bridgeEndpoint=true forwards it to [http://backend/get](http://backend/get). The CamelHttpUri and CamelHttpUrl headers keep the full request path. (currently only supported by camel-platform-http-vertx). | false | boolean |
| **synchronous** (consumer) | Whether the consumer routes each request synchronously. When true, the route runs on a thread of the Vert.x worker pool, which waits until the route is complete, so the size of the worker pool limits how many requests are routed at the same time. When false, the route starts on a worker thread with the asynchronous routing engine, and the worker thread is free as soon as the route continues on another thread (such as an asynchronous producer), so the worker pool no longer limits the requests in flight. Keep it false for a route that calls an asynchronous producer using the same Vert.x as the HTTP server (such as vertx-http in Camel Quarkus): with true, such requests can occupy every worker thread while their producers need a worker thread to complete, and then no request completes. (currently only supported by camel-platform-http-vertx). | false | boolean |
| **useBodyHandler** (consumer) | Whether the HTTP server reads the request body before the route is called, keeping it in memory and parsing form fields and file uploads. When false, the body is not read: with camel-platform-http-vertx the message body is the paused Vert.x HttpServerRequest, which the route reads itself, and the form fields and file uploads are not parsed. | true | boolean |
| **useCookieHandler** (consumer) | Whether to set a CookieHandler as the exchange property CamelCookieHandler, with which the route reads the cookies of the request, adds cookies to the response (with the attributes of the cookie options) and expires cookies. (currently only supported by camel-platform-http-vertx). | false | boolean |
| **useStreaming** (consumer) | Whether to read the request body as a stream, so a large body is not held in memory as one buffer: the body is copied into a stream cache as it arrives (spooled to disk when stream caching spooling is enabled), and the message body is an InputStream. A multipart/form-data request then fails, unless consumes accepts no form content type: a form body is then streamed as it is, not decoded. A response body that is an InputStream is streamed whether or not this is set. (currently only supported by camel-platform-http-vertx). | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **fileNameExtWhitelist** (consumer (advanced)) | A comma separated list of the file extensions (compared without regard to case) of the multipart/form-data file uploads that become attachments of the message (and the message body for a single upload); an upload with another extension is left out. The extension is the part of the file name after its first dot, such as tar.gz. When not set, or set to \*, all uploads are accepted. |  | String |
| **unmatchedRequestHandling** (consumer (advanced)) | 

Who answers requests that match no registered operation when using rest-dsl contract-first (such as the rest-openapi component): the HTTP layer (platform) or Camel via the route (camel). When set to camel, a catch-all is registered so unmatched requests are routed to Camel. Currently supported by camel-platform-http-vertx (Camel Main, Quarkus) and the Spring Boot platform-http-starter.

Enum values:

-   platform
    
-   camel
    





 | platform | String |
| **headerFilterStrategy** (advanced) | To use a custom HeaderFilterStrategy to filter headers to and from Camel message. |  | HeaderFilterStrategy |
| **platformHttpEngine** (advanced) | The PlatformHttpEngine (the HTTP server implementation) that serves the requests of this endpoint, instead of the engine of the component. |  | PlatformHttpEngine |
| **oauthProfile** (security) | OAuth profile name for validating incoming Authorization: Bearer tokens. When set, the request is authenticated before the route is processed: a request without a valid token is answered with HTTP status 401 (400 for a malformed Authorization header) and the route is not called. For an authenticated request the Authorization header is removed, and the validation result is the exchange property CamelOAuthTokenValidationResult. This requires an OAuthTokenValidationFactory; camel-oauth provides the default implementation. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.platform-http.`

All 8 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **handleWriteResponseError** (consumer) | Whether a failure of the HTTP server while it writes the response (such as the client closing the connection) is set as the exception of the exchange, so that onCompletion and the unit of work see the exchange as failed and can access the exception, as the default for the endpoints of this component. When false, the exchange completes without the exception. | false | boolean |
| **requestTimeout** (consumer) | The time in milliseconds after which a request that has no response yet is answered with HTTP status 503 (Service Unavailable), as the default for the endpoints of this component. The route is not stopped, and its reply is discarded. 0 (the default) means no timeout. (currently only supported by camel-platform-http-vertx). |  | long |
| **serverRequestValidation** (consumer) | Whether HTTP server should do preliminary validation of incoming requests, validating if Content-Type/Accept header, matches what is allowed according to consumes/produces configuration (if set). If validation fails HTTP Status 415/406 is returned. The HTTP server performs this validation before Camel is involved, and as such if validation fails then Camel is never activated. Setting this option to false, allows Camel to process any incoming requests such as to do custom validation or all requests must be handled by Camel. | true | boolean |
| **synchronous** (consumer) | Whether the consumers route each request synchronously, as the default for the endpoints of this component. When true, the route runs on a thread of the Vert.x worker pool, which waits until the route is complete, so the size of the worker pool limits how many requests are routed at the same time. When false, the worker thread is free as soon as the route continues on another thread (such as an asynchronous producer). See the synchronous endpoint option. (currently only supported by camel-platform-http-vertx). | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **engine** (advanced) | The PlatformHttpEngine (the HTTP server implementation) that serves the requests of the endpoints. When not set, the bean named platform-http-engine in the registry is used, or else the engine found on the classpath, such as camel-platform-http-vertx. |  | PlatformHttpEngine |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |

## Message Headers

The Platform HTTP component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelHttpMethod** (consumer) Constant: [`HTTP_METHOD`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#HTTP_METHOD) | The HTTP method of the request, such as GET or POST. |  | String |
| **CamelHttpPath** (consumer) Constant: [`HTTP_PATH`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#HTTP_PATH) | The path of the request, such as /orders/42. With stripUriPrefix, the part of the path after the path of the endpoint. |  | String |
| **CamelHttpUri** (consumer) Constant: [`HTTP_URI`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#HTTP_URI) | The URI of the request, without the scheme, host and port. |  | String |
| **CamelHttpUrl** (consumer) Constant: [`HTTP_URL`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#HTTP_URL) | The URL of the request, with the scheme, host and port. |  | String |
| **CamelHttpQuery** (consumer) Constant: [`HTTP_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#HTTP_QUERY) | The query string of the request, such as foo=bar&beer=yes. |  | String |
| **CamelHttpRawQuery** (consumer) Constant: [`HTTP_RAW_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#HTTP_RAW_QUERY) | The query string of the request in the raw form it arrived in, before URL decoding. |  | String |
| **CamelHttpCharacterEncoding** (consumer) Constant: [`HTTP_CHARACTER_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#HTTP_CHARACTER_ENCODING) | The charset that the Content-Type of the request declares, if any. |  | String |
| **Content-Type** (consumer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#CONTENT_TYPE) | The Content-Type of the request body, and of the response body that the consumer sends. |  | String |
| **CamelHttpResponseCode** (consumer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#HTTP_RESPONSE_CODE) | The HTTP status code of the response that the consumer sends. When it is not set, the status is 200, or 204 when the response has no body, or 500 when the exchange failed. |  | Integer |
| **CamelAuthentication** (consumer) Constant: [`AUTHENTICATION`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#AUTHENTICATION) | Set to Basic when the Authorization header of the request carries HTTP Basic credentials. |  | String |
| **CamelHttpHost** (consumer) Constant: [`HTTP_HOST`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#HTTP_HOST) | With the platform-http:proxy forward proxy of the Vert.x engine, the value of the Host header of the request: the server that the request is for. |  | String |
| **CamelAttachmentsSize** (consumer) Constant: [`ATTACHMENTS_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#ATTACHMENTS_SIZE) | The number of uploaded files of a multipart/form-data request that are bound as attachments. The files that fileNameExtWhitelist rejects are not counted. |  | Integer |
| **CamelFileName** (consumer) Constant: [`FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#FILE_NAME) | The name of the uploaded file, without a path, when the request uploads one file. The body is then the file. |  | String |
| **CamelFileContentType** (consumer) Constant: [`FILE_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#FILE_CONTENT_TYPE) | The content type of the uploaded file, when the request uploads one file: from the extension of its name, or else the content type of the upload. |  | String |
| **CamelFileLength** (consumer) Constant: [`FILE_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#FILE_LENGTH) | The size in bytes of the uploaded file, when the request uploads one file. |  | Long |
| **CamelFilePath** (consumer) Constant: [`FILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-platform-http/latest/org/apache/camel/component/platform/http/PlatformHttpConstants.html#FILE_PATH) | With the Vert.x engine, the path of the local copy of the uploaded file, when the request uploads one file. |  | String |

## Message Body

The message body at each side of the Platform HTTP component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `stream`, `bytes`, `null`, `map` or `file` | 
The request body: the stream cache with the Vert.x engine, a byte array with Spring Boot; null for a request without a body, such as a GET; a Map of the fields of a form (populateBodyWithForm); a File for an upload.

-   With `useBodyHandler=false`: `pojo`
    





 |
| **Consumer reply** | `null`, `text`, `bytes` or `stream` | The response body: text, bytes, a stream or no body. A Map or a List fails: marshal it first. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).