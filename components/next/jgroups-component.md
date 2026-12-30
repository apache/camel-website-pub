# JGroups

**Since Camel 2.13**

**Both producer and consumer are supported**

[JGroups](http://www.jgroups.org) is a toolkit for reliable multicast communication. The **jgroups:** component provides exchange of messages between Camel infrastructure and [JGroups](http://jgroups.org) clusters.

Maven users will need to add the following dependency to their `pom.xml` for this component.

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jgroups</artifactId>
    <!-- use the same version as your Camel core version -->
    <version>x.y.z</version>
</dependency>
```

## URI format

jgroups:clusterName\[?options\]

Where **clusterName** represents the name of the JGroups cluster, the component should connect to.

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

The JGroups component supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **channel** (common) | A JChannel that the application created, used by all the endpoints of the component instead of a JChannel that each endpoint creates, so channelProperties is not used. A JChannel joins one cluster: the first endpoint that connects it chooses the cluster name, and an endpoint with another cluster name fails to start. The consumers of all the endpoints receive the messages of the channel. Camel connects and disconnects this channel, but does not close it. |  | JChannel |
| **channelProperties** (common) | The JGroups protocol stack configuration (XML) of the JChannel that each endpoint creates: a file, a URL, or a classpath resource whose name ends with xml. Not used when the channel option is set. If not set, JGroups uses its default udp.xml: the UDP transport with IP multicast (group 239.8.8.8, port 45588, unless the jgroups.udp.mcast\_addr and jgroups.udp.mcast\_port system properties are set), no AUTH, no encryption (SYM\_ENCRYPT or ASYM\_ENCRYPT), and the JGroups diagnostics (probe) enabled without a passcode; the endpoint then logs a WARN when it starts. That stack is meant for development and tests: in production, set your own protocol stack, with AUTH and SYM\_ENCRYPT or ASYM\_ENCRYPT. |  | String |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **enableViewMessages** (consumer) | Whether the consumer also routes an org.jgroups.View, the list of the members of the cluster, each time the view changes, starting with the view the channel receives when it joins the cluster. By default, the consumer routes only the objects sent in the messages. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **acceptAllObjects** (security) | Whether the consumer accepts any object deserialized from the cluster. When false, the consumer does not start unless a JVM-wide serial filter (-Djdk.serialFilter) is set, the jgroups.deserialization.filter system property is set, or the protocol stack of the channel has AUTH, SYM\_ENCRYPT or ASYM\_ENCRYPT; and the class of each message body is checked with deserializationFilter. When true, the consumer skips both checks and routes any class that JGroups deserializes, which is insecure. | false | boolean |
| **deserializationFilter** (security) | An ObjectInputFilter pattern (the jdk.serialFilter syntax) that the consumer checks against the class of the message body, the object that JGroups deserialized when it read the message from the network. Only the class of the body is checked, not the classes of the objects inside it. A refused message is not routed, and goes to the exception handler of the consumer. If not set, the JVM-wide serial filter is used, or when there is none, a default filter that rejects java.net. **and allows only java.**, javax. **and org.apache.camel.**. Use \* to accept any class. As this check runs after the deserialization, it cannot stop code that runs during it: for that, set -Djdk.serialFilter or the jgroups.deserialization.filter system property. Not used when acceptAllObjects is true. |  | String |

## Endpoint Options

The JGroups endpoint is configured using URI syntax:

jgroups:clusterName

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **clusterName** (common) | **Required** The name of the JGroups cluster to join: the endpoint connects its JChannel with this name, and its producer and consumer exchange messages with the members of this cluster. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **channelProperties** (common) | The JGroups protocol stack configuration (XML) of the JChannel that the endpoint creates: a file, a URL, or a classpath resource whose name ends with xml. Overrides the channelProperties of the component, and is not used when the component has a channel. If not set, JGroups uses its default udp.xml: the UDP transport with IP multicast (group 239.8.8.8, port 45588, unless the jgroups.udp.mcast\_addr and jgroups.udp.mcast\_port system properties are set), no AUTH, no encryption (SYM\_ENCRYPT or ASYM\_ENCRYPT), and the JGroups diagnostics (probe) enabled without a passcode; the endpoint then logs a WARN when it starts. That stack is meant for development and tests: in production, set your own protocol stack, with AUTH and SYM\_ENCRYPT or ASYM\_ENCRYPT. |  | String |
| **enableViewMessages** (consumer) | Whether the consumer also routes an org.jgroups.View, the list of the members of the cluster, each time the view changes, starting with the view the channel receives when it joins the cluster. By default, the consumer routes only the objects sent in the messages. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **acceptAllObjects** (security) | Whether the consumer accepts any object deserialized from the cluster. When false, the consumer does not start unless a JVM-wide serial filter (-Djdk.serialFilter) is set, the jgroups.deserialization.filter system property is set, or the protocol stack of the channel has AUTH, SYM\_ENCRYPT or ASYM\_ENCRYPT; and the class of each message body is checked with deserializationFilter. When true, the consumer skips both checks and routes any class that JGroups deserializes, which is insecure. | false | boolean |
| **deserializationFilter** (security) | An ObjectInputFilter pattern (the jdk.serialFilter syntax) that the consumer checks against the class of the message body, the object that JGroups deserialized when it read the message from the network. Only the class of the body is checked, not the classes of the objects inside it. A refused message is not routed, and goes to the exception handler of the consumer. If not set, the JVM-wide serial filter is used, or when there is none, a default filter that rejects java.net. **and allows only java.**, javax. **and org.apache.camel.**. Use \* to accept any class. As this check runs after the deserialization, it cannot stop code that runs during it: for that, set -Djdk.serialFilter or the jgroups.deserialization.filter system property. Not used when acceptAllObjects is true. |  | String |

## Message Headers

The JGroups component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelJGroupsChannelAddress** (common) Constant: [`HEADER_JGROUPS_CHANNEL_ADDRESS`](https://javadoc.io/doc/org.apache.camel/camel-jgroups/latest/org/apache/camel/component/jgroups/JGroupsConstants.html#HEADER_JGROUPS_CHANNEL_ADDRESS) | The org.jgroups.Address of the JChannel of the endpoint, that is the address of this member in the cluster. The consumer sets it on each message and each org.jgroups.View it routes. |  | Address |
| **CamelJGroupsDest** (common) Constant: [`HEADER_JGROUPS_DEST`](https://javadoc.io/doc/org.apache.camel/camel-jgroups/latest/org/apache/camel/component/jgroups/JGroupsConstants.html#HEADER_JGROUPS_DEST) | Consumer\*: The destination org.jgroups.Address of the received message (Message.getDest()): null for a message sent to the whole cluster, the address of this member for a message sent to it only. **Producer**: The org.jgroups.Address of the one member to send the message to; if not set, the message is sent to all the members of the cluster. A value that is not an org.jgroups.Address fails the exchange. |  | Address |
| **CamelJGroupsSrc** (common) Constant: [`HEADER_JGROUPS_SRC`](https://javadoc.io/doc/org.apache.camel/camel-jgroups/latest/org/apache/camel/component/jgroups/JGroupsConstants.html#HEADER_JGROUPS_SRC) | Consumer\*: The org.jgroups.Address of the member that sent the received message (Message.getSrc()). **Producer**: The source org.jgroups.Address to set on the message to send; if not set, JGroups sets the address of this member. A value that is not an org.jgroups.Address fails the exchange. |  | Address |
| **CamelJGroupsOriginalMessage** (common) Constant: [`HEADER_JGROUPS_ORIGINAL_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-jgroups/latest/org/apache/camel/component/jgroups/JGroupsConstants.html#HEADER_JGROUPS_ORIGINAL_MESSAGE) | The original org.jgroups.Message instance from which the body of the consumed message has been extracted. |  | Message |

## Message Body

The message body at each side of the JGroups component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unknown` | The object the sender put in the message, Java-deserialized: what a jgroups producer sent, such as a String, a byte array, a Map or a Serializable POJO, if the deserialization filter accepts its class. With enableViewMessages an org.jgroups.View also arrives on each change of the members of the cluster.
Not known when `enableViewMessages` is set.

 |
| **Producer input** | `text`, `bytes`, `value`, `map`, `list`, `stream`, `file` or `pojo` | The body as is, Java-serialized into the message, so it must be Serializable. A stream (an InputStream, a Reader or a stream cache), a file from the file component or a Path is sent as a byte array of its content, and a java.io.File as is; another object that is not Serializable fails with an InvalidPayloadException. A null body is not sent. The CamelJGroupsDest header sends it to one member instead of the cluster. |
| **Producer output** | `unchanged` | 

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).

## Security

The `jgroups` consumer converts an incoming cluster message into the exchange body by calling `org.jgroups.Message.getObject()`, which Java-deserializes the payload carried by the message. Deserialization is performed by JGroups on its own receive path, and the bodies a consumer receives originate from any peer that has joined the cluster.

The default JGroups protocol stack (`udp.xml`) multicasts over UDP and does **not** authenticate or encrypt peers: any host able to reach the cluster’s multicast group or bind port can join and send messages. Treat cluster peers as part of your trust boundary and harden the deployment accordingly.

The endpoint uses this default stack when neither the `channelProperties` option nor the `channel` option of the component is set, and then logs a WARN when it starts: the default stack is meant for development and tests.

-   **Authenticate and encrypt the channel.** Supply a hardened JGroups configuration through the `channelProperties` option and add the `AUTH` protocol together with `SYM_ENCRYPT` or `ASYM_ENCRYPT`, so that only trusted peers can join and message contents are protected on the wire. See the [JGroups documentation](https://www.jgroups.org) for the protocol-stack reference.
    
-   **Constrain deserialization before it happens.** Set a JVM-wide JEP-290 serialization filter (`-Djdk.serialFilter=…​` or `ObjectInputFilter.Config.setSerialFilter(…​)`), or the JGroups-native `-Djgroups.deserialization.filter=…​` system property, to restrict which classes may be deserialized from the network. Because JGroups deserializes messages inside its own receive path, these filters run _before_ `readObject()` and are the mechanism that actually constrains that deserialization.
    
-   **Restrict the accepted body types in Camel.** The consumer applies a JEP-290 `ObjectInputFilter` pattern to the type of the message body before the exchange is routed, and refuses bodies whose type is not allowed. This is a defense-in-depth allow-list applied _after_ JGroups has deserialized the message; it complements, but does not replace, the JVM-wide `jdk.serialFilter` and the channel authentication and encryption above.
    

### The consumer deserialization filter

The class check is applied by default. When the `deserializationFilter` option is not configured, the JVM-wide `jdk.serialFilter` is honoured if it is set, otherwise the shared Camel default allow-list is applied: it permits standard Java and Apache Camel types, denies `java.net.**`, and rejects everything else.

A route that exchanges its own classes over the cluster must widen the filter through the `deserializationFilter` option, listing the packages it accepts:

```java
from("jgroups:clusterName?deserializationFilter=com.example.model.**;java.**;!*")
  .to("seda:queue");
```

The snippet below accepts only `String` bodies from the cluster, on top of a hardened, authenticated and encrypted channel supplied through `channelProperties`:

```java
from("jgroups:clusterName?channelProperties=secure-udp.xml&deserializationFilter=java.lang.String;!*")
  .to("seda:queue");
```

Setting `deserializationFilter=*` accepts any type and so opts out of the check.

A refused message is not routed. It is reported to the consumer’s `ExceptionHandler`, which logs it at WARN level by default, and is passed to the route error handler when `bridgeErrorHandler=true` is set.

### Startup guard on the default channel

Because the post-read class check above cannot prevent code that runs _during_ deserialization, the consumer refuses to start when it would deserialize cluster messages on the default, unauthenticated channel without any pre-read protection in place. A pre-read protection is any of:

-   a JVM-wide `-Djdk.serialFilter` (or `ObjectInputFilter.Config.setSerialFilter`);
    
-   the JGroups-native `-Djgroups.deserialization.filter` system property; or
    
-   a channel secured with `AUTH` and/or `SYM_ENCRYPT`/`ASYM_ENCRYPT`, supplied through `channelProperties`.
    

`AUTH` alone (without encryption) satisfies the guard, since it already restricts who may join the cluster and send messages. The `deserializationFilter` option is _not_ a pre-read control: it is a defense-in-depth class check applied _after_ JGroups has already deserialized the payload, so it does not satisfy the guard. A filter installed only through a custom `jdk.serialFilterFactory` (rather than `jdk.serialFilter`) is not detected either; those deployments should set `jgroups.deserialization.filter` or `acceptAllObjects=true`.

When none of these is configured, the consumer fails to start with a message pointing here. To keep the previous behaviour of accepting any serialized type without a pre-read control, set `acceptAllObjects=true` on the consumer; this opts out of the guard and also disables the post-read class check.

```java
// explicitly accept the risk (no pre-read control) - restores the old behaviour
from("jgroups:clusterName?acceptAllObjects=true").to("seda:queue");
```

## Usage

Using `jgroups` component on the consumer side of the route will capture messages received by the `JChannel` associated with the endpoint and forward them to the Camel route. JGroups consumer processes incoming messages [asynchronously](http://camel.apache.org/asynchronous-routing-engine.html).

-   Java
    
-   XML
    
-   YAML
    

```java
from("jgroups:clusterName").to("seda:queue");
```

```xml
<route>
  <from uri="jgroups:clusterName"/>
  <to uri="seda:queue"/>
</route>
```

```yaml
- route:
    from:
      uri: jgroups:clusterName
      steps:
        - to:
            uri: seda:queue
```

Using `jgroups` component on the producer side of the route will forward body of the Camel exchanges to the `JChannel` instance managed by the endpoint.

The body is Java-serialized into the JGroups message, so it must be `Serializable`. A stream body (such as an `InputStream`, a `Reader` or a stream cache), a file from the `file` component and a `java.nio.file.Path` are read and sent as a `byte[]` of their content. A `java.io.File` is `Serializable` and is sent as is. Any other body that is not `Serializable` fails with an `InvalidPayloadException` that says to convert it first, for example to a `String` or a `byte[]`.

-   Java
    
-   XML
    
-   YAML
    

```java
from("direct:start").to("jgroups:clusterName");
```

```xml
<route>
  <from uri="direct:start"/>
  <to uri="jgroups:clusterName"/>
</route>
```

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: jgroups:clusterName
```

### Predefined filters

JGroups component comes with predefined filters factory class named `JGroupsFilters.`

If you would like to consume only view changes notifications sent to coordinator of the cluster (and ignore these sent to the "slave" nodes), use the `JGroupsFilters.dropNonCoordinatorViews()` filter. This filter is particularly useful when you want a single Camel node to become the master in the cluster, because messages passing this filter notifies you when a given node has become a coordinator of the cluster. The snippet below demonstrates how to collect only messages received by the master node.

_Java-only: Java static import and filter EIP_

```java
import static org.apache.camel.component.jgroups.JGroupsFilters.dropNonCoordinatorViews;
...
from("jgroups:clusterName?enableViewMessages=true").
  filter(dropNonCoordinatorViews()).
  to("seda:masterNodeEventsQueue");
```

### Predefined expressions

JGroups component comes with predefined expressions factory class named `JGroupsExpressions.`

If you would like to create delayer that would affect the route only if the Camel context has not been started yet, use the `JGroupsExpressions.delayIfContextNotStarted(long delay)` factory method. The expression created by this factory method will return given delay value only if the Camel context is in the state different from `started`. This expression is particularly useful if you would like to use JGroups component for keeping singleton (master) route within the cluster. [Control Bus](controlbus-component.md) `start` command won’t initialize the singleton route if the Camel Context hasn’t been yet started. So you need to delay a startup of the master route, to be sure that it has been initialized after the Camel Context startup. Because such a scenario can happen only during the initialization of the cluster, we don’t want to delay startup of the slave node becoming the new master - that’s why we need a conditional delay expression.

The snippet below demonstrates how to use conditional delaying with the JGroups component to delay the initial startup of master node in the cluster.

_Java-only: Java static imports with conditional delay expression_

```java
import static java.util.concurrent.TimeUnit.SECONDS;
import static org.apache.camel.component.jgroups.JGroupsExpressions.delayIfContextNotStarted;
import static org.apache.camel.component.jgroups.JGroupsFilters.dropNonCoordinatorViews;
...
from("jgroups:clusterName?enableViewMessages=true").
  filter(dropNonCoordinatorViews()).
  threads().delay(delayIfContextNotStarted(SECONDS.toMillis(5))). // run in separated and delayed thread. Delay only if the context hasn't been started already.
  to("controlbus:route?routeId=masterRoute&action=start&async=true");

from("timer://master?repeatCount=1").routeId("masterRoute").autoStartup(false).to(masterMockUri);
```

## Examples

### Sending (receiving) messages to (from) the JGroups cluster

To send a message to the JGroups cluster, use producer endpoint, just as demonstrated in the snippet below.

_Java-only: Java test API (ProducerTemplate)_

```java
from("direct:start").to("jgroups:myCluster");
...
producerTemplate.sendBody("direct:start", "msg")
```

To receive the message from the snippet above (on the same, or the other physical machine), listen to the messages coming from the given cluster, just as demonstrated on the code fragment below.

_Java-only: Java test API (MockEndpoint assertions)_

```java
mockEndpoint.setExpectedMessageCount(1);
mockEndpoint.message(0).body().isEqualTo("msg");
...
from("jgroups:myCluster").to("mock:messagesFromTheCluster");
...
mockEndpoint.assertIsSatisfied();
```

### Receive cluster view change notifications

The snippet below demonstrates how to create the consumer endpoint listening to the notifications regarding cluster membership changes. By default, the endpoint consumes only regular messages.

_Java-only: Java test API (MockEndpoint assertions)_

```java
mockEndpoint.setExpectedMessageCount(1);
mockEndpoint.message(0).body().isInstanceOf(org.jgroups.View.class);
...
from("jgroups:clusterName?enableViewMessages=true").to(mockEndpoint);
...
mockEndpoint.assertIsSatisfied();
```