# REST DSL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With the Rest DSL you write a REST service as paths and verbs, such as `get` and `post`. Each of them calls a Camel route, which does the work.

This page is about writing the service in your code. When you already have an OpenAPI specification, start from the file instead, see [Contract First with OpenAPI](rest-dsl-openapi.md).

## Example

This service returns an order, and takes new ones:

**Java**

```java
rest("/orders")
    .get("/{id}").to("direct:getOrder")
    .post().to("direct:newOrder");

from("direct:getOrder")
    .setBody(simple("This is order ${header.id}"));

from("direct:newOrder")
    .log("New order: ${body}")
    .setBody(constant("Thank you"));
```

**XML**

```xml
<camel>

    <rest path="/orders">
        <get path="/{id}">
            <to uri="direct:getOrder"/>
        </get>
        <post>
            <to uri="direct:newOrder"/>
        </post>
    </rest>

    <route>
        <from uri="direct:getOrder"/>
        <setBody>
            <simple>This is order ${header.id}</simple>
        </setBody>
    </route>

    <route>
        <from uri="direct:newOrder"/>
        <log message="New order: ${body}"/>
        <setBody>
            <constant>Thank you</constant>
        </setBody>
    </route>

</camel>
```

**YAML**

```yaml
- rest:
    path: /orders
    get:
      - path: "/{id}"
        to:
          uri: direct:getOrder
    post:
      - to:
          uri: direct:newOrder
- route:
    from:
      uri: direct:getOrder
      steps:
        - setBody:
            expression:
              simple:
                expression: "This is order ${header.id}"
- route:
    from:
      uri: direct:newOrder
      steps:
        - log:
            message: "New order: ${body}"
        - setBody:
            expression:
              constant:
                expression: Thank you
```

Save it to a file and run it with [Camel CLI](camel-jbang.md), such as `camel run orders.camel.yaml`. Then call it:

```bash
$ curl http://localhost:8080/orders/7
This is order 7

$ curl -H 'Content-Type: text/plain' -d 'two pens' http://localhost:8080/orders
Thank you
```

## What the Route Gets

![A request goes from the HTTP server to the Rest binding (default query values, validation, JSON or XML to a Java type) and then to the route; the answer goes back through the Rest binding (CORS headers, Java object to JSON or XML, validation) and the HTTP server writes the response](_images/rest-dsl-request-flow.svg)

 
| Of the request | In the route |
| --- | --- |
| The body | The message body |
| A path parameter, such as `{id}` | The header `id` |
| A query parameter, such as `?verbose=true` | The header `verbose` |
| An HTTP header | A header with the same name |
| The path, such as `/orders/7` | The header `CamelHttpPath` |

The body that the route ends with is the answer.

The Rest binding can do more, but it is off until you turn it on:

-   JSON or XML to Java objects, and back, see [Binding](rest-dsl-binding.md)
    
-   Checking the request and the response, see [Error Handling and Validation](rest-dsl-validation.md)
    
-   CORS, for calls from web pages of another site, see [Configuration](rest-dsl-configuration.md)
    

## Status Codes

The client gets one of these:

 
| Status | When |
| --- | --- |
| `200` | The route ended with a body |
| `204` | The route ended without a body |
| `404` | There is no service with this path |
| `405` | The path is there, but not with this verb |
| `500` | The route failed with an exception |

For another status, set the header `CamelHttpResponseCode` in the route. This one answers with `404` for a product that is not there:

**Java**

```java
rest("/stock")
    .get("/{sku}").to("direct:stock");

from("direct:stock")
    .choice()
        .when(simple("${header.sku} == 'CAMEL-MUG'"))
            .setBody(constant("{\"sku\": \"CAMEL-MUG\", \"qty\": 42}"))
        .otherwise()
            .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(404))
            .setBody(constant("{\"error\": \"unknown product\"}"));
```

**XML**

```xml
<camel>

    <rest path="/stock">
        <get path="/{sku}">
            <to uri="direct:stock"/>
        </get>
    </rest>

    <route>
        <from uri="direct:stock"/>
        <choice>
            <when>
                <simple>${header.sku} == 'CAMEL-MUG'</simple>
                <setBody>
                    <constant>{"sku": "CAMEL-MUG", "qty": 42}</constant>
                </setBody>
            </when>
            <otherwise>
                <setHeader name="CamelHttpResponseCode">
                    <constant>404</constant>
                </setHeader>
                <setBody>
                    <constant>{"error": "unknown product"}</constant>
                </setBody>
            </otherwise>
        </choice>
    </route>

</camel>
```

