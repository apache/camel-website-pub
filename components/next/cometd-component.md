# CometD

**Since Camel 2.0**

**Both producer and consumer are supported**

The Cometd component is a transport mechanism for working with the [jetty](http://www.mortbay.org/jetty) implementation of the [cometd/bayeux protocol](http://docs.codehaus.org/display/JETTY/Cometd+%28aka+Bayeux%29).  
Using this component in combination with the dojo toolkit library, it’s possible to push Camel messages directly into the browser using an AJAX-based mechanism.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-cometd</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

cometd://host:port/channelName\[?options\]

The **channelName** represents a topic that can be subscribed to by the Camel endpoints.

cometd://localhost:8080/service/mychannel
cometds://localhost:8443/service/mychannel

where `cometds:` represents an SSL configured endpoint.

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

The CometD component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **extensions** (advanced) | The list of BayeuxServer.Extension that can modify or drop the incoming and outgoing Bayeux messages. They are added to each CometD server that the component starts. |  | List |
| **securityPolicy** (security) | The CometD SecurityPolicy that decides whether a client may handshake, create a channel, subscribe to a channel or publish to it. It is set on each CometD server that the component starts. |  | SecurityPolicy |
| **sslContextParameters** (security) | The SSL configuration of the cometds server, such as the keystore with its certificate. When set, sslKeystore, sslPassword and sslKeyPassword are not used. |  | SSLContextParameters |
| **sslKeyPassword** (security) | The password of the keystore that sslKeystore points to, for the cometds server. Not used when SSL context parameters are configured. |  | String |
| **sslKeystore** (security) | The path of the keystore file with the certificate and private key of the cometds server. Not used when SSL context parameters are configured. |  | String |
| **sslPassword** (security) | The password of the private key in the keystore that sslKeystore points to, for the cometds server. Not used when SSL context parameters are configured. |  | String |
| **useGlobalSslContextParameters** (security) | Whether the cometds server uses the global SSL context parameters of the CamelContext when sslContextParameters is not set. | false | boolean |

## Endpoint Options

The CometD endpoint is configured using URI syntax:

cometd:host:port/channelName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | **Required** The host name or IP address that the embedded Jetty server listens on. Use 0.0.0.0 to listen on all network interfaces; localhost accepts only local connections. |  | String |
| **port** (common) | The TCP port that the embedded Jetty server listens on. Without a port, cometd uses 80 and cometds uses 443. The producers and consumers with the same scheme, host and port share one server. |  | int |
| **channelName** (common) | **Required** The name of the Bayeux channel, which is the path of the URI, such as /channel/orders. The consumer receives the messages that clients publish to this channel, and the producer publishes to the clients that subscribe to it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **allowedOrigins** (common) | The comma-separated list of origins that the cross-origin filter allows, such as [https://app.example.com](https://app.example.com). A \* in an origin matches any characters, \* alone allows every origin, and the filter allows credentials only when every origin is named without a \*. Used only when crossOriginFilterOn is true. | \* | String |
| **allowedTransports** (common) | A comma-separated list of transport names allowed by the CometD server (e.g. websocket, long-polling, callback-polling). callback-polling is the JSONP transport mechanism. This option applies to the shared CometD server on the host and port; the first endpoint to configure the server sets this value. | websocket,long-polling | String |
| **baseResource** (common) | The directory of static web resources that the server serves from the root path, with the prefix file: for the file system or classpath: for the classpath, such as classpath:webapp. Without a value the server serves no static resources. The first endpoint that starts the server of the host and port sets it. |  | String |
| **crossOriginFilterOn** (common) | Whether the server adds the Jetty CrossOriginFilter, which answers the CORS requests of the origins in allowedOrigins. The filter is mapped to filterPath. The first endpoint that starts the server of the host and port sets it. | false | boolean |
| **filterPath** (common) | The servlet path pattern that the cross-origin filter is mapped to. The default is the path of the CometD servlet. Used only when crossOriginFilterOn is true. | /cometd/\* | String |
| **interval** (common) | The time in milliseconds that the server tells the clients to wait after a /meta/connect reply before they send the next /meta/connect request; 0 means at once. The first endpoint that starts the server of the host and port sets it. |  | int |
| **jsonCommented** (common) | **Deprecated** Passed to the CometD servlet as the JSONCommented parameter, which CometD 9 does not read, so it has no effect. Deprecation note: CometD 9 does not read the JSONCommented parameter of the servlet, so this option has no effect. Remove it from the endpoint. | true | boolean |
| **logLevel** (common) | 
**Deprecated** Passed to the CometD servlet as the logLevel parameter, which CometD 9 does not read, so it has no effect. Set the level of the org.cometd loggers in the logging configuration instead. Deprecation note: CometD 9 does not read the logLevel parameter of the servlet, so this option has no effect. Set the level of the org.cometd loggers in the logging configuration instead.

Enum values:

-   0
    
-   1
    
-   2
    





 | 1 | int |
| **maxInterval** (common) | The time in milliseconds that the server waits for the next /meta/connect request of a client before it removes the session of that client. The first endpoint that starts the server of the host and port sets it. | 30000 | int |
| **multiFrameInterval** (common) | **Deprecated** Passed to the CometD servlet as the multiFrameInterval parameter, which CometD 9 does not read, so it has no effect. Deprecation note: CometD 9 does not read the multiFrameInterval parameter of the servlet, so this option has no effect. Remove it from the endpoint. | 1500 | int |
| **timeout** (common) | The time in milliseconds that the server holds a /meta/connect request (the long poll of a client) while it has no message to deliver, before it replies. The first endpoint that starts the server of the host and port sets it. | 240000 | int |
| **sessionHeadersEnabled** (consumer) | Whether the consumer adds the attributes of the CometD session of the publishing client as headers, one header per attribute name. Only String, Integer, Long, Double and Boolean values are added; the other attributes are skipped. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **disconnectLocalSession** (producer) | Whether the producer disconnects the local session of its CometD service after each message it publishes to the channel. CometD does not sweep local sessions, so they stay in the server until they are disconnected. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **headerFilterStrategy** (advanced) | A custom HeaderFilterStrategy for the headers that are copied between the Camel message and the ext field of the Bayeux message, in both directions. |  | HeaderFilterStrategy |

## Message Headers

The CometD component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CometdClientId** (common) Constant: [`COMETD_CLIENT_ID_HEADER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-cometd/latest/org/apache/camel/component/cometd/CometdBinding.html#COMETD_CLIENT_ID_HEADER_NAME) | The id of the CometD session of the client that published the message, set by the consumer. |  | String |
| **subscription** (common) Constant: [`COMETD_SUBSCRIPTION_HEADER_NAME`](https://javadoc.io/doc/org.apache.camel/camel-cometd/latest/org/apache/camel/component/cometd/CometdBinding.html#COMETD_SUBSCRIPTION_HEADER_NAME) | The subscription field of the received Bayeux message, set by the consumer when the message has this field. |  | String |

## Message Body

The message body at each side of the CometD component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text`, `value`, `map`, `list` or `null` | The data of the Bayeux message, parsed from JSON: a String, a number or a boolean, a Map for an object, a List for an array, or null. From a cometd producer in the same JVM the body that producer sent, as is (a stream or a file as its text). |
| **Consumer reply** | `text`, `value`, `map`, `list`, `stream`, `file` or `null` | Only when the exchange is InOut (exchangePattern=InOut, or set in the route): the body the route ends with is sent back to the client that published, as JSON. A stream or a file is read as text, and null is sent as a JSON null. Bytes become an array of numbers; another object is sent as the text of its toString. |
| **Producer input** | `text`, `value`, `map`, `list`, `stream`, `file` or `null` | The data published to the channel, sent as JSON to the subscribed clients: text, a number or a boolean, a Map or a List. A stream or a file is read as text, and null is published as a JSON null. Bytes become an array of numbers; another object is sent as the text of its toString: convert it first. The headers go in the ext field of the message. |
| **Producer output** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Examples

Below, you can find some examples of how to pass the parameters.

For file, for webapp resources located in the Web Application directory -→ `cometd://localhost:8080?baseResource=file:./webapp`.

For classpath, when, for example, the web resources are packaged inside the webapp folder -→ `cometd://localhost:8080?baseResource=classpath:webapp`

The following routes publish a message to the `/channel/orders` channel every five seconds, and receive the messages of that channel:

```yaml
- route:
    from:
      uri: cometd://0.0.0.0:9099/channel/orders
      steps:
        - log:
            message: "Received ${body}"
- route:
    from:
      uri: timer:publish
      parameters:
        period: 5000
      steps:
        - setBody:
            expression:
              simple:
                expression: "Order ${exchangeId}"
        - to:
            uri: cometd://0.0.0.0:9099/channel/orders
```

### Allowed Transports and JSONP

By default, the CometD server allows `websocket` and `long-polling` transports (`allowedTransports=websocket,long-polling`), disabling the legacy JSONP (`callback-polling`) transport mechanism.

To allow JSONP clients, configure `allowedTransports` explicitly on the endpoint URI:

```text
cometd://localhost:8080/service/mychannel?allowedTransports=websocket,long-polling,callback-polling
```

Because `allowedTransports` configures the underlying Bayeux server for a given host and port, the setting applies to all endpoints sharing that server.

### Authentication

You can configure custom `SecurityPolicy` and ``Extension’s to the `CometdComponent`` which allows you to use authentication as [documented here](http://cometd.org/documentation/howtos/authentication)

### Setting up SSL for Cometd Component

#### Using the JSSE Configuration Utility

The Cometd component supports SSL/TLS configuration through the [Camel JSSE Configuration Utility](../../manual/camel-configuration-utilities.md). This utility greatly decreases the amount of component-specific code you need to write and is configurable at the endpoint and component levels. The following examples demonstrate how to use the utility with the Cometd component. You need to configure SSL on the CometdComponent.x

-   Java
    
-   Spring XML
    

Programmatic configuration of the component:

```java
KeyStoreParameters ksp = new KeyStoreParameters();
ksp.setResource("/users/home/server/keystore.jks");
ksp.setPassword("keystorePassword");

KeyManagersParameters kmp = new KeyManagersParameters();
kmp.setKeyStore(ksp);
kmp.setKeyPassword("keyPassword");

TrustManagersParameters tmp = new TrustManagersParameters();
tmp.setKeyStore(ksp);

SSLContextParameters scp = new SSLContextParameters();
scp.setKeyManagers(kmp);
scp.setTrustManagers(tmp);

CometdComponent commetdComponent = getContext().getComponent("cometds", CometdComponent.class);
commetdComponent.setSslContextParameters(scp);
```

```xml
  <camel:sslContextParameters
      id="sslContextParameters">
    <camel:keyManagers
        keyPassword="keyPassword">
      <camel:keyStore
          resource="/users/home/server/keystore.jks"
          password="keystorePassword"/>
    </camel:keyManagers>
    <camel:trustManagers>
      <camel:keyStore
          resource="/users/home/server/keystore.jks"
          password="keystorePassword"/>
    </camel:trustManagers>
  </camel:sslContextParameters>

  <bean id="cometd" class="org.apache.camel.component.cometd.CometdComponent">
    <property name="sslContextParameters" ref="sslContextParameters"/>
  </bean>

  <to uri="cometds://127.0.0.1:443/service/test?baseResource=file:./target/test-classes/webapp&amp;timeout=240000&amp;interval=0&amp;maxInterval=30000&amp;multiFrameInterval=1500&amp;jsonCommented=true&amp;logLevel=2"/>...
```