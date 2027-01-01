# XMPP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The XMPP component implements an XMPP (Jabber) transport.

-   **Category**: Chat, Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 1.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/xmpp.md), [Quarkus](../../camel-quarkus/next/reference/extensions/xmpp.md) (JVM only)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`roomPassword`](#_endpoint_query_option_roomPassword), [`user`](#_endpoint_query_option_user)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run xmpp` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-xmpp</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-xmpp-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-xmpp</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-xmpp` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
xmpp://[login@]hostname[:port][/participant][?Options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (10) | [Message Body](#_generated_body)

The component supports both room based and private person-person conversations.  
The component supports both producer and consumer (you can get messages from XMPP or send messages to XMPP). Consumer mode supports rooms starting.

## Usage

### Connections

The consumers and producers of one account (the same host, port, service name, user, password, resource and login settings) share one XMPP connection, also across endpoints with different participants or rooms. With the `connectionConfig` option, endpoints share a connection only when they refer to the same `ConnectionConfiguration` instance, for example the same bean in the registry, because that class has no `equals()`.

### TLS

The connection uses STARTTLS and requires it, which is the default security mode of Smack. The certificate of the server is checked with the truststore of the JVM. For a server with a self-signed certificate, or a certificate of a private certificate authority, add the certificate to the truststore of the JVM, or set the `connectionConfig` option to an `XMPPTCPConnectionConfiguration` built with `setCustomSSLContext(sslContext)` (or `setCustomX509TrustManager`). With `connectionConfig`, the `host`, `port` and `serviceName` options are not used to connect, but the user and password of the endpoint are still used to log in.

With `createAccount=true`, the account is only created over a secure (TLS) connection.

_Java-only: trusting a private certificate authority with a custom connection configuration_

```java
KeyStoreParameters truststore = new KeyStoreParameters();
truststore.setResource("file:/etc/myapp/xmpp-ca.p12");
truststore.setPassword("changeit");
TrustManagersParameters trustManagers = new TrustManagersParameters();
trustManagers.setKeyStore(truststore);
SSLContextParameters sslContextParameters = new SSLContextParameters();
sslContextParameters.setTrustManagers(trustManagers);

XMPPTCPConnectionConfiguration config = XMPPTCPConnectionConfiguration.builder()
        .setHost("xmpp.example.org")
        .setXmppDomain("example.org")
        .setCustomSSLContext(sslContextParameters.createSSLContext(context))
        .build();
context.getRegistry().bind("xmppConfig", config);

from("direct:start")
    .to("xmpp://camel@xmpp.example.org/joker@example.org?connectionConfig=#xmppConfig&password=secret");
```

### Receiving chat messages

A consumer with a participant routes only the chat messages from that participant (any resource of its JID). A consumer without a participant routes the chat messages of every sender. The JID of the sender is in the `CamelXmppFrom` header. A consumer with a `room` routes the messages of the room, and the chat messages of every sender.

### Headers and setting Subject or Language

Camel sets the message IN headers as properties on the XMPP message. You can configure a `HeaderFilterStategy` if you need custom filtering of headers. The **Subject** and **Language** of the XMPP message are also set if they are provided as IN headers.

## Examples

User `superman` to join room `krypton` at `jabber` server with password, `secret`:

```
xmpp://superman@jabber.org/?room=krypton@conference.jabber.org&password=secret
```

User `superman` to send messages to `joker`:

```
xmpp://superman@jabber.org/joker@jabber.org?password=secret
```

Routing example:

**Java**

```java
from("timer://kickoff?period=10000")
    .setBody(constant("I will win! Your Superman."))
    .to("xmpp://superman@jabber.org/joker@jabber.org?password=secret");
```

**XML**

```xml
<route>
  <from uri="timer://kickoff?period=10000"/>
  <setBody>
    <constant>I will win! Your Superman.</constant>
  </setBody>
  <to uri="xmpp://superman@jabber.org/joker@jabber.org?password=secret"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:kickoff
      parameters:
        period: 10000
      steps:
        - setBody:
            expression:
              constant:
                expression: "I will win! Your Superman."
        - to:
            uri: xmpp://superman@jabber.org/joker@jabber.org
            parameters:
              password: secret
```

Consumer configuration, which writes all messages from `joker` into the queue, `evil.talk`.

**Java**

```java
from("xmpp://superman@jabber.org/joker@jabber.org?password=secret")
    .to("activemq:evil.talk");
```

**XML**

```xml
<route>
  <from uri="xmpp://superman@jabber.org/joker@jabber.org?password=secret"/>
  <to uri="activemq:evil.talk"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: xmpp://superman@jabber.org/joker@jabber.org
      parameters:
        password: secret
      steps:
        - to:
            uri: activemq:evil.talk
```

Consumer configuration, which listens to room messages:

**Java**

```java
from("xmpp://superman@jabber.org/?password=secret&room=krypton@conference.jabber.org")
    .to("activemq:krypton.talk");
```

**XML**

```xml
<route>
  <from uri="xmpp://superman@jabber.org/?password=secret&amp;room=krypton@conference.jabber.org"/>
  <to uri="activemq:krypton.talk"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: xmpp://superman@jabber.org/
      parameters:
        password: secret
        room: "krypton@conference.jabber.org"
      steps:
        - to:
            uri: activemq:krypton.talk
```

Room in short notation (no domain part):

**Java**

```java
from("xmpp://superman@jabber.org/?password=secret&room=krypton")
    .to("activemq:krypton.talk");
```

**XML**

```xml
<route>
  <from uri="xmpp://superman@jabber.org/?password=secret&amp;room=krypton"/>
  <to uri="activemq:krypton.talk"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: xmpp://superman@jabber.org/
      parameters:
        password: secret
        room: krypton
      steps:
        - to:
            uri: activemq:krypton.talk
```

When connecting to the Google Chat service, you’ll need to specify the `serviceName` as well as your credentials:

**Java**

```java
from("direct:start")
    .to("xmpp://talk.google.com:5222/touser@gmail.com?serviceName=gmail.com&user=fromuser&password=secret")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="xmpp://talk.google.com:5222/touser@gmail.com?serviceName=gmail.com&amp;user=fromuser&amp;password=secret"/>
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
            uri: xmpp://talk.google.com:5222/touser@gmail.com
            parameters:
              serviceName: gmail.com
              user: fromuser
              password: secret
        - to:
            uri: mock:result
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The XMPP endpoint is configured using URI syntax:

```
xmpp:host:port/participant
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | **Required** The host name or IP address of the XMPP server. It is also the XMPP domain when the serviceName option is not set. Not used when the connectionConfig option is set. |  | String |
| **port** (common) | The TCP port of the XMPP server for client connections. Not used when the connectionConfig option is set. | 5222 | int |
| **participant** (common) | The JID (Jabber ID) of the person to chat with: the producer sends the chat messages to it, and the consumer routes only the chat messages from it (or of every sender, without a participant). The XMPP domain of the server is added to a name without a domain. The room option takes precedence over this option. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **doc** (common) | Whether the consumer puts the received Smack Message (org.jivesoftware.smack.packet.Message) in the body and in the CamelXmppDoc header, instead of the text of the message. The producer, without a room or pubsub, sends the body as it is: a Smack Stanza or an array of them. | false | boolean |
| **login** (common) | Whether to log in as the user after connecting. Used only when the user option is set; without a user, the connection always logs in anonymously. If false, the connection is not logged in, so it can neither send nor receive messages. | true | boolean |
| **nickname** (common) | The nickname to enter the room with. Used only with the room option. If not set, the user option is used, so it is required with a room when the user option is not set. |  | String |
| **pubsub** (common) | Whether to work with XEP-0060 Publish-Subscribe. The consumer also routes the messages of type headline and normal, such as pubsub event notifications, and the producer, without a room, sends the body as a Smack PubSub packet. Setting it to true also sets the doc option to true. | false | boolean |
| **room** (common) | The XEP-0045 Multi-User Chat room to enter, as a room JID with the domain of the chat service, for example conference.jabber.org. A name without a domain is completed with the first Multi-User Chat service that the server announces. The producer sends the messages to the room, and the consumer routes the messages of the room and the chat messages of every sender. |  | String |
| **serviceName** (common) | The XMPP domain of the server (its service name), for example example.org when the host is xmpp.example.org. If not set, the host option is used. Not used when the connectionConfig option is set. |  | String |
| **testConnectionOnStartup** (common) | Whether the consumer and the chat and room producers connect to the XMPP server when they start, so that a server that cannot be reached, a failed login or a refused room entry fails the start. If false, such a producer connects (and enters its room) at the first message, and the consumer tries again every connectionPollDelay seconds until it is started. The doc and pubsub producers always connect at the first message. | true | boolean |
| **createAccount** (common (advanced)) | Whether to register the user as a new account on the server (XEP-0077 In-Band Registration), with the user and password options, before logging in. The registration is done for each new connection: when the account exists already, the connection logs in to it, and when the server refuses the registration for another reason, the connection fails. The account is only created over a secure (TLS) connection. | false | boolean |
| **resource** (common (advanced)) | The resource part of the full JID (the part after the slash) that the connection logs in with. Used only when the user option is set. | Camel | String |
| **connectionPollDelay** (consumer) | The delay in seconds between the checks of the consumer’s connection, which connect and log in again a lost connection and enter the room again. It is also the delay between the attempts of a consumer that could not connect at startup (testConnectionOnStartup=false). | 10 | int |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **connectionConfig** (advanced) | To use a custom Smack connection configuration, which must be an org.jivesoftware.smack.tcp.XMPPTCPConnectionConfiguration (XMPP over TCP), for example to change the TLS or SASL settings. When set, the host, port and serviceName options are not used to connect. Endpoints share a connection only when they refer to the same instance. |  | ConnectionConfiguration |
| **headerFilterStrategy** (filter) | To use a custom HeaderFilterStrategy to filter the headers. The producer adds the headers that pass as Jive properties to the XMPP message (the subject and language headers set the subject and language of the message), and the consumer turns the Jive properties of a received message into headers. |  | HeaderFilterStrategy |
| **password** (security) | The password of the user. It can also be set in the user info of the URI, as user:password. With createAccount, it is also the password of the new account. |  | String |
| **roomPassword** (security) | The password to enter a password-protected room. |  | String |
| **user** (security) | The user name to log in with: the localpart of the JID, without the domain. It can also be set in the user info of the URI. If not set, the connection logs in anonymously (SASL ANONYMOUS); a connectionConfig must then enable it with performSaslAnonymousAuthentication(). |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.xmpp.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The XMPP component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelXmppMessageType** (consumer) Constant: [`MESSAGE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-xmpp/latest/org/apache/camel/component/xmpp/XmppConstants.html#MESSAGE_TYPE) | 
The type of the received XMPP message, such as chat, groupchat, normal or headline (a pubsub notification).

Enum values:

-   normal
    
-   chat
    
-   groupchat
    
-   headline
    
-   error
    





 |  | Type |
| **CamelXmppSubject** (consumer) Constant: [`SUBJECT`](https://javadoc.io/doc/org.apache.camel/camel-xmpp/latest/org/apache/camel/component/xmpp/XmppConstants.html#SUBJECT) | The subject of the received XMPP message, or null when it has none. |  | String |
| **CamelXmppThreadID** (consumer) Constant: [`THREAD_ID`](https://javadoc.io/doc/org.apache.camel/camel-xmpp/latest/org/apache/camel/component/xmpp/XmppConstants.html#THREAD_ID) | The thread ID of the received XMPP message, which identifies the conversation it is part of, or null when it has none. |  | String |
| **CamelXmppFrom** (consumer) Constant: [`FROM`](https://javadoc.io/doc/org.apache.camel/camel-xmpp/latest/org/apache/camel/component/xmpp/XmppConstants.html#FROM) | The JID of the sender of the received XMPP message. |  | Jid |
| **CamelXmppPacketID** (consumer) Constant: [`PACKET_ID`](https://javadoc.io/doc/org.apache.camel/camel-xmpp/latest/org/apache/camel/component/xmpp/XmppConstants.html#PACKET_ID) | **Deprecated** The stanza ID of the received XMPP message, the same value as CamelXmppStanzaID. Deprecation note: Use CamelXmppStanzaID instead. |  | String |
| **CamelXmppStanzaID** (consumer) Constant: [`STANZA_ID`](https://javadoc.io/doc/org.apache.camel/camel-xmpp/latest/org/apache/camel/component/xmpp/XmppConstants.html#STANZA_ID) | The stanza ID of the received XMPP message, or null when it has none. |  | String |
| **CamelXmppTo** (consumer) Constant: [`TO`](https://javadoc.io/doc/org.apache.camel/camel-xmpp/latest/org/apache/camel/component/xmpp/XmppConstants.html#TO) | The JID of the recipient of the received XMPP message. |  | Jid |
| **subject** (producer) Constant: [`MESSAGE_SUBJECT`](https://javadoc.io/doc/org.apache.camel/camel-xmpp/latest/org/apache/camel/component/xmpp/XmppConstants.html#MESSAGE_SUBJECT) | The subject of the XMPP message that the private chat and group chat producers send. The header name is matched case-insensitively. It is an XMPP message field, so it is not added as a message property like the other headers. |  | String |
| **language** (producer) Constant: [`MESSAGE_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-xmpp/latest/org/apache/camel/component/xmpp/XmppConstants.html#MESSAGE_LANGUAGE) | The language of the XMPP message that the private chat and group chat producers send, such as en (the xml:lang attribute). The header name is matched case-insensitively. It is not added as a message property like the other headers. |  | String |
| **CamelXmppDoc** (common) Constant: [`DOC_HEADER`](https://javadoc.io/doc/org.apache.camel/camel-xmpp/latest/org/apache/camel/component/xmpp/XmppConstants.html#DOC_HEADER) | The received Smack message, set by the consumer when the doc option is true. The pubsub producer sets it to the PubSub packet that it sends. |  | Stanza |

## Message Body

The message body at each side of the XMPP component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` or `pojo` | 
The text of the chat message; the Smack Message when it has no body text, such as a pubsub notification. With doc, the Smack Message. The subject, thread and sender are in the CamelXmpp\* headers.

-   With `doc=true`: `pojo` (`org.jivesoftware.smack.packet.Message`)
    





 |
| **Producer input** | `any` | 

The body is converted to text and sent as the chat message (a Map or a POJO as its toString); the headers become message properties. Without a room, doc sends a Smack Stanza (or an array of them) and pubsub a Smack PubSub packet as they are; another body fails.

-   With `doc=true`: `pojo`
    
-   With `pubsub=true`: `pojo` (`org.jivesoftware.smackx.pubsub.packet.PubSub`)
    





 |
| **Producer output** | `unchanged` | 

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).