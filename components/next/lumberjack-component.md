# Lumberjack

**Since Camel 2.18**

**Only consumer is supported**

The Lumberjack component retrieves logs sent over the network using the Lumberjack protocol, from [Filebeat](https://www.elastic.co/beats/filebeat/), for instance. The network communication can be secured with SSL.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-lumberjack</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

lumberjack:host
lumberjack:host:port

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

The Lumberjack component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **sslContextParameters** (security) | The SSL configuration to accept the connections of the Lumberjack clients over TLS: the key store with the server certificate and, to require client certificates, the trust store and the clientAuthentication of the server parameters. It applies to the endpoints that do not set their own sslContextParameters, unless useGlobalSslContextParameters is enabled and the CamelContext has a global SSL configuration, which then takes precedence. |  | SSLContextParameters |
| **useGlobalSslContextParameters** (security) | Whether to use the global SSL configuration of the CamelContext for the endpoints that do not set their own sslContextParameters. When the CamelContext has a global SSL configuration, it takes precedence over the sslContextParameters of this component. | false | boolean |

## Endpoint Options

The Lumberjack endpoint is configured using URI syntax:

lumberjack:host:port

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (consumer) | **Required** The host name or IP address of the network interface to listen on for the connections of the Lumberjack clients, such as 0.0.0.0 to listen on all the interfaces. Enclose an IPv6 address literal in brackets, such as \[::1\] or \[::\]. |  | String |
| **port** (consumer) | The TCP port to listen on for the connections of the Lumberjack clients. 0 lets the operating system pick a free port. | 5044 | int |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **sslContextParameters** (consumer) | The SSL configuration to accept the connections of the Lumberjack clients over TLS: the key store with the server certificate and, to require client certificates, the trust store and the clientAuthentication of the server parameters. When not set, the global SSL configuration (if useGlobalSslContextParameters is enabled on the component) or the sslContextParameters of the component is used; when none is set, the connections are plain TCP without TLS. |  | SSLContextParameters |
| **backlog** (consumer (advanced)) | The maximum number of incoming connections that wait to be accepted by the TCP server (SO\_BACKLOG). The operating system may limit it. Must be at least 1. | 100 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **maximumPoolSize** (consumer (advanced)) | The number of threads of the EventExecutorGroup that the consumer uses to route the messages, which keeps the messages of a connection in order and keeps the Netty event loop free when the route blocks. Must be at least 1. | 16 | int |
| **workerCount** (consumer (advanced)) | The number of threads of the worker EventLoopGroup, which does the I/O of the connections and decodes their frames. Must be at least 1. | 16 | int |
| **maxDecompressedSize** (advanced) | The maximum size in bytes of the inflated payload of a compressed frame. If decompressing a frame would produce more than this many bytes, the frame is rejected and its connection is closed. This bounds how much memory a single compressed frame can expand into. Use 0 or a negative value for no limit. | 134217728 | long |
| **maxFrameSize** (advanced) | The maximum value of a length or a count that a Lumberjack client may declare in a frame: the size in bytes of a string or of a compressed payload, the number of entries of a data frame, or the number of messages of a window. The server checks the value before it buffers that many bytes. A frame that declares a negative value, or a value above this limit, is rejected and its connection is closed. This does not limit the total size of a window, which holds all its messages until it is complete. Use 0 or a negative value for no limit. | 67108864 | int |

## Message Body

The message body at each side of the Lumberjack component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `map`, `list`, `text`, `value` or `null` | The log event: a Map of its fields, such as message, source and host, with the nested objects as Maps and the arrays as Lists. A JSON frame that is not an object gives a List, a String, a number, a boolean or null. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

The result body is a `Map<String, Object>` object.

### Threads and connections

The consumer runs a Netty TCP server. The `workerCount` option (16 by default) sets the number of Netty I/O threads, which read and decode the frames of the connections. The `maximumPoolSize` option (16 by default) sets the number of threads that route the messages, so the I/O threads do not block while a message is routed; the messages of a connection stay in order. The `backlog` option (100 by default) sets the maximum number of incoming connections that wait to be accepted (`SO_BACKLOG`). All three must be at least 1, otherwise the route fails to start.

```java
from("lumberjack:0.0.0.0?workerCount=8&maximumPoolSize=32&backlog=500")
    .to("log:beats");
```

## Examples

Lumberjack usage samples.

### Example 1: Streaming the log messages

-   Java
    
-   XML
    
-   YAML
    

```java
from("lumberjack:0.0.0.0")
    .setBody(simple("${body[message]}"))
    .to("stream:out");
```

```xml
<route>
  <from uri="lumberjack:0.0.0.0"/>
  <setBody>
    <simple>${body[message]}</simple>
  </setBody>
  <to uri="stream:out"/>
</route>
```

```yaml
- route:
    from:
      uri: lumberjack:0.0.0.0
      steps:
        - setBody:
            expression:
              simple:
                expression: "${body[message]}"
        - to:
            uri: stream:out
```