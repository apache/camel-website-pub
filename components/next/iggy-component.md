# Iggy

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send and receive messages with [Apache Iggy](https://iggy.apache.org/), a broker that keeps the messages in streams.

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Preview, since Camel 4.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/iggy.md)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run iggy` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-iggy</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-iggy-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-iggy` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

One route sends orders, the other one works on them:

**Java**

```java
from("timer:shop?period=1000")
    .setBody(simple("Order ${exchangeId}"))
    .to("iggy:orders?streamName=shop");

from("iggy:orders?streamName=shop&consumerGroupName=stock")
    .log("${header.CamelIggyMessageOffset}: ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:shop?period=1000"/>
    <setBody>
      <simple>Order ${exchangeId}</simple>
    </setBody>
    <to uri="iggy:orders?streamName=shop"/>
  </route>
  <route>
    <from uri="iggy:orders?streamName=shop&amp;consumerGroupName=stock"/>
    <log message="${header.CamelIggyMessageOffset}: ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:shop
      parameters:
        period: 1000
      steps:
        - setBody:
            expression:
              simple:
                expression: "Order ${exchangeId}"
        - to:
            uri: iggy:orders
            parameters:
              streamName: shop

- route:
    from:
      uri: iggy:orders
      parameters:
        streamName: shop
        consumerGroupName: stock
      steps:
        - log:
            message: "${header.CamelIggyMessageOffset}: ${body}"
```

```properties
camel.component.iggy.username = iggy
camel.component.iggy.password = Secret123!
```

```bash
camel infra run iggy
```

-   A topic belongs to a stream. Camel creates both when they are not there
    
-   Iggy remembers by `consumerGroupName` how far you are. A stopped application gets the messages that it missed, and a new group begins with the oldest message
    
-   Each message goes to one consumer of a group. Another group gets all messages too
    
-   The message body is a `byte[]`. The producer does not send the headers of the message
    

## When a Message Fails

Iggy counts a message as done when Camel has fetched it, before the route works on it. So a message whose route fails does **not** come again, and when the application breaks, up to `pollBatchSize` (10) messages are lost. Keep failed messages yourself, with an [error handler](../../manual/error-handler.md):

**Java**

```java
from("iggy:orders?streamName=shop&consumerGroupName=stock")
    .errorHandler(deadLetterChannel("iggy:orders-failed?streamName=shop")
        .maximumRedeliveries(3).useOriginalMessage())
    .to("bean:orderService");
```

**XML**

```xml
<route>
  <errorHandler>
    <deadLetterChannel deadLetterUri="iggy:orders-failed?streamName=shop"
                       useOriginalMessage="true">
      <redeliveryPolicy maximumRedeliveries="3"/>
    </deadLetterChannel>
  </errorHandler>
  <from uri="iggy:orders?streamName=shop&amp;consumerGroupName=stock"/>
  <to uri="bean:orderService"/>
</route>
```

**YAML**

```yaml
- route:
    errorHandler:
      deadLetterChannel:
        deadLetterUri: iggy:orders-failed?streamName=shop
        useOriginalMessage: "true"
        redeliveryPolicy:
          maximumRedeliveries: 3
    from:
      uri: iggy:orders
      parameters:
        streamName: shop
        consumerGroupName: stock
      steps:
        - to:
            uri: bean:orderService
```

After three more tries, the message goes to the topic `orders-failed`, where you can look at it later.

## Where the Consumer Begins

 
| Options | The consumer reads |
| --- | --- |
| none | From where the group stopped the last time |
| `autoCommit=false` and `startingOffset=100` | From message 100 on, after each start again. The number counts in each partition of the topic. Iggy does not remember how far you are |
| `pollingStrategy=first` or `last` | For a new group: from the first message, or from the last ones, at most `pollBatchSize`. A group that Iggy knows already goes on where it stopped |

## Connect and log in

Set the server and the login once, in `application.properties`. All endpoints use them:

