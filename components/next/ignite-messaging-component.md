# Ignite Messaging

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send messages to all copies of your application, and receive them, with a topic of [Ignite](https://ignite.apache.org/docs/ignite2/latest/messaging). No message broker is needed.

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ignite.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ignite.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ignite</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ignite-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ignite</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ignite` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

When a price changes, each copy of the application removes its old prices:

**Java**

```java
from("direct:priceChanged")
    .to("ignite-messaging:prices");

from("ignite-messaging:prices")
    .log("New price for ${body}")
    .to("bean:priceCache?method=clear");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:priceChanged"/>
    <to uri="ignite-messaging:prices"/>
  </route>
  <route>
    <from uri="ignite-messaging:prices"/>
    <log message="New price for ${body}"/>
    <to uri="bean:priceCache?method=clear"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:priceChanged
      steps:
        - to:
            uri: ignite-messaging:prices

- route:
    from:
      uri: ignite-messaging:prices
      steps:
        - log:
            message: "New price for ${body}"
        - to:
            uri: bean:priceCache
            parameters:
              method: clear
```

One line in `application.properties` starts the Ignite node:

```properties
camel.component.ignite-messaging.ignite-configuration = #class:org.apache.ignite.configuration.IgniteConfiguration
```

Java needs some `--add-opens` options for it, see [Start Ignite](ignite-summary.md#_start_ignite). When you use more than one Ignite component, see [One Node for Several Components](ignite-summary.md#_one_node_for_several_components).

-   Each node that listens gets each message, also the one that has sent it
    
-   A node that is not running does not get the message later. When no message may be lost, use a [message broker](../../manual/choosing.md)
    
-   Messages can come in another order. With `sendMode=ORDERED`, they come as they were sent
    

## The exact rules

The rest of the page is for looking up.

## Topic from a Header

The consumer sets the `CamelIgniteMessagingTopic` header to the topic it received a message on. While the header still holds that topic, the producer sends to the topic of its endpoint, so a route from one topic to another sends each message to the second topic, not back to the first one. A topic header set by the route is used. To send a received message back to its topic through the header, remove the `CamelIgniteMessagingReceivedTopic` exchange property (which the consumer sets to the received topic) before the producer, such as with `.removeProperty(IgniteConstants.IGNITE_MESSAGING_RECEIVED_TOPIC)` in Java. The property name is `CamelIgniteMessagingReceivedTopic`, so in YAML it is a `removeProperty` step with `name: CamelIgniteMessagingReceivedTopic`, and in XML `<removeProperty name="CamelIgniteMessagingReceivedTopic"/>`.

## URI format

```
ignite-messaging:topic[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (10) | [Component Options](#_generated_component) (6) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Ignite Messaging endpoint is configured using URI syntax:

```
ignite-messaging:topic
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **topic** (common) | **Required** The Ignite topic to send messages to, or to receive messages from. The CamelIgniteMessagingTopic header overrides it for the producer. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clusterGroupExpression** (common) | A ClusterGroupExpression that returns the ClusterGroup whose nodes the producer sends the messages to (Ignite.message(ClusterGroup)). By default all nodes of the cluster. The consumer listens on the local node (IgniteMessaging.localListen), and receives the messages of the topic from any node. |  | ClusterGroupExpression |
| **propagateIncomingBodyIfNoReturnValue** (common) | Whether the producer keeps the incoming message body when the Ignite operation has no result, such as a cache PUT, REMOVE or CLEAR, a queue PUT or CLEAR, a set CLEAR, a compute RUN or AFFINITY\_RUN, or a messaging send. When false, the body is null after such an operation. Not used by ignite-idgen and ignite-events. | true | boolean |
| **treatCollectionsAsCacheObjects** (common) | Whether a Collection in the body is one object, instead of several elements. By default a cache PUT of a Map without the CamelIgniteCacheKey header puts each of its entries, a cache GET or REMOVE of a Set works on each of its keys, a queue or set ADD, CONTAINS or REMOVE works on each element, and an UNORDERED messaging send sends each element as a message. When true, the Collection is stored, looked up or sent as one object. Not used by ignite-compute, ignite-idgen and ignite-events. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **sendMode** (producer) | 

How the producer sends: UNORDERED with IgniteMessaging.send, or ORDERED with IgniteMessaging.sendOrdered, which delivers the messages of the topic in the order they were sent and needs the timeout option. Ignite does not allow ordered and unordered messages on the same topic.

Enum values:

-   ORDERED
    
-   UNORDERED
    





 | UNORDERED | IgniteMessagingSendMode |
| **timeout** (producer) | For the ORDERED send mode, how long in milliseconds a message that arrives out of order waits for the messages ordered ahead of it; when it expires, the missing messages are skipped. 0 uses the networkTimeout of the IgniteConfiguration. Required with ORDERED, not used with UNORDERED. |  | Long |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ignite-messaging.`

All 6 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationResource** (common) | A Spring XML configuration of Ignite to start a new Ignite node with (Ignition.start): a URL, an InputStream, or a String with the path or URL of the file. It takes precedence over igniteConfiguration, and is ignored when ignite is set. The component stops the node when it stops. |  | Object |
| **ignite** (common) | An existing Ignite instance to use, instead of starting a new Ignite node. The component neither starts nor stops it, and ignores configurationResource and igniteConfiguration. |  | Ignite |
| **igniteConfiguration** (common) | An IgniteConfiguration to start a new Ignite node with (Ignition.start), used when neither ignite nor configurationResource is set. The component stops the node when it stops. |  | IgniteConfiguration |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Ignite Messaging component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIgniteMessagingTopic** (common) Constant: [`IGNITE_MESSAGING_TOPIC`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_MESSAGING_TOPIC) | The topic the producer sends to, overriding the topic of the endpoint. The consumer sets it to the topic it received the message on; while the header still holds that topic, the producer ignores it and sends to the topic of its endpoint. |  | String |
| **CamelIgniteMessagingUUID** (consumer) Constant: [`IGNITE_MESSAGING_UUID`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_MESSAGING_UUID) | The ID of the cluster node that sent the message. |  | UUID |

## Message Body

The message body at each side of the Ignite Messaging component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unknown` | The message as it was sent to the topic, with the topic in the CamelIgniteMessagingTopic header and the ID of the node that sent it in CamelIgniteMessagingUUID. |
| **Producer input** | `text`, `bytes`, `value`, `map`, `list` or `pojo` | The message to send, as the object: it must be serializable for the other nodes, so a stream is not read. In UNORDERED mode a Collection is one message per element, unless treatCollectionsAsCacheObjects=true. No body fails. The topic is the CamelIgniteMessagingTopic header, or else the endpoint topic. |
| **Producer output** | `unchanged` | 
-   With `propagateIncomingBodyIfNoReturnValue=false`: `null`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).