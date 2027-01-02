# Rest DSL - Error Handling and Validation

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Rest DSL](rest-dsl.md)

This page is about requests that go wrong: what the client gets, and how to change it.

## When the Route Fails

When a route fails with an exception, the client gets the status `500` and no text, so it does not see what is inside your application. To say more, handle the exception, and set the status and the body:

**Java**

```java
onException(OutOfStockException.class)
    .handled(true)
    .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(409))
    .setHeader(Exchange.CONTENT_TYPE, constant("application/json"))
    .setBody(simple("{\"error\": \"${escape(json,${exception.message})}\"}"));
```

**XML**

```xml
<routeConfiguration>
    <onException>
        <exception>com.acme.OutOfStockException</exception>
        <handled>
            <constant>true</constant>
        </handled>
        <setHeader name="CamelHttpResponseCode">
            <constant>409</constant>
        </setHeader>
        <setHeader name="Content-Type">
            <constant>application/json</constant>
        </setHeader>
        <setBody>
            <simple>{"error": "${escape(json,${exception.message})}"}</simple>
        </setBody>
    </onException>
</routeConfiguration>
```

**YAML**

```yaml
- onException:
    exception:
      - com.acme.OutOfStockException
    handled:
      constant:
        expression: "true"
    steps:
      - setHeader:
          name: CamelHttpResponseCode
          expression:
            constant:
              expression: "409"
      - setHeader:
          name: Content-Type
          expression:
            constant:
              expression: application/json
      - setBody:
          expression:
            simple:
              expression: '{"error": "${escape(json,${exception.message})}"}'
```

`escape(json,...)` takes care of quotes in the message. Only send messages that are made for the client, as the message of any other exception can have internal details in it.

