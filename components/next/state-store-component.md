# State Store

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The State Store component provides a simple, unified key-value store API backed by the `KeyValueRepository` SPI from `camel-api`. It is useful for caching, session state, and scenarios where you need a simple object store (similar to MuleSoft’s Object Store).

By default, an in-memory backend is used (`MemoryKeyValueRepository` from `camel-support`), but you can plug in any `KeyValueRepository` implementation. The same `KeyValueRepository` can also be used as the backend for the Idempotent Consumer and Aggregator EIPs via the `KeyValueIdempotentRepository` and `KeyValueAggregationRepository` adapters.

-   **Category**: Cache
-   **Use it as**: Producer only (`to`)
-   **Status**: Preview, since Camel 4.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/state-store.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-state-store</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-state-store-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-state-store` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## When to use State Store vs individual components

Camel also provides dedicated components for [Infinispan](infinispan-component.md), [Redis](spring-redis-component.md), and [Caffeine](caffeine-cache-component.md). Use the dedicated component when you need the full feature set of a specific technology (e.g., Infinispan queries, Redis pub/sub, Caffeine statistics).

Use State Store when:

-   You need a **simple key-value API** and want to switch backends without changing route logic.
    
-   You are **migrating from MuleSoft** and want an Object Store equivalent.
    
-   You want **backend portability** — develop with in-memory, deploy with any `KeyValueRepository`.
    
-   Your use case is limited to **put, get, delete, contains, keys** operations.
    
-   You want a **single backend** to serve state store, idempotent consumer, and aggregation patterns.
    

## URI Format

```
state-store:storeName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (3) | [Message Body](#_generated_body)

Where `storeName` is a logical name for the store. Endpoints with the same `storeName` share the same backend instance within the same `CamelContext`.

## Operations

The operation to perform is set via the URI option `operation` or the header `CamelStateStoreOperation`.

   
| Operation | Description | Body (input) | Result (body output) |
| --- | --- | --- | --- |
| `put` | Store a value | The value to store | The previous value (or null) |
| `putIfAbsent` | Store only if key absent | The value to store | The existing value (or null if stored) |
| `get` | Retrieve a value | ignored | The stored value (or null) |
| `delete` | Remove a value | ignored | The removed value (or null) |
| `contains` | Check if key exists | ignored | Boolean |
| `keys` | List all keys | ignored | Set<String> |
| `size` | Count entries | ignored | Integer |
| `clear` | Remove all entries | ignored | null |

The key is specified via the header `CamelStateStoreKey` (required for `put`, `putIfAbsent`, `get`, `delete`, `contains`).

`put` and `putIfAbsent` store a `String`, a `byte[]` or a `null` body as it is, the only values the stores of Camel keep (a store outside the JVM keeps a `String` as its UTF-8 text, never with Java serialization). A body of another type, such as a `Map`, fails the exchange with an `IllegalArgumentException`: convert it first, for example with `convertBodyTo(String.class)` or `marshal().json()`. A stream, which can be read only once, is read fully into memory, even by a `putIfAbsent` that finds the key already set: an `InputStream`, or a stream cache of one, is stored as its bytes, so a `get` returns a `byte[]`, and a `Reader`, cached or not, as its text, a `String`, like a text body.

The charset of the stored bytes is not stored with them. A `convertBodyTo(String.class)` after a `get` decodes them in the charset of that exchange, UTF-8 by default, so use `convertBodyTo(String.class, "<charset>")` when the stored bytes are not UTF-8.

## TTL (Time-to-Live)

You can set a TTL (in milliseconds) for entries in two ways:

-   **Endpoint option**: applies to all `put`/`putIfAbsent` operations on that endpoint.
    
    ```
    state-store:myStore?operation=put&ttl=60000
    ```
    
-   **Per-message header**: the header `CamelStateStoreTtl` (Long) overrides the endpoint TTL for that message.
    
    ```java
    from("direct:store")
        .setHeader("CamelStateStoreKey", constant("myKey"))
        .setHeader("CamelStateStoreTtl", constant(30000L))
        .to("state-store:myStore?operation=put");
    ```
    

A TTL of `0` (default) means no expiry.

## Examples

### Java DSL

**Put and Get**

```java
from("direct:store")
    .setHeader("CamelStateStoreKey", constant("myKey"))
    .to("state-store:myStore?operation=put");

from("direct:retrieve")
    .setHeader("CamelStateStoreKey", constant("myKey"))
    .to("state-store:myStore?operation=get");
```

**Dynamic operation via header**

```java
from("direct:dynamic")
    .setHeader("CamelStateStoreOperation", constant("put"))
    .setHeader("CamelStateStoreKey", constant("myKey"))
    .to("state-store:myStore");
```

**Put if absent**

```java
from("direct:init")
    .setHeader("CamelStateStoreKey", constant("counter"))
    .to("state-store:myStore?operation=putIfAbsent");
```

### YAML DSL

```yaml
- route:
    from:
      uri: direct:store
      steps:
        - setHeader:
            name: CamelStateStoreKey
            expression:
              constant:
                expression: myKey
        - to:
            uri: state-store:myStore
            parameters:
              operation: put
```

## Backends

### Backend auto-discovery

If no `backend` option is specified on the endpoint, the component automatically looks up a `KeyValueRepository` bean from the Camel registry. If exactly one is found, it is used for all endpoints. If none is found, the default in-memory backend (`MemoryKeyValueRepository`) is used.

This means you can configure a backend once (via Java or properties) and all `state-store` endpoints will use it without needing `backend=#beanName` on each endpoint URI.

### Backend per store name

To give each store name its own backend, set the `backendFactory` component option to a `StateStoreBackendFactory`. A single bean of that type in the registry is autowired. The factory is called once per store name and takes precedence over the registry lookup above. The component starts and stops the backends it creates. If the factory returns `null`, the usual resolution applies.

```java
StateStoreComponent stateStore = context.getComponent("state-store", StateStoreComponent.class);
stateStore.setBackendFactory(storeName -> new MyKeyValueRepository(storeName));
```

An explicit `backend` option on the endpoint still takes precedence over the factory.

> **Note**
> Autowiring only applies when the registry holds exactly one `StateStoreBackendFactory`. With two or more, none is autowired: the component logs a WARN and falls back to the default resolution. Set `backendFactory` explicitly to choose one.

### In-Memory (default)

The default backend (`MemoryKeyValueRepository`) stores entries in a map. An expired entry is removed when its key is read, and from time to time when new entries with a TTL are stored. There is no background thread.

The number of entries has no limit, unless you make a bean of the backend and set its [`maximumSize`](eips/keyValueRepository.md#_memorykeyvaluerepository).

No additional dependency is needed beyond `camel-state-store`.

### Other backends

Camel provides `KeyValueRepository` implementations for JDBC, JPA, Cassandra, MongoDB, Kafka, Caffeine, Ehcache, JCache, Hazelcast, Redis, and Infinispan. Any of these can be used as the backend for the State Store component, the Idempotent Consumer, the Aggregator, and the Cache EIP.

See the KeyValueRepository section in the User Manual for the full list of available backends, configuration examples, and instructions for writing a custom backend.

## Namespace Isolation

When using a shared `KeyValueRepository` (such as a single bean auto-discovered from the registry or referenced via `backend=#shared`), `state-store` automatically isolates entries per store name under the prefix `statestore:<storeName>:`.

This ensures that:

-   Multiple state stores sharing the same backend do not collide on keys.
    
-   Calling `clear()`, `keys()`, or `size()` on one store is strictly scoped to that store’s entries.
    
-   State store operations cannot interfere with entries from other patterns sharing the repository.
    

To opt out of namespacing (for example, to read existing un-namespaced keys written in Camel 4.23 without key migration), set `namespaced=false` on the endpoint or component:

```
state-store:orders?namespaced=false
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The State Store endpoint is configured using URI syntax:

```
state-store:storeName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **storeName** (producer) | **Required** The name of the store. The endpoints with the same store name in one CamelContext share one backend, and the first of them that starts decides which backend it is and whether its keys are namespaced. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **namespaced** (producer) | Whether to prefix the keys with the store name in a backend set with the backend option or found in the registry, so that stores sharing one repository do not see each other’s keys. When false, keys, size and clear act on all the entries of the repository. An in-memory store and a backend from the backendFactory of the component are never prefixed. | true | boolean |
| **operation** (producer) | 
The operation to perform when the message has no CamelStateStoreOperation header. Without either, the producer fails. All operations except keys, size and clear need the key in the CamelStateStoreKey header.

Enum values:

-   put
    
-   putIfAbsent
    
-   get
    
-   delete
    
-   contains
    
-   keys
    
-   size
    
-   clear
    





 |  | StateStoreOperations |
| **ttl** (producer) | The time to live in milliseconds of the entries that put and putIfAbsent store. 0 or a negative value means that the entries do not expire. The CamelStateStoreTtl header overrides it per message. | 0 | long |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **backend** (advanced) | The KeyValueRepository that holds the entries. If not set, the backendFactory of the component creates one for the store name; without a factory, or when it returns null, the single KeyValueRepository in the registry is used, and with none or several of them, a new in-memory store. |  | KeyValueRepository |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.state-store.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **namespaced** (producer) | The default of the namespaced option of the endpoints: whether to prefix the keys with the store name in a backend set on the endpoint or found in the registry, so that stores sharing one repository do not see each other’s keys. | true | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **backendFactory** (advanced) | **Autowired** Creates a dedicated backend for each store name, for the endpoints that set no backend. It takes precedence over the KeyValueRepository found in the registry, which is used when the factory returns null. The component starts and stops the backends it creates, and does not prefix their keys. |  | StateStoreBackendFactory |

## Message Headers

The State Store component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelStateStoreOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-state-store/latest/org/apache/camel/component/statestore/StateStoreConstants.html#OPERATION) | 
The operation to perform, which overrides the operation option. A String value is matched to the operation name ignoring case.

Enum values:

-   put
    
-   putIfAbsent
    
-   get
    
-   delete
    
-   contains
    
-   keys
    
-   size
    
-   clear
    





 |  | StateStoreOperations |
| **CamelStateStoreKey** (producer) Constant: [`KEY`](https://javadoc.io/doc/org.apache.camel/camel-state-store/latest/org/apache/camel/component/statestore/StateStoreConstants.html#KEY) | The key of the entry. Required by put, putIfAbsent, get, delete and contains; keys, size and clear do not use it. |  | String |
| **CamelStateStoreTtl** (producer) Constant: [`TTL`](https://javadoc.io/doc/org.apache.camel/camel-state-store/latest/org/apache/camel/component/statestore/StateStoreConstants.html#TTL) | The time to live in milliseconds of the entry that put or putIfAbsent stores, which overrides the ttl option. 0 or a negative value means that the entry does not expire. |  | Long |

## Message Body

The message body at each side of the State Store component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The value to store for put and putIfAbsent, as it is, except a stream: an InputStream or the stream cache of Camel is read into memory and stored as its bytes, and a Reader as its text, a String. The other operations do not use the body. |
| **Producer output** | `unknown` | 
By the operation, which the CamelStateStoreOperation header can set: the stored value for get, the previous value for put, the value already there for putIfAbsent and the removed value for delete, each no body when there is none; a Boolean for contains, the Set of the keys for keys, the count for size and no body for clear. The value is the object the backend gives back: the in-memory one the object stored, another may give a copy; a stream was stored as a byte array, and a Reader as a String.

-   With `operation=contains`: `value` (`java.lang.Boolean`)
    
-   With `operation=keys`: `list` (`java.util.Set<java.lang.String>`)
    
-   With `operation=size`: `value` (`java.lang.Integer`)
    
-   With `operation=clear`: `null`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).