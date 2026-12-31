# Azure Storage Queue Service

The Azure Storage Queue component supports storing and retrieving the messages to/from [Azure Storage Queue](https://azure.microsoft.com/services/storage/queues/) service using **Azure APIs v12**. However, in the case of versions above v12, we will see if this component can adopt these changes depending on how much breaking changes can result.

Prerequisites

You must have a valid Windows Azure Storage account. More information is available at [Azure Documentation Portal](https://docs.microsoft.com/azure/).

-   **Category**: Cloud, Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 3.3
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/azure-storage-queue.md), [Quarkus](../../camel-quarkus/next/reference/extensions/azure-storage-queue.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run azure storage-queue` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-storage-queue</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-storage-queue-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-azure-storage-queue</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-azure-storage-queue` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```text
azure-storage-queue://accountName[/queueName][?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (35) | [Component Options](#_generated_component) (18) | [Message Headers](#_generated_headers) (18) | [Message Body](#_generated_body)

In the case of consumer, `accountName` and `queueName` are required.

In the case of producer, it depends on the operation that being requested, for example, if operation is on a service level, e.b: `listQueues`, only `accountName` is required, but in the case of operation being requested on the queue level, e.g.: ``createQueue, `sendMessage``, etc., both `accountName` and `queueName` are required.

The queue is not created by the consumer or by most producer operations: they need an existing queue. Only `sendMessage` with `createQueue=true` (or the `CamelAzureStorageQueueCreateQueue` header) creates the queue if it does not exist, and the `createQueue` operation creates it on request. When the queue of a consumer does not exist, the consumer logs a WARN once and receives no messages until the queue is created.

**Required information options:**

To use this component, you have multiple options to provide the required Azure authentication information:

-   By providing your own QueueServiceClient instance which can be injected into `serviceClient`.
    
-   Via Azure Identity, when specifying `credentialType=AZURE_IDENTITY` and providing required [environment variables](https://github.com/Azure/azure-sdk-for-java/tree/main/sdk/identity/azure-identity#environment-variables). This enables service principal (e.g. app registration) authentication with secret/certificate as well as username password.
    
-   Via shared storage account key, when specifying `credentialType=SHARED_ACCOUNT_KEY` and providing `accountName` and `accessKey` for your Azure account, this is the simplest way to get started. The accessKey can be generated through your Azure portal. Note that this is the default authentication strategy.
    
-   Via shared storage account key, when specifying `credentialType=SHARED_KEY_CREDENTIAL` and providing a [StorageSharedKeyCredential](https://azuresdkartifacts.blob.core.windows.net/azure-sdk-for-java/staging/apidocs/com/azure/storage/common/StorageSharedKeyCredential.html) instance which can be injected into `credentials` option.
    

## Usage

For example, to get a message content from the queue `messageQueue` in the `storageAccount` storage account and, use the following snippet:

**Java**

```java
from("azure-storage-queue://storageAccount/messageQueue?accessKey=yourAccessKey")
    .to("file://queuedirectory");
```

**XML**

```xml
<route>
    <from uri="azure-storage-queue://storageAccount/messageQueue?accessKey=yourAccessKey"/>
    <to uri="file://queuedirectory"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-storage-queue://storageAccount/messageQueue
      parameters:
        accessKey: yourAccessKey
      steps:
        - to:
            uri: file://queuedirectory
```

### Advanced Azure Storage Queue configuration

If your Camel Application is running behind a firewall or if you need to have more control over the `QueueServiceClient` instance configuration, you can create your own instance:

_Java-only: programmatic Azure SDK client configuration_

```java
StorageSharedKeyCredential credential = new StorageSharedKeyCredential("yourAccountName", "yourAccessKey");
String uri = String.format("https://%s.queue.core.windows.net", "yourAccountName");

QueueServiceClient client = new QueueServiceClientBuilder()
                          .endpoint(uri)
                          .credential(credential)
                          .buildClient();
// This is camel context
context.getRegistry().bind("client", client);
```

Then refer to this instance in your Camel `azure-storage-queue` component configuration:

**Java**

```java
from("azure-storage-queue://cameldev/queue1?serviceClient=#client")
    .to("file://outputFolder?fileName=output.txt&fileExist=Append");
```

**XML**

```xml
<route>
  <from uri="azure-storage-queue://cameldev/queue1?serviceClient=#client"/>
  <to uri="file://outputFolder?fileName=output.txt&amp;fileExist=Append"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-storage-queue://cameldev/queue1
      parameters:
        serviceClient: "#client"
      steps:
        - to:
            uri: file://outputFolder
            parameters:
              fileName: output.txt
              fileExist: Append
```

### Automatic detection of QueueServiceClient client in registry

The component is capable of detecting the presence of an QueueServiceClient bean into the registry. If it’s the only instance of that type, it will be used as the client, and you won’t have to define it as uri parameter, like the example above. This may be really useful for smarter configuration of the endpoint.

### Azure Storage Queue Producer operations

Camel Azure Storage Queue component provides a wide range of operations on the producer side:

**Operations on the service level**

For these operations, `accountName` is **required**.

 
| Operation | Description |
| --- | --- |
| `listQueues` | Lists the queues in the storage account that pass the filter starting at the specified marker. |

**Operations on the queue level**

For these operations, `accountName` and `queueName` are **required**.

 
| Operation | Description |
| --- | --- |
| `createQueue` | Creates a new queue. |
| `deleteQueue` | Permanently deletes the queue. |
| `clearQueue` | Deletes all messages in the queue.. |
| `sendMessage` | **Default Producer Operation** Sends a message with a given time-to-live and timeout period where the message is invisible in the queue. The message text is evaluated from the exchange message body; without a body the operation fails with an `InvalidPayloadException`. By default, if the queue doesn’t exist, it will create an empty queue first. If you want to disable this, set the config `createQueue` or header `CamelAzureStorageQueueCreateQueue` to `false`. |
| `deleteMessage` | Deletes the specified message in the queue. |
| `receiveMessages` | Retrieves up to the maximum number of messages from the queue and hides them from other operations for the timeout period. However, it will not dequeue the message from the queue due to reliability reasons. |
| `peekMessages` | Peek messages from the front of the queue up to the maximum number of messages. |
| `updateMessage` | Updates the specific message in the queue with a new message and resets the visibility timeout. The message text is evaluated from the exchange message body. |

Refer to the example section in this page to learn how to use these operations into your camel application.

### Consumer: deleting messages and failures

The consumer hides each message it receives for the `visibilityTimeout` (30 seconds if not set), and deletes the message from the queue when its exchange completes. When the exchange fails, the message is not deleted: it stays in the queue and is received again once its `visibilityTimeout` has passed. An exception that the error handler handles, such as with a [Dead Letter Channel](eips/dead-letter-channel.md), completes the exchange, so the message is deleted.

The `CamelAzureStorageQueueDequeueCount` header tells how many times the message has been received, this time included. A route can use it to move a message that keeps failing to another queue (a poison queue), so that it is deleted from this queue:

**Java**

```java
from("azure-storage-queue://cameldev/orders?serviceClient=#client&visibilityTimeout=60s")
    .choice()
        .when(simple("${header.CamelAzureStorageQueueDequeueCount} > 5"))
            .to("azure-storage-queue://cameldev/orders-poison?serviceClient=#client")
        .otherwise()
            .to("bean:orderService");
```

**XML**

```xml
<route>
    <from uri="azure-storage-queue://cameldev/orders?serviceClient=#client&amp;visibilityTimeout=60s"/>
    <choice>
        <when>
            <simple>${header.CamelAzureStorageQueueDequeueCount} &gt; 5</simple>
            <to uri="azure-storage-queue://cameldev/orders-poison?serviceClient=#client"/>
        </when>
        <otherwise>
            <to uri="bean:orderService"/>
        </otherwise>
    </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-storage-queue://cameldev/orders
      parameters:
        serviceClient: "#client"
        visibilityTimeout: 60s
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelAzureStorageQueueDequeueCount} > 5"
                steps:
                  - to:
                      uri: azure-storage-queue://cameldev/orders-poison
                      parameters:
                        serviceClient: "#client"
            otherwise:
              steps:
                - to:
                    uri: bean:orderService
```

The redeliveries of the Camel error handler happen in memory, and are lost when the application stops. For a long delay between attempts, let the exchange fail and use the `visibilityTimeout` of the queue instead.

## Examples

### Consumer Examples

To consume a queue into a file component with maximum five messages in one batch, this can be done like this:

**Java**

```java
from("azure-storage-queue://cameldev/queue1?serviceClient=#client&maxMessages=5")
    .to("file://outputFolder?fileName=output.txt&fileExist=Append");
```

**XML**

```xml
<route>
    <from uri="azure-storage-queue://cameldev/queue1?serviceClient=#client&amp;maxMessages=5"/>
    <to uri="file://outputFolder?fileName=output.txt&amp;fileExist=Append"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-storage-queue://cameldev/queue1
      parameters:
        serviceClient: "#client"
        maxMessages: 5
      steps:
        - to:
            uri: file://outputFolder
            parameters:
              fileName: output.txt
              fileExist: Append
```

### Producer Operations Examples

-   `listQueues`:
    

_Java-only: requires SDK QueuesSegmentOptions object_

```java
from("direct:start")
    .process(exchange -> {
        exchange.getIn().setHeader("CamelAzureStorageQueueSegmentOptions",
                new QueuesSegmentOptions().setPrefix("awesome"));
    })
    .to("azure-storage-queue://cameldev?serviceClient=#client&operation=listQueues")
    .log("${body}")
    .to("mock:result");
```

-   `createQueue`:
    

**Java**

```java
from("direct:start")
    .setHeader("CamelAzureStorageQueueName", constant("overrideName"))
    .to("azure-storage-queue://cameldev/test?serviceClient=#client&operation=createQueue");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelAzureStorageQueueName">
    <constant>overrideName</constant>
  </setHeader>
  <to uri="azure-storage-queue://cameldev/test?serviceClient=#client&amp;operation=createQueue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelAzureStorageQueueName
            expression:
              constant:
                expression: overrideName
        - to:
            uri: azure-storage-queue://cameldev/test
            parameters:
              serviceClient: "#client"
              operation: createQueue
```

-   `deleteQueue`:
    

**Java**

```java
from("direct:start")
    .setHeader("CamelAzureStorageQueueName", constant("overrideName"))
    .to("azure-storage-queue://cameldev/test?serviceClient=#client&operation=deleteQueue");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelAzureStorageQueueName">
    <constant>overrideName</constant>
  </setHeader>
  <to uri="azure-storage-queue://cameldev/test?serviceClient=#client&amp;operation=deleteQueue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelAzureStorageQueueName
            expression:
              constant:
                expression: overrideName
        - to:
            uri: azure-storage-queue://cameldev/test
            parameters:
              serviceClient: "#client"
              operation: deleteQueue
```

-   `clearQueue`:
    

**Java**

```java
from("direct:start")
    .setHeader("CamelAzureStorageQueueName", constant("overrideName"))
    .to("azure-storage-queue://cameldev/test?serviceClient=#client&operation=clearQueue");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelAzureStorageQueueName">
    <constant>overrideName</constant>
  </setHeader>
  <to uri="azure-storage-queue://cameldev/test?serviceClient=#client&amp;operation=clearQueue"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelAzureStorageQueueName
            expression:
              constant:
                expression: overrideName
        - to:
            uri: azure-storage-queue://cameldev/test
            parameters:
              serviceClient: "#client"
              operation: clearQueue
```

-   `sendMessage`:
    

**Java**

```java
from("direct:start")
    .setBody(constant("message to send"))
    .to("azure-storage-queue://cameldev/test?serviceClient=#client");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setBody>
    <constant>message to send</constant>
  </setBody>
  <to uri="azure-storage-queue://cameldev/test?serviceClient=#client"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              constant:
                expression: message to send
        - to:
            uri: azure-storage-queue://cameldev/test
            parameters:
              serviceClient: "#client"
```

-   `deleteMessage`:
    

**Java**

```java
from("direct:start")
    .setHeader("CamelAzureStorageQueueMessageId", constant("1"))
    .setHeader("CamelAzureStorageQueuePopReceipt", constant("PAAAAHEEERXXX-1"))
    .to("azure-storage-queue://cameldev/test?serviceClient=#client&operation=deleteMessage");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelAzureStorageQueueMessageId">
    <constant>1</constant>
  </setHeader>
  <setHeader name="CamelAzureStorageQueuePopReceipt">
    <constant>PAAAAHEEERXXX-1</constant>
  </setHeader>
  <to uri="azure-storage-queue://cameldev/test?serviceClient=#client&amp;operation=deleteMessage"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelAzureStorageQueueMessageId
            expression:
              constant:
                expression: "1"
        - setHeader:
            name: CamelAzureStorageQueuePopReceipt
            expression:
              constant:
                expression: PAAAAHEEERXXX-1
        - to:
            uri: azure-storage-queue://cameldev/test
            parameters:
              serviceClient: "#client"
              operation: deleteMessage
```

-   `receiveMessages`:
    

**Java**

```java
from("direct:start")
    .to("azure-storage-queue://cameldev/test?serviceClient=#client&operation=receiveMessages")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="azure-storage-queue://cameldev/test?serviceClient=#client&amp;operation=receiveMessages"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: azure-storage-queue://cameldev/test
            parameters:
              serviceClient: "#client"
              operation: receiveMessages
        - to:
            uri: mock:result
```

-   `peekMessages`:
    

**Java**

```java
from("direct:start")
    .to("azure-storage-queue://cameldev/test?serviceClient=#client&operation=peekMessages")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="azure-storage-queue://cameldev/test?serviceClient=#client&amp;operation=peekMessages"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: azure-storage-queue://cameldev/test
            parameters:
              serviceClient: "#client"
              operation: peekMessages
        - to:
            uri: mock:result
```

-   `updateMessage`:
    

**Java**

```java
from("direct:start")
    .setBody(constant("new message text"))
    .setHeader("CamelAzureStorageQueueMessageId", constant("1"))
    .setHeader("CamelAzureStorageQueuePopReceipt", constant("PAAAAHEEERXXX-1"))
    .to("azure-storage-queue://cameldev/test?serviceClient=#client&operation=updateMessage");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setBody>
    <constant>new message text</constant>
  </setBody>
  <setHeader name="CamelAzureStorageQueueMessageId">
    <constant>1</constant>
  </setHeader>
  <setHeader name="CamelAzureStorageQueuePopReceipt">
    <constant>PAAAAHEEERXXX-1</constant>
  </setHeader>
  <to uri="azure-storage-queue://cameldev/test?serviceClient=#client&amp;operation=updateMessage"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setBody:
            expression:
              constant:
                expression: new message text
        - setHeader:
            name: CamelAzureStorageQueueMessageId
            expression:
              constant:
                expression: "1"
        - setHeader:
            name: CamelAzureStorageQueuePopReceipt
            expression:
              constant:
                expression: PAAAAHEEERXXX-1
        - to:
            uri: azure-storage-queue://cameldev/test
            parameters:
              serviceClient: "#client"
              operation: updateMessage
```

## Important Development Notes

When developing on this component, you will need to obtain your Azure `accessKey` to run the integration tests. In addition to the mocked unit tests, you **will need to run the integration tests with every change you make or even client upgrade as the Azure client can break things even on minor versions upgrade.** To run the integration tests, on this component directory, run the following maven command:

```bash
mvn verify -DaccountName=myacc -DaccessKey=mykey
```

Whereby `accountName` is your Azure account name and `accessKey` is the access key being generated from Azure portal.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Azure Storage Queue Service endpoint is configured using URI syntax:

```
azure-storage-queue:accountName/queueName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **accountName** (common) | **Required** The name of the Azure Storage account, which gives the address [https://accountName.queue.core.windows.net](https://accountName.queue.core.windows.net) of its queue service. If the credentials option is set, the account name of those credentials gives the address instead. Not used when serviceClient is set. |  | String |
| **queueName** (common) | The name of the queue. Required for the consumer and for each producer operation except listQueues. The CamelAzureStorageQueueName header replaces this option for the producer. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **credentialType** (common) | 
How the client authenticates when serviceClient is not set. SHARED\_ACCOUNT\_KEY and SHARED\_KEY\_CREDENTIAL both use the credentials option if it is set, and otherwise accountName and accessKey. AZURE\_IDENTITY uses the DefaultAzureCredential of azure-identity, which takes the identity from environment variables, a managed identity or a developer tool login. If not set, SHARED\_KEY\_CREDENTIAL is used when credentials is set, and otherwise SHARED\_ACCOUNT\_KEY. The endpoint fails to start with any other value.

Enum values:

-   SHARED\_ACCOUNT\_KEY
    
-   SHARED\_KEY\_CREDENTIAL
    
-   AZURE\_IDENTITY
    





 | SHARED\_ACCOUNT\_KEY | CredentialType |
| **serviceClient** (common) | **Autowired** To use a custom com.azure.storage.queue.QueueServiceClient for the requests to the queue service. When this option is set or autowired, the client brings the address and the authentication, and the accountName, credentialType, accessKey and credentials options are not used to connect. |  | QueueServiceClient |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **createQueue** (producer) | Whether sendMessage first creates the queue if it does not exist, with the metadata of the CamelAzureStorageQueueMetadata header. The CamelAzureStorageQueueCreateQueue header replaces this option. | false | boolean |
| **operation** (producer) | 

The operation that the producer performs. The CamelAzureStorageQueueOperation header replaces this option. If neither is set, the producer performs sendMessage.

Enum values:

-   listQueues
    
-   createQueue
    
-   deleteQueue
    
-   clearQueue
    
-   sendMessage
    
-   deleteMessage
    
-   receiveMessages
    
-   peekMessages
    
-   updateMessage
    





 | sendMessage | QueueOperationDefinition |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxMessages** (queue) | The maximum number of messages to receive, from 1 to 32: in each poll of the consumer, and for receiveMessages and peekMessages. The CamelAzureStorageQueueMaxMessages header replaces this option for the producer. | 1 | Integer |
| **messageId** (queue) | The ID of the message that deleteMessage or updateMessage changes. The CamelAzureStorageQueueMessageId header, which the consumer and sendMessage set, replaces this option. |  | String |
| **popReceipt** (queue) | The pop receipt of the message that deleteMessage or updateMessage changes, which must be the latest pop receipt of that message. The CamelAzureStorageQueuePopReceipt header, which the consumer, sendMessage and updateMessage set to the pop receipt they get, replaces this option. |  | String |
| **timeout** (queue) | The time, for example PT10S or 10s, within which each request of the producer and the consumer to the queue service must complete, or it fails with an exception. If not set, only the timeouts of the HTTP client apply. The CamelAzureStorageQueueTimeout header replaces this option for the producer. |  | Duration |
| **timeToLive** (queue) | How long the message that sendMessage sends stays in the queue, for example P2D or 12h, in whole seconds. If not set, the queue service keeps it for 7 days, and PT-1S keeps it until it is deleted. The CamelAzureStorageQueueTimeToLive header replaces this option. |  | Duration |
| **visibilityTimeout** (queue) | How long a message stays invisible in the queue, for example PT30S or 30s, in whole seconds and at most 7 days. sendMessage hides the message it sends for this long, or not at all if not set, and updateMessage, which requires it, hides the message for this long from the update. receiveMessages and the consumer hide each message they receive for this long, or 30 seconds if not set, and the consumer receives a message again after this time if its exchange failed. The CamelAzureStorageQueueVisibilityTimeout header replaces this option for the producer. |  | Duration |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |
| **accessKey** (security) | The account key of the storage account, which authenticates the client together with accountName when credentialType is SHARED\_ACCOUNT\_KEY or SHARED\_KEY\_CREDENTIAL. Not used when the credentials option or the serviceClient option is set. |  | String |
| **credentials** (security) | **Autowired** To use a com.azure.storage.common.StorageSharedKeyCredential, which holds the account name and an account key of the storage account, when credentialType is SHARED\_KEY\_CREDENTIAL or SHARED\_ACCOUNT\_KEY. When it is set, the accountName and accessKey options are not used to authenticate. Not used when serviceClient is set. |  | StorageSharedKeyCredential |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.azure-storage-queue.`

All 18 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (common) | The configuration that each endpoint of the component starts from, as a copy. The options of the endpoint replace its values. |  | QueueConfiguration |
| **credentialType** (common) | 
How the client authenticates when serviceClient is not set. SHARED\_ACCOUNT\_KEY and SHARED\_KEY\_CREDENTIAL both use the credentials option if it is set, and otherwise accountName and accessKey. AZURE\_IDENTITY uses the DefaultAzureCredential of azure-identity, which takes the identity from environment variables, a managed identity or a developer tool login. If not set, SHARED\_KEY\_CREDENTIAL is used when credentials is set, and otherwise SHARED\_ACCOUNT\_KEY. The endpoint fails to start with any other value.

Enum values:

-   SHARED\_ACCOUNT\_KEY
    
-   SHARED\_KEY\_CREDENTIAL
    
-   AZURE\_IDENTITY
    





 | SHARED\_ACCOUNT\_KEY | CredentialType |
| **serviceClient** (common) | **Autowired** To use a custom com.azure.storage.queue.QueueServiceClient for the requests to the queue service. When this option is set or autowired, the client brings the address and the authentication, and the accountName, credentialType, accessKey and credentials options are not used to connect. |  | QueueServiceClient |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **createQueue** (producer) | Whether sendMessage first creates the queue if it does not exist, with the metadata of the CamelAzureStorageQueueMetadata header. The CamelAzureStorageQueueCreateQueue header replaces this option. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 

The operation that the producer performs. The CamelAzureStorageQueueOperation header replaces this option. If neither is set, the producer performs sendMessage.

Enum values:

-   listQueues
    
-   createQueue
    
-   deleteQueue
    
-   clearQueue
    
-   sendMessage
    
-   deleteMessage
    
-   receiveMessages
    
-   peekMessages
    
-   updateMessage
    





 | sendMessage | QueueOperationDefinition |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **maxMessages** (queue) | The maximum number of messages to receive, from 1 to 32: in each poll of the consumer, and for receiveMessages and peekMessages. The CamelAzureStorageQueueMaxMessages header replaces this option for the producer. | 1 | Integer |
| **messageId** (queue) | The ID of the message that deleteMessage or updateMessage changes. The CamelAzureStorageQueueMessageId header, which the consumer and sendMessage set, replaces this option. |  | String |
| **popReceipt** (queue) | The pop receipt of the message that deleteMessage or updateMessage changes, which must be the latest pop receipt of that message. The CamelAzureStorageQueuePopReceipt header, which the consumer, sendMessage and updateMessage set to the pop receipt they get, replaces this option. |  | String |
| **timeout** (queue) | The time, for example PT10S or 10s, within which each request of the producer and the consumer to the queue service must complete, or it fails with an exception. If not set, only the timeouts of the HTTP client apply. The CamelAzureStorageQueueTimeout header replaces this option for the producer. |  | Duration |
| **timeToLive** (queue) | How long the message that sendMessage sends stays in the queue, for example P2D or 12h, in whole seconds. If not set, the queue service keeps it for 7 days, and PT-1S keeps it until it is deleted. The CamelAzureStorageQueueTimeToLive header replaces this option. |  | Duration |
| **visibilityTimeout** (queue) | How long a message stays invisible in the queue, for example PT30S or 30s, in whole seconds and at most 7 days. sendMessage hides the message it sends for this long, or not at all if not set, and updateMessage, which requires it, hides the message for this long from the update. receiveMessages and the consumer hide each message they receive for this long, or 30 seconds if not set, and the consumer receives a message again after this time if its exchange failed. The CamelAzureStorageQueueVisibilityTimeout header replaces this option for the producer. |  | Duration |
| **accessKey** (security) | The account key of the storage account, which authenticates the client together with accountName when credentialType is SHARED\_ACCOUNT\_KEY or SHARED\_KEY\_CREDENTIAL. Not used when the credentials option or the serviceClient option is set. |  | String |
| **credentials** (security) | **Autowired** To use a com.azure.storage.common.StorageSharedKeyCredential, which holds the account name and an account key of the storage account, when credentialType is SHARED\_KEY\_CREDENTIAL or SHARED\_ACCOUNT\_KEY. When it is set, the accountName and accessKey options are not used to authenticate. Not used when serviceClient is set. |  | StorageSharedKeyCredential |

## Message Headers

The Azure Storage Queue Service component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAzureStorageQueueRawHttpHeaders** (common) Constant: [`RAW_HTTP_HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#RAW_HTTP_HEADERS) | The HTTP headers of the response of the queue service, as a com.azure.core.http.HttpHeaders. The producer sets it for each operation except listQueues, receiveMessages and peekMessages. |  | HttpHeaders |
| **CamelAzureStorageQueueMetadata** (producer) Constant: [`METADATA`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#METADATA) | The metadata of the queue that createQueue creates, or that sendMessage creates when createQueue is true. sendMessage does not change the metadata of a queue that already exists. |  | Map |
| **CamelAzureStorageQueueMessageId** (common) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#MESSAGE_ID) | The ID of the message. The consumer sets it for each message it receives, and sendMessage for the message it sends. It replaces the messageId option for deleteMessage and updateMessage. |  | String |
| **CamelAzureStorageQueueInsertionTime** (common) Constant: [`INSERTION_TIME`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#INSERTION_TIME) | The time the message was added to the queue. The consumer and sendMessage set it. |  | OffsetDateTime |
| **CamelMessageTimestamp** (common) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#MESSAGE_TIMESTAMP) | The time the message was added to the queue, in milliseconds since the epoch, with second precision (the last three digits are always 0). The consumer and sendMessage set it together with CamelAzureStorageQueueInsertionTime. |  | long |
| **CamelAzureStorageQueueExpirationTime** (common) Constant: [`EXPIRATION_TIME`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#EXPIRATION_TIME) | The time the message expires and the queue service deletes it. The consumer and sendMessage set it. |  | OffsetDateTime |
| **CamelAzureStorageQueuePopReceipt** (common) Constant: [`POP_RECEIPT`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#POP_RECEIPT) | The pop receipt of the message, which deleteMessage and updateMessage need, and which is no longer valid once the message is received again or updated. The consumer, sendMessage and updateMessage set it to the pop receipt they get. It replaces the popReceipt option for deleteMessage and updateMessage. |  | String |
| **CamelAzureStorageQueueTimeNextVisible** (common) Constant: [`TIME_NEXT_VISIBLE`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#TIME_NEXT_VISIBLE) | The time the message becomes visible in the queue again. The consumer, sendMessage and updateMessage set it. |  | OffsetDateTime |
| **CamelAzureStorageQueueDequeueCount** (common) Constant: [`DEQUEUE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#DEQUEUE_COUNT) | The number of times the message has been received from the queue, this time included. The consumer sets it. |  | long |
| **CamelAzureStorageQueueConsumedQueueName** (consumer) Constant: [`CONSUMED_QUEUE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#CONSUMED_QUEUE_NAME) | The name of the queue the message was received from. It is not the CamelAzureStorageQueueName header, which overrides the queue of a producer. |  | String |
| **CamelAzureStorageQueueOperation** (producer) Constant: [`QUEUE_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#QUEUE_OPERATION) | 
The operation that the producer performs. It replaces the operation option.

Enum values:

-   listQueues
    
-   createQueue
    
-   deleteQueue
    
-   clearQueue
    
-   sendMessage
    
-   deleteMessage
    
-   receiveMessages
    
-   peekMessages
    
-   updateMessage
    





 |  | QueueOperationDefinition |
| **CamelAzureStorageQueueName** (producer) Constant: [`QUEUE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#QUEUE_NAME) | The name of the queue for the producer. It replaces the queueName option. |  | String |
| **CamelAzureStorageQueueSegmentOptions** (producer) Constant: [`QUEUES_SEGMENT_OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#QUEUES_SEGMENT_OPTIONS) | The options of listQueues: the prefix of the names of the queues to list, whether to include the metadata of each queue, and the number of queues per page. If not set, listQueues lists all queues without their metadata. |  | QueuesSegmentOptions |
| **CamelAzureStorageQueueTimeout** (producer) Constant: [`TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#TIMEOUT) | The time within which each request of the producer to the queue service must complete, or it fails with an exception. It replaces the timeout option. |  | Duration |
| **CamelAzureStorageQueueMaxMessages** (producer) Constant: [`MAX_MESSAGES`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#MAX_MESSAGES) | The maximum number of messages that receiveMessages or peekMessages returns, from 1 to 32. It replaces the maxMessages option. |  | Integer |
| **CamelAzureStorageQueueVisibilityTimeout** (producer) Constant: [`VISIBILITY_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#VISIBILITY_TIMEOUT) | How long the message stays invisible in the queue, at most 7 days: the message that sendMessage sends, each message that receiveMessages receives, or the message that updateMessage updates, for which it is required. It replaces the visibilityTimeout option. |  | Duration |
| **CamelAzureStorageQueueTimeToLive** (producer) Constant: [`TIME_TO_LIVE`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#TIME_TO_LIVE) | How long the message that sendMessage sends stays in the queue, where PT-1S keeps it until it is deleted. It replaces the timeToLive option. |  | Duration |
| **CamelAzureStorageQueueCreateQueue** (producer) Constant: [`CREATE_QUEUE`](https://javadoc.io/doc/org.apache.camel/camel-azure-storage-queue/latest/org/apache/camel/component/azure/storage/queue/QueueConstants.html#CREATE_QUEUE) | Whether sendMessage first creates the queue if it does not exist. It replaces the createQueue option. |  | boolean |

## Message Body

The message body at each side of the Azure Storage Queue Service component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `stream` or `null` | The text of the queue message as a stream, with its id and pop receipt in headers; no body for a message without text. |
| **Producer input** | `text`, `bytes`, `stream` or `file` | 
The text of the message for sendMessage, the default, and updateMessage: bytes, a stream or a file are read as text, and a Map or a POJO is sent as its toString(): marshal it first. sendMessage fails without a body, and updateMessage then changes only the visibility. The other operations do not use the body.

-   With `operation=updateMessage`: `text`, `bytes`, `stream`, `file` or `null`
    
-   With `operation=listQueues`: `any`
    
-   With `operation=createQueue`: `any`
    
-   With `operation=deleteQueue`: `any`
    
-   With `operation=clearQueue`: `any`
    
-   With `operation=deleteMessage`: `any`
    
-   With `operation=receiveMessages`: `any`
    
-   With `operation=peekMessages`: `any`
    





 |
| **Producer output** | `value` (`java.lang.Boolean`) | 

true after sendMessage, the default, and the operations that create, clear, update or delete, with their results in headers, such as the id and the pop receipt of the message sent. A List of the items of the SDK for listQueues, receiveMessages and peekMessages.

-   With `operation=listQueues`: `list` (`java.util.List<com.azure.storage.queue.models.QueueItem>`)
    
-   With `operation=receiveMessages`: `list` (`java.util.List<com.azure.storage.queue.models.QueueMessageItem>`)
    
-   With `operation=peekMessages`: `list` (`java.util.List<com.azure.storage.queue.models.PeekedMessageItem>`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).