**YAML**

```yaml
- rest:
    path: /stock
    get:
      - path: "/{sku}"
        to:
          uri: direct:stock
- route:
    from:
      uri: direct:stock
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.sku} == 'CAMEL-MUG'"
                steps:
                  - setBody:
                      expression:
                        constant:
                          expression: '{"sku": "CAMEL-MUG", "qty": 42}'
            otherwise:
              steps:
                - setHeader:
                    name: CamelHttpResponseCode
                    expression:
                      constant:
                        expression: "404"
                - setBody:
                    expression:
                      constant:
                        expression: '{"error": "unknown product"}'
```

To choose the status for an exception, such as `409` for a conflict, set the header in [`onException`](exception-clause.md). See [Error Handling and Validation](rest-dsl-validation.md) for an example.

## Paths

The path of the service and the path of the verb together are the path to call: `/orders` and `/{id}` give `/orders/{id}`. You can leave out one of them, and it does not matter if you write a `/` too many or too few.

-   A parameter is a whole part of the path, from one `/` to the next. `/{name}.{type}` does not work. Use one parameter, and split the value in the route: for `report.pdf`, `${substringBefore(${header.name},'.')}` is `report`.
    
-   With `*` at the end, the service gets all the paths that start like this. `/files/*` gets `/files/2026/report.pdf`. Read the path from the header `CamelHttpPath`.
    

## The HTTP Server

The Rest DSL needs an HTTP server. Use [Platform HTTP](../components/4.22.x/platform-http-component.md), which is the server of Camel Main, Spring Boot or Quarkus. Camel CLI adds it for you. In a project of your own, add `camel-rest` and `camel-platform-http`.

These work too: [Servlet](../components/4.22.x/servlet-component.md), [Jetty](../components/4.22.x/jetty-component.md), [Undertow](../components/4.22.x/undertow-component.md), [Netty HTTP](../components/4.22.x/netty-http-component.md) and [CoAP](../components/4.22.x/coap-component.md). How to choose one, and how to set the port and the path before all services, is on the page about [Configuration](rest-dsl-configuration.md).

Settings for all your services go in `application.properties` as `camel.rest.*`, or in one `restConfiguration` next to the services. This one turns JSON into Java objects and back, which needs `camel-jackson`, and serves the OpenAPI document of the next section:

**Java**

```java
restConfiguration()
    .bindingMode(RestBindingMode.json)
    .apiContextPath("/api-doc");
```

**XML**

```xml
<restConfiguration bindingMode="json" apiContextPath="/api-doc"/>
```

**YAML**

```yaml
- restConfiguration:
    bindingMode: json
    apiContextPath: /api-doc
```

> **Note**
> The [Rest](../components/4.22.x/rest-component.md) component is something else. A route that starts with `from("rest:...")` has none of the Rest binding. To _call_ a REST service, use `to("rest:...")` or the [HTTP](../components/4.22.x/http-component.md) component.

## The OpenAPI Document

Camel can serve an OpenAPI document that describes your service. Add `camel-openapi-java`, and say where:

```properties
camel.rest.api-context-path = /api-doc
```

An operation has only a `default` response in it, until you say more. So say what it takes and answers:

**Java**

```java
rest("/orders")
    .get("/{id}")
        .outType(Order.class)
        .responseMessage().code(200).message("The order")
            .responseModel(Order.class).endResponseMessage()
        .responseMessage().code(404).message("No such order").endResponseMessage()
        .to("direct:getOrder");
```

**XML**

```xml
<rest path="/orders">
    <get path="/{id}" outType="com.example.Order">
        <responseMessage code="200" message="The order"
                         responseModel="com.example.Order"/>
        <responseMessage code="404" message="No such order"/>
        <to uri="direct:getOrder"/>
    </get>
</rest>
```

**YAML**

```yaml
- rest:
    path: /orders
    get:
      - path: "/{id}"
        outType: com.example.Order
        responseMessage:
          - code: "200"
            message: The order
            responseModel: com.example.Order
          - code: "404"
            message: No such order
        to:
          uri: direct:getOrder
```

Use `type` for the body of the request, such as for a `post`. A client that checks the answers against the document then finds what it expects.

## One Route for Each Service

Each verb becomes a Camel route. You see it in the metrics, in JMX and with `camel get route`, as every other route.

When a verb calls a `direct` route, Camel makes _one_ route of the two. So the example at the top has two routes, and not four. This is called _inlining_, and it has two consequences:

-   Another route cannot call the `direct` route, because it is no longer there. The call fails after 30 seconds with a `DirectConsumerNotAvailableException`.
    
