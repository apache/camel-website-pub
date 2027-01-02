# Tahu Host Application

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Receive the values of machines and sensors with [Sparkplug B](https://sparkplug.eclipse.org/), a standard for MQTT in industry. To send values, use [Tahu Edge](tahu-edge-component.md).

-   **Category**: Messaging, IoT, Monitoring
-   **Use it as**: Consumer only (`from`)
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

This writes the temperature of each sensor to the log. Start it together with the example of [Tahu Edge](tahu-edge-component.md#_example):

**Java**

```java
from("tahu-host:Office")
    .filter(simple("${header.CamelTahuMessageType} == 'DDATA'"
        + " && ${header[CamelTahuMetric.temperature]} != null"))
        .log("${header.CamelTahuEdgeNodeDescriptor} has"
            + " ${header[CamelTahuMetric.temperature].value} degrees")
    .end();
```

**XML**

```xml
<route>
  <from uri="tahu-host:Office"/>
  <filter>
    <simple>${header.CamelTahuMessageType} == 'DDATA' &amp;&amp; ${header[CamelTahuMetric.temperature]} != null</simple>
    <log message="${header.CamelTahuEdgeNodeDescriptor} has ${header[CamelTahuMetric.temperature].value} degrees"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: tahu-host:Office
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.CamelTahuMessageType} == 'DDATA' && ${header[CamelTahuMetric.temperature]} != null"
            steps:
              - log:
                  message: "${header.CamelTahuEdgeNodeDescriptor} has ${header[CamelTahuMetric.temperature].value} degrees"
```

```properties
camel.component.tahu-host.servers = Plant:tcp://localhost:1883
```

It writes `Hall1/Press1/D1 has 23.4 degrees`.

-   `Office` is a name that you choose for this application
    
-   You get the values of all machines of the broker. `CamelTahuEdgeNodeDescriptor` says which one it is
    
-   A value is an object with the value, the type and the time. So take `.value`
    

## What You Receive

Each message of Sparkplug comes as one message in your route. The header `CamelTahuMessageType` says what it is:

  
| Machine | Device | What it means |
| --- | --- | --- |
| `NBIRTH` | `DBIRTH` | It is there now, with a first value for all its metrics |
| `NDATA` | `DDATA` | New values |
| `NDEATH` | `DDEATH` | It is gone |
> **Caution**
> You get each value a second time, in a message of its own and without the header `CamelTahuMessageType`. So always look at this header, as in the example.

When a machine is gone, its last values come once more in this way, and are marked as old.

## Connect and Log In

```properties
camel.component.tahu-host.servers = Plant:ssl://mqtt.example.com:8883
camel.component.tahu-host.username = office
camel.component.tahu-host.password = {{env:MQTT_PASSWORD}}
```

See [Tahu Edge](tahu-edge-component.md#_connect_and_log_in) for the details.

## The exact rules

The rest of the page is for looking up.

## One Host Application consumer per JVM

Define only one `tahu-host` route in a JVM, also across CamelContexts, and including routes that are not started (`autoStartup=false`): their consumer is created when the route is set up. Eclipse Tahu hands the Sparkplug messages of every Host Application in the JVM to one shared `SequenceReorderManager`, which gives them to the Host Application created last. With two consumers, all the Sparkplug messages the two receive go to the consumer created last, and the other one gets none of them.

A route that is restarted, reloaded, or removed and added again is fine: its new consumer is the one created last.

## URI format

```
tahu-host:hostId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (12) | [Message Headers](#_generated_headers) (6) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Tahu Host Application endpoint is configured using URI syntax:

```
tahu-host:hostId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **hostId** (consumer) | **Required** The Sparkplug host ID of the Host Application. An Edge Node that has this ID in its primaryHostId option waits for this Host Application to be online. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **checkClientIdLength** (common) | Whether to fail when an MQTT client ID is longer than 23 characters, the limit of MQTT 3.1.1. A generated client ID is always shorter. | false | boolean |
| **clientId** (common) | The MQTT client ID for each server whose definition in the servers option has no client ID. If neither is set, a random client ID that starts with Camel is generated for the server. |  | String |
| **keepAliveTimeout** (common) | MQTT connection keep alive timeout, in seconds. | 30 | int |
| **servers** (common) | **Required** The MQTT servers, as a comma-separated list of definitions with the syntax name:\[clientId:\](tcp|ssl)://host\[:port\], for example Mqtt:tcp://localhost:1883. The clientId of a definition replaces the clientId option for that server. A tahu-edge Device endpoint does not use it, as its Edge Node endpoint connects to the servers. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **password** (security) | Password for MQTT server authentication. |  | String |
| **sslContextParameters** (security) | Not supported: Eclipse Tahu creates its MQTT clients without these TLS settings, so the endpoint fails to start when this option is set. An ssl:// server is checked with the default trust store of the JVM, which the javax.net.ssl.\* system properties configure. |  | SSLContextParameters |
| **username** (security) | Username for MQTT server authentication. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.tahu-host.`

All 12 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **checkClientIdLength** (common) | Whether to fail when an MQTT client ID is longer than 23 characters, the limit of MQTT 3.1.1. A generated client ID is always shorter. | false | boolean |
| **clientId** (common) | The MQTT client ID for each server whose definition in the servers option has no client ID. If neither is set, a random client ID that starts with Camel is generated for the server. |  | String |
| **keepAliveTimeout** (common) | MQTT connection keep alive timeout, in seconds. | 30 | int |
| **rebirthDebounceDelay** (common) | The time in milliseconds after a birth or rebirth during which the Edge Node ignores further rebirth requests. Used by an Edge Node endpoint of tahu-edge only. | 5000 | long |
| **servers** (common) | **Required** The MQTT servers, as a comma-separated list of definitions with the syntax name:\[clientId:\](tcp|ssl)://host\[:port\], for example Mqtt:tcp://localhost:1883. The clientId of a definition replaces the clientId option for that server. A tahu-edge Device endpoint does not use it, as its Edge Node endpoint connects to the servers. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **configuration** (advanced) | The shared configuration of the endpoints. Each endpoint gets a copy of it, which the options of the endpoint then change. |  | TahuConfiguration |
| **password** (security) | Password for MQTT server authentication. |  | String |
| **sslContextParameters** (security) | Not supported: Eclipse Tahu creates its MQTT clients without these TLS settings, so the endpoint fails to start when this option is set. An ssl:// server is checked with the default trust store of the JVM, which the javax.net.ssl.\* system properties configure. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Not supported: when true and a global SSLContextParameters is configured, the endpoints fail to start, as Eclipse Tahu creates its MQTT clients without these TLS settings. An ssl:// server is checked with the default trust store of the JVM, which the javax.net.ssl.\* system properties configure. | false | boolean |
| **username** (security) | Username for MQTT server authentication. |  | String |

## Message Headers

The Tahu Host Application component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelTahuMetric.** (consumer) Constant: [`METRIC_HEADER_PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#METRIC_HEADER_PREFIX) | The prefix of the headers that hold the metrics: the header CamelTahuMetric.temperature holds the metric named temperature. The consumer sets one header per metric of the payload, with the Tahu Metric as value. The producer makes a metric of each such header: a Metric value is used as it is, and another value becomes a metric of the data type that matches its Java type. |  | Object |
| **CamelTahuMessageType** (consumer) Constant: [`MESSAGE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#MESSAGE_TYPE) | 
The Sparkplug message type. The consumer sets it on the exchange of each message, but not on the exchange of a single metric. The producer sets it to NDATA for an Edge Node and to DDATA for a Device.

Enum values:

-   NBIRTH
    
-   NDATA
    
-   NDEATH
    
-   DBIRTH
    
-   DDATA
    
-   DDEATH
    





 |  | String |
| **CamelTahuEdgeNodeDescriptor** (consumer) Constant: [`EDGE_NODE_DESCRIPTOR`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#EDGE_NODE_DESCRIPTOR) | The Edge Node or Device of the message or metric, as groupId/edgeNode or groupId/edgeNode/deviceId. The consumer sets it as a String, and the producer sets the Tahu EdgeNodeDescriptor of the endpoint, a DeviceDescriptor for a Device. |  | String |
| **CamelTahuMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#MESSAGE_TIMESTAMP) | The timestamp of the Sparkplug payload. The consumer sets it in milliseconds since the epoch, and the producer sets the java.util.Date of the payload it publishes. |  | Long |
| **CamelTahuMessageUUID** (consumer) Constant: [`MESSAGE_UUID`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#MESSAGE_UUID) | The UUID of the Sparkplug payload. The consumer sets it when the payload has a valid UUID. The producer uses it as the UUID of a payload that it makes from the message, and sets it to the UUID of the payload it publishes, as a String. |  | UUID |
| **CamelTahuMessageSequenceNumber** (consumer) Constant: [`MESSAGE_SEQUENCE_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-tahu/latest/org/apache/camel/component/tahu/TahuConstants.html#MESSAGE_SEQUENCE_NUMBER) | The sequence number of the Sparkplug payload. The consumer sets it when the payload has one, and the producer only when the payload to publish already has one. |  | Long |

## Message Body

The message body at each side of the Tahu Host Application component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `null` or `bytes` | The body of the Sparkplug payload as a byte array when it has one, else no body, as for most messages and for the exchange of each metric. The metrics are the CamelTahuMetric.<name> headers, each a Tahu Metric. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).