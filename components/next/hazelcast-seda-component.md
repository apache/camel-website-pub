# Hazelcast SEDA

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The [Hazelcast](http://www.hazelcast.com/) SEDA component is one of Camel Hazelcast Components which allows you to access Hazelcast BlockingQueue. SEDA component differs from the rest components provided. It implements a work-queue in order to support asynchronous SEDA architectures, similar to the core "SEDA" component.

-   **Category**: Cache, Clustering
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 2.7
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

Jump to: [Endpoint Options](#_generated_endpoint) (14) | [Component Options](#_generated_component) (5) | [Message Body](#_generated_body)

## SEDA producer – to(“hazelcast-seda:foo”)

The SEDA producer provides no operations. You only send data to the specified queue.

**Java**

```java
from("direct:foo")
    .to("hazelcast-seda:foo");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="hazelcast-seda:foo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:foo
      steps:
        - to:
            uri: hazelcast-seda:foo
```

## SEDA consumer – from(“hazelcast-seda:foo”)

The SEDA consumer provides no operations. You only retrieve data from the specified queue.

**Java**

```java
from("hazelcast-seda:foo")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="hazelcast-seda:foo"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: hazelcast-seda:foo
      steps:
        - to:
            uri: mock:result
```

## Transferring the whole exchange

By default only the message body goes on the queue. With `transferExchange=true` the producer puts the whole exchange on the queue: the body, and the headers and exchange properties whose values are text, numbers, booleans or dates. A consumer with `transferExchange=true` restores them. A consumer without the option takes only the body of such an exchange: set `transferExchange=true` on both endpoints to keep the headers and exchange properties.

```yaml
- route:
    from:
      uri: direct:foo
      steps:
        - to:
            uri: hazelcast-seda:foo
            parameters:
              transferExchange: true
- route:
    from:
      uri: hazelcast-seda:foo
      parameters:
        transferExchange: true
      steps:
        - to:
            uri: mock:result
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Hazelcast SEDA endpoint is configured using URI syntax:

```
hazelcast-seda:cacheName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **cacheName** (common) | **Required** The name of the Hazelcast data structure: the map, multimap, replicated map, list, set, queue, topic, ringbuffer or PN counter, or the queue of hazelcast-seda. hazelcast-instance does not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **defaultOperation** (common) | 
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
| **hazelcastConfigUri** (common) | The location of a Hazelcast XML configuration file (a client configuration when hazelcastMode is client), from which Camel starts a Hazelcast instance for the endpoint. A member configuration that sets an instance name reuses the running member of that name. The file is on the classpath by default; use the file: prefix for a file. Used only when neither hazelcastInstance nor hazelcastInstanceName gives an instance, and when hazelcastConfig is not set. |  | String |
| **hazelcastInstance** (common) | The Hazelcast instance to use. It takes precedence over hazelcastInstanceName, hazelcastConfig, hazelcastConfigUri and the hazelcastInstance option of the component. Camel does not shut it down. |  | HazelcastInstance |
| **hazelcastInstanceName** (common) | The name of a Hazelcast instance that is already running in this JVM: a member, or a client when hazelcastMode is client. It takes precedence over hazelcastConfig and hazelcastConfigUri. When no instance has this name, Camel starts one from hazelcastConfig or hazelcastConfigUri, and the endpoint fails when neither is set. |  | String |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **concurrentConsumers** (seda) | The number of consumer threads that poll the Hazelcast queue concurrently. | 1 | int |
| **onErrorDelay** (seda) | Milliseconds before the consumer continues polling after an error has occurred, or after a transacted consumer rolled back the transaction of a failed exchange (the message is then on the queue again). | 1000 | int |
| **pollTimeout** (seda) | Milliseconds that a poll of the consumer waits for a message, at most 1000: a longer value has the effect of 1000. When it times out, the consumer checks whether it is still running and polls again, so a lower value lets it stop sooner. The value must be greater than 0. | 1000 | int |
| **transacted** (seda) | If set to true then the consumer runs in transaction mode, where the messages in the seda queue will only be removed if the transaction commits, which happens when the processing is complete. A Hazelcast transaction belongs to the thread that began it, so each consumer thread waits for its exchange to complete, also when the route continues on another thread, before it takes the next message. The exchange must complete within the Hazelcast transaction timeout (2 minutes by default): when it takes longer, the commit fails, the transaction is rolled back and the message is consumed again. | false | boolean |
| **transferExchange** (seda) | If set to true, the whole Exchange is transferred. Headers or a body that are not serializable are skipped. Set it on both the producer and the consumer: the producer puts the whole Exchange on the queue, and the consumer restores its headers and exchange properties. A consumer without it takes only the body. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.hazelcast-seda.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **hazelcastInstance** (advanced) | The Hazelcast instance that the endpoints of this component use when they set none of hazelcastInstance, hazelcastInstanceName, hazelcastConfig and hazelcastConfigUri. Without it, Camel starts a Hazelcast instance for each such endpoint, with the configuration that Hazelcast finds itself (a hazelcast.xml file, or hazelcast-client.xml in client mode, or else the Hazelcast defaults), and shuts it down when the component stops. |  | HazelcastInstance |
| **hazelcastMode** (advanced) | Whether the endpoints start or look up a Hazelcast member (node) or a Hazelcast client (client): in client mode hazelcastInstanceName names a client, and hazelcastConfigUri and hazelcastConfig give a client configuration. Any value other than node means client. | node | String |

## Message Body

The message body at each side of the Hazelcast SEDA component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text`, `bytes`, `file`, `value`, `map`, `list` or `pojo` | The body the producer put on the Hazelcast queue, as Hazelcast deserializes it: a body that is not Serializable, such as a stream, arrives as bytes. With transferExchange=true on both the producer and the consumer the headers and exchange properties come along: a consumer without it takes only the body. |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `value`, `map`, `list` or `pojo` | A Serializable body goes on the queue as is, and another one converted to bytes, so a stream works, but a POJO that does not convert to bytes fails, as does no body. |
| **Producer output** | `unchanged` | The producer puts the message on the queue and does not wait for the consumer, also for a message that expects a reply (InOut). |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).