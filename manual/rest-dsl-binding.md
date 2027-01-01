# Rest DSL - Binding

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Rest DSL](rest-dsl.md)

With _binding_, the route of a REST service works with Java objects. Camel makes the object from the JSON or XML of the request, and writes the object that the route returns as JSON or XML.

## Example

Turn it on for all services in `application.properties`:

```properties
camel.rest.binding-mode = json
```

Add `camel-jackson3` to the project. Camel CLI adds it for you. With Jackson 2, it is `camel-jackson`.

The classes can be records:

_Java-only: the request and the answer_

```java
public record Order(int id, String product) {
}

public record Receipt(int id, String status) {
}
```

Say the class of the request with `type`, and the class of the answer with `outType`:

**Java**

```java
rest("/orders")
    .post().type(Order.class).outType(Receipt.class)
        .to("direct:newOrder");

from("direct:newOrder")
    .log("New order for a ${body.product}")
    .to("bean:orderService");
```

**XML**

```xml
<camel>

    <rest path="/orders">
        <post type="com.acme.Order" outType="com.acme.Receipt">
            <to uri="direct:newOrder"/>
        </post>
    </rest>

    <route>
        <from uri="direct:newOrder"/>
        <log message="New order for a ${body.product}"/>
        <to uri="bean:orderService"/>
    </route>

</camel>
```

**YAML**

```yaml
- rest:
    path: /orders
    post:
      - type: com.acme.Order
        outType: com.acme.Receipt
        to:
          uri: direct:newOrder
- route:
    from:
      uri: direct:newOrder
      steps:
        - log:
            message: "New order for a ${body.product}"
        - to:
            uri: bean:orderService
```

The method of the bean takes an `Order`, and returns a `Receipt`. The client only sees JSON:

```bash
$ curl -H 'Content-Type: application/json' \
    -d '{"id": 7, "product": "pen"}' http://localhost:8080/orders
{"id":7,"status":"ok"}
```

## JSON or XML

 
| Binding mode | What it does |
| --- | --- |
| `off` | Nothing. This is the default. |
| `json` | JSON, with `camel-jackson3` or `camel-jackson` |
| `xml` | XML, with `camel-jaxb` |
| `json_xml` | Both. The application does not start when one of the two is missing. |
| `auto` | What the project has: JSON, XML or both. When there is neither, Camel only logs a warning. |

-   The `Content-Type` of the request says if it is JSON or XML. The `Accept` header says what the client wants back.
    
-   You can set the mode for a single verb too, with `bindingMode`.
    
-   For XML, the class needs the annotations of JAXB, such as `@XmlRootElement`, and the verb needs the `type`. To use Jackson for XML instead, add `camel-jackson3xml` or `camel-jacksonxml`, and set `camel.rest.xml-data-format = jacksonXml`.
    

