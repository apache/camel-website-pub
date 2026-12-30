# QuickFix

**Since Camel 2.1**

**Both producer and consumer are supported**

The Quickfix component adapts the [QuickFIX/J](http://www.quickfixj.org/) FIX engine for using in Camel. This component uses the standard [Financial Information eXchange (FIX) protocol](http://www.fixprotocol.org/) for message transport.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-quickfix</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## URI format

quickfix:configFile\[?sessionID=sessionID&lazyCreateEngine=true|false\]

The `configFile` is the name of the QuickFIX/J configuration to use for the FIX engine (located as a resource found in your classpath). The optional `sessionID` identifies a specific FIX session. The format of the sessionID is:

(BeginString):(SenderCompID)\[/(SenderSubID)\[/(SenderLocationID)\]\]->(TargetCompID)\[/(TargetSubID)\[/(TargetLocationID)\]\]

The optional `lazyCreateEngine` parameter allows creating QuickFIX/J engine on demand:

-   The value `true` means the engine is started when the first message is sent or there’s consumer configured in route definition.
    
-   When the value `false` is used, the engine is started at the endpoint creation.
    

When this parameter is missing, the value of component’s property `lazyCreateEngines` is being used.

Example URIs:

quickfix:config.cfg

quickfix:config.cfg?sessionID=FIX.4.2:MyTradingCompany->SomeExchange

quickfix:config.cfg?sessionID=FIX.4.2:MyTradingCompany->SomeExchange&lazyCreateEngine=true

## Endpoints

FIX sessions are endpoints for the quickfix component. An endpoint URI may specify a single session or all sessions managed by a specific QuickFIX/J engine. Typical applications will use only one FIX engine, but advanced users may create multiple FIX engines by referencing different configuration files in quickfix component endpoint URIs.

When a consumer does not include a session ID in the endpoint URI, it will receive exchanges for all sessions managed by the FIX engine associated with the configuration file specified in the URI. If a producer does not specify a session in the endpoint URI, then it must include the session-related fields in the FIX message being sent. If a session is specified in the URI, then the component will automatically inject the session-related fields into the FIX message.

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

The QuickFix component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **eagerStopEngines** (common) | Whether to stop the QuickFIX/J engine of a configuration, which logs out its sessions, as soon as no consumer or producer uses it any more, for example when its routes are stopped. The engine starts again when a consumer or producer that uses it starts. When false, the engines are stopped only when the component stops, such as when Camel shuts down. | true | boolean |
| **lazyCreateEngines** (common) | Whether to create and start the QuickFIX/J engines only when they are used: when a consumer that uses the engine starts, or when the first message is sent, instead of when the endpoint is created. The lazyCreateEngine option of an endpoint overrides it for the engine of that endpoint. | false | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **logFactory** (advanced) | The QuickFIX/J LogFactory that creates the session logs (session events and incoming and outgoing messages) of the engines. It replaces the log factory that the component picks from the settings file (ScreenLogShowEvents, ScreenLogShowIncoming, ScreenLogShowOutgoing, FileLogPath, SLF4J\* or the JDBC log settings), which is a ScreenLogFactory (logging to standard output) when the settings name none. |  | LogFactory |
| **messageFactory** (advanced) | The QuickFIX/J MessageFactory that creates the message objects of the received FIX messages, such as a quickfix.fix44.ExecutionReport, from their BeginString and MsgType. By default the engines use the DefaultMessageFactory. |  | MessageFactory |
| **messageStoreFactory** (advanced) | The QuickFIX/J MessageStoreFactory that creates the message store of each session (the sequence numbers and the sent messages kept for resend requests) of the engines. It replaces the store that the component picks from the settings file (FileStorePath, JdbcDriver or JdbcDataSourceName, SleepycatDatabaseDir), which is a MemoryStoreFactory (lost on restart) when the settings name none. |  | MessageStoreFactory |

## Endpoint Options

The QuickFix endpoint is configured using URI syntax:

quickfix:configurationName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationName** (common) | **Required** The QuickFIX/J settings file that defines the sessions of the engine, loaded from the classpath by default. Prefix it with file:, http:, ref: (a lookup in the registry) or bean: (the result of a bean method, such as bean:myBean.myMethod) to load it from elsewhere. When the name is a key of the configurations map of the component, that QuickfixjConfiguration is used instead of a file. All endpoints with the same configurationName share one engine, with the initiator and acceptor that the settings define. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyCreateEngine** (common) | Whether to create and start the QuickFIX/J engine of the configuration only when it is used: when a consumer that uses it starts, or when the first message is sent (or a producer starts after CamelContext has started). When false, the engine is created, and its settings checked, when the endpoint is created, and it is started when CamelContext has started. Only the endpoint that creates the engine of a configurationName applies the option; when it is not set, the lazyCreateEngines option of the component is used. | false | boolean |
| **sessionID** (common) | The SessionID of the FIX session to use, in the format BeginString:SenderCompID\[/SenderSubID\[/SenderLocationID\]\]→TargetCompID\[/TargetSubID\[/TargetLocationID\]\], with an optional :SessionQualifier at the end, such as FIX.4.2:TRADER→MARKET. A consumer receives only the events of the sessions that match: a part set to \* or a sub or location ID left out matches any value. Without the option, a consumer receives the events of all the sessions of the engine. A producer sends on this session, which must exist in the settings, and cannot use \*. Without the option, a producer sends on the session named by the BeginString, SenderCompID and TargetCompID (and sub and location ID) header fields of the FIX message. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Message Headers

The QuickFix component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **EventCategory** (common) Constant: [`EVENT_CATEGORY_KEY`](https://javadoc.io/doc/org.apache.camel/camel-quickfix/latest/org/apache/camel/component/quickfixj/QuickfixjEndpoint.html#EVENT_CATEGORY_KEY) | 
The kind of QuickFIX/J event the consumer received: AppMessageReceived, AppMessageSent, AdminMessageReceived or AdminMessageSent for an application or session-level (admin) message received or sent (the fromApp, toApp, fromAdmin and toAdmin callbacks of the QuickFIX/J Application), or SessionCreated, SessionLogon or SessionLogoff for a session that was created, logged on or logged out, with no body.

Enum values:

-   AppMessageReceived
    
-   AppMessageSent
    
-   AdminMessageReceived
    
-   AdminMessageSent
    
-   SessionCreated
    
-   SessionLogon
    
-   SessionLogoff
    





 |  | QuickfixjEventCategory |
| **SessionID** (common) Constant: [`SESSION_ID_KEY`](https://javadoc.io/doc/org.apache.camel/camel-quickfix/latest/org/apache/camel/component/quickfixj/QuickfixjEndpoint.html#SESSION_ID_KEY) | The SessionID of the FIX session the event belongs to. A consumer with exchangePattern=InOut sends the reply on this session, as it was before routing. The producer does not use this header to choose the session (it uses the sessionID option or the header fields of the FIX message), only to find the data dictionary of the session when it parses a text or bytes body. |  | SessionID |
| **MessageType** (common) Constant: [`MESSAGE_TYPE_KEY`](https://javadoc.io/doc/org.apache.camel/camel-quickfix/latest/org/apache/camel/component/quickfixj/QuickfixjEndpoint.html#MESSAGE_TYPE_KEY) | The MsgType (tag 35) of the FIX message the consumer received or sent, such as D for a NewOrderSingle or 8 for an ExecutionReport. Not set for the SessionCreated, SessionLogon and SessionLogoff events. |  | String |

## Message Body

The message body at each side of the QuickFix component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `pojo` or `null` | The FIX message: a quickfix.Message, such as a quickfix.fix44.Email, with the kind of event in the EventCategory header and the MsgType in the MessageType header. SessionCreated, SessionLogon and SessionLogoff events have no body. |
| **Consumer reply** | `pojo`, `text` or `bytes` | With exchangePattern=InOut, the reply sent back on the session of the request: a quickfix.Message, or the FIX message as text or bytes. Only an application message received (AppMessageReceived) is answered, with the body the route ends with: a new message or the received message changed in place. A route that does not change the body sends back the message it received, and a null body sends no reply. A reply that is not a FIX message, such as a Map, goes to the exception handler. |
| **Producer input** | `pojo`, `text` or `bytes` | The FIX message to send: a quickfix.Message, or the FIX message as text or bytes, parsed with the DataDictionary exchange property or the data dictionary of the session. A stream, a Map or no body fails. |
| **Producer output** | `unchanged` or `pojo` | The body is left as it was. An InOut exchange waits for the reply that matches the CorrelationCriteria exchange property, and the reply quickfix.Message is the body. An InOut exchange without the property fails before the message is sent. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Usage

The `DataDictionary` exchange property is useful if string messages are being received and need to be parsed in a route. QuickFIX/J requires a data dictionary to parse certain types of messages (with repeating groups, for example). By setting the `DataDictionary` exchange property (`QuickfixjEndpoint.DATA_DICTIONARY_KEY`) in the route after receiving a message string, the FIX engine can properly parse the data. The property can hold a `quickfix.DataDictionary` instance or the name of a data dictionary resource, such as `FIX44.xml`. When the property is not set, the data dictionary of the session identified by the `SessionID` header is used, if that session exists.

### QuickFIX/J Configuration Extensions

When using QuickFIX/J directly, one typically writes code to create instances of logging adapters, message stores, and communication connectors. The quickfix component will automatically create instances of these classes based on information in the configuration file. It also provides defaults for many of the commonly required settings and adds additional capabilities (like the ability to activate JMX support).

The following sections describe how the quickfix component processes the QuickFIX/J configuration. For comprehensive information about QuickFIX/J configuration, see the [user manual](http://www.quickfixj.org/quickfixj/usermanual/usage/configuration.html).

#### Communication Connectors

When the component detects an initiator or acceptor session setting in the QuickFIX/J configuration file, it will automatically create the corresponding initiator and/or acceptor connector. These settings can be in the default or in a specific session section of the configuration file.

 
| Session Setting | Component Action |
| --- | --- |
| `ConnectionType=initiator` | Create an initiator connector |
| `ConnectionType=acceptor` | Create an acceptor connector |

The threading model for the QuickFIX/J session connectors can also be specified. These settings affect all sessions in the configuration file and must be placed in the settings default section.

 
| Default/Global Setting | Component Action |
| --- | --- |
| `ThreadModel=ThreadPerConnector` | Use `SocketInitiator` or `SocketAcceptor` (default) |
| `ThreadModel=ThreadPerSession` | Use `ThreadedSocketInitiator` or `ThreadedSocketAcceptor` |

#### Logging

The QuickFIX/J logger implementation can be specified by including the following settings in the default section of the configuration file. The `ScreenLog` is the default if none of the following settings are present in the configuration. It’s an error to include settings that imply more than one log implementation. The log factory implementation can also be set directly on the Quickfix component. This will override any related values in the QuickFIX/J settings file.

 
| Default/Global Setting | Component Action |
| --- | --- |
| `ScreenLogShowEvents` | Use a `ScreenLog` |
| `ScreenLogShowIncoming` | Use a `ScreenLog` |
| `ScreenLogShowOutgoing` | Use a `ScreenLog` |
| `SLF4J*` | Use a `SLF4JLog`. Any of the SLF4J settings will cause this log to be used. |
| `FileLogPath` | Use a `FileLog` |
| `JdbcDriver` or `JdbcDataSourceName`, with `JdbcLogEventTable` | Use a `JdbcLog` |

#### Message Store

The QuickFIX/J message store implementation can be specified by including the following settings in the default section of the configuration file. The `MemoryStore` is the default if none of the following settings are present in the configuration. It’s an error to include settings that imply more than one message store implementation. The message store factory implementation can also be set directly on the Quickfix component. This will override any related values in the QuickFIX/J settings file.

 
| Default/Global Setting | Component Action |
| --- | --- |
| `JdbcDriver` or `JdbcDataSourceName` | Use a `JdbcStore` |
| `FileStorePath` | Use a `FileStore` |
| `SleepycatDatabaseDir` | Use a `SleepycatStore` |

#### Message Factory

A message factory is used to construct domain objects from raw FIX messages. The default message factory is `DefaultMessageFactory`. However, advanced applications may require a custom message factory. This can be set on the QuickFIX/J component.

#### JMX

 
| Default/Global Setting | Component Action |
| --- | --- |
| `UseJmx` | if `Y`, then enable QuickFIX/J JMX |

#### Other Defaults

The component provides some default settings for what are normally required settings in QuickFIX/J configuration files. `SessionStartTime` and `SessionEndTime` default to "00:00:00", meaning the session will not be automatically started and stopped. The `HeartBtInt` (heartbeat interval) defaults to 30 seconds.

#### Minimal Initiator Configuration Example

\[SESSION\]
ConnectionType=initiator
BeginString=FIX.4.4
SenderCompID=YOUR\_SENDER
TargetCompID=YOUR\_TARGET

### Using the InOut Message Exchange Pattern

Although the FIX protocol is event-driven and asynchronous, there are specific pairs of messages that represent a request-reply message exchange. To use an InOut exchange pattern, there should be a single request message and single reply message to the request. Examples include an OrderStatusRequest message and UserRequest.

#### Implementing InOut Exchanges for Consumers

Add `exchangePattern=InOut` to the QuickFIX/J endpoint URI. The `MessageOrderStatusService` in the example below is a bean with a synchronous service method. The method returns the response to the request (an ExecutionReport in this case) which is then sent back to the requestor session. The `otherwise` sets a null body, so the other messages are not answered.

-   Java
    
-   YAML
    

```java
    from("quickfix:examples/inprocess.qf.cfg?sessionID=FIX.4.2:MARKET->TRADER&exchangePattern=InOut")
        .choice()
            .when(header(QuickfixjEndpoint.MESSAGE_TYPE_KEY).isEqualTo(MsgType.ORDER_STATUS_REQUEST))
                .bean(new MarketOrderStatusService())
            .otherwise()
                .setBody(simple("${null}"));
```

```yaml
- route:
    from:
      uri: quickfix:examples/inprocess.qf.cfg
      parameters:
        sessionID: "FIX.4.2:MARKET->TRADER"
        exchangePattern: InOut
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.MessageType} == 'H'"
                steps:
                  - bean:
                      beanType: com.example.MarketOrderStatusService
            otherwise:
              steps:
                - setBody:
                    expression:
                      simple:
                        expression: "${null}"
```

In YAML, the headers are written by name: `MessageType` is `QuickfixjEndpoint.MESSAGE_TYPE_KEY`, and the type of an OrderStatusRequest is `H`.

A reply is sent only for an application message received (the `AppMessageReceived` event): the reply is the body the route ends with. This can be a new FIX message, or the received message changed in place. A route that does not change the body sends the received message back, so set a null body when a message must not be answered (for example in the `otherwise` of a `choice`). The other events (such as the Logon being sent) are never answered. A reply that is not a FIX message, such as a `Map`, is not sent: the error goes to the exception handler of the consumer (logged at WARN by default). No reply is sent when the exchange failed.

The reply is always sent on the session the request was received on. Changing the `SessionID` header while routing does not change where the reply goes. To send a message to another session, use a QuickFIX/J producer endpoint with the `sessionID` option.

#### Implementing InOut Exchanges for Producers

For producers, sending a message will block until a reply is received or a timeout occurs. There is no standard way to correlate reply messages in FIX. Therefore, a correlation criteria must be defined for each type of InOut exchange. The correlation criteria and timeout can be specified using `Exchange` properties.

   
| Description | Key String | Key Constant | Default |
| --- | --- | --- | --- |
| Correlation Criteria | `CorrelationCriteria` | `QuickfixjProducer.CORRELATION_CRITERIA_KEY` | None |
| Correlation Timeout in Milliseconds | `CorrelationTimeout` | `QuickfixjProducer.CORRELATION_TIMEOUT_KEY` | 1000 |

The correlation criteria is defined with a `MessagePredicate` object. The following example will treat a FIX `ExecutionReport` from the specified session where the transaction type is STATUS and the Order ID matches our request. The SenderCompID and TargetCompID of the session ID are matched as given against the header of the reply, so use the session ID as the _replier_ sees it: for a request sent on `FIX.4.2:TRADER→MARKET`, use `FIX.4.2:MARKET→TRADER`. The correlation criteria is required for an InOut exchange: without it, the exchange fails with an `IllegalArgumentException` before the message is sent. Use the `InOnly` exchange pattern to send a message without waiting for a reply.

_Java-only: programmatic correlation criteria setup using QuickFIX/J API_

```java
exchange.setProperty(QuickfixjProducer.CORRELATION_CRITERIA_KEY,
    new MessagePredicate(new SessionID(sessionID), MsgType.EXECUTION_REPORT)
        .withField(ExecTransType.FIELD, Integer.toString(ExecTransType.STATUS))
        .withField(OrderID.FIELD, request.getString(OrderID.FIELD)));
```

### Spring Configuration

The QuickFIX/J component includes a `QuickfixjConfiguration` class for configuring the session settings. A type converter for QuickFIX/J session ID strings is also included. The following example shows a simple configuration of an acceptor and initiator session with default settings for both sessions.

```xml
    <!-- camel route -->
    <camelContext id="quickfixjContext" xmlns="http://camel.apache.org/schema/spring">
        <route>
            <from uri="quickfix:example"/>
            <filter>
                <simple>${in.header.EventCategory} == 'AppMessageReceived'</simple>
                <to uri="log:test"/>
            </filter>
        </route>
        <route>
            <from uri="seda:test"/>
            <to uri="lazyQuickfix:example"/>
        </route>
    </camelContext>

    <!-- quickfix component -->
    <bean id="quickfix" class="org.apache.camel.component.quickfixj.QuickfixjComponent">
        <property name="configurations">
            <util:map>
                <entry key="example" value-ref="quickfixjConfiguration"/>
            </util:map>
        </property>
        <property name="messageFactory">
            <bean class="org.apache.camel.component.quickfixj.QuickfixjSpringTest.CustomMessageFactory"/>
        </property>
    </bean>

    <!-- lazy quickfix component -->
    <bean id="lazyQuickfix" class="org.apache.camel.component.quickfixj.QuickfixjComponent">
        <property name="lazyCreateEngines" value="true" />
        <property name="configurations">
            <util:map>
                <entry key="example" value-ref="lazyQuickfixjConfiguration"/>
            </util:map>
        </property>
        <property name="messageFactory">
            <bean class="org.apache.camel.component.quickfixj.QuickfixjSpringTest.CustomMessageFactory"/>
        </property>
    </bean>

    <!-- quickfix settings -->
    <bean id="quickfixjConfiguration" class="org.apache.camel.component.quickfixj.QuickfixjConfiguration">
        <property name="defaultSettings">
            <util:map>
                <entry key="SocketConnectProtocol" value="VM_PIPE"/>
                <entry key="SocketAcceptProtocol" value="VM_PIPE"/>
                <entry key="UseDataDictionary" value="N"/>
            </util:map>
        </property>
        <property name="sessionSettings">
            <util:map>
                <entry key="FIX.4.2:INITIATOR->ACCEPTOR">
                    <util:map>
                        <entry key="ConnectionType" value="initiator"/>
                        <entry key="SocketConnectHost" value="localhost"/>
                        <entry key="SocketConnectPort" value="5000"/>
                    </util:map>
                </entry>
                <entry key="FIX.4.2:ACCEPTOR->INITIATOR">
                    <util:map>
                        <entry key="ConnectionType" value="acceptor"/>
                        <entry key="SocketAcceptPort" value="5000"/>
                    </util:map>
                </entry>
            </util:map>
        </property>
    </bean>
```

### Exception handling

QuickFIX/J behavior can be modified if certain exceptions are thrown during processing of a message. If a `RejectLogon` exception is thrown while processing an incoming logon administrative message, then the logon will be rejected.

Normally, QuickFIX/J handles the logon process automatically. However, sometimes an outgoing logon message must be modified to include credentials required by a FIX counterparty. If the FIX logon message body is modified when sending a logon message (`EventCategory=AdminMessageSent` the modified message will be sent to the counterparty. It is important that the outgoing logon message is being processed _synchronously_. If it is processed asynchronously (on another thread), the FIX engine will immediately send the unmodified outgoing message when its callback method returns.

### FIX Sequence Number Management

If an application exception is thrown during _synchronous_ exchange processing, this will cause QuickFIX/J to not increment incoming FIX message sequence numbers and will cause a resend of the counterparty message. This FIX protocol behavior is primarily intended to handle _transport_ errors rather than application errors. There are risks associated with using this mechanism to handle application errors. The primary risk is that the message will repeatedly cause application errors each time it’s re-received. A better solution is to persist the incoming message (database, JMS queue) immediately before processing it. This also allows the application to process messages asynchronously without losing messages when errors occur.

Although it’s possible to send messages to a FIX session before it’s logged on (the messages will be sent at logon time), it is usually a better practice to wait until the session is logged on. This eliminates the required sequence number resynchronization steps at logon. Waiting for session logon can be done by setting up a route that processes the `SessionLogon` event category and signals the application to start sending messages.

See the FIX protocol specifications and the QuickFIX/J documentation for more details about FIX sequence number management.

## Examples

### Route Examples

Several examples are included in the QuickFIX/J component source code (test subdirectories). One of these examples implements a trivial trade execution simulation. The example defines an application component that uses the URI scheme "trade-executor".

The following route receives messages for the trade executor session and passes application messages to the trade executor component.

-   Java
    
-   YAML
    

```java
from("quickfix:examples/inprocess.qf.cfg?sessionID=FIX.4.2:MARKET->TRADER").
    filter(header(QuickfixjEndpoint.EVENT_CATEGORY_KEY).isEqualTo(QuickfixjEventCategory.AppMessageReceived)).
    to("trade-executor:market");
```

```yaml
- route:
    from:
      uri: quickfix:examples/inprocess.qf.cfg
      parameters:
        sessionID: "FIX.4.2:MARKET->TRADER"
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.EventCategory} == 'AppMessageReceived'"
            steps:
              - to:
                  uri: trade-executor:market
```

The trade executor component generates messages that are routed back to the trade session. The session ID must be set in the FIX message itself since no session ID is specified in the endpoint URI.

-   Java
    
-   YAML
    

```java
from("trade-executor:market").to("quickfix:examples/inprocess.qf.cfg");
```

```yaml
- route:
    from:
      uri: trade-executor:market
      steps:
        - to:
            uri: quickfix:examples/inprocess.qf.cfg
```

The trader session consumes execution report messages from the market and processes them.

-   Java
    
-   YAML
    

```java
from("quickfix:examples/inprocess.qf.cfg?sessionID=FIX.4.2:TRADER->MARKET").
    filter(header(QuickfixjEndpoint.MESSAGE_TYPE_KEY).isEqualTo(MsgType.EXECUTION_REPORT)).
    bean(new MyTradeExecutionProcessor());
```

```yaml
- route:
    from:
      uri: quickfix:examples/inprocess.qf.cfg
      parameters:
        sessionID: "FIX.4.2:TRADER->MARKET"
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.MessageType} == '8'"
            steps:
              - bean:
                  beanType: com.example.MyTradeExecutionProcessor
```

The type of an ExecutionReport is `8`.

### Additional Examples

The source code contains an example called `RequestReplyExample` that demonstrates the InOut exchanges for a consumer and producer. This example creates a simple HTTP server endpoint that accepts order status requests. The HTTP request is converted to a FIX `OrderStatusRequestMessage`, is augmented with a correlation criteria, and is then routed to a quickfix endpoint. The response is then converted to a JSON-formatted string and sent back to the HTTP server endpoint to be provided as the web response.