# Hazelcast PN Counter

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The [Hazelcast](http://www.hazelcast.com/) PN Counter component is one of Camel Hazelcast Components which allows you to access a Hazelcast PN Counter (CRDT counter). A PN Counter is a Conflict-free Replicated Data Type (CRDT) that provides a distributed counter with eventual consistency guarantees.

It replaces most of the hazelcast-atomicvalue component, which Camel no longer has: get, increment, decrement, getAndAdd and destroy, but not the compare method.

-   **Category**: Cache, Clustering
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.19
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/hazelcast.md), [Quarkus](../../camel-quarkus/next/reference/extensions/hazelcast.md) (JVM and native)
-   **Run it locally**: `camel infra run hazelcast` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-hazelcast</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-hazelcast-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-hazelcast</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-hazelcast` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (6) | [Component Options](#_generated_component) (4) | [Message Headers](#_generated_headers) (1) | [Message Body](#_generated_body)

## PN Counter producer - to("hazelcast-pncounter:foo")

The operations for this producer are:

-   get
    
-   increment (+1)
    
-   decrement (-1)
    
-   getAndAdd
    
-   destroy
    

> **Note**
> PNCounter is a CRDT (Conflict-free Replicated Data Type) that provides eventual consistency. Operations are local and fast but do not support strong consistency operations like `compareAndSet` or `set`.

### Example for **increment**:

**Java**

```java
from("direct:increment")
    .setHeader("CamelHazelcastOperationType", constant("increment"))
    .to("hazelcast-pncounter:foo");
```

**XML**

```xml
<route>
    <from uri="direct:increment"/>
    <setHeader name="CamelHazelcastOperationType">
        <constant>increment</constant>
    </setHeader>
    <to uri="hazelcast-pncounter:foo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:increment
      steps:
        - setHeader:
            name: CamelHazelcastOperationType
            expression:
              constant:
                expression: increment
        - to:
            uri: hazelcast-pncounter:foo
```

The actual value (after increment) will be provided inside the message body.

### Example for **decrement**:

**Java**

```java
from("direct:decrement")
    .setHeader("CamelHazelcastOperationType", constant("decrement"))
    .to("hazelcast-pncounter:foo");
```

**XML**

```xml
<route>
    <from uri="direct:decrement"/>
    <setHeader name="CamelHazelcastOperationType">
        <constant>decrement</constant>
    </setHeader>
    <to uri="hazelcast-pncounter:foo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:decrement
      steps:
        - setHeader:
            name: CamelHazelcastOperationType
            expression:
              constant:
                expression: decrement
        - to:
            uri: hazelcast-pncounter:foo
```

The actual value (after decrement) will be provided inside the message body.

### Example for **get**:

**Java**

```java
from("direct:get")
    .setHeader("CamelHazelcastOperationType", constant("get"))
    .to("hazelcast-pncounter:foo");
```

**XML**

```xml
<route>
    <from uri="direct:get"/>
    <setHeader name="CamelHazelcastOperationType">
        <constant>get</constant>
    </setHeader>
    <to uri="hazelcast-pncounter:foo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:get
      steps:
        - setHeader:
            name: CamelHazelcastOperationType
            expression:
              constant:
                expression: get
        - to:
            uri: hazelcast-pncounter:foo
```

You can get the counter value with `long body = template.requestBody("direct:get", null, Long.class);`.

### Example for **getAndAdd**:

**Java**

```java
from("direct:getAndAdd")
    .setHeader("CamelHazelcastOperationType", constant("getAndAdd"))
    .to("hazelcast-pncounter:foo");
```

**XML**

```xml
<route>
    <from uri="direct:getAndAdd"/>
    <setHeader name="CamelHazelcastOperationType">
        <constant>getAndAdd</constant>
    </setHeader>
    <to uri="hazelcast-pncounter:foo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getAndAdd
      steps:
        - setHeader:
            name: CamelHazelcastOperationType
            expression:
              constant:
                expression: getAndAdd
        - to:
            uri: hazelcast-pncounter:foo
```

Provide the delta value in the message body (e.g., 5 to add 5 to the counter): `long previousValue = template.requestBody("direct:getAndAdd", 5L, Long.class);`

The previous value (before the add) will be returned in the message body. Without a numeric body the producer fails.

### Example for **destroy**:

**Java**

```java
from("direct:destroy")
    .setHeader("CamelHazelcastOperationType", constant("destroy"))
    .to("hazelcast-pncounter:foo");
