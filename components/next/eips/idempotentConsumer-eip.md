# Idempotent Consumer

The [Idempotent Consumer](http://www.enterpriseintegrationpatterns.com/IdempotentReceiver.html) from the [EIP patterns](enterprise-integration-patterns.md) is used to filter out duplicate messages.

The Idempotent Consumer essentially acts like a [Message Filter](filter-eip.md) to filter out duplicates.

Camel will add the message id eagerly to the repository to detect duplication also for [Exchange](../../../manual/exchange.md)'s' currently in progress. On completion Camel will remove the message id from the repository if the [Exchange](../../../manual/exchange.md) failed, otherwise it stays there. An Exchange marked with `markRollbackOnly()` or `markRollbackOnlyLast()` counts as failed too, even without an exception. Set `removeOnFailure=false` to keep the message id of a failed Exchange.

The message id of a failed Exchange is removed when the Exchange is done (unless `completionEager` is `true`). If the error handler of a calling route redelivers an Exchange that failed inside the idempotent consumer, the redelivered Exchange is processed again: it is not a duplicate of itself. This happens when a route calls a sub route with `to("direct:sub")` and the sub route uses `noErrorHandler` (to retry the entire sub route), or when the exception escapes a `doTry` block of the sub route. The same holds when a `doCatch` of the calling route sends the failed Exchange to the sub route again. An Exchange that failed after the idempotent consumer does not run the idempotent consumer again on the redelivery, and with `removeOnFailure=false` the redelivery is a duplicate.

## Options

The Idempotent Consumer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression to compute the unique message ID used for duplicate detection. Messages with the same ID are treated as duplicates and skipped. |  | ExpressionDefinition |
| **idempotentRepository** | **Required** Sets the reference name of the message id repository to use for storing processed message ids to detect duplicates. |  | IdempotentRepository |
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

## Idempotent Consumer implementations

The idempotent consumer provides a pluggable repository which you can implement your own `org.apache.camel.spi.IdempotentRepository`.

Camel provides the following Idempotent Consumer implementations:

-   FileIdempotentRepository from `camel-support` JAR
    
-   MemoryIdempotentRepository from `camel-support` JAR
    
-   [CaffeineIdempotentRepository](../caffeine-cache-component.md)
    
-   [CassandraIdempotentRepository](../cql-component.md) [NamedCassandraIdempotentRepository](../cql-component.md)
    
-   [EHCacheIdempotentRepository](../ehcache-component.md)
    
-   [HazelcastIdempotentRepository](../hazelcast-summary.md)
    
-   [InfinispanIdempotentRepository](../infinispan-component.md) [InfinispanEmbeddedIdempotentRepository](../infinispan-component.md) [InfinispanRemoteIdempotentRepository](../infinispan-component.md)
    
-   [JCacheIdempotentRepository](../jcache-component.md)
    
-   [JpaMessageIdRepository](../jpa-component.md)
    
-   [KafkaIdempotentRepository](../kafka-component.md)
    
-   [MongoDbIdempotentRepository](../mongodb-component.md)
    
-   [SpringRedisIdempotentRepository](../spring-redis-component.md) [SpringRedisStringIdempotentRepository](../spring-redis-component.md)
    
-   [SpringCacheIdempotentRepository](../../../manual/spring.md)
    
-   [JdbcMessageIdRepository](../sql-component.md) [JdbcOrphanLockAwareIdempotentRepository](../sql-component.md)
    

### Several consumers and clusters

The idempotent consumer calls `add` on the repository, and only the caller that added the key processes the message. Whether this holds across JVMs depends on the repository:

-   `MemoryIdempotentRepository`, `FileIdempotentRepository` and `CaffeineIdempotentRepository` add atomically only within one JVM. Several applications do not share them.
    
-   `JdbcMessageIdRepository` adds the key in a transaction, and the primary key of the table rejects a second insert of the same key. Keep the primary key on `processorName` and `messageId` when you create the table yourself.
    
-   `HazelcastIdempotentRepository`, `InfinispanRemoteIdempotentRepository`, `SpringRedisIdempotentRepository` and `SpringRedisStringIdempotentRepository` add the key atomically in the shared store.
    
-   `KafkaIdempotentRepository` is eventually consistent. Two applications can both accept the same key before they see each other’s add, see [Kafka](../kafka-component.md).
    

### When the application crashes

With the default `eager=true`, the key is added before the message is processed. When the application crashes in between, a repository that survives a restart, such as a file or a database, still has the key. If the source delivers the message again, it is then skipped as a duplicate, although it was never processed. To avoid that:

-   add the key in the same database transaction as the work, with a `JdbcMessageIdRepository` in a `transacted` route, or
    
-   set `eager=false`, which adds the key when the message is done. A crash just before that repeats the message, and two messages with the same key that are in progress at the same time are both processed, or
    
-   use the `JdbcOrphanLockAwareIdempotentRepository`, see [SQL](../sql-component.md).
    

See [Delivery Guarantees](../../../manual/delivery-guarantees.md) for an example with a queue, a database and Kafka.

### Managing the repository

The `IdempotentRepository` API has `remove(key)` to forget one key, so a message with that key is processed again. `clear()` forgets all the keys.

To reject a message only while another message with the same key is in progress, remove the key as the last step inside the idempotent consumer, for example `.bean(repo, "remove(${header.itemId})")`. A failed exchange already removes its key (`removeOnFailure=true`). This works with the default `eager=true` and a repository whose `confirm` does nothing, such as `MemoryIdempotentRepository` and `JdbcMessageIdRepository`.

With [JMX](../../../manual/jmx.md) enabled, each idempotent consumer is a managed processor with:

-   the `DuplicateMessageCount` attribute: the number of duplicate messages it has detected
    
-   the `resetDuplicateMessageCount` operation, which sets this count back to 0
    
-   the `clear` operation, which clears the repository
    

## Example

The idempotent consumer needs an expression that gives the id of each message, and a repository that remembers the ids it has seen. In the example below the id is the `messageId` header, and the repository is a `MemoryIdempotentRepository`, which keeps the last 1000 ids in memory. A message with an id that is already in the repository is skipped, so it does not reach `mock:result`.

In XML and YAML the repository is a bean, and the idempotent consumer refers to it by name.

**Java**

```java
from("direct:start")
    .idempotentConsumer(header("messageId"), MemoryIdempotentRepository.memoryIdempotentRepository())
        .to("mock:result");
```

**XML**

```xml
<bean name="myRepo" type="org.apache.camel.support.processor.idempotent.MemoryIdempotentRepository"/>

<route>
    <from uri="direct:start"/>
    <idempotentConsumer idempotentRepository="myRepo">
        <header>messageId</header>
        <to uri="mock:result"/>
    </idempotentConsumer>
</route>
```

**YAML**

```yaml
- beans:
    - name: myRepo
      type: org.apache.camel.support.processor.idempotent.MemoryIdempotentRepository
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

The memory repository forgets the ids when the application stops. To keep them, use `FileIdempotentRepository` or one of the repositories listed above. `FileIdempotentRepository` keeps the ids in a file, which you name with its `fileName` property, such as when you declare the repository as a bean in YAML. The [File](../file-component.md#_using_a_file_based_idempotent_repository) component has an example.

### Handling the duplicates in the route

By default, a duplicate is skipped. When `skipDuplicate` is `false`, a duplicate goes through the idempotent consumer too, and the exchange property `CamelDuplicateMessage` is `true`. The route can then decide what to do with it, for example log it:

**Java**

```java
from("direct:start")
    .idempotentConsumer(header("messageId"), MemoryIdempotentRepository.memoryIdempotentRepository())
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
<bean name="myRepo" type="org.apache.camel.support.processor.idempotent.MemoryIdempotentRepository"/>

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
```

**YAML**

```yaml
- beans:
    - name: myRepo
      type: org.apache.camel.support.processor.idempotent.MemoryIdempotentRepository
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