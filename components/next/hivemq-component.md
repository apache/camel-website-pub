# HiveMQ

**Since Camel 4.23**

**Both producer and consumer are supported**

The HiveMQ component provides connectivity to MQTT message brokers using the [HiveMQ MQTT Client](https://www.hivemq.com/) library. It supports both **MQTT 5** (the default) and **MQTT 3.1.1**, selected with the `mqttVersion` option.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-hivemq</artifactId>
    <version>x.y.z</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

hivemq:topic\[?options\]

Where `topic` is the name of the MQTT topic.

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

The HiveMQ component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cleanStart** (common) | Whether to initiate a clean session upon connecting to the broker (called clean session in MQTT 3.1.1 and clean start in MQTT 5). The two protocol versions behave differently when this is false: with MQTT 3.1.1 the broker keeps the session (subscriptions and queued QoS 1/2 messages) indefinitely, while with MQTT 5 the broker keeps the session only for the sessionExpiryInterval, which is 0 by default, so the session ends on disconnect. | true | boolean |
| **clientId** (common) | The MQTT client identifier. If not set, the broker assigns one to each connection, but with MQTT 3.1.1 the broker then rejects a connection with cleanStart false. Each consumer and each producer opens its own connection, and the broker disconnects a client when another one connects with the same identifier, so a set identifier must be unique per endpoint. |  | String |
| **configuration** (common) | To use a shared HiveMQConfiguration with the default values of the options. Each endpoint uses a copy of it, in which the options of the endpoint replace its values. |  | HiveMQConfiguration |
| **host** (common) | The host name or IP address of the MQTT broker. | localhost | String |
| **mqttVersion** (common) | 
The MQTT protocol version to use when connecting to the broker.

Enum values:

-   MQTT\_3\_1\_1
    
-   MQTT\_5\_0
    





 | MQTT\_5\_0 | MqttVersion |
| **port** (common) | The TCP port of the MQTT broker. The port does not change when ssl is true: set it to the TLS port of the broker, usually 8883. | 1883 | int |
| **qos** (common) | 

The Quality of Service (QoS) level that the producer publishes with, and the maximum QoS of the subscription of the consumer. The CamelHiveMQQos header replaces it for the producer. The consumer acknowledges a QoS 1 or 2 message when it receives it, before the route processes it.

Enum values:

-   AT\_MOST\_ONCE
    
-   AT\_LEAST\_ONCE
    
-   EXACTLY\_ONCE
    





 | AT\_LEAST\_ONCE | MqttQos |
| **sessionExpiryInterval** (common) | The session expiry interval in seconds that the client sends when it connects with MQTT 5: how long the broker keeps the session (subscriptions and queued QoS 1/2 messages) after the client disconnects. With 0 the session ends when the client disconnects, and 4294967295 means the session never expires. Set it together with cleanStart false and a clientId, so that a consumer gets its session back when it connects again. It only applies to MQTT 5: MQTT 3.1.1 has no session expiry interval, and the option is ignored (with a WARN log). | 0 | long |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **concurrentConsumers** (consumer) | The number of messages the consumer routes at the same time. With 1, the consumer routes the messages one at a time in the order they arrive, which keeps the order MQTT gives per topic. With a higher value, the consumer routes up to that many messages in parallel on a pool of that many threads, and the messages are no longer routed in the order they arrive. | 1 | int |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **retained** (producer) | Whether the producer publishes messages with the retain flag, so that the broker keeps the last message of the topic and sends it to new subscribers. The CamelHiveMQRetained header replaces it. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **password** (security) | The password for MQTT simple authentication with the broker. It is sent only when username is set. |  | String |
| **ssl** (security) | Whether to connect to the broker with TLS. The client uses the default trust store of the JVM and no client certificate. The port option does not change: set it to the TLS port of the broker, usually 8883. | false | boolean |
| **username** (security) | The user name for MQTT simple authentication with the broker. |  | String |

## Endpoint Options

The HiveMQ endpoint is configured using URI syntax:

hivemq:topic

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **topic** (common) | **Required** The MQTT topic. The consumer subscribes to it as a topic filter, which can contain the wildcards + and #. The producer publishes to it as a topic name without wildcards, and the CamelHiveMQOverrideTopic header replaces it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cleanStart** (common) | Whether to initiate a clean session upon connecting to the broker (called clean session in MQTT 3.1.1 and clean start in MQTT 5). The two protocol versions behave differently when this is false: with MQTT 3.1.1 the broker keeps the session (subscriptions and queued QoS 1/2 messages) indefinitely, while with MQTT 5 the broker keeps the session only for the sessionExpiryInterval, which is 0 by default, so the session ends on disconnect. | true | boolean |
| **clientId** (common) | The MQTT client identifier. If not set, the broker assigns one to each connection, but with MQTT 3.1.1 the broker then rejects a connection with cleanStart false. Each consumer and each producer opens its own connection, and the broker disconnects a client when another one connects with the same identifier, so a set identifier must be unique per endpoint. |  | String |
| **host** (common) | The host name or IP address of the MQTT broker. | localhost | String |
| **mqttVersion** (common) | 
The MQTT protocol version to use when connecting to the broker.

Enum values:

-   MQTT\_3\_1\_1
    
-   MQTT\_5\_0
    





 | MQTT\_5\_0 | MqttVersion |
| **port** (common) | The TCP port of the MQTT broker. The port does not change when ssl is true: set it to the TLS port of the broker, usually 8883. | 1883 | int |
| **qos** (common) | 

The Quality of Service (QoS) level that the producer publishes with, and the maximum QoS of the subscription of the consumer. The CamelHiveMQQos header replaces it for the producer. The consumer acknowledges a QoS 1 or 2 message when it receives it, before the route processes it.

Enum values:

-   AT\_MOST\_ONCE
    
-   AT\_LEAST\_ONCE
    
-   EXACTLY\_ONCE
    





 | AT\_LEAST\_ONCE | MqttQos |
| **sessionExpiryInterval** (common) | The session expiry interval in seconds that the client sends when it connects with MQTT 5: how long the broker keeps the session (subscriptions and queued QoS 1/2 messages) after the client disconnects. With 0 the session ends when the client disconnects, and 4294967295 means the session never expires. Set it together with cleanStart false and a clientId, so that a consumer gets its session back when it connects again. It only applies to MQTT 5: MQTT 3.1.1 has no session expiry interval, and the option is ignored (with a WARN log). | 0 | long |
| **concurrentConsumers** (consumer) | The number of messages the consumer routes at the same time. With 1, the consumer routes the messages one at a time in the order they arrive, which keeps the order MQTT gives per topic. With a higher value, the consumer routes up to that many messages in parallel on a pool of that many threads, and the messages are no longer routed in the order they arrive. | 1 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **retained** (producer) | Whether the producer publishes messages with the retain flag, so that the broker keeps the last message of the topic and sends it to new subscribers. The CamelHiveMQRetained header replaces it. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **password** (security) | The password for MQTT simple authentication with the broker. It is sent only when username is set. |  | String |
| **ssl** (security) | Whether to connect to the broker with TLS. The client uses the default trust store of the JVM and no client certificate. The port option does not change: set it to the TLS port of the broker, usually 8883. | false | boolean |
| **username** (security) | The user name for MQTT simple authentication with the broker. |  | String |

## Message Headers

The HiveMQ component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelHiveMQTopic** (consumer) Constant: [`MQTT_TOPIC`](https://javadoc.io/doc/org.apache.camel/camel-hivemq/latest/org/apache/camel/component/hivemq/HiveMQConstants.html#MQTT_TOPIC) | The topic of the received message, set by the consumer. With a wildcard subscription it is the actual topic name. The producer does not read this header: use CamelHiveMQOverrideTopic to publish to another topic. |  | String |
| **CamelHiveMQQos** (common) Constant: [`MQTT_QOS`](https://javadoc.io/doc/org.apache.camel/camel-hivemq/latest/org/apache/camel/component/hivemq/HiveMQConstants.html#MQTT_QOS) | 
The QoS level of the message. The consumer sets the QoS that the message was delivered with, and the producer publishes with this value instead of the qos option.

Enum values:

-   AT\_MOST\_ONCE
    
-   AT\_LEAST\_ONCE
    
-   EXACTLY\_ONCE
    





 |  | MqttQos |
| **CamelHiveMQRetained** (common) Constant: [`MQTT_RETAINED`](https://javadoc.io/doc/org.apache.camel/camel-hivemq/latest/org/apache/camel/component/hivemq/HiveMQConstants.html#MQTT_RETAINED) | Whether the retain flag of the message is set. The consumer sets it, true for a retained message that the broker sends for a new subscription, and the producer publishes with this value instead of the retained option. |  | Boolean |
| **CamelHiveMQOverrideTopic** (producer) Constant: [`OVERRIDE_TOPIC`](https://javadoc.io/doc/org.apache.camel/camel-hivemq/latest/org/apache/camel/component/hivemq/HiveMQConstants.html#OVERRIDE_TOPIC) | The topic that the producer publishes to instead of the topic of the endpoint. toD sets it to the topic of its URI and removes it after the send, but keeps a header that is already set, which then replaces the topic of the toD URI. |  | String |

## Message Body

The message body at each side of the HiveMQ component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` (`byte[]`) | The payload of the MQTT message, an empty byte array for an empty payload. The topic is in the CamelHiveMQTopic header. |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `null` | What converts to a byte array: text, bytes, a stream or a file, sent as the payload; no body is sent as an empty payload. A Map, a POJO or a number does not convert and fails the exchange: marshal it first. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Default payload type

By default, the Camel HiveMQ component operates on binary payloads extracted from or sent to the MQTT message:

_Java-only: receiving and sending binary payloads using the HiveMQ component_

```java
// Receive payload
byte[] payload = (byte[]) consumerTemplate.receiveBody("hivemq:topic");

// Send payload
byte[] payload = "message".getBytes();
producerTemplate.sendBody("hivemq:topic", payload);
```

Camel’s built-in [type conversion API](../../manual/type-converter.md) can perform automatic data type transformations. For example, a binary MQTT payload can be automatically converted to a `String`:

_Java-only: automatic type conversion of payloads_

```java
// Receive payload
String payload = consumerTemplate.receiveBody("hivemq:topic", String.class);

// Send payload
String payload = "message";
producerTemplate.sendBody("hivemq:topic", payload);
```

The producer sends what converts to a byte array: text, bytes, a stream or a file. A message without a body is sent as an empty payload. A body that does not convert to a byte array, such as a `Map`, a POJO or a number, fails the exchange with an `InvalidPayloadException`: marshal it first, for example to JSON.

## Examples

For example, the following snippet reads messages from an MQTT broker running on the same host as the Camel router:

-   Java
    
-   XML
    
-   YAML
    

```java
from("hivemq:some/topic")
    .to("mock:test");
```

```xml
<route>
  <from uri="hivemq:some/topic"/>
  <to uri="mock:test"/>
</route>
```

```yaml
- route:
    from:
      uri: hivemq:some/topic
      steps:
        - to:
            uri: mock:test
```

The following example sends a message to the MQTT broker:

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:test")
    .to("hivemq:some/topic");
```

```xml
<route>
  <from uri="direct:test"/>
  <to uri="hivemq:some/topic"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:test
      steps:
        - to:
            uri: hivemq:some/topic
```

### Connecting to a remote broker

The `host` and `port` options can be used to connect to a remote MQTT broker:

-   Java
    
-   XML
    
-   YAML
    

```java
from("hivemq:some/topic?host=mqtt.example.com&port=1883")
    .to("mock:test");
```

```xml
<route>
  <from uri="hivemq:some/topic?host=mqtt.example.com&amp;port=1883"/>
  <to uri="mock:test"/>
</route>
```

```yaml
- route:
    from:
      uri: hivemq:some/topic
      parameters:
        host: mqtt.example.com
        port: 1883
      steps:
        - to:
            uri: mock:test
```

### Authentication

The HiveMQ component supports username and password authentication. The `username` and `password` options can be used to configure MQTT simple authentication:

```java
from("hivemq:some/topic"
    + "?host=mqtt.example.com"
    + "&port=1883"
    + "&username=myuser"
    + "&password=mypassword")
    .to("mock:test");
```

The `password` option is treated as a secret and is marked as such in the generated component metadata.

### TLS

TLS can be enabled using the `ssl` option. When enabled, the HiveMQ client uses its default SSL configuration (the JVM default trust store). Camel `sslContextParameters` is not supported yet.

```java
from("hivemq:some/topic"
    + "?host=mqtt.example.com"
    + "&port=8883"
    + "&ssl=true")
    .to("mock:test");
```

### MQTT protocol version

By default, the HiveMQ component connects using MQTT 5. Set `mqttVersion=MQTT_3_1_1` to connect to a broker using MQTT 3.1.1 instead:

```java
from("hivemq:some/topic"
    + "?host=mqtt.example.com"
    + "&port=1883"
    + "&mqttVersion=MQTT_3_1_1")
    .to("mock:test");
```

The `cleanStart` option behaves differently between the two protocol versions when set to `false`. With MQTT 3.1.1, the broker keeps the session (subscriptions and queued QoS 1/2 messages) indefinitely. With MQTT 5, the broker keeps the session only for the session expiry interval that the client sends when it connects, set with the `sessionExpiryInterval` option (in seconds). It is `0` by default, so the session ends when the client disconnects, and `cleanStart=false` has no effect. To let a consumer get its subscriptions and queued messages back when it connects again, set `cleanStart=false`, a unique `clientId`, and a `sessionExpiryInterval` (`4294967295` means the session never expires):

```java
from("hivemq:some/topic"
    + "?host=mqtt.example.com"
    + "&clientId=my-camel-consumer"
    + "&cleanStart=false"
    + "&sessionExpiryInterval=3600")
    .to("mock:test");
```

The `sessionExpiryInterval` option only applies to MQTT 5: MQTT 3.1.1 has no session expiry interval, so it is ignored there (with a WARN log when it is set).

### Client identifier

A custom MQTT client identifier can be configured using the `clientId` option:

```java
from("hivemq:some/topic"
    + "?host=mqtt.example.com"
    + "&port=1883"
    + "&clientId=my-camel-client")
    .to("mock:test");
```

Each producer and each consumer opens its own MQTT connection. If `clientId` is omitted, the client connects with an empty client identifier and the broker assigns a unique identifier to the connection. With MQTT 3.1.1 the broker rejects such a connection when `cleanStart` is `false`, so set `clientId` when you use a persistent session. If you set `clientId`, it **must be unique** for every concurrent connection. Using the same `clientId` on a producer and a consumer (including the same endpoint URI used as both `from` and `to`) typically causes the broker to disconnect one of the clients.

### Acknowledgement

Incoming MQTT messages are acknowledged automatically by the HiveMQ client when they are received. Acknowledgement is **not** tied to Camel route success or failure. Manual acknowledgement is not supported.

### Message order

The consumer routes the messages one at a time, in the order they arrive. Set `concurrentConsumers` to a value above 1 to route up to that many messages in parallel, which gives up that order.

### Current limitations

The following MQTT 5 / client features are **not** implemented and may be added in follow-up work:

-   Will messages
    
-   MQTT 5 publish properties (user properties, content type, correlation data, response topic, expiry, and similar)
    
-   Subscription options beyond topic filter and QoS
    
-   Manual acknowledgement
    
-   WebSocket transport
    
-   Connection listeners and connection-tuning options
    
-   Camel `sslContextParameters` (custom keystores / truststores)