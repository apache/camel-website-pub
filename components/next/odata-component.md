# OData

**Since Camel 4.23**

**Only producer is supported**

The OData component allows you to interact with OData V4 services using standard OData CRUD operations.

The component provides OData-specific request and response handling while using Camel HTTP as the underlying HTTP transport.

The OData component is the successor to the deprecated `camel-olingo4` component.

The component supports OData V4 services using JSON representations.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-odata</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI Format

### odata:httpUri

Where `httpUri` is the base URL of the OData entity set or resource.

For example:

```text
odata:http://localhost:8080/odata/Products
odata:https://services.odata.org/V4/Northwind/Northwind.svc/Categories
```

The URI can also contain endpoint options as query parameters.

The OData query options can alternatively be configured on the endpoint or supplied dynamically using message headers.

The component uses Camel HTTP for the underlying HTTP transport.

## Configuring Options

Camel components are configured on two separate levels:

-   component level
    
-   endpoint level
    

### Configuring Component Options

At the component level, you set general and shared configurations that are, then, inherited by the endpoints. It is the highest configuration level.

For example, a component may have security settings, credentials for authentication, urls for network connection and so forth.

Some components only have a few options, and others may have many. Because components typically have pre-configured defaults that are commonly used, then you may often only need to configure a few options on a component; or none at all.

You can configure components using:

-   the [Component DSL](../../manual/component-dsl.md).
    
-   in a configuration file (`application.properties`, `*.yaml` files, etc).
    
-   directly in the Java code.
    

### Configuring Endpoint Options

You usually spend more time setting up endpoints because they have many options. These options help you customize what you want the endpoint to do. The options are also categorized into whether the endpoint is used as a consumer (_from_), as a producer (_to_), or both.

Configuring endpoints is most often done directly in the endpoint URI as _path_ and _query_ parameters. You can also use the [Endpoint DSL](../../manual/Endpoint-dsl.md) and [DataFormat DSL](../../manual/dataformat-dsl.md) as a _type safe_ way of configuring endpoints and data formats in Java.

A good practice when configuring options is to use [Property Placeholders](../../manual/using-propertyplaceholder.md).

Property placeholders provide a few benefits:

-   They help prevent using hardcoded urls, port numbers, sensitive information, and other settings.
    
-   They allow externalizing the configuration from the code.
    
-   They help the code to become more flexible and reusable.
    

The following two sections list all the options, firstly for the component followed by the endpoint.

## Component Options

The OData component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The OData endpoint is configured using URI syntax:

