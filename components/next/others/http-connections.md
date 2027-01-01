# HTTP - Timeouts, Proxy and Connections

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to the HTTP component](../http-component.md)

How long Camel waits, and how it connects to the server.

## Timeouts

All times are in milliseconds, here 5 seconds to connect and 30 seconds for the answer:

```text
https://api.example.com/orders?httpMethod=GET&connectTimeout=5000&responseTimeout=30000
```

  
| Option | Default | How long Camel waits for |
| --- | --- | --- |
| `connectTimeout` | 3 minutes | The connection, with the TLS handshake |
| `responseTimeout` | not set | The server, until it sends something. Each time it sends something, the time starts again |
| `soTimeout` | 3 minutes | The same, when `responseTimeout` is not set |
| `connectionRequestTimeout` | 3 minutes | A free connection, when all connections of the endpoint are in use |

After a timeout, the call fails with a `SocketTimeoutException`. It is not sent again, unless your [error handler](../../../manual/error-handler.md) does this.

Set them on the endpoint, or for all endpoints on the component, such as `camel.component.https.connect-timeout=5000`.

## Requests That Are Sent Again

When a server answers with 429 (Too Many Requests) or 503 (Service Unavailable), the Apache HttpClient that Camel uses sends the request again, once. The route only sees the second answer.

-   This is done for every method, also for a `POST`. If the server had already done the work before it answered with 503, the work is done twice.
    
-   The second request is sent after one second. If the answer has the header `Retry-After`, it is sent after that time. With `Retry-After: 3600`, the route seems to hang for one hour.
    

To get the first answer, and leave the retry to the [error handler](../../../manual/error-handler.md) of the route, set `automaticRetriesDisabled` to `true`. This is an option of the component, not of the endpoint:

```properties
camel.component.https.automatic-retries-disabled = true
```

The answers 429 and 503 then fail at once with an `HttpOperationFailedException`, unless `throwExceptionOnFailure=false` is set.

## The Connection Pool

An endpoint keeps its connections open, and uses them again. By default, it has up to 20 connections to the same server (`connectionsPerRoute`), and 200 in total (`maxTotalConnections`). When all are in use, the next call waits.

Two things can go wrong with a connection that was not used for a while:

**The server has closed it.** Camel checks a connection that was idle for 2 seconds or more. When the server closes it just before that, the call fails with `NoHttpResponseException`. A `GET`, `PUT` or `DELETE` is then sent once more by itself, and a `POST` or `PATCH` is not. Use the error handler for these, or set `validateAfterInactivity=0` to check each time. This costs up to one millisecond.

**A firewall or load balancer has dropped it**, and does not tell anybody. Then the call waits until the timeout, and fails. So do not use connections that were idle for longer than the firewall allows, here 4 minutes for a firewall with 5 minutes:

```properties
camel.component.https.connection-idle-timeout=240000
```

With Spring Boot, use `camel.component.http.connection-idle-timeout` instead, for both `http` and `https` endpoints: the `camel.component.https` prefix is ignored.

 
| Setting | What it does |
| --- | --- |
| `connectionIdleTimeout` | A connection that was idle for longer is closed, and not used again. By default, there is no limit |
| `connectionTimeToLive` | The same for its age, whether it was idle or not |
| `httpClient.connectionKeepAlive` | How long an idle connection is kept when the server does not say it. When the server does, its time is used. By default, 3 minutes |
> **Note**
> With your own `clientConnectionManager`, the component does not make a pool, so `soTimeout`, `connectionTimeToLive`, `connectionIdleTimeout` and `validateAfterInactivity` are not used.

## Proxy

**Java**

```java
from("direct:start")
    .to("http://api.example.com/orders?httpMethod=GET&proxyHost=proxy.acme.com&proxyPort=3128");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="http://api.example.com/orders?httpMethod=GET&amp;proxyHost=proxy.acme.com&amp;proxyPort=3128"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: http://api.example.com/orders
            parameters:
              httpMethod: GET
              proxyHost: proxy.acme.com
              proxyPort: 3128
```

-   For a user and password, add `proxyAuthUsername` and `proxyAuthPassword`.
    
-   For servers that are called without the proxy, use `nonProxyHosts=localhost,*.acme.com`.
    
-   To use it for all endpoints, set it on the component, such as `camel.component.https.proxy-host`.
    
-   Camel talks to the proxy in plain HTTP, also for an `https` address. Set `proxyAuthScheme=https` only when the proxy itself needs TLS. Before Camel 4.18.5, 4.22.1 and 4.23.0, an `https` address used TLS for the proxy too. Set `proxyAuthScheme=http` there.
    

