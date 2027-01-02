# Tahu Edge Node / Device

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send the values of machines and sensors with [Sparkplug B](https://sparkplug.eclipse.org/), a standard for MQTT in industry. Plain MQTT only carries bytes. With Sparkplug, each value has a name and a type, and everybody knows which machines are there and which are gone.

To receive the values, use [Tahu Host](tahu-host-component.md).

-   **Category**: Messaging, IoT, Monitoring
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.8
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/tahu.md)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run hive-mq sparkplug` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-tahu</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-tahu-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-tahu` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

A machine with the name `Press1` has a sensor `D1`, and sends its temperature every five seconds:

**Java**

```java
from("timer:connect?delay=-1&repeatCount=1")
    .to("tahu-edge:Hall1/Press1?deviceIds=D1"
        + "&metricDataTypePayloadMap=#machineMetrics");

from("timer:report?period=5000")
    .setHeader("CamelTahuMetric.temperature")
        .groovy("20 + Math.random() * 5d")
    .to("tahu-edge:Hall1/Press1/D1?metricDataTypePayloadMap=#sensorMetrics");
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:connect?delay=-1&amp;repeatCount=1"/>
    <to uri="tahu-edge:Hall1/Press1?deviceIds=D1&amp;
             metricDataTypePayloadMap=#machineMetrics"/>
  </route>
  <route>
    <from uri="timer:report?period=5000"/>
    <setHeader name="CamelTahuMetric.temperature">
      <groovy>20 + Math.random() * 5d</groovy>
    </setHeader>
    <to uri="tahu-edge:Hall1/Press1/D1?metricDataTypePayloadMap=#sensorMetrics"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:connect
      parameters:
        delay: -1
        repeatCount: 1
      steps:
        - to:
            uri: tahu-edge:Hall1/Press1
            parameters:
              deviceIds: D1
              metricDataTypePayloadMap: "#machineMetrics"

- route:
    from:
      uri: timer:report
      parameters:
        period: 5000
      steps:
        - setHeader:
            name: CamelTahuMetric.temperature
            expression:
              groovy:
                expression: "20 + Math.random() * 5d"
        - to:
            uri: tahu-edge:Hall1/Press1/D1
            parameters:
              metricDataTypePayloadMap: "#sensorMetrics"
```

```properties
camel.component.tahu-edge.servers = Plant:tcp://localhost:1883
```

```bash
camel infra run mosquitto
```

Sparkplug wants to know all values and their types before the first one comes. A small class has them:

_Java-only: the names and types of the values_

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.Configuration;
import org.eclipse.tahu.message.model.Metric;
import org.eclipse.tahu.message.model.MetricDataType;
import org.eclipse.tahu.message.model.SparkplugBPayloadMap;

@Configuration
public class Metrics {

    @BindToRegistry
    public SparkplugBPayloadMap machineMetrics() throws Exception {
        return metric("uptime", MetricDataType.Int64, 0L);
    }

    @BindToRegistry
    public SparkplugBPayloadMap sensorMetrics() throws Exception {
        return metric("temperature", MetricDataType.Double, 0.0);
    }

