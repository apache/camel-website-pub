# QuickFix

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send orders to banks, brokers and exchanges, and get their answers, with [FIX](https://www.fixtrading.org/), the protocol of the financial world. Camel uses the engine of [QuickFIX/J](https://www.quickfixj.org/).

-   **Category**: Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.1
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/quickfix.md), [Quarkus](../../camel-quarkus/next/reference/extensions/quickfix.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-quickfix</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-quickfix-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-quickfix</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-quickfix` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Two systems that speak FIX have a _session_: both know the name of the other one, and count all messages. The sessions are in a file of QuickFIX/J, here `trader.cfg` on the classpath:

```ini
[session]
ConnectionType=initiator
BeginString=FIX.4.4
SenderCompID=SHOP
TargetCompID=MARKET
SocketConnectHost=localhost
SocketConnectPort=7001
```

The first route sends an order, and the second one receives the answers:

**Java**

```java
from("timer:buy?repeatCount=1&delay=5000")
    .setBody().groovy("""
        import quickfix.field.*
        import quickfix.fix44.NewOrderSingle
        def order = new NewOrderSingle(new ClOrdID('A1'),
            new Side(Side.BUY), new TransactTime(),
            new OrdType(OrdType.MARKET))
        order.set(new Symbol('MUG'))
        order.set(new OrderQty(5))
        order""")
    .to("quickfix:trader.cfg?sessionID=FIX.4.4:SHOP->MARKET");

from("quickfix:trader.cfg?sessionID=FIX.4.4:SHOP->MARKET")
    .filter(simple("${header.EventCategory} == 'AppMessageReceived'"
        + " && ${header.MessageType} == '8'"))
        .log("Order ${body.clOrdID.value}: ${body.cumQty.value} pieces")
    .end();
```

**XML**

```xml
<routes>
  <route>
    <from uri="timer:buy?repeatCount=1&amp;delay=5000"/>
    <setBody>
      <groovy>
        import quickfix.field.*
        import quickfix.fix44.NewOrderSingle
        def order = new NewOrderSingle(new ClOrdID('A1'),
            new Side(Side.BUY), new TransactTime(),
            new OrdType(OrdType.MARKET))
        order.set(new Symbol('MUG'))
        order.set(new OrderQty(5))
        order
      </groovy>
    </setBody>
    <to uri="quickfix:trader.cfg?sessionID=FIX.4.4:SHOP->MARKET"/>
  </route>
  <route>
    <from uri="quickfix:trader.cfg?sessionID=FIX.4.4:SHOP->MARKET"/>
    <filter>
      <simple>${header.EventCategory} == 'AppMessageReceived' &amp;&amp; ${header.MessageType} == '8'</simple>
      <log message="Order ${body.clOrdID.value}: ${body.cumQty.value} pieces"/>
    </filter>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:buy
      parameters:
        repeatCount: 1
        delay: 5000
      steps:
        - setBody:
            expression:
              groovy:
                expression: |-
                  import quickfix.field.*
                  import quickfix.fix44.NewOrderSingle
                  def order = new NewOrderSingle(new ClOrdID('A1'),
                      new Side(Side.BUY), new TransactTime(),
                      new OrdType(OrdType.MARKET))
                  order.set(new Symbol('MUG'))
                  order.set(new OrderQty(5))
                  order
        - to:
            uri: quickfix:trader.cfg
            parameters:
              sessionID: FIX.4.4:SHOP->MARKET

- route:
    from:
      uri: quickfix:trader.cfg
      parameters:
        sessionID: FIX.4.4:SHOP->MARKET
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.EventCategory} == 'AppMessageReceived' && ${header.MessageType} == '8'"
            steps:
              - log:
                  message: "Order ${body.clOrdID.value}: ${body.cumQty.value} pieces"
