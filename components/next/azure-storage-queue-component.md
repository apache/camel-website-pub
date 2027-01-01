# Azure Storage Queue Service

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send messages to a queue of Azure Queue Storage, and work through them one by one.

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

Jump to: [Endpoint Options](#_generated_endpoint) (35) | [Component Options](#_generated_component) (18) | [Message Headers](#_generated_headers) (18) | [Message Body](#_generated_body)

## Example

The first route sends a message, and the second one gets it:

**Java**

```java
from("direct:order")
    .to("azure-storage-queue:myaccount/orders?createQueue=true");

from("azure-storage-queue:myaccount/orders")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:order"/>
    <to uri="azure-storage-queue:myaccount/orders?createQueue=true"/>
  </route>
  <route>
    <from uri="azure-storage-queue:myaccount/orders"/>
    <log message="${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: azure-storage-queue:myaccount/orders
            parameters:
              createQueue: true
- route:
    from:
      uri: azure-storage-queue:myaccount/orders
      steps:
        - log:
            message: "${body}"
```

After the colon, you have the name of the storage account and of the queue. With `createQueue=true`, Camel creates the queue when it is not there. A consumer never creates it: it logs one warning, and waits until the queue exists.

Camel sends the body as text, with up to 64 KB. For larger data, put it into [Blob Storage](azure-storage-blob-component.md), and send only the name.

> **Caution**
> After the step that sends, the body is `true`, and no longer your message.

> **Tip**
> This queue is simple and cheap. For topics, sessions, a dead letter queue, or messages in the right order, use [Service Bus](azure-servicebus-component.md).

## When Something Goes Wrong

While your route works, the message is hidden from others. When the route is done, Camel deletes the message. When it fails, the message comes again after the time `visibilityTimeout`, which is 30 seconds by default.

> **Warning**
> When your route needs longer than the `visibilityTimeout`, the message comes again while the route still works on it. So make it longer than your slowest message needs, also when Camel gets more than one message at once.

Azure sends a message that always fails again and again, until it is 7 days old. It has no dead letter queue here. So move such a message away yourself. The header `CamelAzureStorageQueueDequeueCount` says how often it has come:

**Java**

```java
from("azure-storage-queue:myaccount/orders?visibilityTimeout=5m")
    .choice()
        .when(simple("${header.CamelAzureStorageQueueDequeueCount} > 5"))
            .to("azure-storage-queue:myaccount/orders-poison?createQueue=true")
        .otherwise()
            .to("bean:orders");
```

**XML**

```xml
<route>
  <from uri="azure-storage-queue:myaccount/orders?visibilityTimeout=5m"/>
  <choice>
    <when>
      <simple>${header.CamelAzureStorageQueueDequeueCount} &gt; 5</simple>
      <to uri="azure-storage-queue:myaccount/orders-poison?createQueue=true"/>
    </when>
    <otherwise>
      <to uri="bean:orders"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-storage-queue:myaccount/orders
      parameters:
        visibilityTimeout: 5m
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelAzureStorageQueueDequeueCount} > 5"
                steps:
                  - to:
                      uri: azure-storage-queue:myaccount/orders-poison
                      parameters:
                        createQueue: true
            otherwise:
              steps:
                - to:
                    uri: bean:orders
```

> **Note**
> When your error handler deals with the error, such as a [Dead Letter Channel](eips/dead-letter-channel.md), the route counts as done, and the message is deleted.

## More Messages at Once

By default, Camel asks for one message, twice a second. With `maxMessages`, it gets up to 32 at once, and works on them one after the other:

**Java**

```java
from("azure-storage-queue:myaccount/orders?maxMessages=32"
        + "&visibilityTimeout=10m&greedy=true")
    .to("bean:orders");
```

**XML**

```xml
<route>
  <from uri="azure-storage-queue:myaccount/orders?maxMessages=32&amp;visibilityTimeout=10m&amp;greedy=true"/>
  <to uri="bean:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-storage-queue:myaccount/orders
      parameters:
        maxMessages: 32
        visibilityTimeout: 10m
        greedy: true
      steps:
        - to:
            uri: bean:orders
```

With `greedy=true`, Camel asks again at once when it got messages. Each question costs a little, also when the queue is empty, so use a longer `delay` for a queue that is seldom used, such as `delay=10s`.

You can start several instances of your application. Each message goes to one of them.

## Login

Tell Camel to log in the same way as the Azure command line:

```properties
camel.component.azure-storage-queue.credential-type = AZURE_IDENTITY
```

This works on your own machine after `az login`, and in Azure with the managed identity of the place where it runs. Your user or the identity needs the role _Storage Queue Data Contributor_. The role _Owner_ is not enough.

Without this line, Camel wants the key of the account, in the option `accessKey`.

See [Login](azure-summary.md#_login) on the Azure page for the details.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like Azure. It needs Docker:

```bash
camel infra run azure storage-queue --background
```

Put a client for it into a file `local.camel.yaml`. Camel uses it as it is the only one:

```yaml
- beans:
    - name: local
      type: com.azure.storage.queue.QueueServiceClient
      builderClass: com.azure.storage.queue.QueueServiceClientBuilder
      builderMethod: buildClient
      properties:
        connectionString: "DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;QueueEndpoint=http://localhost:4577/devstoreaccount1-queue;"
```

The name of the account is `devstoreaccount1`, so write it into your endpoints, such as `azure-storage-queue:devstoreaccount1/orders`. Then run both files together: `camel run local.camel.yaml orders.camel.yaml`. This also works with a route in Java or XML.

## All Operations

Set the operation with the option `operation`, or for one message with the header `CamelAzureStorageQueueOperation`. The header `CamelAzureStorageQueueName` replaces the queue of the endpoint.

 
| Operation | What it does |
| --- | --- |
| **Messages** |
| `sendMessage` (the default) | Sends the body. `visibilityTimeout=1h` hides the message for the first hour, and `timeToLive=1d` deletes it after one day. The default is 7 days |
| `receiveMessages` | Gets up to `maxMessages` messages, and hides them. Camel does not delete them, so do this with `deleteMessage` |
| `peekMessages` | Looks at the first messages, without hiding them |
| `updateMessage` | Changes the text of a message, and hides it for `visibilityTimeout`, which is required |
| `deleteMessage` | Deletes a message |
| **Queues** |
| `createQueue`, `deleteQueue` | Creates or deletes the queue |
| `clearQueue` | Deletes all messages of the queue |
| `listQueues` | Lists the queues of the account |

`updateMessage` and `deleteMessage` need the headers `CamelAzureStorageQueueMessageId` and `CamelAzureStorageQueuePopReceipt`. The consumer and `sendMessage` set them. This route sends a reminder for tomorrow, and could delete it later with these two values:

**Java**

```java
from("direct:remind")
    .to("azure-storage-queue:myaccount/reminders?visibilityTimeout=1d"
        + "&timeToLive=3d")
    .log("${header.CamelAzureStorageQueueMessageId} ${header.CamelAzureStorageQueuePopReceipt}");
```

**XML**

```xml
<route>
  <from uri="direct:remind"/>
  <to uri="azure-storage-queue:myaccount/reminders?visibilityTimeout=1d&amp;timeToLive=3d"/>
  <log message="${header.CamelAzureStorageQueueMessageId} ${header.CamelAzureStorageQueuePopReceipt}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:remind
      steps:
        - to:
            uri: azure-storage-queue:myaccount/reminders
            parameters:
              visibilityTimeout: 1d
              timeToLive: 3d
        - log:
            message: "${header.CamelAzureStorageQueueMessageId} ${header.CamelAzureStorageQueuePopReceipt}"
```

## Your Own Client

When there is exactly one `QueueServiceClient` in the registry, Camel uses it. When you have more, choose one with `serviceClient=#myClient`. See [Your Own Client](azure-summary.md#_your_own_client) on the Azure page.

You need this when you share a queue with Azure Functions. Functions expect the text in Base64, and Camel sends it as it is. This client does both directions in Base64:

_Java-only: the client is an object of the Azure library_

```java
import com.azure.identity.DefaultAzureCredentialBuilder;
import com.azure.storage.queue.QueueMessageEncoding;
import com.azure.storage.queue.QueueServiceClient;
import com.azure.storage.queue.QueueServiceClientBuilder;
import org.apache.camel.BindToRegistry;

public class MyQueues {

    @BindToRegistry
    public QueueServiceClient queues() {
        return new QueueServiceClientBuilder()
            .endpoint("https://myaccount.queue.core.windows.net")
            .credential(new DefaultAzureCredentialBuilder().build())
            .messageEncoding(QueueMessageEncoding.BASE64)
            .buildClient();
    }
}
```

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