    private static SparkplugBPayloadMap metric(
            String name, MetricDataType type, Object value) throws Exception {
        return new SparkplugBPayloadMap.SparkplugBPayloadMapBuilder()
                .addMetric(new Metric.MetricBuilder(name, type, value).createMetric())
                .createPayload();
    }
}
```

 
| Word | What it means |
| --- | --- |
| Group | A name for machines that belong together, here `Hall1` |
| Edge Node | What connects to the broker, here `Press1` |
| Device | Something that is connected to the Edge Node, here the sensor `D1` |
| Metric | A value with a name, a type and a time, here `temperature` |

-   The first route makes the connection. Its `deviceIds` must name all devices, with a comma between them. It comes first, as a device cannot send before its Edge Node has started
    
-   Each header that begins with `CamelTahuMetric.` is a value to send
    
-   A machine without devices sends with `tahu-edge:Hall1/Press1` only
    
-   With the Camel CLI, add `--dep=camel:tahu`, as the class `Metrics` uses Tahu
    

## Connect and Log In

```properties
camel.component.tahu-edge.servers = Plant:ssl://mqtt.example.com:8883
camel.component.tahu-edge.username = press1
camel.component.tahu-edge.password = {{env:MQTT_PASSWORD}}
```

-   `Plant` is a name that you choose for this broker. For several brokers, write them with a comma between them
    
-   `ssl` turns TLS on. The client only trusts the certificates that Java knows. For your own authority, start Java with `-Djavax.net.ssl.trustStore`. The option `sslContextParameters` does not work with this component
    
-   Without a `clientId`, each connection gets a name by chance
    

## Wait for the Receiver

With `primaryHostId=Office`, the machine only sends while the host application `Office` is connected, such as a route with `tahu-host:Office`. Without it, it sends always.

Your route does not fail while the host is away. When the host comes back, it gets only the newest value of each metric, and not the ones in between.

## What Is Sent

A message body that is a Tahu `SparkplugBPayload` is published as it is. For any other body the producer makes the payload from the message: each `CamelTahuMetric.<name>` header is a metric (a header whose value is a Tahu `Metric` is added as it is), and the body, converted to bytes, is the body of the payload. A text or a byte array body is therefore the body of the published payload, and a message without a body gives a payload without body. A body that does not convert to bytes fails the exchange with an `InvalidPayloadException`.

## The exact rules

The rest of the page is for looking up.

## Edge Node Endpoint Configuration

Sparkplug Edge Nodes are identified by a unique combination of Group ID and Edge Node ID, the Edge Node Descriptor. These two elements form the path of an Edge Node Endpoint URI. All other Edge Node Endpoint configuration properties use query string variables or are set via Endpoint property setters.

If an Edge Node is tied to a particular Host Application, the `primaryHostId` query string variable can be set to enable the required Sparkplug behavior.

Metric aliasing is handled automatically by the Eclipse Tahu library and enabled with the `useAliases` query string variable.

### Birth/Death Sequence Numbers

The Sparkplug specification requires careful handling of NBIRTH/NDEATH sequence numbers for Host Applications to correlate Edge Nodes' session behavior with the metrics the Host Application receives.

By default, each Edge Node Endpoint writes a local file to store the next sequence number that Edge Node should use when publishing its NBIRTH message and setting its NDEATH MQTT Will Message when establishing an MQTT Server connection. The local path for this file can be set using the `bdSeqNumPath` query string variable.

Should another Sparkplug spec-compliant Eclipse Tahu `BdSeqManager` instance be required, use the `bdSeqManager` Endpoint property setter method.

### One Tahu Client per Edge Node

The producers of the same Edge Node (the same Group ID and Edge Node ID) share one Tahu client, which holds the MQTT connection of the Edge Node. The client is shared by all CamelContexts of the JVM, not only by the routes of one CamelContext.

The Edge Node Producer that starts first creates the client from the options of its endpoint: the MQTT server connection options (`servers`, `clientId`, `username`, `password`, `keepAliveTimeout`, `rebirthDebounceDelay`) and the Sparkplug options `primaryHostId`, `deviceIds`, `useAliases`, `bdSeqManager` and `bdSeqNumPath`. Another Edge Node Endpoint with the same path but other values of these options uses this client as it is, so its own values of these options are not used. Configure them on one Edge Node Endpoint per Edge Node.

## Device Endpoint Configuration

Sparkplug Devices are identified by a unique combination of the Edge Node Descriptor to which the Device is connected and the Device’s Device ID. These three elements form the path of a Device Endpoint URI. Since any Sparkplug Device is associated with exactly one Edge Node, an MQTT Server connection and its associated Sparkplug behavior is managed per Edge Node, not per Device. This means all Device Endpoint configuration must be completed prior to starting the Edge Node Producer for a given Device Endpoint.

Device Endpoints inherit all MQTT Server connection information from their associated Edge Node Endpoint. Setting Component- or Endpoint-level configuration values on Device Components or Endpoints is unnecessary and should be avoided.

A Device Producer publishes through the client of its Edge Node Producer and never creates one, so sending to a Device Endpoint while no producer of its Edge Node Endpoint is started fails the exchange with an `IllegalStateException`.

## Edge Node and Device Endpoint Interaction

Sparkplug Edge Nodes are not required to have a Device hierarchy and physical devices may be represented directly as Edge Nodes—​this decision is left to Sparkplug application developers.

However if an Edge Node will be reporting Device-level metrics in addition to Edge Node-level metrics, the Edge Node Endpoint is required to have a `deviceIds` list configured to publish correct NBIRTH and DBIRTH payloads required by the Sparkplug specification.

Additionally, a Tahu `SparkplugBPayloadMap` instance is required to be set on each Edge Node and Device Endpoint to populate the NBIRTH/DBIRTH message with the required Sparkplug Metric names and data types. This is accomplished using the `metricDataTypePayloadMap` Endpoint property setter method.

These requirements allow Sparkplug 3.0.0 compliant behavior.

## URI format

```
tahu-edge:groupId/edgeNode[/deviceId][?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (12) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Tahu Edge Node / Device endpoint is configured using URI syntax:

```
tahu-edge:groupId/edgeNode
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **groupId** (producer) | **Required** The Sparkplug group ID of the Edge Node. |  | String |
| **edgeNode** (producer) | **Required** The Sparkplug Edge Node ID. With the groupId, it identifies the Edge Node. |  | String |
| **deviceId** (producer) | The Sparkplug device ID of a Device of the Edge Node. With it, the endpoint is a Device endpoint; without it, an Edge Node endpoint. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **checkClientIdLength** (common) | Whether to fail when an MQTT client ID is longer than 23 characters, the limit of MQTT 3.1.1. A generated client ID is always shorter. | false | boolean |
| **clientId** (common) | The MQTT client ID for each server whose definition in the servers option has no client ID. If neither is set, a random client ID that starts with Camel is generated for the server. |  | String |
| **keepAliveTimeout** (common) | MQTT connection keep alive timeout, in seconds. | 30 | int |
| **rebirthDebounceDelay** (common) | The time in milliseconds after a birth or rebirth during which the Edge Node ignores further rebirth requests. Used by an Edge Node endpoint of tahu-edge only. | 5000 | long |
| **servers** (common) | **Required** The MQTT servers, as a comma-separated list of definitions with the syntax name:\[clientId:\](tcp|ssl)://host\[:port\], for example Mqtt:tcp://localhost:1883. The clientId of a definition replaces the clientId option for that server. A tahu-edge Device endpoint does not use it, as its Edge Node endpoint connects to the servers. |  | String |
| **deviceIds** (producer) | The device IDs of the Devices of the Edge Node, as a comma-separated list. Used by an Edge Node endpoint only. |  | String |
| **metricDataTypePayloadMap** (producer) | **Required** The Tahu SparkplugBPayloadMap with every metric of the Edge Node or Device: its name, data type and initial value. The NBIRTH or DBIRTH message has these metrics, and the producer updates their values with each payload it publishes, so a later birth message has the last values. |  | SparkplugBPayloadMap |
| **primaryHostId** (producer) | The host ID of the primary Host Application of the Edge Node. If set, the Edge Node waits for the STATE message that says this Host Application is online before it publishes its birth messages, and disconnects from a server when it goes offline. Used by an Edge Node endpoint only. |  | String |
| **bdSeqManager** (producer (advanced)) | The org.eclipse.tahu.message.BdSeqManager that keeps the birth-death sequence number (bdSeq) of the Edge Node from one MQTT session to the next. If not set, a CamelBdSeqManager keeps it in a file below the bdSeqNumPath directory. Used by an Edge Node endpoint only. Default value notice: Uses org.apache.camel.component.tahu.handlers.CamelBdSeqManager, which keeps the number in a file below the bdSeqNumPath directory. |  | BdSeqManager |
| **bdSeqNumPath** (producer (advanced)) | The directory in which the default bdSeqManager keeps the next birth-death sequence number of the Edge Node, in the file groupId/edgeNode-bdSeqNum below it, named after the IDs of the Edge Node. The process must be able to write to it. Not used when the bdSeqManager option is set. | ${sys:java.io.tmpdir}/CamelTahuTemp | String |
| **headerFilterStrategy** (producer (advanced)) | To use a custom HeaderFilterStrategy to filter the headers of the message that the producer makes the payload of: a header for which the strategy returns true (applyFilterToCamelHeaders) does not become a metric. Not used when the body is a SparkplugBPayload. Default value notice: Without it no header is filtered: each header whose name starts with "CamelTahuMetric.", or whose value is a Tahu Metric, becomes a metric. |  | HeaderFilterStrategy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **useAliases** (producer (advanced)) | Whether to use metric aliases: Tahu gives each metric a generated alias in the birth messages, and the data messages carry the alias instead of the name. Used by an Edge Node endpoint only. | false | boolean |
| **password** (security) | Password for MQTT server authentication. |  | String |
| **sslContextParameters** (security) | Not supported: Eclipse Tahu creates its MQTT clients without these TLS settings, so the endpoint fails to start when this option is set. An ssl:// server is checked with the default trust store of the JVM, which the javax.net.ssl.\* system properties configure. |  | SSLContextParameters |
| **username** (security) | Username for MQTT server authentication. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.tahu-edge.`

All 12 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **checkClientIdLength** (common) | Whether to fail when an MQTT client ID is longer than 23 characters, the limit of MQTT 3.1.1. A generated client ID is always shorter. | false | boolean |
| **clientId** (common) | The MQTT client ID for each server whose definition in the servers option has no client ID. If neither is set, a random client ID that starts with Camel is generated for the server. |  | String |
| **keepAliveTimeout** (common) | MQTT connection keep alive timeout, in seconds. | 30 | int |
| **rebirthDebounceDelay** (common) | The time in milliseconds after a birth or rebirth during which the Edge Node ignores further rebirth requests. Used by an Edge Node endpoint of tahu-edge only. | 5000 | long |
| **servers** (common) | **Required** The MQTT servers, as a comma-separated list of definitions with the syntax name:\[clientId:\](tcp|ssl)://host\[:port\], for example Mqtt:tcp://localhost:1883. The clientId of a definition replaces the clientId option for that server. A tahu-edge Device endpoint does not use it, as its Edge Node endpoint connects to the servers. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **configuration** (advanced) | The shared configuration of the endpoints. Each endpoint gets a copy of it, which the options of the endpoint then change. |  | TahuConfiguration |
| **password** (security) | Password for MQTT server authentication. |  | String |
| **sslContextParameters** (security) | Not supported: Eclipse Tahu creates its MQTT clients without these TLS settings, so the endpoint fails to start when this option is set. An ssl:// server is checked with the default trust store of the JVM, which the javax.net.ssl.\* system properties configure. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Not supported: when true and a global SSLContextParameters is configured, the endpoints fail to start, as Eclipse Tahu creates its MQTT clients without these TLS settings. An ssl:// server is checked with the default trust store of the JVM, which the javax.net.ssl.\* system properties configure. | false | boolean |
| **username** (security) | Username for MQTT server authentication. |  | String |

## Message Headers

The Tahu Edge Node / Device component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelTahuMetric.** (producer) Constant: [`METRIC_HEADER_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#METRIC_HEADER_PREFIX) | The prefix of the headers that hold the metrics: the header CamelTahuMetric.temperature holds the metric named temperature. The consumer sets one header per metric of the payload, with the Tahu Metric as value. The producer makes a metric of each such header: a Metric value is used as it is, and another value becomes a metric of the data type that matches its Java type. |  | Object |
| **CamelTahuMessageType** (producer) Constant: [`MESSAGE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#MESSAGE_TYPE) | 
The Sparkplug message type. The consumer sets it on the exchange of each message, but not on the exchange of a single metric. The producer sets it to NDATA for an Edge Node and to DDATA for a Device.

Enum values:

-   NBIRTH
    
-   NDATA
    
-   NDEATH
    
-   DBIRTH
    
-   DDATA
    
-   DDEATH
    





 |  | String |
| **CamelTahuEdgeNodeDescriptor** (producer) Constant: [`EDGE_NODE_DESCRIPTOR`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#EDGE_NODE_DESCRIPTOR) | The Edge Node or Device of the message or metric, as groupId/edgeNode or groupId/edgeNode/deviceId. The consumer sets it as a String, and the producer sets the Tahu EdgeNodeDescriptor of the endpoint, a DeviceDescriptor for a Device. |  | String |
| **CamelTahuMessageTimestamp** (producer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#MESSAGE_TIMESTAMP) | The timestamp of the Sparkplug payload. The consumer sets it in milliseconds since the epoch, and the producer sets the java.util.Date of the payload it publishes. |  | Long |
| **CamelTahuMessageUUID** (producer) Constant: [`MESSAGE_UUID`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#MESSAGE_UUID) | The UUID of the Sparkplug payload. The consumer sets it when the payload has a valid UUID. The producer uses it as the UUID of a payload that it makes from the message, and sets it to the UUID of the payload it publishes, as a String. |  | UUID |
| **CamelTahuMessageSequenceNumber** (producer) Constant: [`MESSAGE_SEQUENCE_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#MESSAGE_SEQUENCE_NUMBER) | The sequence number of the Sparkplug payload. The consumer sets it when the payload has one, and the producer only when the payload to publish already has one. |  | Long |
| **CamelMessageTimestamp** (producer) Constant: [`CAMEL_MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#CAMEL_MESSAGE_TIMESTAMP) | The time in millis since the epoch to use as the timestamp of the payload that the producer makes from the message, and of the metrics it makes from header values that are not a Tahu Metric. Without it, the time the exchange was created is used. |  | Long |

## Message Body

The message body at each side of the Tahu Edge Node / Device component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `pojo`, `text`, `bytes` or `null` | A Tahu SparkplugBPayload with the metrics to publish. For any other body the metrics are made from the CamelTahuMetric.<name> headers, and the body, converted to bytes, is the body of the payload (no body gives a payload without body). A body that does not convert to bytes fails. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).