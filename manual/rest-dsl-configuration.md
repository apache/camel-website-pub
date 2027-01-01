# Rest DSL - Configuration

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Rest DSL](rest-dsl.md)

These options are for all REST services of the application.

## Example

Set them in `application.properties`:

```properties
camel.rest.binding-mode = json
camel.rest.context-path = /api
camel.rest.enable-cors = true
```

Or in the routes:

**Java**

```java
restConfiguration()
    .bindingMode(RestBindingMode.json)
    .contextPath("/api")
    .enableCORS(true);
```

**XML**

```xml
<restConfiguration bindingMode="json" contextPath="/api" enableCORS="true"/>
```

**YAML**

```yaml
- restConfiguration:
    bindingMode: json
    contextPath: /api
    enableCORS: true
```

## All Options

The names are for Java, XML and YAML. As a property, `bindingMode` is `camel.rest.binding-mode`.

### Server and Paths

  
| Option | What it does | Default |
| --- | --- | --- |
| `component` | The component that serves the requests: `platform-http` (recommended), `servlet`, `jetty`, `undertow` or `netty-http`. When not set, Camel uses the one that is in the project. |  |
| `contextPath` | A path in front of all services, such as `/api` |  |
| `host` | The host name to listen on |  |
| `port` | The port, for `jetty`, `undertow` and `netty-http`, which start their own server. The others use the port of the server they run on: `camel.server.port` with Camel Main, `server.port` with Spring Boot, and the one of the servlet container. |  |
| `scheme` | `http` or `https` |  |

### JSON and XML

