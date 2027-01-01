# Flowable

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Communicate with the Flowable Event Registry for sending and receiving messages from the Flowable BPMN and CMMN engines.

-   **Category**: Workflow
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 4.9
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/flowable.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-flowable</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-flowable-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-flowable` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
flowable:channelKey[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (5) | [Component Options](#_generated_component) (3) | [Message Body](#_generated_body)

Where **channelKey** is the unique key value of the channel model deployed in the Flowable Event Registry.

## Usage

### Body content

The body content is defined by the event model deployed to the Flowable Event Registry. The event message can then be mapped to process or case variables in the process BPMN or case CMMN model.

### XML events

For an inbound channel of type `camel` with `deserializerType` set to `xml`, the producer parses the event with the XML parser settings that Camel uses, which are also the settings of Flowable 8: external DTDs are not loaded, external general and parameter entities are not included, entity references are kept as entity reference nodes, and XInclude is not processed.

To parse the event in another way, set `deserializerDelegateExpression` in the channel model to your own `InboundEventDeserializer`. The producer keeps a custom deserializer as it is.

### Sending to a channel that is not deployed yet

A route that sends to `flowable:channelKey` can start before the inbound channel model with that key is deployed in the Flowable Event Registry. Once the channel is deployed, the producer sends to it. Until then, every send fails with a `FlowableException` that names the channel key.

## Examples

The following example sends an event to the Flowable event registry for further processing:

**Java**

```java
from("direct:start").to("flowable:exampleChannel");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="flowable:exampleChannel"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: flowable:exampleChannel
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Flowable endpoint is configured using URI syntax:

```
flowable:channelKey
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **channelKey** (common) | **Required** The key of a channel model of type camel that is deployed in the Flowable Event Registry. The producer sends the message body as an event to the inbound channel with this key. For an outbound channel with this key, the component itself creates a route from this endpoint to the destination of the channel; the events that processes and cases send to the channel go through this route. |  | String |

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

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.flowable.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the Flowable component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` (`java.lang.String`) | The event a process or case sends on an outbound channel, as text: JSON or XML, as the serializerType of the channel says. |
| **Producer input** | `text` or `pojo` | The event for an inbound channel: JSON or XML text, as the deserializerType of the channel expects, or an object whose toString() is that text, such as a Jackson JsonNode. Bytes, a stream or a Map fail: convert them to text first. The headers go along as the headers of the event. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).