-   Two verbs of the same `rest` cannot call the same `direct` route. The application does not start, and the error is `Duplicate to in rest-dsl`. When the verbs are in two different `rest`, the route is not inlined, and stays a route of its own.
    

To use the same steps from many places, put them in a second `direct` route. Here an order can come from the service, and from Kafka:

**Java**

```java
rest("/orders")
    .post().to("direct:postOrder");

from("direct:postOrder")
    .to("direct:saveOrder");

from("kafka:orders")
    .to("direct:saveOrder");

from("direct:saveOrder")
    .log("Saving ${body}");
```

**XML**

```xml
<camel>

    <rest path="/orders">
        <post>
            <to uri="direct:postOrder"/>
        </post>
    </rest>

    <route>
        <from uri="direct:postOrder"/>
        <to uri="direct:saveOrder"/>
    </route>

    <route>
        <from uri="kafka:orders"/>
        <to uri="direct:saveOrder"/>
    </route>

    <route>
        <from uri="direct:saveOrder"/>
        <log message="Saving ${body}"/>
    </route>

</camel>
```

**YAML**

```yaml
- rest:
    path: /orders
    post:
      - to:
          uri: direct:postOrder
- route:
    from:
      uri: direct:postOrder
      steps:
        - to:
            uri: direct:saveOrder
- route:
    from:
      uri: kafka:orders
      steps:
        - to:
            uri: direct:saveOrder
- route:
    from:
      uri: direct:saveOrder
      steps:
        - log:
            message: "Saving ${body}"
```

To turn inlining off for the whole application, set `camel.rest.inline-routes = false`.

The route has the ID of the `direct` route, such as `from("direct:postOrder").routeId("postOrder")`. When this has none, it is the `routeId` of the verb.

## Turning Off a Service

With `disabled`, a verb is left out. With a [property placeholder](using-propertyplaceholder.md), you can do this in one environment only:

**Java**

```java
rest("/orders")
    .get("/{id}").to("direct:getOrder")
    .delete("/{id}").disabled("{{orders.noDelete}}").to("direct:deleteOrder");
```

**XML**

```xml
<rest path="/orders">
    <get path="/{id}">
        <to uri="direct:getOrder"/>
    </get>
    <delete path="/{id}" disabled="{{orders.noDelete}}">
        <to uri="direct:deleteOrder"/>
    </delete>
</rest>
```

**YAML**

```yaml
- rest:
    path: /orders
    get:
      - path: "/{id}"
        to:
          uri: direct:getOrder
    delete:
      - path: "/{id}"
        disabled: "{{orders.noDelete}}"
        to:
          uri: direct:deleteOrder
```

With `orders.noDelete = true`, a client that wants to delete an order gets the status `405`.

## Testing

A test cannot send to the `direct` route of a verb, as it is inlined. There are three ways:

-   **Call it over HTTP**, as a client does. Use a free port, such as from `AvailablePortFinder` of `camel-test-junit6`. With Spring Boot, use `@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)` and read the port from the property `local.server.port`.
    
-   **Replace the input** of the route with [AdviceWith](advice-with.md), as below. The Rest binding still runs.
    
-   **Turn inlining off** in the test, with `camel.rest.inline-routes = false`. The test can then send to the `direct` route. The Rest binding does not run, so send the Java object, and not JSON.
    

For this service, which gets a Java object from JSON:

_Java-only: the service to test_

```java
restConfiguration().bindingMode(RestBindingMode.json);

rest("/orders")
    .post().type(Order.class).to("direct:newOrder");

from("direct:newOrder").routeId("newOrder")
    .to("bean:orderService");
```

The test replaces the input of the route `newOrder` with `direct:start`, and sends JSON to it:

_Java-only: the test_

```java
public class NewOrderTest extends CamelTestSupport {

    public NewOrderTest() {
        testConfiguration().withUseAdviceWith(true);
    }

    @Test
    public void testNewOrder() throws Exception {
        AdviceWith.adviceWith(context, "newOrder",
                a -> a.replaceFromWith("direct:start"));
        context.start();

        String reply = template.requestBody("direct:start",
                "{\"id\": 123, \"amount\": 2}", String.class);
        // assert on the reply
    }
}
```

## More Information

-   [Binding](rest-dsl-binding.md), for JSON and XML to Java objects
    
-   [Configuration](rest-dsl-configuration.md), for the port, CORS and checking of OAuth tokens
    
-   [Error Handling and Validation](rest-dsl-validation.md)
    
-   [Contract First with OpenAPI](rest-dsl-openapi.md)