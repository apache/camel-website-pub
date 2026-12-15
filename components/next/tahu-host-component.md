# Tahu Host Application

**Since Camel 4.8**

**Only consumer is supported**

## URI format

Host Application endpoints, where `hostId` is the Sparkplug Host Application ID

tahu-host://hostId?options

Example: Host Application Consumer for Host App 'BasicHostApp' using MQTT Client ID 'HostClient1'

tahu-host:BasicHostApp?clientId=HostClient1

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

The Tahu Host Application component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **checkClientIdLength** (common) | Whether to fail when an MQTT client ID is longer than 23 characters, the limit of MQTT 3.1.1. A generated client ID is always shorter. | false | boolean |
| **clientId** (common) | **Required** The MQTT client ID for each server whose definition in the servers option has no client ID. If neither is set, a random client ID that starts with Camel is generated for the server. |  | String |
| **keepAliveTimeout** (common) | MQTT connection keep alive timeout, in seconds. | 30 | int |
| **rebirthDebounceDelay** (common) | The time in milliseconds after a birth or rebirth during which the Edge Node ignores further rebirth requests. Only an Edge Node endpoint of tahu-edge uses it, tahu-host does not. | 5000 | long |
| **servers** (common) | **Required** The MQTT servers, as a comma-separated list of definitions with the syntax name:\[clientId:\](tcp|ssl)://host\[:port\], for example Mqtt:tcp://localhost:1883. The clientId of a definition replaces the clientId option for that server. A tahu-edge Device endpoint does not use it, as its Edge Node endpoint connects to the servers. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **configuration** (advanced) | The shared configuration of the endpoints. Each endpoint gets a copy of it, which the options of the endpoint then change. |  | TahuConfiguration |
| **password** (security) | Password for MQTT server authentication. |  | String |
| **sslContextParameters** (security) | Not supported: Eclipse Tahu creates its MQTT clients without these TLS settings, so the endpoint fails to start when this option is set. An ssl:// server is checked with the default trust store of the JVM, which the javax.net.ssl.\* system properties configure. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Not supported: when true and a global SSLContextParameters is configured, the endpoints fail to start, as Eclipse Tahu creates its MQTT clients without these TLS settings. An ssl:// server is checked with the default trust store of the JVM, which the javax.net.ssl.\* system properties configure. | false | boolean |
| **username** (security) | Username for MQTT server authentication. |  | String |

## Endpoint Options

The Tahu Host Application endpoint is configured using URI syntax:

tahu-host:hostId

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **hostId** (consumer) | **Required** The Sparkplug host ID of the Host Application. An Edge Node that has this ID in its primaryHostId option waits for this Host Application to be online. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **checkClientIdLength** (common) | Whether to fail when an MQTT client ID is longer than 23 characters, the limit of MQTT 3.1.1. A generated client ID is always shorter. | false | boolean |
| **clientId** (common) | **Required** The MQTT client ID for each server whose definition in the servers option has no client ID. If neither is set, a random client ID that starts with Camel is generated for the server. |  | String |
| **keepAliveTimeout** (common) | MQTT connection keep alive timeout, in seconds. | 30 | int |
| **rebirthDebounceDelay** (common) | The time in milliseconds after a birth or rebirth during which the Edge Node ignores further rebirth requests. Only an Edge Node endpoint of tahu-edge uses it, tahu-host does not. | 5000 | long |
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

## Usage

A Host Application consumer receives the Sparkplug messages of the Edge Nodes and Devices, and gives one exchange for each message, with the `CamelTahuMessageType` header. Each metric of a message is a header named `CamelTahuMetric.` followed by the name of the metric, and its value is a Tahu `Metric`.

In addition, the consumer gives an exchange for each metric: each metric of a birth or data message, and each metric that turns stale when its Edge Node or Device dies. Such an exchange has the `CamelTahuEdgeNodeDescriptor` header and the header of its metric, but no `CamelTahuMessageType` header.

The following route logs the temperature of the device in the [Tahu Edge](tahu-edge-component.md) example, once for each data message:

```yaml
- route:
    from:
      uri: tahu-host:BasicHostApp
      parameters:
        clientId: HostClient1
        servers: "Mqtt:tcp://localhost:1883"
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.CamelTahuMessageType} == 'DDATA' && ${header[CamelTahuMetric.temperature]} != null"
            steps:
              - log:
                  message: "Temperature: ${header[CamelTahuMetric.temperature].value}"
```

### One Host Application consumer per JVM

Define only one `tahu-host` route in a JVM, also across CamelContexts, and including routes that are not started (`autoStartup=false`): their consumer is created when the route is set up. Eclipse Tahu hands the Sparkplug messages of every Host Application in the JVM to one shared `SequenceReorderManager`, which gives them to the Host Application created last. With two consumers, all the Sparkplug messages the two receive go to the consumer created last, and the other one gets none of them.

A route that is restarted, reloaded, or removed and added again is fine: its new consumer is the one created last.