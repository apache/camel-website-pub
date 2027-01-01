# HTTP Sessions and Cookies

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Some servers use a cookie to remember who you are: the first call logs in, the answer has a cookie such as `JSESSIONID`, and the next calls must send it back.

This page is about routes that _call_ such a server.

## What happens by default

 
| Component | Without a setting |
| --- | --- |
| [HTTP](../components/4.22.x/http-component.md) | Each endpoint keeps the cookies in memory, and sends them with the next calls, **for all messages**. Two endpoints, such as `/login` and `/orders`, do not share their cookies. |
| [Netty HTTP](../components/4.22.x/netty-http-component.md), [Undertow](../components/4.22.x/undertow-component.md), [Vert.x HTTP](../components/4.22.x/vertx-http-component.md) | No cookies are kept. |
> **Warning**
> With the HTTP component, two messages that go to the same endpoint are in the same session. When the server knows a customer by the cookie, the message of one customer can be handled as the other. Use a session for each message, as below, or turn cookies off with `camel.component.http.cookieManagementDisabled = true`.

An endpoint with `bridgeEndpoint=true` keeps no cookies either. In all components, a `Cookie` header that is in the message is sent.

## A session for each message

Often, a route logs in, does some work, and each message needs its own session. Make a bean of the class `ExchangeCookieHandler`:

```properties
camel.beans.session = #class:org.apache.camel.http.base.cookie.ExchangeCookieHandler
```

Use it on each endpoint that is part of the session, with the option `cookieHandler`:

**Java**

```java
from("direct:orders")
    .setBody(simple("{ \"user\": \"{{shop.user}}\" }"))
    .to("http://shop:8080/login"
        + "?httpMethod=POST&cookieHandler=#bean:session")
    .to("http://shop:8080/orders"
        + "?httpMethod=GET&cookieHandler=#bean:session")
    .to("log:orders");
```

**XML**

```xml
<route>
    <from uri="direct:orders"/>
    <setBody>
        <simple>{ "user": "{{shop.user}}" }</simple>
    </setBody>
    <to uri="http://shop:8080/login?httpMethod=POST&amp;cookieHandler=#bean:session"/>
    <to uri="http://shop:8080/orders?httpMethod=GET&amp;cookieHandler=#bean:session"/>
    <to uri="log:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - setBody:
            expression:
              simple:
                expression: '{ "user": "{{shop.user}}" }'
        - to:
            uri: http://shop:8080/login
            parameters:
              httpMethod: POST
              cookieHandler: "#bean:session"
        - to:
            uri: http://shop:8080/orders
            parameters:
              httpMethod: GET
              cookieHandler: "#bean:session"
        - to:
            uri: log:orders
```

The cookies are in the exchange. The next message starts without cookies, also when both are in progress at the same time. One bean is enough for all routes.

This option works the same in the components HTTP, Netty HTTP, Undertow, [CXF-RS](../components/4.22.x/cxfrs-component.md), [CXF](../components/4.22.x/cxf-component.md) and [OData](../components/next/odata-component.md).

## One session for all messages

When all calls use the same account, one login can be enough for all messages. The class `InstanceCookieHandler` keeps the cookies in the bean itself, so all endpoints that use this bean are in one session, like the tabs of one browser:

```properties
camel.beans.shop = #class:org.apache.camel.http.base.cookie.InstanceCookieHandler
```

For two servers or two accounts, make two beans.

 
| You want | Set |
| --- | --- |
| A session for each message | `cookieHandler` with an `ExchangeCookieHandler` |
| One session for the endpoints that you choose | `cookieHandler` with an `InstanceCookieHandler` |
| One session for all `http` endpoints | `camel.component.http.cookieStore = #class:org.apache.hc.client5.http.cookie.BasicCookieStore` |
| One session for a Vert.x HTTP endpoint | `sessionManagement=true` |
| No cookies | `camel.component.http.cookieManagementDisabled = true` |

Both cookie handlers only send a cookie to the server that it came from. To change that, call `setCookiePolicy` with a `java.net.CookiePolicy`.

## With Split and Multicast

[Split](../components/4.22.x/eips/split-eip.md) and [Multicast](../components/4.22.x/eips/multicast-eip.md) make a new exchange for each part. With an `ExchangeCookieHandler`:

-   When the route already made a call with the cookie handler, for example to log in, all parts share this session.
    
-   When the first call is inside the part, each part has its own session.
    

To share a session that starts inside the parts, make the cookie store before them, in a [processor](processor.md): `cookieHandler.getCookieStore(exchange)`.

## In your own component

To support cookie handlers in an HTTP component that you write:

1.  Add the dependency `camel-http-base`, and an option `cookieHandler` to the endpoint.
    
2.  Before the HTTP call, call `cookieHandler.loadCookies(exchange, uri)`. It returns a `Map<String, List<String>>` with the headers to send.
    
3.  After the HTTP call, call `cookieHandler.storeCookies(exchange, uri, headers)` with the headers of the response.
    

When the HTTP client can use a `java.net.CookieStore`, give it the one of `cookieHandler.getCookieStore(exchange)` instead.