```

-   The name of a session is `version:me->the other one`, here `FIX.4.4:SHOP->MARKET`. Without `sessionID`, a consumer gets the messages of all sessions of the file
    
-   The body is a Java object of QuickFIX/J for each kind of message, such as `NewOrderSingle` for an order. The type `8` is an `ExecutionReport`, the answer to an order
    
-   A timer starts this example. Camel connects when it starts, and again after 30 seconds when the connection is lost
    

### A Market to Test With

To try this on your machine, you need the other side too. This is `market.cfg`:

```ini
[session]
ConnectionType=acceptor
BeginString=FIX.4.4
SenderCompID=MARKET
TargetCompID=SHOP
SocketAcceptPort=7001
RejectMessageOnUnhandledException=Y
```

It fills each order at once, for 12.50:

**Java**

```java
from("quickfix:market.cfg?exchangePattern=InOut")
    .choice()
        .when(simple("${header.EventCategory} == 'AppMessageReceived'"
                + " && ${header.MessageType} == 'D'"))
            .to("direct:fill")
        .otherwise()
            .setBody(simple("${null}"))
    .end();

from("direct:fill")
    .setBody().groovy("""
        import quickfix.field.*
        import quickfix.fix44.ExecutionReport
        def report = new ExecutionReport(new OrderID('M1'),
            new ExecID('E1'), new ExecType(ExecType.TRADE),
            new OrdStatus(OrdStatus.FILLED), body.side, new LeavesQty(0),
            new CumQty(body.orderQty.value), new AvgPx(12.5))
        report.set(body.clOrdID)
        report.set(body.symbol)
        report""");
```

**XML**

```xml
<routes>
  <route>
    <from uri="quickfix:market.cfg?exchangePattern=InOut"/>
    <choice>
      <when>
        <simple>${header.EventCategory} == 'AppMessageReceived' &amp;&amp; ${header.MessageType} == 'D'</simple>
        <to uri="direct:fill"/>
      </when>
      <otherwise>
        <setBody>
          <simple>${null}</simple>
        </setBody>
      </otherwise>
    </choice>
  </route>
  <route>
    <from uri="direct:fill"/>
    <setBody>
      <groovy>
        import quickfix.field.*
        import quickfix.fix44.ExecutionReport
        def report = new ExecutionReport(new OrderID('M1'),
            new ExecID('E1'), new ExecType(ExecType.TRADE),
            new OrdStatus(OrdStatus.FILLED), body.side, new LeavesQty(0),
            new CumQty(body.orderQty.value), new AvgPx(12.5))
        report.set(body.clOrdID)
        report.set(body.symbol)
        report
      </groovy>
    </setBody>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: quickfix:market.cfg
      parameters:
        exchangePattern: InOut
      steps:
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.EventCategory} == 'AppMessageReceived' && ${header.MessageType} == 'D'"
                steps:
                  - to:
                      uri: direct:fill
            otherwise:
              steps:
                - setBody:
                    expression:
                      simple:
                        expression: "${null}"

- route:
    from:
      uri: direct:fill
      steps:
        - setBody:
            expression:
              groovy:
                expression: |-
                  import quickfix.field.*
                  import quickfix.fix44.ExecutionReport
                  def report = new ExecutionReport(new OrderID('M1'),
                      new ExecID('E1'), new ExecType(ExecType.TRADE),
                      new OrdStatus(OrdStatus.FILLED), body.side, new LeavesQty(0),
                      new CumQty(body.orderQty.value), new AvgPx(12.5))
                  report.set(body.clOrdID)
                  report.set(body.symbol)
                  report