You can set the header in a [Choice](../components/4.22.x/eips/choice-eip.md) too, such as `404` when there is no such order. See [Status Codes](rest-dsl.md#_returning_an_http_status_code).

## Errors as JSON

With [binding](rest-dsl-binding.md), an object becomes JSON only when all went well. From status `300` up, Camel sends the body as it is. This is fine for a text, as above. For a `Map` or an object of your own, there is nothing that can write it, and the client gets a `500`.

To send objects for errors too, set:

```properties
camel.rest.skip-binding-on-error-code = false
```

A route can then end with an object such as `Map.of("error", "The order is too late")`. For a text, set the `Content-Type` to `text/plain`, so it is not converted.

## Checking the Request

Camel can check each request before it calls the route. It is off by default:

```properties
camel.rest.client-request-validation = true
```

In Java, this is `restConfiguration().clientRequestValidation(true)`. You can also set it for a single verb.

 
| What is wrong | Status |
| --- | --- |
| The `Content-Type` is not one that the service takes (`consumes`) | `415` |
| The client does not `Accept` what the service answers (`produces`) | `406` |
| A parameter or header that is `required` is missing | `400` |
| A parameter or header has a value that is not one of the `allowableValues` | `400` |
| The body is `required`, and there is none | `400` |
| The body is not valid JSON | `400` |

-   The `dataType` of a parameter is only for the documentation. `page=x` goes to your route, also when the type is `integer`.
    
-   [Platform HTTP](../components/4.22.x/platform-http-component.md) checks the `Content-Type` and `Accept` itself, also without this option. It answers `415` for a `post` without a `Content-Type`.
    
-   With [contract first](rest-dsl-openapi.md), add `camel-openapi-validator` to check the whole request against the specification, see [OpenAPI Validator](../components/4.22.x/others/openapi-validator.md). Do not add it when you write the services in code, as nothing is checked then.
    

## Parameters and Default Values

Say with `param` what a service takes. Here `page` must be there, `lang` can be one of two values, and the body of the `post` must not be empty:

**Java**

```java
rest("/orders")
    .get()
        .param().name("page").type(RestParamType.query).required(true).endParam()
        .param().name("lang").type(RestParamType.query)
            .defaultValue("en").allowableValues("en", "da").endParam()
        .to("direct:listOrders")
    .post()
        .param().name("body").type(RestParamType.body).required(true).endParam()
        .to("direct:newOrder");
```

**XML**

```xml
<rest path="/orders">
    <get>
        <param name="page" type="query" required="true"/>
        <param name="lang" type="query" required="false" defaultValue="en">
            <allowableValues>
                <value>en</value>
                <value>da</value>
            </allowableValues>
        </param>
        <to uri="direct:listOrders"/>
    </get>
    <post>
        <param name="body" type="body" required="true"/>
        <to uri="direct:newOrder"/>
    </post>
</rest>
```

**YAML**

```yaml
- rest:
    path: /orders
    get:
      - param:
          - name: page
            type: query
            required: true
          - name: lang
            type: query
            required: false
            defaultValue: en
            allowableValues:
              - value: en
              - value: da
        to:
          uri: direct:listOrders
    post:
      - param:
          - name: body
            type: body
            required: true
        to:
          uri: direct:newOrder
```

-   The default value works without validation too. When the client does not send `lang`, the route gets the header `lang` with the value `en`.
    
-   Use the type `header` for an HTTP header.
    
-   The parameters are also in the [OpenAPI document](rest-dsl.md#_documenting_the_responses).
    

## One Error Format for the API

A request that is refused by the validation never comes to a route, so `onException` does not see it. Say with `clientError` what the client gets instead of the plain text. It is a template in the [Simple](../components/4.22.x/languages/simple-language.md) language, for a status or for all of them (`default`):

**Java**

```java
restConfiguration()
    .clientRequestValidation(true)
    .clientError(400, """
        {
          "error": "The request is not valid",
          "details": ${toJson(${variable.CamelRestErrorReasons})}
        }
        """)
    .clientError("default", "resource:classpath:errors/default.json");
```

**XML**

```xml
<restConfiguration clientRequestValidation="true">
    <clientError status="400"><![CDATA[
        {
          "error": "The request is not valid",
          "details": ${toJson(${variable.CamelRestErrorReasons})}
        }
    ]]></clientError>
    <clientError status="default">resource:classpath:errors/default.json</clientError>
</restConfiguration>
```

**YAML**

```yaml
- restConfiguration:
    clientRequestValidation: true
    clientError:
      - status: "400"
        body: |-
          {
            "error": "The request is not valid",
            "details": ${toJson(${variable.CamelRestErrorReasons})}
          }
      - status: "default"
        body: "resource:classpath:errors/default.json"
```

**Properties**

```properties
camel.rest.client-request-validation = true
camel.rest.client-error[400] = {"error": "The request is not valid", "details": ${toJson(${variable.CamelRestErrorReasons})}}
camel.rest.client-error[default] = resource:classpath:errors/default.json
```

A client that sends JSON that is cut off gets:

```json
{
  "error": "The request is not valid",
  "details": ["Invalid JSon payload."]
}
```

-   The variable `CamelRestErrorStatus` has the status, and `CamelRestErrorReasons` the list of reasons.
    
-   The `Content-Type` is JSON, XML or text, as the template looks like. For another one, such as `application/problem+json`, set `clientErrorContentType`.
    
-   You can use the request in the template, such as a header. Write it with `${escape(json,${header.X-Correlation-ID})}`, or a client could add fields to your answer.
    
-   When the template has an error, Camel does not start.
    
-   Without the validation, JSON that cannot be read fails in the binding. The client then gets a `400` without a text, and `onException` can change this. The exception is `tools.jackson.core.exc.StreamReadException`, or `com.fasterxml.jackson.core.JsonParseException` with Jackson 2.
    

Not all requests are refused by Camel:

 
| Status | Who answers |
| --- | --- |
| `400` | Camel, when the validation is on |
| `415`, `406` | The HTTP server, with Platform HTTP. To leave it to Camel, set `serverRequestValidation=false` on the component. |
| `404`, `405` | The HTTP server. With contract first, set `unmatchedRequestHandling` to `camel`, see [Unmatched requests](../components/next/rest-openapi-component.md#_unmatched_requests). |

### With Java Code

When a template is not enough, add a bean that implements `RestClientRequestValidator`. Camel uses it instead of its own, so let it call the one of Camel, and change the answer: `DefaultRestClientRequestValidator`, or `OpenApiRestClientRequestValidator` of `camel-openapi-validator`.

With contract first, the bean can be a `RestUnmatchedRequestHandler` too, for `404` and `405`. This one answers with `application/problem+json` for all of them:

_Java-only: one format for all refused requests_

```java
public class ApiErrors
        implements RestClientRequestValidator, RestUnmatchedRequestHandler {

    // the validator that finds the errors
    private final RestClientRequestValidator validator
            = new OpenApiRestClientRequestValidator();

    @Override
    public ValidationError validate(Exchange exchange, ValidationContext context) {
        ValidationError error = validator.validate(exchange, context);
        if (error == null) {
            return null;
        }
        exchange.getMessage().setHeader(Exchange.CONTENT_TYPE, "application/problem+json");
        return new ValidationError(
                error.statusCode(),
                problem(error.statusCode(), "The request is not valid", error.body()));
    }

    @Override
    public void handle(Exchange exchange, int statusCode, List<String> allowedMethods) {
        String title = switch (statusCode) {
            case 404 -> "There is no such resource";
            case 405 -> "The method is not allowed";
            default -> "The media type is not supported";
        };
        if (!allowedMethods.isEmpty()) {
            exchange.getMessage().setHeader("Allow", String.join(", ", allowedMethods));
        }
        exchange.getMessage().setHeader(Exchange.HTTP_RESPONSE_CODE, statusCode);
        exchange.getMessage().setHeader(Exchange.CONTENT_TYPE, "application/problem+json");
        exchange.getMessage().setBody(problem(statusCode, title, null));
    }

    private static String problem(int status, String title, String detail) {
        JsonObject json = new JsonObject();
        json.put("status", status);
        json.put("title", title);
        if (detail != null) {
            json.put("detail", detail);
        }
        return json.toJson();
    }
}
```

There can be only one such bean. `clientError` is not used for what the bean refuses.

## Checking the Answers

Camel can also check what _your service_ answers. This is for development, as the client gets a `500` when something is wrong:

```properties
camel.rest.client-response-validation = true
```

It compares the status, the `Content-Type` and the headers with the `responseMessage` of the verb, and checks that the JSON is valid.