# Vert.x

**Since Camel 2.12**

**Both producer and consumer are supported**

The Vert.x component is for working with the [Vertx](http://vertx.io/) [EventBus](https://vertx.io/docs/vertx-core/java/#event_bus).

The vertx [EventBus](https://vertx.io/docs/vertx-core/java/#event_bus) sends and receives Java objects that it has a message codec for: a `String`, a byte array, a number or a boolean, a `JsonObject`, a `JsonArray`, a `Buffer`, or a `Serializable` object.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-vertx</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

vertx:address\[?options\]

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

The Vert.x component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | The host that the event bus binds to for the messages between the cluster nodes, when the component creates a clustered Vert.x instance. Setting it makes the component create a clustered instance, which needs a Vert.x cluster manager (such as vertx-hazelcast) on the classpath. When not set, the event bus binds to the host of the cluster manager. Not used when the vertx or vertxOptions option is set. |  | String |
| **port** (common) | The port that the event bus listens on for the messages between the cluster nodes, when the component creates a clustered Vert.x instance. A port above 0 makes the component create a clustered instance, which needs a Vert.x cluster manager (such as vertx-hazelcast) on the classpath. When not set (0), a clustered event bus uses a random port. Not used when the vertx or vertxOptions option is set. |  | int |
| **timeout** (common) | The time in seconds to wait for a clustered Vert.x instance, which the component creates, to be ready. The component fails to start when the instance is not ready in time. Must be a positive number. Not used for a non-clustered instance. | 60 | int |
| **vertx** (common) | **Autowired** The Vert.x instance whose event bus the component uses, such as the instance the application already has. The component does not close it when it stops. When not set, the component creates its own Vert.x instance, which it closes when it stops; the host, port, timeout, vertxOptions and vertxFactory options only apply to an instance that the component creates. |  | Vertx |
| **vertxOptions** (common) | The VertxOptions that the component creates its Vert.x instance with. When set, the host and port options are not used, and the component creates a non-clustered instance. Not used when the vertx or vertxFactory option is set. |  | VertxOptions |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **vertxFactory** (advanced) | A custom Vert.x VertxBuilder that the component creates its Vert.x instance with, such as a builder with a cluster manager, metrics or tracing. The vertxOptions option is not applied to it. Setting host or port makes the component build a clustered instance with it, but their values are not passed to the builder. Not used when the vertx option is set. |  | VertxBuilder |

## Endpoint Options

The Vert.x endpoint is configured using URI syntax:

vertx:address

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **address** (common) | **Required** The address on the Vert.x event bus. The producer sends, publishes or requests messages to it, and the consumer registers a message consumer on it, which receives the messages that are sent, published or requested to the address. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **pubSub** (common) | Whether the producer publishes the message to all the consumers registered on the address (EventBus.publish), instead of sending it to one of them (EventBus.send). Only applies to an InOnly exchange: an InOut exchange is always sent as a request (EventBus.request) to one consumer, and waits for its reply for at most the requestTimeout. | false | Boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **requestTimeout** (producer) | The timeout in milliseconds that a request/reply (InOut) exchange waits for the reply of the consumer. If no reply arrives in time, the exchange fails with a Vert.x ReplyException of the failure type TIMEOUT. It is the send timeout of the Vert.x DeliveryOptions, and the default is the Vert.x default of 30 seconds. Must be a positive value. | 30000 | long |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Body

The message body at each side of the Vert.x component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unknown` | The body of the event bus message, as the sender sent it: a String, a byte array, a number or a boolean, a JsonObject or a JsonArray, or a Serializable object such as a HashMap. A Buffer becomes a stream with stream caching enabled. A message sent without a body has a null body. |
| **Consumer reply** | `text`, `bytes`, `stream`, `value`, `map`, `list`, `pojo` or `null` | A message with a reply address is answered with the body the route ends with, as the producer sends it. A stream, such as a received Buffer the route did not change, is replied as a Buffer. A POJO that is not Serializable (without a codec registered for it) is answered with a failure. |
| **Producer input** | `text`, `bytes`, `stream`, `value`, `map`, `list`, `pojo` or `null` | Sent as is, with the event bus codec of its type: a String, a byte array, a number or a boolean, a JsonObject, a JsonArray or a Buffer, or a Serializable object such as a HashMap. A stream, such as a received Buffer the route did not change, is sent as a Buffer. A POJO that is not Serializable (without a codec registered for it) fails: convert it first. A message without a body is sent with a null body. |
| **Producer output** | `unknown` | 
Unchanged for a message that expects no reply (InOnly). A message that expects one (InOut) is sent as a request, also with pubSub, and gets the body of the reply.

-   With `exchangePattern=InOnly`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

The producer sends the message body to the event bus address, and a consumer of that address receives it. A message goes to one consumer, or to all consumers with `pubSub`:

```yaml
- route:
    from:
      uri: timer:orders
      parameters:
        period: 5000
      steps:
        - setBody:
            expression:
              constant:
                expression: '{"orderId": 123}'
        - to:
            uri: vertx:orders
            parameters:
              pubSub: true
- route:
    from:
      uri: vertx:orders
      steps:
        - log:
            message: "Received order ${body}"
```

The `pubSub` option only applies to InOnly exchanges: an InOut exchange is always sent as a request to one consumer, which replies.

The body is sent as is, without type conversion, except for a stream, which is sent as a `Buffer`: a `Buffer` the consumer receives is a stream when stream caching is enabled (the default), so a route from one `vertx` endpoint to another sends it on as a `Buffer`. A POJO that is not `Serializable` and has no codec registered on the event bus fails with `No message codec for type`, so convert it to a `String` or a byte array first. A message without a body is sent with a `null` body, which the event bus supports with its built-in null codec, so it can be used as a trigger or ping signal: the consumer receives a message without a body. This applies to send, publish and request alike.

When the exchange is InOut, the producer sends a request and the reply of the consumer becomes the message body:

```yaml
- route:
    from:
      uri: direct:greet
      steps:
        - to:
            uri: vertx:greeter
            pattern: InOut
        - log:
            message: "The reply is ${body}"
- route:
    from:
      uri: vertx:greeter
      steps:
        - setBody:
            expression:
              simple:
                expression: "Hello ${body}"
```

The consumer replies with the body the route ends with. A stream body is replied as a `Buffer`: a `Buffer` the consumer receives is a stream when stream caching is enabled (the default), so a route that does not change the body replies with a `Buffer` again. Any other body needs a codec too: when the reply cannot be sent, such as for a POJO that is not `Serializable`, the consumer logs the error and the sender gets a failure reply (a `ReplyException` with failure code 500) instead of waiting until its reply timeout.

## Connecting to the existing Vert.x instance

If you would like to connect to the Vert.x instance already existing in your JVM, you can set the instance on the component level:

_Java-only: connecting to an existing Vert.x instance_

```java
Vertx vertx = ...;
VertxComponent vertxComponent = new VertxComponent();
vertxComponent.setVertx(vertx);
camelContext.addComponent("vertx", vertxComponent);
```