# REST

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Call REST services with the HTTP method and the path, such as `to("rest:get:orders/{id}")`. Camel fills in the `{id}` for each message.

> **Tip**
> To _build_ a REST service, use the [Rest DSL](../../manual/rest-dsl.md). Not sure which component is right for a call? See [Which one should I use](../../manual/choosing.md#_http) for HTTP.

-   **Category**: Core, REST
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.14
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/rest.md), [Quarkus](../../camel-quarkus/next/reference/extensions/rest.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-rest</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-rest-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-rest</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-rest` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (8) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Example

This route gets the number of an order, and asks the service for this order:

**Java**

```java
from("direct:getOrder")
    .setHeader("id", simple("${body}"))
    .to("rest:get:orders/{id}")
    .log("Order: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:getOrder"/>
  <setHeader name="id">
    <simple>${body}</simple>
  </setHeader>
  <to uri="rest:get:orders/{id}"/>
  <log message="Order: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getOrder
      steps:
        - setHeader:
            name: id
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: rest:get:orders/{id}
        - log:
            message: "Order: ${body}"
```

The address of the service is in `application.properties`:

```properties
camel.component.rest.host = https://shop.example.com/api
```

For order 7, Camel sends `GET https://shop.example.com/api/orders/7`. The body of the message is the answer then, and the header `CamelHttpResponseCode` has the status.

![How Camel makes the request. The method GET comes from the URI, the address https://shop.example.com/api from application.properties. In the path orders/id and in the query, Camel fills in the headers id and status of the message. So it sends GET https://shop.example.com/api/orders/7?status=open](_images/rest-request.svg)

Camel takes each `{name}` from the header with this name, or from the variable with this name when there is no header. Other places, such as an exchange property, do not work.

  
| When there is no value | What Camel sends | What to do |
| --- | --- | --- |
| In the path: `orders/{id}` | The text `{id}`. The log has a warning, and the service most likely answers with 404 | Set the header or the variable before the call |
| In the query: `status={status}` | The text `{status}`, without a warning | Write `{status?}` when it is optional. Then Camel leaves the parameter out |

## Values in the Query

Write them into the URI as usual:

**Java**

```java
from("direct:listOrders")
    .to("rest:get:orders?status={status}&page={page?}&limit=10");
```

**XML**

```xml
<route>
  <from uri="direct:listOrders"/>
  <to uri="rest:get:orders?status={status}&amp;page={page?}&amp;limit=10"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listOrders
      steps:
        - to:
            uri: rest:get:orders
            parameters:
              status: "{status}"
              page: "{page?}"
              limit: 10
```

When the header `status` is `open`, and there is no `page`, Camel sends `GET .../orders?status=open&limit=10`.

Use `to` for this, and not `toD`: the address stays the same for each message, so Camel needs only one endpoint. A Simple expression such as `${header.status}` does not work in the query with `to`.

**Options of the HTTP client.** Some names are options of the component that sends the request, such as `connectTimeout`, and they go to this component. To send a parameter with such a name to the service, put it into the option `queryParameters`. In Java and XML, it needs `RAW`:

**Java**

```java
from("direct:listSlow")
    .to("rest:get:orders"
        + "?queryParameters=RAW(connectTimeout=9&status={status})");
```

**XML**

```xml
<route>
  <from uri="direct:listSlow"/>
  <to uri="rest:get:orders?queryParameters=RAW(connectTimeout=9&amp;status={status})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listSlow
      steps:
        - to:
            uri: rest:get:orders
            parameters:
              queryParameters: "connectTimeout=9&status={status}"
```

## JSON and Java Objects

With `bindingMode=json`, Camel writes a Java object as JSON, and reads the answer into the class of `outType`. Without it, the body is sent as it is, and a Java object fails:

**Java**

```java
from("direct:readOrder")
    .to("rest:get:orders/{id}?bindingMode=json&outType=com.example.Order")
    .log("Title: ${body.title}");

from("direct:createOrder")
    .to("rest:post:orders?bindingMode=json");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:readOrder"/>
    <to uri="rest:get:orders/{id}?bindingMode=json&amp;outType=com.example.Order"/>
    <log message="Title: ${body.title}"/>
  </route>
  <route>
    <from uri="direct:createOrder"/>
    <to uri="rest:post:orders?bindingMode=json"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:readOrder
      steps:
        - to:
            uri: rest:get:orders/{id}
            parameters:
              bindingMode: json
              outType: com.example.Order
        - log:
            message: "Title: ${body.title}"
- route:
    from:
      uri: direct:createOrder
      steps:
        - to:
            uri: rest:post:orders
            parameters:
              bindingMode: json
```

-   For a list, write the class with `[]`, such as `outType=com.example.Order[]`. The body is a `List` then.
    
-   Without `outType`, Camel does not read the answer, and the body is the JSON text.
    
-   An answer with an error status is not read into the class.
    
-   You need `camel-jackson`. For XML, use `bindingMode=xml` and `camel-jaxb`.
    

## Errors, Timeouts and Login

The `rest` component does not send the request itself. Another component does, which is [HTTP](http-component.md) by default. You can use all options of that component in the same URI:

 
| What you need | How |
| --- | --- |
| Handle an error, such as 404 or 500 | The call fails with `HttpOperationFailedException`, which has the status and the answer. Use `onException`, see [HTTP](http-component.md) |
| Go on with the route when there is an error | `throwExceptionOnFailure=false`. Then check the header `CamelHttpResponseCode` |
| Do not wait for ever | `connectTimeout` and `responseTimeout`, in milliseconds |
| Log in | `authMethod=Basic`, `authUsername` and `authPassword`, or a header such as `Authorization` |

This route logs the status, also for an unknown order:

**Java**

```java
from("direct:checkOrder")
    .to("rest:get:orders/{id}?throwExceptionOnFailure=false"
        + "&responseTimeout=5000")
    .log("Status: ${header.CamelHttpResponseCode}");
```

**XML**

```xml
<route>
  <from uri="direct:checkOrder"/>
  <to uri="rest:get:orders/{id}?throwExceptionOnFailure=false&amp;responseTimeout=5000"/>
  <log message="Status: ${header.CamelHttpResponseCode}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:checkOrder
      steps:
        - to:
            uri: rest:get:orders/{id}
            parameters:
              throwExceptionOnFailure: false
              responseTimeout: 5000
        - log:
            message: "Status: ${header.CamelHttpResponseCode}"
```

> **Note**
> As with the HTTP component, Camel sends the headers of the message to the service too. Remove what the service should not see with [Remove Headers](eips/removeHeaders-eip.md).

## The Address of the Service

 
| You call | Set the address |
| --- | --- |
| One service | `camel.component.rest.host` in `application.properties`, as in the example |
| Several services | The option `host` of each endpoint, such as `rest:get:orders/{id}?host={{shop.url}}`. It wins over the first one |

The address has the scheme, the host and the port, and can end with a path, such as `/api`. Without a scheme, Camel uses `http`. When there is no address, the route does not start. The address can also come from the configuration of the Rest DSL (`camel.rest.host` and `camel.rest.port`), but this is mostly for your own services.

Camel removes a `/` at the end of the path: `rest:get:orders/` calls `orders`. When the service needs the `/`, use the HTTP component with the whole URL.

## The HTTP Client

Camel needs one of these components to send the requests:

  
| Component | JAR | Note |
| --- | --- | --- |
| [HTTP](http-component.md) | `camel-http` | Use this one, if you have no reason for another |
| [Vert.x HTTP Client](vertx-http-component.md) | `camel-vertx-http` | Does not block a thread while it waits for the answer |
| [Undertow](undertow-component.md) | `camel-undertow` |  |
| [Netty HTTP](netty-http-component.md) | `camel-netty-http` |  |

Camel uses one that your application uses already. Otherwise, it takes the first one of the table that it finds. To choose one yourself, set `camel.component.rest.producer-component-name`. The Camel CLI adds `camel-http` for you.

> **Note**
> The HTTP component sends no body with a `GET`. The other three do, when the message has one, and some services refuse this. Then set the body to `null` before the call.

## Check the Calls Against an OpenAPI Document

When you have the OpenAPI document of the service, Camel can check at the start that the service has this method and path. So you find a typo before the first message. Add `camel-openapi-java`, and set the option `apiDoc`:

**Java**

```java
from("direct:getChecked")
    .to("rest:get:orders/{id}?apiDoc=shop-api.json");
```

**XML**

```xml
<route>
  <from uri="direct:getChecked"/>
  <to uri="rest:get:orders/{id}?apiDoc=shop-api.json"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getChecked
      steps:
        - to:
            uri: rest:get:orders/{id}
            parameters:
              apiDoc: shop-api.json
```

With a wrong path, the route does not start: `OpenApi api-doc does not contain operation for get:/order/{id}`. Camel does not check the bodies.

To call an operation by its name in the document (the `operationId`), use the [REST OpenApi](rest-openapi-component.md) component.

## Build a REST Service

A route can also start with `from("rest:...")`, and then it answers requests:

**Java**

```java
from("rest:get:hello/{name}")
    .setBody(simple("Hello ${header.name}"));
```

**XML**

```xml
<route>
  <from uri="rest:get:hello/{name}"/>
  <setBody>
    <simple>Hello ${header.name}</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: rest:get:hello/{name}
      steps:
        - setBody:
            expression:
              simple:
                expression: "Hello ${header.name}"
```

This is fine for something small. For a real service, use the [Rest DSL](../../manual/rest-dsl.md), which makes such routes for you, and can do much more:

  
|  | Rest DSL | `from("rest:...")` |
| --- | --- | --- |
| Path parameters as headers | Yes | Yes |
| JSON or XML to Java objects | Yes | No |
| Check the requests and the responses | Yes | No |
| CORS, for calls from a browser | Yes | No |
| Default values of query parameters | Yes | No |
| OpenAPI document | Yes | No |

Both need an HTTP server: [Platform HTTP](platform-http-component.md), which most applications have, [Servlet](servlet-component.md), [Jetty](jetty-component.md), [Undertow](undertow-component.md), [Netty HTTP](netty-http-component.md) or [CoAP](coap-component.md).

## URI Format

```
rest:method:path[:uriTemplate][?options]
```

The `method` is `get`, `post`, `put`, `patch`, `delete` or another HTTP method. Most of the time, `method` and `path` are all you need. You can also split the path into two parts: `rest:get:orders:{id}` is the same as `rest:get:orders/{id}`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The REST endpoint is configured using URI syntax:

```
rest:method:path:uriTemplate
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **method** (common) | 
**Required** The HTTP method of the REST service. The consumer answers requests with this method, and the producer sends the request with it.

Enum values:

-   get
    
-   post
    
-   put
    
-   delete
    
-   patch
    
-   head
    
-   trace
    
-   connect
    
-   options
    





 |  | String |
| **path** (common) | **Required** The base path of the REST service, such as users. Without uriTemplate, it is the whole path, and it can hold {name} path parameters as in uriTemplate. A consumer can end it with \* to match all the paths that start with it. |  | String |
| **uriTemplate** (common) | The path below the base path, such as {id}, which can hold {name} path parameters. The consumer sets each path parameter of a request as a header. The producer fills each {name} with the header of that name, or else the exchange variable of that name. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **consumes** (common) | The media types, separated by comma, that this endpoint takes in, such as application/json. For the consumer, the media types of the request body that the REST service accepts. The producer sets it as the Accept header of the request when the message has no Accept header. |  | String |
| **inType** (common) | The class name of the request body, with \[\] appended for an array. The consumer stores it in the rest registry. With xml binding, the producer uses it as the JAXB context of the request body. |  | String |
| **outType** (common) | The class name of the response body, with \[\] appended for an array. With a binding mode other than off, the producer reads a JSON or XML response into this class, and without it the producer does not read the response. The consumer stores it in the rest registry. |  | String |
| **produces** (common) | The media types, separated by comma, that this endpoint sends, such as application/json. For the consumer, the media types of the response body that the REST service returns. The producer sets it as the Content-Type header of the request when the message has no Content-Type header. |  | String |
| **consumerComponentName** (consumer) | The name of the Camel component that runs the REST service, such as platform-http, servlet or jetty. If not set, the component of the rest configuration is used. If that is not set either, the consumer takes the first component of the CamelContext that is a RestConsumerFactory, then platform-http, then a single RestConsumerFactory in the registry, then servlet, jetty, undertow, netty-http or coap, whichever is on the classpath. |  | String |
| **description** (consumer) | A description of this REST service, which the consumer stores in the rest registry. The Rest DSL sets it from the description of the route, the verb or the rest. |  | String |
| **routeId** (consumer) | The id of the route of this REST service, which the consumer stores in the rest registry to count the requests of the service. The Rest DSL sets it to the id of the route that it creates. This option does not set the id of the route. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **apiDoc** (producer) | The location of the OpenAPI document (JSON or YAML) of the REST service to call: a file, an http or https URL, or a classpath resource. When set, the producer needs camel-openapi-java, and fails to start if the document has no operation for the method and path. If not set, the apiDoc option of the component, or else the producerApiDoc of the rest configuration, is used. |  | String |
| **bindingMode** (producer) | 

The binding mode of the producer, which replaces the bindingMode of the rest configuration (off by default). With json, xml or json\_xml, the producer writes a POJO body as JSON or XML, and reads the response into outType. With auto, it chooses from the Content-Type header, and sends or keeps a body that it cannot bind as it is.

Enum values:

-   auto
    
-   off
    
-   json
    
-   xml
    
-   json\_xml
    





 |  | RestBindingMode |
| **host** (producer) | The scheme, host and port of the REST service to call, with an optional base path, such as [http://myserver:8080/foo](http://myserver:8080/foo). The scheme is http when it is not given. If not set, the host option of the component, or else the host and port of the rest configuration, is used. The producer fails to start without a host. |  | String |
| **producerComponentName** (producer) | The name of the Camel component that sends the HTTP request, such as http or vertx-http. If not set, the producerComponent of the rest configuration is used. If that is not set either, the producer takes the first component of the CamelContext that is a RestProducerFactory, then the component of consumerComponentName, then a single RestProducerFactory in the registry, then http, vertx-http, undertow or netty-http, whichever is on the classpath. |  | String |
| **queryParameters** (producer) | The query string of the request, such as foo=123&bar=456. A value {name} is filled with the header or the exchange variable of that name, and a parameter with the value \\{name?} is left out when neither is set. The endpoint also adds the parameters of its URI that it does not know, except the options of the component that sends the HTTP request. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.rest.`

All 8 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **consumerComponentName** (consumer) | The name of the Camel component that runs the REST services, such as platform-http, servlet or jetty. The consumerComponentName option of an endpoint replaces it. If neither is set, the component of the rest configuration is used. |  | String |
| **apiDoc** (producer) | The location of the OpenAPI document (JSON or YAML) of the REST service to call: a file, an http or https URL, or a classpath resource. The apiDoc option of an endpoint replaces it. If neither is set, the producerApiDoc of the rest configuration is used. |  | String |
| **host** (producer) | The scheme, host and port of the REST service to call, with an optional base path, such as [http://myserver:8080/foo](http://myserver:8080/foo). The host option of an endpoint replaces it. If neither is set, the host and port of the rest configuration are used. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **producerComponentName** (producer) | The name of the Camel component that sends the HTTP requests, such as http or vertx-http. The producerComponentName option of an endpoint replaces it. If neither is set, the producerComponent of the rest configuration is used. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |

## Message Headers

The REST component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelRestHttpQuery** (producer) Constant: [`REST_HTTP_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-rest/latest/org/apache/camel/component/rest/RestConstants.html#REST_HTTP_QUERY) | The query string of the request. The producer sets it from the queryParameters option, with the {name} values filled in. The HTTP producer uses it in place of the query of its endpoint. |  | String |
| **CamelRestHttpUri** (producer) Constant: [`REST_HTTP_URI`](https://javadoc.io/doc/org.apache.camel/camel-rest/latest/org/apache/camel/component/rest/RestConstants.html#REST_HTTP_URI) | The URI of the request, with the path parameters filled in. The producer sets it when it fills a path parameter from a header or a variable, and then removes the CamelHttpPath header. The HTTP producer uses it in place of the URI of its endpoint. |  | String |
| **CamelHttpPath** (producer) Constant: [`HTTP_PATH`](https://javadoc.io/doc/org.apache.camel/camel-rest/latest/org/apache/camel/component/rest/RestConstants.html#HTTP_PATH) | The path of the request, which a REST consumer earlier in the route may have set. The producer removes this header when it sets CamelRestHttpUri, so that the HTTP producer does not append it to that URI. |  | String |
| **CamelHttpMethod** (producer) Constant: [`HTTP_METHOD`](https://javadoc.io/doc/org.apache.camel/camel-rest/latest/org/apache/camel/component/rest/RestConstants.html#HTTP_METHOD) | The HTTP method of the request, in upper case. The producer sets it from the method of the endpoint, and replaces any value that the message has. |  | String |
| **Content-Type** (producer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-rest/latest/org/apache/camel/component/rest/RestConstants.html#CONTENT_TYPE) | The media type of the request body. The producer sets it to the produces option when the message has no Content-Type header. With binding, the producer reads it to choose between JSON and XML. |  | String |
| **Accept** (producer) Constant: [`ACCEPT`](https://javadoc.io/doc/org.apache.camel/camel-rest/latest/org/apache/camel/component/rest/RestConstants.html#ACCEPT) | The media types that the response may have. The producer sets it to the consumes option when the message has no Accept header. |  | String |
| **CamelHttpResponseCode** (producer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-rest/latest/org/apache/camel/component/rest/RestConstants.html#HTTP_RESPONSE_CODE) | The HTTP status code of the response, which the HTTP producer sets. With binding, the producer does not read a response with a code of 300 or more into outType, unless skipBindingOnErrorCode of the rest configuration is false. |  | Integer |

## Message Body

The message body at each side of the REST component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `stream`, `bytes`, `null`, `map` or `file` | The request body as the HTTP consumer gives it (platform-http by default). With bindingMode json, the object of inType, or a Map or a List without inType.
-   With `bindingMode=json`: `map`, `list` or `pojo`
    

Not known when `consumerComponentName` is set.

 |
| **Consumer reply** | `null`, `text`, `bytes` or `stream` | The response body as the HTTP consumer writes it. With bindingMode json, any object, which the binding writes as JSON.

-   With `bindingMode=json`: `any`
    

Not known when `consumerComponentName` is set.

 |
| **Producer input** | `null`, `text`, `bytes`, `stream` or `file` | The request body the HTTP producer sends (the http component by default). With bindingMode json, any object, which the binding writes as JSON.

-   With `bindingMode=json`: `any`
    

Not known when `producerComponentName` is set.

 |
| **Producer output** | `bytes`, `stream` or `null` | The response body as the HTTP producer gives it; with bindingMode json and outType, an object of outType.

Not known when `producerComponentName` or `outType` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).