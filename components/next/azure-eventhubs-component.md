# Azure Event Hubs

**Since Camel 3.5**

**Both producer and consumer are supported**

The Azure Event Hubs component provides the capability to produce and consume events with [Azure Event Hubs](https://azure.microsoft.com/en-us/services/event-hubs/) using the [AMQP protocol](https://en.wikipedia.org/wiki/Advanced_Message_Queuing_Protocol). Azure EventHubs is a highly scalable publish-subscribe service that can ingest millions of events per second and stream them to multiple consumers.

**Prerequisites**

You must have a valid Microsoft Azure Event Hubs account. More information is available at the [Azure Documentation Portal](https://docs.microsoft.com/azure/).

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-eventhubs</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI Format

```text
azure-eventhubs://[namespace/eventHubName][?options]
```

When providing a `connectionString`, the `namespace` and `eventHubName` options are not required as they are already included in the `connectionString`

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

The Azure Event Hubs component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **amqpRetryOptions** (common) | Sets the retry policy for EventHubProducerAsyncClient. If not specified, the default retry options are used. |  | AmqpRetryOptions |
| **amqpTransportType** (common) | 
Sets the transport type by which all the communication with Azure Event Hubs occurs.

Enum values:

-   Amqp
    
-   AmqpWebSockets
    





 | AMQP | AmqpTransportType |
| **configuration** (common) | The component configurations. |  | EventHubsConfiguration |
| **blobAccessKey** (consumer) | In case you chose the default BlobCheckpointStore, this sets access key for the associated azure account name to be used for authentication with azure blob services. |  | String |
| **blobAccountName** (consumer) | In case you chose the default BlobCheckpointStore, this sets Azure account name to be used for authentication with azure blob services. |  | String |
| **blobContainerName** (consumer) | In case you chose the default BlobCheckpointStore, this sets the blob container that shall be used by the BlobCheckpointStore to store the checkpoint offsets. |  | String |
| **blobStorageSharedKeyCredential** (consumer) | In case you chose the default BlobCheckpointStore, StorageSharedKeyCredential can be injected to create the azure client, this holds the important authentication information. |  | StorageSharedKeyCredential |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which mean any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **checkpointBatchSize** (consumer) | Sets the batch size between each checkpoint update. Works jointly with checkpointBatchTimeout. | 500 | int |
| **checkpointBatchTimeout** (consumer) | Sets the batch timeout between each checkpoint update. Works jointly with checkpointBatchSize. | 5000 | int |
| **checkpointStore** (consumer) | Sets the CheckpointStore the EventProcessorClient will use for storing partition ownership and checkpoint information. Users can, optionally, provide their own implementation of CheckpointStore which will store ownership and checkpoint information. By default, it’s set to use com.azure.messaging.eventhubs.checkpointstore.blob.BlobCheckpointStore which stores all checkpoint offsets into Azure Blob Storage. | BlobCheckpointStore | CheckpointStore |
| **consumerGroupName** (consumer) | Sets the name of the consumer group this consumer is associated with. Events are read in the context of this group. The name of the consumer group that is created by default is $Default. | $Default | String |
| **eventPosition** (consumer) | Sets the map containing the event position to use for each partition if a checkpoint for the partition does not exist in CheckpointStore. This map is keyed off of the partition id. If there is no checkpoint in CheckpointStore and there is no entry in this map, the processing of the partition will start from EventPosition#latest() position. |  | Map |
| **prefetchCount** (consumer) | Sets the count used by the receiver to control the number of events the Event Hub consumer will actively receive and queue locally without regard to whether a receive operation is currently active. | 500 | int |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **partitionId** (producer) | Sets the identifier of the Event Hub partition that the EventData events will be sent to. If the identifier is not specified, the Event Hubs service will be responsible for routing events that are sent to an available partition. |  | String |
| **partitionKey** (producer) | Sets a hashing key to be provided for the batch of events, which instructs the Event Hubs service to map this key to a specific partition. The selection of a partition is stable for a given partition hashing key. Should any other batches of events be sent using the same exact partition hashing key, the Event Hubs service will route them all to the same partition. This should be specified only when there is a need to group events by partition, but there is flexibility into which partition they are routed. If ensuring that a batch of events is sent only to a specific partition, it is recommended that the identifier of the position be specified directly when sending the batch. |  | String |
| **producerAsyncClient** (producer) | **Autowired** Sets the EventHubProducerAsyncClient.An asynchronous producer responsible for transmitting EventData to a specific Event Hub, grouped together in batches. Depending on the com.azure.messaging.eventhubs.models.CreateBatchOptions options specified when creating an com.azure.messaging.eventhubs.EventDataBatch, the events may be automatically routed to an available partition or specific to a partition. Use by this component to produce the data in camel producer. |  | EventHubProducerAsyncClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **connectionString** (security) | Instead of supplying namespace, sharedAccessKey, sharedAccessName, etc. you can supply the connection string for your eventHub. The connection string for EventHubs already includes all the necessary information to connect to your EventHub. To learn how to generate the connection string, take a look at this documentation: [https://docs.microsoft.com/en-us/azure/event-hubs/event-hubs-get-connection-string](https://docs.microsoft.com/en-us/azure/event-hubs/event-hubs-get-connection-string). |  | String |
| **credentialType** (security) | 

Determines the credential strategy to adopt: CONNECTION\_STRING, TOKEN\_CREDENTIAL with the tokenCredential option, or AZURE\_IDENTITY with a DefaultAzureCredential: the tokenCredential option when it is set, otherwise a new one. When not set, it is TOKEN\_CREDENTIAL (or AZURE\_IDENTITY for a DefaultAzureCredential) when tokenCredential is set, else CONNECTION\_STRING.

Enum values:

-   AZURE\_IDENTITY
    
-   CONNECTION\_STRING
    
-   TOKEN\_CREDENTIAL
    





 | CONNECTION\_STRING | CredentialType |
| **sharedAccessKey** (security) | The generated value for the SharedAccessName. |  | String |
| **sharedAccessName** (security) | The name you chose for your EventHubs SAS keys. |  | String |
| **tokenCredential** (security) | **Autowired** The com.azure.core.credential.TokenCredential to authenticate with Microsoft Entra ID, for credentialType TOKEN\_CREDENTIAL or AZURE\_IDENTITY. A DefaultAzureCredential built with a managed identity client id or a tenant id is used as it is. |  | TokenCredential |

## Endpoint Options

The Azure Event Hubs endpoint is configured using URI syntax:

azure-eventhubs:namespace/eventHubName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **namespace** (common) | EventHubs namespace created in Azure Portal. |  | String |
| **eventHubName** (common) | EventHubs name under a specific namespace. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **amqpRetryOptions** (common) | Sets the retry policy for EventHubProducerAsyncClient. If not specified, the default retry options are used. |  | AmqpRetryOptions |
| **amqpTransportType** (common) | 
Sets the transport type by which all the communication with Azure Event Hubs occurs.

Enum values:

-   Amqp
    
-   AmqpWebSockets
    





 | AMQP | AmqpTransportType |
| **blobAccessKey** (consumer) | In case you chose the default BlobCheckpointStore, this sets access key for the associated azure account name to be used for authentication with azure blob services. |  | String |
| **blobAccountName** (consumer) | In case you chose the default BlobCheckpointStore, this sets Azure account name to be used for authentication with azure blob services. |  | String |
| **blobContainerName** (consumer) | In case you chose the default BlobCheckpointStore, this sets the blob container that shall be used by the BlobCheckpointStore to store the checkpoint offsets. |  | String |
| **blobStorageSharedKeyCredential** (consumer) | In case you chose the default BlobCheckpointStore, StorageSharedKeyCredential can be injected to create the azure client, this holds the important authentication information. |  | StorageSharedKeyCredential |
| **checkpointBatchSize** (consumer) | Sets the batch size between each checkpoint update. Works jointly with checkpointBatchTimeout. | 500 | int |
| **checkpointBatchTimeout** (consumer) | Sets the batch timeout between each checkpoint update. Works jointly with checkpointBatchSize. | 5000 | int |
| **checkpointStore** (consumer) | Sets the CheckpointStore the EventProcessorClient will use for storing partition ownership and checkpoint information. Users can, optionally, provide their own implementation of CheckpointStore which will store ownership and checkpoint information. By default, it’s set to use com.azure.messaging.eventhubs.checkpointstore.blob.BlobCheckpointStore which stores all checkpoint offsets into Azure Blob Storage. | BlobCheckpointStore | CheckpointStore |
| **consumerGroupName** (consumer) | Sets the name of the consumer group this consumer is associated with. Events are read in the context of this group. The name of the consumer group that is created by default is $Default. | $Default | String |
| **eventPosition** (consumer) | Sets the map containing the event position to use for each partition if a checkpoint for the partition does not exist in CheckpointStore. This map is keyed off of the partition id. If there is no checkpoint in CheckpointStore and there is no entry in this map, the processing of the partition will start from EventPosition#latest() position. |  | Map |
| **prefetchCount** (consumer) | Sets the count used by the receiver to control the number of events the Event Hub consumer will actively receive and queue locally without regard to whether a receive operation is currently active. | 500 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which mean any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **partitionId** (producer) | Sets the identifier of the Event Hub partition that the EventData events will be sent to. If the identifier is not specified, the Event Hubs service will be responsible for routing events that are sent to an available partition. |  | String |
| **partitionKey** (producer) | Sets a hashing key to be provided for the batch of events, which instructs the Event Hubs service to map this key to a specific partition. The selection of a partition is stable for a given partition hashing key. Should any other batches of events be sent using the same exact partition hashing key, the Event Hubs service will route them all to the same partition. This should be specified only when there is a need to group events by partition, but there is flexibility into which partition they are routed. If ensuring that a batch of events is sent only to a specific partition, it is recommended that the identifier of the position be specified directly when sending the batch. |  | String |
| **producerAsyncClient** (producer) | **Autowired** Sets the EventHubProducerAsyncClient.An asynchronous producer responsible for transmitting EventData to a specific Event Hub, grouped together in batches. Depending on the com.azure.messaging.eventhubs.models.CreateBatchOptions options specified when creating an com.azure.messaging.eventhubs.EventDataBatch, the events may be automatically routed to an available partition or specific to a partition. Use by this component to produce the data in camel producer. |  | EventHubProducerAsyncClient |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **connectionString** (security) | Instead of supplying namespace, sharedAccessKey, sharedAccessName, etc. you can supply the connection string for your eventHub. The connection string for EventHubs already includes all the necessary information to connect to your EventHub. To learn how to generate the connection string, take a look at this documentation: [https://docs.microsoft.com/en-us/azure/event-hubs/event-hubs-get-connection-string](https://docs.microsoft.com/en-us/azure/event-hubs/event-hubs-get-connection-string). |  | String |
| **credentialType** (security) | 

Determines the credential strategy to adopt: CONNECTION\_STRING, TOKEN\_CREDENTIAL with the tokenCredential option, or AZURE\_IDENTITY with a DefaultAzureCredential: the tokenCredential option when it is set, otherwise a new one. When not set, it is TOKEN\_CREDENTIAL (or AZURE\_IDENTITY for a DefaultAzureCredential) when tokenCredential is set, else CONNECTION\_STRING.

Enum values:

-   AZURE\_IDENTITY
    
-   CONNECTION\_STRING
    
-   TOKEN\_CREDENTIAL
    





 | CONNECTION\_STRING | CredentialType |
| **sharedAccessKey** (security) | The generated value for the SharedAccessName. |  | String |
| **sharedAccessName** (security) | The name you chose for your EventHubs SAS keys. |  | String |
| **tokenCredential** (security) | **Autowired** The com.azure.core.credential.TokenCredential to authenticate with Microsoft Entra ID, for credentialType TOKEN\_CREDENTIAL or AZURE\_IDENTITY. A DefaultAzureCredential built with a managed identity client id or a tenant id is used as it is. |  | TokenCredential |

## Message Headers

The Azure Event Hubs component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAzureEventHubsPartitionKey** (common) Constant: [`PARTITION_KEY`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#PARTITION_KEY) | (producer) Overrides the hashing key to be provided for the batch of events, which instructs the Event Hubs service to map this key to a specific partition. (consumer) It sets the partition hashing key if it was set when originally publishing the event. If it exists, this value was used to compute a hash to select a partition to send the message to. This is only present on a received EventData. |  | String |
| **CamelAzureEventHubsPartitionId** (common) Constant: [`PARTITION_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#PARTITION_ID) | (producer) Overrides the identifier of the Event Hub partition that the events will be sent to. (consumer) It sets the partition id of the Event Hub. |  | String |
| **CamelAzureEventHubsOffset** (consumer) Constant: [`OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#OFFSET) | It sets the offset of the event when it was received from the associated Event Hub partition. This is only present on a received EventData. |  | Integer |
| **CamelAzureEventHubsEnqueuedTime** (consumer) Constant: [`ENQUEUED_TIME`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#ENQUEUED_TIME) | It sets the instant, in UTC, of when the event was enqueued in the Event Hub partition. This is only present on a received EventData. |  | Instant |
| **CamelAzureEventHubsSequenceNumber** (consumer) Constant: [`SEQUENCE_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#SEQUENCE_NUMBER) | It sets the sequence number assigned to the event when it was enqueued in the associated Event Hub partition. This is unique for every message received in the Event Hub partition. This is only present on a received EventData. |  | Long |
| **CamelAzureEventHubsMetadata** (consumer) Constant: [`METADATA`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#METADATA) | The set of free-form event properties which may be used for passing metadata associated with the event with the event body during Event Hubs operations. |  | Map |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#MESSAGE_TIMESTAMP) | The timestamp of the message. |  | long |
| **CamelAzureEventHubsCheckpointUpdatedBy** (consumer) Constant: [`CHECKPOINT_UPDATED_BY`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#CHECKPOINT_UPDATED_BY) | It sets the reason for the checkpoint to have been updated. This is only present on a received EventData. |  | String |

## Message Body

The message body at each side of the Azure Event Hubs component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` (`byte[]`) | The body of the event, one message per event. |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `list` | What converts to a byte array: text, bytes, a stream or a file, sent as one event; a Map, a number or a POJO fails: marshal it first. A List is sent as one event per element, in one batch, and an element that is an Exchange or a Message is sent with its headers. |
| **Producer output** | `unchanged` | Unchanged: a send gives no result, and no header is set. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the Azure Event Hubs component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `EventHubsWorld`
Fake: a mocked EventHubsClientFactory that delivers the events per partition, and a fake CheckpointStore

Tests: `EventHubsCheckpointDstTest`

 | 

**Covers:**

-   checkpointing by checkpointBatchSize and checkpointBatchTimeout
    
-   one or two partitions with bursts and quiet periods of events
    
-   an asynchronous downstream step
    

**Faults:**

-   the downstream step answers slowly
    
-   the downstream step fails
    
-   the checkpoint store answers slowly
    
-   the checkpoint store fails
    

**Invariants:**

-   every completed message is acknowledged when the partition goes quiet
    
-   a stored checkpoint never passes an event still in flight
    
-   the stored checkpoint of a partition never goes back
    





 | [CAMEL-25683](https://issues.apache.org/jira/browse/CAMEL-25683)

[CAMEL-25738](https://issues.apache.org/jira/browse/CAMEL-25738)

[CAMEL-25781](https://issues.apache.org/jira/browse/CAMEL-25781)

 |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.html#_running_the_tests) and [Writing a fake world](others/test-dst.html#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).

## Usage

### Authentication Information

There are three different Credential Types: `AZURE_IDENTITY`, `TOKEN_CREDENTIAL` and `CONNECTION_STRING`.

**CONNECTION\_STRING**:

You can either:

-   Provide the `connectionString` option. Using this options means that you don’t need to specify additional options `namespace`, `eventHubName`, `sharedAccessKey` and `sharedAccessName` , as this data is already included within the `connectionString`. Learn more [here](https://docs.microsoft.com/en-us/azure/event-hubs/event-hubs-get-connection-string) on how to generate the connection string.
    

Or

-   Provide `sharedAccessName` and `sharedAccessKey` options for your Azure Event Hubs account. The `sharedAccessKey` can be generated through the Event Hubs Azure portal. The connection String will then be generated automatically for you by the azure-eventhubs component.
    

**TOKEN\_CREDENTIAL**:

-   Bind an implementation of `com.azure.core.credential.TokenCredential` to the Camel Registry (see example below). See the documentation [here about Azure-AD authentication](https://docs.microsoft.com/en-us/azure/active-directory/authentication/overview-authentication).
    

**AZURE\_IDENTITY**: - This will use an `com.azure.identity.DefaultAzureCredentialBuilder().build()` instance. This will follow the Default Azure Credential Chain. See the documentation [here about Azure-AD authentication](https://docs.microsoft.com/en-us/azure/active-directory/authentication/overview-authentication).

**Client instance**:

-   Provide a [EventHubProducerAsyncClient](https://docs.microsoft.com/en-us/java/api/com.azure.messaging.eventhubs.eventhubproducerasyncclient?view=azure-java-stable) instance which can be used for the `producerAsyncClient` option. However, this is **only supported for azure-eventhubs producer**, for the consumer, it is not possible to inject the client due to some design constraints in the `EventProcessorClient`.
    

### Checkpoint Store Information

A checkpoint store, stores and retrieves partition ownership information and checkpoint details for each partition in a given consumer group of an event hub instance. Users are not meant to implement a `CheckpointStore`. Users are expected to choose existing implementations of this interface, instantiate it, and pass it to the component through the `checkpointStore` option.

When no `CheckpointStore` implementation is provided, the azure-eventhubs component will fall back to use [`BlobCheckpointStore`](https://docs.microsoft.com/en-us/javascript/api/@azure/eventhubs-checkpointstore-blob/blobcheckpointstore?view=azure-node-latest) to store the checkpoint information in the Azure Blob Storage account. If you chose to use the default `BlobCheckpointStore`, you will need to supply the following options:

-   `blobAccountName`: The Azure account name to be used for authentication with azure blob services.
    
-   `blobAccessKey`: The access key for the associated azure account name to be used for authentication with azure blob services.
    
-   `blobContainerName`: The name of the blob container that shall be used by the BlobCheckpointStore to store the checkpoint offsets.
    

### Message body type

The azure-eventhubs producer expects the data in the message body to be of type `byte[]`. This allows the simple messages (E.g. `String` based ones) to be marshalled /unmarshalled with ease. The same is true for the azure-eventhubs consumer, it will set the encoded data as `byte[]` in the message body.

### Automatic detection of EventHubProducerAsyncClient client in the Camel registry

The component is capable of detecting the presence of an EventHubProducerAsyncClient bean into the registry. If it’s the only instance of that type, it will be used as the client, and you won’t have to define it as uri parameter, like the example above. This may be really useful for smarter configuration of the endpoint.

## Examples

### Consumer Example

To consume events:

-   Java
    
-   XML
    
-   YAML
    

```java
from("azure-eventhubs:/camel/camelHub?sharedAccessName=SASaccountName&sharedAccessKey=SASaccessKey&blobAccountName=accountName&blobAccessKey=accessKey&blobContainerName=containerName")
    .to("file://queuedirectory");
```

```xml
<route>
  <from uri="azure-eventhubs:/camel/camelHub?sharedAccessName=SASaccountName&amp;sharedAccessKey=SASaccessKey&amp;blobAccountName=accountName&amp;blobAccessKey=accessKey&amp;blobContainerName=containerName"/>
  <to uri="file://queuedirectory"/>
</route>
```

```yaml
- route:
    from:
      uri: azure-eventhubs:/camel/camelHub
      parameters:
        sharedAccessName: SASaccountName
        sharedAccessKey: SASaccessKey
        blobAccountName: accountName
        blobAccessKey: accessKey
        blobContainerName: containerName
      steps:
        - to:
            uri: file://queuedirectory
```

### Producer Example

To produce events:

_Java-only: producing events with a Processor and EventHubsConstants_

```java
from("direct:start")
    .process(exchange -> {
        exchange.getIn().setHeader(EventHubsConstants.PARTITION_ID, firstPartition);
        exchange.getIn().setBody("test event");
    })
    .to("azure-eventhubs:?connectionString=RAW({{connectionString}})"
```

The azure-eventhubs producer supports sending sending events as an `Iterable` (E.g. as a `List`). For example:

_Java-only: producing batch events with an Iterable body_

```java
from("direct:start")
    .process(exchange -> {
        final List<String> messages = new LinkedList<>();
        messages.add("Test String Message 1");
        messages.add("Test String Message 2");

        exchange.getIn().setHeader(EventHubsConstants.PARTITION_ID, firstPartition);
        exchange.getIn().setBody(messages);
    })
    .to("azure-eventhubs:?connectionString=RAW({{connectionString}})"
```

The producer sends the events to the partition chosen, in this order, by:

1.  a `CamelAzureEventHubsPartitionKey` or `CamelAzureEventHubsPartitionId` header set by the route
    
2.  the `partitionKey` or `partitionId` endpoint option
    
3.  the partition key of the event received by an `azure-eventhubs` consumer earlier in the route, so that events with the same key stay together
    

Otherwise, Event Hubs picks the partition. The partition key and the partition id are looked up separately, so a partition id header set by the route together with a `partitionKey` endpoint option, or a partition key header together with a `partitionId` option, selects both, and the producer fails with `Both partitionKey and partitionId are set`.

The consumer sets the same two headers on every event it receives. While they still hold the received values, the producer does not take them as a partition chosen by the route, and it never reuses the partition id of a received event, because partitions differ from one Event Hub to another.

To keep the partition of the received event, for example when mirroring between Event Hubs that have the same partitions, remove the `CamelAzureEventHubsReceivedPartitionId` exchange property, or `CamelAzureEventHubsReceivedPartitionKey` for the partition key, before the producer, such as with `.removeProperty(EventHubsConstants.RECEIVED_PARTITION_ID)`. The header then counts as chosen by the route.

### Azure-AD Authentication example

The example below makes use of the Azure-AD authentication. See [here](https://docs.microsoft.com/en-us/java/api/overview/azure/identity-readme?view=azure-java-stable#environment-variables) about what environment variables you need to set for this to work:

_Java-only: registering a TokenCredential bean and using Azure-AD authentication_

```java
@BindToRegistry("myTokenCredential")
public com.azure.core.credential.TokenCredential myTokenCredential() {
    return com.azure.identity.DefaultAzureCredentialBuilder().build();
}

from("direct:start")
    .to("azure-eventhubs:namespace/eventHubName?tokenCredential=#myTokenCredential&credentialType=TOKEN_CREDENTIAL)"
```

## Important Development Notes

When developing on this component, in addition to the mocked unit tests, you **will need to run the integration tests with every change you make or even client upgrade as the Azure client can break things even on minor versions upgrade.** The integration tests run against a local [Floci AZ](https://github.com/floci-io/floci-az) container, which needs Docker. To run them, on this component directory, run the following maven command:

```bash
mvn verify
```

To run the integration tests against an event hub in Azure, run the following maven command instead:

```bash
mvn verify -DconnectionString=string -DblobAccountName=blob -DblobAccessKey=key
```

Whereby `blobAccountName` is your Azure account name and `blobAccessKey` is the access key being generated from Azure portal and `connectionString` is the eventHub connection string.