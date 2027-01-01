# Google Pubsub

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send messages to a topic of Google Cloud Pub/Sub, and receive messages from a subscription.

-   **Category**: Cloud, Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/google-pubsub.md), [Quarkus](../../camel-quarkus/next/reference/extensions/google-pubsub.md) (JVM and native)
-   **Run it locally**: `camel infra run google pub-sub` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-google-pubsub</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-google-pubsub-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-google-pubsub</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-google-pubsub` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (21) | [Component Options](#_generated_component) (11) | [Message Headers](#_generated_headers) (9) | [Message Body](#_generated_body)

## Example

This route sends each file of a folder to the topic `orders`:

**Java**

```java
from("file:outbox")
    .to("google-pubsub:my-project:orders");
```

**XML**

```xml
<route>
  <from uri="file:outbox"/>
  <to uri="google-pubsub:my-project:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:outbox
      steps:
        - to:
            uri: google-pubsub:my-project:orders
```

And this one receives the messages, from the **subscription** `orders-camel`:

**Java**

```java
from("google-pubsub:my-project:orders-camel")
    .convertBodyTo(String.class)
    .log("Order ${body}");
```

**XML**

```xml
<route>
  <from uri="google-pubsub:my-project:orders-camel"/>
  <convertBodyTo type="String"/>
  <log message="Order ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: google-pubsub:my-project:orders-camel
      steps:
        - convertBodyTo:
            type: String
        - log:
            message: "Order ${body}"
```

The address has your project, and then the name of a topic (to send) or of a subscription (to receive). Each subscription of a topic gets all messages. When two applications use the same subscription, they share the messages.

Camel does not create topics and subscriptions. Do this once:

```bash
gcloud pubsub topics create orders --project my-project
gcloud pubsub subscriptions create orders-camel --topic orders --project my-project
```

A message is bytes. So convert it to text, or unmarshal it from JSON.

## Login

On Google Cloud, such as on GKE or Cloud Run, you need no setting. Camel takes the service account of the place where it runs. On your own machine, it takes your user, after `gcloud auth application-default login`.

Everywhere else, use the key file of a service account:

```properties
camel.component.google-pubsub.service-account-key = file:/etc/camel/google-key.json
```

See [Login](google-summary.md#_login) on the Google page for more ways, such as from another cloud without a key file.

## Send Messages

-   **Text, bytes, files and streams** are sent as they are. Without a body, the call fails.
    
-   **Turn a `Map` or a Java object into JSON first**, with a `marshal`. Otherwise, Camel sends it in the serialized form of Java, which only Java can read. You can change this with a `serializer` of your own.
    
-   **The headers** of your message are sent as attributes, and the receiver gets them as headers again. Headers that start with `Camel` are not sent.
    
-   **After the call**, the header `CamelGooglePubsubMessageId` has the ID that Google gave to the message.
    
-   **To send many messages in one go**, use an [Aggregate](eips/aggregate-eip.md) with the `GroupedExchangeAggregationStrategy` before this endpoint.
    

### Keep the Order

Pub/Sub does not keep the order of messages by default. To keep it for the messages that belong together, such as all of one customer, give them the same key:

**Java**

```java
from("direct:changes")
    .setHeader("CamelGooglePubsubOrderingKey", simple("${header.customerId}"))
    .to("google-pubsub:my-project:changes?messageOrderingEnabled=true"
        + "&pubsubEndpoint=europe-west1-pubsub.googleapis.com:443");
```

**XML**

```xml
<route>
  <from uri="direct:changes"/>
  <setHeader name="CamelGooglePubsubOrderingKey">
    <simple>${header.customerId}</simple>
  </setHeader>
  <to uri="google-pubsub:my-project:changes?messageOrderingEnabled=true&amp;pubsubEndpoint=europe-west1-pubsub.googleapis.com:443"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:changes
      steps:
        - setHeader:
            name: CamelGooglePubsubOrderingKey
            expression:
              simple:
                expression: "${header.customerId}"
        - to:
            uri: google-pubsub:my-project:changes
            parameters:
              messageOrderingEnabled: true
              pubsubEndpoint: europe-west1-pubsub.googleapis.com:443