```

**XML**

```xml
<route>
    <from uri="direct:destroy"/>
    <setHeader name="CamelHazelcastOperationType">
        <constant>destroy</constant>
    </setHeader>
    <to uri="hazelcast-pncounter:foo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:destroy
      steps:
        - setHeader:
            name: CamelHazelcastOperationType
            expression:
              constant:
                expression: destroy
        - to:
            uri: hazelcast-pncounter:foo
```

Destroys the PN Counter instance: `template.sendBody("direct:destroy", null);`

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Hazelcast PN Counter endpoint is configured using URI syntax:

```
hazelcast-pncounter:cacheName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cacheName** (producer) | **Required** The name of the Hazelcast data structure: the map, multimap, replicated map, list, set, queue, topic, ringbuffer or PN counter, or the queue of hazelcast-seda. hazelcast-instance does not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **defaultOperation** (producer) | 
The operation to perform when the message has no CamelHazelcastOperationType header. Each data structure supports only some of the operations, and another one fails. hazelcast-queue uses add and hazelcast-topic publish when it is not set, and the producers of the other data structures fail without an operation. hazelcast-seda and hazelcast-instance do not use it.

Enum values:

-   put
    
-   delete
    
-   get
    
-   update
    
-   query
    
-   getAll
    
-   clear
    
-   putIfAbsent
    
-   addAll
    
-   removeAll
    
-   retainAll
    
-   evict
    
-   evictAll
    
-   valueCount
    
-   containsKey
    
-   containsValue
    
-   getKeys
    
-   removeValue
    
-   increment
    
-   decrement
    
-   setValue
    
-   destroy
    
-   compareAndSet
    
-   getAndAdd
    
-   add
    
-   offer
    
-   peek
    
-   poll
    
-   remainingCapacity
    
-   drainTo
    
-   removeIf
    
-   take
    
-   publish
    
-   readOnceHead
    
-   readOnceTail
    
-   capacity
    





 |  | HazelcastOperation |
| **hazelcastConfigUri** (producer) | The location of a Hazelcast XML configuration file (a client configuration when hazelcastMode is client), from which Camel starts a Hazelcast instance for the endpoint. A member configuration that sets an instance name reuses the running member of that name. The file is on the classpath by default; use the file: prefix for a file. Used only when neither hazelcastInstance nor hazelcastInstanceName gives an instance, and when hazelcastConfig is not set. |  | String |
| **hazelcastInstance** (producer) | The Hazelcast instance to use. It takes precedence over hazelcastInstanceName, hazelcastConfig, hazelcastConfigUri and the hazelcastInstance option of the component. Camel does not shut it down. |  | HazelcastInstance |
| **hazelcastInstanceName** (producer) | The name of a Hazelcast instance that is already running in this JVM: a member, or a client when hazelcastMode is client. It takes precedence over hazelcastConfig and hazelcastConfigUri. When no instance has this name, Camel starts one from hazelcastConfig or hazelcastConfigUri, and the endpoint fails when neither is set. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.hazelcast-pncounter.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **hazelcastInstance** (advanced) | The Hazelcast instance that the endpoints of this component use when they set none of hazelcastInstance, hazelcastInstanceName, hazelcastConfig and hazelcastConfigUri. Without it, Camel starts a Hazelcast instance for each such endpoint, with the configuration that Hazelcast finds itself (a hazelcast.xml file, or hazelcast-client.xml in client mode, or else the Hazelcast defaults), and shuts it down when the component stops. |  | HazelcastInstance |
| **hazelcastMode** (advanced) | Whether the endpoints start or look up a Hazelcast member (node) or a Hazelcast client (client): in client mode hazelcastInstanceName names a client, and hazelcastConfigUri and hazelcastConfig give a client configuration. Any value other than node means client. | node | String |

## Message Headers

The Hazelcast PN Counter component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelHazelcastOperationType** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-hazelcast/latest/org/apache/camel/component/hazelcast/HazelcastConstants.html#OPERATION) | The operation to perform, such as put or get, by its name or as a HazelcastOperation: it overrides the defaultOperation option. The producer removes the header afterwards. |  | String |

## Message Body

The message body at each side of the Hazelcast PN Counter component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | Not used, except by getAndAdd, which adds the body, a number or the text of one, to the counter: no body fails. |
| **Producer output** | `value` (`java.lang.Long`) | 
The value of the counter as a Long: after the change for increment and decrement, before it for getAndAdd, and the current value for get; destroy keeps the body. The operation comes from the CamelHazelcastOperationType header, or else the defaultOperation option: without either the producer fails.

-   With `defaultOperation=destroy`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).