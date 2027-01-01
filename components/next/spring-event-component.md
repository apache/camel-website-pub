# Spring Event

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Spring Event component provides access to the Spring `ApplicationEvent` objects. This allows you to publish `ApplicationEvent` objects to a Spring `ApplicationContext` or to consume them. You can then use [Enterprise Integration Patterns](eips/enterprise-integration-patterns.md) to process them, such as [Message Filter](eips/filter-eip.md).

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 1.4
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/spring.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-spring</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-spring` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
spring-event://default[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (3) | [Message Body](#_generated_body)

> **Note**
> At the moment, there are no options for this component. That may change in future releases, so please check back.

## Usage

A route that consumes from `spring-event:default` gets each application event of the Spring `ApplicationContext` as the message body. Use a filter to keep the events you need:

```yaml
- route:
    from:
      uri: spring-event:default
      steps:
        - filter:
            expression:
              simple:
                expression: "${body} is 'com.example.OrderPlacedEvent'"
            steps:
              - log:
                  message: "Order placed: ${body}"
```

A route that sends to `spring-event:default` publishes an event: the message body when it is an `ApplicationEvent`, otherwise a `CamelEvent` that holds the exchange:

```yaml
- route:
    from:
      uri: direct:publish
      steps:
        - to:
            uri: spring-event:default
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Spring Event endpoint is configured using URI syntax:

```
spring-event:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (common) | The name of the endpoint. When the body is not a Spring ApplicationEvent, the producer wraps it in a CamelEvent and publishes that. Only the consumers of endpoints with the same name receive a CamelEvent. Any other ApplicationEvent goes to the consumers of all spring-event endpoints, whatever their name. This includes an ApplicationEvent that a producer publishes. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.spring-event.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the Spring Event component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`org.springframework.context.ApplicationEvent`) | The ApplicationEvent itself, for every event of the ApplicationContext: an object published with publishEvent comes as a PayloadApplicationEvent, and a non-event body a spring-event producer sent as a CamelEvent, whose getExchange() holds the sending exchange. A CamelEvent only goes to the consumers of the endpoint with the same name. |
| **Producer input** | `any` | An ApplicationEvent body is published as it is. Any other body, also none, is published as a CamelEvent that holds the exchange, so listeners read the body from its getExchange(). |
| **Producer output** | `unchanged` | The body is left as it is. The listeners run before the producer returns, and a CamelEvent gives them the exchange itself. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).