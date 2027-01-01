# Idempotent Consumer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

An Idempotent Consumer processes each message only once. It takes an id from the message and remembers it. When a message with the same id comes again, the steps in its block do not run.

Duplicates are normal in messaging: a sender tries again after a timeout, or a broker delivers a message again after a restart. When a second payment or a second mail is a problem, use an Idempotent Consumer. It is the [Idempotent Receiver](https://www.enterpriseintegrationpatterns.com/patterns/messaging/IdempotentReceiver.html) from the [EIP patterns](enterprise-integration-patterns.md).

## Example

The id is the header `messageId`, and the ids are kept in memory. A message with an id that Camel has seen before does not reach `mock:result`:

**Java**

```java
from("direct:start")
    .idempotentConsumer(header("messageId"), new KeyValueIdempotentRepository())
        .to("mock:result")
    .end()
    .log("Done: ${header.messageId}");
```

**XML**

```xml
<camel>
    <bean name="myRepo" type="org.apache.camel.support.KeyValueIdempotentRepository"/>

    <route>
        <from uri="direct:start"/>
        <idempotentConsumer idempotentRepository="myRepo">
            <header>messageId</header>
            <to uri="mock:result"/>
        </idempotentConsumer>
        <log message="Done: ${header.messageId}"/>
    </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: myRepo
      type: org.apache.camel.support.KeyValueIdempotentRepository

- route:
    from:
      uri: direct:start
      steps:
        - idempotentConsumer:
            expression:
              header:
                expression: messageId
            idempotentRepository: myRepo
            steps:
              - to:
                  uri: mock:result
        - log:
            message: "Done: ${header.messageId}"
```

Only the steps in the block are skipped. The steps after it, here the `log`, run for a duplicate too.

## Choosing the id

The id can come from any [expression](../../../manual/expression.md). Take something that the sender sets once for each order, payment or event, such as an order number. To combine values, use the [Simple](../languages/simple-language.md) language, for example `${header.customer}-${header.orderNo}`.

 
| The message has | What happens |
| --- | --- |
| No id | The message fails with a `NoMessageIdException`. |
| An empty text as id | This is an id like any other. The first of these messages is processed, and **all others are skipped**. Check the id before, for example with a [Filter](filter-eip.md) or [Validate](validate-eip.md). |
| The id of the broker, such as `JMSMessageID` | This finds a message that the broker delivers again. It does not find a message that the sender sends twice, as the broker gives each of them a new id. |

## Where the ids are kept

The ids are in a _repository_. Its class decides whether the ids survive a restart, and whether several instances of the application can share them:

  
| Repository | Several applications | Ids that are too old |
| --- | --- | --- |
| `KeyValueIdempotentRepository`, without a store | No, only in memory | **Never removed**, unless you set a [limit](#_a_limit_for_the_ids) |
| `KeyValueIdempotentRepository`, with a [key-value store](keyValueRepository.md) | Yes, when the store is shared and atomic | Option `ttl`, or a limit of the store |
| `FileIdempotentRepository` | No | The oldest are removed when the file is larger than 32 MB |
| [`JdbcMessageIdRepository`](../others/sql-idempotent-repository.md) | Yes, with the primary key on `processorName` and `messageId` | Delete old rows of the table yourself |
| [`JpaMessageIdRepository`](../jpa-component.md) | Yes | Delete old rows of the table yourself |
| [`MongoDbIdempotentRepository`](../mongodb-component.md) | Yes | Delete old documents yourself |
| [`CassandraIdempotentRepository`, `NamedCassandraIdempotentRepository`](../cql-component.md) | Yes | Option `ttl`, in seconds |
| [`SpringRedisStringIdempotentRepository`](../spring-redis-component.md) | Yes | Option `expiry`, in seconds |
| [`SpringRedisIdempotentRepository`](../spring-redis-component.md) | Yes | Never removed |
| [`InfinispanRemoteIdempotentRepository`](../infinispan-component.md), [`HazelcastIdempotentRepository`](../hazelcast-summary.md) | Yes | As the cache or map is configured |
| [`KafkaIdempotentRepository`](../kafka-component.md) | Not strictly: two applications can accept the same id at the same moment | As the topic is configured |
| [`CaffeineIdempotentRepository`](../caffeine-cache-component.md), [`EhcacheIdempotentRepository`](../ehcache-component.md) | No | As the cache is configured |
| [`InfinispanEmbeddedIdempotentRepository`](../infinispan-embedded-component.md), [`JCacheIdempotentRepository`](../jcache-component.md), [`SpringCacheIdempotentRepository`](../../../manual/spring.md) | When the cache behind it is shared | As the cache is configured |

You can write your own, too: implement `org.apache.camel.spi.IdempotentRepository`.

> **Note**
> `MemoryIdempotentRepository`, which you find in many older examples, is deprecated since Camel 4.23. It kept only the last 1000 ids, and its successor keeps all ids unless you set a [limit](#_a_limit_for_the_ids).

> **Warning**
> Give each Idempotent Consumer a repository of its own. When two of them use the same one, the first adds the id, and the second then takes the message for a duplicate and skips it. To share a repository or a key-value store, make the ids different, for example `orders-${header.messageId}`.

### A limit for the ids

A `KeyValueIdempotentRepository` keeps the id of every message, in memory until the application stops. For an application that runs for a long time, set a limit. There are two, and you can use both:

-   `ttl` is how long an id is kept, such as `24h`, counted from the first message with this id. It works with every [key-value store](keyValueRepository.md), also with Redis or a database.
    
-   `maximumSize` is how many ids a `MemoryKeyValueRepository` keeps. When there are more, those that were added first are removed.
    

**Java**

```java
MemoryKeyValueRepository store = new MemoryKeyValueRepository();
store.setMaximumSize(100_000);

KeyValueIdempotentRepository myRepo = new KeyValueIdempotentRepository(store);
myRepo.setTtl(Duration.ofHours(24));

from("direct:start")
    .idempotentConsumer(header("messageId"), myRepo)
        .to("mock:result")
    .end();
```

**XML**

```xml
<camel>
    <bean name="idStore" type="org.apache.camel.support.MemoryKeyValueRepository">
        <properties>
            <property key="maximumSize" value="100000"/>
        </properties>
    </bean>
    <bean name="myRepo" type="org.apache.camel.support.KeyValueIdempotentRepository">
        <properties>
            <property key="repository" value="#bean:idStore"/>
            <property key="ttl" value="24h"/>
        </properties>
    </bean>

    <route>
        <from uri="direct:start"/>
        <idempotentConsumer idempotentRepository="myRepo">
            <header>messageId</header>
            <to uri="mock:result"/>
        </idempotentConsumer>
    </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: idStore
      type: org.apache.camel.support.MemoryKeyValueRepository
      properties:
        maximumSize: 100000
    - name: myRepo
      type: org.apache.camel.support.KeyValueIdempotentRepository
      properties:
        repository: "#bean:idStore"
        ttl: 24h

- route:
    from:
      uri: direct:start
      steps:
        - idempotentConsumer:
            expression:
              header:
                expression: messageId
            idempotentRepository: myRepo
            steps:
              - to:
                  uri: mock:result
```

An id that was removed is new again: a late duplicate is processed a second time. So choose a `ttl` that is longer than the time in which duplicates can arrive, and longer than it takes to process a message. Choose a `maximumSize` that is larger than the number of messages in this time.

> **Warning**
> Other EIPs can use the same store without being told to. When `idStore` is the only key-value store in the [Registry](../../../manual/registry.md), each [Aggregate](aggregate-eip.md) and [Cache](cache-eip.md) without a repository of its own uses it, too. Then new ids push out the messages of a group that is not complete, and **these messages are lost**. So give such an Aggregate its own `aggregationRepository`.

Both options are new in Camel 4.25. Before, use a [Caffeine](keyValueRepository.md#_caffeinekeyvaluerepository) store with its `maximumSize`.

### Ids that survive a restart

With a `FileIdempotentRepository`, one application keeps its ids in a file:

**Java**

```java
IdempotentRepository repo = FileIdempotentRepository
    .fileIdempotentRepository(new File("data/ids.dat"));

from("direct:start")
    .idempotentConsumer(header("messageId"), repo)
        .to("mock:result")
    .end();
```

**XML**

```xml
<camel>
    <bean name="myRepo" type="org.apache.camel.support.processor.idempotent.FileIdempotentRepository">
        <properties>
            <property key="fileName" value="data/ids.dat"/>
        </properties>
    </bean>

    <route>
        <from uri="direct:start"/>
        <idempotentConsumer idempotentRepository="myRepo">
            <header>messageId</header>
            <to uri="mock:result"/>
        </idempotentConsumer>
    </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: myRepo
      type: org.apache.camel.support.processor.idempotent.FileIdempotentRepository
      properties:
        fileName: data/ids.dat

- route:
    from:
      uri: direct:start
      steps:
        - idempotentConsumer:
            expression:
              header:
                expression: messageId
            idempotentRepository: myRepo
            steps:
              - to:
                  uri: mock:result
```

The file consumer has an idempotent repository of its own, see [File](../file-component.md#_using_a_file_based_idempotent_repository).

## When a message fails

A message that failed must get another chance. So Camel removes the id when the message fails, and the next message with this id is processed:

![By default, the id is added before the steps in the block, and removed at the end of the route when the message failed. With completionEager, this is decided right after the block. With eager set to false, the id is only added at the end of the route, when nothing failed](_images/eip/idempotent-consumer-id.svg)

 
| What happened | The next message with the same id |
| --- | --- |
| A step in the block failed, or a step after the block | Is processed |
| The same, and `onException` has `handled(true)`, or the message went to a dead letter channel | Is processed |
| The same, and `onException` has `continued(true)` | **Is skipped**. The message counts as successful |
| The route called `markRollbackOnly()` or `markRollbackOnlyLast()` | Is processed |
| A step after the block failed, with `completionEager=true` | Is skipped. Only the steps in the block count |
| Something failed, with `removeOnFailure=false` | Is skipped |

The id is removed when the message is done. When a calling route [tries the whole called route again](../../../manual/error-handler.md#_error_handling_across_routes), the message goes through the same Idempotent Consumer a second time, and is processed: it is not a duplicate of itself. With `removeOnFailure=false`, it is.

## Two equal messages at the same time

By default (`eager=true`), Camel adds the id before the steps run. When the same message comes again while the first is in progress, it is skipped. When the first then fails, the second is already gone, so the sender must send it again.

With `eager=false`, Camel only looks for the id at the start, and adds it when the message is done. Two equal messages at the same time are then **both** processed.

## When the application crashes

With the default `eager=true`, the key is added before the message is processed. When the application crashes in between, a repository that survives a restart, such as a file or a database, still has the key. If the source delivers the message again, it is then skipped as a duplicate, although it was never processed. To avoid that:

-   add the key in the same database transaction as the work, with a `JdbcMessageIdRepository` in a `transacted` route, or
    
-   set `eager=false`, which adds the key when the message is done. A crash just before that repeats the message, and two messages with the same key that are in progress at the same time are both processed, or
    
-   use the `JdbcOrphanLockAwareIdempotentRepository`, see [SQL](../others/sql-idempotent-repository.md#_when_an_application_crashes).
    

See [Delivery Guarantees](../../../manual/delivery-guarantees.md) for an example with a queue, a database and Kafka.

## Handling the duplicates in the route

To do something with a duplicate, such as to log it or to send the old answer again, set `skipDuplicate` to `false`. The duplicate then goes through the block, too, and has the exchange property `CamelDuplicateMessage` with the value `true`:

**Java**

```java
from("direct:start")
    .idempotentConsumer(header("messageId"), new KeyValueIdempotentRepository())
        .skipDuplicate(false)
        .choice()
            .when(simple("${exchangeProperty.CamelDuplicateMessage} == true"))
                .log("Message ${header.messageId} is a duplicate")
            .otherwise()
                .to("mock:result")
        .end()
    .end();
```

**XML**

```xml
<camel>
  <bean name="myRepo" type="org.apache.camel.support.KeyValueIdempotentRepository"/>
  <route>
      <from uri="direct:start"/>
      <idempotentConsumer idempotentRepository="myRepo" skipDuplicate="false">
          <header>messageId</header>
          <choice>
              <when>
                  <simple>${exchangeProperty.CamelDuplicateMessage} == true</simple>
                  <log message="Message ${header.messageId} is a duplicate"/>
              </when>
              <otherwise>
                  <to uri="mock:result"/>
              </otherwise>
          </choice>
      </idempotentConsumer>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: myRepo
      type: org.apache.camel.support.KeyValueIdempotentRepository
- route:
    from:
      uri: direct:start
      steps:
        - idempotentConsumer:
            expression:
              header:
                expression: messageId
            idempotentRepository: myRepo
            skipDuplicate: false
            steps:
              - choice:
                  when:
                    - expression:
                        simple:
                          expression: "${exchangeProperty.CamelDuplicateMessage} == true"
                      steps:
                        - log:
                            message: "Message ${header.messageId} is a duplicate"
                  otherwise:
                    steps:
                      - to:
                          uri: mock:result
```

The route above, drawn by Camel:

![Diagram: from direct:start to an idempotent consumer on the header messageId, with a choice in it: a duplicate is logged, and otherwise the message goes to mock:result](_images/eip/route-idempotentConsumer.png)

## Managing the repository

The `IdempotentRepository` API has `remove(key)` to forget one key, so a message with that key is processed again. `clear()` forgets all the keys.

To reject a message only while another message with the same key is in progress, remove the key as the last step inside the idempotent consumer, for example `.bean(repo, "remove(${header.itemId})")`. A failed exchange already removes its key (`removeOnFailure=true`). This works with the default `eager=true` and a repository whose `confirm` does nothing, such as `KeyValueIdempotentRepository` and `JdbcMessageIdRepository`.

With [JMX](../../../manual/jmx.md) enabled, each idempotent consumer is a managed processor with:

-   the `DuplicateMessageCount` attribute: the number of duplicate messages it has detected
    
-   the `resetDuplicateMessageCount` operation, which sets this count back to 0
    
-   the `clear` operation, which clears the repository
    

## Options

The Idempotent Consumer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression to compute the unique message ID used for duplicate detection. Messages with the same ID are treated as duplicates and skipped. |  | ExpressionDefinition |
| **idempotentRepository** | Sets the reference name of the message id repository to use for storing processed message ids to detect duplicates. When not set, a single KeyValueRepository in the registry is used. |  | IdempotentRepository |
| **eager** | Sets whether to eagerly add the key to the idempotent repository or wait until the exchange is complete. Eager is default enabled. | true | Boolean |
| **completionEager** | Sets whether to complete the idempotent consumer eager or when the exchange is done. If eager, then what happens to the exchange after the idempotent consumer block does not affect the state; otherwise a later failure rolls back the state. | false | Boolean |
| **skipDuplicate** | Sets whether to skip duplicates or not. The default behavior is to skip duplicates. A duplicate message has the exchange property CamelDuplicateMessage set to true. | true | Boolean |
| **removeOnFailure** | Sets whether to remove or keep the key on failure. The default behavior is to remove the key on failure. | true | Boolean |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Idempotent Consumer EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What its steps end with; the body as it was for a duplicate message. |
| **Steps** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Idempotent Consumer eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDuplicateMessage** | Whether this exchange is a duplicate detected by the Idempotent Consumer EIP. |  | boolean |