```

With `exchangePattern=InOut`, the body at the end of the route is the answer. The empty body of `otherwise` means: no answer.

## What a Consumer Gets

A route gets more than the messages of the other side: everything that happens in the session. So always look at the header `EventCategory` first:

 
| EventCategory | What has happened |
| --- | --- |
| `AppMessageReceived` | The other side has sent a business message, such as an order. This is the one that you need |
| `AppMessageSent` | You have sent a business message |
| `AdminMessageReceived`, `AdminMessageSent` | Messages for the session itself, such as the login and the heartbeat |
| `SessionLogon`, `SessionLogoff` | The session is ready, or has ended. Without a body |
| `SessionCreated` | The engine has started. Without a body |

The header `MessageType` is the type of FIX: `D` is a new order, `8` is the report about an order, and `A` is the login.

## Wait for the Answer

When somebody waits for the result, such as a web page, tell Camel how to find the answer. Here, it is the report with the number of the order:

**Java**

```java
from("platform-http:/buy")
    .to("direct:makeOrder")
    .setProperty("CorrelationCriteria").groovy("""
        import org.apache.camel.component.quickfixj.MessagePredicate
        import quickfix.SessionID
        import quickfix.field.*
        new MessagePredicate(new SessionID('FIX.4.4:MARKET->SHOP'),
            MsgType.EXECUTION_REPORT).withField(ClOrdID.FIELD, headers.id)""")
    .setProperty("CorrelationTimeout", constant("5000"))
    .to("quickfix:trader.cfg?sessionID=FIX.4.4:SHOP->MARKET")
    .setBody(simple("Bought for ${body.avgPx.value}"));
```

**XML**

```xml
<route>
  <from uri="platform-http:/buy"/>
  <to uri="direct:makeOrder"/>
  <setProperty name="CorrelationCriteria">
    <groovy>
      import org.apache.camel.component.quickfixj.MessagePredicate
      import quickfix.SessionID
      import quickfix.field.*
      new MessagePredicate(new SessionID('FIX.4.4:MARKET->SHOP'),
          MsgType.EXECUTION_REPORT).withField(ClOrdID.FIELD, headers.id)
    </groovy>
  </setProperty>
  <setProperty name="CorrelationTimeout">
    <constant>5000</constant>
  </setProperty>
  <to uri="quickfix:trader.cfg?sessionID=FIX.4.4:SHOP->MARKET"/>
  <setBody>
    <simple>Bought for ${body.avgPx.value}</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/buy
      steps:
        - to:
            uri: direct:makeOrder
        - setProperty:
            name: CorrelationCriteria
            expression:
              groovy:
                expression: |-
                  import org.apache.camel.component.quickfixj.MessagePredicate
                  import quickfix.SessionID
                  import quickfix.field.*
                  new MessagePredicate(new SessionID('FIX.4.4:MARKET->SHOP'),
                      MsgType.EXECUTION_REPORT).withField(ClOrdID.FIELD, headers.id)
        - setProperty:
            name: CorrelationTimeout
            expression:
              constant:
                expression: "5000"
        - to:
            uri: quickfix:trader.cfg
            parameters:
              sessionID: FIX.4.4:SHOP->MARKET
        - setBody:
            expression:
              simple:
                expression: "Bought for ${body.avgPx.value}"
```

-   `direct:makeOrder` makes the message, as in the first example
    
-   The session is the one that the **other side** sees: `FIX.4.4:MARKET->SHOP`, and not `FIX.4.4:SHOP->MARKET`
    
-   Without an answer in the time of `CorrelationTimeout`, the route fails with an `ExchangeTimedOutException`. The default is one second. The order can still be done
    

> **Important**
> A route that starts with HTTP waits for an answer, also when you do not want one: `An InOut exchange needs the CorrelationCriteria exchange property`. To only send the message, call the endpoint with the [exchange pattern](../../manual/exchange-pattern.md) `InOnly`.

## When Your Route Fails

> **Caution**
> When the route fails, the engine asks for the same message again, at once and without an end. In our test, this was 200 times each second, and no other message came through.

There are two ways out:

-   Set `RejectMessageOnUnhandledException=Y` in the session, as in the market above. The sender then gets a message of the type `j`, a reject, and the next message goes on
    
-   Save the message first, for example in a queue, and work on it in a second route:
    

**Java**

```java
from("quickfix:market.cfg")
    .filter(simple("${header.EventCategory} == 'AppMessageReceived'"))
        .convertBodyTo(String.class)
        .to("jms:queue:orders")
    .end();
