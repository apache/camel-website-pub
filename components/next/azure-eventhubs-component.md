# Azure Event Hubs

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send events to Azure Event Hubs, and read them. This is for many events, such as what users do on a website or what devices measure.

-   **Category**: Cloud, Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.5
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/azure-eventhubs.md), [Quarkus](../../camel-quarkus/next/reference/extensions/azure-eventhubs.md) (JVM and native)
-   **Secrets**: [`blobAccessKey`](#_endpoint_query_option_blobAccessKey), [`sharedAccessKey`](#_endpoint_query_option_sharedAccessKey), [`tokenCredential`](#_endpoint_query_option_tokenCredential), [`blobStorageSharedKeyCredential`](#_endpoint_query_option_blobStorageSharedKeyCredential), [`connectionString`](#_endpoint_query_option_connectionString)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run azure event-hubs` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-eventhubs</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-eventhubs-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-azure-eventhubs</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-azure-eventhubs` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (26) | [Component Options](#_generated_component) (25) | [Message Headers](#_generated_headers) (9) | [Message Body](#_generated_body)

## Example

The first route sends an event, and the second one reads all events:

**Java**

```java
from("direct:click")
    .to("azure-eventhubs:myname/clicks");

from("azure-eventhubs:myname/clicks")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:click"/>
    <to uri="azure-eventhubs:myname/clicks"/>
  </route>
  <route>
    <from uri="azure-eventhubs:myname/clicks"/>
    <log message="${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:click
      steps:
        - to:
            uri: azure-eventhubs:myname/clicks
- route:
    from:
      uri: azure-eventhubs:myname/clicks
      steps:
        - log:
            message: "${body}"
```

After the colon, you have the name of the Event Hubs namespace and of the event hub. Both must exist.

To read events, Camel must remember how far it is. It writes this into a container of [Blob Storage](azure-storage-blob-component.md), which must exist too. So `application.properties` has this:

```properties
camel.component.azure-eventhubs.credential-type = AZURE_IDENTITY
camel.component.azure-eventhubs.blob-account-name = myaccount
camel.component.azure-eventhubs.blob-access-key = {{env:AZURE_STORAGE_KEY}}
camel.component.azure-eventhubs.blob-container-name = checkpoints
```

The body is the event as `byte[]`, and Camel can turn it into text.

> **Tip**
> Event Hubs also understands Kafka, except in the cheapest tier. When your team knows Kafka, use the [Kafka](kafka-component.md) component.

## Where Camel Starts to Read

Event Hubs does not delete an event when you have read it. Camel writes down its place, a _checkpoint_, after 500 events or 5 seconds (`checkpointBatchSize` and `checkpointBatchTimeout`). After a restart, it goes on from there. So some events can come twice, and your route must be able to deal with this.

> **Warning**
> The first time, there is no checkpoint, and Camel reads only events that are sent **from now on**. To get the old ones too, set the option `eventPosition`. It is a `Map` bean with the number of each partition and an `EventPosition`, such as `EventPosition.earliest()`.

The login `AZURE_IDENTITY` is only for the events. The checkpoints need the access key of the storage account. To do it without a key, make the store yourself, and leave out the three `blob` options:

_Java-only: the store is an object of the Azure library_

```java
import com.azure.identity.DefaultAzureCredentialBuilder;
import com.azure.messaging.eventhubs.CheckpointStore;
import com.azure.messaging.eventhubs.checkpointstore.blob.BlobCheckpointStore;
import com.azure.storage.blob.BlobContainerClientBuilder;
import org.apache.camel.BindToRegistry;

public class MyCheckpoints {

    @BindToRegistry
    public CheckpointStore checkpoints() {
        return new BlobCheckpointStore(new BlobContainerClientBuilder()
            .endpoint("https://myaccount.blob.core.windows.net")
            .containerName("checkpoints")
            .credential(new DefaultAzureCredentialBuilder().build())
            .buildAsyncClient());
    }
}
```

Then choose it on the endpoint that reads the events: `azure-eventhubs:myname/clicks?checkpointStore=#checkpoints`. The identity needs the role _Storage Blob Data Contributor_.

## When Something Goes Wrong

> **Warning**
> When your route fails, the event does **not** come again. Camel logs the error, and goes on with the next event.

So keep the events that fail somewhere else. Here, they go to a queue:

**Java**

```java
errorHandler(deadLetterChannel("azure-storage-queue:myaccount/failed")
    .useOriginalMessage()
    .maximumRedeliveries(3));

from("azure-eventhubs:myname/clicks")
    .to("bean:clicks");
```

**XML**

```xml
<camel>
  <routeConfiguration>
    <errorHandler>
      <deadLetterChannel deadLetterUri="azure-storage-queue:myaccount/failed"
                         useOriginalMessage="true">
        <redeliveryPolicy maximumRedeliveries="3"/>
      </deadLetterChannel>
    </errorHandler>
  </routeConfiguration>
  <route>
    <from uri="azure-eventhubs:myname/clicks"/>
    <to uri="bean:clicks"/>
  </route>
</camel>
```

**YAML**

```yaml
- errorHandler:
    deadLetterChannel:
      deadLetterUri: azure-storage-queue:myaccount/failed
      useOriginalMessage: true
      redeliveryPolicy:
        maximumRedeliveries: 3
- route:
    from:
      uri: azure-eventhubs:myname/clicks
      steps:
        - to:
            uri: bean:clicks
```

While Camel tries again, the next events of the same partition wait.

## Keep Events in Order

An event hub has several _partitions_. Only the events in the same partition come in the order in which they were sent. With a partition key, all events with the same key go to the same partition:

**Java**

```java
from("direct:move")
    .setHeader("CamelAzureEventHubsPartitionKey", simple("${header.truck}"))
    .to("azure-eventhubs:myname/moves");
```

**XML**

```xml
<route>
  <from uri="direct:move"/>
  <setHeader name="CamelAzureEventHubsPartitionKey">
    <simple>${header.truck}</simple>
  </setHeader>
  <to uri="azure-eventhubs:myname/moves"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:move
      steps:
        - setHeader:
            name: CamelAzureEventHubsPartitionKey
            expression:
              simple:
                expression: "${header.truck}"
        - to:
            uri: azure-eventhubs:myname/moves
```

 
| What you set | Where the event goes |
| --- | --- |
| Nothing | Event Hubs chooses |
| The header `CamelAzureEventHubsPartitionKey`, or the option `partitionKey` | All events with this key go to the same partition |
| The header `CamelAzureEventHubsPartitionId`, or the option `partitionId` | To the partition with this number |
| A key and a number | The producer fails |

The headers are stronger than the options.

### From One Event Hub to Another

When your route reads events and sends them to another event hub, they keep their partition key, and not the number of the partition, as the other event hub can have fewer partitions. To keep the number too, remove the exchange property `CamelAzureEventHubsReceivedPartitionId` before the producer.

## Send Many Events at Once

When the body is a `List`, Camel sends one event for each element, all in one call. This is much faster than one call for each event. Collect them with the [Aggregate](eips/aggregate-eip.md) EIP, for example:

**Java**

```java
from("direct:click")
    .aggregate(constant(true), new GroupedBodyAggregationStrategy())
        .completionSize(100).completionTimeout(1000)
        .to("azure-eventhubs:myname/clicks");
```

**XML**

```xml
<camel>
  <bean name="list" type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>
  <route>
    <from uri="direct:click"/>
    <aggregate aggregationStrategy="list" completionSize="100" completionTimeout="1000">
      <correlationExpression>
        <constant>true</constant>
      </correlationExpression>
      <to uri="azure-eventhubs:myname/clicks"/>
    </aggregate>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: list
      type: org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy
- route:
    from:
      uri: direct:click
      steps:
        - aggregate:
            aggregationStrategy: list
            completionSize: 100
            completionTimeout: 1000
            correlationExpression:
              constant:
                expression: "true"
            steps:
              - to:
                  uri: azure-eventhubs:myname/clicks
```

## Several Applications and Instances

Each application that reads the events needs its own _consumer group_, such as `consumerGroupName=billing`. Then each one gets all events. Create the group in Event Hubs first.

Several instances of one application use the same group and the same checkpoints, and share the partitions. So with 4 partitions, more than 4 instances do not help.

## Login

Tell Camel to log in the same way as the Azure command line:

```properties
camel.component.azure-eventhubs.credential-type = AZURE_IDENTITY
```

This works on your own machine after `az login`, and in Azure with the managed identity of the place where it runs. It needs the role _Azure Event Hubs Data Sender_ to send, and _Azure Event Hubs Data Receiver_ to read. The role _Owner_ of the subscription is not enough.

Or use a connection string, which has a secret in it:

```properties
camel.component.azure-eventhubs.connection-string = {{env:EVENTHUBS_CONNECTION}}
```

It must end with the name of the event hub, such as `EntityPath=clicks`. Add this when you have copied the connection string of the namespace.

> **Caution**
> Camel then always uses this event hub, and not the one in your endpoint. When you need more than one, set `connectionString=RAW(...)` on each endpoint, or use `AZURE_IDENTITY`.

See [Login](azure-summary.md#_login) on the Azure page for the details.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like Azure. It needs Docker:

```bash
camel infra run azure event-hubs
```

The command prints a `connectionString`. Put it into your `application.properties`, with two lines for the checkpoints:

```properties
camel.component.azure-eventhubs.connection-string = Endpoint=sb://localhost:5672;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=devkey;UseDevelopmentEmulator=true;EntityPath=camel-test
blobs = DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://localhost:4577/devstoreaccount1;
camel.component.azure-eventhubs.checkpoint-store = #bean:checkpoints
```

To read events, you also need a place for the checkpoints. The same server has one. Put this into a file `local.camel.yaml`, which also creates the container:

```yaml
- beans:
    - name: create
      type: com.azure.storage.blob.BlobContainerClient
      builderClass: com.azure.storage.blob.BlobContainerClientBuilder
      builderMethod: buildClient
      initMethod: createIfNotExists
      properties:
        connectionString: "{{blobs}}"
        containerName: checkpoints
    - name: container
      type: com.azure.storage.blob.BlobContainerAsyncClient
      builderClass: com.azure.storage.blob.BlobContainerClientBuilder
      builderMethod: buildAsyncClient
      properties:
        connectionString: "{{blobs}}"
        containerName: checkpoints
    - name: checkpoints
      type: com.azure.messaging.eventhubs.checkpointstore.blob.BlobCheckpointStore
      constructors:
        0: "#bean:container"
```

Then run it together with your route:

```bash
camel run local.camel.yaml clicks.camel.yaml --dep=camel:azure-eventhubs
```

```
The name of the event hub is always `camel-test`, as it is in the connection string.
```

## Your Own Client

When there is exactly one `EventHubProducerAsyncClient` in the registry, all producers use it, and send to the event hub that it was made for. A consumer always makes its own client. For a firewall that allows only the port 443, there is the option `amqpTransportType=AMQP_WEB_SOCKETS`.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Azure Event Hubs endpoint is configured using URI syntax:

```
azure-eventhubs:namespace/eventHubName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **namespace** (common) | The Event Hubs namespace, the first part of its host name NAMESPACE.servicebus.windows.net. The URI path is ignored when connectionString or producerAsyncClient is set and tokenCredential is not. |  | String |
| **eventHubName** (common) | The name of the event hub in the namespace. The URI path is ignored when connectionString or producerAsyncClient is set and tokenCredential is not. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **amqpRetryOptions** (common) | The retry policy (com.azure.core.amqp.AmqpRetryOptions) of the Event Hubs clients that the producer and the consumer create. When not set, the SDK default applies: up to 3 retries, with an exponential delay from 0.8 seconds up to 1 minute, and a timeout of 1 minute per try. Not applied to a producerAsyncClient that you provide. |  | AmqpRetryOptions |
| **amqpTransportType** (common) | 
The transport of the connection to Event Hubs: AMQP (AMQP over TCP, port 5671) or AMQP\_WEB\_SOCKETS (AMQP over web sockets, port 443, for networks that block port 5671). Not applied to a producerAsyncClient that you provide.

Enum values:

-   Amqp
    
-   AmqpWebSockets
    





 | Amqp | AmqpTransportType |
| **blobAccessKey** (consumer) | The access key of the Azure Storage account blobAccountName, for the default BlobCheckpointStore. Not used when checkpointStore or blobStorageSharedKeyCredential is set. |  | String |
| **blobAccountName** (consumer) | The name of the Azure Storage account of the default BlobCheckpointStore, used as [https://ACCOUNT.blob.core.windows.net](https://ACCOUNT.blob.core.windows.net) with blobAccessKey. Not used when checkpointStore or blobStorageSharedKeyCredential is set. |  | String |
| **blobContainerName** (consumer) | The name of the blob container in which the default BlobCheckpointStore stores the partition ownership and the checkpoints. The container must exist. Required when checkpointStore is not set. |  | String |
| **blobStorageSharedKeyCredential** (consumer) | The com.azure.storage.common.StorageSharedKeyCredential (account name and access key) of the Azure Storage account of the default BlobCheckpointStore, instead of blobAccountName and blobAccessKey. |  | StorageSharedKeyCredential |
| **checkpointBatchSize** (consumer) | The number of events of a partition whose exchanges completed successfully, after which the consumer updates the checkpoint of the partition in the checkpoint store, without waiting for checkpointBatchTimeout. A checkpoint never passes an event whose exchange is still in flight; an event whose exchange failed is not received again, and the next checkpoint passes it. | 500 | int |
| **checkpointBatchTimeout** (consumer) | The time in milliseconds after which the consumer updates the checkpoint of a partition for the events completed since the last checkpoint, when checkpointBatchSize is not reached first. The time starts with the first event completed after the last checkpoint. | 5000 | int |
| **checkpointStore** (consumer) | The com.azure.messaging.eventhubs.CheckpointStore in which the EventProcessorClient of the consumer stores the partition ownership and the checkpoints of the consumer group: the consumers of the group share the partitions through it, and a consumer that takes a partition resumes after its last checkpoint. When not set, a BlobCheckpointStore in Azure Blob Storage is created from blobContainerName and blobAccountName with blobAccessKey, or blobStorageSharedKeyCredential. | BlobCheckpointStore | CheckpointStore |
| **consumerGroupName** (consumer) | The consumer group that the consumer reads the events in. Each consumer group has its own checkpoints and partition ownership, so the consumers of one group share the partitions. $Default is the consumer group that every event hub has. | $Default | String |
| **eventPosition** (consumer) | The position to start reading a partition from when the checkpoint store has no checkpoint for it, as a map from the partition id to a com.azure.messaging.eventhubs.models.EventPosition. A partition with no checkpoint and no entry starts at EventPosition.latest(): only the events enqueued after the consumer starts reading are received. |  | Map |
| **prefetchCount** (consumer) | The number of events that the Event Hubs client receives and queues locally for each partition, ahead of their processing, from 1 to 8000. | 500 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **partitionId** (producer) | The id of the partition that the events are sent to. The CamelAzureEventHubsPartitionId header overrides it. When neither a partition id nor a partition key is set, Event Hubs chooses the partition. Sending fails when a partition key and a partition id are both set. |  | String |
| **partitionKey** (producer) | The partition key of the events: Event Hubs hashes it to choose the partition, so the events with the same key go to the same partition. The CamelAzureEventHubsPartitionKey header overrides it. Use it to keep related events together; use partitionId to send to one partition. Sending fails when a partition key and a partition id are both set. |  | String |
| **producerAsyncClient** (producer) | **Autowired** The com.azure.messaging.eventhubs.EventHubProducerAsyncClient that the producer sends the events with, instead of a client that it creates. The producer does not close it, and the credential, transport and retry options do not apply to it. Not used by the consumer. |  | EventHubProducerAsyncClient |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **connectionString** (security) | The connection string of the Event Hubs namespace or of the event hub, with the endpoint, the shared access key name and the key. It must contain EntityPath=NAME with the name of the event hub: add it to a connection string copied from the namespace. Used when credentialType is CONNECTION\_STRING; it replaces the namespace and the event hub name of the URI path, sharedAccessName and sharedAccessKey. |  | String |
| **credentialType** (security) | 

How to authenticate: CONNECTION\_STRING with connectionString, or with sharedAccessName and sharedAccessKey; TOKEN\_CREDENTIAL with the tokenCredential option; AZURE\_IDENTITY with a DefaultAzureCredential, the tokenCredential option when it is set, otherwise a new one. TOKEN\_CREDENTIAL and AZURE\_IDENTITY need the namespace and the event hub name of the URI path. When not set, it is TOKEN\_CREDENTIAL (or AZURE\_IDENTITY for a DefaultAzureCredential) when tokenCredential is set, else CONNECTION\_STRING.

Enum values:

-   AZURE\_IDENTITY
    
-   CONNECTION\_STRING
    
-   TOKEN\_CREDENTIAL
    





 | CONNECTION\_STRING | CredentialType |
| **sharedAccessKey** (security) | The primary or secondary key of the shared access policy named by sharedAccessName. |  | String |
| **sharedAccessName** (security) | The name of the shared access policy (SAS key name) of the namespace or the event hub. With sharedAccessKey, the namespace and the event hub name of the URI path, it builds the connection string when credentialType is CONNECTION\_STRING and connectionString is not set. |  | String |
| **tokenCredential** (security) | **Autowired** The com.azure.core.credential.TokenCredential to authenticate with Microsoft Entra ID, for credentialType TOKEN\_CREDENTIAL or AZURE\_IDENTITY, with the namespace and the event hub name of the URI path. A DefaultAzureCredential built with a managed identity client id or a tenant id is used as it is. |  | TokenCredential |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.azure-eventhubs.`

All 25 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **amqpRetryOptions** (common) | The retry policy (com.azure.core.amqp.AmqpRetryOptions) of the Event Hubs clients that the producer and the consumer create. When not set, the SDK default applies: up to 3 retries, with an exponential delay from 0.8 seconds up to 1 minute, and a timeout of 1 minute per try. Not applied to a producerAsyncClient that you provide. |  | AmqpRetryOptions |
| **amqpTransportType** (common) | 
The transport of the connection to Event Hubs: AMQP (AMQP over TCP, port 5671) or AMQP\_WEB\_SOCKETS (AMQP over web sockets, port 443, for networks that block port 5671). Not applied to a producerAsyncClient that you provide.

Enum values:

-   Amqp
    
-   AmqpWebSockets
    





 | Amqp | AmqpTransportType |
| **configuration** (common) | The component configurations. |  | EventHubsConfiguration |
| **blobAccessKey** (consumer) | The access key of the Azure Storage account blobAccountName, for the default BlobCheckpointStore. Not used when checkpointStore or blobStorageSharedKeyCredential is set. |  | String |
| **blobAccountName** (consumer) | The name of the Azure Storage account of the default BlobCheckpointStore, used as [https://ACCOUNT.blob.core.windows.net](https://ACCOUNT.blob.core.windows.net) with blobAccessKey. Not used when checkpointStore or blobStorageSharedKeyCredential is set. |  | String |
| **blobContainerName** (consumer) | The name of the blob container in which the default BlobCheckpointStore stores the partition ownership and the checkpoints. The container must exist. Required when checkpointStore is not set. |  | String |
| **blobStorageSharedKeyCredential** (consumer) | The com.azure.storage.common.StorageSharedKeyCredential (account name and access key) of the Azure Storage account of the default BlobCheckpointStore, instead of blobAccountName and blobAccessKey. |  | StorageSharedKeyCredential |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **checkpointBatchSize** (consumer) | The number of events of a partition whose exchanges completed successfully, after which the consumer updates the checkpoint of the partition in the checkpoint store, without waiting for checkpointBatchTimeout. A checkpoint never passes an event whose exchange is still in flight; an event whose exchange failed is not received again, and the next checkpoint passes it. | 500 | int |
| **checkpointBatchTimeout** (consumer) | The time in milliseconds after which the consumer updates the checkpoint of a partition for the events completed since the last checkpoint, when checkpointBatchSize is not reached first. The time starts with the first event completed after the last checkpoint. | 5000 | int |
| **checkpointStore** (consumer) | The com.azure.messaging.eventhubs.CheckpointStore in which the EventProcessorClient of the consumer stores the partition ownership and the checkpoints of the consumer group: the consumers of the group share the partitions through it, and a consumer that takes a partition resumes after its last checkpoint. When not set, a BlobCheckpointStore in Azure Blob Storage is created from blobContainerName and blobAccountName with blobAccessKey, or blobStorageSharedKeyCredential. | BlobCheckpointStore | CheckpointStore |
| **consumerGroupName** (consumer) | The consumer group that the consumer reads the events in. Each consumer group has its own checkpoints and partition ownership, so the consumers of one group share the partitions. $Default is the consumer group that every event hub has. | $Default | String |
| **eventPosition** (consumer) | The position to start reading a partition from when the checkpoint store has no checkpoint for it, as a map from the partition id to a com.azure.messaging.eventhubs.models.EventPosition. A partition with no checkpoint and no entry starts at EventPosition.latest(): only the events enqueued after the consumer starts reading are received. |  | Map |
| **prefetchCount** (consumer) | The number of events that the Event Hubs client receives and queues locally for each partition, ahead of their processing, from 1 to 8000. | 500 | int |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **partitionId** (producer) | The id of the partition that the events are sent to. The CamelAzureEventHubsPartitionId header overrides it. When neither a partition id nor a partition key is set, Event Hubs chooses the partition. Sending fails when a partition key and a partition id are both set. |  | String |
| **partitionKey** (producer) | The partition key of the events: Event Hubs hashes it to choose the partition, so the events with the same key go to the same partition. The CamelAzureEventHubsPartitionKey header overrides it. Use it to keep related events together; use partitionId to send to one partition. Sending fails when a partition key and a partition id are both set. |  | String |
| **producerAsyncClient** (producer) | **Autowired** The com.azure.messaging.eventhubs.EventHubProducerAsyncClient that the producer sends the events with, instead of a client that it creates. The producer does not close it, and the credential, transport and retry options do not apply to it. Not used by the consumer. |  | EventHubProducerAsyncClient |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |
| **connectionString** (security) | The connection string of the Event Hubs namespace or of the event hub, with the endpoint, the shared access key name and the key. It must contain EntityPath=NAME with the name of the event hub: add it to a connection string copied from the namespace. Used when credentialType is CONNECTION\_STRING; it replaces the namespace and the event hub name of the URI path, sharedAccessName and sharedAccessKey. |  | String |
| **credentialType** (security) | 

How to authenticate: CONNECTION\_STRING with connectionString, or with sharedAccessName and sharedAccessKey; TOKEN\_CREDENTIAL with the tokenCredential option; AZURE\_IDENTITY with a DefaultAzureCredential, the tokenCredential option when it is set, otherwise a new one. TOKEN\_CREDENTIAL and AZURE\_IDENTITY need the namespace and the event hub name of the URI path. When not set, it is TOKEN\_CREDENTIAL (or AZURE\_IDENTITY for a DefaultAzureCredential) when tokenCredential is set, else CONNECTION\_STRING.

Enum values:

-   AZURE\_IDENTITY
    
-   CONNECTION\_STRING
    
-   TOKEN\_CREDENTIAL
    





 | CONNECTION\_STRING | CredentialType |
| **sharedAccessKey** (security) | The primary or secondary key of the shared access policy named by sharedAccessName. |  | String |
| **sharedAccessName** (security) | The name of the shared access policy (SAS key name) of the namespace or the event hub. With sharedAccessKey, the namespace and the event hub name of the URI path, it builds the connection string when credentialType is CONNECTION\_STRING and connectionString is not set. |  | String |
| **tokenCredential** (security) | **Autowired** The com.azure.core.credential.TokenCredential to authenticate with Microsoft Entra ID, for credentialType TOKEN\_CREDENTIAL or AZURE\_IDENTITY, with the namespace and the event hub name of the URI path. A DefaultAzureCredential built with a managed identity client id or a tenant id is used as it is. |  | TokenCredential |

## Message Headers

The Azure Event Hubs component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAzureEventHubsPartitionKey** (common) Constant: [`PARTITION_KEY`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#PARTITION_KEY) | (producer) The partition key of the events, which Event Hubs hashes to choose the partition; it overrides the partitionKey option. A header that still holds the partition key of the event received by an azure-eventhubs consumer is not taken as set by the route. (consumer) The partition key that the event was published with, if it has one. |  | String |
| **CamelAzureEventHubsPartitionId** (common) Constant: [`PARTITION_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#PARTITION_ID) | (producer) The id of the partition to send the events to; it overrides the partitionId option. A header that still holds the partition id of the event received by an azure-eventhubs consumer is not taken as set by the route. (consumer) The id of the partition that the event was received from. |  | String |
| **CamelAzureEventHubsOffset** (consumer) Constant: [`OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#OFFSET) | **Deprecated** The offset of the event in its partition, from the deprecated EventData.getOffset(): a Long, or null when the offset is not a number. Deprecation note: Use CamelAzureEventHubsOffsetString; the Azure SDK deprecated the numeric offset, which does not work for geo-replicated namespaces. |  | Long |
| **CamelAzureEventHubsOffsetString** (consumer) Constant: [`OFFSET_STRING`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#OFFSET_STRING) | The offset of the event in its partition (EventData.getOffsetString()). It is not always a number: the offsets of geo-replicated namespaces are not numeric. |  | String |
| **CamelAzureEventHubsEnqueuedTime** (consumer) Constant: [`ENQUEUED_TIME`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#ENQUEUED_TIME) | The instant (in UTC) at which the event was enqueued in its partition. |  | Instant |
| **CamelAzureEventHubsSequenceNumber** (consumer) Constant: [`SEQUENCE_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#SEQUENCE_NUMBER) | The sequence number that Event Hubs assigned to the event when it was enqueued, unique within its partition. |  | Long |
| **CamelAzureEventHubsMetadata** (consumer) Constant: [`METADATA`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#METADATA) | The application properties of the event (EventData.getProperties()), as one map. The azure-eventhubs producer sends the message headers as these properties. |  | Map |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#MESSAGE_TIMESTAMP) | The time at which the event was enqueued, in milliseconds since the epoch. |  | long |
| **CamelAzureEventHubsCheckpointUpdatedBy** (consumer) Constant: [`CHECKPOINT_UPDATED_BY`](https://javadoc.io/doc/org.apache.camel/camel-azure-eventhubs/latest/org/apache/camel/component/azure/eventhubs/EventHubsConstants.html#CHECKPOINT_UPDATED_BY) | Why the checkpoint of the partition was updated: size when the completion of this exchange reached checkpointBatchSize, timeout when checkpointBatchTimeout had passed. Set when the exchange completes, after the route, so only completion callbacks see it; not set when neither applies. |  | String |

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

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.md#_running_the_tests) and [Writing a fake world](others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).