> **Note**
> With `auto`, a request with XML is also accepted by a verb that says `consumes("application/json")`. Use the mode `json`, or turn on [validation](rest-dsl-validation.md#_client_request_and_response_validation), when you only want JSON.

## The Body in the Route

 
| The verb has | The body is |
| --- | --- |
| `type(Order.class)` | An `Order` |
| `type(Order[].class)`, or `com.acme.Order[]` in XML and YAML | A `List` of `Order` |
| No `type`, and the request is a JSON object | A `Map` |
| No `type`, and the request is a JSON array | A `List` |

-   The class can be a Java record, such as `record Order(int id, String product)`, or a class with getters and setters. The route reads a field of both by its name, such as `${body.product}`.
    
-   A field that is missing in the JSON is `0`, `false` or `null` in the object, with no error.
    
-   A field that the class does not have is an error, and so is a wrong type: the client gets the status `400`. See [Options of Jackson](#_enabling_or_disabling_jackson_json_features) to accept unknown fields.
    
-   `type` and `outType` are also in the [OpenAPI document](rest-dsl.md#_documenting_the_responses).
    

## The Answer

 
| The route ends with | The client gets |
| --- | --- |
| An object, a `Map` or a `List` | JSON or XML |
| A `String` that is a JSON object or array, or bytes or a stream | The same, as it is |
| Another `String`, such as `hello` | `"hello"`, which is a text in JSON |
| Any body, and another `Content-Type` that the route sets, such as `text/plain` | The body as it is |
| Any body, and a status from `300` up | The body as it is, see [Errors as JSON](rest-dsl-validation.md#_defining_a_custom_error_message_as_is) |

Camel sets the `Content-Type` to `application/json` or `application/xml`. To keep one of your own, such as `application/user.v2+json`, turn this off:

```properties
camel.rest.data-format-properties[contentTypeHeader] = false
```

## The Request as It Is

Turn binding off for a verb to get the body as the client sent it, such as to store the text:

**Java**

```java
rest("/orders")
    .post("/raw").bindingMode(RestBindingMode.off)
        .to("direct:rawOrder");

from("direct:rawOrder")
    .log("Received ${body}")
    .unmarshal().json(Order.class)
    .to("bean:orderService")
    .marshal().json();
```

**XML**

```xml
<camel>

    <rest path="/orders">
        <post path="/raw" bindingMode="off">
            <to uri="direct:rawOrder"/>
        </post>
    </rest>

    <route>
        <from uri="direct:rawOrder"/>
        <log message="Received ${body}"/>
        <unmarshal>
            <json unmarshalType="com.acme.Order"/>
        </unmarshal>
        <to uri="bean:orderService"/>
        <marshal>
            <json/>
        </marshal>
    </route>

</camel>
```

**YAML**

```yaml
- rest:
    path: /orders
    post:
      - path: /raw
        bindingMode: "off"
        to:
          uri: direct:rawOrder
- route:
    from:
      uri: direct:rawOrder
      steps:
        - log:
            message: "Received ${body}"
        - unmarshal:
            json:
              unmarshalType: com.acme.Order
        - to:
            uri: bean:orderService
        - marshal:
            json: {}
```

The answer is not converted either, so the route makes the JSON itself, with `marshal`.

Do this for a file upload too. With [Platform HTTP](../components/4.22.x/platform-http-component.md#_file_attachments_handling), the file is then the body. With [Servlet](../components/4.22.x/servlet-component.md), set `attachmentMultipartBinding=true` to get the files as attachments.

> **Note**
> In YAML, write `"off"` in quotes. Without them, it can be read as `false`.

## Options of Jackson

You can turn features of Jackson on and off: `json.in.` is for requests, and `json.out.` for answers. This one accepts JSON with fields that the class does not have:

**Java**

```java
restConfiguration()
    .bindingMode(RestBindingMode.json)
    .dataFormatProperty("json.in.disableFeatures", "FAIL_ON_UNKNOWN_PROPERTIES");
```

**XML**

```xml
<restConfiguration bindingMode="json">
    <dataFormatProperty key="json.in.disableFeatures"
                        value="FAIL_ON_UNKNOWN_PROPERTIES"/>
</restConfiguration>
```

**YAML**

```yaml
- restConfiguration:
    bindingMode: json
    dataFormatProperty:
      - key: json.in.disableFeatures
        value: FAIL_ON_UNKNOWN_PROPERTIES
```

-   `json.in.enableFeatures` turns features on. Put commas between several of them.
    
-   The names are from `SerializationFeature`, `DeserializationFeature` and `MapperFeature` of Jackson. With Jackson 3, also from `DateTimeFeature`, `EnumFeature`, `JsonNodeFeature`, `StreamReadFeature` and `StreamWriteFeature`.
    
-   The binding also uses the options that you set for the data format, such as `camel.dataformat.jackson.include = NON_NULL`.
    

### Your Own ObjectMapper

To use your own `ObjectMapper`, name the bean for both directions. One that you set on the data format is not used here:

**Java**

```java
restConfiguration()
    .bindingMode(RestBindingMode.json)
    .dataFormatProperty("json.in.objectMapper", "#myMapper")
    .dataFormatProperty("json.out.objectMapper", "#myMapper");
```

**XML**

```xml
<restConfiguration bindingMode="json">
    <dataFormatProperty key="json.in.objectMapper" value="#myMapper"/>
    <dataFormatProperty key="json.out.objectMapper" value="#myMapper"/>
</restConfiguration>
```

**YAML**

```yaml
- restConfiguration:
    bindingMode: json
    dataFormatProperty:
      - key: json.in.objectMapper
        value: "#myMapper"
      - key: json.out.objectMapper
        value: "#myMapper"
```

Your mapper then decides what happens with unknown fields. When there is only one `ObjectMapper` in the registry, you can set `json.in.autoDiscoverObjectMapper` and `json.out.autoDiscoverObjectMapper` to `true` instead.