```

**XML**

```xml
<route>
  <from uri="quickfix:market.cfg"/>
  <filter>
    <simple>${header.EventCategory} == 'AppMessageReceived'</simple>
    <convertBodyTo type="String"/>
    <to uri="jms:queue:orders"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: quickfix:market.cfg
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.EventCategory} == 'AppMessageReceived'"
            steps:
              - convertBodyTo:
                  type: String
              - to:
                  uri: jms:queue:orders
```

## After a Restart

Both sides count the messages of a session. By default, Camel keeps the numbers in memory, and they are lost when it stops. Then, the other side can refuse the login: `MsgSeqNum too low`. Keep them in a folder:

```ini
[session]
FileStorePath=/var/shop/fix
```

With it, both sides can also send the messages again that the other one has missed. For a test, `ResetOnLogon=Y` begins with 1 at each login.

## Log In

The names of the session are often enough. When the other side wants a user name and a password, write them into the login message before it goes out:

**Java**

```java
from("quickfix:trader.cfg")
    .filter(simple("${header.EventCategory} == 'AdminMessageSent'"
        + " && ${header.MessageType} == 'A'"))
        .script().groovy("""
            body.setString(553, '{{fix.username}}')
            body.setString(554, '{{fix.password}}')""")
    .end();
```

**XML**

```xml
<route>
  <from uri="quickfix:trader.cfg"/>
  <filter>
    <simple>${header.EventCategory} == 'AdminMessageSent' &amp;&amp; ${header.MessageType} == 'A'</simple>
    <script>
      <groovy>
      body.setString(553, '{{fix.username}}')
      body.setString(554, '{{fix.password}}')
    </groovy>
    </script>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: quickfix:trader.cfg
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.EventCategory} == 'AdminMessageSent' && ${header.MessageType} == 'A'"
            steps:
              - script:
                  expression:
                    groovy:
                      expression: |-
                        body.setString(553, '{{fix.username}}')
                        body.setString(554, '{{fix.password}}')
