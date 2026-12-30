# PLC4X

**Since Camel 3.20**

**Both producer and consumer are supported**

The Camel Component for PLC4X allows you to create routes using the PLC4X API to read from a Programmable Logic Controllers (PLC) device or write to it.

## URI Format

plc4x://driver\[?options\]

You can append query options to the URI in the following format: `?options=value&option2=value&…​`.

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

The PLC4X component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Endpoint Options

The PLC4X endpoint is configured using URI syntax:

plc4x:driver

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **driver** (common) | **Required** The PLC4X connection string of the PLC, such as s7://192.168.0.10 or modbus-tcp://192.168.0.10:502. Its scheme is the code of the PLC4X driver that connects to the PLC, whose jar must be on the classpath. The query parameters that are not options of this endpoint are passed to the driver as its configuration parameters. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autoReconnect** (common) | Whether to open a new connection to the PLC before a read or write request, when the connection is lost or could not be opened when starting. When false, a lost connection stops the endpoint and the later requests fail, and a connection that cannot be opened when starting fails the start of the consumer or producer. | false | boolean |
| **period** (consumer) | The delay in milliseconds between two reads of the trigger. It is required, and must be positive, when a trigger is set, and it is not used without a trigger. |  | int |
| **tags** (consumer) | The tags to read, as tag names to PLC4X tag addresses, such as tag.counter=holding-register:2:INT for Modbus. The syntax of a tag address depends on the driver. The tags are read in one read request, and the body is a Map of the tag names to the values read. The producer does not use them: it writes the tags in the message body. This is a multi-value option with prefix: tag. |  | Map |
| **trigger** (consumer) | The PLC4X tag address of a Boolean tag that triggers the reading of the tags, such as coil:1 for Modbus. The consumer reads the trigger together with the tags every period milliseconds, and sends one message on each rising edge of the trigger: from false, or from no value read yet, to true. Without a trigger, the consumer reads the tags once, shortly after it starts. The polling consumer does not use it. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Body

The message body at each side of the PLC4X component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `map` | A Map of the tag names and the values read from the PLC, such as an Integer or a String, as the driver reads them; the polling consumer and a trigger give the same Map. |
| **Producer input** | `map` | A Map of the tag names, each to a Map of one address of the tag and the value to write, such as {temperature: {"%DB1:DINT": 21}}; another body, or a tag with no or several addresses, fails. |
| **Producer output** | `pojo` (`org.apache.plc4x.java.api.messages.PlcWriteResponse`) | The write response of PLC4X, with the response code of each tag. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Dependencies

Maven users will need to add the following dependency to their `pom.xml`.

**pom.xml**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-plc4x</artifactId>
    <version>${camel-version}</version>
</dependency>
```

where `${camel-version}` must be replaced by the actual version of Camel.

## Usage

The Camel PLC4X component supports various protocols by adding the driver dependencies:

-   Allen Bradley ETH
    
-   Automation Device Specification (ADS)
    
-   CANopen
    
-   EtherNet/IP
    
-   Firmata
    
-   KNXnet/IP
    
-   Modbus (TCP/UDP/Serial)
    
-   Open Platform Communications Unified Architecture (OPC UA)
    
-   Step7 (S7)
    

The list of supported protocols is growing in [PLC4X](https://plc4x.apache.org). There are good chances that they will work out of the box just by adding the driver dependency. You can check [here](https://plc4x.apache.org/users/protocols/index.html).

### Consumer

The consumer supports one-time reading or Triggered Reading. To read from the PLC, use a `Map<String,String>` containing the Alias and Queries for the Data you want (tags).

You can configure the _tags_ using `tag.key=value` in the URI, and you can repeat this for multiple tags.

The Body created by the Consumer will be a `Map<String,Object>` containing the Aliases and their associated value read from the PLC.

The following route reads two tags once. It uses the simulated driver of PLC4X (`plc4j-driver-simulated`), so it needs no PLC. With a real PLC, the driver in the URI and the addresses of the tags follow the protocol of the PLC:

```yaml
- route:
    from:
      uri: plc4x:simulated://plant
      parameters:
        tag.temperature: "RANDOM/temperature:DINT"
        tag.pressure: "RANDOM/pressure:DINT"
      steps:
        - log:
            message: "Tags read: ${body}"