odata:httpUri

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **httpUri** (producer) | **Required** The URL of the OData entity set or resource, such as [http://localhost:8080/odata/Products](http://localhost:8080/odata/Products). For READ\_ENTRY, UPDATE and DELETE the key of the CamelODataKey header is appended to it in parentheses. Its scheme (http or https) selects the Camel HTTP component that sends the requests. |  | URI |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **count** (producer) | Whether to send the $count query option, which asks the service to return the total number of matching entities (true) or not (false). The component sets the returned count in the CamelODataCount header. When not set, $count is not sent. The CamelODataIncludeCount header overrides this option. |  | Boolean |
| **expand** (producer) | The $expand query option: a comma-separated list of the navigation properties whose related entities to include in the response, such as Category. The CamelODataExpand header overrides this option. |  | String |
| **filter** (producer) | The $filter query option: an expression that selects the entities to return, such as Name eq 'Laptop'. The CamelODataFilter header overrides this option. |  | String |
| **operation** (producer) | 
The OData operation to perform: READ\_SET reads a collection of entities (GET), READ\_ENTRY reads one entity (GET), CREATE creates an entity from the message body (POST), UPDATE changes the properties of an entity that are in the message body (PATCH) and DELETE deletes an entity (DELETE). READ\_ENTRY, UPDATE and DELETE take the key of the entity from the CamelODataKey header. The CamelODataOperation header overrides this option.

Enum values:

-   READ\_SET
    
-   READ\_ENTRY
    
-   CREATE
    
-   UPDATE
    
-   DELETE
    





 | READ\_SET | ODataOperation |
| **orderBy** (producer) | The $orderby query option: a comma-separated list of the properties to sort by, each optionally followed by asc or desc, such as Name desc. The CamelODataOrderBy header overrides this option. |  | String |
| **select** (producer) | The $select query option: a comma-separated list of the properties to return, such as ID,Name. The CamelODataSelect header overrides this option. |  | String |
| **skip** (producer) | The $skip query option: the number of entities to skip before the first one returned. The CamelODataSkip header overrides this option. |  | Integer |
| **top** (producer) | The $top query option: the maximum number of entities to return. The CamelODataTop header overrides this option. |  | Integer |
| **cookieHandler** (producer (advanced)) | To use a custom CookieHandler for the HTTP session cookies of the OData service. By default each producer keeps the cookies of every exchange it sends. With org.apache.camel.http.base.cookie.ExchangeCookieHandler the cookies belong to the exchange, so a CSRF token fetched through one OData endpoint can be sent with a write through another. |  | CookieHandler |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **authBearerToken** (security) | Bearer token for Bearer authentication. |  | String |
| **authMethod** (security) | Authentication method to use (e.g., Basic, Bearer). |  | String |
| **authPassword** (security) | Password for Basic authentication. |  | String |
| **authUsername** (security) | Username for Basic authentication. |  | String |
| **sslContextParameters** (security) | The SSL/TLS configuration (SSLContextParameters) of the connections to the OData service, passed to the Camel HTTP endpoint that sends the requests. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Whether to use the global SSL context parameters of the CamelContext when sslContextParameters is not set. | false | boolean |

## Message Headers

The OData component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelODataOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#OPERATION) | 
The OData operation to perform, overriding the operation option.

Enum values:

-   READ\_SET
    
-   READ\_ENTRY
    
-   CREATE
    
-   UPDATE
    
-   DELETE
    





 |  | ODataOperation |
| **CamelODataKey** (producer) Constant: [`KEY`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#KEY) | The key of the entity for READ\_ENTRY, UPDATE and DELETE, appended to the endpoint URI in parentheses, such as 101 or 'ABC-123'. The value is used as it is, so a string key needs its quotes; only a ? or # in it is percent-encoded. |  | String |
| **CamelODataETag** (producer) Constant: [`ETAG`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#ETAG) | The ETag of the entity. When set, it is sent in the If-Match request header, so that the service applies the request only if the entity still has this ETag. After the call, the ETag of the response, from its ETag header or its odata.etag control information. |  | String |
| **CamelODataNextLink** (producer) Constant: [`NEXT_LINK`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#NEXT_LINK) | The URL of the next page of results, from the odata.nextLink control information of the response. |  | String |
| **CamelODataIncludeCount** (producer) Constant: [`INCLUDE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#INCLUDE_COUNT) | Whether to send the $count query option, overriding the count option. |  | Boolean |
| **CamelODataCount** (producer) Constant: [`COUNT`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#COUNT) | The total number of matching entities, from the odata.count control information of the response. |  | Long |
| **CamelODataFilter** (producer) Constant: [`FILTER`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#FILTER) | The $filter query option, overriding the filter option. |  | String |
| **CamelODataSelect** (producer) Constant: [`SELECT`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#SELECT) | The $select query option, overriding the select option. |  | String |
| **CamelODataExpand** (producer) Constant: [`EXPAND`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#EXPAND) | The $expand query option, overriding the expand option. |  | String |
| **CamelODataOrderBy** (producer) Constant: [`ORDER_BY`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#ORDER_BY) | The $orderby query option, overriding the orderBy option. |  | String |
| **CamelODataTop** (producer) Constant: [`TOP`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#TOP) | The $top query option, overriding the top option. |  | Integer |
| **CamelODataSkip** (producer) Constant: [`SKIP`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#SKIP) | The $skip query option, overriding the skip option. |  | Integer |
| **Authorization** (producer) Constant: [`AUTHORIZATION`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#AUTHORIZATION) | The Authorization header of the HTTP request to the OData service. When it is set, it is sent as it is and takes precedence over the authentication configured on the endpoint (authMethod, authBearerToken). |  | String |
| **CamelHttpResponseCode** (producer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-odata/latest/org/apache/camel/component/odata/ODataConstants.html#HTTP_RESPONSE_CODE) | The HTTP status code of the response of the OData service. |  | Integer |

## Message Body

The message body at each side of the OData component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The body is not read by READ\_SET, READ\_ENTRY and DELETE. CREATE and UPDATE send JSON text as a String, bytes, a stream or a file as the JSON payload as it is, and serialize a Map or a List to JSON; a POJO fails, and so does an empty body (use {} for an empty JSON object). The operation can also be set with the CamelODataOperation header.

-   With `operation=CREATE`: `text`, `bytes`, `stream`, `file`, `map` or `list`
    
-   With `operation=UPDATE`: `text`, `bytes`, `stream`, `file`, `map` or `list`
    





 |
| **Producer output** | `map`, `list`, `value`, `text` or `null` | The JSON object of the response parsed into a Map (a JsonObject); for READ\_SET the entities are in its value entry. A JSON array is parsed into a List (a JsonArray), and a plain value into a number, a String or a boolean. No body for a 204 or an empty response, such as of a DELETE. The response code, the ETag, the count and the next link are in headers. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

> **Note**
> This is a producer-only component. Per-message options can be supplied through `CamelOData` headers in addition to endpoint options.

> **Note**
> If the route receives messages from an untrusted producer, take care when forwarding internal Camel headers to this component. In particular, an inbound `Authorization` header can be used for the OData request and takes precedence over endpoint authentication.

## Operations

The operation is selected using the `CamelODataOperation` message header or the `operation` endpoint option.

The following operations are supported:

  
| Operation | HTTP Method | Description |
| --- | --- | --- |
| `READ_SET` | `GET` | Reads a collection of entities. This is the default operation. |
| `READ_ENTRY` | `GET` | Reads a single entity. Use `CamelODataKey` to specify the entity key. |
| `CREATE` | `POST` | Creates a new entity using the message body as the request payload. |
| `UPDATE` | `PATCH` | Updates an existing entity using `CamelODataKey` to identify the entity. |
| `DELETE` | `DELETE` | Deletes an existing entity using `CamelODataKey` to identify the entity. |

For `READ_ENTRY`, `UPDATE`, and `DELETE`, the key is appended to the configured resource URI.

For example:

```text
CamelODataKey = 101
odata:http://localhost:8080/odata/Products
```

results in:

```text
http://localhost:8080/odata/Products(101)
```

The key is treated as an OData key expression. The component does not automatically add quotes or otherwise change the supplied key value, except that it percent-encodes a `?` or `#` in it, so these characters stay in the key instead of starting the query or the fragment of the URI.

The key cannot carry query options. Set the OData options with their headers (`CamelODataFilter`, `CamelODataSelect`, `CamelODataExpand` and so on) or endpoint options, and any other query option, such as `sap-client=100`, as a parameter of the `odata` endpoint URI (with `toD` when it changes per message).

For example, a string key can be supplied as `'ABC-123'`, while a composite key can be supplied as `ProductID=101,CategoryID=5`.

The key value should be a valid and trusted OData key expression.

### Message Body

`CREATE` and `UPDATE` send the JSON of the entity from the message body:

-   JSON text as a `String`, a byte array, a stream or a file is sent as it is.
    
-   A `Map` or a `List` is serialized to JSON.
    

Other Java objects (POJOs) are not serialized: marshal them to JSON first, for example with the JSON data format. An empty body fails, as these operations need an entity: set the body to `{}` to send an empty JSON object.

The other operations do not read the message body.

## Message Headers

The following message headers can be used to control OData processing dynamically.

  
| Header | Type | Description |
| --- | --- | --- |
| `CamelODataOperation` | `ODataOperation` / `String` | Specifies the operation to execute. |
| `CamelODataKey` | `String` | Specifies the key for `READ_ENTRY`, `UPDATE`, and `DELETE` operations. |
| `CamelODataFilter` | `String` | Overrides the `$filter` query option. |
| `CamelODataSelect` | `String` | Overrides the `$select` query option. |
| `CamelODataExpand` | `String` | Overrides the `$expand` query option. |
| `CamelODataOrderBy` | `String` | Overrides the `$orderby` query option. |
| `CamelODataTop` | `Integer` | Overrides the `$top` query option. |
| `CamelODataSkip` | `Integer` | Overrides the `$skip` query option. |
| `CamelODataIncludeCount` | `Boolean` | Controls whether the `$count` query option is included in the request. |
| `CamelODataETag` | `String` | Supplies an ETag for the `If-Match` HTTP request header. The component also populates this header from an ETag returned by the OData service. |
| `CamelODataCount` | `Long` | Contains the count returned by the OData service when an `@odata.count` value is present. |
| `CamelODataNextLink` | `String` | Contains the `@odata.nextLink` value returned by the OData service when present. |
| `CamelHttpResponseCode` | `Integer` | Contains the HTTP response status code returned by the OData service. |

A message-level `Authorization` header can also be supplied.

When an `Authorization` header is present, it takes precedence over authentication configured on the OData endpoint.

Authentication configured on the endpoint is applied only to the delegated HTTP request and does not add an `Authorization` header to the result. A caller-supplied `Authorization` header remains on the exchange.

The `CamelHttpUri`, `CamelHttpQuery`, `CamelHttpMethod` and `Accept` headers that the OData producer sets for the delegated HTTP request are also excluded from the result. Caller-supplied values for these headers remain on the exchange.

If the OData route is exposed to an upstream HTTP consumer, such as `platform-http`, take care that an inbound `Authorization` header may be forwarded to the OData service.

If the upstream authorization credentials must not be forwarded, remove the header before sending the exchange to the OData component.

For example:

-   Java
    
-   XML
    
-   YAML
    

```java
from("platform-http:/products")
    .removeHeader("Authorization")
    .to("odata:http://my-odata-service/odata/Products");
```

```xml
<route>
  <from uri="platform-http:/products"/>
  <removeHeader name="Authorization"/>
  <to uri="odata:http://my-odata-service/odata/Products"/>
</route>
```

```yaml
- route:
    from:
      uri: platform-http:/products
      steps:
        - removeHeader:
            name: Authorization
        - to:
            uri: odata:http://my-odata-service/odata/Products
```

## Query Options

The component supports the following OData query options:

  
| Option | Type | Description |
| --- | --- | --- |
| `filter` | `String` | OData `$filter` expression. |
| `select` | `String` | OData `$select` expression. |
| `expand` | `String` | OData `$expand` expression. |
| `orderBy` | `String` | OData `$orderby` expression. |
| `top` | `Integer` | OData `$top` value. |
| `skip` | `Integer` | OData `$skip` value. |
| `count` | `Boolean` | Controls the OData `$count` query option. |

Additional OData query options can be supplied as endpoint URI parameters. Because the component uses lenient endpoint properties, options that are not defined as explicit component options are passed through as OData query parameters. Ensure that endpoint option names are spelled correctly and that any additional options are valid OData query options.

For example:

```text
odata:http://localhost:8080/odata/Products?filter=Name%20eq%20%27Laptop%27&select=Name,Price&top=10
```

Query options configured through message headers take precedence over the corresponding endpoint configuration.

## Authentication

The component supports Basic authentication and Bearer token authentication through endpoint options.

For example, Basic authentication can be configured using:

```text
odata:http://localhost:8080/odata/Products?authMethod=Basic&authUsername=user&authPassword=password
```

Bearer token authentication can be configured using the `authBearerToken` option.

Authentication can also be supplied dynamically using the message-level `Authorization` header:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:getProducts")
    .setHeader("Authorization", constant("Bearer my-token"))
    .to("odata:http://my-odata-service/odata/Products");
```

```xml
<route>
  <from uri="direct:getProducts"/>
  <setHeader name="Authorization">
    <constant>Bearer my-token</constant>
  </setHeader>
  <to uri="odata:http://my-odata-service/odata/Products"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:getProducts
      steps:
        - setHeader:
            name: Authorization
            expression:
              constant:
                expression: "Bearer my-token"
        - to:
            uri: odata:http://my-odata-service/odata/Products
```

When an `Authorization` header is present on the message, it takes precedence over endpoint authentication.

Take care when forwarding exchanges from an upstream HTTP consumer because the incoming `Authorization` header may be forwarded to the OData service.

By default each `to` step keeps the cookies the service sets for every exchange it sends, and a service may take its session cookie before the `Authorization` header. When exchanges carry different credentials, keep the cookies with each exchange, as described in [Sessions and CSRF Tokens](#_sessions_and_csrf_tokens).

## Sessions and CSRF Tokens

Some services, such as SAP Gateway, protect their writes with a CSRF token: the client asks for a token with a read that sends the `x-csrf-token: Fetch` header, and sends the write with the token it got back. The service ties the token to the session cookie it set on that read, so the write must send the same cookies.

By default the cookies stay with the `to` step that received them, so the read and the write work only when they go through the same step. With the `cookieHandler` option set to an `org.apache.camel.http.base.cookie.ExchangeCookieHandler`, the cookies belong to the exchange instead: they follow it through every OData step it is sent to, and another exchange starts without them. An `org.apache.camel.http.base.cookie.InstanceCookieHandler` keeps the cookies in the handler, shared by every exchange and endpoint that use it.

The examples below use a bean named `exchangeCookies` of type `org.apache.camel.http.base.cookie.ExchangeCookieHandler`. The read copies the token from the response header `x-csrf-token` to the message, so the write sends it:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:createProduct")
    .setHeader("x-csrf-token", constant("Fetch"))
    .to("odata:http://my-odata-service/odata/Products?operation=READ_SET&top=1&cookieHandler=#exchangeCookies")
    .setBody(constant("{\"Name\": \"Tablet\", \"Price\": 299.99}"))
    .to("odata:http://my-odata-service/odata/Products?operation=CREATE&cookieHandler=#exchangeCookies");
```

```xml
<route>
  <from uri="direct:createProduct"/>
  <setHeader name="x-csrf-token">
    <constant>Fetch</constant>
  </setHeader>
  <to uri="odata:http://my-odata-service/odata/Products?operation=READ_SET&amp;top=1&amp;cookieHandler=#exchangeCookies"/>
  <setBody>
    <constant>{"Name": "Tablet", "Price": 299.99}</constant>
  </setBody>
  <to uri="odata:http://my-odata-service/odata/Products?operation=CREATE&amp;cookieHandler=#exchangeCookies"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:createProduct
      steps:
        - setHeader:
            name: x-csrf-token
            expression:
              constant:
                expression: Fetch
        - to:
            uri: odata:http://my-odata-service/odata/Products
            parameters:
              operation: READ_SET
              top: 1
              cookieHandler: "#exchangeCookies"
        - setBody:
            expression:
              constant:
                expression: '{"Name": "Tablet", "Price": 299.99}'
        - to:
            uri: odata:http://my-odata-service/odata/Products
            parameters:
              operation: CREATE
              cookieHandler: "#exchangeCookies"
```

## ETags

The component supports optimistic concurrency using OData/HTTP ETags.

An ETag supplied in `CamelODataETag` is sent to the service using the HTTP `If-Match` header.

For example:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:updateProduct")
    .setHeader("CamelODataOperation", constant("UPDATE"))
    .setHeader("CamelODataKey", constant("101"))
    .setHeader("CamelODataETag", constant("W/\"etag-value\""))
    .setBody(constant("{\"Price\": 249.99}"))
    .to("odata:http://my-odata-service/odata/Products");
```

```xml
<route>
  <from uri="direct:updateProduct"/>
  <setHeader name="CamelODataOperation">
    <constant>UPDATE</constant>
  </setHeader>
  <setHeader name="CamelODataKey">
    <constant>101</constant>
  </setHeader>
  <setHeader name="CamelODataETag">
    <constant>W/"etag-value"</constant>
  </setHeader>
  <setBody>
    <constant>{"Price": 249.99}</constant>
  </setBody>
  <to uri="odata:http://my-odata-service/odata/Products"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:updateProduct
      steps:
        - setHeader:
            name: CamelODataOperation
            expression:
              constant:
                expression: UPDATE
        - setHeader:
            name: CamelODataKey
            expression:
              constant:
                expression: "101"
        - setHeader:
            name: CamelODataETag
            expression:
              constant:
                expression: 'W/"etag-value"'
        - setBody:
            expression:
              constant:
                expression: '{"Price": 249.99}'
        - to:
            uri: odata:http://my-odata-service/odata/Products
```

When the service returns an HTTP `ETag` header, the value is exposed as `CamelODataETag`.

The component also recognizes the OData `@odata.etag` property in a JSON response.

## OData Response Metadata

For responses containing OData metadata, the component exposes commonly used values as Camel message headers.

For example, a response containing:

```json
{
  "@odata.count": 42,
  "@odata.nextLink": "https://my-odata-service/odata/Products?$skip=10",
  "value": [
    {
      "ID": 1,
      "Name": "Laptop"
    }
  ]
}
```

makes the count and next-link available through:

```java
exchange.getMessage().getHeader("CamelODataCount");
exchange.getMessage().getHeader("CamelODataNextLink");
```

The response body contains the parsed JSON response: a JSON object is a `Map`, a JSON array a `List`, and a plain value a number, a `String` or a boolean. A `204` or an empty response gives no body.

`CamelODataNextLink` is set only when the OData service includes `@odata.nextLink` in its response. When the response does not include it — typically on the last page — the header is absent. A pagination loop can therefore stop when `CamelODataNextLink` is `null`. Similarly, `CamelODataCount` appears only when the service includes `@odata.count`, which is typically only on the first page.

## SSL Configuration

The component uses Camel HTTP for the underlying HTTP transport.

The `sslContextParameters` endpoint option can be used to configure SSL/TLS parameters for HTTPS connections.

Refer to the generated endpoint options section for details about configuring SSL context parameters.

## Examples

### Fetching a Collection

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:getProducts")
    .to("odata:http://my-odata-service/odata/Products")
    .split(simple("${body[value]}"))
        .to("log:product")
    .end();
```

```xml
<route>
  <from uri="direct:getProducts"/>
  <to uri="odata:http://my-odata-service/odata/Products"/>
  <split>
    <simple>${body[value]}</simple>
    <to uri="log:product"/>
  </split>
</route>
```

```yaml
- route:
    from:
      uri: direct:getProducts
      steps:
        - to:
            uri: odata:http://my-odata-service/odata/Products
        - split:
            expression:
              simple:
                expression: "${body[value]}"
            steps:
              - to:
                  uri: log:product
```

The default operation is `READ_SET`, so no operation header is required. The response body is the parsed JSON object as a `Map`, and the entities are in its `value` entry.

### Reading a Single Entity

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:getProductById")
    .setHeader("CamelODataOperation", constant("READ_ENTRY"))
    .setHeader("CamelODataKey", constant("101"))
    .to("odata:http://my-odata-service/odata/Products");
```

```xml
<route>
  <from uri="direct:getProductById"/>
  <setHeader name="CamelODataOperation">
    <constant>READ_ENTRY</constant>
  </setHeader>
  <setHeader name="CamelODataKey">
    <constant>101</constant>
  </setHeader>
  <to uri="odata:http://my-odata-service/odata/Products"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:getProductById
      steps:
        - setHeader:
            name: CamelODataOperation
            expression:
              constant:
                expression: READ_ENTRY
        - setHeader:
            name: CamelODataKey
            expression:
              constant:
                expression: "101"
        - to:
            uri: odata:http://my-odata-service/odata/Products
```

This results in a request to:

```text
http://my-odata-service/odata/Products(101)
```

### Creating an Entity

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:createProduct")
    .setHeader("CamelODataOperation", constant("CREATE"))
    .setBody(constant("{\"Name\": \"Tablet\", \"Price\": 299.99}"))
    .to("odata:http://my-odata-service/odata/Products");
```

```xml
<route>
  <from uri="direct:createProduct"/>
  <setHeader name="CamelODataOperation">
    <constant>CREATE</constant>
  </setHeader>
  <setBody>
    <constant>{"Name": "Tablet", "Price": 299.99}</constant>
  </setBody>
  <to uri="odata:http://my-odata-service/odata/Products"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:createProduct
      steps:
        - setHeader:
            name: CamelODataOperation
            expression:
              constant:
                expression: CREATE
        - setBody:
            expression:
              constant:
                expression: '{"Name": "Tablet", "Price": 299.99}'
        - to:
            uri: odata:http://my-odata-service/odata/Products
```

The component sends the message body using HTTP `POST`. A `String` body is sent as is, so it must be JSON; a `Map` or a `List` is serialized to JSON, as described in Message Body.

### Updating an Entity

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:updateProduct")
    .setHeader("CamelODataOperation", constant("UPDATE"))
    .setHeader("CamelODataKey", constant("101"))
    .setHeader("CamelODataETag", constant("W/\"etag-value\""))
    .setBody(constant("{\"Price\": 249.99}"))
    .to("odata:http://my-odata-service/odata/Products");
```

```xml
<route>
  <from uri="direct:updateProduct"/>
  <setHeader name="CamelODataOperation">
    <constant>UPDATE</constant>
  </setHeader>
  <setHeader name="CamelODataKey">
    <constant>101</constant>
  </setHeader>
  <setHeader name="CamelODataETag">
    <constant>W/"etag-value"</constant>
  </setHeader>
  <setBody>
    <constant>{"Price": 249.99}</constant>
  </setBody>
  <to uri="odata:http://my-odata-service/odata/Products"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:updateProduct
      steps:
        - setHeader:
            name: CamelODataOperation
            expression:
              constant:
                expression: UPDATE
        - setHeader:
            name: CamelODataKey
            expression:
              constant:
                expression: "101"
        - setHeader:
            name: CamelODataETag
            expression:
              constant:
                expression: 'W/"etag-value"'
        - setBody:
            expression:
              constant:
                expression: '{"Price": 249.99}'
        - to:
            uri: odata:http://my-odata-service/odata/Products
```

The component sends the update using HTTP `PATCH`.

When an ETag is supplied, it is sent using the HTTP `If-Match` header.

### Deleting an Entity

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:deleteProduct")
    .setHeader("CamelODataOperation", constant("DELETE"))
    .setHeader("CamelODataKey", constant("101"))
    .to("odata:http://my-odata-service/odata/Products");
```

```xml
<route>
  <from uri="direct:deleteProduct"/>
  <setHeader name="CamelODataOperation">
    <constant>DELETE</constant>
  </setHeader>
  <setHeader name="CamelODataKey">
    <constant>101</constant>
  </setHeader>
  <to uri="odata:http://my-odata-service/odata/Products"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:deleteProduct
      steps:
        - setHeader:
            name: CamelODataOperation
            expression:
              constant:
                expression: DELETE
        - setHeader:
            name: CamelODataKey
            expression:
              constant:
                expression: "101"
        - to:
            uri: odata:http://my-odata-service/odata/Products
```

The component sends an HTTP `DELETE` request for the specified entity.

## Limitations

The component currently supports producer operations only.

The `$batch` operation is not currently supported.

The component supports OData V4 JSON representations only.