```

-   553 and 554 are the numbers of the two fields in FIX
    
-   Change the message in this route, and not in another thread, such as after `seda`. Otherwise, it is already gone
    
-   To refuse a login as the acceptor, throw a `quickfix.RejectLogon` for the category `AdminMessageReceived`
    
-   By default, the engine writes all messages to the screen, also the password. See [Logging](#_logging)
    

For TLS, add `SocketUseSSL=Y` to the session. For your own certificate, also set `SocketKeyStore` and `SocketKeyStorePassword`.

## The exact rules

The rest of the page is for looking up.

## Address of a Session

The name of the file is on the classpath. With `file:`, it is in the file system, as in `quickfix:file:conf/trader.cfg`. Each file has its own engine. A session can have more parts:

```text
version:me[/mySubID[/myLocationID]]->other[/otherSubID[/otherLocationID]]
```

A producer without `sessionID` needs these names in the header of the FIX message. The engine starts with Camel. With `lazyCreateEngine=true`, it starts with the first message, or with a consumer.

## QuickFIX/J Configuration Extensions

When using QuickFIX/J directly, one typically writes code to create instances of logging adapters, message stores, and communication connectors. The quickfix component will automatically create instances of these classes based on information in the configuration file. It also provides defaults for many of the commonly required settings and adds additional capabilities (like the ability to activate JMX support).

The following sections describe how the quickfix component processes the QuickFIX/J configuration. For comprehensive information about QuickFIX/J configuration, see the [user manual](https://www.quickfixj.org/usermanual/usage/configuration.html).

### Communication Connectors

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

### Logging

The QuickFIX/J logger implementation can be specified by including the following settings in the default section of the configuration file. The `ScreenLog` is the default if none of the following settings are present in the configuration. It’s an error to include settings that imply more than one log implementation. The log factory implementation can also be set directly on the Quickfix component. This will override any related values in the QuickFIX/J settings file.

 
| Default/Global Setting | Component Action |
| --- | --- |
| `ScreenLogShowEvents` | Use a `ScreenLog` |
| `ScreenLogShowIncoming` | Use a `ScreenLog` |
| `ScreenLogShowOutgoing` | Use a `ScreenLog` |
| `SLF4J*` | Use a `SLF4JLog`. Any of the SLF4J settings will cause this log to be used. |
| `FileLogPath` | Use a `FileLog` |
| `JdbcDriver` or `JdbcDataSourceName`, with `JdbcLogEventTable` | Use a `JdbcLog` |

### Message Store

The QuickFIX/J message store implementation can be specified by including the following settings in the default section of the configuration file. The `MemoryStore` is the default if none of the following settings are present in the configuration. It’s an error to include settings that imply more than one message store implementation. The message store factory implementation can also be set directly on the Quickfix component. This will override any related values in the QuickFIX/J settings file.

 
| Default/Global Setting | Component Action |
| --- | --- |
| `JdbcDriver` or `JdbcDataSourceName` | Use a `JdbcStore` |
| `FileStorePath` | Use a `FileStore` |
| `SleepycatDatabaseDir` | Use a `SleepycatStore` |

### Message Factory

A message factory is used to construct domain objects from raw FIX messages. The default message factory is `DefaultMessageFactory`. However, advanced applications may require a custom message factory. This can be set on the QuickFIX/J component.

### JMX

 
| Default/Global Setting | Component Action |
| --- | --- |
| `UseJmx` | if `Y`, then enable QuickFIX/J JMX |

### Other Defaults

The component provides some default settings for what are normally required settings in QuickFIX/J configuration files. `SessionStartTime` and `SessionEndTime` default to "00:00:00", meaning the session will not be automatically started and stopped. The `HeartBtInt` (heartbeat interval) defaults to 30 seconds.

## Messages as Text

The `DataDictionary` exchange property is useful if string messages are being received and need to be parsed in a route. QuickFIX/J requires a data dictionary to parse certain types of messages (with repeating groups, for example). By setting the `DataDictionary` exchange property (`QuickfixjEndpoint.DATA_DICTIONARY_KEY`) in the route after receiving a message string, the FIX engine can properly parse the data. The property can hold a `quickfix.DataDictionary` instance or the name of a data dictionary resource, such as `FIX44.xml`. When the property is not set, the data dictionary of the session identified by the `SessionID` header is used, if that session exists.

## Rules for Answers

A reply is sent only for an application message received (the `AppMessageReceived` event): the reply is the body the route ends with. This can be a new FIX message, or the received message changed in place. A route that does not change the body sends the received message back, so set a null body when a message must not be answered (for example in the `otherwise` of a `choice`). The other events (such as the Logon being sent) are never answered. A reply that is not a FIX message, such as a `Map`, is not sent: the error goes to the exception handler of the consumer (logged at WARN by default). No reply is sent when the exchange failed.

The reply is always sent on the session the request was received on. Changing the `SessionID` header while routing does not change where the reply goes. To send a message to another session, use a QuickFIX/J producer endpoint with the `sessionID` option.

## Send after the Login

Although it’s possible to send messages to a FIX session before it’s logged on (the messages will be sent at logon time), it is usually a better practice to wait until the session is logged on. This eliminates the required sequence number resynchronization steps at logon. Waiting for session logon can be done by setting up a route that processes the `SessionLogon` event category and signals the application to start sending messages.

See the FIX protocol specifications and the QuickFIX/J documentation for more details about FIX sequence number management.

## URI format

```
quickfix:configurationName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (8) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The QuickFix endpoint is configured using URI syntax:

```
quickfix:configurationName
```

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

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.quickfix.`

All 8 component options

   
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