See [Binding](rest-dsl-binding.md) for how to use them.

  
| Option | What it does | Default |
| --- | --- | --- |
| `bindingMode` | JSON or XML to Java objects and back: `off`, `json`, `xml`, `json_xml` or `auto` | `off` |
| `bindingPackageScan` | The packages with the classes for the schemas of the contract, separated by commas. See [Contract first](rest-dsl-openapi.md#_binding_to_pojo_classes). |  |
| `enableNoContentResponse` | Answer `204` when the JSON object or the XML root is empty | `false` |
| `jsonDataFormat` | The name of the data format for JSON, such as `gson`. It is a name, not a reference to a bean. | `jackson` |
| `skipBindingOnErrorCode` | Send the body as it is when the status is 300 or more | `true` |
| `xmlDataFormat` | The name of the data format for XML, such as `jacksonXml` | `jaxb` |

### Checking Requests and Answers

See [Error Handling and Validation](rest-dsl-validation.md) for how to use them.

  
| Option | What it does | Default |
| --- | --- | --- |
| `clientError` | The text for a refused request: a Simple template for each status code |  |
| `clientErrorContentType` | The `Content-Type` of these texts, such as `application/problem+json`. When not set, it is JSON, XML or text, as the text looks like. |  |
| `clientRequestValidation` | Check each request before the route is called | `false` |
| `clientResponseValidation` | Check the answers of your services too, and send a `500` when they are wrong | `false` |
| `validationLevels` | Turn off single checks of `camel-openapi-validator`, see [Checking the requests](rest-dsl-openapi.md#_checking_the_requests) |  |

### The OpenAPI Document

See [OpenAPI Java](../components/4.22.x/others/openapi-java.md) for services in code, and [Contract first](rest-dsl-openapi.md#_expose_api_specification).

  
| Option | What it does | Default |
| --- | --- | --- |
| `apiComponent` | The component that makes the document | `openapi` |
| `apiContextPath` | The path of the document, such as `/api-doc`. It is only served when this is set. For services in code, it needs `camel-openapi-java`, and it is JSON, or YAML for a path that ends with `.yaml`. |  |
| `apiContextRouteId` | The id of the route that serves the document |  |
| `apiHost` | The host in the document, such as the one of a gateway |  |
| `apiProperties` | More about the API, such as `api.title` and `api.version` |  |
| `apiVendorExtension` | Add information of Camel, such as the route ids, in keys that start with `x-` | `false` |
| `hostNameResolver` | The host in the document when `apiHost` is not set: `allLocalIp`, `localIp`, `localHostName` or `none` | `allLocalIp` |
| `useXForwardHeaders` | Take the host and scheme from headers such as `X-Forwarded-Proto`, when there is a proxy in front | `false` |

### Others

  
| Option | What it does | Default |
| --- | --- | --- |
| `corsHeaders` | The [CORS headers](#_default_cors_headers), instead of the defaults |  |
| `enableCORS` | Send CORS headers, so a web page of another site can call the services | `false` |
| `inlineRoutes` | Make one route of the service and the `direct` route it calls. Such a `direct` can only be used by one service. When it is `false`, there are two routes. | `true` |
| `producerApiDoc` | The OpenAPI document that the [REST component](../components/4.22.x/rest-component.md) checks its calls against |  |
| `producerComponent` | The component that the REST component calls services with |  |

## Options of the Component and Data Format

An option that is not in the tables can be an option of the component itself. This sets the size of the request buffer of Jetty:

**Java**

```java
restConfiguration()
    .component("jetty").port(9091)
    .componentProperty("requestBufferSize", "50000");
```

**XML**

```xml
<restConfiguration component="jetty" port="9091">
    <componentProperty key="requestBufferSize" value="50000"/>
</restConfiguration>
```

**YAML**

```yaml
- restConfiguration:
    component: jetty
    port: "9091"
    componentProperty:
      - key: requestBufferSize
        value: "50000"
```

  
| In the routes | As a property | What it sets |
| --- | --- | --- |
| `componentProperty` | `camel.rest.component-properties[key]` | The component. You can also use `camel.component.jetty.request-buffer-size`. |
| `endpointProperty` | `camel.rest.endpoint-properties[key]` | The endpoint of each service |
| `consumerProperty` | `camel.rest.consumer-properties[key]` | The consumer of each service |
| `dataFormatProperty` | `camel.rest.data-format-properties[key]` | The data format of the [binding](rest-dsl-binding.md#_data_format_options_of_the_binding) |
| `apiProperty` | `camel.rest.api-properties[key]` | The OpenAPI document, such as its title |
| `corsHeaderProperty` | `camel.rest.cors-headers[key]` | The CORS headers |

## OAuth Bearer Token Validation

To check the token of the `Authorization` header of each request, set `oauthProfile`. It works with `platform-http`, `servlet`, `jetty`, `undertow` and `netty-http`:

**Java**

```java
restConfiguration()
    .component("platform-http")
    .endpointProperty("oauthProfile", "myprofile");
```

**XML**

```xml
<restConfiguration component="platform-http">
    <endpointProperty key="oauthProfile" value="myprofile"/>
</restConfiguration>
```

**YAML**

```yaml
- restConfiguration:
    component: platform-http
    endpointProperty:
      - key: oauthProfile
        value: myprofile
```

Add [camel-oauth](../components/4.22.x/others/oauth.md) to the project, and set the profile with `camel.oauth.<profile>.*` properties. The token is checked before the first step of the route. The HTTP server can have read the request before that.

The route can read the result:

_Java-only: what is in the token_

```java
OAuthTokenValidationResult result = exchange.getProperty(
    "CamelOAuthTokenValidationResult",
    OAuthTokenValidationResult.class);
```

## CORS

With `enableCORS`, a web page of another site can call your services. These headers are sent by default:

 
| Header | Value |
| --- | --- |
| `Access-Control-Allow-Origin` | `*` |
| `Access-Control-Allow-Methods` | `GET, HEAD, POST, PUT, DELETE, TRACE, OPTIONS, CONNECT, PATCH` |
| `Access-Control-Allow-Headers` | `Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers` |
| `Access-Control-Max-Age` | `3600` |

It is better to name the site that can call them:

```properties
camel.rest.enable-cors = true
camel.rest.cors-headers[Access-Control-Allow-Origin] = https://app.acme.com
camel.rest.cors-headers[Access-Control-Allow-Credentials] = true
```

-   `Access-Control-Allow-Credentials` is needed when the page sends cookies or a login. It only works with an origin of your own. With `*`, Camel leaves it out and logs a warning.
    
-   The origin is one value, and Camel sends it as it is, whatever the `Origin` of the request. To allow several sites, use the CORS of the HTTP server instead, such as `camel.server.cors-origins` of the [embedded HTTP server](../components/next/others/platform-http-main.md#_cors). It sends back the origin of the request when that is in the list.