### The Settings of the JVM

Camel does not use the proxy that is set with Java system properties, such as `-Dhttps.proxyHost`. Turn this on with `useSystemProperties=true`, on the endpoint or for all with `camel.component.https.use-system-properties=true`.

Then these are used:

-   the proxy: `http.proxyHost`, `http.proxyPort` for `http` addresses, `https.proxyHost`, `https.proxyPort` for `https` addresses, and `http.nonProxyHosts`
    
-   `http.keepAlive`
    
-   certificates: `javax.net.ssl.trustStore`, `javax.net.ssl.keyStore`, and the properties for their type, provider and password, `ssl.TrustManagerFactory.algorithm` and `ssl.KeyManagerFactory.algorithm`
    

`javax.net.ssl.trustStore` is used without this option too, when `sslContextParameters` is not set.

Camel also reads `http.proxyHost`, `http.proxyPort` and `http.proxyScheme` from the global options of the `CamelContext`, when `useSystemProperties` is not set. This is deprecated. The options of the endpoint and the component come first.

## Log Requests and Answers

With `logHttpActivity=true` (on the component or the endpoint), the HTTP requests that are sent and the HTTP responses that are received are logged, with their headers and body. To control what is logged, configure a `LoggingHttpActivityListener` bean with the options you need and set it as `httpActivityListener`.

The value of a header that carries a credential is always masked, also when `logMask` is not enabled. Which headers those are is decided by `SensitiveUtils.isSensitiveHeader` in camel-util: a header whose name matches a sensitive key (such as `Authorization`), whose name ends in `token`, `key`, `secret`, `password`, `auth`, `authorization`, `credential` or `credentials` (such as `X-Amz-Security-Token` or `Ocp-Apim-Subscription-Key`), or that is a well-known credential header such as `Proxy-Authorization`, `Cookie` or `Set-Cookie`, and any header that the HTTP client flags as sensitive. A header such as `Idempotency-Key`, whose name ends in `key` but that carries no secret, is not masked. The header name is kept, so the log shows `Authorization: xxxxx`.

With `logMask=true`, the values of the other headers and the body are also masked with the masking formatter of Camel, which masks values of sensitive keys such as `password=secret`.

## Cookies

An endpoint keeps the cookies that it gets, and sends them with the next calls, for all messages.

 
| You want | Use |
| --- | --- |
| No cookies | `httpClient.cookieSpec=ignore`. A header `Cookie` that you set yourself is still sent |
| Cookies only for the calls of one message | `cookieHandler=#myHandler` with an `ExchangeCookieHandler`, see [HTTP Session Handling](../../../manual/http-session-handling.md) |
| The same cookies for several endpoints | `cookieStore=#myStore` |

## More Settings of the Apache HttpClient

Camel uses the [Apache HttpClient](https://hc.apache.org/httpcomponents-client-5.6.x/) 5. You can set more of its options with the prefix `httpClient.`, such as `httpClient.maxRedirects=5`:

 
| Option | What it does |
| --- | --- |
| `httpClient.maxRedirects` | How many redirects it follows, with `followRedirects=true` |
| `httpClient.circularRedirectsAllowed` | Whether a redirect to the same address is allowed |
| `httpClient.contentCompressionEnabled` | Whether to ask the server for a compressed answer |
| `httpClient.cookieSpec` | How cookies are read, `ignore` for no cookies |
| `httpClient.expectContinueEnabled` | Whether to ask the server with `Expect: 100-Continue` before a body is sent |
| `httpClient.hardCancellationEnabled` | Whether the connection is closed when a request is cancelled |
| `httpClient.protocolUpgradeEnabled` | Whether to offer a newer version of the protocol |
| `httpClient.authenticationEnabled` | Whether an answer `401` is handled |
| `httpClient.connectionKeepAlive`, `httpClient.defaultKeepAlive` | How long an idle connection is kept |
| `httpClient.connectionRequestTimeout`, `httpClient.responseTimeout` | See [Timeouts](#_timeouts_and_dead_or_silent_servers) |

For everything else, write an `HttpClientConfigurer`. Camel calls it before it makes the client:

_Java-only: change the HttpClient_

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.component.http.HttpClientConfigurer;
import org.apache.hc.client5.http.impl.classic.HttpClientBuilder;

@BindToRegistry("myConfigurer")
public class MyHttpClientConfigurer implements HttpClientConfigurer {

    @Override
    public void configureHttpClient(HttpClientBuilder builder) {
        builder.setUserAgent("acme-shop");
    }
}
```

Use it with `httpClientConfigurer=#myConfigurer` on the endpoint, or on the component for all endpoints.