# JCR

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store pages and files in a content repository for Java (JCR), such as [Apache Jackrabbit](https://jackrabbit.apache.org/), read them, and hear about changes. Content systems such as Adobe Experience Manager use this.

-   **Category**: Database, CMS
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 1.3
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/jcr.md), [Quarkus](../../camel-quarkus/next/reference/extensions/jcr.md) (JVM only)
-   **Secrets**: [`password`](#_endpoint_query_option_password)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-jcr</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jcr-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-jcr</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-jcr` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

The first route stores each file of a folder as a node below `/site`. The second one hears about new and deleted nodes:

**Java**

```java
from("file:pages")
    .setHeader("CamelJcrNodeName", simple("${file:name.noext}"))
    .setHeader("text", simple("${bodyAs(String)}"))
    .to("jcr:admin:admin@repo/site")
    .log("stored with the id ${body}");

from("jcr:admin:admin@repo/site?eventTypes=3")
    .split(simple("${body}"))
        .log("Change: ${body.path}")
    .end();
```

**XML**

```xml
<routes>
  <route>
    <from uri="file:pages"/>
    <setHeader name="CamelJcrNodeName">
      <simple>${file:name.noext}</simple>
    </setHeader>
    <setHeader name="text">
      <simple>${bodyAs(String)}</simple>
    </setHeader>
    <to uri="jcr:admin:admin@repo/site"/>
    <log message="stored with the id ${body}"/>
  </route>
  <route>
    <from uri="jcr:admin:admin@repo/site?eventTypes=3"/>
    <split>
      <simple>${body}</simple>
      <log message="Change: ${body.path}"/>
    </split>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: file:pages
      steps:
        - setHeader:
            name: CamelJcrNodeName
            expression:
              simple:
                expression: "${file:name.noext}"
        - setHeader:
            name: text
            expression:
              simple:
                expression: "${bodyAs(String)}"
        - to:
            uri: jcr:admin:admin@repo/site
        - log:
            message: "stored with the id ${body}"

- route:
    from:
      uri: jcr:admin:admin@repo/site
      parameters:
        eventTypes: 3
      steps:
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "Change: ${body.path}"
```

`repo` is the repository. For a first test, this one keeps its data in the folder `repository`:

```properties
camel.beans.repo = #class:org.apache.jackrabbit.core.TransientRepository
```

```bash
camel run pages.camel.yaml application.properties \
  --dep=camel:jcr --dep=org.apache.derby:derby:10.14.2.0
```

After some seconds, add a page:

```bash
echo "Hello" > pages/home.txt
```

It writes `Change: /site/home`.

-   `admin:admin` is the user and the password
    
-   Each **header** is stored as a property of the node. The body is not stored, so the route puts the text into a header
    
-   Headers that begin with `Camel` are not stored. Headers of other systems are, such as those of an HTTP request. Remove them first
    
-   The body after it is the id of the node
    
-   When the node is already there, its properties are changed
    

## Read a Node

Send the id of the node, and set the header `CamelJcrOperation`:

**Java**

```java
from("direct:read")
    .setHeader("CamelJcrOperation", constant("CamelJcrGetById"))
    .to("jcr:admin:admin@repo/site")
    .log("${header.text}");
```

**XML**

```xml
<route>
  <from uri="direct:read"/>
  <setHeader name="CamelJcrOperation">
    <constant>CamelJcrGetById</constant>
  </setHeader>
  <to uri="jcr:admin:admin@repo/site"/>
  <log message="${header.text}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:read
      steps:
        - setHeader:
            name: CamelJcrOperation
            expression:
              constant:
                expression: CamelJcrGetById
        - to:
            uri: jcr:admin:admin@repo/site
        - log:
            message: "${header.text}"
```

The properties of the node are then headers, and the body stays. You can only read by the id, and not by the path. So keep the id, or take it from a change: `${body.identifier}`.

## Hear About Changes

`eventTypes` is the sum of what you want to hear about:

 
| Number | What happened |
| --- | --- |
| `1` | A node was added |
| `2` | A node was deleted |
| `4`, `8`, `16` | A property was added, deleted or changed |
| `32` | A node was moved |

-   You hear about the nodes directly below the path. With `deep=true`, also about all below them
    
-   When the repository does not answer, or ends the session, Camel tries again every minute (`sessionLiveCheckInterval`)
    
-   The consumer begins three seconds after the start (`sessionLiveCheckIntervalOnStart`). What changed before this, or while your application was stopped, is lost
    
-   The body is a list of changes. This is why the route uses a split
    

## URI format

```
jcr://user:password@repository/path/to/node[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (3) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The JCR endpoint is configured using URI syntax:

```
jcr:host/base
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (common) | **Required** The name of the javax.jcr.Repository to look up in the Camel registry. |  | String |
| **base** (common) | The path of the base node, relative to the root node of the workspace. The insert operation of the producer stores the nodes below it, and creates the nodes of this path that do not exist. The consumer listens for the events at this path. When not set, the root node is used. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **deep** (common) | Whether the consumer also receives the events of the whole subgraph below the base path. When false, it only receives the events whose associated parent node is the base node: the parent of an added, removed or moved node, or the node of a changed property. | false | boolean |
| **eventTypes** (common) | The types of the observation events the consumer receives, as a bit mask: the sum of the javax.jcr.observation.Event constants NODE\_ADDED (1), NODE\_REMOVED (2), PROPERTY\_ADDED (4), PROPERTY\_REMOVED (8), PROPERTY\_CHANGED (16), NODE\_MOVED (32) and PERSIST (64). For example 3 receives the added and removed nodes. The default 0 matches no event type, so the consumer receives no events until this is set. |  | int |
| **nodeTypeNames** (common) | A comma separated list of node type names, such as nt:folder. When set, the consumer only receives the events whose associated parent node has one of these node types, or a subtype of one. Whitespace around entries is ignored. Empty entries are ignored; if no entries remain, this filter is unrestricted. |  | String |
| **noLocal** (common) | Whether to ignore the events of the changes made through the session that the consumer registered its event listener with. The consumer makes no changes through that session, and the producer logs in with a new session for each message, so this does not filter out the changes of the producer or of other sessions. | false | boolean |
| **sessionLiveCheckInterval** (common) | The delay between the session checks of the consumer. If the session is not live or listener registration failed, the consumer logs in again and registers a new event listener. In milliseconds, or a duration such as 1m; must be positive. | 60000 | long |
| **sessionLiveCheckIntervalOnStart** (common) | The delay after the consumer starts before its first session check, which logs in and registers the event listener. The consumer receives no events before this check. In milliseconds, or a duration such as 3s; must be positive. | 3000 | long |
| **username** (common) | The user name of the javax.jcr.SimpleCredentials to log in with. The credentials are only used when a password is also set; otherwise the producer and the consumer log in with no credentials, and the repository authenticates by its own means. |  | String |
| **uuids** (common) | A comma separated list of node identifiers (UUIDs). When set, the consumer only receives the events whose associated parent node has one of these identifiers. Whitespace around entries is ignored. Empty entries are ignored; if no entries remain, this filter is unrestricted. |  | String |
| **workspaceName** (common) | The name of the workspace that the producer and the consumer log in to. When not set, the repository chooses the default workspace. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **headerFilterStrategy** (filter) | To use a custom HeaderFilterStrategy to choose which headers the insert operation stores as node properties, and which node properties the getById operation sets as headers. The default skips the names that start with Camel or camel. |  | HeaderFilterStrategy |
| **password** (security) | The password of the javax.jcr.SimpleCredentials to log in with, together with the username. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.jcr.`

All 3 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The JCR component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelJcrNodeName** (producer) Constant: [`JCR_NODE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-jcr/latest/org/apache/camel/component/jcr/JcrConstants.html#JCR_NODE_NAME) | The name of the node that the insert operation creates or updates below the base node. It can be a relative path such as a/b/node: the nodes of the path that do not exist are created. Characters that are not allowed in a JCR name are escaped. | The exchange id | String |
| **CamelJcrOperation** (producer) Constant: [`JCR_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-jcr/latest/org/apache/camel/component/jcr/JcrConstants.html#JCR_OPERATION) | The operation to perform: CamelJcrInsert stores the message headers as the properties of a node below the base node, adds the mix:referenceable mixin to it, and sets its identifier as the message body; CamelJcrGetById reads the node whose identifier is the message body, and sets its properties as message headers. Integer and Long headers are stored as LONG, Double as DOUBLE, and BigDecimal as DECIMAL. Single-valued LONG, DOUBLE and DECIMAL properties are returned as Long, Double and BigDecimal headers respectively. Other numeric header types are not supported by the built-in JCR converters. | CamelJcrInsert | String |
| **CamelJcrNodeType** (producer) Constant: [`JCR_NODE_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-jcr/latest/org/apache/camel/component/jcr/JcrConstants.html#JCR_NODE_TYPE) | The primary node type, such as nt:folder, of the nodes that the insert operation creates for the node name, including the missing nodes of its path. An existing node keeps its type. When not set, the repository chooses the type from the definition of the parent node. |  | String |

## Message Body

The message body at each side of the JCR component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `list` (`java.util.List`) | The JCR events received in one callback: a List of javax.jcr.observation.Event. |
| **Producer input** | `any` | Insert (the default) ignores the body and stores the headers as node properties; getById (CamelJcrOperation header) reads the node identifier from the body as a String. |
| **Producer output** | `text` or `unchanged` | Insert sets the identifier of the node, a String; getById leaves the body and sets the node properties as headers. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).