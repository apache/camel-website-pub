# HTTP - Request Bodies

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to the HTTP component](../http-component.md)

What Camel sends for each type of body, and how to send forms and files.

## How the Body Is Sent

The body is sent with `POST`, `PUT`, `PATCH` and `QUERY`:

 
| Body | How it is sent |
| --- | --- |
| `null` | No body. |
| `String` | As text. |
| `byte[]`, `InputStream` | As it is. |
| `File`, or the file of the `file` consumer | The content of the file. Without a `Content-Type` header, the type is guessed from the file name, and is `application/octet-stream` when it is not known. |
| `HttpEntity` of Apache HttpClient 5 | As it is, with the Content-Type of the entity. |
| Any other type | Converted to an `InputStream`. A `Map`, a `List` or a POJO cannot be converted, and the call fails: marshal it first, for example with `marshal().json()`. |

Set the header `Content-Type` to say what it is, such as `application/json`. With `Content-Encoding` set to `gzip`, a `String`, `byte[]` or `InputStream` is compressed.

The length of a stream is not known, so it is sent in pieces, with `Transfer-Encoding: chunked`. A few servers do not accept this. Then use `convertBodyTo(byte[].class)` before the call, which loads the whole body into memory.

## Forms

Set the `Content-Type` to `application/x-www-form-urlencoded`, and the body to a `Map`, with one entry for each field. Camel encodes the names and the values:

**Java**

```java
from("direct:subscribe")
    .setHeader("Content-Type", constant("application/x-www-form-urlencoded"))
    .setBody(simple("${map(name,'Donald Duck',color,red)}"))
    .to("http://localhost:8080/subscribe?httpMethod=POST");
```

**XML**

```xml
<route>
  <from uri="direct:subscribe"/>
  <setHeader name="Content-Type">
    <constant>application/x-www-form-urlencoded</constant>
  </setHeader>
  <setBody>
    <simple>${map(name,'Donald Duck',color,red)}</simple>
  </setBody>
  <to uri="http://localhost:8080/subscribe?httpMethod=POST"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:subscribe
      steps:
        - setHeader:
            name: Content-Type
            expression:
              constant:
                expression: application/x-www-form-urlencoded
        - setBody:
            expression:
              simple:
                expression: "${map(name,'Donald Duck',color,red)}"
        - to:
            uri: http://localhost:8080/subscribe
            parameters:
              httpMethod: POST
```

This sends `name=Donald+Duck&color=red`.

-   A list or an array is sent as a field that is there several times, and `null` as an empty field.
    
-   A `Map` as the body needs Camel 4.25. In all versions, the body can be the text of the form. Then encode the values yourself, such as with `java.net.URLEncoder`.
    
-   The encoding is `UTF-8`, or the charset in the `Content-Type`.
    

> **Warning**
> To send on a form that Platform HTTP received, remove the headers of the fields first, with `removeHeaders`. Each field is also a header of the message, so a password would be sent as an HTTP header too.

## Files

With `multipartUpload=true`, Camel sends the body like a form in a browser does, here with the name `file`:

**Java**

```java
from("file:inbox")
    .to("http://localhost:8080/upload?multipartUpload=true&multipartUploadName=file&httpMethod=POST");
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <to uri="http://localhost:8080/upload?multipartUpload=true&amp;multipartUploadName=file"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - to:
            uri: http://localhost:8080/upload
            parameters:
              multipartUpload: true
              multipartUploadName: file
```

A `File` is sent with its name, a `String` as text, and other bodies as binary data.

For several parts, build the request yourself, and use it as the body. Do not set a `Content-Type`, as it is in this request already:

```java
import org.apache.hc.client5.http.entity.mime.MultipartEntityBuilder;
import org.apache.hc.core5.http.HttpEntity;

from("file:inbox")
    .process(exchange -> {
        File file = exchange.getMessage().getBody(File.class);
        HttpEntity entity = MultipartEntityBuilder.create()
                .addBinaryBody("file", file)
                .addTextBody("description", "The monthly report")
                .build();
        exchange.getMessage().setBody(entity);
    })
    .to("http://localhost:8080/upload");
```

## Charset

A text is sent in the charset of the `Content-Type`, such as `text/plain; charset=ISO-8859-1`. Without one there, the charset comes from the exchange property `CamelCharsetName` (`Exchange.CHARSET_NAME`).

## QUERY Requests

`QUERY` is the method of [RFC 10008](https://www.rfc-editor.org/rfc/rfc10008.html) for a request that is safe and idempotent like `GET`, and has a body like `POST`. It is never chosen from the message: set the `httpMethod` option, or the `CamelHttpMethod` header. The server must reject a `QUERY` without a `Content-Type`, so set this header too:

_Java-only: the body is the query_

```java
from("direct:findOrders")
    .setBody(constant("{\"status\": \"open\"}"))
    .setHeader("Content-Type", constant("application/json"))
    .to("http://localhost:8080/orders?httpMethod=QUERY");
```

HttpClient can send a `QUERY` again, as it is idempotent: once after an I/O error such as `NoHttpResponseException`, and with `followRedirects=true` to the new location of a 301, 302, 307 or 308 response. After a 303 it sends a `GET` to the new location. An `InputStream` body, such as the body of a consumer or a stream cache, is never sent again, as it can be read only once: the error or the redirect response is then the result. To allow it, use `convertBodyTo(byte[].class)` before the `to`. This does not help for a body that is compressed because of a `Content-Encoding` header of `gzip`, which is never sent again either.

## Your Own Header Filter

By default, these headers are not sent:

-   all that start with `Camel`
    
-   `Content-Length`, `Host`, `Cache-Control`, `Connection`, `Date`, `Pragma`, `Trailer`, `Transfer-Encoding`, `Upgrade`, `Via` and `Warning`
    
-   headers without a value, or with a name that HTTP does not allow
    

To change this, make a filter of your own. This one sends `Cache-Control`, and does not send `Authorization`:

_Java-only: a header filter_

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.http.base.HttpHeaderFilterStrategy;

@BindToRegistry("myHeaderFilter")
public class MyHeaderFilter extends HttpHeaderFilterStrategy {

    public MyHeaderFilter() {
        getOutFilter().remove("cache-control"); // lower case here
        getOutFilter().add("Authorization");
    }
}
```

Use it with `headerFilterStrategy=#myHeaderFilter`, on the endpoint or the component.

> **Warning**
> The names in the filter are in lower case. So `remove("Cache-Control")` does nothing.