```properties
camel.component.iggy.host = iggy.example.com
camel.component.iggy.port = 8090
camel.component.iggy.username = orders
camel.component.iggy.password = {{env:IGGY_PASSWORD}}
```

Iggy always needs a login. For TLS, set `tlsEnabled` to `true`. When the certificate comes from a private authority, give its certificate as a PEM file with `tlsCertificatePath`.

A route with a wrong login does not start:

 
| The error has | It means |
| --- | --- |
| `IggyMissingCredentialsException` | There is no user name or password. |
| `INVALID_CREDENTIALS` | The user name or password is wrong. |

## The exact rules

The rest of the page is for looking up.

## The Body of a Message

The producer sends a `byte[]`, an `InputStream`, a `ByteBuffer` or a file body as its bytes, unchanged. Any other body is converted to text and sent as UTF-8, so marshal a `Map` or a POJO first, or it is sent as its `toString()`. A `List` of `String` or of Iggy `Message` is sent as one message per element, and an Iggy `Message` as it is. An empty `List` sends nothing. No body, or a `List` with a `null` element, fails the exchange.

The consumer sets the payload of the Iggy message as a `byte[]` body. Convert it to a `String` (for example with `convertBodyTo(String.class)`) or unmarshal it.

## Topic and Partition of a Message

The headers `CamelIggyTopicOverride` and `CamelIggyStreamOverride` of a message send it to another topic or stream.

A topic can have several partitions, and only messages of the same partition stay in order. The option `partitioning` chooses it: `balanced` spreads the messages, and `messagesKey:eu` sends all messages of the endpoint to the partition of this key.

## Netty Version Requirement

The Iggy client library requires Netty 4.2.x or later. If your application uses an older version of Netty (e.g., 4.1.x), you will need to import the Netty 4.2.x BOM in your `dependencyManagement` section to ensure compatibility with the Iggy client:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.netty</groupId>
            <artifactId>netty-bom</artifactId>
            <version>4.2.7.Final</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

## URI format

```
iggy:topic[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (32) | [Component Options](#_generated_component) (31) | [Message Headers](#_generated_headers) (9) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Iggy endpoint is configured using URI syntax:

```
iggy:topicName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **topicName** (common) | **Required** The name of the topic. The CamelIggyTopicOverride header replaces it for the producer. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autoCreateStream** (common) | Whether to create the stream if it does not exist. The producer and the consumer check it when they start, and the producer again for each message that has an override header. | true | boolean |
| **autoCreateTopic** (common) | Whether to create the topic if it does not exist, with the partitionsCount, compressionAlgorithm, messageExpiry, maxTopicSize and iggyHeaderOptions options. The producer and the consumer check it when they start, and the producer again for each message that has an override header. | true | boolean |
| **clientTransport** (common) | 
The transport that the client uses to connect to the Iggy server.

Enum values:

-   TCP
    
-   HTTP
    





 | TCP | String |
| **compressionAlgorithm** (common) | 

The compression algorithm of a topic that autoCreateTopic creates.

Enum values:

-   None
    
-   Gzip
    





 | None | CompressionAlgorithm |
