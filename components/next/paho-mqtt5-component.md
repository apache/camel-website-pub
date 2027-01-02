# Paho MQTT 5

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send and receive messages with MQTT 5, the protocol of sensors, machines and other small devices. It works with every MQTT broker, such as Mosquitto, HiveMQ or EMQX.

[Which MQTT Component](#_which_mqtt_component) compares it with the other MQTT components.

-   **Category**: Messaging, IoT
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.8
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/paho-mqtt5.md), [Quarkus](../../camel-quarkus/next/reference/extensions/paho-mqtt5.md) (JVM and native)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`userName`](#_endpoint_query_option_userName)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run mosquitto` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-paho-mqtt5</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-paho-mqtt5-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-paho-mqtt5</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-paho-mqtt5` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Watch the temperature of all rooms, and send an alarm when one is too hot:

**Java**

```java
from("paho-mqtt5:sensors/+/temperature")
    .convertBodyTo(String.class)
    .filter(simple("${body} > 30"))
        .log("${header.CamelMqttTopic} has ${body} degrees")
        .to("paho-mqtt5:alarms")
    .end();
```

**XML**

```xml
<route>
  <from uri="paho-mqtt5:sensors/+/temperature"/>
  <convertBodyTo type="String"/>
  <filter>
    <simple>${body} > 30</simple>
    <log message="${header.CamelMqttTopic} has ${body} degrees"/>
    <to uri="paho-mqtt5:alarms"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: paho-mqtt5:sensors/+/temperature
      steps:
        - convertBodyTo:
            type: String
        - filter:
            expression:
              simple:
                expression: "${body} > 30"
            steps:
              - log:
                  message: "${header.CamelMqttTopic} has ${body} degrees"
              - to:
                  uri: paho-mqtt5:alarms
```

Start a broker on your machine, and send a value with a tool of Mosquitto:

```bash
camel infra run mosquitto
mosquitto_pub -t sensors/kitchen/temperature -m 31
```

It writes `sensors/kitchen/temperature has 31 degrees`.

-   The message body is a `byte[]`, so the route makes a text of it first
    
-   The header `CamelMqttTopic` says which topic the message came from
    
-   Without more settings, Camel uses the broker at `localhost`, port 1883. For another one, see [Connect and log in](#_connect_and_log_in)
    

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
from("paho-mqtt5:$share/shop/orders")
    .to("file:orders");
```

**XML**

```xml
<route>
  <from uri="paho-mqtt5:$share/shop/orders"/>
  <to uri="file:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: paho-mqtt5:$share/shop/orders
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
    .toD("paho-mqtt5:lamps/${header.room}/set");
```

**XML**

```xml
<route>
  <from uri="platform-http:/lamps/{room}?httpMethodRestrict=POST"/>
  <toD uri="paho-mqtt5:lamps/${header.room}/set"/>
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
            uri: paho-mqtt5:lamps/${header.room}/set
```

```bash
curl -H 'Content-Type: text/plain' -d on http://localhost:8080/lamps/kitchen
```

All topics use the same connection to the broker. The header `CamelPahoMqtt5OverrideTopic` does the same, when the route has `to` and not `toD`.

## Keep the Last Value

Normally, the broker forgets a message as soon as it has sent it on. With `retained`, it keeps the last message of a topic, and a new listener gets it at once:

**Java**

```java
from("timer:status?period=60000")
    .setBody(simple("open since ${date:now:HH:mm}"))
    .to("paho-mqtt5:shop/status?retained=true");
```

**XML**

```xml
<route>
  <from uri="timer:status?period=60000"/>
  <setBody>
    <simple>open since ${date:now:HH:mm}</simple>
  </setBody>
  <to uri="paho-mqtt5:shop/status?retained=true"/>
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
            uri: paho-mqtt5:shop/status
            parameters:
              retained: true
```

The header `CamelPahoMqtt5Retained` does the same for one message. A retained message without a body removes the old one.

## Lose No Message

Two things decide whether a message can get lost: the quality of service (`qos`), and whether the broker remembers your application while it is not connected.

 
| Option qos | On the way between your application and the broker |
| --- | --- |
| `0` | A message can get lost. Fast, for values that come again soon |
| `1` | A message arrives, but it can come twice |
| `2` (default) | A message arrives once. Slower |

The broker and the sender choose the `qos` of a message too, and the lowest one counts.

This route also gets the messages that came while it was stopped:

**Java**

```java
from("paho-mqtt5:orders?clientId=shop-orders&cleanStart=false"
    + "&sessionExpiryInterval=86400&qos=1&manualAcksEnabled=true")
    .to("file:orders");
```

**XML**

```xml
<route>
  <from uri="paho-mqtt5:orders?clientId=shop-orders&amp;cleanStart=false&amp;
             sessionExpiryInterval=86400&amp;qos=1&amp;
             manualAcksEnabled=true"/>
  <to uri="file:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: paho-mqtt5:orders
      parameters:
        clientId: shop-orders
        cleanStart: false
        sessionExpiryInterval: 86400
        qos: 1
        manualAcksEnabled: true
      steps:
        - to:
            uri: file:orders
```

-   `clientId` is the name by which the broker remembers the application. It must be different for each route and each copy
    
-   `cleanStart=false` and `sessionExpiryInterval` say that the broker keeps the messages for one day (86,400 seconds). Without `sessionExpiryInterval`, it keeps nothing
    
-   The broker starts to remember the application when it connects for the first time. Messages with `qos` 0 are not kept
    
-   `manualAcksEnabled` tells the broker that a message is done only when the route is done. When the route fails, the message comes again, see [Manual acknowledgements](#_manual_acknowledgements)
    

To make the broker forget the application, connect once with the same `clientId` and without `cleanStart=false`.

## Tell Others When You Are Gone

The broker can send a message for you when your application breaks or loses the network:

**Java**

```java
from("paho-mqtt5:orders?willTopic=shop/orders/state"
    + "&willPayload=offline&willQos=1&willRetained=true")
    .to("file:orders");

from("timer:online?repeatCount=1")
    .setBody(constant("online"))
    .to("paho-mqtt5:shop/orders/state?retained=true");
```

**XML**

```xml
<routes>
  <route>
    <from uri="paho-mqtt5:orders?willTopic=shop/orders/state&amp;
               willPayload=offline&amp;willQos=1&amp;willRetained=true"/>
    <to uri="file:orders"/>
  </route>
  <route>
    <from uri="timer:online?repeatCount=1"/>
    <setBody>
      <constant>online</constant>
    </setBody>
    <to uri="paho-mqtt5:shop/orders/state?retained=true"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: paho-mqtt5:orders
      parameters:
        willTopic: shop/orders/state
        willPayload: offline
        willQos: 1
        willRetained: true
      steps:
        - to:
            uri: file:orders

- route:
    from:
      uri: timer:online
      parameters:
        repeatCount: 1
      steps:
        - setBody:
            expression:
              constant:
                expression: online
        - to:
            uri: paho-mqtt5:shop/orders/state
            parameters:
              retained: true
```

-   A listener of `shop/orders/state` always knows the state, as both messages are retained
    
-   This is called the last will. The broker does not send it when the application stops in the normal way
    
-   The will belongs to one connection, and each endpoint has its own one. So set it on the consumer, which is always connected
    

## Connect and log in

Set the broker and the login once, in `application.properties`. All endpoints use them:

```properties
camel.component.paho-mqtt5.brokerUrl = tcp://mqtt.example.com:1883
camel.component.paho-mqtt5.userName = orders
camel.component.paho-mqtt5.password = {{env:MQTT_PASSWORD}}
```

`password` is sent only together with `userName`. With `tcp://`, both go over the network in clear text. Use `ssl://mqtt.example.com:8883` for TLS.

With a wrong password, or without one, the route does not start: `Not authorized. (135)`.

### A Certificate of Your Own Authority

When the certificate of the broker comes from a private authority, Java does not know it, and the route does not start: `PKIX path building failed`. Give Camel a trust store with the certificate of this authority:

```properties
camel.component.paho-mqtt5.brokerUrl = ssl://mqtt.example.com:8883
camel.component.paho-mqtt5.sslClientProps[com.ibm.ssl.trustStore] = /etc/shop/ca.p12
camel.component.paho-mqtt5.sslClientProps[com.ibm.ssl.trustStorePassword] = {{env:TRUST_STORE_PASSWORD}}
```

```bash
keytool -importcert -alias ca -file ca.pem -keystore ca.p12 -storetype PKCS12
```

## Which MQTT Component

  
| Component | MQTT version | Choose it when |
| --- | --- | --- |
| Paho MQTT 5 | 5 | A message whose route failed must come again, or you need a last will |
| [HiveMQ](hivemq-component.md) | 5 and 3.1.1 | The broker has only MQTT 3.1.1, or you want to route several messages at the same time (`concurrentConsumers`) |
| [Vert.x MQTT](vertx-mqtt-component.md) | 5 and 3.1.1 | Your application uses Vert.x or Quarkus already |

The [Paho](paho-component.md) component, for MQTT 3.1.1, is deprecated.

## The exact rules

The rest of the page is for looking up.

## The Body of a Message

MQTT knows only bytes. The consumer gives you a `byte[]`, and the producer sends text, bytes, a stream or a file as it is. For other objects, such as a `Map`, make JSON first, with `marshal().json()`.

In Java code, Camel converts for you:

_Java-only: ask for a message, and send one_

```java
String text = consumerTemplate.receiveBody("paho-mqtt5:orders", String.class);

producerTemplate.sendBody("paho-mqtt5:orders", "two apples");
```

## Manual acknowledgements

With `manualAcksEnabled=true` a message is acknowledged when its exchange completes. MQTT has no negative acknowledgement: the broker sends an unacknowledged message again only when the client connects again to a session that the broker kept, and it does not send more than `receiveMaximum` unacknowledged messages to the client. The client holds back only the acknowledgement of a QoS 1 message; it completes the QoS 2 flow on its own when the message arrives, so the broker never sends a QoS 2 message again. So when an exchange fails:

-   for a QoS 1 message on a session that the broker keeps after the disconnect (`cleanStart=false` and `sessionExpiryInterval` greater than 0) the consumer disconnects and connects again, and the broker sends the message again;
    
-   in all other cases (a clean session, which is the default, a QoS 2 message, or `cleanStart=false` without `sessionExpiryInterval`, where the session ends with the connection) the broker never sends the message again, so the consumer acknowledges it, and the failure is left to the Camel error handler;
    
-   with a client set by the `client` option, a QoS 1 message on a session that the broker keeps stays unacknowledged until that client connects again. The consumer does not connect that client, so it tells the cases apart with the `cleanStart` and `sessionExpiryInterval` of the endpoint: set them to match the connection options of the client. With the defaults (a clean session) a failed message is acknowledged.
    

The reconnects of failed exchanges in a row back off: the first one waits one second, each further one waits twice as long, up to `maxReconnectDelay` (but at least one second), and any exchange that succeeds, also one of another message, starts again from one second. So on a topic where other messages succeed in between, a message that always fails makes the consumer reconnect about once a second. Each such reconnect is logged at WARN. The consumer closes its client and connects a new one with the same client id, which resumes the session, so `getClient()` of the consumer returns another instance afterwards. The broker then also sends again the other QoS 1 messages that were not acknowledged yet, such as the ones still being routed: those are not acknowledged when their exchange completes, as their client is closed, so such a message is routed twice, the second time possibly while its first exchange is still running. A message that always fails is still delivered again and again; use a Camel error handler, for example a dead letter channel, for such messages.

## Connections

Each endpoint has its own producer, which connects its own MQTT client, with a generated client id when `clientId` is not set. To publish to many topics, use one endpoint and the `CamelPahoMqtt5OverrideTopic` header, or [toD](eips/toD-eip.md), which sends to one endpoint and gives the topic in this header. Do not send to an endpoint URI per topic, for example with a `ProducerTemplate`: each URI keeps a connected client until its producer is stopped.

## URI format

```
paho-mqtt5:topic[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (34) | [Component Options](#_generated_component) (33) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Paho MQTT 5 endpoint is configured using URI syntax:

```
paho-mqtt5:topic
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **topic** (common) | **Required** The MQTT topic. The consumer subscribes to it as a topic filter, which can contain the wildcards + (one topic level) and # (all remaining levels), or name a shared subscription ($share/, the share name and a topic filter, for example $share/group1/sensors/+). The producer publishes to it as a topic name, which cannot contain wildcards, unless the CamelPahoMqtt5OverrideTopic header sets another topic. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **automaticReconnect** (common) | Whether the client reconnects to the broker by itself when the connection is lost. It waits 1 second before the first attempt, and the wait doubles after each failed attempt while it is below maxReconnectDelay. After a reconnect the consumer subscribes to its topic again. A failure of the first connect, when the consumer or producer starts, is not retried. | true | boolean |
| **brokerUrl** (common) | The URI of the MQTT broker: tcp:// for MQTT over TCP, ssl:// for MQTT over TLS, ws:// for MQTT over WebSocket or wss:// for MQTT over secure WebSocket, for example tcp://localhost:1883. Without a port, the client uses 1883 for tcp://, 8883 for ssl://, 80 for ws:// and 443 for wss://. When serverURIs is set, the client connects to those URIs instead. | tcp://localhost:1883 | String |
| **cleanStart** (common) | The MQTT 5 Clean Start flag. When true, the broker discards any existing session of the client identifier when the client connects and starts a new one, the client clears its stored in-flight messages, and the consumer unsubscribes from the topic when it stops. When false, the broker resumes the session of the client identifier, if it still has one, with its subscriptions and the QoS 1 and QoS 2 messages queued while the client was offline, and the consumer does not unsubscribe when it stops. How long the broker keeps a session after the connection closes is set by sessionExpiryInterval, and by default the session ends with the connection: a durable subscription needs cleanStart=false, a sessionExpiryInterval greater than 0 and a fixed clientId. | true | boolean |
| **clientId** (common) | The MQTT client identifier that the client sends to the broker when it connects. When it is not set, each consumer and producer generates an identifier (camel-paho- followed by a random UUID) that changes with every start. The broker allows one connection per client identifier and disconnects the older one, so give each consumer and producer its own identifier. A fixed identifier is needed to resume a session that the broker kept (cleanStart=false and a sessionExpiryInterval greater than 0). |  | String |
| **connectionTimeout** (common) | The maximum time in seconds that the client waits to open the network connection to the broker: the TCP connect, and also the TLS handshake for ssl:// and wss://. 0 means no timeout: the client waits until the connection succeeds or fails. A negative value fails the start. | 30 | int |
| **filePersistenceDirectory** (common) | The base directory of the FILE persistence. The client stores its messages in a subdirectory named after the client identifier. When not set, the working directory of the JVM (the user.dir system property) is used. Not used with MEMORY persistence. |  | String |
| **keepAliveInterval** (common) | The MQTT keep alive interval in seconds: the longest time between two control packets that the client sends. When the client has sent nothing else in this time, it sends a PINGREQ, and the broker disconnects a client that it hears nothing from in one and a half times this interval. The broker can return another value (Server Keep Alive) when the client connects, which the client then uses. 0 turns keep alive off. A negative value fails the start. | 60 | int |
| **maxReconnectDelay** (common) | The limit in milliseconds of the wait between two automatic reconnect attempts. The wait starts at 1 second and doubles after each failed attempt while it is below this limit, so it stops growing at the first value that reaches or passes the limit (with the default, at 128 seconds). The consumer also uses it as the limit of the wait before it reconnects after a failed exchange with manualAcksEnabled. | 128000 | int |
| **persistence** (common) | 
Where the client stores its QoS 1 and QoS 2 messages that are in flight, so that it can complete their delivery after a reconnect. MEMORY keeps them in memory, so they are lost when the client stops. FILE stores them in files below filePersistenceDirectory, so that a client with the same client identifier can complete them after a restart, when cleanStart is false (a clean start clears them on connect).

Enum values:

-   FILE
    
-   MEMORY
    





 | MEMORY | PahoMqtt5Persistence |
| **qos** (common) | The MQTT quality of service (QoS) level: 0 (at most once), 1 (at least once) or 2 (exactly once). The consumer subscribes to the topic with this QoS, which is the highest QoS with which the broker delivers messages to it. The producer publishes messages with this QoS, unless the CamelPahoMqtt5Qos header sets another one. | 2 | int |
| **receiveMaximum** (common) | The MQTT 5 Receive Maximum that the client sends when it connects: the most QoS 1 and QoS 2 messages that the broker sends to the client without having received their acknowledgement. QoS 0 messages are not limited. With manualAcksEnabled, the messages that are still being routed count against this limit. It must be between 1 and 65535, otherwise the start fails. | 65535 | int |
| **retained** (common) | Whether the producer publishes messages as retained messages: the broker keeps the last retained message of a topic and sends it to each client that subscribes to the topic later. The CamelPahoMqtt5Retained header overrides this option for a message. | false | boolean |
| **serverURIs** (common) | A comma-separated list of broker URIs (in the format of brokerUrl, without spaces) that the client connects to instead of brokerUrl. The client tries them in order and connects to the first one that accepts the connection; the connect fails when none does. Use it for brokers that share their session state (high availability; set cleanStart to false for durable subscriptions), or for independent brokers to try in turn (set cleanStart to true, as their state is not shared). |  | String |
| **sessionExpiryInterval** (common) | The MQTT 5 Session Expiry Interval in seconds that the client sends when it connects: how long the broker keeps the session (the subscriptions and the queued QoS 1 and QoS 2 messages) after the network connection closes. A negative value, the default, does not send it, and the broker then uses 0. 0 ends the session when the connection closes, and 4294967295 keeps it without expiry. A value above 4294967295 fails the connect. The broker can return a shorter interval. Set cleanStart to false to resume the session when the client connects again. | \-1 | long |
| **willMqttProperties** (common) | The MQTT 5 properties of the will message (an org.eclipse.paho.mqttv5.common.packet.MqttProperties), such as the Will Delay Interval, the Message Expiry Interval, the Content Type or user properties. They are sent with the will message when the client connects, so they apply only when willTopic and willPayload are set too. |  | MqttProperties |
| **willPayload** (common) | The payload of the will message (Last Will and Testament), as text that is converted to bytes with the default charset of the JVM. The will message is set only when willTopic is set too. |  | String |
| **willQos** (common) | The QoS level (0, 1 or 2) with which the broker publishes the will message. | 1 | int |
| **willRetained** (common) | Whether the broker publishes the will message as a retained message. | false | boolean |
| **willTopic** (common) | The topic of the will message (Last Will and Testament), which the broker publishes when the connection of the client ends without a normal DISCONNECT, for example when the network fails or the keep alive times out. It cannot contain wildcards. The will message is set only when willPayload is set too. |  | String |
| **manualAcksEnabled** (consumer) | Whether the consumer acknowledges each QoS 1 and QoS 2 message itself when the exchange completes, instead of the Paho client acknowledging it when the message callback returns. The Paho client holds back only the acknowledgement of a QoS 1 message; it completes the QoS 2 flow on its own. When the exchange of a QoS 1 message fails on a session that the broker keeps (cleanStart=false and a sessionExpiryInterval greater than 0), the consumer connects again so that the broker sends the message again (a client set by the client option is not connected again: the message stays unacknowledged until that client connects again). In all other cases the broker would not send it again, so the failed message is acknowledged. With a client set by the client option, the consumer does not switch that client to manual acknowledgements: set that on the client itself. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **client** (advanced) | An existing org.eclipse.paho.mqttv5.client.MqttClient, already connected, that the consumer and producer of this endpoint use instead of creating their own client. Camel does not connect, disconnect or close this client, and does not apply the connection options to it, such as brokerUrl, clientId, persistence, keepAliveInterval, automaticReconnect, the will and the security options. |  | MqttClient |
| **customWebSocketHeaders** (advanced) | Extra HTTP headers that the client sends in the WebSocket opening handshake of ws:// and wss:// connections. Not used for tcp:// and ssl://. |  | Map |
| **executorServiceTimeout** (advanced) | **Deprecated** The time in seconds that the Paho client waits for its executor service to terminate when it shuts down. Deprecation note: Not used: the Paho MQTT 5 client does not read this option, so setting it has no effect. | 1 | int |
| **httpsHostnameVerificationEnabled** (security) | Whether the client verifies, in the TLS handshake of ssl:// and wss:// connections, that the certificate of the broker matches the host name of the broker URI, as HTTPS does. When false, the host name is verified only by sslHostnameVerifier, if that is set. | true | boolean |
| **password** (security) | The password for authentication with the MQTT broker. It is sent only when the userName option is set too. |  | String |
| **socketFactory** (security) | A custom javax.net.SocketFactory that the client uses to create its network sockets. For ssl:// and wss:// broker URIs it must be a javax.net.ssl.SSLSocketFactory, and the sslClientProps option is then not used. For tcp:// and ws:// it must not be an SSLSocketFactory. A factory of the wrong type fails the connect. |  | SocketFactory |
| **sslClientProps** (security) | The TLS settings for ssl:// and wss:// connections, as Paho SSL properties from which the client creates its SSLSocketFactory. Not used when the socketFactory option is set. The keys are com.ibm.ssl.protocol (TLS when not set), com.ibm.ssl.contextProvider, com.ibm.ssl.keyStore, com.ibm.ssl.keyStorePassword, com.ibm.ssl.keyStoreType, com.ibm.ssl.keyStoreProvider, com.ibm.ssl.keyManager, com.ibm.ssl.trustStore, com.ibm.ssl.trustStorePassword, com.ibm.ssl.trustStoreType, com.ibm.ssl.trustStoreProvider, com.ibm.ssl.trustManager, com.ibm.ssl.enabledCipherSuites (a comma-separated list) and com.ibm.ssl.clientAuthentication. Any other key fails the connect. A key store or trust store that is not set falls back to the javax.net.ssl system properties of the JVM. |  | Properties |
| **sslHostnameVerifier** (security) | A custom javax.net.ssl.HostnameVerifier for ssl:// and wss:// connections. After the TLS handshake the client calls it with the host name of the broker URI, and closes the connection with an SSLPeerUnverifiedException when it returns false. It is called also when httpsHostnameVerificationEnabled is true, in addition to that check. |  | HostnameVerifier |
| **userName** (security) | The user name for authentication with the MQTT broker. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.paho-mqtt5.`

All 33 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **automaticReconnect** (common) | Whether the client reconnects to the broker by itself when the connection is lost. It waits 1 second before the first attempt, and the wait doubles after each failed attempt while it is below maxReconnectDelay. After a reconnect the consumer subscribes to its topic again. A failure of the first connect, when the consumer or producer starts, is not retried. | true | boolean |
| **brokerUrl** (common) | The URI of the MQTT broker: tcp:// for MQTT over TCP, ssl:// for MQTT over TLS, ws:// for MQTT over WebSocket or wss:// for MQTT over secure WebSocket, for example tcp://localhost:1883. Without a port, the client uses 1883 for tcp://, 8883 for ssl://, 80 for ws:// and 443 for wss://. When serverURIs is set, the client connects to those URIs instead. | tcp://localhost:1883 | String |
| **cleanStart** (common) | The MQTT 5 Clean Start flag. When true, the broker discards any existing session of the client identifier when the client connects and starts a new one, the client clears its stored in-flight messages, and the consumer unsubscribes from the topic when it stops. When false, the broker resumes the session of the client identifier, if it still has one, with its subscriptions and the QoS 1 and QoS 2 messages queued while the client was offline, and the consumer does not unsubscribe when it stops. How long the broker keeps a session after the connection closes is set by sessionExpiryInterval, and by default the session ends with the connection: a durable subscription needs cleanStart=false, a sessionExpiryInterval greater than 0 and a fixed clientId. | true | boolean |
| **clientId** (common) | The MQTT client identifier that the client sends to the broker when it connects. When it is not set, each consumer and producer generates an identifier (camel-paho- followed by a random UUID) that changes with every start. The broker allows one connection per client identifier and disconnects the older one, so give each consumer and producer its own identifier. A fixed identifier is needed to resume a session that the broker kept (cleanStart=false and a sessionExpiryInterval greater than 0). |  | String |
| **configuration** (common) | The shared configuration that each endpoint copies its options from. The options of the endpoint URI override the copied values. |  | PahoMqtt5Configuration |
| **connectionTimeout** (common) | The maximum time in seconds that the client waits to open the network connection to the broker: the TCP connect, and also the TLS handshake for ssl:// and wss://. 0 means no timeout: the client waits until the connection succeeds or fails. A negative value fails the start. | 30 | int |
| **filePersistenceDirectory** (common) | The base directory of the FILE persistence. The client stores its messages in a subdirectory named after the client identifier. When not set, the working directory of the JVM (the user.dir system property) is used. Not used with MEMORY persistence. |  | String |
| **keepAliveInterval** (common) | The MQTT keep alive interval in seconds: the longest time between two control packets that the client sends. When the client has sent nothing else in this time, it sends a PINGREQ, and the broker disconnects a client that it hears nothing from in one and a half times this interval. The broker can return another value (Server Keep Alive) when the client connects, which the client then uses. 0 turns keep alive off. A negative value fails the start. | 60 | int |
| **maxReconnectDelay** (common) | The limit in milliseconds of the wait between two automatic reconnect attempts. The wait starts at 1 second and doubles after each failed attempt while it is below this limit, so it stops growing at the first value that reaches or passes the limit (with the default, at 128 seconds). The consumer also uses it as the limit of the wait before it reconnects after a failed exchange with manualAcksEnabled. | 128000 | int |
| **persistence** (common) | 
Where the client stores its QoS 1 and QoS 2 messages that are in flight, so that it can complete their delivery after a reconnect. MEMORY keeps them in memory, so they are lost when the client stops. FILE stores them in files below filePersistenceDirectory, so that a client with the same client identifier can complete them after a restart, when cleanStart is false (a clean start clears them on connect).

Enum values:

-   FILE
    
-   MEMORY
    





 | MEMORY | PahoMqtt5Persistence |
| **qos** (common) | The MQTT quality of service (QoS) level: 0 (at most once), 1 (at least once) or 2 (exactly once). The consumer subscribes to the topic with this QoS, which is the highest QoS with which the broker delivers messages to it. The producer publishes messages with this QoS, unless the CamelPahoMqtt5Qos header sets another one. | 2 | int |
| **receiveMaximum** (common) | The MQTT 5 Receive Maximum that the client sends when it connects: the most QoS 1 and QoS 2 messages that the broker sends to the client without having received their acknowledgement. QoS 0 messages are not limited. With manualAcksEnabled, the messages that are still being routed count against this limit. It must be between 1 and 65535, otherwise the start fails. | 65535 | int |
| **retained** (common) | Whether the producer publishes messages as retained messages: the broker keeps the last retained message of a topic and sends it to each client that subscribes to the topic later. The CamelPahoMqtt5Retained header overrides this option for a message. | false | boolean |
| **serverURIs** (common) | A comma-separated list of broker URIs (in the format of brokerUrl, without spaces) that the client connects to instead of brokerUrl. The client tries them in order and connects to the first one that accepts the connection; the connect fails when none does. Use it for brokers that share their session state (high availability; set cleanStart to false for durable subscriptions), or for independent brokers to try in turn (set cleanStart to true, as their state is not shared). |  | String |
| **sessionExpiryInterval** (common) | The MQTT 5 Session Expiry Interval in seconds that the client sends when it connects: how long the broker keeps the session (the subscriptions and the queued QoS 1 and QoS 2 messages) after the network connection closes. A negative value, the default, does not send it, and the broker then uses 0. 0 ends the session when the connection closes, and 4294967295 keeps it without expiry. A value above 4294967295 fails the connect. The broker can return a shorter interval. Set cleanStart to false to resume the session when the client connects again. | \-1 | long |
| **willMqttProperties** (common) | The MQTT 5 properties of the will message (an org.eclipse.paho.mqttv5.common.packet.MqttProperties), such as the Will Delay Interval, the Message Expiry Interval, the Content Type or user properties. They are sent with the will message when the client connects, so they apply only when willTopic and willPayload are set too. |  | MqttProperties |
| **willPayload** (common) | The payload of the will message (Last Will and Testament), as text that is converted to bytes with the default charset of the JVM. The will message is set only when willTopic is set too. |  | String |
| **willQos** (common) | The QoS level (0, 1 or 2) with which the broker publishes the will message. | 1 | int |
| **willRetained** (common) | Whether the broker publishes the will message as a retained message. | false | boolean |
| **willTopic** (common) | The topic of the will message (Last Will and Testament), which the broker publishes when the connection of the client ends without a normal DISCONNECT, for example when the network fails or the keep alive times out. It cannot contain wildcards. The will message is set only when willPayload is set too. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **manualAcksEnabled** (consumer) | Whether the consumer acknowledges each QoS 1 and QoS 2 message itself when the exchange completes, instead of the Paho client acknowledging it when the message callback returns. The Paho client holds back only the acknowledgement of a QoS 1 message; it completes the QoS 2 flow on its own. When the exchange of a QoS 1 message fails on a session that the broker keeps (cleanStart=false and a sessionExpiryInterval greater than 0), the consumer connects again so that the broker sends the message again (a client set by the client option is not connected again: the message stays unacknowledged until that client connects again). In all other cases the broker would not send it again, so the failed message is acknowledged. With a client set by the client option, the consumer does not switch that client to manual acknowledgements: set that on the client itself. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **client** (advanced) | A shared org.eclipse.paho.mqttv5.client.MqttClient, already connected, that the consumers and producers of all endpoints use instead of creating their own clients. Camel does not connect, disconnect or close this client, and does not apply the connection options to it, such as brokerUrl, clientId, persistence, keepAliveInterval, automaticReconnect, the will and the security options. |  | MqttClient |
| **customWebSocketHeaders** (advanced) | Extra HTTP headers that the client sends in the WebSocket opening handshake of ws:// and wss:// connections. Not used for tcp:// and ssl://. |  | Map |
| **executorServiceTimeout** (advanced) | **Deprecated** The time in seconds that the Paho client waits for its executor service to terminate when it shuts down. Deprecation note: Not used: the Paho MQTT 5 client does not read this option, so setting it has no effect. | 1 | int |
| **httpsHostnameVerificationEnabled** (security) | Whether the client verifies, in the TLS handshake of ssl:// and wss:// connections, that the certificate of the broker matches the host name of the broker URI, as HTTPS does. When false, the host name is verified only by sslHostnameVerifier, if that is set. | true | boolean |
| **password** (security) | The password for authentication with the MQTT broker. It is sent only when the userName option is set too. |  | String |
| **socketFactory** (security) | A custom javax.net.SocketFactory that the client uses to create its network sockets. For ssl:// and wss:// broker URIs it must be a javax.net.ssl.SSLSocketFactory, and the sslClientProps option is then not used. For tcp:// and ws:// it must not be an SSLSocketFactory. A factory of the wrong type fails the connect. |  | SocketFactory |
| **sslClientProps** (security) | The TLS settings for ssl:// and wss:// connections, as Paho SSL properties from which the client creates its SSLSocketFactory. Not used when the socketFactory option is set. The keys are com.ibm.ssl.protocol (TLS when not set), com.ibm.ssl.contextProvider, com.ibm.ssl.keyStore, com.ibm.ssl.keyStorePassword, com.ibm.ssl.keyStoreType, com.ibm.ssl.keyStoreProvider, com.ibm.ssl.keyManager, com.ibm.ssl.trustStore, com.ibm.ssl.trustStorePassword, com.ibm.ssl.trustStoreType, com.ibm.ssl.trustStoreProvider, com.ibm.ssl.trustManager, com.ibm.ssl.enabledCipherSuites (a comma-separated list) and com.ibm.ssl.clientAuthentication. Any other key fails the connect. A key store or trust store that is not set falls back to the javax.net.ssl system properties of the JVM. |  | Properties |
| **sslHostnameVerifier** (security) | A custom javax.net.ssl.HostnameVerifier for ssl:// and wss:// connections. After the TLS handshake the client calls it with the host name of the broker URI, and closes the connection with an SSLPeerUnverifiedException when it returns false. It is called also when httpsHostnameVerificationEnabled is true, in addition to that check. |  | HostnameVerifier |
| **userName** (security) | The user name for authentication with the MQTT broker. |  | String |

## Message Headers

The Paho MQTT 5 component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelMqttTopic** (consumer) Constant: [`MQTT_TOPIC`](https://javadoc.io/doc/org.apache.camel/camel-paho-mqtt5/latest/org/apache/camel/component/paho/mqtt5/PahoMqtt5Constants.html#MQTT_TOPIC) | The name of the topic that the message was published to (with a wildcard or shared subscription, the topic of the message, not the topic filter). |  | String |
| **CamelMqttQoS** (consumer) Constant: [`MQTT_QOS`](https://javadoc.io/doc/org.apache.camel/camel-paho-mqtt5/latest/org/apache/camel/component/paho/mqtt5/PahoMqtt5Constants.html#MQTT_QOS) | The QoS level (0, 1 or 2) with which the broker delivered the message: the lower of the QoS of the publisher and the QoS of the subscription. |  | Integer |
| **CamelPahoMqtt5Qos** (producer) Constant: [`CAMEL_PAHO_MSG_QOS`](https://javadoc.io/doc/org.apache.camel/camel-paho-mqtt5/latest/org/apache/camel/component/paho/mqtt5/PahoMqtt5Constants.html#CAMEL_PAHO_MSG_QOS) | The QoS level (0, 1 or 2) to publish the message with, instead of the qos option. |  | Integer |
| **CamelPahoMqtt5Retained** (producer) Constant: [`CAMEL_PAHO_MSG_RETAINED`](https://javadoc.io/doc/org.apache.camel/camel-paho-mqtt5/latest/org/apache/camel/component/paho/mqtt5/PahoMqtt5Constants.html#CAMEL_PAHO_MSG_RETAINED) | Whether to publish the message as a retained message, instead of the retained option. |  | Boolean |
| **CamelPahoMqtt5OverrideTopic** (producer) Constant: [`CAMEL_PAHO_OVERRIDE_TOPIC`](https://javadoc.io/doc/org.apache.camel/camel-paho-mqtt5/latest/org/apache/camel/component/paho/mqtt5/PahoMqtt5Constants.html#CAMEL_PAHO_OVERRIDE_TOPIC) | The topic to publish the message to, instead of the topic of the endpoint. |  | String |
| **CamelPahoMqtt5MsgProperties** (common) Constant: [`CAMEL_PAHO_MSG_PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-paho-mqtt5/latest/org/apache/camel/component/paho/mqtt5/PahoMqtt5Constants.html#CAMEL_PAHO_MSG_PROPERTIES) | Consumer: The properties set on the incoming message. Producer: The publish properties (not the topic alias, which the client assigns) copied into each published message. |  | MqttProperties |

## Message Body

The message body at each side of the Paho MQTT 5 component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` (`byte[]`) | The payload of the MQTT message. |
| **Producer input** | `text`, `bytes`, `stream` or `file` | What converts to a byte array: text, bytes, a stream or a file, sent as the payload. A Map, a POJO or no body fails: marshal it first. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the Paho MQTT 5 component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `PahoMqtt5World`
Fake: FakeMqtt: an MQTT 5 broker with the session of the client id (Clean Start, Session Expiry, Receive Maximum, resend on reconnect) and a Paho MqttClient subclass on it, given to the consumer by a test component

Tests: `PahoMqtt5ConsumerDstTest`

 | 

**Covers:**

-   QoS 0, 1 and 2 with automatic or manual acknowledgements (manualAcksEnabled)
    
-   a session that the broker keeps (cleanStart=false, sessionExpiryInterval) or not
    
-   the automatic reconnect of Paho and the subscription made again
    
-   the reconnect of the consumer after a failed message, and Receive Maximum
    
-   route stop and start, with messages queued for a kept session
    

**Faults:**

-   the broker closes the connection
    
-   the broker cannot be reached
    
-   the connection is lost during a subscribe
    
-   the broker answers slowly
    
-   processing fails
    
-   processing is slow
    

**Invariants:**

-   the consumer uses the client as Paho allows
    
-   a message is acknowledged only after its exchange completed, or failed for good
    
-   the client drops no message
    
-   every message is routed once the faults cleared
    
-   the stopped consumer disconnects and closes its client
    





 | [CAMEL-25793](https://issues.apache.org/jira/browse/CAMEL-25793)

[CAMEL-25944](https://issues.apache.org/jira/browse/CAMEL-25944)

[CAMEL-27041](https://issues.apache.org/jira/browse/CAMEL-27041)

[CAMEL-27043](https://issues.apache.org/jira/browse/CAMEL-27043)

 |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.md#_running_the_tests) and [Writing a fake world](others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).