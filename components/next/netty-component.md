# Netty

**Since Camel 2.14**

**Both producer and consumer are supported**

The Netty component in Camel is a socket communication component, based on the [Netty](http://netty.io/) project version 4. Netty is a NIO client server framework that enables quick and easy development of network applications such as protocol servers and clients. Netty greatly simplifies and streamlines network programming such as TCP and UDP socket server.

This Camel component supports both producer and consumer endpoints.

The Netty component has several options and allows fine-grained control of a number of TCP/UDP communication parameters (buffer sizes, `keepAlive`, `tcpNoDelay`, etc.), and facilitates both In-Only and In-Out communication on a Camel route.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-netty</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

The URI scheme for a netty component is as follows

TCP

netty:tcp://0.0.0.0:99999\[?options\]

UDP

netty:udp://remotehost:99999/\[?options\]

This component supports producer and consumer endpoints for both TCP and UDP.

For a producer, the host is the server to connect to. For a consumer, the host is the address that the server listens on. With `localhost` (or `127.0.0.1`) only clients on the same machine can connect. Use `0.0.0.0` to listen on all network interfaces, or the address of one interface.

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

The Netty component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (common) | The configuration with the default settings of the endpoints that this component creates; each endpoint gets a copy of it. |  | NettyConfiguration |
| **disconnect** (common) | Whether to close the channel after use: the producer closes it when the reply is received (or when the request is written, if sync is false), and the consumer closes it after it writes the reply. The CamelNettyCloseChannelWhenComplete header overrides it per message. | false | boolean |
| **keepAlive** (common) | Whether to set the SO\_KEEPALIVE socket option on TCP connections (the connections of the producer, and the ones a TCP server accepts), so the operating system sends keep-alive probes on an idle connection and notices a peer that is gone. netty-http also uses it as the default of the Connection header (keep-alive or close). | true | boolean |
| **reuseAddress** (common) | Whether to set the SO\_REUSEADDR socket option, which allows binding to a local address and port that a previous socket still holds (such as a connection in TIME\_WAIT), for example when a server restarts. | true | boolean |
| **reuseChannel** (common) | Whether to use the same channel (connection) for the whole processing of an exchange. The producer keeps the channel in the CamelNettyChannel exchange property and uses it again when the same exchange is sent again, for example to call a server several times in one route. The channel goes back to the producer pool when the exchange is done, or is closed if disconnect is true. The consumer stores the channel of the received message in the same exchange property. | false | boolean |
| **sync** (common) | Whether the endpoint uses request-reply (true) or one-way (false). With true the producer waits for the reply of the remote server, and the consumer writes the result of the route back as the reply. With false the producer does not wait for a reply, and the consumer sends none. | true | boolean |
| **tcpNoDelay** (common) | Whether to set the TCP\_NODELAY socket option on TCP connections, which turns off Nagle’s algorithm so small writes are sent at once instead of being combined. | true | boolean |
| **networkInterface** (common (advanced)) | The name of the network interface (such as eth0) for UDP multicast: a UDP consumer whose host is a multicast address joins the group on it (lo when not set), and the producer sends multicast datagrams through it (IP\_MULTICAST\_IF). |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **clientMode** (consumer) | Whether the consumer connects to the remote host and port as a TCP client, instead of listening as a server, and receives the messages that the remote server sends on that connection. Only used for TCP. | false | boolean |
| **muteException** (consumer) | If enabled and an Exchange failed processing on the consumer side the response written back to the remote peer won’t contain the exception’s class, message or stack trace. | true | boolean |
| **reconnect** (consumer) | Whether a consumer in clientMode connects again when the connection is closed or cannot be made. If the first connection fails, the consumer then starts without a connection and keeps trying; when false, the consumer fails to start. | true | boolean |
| **reconnectInterval** (consumer) | The time in milliseconds that a consumer in clientMode waits before each attempt to connect again. | 10000 | int |
| **backlog** (consumer (advanced)) | The maximum number of incoming connections that wait to be accepted by the TCP server (SO\_BACKLOG). The operating system may limit it. When 0 (not set), Netty uses the SOMAXCONN value of the operating system. |  | int |
| **bossCount** (consumer (advanced)) | The number of threads of the boss EventLoopGroup, which accepts the connections of a TCP server. Not used when bossGroup is set. | 1 | int |
| **bossGroup** (consumer (advanced)) | An explicit EventLoopGroup to use as the boss group of a TCP server, which accepts the connections, for example to share it among several consumers. When not set, each consumer creates its own with bossCount threads. |  | EventLoopGroup |
| **broadcast** (consumer (advanced)) | Whether to set the SO\_BROADCAST socket option on UDP channels, which allows sending datagrams to a broadcast address. Multicast does not need it: a UDP consumer whose host is a multicast address joins that group. | false | boolean |
| **disconnectOnNoReply** (consumer (advanced)) | Whether the consumer closes the channel when sync is true and there is no reply to write back (the body is null), so the client does not wait for a reply. | true | boolean |
| **executorService** (consumer (advanced)) | A custom Netty EventExecutorGroup that the consumers of this component use to route the messages when usingExecutorService is true, instead of the one that the component creates. |  | EventExecutorGroup |
| **maximumPoolSize** (consumer (advanced)) | The number of threads of the EventExecutorGroup that the consumers of this component use to route the messages (see usingExecutorService). The group has at least one thread more than the Netty default event loop size (twice the number of CPU cores, or the io.netty.eventLoopThreads system property), so a smaller value has no effect. Not used when executorService is set. |  | int |
| **nettyServerBootstrapFactory** (consumer (advanced)) | A custom NettyServerBootstrapFactory that the consumer starts instead of creating its own server bootstrap. The consumer does not initialize it, and serverInitializerFactory is then not used. Not used by netty-http. |  | NettyServerBootstrapFactory |
| **serverClosedChannelExceptionCaughtLogLevel** (consumer (advanced)) | 
If the server (NettyConsumer) catches an java.nio.channels.ClosedChannelException then its logged using this logging level. This is used to avoid logging the closed channel exceptions, as clients can disconnect abruptly and then cause a flood of closed exceptions in the Netty server.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | DEBUG | LoggingLevel |
| **serverExceptionCaughtLogLevel** (consumer (advanced)) | 

The logging level at which the consumer logs the exceptions it catches, other than a java.nio.channels.ClosedChannelException (see serverClosedChannelExceptionCaughtLogLevel).

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | WARN | LoggingLevel |
| **serverInitializerFactory** (consumer (advanced)) | A custom ServerInitializerFactory that builds the channel pipeline (handlers, encoders and decoders) of the consumer, instead of the default one. Not used by netty-http. |  | ServerInitializerFactory |
| **usingExecutorService** (consumer (advanced)) | Whether the consumer routes the messages on the threads of the EventExecutorGroup of the component (see maximumPoolSize and executorService), which keeps the messages of a channel in order and keeps the Netty event loop free when the route blocks. When false, the messages are routed on the Netty worker (event loop) threads. | true | boolean |
| **connectTimeout** (producer) | The time in milliseconds to wait for a TCP connection to the remote server to be established (the Netty CONNECT\_TIMEOUT\_MILLIS option), used by the producer and by a consumer in clientMode. 0 means no timeout. | 10000 | int |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **requestTimeout** (producer) | The time in milliseconds that the producer waits for the reply of the remote server. It uses Netty’s ReadTimeoutHandler: the exchange fails with a ReadTimeoutException when no data is read on the channel within this time. 0 (the default) means no timeout. The CamelNettyRequestTimeout header overrides it per message. |  | long |
| **clientInitializerFactory** (producer (advanced)) | A custom ClientInitializerFactory that builds the channel pipeline (handlers, encoders and decoders) of the producer, instead of the default one. |  | ClientInitializerFactory |
| **correlationManager** (producer (advanced)) | A custom NettyCamelStateCorrelationManager that matches each reply to its request, needed to send several requests concurrently over one channel (producerPoolEnabled=false): the requests and replies must carry a correlation id. Extending TimeoutCorrelationManagerSupport adds the handling of timeouts. |  | NettyCamelStateCorrelationManager |
| **lazyChannelCreation** (producer (advanced)) | Whether the producer opens its first connection when the first message is sent (true), or when it starts (false). With false, the producer fails to start when the remote server cannot be reached. | true | boolean |
| **producerPoolBlockWhenExhausted** (producer (advanced)) | Whether the producer waits for a free channel when the producer pool has producerPoolMaxTotal channels in use (true), or fails at once with a NoSuchElementException (false). producerPoolMaxWait sets how long it waits. | true | boolean |
| **producerPoolEnabled** (producer (advanced)) | Whether the producer uses a pool of channels, one channel for each request in flight (true), or a single shared channel for all requests (false). With a shared channel and request-reply, the replies can come back out of order: you then need a correlationManager that matches each reply to its request by a correlation id in both messages. | true | boolean |
| **producerPoolMaxIdle** (producer (advanced)) | The maximum number of idle channels that the producer pool keeps; a channel given back to a full pool is closed. A negative value means no limit. | 100 | int |
| **producerPoolMaxTotal** (producer (advanced)) | The maximum number of channels (connections) in the producer pool, in use or idle. A negative value means no limit. Do not set it too low (such as 1): the pool needs room for a new channel, for example when a retry happens, and with producerPoolBlockWhenExhausted=true (the default) the producer then waits for a free channel, which can make the application hang. | \-1 | int |
| **producerPoolMaxWait** (producer (advanced)) | The maximum time in milliseconds that the producer waits for a free channel when the producer pool is exhausted and producerPoolBlockWhenExhausted is true; it then fails with a NoSuchElementException. A negative value waits forever, and 0 fails at once. | \-1 | long |
| **producerPoolMinEvictableIdle** (producer (advanced)) | The time in milliseconds that a channel must be idle in the producer pool before the pool closes it (the pool checks every 30 seconds). 0 or a negative value keeps idle channels open. | 300000 | long |
| **producerPoolMinIdle** (producer (advanced)) | The minimum number of idle channels that the producer pool keeps: every 30 seconds, the pool opens new connections to the remote server to keep this many. 0 keeps none. |  | int |
| **udpConnectionlessSending** (producer (advanced)) | Whether the UDP producer sends from an unconnected channel (fire and forget). A channel connected to the remote host and port (false) gets a PortUnreachableException when nothing listens on the remote port. | false | boolean |
| **useByteBuf** (producer (advanced)) | Whether to convert the message body to a Netty ByteBuf (with the type converters) before writing it: the request of the producer, and the reply of the consumer. The exchange fails when the body cannot be converted. | false | boolean |
| **allowSerializedHeaders** (advanced) | Only used for TCP when transferExchange is true. When set to true, serializable objects in headers and properties will be added to the exchange. Otherwise Camel will exclude any non-serializable objects and log it at WARN level. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **channelGroup** (advanced) | An explicit Netty ChannelGroup in which a TCP server (consumer) or the producer keeps its open channels, and closes them when it stops. When not set, each creates its own. |  | ChannelGroup |
| **nativeTransport** (advanced) | Whether to use a Netty native transport (epoll on Linux, kqueue on macOS and BSD) instead of NIO. The netty-transport-native-epoll or netty-transport-native-kqueue JAR for the operating system must be on the classpath; the endpoint fails to start when neither transport is available. | false | boolean |
| **noReplyLogLevel** (advanced) | 

The logging level to use when there is nothing to send: on the consumer (if sync is enabled) when there is no reply to send back, and on the producer when the message has no body.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | WARN | LoggingLevel |
| **options** (advanced) | Additional Netty channel options, each set with the option. prefix and the name of a Netty ChannelOption constant, for example option.SO\_LINGER=5. Only channel options with a boolean or integer value (such as SO\_LINGER, SO\_TIMEOUT, IP\_TOS, IP\_MULTICAST\_TTL or WRITE\_SPIN\_COUNT) are recognized; other names are ignored. The producer sets them on the channels it opens (it skips the child. options). The consumer passes the values to Netty as text, which Netty rejects for these options, so the consumer fails to start. This is a multi-value option with prefix: option. |  | Map |
| **receiveBufferSize** (advanced) | The size in bytes of the socket receive buffer (SO\_RCVBUF). Only used for UDP. | 65536 | int |
| **receiveBufferSizePredictor** (advanced) | The size in bytes of the buffer that a UDP consumer allocates for each read (a Netty FixedRecvByteBufAllocator), which is the largest datagram it receives in full. When not set, Netty’s default of 2048 bytes applies. Only used by the UDP consumer. |  | int |
| **sendBufferSize** (advanced) | The size in bytes of the socket send buffer (SO\_SNDBUF). Only used for UDP. | 65536 | int |
| **shutdownTimeout** (advanced) | The maximum time in milliseconds that a stopping TCP consumer waits for its channels to close and for each of its thread pools to shut down. It continues after that time without waiting further. | 100 | int |
| **transferExchange** (advanced) | Only used for TCP. You can transfer the exchange over the wire instead of just the body. The following fields are transferred: In body, Out body, fault body, In headers, Out headers, fault headers, exchange properties, exchange exception. This requires that the objects are serializable. Camel will exclude any non-serializable objects and log it at WARN level. The connection headers (CamelNettyRemoteAddress, CamelNettyLocalAddress, CamelNettyChannelHandlerContext, CamelNettySSLSession and the CamelNettySSLClientCert headers) and the CamelNettyRemoteAddress and CamelNettyChannel exchange properties are always the ones of the receiving side: the connection it accepted is the source of truth, and these values are never taken from the transferred exchange. | false | boolean |
| **udpByteArrayCodec** (advanced) | Whether the default codec of a UDP endpoint sends and receives the datagram content as a byte array instead of a String. Only used for UDP, when textline is false and no encoders and decoders are set. | false | boolean |
| **unixDomainSocketPath** (advanced) | The path of a Unix domain socket that the TCP server (consumer) or the producer uses instead of a TCP socket. Host and port are still required, but are not used. Requires nativeTransport=true, and is not used with clientMode or UDP. |  | String |
| **workerCount** (advanced) | The number of threads of the worker EventLoopGroup, which does the I/O of the channels. When 0 (not set), Netty’s default applies: twice the number of CPU cores, or the value of the io.netty.eventLoopThreads system property. Not used when workerGroup is set. |  | int |
| **workerGroup** (advanced) | An explicit EventLoopGroup to use as the worker group, which does the I/O of the channels, for example to share it among several consumers and producers. When not set, each consumer and producer creates its own with workerCount threads. |  | EventLoopGroup |
| **allowDefaultCodec** (codec) | Whether to install the default codec (a String codec, or the textline or UDP byte array codec) when no encoders and decoders are set. When false, no codec is installed and the messages are Netty ByteBuf. | true | boolean |
| **autoAppendDelimiter** (codec) | Whether or not to auto append missing end delimiter when sending using the textline codec. | true | boolean |
| **decoderMaxLineLength** (codec) | The maximum length in bytes of a line that the textline codec decodes. A longer line is dropped and fails with a Netty TooLongFrameException. | 1024 | int |
| **decoders** (codec) | The decoders (Netty ChannelHandler) to add to the channel pipeline, as a comma-separated list of references to beans in the registry, each prefixed with #. |  | String |
| **delimiter** (codec) | 

The delimiter of the textline codec: LINE (a line break, LF or CR LF) or NULL (a null byte).

Enum values:

-   LINE
    
-   NULL
    





 | LINE | TextLineDelimiter |
| **encoders** (codec) | The encoders (Netty ChannelHandler) to add to the channel pipeline, as a comma-separated list of references to beans in the registry, each prefixed with #. |  | String |
| **encoding** (codec) | The charset (such as UTF-8 or ISO-8859-1) of the String codec that Camel installs (the textline codec or the default String codec). UTF-8 when not set. When set, it is also set as the charset of the exchanges (the CamelCharsetName exchange property). |  | String |
| **textline** (codec) | Whether to use the text line codec when no encoders and decoders are set: each message is a line of text that ends with the delimiter, and the body is converted to a String before it is sent. When false, the default codec is a String codec without framing, so over TCP each read from the socket becomes one message. | false | boolean |
| **enabledProtocols** (security) | The SSL/TLS protocols to enable, as a comma-separated list. Not used when sslContextParameters is set. | TLSv1.2,TLSv1.3 | String |
| **hostnameVerification** (security) | To enable hostname verification on the client SSLEngine. It is also enabled by the endpointIdentificationAlgorithm of the client parameters of the sslContextParameters. | false | boolean |
| **keyStoreFormat** (security) | The type of the keystore and the truststore, such as JKS or PKCS12. Defaults to JKS if not set. |  | String |
| **keyStoreResource** (security) | The keystore with the key and certificate of this endpoint, used when ssl is true and sslContextParameters is not set. Is loaded by default from classpath, but you can prefix with classpath:, file:, or http: to load the resource from different systems. |  | String |
| **needClientAuth** (security) | Configures whether the server needs client authentication when using SSL. | false | boolean |
| **passphrase** (security) | Password to use for the keyStore and trustStore. The same password must be configured for both resources. |  | String |
| **securityProvider** (security) | The algorithm of the KeyManagerFactory and the TrustManagerFactory, such as SunX509 or PKIX. Defaults to SunX509 if not set. |  | String |
| **ssl** (security) | Whether to use SSL/TLS on the connections of this endpoint. | false | boolean |
| **sslClientCertHeaders** (security) | When enabled and in SSL mode, then the Netty consumer will enrich the Camel Message with headers having information about the client certificate such as subject name, issuer name, serial number, and the valid date range. | false | boolean |
| **sslContextParameters** (security) | The SSLContextParameters that configure SSL/TLS when ssl is true. |  | SSLContextParameters |
| **sslHandler** (security) | A custom Netty SslHandler to use when ssl is true, instead of the one that Camel creates. |  | SslHandler |
| **trustStoreResource** (security) | The truststore with the certificates that this endpoint trusts, used when ssl is true and sslContextParameters is not set. Is loaded by default from classpath, but you can prefix with classpath:, file:, or http: to load the resource from different systems. |  | String |
| **useGlobalSslContextParameters** (security) | Enable usage of global SSL context parameters. | false | boolean |

## Endpoint Options

The Netty endpoint is configured using URI syntax:

netty:protocol://host:port

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **protocol** (common) | 
**Required** The transport protocol: tcp or udp.

Enum values:

-   tcp
    
-   udp
    





 |  | String |
| **host** (common) | **Required** The host name or IP address. For the consumer it is the local address to bind to, such as localhost, or 0.0.0.0 for all network interfaces; a UDP consumer joins the multicast group when it is a multicast address. For the producer, and for a consumer in clientMode, it is the remote host to connect to. |  | String |
| **port** (common) | **Required** The port number: the local port the consumer listens on, or the remote port that the producer (and a consumer in clientMode) connects to. |  | int |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **disconnect** (common) | Whether to close the channel after use: the producer closes it when the reply is received (or when the request is written, if sync is false), and the consumer closes it after it writes the reply. The CamelNettyCloseChannelWhenComplete header overrides it per message. | false | boolean |
| **keepAlive** (common) | Whether to set the SO\_KEEPALIVE socket option on TCP connections (the connections of the producer, and the ones a TCP server accepts), so the operating system sends keep-alive probes on an idle connection and notices a peer that is gone. netty-http also uses it as the default of the Connection header (keep-alive or close). | true | boolean |
| **reuseAddress** (common) | Whether to set the SO\_REUSEADDR socket option, which allows binding to a local address and port that a previous socket still holds (such as a connection in TIME\_WAIT), for example when a server restarts. | true | boolean |
| **reuseChannel** (common) | Whether to use the same channel (connection) for the whole processing of an exchange. The producer keeps the channel in the CamelNettyChannel exchange property and uses it again when the same exchange is sent again, for example to call a server several times in one route. The channel goes back to the producer pool when the exchange is done, or is closed if disconnect is true. The consumer stores the channel of the received message in the same exchange property. | false | boolean |
| **sync** (common) | Whether the endpoint uses request-reply (true) or one-way (false). With true the producer waits for the reply of the remote server, and the consumer writes the result of the route back as the reply. With false the producer does not wait for a reply, and the consumer sends none. | true | boolean |
| **tcpNoDelay** (common) | Whether to set the TCP\_NODELAY socket option on TCP connections, which turns off Nagle’s algorithm so small writes are sent at once instead of being combined. | true | boolean |
| **networkInterface** (common (advanced)) | The name of the network interface (such as eth0) for UDP multicast: a UDP consumer whose host is a multicast address joins the group on it (lo when not set), and the producer sends multicast datagrams through it (IP\_MULTICAST\_IF). |  | String |
| **clientMode** (consumer) | Whether the consumer connects to the remote host and port as a TCP client, instead of listening as a server, and receives the messages that the remote server sends on that connection. Only used for TCP. | false | boolean |
| **muteException** (consumer) | If enabled and an Exchange failed processing on the consumer side the response written back to the remote peer won’t contain the exception’s class, message or stack trace. | true | boolean |
| **reconnect** (consumer) | Whether a consumer in clientMode connects again when the connection is closed or cannot be made. If the first connection fails, the consumer then starts without a connection and keeps trying; when false, the consumer fails to start. | true | boolean |
| **reconnectInterval** (consumer) | The time in milliseconds that a consumer in clientMode waits before each attempt to connect again. | 10000 | int |
| **backlog** (consumer (advanced)) | The maximum number of incoming connections that wait to be accepted by the TCP server (SO\_BACKLOG). The operating system may limit it. When 0 (not set), Netty uses the SOMAXCONN value of the operating system. |  | int |
| **bootstrapConfiguration** (consumer (advanced)) | A NettyServerBootstrapConfiguration bean, given as a reference in the endpoint URI, whose properties are copied into the configuration of the endpoint when the endpoint is created. Not used when set on the endpoint after it is created. |  | NettyServerBootstrapConfiguration |
| **bossCount** (consumer (advanced)) | The number of threads of the boss EventLoopGroup, which accepts the connections of a TCP server. Not used when bossGroup is set. | 1 | int |
| **bossGroup** (consumer (advanced)) | An explicit EventLoopGroup to use as the boss group of a TCP server, which accepts the connections, for example to share it among several consumers. When not set, each consumer creates its own with bossCount threads. |  | EventLoopGroup |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **broadcast** (consumer (advanced)) | Whether to set the SO\_BROADCAST socket option on UDP channels, which allows sending datagrams to a broadcast address. Multicast does not need it: a UDP consumer whose host is a multicast address joins that group. | false | boolean |
| **disconnectOnNoReply** (consumer (advanced)) | Whether the consumer closes the channel when sync is true and there is no reply to write back (the body is null), so the client does not wait for a reply. | true | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **nettyServerBootstrapFactory** (consumer (advanced)) | A custom NettyServerBootstrapFactory that the consumer starts instead of creating its own server bootstrap. The consumer does not initialize it, and serverInitializerFactory is then not used. Not used by netty-http. |  | NettyServerBootstrapFactory |
| **serverClosedChannelExceptionCaughtLogLevel** (consumer (advanced)) | 

If the server (NettyConsumer) catches an java.nio.channels.ClosedChannelException then its logged using this logging level. This is used to avoid logging the closed channel exceptions, as clients can disconnect abruptly and then cause a flood of closed exceptions in the Netty server.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | DEBUG | LoggingLevel |
| **serverExceptionCaughtLogLevel** (consumer (advanced)) | 

The logging level at which the consumer logs the exceptions it catches, other than a java.nio.channels.ClosedChannelException (see serverClosedChannelExceptionCaughtLogLevel).

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | WARN | LoggingLevel |
| **serverInitializerFactory** (consumer (advanced)) | A custom ServerInitializerFactory that builds the channel pipeline (handlers, encoders and decoders) of the consumer, instead of the default one. Not used by netty-http. |  | ServerInitializerFactory |
| **usingExecutorService** (consumer (advanced)) | Whether the consumer routes the messages on the threads of the EventExecutorGroup of the component (see maximumPoolSize and executorService), which keeps the messages of a channel in order and keeps the Netty event loop free when the route blocks. When false, the messages are routed on the Netty worker (event loop) threads. | true | boolean |
| **connectTimeout** (producer) | The time in milliseconds to wait for a TCP connection to the remote server to be established (the Netty CONNECT\_TIMEOUT\_MILLIS option), used by the producer and by a consumer in clientMode. 0 means no timeout. | 10000 | int |
| **requestTimeout** (producer) | The time in milliseconds that the producer waits for the reply of the remote server. It uses Netty’s ReadTimeoutHandler: the exchange fails with a ReadTimeoutException when no data is read on the channel within this time. 0 (the default) means no timeout. The CamelNettyRequestTimeout header overrides it per message. |  | long |
| **clientInitializerFactory** (producer (advanced)) | A custom ClientInitializerFactory that builds the channel pipeline (handlers, encoders and decoders) of the producer, instead of the default one. |  | ClientInitializerFactory |
| **correlationManager** (producer (advanced)) | A custom NettyCamelStateCorrelationManager that matches each reply to its request, needed to send several requests concurrently over one channel (producerPoolEnabled=false): the requests and replies must carry a correlation id. Extending TimeoutCorrelationManagerSupport adds the handling of timeouts. |  | NettyCamelStateCorrelationManager |
| **lazyChannelCreation** (producer (advanced)) | Whether the producer opens its first connection when the first message is sent (true), or when it starts (false). With false, the producer fails to start when the remote server cannot be reached. | true | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **producerPoolBlockWhenExhausted** (producer (advanced)) | Whether the producer waits for a free channel when the producer pool has producerPoolMaxTotal channels in use (true), or fails at once with a NoSuchElementException (false). producerPoolMaxWait sets how long it waits. | true | boolean |
| **producerPoolEnabled** (producer (advanced)) | Whether the producer uses a pool of channels, one channel for each request in flight (true), or a single shared channel for all requests (false). With a shared channel and request-reply, the replies can come back out of order: you then need a correlationManager that matches each reply to its request by a correlation id in both messages. | true | boolean |
| **producerPoolMaxIdle** (producer (advanced)) | The maximum number of idle channels that the producer pool keeps; a channel given back to a full pool is closed. A negative value means no limit. | 100 | int |
| **producerPoolMaxTotal** (producer (advanced)) | The maximum number of channels (connections) in the producer pool, in use or idle. A negative value means no limit. Do not set it too low (such as 1): the pool needs room for a new channel, for example when a retry happens, and with producerPoolBlockWhenExhausted=true (the default) the producer then waits for a free channel, which can make the application hang. | \-1 | int |
| **producerPoolMaxWait** (producer (advanced)) | The maximum time in milliseconds that the producer waits for a free channel when the producer pool is exhausted and producerPoolBlockWhenExhausted is true; it then fails with a NoSuchElementException. A negative value waits forever, and 0 fails at once. | \-1 | long |
| **producerPoolMinEvictableIdle** (producer (advanced)) | The time in milliseconds that a channel must be idle in the producer pool before the pool closes it (the pool checks every 30 seconds). 0 or a negative value keeps idle channels open. | 300000 | long |
| **producerPoolMinIdle** (producer (advanced)) | The minimum number of idle channels that the producer pool keeps: every 30 seconds, the pool opens new connections to the remote server to keep this many. 0 keeps none. |  | int |
| **udpConnectionlessSending** (producer (advanced)) | Whether the UDP producer sends from an unconnected channel (fire and forget). A channel connected to the remote host and port (false) gets a PortUnreachableException when nothing listens on the remote port. | false | boolean |
| **useByteBuf** (producer (advanced)) | Whether to convert the message body to a Netty ByteBuf (with the type converters) before writing it: the request of the producer, and the reply of the consumer. The exchange fails when the body cannot be converted. | false | boolean |
| **allowSerializedHeaders** (advanced) | Only used for TCP when transferExchange is true. When set to true, serializable objects in headers and properties will be added to the exchange. Otherwise Camel will exclude any non-serializable objects and log it at WARN level. | false | boolean |
| **channelGroup** (advanced) | An explicit Netty ChannelGroup in which a TCP server (consumer) or the producer keeps its open channels, and closes them when it stops. When not set, each creates its own. |  | ChannelGroup |
| **nativeTransport** (advanced) | Whether to use a Netty native transport (epoll on Linux, kqueue on macOS and BSD) instead of NIO. The netty-transport-native-epoll or netty-transport-native-kqueue JAR for the operating system must be on the classpath; the endpoint fails to start when neither transport is available. | false | boolean |
| **noReplyLogLevel** (advanced) | 

The logging level to use when there is nothing to send: on the consumer (if sync is enabled) when there is no reply to send back, and on the producer when the message has no body.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | WARN | LoggingLevel |
| **options** (advanced) | Additional Netty channel options, each set with the option. prefix and the name of a Netty ChannelOption constant, for example option.SO\_LINGER=5. Only channel options with a boolean or integer value (such as SO\_LINGER, SO\_TIMEOUT, IP\_TOS, IP\_MULTICAST\_TTL or WRITE\_SPIN\_COUNT) are recognized; other names are ignored. The producer sets them on the channels it opens (it skips the child. options). The consumer passes the values to Netty as text, which Netty rejects for these options, so the consumer fails to start. This is a multi-value option with prefix: option. |  | Map |
| **receiveBufferSize** (advanced) | The size in bytes of the socket receive buffer (SO\_RCVBUF). Only used for UDP. | 65536 | int |
| **receiveBufferSizePredictor** (advanced) | The size in bytes of the buffer that a UDP consumer allocates for each read (a Netty FixedRecvByteBufAllocator), which is the largest datagram it receives in full. When not set, Netty’s default of 2048 bytes applies. Only used by the UDP consumer. |  | int |
| **sendBufferSize** (advanced) | The size in bytes of the socket send buffer (SO\_SNDBUF). Only used for UDP. | 65536 | int |
| **shutdownTimeout** (advanced) | The maximum time in milliseconds that a stopping TCP consumer waits for its channels to close and for each of its thread pools to shut down. It continues after that time without waiting further. | 100 | int |
| **synchronous** (advanced) | Sets whether synchronous processing should be strictly used. | false | boolean |
| **transferExchange** (advanced) | Only used for TCP. You can transfer the exchange over the wire instead of just the body. The following fields are transferred: In body, Out body, fault body, In headers, Out headers, fault headers, exchange properties, exchange exception. This requires that the objects are serializable. Camel will exclude any non-serializable objects and log it at WARN level. The connection headers (CamelNettyRemoteAddress, CamelNettyLocalAddress, CamelNettyChannelHandlerContext, CamelNettySSLSession and the CamelNettySSLClientCert headers) and the CamelNettyRemoteAddress and CamelNettyChannel exchange properties are always the ones of the receiving side: the connection it accepted is the source of truth, and these values are never taken from the transferred exchange. | false | boolean |
| **udpByteArrayCodec** (advanced) | Whether the default codec of a UDP endpoint sends and receives the datagram content as a byte array instead of a String. Only used for UDP, when textline is false and no encoders and decoders are set. | false | boolean |
| **unixDomainSocketPath** (advanced) | The path of a Unix domain socket that the TCP server (consumer) or the producer uses instead of a TCP socket. Host and port are still required, but are not used. Requires nativeTransport=true, and is not used with clientMode or UDP. |  | String |
| **workerCount** (advanced) | The number of threads of the worker EventLoopGroup, which does the I/O of the channels. When 0 (not set), Netty’s default applies: twice the number of CPU cores, or the value of the io.netty.eventLoopThreads system property. Not used when workerGroup is set. |  | int |
| **workerGroup** (advanced) | An explicit EventLoopGroup to use as the worker group, which does the I/O of the channels, for example to share it among several consumers and producers. When not set, each consumer and producer creates its own with workerCount threads. |  | EventLoopGroup |
| **allowDefaultCodec** (codec) | Whether to install the default codec (a String codec, or the textline or UDP byte array codec) when no encoders and decoders are set. When false, no codec is installed and the messages are Netty ByteBuf. | true | boolean |
| **autoAppendDelimiter** (codec) | Whether or not to auto append missing end delimiter when sending using the textline codec. | true | boolean |
| **decoderMaxLineLength** (codec) | The maximum length in bytes of a line that the textline codec decodes. A longer line is dropped and fails with a Netty TooLongFrameException. | 1024 | int |
| **decoders** (codec) | The decoders (Netty ChannelHandler) to add to the channel pipeline, as a comma-separated list of references to beans in the registry, each prefixed with #. |  | String |
| **delimiter** (codec) | 

The delimiter of the textline codec: LINE (a line break, LF or CR LF) or NULL (a null byte).

Enum values:

-   LINE
    
-   NULL
    





 | LINE | TextLineDelimiter |
| **encoders** (codec) | The encoders (Netty ChannelHandler) to add to the channel pipeline, as a comma-separated list of references to beans in the registry, each prefixed with #. |  | String |
| **encoding** (codec) | The charset (such as UTF-8 or ISO-8859-1) of the String codec that Camel installs (the textline codec or the default String codec). UTF-8 when not set. When set, it is also set as the charset of the exchanges (the CamelCharsetName exchange property). |  | String |
| **textline** (codec) | Whether to use the text line codec when no encoders and decoders are set: each message is a line of text that ends with the delimiter, and the body is converted to a String before it is sent. When false, the default codec is a String codec without framing, so over TCP each read from the socket becomes one message. | false | boolean |
| **enabledProtocols** (security) | The SSL/TLS protocols to enable, as a comma-separated list. Not used when sslContextParameters is set. | TLSv1.2,TLSv1.3 | String |
| **hostnameVerification** (security) | To enable hostname verification on the client SSLEngine. It is also enabled by the endpointIdentificationAlgorithm of the client parameters of the sslContextParameters. | false | boolean |
| **keyStoreFormat** (security) | The type of the keystore and the truststore, such as JKS or PKCS12. Defaults to JKS if not set. |  | String |
| **keyStoreResource** (security) | The keystore with the key and certificate of this endpoint, used when ssl is true and sslContextParameters is not set. Is loaded by default from classpath, but you can prefix with classpath:, file:, or http: to load the resource from different systems. |  | String |
| **needClientAuth** (security) | Configures whether the server needs client authentication when using SSL. | false | boolean |
| **passphrase** (security) | Password to use for the keyStore and trustStore. The same password must be configured for both resources. |  | String |
| **securityProvider** (security) | The algorithm of the KeyManagerFactory and the TrustManagerFactory, such as SunX509 or PKIX. Defaults to SunX509 if not set. |  | String |
| **ssl** (security) | Whether to use SSL/TLS on the connections of this endpoint. | false | boolean |
| **sslClientCertHeaders** (security) | When enabled and in SSL mode, then the Netty consumer will enrich the Camel Message with headers having information about the client certificate such as subject name, issuer name, serial number, and the valid date range. | false | boolean |
| **sslContextParameters** (security) | The SSLContextParameters that configure SSL/TLS when ssl is true. |  | SSLContextParameters |
| **sslHandler** (security) | A custom Netty SslHandler to use when ssl is true, instead of the one that Camel creates. |  | SslHandler |
| **trustStoreResource** (security) | The truststore with the certificates that this endpoint trusts, used when ssl is true and sslContextParameters is not set. Is loaded by default from classpath, but you can prefix with classpath:, file:, or http: to load the resource from different systems. |  | String |

## Message Headers

The Netty component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelNettyCloseChannelWhenComplete** (common) Constant: [`NETTY_CLOSE_CHANNEL_WHEN_COMPLETE`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_CLOSE_CHANNEL_WHEN_COMPLETE) | Whether to close the channel when the processing of the message is complete (true), or keep it open (false), overriding the disconnect option for this message. |  | Boolean |
| **CamelNettyChannelHandlerContext** (common) Constant: [`NETTY_CHANNEL_HANDLER_CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_CHANNEL_HANDLER_CONTEXT) | The Netty ChannelHandlerContext of the channel that received the message. |  | ChannelHandlerContext |
| **CamelNettyRemoteAddress** (common) Constant: [`NETTY_REMOTE_ADDRESS`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_REMOTE_ADDRESS) | The address of the remote peer of the channel. For UDP, the address of the sender of the datagram. |  | SocketAddress |
| **CamelNettyLocalAddress** (common) Constant: [`NETTY_LOCAL_ADDRESS`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_LOCAL_ADDRESS) | The local address of the channel that received the message. |  | SocketAddress |
| **CamelNettySSLSession** (common) Constant: [`NETTY_SSL_SESSION`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_SSL_SESSION) | The SSLSession of the connection, when ssl is true. |  | SSLSession |
| **CamelNettySSLClientCertSubjectName** (common) Constant: [`NETTY_SSL_CLIENT_CERT_SUBJECT_NAME`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_SSL_CLIENT_CERT_SUBJECT_NAME) | The subject name of the client certificate, when sslClientCertHeaders is true. |  | String |
| **CamelNettySSLClientCertIssuerName** (common) Constant: [`NETTY_SSL_CLIENT_CERT_ISSUER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_SSL_CLIENT_CERT_ISSUER_NAME) | The issuer name of the client certificate, when sslClientCertHeaders is true. |  | String |
| **CamelNettySSLClientCertSerialNumber** (common) Constant: [`NETTY_SSL_CLIENT_CERT_SERIAL_NO`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_SSL_CLIENT_CERT_SERIAL_NO) | The serial number of the client certificate, when sslClientCertHeaders is true. |  | String |
| **CamelNettySSLClientCertNotBefore** (common) Constant: [`NETTY_SSL_CLIENT_CERT_NOT_BEFORE`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_SSL_CLIENT_CERT_NOT_BEFORE) | The start of the validity period of the client certificate, when sslClientCertHeaders is true. |  | Date |
| **CamelNettySSLClientCertNotAfter** (common) Constant: [`NETTY_SSL_CLIENT_CERT_NOT_AFTER`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_SSL_CLIENT_CERT_NOT_AFTER) | The end of the validity period of the client certificate, when sslClientCertHeaders is true. |  | Date |
| **CamelNettyRequestTimeout** (common) Constant: [`NETTY_REQUEST_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_REQUEST_TIMEOUT) | The request timeout in milliseconds for this message, overriding the requestTimeout option of the producer. |  | Long |
| **CamelNettyChannel** (common) Constant: [`NETTY_CHANNEL`](https://javadoc.io/doc/org.apache.camel/camel-netty/latest/org/apache/camel/component/netty/NettyConstants.html#NETTY_CHANNEL) | The Netty Channel that is used again for the exchange when reuseChannel is true. It is set as an exchange property, not as a header. |  | Channel |

## Message Body

The message body at each side of the Netty component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` (`java.lang.String`) | The data received as a String in the encoding (UTF-8 by default). Over TCP the default codec has no framing, so a message may arrive split over several exchanges; textline=true gives one line per exchange.
-   With `udpByteArrayCodec=true`: `bytes` (`byte[]`)
    
-   With `allowDefaultCodec=false`: `pojo` (`io.netty.buffer.ByteBuf`)
    

Not known when `encoders` or `decoders` or `transferExchange` is set.

 |
| **Consumer reply** | `null` or `text` | With sync=true (the default) the body the route ends with is written back: a String or a Netty ByteBuf. Bytes, a stream, a Map or a POJO cannot be written and the caller gets no reply: convert it to a String first (textline=true converts any body to a line of text). No body sends nothing and closes the connection (disconnectOnNoReply).

-   With `textline=true`: `any`
    
-   With `udpByteArrayCodec=true`: `null` or `bytes`
    
-   With `allowDefaultCodec=false`: `null` or `pojo` (`io.netty.buffer.ByteBuf`)
    

Not known when `encoders` or `decoders` or `transferExchange` is set.

 |
| **Producer input** | `null` or `text` | The data to send: a String, or a Netty ByteBuf over TCP. Bytes, a stream, a file, a Map or a POJO fail with an unsupported message type: convert it to a String first, or use textline=true, which converts any body to a line of text. No body sends nothing.

-   With `textline=true`: `any`
    
-   With `udpByteArrayCodec=true`: `null` or `bytes`
    
-   With `useByteBuf=true`: `null`, `text`, `bytes` or `stream`
    
-   With `allowDefaultCodec=false`: `null` or `pojo` (`io.netty.buffer.ByteBuf`)
    

Not known when `encoders` or `decoders` or `transferExchange` is set.

 |
| **Producer output** | `text` or `null` (`java.lang.String`) | With sync=true (the default) the reply of the server as a String: over TCP without textline, the data of the first read. No body is not sent and stays null.

-   With `sync=false`: `unchanged`
    
-   With `udpByteArrayCodec=true`: `bytes` or `null` (`byte[]`)
    
-   With `allowDefaultCodec=false`: `pojo` or `null` (`io.netty.buffer.ByteBuf`)
    

Not known when `encoders` or `decoders` or `transferExchange` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

### Registry-based Options

Codec Handlers and SSL Keystores can be enlisted in the Registry, such as in the Spring XML file. The values that could be passed in are the following:

 
| Name | Description |
| --- | --- |
| `passphrase` | Password to use for the keyStore and trustStore. The same password must be configured for both resources. |
| `keyStoreFormat` | The type of the keystore and the truststore, such as `JKS` or `PKCS12`. Defaults to `JKS` if not set |
| `securityProvider` | The algorithm of the `KeyManagerFactory` and the `TrustManagerFactory`, such as `SunX509` or `PKIX`. Defaults to `SunX509` if not set. |
| `keyStoreResource` | The keystore with the key and certificate of this endpoint. It is loaded by default from classpath, but you can prefix with `"classpath:"`, `"file:"`, or `"http:"` to load the resource from different systems. |
| `trustStoreResource` | The truststore with the certificates that this endpoint trusts. It is loaded by default from classpath, but you can prefix with `"classpath:"`, `"file:"`, or `"http:"` to load the resource from different systems. |
| `sslHandler` | Reference to a class that could be used to return an SSL Handler |
| `encoders` | A list of encoders to be used. You can use a string that has values separated by comma, and have the values be looked up in the Registry. Remember to prefix the value with `#` so Camel knows it should look up. |
| `decoders` | A list of decoders to be used. You can use a string that has values separated by comma, and have the values be looked up in the Registry. Remember to prefix the value with `#` so Camel knows it should look up. |
> **Note**
> Read below about using non-shareable encoders/decoders.

#### Using non-shareable encoders or decoders

If your encoders or decoders are not shareable (e.g., they don’t have the @Shareable class annotation), then your encoder/decoder must implement the `org.apache.camel.component.netty.ChannelHandlerFactory` interface, and return a new instance in the `newChannelHandler` method. This is to ensure the encoder/decoder can safely be used. If this is not the case, then the Netty component will log a WARN when an endpoint is created.

The Netty component offers a `org.apache.camel.component.netty.ChannelHandlerFactories` factory class, that has a number of commonly used methods.

### Sending Messages to/from a Netty endpoint

#### Netty Producer

In Producer mode, the component provides the ability to send payloads to a socket endpoint using either TCP or UDP protocols (with optional SSL support).

The producer mode supports both one-way and request-response based operations.

#### Netty Consumer

In Consumer mode, the component provides the ability to:

-   listen to a specified socket using either TCP or UDP protocols (with optional SSL support),
    
-   receive requests on the socket using text/xml, binary and serialized object-based payloads and
    
-   send them along on a route as message exchanges.
    

The consumer mode supports both one-way and request-response based operations.

By default (`sync=true`), the consumer is request-response: the exchange is `InOut`, and the consumer writes the message at the end of the route back to the client, over the TCP connection, or for UDP to the address of the sender. As the exchange is `InOut`, endpoints in the route that support request/reply, such as JMS, do request/reply too. For one-way communication, set `sync=false`.

When a request-response exchange fails, the consumer writes a generic exception back to the client instead of the exception thrown by the route, so the reply carries neither its class name nor its message. With the textline codec the client receives the line `java.lang.Exception: Exchange processing failed`. Set `muteException=false` to write the exception of the route, as in earlier versions.

The default codec (no `textline`, no custom `encoders` or `decoders`) only writes text. The consumer therefore converts a reply that is not a `String` (or a `ByteBuf`), such as bytes, a stream, a file, a `Map` or the exception of a failed exchange, to a `String` before writing it, as it does with the textline codec. If no reply can be written, the consumer closes the TCP channel, so the client does not wait for a reply that never comes.

With `useByteBuf=true` a body that cannot be converted to a `ByteBuf` fails the exchange instead of sending nothing.

With `sync=false` the producer continues routing as soon as the request is written, and ignores any message the remote server sends back. The message of the exchange stays as it was, also for an `InOut` exchange.

#### Writing to the connection of a consumer

A TCP connection carries messages in both directions. A route can write to the connection of a consumer at any time, not only as the reply of a request-response exchange. The consumer sets the `CamelNettyChannelHandlerContext` header to the Netty `ChannelHandlerContext` of the connection that received the message. With `reuseChannel=true` it also stores the Netty `Channel` in the `CamelNettyChannel` exchange property.

Call `writeAndFlush` on the channel to write a message. The message goes through the encoders of the endpoint, so write a type that they accept, such as a `String` with the textline codec. Camel adds the textline delimiter only to the replies it writes itself: add the line break when you write to the channel yourself. Use `sync=false` when the consumer does not reply to each message.

To write from another route, for example to push a message to a device, keep the channels in a bean, such as a map keyed by the device id.

_Java-only: keep the channel of each device and write to it from another route_

```java
Map<String, Channel> devices = new ConcurrentHashMap<>();

from("netty:tcp://0.0.0.0:5150?textline=true&sync=false")
    .filter(body().startsWith("LOGIN "))
    .process(exchange -> {
        ChannelHandlerContext ctx = exchange.getMessage()
                .getHeader("CamelNettyChannelHandlerContext", ChannelHandlerContext.class);
        Channel channel = ctx.channel();
        String deviceId = exchange.getMessage().getBody(String.class).substring(6);
        devices.put(deviceId, channel);
        // forget the channel when the device disconnects
        channel.closeFuture().addListener(f -> devices.remove(deviceId, channel));
        channel.writeAndFlush("WELCOME\n");
    });

from("direct:push")
    .process(exchange -> {
        Channel channel = devices.get(exchange.getMessage().getHeader("deviceId", String.class));
        if (channel != null && channel.isActive()) {
            channel.writeAndFlush(exchange.getMessage().getBody(String.class) + "\n");
        }
    });
```

A consumer in `clientMode` connects to a server. When the server waits for the client to send the first message, such as a login, add a handler to the `decoders` that writes this message in `channelActive`. Netty calls `channelActive` for each new connection, also when the consumer connects again. The decoders come after the encoders in the pipeline, so this message goes through the encoders too. Setting `encoders` or `decoders` turns off the default codec and `textline`, so list all the encoders and decoders that the connection needs.

_Java-only: a clientMode consumer that sends a login message when it connects_

```java
@ChannelHandler.Sharable
public class LoginOnConnect extends ChannelInboundHandlerAdapter {

    @Override
    public void channelActive(ChannelHandlerContext ctx) throws Exception {
        ctx.writeAndFlush("LOGIN device-1\n");
        super.channelActive(ctx);
    }
}

registry.bind("stringEncoder", new StringEncoder());
registry.bind("frameDecoder",
        ChannelHandlerFactories.newDelimiterBasedFrameDecoder(1024, Delimiters.lineDelimiter(), "tcp"));
registry.bind("stringDecoder", new StringDecoder());
registry.bind("loginOnConnect", new LoginOnConnect());

from("netty:tcp://server:5150?clientMode=true&sync=false"
        + "&encoders=#stringEncoder&decoders=#frameDecoder,#stringDecoder,#loginOnConnect")
    .to("log:fromServer");
```

#### Message framing

TCP is a stream of bytes and does not keep the boundaries of the messages that the client writes. The default codec has no frame decoder, so each read from the socket becomes one exchange: a message can arrive split over several exchanges, and several messages can arrive as one. To get one exchange per message, use a codec that frames the messages:

-   `textline=true`: each message ends with the `delimiter`, a line break (`LINE`, the default) or a null byte (`NULL`), and is at most `decoderMaxLineLength` bytes long (1024 by default).
    
-   A frame decoder in `decoders`, such as `ChannelHandlerFactories.newLengthFieldBasedFrameDecoder(…​)` or `ChannelHandlerFactories.newDelimiterBasedFrameDecoder(…​)`, followed by a decoder of the payload, as in [Using Multiple Codecs](#_using_multiple_codecs).
    

#### Using Multiple Codecs

In certain cases, it may be necessary to add chains of encoders and decoders to the netty pipeline. To add multiple codecs to a Camel netty endpoint, the `encoders` and `decoders` uri parameters should be used. They are used to supply references (lists of `ChannelUpstreamHandlers` and `ChannelDownstreamHandlers`) that should be added to the pipeline.

> **Note**
> Read further about using [non-shareable encoders/decoders](#Netty-NonShareableEncodersOrDecoders).

The lists of codecs need to be added to the Camel’s registry, so they can be resolved when the endpoint is created.

_Java-only: Java programmatic registry configuration_

```java
ChannelHandlerFactory lengthDecoder = ChannelHandlerFactories.newLengthFieldBasedFrameDecoder(1048576, 0, 4, 0, 4);

StringDecoder stringDecoder = new StringDecoder();
registry.bind("length-decoder", lengthDecoder);
registry.bind("string-decoder", stringDecoder);

LengthFieldPrepender lengthEncoder = new LengthFieldPrepender(4);
StringEncoder stringEncoder = new StringEncoder();
registry.bind("length-encoder", lengthEncoder);
registry.bind("string-encoder", stringEncoder);

List<ChannelHandler> decoders = new ArrayList<ChannelHandler>();
decoders.add(lengthDecoder);
decoders.add(stringDecoder);

List<ChannelHandler> encoders = new ArrayList<ChannelHandler>();
encoders.add(lengthEncoder);
encoders.add(stringEncoder);

registry.bind("encoders", encoders);
registry.bind("decoders", decoders);
```

Spring’s native collections support can be used to specify the codec lists in an application context

```xml
<util:list id="decoders" list-class="java.util.LinkedList">
        <bean class="org.apache.camel.component.netty.ChannelHandlerFactories" factory-method="newLengthFieldBasedFrameDecoder">
            <constructor-arg value="1048576"/>
            <constructor-arg value="0"/>
            <constructor-arg value="4"/>
            <constructor-arg value="0"/>
            <constructor-arg value="4"/>
        </bean>
        <bean class="io.netty.handler.codec.string.StringDecoder"/>
    </util:list>

    <util:list id="encoders" list-class="java.util.LinkedList">
        <bean class="io.netty.handler.codec.LengthFieldPrepender">
            <constructor-arg value="4"/>
        </bean>
        <bean class="io.netty.handler.codec.string.StringEncoder"/>
    </util:list>

    <bean id="length-encoder" class="io.netty.handler.codec.LengthFieldPrepender">
        <constructor-arg value="4"/>
    </bean>
    <bean id="string-encoder" class="io.netty.handler.codec.string.StringEncoder"/>

    <bean id="length-decoder" class="org.apache.camel.component.netty.ChannelHandlerFactories" factory-method="newLengthFieldBasedFrameDecoder">
        <constructor-arg value="1048576"/>
        <constructor-arg value="0"/>
        <constructor-arg value="4"/>
        <constructor-arg value="0"/>
        <constructor-arg value="4"/>
    </bean>
    <bean id="string-decoder" class="io.netty.handler.codec.string.StringDecoder"/>
```

The bean names can then be used in netty endpoint definitions either as a comma-separated list or contained in a list, e.g.:

-   Java
    
-   XML
    
-   YAML
    

```java
 from("direct:multiple-codec").to("netty:tcp://0.0.0.0:{{port}}?encoders=#encoders&sync=false");

 from("netty:tcp://0.0.0.0:{{port}}?decoders=#length-decoder,#string-decoder&sync=false").to("mock:multiple-codec");
```

```xml
<route>
    <from uri="direct:multiple-codec"/>
    <to uri="netty:tcp://0.0.0.0:5150?encoders=#encoders&amp;sync=false"/>
</route>
<route>
    <from uri="netty:tcp://0.0.0.0:5150?decoders=#length-decoder,#string-decoder&amp;sync=false"/>
    <to uri="mock:multiple-codec"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:multiple-codec
      steps:
        - to:
            uri: "netty:tcp://0.0.0.0:5150"
            parameters:
              encoders: "#encoders"
              sync: false
- route:
    from:
      uri: "netty:tcp://0.0.0.0:5150"
      parameters:
        decoders: "#length-decoder,#string-decoder"
        sync: false
      steps:
        - to:
            uri: mock:multiple-codec
```

### Closing Channel When Complete

When acting as a server, you sometimes want to close the channel when, for example, a client conversion is finished. You can do this by simply setting the endpoint option `disconnect=true`.

However, you can also instruct Camel on a per-message basis as follows. To instruct Camel to close the channel, you should add a header with the key `CamelNettyCloseChannelWhenComplete` set to a boolean `true` value. For instance, the example below will close the channel after it has written the bye message back to the client:

-   Java
    
-   XML
    
-   YAML
    

```java
from("netty:tcp://0.0.0.0:8080")
    .setBody(simple("Bye ${body}"))
    // set the CamelNettyCloseChannelWhenComplete header to true to close the channel
    .setHeader("CamelNettyCloseChannelWhenComplete", constant(true));
```

```xml
<route>
  <from uri="netty:tcp://0.0.0.0:8080"/>
  <setBody>
    <simple>Bye ${body}</simple>
  </setBody>
  <!-- set the CamelNettyCloseChannelWhenComplete header to true to close the channel -->
  <setHeader name="CamelNettyCloseChannelWhenComplete">
    <constant>true</constant>
  </setHeader>
</route>
```

```yaml
# set the CamelNettyCloseChannelWhenComplete header to true to close the channel
- route:
    from:
      uri: netty:tcp://0.0.0.0:8080
      steps:
        - setBody:
            simple: "Bye ${body}"
        - setHeader:
            name: CamelNettyCloseChannelWhenComplete
            constant: "true"
```

Adding custom channel pipeline factories to gain complete control over a created pipeline

### Custom pipeline

Custom channel pipelines provide complete control to the user over the handler/interceptor chain by inserting custom handler(s), encoder(s) & decoder(s) without having to specify them in the Netty Endpoint URL in a straightforward way.

To add a custom pipeline, a custom channel pipeline factory must be created and registered with the context via the context registry (or the camel-spring `ApplicationContextRegistry`, etc).

A custom pipeline factory must be constructed as follows

-   A Producer-linked channel pipeline factory must extend the abstract class `ClientInitializerFactory`.
    
-   A Consumer-linked channel pipeline factory must extend the abstract class `ServerInitializerFactory`.
    
-   The classes should override the `initChannel()` method to insert custom handler(s), encoder(s) and decoder(s). Not overriding the `initChannel()` method creates a pipeline with no handlers, encoders or decoders wired to the pipeline.
    
-   The classes must implement `createPipelineFactory()`, which the consumer (or producer) calls when it starts, with itself as the argument. Return a new factory for that consumer (or producer): the factory in the registry is only used to create these.
    

A custom pipeline factory replaces the default one of the endpoint, so the `encoders`, `decoders`, `textline` and SSL options of the endpoint are not used: add the handlers that you need in `initChannel()`.

The example below shows how `ServerInitializerFactory` factory may be created

#### Using custom pipeline factory

_Java-only: Java class definition_

```java
public class SampleServerInitializerFactory extends ServerInitializerFactory {
    private static final int MAX_LINE_SIZE = 1024;
    private NettyConsumer consumer;

    public SampleServerInitializerFactory() {
    }

    public SampleServerInitializerFactory(NettyConsumer consumer) {
        this.consumer = consumer;
    }

    @Override
    protected void initChannel(Channel ch) throws Exception {
        ChannelPipeline channelPipeline = ch.pipeline();

        channelPipeline.addLast("encoder-SD", new StringEncoder(CharsetUtil.UTF_8));
        channelPipeline.addLast("decoder-DELIM",
                new DelimiterBasedFrameDecoder(MAX_LINE_SIZE, true, Delimiters.lineDelimiter()));
        channelPipeline.addLast("decoder-SD", new StringDecoder(CharsetUtil.UTF_8));
        // here we add the default Camel ServerChannelHandler for the consumer, to allow Camel to route the message, etc.
        channelPipeline.addLast("handler", new ServerChannelHandler(consumer));
    }

    @Override
    public ServerInitializerFactory createPipelineFactory(NettyConsumer consumer) {
        return new SampleServerInitializerFactory(consumer);
    }
}
```

The custom channel pipeline factory can then be added to the registry and instantiated/utilized on a Camel route in the following way

_Java-only: Java programmatic registry and route configuration_

```java
Registry registry = camelContext.getRegistry();
ServerInitializerFactory factory = new SampleServerInitializerFactory();
registry.bind("spf", factory);
from("netty:tcp://0.0.0.0:5150?serverInitializerFactory=#spf")
    .setBody(constant("When You Go Home, Tell Them Of Us And Say, For Your Tomorrow, We Gave Our Today."));
```

### Consumer threads and back pressure

With `usingExecutorService=true` (the default), the consumer hands each message to a shared Netty `EventExecutorGroup`, and the route runs on its threads. The queue of that group has no limit (the Netty default of `io.netty.eventexecutor.maxPendingTasks` is `Integer.MAX_VALUE`). When the route is slower than the messages come in, for example because it blocks on `seda` with `blockWhenFull=true`, the messages wait in that queue on the heap. TCP slows the sender down only once the socket buffers are full, but UDP has no back pressure, so a busy UDP consumer can run out of memory.

For a UDP consumer whose route can be slow, set `usingExecutorService=false`, so the route runs on the I/O thread and the operating system drops the datagrams it cannot buffer, or let the route reject or discard messages instead of blocking (for example `seda` with `discardWhenFull=true`, or the default `blockWhenFull=false`, which fails when the queue is full).

### Reusing Netty boss and worker thread pools

Netty has two kinds of thread pools: boss and worker. By default, each Netty consumer and producer has their private thread pools. If you want to reuse these thread pools among multiple consumers or producers, then the thread pools must be created and enlisted in the Registry.

For example, using Spring XML we can create a shared worker thread pool using the `NettyWorkerPoolBuilder` with two worker threads as shown below:

```xml
<!-- use the worker pool builder to help create the shared thread pool -->
<bean id="poolBuilder" class="org.apache.camel.component.netty.NettyWorkerPoolBuilder">
  <property name="workerCount" value="2"/>
</bean>

<!-- the shared worker thread pool -->
<bean id="sharedPool" class="io.netty.channel.EventLoopGroup"
      factory-bean="poolBuilder" factory-method="build" destroy-method="shutdownGracefully">
</bean>
```

> **Tip**
> For boss thread pool there is a `org.apache.camel.component.netty.NettyServerBossPoolBuilder` builder for Netty consumers. The producers have no boss thread pool.

Then in the Camel routes we can refer to this worker pools by configuring the `workerGroup` option in the URI as shown below:

-   Java
    
-   XML
    
-   YAML
    

```java
from("netty:tcp://0.0.0.0:5021?textline=true&sync=true&workerGroup=#sharedPool&usingExecutorService=false")
    .to("log:result");
```

```xml
<route>
  <from uri="netty:tcp://0.0.0.0:5021?textline=true&amp;sync=true&amp;workerGroup=#sharedPool&amp;usingExecutorService=false"/>
  <to uri="log:result"/>
</route>
```

```yaml
- route:
    from:
      uri: netty:tcp://0.0.0.0:5021
      parameters:
        textline: true
        sync: true
        workerGroup: "#sharedPool"
        usingExecutorService: false
      steps:
        - to:
            uri: log:result
```

And if we have another route, we can refer to the shared worker pool:

-   Java
    
-   XML
    
-   YAML
    

```java
from("netty:tcp://0.0.0.0:5022?textline=true&sync=true&workerGroup=#sharedPool&usingExecutorService=false")
    .to("log:result");
```

```xml
<route>
  <from uri="netty:tcp://0.0.0.0:5022?textline=true&amp;sync=true&amp;workerGroup=#sharedPool&amp;usingExecutorService=false"/>
  <to uri="log:result"/>
</route>
```

```yaml
- route:
    from:
      uri: netty:tcp://0.0.0.0:5022
      parameters:
        textline: true
        sync: true
        workerGroup: "#sharedPool"
        usingExecutorService: false
      steps:
        - to:
            uri: log:result
```

And so forth.

### Multiplexing concurrent messages over a single connection with request/reply

When using Netty for request/reply messaging via the netty producer, then by default, each message is sent via a non-shared connection (pooled). This ensures that replies are automatic being able to map to the correct request thread for further routing in Camel. In other words, correlation between request/reply messages happens out-of-the-box because the replies come back on the same connection that was used for sending the request; and this connection is not shared with others. When the response comes back, the connection is returned to the connection pool, where it can be reused by others.

However, if you want to multiplex concurrent request/responses on a single shared connection, then you need to turn off the connection pooling by setting `producerPoolEnabled=false`. Now this means there is a potential issue with interleaved responses if replies come back out-of-order. Therefore, you need to have a correlation id in both the request and reply messages, so you can properly correlate the replies to the Camel callback that is responsible for continue processing the message in Camel. To do this, you need to implement `NettyCamelStateCorrelationManager` as correlation manager and configure it via the `correlationManager=#myManager` option.

A correlation id must not be used by two requests that wait for their reply at the same time: a `TimeoutCorrelationManagerSupport` fails the second request with an `IllegalStateException`, as the reply could not be told apart. With `sync=false` no reply is waited for, and the producer does not put its requests in a `TimeoutCorrelationManagerSupport`.

> **Note**
> We recommend extending the `TimeoutCorrelationManagerSupport` when you build custom correlation managers. This provides support for timeout and other complexities you otherwise would need to implement as well.

You can find an example with the Apache Camel source code in the examples directory under the `camel-example-netty-custom-correlation` directory.

### Native transport

The native transports are optional dependencies of `camel-netty`: they are not on the classpath of your application unless you add them. Only `nativeTransport=true` and `unixDomainSocketPath` need them, everything else runs on the NIO transport that Netty itself provides.

To enable native transport, you need to add additional dependency for epoll or kqueue depending on your OS and CPU arch. To make it easier add the following extension to your `build` section of `pom.xml`:

```xml
<extensions>
    <extension>
        <groupId>kr.motd.maven</groupId>
        <artifactId>os-maven-plugin</artifactId>
    </extension>
</extensions>
```

So then you need to add the following dependency:

-   Linux/Unix
    
-   MacOS/BSD
    

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-native-epoll</artifactId>
    <classifier>${os.detected.classifier}</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-native-kqueue</artifactId>
    <classifier>${os.detected.classifier}</classifier>
</dependency>
```

## Examples

### A UDP Netty endpoint using Request-Reply and serialized object payload

Note that Object serialization is not allowed by default, and so a decoder must be configured.

_Java-only: Java annotation and class definition_

```java
@BindToRegistry("decoder")
public ChannelHandler getDecoder() throws Exception {
    return new DefaultChannelHandlerFactory() {
        @Override
        public ChannelHandler newChannelHandler() {
            return new DatagramPacketObjectDecoder(Thread.currentThread().getContextClassLoader());
        }
    };
}

from("netty:udp://0.0.0.0:5155?sync=true&decoders=#decoder")
    .to("bean:poetryProcessor");
```

> **Note**
> Since Camel 4.23, `ObjectDecoder` and `DatagramPacketObjectDecoder` always install a JEP-290 `java.io.ObjectInputFilter` while decoding, as a defense-in-depth measure against unsafe Java deserialization. When no explicit pattern is passed, the JVM-wide `jdk.serialFilter` is honoured if set, otherwise the shared Camel default allow-list is applied (it permits standard Java and Apache Camel types, denies `java.net.**`, and enforces JEP-290 graph-shape limits).
>
> For decoders exposed to untrusted peers, configure a stricter allow-list by passing a filter pattern (same syntax as `jdk.serialFilter`) to the two-argument constructor:
>
> ```java
> return new DatagramPacketObjectDecoder(Thread.currentThread().getContextClassLoader(),
>         "com.example.model.**;java.**;!*");
> ```

### A TCP-based Netty consumer endpoint using One-way communication

With `sync=false`, the consumer does not write a reply to the client:

-   Java
    
-   XML
    
-   YAML
    

```java
from("netty:tcp://0.0.0.0:5150?sync=false")
    .to("mock:result");
```

```xml
<route>
  <from uri="netty:tcp://0.0.0.0:5150?sync=false"/>
  <to uri="mock:result"/>
</route>
```

```yaml
- route:
    from:
      uri: netty:tcp://0.0.0.0:5150
      parameters:
        sync: false
      steps:
        - to:
            uri: mock:result
```

### Verifying the host name of the server

A producer, and a consumer with `clientMode=true`, connects as a TLS client when `ssl=true`. By default it accepts any certificate the JVM trusts, whatever host that certificate was issued for. Set `hostnameVerification=true` to also check that the certificate matches the host the endpoint connects to, with the same rules as an HTTPS client: a connection to an IP address needs a certificate that lists that address as a subject alternative name of its own.

A certificate that does not match makes the producer or consumer fail with an `SSLHandshakeException: No subject alternative names matching IP address …​ found` (or `No subject alternative DNS name matching …​ found` for a host name). Enabling the option also makes the JDK send the host as an SNI server name.

Host name verification is also enabled, without `hostnameVerification`, when the client parameters of the `sslContextParameters` set an `endpointIdentificationAlgorithm`, such as `HTTPS` or `LDAPS` (see [the JSSE Configuration Utility](../../manual/camel-configuration-utilities.md)). This includes the global SSL configuration that the endpoint uses with `useGlobalSslContextParameters=true`. When `hostnameVerification=true` is set as well, it takes precedence and the algorithm is `HTTPS`.

The option applies to the client side only. On a consumer that acts as a server it is ignored, because the JDK does not support host name verification on that side of a handshake: asked to do it anyway, it rejects the client certificate with `Endpoint Identification Algorithm HTTPS is not supported on the server side`.

### An SSL/TCP-based Netty consumer endpoint using Request-Reply communication

Using the JSSE Configuration Utility

The Netty component supports SSL/TLS configuration through the [Camel JSSE Configuration Utility](../../manual/camel-configuration-utilities.md). This utility greatly decreases the amount of component-specific code you need to write and is configurable at the endpoint and component levels. The following examples demonstrate how to use the utility with the Netty component.

Programmatic configuration of the component

_Java-only: Java programmatic SSL configuration_

```java
KeyStoreParameters ksp = new KeyStoreParameters();
ksp.setResource("/users/home/server/keystore.jks");
ksp.setPassword("keystorePassword");

KeyManagersParameters kmp = new KeyManagersParameters();
kmp.setKeyStore(ksp);
kmp.setKeyPassword("keyPassword");

SSLContextParameters scp = new SSLContextParameters();
scp.setKeyManagers(kmp);

NettyComponent nettyComponent = getContext().getComponent("netty", NettyComponent.class);
nettyComponent.getConfiguration().setSslContextParameters(scp);
```

Spring DSL based configuration of endpoint

```xml
...
  <camel:sslContextParameters
      id="sslContextParameters">
    <camel:keyManagers
        keyPassword="keyPassword">
      <camel:keyStore
          resource="/users/home/server/keystore.jks"
          password="keystorePassword"/>
    </camel:keyManagers>
  </camel:sslContextParameters>...
...
  <to uri="netty:tcp://0.0.0.0:5150?sync=true&amp;ssl=true&amp;sslContextParameters=#sslContextParameters"/>
...
```

Using Basic SSL/TLS configuration on the Jetty Component

_Java-only: SSL route configuration_

```java
from("netty:tcp://0.0.0.0:5150?sync=true&ssl=true&passphrase=changeit&keyStoreResource=file:src/test/resources/keystore.jks&trustStoreResource=file:src/test/resources/keystore.jks")
    .setBody(constant("When You Go Home, Tell Them Of Us And Say, For Your Tomorrow, We Gave Our Today."));
```

Getting access to SSLSession and the client certificate

You can get access to the `javax.net.ssl.SSLSession` if you e.g., need to get details about the client certificate. When `ssl=true` then the [Netty](#) component will store the `SSLSession` as a header on the Camel Message as shown below:

_Java-only: Java SSL session API_

```java
SSLSession session = exchange.getIn().getHeader("CamelNettySSLSession", SSLSession.class);
// get the first certificate which is client certificate
java.security.cert.X509Certificate cert = (java.security.cert.X509Certificate) session.getPeerCertificates()[0];
Principal principal = cert.getSubjectX500Principal();
```

Remember to set `needClientAuth=true` to authenticate the client, otherwise `SSLSession` cannot access information about the client certificate, and you may get an exception `javax.net.ssl.SSLPeerUnverifiedException: peer not authenticated`. You may also get this exception if the client certificate is expired or not valid, etc.

> **Tip**
> The option `sslClientCertHeaders` can be set to `true` which then enriches the Camel Message with headers having details about the client certificate. For example, the subject name is readily available in the header `CamelNettySSLClientCertSubjectName`.