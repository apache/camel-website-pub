# Azure ServiceBus

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send messages to the queues and topics of Azure Service Bus, and work through them.

-   **Category**: Cloud, Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 3.12
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/azure-servicebus.md), [Quarkus](../../camel-quarkus/next/reference/extensions/azure-servicebus.md) (JVM and native)
-   **Secrets**: [`tokenCredential`](#_endpoint_query_option_tokenCredential), [`connectionString`](#_endpoint_query_option_connectionString)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run azure service-bus` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-azure-servicebus</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-azure-servicebus-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-azure-servicebus</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-azure-servicebus` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (32) | [Component Options](#_generated_component) (31) | [Message Headers](#_generated_headers) (27) | [Message Body](#_generated_body)

## Example

The first route sends a message to a queue, and the second one gets it:

**Java**

```java
from("direct:order")
    .to("azure-servicebus:orders");

from("azure-servicebus:orders")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:order"/>
    <to uri="azure-servicebus:orders"/>
  </route>
  <route>
    <from uri="azure-servicebus:orders"/>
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
            uri: azure-servicebus:orders
- route:
    from:
      uri: azure-servicebus:orders
      steps:
        - log:
            message: "${body}"
```

After the colon, you have the name of the queue. It must exist, as Camel does not create it. Which Service Bus this is, you say once in `application.properties`:

```properties
camel.component.azure-servicebus.credential-type = AZURE_IDENTITY
camel.component.azure-servicebus.fully-qualified-namespace = myname.servicebus.windows.net
```

See [Login](#_login) for what you need for this.

> **Tip**
> For a simple queue that costs less, there is [Storage Queue](azure-storage-queue-component.md).

## Topics

With a topic, several applications get the same message. Each one has its own _subscription_:

**Java**

```java
from("direct:news")
    .to("azure-servicebus:news?serviceBusType=topic");

from("azure-servicebus:news?serviceBusType=topic&subscriptionName=mail")
    .log("${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:news"/>
    <to uri="azure-servicebus:news?serviceBusType=topic"/>
  </route>
  <route>
    <from uri="azure-servicebus:news?serviceBusType=topic&amp;subscriptionName=mail"/>
    <log message="${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:news
      steps:
        - to:
            uri: azure-servicebus:news
            parameters:
              serviceBusType: topic
- route:
    from:
      uri: azure-servicebus:news
      parameters:
        serviceBusType: topic
        subscriptionName: mail
      steps:
        - log:
            message: "${body}"
```

The topic and the subscription must exist. Several instances of one application use the same subscription, and share the messages.

## When Something Goes Wrong

While your route works, Service Bus keeps the message locked, so nobody else gets it. What happens then depends on two options:

  
| Option | The route worked | The route failed |
| --- | --- | --- |
| None | The message is deleted | The message comes again at once, 10 times by default. Then Service Bus moves it to the dead letter queue |
| `enableDeadLettering=true` | The message is deleted | Camel moves the message to the dead letter queue the first time, with the error as the reason |
| `serviceBusReceiveMode=RECEIVE_AND_DELETE` | The message is already deleted | **The message is lost**, as it is deleted before your route starts |
> **Note**
> There is no pause between these 10 times. When another system is down for a minute, all of them are used up in a moment. So let your [error handler](../../manual/error-handler.md) try again with a delay first.

When your error handler deals with the error, such as a [Dead Letter Channel](eips/dead-letter-channel.md), the route counts as done, and the message is deleted.

> **Warning**
> Camel keeps the lock for up to 5 minutes. When your route needs longer, somebody else gets the message too. Set `maxAutoLockRenewDuration=30m`, for example, to keep it for longer.

### Read the Dead Letter Queue

Each queue and each subscription has its own dead letter queue. This route reads it, and logs why each message is there:

**Java**

```java
from("azure-servicebus:orders?subQueue=DEAD_LETTER_QUEUE")
    .log("${header.CamelAzureServiceBusDeadLetterReason}: ${body}");
```

**XML**

```xml
<route>
  <from uri="azure-servicebus:orders?subQueue=DEAD_LETTER_QUEUE"/>
  <log message="${header.CamelAzureServiceBusDeadLetterReason}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-servicebus:orders
      parameters:
        subQueue: DEAD_LETTER_QUEUE
      steps:
        - log:
            message: "${header.CamelAzureServiceBusDeadLetterReason}: ${body}"
```

Service Bus never deletes these messages by itself. So look at them from time to time.

## In the Right Order

With _sessions_, messages that belong together come one after the other, in the order in which they were sent. Here, all messages of one customer are a session:

**Java**

```java
from("direct:change")
    .setHeader("CamelAzureServiceBusSessionId", simple("${header.customer}"))
    .to("azure-servicebus:changes");

from("azure-servicebus:changes?sessionEnabled=true&maxConcurrentSessions=8")
    .log("${header.CamelAzureServiceBusSessionId}: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:change"/>
    <setHeader name="CamelAzureServiceBusSessionId">
      <simple>${header.customer}</simple>
    </setHeader>
    <to uri="azure-servicebus:changes"/>
  </route>
  <route>
    <from uri="azure-servicebus:changes?sessionEnabled=true&amp;maxConcurrentSessions=8"/>
    <log message="${header.CamelAzureServiceBusSessionId}: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:change
      steps:
        - setHeader:
            name: CamelAzureServiceBusSessionId
            expression:
              simple:
                expression: "${header.customer}"
        - to:
            uri: azure-servicebus:changes
- route:
    from:
      uri: azure-servicebus:changes
      parameters:
        sessionEnabled: true
        maxConcurrentSessions: 8
      steps:
        - log:
            message: "${header.CamelAzureServiceBusSessionId}: ${body}"
```

The queue must be one with sessions. You choose this when you create it. With `maxConcurrentSessions=8`, Camel works on 8 customers at the same time, and by default on one.

When all messages of a route belong to the same session, use the option `sessionId` instead. The header comes first when you have both. The consumer sets it too, so a message keeps its session when your route sends it to another queue. Remove the header when you do not want this.

A session stays open until no message has come for some time. Set this time with `sessionIdleTimeout=30s`, for example. It must be longer than your slowest message needs when your route goes on in another thread, such as with `seda`. Otherwise, the session closes too early, and the message comes again.

## Send Later

With `producerOperation=scheduleMessages`, Service Bus keeps the message until the time that you set. Here, this is in one hour:

**Java**

```java
from("direct:remind")
    .setHeader("CamelAzureServiceBusScheduledEnqueueTime",
        simple("${date:now+1h:yyyy-MM-dd'T'HH:mm:ssXXX}"))
    .to("azure-servicebus:orders?producerOperation=scheduleMessages");
```

**XML**

```xml
<route>
  <from uri="direct:remind"/>
  <setHeader name="CamelAzureServiceBusScheduledEnqueueTime">
    <simple>${date:now+1h:yyyy-MM-dd'T'HH:mm:ssXXX}</simple>
  </setHeader>
  <to uri="azure-servicebus:orders?producerOperation=scheduleMessages"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:remind
      steps:
        - setHeader:
            name: CamelAzureServiceBusScheduledEnqueueTime
            expression:
              simple:
                expression: "${date:now+1h:yyyy-MM-dd'T'HH:mm:ssXXX}"
        - to:
            uri: azure-servicebus:orders
            parameters:
              producerOperation: scheduleMessages
```

The time needs an offset, such as `2027-06-30T18:00:00Z` or `2027-06-30T18:00:00+02:00`. Without `producerOperation=scheduleMessages`, Camel sends the message at once, and does not look at the time.

To cancel a message, you need its number. Camel puts the numbers into the header `CamelAzureServiceBusScheduledSequenceNumbers`, as a list with one number for each message. Keep them, and give them to a client of your own for the same queue, see [Your Own Client](#_custom_client_instance):

**Java**

```java
from("direct:cancel")
    .bean("orderSender", "cancelScheduledMessages("
        + "${header.CamelAzureServiceBusScheduledSequenceNumbers})");
```

**XML**

```xml
<route>
  <from uri="direct:cancel"/>
  <bean ref="orderSender" method="cancelScheduledMessages(${header.CamelAzureServiceBusScheduledSequenceNumbers})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:cancel
      steps:
        - bean:
            ref: orderSender
            method: cancelScheduledMessages(${header.CamelAzureServiceBusScheduledSequenceNumbers})
```

## More Messages at Once

By default, Camel works on one message after the other. With `maxConcurrentCalls`, it works on more at the same time:

**Java**

```java
from("azure-servicebus:orders?maxConcurrentCalls=10")
    .to("bean:orders");
```

**XML**

```xml
<route>
  <from uri="azure-servicebus:orders?maxConcurrentCalls=10"/>
  <to uri="bean:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-servicebus:orders
      parameters:
        maxConcurrentCalls: 10
      steps:
        - to:
            uri: bean:orders
```

When the body is a `List`, the producer sends one message for each element, all in one call.

Camel sends a text, and gets an object that it can turn into text or bytes. For a picture or another binary file, set `binary=true` on the producer.

## Headers

Your own headers go with the message as _application properties_, and are headers again on the other side. This works for text, numbers, `Boolean`, `Date` and `UUID`. Headers that start with `Camel` are not sent. To change which headers go with the message, set `headerFilterStrategy`.

For values of another type, such as an `OffsetDateTime`, put a `Map` into the header `CamelAzureServiceBusApplicationProperties`. Its entries are sent too.

The producer uses the header `CamelAzureServiceBusCorrelationId` as the correlation ID. It cannot set the message ID, the subject or the time to live. So use the settings of the queue for the time to live.

## Login

Tell Camel to log in the same way as the Azure command line, and the name of your Service Bus:

```properties
camel.component.azure-servicebus.credential-type = AZURE_IDENTITY
camel.component.azure-servicebus.fully-qualified-namespace = myname.servicebus.windows.net
```

This works on your own machine after `az login`, and in Azure with the managed identity of the place where it runs. It needs the role _Azure Service Bus Data Sender_ to send, and _Azure Service Bus Data Receiver_ to get messages. The role _Owner_ of the subscription is not enough.

Or use a connection string, which has a secret in it:

```properties
camel.component.azure-servicebus.connection-string = {{env:SERVICEBUS_CONNECTION}}
```

> **Caution**
> When you write a connection string into an endpoint, put it in `RAW()`. Otherwise, a plus sign in the key becomes a space, and the login fails with `InvalidSignature`.

See [Login](azure-summary.md#_login) on the Azure page for the details, such as an app registration with a client secret.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like Azure. It needs Docker:

```bash
camel infra run azure service-bus
```

The command prints a `connectionString`. Put it into your `application.properties`:

```properties
camel.component.azure-servicebus.connection-string = Endpoint=sb://localhost:32865;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=SAS_KEY_VALUE;UseDevelopmentEmulator=true;
```

The port is a new one each time. The server has these names, so use them in your endpoints:

 
| Kind | Name |
| --- | --- |
| Queue | `camelTestQueue` |
| Queue with sessions | `camelTestQueueSessions` |
| Topic | `camelTestTopic`, with the subscription `camelTestSubscription` |

It cannot send messages later, so `scheduleMessages` fails here.

## Your Own Client

You seldom need this, as there are options for a proxy (`proxyOptions`), for trying again (`amqpRetryOptions`), and for the port 443 when a firewall blocks the other one (`amqpTransportType=AMQP_WEB_SOCKETS`).

To send with a client of your own, put a `ServiceBusSenderClient` into the registry, and name it in the endpoint:

**Java**

```java
from("direct:start")
    .to("azure-servicebus:orders?senderClient=#orderSender");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="azure-servicebus:orders?senderClient=#orderSender"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: azure-servicebus:orders
            parameters:
              senderClient: "#orderSender"
```

The client sends to the queue or topic that it was made for, whatever name is in the endpoint. So Camel does not use it by itself, as it does for the other components of Azure.

> **Warning**
> Do not use the option `processorClient`, which is deprecated. Such a client gives the messages to its own code, and not to your route.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Azure ServiceBus endpoint is configured using URI syntax:

```
azure-servicebus:topicOrQueueName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **topicOrQueueName** (common) | The name of the queue or topic to send to or receive from, as set by serviceBusType. To receive from a topic, also set subscriptionName. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **amqpRetryOptions** (common) | The AmqpRetryOptions of the Service Bus clients: the retry mode, the maximum number of retries, the delay and maximum delay between retries, and the try timeout of an operation. When not set, the SDK retries 3 times with an exponential delay from 0.8 seconds up to 1 minute, and a try timeout of 60 seconds. |  | AmqpRetryOptions |
| **amqpTransportType** (common) | 
The AmqpTransportType of the connection to Service Bus: AMQP (AMQP over TLS on port 5671) or AMQP\_WEB\_SOCKETS (AMQP over web sockets on port 443, needed with proxyOptions or when port 5671 is blocked).

Enum values:

-   Amqp
    
-   AmqpWebSockets
    





 | Amqp | AmqpTransportType |
| **clientOptions** (common) | The ClientOptions of the Service Bus clients: the application id that is sent in the user agent, and the tracing and metrics options. An AmqpClientOptions also sets the identifier of the clients. |  | ClientOptions |
| **headerFilterStrategy** (common) | The HeaderFilterStrategy that decides which Camel message headers the producer sends as application properties of the message, and which application properties of a received message the consumer sets as headers. The default leaves out names that start with Camel or camel, and the producer sends only headers with a value of type String, Boolean, Byte, Short, Integer, Long, Float, Double, Character, Date or UUID. |  | HeaderFilterStrategy |
| **proxyOptions** (common) | The ProxyOptions of the proxy to connect to Service Bus through, for the producer and the consumer. A proxy needs amqpTransportType AMQP\_WEB\_SOCKETS: with AMQP the client fails to build. When not set, the SDK uses a proxy from its environment configuration, if one is configured. |  | ProxyOptions |
| **serviceBusType** (common) | 

**Required** Whether topicOrQueueName is the name of a queue or of a topic. The consumer of a topic receives from the subscription set in subscriptionName.

Enum values:

-   queue
    
-   topic
    





 | queue | ServiceBusType |
| **enableDeadLettering** (consumer) | Dead-letters the message of a failed exchange instead of abandoning it, with the exception as the dead-letter reason and its stack trace as the error description. The message goes to the dead-letter queue of the queue or subscription it was received from. Applies only in PEEK\_LOCK receive mode, and not when reading a sub-queue (subQueue), where the message is abandoned. | false | boolean |
| **maxAutoLockRenewDuration** (consumer) | How long the consumer keeps renewing the lock of a message while its exchange is in progress, in PEEK\_LOCK receive mode, as a duration (such as 10m or PT10M) or in milliseconds. The lock is renewed shortly before it expires, until the exchange completes or this time has passed. 0 turns renewal off, so Service Bus delivers a message again when its exchange takes longer than the lock duration of the queue or subscription. With sessionEnabled, it is how long the SDK keeps renewing the session lock instead. Not used in RECEIVE\_AND\_DELETE receive mode. | 300000 | long |
| **maxConcurrentCalls** (consumer) | The maximum number of messages that the processor client hands to the route at the same time (concurrent calls of its message callback), at least 1. With sessionEnabled it is per session, so up to maxConcurrentSessions times maxConcurrentCalls messages. A call ends when the route continues asynchronously, so an asynchronous route can have more exchanges in flight. | 1 | int |
| **maxConcurrentSessions** (consumer) | The maximum number of sessions the consumer processes at the same time, each with up to maxConcurrentCalls messages at the same time. Only used when sessionEnabled is true. | 1 | int |
| **prefetchCount** (consumer) | The number of messages the processor client fetches from Service Bus ahead of the ones it is processing. 0 (the default) turns prefetch off: the consumer asks for a message only when a call is free to process it. In PEEK\_LOCK receive mode, the lock of a prefetched message already runs while the message waits in the buffer. |  | int |
| **processorClient** (consumer) | **Deprecated** A ServiceBusProcessorClient to use instead of one that the consumer builds. The consumer only starts it, and stops it (without closing it) when the consumer stops: the client hands its messages to the processMessage callback it was built with, not to the route, and the consumer options (such as serviceBusReceiveMode, maxAutoLockRenewDuration or enableDeadLettering) do not apply to it. Deprecation note: The route gets no message from this client. Remove the option and set the connection options on the endpoint: the consumer then builds a client that hands its messages to the route. |  | ServiceBusProcessorClient |
| **serviceBusReceiveMode** (consumer) | 

How the consumer receives messages. PEEK\_LOCK: Service Bus locks each message, and the consumer completes it when its exchange succeeds, or abandons it (dead-letters it with enableDeadLettering) when the exchange fails, so that Service Bus delivers it again, up to the maximum delivery count of the queue or subscription. RECEIVE\_AND\_DELETE: Service Bus deletes each message when it delivers it, so the message of a failed exchange is lost.

Enum values:

-   PEEK\_LOCK
    
-   RECEIVE\_AND\_DELETE
    





 | PEEK\_LOCK | ServiceBusReceiveMode |
| **sessionEnabled** (consumer) | Whether the consumer receives from a session-enabled queue or subscription, with a session processor client: it locks a session and receives the messages of that session in order, up to maxConcurrentSessions sessions at the same time. Needed to receive from a session-enabled queue or subscription. | false | boolean |
| **sessionIdleTimeout** (consumer) | How long a session-enabled consumer waits for the next message of a session before it closes the session and tries to lock another one, as a duration (such as 30s or PT30S) or in milliseconds. 0 or less (the default is -1) keeps the default of the Service Bus SDK. Only used when sessionEnabled is true. An idle session holds one of the maxConcurrentSessions slots for this long, so use a value that just covers the slowest asynchronous route. | \-1 | long |
| **subQueue** (consumer) | 

The sub-queue of the queue or subscription to receive from: DEAD\_LETTER\_QUEUE (the dead-letter queue) or TRANSFER\_DEAD\_LETTER\_QUEUE (the transfer dead-letter queue). When not set, or NONE, the consumer receives from the queue or subscription itself.

Enum values:

-   NONE
    
-   DEAD\_LETTER\_QUEUE
    
-   TRANSFER\_DEAD\_LETTER\_QUEUE
    





 |  | SubQueue |
| **subscriptionName** (consumer) | Sets the name of the subscription in the topic to listen to. topicOrQueueName and serviceBusType=topic must also be set. This property is required if serviceBusType=topic and the consumer is in use. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **binary** (producer) | Whether the producer sends the body as bytes: a stream or a file (File or Path) as read, and any other body converted to byte\[\]. When false, the body is converted to a String. A BinaryData body is sent as it is either way. Applies to each element of a List body too. | false | boolean |
| **producerOperation** (producer) | 

The operation of the producer: sendMessages sends the message (or each element of a List body) at once, scheduleMessages schedules it to be enqueued at scheduledEnqueueTime. The CamelAzureServiceBusProducerOperation header overrides it.

Enum values:

-   sendMessages
    
-   scheduleMessages
    





 | sendMessages | ServiceBusProducerOperationDefinition |
| **scheduledEnqueueTime** (producer) | Sets OffsetDateTime at which the message should appear in the Service Bus queue or topic. Used only by the scheduleMessages producer operation; sendMessages sends the message at once. In an endpoint URI or a property use an ISO-8601 date-time with an offset, such as 2026-11-18T22:00:00Z or 2026-11-18T23:00:00+01:00. |  | OffsetDateTime |
| **senderClient** (producer) | A ServiceBusSenderClient to use instead of one that the producer builds. It sends to the queue or topic it was built for, so the connection options (such as connectionString, serviceBusType and topicOrQueueName) do not apply to it, and the producer does not close it. |  | ServiceBusSenderClient |
| **serviceBusTransactionContext** (producer) | The ServiceBusTransactionContext (the id of a transaction created with createTransaction() of a Service Bus client) to send or schedule the messages in. The producer does not commit or roll back the transaction. The CamelAzureServiceBusServiceBusTransactionContext header overrides it. |  | ServiceBusTransactionContext |
| **sessionId** (producer) | The session id that the producer sets on every message it sends, as a session-enabled queue or topic needs one. The CamelAzureServiceBusSessionId header overrides it. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **connectionString** (security) | Sets the connection string for a Service Bus namespace or a specific Service Bus resource. Connection strings commonly contain characters with a special meaning in URIs (the SharedAccessKey is a Base64 value that may contain plus, slash or equals characters): when configuring the connection string directly in an endpoint URI, wrap the value with RAW() so it is not URI-decoded. |  | String |
| **credentialType** (security) | 

Determines the credential strategy to adopt: CONNECTION\_STRING, TOKEN\_CREDENTIAL with the tokenCredential option, or AZURE\_IDENTITY with a DefaultAzureCredential: the tokenCredential option when it is set, otherwise a new one. When not set, it is TOKEN\_CREDENTIAL (or AZURE\_IDENTITY for a DefaultAzureCredential) when tokenCredential is set, else CONNECTION\_STRING.

Enum values:

-   AZURE\_IDENTITY
    
-   CONNECTION\_STRING
    
-   TOKEN\_CREDENTIAL
    





 | CONNECTION\_STRING | CredentialType |
| **fullyQualifiedNamespace** (security) | The fully qualified namespace of the Service Bus, such as mynamespace.servicebus.windows.net, to connect to with credentialType TOKEN\_CREDENTIAL or AZURE\_IDENTITY. Not used to connect with CONNECTION\_STRING, where the connection string holds the namespace. |  | String |
| **tokenCredential** (security) | **Autowired** The com.azure.core.credential.TokenCredential to authenticate with Microsoft Entra ID, for credentialType TOKEN\_CREDENTIAL or AZURE\_IDENTITY. A DefaultAzureCredential built with a managed identity client id or a tenant id is used as it is. |  | TokenCredential |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.azure-servicebus.`

All 31 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **amqpRetryOptions** (common) | The AmqpRetryOptions of the Service Bus clients: the retry mode, the maximum number of retries, the delay and maximum delay between retries, and the try timeout of an operation. When not set, the SDK retries 3 times with an exponential delay from 0.8 seconds up to 1 minute, and a try timeout of 60 seconds. |  | AmqpRetryOptions |
| **amqpTransportType** (common) | 
The AmqpTransportType of the connection to Service Bus: AMQP (AMQP over TLS on port 5671) or AMQP\_WEB\_SOCKETS (AMQP over web sockets on port 443, needed with proxyOptions or when port 5671 is blocked).

Enum values:

-   Amqp
    
-   AmqpWebSockets
    





 | Amqp | AmqpTransportType |
| **clientOptions** (common) | The ClientOptions of the Service Bus clients: the application id that is sent in the user agent, and the tracing and metrics options. An AmqpClientOptions also sets the identifier of the clients. |  | ClientOptions |
| **configuration** (common) | The configuration that the endpoints of this component start from: each endpoint uses a copy of it, with the options of its URI set on top. |  | ServiceBusConfiguration |
| **headerFilterStrategy** (common) | The HeaderFilterStrategy that decides which Camel message headers the producer sends as application properties of the message, and which application properties of a received message the consumer sets as headers. The default leaves out names that start with Camel or camel, and the producer sends only headers with a value of type String, Boolean, Byte, Short, Integer, Long, Float, Double, Character, Date or UUID. |  | HeaderFilterStrategy |
| **proxyOptions** (common) | The ProxyOptions of the proxy to connect to Service Bus through, for the producer and the consumer. A proxy needs amqpTransportType AMQP\_WEB\_SOCKETS: with AMQP the client fails to build. When not set, the SDK uses a proxy from its environment configuration, if one is configured. |  | ProxyOptions |
| **serviceBusType** (common) | 

**Required** Whether topicOrQueueName is the name of a queue or of a topic. The consumer of a topic receives from the subscription set in subscriptionName.

Enum values:

-   queue
    
-   topic
    





 | queue | ServiceBusType |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **enableDeadLettering** (consumer) | Dead-letters the message of a failed exchange instead of abandoning it, with the exception as the dead-letter reason and its stack trace as the error description. The message goes to the dead-letter queue of the queue or subscription it was received from. Applies only in PEEK\_LOCK receive mode, and not when reading a sub-queue (subQueue), where the message is abandoned. | false | boolean |
| **maxAutoLockRenewDuration** (consumer) | How long the consumer keeps renewing the lock of a message while its exchange is in progress, in PEEK\_LOCK receive mode, as a duration (such as 10m or PT10M) or in milliseconds. The lock is renewed shortly before it expires, until the exchange completes or this time has passed. 0 turns renewal off, so Service Bus delivers a message again when its exchange takes longer than the lock duration of the queue or subscription. With sessionEnabled, it is how long the SDK keeps renewing the session lock instead. Not used in RECEIVE\_AND\_DELETE receive mode. | 300000 | long |
| **maxConcurrentCalls** (consumer) | The maximum number of messages that the processor client hands to the route at the same time (concurrent calls of its message callback), at least 1. With sessionEnabled it is per session, so up to maxConcurrentSessions times maxConcurrentCalls messages. A call ends when the route continues asynchronously, so an asynchronous route can have more exchanges in flight. | 1 | int |
| **maxConcurrentSessions** (consumer) | The maximum number of sessions the consumer processes at the same time, each with up to maxConcurrentCalls messages at the same time. Only used when sessionEnabled is true. | 1 | int |
| **prefetchCount** (consumer) | The number of messages the processor client fetches from Service Bus ahead of the ones it is processing. 0 (the default) turns prefetch off: the consumer asks for a message only when a call is free to process it. In PEEK\_LOCK receive mode, the lock of a prefetched message already runs while the message waits in the buffer. |  | int |
| **processorClient** (consumer) | **Deprecated** A ServiceBusProcessorClient to use instead of one that the consumer builds. The consumer only starts it, and stops it (without closing it) when the consumer stops: the client hands its messages to the processMessage callback it was built with, not to the route, and the consumer options (such as serviceBusReceiveMode, maxAutoLockRenewDuration or enableDeadLettering) do not apply to it. Deprecation note: The route gets no message from this client. Remove the option and set the connection options on the endpoint: the consumer then builds a client that hands its messages to the route. |  | ServiceBusProcessorClient |
| **serviceBusReceiveMode** (consumer) | 

How the consumer receives messages. PEEK\_LOCK: Service Bus locks each message, and the consumer completes it when its exchange succeeds, or abandons it (dead-letters it with enableDeadLettering) when the exchange fails, so that Service Bus delivers it again, up to the maximum delivery count of the queue or subscription. RECEIVE\_AND\_DELETE: Service Bus deletes each message when it delivers it, so the message of a failed exchange is lost.

Enum values:

-   PEEK\_LOCK
    
-   RECEIVE\_AND\_DELETE
    





 | PEEK\_LOCK | ServiceBusReceiveMode |
| **sessionEnabled** (consumer) | Whether the consumer receives from a session-enabled queue or subscription, with a session processor client: it locks a session and receives the messages of that session in order, up to maxConcurrentSessions sessions at the same time. Needed to receive from a session-enabled queue or subscription. | false | boolean |
| **sessionIdleTimeout** (consumer) | How long a session-enabled consumer waits for the next message of a session before it closes the session and tries to lock another one, as a duration (such as 30s or PT30S) or in milliseconds. 0 or less (the default is -1) keeps the default of the Service Bus SDK. Only used when sessionEnabled is true. An idle session holds one of the maxConcurrentSessions slots for this long, so use a value that just covers the slowest asynchronous route. | \-1 | long |
| **subQueue** (consumer) | 

The sub-queue of the queue or subscription to receive from: DEAD\_LETTER\_QUEUE (the dead-letter queue) or TRANSFER\_DEAD\_LETTER\_QUEUE (the transfer dead-letter queue). When not set, or NONE, the consumer receives from the queue or subscription itself.

Enum values:

-   NONE
    
-   DEAD\_LETTER\_QUEUE
    
-   TRANSFER\_DEAD\_LETTER\_QUEUE
    





 |  | SubQueue |
| **subscriptionName** (consumer) | Sets the name of the subscription in the topic to listen to. topicOrQueueName and serviceBusType=topic must also be set. This property is required if serviceBusType=topic and the consumer is in use. |  | String |
| **binary** (producer) | Whether the producer sends the body as bytes: a stream or a file (File or Path) as read, and any other body converted to byte\[\]. When false, the body is converted to a String. A BinaryData body is sent as it is either way. Applies to each element of a List body too. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **producerOperation** (producer) | 

The operation of the producer: sendMessages sends the message (or each element of a List body) at once, scheduleMessages schedules it to be enqueued at scheduledEnqueueTime. The CamelAzureServiceBusProducerOperation header overrides it.

Enum values:

-   sendMessages
    
-   scheduleMessages
    





 | sendMessages | ServiceBusProducerOperationDefinition |
| **scheduledEnqueueTime** (producer) | Sets OffsetDateTime at which the message should appear in the Service Bus queue or topic. Used only by the scheduleMessages producer operation; sendMessages sends the message at once. In an endpoint URI or a property use an ISO-8601 date-time with an offset, such as 2026-11-18T22:00:00Z or 2026-11-18T23:00:00+01:00. |  | OffsetDateTime |
| **senderClient** (producer) | A ServiceBusSenderClient to use instead of one that the producer builds. It sends to the queue or topic it was built for, so the connection options (such as connectionString, serviceBusType and topicOrQueueName) do not apply to it, and the producer does not close it. |  | ServiceBusSenderClient |
| **serviceBusTransactionContext** (producer) | The ServiceBusTransactionContext (the id of a transaction created with createTransaction() of a Service Bus client) to send or schedule the messages in. The producer does not commit or roll back the transaction. The CamelAzureServiceBusServiceBusTransactionContext header overrides it. |  | ServiceBusTransactionContext |
| **sessionId** (producer) | The session id that the producer sets on every message it sends, as a session-enabled queue or topic needs one. The CamelAzureServiceBusSessionId header overrides it. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **connectionString** (security) | Sets the connection string for a Service Bus namespace or a specific Service Bus resource. Connection strings commonly contain characters with a special meaning in URIs (the SharedAccessKey is a Base64 value that may contain plus, slash or equals characters): when configuring the connection string directly in an endpoint URI, wrap the value with RAW() so it is not URI-decoded. |  | String |
| **credentialType** (security) | 

Determines the credential strategy to adopt: CONNECTION\_STRING, TOKEN\_CREDENTIAL with the tokenCredential option, or AZURE\_IDENTITY with a DefaultAzureCredential: the tokenCredential option when it is set, otherwise a new one. When not set, it is TOKEN\_CREDENTIAL (or AZURE\_IDENTITY for a DefaultAzureCredential) when tokenCredential is set, else CONNECTION\_STRING.

Enum values:

-   AZURE\_IDENTITY
    
-   CONNECTION\_STRING
    
-   TOKEN\_CREDENTIAL
    





 | CONNECTION\_STRING | CredentialType |
| **fullyQualifiedNamespace** (security) | The fully qualified namespace of the Service Bus, such as mynamespace.servicebus.windows.net, to connect to with credentialType TOKEN\_CREDENTIAL or AZURE\_IDENTITY. Not used to connect with CONNECTION\_STRING, where the connection string holds the namespace. |  | String |
| **tokenCredential** (security) | **Autowired** The com.azure.core.credential.TokenCredential to authenticate with Microsoft Entra ID, for credentialType TOKEN\_CREDENTIAL or AZURE\_IDENTITY. A DefaultAzureCredential built with a managed identity client id or a tenant id is used as it is. |  | TokenCredential |

## Message Headers

The Azure ServiceBus component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAzureServiceBusApplicationProperties** (common) Constant: [`APPLICATION_PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#APPLICATION_PROPERTIES) | (producer) A map of application properties to set on the message, without the entries whose names headerFilterStrategy filters, such as those that start with Camel. The headers that headerFilterStrategy lets through are added to it, replacing an entry of the same name. A Content-Type entry also sets the content type of the message. (consumer) The application properties of the received message. |  | Map |
| **CamelAzureServiceBusContentType** (consumer) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#CONTENT_TYPE) | Gets the content type of the message. |  | String |
| **CamelAzureServiceBusDeadLetterErrorDescription** (consumer) Constant: [`DEAD_LETTER_ERROR_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#DEAD_LETTER_ERROR_DESCRIPTION) | Gets the description for a message that has been dead-lettered. |  | String |
| **CamelAzureServiceBusDeadLetterReason** (consumer) Constant: [`DEAD_LETTER_REASON`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#DEAD_LETTER_REASON) | Gets the reason a message was dead-lettered. |  | String |
| **CamelAzureServiceBusDeadLetterSource** (consumer) Constant: [`DEAD_LETTER_SOURCE`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#DEAD_LETTER_SOURCE) | Gets the name of the queue or subscription that this message was enqueued on, before it was dead-lettered. |  | String |
| **CamelAzureServiceBusDeliveryCount** (consumer) Constant: [`DELIVERY_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#DELIVERY_COUNT) | Gets the number of the times this message was delivered to clients. |  | long |
| **CamelAzureServiceBusEnqueuedSequenceNumber** (consumer) Constant: [`ENQUEUED_SEQUENCE_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#ENQUEUED_SEQUENCE_NUMBER) | Gets the enqueued sequence number assigned to a message by Service Bus. |  | long |
| **CamelAzureServiceBusEnqueuedTime** (consumer) Constant: [`ENQUEUED_TIME`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#ENQUEUED_TIME) | Gets the datetime at which this message was enqueued in Azure Service Bus. |  | OffsetDateTime |
| **CamelAzureServiceBusExpiresAt** (consumer) Constant: [`EXPIRES_AT`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#EXPIRES_AT) | Gets the datetime at which this message will expire. |  | OffsetDateTime |
| **CamelAzureServiceBusLockToken** (consumer) Constant: [`LOCK_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#LOCK_TOKEN) | Gets the lock token for the current message. |  | String |
| **CamelAzureServiceBusLockedUntil** (consumer) Constant: [`LOCKED_UNTIL`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#LOCKED_UNTIL) | Gets the datetime at which the lock of this message expires. |  | OffsetDateTime |
| **CamelAzureServiceBusMessageId** (consumer) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#MESSAGE_ID) | Gets the identifier for the message. |  | String |
| **CamelAzureServiceBusPartitionKey** (consumer) Constant: [`PARTITION_KEY`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#PARTITION_KEY) | The partition key of the received message, which a partitioned queue or topic uses to choose the partition. |  | String |
| **CamelAzureServiceBusTopicOrQueueName** (consumer) Constant: [`TOPIC_OR_QUEUE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#TOPIC_OR_QUEUE_NAME) | The name of the queue or topic the message was received from. |  | String |
| **CamelAzureServiceBusRawAmqpMessage** (consumer) Constant: [`RAW_AMQP_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#RAW_AMQP_MESSAGE) | The received message as an AmqpAnnotatedMessage, with all the sections of the AMQP message. |  | AmqpAnnotatedMessage |
| **CamelAzureServiceBusReplyTo** (consumer) Constant: [`REPLY_TO`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#REPLY_TO) | Gets the address of an entity to send replies to. |  | String |
| **CamelAzureServiceBusReplyToSessionId** (consumer) Constant: [`REPLY_TO_SESSION_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#REPLY_TO_SESSION_ID) | The session id augmenting the ReplyTo address, which a reply should be sent with. |  | String |
| **CamelAzureServiceBusSequenceNumber** (consumer) Constant: [`SEQUENCE_NUMBER`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#SEQUENCE_NUMBER) | Gets the unique number assigned to a message by Service Bus. |  | long |
| **CamelAzureServiceBusSubject** (consumer) Constant: [`SUBJECT`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#SUBJECT) | Gets the subject for the message. |  | String |
| **CamelAzureServiceBusTimeToLive** (consumer) Constant: [`TIME_TO_LIVE`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#TIME_TO_LIVE) | Gets the duration before this message expires. |  | Duration |
| **CamelAzureServiceBusTo** (consumer) Constant: [`TO`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#TO) | The "to" address of the received message, which the broker does not use (it is meant for routing scenarios such as auto-forward chaining). |  | String |
| **CamelAzureServiceBusScheduledEnqueueTime** (common) Constant: [`SCHEDULED_ENQUEUE_TIME`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#SCHEDULED_ENQUEUE_TIME) | (producer) Overrides the OffsetDateTime at which the message should appear in the Service Bus queue or topic. Used only by the scheduleMessages operation. (consumer) Gets the scheduled enqueue time of this message. |  | OffsetDateTime |
| **CamelAzureServiceBusServiceBusTransactionContext** (producer) Constant: [`SERVICE_BUS_TRANSACTION_CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#SERVICE_BUS_TRANSACTION_CONTEXT) | The ServiceBusTransactionContext to send or schedule the messages in, overriding the serviceBusTransactionContext option. |  | ServiceBusTransactionContext |
| **CamelAzureServiceBusProducerOperation** (producer) Constant: [`PRODUCER_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#PRODUCER_OPERATION) | 
The producer operation to invoke, sendMessages or scheduleMessages, overriding the producerOperation option.

Enum values:

-   sendMessages
    
-   scheduleMessages
    





 |  | ServiceBusProducerOperationDefinition |
| **CamelAzureServiceBusCorrelationId** (common) Constant: [`CORRELATION_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#CORRELATION_ID) | (producer) The correlation id to set on the message, or on every message of a List body. (consumer) The correlation id of the received message. |  | String |
| **CamelAzureServiceBusSessionId** (common) Constant: [`SESSION_ID`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#SESSION_ID) | (producer) The session id to set on the message, or on every message of a List body, overriding the sessionId option. (consumer) The session id of the received message. |  | String |
| **CamelAzureServiceBusScheduledSequenceNumbers** (producer) Constant: [`SCHEDULED_SEQUENCE_NUMBERS`](https://javadoc.io/doc/org.apache.camel/camel-azure-servicebus/latest/org/apache/camel/component/azure/servicebus/ServiceBusConstants.html#SCHEDULED_SEQUENCE_NUMBERS) | The sequence numbers that Service Bus gave to the messages scheduled by the scheduleMessages operation, one per message, in the order of a List body. A scheduled message is cancelled by its sequence number. |  | List |

## Message Body

The message body at each side of the Azure ServiceBus component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`com.azure.core.util.BinaryData`) | The payload of the Service Bus message as an Azure BinaryData, which converts to a String, bytes or a stream. |
| **Producer input** | `text`, `bytes`, `stream`, `file` or `list` | Sent as text by default: bytes, a stream or a file are read as text, so binary content needs binary=true. A BinaryData, as the consumer gives it, is sent as it is, and a Map or a POJO is sent as its toString(): marshal it first. A List is sent as one message per element. |
| **Producer output** | `unchanged` | Unchanged, also after scheduleMessages. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the Azure ServiceBus component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `ServiceBusWorld`
Fake: FakeServiceBus: a queue in peek-lock mode (lock duration, delivery count, dead-letter queue) behind the processor and receiver clients of ServiceBusClientFactory

Tests: `ServiceBusConsumerDstTest`

 | 

**Covers:**

-   the lock renewer of the consumer (PEEK\_LOCK, maxAutoLockRenewDuration) with an asynchronous route
    
-   processing that takes longer than the lock duration
    
-   complete, abandon and dead-letter, also after the lock was lost
    
-   maxConcurrentCalls of one to three (with the asynchronous route it bounds the processMessage calls)
    
-   route stop and start while messages are processed
    

**Faults:**

-   a lock renewal fails
    
-   a lock renewal takes long
    
-   a settlement fails
    
-   processing fails
    
-   processing is slower than the lock duration
    

**Invariants:**

-   no lock is lost and no message is delivered again while the consumer holds it, unless a renewal failed less than one renewer run before the lock expired, the route was stopped or maxAutoLockRenewDuration passed
    
-   the message of a completed exchange is completed, unless its settlement failed, its lock was lost as excused above, or a forced stop closed the client first
    
-   a message is completed only after its exchange completed
    
-   a message is abandoned or dead-lettered only after its exchange failed
    
-   every message is completed or dead-lettered once the faults cleared
    
-   the consumer settles a delivery at most once and renews only what it holds, through an open client
    





 | [CAMEL-25701](https://issues.apache.org/jira/browse/CAMEL-25701)

[CAMEL-26956](https://issues.apache.org/jira/browse/CAMEL-26956)

[CAMEL-26969](https://issues.apache.org/jira/browse/CAMEL-26969)

[CAMEL-26970](https://issues.apache.org/jira/browse/CAMEL-26970)

[CAMEL-27066](https://issues.apache.org/jira/browse/CAMEL-27066)

 |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.md#_running_the_tests) and [Writing a fake world](others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).