# REST API

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Serves the OpenAPI document of the REST services that you build with the [Rest DSL](../../manual/rest-dsl.md).

-   **Category**: Core, REST
-   **Use it as**: Consumer only (`from`)
-   **Status**: Stable, since Camel 2.16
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

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (3) | [Message Body](#_generated_body)

## Usage

You do not use the `rest-api` endpoint in a route yourself. The [Rest DSL](../../manual/rest-dsl.md) creates a route from it when the REST configuration has an `apiContextPath`. That route serves the OpenAPI document of the REST services at that path. It needs the `camel-openapi-java` component on the classpath.

**Java**

```java
restConfiguration().apiContextPath("/api-doc");

rest("/orders")
    .get("/{id}").to("direct:getOrder");

from("direct:getOrder")
    .setBody(simple("Order ${header.id}"));
```

**XML**

```xml
<camel>
  <restConfiguration apiContextPath="/api-doc"/>
  <rest path="/orders">
    <get path="/{id}">
      <to uri="direct:getOrder"/>
    </get>
  </rest>
  <route>
    <from uri="direct:getOrder"/>
    <setBody>
      <simple>Order ${header.id}</simple>
    </setBody>
  </route>
</camel>
```

**YAML**

```yaml
- restConfiguration:
    apiContextPath: /api-doc
- rest:
    path: /orders
    get:
      - path: "/{id}"
        to:
          uri: direct:getOrder
- route:
    from:
      uri: direct:getOrder
      steps:
        - setBody:
            expression:
              simple:
                expression: "Order ${header.id}"
```

With this, `GET /api-doc` returns the OpenAPI document, which describes `GET /orders/{id}`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The REST API endpoint is configured using URI syntax:

```
rest-api:path
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **path** (consumer) | **Required** The path that serves the API document, such as api-doc. The Rest DSL sets it from the apiContextPath of the rest configuration. The document is JSON, or YAML when the path ends with .yaml or the Accept header asks for YAML. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **apiComponentName** (consumer) | The name of the module that creates the API document, such as openapi (camel-openapi-java). If not set, the apiComponent of the rest configuration is used, or else openapi. A single RestApiProcessorFactory in the registry is used in its place. |  | String |
| **consumerComponentName** (consumer) | The name of the Camel component that serves the API document, such as platform-http, servlet or jetty. If not set, the component of the rest configuration is used. If that is not set either, the consumer takes the first component of the CamelContext that is a RestApiConsumerFactory, then a single RestApiConsumerFactory in the registry, then platform-http, servlet, jetty, undertow or netty-http, whichever is on the classpath. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.rest-api.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **consumerComponentName** (consumer) | The name of the Camel component that serves the API documents, such as platform-http, servlet or jetty. The consumerComponentName option of an endpoint replaces it. If neither is set, the component of the rest configuration is used. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the REST API component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `null` | The GET request for the API document, which has no body.
Not known when `consumerComponentName` is set.

 |
| **Consumer reply** | `null`, `text`, `bytes` or `stream` | The API document the route of the REST DSL sets: the OpenAPI document as bytes, JSON unless the path ends with .yaml or the Accept header asks for YAML.

Not known when `consumerComponentName` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).