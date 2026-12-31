# Azure IoT Hub

The Azure IoT Hub component provides the capability to send device-to-cloud telemetry and to update device-twin reported properties on [Azure IoT Hub](https://azure.microsoft.com/services/iot-hub/), using the Azure IoT device SDK. Device connections are pooled and reused per connection string: a message only gets a pooled connection that was opened with the same connection string, including its key, so connection strings of the same device with different keys get their own connections.

**Prerequisites**

You must have a valid Microsoft Azure IoT Hub and a per-device connection string. More information is available at the [Azure IoT Hub Documentation](https://learn.microsoft.com/azure/iot-hub/).

-   **Category**: Cloud, IoT, Messaging
-   **Use it as**: Producer only (`to`)
-   **Status**: Preview, since Camel 4.24
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/azure-iothub.md)
-   **Secrets**: [`connectionString`](#_endpoint_query_option_connectionString)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-iothub</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-iothub-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-azure-iothub` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```none
azure-iothub:deviceId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (11) | [Message Headers](#_generated_headers) (4)

## Usage

The producer sends the message body to Azure IoT Hub. The delivery mode selects how the body is interpreted:

-   `TELEMETRY` - the body is sent as a device-to-cloud message, using the payload as a `byte[]`/`String`\-compatible value.
    
-   `TWIN` - the body (a `java.util.Map`) is applied as device-twin reported properties using a delta update (only changed properties are sent).
    
-   `BOTH` - sends the message body as telemetry and applies twin reported properties from the `CamelAzureIoTHubTwinProperties` header.
    

`TWIN` and `BOTH` update the device twin, which the Azure IoT SDK supports only over `MQTT`, `MQTT_WS`, `AMQPS` and `AMQPS_WS`. With `protocol=HTTPS` only `TELEMETRY` works: a producer with `deliveryMode` `TWIN` or `BOTH` fails to start, and a message whose `CamelAzureIoTHubDeliveryMode` header asks for a twin update fails. An HTTPS endpoint and an MQTT or AMQPS endpoint of the same device each open their own device client.

Any payload decoding (for example Protobuf or CloudEvent to `Map`) must be done by a preceding processor in the route; this component is payload-agnostic.

### Scope and non-goals

This component deliberately covers only the **data plane** - the per-message act of connecting as an already-provisioned device and sending telemetry or twin updates. It is credential- and payload-agnostic: it expects a ready-to-use per-device connection string (supplied on the endpoint or via the `CamelAzureIoTHubConnectionString` header) and a payload already in the shape it expects.

> **Warning**
> Passing the IoT Hub connection string in a message header is sensitive because it may travel through tracing, logging, or downstream endpoints. Use it only when needed and avoid persisting it in a message body or route metadata.

The following **control plane** and application-specific concerns are intentionally **out of scope** and must be handled by the application or dedicated tooling before a message reaches this component:

-   **Device provisioning** via the Azure Device Provisioning Service (DPS) - enrollment groups, id scopes, attestation and the registration handshake.
    
-   **Device registry lifecycle** - creating, disabling or deleting device identities in IoT Hub.
    
-   **Credential resolution and storage** - deriving or retrieving SAS keys, integrating with a secret store such as Azure Key Vault, caching and refresh policies.
    
-   **Payload decoding** - converting application formats (for example Protobuf or CloudEvents) into the `byte[]`/`String` telemetry body or the `Map` of twin reported properties.
    

This mirrors the other Azure Camel components (for example `azure-eventhubs` and `azure-servicebus`), which likewise accept a connection string or token credential and leave resource provisioning to the application. Keeping provisioning out of the component makes it reusable across tenants, avoids coupling a hot data path to a slow one-time control path, and keeps environment-specific security details out of the component.

### Example

Send telemetry to a fixed device:

```java
from("direct:telemetry")
    .to("azure-iothub:myDevice?deliveryMode=TELEMETRY&connectionString=RAW(HostName=...;DeviceId=myDevice;SharedAccessKey=...)");
```

Route messages to different devices dynamically using headers:

```java
from("direct:dynamic")
    .setHeader("CamelAzureIoTHubDeviceId", simple("${header.deviceId}"))
    .setHeader("CamelAzureIoTHubConnectionString", simple("${header.deviceConnectionString}"))
    .to("azure-iothub:placeholder?deliveryMode=TWIN");
```

> **Important**
> The connection string is secret and should not be logged or propagated downstream unless it is strictly required. Prefer configuring it on the endpoint when possible.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Azure IoT Hub endpoint is configured using URI syntax:

```
azure-iothub:deviceId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **deviceId** (producer) | The ID of the device that sends the message. It must match the DeviceId of the connection string. The CamelAzureIoTHubDeviceId header replaces this option. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **contentEncoding** (producer) | Content encoding applied to telemetry messages. Set it to an empty value to send telemetry without a content encoding, for example for a binary body such as Avro or Protobuf. | UTF-8 | String |
| **contentType** (producer) | The content type of the telemetry message, which IoT Hub message routing needs to query the body. The contentEncoding option sets the content encoding. | application/json | String |
| **deliveryMode** (producer) | 
What the producer sends. TELEMETRY sends the body as a device-to-cloud message, TWIN updates the reported properties of the device twin, and BOTH does both. The CamelAzureIoTHubDeliveryMode header replaces this option.

Enum values:

-   TELEMETRY
    
-   TWIN
    
-   BOTH
    





 | TELEMETRY | IoTHubDeliveryMode |
| **protocol** (producer) | 

The protocol of the device client. MQTT\_WS and AMQPS\_WS are MQTT and AMQPS over WebSocket on port 443. The SDK supports device twin operations only over MQTT, MQTT\_WS, AMQPS and AMQPS\_WS.

Enum values:

-   HTTPS
    
-   AMQPS
    
-   MQTT
    
-   AMQPS\_WS
    
-   MQTT\_WS
    





 | MQTT | IotHubClientProtocol |
| **sendTimeout** (producer) | How long the producer waits for IoT Hub to acknowledge a telemetry message, and for each device twin request: getting the twin, updating its reported properties, and the subscription to desired properties when a device client is created. Opening the device client uses the retry policy of the Azure IoT SDK and is not limited by this timeout. | 10s | Duration |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **connectionString** (security) | The connection string of the device, with its HostName, DeviceId and SharedAccessKey. The producer opens one device client per hub, device and module of the connection string, and reuses it; an HTTPS endpoint uses a client of its own. The CamelAzureIoTHubConnectionString header replaces this option. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.azure-iothub.`

All 11 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that each endpoint copies as its defaults, before the endpoint options are applied. |  | IoTHubConfiguration |
| **contentEncoding** (producer) | Content encoding applied to telemetry messages. Set it to an empty value to send telemetry without a content encoding, for example for a binary body such as Avro or Protobuf. | UTF-8 | String |
| **contentType** (producer) | The content type of the telemetry message, which IoT Hub message routing needs to query the body. The contentEncoding option sets the content encoding. | application/json | String |
| **deliveryMode** (producer) | 
What the producer sends. TELEMETRY sends the body as a device-to-cloud message, TWIN updates the reported properties of the device twin, and BOTH does both. The CamelAzureIoTHubDeliveryMode header replaces this option.

Enum values:

-   TELEMETRY
    
-   TWIN
    
-   BOTH
    





 | TELEMETRY | IoTHubDeliveryMode |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **protocol** (producer) | 

The protocol of the device client. MQTT\_WS and AMQPS\_WS are MQTT and AMQPS over WebSocket on port 443. The SDK supports device twin operations only over MQTT, MQTT\_WS, AMQPS and AMQPS\_WS.

Enum values:

-   HTTPS
    
-   AMQPS
    
-   MQTT
    
-   AMQPS\_WS
    
-   MQTT\_WS
    





 | MQTT | IotHubClientProtocol |
| **sendTimeout** (producer) | How long the producer waits for IoT Hub to acknowledge a telemetry message, and for each device twin request: getting the twin, updating its reported properties, and the subscription to desired properties when a device client is created. Opening the device client uses the retry policy of the Azure IoT SDK and is not limited by this timeout. | 10s | Duration |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **deviceClientEvictionInterval** (advanced) | How often the component checks the pool for device clients that are unused for longer than deviceClientIdleTimeout, and closes them. A value of 0 or less uses 30 seconds. | 30s | Duration |
| **deviceClientIdleTimeout** (advanced) | How long a pooled device client can be unused before the component closes it. A client is unused when no producer sends with it. A value of 0 or less uses 5 minutes. | 5m | Duration |
| **connectionString** (security) | The connection string of the device, with its HostName, DeviceId and SharedAccessKey. The producer opens one device client per hub, device and module of the connection string, and reuses it; an HTTPS endpoint uses a client of its own. The CamelAzureIoTHubConnectionString header replaces this option. |  | String |

## Message Headers

The Azure IoT Hub component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAzureIoTHubDeviceId** (producer) Constant: [`DEVICE_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-iothub/latest/org/apache/camel/component/azure/iothub/IoTHubConstants.html#DEVICE_ID) | The ID of the device that sends the message. It replaces the deviceId of the endpoint, unless it is empty. |  | String |
| **CamelAzureIoTHubConnectionString** (producer) Constant: [`CONNECTION_STRING`](https://javadoc.io/doc/org.apache.camel/camel-azure-iothub/latest/org/apache/camel/component/azure/iothub/IoTHubConstants.html#CONNECTION_STRING) | The connection string of the device. It replaces the connectionString option, unless it is empty. |  | String |
| **CamelAzureIoTHubDeliveryMode** (producer) Constant: [`DELIVERY_MODE`](https://javadoc.io/doc/org.apache.camel/camel-azure-iothub/latest/org/apache/camel/component/azure/iothub/IoTHubConstants.html#DELIVERY_MODE) | 
What the producer sends for this message. It replaces the deliveryMode option.

Enum values:

-   TELEMETRY
    
-   TWIN
    
-   BOTH
    





 |  | IoTHubDeliveryMode |
| **CamelAzureIoTHubTwinProperties** (producer) Constant: [`TWIN_PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-azure-iothub/latest/org/apache/camel/component/azure/iothub/IoTHubConstants.html#TWIN_PROPERTIES) | The reported properties to set on the device twin, as a java.util.Map with String keys. TWIN uses it instead of a Map body, and BOTH requires it. The producer sends only the properties whose value differs from the current reported properties. |  | Map |