```

Google needs a regional endpoint for this, and the subscription must be created with `--enable-message-ordering`. See [Ordering messages](https://cloud.google.com/pubsub/docs/ordering).

## Receive Messages

-   **When your route is done**, Camel tells Pub/Sub that the message is processed (_ack_).
    
-   **When your route fails**, Camel gives the message back (_nack_), and Pub/Sub sends it again at once.
    
-   **When your route handles the error**, such as with `onException` and `handled(true)`, a `doTry`, or a Dead Letter Channel, this counts as success. Pub/Sub does not send the message again.
    
-   **A message can come twice**, such as when the ack gets lost on the way. Use an [Idempotent Consumer](eips/idempotentConsumer-eip.md) with the header `CamelGooglePubsubMessageId`.
    
-   **When Camel cannot reach Pub/Sub**, or the subscription does not exist, it logs an `ERROR` the first time, and tries again every 5 seconds. Meanwhile, the health check of the route is down.
    

### How Many at Once

Camel processes up to 5 messages at the same time, so they do not stay in order. Only the messages with the same ordering key come one after the other. With `concurrentConsumers=4`, there are 4 times as many.

A slow route is not a problem: Camel tells Pub/Sub that it still works on the message, for up to an hour (`maxAckExtensionPeriod`).

To process **one message at a time**, use `synchronousPull=true`. Then each of the `concurrentConsumers` gets up to `maxMessagesPerPoll` messages, and works on one after the other. But here, Camel does not ask for more time. So all messages of one pull must be done before the ack deadline of the subscription, which is 10 seconds by default. Otherwise, they come again.

### When a Message Always Fails

Without a limit, Pub/Sub sends a message that fails again and again. So give the subscription a [dead letter topic](https://cloud.google.com/pubsub/docs/dead-letter-topics). After 5 to 100 tries, the message goes there:

```bash
gcloud pubsub subscriptions update orders-camel --project my-project \
  --dead-letter-topic orders-failed --max-delivery-attempts 5
```

The header `CamelGooglePubsubDeliveryAttempt` has the number of this try, such as to send a mail before the last one:

**Java**

```java
from("google-pubsub:my-project:orders-camel")
    .filter(simple("${header.CamelGooglePubsubDeliveryAttempt} >= 4"))
        .log("Last try for ${header.CamelGooglePubsubMessageId}")
    .end()
    .to("bean:orders");
```

**XML**

```xml
<route>
  <from uri="google-pubsub:my-project:orders-camel"/>
  <filter>
    <simple>${header.CamelGooglePubsubDeliveryAttempt} &gt;= 4</simple>
    <log message="Last try for ${header.CamelGooglePubsubMessageId}"/>
  </filter>
  <to uri="bean:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: google-pubsub:my-project:orders-camel
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.CamelGooglePubsubDeliveryAttempt} >= 4"
            steps:
              - log:
                  message: "Last try for ${header.CamelGooglePubsubMessageId}"
        - to:
            uri: bean:orders
```

This header is only there when the subscription has a dead letter topic.

When your route starts, Camel reads the limit from the subscription. It gives a message that has reached it back, without your route. You can also set the limit yourself with `maxDeliveryAttempts`, or turn this off with `0`. When Camel may not read the subscription, it logs a `WARN`, and does without it.

### Say Yourself When It Is Done

With `ackMode=NONE`, Camel does not tell Pub/Sub anything. Your route does this, with the object in a header:

_Java-only: the acknowledgement is a call of a method_

```java
from("google-pubsub:my-project:orders-camel?ackMode=NONE")
    .to("bean:orders")
    .process(e -> e.getMessage()
        .getHeader("CamelGooglePubsubAcknowledge",
            GooglePubsubAcknowledge.class)
        .ack(e));
```

To give the message back, call `nack(e)`.

After an Aggregate, do this for each message in the group. With `synchronousPull=true`, one call is enough: when the body is the list of a `GroupedExchangeAggregationStrategy`, `ack(e)` is for all messages in it. They must come from the same subscription, and be done before the ack deadline.

## Try It Without an Account

The Camel CLI starts a server on your machine that behaves like the one of Google. It needs Docker:

```bash
camel infra run google pub-sub --background
```

Tell Camel to use it, and to log in without credentials:

```properties
camel.component.google-pubsub.endpoint = localhost:4588
camel.component.google-pubsub.authenticate = false
```

Then create the topic and the subscription, as you would in Google:

```bash
URL=http://localhost:4588/v1/projects/my-project

curl -X PUT $URL/topics/orders
curl -X PUT $URL/subscriptions/orders-camel -H "Content-Type: application/json" \
  -d '{"topic": "projects/my-project/topics/orders"}'
```

The option `endpoint` is only on the component. The endpoint option `pubsubEndpoint` is something else: it chooses a region of the real Google.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Google Pubsub endpoint is configured using URI syntax:

```
google-pubsub:projectId:destinationName
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.google-pubsub.`

All 11 component options

   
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

The worlds and their tests are in the test sources of the component. How to run them, replay a seed and write a world is described in [Running the tests](others/test-dst.md#_running_the_tests) and [Writing a fake world](others/test-dst.md#_writing_a_fake_world_a_guide_for_ai_agents_and_humans).