| **host** (common) | The hostname or IP address of the Iggy server. | localhost | String |
| **iggyHeaderOptions** (common) | Additional options of a topic that autoCreateTopic creates, as key-value pairs that are sent to the server as strings, for example durability. |  | Map |
| **maxTopicSize** (common) | The maximum size in bytes of a topic that autoCreateTopic creates. With 0 no maximum size is set on the topic. | 0 | Long |
| **messageExpiry** (common) | The time in seconds after which the server deletes the messages of a topic that autoCreateTopic creates. With 0 no expiry is set on the topic. | 0 | Long |
| **partitionsCount** (common) | The number of partitions of a topic that autoCreateTopic creates. | 1 | Long |
| **port** (common) | The port of the Iggy server. The default 8090 is the default port of the TCP transport of the server, so set the HTTP port of the server when clientTransport is HTTP. | 8090 | int |
| **streamId** (common) | The ID of a stream that autoCreateStream looks up for the stream of the endpoint: if no stream has this ID, a stream named streamName is created. The stream of a CamelIggyStreamOverride header is looked up and created by its name. The producer and the consumer always address the stream by its name. |  | Long |
| **streamName** (common) | The name of the stream that holds the topic. Required. The CamelIggyStreamOverride header replaces it for the producer. |  | String |
| **autoCommit** (consumer) | Whether the server stores the offset of the consumer group when it returns the polled messages, before the route processes them. If false, the consumer polls each partition from startingOffset and keeps the offsets in memory only, so it starts again from startingOffset after a restart. | true | boolean |
| **consumerGroupName** (consumer) | The name of the consumer group that the consumer joins, and creates if it does not exist. Required for the consumer. |  | String |
| **consumersCount** (consumer) | **Deprecated** The number of threads of the thread pool of the consumer. The consumer runs one polling task, so one thread polls the topic. Deprecation note: The consumer polls the topic with one task, so a value above 1 only adds idle threads. | 1 | int |
| **partitionId** (consumer) | The ID of the partition that the consumer polls. If not set, the server chooses the partition for the member of the consumer group. |  | Long |
| **pollBatchSize** (consumer) | The maximum number of messages that the consumer polls in one request. | 10 | Long |
| **pollingStrategy** (consumer) | 

Where the consumer starts when autoCommit is true and the server has no offset stored for the consumer group: next and first start with the first message of each partition, and last with the last messages of each partition, at most pollBatchSize. With a stored offset, such as after a restart, the consumer always continues with the messages after it.

Enum values:

-   next
    
-   first
    
-   last
    





 | next | String |
