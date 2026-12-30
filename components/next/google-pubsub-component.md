# Google Pubsub

**Since Camel 2.19**

**Both producer and consumer are supported**

The Google Pubsub component provides access to [Cloud Pub/Sub Infrastructure](https://cloud.google.com/pubsub/) via the [Google Cloud Java Client for Google Cloud Pub/Sub](https://github.com/googleapis/java-pubsub).

Maven users will need to add the following dependency to their pom.xml for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-pubsub</artifactId>
    <!-- use the same version as your Camel core version -->
    <version>x.x.x</version>
</dependency>
```

## URI Format

The Google Pubsub Component uses the following URI format:

google-pubsub://project-id:destinationName?\[options\]

Destination Name can be either a topic or a subscription name.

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

The Google Pubsub component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **authenticate** (common) | Whether to send credentials to Pub/Sub. Set it to false to connect without credentials, as the Pub/Sub emulator expects. The endpoints use this value unless they set their own. | true | boolean |
| **endpoint** (common) | The host and port of a local Pub/Sub emulator, such as localhost:8085. When set, the endpoints of the component connect to the emulator over a plain-text gRPC connection instead of to Google Cloud. Usually set together with authenticate=false. |  | String |
| **serviceAccountKey** (common) | The service account key (JSON key file) to use as credentials for the publisher and the subscriber. It is loaded from the classpath by default, but you can prefix it with classpath:, file:, or http: to load the resource from different systems. When not set, the Application Default Credentials are used. The endpoints use this value unless they set their own. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **synchronousPullRetryableCodes** (consumer) | A comma-separated list of status codes (names of com.google.api.gax.rpc.StatusCode.Code, such as DEADLINE\_EXCEEDED) that the pull requests of synchronousPull also retry. The Pub/Sub client library already retries UNKNOWN, ABORTED, UNAVAILABLE and INTERNAL. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **publisherCacheSize** (producer) | The maximum number of producers to cache. This could be increased if you have producers for lots of different topics. | 100 | int |
| **publisherCacheTimeout** (producer) | How many milliseconds each producer stays alive in the cache. | 180000 | int |
| **publisherTerminationTimeout** (producer (advanced)) | How many milliseconds a producer is allowed to take to terminate. | 60000 | int |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **headerFilterStrategy** (filter) | To use a custom org.apache.camel.spi.HeaderFilterStrategy to filter header to and from Camel message. |  | HeaderFilterStrategy |

## Endpoint Options

The Google Pubsub endpoint is configured using URI syntax:

google-pubsub:projectId:destinationName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **projectId** (common) | **Required** The ID of the Google Cloud project of the topic or subscription. |  | String |
| **destinationName** (common) | **Required** The name of the topic for the producer, or of the subscription for the consumer. It is the short name, such as my-topic or my-subscription, not the full resource name that starts with projects/. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **ackMode** (consumer) | 
How the consumer acknowledges the messages it receives. AUTO acknowledges (acks) a message when its exchange completes, and negatively acknowledges (nacks) it when the exchange fails. NONE leaves it to the route, which calls ack or nack on the GooglePubsubAcknowledge in the CamelGooglePubsubAcknowledge header.

Enum values:

-   AUTO
    
-   NONE
    





 | AUTO | AckMode |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **concurrentConsumers** (consumer (advanced)) | The number of subscribers that get messages from the subscription in parallel. Each one opens its own streaming pull, or with synchronousPull, sends its own pull requests. | 1 | Integer |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **maxAckExtensionPeriod** (consumer (advanced)) | The maximum period, in seconds, for which the subscriber extends the ack deadline of a message that is not acknowledged yet. After it, Pub/Sub may deliver the message again. 0 disables the extension, and a negative value is rejected. Not used with synchronousPull. | 3600 | int |
| **maxDeliveryAttempts** (consumer (advanced)) | The maximum number of delivery attempts for each message. When set to a positive value, the consumer will automatically nack any message whose delivery attempt count is greater than or equal to this value, allowing Pub/Sub to route it to the dead-letter topic without processing it. This prevents infinite redelivery loops when short retry delays are configured. If not explicitly set and the subscription has a dead-letter policy, the value is automatically fetched from the subscription configuration at consumer startup. Set to 0 to disable enforcement. | 0 | int |
| **maxMessagesPerPoll** (consumer (advanced)) | The maximum number of messages that a pull request returns (Pub/Sub may return fewer). Must be a positive number. Only used with synchronousPull. | 1 | Integer |
| **synchronousPull** (consumer (advanced)) | Whether to get the messages with pull requests of up to maxMessagesPerPoll messages each, instead of with the streaming pull of the asynchronous subscriber. The synchronous pull does not extend the ack deadline of the messages. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **messageOrderingEnabled** (producer (advanced)) | Whether the publisher publishes the messages that have the same ordering key (the CamelGooglePubsubOrderingKey header) in order. When disabled, publishing a message with an ordering key fails. The subscription must have message ordering enabled to deliver them in order. | false | boolean |
| **pubsubEndpoint** (producer (advanced)) | The Pub/Sub service endpoint that the producer publishes to, as host:port, such as the regional endpoint us-east1-pubsub.googleapis.com:443. With messageOrderingEnabled, set it to a regional endpoint, as Pub/Sub keeps the order only of the messages published to the same region; a warning is logged when it is not set. When not set, the global endpoint of the Pub/Sub client library is used. |  | String |
| **retry** (producer (advanced)) | The RetrySettings (com.google.api.gax.retrying.RetrySettings) of the publisher, which control how it retries a publish request that failed with a retryable error. When not set, the default retry settings of the Pub/Sub client library are used. |  | RetrySettings |
| **serializer** (producer (advanced)) | **Autowired** A custom GooglePubsubSerializer to use for serializing message payloads in the producer. It is used only for a body that is not a String or a byte array and that the type converter cannot convert to a byte array. By default, Java serialization is used. |  | GooglePubsubSerializer |
| **headerFilterStrategy** (advanced) | To use a custom HeaderFilterStrategy to filter headers to and from Camel message. |  | HeaderFilterStrategy |
| **includeAllGoogleProperties** (advanced) | Whether to include all Google headers when mapping between the Pub/Sub message attributes and the Camel message headers. Setting this to true includes properties such as x-goog. Not used when a custom headerFilterStrategy is set. | false | boolean |
| **loggerId** (advanced) | **Deprecated** The name of the logger that the endpoint, the producer and the consumer log with, instead of their class names. |  | String |
| **authenticate** (security) | Whether to send credentials to Pub/Sub. Set it to false to connect without credentials, as the Pub/Sub emulator expects. | true | boolean |
| **serviceAccountKey** (security) | The service account key (JSON key file) to use as credentials for the publisher and the subscriber. It is loaded from the classpath by default, but you can prefix it with classpath:, file:, or http: to load the resource from different systems. When not set, the Application Default Credentials are used. |  | String |

## Message Headers

The Google Pubsub component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelGooglePubsubMessageId** (common) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-pubsub/latest/org/apache/camel/component/google/pubsub/GooglePubsubConstants.html#MESSAGE_ID) | The ID of the message, assigned by the server when the message is published. |  | String |
| **CamelGooglePubsubMsgAckId** (consumer) Constant: [`ACK_ID`](https://javadoc.io/doc/org.apache.camel/camel-google-pubsub/latest/org/apache/camel/component/google/pubsub/GooglePubsubConstants.html#ACK_ID) | The ID used to acknowledge the received message. Only set with synchronousPull. |  | String |
| **CamelGooglePubsubSubscriptionName** (consumer) Constant: [`SUBSCRIPTION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-google-pubsub/latest/org/apache/camel/component/google/pubsub/GooglePubsubConstants.html#SUBSCRIPTION_NAME) | The name of the subscription the message was received from. |  | String |
| **CamelGooglePubsubPublishTime** (consumer) Constant: [`PUBLISH_TIME`](https://javadoc.io/doc/org.apache.camel/camel-google-pubsub/latest/org/apache/camel/component/google/pubsub/GooglePubsubConstants.html#PUBLISH_TIME) | The time at which the message was published. |  | Timestamp |
| **CamelMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-google-pubsub/latest/org/apache/camel/component/google/pubsub/GooglePubsubConstants.html#MESSAGE_TIMESTAMP) | The time at which the message was published, in milliseconds since the epoch. |  | long |
| **CamelGooglePubsubAttributes** (common) Constant: [`ATTRIBUTES`](https://javadoc.io/doc/org.apache.camel/camel-google-pubsub/latest/org/apache/camel/component/google/pubsub/GooglePubsubConstants.html#ATTRIBUTES) | **Deprecated** The attributes of the message, as a map. Deprecated: the consumer also sets each attribute as a header, and the producer sends the headers as attributes. |  | Map |
| **CamelGooglePubsubOrderingKey** (producer) Constant: [`ORDERING_KEY`](https://javadoc.io/doc/org.apache.camel/camel-google-pubsub/latest/org/apache/camel/component/google/pubsub/GooglePubsubConstants.html#ORDERING_KEY) | The ordering key of the message to publish. Messages with the same ordering key are delivered in the order they are published. Requires messageOrderingEnabled=true. |  | String |
| **CamelGooglePubsubAcknowledge** (consumer) Constant: [`GOOGLE_PUBSUB_ACKNOWLEDGE`](https://javadoc.io/doc/org.apache.camel/camel-google-pubsub/latest/org/apache/camel/component/google/pubsub/GooglePubsubConstants.html#GOOGLE_PUBSUB_ACKNOWLEDGE) | The GooglePubsubAcknowledge to acknowledge (ack) or negatively acknowledge (nack) the message with, when ackMode=NONE. |  | GooglePubsubAcknowledge |
| **CamelGooglePubsubDeliveryAttempt** (consumer) Constant: [`DELIVERY_ATTEMPT`](https://javadoc.io/doc/org.apache.camel/camel-google-pubsub/latest/org/apache/camel/component/google/pubsub/GooglePubsubConstants.html#DELIVERY_ATTEMPT) | The delivery attempt counter received from PubSub. This is the approximate number of times the message has been delivered. This will be 1 for the first delivery. This feature requires a dead-letter policy to be configured on the subscription. |  | Integer |

## Message Body

The message body at each side of the Google Pubsub component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` (`byte[]`) | The data of the Pub/Sub message as a byte array, with its attributes in headers: convert or unmarshal it. |
| **Producer input** | `text`, `bytes`, `stream` or `file` | Text is sent as UTF-8 and bytes as they are; a List of the exchanges of a grouped aggregation is sent as one message per exchange. A body that converts to bytes, such as a stream or a file, is sent as its content. Any other body goes to the serializer, by default Java serialization, so a Map or a POJO is sent as Java-serialized bytes: marshal it first. No body fails.
Not known when `serializer` is set.

 |
| **Producer output** | `unchanged` | Unchanged, with the id of the published message in a header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Deterministic simulation tests

The consumer of the Google Pubsub component is tested with [deterministic simulation tests](others/test-dst.md): the real consumer runs under a seeded virtual-time scheduler against a fake of the external system, which injects faults while the tests check invariants. A failing seed can be replayed. These are the fake worlds of the component:

  
| World | What it checks | Issues |
| --- | --- | --- |
| `PubsubWorld`
Fake: FakePubsub: a subscription (Pull, Acknowledge, ModifyAckDeadline, ack deadlines, dead letter policy) behind the SubscriberStub of synchronousPull

Tests: `PubsubConsumerDstTest`

 | 

**Covers:**

-   synchronousPull with ackMode AUTO, and ackMode NONE with grouped messages acked or nacked together
    
-   ack deadlines that expire while a message is processed
    
-   the max delivery attempts of a subscription with a dead letter policy
    
-   route stop and start while the consumer pulls
    
-   a stop and start of the same consumer in one step, as a throttling route policy does
    

**Faults:**

-   Pull fails
    
-   Acknowledge fails
    
-   ModifyAckDeadline (nack) fails
    
-   calls answer slowly
    
-   Pull returns fewer messages than it could
    
-   processing fails
    
-   processing is slower than the ack deadline
    

**Invariants:**

-   the consumer uses the subscription as documented
    
-   a delivery is acknowledged only after its exchange completed
    
-   a delivery is nacked only after its exchange failed or at the max delivery attempts
    
-   a manual ack of a group acknowledges every message of the group
    
-   a stopped consumer issues no pull, and the consumer has one pull at a time
    
-   a delivery at the max delivery attempts is nacked without routing it
    
-   every message is acknowledged or dead lettered once the faults cleared
    
-   a message published once the faults cleared is routed and acknowledged
    





 | [CAMEL-25712](https://issues.apache.org/jira/browse/CAMEL-25712)

[CAMEL-25790](https://issues.apache.org/jira/browse/CAMEL-25790)

[CAMEL-26647](https://issues.apache.org/jira/browse/CAMEL-26647)

 |

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.html#_running_the_tests) and [Writing a fake world](others/test-dst.html#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).

## Usage

### Producer Endpoints

Producer endpoints can accept and deliver to PubSub individual and grouped exchanges alike. Grouped exchanges have `Exchange.GROUPED_EXCHANGE` property set.

Google PubSub expects the payload to be byte\[\] array, Producer endpoints will send, in this order:

-   String body as `byte[]` encoded as UTF-8
    
-   `byte[]` body as is
    
-   any other body that the Camel type converter can convert to `byte[]`, as the result of that conversion. This sends the content of a stream, a stream cache, a `java.io.File`, a `java.nio.file.Path` or the file of the [File](file-component.md) consumer, so `from("file:inbox").to("google-pubsub:project:topic")` publishes the content of each file.
    
-   everything else is passed to the `serializer`, which by default uses Java serialization (`ObjectOutputStream`), so for example a `Map` or a POJO is sent as Java-serialized bytes. Set a custom `serializer` to send such bodies in another format, or marshal the body (for example to JSON) before the producer.
    

A message without a body is not sent: the producer fails with an `InvalidPayloadException`.

A Map set as message header `GooglePubsubConstants.ATTRIBUTES` will be sent as PubSub attributes.

Google PubSub supports ordered message delivery.

To enable this, set the options `messageOrderingEnabled` to true, and the `pubsubEndpoint` to a regional endpoint, such as `us-east1-pubsub.googleapis.com:443`.

When producing messages set the message header `GooglePubsubConstants.ORDERING_KEY` . This will be set as the PubSub orderingKey for the message.

For more information, see [Ordering messages](https://cloud.google.com/pubsub/docs/ordering).

Once exchange has been delivered to PubSub the PubSub Message ID will be assigned to the header `GooglePubsubConstants.MESSAGE_ID`.

### Consumer Endpoints

Google PubSub will redeliver the message if it has not been acknowledged within the time period set as a configuration option on the subscription.

The component will acknowledge the message once exchange processing has been completed.

If the route throws an exception, the exchange is marked as failed, and the component will NACK the message. It will be redelivered immediately.

An exception that the route handles does not fail the exchange, so the component ACKs the message and Pub/Sub does not redeliver it. This is the case with `doTry` and `doCatch`, with `onException(…​).handled(true)`, and with a Dead Letter Channel error handler. Only an exception that is still on the exchange when it completes makes the component NACK the message. So a message that a Dead Letter Channel handled does not reach the dead-letter topic of the subscription (see [Delivery Attempts and Dead Letter Queues](#_delivery_attempts_and_dead_letter_queues)). To decide yourself, use `ackMode=NONE` (see [Manual Acknowledgement](#_manual_acknowledgement)).

The component acks or nacks the message it received, also when the route changed or removed the `GooglePubsubConstants.ACK_ID` header (the Acknowledgement ID of the message), or replaced the message. With manual acknowledgement and the synchronous consumer, the Acknowledgement IDs are taken from the exchange given to `ack` or `nack` (see [Manual Acknowledgement](#_manual_acknowledgement)).

When the consumer cannot get messages (Pub/Sub cannot be reached, a missing permission or subscription, credentials that cannot be loaded), it logs the failure (the first one in a row at ERROR, the next ones in one WARN line), gives it to the exception handler (with `bridgeErrorHandler=true`, to the error handler of the route), and subscribes or pulls again every 5 seconds until the cause is gone. Meanwhile, with the consumer health checks of Camel enabled, the readiness check of the consumer of the route (`consumer:<routeId>`) is DOWN with the failure.

With the default streaming pull, the Pub/Sub client library sends the ACKs, NACKs and ack deadline extensions in the background. When such a call fails, for example with `DEADLINE_EXCEEDED`, the library logs it (logger `com.google.cloud.pubsub.v1.StreamingSubscriberConnection`), and sends it again when the error is retryable. The failure does not reach the route or its error handler. A message whose ACK is lost is delivered again, so make the route idempotent, for example with the [Idempotent Consumer](eips/idempotentConsumer-eip.md) EIP.

#### Concurrency and ack deadline

By default, the consumer starts `concurrentConsumers` subscribers (default 1), each with its own streaming pull. The Pub/Sub client library calls the route on a thread pool of its own, by default 5 threads per subscriber. So the messages are processed in parallel, and not in the order they were published. With message ordering enabled on the subscription, the client library delivers the messages of one ordering key one at a time. While a message is processed, the client library extends its ack deadline, for at most `maxAckExtensionPeriod` seconds (default 3600).

With `synchronousPull=true`, each of the `concurrentConsumers` loops sends pull requests of up to `maxMessagesPerPoll` messages (default 1). The loop processes the messages of one pull response one after the other, on its own thread. The synchronous pull does not extend the ack deadline of the messages. A message that still waits in the batch when the ack deadline of the subscription expires is delivered again. Keep `maxMessagesPerPoll` times the processing time of one message below the ack deadline of the subscription.

### Delivery Attempts and Dead Letter Queues

When a subscription has a [dead-letter policy](https://cloud.google.com/pubsub/docs/dead-letter-topics) configured, the component exposes the delivery attempt count via the header `GooglePubsubConstants.DELIVERY_ATTEMPT`. This header contains an `Integer` representing the approximate number of times the message has been delivered. The first delivery will have a value of `1`.

> **Note**
> The delivery attempt header is only available when the subscription has a dead-letter policy configured. Without a dead-letter policy, the header will not be set.

This allows routes to implement custom retry logic based on the delivery attempt count:

_Java-only: inline Processor with lambda expression accessing delivery attempt header_

```java
from("google-pubsub:{{project.name}}:{{subscription.name}}")
    .process(exchange -> {
        Integer deliveryAttempt = exchange.getIn().getHeader(GooglePubsubConstants.DELIVERY_ATTEMPT, Integer.class);
        if (deliveryAttempt != null && deliveryAttempt > 3) {
            // Custom handling for messages that have been redelivered multiple times
            log.warn("Message has been delivered {} times", deliveryAttempt);
        }
        // Process the message
    });
```

With a dead-letter policy, after the configured maximum delivery attempts are exceeded, the message will automatically be forwarded to the dead-letter topic by Google PubSub.

#### Automatic Max Delivery Attempts Enforcement

The component can enforce the subscription’s `maxDeliveryAttempts` setting at the consumer level. When enabled, messages whose delivery attempt count is greater than or equal to the configured maximum will be automatically nacked without processing, allowing Pub/Sub to route them to the dead-letter topic. This prevents infinite redelivery loops that can occur with short retry delays.

The `maxDeliveryAttempts` value is resolved as follows:

1.  If explicitly set via the endpoint option, that value is used.
    
2.  If not explicitly set, the component attempts to auto-fetch the value from the subscription’s dead-letter policy at consumer startup.
    
3.  If auto-fetch fails (e.g., insufficient permissions or no dead-letter policy), enforcement is disabled and a warning is logged.
    
4.  A value of `0` disables enforcement.
    

-   Java
    
-   XML
    
-   YAML
    

```java
from("google-pubsub:{{project.name}}:{{subscription.name}}?maxDeliveryAttempts=5")
    .to("direct:process");
```

```xml
<route>
  <from uri="google-pubsub:{{project.name}}:{{subscription.name}}?maxDeliveryAttempts=5"/>
  <to uri="direct:process"/>
</route>
```

```yaml
- route:
    from:
      uri: google-pubsub:{{project.name}}:{{subscription.name}}
      parameters:
        maxDeliveryAttempts: 5
      steps:
        - to:
            uri: direct:process
```

### Message Body

The consumer endpoint returns the content of the message as `byte[]`. Exactly as the underlying system sends it. It is up for the route to convert/unmarshall the contents.

### Authentication Configuration

By default, this component acquires credentials using `GoogleCredentials.getApplicationDefault()`. This behavior can be disabled by setting _authenticate_ option to `false`, in which case requests to Google API will be made without authentication details. This is only desirable when developing against an emulator. This behavior can be altered by supplying a path to a service account key file.

The `serviceAccountKey` option (on the component or on the endpoint) is loaded as a resource, so it takes these forms:

-   a path without a prefix, or with `classpath:`, loads the key file from the classpath
    
-   `file:` loads the key file from the file system
    
-   `http:` or `https:` downloads the key file
    
-   `base64:` followed by the content of the key file, base64 encoded on one line
    
-   `ref:` followed by the name of a bean of type `String` in the registry, whose value is the content of the key file
    

For example, with the key file base64 encoded in the environment variable `GCP_KEY_B64`:

```properties
camel.component.google-pubsub.service-account-key=base64:{{env:GCP_KEY_B64}}
```

#### Using the Pub/Sub emulator

To use the [Pub/Sub emulator](https://cloud.google.com/pubsub/docs/emulator), set the `endpoint` option to the host and port of the emulator, and `authenticate` to `false`. The component then connects to the emulator over a plain-text gRPC connection, without credentials.

```properties
camel.component.google-pubsub.endpoint=localhost:8085
camel.component.google-pubsub.authenticate=false
```

Or in Java:

```java
GooglePubsubComponent pubsub = context.getComponent("google-pubsub", GooglePubsubComponent.class);
pubsub.setEndpoint("localhost:8085");
pubsub.setAuthenticate(false);
```

The `endpoint` option is a component option only: an `endpoint` parameter in an endpoint URI fails as an unknown option. The `pubsubEndpoint` endpoint option is something else: it sets a regional Pub/Sub endpoint of Google Cloud.

The component does not create topics or subscriptions. Create them in the emulator before the routes start, for example with the Pub/Sub admin client of the Google Cloud Java client.

#### Workload Identity on GKE and other Google-managed environments

Because the default is Application Default Credentials, a workload that already carries a Google identity needs no credential configuration at all: leave `serviceAccountKey` unset and ADC resolves the identity attached to the workload. On GKE with [Workload Identity](https://cloud.google.com/kubernetes-engine/docs/concepts/workload-identity) that is the GCP service account bound to the pod’s Kubernetes service account; the same applies on Compute Engine and Cloud Run.

```java
// on GKE with Workload Identity, Compute Engine or Cloud Run: nothing to configure
from("google-pubsub:my-project:my-subscription")
    .to("direct:process");
```

> **Note**
> Configuring [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation) for an external identity provider (an explicit WIF credential configuration file for AWS, Azure or GitHub Actions), or service account impersonation, is not exposed as an endpoint option by the Google components.

### Manual Acknowledgement

By default, the PubSub consumer will acknowledge messages once the exchange has been processed, or negative-acknowledge them if the exchange has failed.

If the _ackMode_ option is set to `NONE`, the component will not acknowledge messages, and it is up to the route to do so. In this case, a `GooglePubsubAcknowledge` object is stored in the header `GooglePubsubConstants.GOOGLE_PUBSUB_ACKNOWLEDGE` and can be used to acknowledge messages:

_Java-only: inline Processor with lambda expression for manual acknowledgement_

```java
from("google-pubsub:{{project.name}}:{{subscription.name}}?ackMode=NONE")
    .process(exchange -> {
        GooglePubsubAcknowledge acknowledge = exchange.getIn().getHeader(GooglePubsubConstants.GOOGLE_PUBSUB_ACKNOWLEDGE, GooglePubsubAcknowledge.class);
        acknowledge.ack(exchange); // or .nack(exchange)
    });
```

Manual acknowledgement works with both the asynchronous and synchronous consumers. The synchronous consumer (`synchronousPull=true`) uses the acknowledgement id stored in the header `GooglePubsubConstants.ACK_ID` of the exchange given to `ack` or `nack`. The asynchronous consumer acknowledges the message the `GooglePubsubAcknowledge` object was taken from, whatever the exchange given.

With the synchronous consumer, `ack` or `nack` of an aggregated exchange whose body is a `List<Exchange>`, such as the result of the `GroupedExchangeAggregationStrategy`, applies to every grouped message, in one request:

_Java-only: manual acknowledgement of an aggregated exchange with the synchronous consumer_

```java
from("google-pubsub:{{project.name}}:{{subscription.name}}?synchronousPull=true&ackMode=NONE&maxMessagesPerPoll=10")
    .aggregate(constant(true), new GroupedExchangeAggregationStrategy()).completionSize(10)
    .process(exchange -> {
        List<Exchange> grouped = exchange.getIn().getBody(List.class);
        GooglePubsubAcknowledge acknowledge = grouped.get(0).getIn().getHeader(GooglePubsubConstants.GOOGLE_PUBSUB_ACKNOWLEDGE, GooglePubsubAcknowledge.class);
        acknowledge.ack(exchange); // acknowledges the 10 grouped messages
    });
```

The request goes to the subscription of the `GooglePubsubAcknowledge` used, so every grouped exchange must come from that same subscription, that is from the same consumer endpoint. The synchronous consumer does not extend the ack deadline of the messages it pulls, so the aggregated exchange must be acknowledged before the ack deadline of the subscription expires, otherwise the grouped messages are delivered again. With the asynchronous consumer, acknowledge each grouped exchange with its own `GooglePubsubAcknowledge` header.