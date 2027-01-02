# HiveMQ

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send and receive messages with MQTT 5 or 3.1.1, the protocol of sensors, machines and other small devices. It works with every MQTT broker, such as Mosquitto, HiveMQ or EMQX.

It uses the [HiveMQ MQTT Client](https://github.com/hivemq/hivemq-mqtt-client). See [Which MQTT Component](paho-mqtt5-component.md#_which_mqtt_component) to compare it with the others.

-   **Category**: Messaging, IoT
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Preview, since Camel 4.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/hivemq.md)
-   **Secrets**: [`password`](#_endpoint_query_option_password)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run hive-mq` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-hivemq</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-hivemq-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-hivemq` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Watch the temperature of all rooms, and send an alarm when one is too hot:

**Java**

```java
from("hivemq:sensors/+/temperature")
    .convertBodyTo(String.class)
    .filter(simple("${body} > 30"))
        .log("${header.CamelHiveMQTopic} has ${body} degrees")
        .to("hivemq:alarms")
    .end();
```

**XML**

```xml
<route>
  <from uri="hivemq:sensors/+/temperature"/>
  <convertBodyTo type="String"/>
  <filter>
    <simple>${body} > 30</simple>
    <log message="${header.CamelHiveMQTopic} has ${body} degrees"/>
    <to uri="hivemq:alarms"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: hivemq:sensors/+/temperature
      steps:
        - convertBodyTo:
            type: String
        - filter:
            expression:
              simple:
                expression: "${body} > 30"
            steps:
              - log:
                  message: "${header.CamelHiveMQTopic} has ${body} degrees"
              - to:
                  uri: hivemq:alarms
```

Start a broker on your machine, and send a value with a tool of Mosquitto:

```bash
camel infra run mosquitto
mosquitto_pub -t sensors/kitchen/temperature -m 31
```

It writes `sensors/kitchen/temperature has 31 degrees`.

-   The message body is a `byte[]`, so the route makes a text of it first
    
-   The header `CamelHiveMQTopic` says which topic the message came from
    
-   Without more settings, Camel uses the broker at `localhost`, port 1883. For another one, see [Connect and Log In](#_connect_and_log_in)
    

## Listen to Many Topics

 
| Topic | You get |
| --- | --- |
| `sensors/kitchen/temperature` | This one topic |
| `sensors/+/temperature` | The temperature of every room: `+` is one level |
| `sensors/#` | Everything below `sensors`: `#` is all levels, and only at the end |
| `$share/shop/orders` | The topic `orders`, shared between all copies of the application, see below |

## Several Copies of Your Application

With the topic `orders`, each copy of your application gets every message. With `$share/shop/orders`, each message goes to only one of them. `shop` is a name that you choose for the group:

**Java**

```java
from("hivemq:$share/shop/orders")
    .to("file:orders");
```

**XML**

```xml
<route>
  <from uri="hivemq:$share/shop/orders"/>
  <to uri="file:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: hivemq:$share/shop/orders
      steps:
        - to:
            uri: file:orders
```

This is a part of MQTT 5. The order of the messages is lost, and each copy needs a `clientId` of its own, or none.

## Send to a Topic from the Message

Each lamp has a topic of its own:

**Java**

```java
from("platform-http:/lamps/{room}?httpMethodRestrict=POST")
    .toD("hivemq:lamps/${header.room}/set");
```

**XML**

```xml
<route>
  <from uri="platform-http:/lamps/{room}?httpMethodRestrict=POST"/>
  <toD uri="hivemq:lamps/${header.room}/set"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/lamps/{room}
      parameters:
        httpMethodRestrict: POST
      steps:
        - toD:
            uri: hivemq:lamps/${header.room}/set
```

```bash
curl -H 'Content-Type: text/plain' -d on http://localhost:8080/lamps/kitchen
```

All topics use the same connection to the broker. The header `CamelHiveMQOverrideTopic` does the same, when the route has `to` and not `toD`.

## Keep the Last Value

Normally, the broker forgets a message as soon as it has sent it on. With `retained`, it keeps the last message of a topic, and a new listener gets it at once:

**Java**

```java
from("timer:status?period=60000")
    .setBody(simple("open since ${date:now:HH:mm}"))
    .to("hivemq:shop/status?retained=true");
```

**XML**

```xml
<route>
  <from uri="timer:status?period=60000"/>
  <setBody>
    <simple>open since ${date:now:HH:mm}</simple>
  </setBody>
  <to uri="hivemq:shop/status?retained=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:status
      parameters:
        period: 60000
      steps:
        - setBody:
            expression:
              simple:
                expression: "open since ${date:now:HH:mm}"
        - to:
            uri: hivemq:shop/status
            parameters:
              retained: true
```

The header `CamelHiveMQRetained` does the same for one message. A retained message without a body removes the old one.

## Lose No Message

Two things decide whether a message can get lost: the quality of service (`qos`), and whether the broker remembers your application while it is not connected.

 
| Option qos | On the way between your application and the broker |
| --- | --- |
| `AT_MOST_ONCE` | A message can get lost. Fast, for values that come again soon |
| `AT_LEAST_ONCE` (default) | A message arrives, but it can come twice |
| `EXACTLY_ONCE` | A message arrives once. Slower |

The broker and the sender choose the `qos` of a message too, and the lowest one counts.

This route also gets the messages that came while it was stopped:

**Java**

```java
from("hivemq:orders?clientId=shop-orders&cleanStart=false"
    + "&sessionExpiryInterval=86400")
    .to("file:orders");
```

**XML**

```xml
<route>
  <from uri="hivemq:orders?clientId=shop-orders&amp;cleanStart=false&amp;
             sessionExpiryInterval=86400"/>
  <to uri="file:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: hivemq:orders
      parameters:
        clientId: shop-orders
        cleanStart: false
        sessionExpiryInterval: 86400
      steps:
        - to:
            uri: file:orders
```

-   `clientId` is the name by which the broker remembers the application. It must be different for each route and each copy
    
-   `cleanStart=false` and `sessionExpiryInterval` say that the broker keeps the messages for one day (86,400 seconds). Without `sessionExpiryInterval`, it keeps nothing
    
-   The broker starts to remember the application when it connects for the first time. Messages with `qos` 0 are not kept
    
-   When the route fails, the message does **not** come again, because the client has already told the broker that it arrived. Use an [error handler](../../manual/error-handler.md) for this, or [Paho MQTT 5](paho-mqtt5-component.md) with `manualAcksEnabled`
    

> **Note**
> At the moment, the consumer does not get the messages that came while it was stopped. This is a bug, see [CAMEL-29173](https://issues.apache.org/jira/browse/CAMEL-29173).

To make the broker forget the application, connect once with the same `clientId` and without `cleanStart=false`.

## Connect and Log In

Set the broker and the login once, in `application.properties`. All endpoints use them:

```properties
camel.component.hivemq.host = mqtt.example.com
camel.component.hivemq.port = 1883
camel.component.hivemq.username = orders
camel.component.hivemq.password = {{env:MQTT_PASSWORD}}
```

With a wrong login, the route does not start: `Failed to connect to the HiveMQ broker`. The reason is in the last `Caused by`, such as `NOT_AUTHORIZED`.

### TLS

Without TLS, the password goes over the network in clear text. This turns TLS on:

```properties
camel.component.hivemq.port = 8883
camel.component.hivemq.ssl = true
```

The client uses the certificates that Java knows. When the certificate of the broker comes from a private authority, start Java with a trust store that has it: `-Djavax.net.ssl.trustStore=/etc/shop/ca.p12 -Djavax.net.ssl.trustStorePassword=...`. The Camel option `sslContextParameters` is not supported yet.

## The exact rules

The rest of the page is for looking up.

## The Body of a Message

MQTT knows only bytes. The consumer gives you a `byte[]`, and the producer sends text, bytes, a stream or a file as it is. For other objects, such as a `Map`, make JSON first, with `marshal().json()`.

In Java code, Camel converts for you:

_Java-only: ask for a message, and send one_

```java
String text = consumerTemplate.receiveBody("hivemq:orders", String.class);

producerTemplate.sendBody("hivemq:orders", "two apples");
```

A message without a body is sent as an empty one. A body that does not convert to a `byte[]`, such as a `Map`, a POJO or a number, fails with an `InvalidPayloadException`.

## MQTT protocol version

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

## Client identifier

A custom MQTT client identifier can be configured using the `clientId` option:

```java
from("hivemq:some/topic"
    + "?host=mqtt.example.com"
    + "&port=1883"
    + "&clientId=my-camel-client")
    .to("mock:test");
```

Each producer and each consumer opens its own MQTT connection. If `clientId` is omitted, the client connects with an empty client identifier and the broker assigns a unique identifier to the connection. With MQTT 3.1.1 the broker rejects such a connection when `cleanStart` is `false`, so set `clientId` when you use a persistent session. If you set `clientId`, it **must be unique** for every concurrent connection. Using the same `clientId` on a producer and a consumer (including the same endpoint URI used as both `from` and `to`) typically causes the broker to disconnect one of the clients.

## Acknowledgement

Incoming MQTT messages are acknowledged automatically by the HiveMQ client when they are received. Acknowledgement is **not** tied to Camel route success or failure. Manual acknowledgement is not supported.

## Message order

The consumer routes the messages one at a time, in the order they arrive. Set `concurrentConsumers` to a value above 1 to route up to that many messages in parallel, which gives up that order.

## Current limitations

The following MQTT 5 / client features are **not** implemented and may be added in follow-up work:

-   Will messages
    
-   MQTT 5 publish properties (user properties, content type, correlation data, response topic, expiry, and similar)
    
-   Subscription options beyond topic filter and QoS
    
-   Manual acknowledgement
    
-   WebSocket transport
    
-   Connection listeners and connection-tuning options
    
-   Camel `sslContextParameters` (custom keystores / truststores)
    

## URI format

```
hivemq:topic[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (16) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The HiveMQ endpoint is configured using URI syntax:

```
hivemq:topic
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **topic** (common) | **Required** The MQTT topic. The consumer subscribes to it as a topic filter, which can contain the wildcards + and #. The producer publishes to it as a topic name without wildcards, and the CamelHiveMQOverrideTopic header replaces it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cleanStart** (common) | Whether to initiate a clean session upon connecting to the broker (called clean session in MQTT 3.1.1 and clean start in MQTT 5). The two protocol versions behave differently when this is false: with MQTT 3.1.1 the broker keeps the session (subscriptions and queued QoS 1/2 messages) indefinitely, while with MQTT 5 the broker keeps the session only for the sessionExpiryInterval, which is 0 by default, so the session ends on disconnect. A consumer with a clientId and a session that the broker keeps does not unsubscribe when it stops, and gets the QoS 1/2 messages that arrived in the meantime when it starts again. | true | boolean |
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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.hivemq.`

All 16 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cleanStart** (common) | Whether to initiate a clean session upon connecting to the broker (called clean session in MQTT 3.1.1 and clean start in MQTT 5). The two protocol versions behave differently when this is false: with MQTT 3.1.1 the broker keeps the session (subscriptions and queued QoS 1/2 messages) indefinitely, while with MQTT 5 the broker keeps the session only for the sessionExpiryInterval, which is 0 by default, so the session ends on disconnect. A consumer with a clientId and a session that the broker keeps does not unsubscribe when it stops, and gets the QoS 1/2 messages that arrived in the meantime when it starts again. | true | boolean |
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