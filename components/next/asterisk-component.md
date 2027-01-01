# Asterisk

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Asterisk component allows you to work easily with an Asterisk PBX Server [http://www.asterisk.org/](http://www.asterisk.org/) using [asterisk-java](https://asterisk-java.org/)

This component helps to interface with [Asterisk Manager Interface](http://www.voip-info.org/wiki-Asterisk+manager+API)

-   **Category**: Mobile
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.18
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/asterisk.md), [Quarkus](../../camel-quarkus/next/reference/extensions/asterisk.md) (JVM only)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-asterisk</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-asterisk-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-asterisk</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-asterisk` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
asterisk:name[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (4) | [Message Body](#_generated_body)

## Action

Supported actions are:

-   QUEUE\_STATUS: Queue status
    
-   SIP\_PEERS: List SIP peers
    
-   EXTENSION\_STATE: Check extension status
    

QUEUE\_STATUS and SIP\_PEERS are answered with a list of events. The producer waits for the whole list and sets the `org.asteriskjava.manager.ResponseEvents` as the message body: `getResponse()` is the response of Asterisk, and `getEvents()` the events of the list, such as `QueueParamsEvent` and `QueueMemberEvent` for QUEUE\_STATUS or `PeerEntryEvent` for SIP\_PEERS, ending with the complete event (`QueueStatusCompleteEvent` or `PeerlistCompleteEvent`). To route each event on its own, split on `${body.events}`.

EXTENSION\_STATE sets the `ManagerResponse` (an `ExtensionStateResponse`) as the message body. When Asterisk answers with an error, the response is a `ManagerError`.

## TLS

By default the consumer and the producer connect to the Asterisk Manager Interface (AMI) over plain TCP, so the username, the password, the actions and the events are sent in clear text. Set `ssl=true` to connect over TLS, and set `port` to the TLS port of the AMI, usually 5039 (the default port 5038 is the one of plain TCP):

```java
from("asterisk:myVoIP?hostname=hostname&port=5039&username=username&password=password&ssl=true")
  .log("Received a message - ${body}");
```

The Asterisk server must accept AMI over TLS on that port: set `tlsenable=yes` and the `tlsbindaddr` address (`0.0.0.0:5039` for example) in the `[general]` section of `manager.conf`, together with the certificate of the server (`tlscertfile` and `tlsprivatekey`).

asterisk-java opens the TLS socket with the default `SSLSocketFactory` of the JVM, so the certificate of the server is checked with the default trust store of the JVM. When the certificate is not signed by a certificate authority that the JVM trusts, add it to a trust store and point the JVM to it with the `javax.net.ssl.trustStore` and `javax.net.ssl.trustStorePassword` system properties. A custom `SSLContextParameters` is not supported, and the host name of the server is not checked against the certificate: asterisk-java offers neither.

## Examples

### Producer Example

**Java**

```java
from("direct:in")
  .to("asterisk://myVoIP?hostname=hostname&username=username&password=password&action=EXTENSION_STATE");
```

**XML**

```xml
<route>
  <from uri="direct:in"/>
  <to uri="asterisk://myVoIP?hostname=hostname&amp;username=username&amp;password=password&amp;action=EXTENSION_STATE"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - to:
            uri: asterisk://myVoIP
            parameters:
              hostname: hostname
              username: username
              password: password
              action: EXTENSION_STATE
```

### Consumer Example

**Java**

```java
from("asterisk:myVoIP?hostname=hostname&username=username&password=password")
  .log("Received a message - ${body}");
```

**XML**

```xml
<route>
  <from uri="asterisk:myVoIP?hostname=hostname&amp;username=username&amp;password=password"/>
  <log message="Received a message - ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: asterisk:myVoIP
      parameters:
        hostname: hostname
        username: username
        password: password
      steps:
        - log:
            message: "Received a message - ${body}"
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Asterisk endpoint is configured using URI syntax:

```
asterisk:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (common) | **Required** A logical name of the endpoint, for example the name of the Asterisk server. The component does not use it to connect. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **hostname** (common) | **Required** The host name or IP address of the Asterisk server. The consumer and the producer connect to the Asterisk Manager Interface (AMI) of this host on the port of the port option. |  | String |
| **port** (common) | The port of the Asterisk Manager Interface (AMI) of the Asterisk server, as set in the manager.conf file of the server. | 5038 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **action** (producer) | 

The AMI action that the producer sends for each message: QUEUE\_STATUS for the status of the queues and their members, SIP\_PEERS for the list of SIP peers, or EXTENSION\_STATE for the state of the extension in the CamelAsteriskExtension and CamelAsteriskContext headers. The CamelAsteriskAction header replaces this option for a message. If neither is set, the producer fails the message.

Enum values:

-   QUEUE\_STATUS
    
-   SIP\_PEERS
    
-   EXTENSION\_STATE
    





 |  | AsteriskAction |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **password** (security) | **Required** The secret of the AMI user, as defined in the manager.conf file of the Asterisk server. |  | String |
| **ssl** (security) | Whether to connect to the Asterisk Manager Interface (AMI) over TLS instead of plain TCP, so that the username, the password, the actions and the events are not sent in clear text. The Asterisk server must accept AMI over TLS (tlsenable and tlsbindaddr in the manager.conf file), and the port option must be set to its TLS port, usually 5039, as the default port 5038 is the one of plain TCP. The certificate of the server is checked with the default SSL socket factory and trust store of the JVM (javax.net.ssl.trustStore). The host name of the server is not checked against the certificate, and a custom SSLContext is not supported, as asterisk-java does not offer it. | false | boolean |
| **username** (security) | **Required** The name of the AMI user, as defined in the manager.conf file of the Asterisk server. The consumer and the producer each log in with it when they start. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.asterisk.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Asterisk component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAsteriskEventName** (consumer) Constant: [`EVENT_NAME`](https://javadoc.io/doc/org.apache.camel/camel-asterisk/latest/org/apache/camel/component/asterisk/AsteriskConstants.html#EVENT_NAME) | The simple class name of the asterisk-java ManagerEvent in the body, for example NewChannelEvent or HangupEvent. Set by the consumer for each event. |  | String |
| **CamelAsteriskExtension** (producer) Constant: [`EXTENSION`](https://javadoc.io/doc/org.apache.camel/camel-asterisk/latest/org/apache/camel/component/asterisk/AsteriskConstants.html#EXTENSION) | The extension whose state the producer queries with the EXTENSION\_STATE action, for example 100. The other actions do not use it. |  | String |
| **CamelAsteriskContext** (producer) Constant: [`CONTEXT`](https://javadoc.io/doc/org.apache.camel/camel-asterisk/latest/org/apache/camel/component/asterisk/AsteriskConstants.html#CONTEXT) | The dialplan context that contains the extension of the CamelAsteriskExtension header, for the EXTENSION\_STATE action. The other actions do not use it. |  | String |
| **CamelAsteriskAction** (producer) Constant: [`ACTION`](https://javadoc.io/doc/org.apache.camel/camel-asterisk/latest/org/apache/camel/component/asterisk/AsteriskConstants.html#ACTION) | 
The AMI action that the producer sends for this message. Replaces the action option.

Enum values:

-   QUEUE\_STATUS
    
-   SIP\_PEERS
    
-   EXTENSION\_STATE
    





 |  | AsteriskAction |

## Message Body

The message body at each side of the Asterisk component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` (`org.asteriskjava.manager.event.ManagerEvent`) | The AMI event: a subclass of ManagerEvent such as NewChannelEvent or HangupEvent, with its simple class name in the CamelAsteriskEventName header. The ConnectEvent of the login comes first. |
| **Producer input** | `any` | The body is not read: the action comes from the action option or the CamelAsteriskAction header, and the extension and context of EXTENSION\_STATE from the CamelAsteriskExtension and CamelAsteriskContext headers. |
| **Producer output** | `pojo` | 
QUEUE\_STATUS and SIP\_PEERS give the ResponseEvents of asterisk-java: the ManagerResponse in getResponse() and the events of the list in getEvents(), such as QueueParamsEvent and QueueMemberEvent or PeerEntryEvent, ending with the complete event. EXTENSION\_STATE gives the ManagerResponse, an ExtensionStateResponse. A ManagerError is the response when Asterisk answers with an error.

-   With `action=QUEUE_STATUS`: `pojo` (`org.asteriskjava.manager.ResponseEvents`)
    
-   With `action=SIP_PEERS`: `pojo` (`org.asteriskjava.manager.ResponseEvents`)
    
-   With `action=EXTENSION_STATE`: `pojo` (`org.asteriskjava.manager.response.ManagerResponse`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).