# REST OpenApi

**Since Camel 3.1**

**Both producer and consumer are supported**

The REST OpenApi configures rest producers from [OpenApi](https://www.openapis.org/) (Open API) specification document and delegates to a component implementing the _RestProducerFactory_ interface. Currently, known working components are:

-   [http](http-component.md)
    
-   [netty-http](netty-http-component.md)
    
-   [undertow](undertow-component.md)
    
-   [vertx-http](vertx-http-component.md)
    

> **Important**
> Only OpenAPI spec version 3.x is supported. You cannot use the old Swagger 2.0 spec.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-rest-openapi</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

rest-openapi:\[specificationPath#\]operationId

Where `operationId` is the ID of the operation in the OpenApi specification, and `specificationPath` is the path to the specification. If the `specificationPath` is not specified it defaults to `openapi.json`. The lookup mechanism uses Camels `ResourceHelper` to load the resource, which means that you can use CLASSPATH resources (`classpath:my-specification.json`), files (`file:/some/path.json`), the web (`http://api.example.com/openapi.json`) or reference a bean (`ref:nameOfBean`) or use a method of a bean (`bean:nameOfBean.methodName`) to get the specification resource, failing that OpenApi’s own resource loading support.

This component does not act as an HTTP client. It delegates that to another component mentioned above, which implements the `RestProducerFactory` interface. If more than one is available, set the property `componentName` to indicate which component to delegate to (see below for the order in which a delegate is looked up otherwise).

Most of the configuration is taken from the OpenApi specification, but the option exists to override those by specifying them on the component or on the endpoint. Typically, you would need to override the `host` or `basePath` if those differ from the specification.

> **Note**
> The `host` parameter should contain the absolute URI containing scheme, hostname and port number, for instance: `https://api.example.com`

With `componentName` you specify what component is used to perform the requests, this named component needs to be present in the Camel context and implement the required _RestProducerFactory_ interface — as do the components listed at the top.

If you do not specify the _componentName_ at either component or endpoint level, a suitable delegate is looked up: a component already in the Camel context that implements `RestProducerFactory`, then the registry, then the default components in this order: `http`, `vertx-http`, `undertow`, `netty-http`. So with both camel-http and camel-vertx-http on the classpath, camel-http is used unless you name the other. The Camel CLI (`camel run`) adds camel-http for a rest-openapi producer.

This component’s endpoint URI is lenient which means that in addition to message headers you can specify REST operation’s parameters as endpoint parameters, these will be constant for all subsequent invocations, so it makes sense to use this feature only for parameters that are indeed constant for all invocations — for example API version in path such as `/api/{version}/users/{id}`.

The endpoint parameters that are not REST operation’s parameters are passed to the endpoint of the delegate component. With camel-http, for example, the login options of camel-http can be given on the rest-openapi endpoint, such as `authMethod=Bearer&authBearerToken=mytoken&authenticationPreemptive=true`, `authMethod=Basic&authUsername=ann&authPassword=secret&authenticationPreemptive=true`, or the `oauth2ClientId`, `oauth2ClientSecret` and `oauth2TokenEndpoint` options. Each rest-openapi endpoint uses its own options, also when other rest-openapi endpoints call the same operation.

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

The REST OpenApi component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **basePath** (common) | The base path of the API, for example /v3: the producer puts it before the path of the operation, and the consumer serves the operations under it. When not set: the context path of the REST configuration, then the path of the servers URL in the specification, then /. |  | String |
| **specificationUri** (common) | The OpenAPI 3.x specification document, JSON or YAML, by default openapi.json on the classpath. Use the prefix classpath: (the default), file:, http: or https:, or another scheme of the Camel resource loader such as ref:. The consumer and the producer load and parse the document (with the swagger-parser) when they are created. A document over https is downloaded with the HttpURLConnection of the JDK, which uses the default trust store of the JVM (the javax.net.ssl system properties), not sslContextParameters. |  | String |
| **apiContextPath** (consumer) | The path, under the base path, where the consumer serves the specification document as it is (Content-Type application/json, or text/yaml for a .yaml or .yml file), for example api-doc. The document is not served when not set. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **clientRequestValidation** (consumer) | Whether the consumer checks each request against its operation in the specification: the Content-Type header against the requestBody content types (else HTTP 415), the Accept header against the response content types (406), the required query parameters, headers and request body (400), and that a JSON body parses (400). The body is not validated against its schema. The clientRequestValidation option of the REST configuration turns it on too. | false | boolean |
| **clientResponseValidation** (consumer) | Whether the consumer checks the response of the route: a body with a JSON Content-Type that does not parse is answered with HTTP 500. The response Content-Type and headers are not checked against the specification. The clientResponseValidation option of the REST configuration turns it on too. | false | boolean |
| **missingOperation** (consumer) | 
What the consumer does with the operations of the specification that have no route (with the default strategy, a route from direct: and the operationId), checked at startup: fail fails the start, ignore logs a WARN and answers their requests without a route (the response is the request message), and mock answers them with mock data (see mockIncludePattern), else with the request message for PUT, POST, DELETE and PATCH, else with the example of the 200 response in the specification, else with HTTP 204. When not set: mock with the dev profile, else fail.

Enum values:

-   fail
    
-   ignore
    
-   mock
    





 | fail | String |
| **bindingPackageScan** (consumer (advanced)) | Package names, separated by comma, to scan for the POJO classes the consumer binds the request and response bodies to when the REST configuration has a binding mode: the class whose simple name is the schema name (or title) of a JSON content, or the xml name of an XML content, of the operation. When not set: the bindingPackageScan of the REST configuration, then the base package scan of the CamelContext. |  | String |
| **consumerComponentName** (consumer (advanced)) | Name of the component that receives the HTTP requests of the consumer, which must implement RestOpenApiConsumerFactory, such as platform-http; it is looked up in the registry, then as a component. When not set: the first component in the CamelContext that implements RestOpenApiConsumerFactory, then platform-http if it is on the classpath, then the only RestOpenApiConsumerFactory in the registry. |  | String |
| **mockIncludePattern** (consumer (advanced)) | Ant-style patterns, separated by comma, of the mock data files for missingOperation=mock, such as classpath:camel-mock/ **or file:mocks/**. For a request of an operation without a route, the first file whose path without extension ends with the request path is the response, with HTTP 200; when the request has a JSON or XML Content-Type, only a .json or .xml file matches. | classpath:camel-mock/\*\* | String |
| **restOpenapiProcessorStrategy** (consumer (advanced)) | A custom RestOpenapiProcessorStrategy, which checks the operations of the specification against the routes at startup and processes the requests of each operation. The default strategy routes each operation to direct: and its operationId, and applies missingOperation and mockIncludePattern. Set on the component, the one strategy is used by all its endpoints. |  | RestOpenapiProcessorStrategy |
| **unmatchedRequestHandling** (consumer (advanced)) | 

Who answers requests that match no operation in the OpenAPI specification: the HTTP layer (platform) or Camel via the unmatched request handler (camel). Can be overridden in endpoint configuration.

Enum values:

-   platform
    
-   camel
    





 | platform | String |
| **host** (producer) | The scheme, host and optional port of the server the producer calls, in the form http\[s\]://hostname\[:port\]. When not set: an absolute URL of the servers of the operation or of the specification (with the default values of the server variables), then the scheme, host and port of the REST configuration, then the scheme, host and port of an http or https specificationUri. The producer fails to start when none of them gives a host. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **requestValidationEnabled** (producer) | Whether the producer checks the message against the operation in the specification before it sends the request: the Content-Type header against the requestBody content types, that a required body is present and that a JSON body parses, that the required query and path parameters have a value (a header, an exchange variable or an endpoint parameter of that name), and that the required header parameters are headers. A failed check fails the exchange with a RestOpenApiValidationException, and no request is sent. The body is not validated against its schema. | false | boolean |
| **componentName** (producer (advanced)) | Name of the component that sends the HTTP requests of the producer, which must implement RestProducerFactory, such as http, vertx-http, undertow or netty-http; it is looked up in the registry, then as a component. When not set: the producerComponent of the REST configuration, then the first component in the CamelContext that implements RestProducerFactory, then the only RestProducerFactory in the registry, then the first of http, vertx-http, undertow and netty-http on the classpath. |  | String |
| **consumes** (producer (advanced)) | The media types the producer accepts in the response, which it sets as the Accept header when the message has none, such as application/json or application/json, application/xml;q=0.5 (RFC 7231). When not set: the content types of the responses of the operation in the specification. The consumer does not use it. |  | String |
| **produces** (producer (advanced)) | The media type of the request body the producer sends, which it sets as the Content-Type header when the message has none, such as application/json. When not set: the content types of the requestBody of the operation in the specification. The consumer does not use it. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **externalReferences** (security) | 

Which external references ($ref) the OpenAPI specification may use: all allows any reference, local allows references to the classpath and the file system only, and none allows only references inside the document. A reference the option does not allow fails the start. Can be overridden in endpoint configuration.

Enum values:

-   all
    
-   local
    
-   none
    





 | all | String |
| **sslContextParameters** (security) | The TLS configuration the producer sets on the HTTP component it delegates to (componentName). Only applied when the producer creates that component: a component already in the CamelContext is not changed (a WARN is logged), so configure TLS on that component instead. Not used to download the specification document. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Whether the producer sets useGlobalSslContextParameters on the HTTP component it delegates to (componentName), so that component uses the global SSLContextParameters of the CamelContext. Only applied when the producer creates that component: a component already in the CamelContext is not changed. | false | boolean |

## Endpoint Options

The REST OpenApi endpoint is configured using URI syntax:

rest-openapi:specificationUri#operationId

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **specificationUri** (common) | The OpenAPI 3.x specification document, JSON or YAML, by default openapi.json on the classpath. Use the prefix classpath: (the default), file:, http: or https:, or another scheme of the Camel resource loader such as ref:. The consumer and the producer load and parse the document (with the swagger-parser) when they are created. A document over https is downloaded with the HttpURLConnection of the JDK, which uses the default trust store of the JVM (the javax.net.ssl system properties), not sslContextParameters. Default value notice: By default loads openapi.json file. | openapi.json | String |
| **operationId** (producer) | The operationId of the operation in the specification that the producer calls. Required for the producer, which fails to start when the specification has no such operation. The consumer does not use it: it serves all operations of the specification. In the URI it follows #, or stands alone when the path does not end with .json, .yaml or .yml. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **basePath** (common) | The base path of the API, for example /v3: the producer puts it before the path of the operation, and the consumer serves the operations under it. When not set: the component option, then the context path of the REST configuration, then the path of the servers URL in the specification, then /. |  | String |
| **apiContextPath** (consumer) | The path, under the base path, where the consumer serves the specification document as it is (Content-Type application/json, or text/yaml for a .yaml or .yml file), for example api-doc. The document is not served when not set. |  | String |
| **clientRequestValidation** (consumer) | Whether the consumer checks each request against its operation in the specification: the Content-Type header against the requestBody content types (else HTTP 415), the Accept header against the response content types (406), the required query parameters, headers and request body (400), and that a JSON body parses (400). The body is not validated against its schema. The clientRequestValidation option of the REST configuration turns it on too. | false | boolean |
| **clientResponseValidation** (consumer) | Whether the consumer checks the response of the route: a body with a JSON Content-Type that does not parse is answered with HTTP 500. The response Content-Type and headers are not checked against the specification. The clientResponseValidation option of the REST configuration turns it on too. | false | boolean |
| **missingOperation** (consumer) | 
What the consumer does with the operations of the specification that have no route (with the default strategy, a route from direct: and the operationId), checked at startup: fail fails the start, ignore logs a WARN and answers their requests without a route (the response is the request message), and mock answers them with mock data (see mockIncludePattern), else with the request message for PUT, POST, DELETE and PATCH, else with the example of the 200 response in the specification, else with HTTP 204. When not set: mock with the dev profile, else fail.

Enum values:

-   fail
    
-   ignore
    
-   mock
    





 | fail | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **consumerComponentName** (consumer (advanced)) | Name of the component that receives the HTTP requests of the consumer, which must implement RestOpenApiConsumerFactory, such as platform-http; it is looked up in the registry, then as a component. When not set: the component option, then the first component in the CamelContext that implements RestOpenApiConsumerFactory, then platform-http if it is on the classpath, then the only RestOpenApiConsumerFactory in the registry. |  | String |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **mockIncludePattern** (consumer (advanced)) | Ant-style patterns, separated by comma, of the mock data files for missingOperation=mock, such as classpath:camel-mock/ **or file:mocks/**. For a request of an operation without a route, the first file whose path without extension ends with the request path is the response, with HTTP 200; when the request has a JSON or XML Content-Type, only a .json or .xml file matches. | classpath:camel-mock/\*\* | String |
| **restOpenapiProcessorStrategy** (consumer (advanced)) | A custom RestOpenapiProcessorStrategy, which checks the operations of the specification against the routes at startup and processes the requests of each operation. The default strategy routes each operation to direct: and its operationId, and applies missingOperation and mockIncludePattern. Overrides the component option. |  | RestOpenapiProcessorStrategy |
| **unmatchedRequestHandling** (consumer (advanced)) | 

Who answers requests that match no operation in the OpenAPI specification: the HTTP layer (platform) or Camel via the unmatched request handler (camel).

Enum values:

-   platform
    
-   camel
    





 | platform | String |
| **consumes** (producer) | The media types the producer accepts in the response, which it sets as the Accept header when the message has none, such as application/json or application/json, application/xml;q=0.5 (RFC 7231). When not set: the component option, then the content types of the responses of the operation in the specification. The consumer does not use it. |  | String |
| **host** (producer) | The scheme, host and optional port of the server the producer calls, in the form http\[s\]://hostname\[:port\]. When not set: the component option, then an absolute URL of the servers of the operation or of the specification (with the default values of the server variables), then the scheme, host and port of the REST configuration, then the scheme, host and port of an http or https specificationUri. The producer fails to start when none of them gives a host. |  | String |
| **produces** (producer) | The media type of the request body the producer sends, which it sets as the Content-Type header when the message has none, such as application/json. When not set: the component option, then the content types of the requestBody of the operation in the specification. The consumer does not use it. |  | String |
| **requestValidationEnabled** (producer) | Whether the producer checks the message against the operation in the specification before it sends the request: the Content-Type header against the requestBody content types, that a required body is present and that a JSON body parses, that the required query and path parameters have a value (a header, an exchange variable or an endpoint parameter of that name), and that the required header parameters are headers. A failed check fails the exchange with a RestOpenApiValidationException, and no request is sent. The body is not validated against its schema. | false | boolean |
| **componentName** (producer (advanced)) | Name of the component that sends the HTTP requests of the producer, which must implement RestProducerFactory, such as http, vertx-http, undertow or netty-http; it is looked up in the registry, then as a component. When not set: the component option, then the producerComponent of the REST configuration, then the first component in the CamelContext that implements RestProducerFactory, then the only RestProducerFactory in the registry, then the first of http, vertx-http, undertow and netty-http on the classpath. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **externalReferences** (security) | 

Which external references ($ref) the OpenAPI specification may use. The parser loads every external reference when the consumer or producer is created, from the classpath, the file system or over http(s). all allows any reference, local allows references to the classpath and the file system only, and none allows only references inside the document. A reference the option does not allow fails the start, before the parser loads anything. Overrides component configuration.

Enum values:

-   all
    
-   local
    
-   none
    





 | all | String |
| **oauthProfile** (security) | Name of the OAuth profile the consumer passes to its HTTP consumer component, which validates the Authorization: Bearer token of each request with it. The consumer fails to start when that component does not enforce the option (RestOpenApiConsumerFactory.supportsOAuthProfile(); platform-http does). Needs an OAuthTokenValidationFactory, for example from camel-oauth. |  | String |

## Message Headers

The REST OpenApi component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelHttpPath** (consumer) Constant: [`HTTP_PATH`](https://javadoc.io/doc/org.apache.camel/camel-rest-openapi/latest/org/apache/camel/component/rest/openapi/RestOpenApiConstants.html#HTTP_PATH) | The path of the HTTP request, as the HTTP consumer sets it. The consumer matches it, without the base path, against the paths of the OpenAPI specification to pick the operation, and answers it with the specification when it is the apiContextPath. |  | String |
| **CamelHttpMethod** (consumer) Constant: [`HTTP_METHOD`](https://javadoc.io/doc/org.apache.camel/camel-rest-openapi/latest/org/apache/camel/component/rest/openapi/RestOpenApiConstants.html#HTTP_METHOD) | The HTTP method of the request, as the HTTP consumer sets it, such as GET or POST. The consumer matches it against the operations of the OpenAPI specification. |  | String |
| **Content-Type** (common) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-rest-openapi/latest/org/apache/camel/component/rest/openapi/RestOpenApiConstants.html#CONTENT_TYPE) | The media type of the body. The consumer checks the one of the request against the requestBody content types of the operation (HTTP 415 when it does not match, with request validation), and sets it on a mock answer and on the specification that it serves. The producer checks it against the requestBody content types when requestValidationEnabled is true. |  | String |
| **Accept** (consumer) Constant: [`ACCEPT`](https://javadoc.io/doc/org.apache.camel/camel-rest-openapi/latest/org/apache/camel/component/rest/openapi/RestOpenApiConstants.html#ACCEPT) | The HTTP Accept header of the request, the media types that the client takes in the response. The consumer checks it against the response content types of the operation (HTTP 406 when none matches, with request validation), and picks the example of a mock answer by it. |  | String |
| **CamelHttpResponseCode** (consumer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-rest-openapi/latest/org/apache/camel/component/rest/openapi/RestOpenApiConstants.html#HTTP_RESPONSE_CODE) | The HTTP status code of the answer that the consumer gives itself: 404 or 405 for a request that matches no operation, 406 or 415 for a request whose Accept or Content-Type does not match, and, for an operation without a route (missingOperation mock or ignore), the status of a failed request or response validation, or 200 or 204 for a mock answer. |  | int |
| **Allow** (consumer) Constant: [`ALLOW`](https://javadoc.io/doc/org.apache.camel/camel-rest-openapi/latest/org/apache/camel/component/rest/openapi/RestOpenApiConstants.html#ALLOW) | The HTTP Allow header of a 405 answer: the comma-separated HTTP methods that the OpenAPI specification has for the path of the request. Set by the default unmatched request handler. |  | String |

## Message Body

The message body at each side of the REST OpenApi component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `stream`, `bytes`, `null`, `map` or `file` | The request body as the HTTP consumer gives it (platform-http by default). With the json binding mode of the rest configuration, the object of the schema (bindingPackageScan), or a Map or a List.
Not known when `consumerComponentName` is set.

 |
| **Consumer reply** | `null`, `text`, `bytes` or `stream` | The response body as the HTTP consumer writes it. With the json binding mode of the rest configuration, any object, which the binding writes as JSON.

Not known when `consumerComponentName` is set.

 |
| **Producer input** | `null`, `text`, `bytes`, `stream` or `file` | The request body of the operation, which the http component sends: text, bytes, a stream or a file. A Map or a List fails: marshal it first.

Not known when `componentName` is set.

 |
| **Producer output** | `bytes`, `stream` or `null` | The response body, as the http component gives it: a byte array or the stream cache; null for a response without a body.

Not known when `componentName` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Contract-first REST DSL

To serve the operations of an OpenAPI contract, use the Rest DSL in _contract-first_ mode rather than a `rest-openapi` consumer endpoint. Camel loads the contract at startup and routes every operation to the route that starts from `direct:` and its _operation id_; see [REST DSL with contract-first OpenAPI](../../manual/rest-dsl-openapi.md).

-   Java
    
-   XML
    
-   YAML
    

```java
rest().openApi("petstore-v3.json");

from("direct:getPetById")
    .setBody(simple("{\"id\": ${header.petId}, \"name\": \"Rex\"}"));
```

```xml
<rest>
  <openApi specification="petstore-v3.json"/>
</rest>
<route>
  <from uri="direct:getPetById"/>
  <setBody>
    <simple>{"id": ${header.petId}, "name": "Rex"}</simple>
  </setBody>
</route>
```

```yaml
- rest:
    openApi:
      specification: petstore-v3.json
- route:
    from:
      uri: direct:getPetById
      steps:
        - setBody:
            simple: '{"id": ${header.petId}, "name": "Rex"}'
```

### Calling an operation of an API

To call an API by its contract, send to a `rest-openapi` endpoint with the contract and the _operation id_. Camel builds the HTTP request from the contract:

-   a path or query parameter, such as `{petId}` in `/pet/{petId}`, is taken from the message header of the same name;
    
-   the message body is the request body (a JSON string for a JSON API, with a `Content-Type` header);
    
-   the response body becomes the message body, as text: unmarshal it to read its fields.
    

The server comes from the `servers` of the contract; set `host` to call another one (for example `[http://localhost:8080](http://localhost:8080)` while developing). The HTTP call itself is done by an HTTP component on the classpath, such as `camel-http`; set `componentName` when there is more than one.

-   Java
    
-   XML
    
-   YAML
    

```java
from("timer:pets?repeatCount=1")
    .setHeader("petId", constant(10))
    .to("rest-openapi:petstore-v3.json#getPetById")
    .unmarshal().json()
    .log("Pet ${body[name]}")
    .setBody(constant("{\"id\": 11, \"name\": \"Rex\"}"))
    .setHeader(Exchange.CONTENT_TYPE, constant("application/json"))
    .to("rest-openapi:petstore-v3.json#addPet?host={{petstore.url}}")
    .log("Added ${body}");
```

```xml
<route>
  <from uri="timer:pets?repeatCount=1"/>
  <setHeader name="petId">
    <constant>10</constant>
  </setHeader>
  <to uri="rest-openapi:petstore-v3.json#getPetById"/>
  <unmarshal>
    <json/>
  </unmarshal>
  <log message="Pet ${body[name]}"/>
  <setBody>
    <constant>{"id": 11, "name": "Rex"}</constant>
  </setBody>
  <setHeader name="Content-Type">
    <constant>application/json</constant>
  </setHeader>
  <to uri="rest-openapi:petstore-v3.json#addPet?host={{petstore.url}}"/>
  <log message="Added ${body}"/>
</route>
```

```yaml
- route:
    from:
      uri: timer:pets
      parameters:
        repeatCount: 1
      steps:
        - setHeader:
            name: petId
            expression:
              constant:
                expression: "10"
        - to:
            uri: rest-openapi
            parameters:
              specificationUri: petstore-v3.json
              operationId: getPetById
        - unmarshal:
            json: {}
        - log:
            message: "Pet ${body[name]}"
        - setBody:
            expression:
              constant:
                expression: '{"id": 11, "name": "Rex"}'
        - setHeader:
            name: Content-Type
            expression:
              constant:
                expression: application/json
        - to:
            uri: rest-openapi
            parameters:
              specificationUri: petstore-v3.json
              operationId: addPet
              host: "{{petstore.url}}"
        - log:
            message: "Added ${body}"
```

An answer with an error status (a `404` or a `409`) fails the exchange with an `HttpOperationFailedException`; handle it with `onException` to read `${exception.statusCode}` and `${exception.responseBody}`.

### Consumer OAuth Bearer token validation

When `rest-openapi` is used as a consumer, HTTP requests are served by the selected `RestOpenApiConsumerFactory` delegate, such as the built-in `platform-http` delegate or a custom delegate. To validate incoming `Authorization: Bearer` tokens from Rest DSL contract-first routes, pass the delegate endpoint option `oauthProfile` through the REST configuration endpoint properties.

_Java-only: configuring REST with OAuth profile_

```java
restConfiguration()
    .component("platform-http")
    .endpointProperty("oauthProfile", "myprofile");

rest().openApi("petstore-v3.json");
```

For direct `rest-openapi` consumer routes, pass the delegate endpoint option directly on the consumer endpoint URI. Consumer URIs identify the OpenAPI specification and do not include an `#operationId` fragment.

-   Java
    
-   XML
    
-   YAML
    

```java
from("rest-openapi:petstore-v3.json?consumerComponentName=platform-http&oauthProfile=myprofile")
    .to("direct:businessLogic");
```

```xml
<route>
  <from uri="rest-openapi:petstore-v3.json?consumerComponentName=platform-http&amp;oauthProfile=myprofile"/>
  <to uri="direct:businessLogic"/>
</route>
```

```yaml
- route:
    from:
      uri: rest-openapi:petstore-v3.json
      parameters:
        consumerComponentName: platform-http
        oauthProfile: myprofile
      steps:
        - to:
            uri: direct:businessLogic
```

The selected delegate component must support the `oauthProfile` endpoint option. The built-in `platform-http` delegate supports this option. An `OAuthTokenValidationFactory` must be available, for example from [camel-oauth](../4.22.x/others/oauth.md) or from the runtime integration. OpenAPI `securitySchemes` and operation security requirements are not converted into `oauthProfile` configuration; select the OAuth profile explicitly with the REST endpoint property or direct endpoint URI option. The `oauthProfile` option is a first-class `rest-openapi` endpoint option that is forwarded to the selected delegate, which is responsible for enforcing it. The route fails at startup when the resolved `RestOpenApiConsumerFactory` does not declare that its consumers enforce `oauthProfile`, so a misconfigured delegate cannot start without the expected protection. Custom factories that enforce the option must override `RestOpenApiConsumerFactory.supportsOAuthProfile()` to return `true`.

### Restricting the external references of the specification

An OpenAPI specification can reference other documents with `$ref`: files on the classpath or the file system, and documents on an http(s) server. The parser loads every such document when the consumer or producer is created, and a document it loads can reference further documents. The `externalReferences` option, on the endpoint or the component, restricts this:

-   `all` (default) allows any reference.
    
-   `local` allows references to the classpath and the file system only. A specification loaded from a URL may then reference no other document at all, because the parser resolves its references against that URL.
    
-   `none` allows only references inside the document, such as `#/components/schemas/Pet`.
    

The check runs before the parser resolves anything, on the document tree the parser uses (YAML aliases expanded). It resolves every `$ref` the way the parser does: against the document that contains it and, for OpenAPI 3.1, against the enclosing `$id`. `file:` and `classpath:` references count as local. The local documents the option allows are read and checked in turn; for OpenAPI 3.1 that is the part of the document a reference selects (its JSON pointer or `$anchor`), as the parser reads it. A document that cannot be read, a fragment that cannot be found, and a reference the parser could resolve in another document, because an `$id` there resolves to the same location, fail the check. A reference the option does not allow fails the start, with a message that names the reference and where it is.

```java
from("direct:getPetById")
    .to("rest-openapi:petstore-v3.json#getPetById?externalReferences=local");
```

The option can also be set once on the component, for example with `camel.component.rest-openapi.external-references=none`. For the contract-first Rest DSL, set it on the `openApi` element as shown in [REST DSL with contract-first OpenAPI](../../manual/rest-dsl-openapi.md); the component setting applies there as well, also to the specification served as api-doc.

## Request validation

API requests can be validated against the configured OpenAPI specification before they are sent by setting the `requestValidationEnabled` option to `true`. Camel does the validation itself; it does not validate the message body against the schema of the operation.

The validator checks for the following conditions:

-   request body - Checks if the request body is required and whether there is any body on the Camel Exchange.
    
-   valid json - Checks if the content-type is `application/json` that the message body can be parsed as valid JSon.
    
-   content-type - Validates whether the `Content-Type` header for the request is valid for the API operation. The value is taken from the `Content-Type` Camel message exchange header.
    
-   request parameters - Validates whether an HTTP header required by the API operation is present. The header is expected to be present among the Camel message exchange headers.
    
-   query parameters - Validates whether an HTTP query parameter required by the API operation is present. The query parameter is expected to be present among the Camel message exchange headers.
    
-   path parameters - Validates that every parameter in the path of the API operation, such as `sku` in `/stock/{sku}/reserve`, has a value: a Camel message exchange header or an exchange variable of that name. Without the check, a missing value is sent as the literal `{sku}` in the path.
    

If any of the validation checks fail, then a `RestOpenApiValidationException` is thrown. The exception object has a `getValidationErrors` method that returns the error messages from the validator.

## Unmatched requests

By default, an incoming request that does not match any operation in the OpenAPI specification is answered by the HTTP layer of the runtime, with HTTP 404, and a request that matches a path but not the HTTP method is answered with HTTP 405 and an `Allow` header listing the allowed methods.

A request that matches an operation but whose `Content-Type` or `Accept` header does not match the `consumes` or `produces` of the operation is answered by the HTTP layer, with HTTP 415 or 406 (see the `serverRequestValidation` option of the platform-http component, enabled by default). When `unmatchedRequestHandling` is set to `camel`, some runtimes also route these requests to Camel, so the unmatched request handler answers them with the same 415 or 406 status code.

To let Camel answer these requests instead, set the `unmatchedRequestHandling` option to `camel` on the rest-openapi consumer endpoint or via the rest DSL `openApi` section. The rest-openapi component then registers a catch-all for the API base path on the HTTP layer so requests that match no operation are routed to Camel, where they are answered by the unmatched request handler.

-   Java
    
-   YAML
    

```java
from("rest-openapi:petstore-v3.json?missingOperation=ignore&unmatchedRequestHandling=camel")
    .to("direct:businessLogic");

// ... or using the rest DSL

rest().openApi()
    .specification("petstore-v3.json")
    .missingOperation("ignore")
    .unmatchedRequestHandling("camel");
```

```yaml
- route:
    from:
      uri: rest-openapi:petstore-v3.json
      parameters:
        missingOperation: ignore
        unmatchedRequestHandling: camel
      steps:
        - to:
            uri: direct:businessLogic

# ... or using the rest DSL

- rest:
    openApi:
      specification: petstore-v3.json
      missingOperation: ignore
      unmatchedRequestHandling: camel
```

The answer has only the status code, and the `Allow` header for a 405. To give it a body, set `clientError` on the rest configuration, which is a template for each status code, such as `camel.rest.client-error[404]` (see [Rest DSL validation](../../manual/rest-dsl-validation.md)), or use a bean, as shown below.

The option is supported by the built-in `platform-http` consumer component: Camel Main when using [Platform HTTP](platform-http-component.md), and Spring Boot when using the platform-http starter (`camel-platform-http-starter`). Other consumer components are not tested and can decide to handle, ignore or reject the parameter.

On Camel Main and Quarkus, the catch-all route is evaluated last on the HTTP server, so it never shadows the operation routes of other APIs served by the same server, even when their base paths are nested under this API.

> **Note**
> With nested base paths (for example `/api` and `/api/v3`), the order of the catch-all follows the order in which the consumers start: `PUT /api/v3/pet/123` may get a 404 from `/api` instead of 405 with an `Allow` header from `/api/v3`. To work around this, avoid nesting the base paths of several APIs in `camel` mode, or inspect the request in a custom `RestUnmatchedRequestHandler` and determine the proper response.

On Spring Boot, the catch-all is served by a Spring MVC handler mapping that is evaluated before the application’s own controller mappings and the static resources. With a base path of `/`, in `camel` mode every request unmatched by the API is answered by the unmatched request handler, so controllers and static resources are shadowed. When the application also serves MVC content, prefer to use a base path other than `/` (for example by setting `servers` in the OpenAPI specification or `contextPath` in the rest configuration), so the catch-all only claims requests under that path.

If the API and Spring MVC controllers must keep responding to their own paths at a base path of `/`, you can register your own `RequestMappingHandlerMapping` bean with its order set to `-50`. This still does not work for serving static resources.

When the request has been routed to Camel, the response body (and headers) can be customized by registering a bean in the [Registry](../../manual/registry.md) that implements the `RestUnmatchedRequestHandler` interface. The handler is called with the exchange, the status code (`404`, `405`, `415` or `406`) and the list of allowed HTTP methods (empty for `404`, `415` and `406`), and can then set the response body, status code and headers as needed. The handler can also be registered using a factory finder on the classpath. This is done by adding a resource file `META-INF/services/org/apache/camel/rest-unmatched-request-handler-factory` with the content `class=com.example.MyHandler`.

A single handler bean in the registry takes precedence over a handler found via the factory finder, which in turn takes precedence over the default handler. Regardless of how the handler is registered **only one** handler is used: when two or more beans of this type are found in the registry, the handler from the factory finder is used (if present), otherwise the default handler is used.

```java
public class JsonErrorHandler implements RestUnmatchedRequestHandler {

    @Override
    public void handle(Exchange exchange, int statusCode, List<String> allowedMethods) {
        String message = switch (statusCode) {
            case 404 -> "The requested resource was not found.";
            case 405 -> "The HTTP method is not allowed for this resource.";
            case 415 -> "The Content-Type of the request is not supported by this resource.";
            case 406 -> "No representation matching the Accept header can be produced for this resource.";
            default -> "The request cannot be processed.";
        };

        exchange.getMessage().setHeader(Exchange.HTTP_RESPONSE_CODE, statusCode);
        exchange.getMessage().setHeader(Exchange.CONTENT_TYPE, "application/json");
        if (!allowedMethods.isEmpty()) {
            exchange.getMessage().setHeader("Allow", String.join(", ", allowedMethods));
        }
        exchange.getMessage().setBody(String.format(
                "{\"message\":\"%s\"}", message));
    }
}
```

## Examples

### PetStore

Checkout the `rest-openapi-simple` example project in the [camel-spring-boot-examples](https://github.com/apache/camel-spring-boot-examples) repository.

For example, if you wanted to use the [_PetStore_](https://petstore3.swagger.io/api/v3/) provided REST API simply reference the specification URI and desired operation id from the OpenApi specification or download the specification and store it as `openapi.json` (in the root) of `_CLASSPATH_` that way it will be automatically used. Let’s use the [HTTP](http-component.md) component to perform all the requests and Camel’s excellent support for Spring Boot.

Here are our dependencies defined in Maven POM file:

Example pom.xml

```xml
<dependency>
  <groupId>org.apache.camel.springboot</groupId>
  <artifactId>camel-http-starter</artifactId>
</dependency>

<dependency>
  <groupId>org.apache.camel.springboot</groupId>
  <artifactId>camel-rest-openapi-starter</artifactId>
</dependency>
```

Start by defining a `RestOpenApiComponent` bean:

_Java-only: defining a RestOpenApiComponent bean for PetStore_

```java
@Bean
public Component petstore(CamelContext camelContext) {
    RestOpenApiComponent petstore = new RestOpenApiComponent(camelContext);
    petstore.setSpecificationUri("https://petstore3.swagger.io/api/v3/openapi.json");
    petstore.setHost("https://petstore3.swagger.io");
    return petstore;
}
```

> **Note**
> Support in Camel for Spring Boot will auto create the `HttpComponent` Spring bean, and you can configure it using `application.properties` (or `application.yml`) using prefix `camel.component.http.`. We are defining the `petstore` component here to have a named component in the Camel context that we can use to interact with the PetStore REST API, if this is the only `rest-openapi` component used we might configure it in the same manner (using `application.properties`).
>
> In this example, there is no need to explicitly associate the `petstore` component with the `HttpComponent` as Camel will use the first class on the `_CLASSPATH_` that implements `RestProducerFactory`. However, if a different component is required, then calling `petstore.setComponentName("http")` would use the named component from the Camel registry.

Now in our application we can simply use the `ProducerTemplate` to invoke PetStore REST methods:

_Java-only: invoking PetStore REST methods with ProducerTemplate_

```java
@Autowired
ProducerTemplate template;

String getPetJsonById(int petId) {
    return template.requestBodyAndHeader("petstore:getPetById", null, "petId", petId);
}
```