| **shutdownTimeout** (consumer) | The time in milliseconds that the consumer waits for its polling thread to finish when it stops, before it interrupts the thread. | 30000 | int |
| **startingOffset** (consumer) | The offset of the first message that the consumer polls from each partition when autoCommit is false. 0 is the first message of the partition. | 0 | Long |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **partitioning** (producer) | How the producer chooses the partition of the messages it sends, as an org.apache.iggy.message.Partitioning or as text: balanced() (the text balanced) spreads them over the partitions, partitionId(Long) (for example the text partitionId:2) sends to one partition and messagesKey(String) (for example the text messagesKey:order-1) to the partition of a key. | balanced | Partitioning |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **headerFilterStrategy** (advanced) | To use a custom HeaderFilterStrategy to filter the user headers of a consumed Iggy message before the consumer sets them as Camel headers. The producer does not send Camel headers. |  | HeaderFilterStrategy |
| **password** (security) | The password that the client logs in with to the Iggy server. Required, together with the username option: the client fails to connect without them. |  | String |
| **sslContextParameters** (security) | Not supported: the Iggy Java client has no option for the TLS settings of an SSLContextParameters (trust store, key store, protocols and cipher suites), so the endpoint fails to start when this option is set. Use tlsEnabled and tlsCertificatePath instead. |  | SSLContextParameters |
| **tlsCertificatePath** (security) | The path to a certificate file in PEM format that the client trusts for the TLS connection to the Iggy server. If not set, the client uses the default trust store of the JVM. |  | String |
| **tlsEnabled** (security) | Whether the client connects to the Iggy server over TLS. | false | boolean |
| **username** (security) | The username that the client logs in with to the Iggy server. Required, together with the password option: the client fails to connect without them. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.iggy.`

All 31 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autoCreateStream** (common) | Whether to create the stream if it does not exist. The producer and the consumer check it when they start, and the producer again for each message that has an override header. | true | boolean |
| **autoCreateTopic** (common) | Whether to create the topic if it does not exist, with the partitionsCount, compressionAlgorithm, messageExpiry, maxTopicSize and iggyHeaderOptions options. The producer and the consumer check it when they start, and the producer again for each message that has an override header. | true | boolean |
| **clientTransport** (common) | 
The transport that the client uses to connect to the Iggy server.

Enum values:

-   TCP
    
-   HTTP
    





 | TCP | String |
| **compressionAlgorithm** (common) | 

The compression algorithm of a topic that autoCreateTopic creates.

Enum values:

-   None
    
-   Gzip
    





 | None | CompressionAlgorithm |
| **configuration** (common) | Allows to pre-configure the Iggy component with common options that the endpoints will reuse. |  | IggyConfiguration |
| **host** (common) | The hostname or IP address of the Iggy server. | localhost | String |
| **iggyHeaderOptions** (common) | Additional options of a topic that autoCreateTopic creates, as key-value pairs that are sent to the server as strings, for example durability. |  | Map |
| **maxTopicSize** (common) | The maximum size in bytes of a topic that autoCreateTopic creates. With 0 no maximum size is set on the topic. | 0 | Long |
| **messageExpiry** (common) | The time in seconds after which the server deletes the messages of a topic that autoCreateTopic creates. With 0 no expiry is set on the topic. | 0 | Long |
| **partitionsCount** (common) | The number of partitions of a topic that autoCreateTopic creates. | 1 | Long |
| **port** (common) | The port of the Iggy server. The default 8090 is the default port of the TCP transport of the server, so set the HTTP port of the server when clientTransport is HTTP. | 8090 | int |
| **streamId** (common) | The ID of a stream that autoCreateStream looks up for the stream of the endpoint: if no stream has this ID, a stream named streamName is created. The stream of a CamelIggyStreamOverride header is looked up and created by its name. The producer and the consumer always address the stream by its name. |  | Long |
| **streamName** (common) | The name of the stream that holds the topic. Required. The CamelIggyStreamOverride header replaces it for the producer. |  | String |
| **autoCommit** (consumer) | Whether the server stores the offset of the consumer group when it returns the polled messages, before the route processes them. If false, the consumer polls each partition from startingOffset and keeps the offsets in memory only, so it starts again from startingOffset after a restart. | true | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **consumerGroupName** (consumer) | The name of the consumer group that the consumer joins, and creates if it does not exist. Required for the consumer. |  | String |
| **consumersCount** (consumer) | **Deprecated** The number of threads of the thread pool of the consumer. The consumer runs one polling task, so one thread polls the topic. Deprecation note: The consumer polls the topic with one task, so a value above 1 only adds idle threads. | 1 | int |
| **partitionId** (consumer) | The ID of the partition that the consumer polls. If not set, the server chooses the partition for the member of the consumer group. |  | Long |
| **pollBatchSize** (consumer) | The maximum number of messages that the consumer polls in one request. | 10 | Long |
| **pollingStrategy** (consumer) | 

Where the consumer starts when autoCommit is true and the server has no offset stored for the consumer group: next and first start with the first message of each partition, and last with the last messages of each partition, at most pollBatchSize. With a stored offset, such as after a restart, the consumer always continues with the messages after it.

Enum values:

-   next
    
-   first
    
-   last
    





 | next | String |
| **shutdownTimeout** (consumer) | The time in milliseconds that the consumer waits for its polling thread to finish when it stops, before it interrupts the thread. | 30000 | int |
| **startingOffset** (consumer) | The offset of the first message that the consumer polls from each partition when autoCommit is false. 0 is the first message of the partition. | 0 | Long |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **partitioning** (producer) | How the producer chooses the partition of the messages it sends, as an org.apache.iggy.message.Partitioning or as text: balanced() (the text balanced) spreads them over the partitions, partitionId(Long) (for example the text partitionId:2) sends to one partition and messagesKey(String) (for example the text messagesKey:order-1) to the partition of a key. | balanced | Partitioning |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **password** (security) | The password that the client logs in with to the Iggy server. Required, together with the username option: the client fails to connect without them. |  | String |
| **sslContextParameters** (security) | Not supported: the Iggy Java client has no option for the TLS settings of an SSLContextParameters (trust store, key store, protocols and cipher suites), so the endpoint fails to start when this option is set. Use tlsEnabled and tlsCertificatePath instead. |  | SSLContextParameters |
| **tlsCertificatePath** (security) | The path to a certificate file in PEM format that the client trusts for the TLS connection to the Iggy server. If not set, the client uses the default trust store of the JVM. |  | String |
| **tlsEnabled** (security) | Whether the client connects to the Iggy server over TLS. | false | boolean |
| **useGlobalSslContextParameters** (security) | Not supported: when true and a global SSLContextParameters is configured, the endpoints fail to start, as the Iggy Java client has no option for these TLS settings. Use tlsEnabled and tlsCertificatePath instead. | false | boolean |
| **username** (security) | The username that the client logs in with to the Iggy server. Required, together with the password option: the client fails to connect without them. |  | String |

## Message Headers

The Iggy component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIggyMessageId** (consumer) Constant: [`MESSAGE_ID`](https://javadoc.io/doc/org.apache.camel/camel-iggy/latest/org/apache/camel/component/iggy/IggyConstants.html#MESSAGE_ID) | The unique identifier of the message. |  | MessageId |
| **CamelIggyMessageOffset** (consumer) Constant: [`MESSAGE_OFFSET`](https://javadoc.io/doc/org.apache.camel/camel-iggy/latest/org/apache/camel/component/iggy/IggyConstants.html#MESSAGE_OFFSET) | The offset of the message in the partition. |  | BigInteger |
| **CamelIggyMessageTimestamp** (consumer) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-iggy/latest/org/apache/camel/component/iggy/IggyConstants.html#MESSAGE_TIMESTAMP) | The time at which the server stored the message, in microseconds since the Unix epoch. |  | BigInteger |
| **CamelIggyMessageOriginTimestamp** (consumer) Constant: [`MESSAGE_ORIGIN_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-iggy/latest/org/apache/camel/component/iggy/IggyConstants.html#MESSAGE_ORIGIN_TIMESTAMP) | The time at which the client created the message, in microseconds since the Unix epoch. |  | BigInteger |
| **CamelIggyMessageChecksum** (consumer) Constant: [`MESSAGE_CHECKSUM`](https://javadoc.io/doc/org.apache.camel/camel-iggy/latest/org/apache/camel/component/iggy/IggyConstants.html#MESSAGE_CHECKSUM) | The checksum of the message, which the server computes. |  | BigInteger |
| **CamelIggyMessageLength** (consumer) Constant: [`MESSAGE_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-iggy/latest/org/apache/camel/component/iggy/IggyConstants.html#MESSAGE_LENGTH) | The length of the payload of the message, in bytes. |  | Long |
| **CamelIggyMessageSize** (consumer) Constant: [`MESSAGE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-iggy/latest/org/apache/camel/component/iggy/IggyConstants.html#MESSAGE_SIZE) | The size of the message in bytes: the header, the payload and the user headers. |  | int |
| **CamelIggyTopicOverride** (producer) Constant: [`TOPIC_OVERRIDE`](https://javadoc.io/doc/org.apache.camel/camel-iggy/latest/org/apache/camel/component/iggy/IggyConstants.html#TOPIC_OVERRIDE) | The name of the topic to send to, instead of the topic of the endpoint. The producer creates the topic if it does not exist and autoCreateTopic is true. |  | String |
| **CamelIggyStreamOverride** (producer) Constant: [`STREAM_OVERRIDE`](https://javadoc.io/doc/org.apache.camel/camel-iggy/latest/org/apache/camel/component/iggy/IggyConstants.html#STREAM_OVERRIDE) | The name of the stream to send to, instead of the streamName of the endpoint. The producer creates the stream if it does not exist, when autoCreateStream is true; streamId is used only for the stream of the endpoint. |  | String |

## Message Body

The message body at each side of the Iggy component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` (`byte[]`) | The payload of the Iggy message as a byte array: convert or unmarshal it. |
| **Producer input** | `any` | Bytes, a stream or a file is sent as its bytes, and any other body is converted to text and sent as UTF-8, so a Map or a POJO is sent as its toString(): marshal it first. A List of String or of Iggy Message is sent as one message per element, and an Iggy Message as it is. An empty List sends nothing, and no body or a List with a null element fails. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).