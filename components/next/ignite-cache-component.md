# Ignite Cache

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store values in a cache of [Ignite](https://ignite.apache.org/docs/ignite2/latest/key-value-api/basic-cache-operations), read them, and hear about changes. The cache is shared by all copies of your application.

-   **Category**: Cache, Clustering
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.17
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ignite.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ignite.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ignite</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ignite-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ignite</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ignite` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

The first route keeps an order, and the second one reads it again:

**Java**

```java
from("platform-http:/orders/{id}?httpMethodRestrict=PUT")
    .convertBodyTo(String.class)
    .setHeader("CamelIgniteCacheKey", simple("${header.id}"))
    .to("ignite-cache:orders?operation=PUT");

from("platform-http:/orders/{id}?httpMethodRestrict=GET")
    .setHeader("CamelIgniteCacheKey", simple("${header.id}"))
    .to("ignite-cache:orders?operation=GET");
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/orders/{id}?httpMethodRestrict=PUT"/>
    <convertBodyTo type="String"/>
    <setHeader name="CamelIgniteCacheKey">
      <simple>${header.id}</simple>
    </setHeader>
    <to uri="ignite-cache:orders?operation=PUT"/>
  </route>
  <route>
    <from uri="platform-http:/orders/{id}?httpMethodRestrict=GET"/>
    <setHeader name="CamelIgniteCacheKey">
      <simple>${header.id}</simple>
    </setHeader>
    <to uri="ignite-cache:orders?operation=GET"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders/{id}
      parameters:
        httpMethodRestrict: PUT
      steps:
        - convertBodyTo:
            type: String
        - setHeader:
            name: CamelIgniteCacheKey
            expression:
              simple:
                expression: "${header.id}"
        - to:
            uri: ignite-cache:orders
            parameters:
              operation: PUT

- route:
    from:
      uri: platform-http:/orders/{id}
      parameters:
        httpMethodRestrict: GET
      steps:
        - setHeader:
            name: CamelIgniteCacheKey
            expression:
              simple:
                expression: "${header.id}"
        - to:
            uri: ignite-cache:orders
            parameters:
              operation: GET
```

```properties
camel.component.ignite-cache.ignite-configuration = #class:org.apache.ignite.configuration.IgniteConfiguration
```

This starts an Ignite node inside your application. Java needs some options for it, see [Start Ignite](ignite-summary.md#_start_ignite). To use several Ignite components, [share one node](ignite-summary.md#_one_node_for_several_components).

```bash
curl -X PUT -H 'Content-Type: text/plain' -d '1 mug' http://localhost:8080/orders/A1
curl http://localhost:8080/orders/A1
```

The name of the cache is `orders`. Ignite makes it when it does not exist. When nothing is there for the key, `GET` gives an empty body.

## Operations

 
| operation | What it does |
| --- | --- |
| `PUT` | Stores the body. The key is the header `CamelIgniteCacheKey`. Without the header, the body can be a `Map` with many entries |
| `GET` | Reads the value of the key. A body with a `Set` of keys reads many |
| `REMOVE` | Removes the value of the key |
| `REPLACE` | Stores the body only when the key exists. With the header `CamelIgniteCacheOldValue`, only when this is the value now |
| `SIZE` | Counts the entries |
| `CLEAR` | Removes everything |
| `QUERY` | Runs the Ignite query in the body, or in the header `CamelIgniteCacheQuery` |
| `REBALANCE` | Spreads the entries over the nodes again |

The header `CamelIgniteCacheOperation` can choose the operation for each message. Without it and without the option, the route fails.

## Listen for Changes

As a consumer, you get a message for each change in the cache, from every node:

**Java**

```java
from("ignite-cache:orders")
    .log("${header.CamelIgniteCacheEventType} ${header.CamelIgniteCacheKey}:"
        + " ${body}");
```

**XML**

```xml
<route>
  <from uri="ignite-cache:orders"/>
  <log message="${header.CamelIgniteCacheEventType} ${header.CamelIgniteCacheKey}: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ignite-cache:orders
      steps:
        - log:
            message: "${header.CamelIgniteCacheEventType} ${header.CamelIgniteCacheKey}: ${body}"
```

It writes `CREATED A1: 1 mug`. The other types are `UPDATED`, `REMOVED` and `EXPIRED`. The old value is in the header `CamelIgniteCacheOldValue`. With `fireExistingQueryResults=true` and a `query`, you first get the entries that are there already.

## The exact rules

The rest of the page is for looking up.

## Keys and Values

-   `GET` and `REMOVE` take the key from the body when the header `CamelIgniteCacheKey` is not set
    
-   A `PUT` of a `Map` without that header puts all its entries. With the header, or with `treatCollectionsAsCacheObjects=true`, the `Map` is stored as one value
    
-   With `fireExistingQueryResults=true`, each existing entry has the value as the body and the key in the header, like the changes that follow
    

## URI format

```
ignite-cache:cacheName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (6) | [Message Headers](#_generated_headers) (7) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Ignite Cache endpoint is configured using URI syntax:

```
ignite-cache:cacheName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cacheName** (common) | **Required** The name of the Ignite cache. The producer and the consumer create it when it does not exist, unless failIfInexistentCache=true. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **propagateIncomingBodyIfNoReturnValue** (common) | Whether the producer keeps the incoming message body when the Ignite operation has no result, such as a cache PUT, REMOVE or CLEAR, a queue PUT or CLEAR, a set CLEAR, a compute RUN or AFFINITY\_RUN, or a messaging send. When false, the body is null after such an operation. Not used by ignite-idgen and ignite-events. | true | boolean |
| **treatCollectionsAsCacheObjects** (common) | Whether a Collection in the body is one object, instead of several elements. By default a cache PUT of a Map without the CamelIgniteCacheKey header puts each of its entries, a cache GET or REMOVE of a Set works on each of its keys, a queue or set ADD, CONTAINS or REMOVE works on each element, and an UNORDERED messaging send sends each element as a message. When true, the Collection is stored, looked up or sent as one object. Not used by ignite-compute, ignite-idgen and ignite-events. | false | boolean |
| **autoUnsubscribe** (consumer) | Whether Ignite removes the remote filter of the continuous query from the other nodes when this node, which started the query, leaves the cluster. When false, the filter is removed only when the consumer stops and closes the query. Default value notice: ContinuousQuery.DFLT\_AUTO\_UNSUBSCRIBE. | true | boolean |
| **fireExistingQueryResults** (consumer) | Whether the continuous query consumer, when it starts, first sends the entries that the query option finds, each as an exchange with the value as the body and the key in the CamelIgniteCacheKey header. Without the query option, it sends nothing. | false | boolean |
| **oneExchangePerUpdate** (consumer) | Whether the continuous query consumer sends each cache entry event as its own exchange, with the new value as the body and the key, old value and event type in headers. When false, each batch of events that Ignite delivers is one exchange, with the CacheEntryEvents of the batch as the body. | true | boolean |
| **pageSize** (consumer) | The number of cache entry events that each node buffers before it sends them to the continuous query consumer (ContinuousQuery.setPageSize). 1 sends each event at once; a larger size sends the events in batches, when the buffer is full or after timeInterval. Must be above 0. Default value notice: ContinuousQuery.DFLT\_PAGE\_SIZE. | 1 | int |
| **query** (consumer) | The initial query of the continuous query consumer (ContinuousQuery.setInitialQuery), such as a ScanQuery. It selects the existing entries that fireExistingQueryResults=true sends to the route; the changes are received whatever this query is. The QUERY operation of the producer does not use it: it takes the query from the CamelIgniteCacheQuery header or the body. |  | Query |
| **remoteFilter** (consumer) | A CacheEntryEventSerializableFilter that Ignite runs on the nodes that hold the cache data, to select the cache entry events sent to the continuous query consumer. By default all events are sent. |  | CacheEntryEventSerializableFilter |
| **timeInterval** (consumer) | The time in milliseconds after which each node sends its buffered cache entry events to the continuous query consumer even when the buffer of pageSize events is not full (ContinuousQuery.setTimeInterval). 0 sends them only when the buffer is full. Only matters with a pageSize above 1; must not be negative. Default value notice: ContinuousQuery.DFLT\_TIME\_INTERVAL. | 0 | long |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **cachePeekMode** (producer) | 

The CachePeekMode that selects the entries the SIZE operation counts, such as PRIMARY, BACKUP or NEAR. The CamelIgniteCachePeekMode header overrides it.

Enum values:

-   ALL
    
-   NEAR
    
-   PRIMARY
    
-   BACKUP
    
-   ONHEAP
    
-   OFFHEAP
    





 | ALL | CachePeekMode |
| **failIfInexistentCache** (producer) | Whether to fail when the cache does not exist, instead of creating it (Ignite.createCache). It is checked when the producer is created, and when the continuous query consumer starts. | false | boolean |
| **operation** (producer) | 

The cache operation to invoke. The CamelIgniteCacheOperation header overrides it; with neither, the producer fails.

Enum values:

-   GET
    
-   PUT
    
-   REMOVE
    
-   SIZE
    
-   REBALANCE
    
-   QUERY
    
-   CLEAR
    
-   REPLACE
    





 |  | IgniteCacheOperation |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ignite-cache.`

All 6 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configurationResource** (common) | A Spring XML configuration of Ignite to start a new Ignite node with (Ignition.start): a URL, an InputStream, or a String with the path or URL of the file. It takes precedence over igniteConfiguration, and is ignored when ignite is set. The component stops the node when it stops. |  | Object |
| **ignite** (common) | An existing Ignite instance to use, instead of starting a new Ignite node. The component neither starts nor stops it, and ignores configurationResource and igniteConfiguration. |  | Ignite |
| **igniteConfiguration** (common) | An IgniteConfiguration to start a new Ignite node with (Ignition.start), used when neither ignite nor configurationResource is set. The component stops the node when it stops. |  | IgniteConfiguration |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Headers

The Ignite Cache component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIgniteCacheKey** (common) Constant: [`IGNITE_CACHE_KEY`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_CACHE_KEY) | The key of the cache entry. PUT and REPLACE store the body under this key; GET and REMOVE use it as the key, or else the body (a Set as several keys). The consumer sets it to the key of the entry that changed. |  | Object |
| **CamelIgniteCacheQuery** (producer) Constant: [`IGNITE_CACHE_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_CACHE_QUERY) | The Ignite Query, such as a ScanQuery, that the QUERY operation runs. Without this header, the body must be the query. |  | Query |
| **CamelIgniteCacheOperation** (producer) Constant: [`IGNITE_CACHE_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_CACHE_OPERATION) | 
The cache operation to invoke, overriding the operation option.

Enum values:

-   GET
    
-   PUT
    
-   REMOVE
    
-   SIZE
    
-   REBALANCE
    
-   QUERY
    
-   CLEAR
    
-   REPLACE
    





 |  | IgniteCacheOperation |
| **CamelIgniteCachePeekMode** (producer) Constant: [`IGNITE_CACHE_PEEK_MODE`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_CACHE_PEEK_MODE) | 

The CachePeekMode, or a Collection of them, that selects the entries the SIZE operation counts, overriding the cachePeekMode option.

Enum values:

-   ALL
    
-   NEAR
    
-   PRIMARY
    
-   BACKUP
    
-   ONHEAP
    
-   OFFHEAP
    





 |  | CachePeekMode |
| **CamelIgniteCacheEventType** (consumer) Constant: [`IGNITE_CACHE_EVENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_CACHE_EVENT_TYPE) | 

The type of the cache entry event the continuous query consumer received: CREATED, UPDATED, REMOVED or EXPIRED. Set only with oneExchangePerUpdate=true.

Enum values:

-   CREATED
    
-   UPDATED
    
-   REMOVED
    
-   EXPIRED
    





 |  | EventType |
| **CamelIgniteCacheName** (consumer) Constant: [`IGNITE_CACHE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_CACHE_NAME) | The name of the cache the consumer received the entry from. The producer does not read it: to choose the cache per message, use a dynamic endpoint such as toD or the Recipient List EIP. |  | String |
| **CamelIgniteCacheOldValue** (common) Constant: [`IGNITE_CACHE_OLD_VALUE`](https://javadoc.io/doc/org.apache.camel/camel-ignite/latest/org/apache/camel/component/ignite/IgniteConstants.html#IGNITE_CACHE_OLD_VALUE) | With this header, REPLACE replaces the value only when the current value of the key equals this one; without it, REPLACE replaces the value when the key exists. The consumer sets it to the value the entry had before the change (with oneExchangePerUpdate=true). |  | Object |

## Message Body

The message body at each side of the Ignite Cache component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unknown` | 
The new value of the cache entry that changed, with its key in the CamelIgniteCacheKey header, the old value in CamelIgniteCacheOldValue and the event type in CamelIgniteCacheEventType. With oneExchangePerUpdate=false a List of the CacheEntryEvents of Ignite per batch; with fireExistingQueryResults=true the entries the initial query finds come first, each with its value as the body and its key in the CamelIgniteCacheKey header.

-   With `oneExchangePerUpdate=false`: `list`
    





 |
| **Producer input** | `any` | PUT and REPLACE store the body as the value of the key in the CamelIgniteCacheKey header, a Map as well. A PUT of a Map without that header puts all its entries, unless treatCollectionsAsCacheObjects=true; no body fails. GET and REMOVE take the key from that header, or else from the body, where a Set is several keys. QUERY needs an Ignite Query in the body or the CamelIgniteCacheQuery header. SIZE, CLEAR and REBALANCE do not use the body. The operation is the operation option or the CamelIgniteCacheOperation header; with neither the producer fails. |
| **Producer output** | `unknown` | GET gives the cached value, or null when the key is not cached, and a Map of the keys and their values for a Set of keys. QUERY gives an Iterator of the entries found, closed when the exchange completes. SIZE gives the number of entries. The others leave the body.

-   With `operation=PUT`: `unchanged`
    
-   With `operation=REPLACE`: `unchanged`
    
-   With `operation=REMOVE`: `unchanged`
    
-   With `operation=CLEAR`: `unchanged`
    
-   With `operation=REBALANCE`: `unchanged`
    
-   With `operation=SIZE`: `value` (`java.lang.Integer`)
    
-   With `operation=QUERY`: `iterator`
    

Not known when `propagateIncomingBodyIfNoReturnValue` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).