```

Without a trigger, a read that fails, for example because a tag cannot be read, the PLC cannot be reached or does not answer within five seconds, is reported to the exception handler of the consumer (or to the error handler of the route with `bridgeErrorHandler=true`), and the tags are not read again until the route is restarted. A connection that cannot be set up when the route starts fails the start of the route, unless `autoReconnect=true`, which tries to connect again when reading.

With the `trigger` option, the consumer reads the tags each time a boolean trigger tag rises. It polls the trigger tag every `period` milliseconds on the connection of the endpoint, starting when the route starts; `period` is required with `trigger` and must be positive. On a rising edge of the trigger, from `false` (or from no value read yet) to `true`, the consumer delivers one exchange whose body is a `Map<String,Object>` of the tags, read in the same request as the trigger. The trigger tag is not part of the body; it is read under the reserved name `TRIGGER_VAR`, which no tag may use. While the trigger stays `true`, no further exchange is delivered.

A poll that fails, for example because a tag cannot be read, the PLC cannot be reached or does not answer within five seconds, or the trigger reads as a value that is not a boolean (such as a number or an array), is reported to the exception handler of the consumer (or to the error handler of the route with `bridgeErrorHandler=true`), and polling continues. The default exception handler logs the first failed poll of a run at WARN with the stack trace and the following ones at DEBUG without it; the first successful poll after a run of failed polls is logged at INFO. The trigger value read before the failure is forgotten, so a trigger that is `true` at the first successful poll after a failure counts as a rising edge. Automatic recovery after a lost connection needs `autoReconnect=true`: a poll then replaces a lost connection with a new one. With the default `autoReconnect=false`, the endpoint stops on each lost connection, and the consumer fails that poll and stops polling until the route is restarted. Likewise, a connection that cannot be set up when the route starts is retried by the polls with `autoReconnect=true`, and fails the start of the route without it.

The following route reads a register of a Modbus TCP device each time coil 1 goes from `false` to `true`, checking the coil every 100 milliseconds:

```yaml
- route:
    from:
      uri: plc4x:modbus-tcp://192.168.0.10:502
      parameters:
        trigger: "coil:1"
        period: 100
        autoReconnect: true
        tag.counter: "holding-register:2:INT"
      steps:
        - log:
            message: "Counter read on trigger: ${body}"
```

### Polling Consumer

The polling consumer supports consecutive reading. The input and output are the same as for the regular consumer. A read that fails, for example because the PLC does not have one of the tags, fails the exchange that it returns. Without a timeout, for example in a Poll Enrich EIP that sets none, a read that the PLC does not answer within five seconds also fails the exchange. With a timeout, nothing is received when the PLC does not answer in time. Without `autoReconnect=true`, a connection that cannot be set up when the polling consumer starts fails its start.

### Producer

To write data to the PLC, the body of the message must be a `Map<String,Map<String,Object>>`. Its keys are the names of the tags, and the value of each tag is a `Map` of one entry: the address of the tag and the value to write to it. To write several addresses, use one tag for each. A body that is not a `Map`, or a tag whose value is not a `Map` of exactly one address, fails the exchange with a `PlcInvalidTagException`, and nothing is written. Without `autoReconnect=true`, a connection that cannot be set up when the producer starts fails the start of the route.

The following route writes `21` to the address `%DB1:DINT` under the tag name `temperature`:

```yaml
- route:
    from:
      uri: direct:write
      steps:
        - setBody:
            expression:
              groovy:
                expression: "[temperature: ['%DB1:DINT': 21]]"
        - to:
            uri: plc4x:s7://192.168.0.10
```