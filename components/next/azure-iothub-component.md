# Azure IoT Hub

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send what a device measures to Azure IoT Hub, and tell it the state of the device.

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

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (11) | [Message Headers](#_generated_headers) (4)

## Example

This route sends the temperature every 10 seconds, in the name of the device `sensor1`:

**Java**

```java
from("timer:measure?period=10s")
    .setBody(simple("{ \"temperature\": ${random(18,25)} }"))
    .to("azure-iothub:sensor1?connectionString=RAW({{sensor1}})");
```

**XML**

```xml
<route>
  <from uri="timer:measure?period=10s"/>
  <setBody>
    <simple>{ "temperature": ${random(18,25)} }</simple>
  </setBody>
  <to uri="azure-iothub:sensor1?connectionString=RAW({{sensor1}})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:measure
      parameters:
        period: 10s
      steps:
        - setBody:
            expression:
              simple:
                expression: '{ "temperature": ${random(18,25)} }'
        - to:
            uri: azure-iothub:sensor1
            parameters:
              connectionString: "RAW({{sensor1}})"
```

After the colon, you have the name of the device. It must exist in your IoT Hub. Each device has its own connection string, and you get it with `az iot hub device-identity connection-string show`. Here, it is in an environment variable, and `application.properties` has this:

```properties
sensor1 = {{env:SENSOR1_CONNECTION}}
```

> **Note**
> The connection string of the _hub_ does not work here. It must be the one of the device, with `DeviceId=` in it.

IoT Hub gets the message as JSON in UTF-8. For other data, set `contentType`. For binary data, also set `contentEncoding` to an empty value.

## Tell the State of the Device

IoT Hub keeps a document for each device, the _device twin_. With `deliveryMode=TWIN`, the device tells its own state (the _reported properties_). The body is a `Map` with what has changed:

**Java**

```java
from("direct:state")
    .setBody(constant(Map.of("firmware", "2.1", "battery", 80)))
    .to("azure-iothub:sensor1?deliveryMode=TWIN&connectionString=RAW({{sensor1}})");
```

**XML**

```xml
<route>
  <from uri="direct:state"/>
  <setBody>
    <groovy>[firmware: '2.1', battery: 80]</groovy>
  </setBody>
  <to uri="azure-iothub:sensor1?deliveryMode=TWIN&amp;connectionString=RAW({{sensor1}})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:state
      steps:
        - setBody:
            expression:
              groovy:
                expression: "[firmware: '2.1', battery: 80]"
        - to:
            uri: azure-iothub:sensor1
            parameters:
              deliveryMode: TWIN
              connectionString: "RAW({{sensor1}})"
```

 
| `deliveryMode` | What Camel sends |
| --- | --- |
| `TELEMETRY` | The body, as a message. This is the default |
| `TWIN` | The body, as the state of the device. It must be a `Map` |
| `BOTH` | The body as a message, and the `Map` in the header `CamelAzureIoTHubTwinProperties` as the state |

The state does not work with `protocol=HTTPS`. The default is `MQTT`. When a firewall allows only the port 443, use `MQTT_WS`.

## Many Devices

One route can send for many devices, for example as a gateway for devices that do not speak to Azure. The headers say which device it is:

**Java**

```java
from("direct:measure")
    .setHeader("CamelAzureIoTHubDeviceId", simple("${header.device}"))
    .setHeader("CamelAzureIoTHubConnectionString", simple("${header.connection}"))
    .to("azure-iothub:gateway");
```

**XML**

```xml
<route>
  <from uri="direct:measure"/>
  <setHeader name="CamelAzureIoTHubDeviceId">
    <simple>${header.device}</simple>
  </setHeader>
  <setHeader name="CamelAzureIoTHubConnectionString">
    <simple>${header.connection}</simple>
  </setHeader>
  <to uri="azure-iothub:gateway"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:measure
      steps:
        - setHeader:
            name: CamelAzureIoTHubDeviceId
            expression:
              simple:
                expression: "${header.device}"
        - setHeader:
            name: CamelAzureIoTHubConnectionString
            expression:
              simple:
                expression: "${header.connection}"
        - to:
            uri: azure-iothub:gateway
```

The name `gateway` in the endpoint is not used here. Camel keeps one connection open for each device.

> **Warning**
> The connection string is a secret, and headers can end up in logs and go to other systems. Remove the header after this step, when the route goes on.

## What It Does Not Do

The component sends as a device that is there already. It does not do these things:

-   create, change or delete devices, also not with the Device Provisioning Service
    
-   get commands or the wanted state (_desired properties_) from Azure
    
-   read the messages of the devices. Use [Event Hubs](azure-eventhubs-component.md) for this, as each IoT Hub has an endpoint that works like an event hub
    

There is no login with `AZURE_IDENTITY`, and no local server to try it.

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