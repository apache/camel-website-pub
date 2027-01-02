# Kafka - Transactions

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Kafka Component](../kafka-component.md)

## Kafka Transaction

To send to Kafka in a transaction, add `transacted=true` or `transactionalId=<tx-id>` to the producer:

**Java**

```java
from("direct:transaction")
.to("kafka:my_topic?transacted=true");
```

**XML**

```xml
<route>
  <from uri="direct:transaction"/>
  <to uri="kafka:my_topic?transacted=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:transaction
      steps:
        - to:
            uri: kafka:my_topic
            parameters:
              transacted: true
```

Camel ends the transaction when the message has been routed:

-   It commits, when the routing worked.
    
-   It aborts, when the exchange ends with an exception or is marked as `RollbackOnly`.
    

To read from Kafka and write to Kafka, so that each record counts exactly once, see [Kafka exactly-once](#_kafka_exactly_once_read_process_write) below.

### The transactional ID

Kafka allows only one producer at a time for a transactional ID. When another producer uses the same `transaction.id`, the send fails with a `ProducerFencedException`.

 
| Option | The ID |
| --- | --- |
| `transacted=true` | Camel makes it from the endpoint ID and the route ID. It is the same in all replicas of your application. |
| `transactionalId` | The ID that you choose. Use a different one for each producer endpoint. When both options are set, this one is used. |
| `additionalProperties[transactional.id]` | The older way to set the ID. It still works. |

For exactly-once, you need your own ID, which must be:

-   unique for each producer instance, so also different in each replica of the application
    
-   the same again after a restart of this instance
    

### Together with a JTA transaction

You can use a Kafka transaction in a route with `transacted()` and `camel-jta`, for example with a database or a JMS broker that supports XA. At the end of the routing, both transactions commit, or both roll back.

> **Warning**
> This is not fully safe, as Kafka transactions do not support JTA/XA. Kafka can have committed already when the JTA transaction manager fails to commit, in its two-phase commit (2PC). The Kafka transaction can then not be rolled back, and the data in the two systems is not consistent.

## Kafka exactly-once (read-process-write)

A route can read from one topic and write to another one, and commit both together: the records that it wrote, and the offset of the record that it read. This is for routes from Kafka to Kafka, and you must turn it on.

![A route with exactlyOnce=true reads a record from topic in and writes to topic out. The Kafka transaction holds two things: write the record to topic out, and commit the offset of topic in. When all steps work, both are committed. When a step fails and no error handler handles it, the transaction is aborted, neither is committed, and the record is read again](../_images/kafka-transactions.svg)

Set `exactlyOnce=true` on both Kafka endpoints, and these options:

 
| Where | Options |
| --- | --- |
| The consumer of the route | `exactlyOnce=true`, `groupId`, `allowManualCommit=true`, `autoCommitEnable=false` and `breakOnFirstError=true` |
| The producer in the route | `exactlyOnce=true` and `transactionalId` (or `additionalProperties[transactional.id]`). `transacted=true` alone is not enough |
| Every consumer that reads the destination topic | `isolation.level=read_committed`. In Camel, this is the option `isolationLevel` |

```java
from("kafka:in?groupId=my-group&exactlyOnce=true&allowManualCommit=true&autoCommitEnable=false&breakOnFirstError=true")
    .to("kafka:out?exactlyOnce=true&transactionalId={{orders.kafka.transactional-id}}");
```

If another application writes the source topic in transactions, also set `isolation.level=read_committed` on the consumer of the route.

Each record has its own transaction:

-   When the route sends to Kafka, the producer commits the offset together with the records that it wrote.
    
-   When the route works and sends nothing to Kafka, for example because a filter drops the record, Camel commits the offset alone.
    
-   When the route fails and nothing handles this, the transaction is aborted. The consumer reads the record again from the last committed offset. This is why `breakOnFirstError=true` is required. For failures that are handled, see [When a record fails](#_when_a_record_fails).
    

> **Warning**
> Only Kafka is in the transaction. When the route also writes to a database or calls another system, this is not rolled back, and it can happen again when the record is read again.

### The transactional ID for exactly-once

Camel adds the route ID to the `transactionalId` that you set: `<base>-<routeId>`. So two routes that send to the same URI have different IDs.

-   Set a `routeId` on each route, so that it does not change.
    
-   Choose a `transactionalId` that is unique for this running instance of your application, and the same after a restart. The route ID does not make it different between replicas.
    
-   Steps that send to the same URI with the same resulting ID, such as two steps of one route, share one Kafka producer. A second Kafka producer with this ID would fence the first one.
    

### Requirements

The route does not start when the consumer has one of these:

 
| On the consumer | Why |
| --- | --- |
| No `groupId`, or a blank one | The offsets belong to a consumer group that stays the same. |
| `batching=true` | A batch can have records from before and after a rebalance. |
| `consumersCount` greater than 1 | Only one consumer is supported. |
| `seekTo`, or a `ResumeStrategy` | They can move the consumer past records that are not committed. |
| `offsetRepository` | The offsets are committed in Kafka. |
| Your own `KafkaManualCommitFactory` | Camel needs data from its own ones. The built-in synchronous and asynchronous factories both work. |

Also:

-   The consumer and the producer must use the **same Kafka cluster**. Offsets cannot be committed in another cluster.
    
-   The Kafka brokers must be version 2.5 or later.
    
-   Do not call `commit()` of the `CamelKafkaManualCommit` header. Camel commits the offset, and the header is only there because Camel needs the data of the record.
    
-   You can use `removeHeaders("*")` or replace the message. Camel keeps the offset outside the message.
    
-   When a rebalance happens before the commit, Kafka rejects the commit. This counts as a failure, and the record is read again.
    

### Send to several topics, and throughput

All Kafka sends of the route must be in one transaction, so they must use the same exactly-once producer. To write to several topics, use one Kafka endpoint, and set the header `CamelKafkaOverrideTopic` for each record. Do not use several Kafka endpoints.

A producer without `exactlyOnce=true` is rejected, also when it has transactions of its own. This is checked when a record comes to it, and not at startup. The transaction is then aborted and the record is read again, even if an error handler handles the exception. The only exception to this rule is an endpoint for failures, see [Send failed records to Kafka](#_send_failed_records_to_kafka).

An exactly-once producer can have only one transaction at a time. When a second message comes to it during a transaction, the send fails. So let only one message at a time go to a producer that is shared.

For more throughput, tune the options `batch.size` and `linger.ms` of the Kafka producer. Do not turn on `batching` on the consumer.

### Split and Multicast

Send to Kafka after the parts have been aggregated, and not from each part. In this example, the parts become a list. The route then sends each item of the list as one Kafka record, all in one transaction:

```java
from("kafka:in?groupId=orders&exactlyOnce=true&allowManualCommit=true&autoCommitEnable=false&breakOnFirstError=true")
    .split(body().tokenize(","), AggregationStrategies.groupedBody())
        .transform(body().append("!"))
    .end()
    .to("kafka:out?exactlyOnce=true&transactionalId=orders-out");
```

A part of a Splitter or a Wire Tap is a copy of the message, and cannot commit the offset. When each part sends to Kafka and the parts are not aggregated, the sends are rejected, and the record is read again.

### Other threads and Wire Tap

Do not put an asynchronous endpoint between the Kafka consumer and the exactly-once producer. These are `seda`, `vm`, `disruptor`, `disruptor-vm` and `reactive-streams`. Send to Kafka from the route that reads the record, or from a route that it calls with `direct`.

You can use an asynchronous endpoint or a Wire Tap for other work, such as a `seda` route that writes an audit log. Its routes must then not be able to reach Kafka:

 
| In the route | What happens when the target can reach Kafka |
| --- | --- |
| Asynchronous endpoint | If no exactly-once producer has started its transaction for the record before, Camel does not commit the offset, and reads the record again. This is also so when a copy of the message goes to the endpoint. |
| Wire Tap | The route does not start. A Wire Tap uses a copy of the message, which cannot be in the transaction. |

#### When a target counts as Kafka

Camel follows the `direct` and the asynchronous endpoints from route to route. For a Wire Tap, it also checks the routes that your route calls. When Camel cannot know where a message goes, it takes the target as one that can reach Kafka:

-   a Kamelet
    
-   a `direct` or asynchronous endpoint for which Camel finds no route
    
-   a route that has a `RecipientList`, `RoutingSlip`, `DynamicRouter` or `toD`
    
-   a Wire Tap with a dynamic URI
    

So a record that a filter drops is read again, and not committed, when it was given to such a target before.

In the route that reads from Kafka, you can use these dynamic EIPs. Camel looks at the endpoint that the message really goes to.

#### Cost for other routes

While an exactly-once consumer is running, Camel creates an event for each send to an endpoint, in all routes of the CamelContext. This takes a little time for each send, also in routes without Kafka. It ends when the last exactly-once consumer stops.

### When a record fails

What happens depends on who handles the failure. _Open_ means that the route has sent to Kafka before, so that there is a transaction.

  
| The failure | Transaction | What happens to the record |
| --- | --- | --- |
| Nothing handles it | Open or not | The output is aborted, and the offset is not committed. The record is read again. |
| A `deadLetterChannel` or `onException(...).handled(true)` handles it, and its steps work | Open | The output is aborted. Then Camel commits only the offset, in a new transaction. **The record is skipped.** |
| The same | Not open | Camel commits only the offset. **The record is skipped.** |
| A `doCatch` or `continued(true)` handles a failed send to Kafka | Open | The output is aborted, and the record is skipped, as above. |
| A `doCatch` or `continued(true)` handles another failure, such as one of a bean | Open or not | The route goes on as usual. At the end, the output and the offset are committed. |

### When a send to Kafka fails

Camel does not repeat a failed send in the same transaction, and also not in a new one. The output of the earlier steps would be lost, as Camel repeats only the step that failed. So `maximumRedeliveries` does not help here:

1.  The send fails.
    
2.  With redelivery, Camel calls the step again. The producer rejects this, without a new send to Kafka, and marks the exchange as rollback only. This ends the redeliveries, also with `maximumRedeliveries(2)`.
    
3.  The whole output transaction is aborted.
    
4.  When a `deadLetterChannel` or an `onException(...).handled(true)` handles the failure, it is called once, and the record is skipped. Otherwise the record is read again, and the route starts from the beginning with a new transaction.
    

Every later send with this producer in the same transaction is rejected too, for example a second send in a `loop` or in another `doTry` block.

### doTry and doCatch

Sends in a `doCatch` block, and after it, are normal sends of the route. They are in the same transaction, and use the same producer. They can also be the first ones of the transaction.

> **Warning**
> When a `doCatch` catches a send that failed or was rejected, the failure counts as handled, and **Camel skips the record**. This is so in the route of the send, and in a route that called it from a `doTry`, for example with `direct`.

To read the record again instead, throw the exception again in the `doCatch` block, or end the block with `rollback()`. Do not use `markRollbackOnly()` for this: after a rejected send, Camel cannot tell it apart, and skips the record.

### Send failed records to Kafka

The `deadLetterChannel`, and the steps of `onException` with `handled(true)` or `continued(true)`, may send to Kafka with a producer of their own. It can be exactly-once, or a producer without transactions:

  
| Transaction of the route | Exactly-once producer for failures | Producer without transactions |
| --- | --- | --- |
| Not open | One transaction has the failed record and the offset. | The offset is committed after the send has worked. |
| Open | The producer commits its own transaction. Then the offset is committed in another one. | The offset is committed in its own transaction, after the send has worked. |

-   **Use another `transactionalId` than the route.** With the same producer, the failed record would be in the transaction that is aborted. Camel rejects this, and the record is read again.
    
-   **When the send of the failed record fails, the record is always read again**, even if the error handler handles this exception too.
    
-   With `continued(true)`, the sends after the `onException` steps are normal sends of the route again.
    

#### Duplicates in the dead letter topic

When the failed record and the offset are not in one transaction, Camel can send the record and then fail to commit the offset. This can be because of a rebalance, a broker failure or a crash. The record is then read again, and the error handler may run again.

If duplicates are a problem, let the consumer of the dead letter topic find them by a key, such as with an [Idempotent Consumer](../eips/idempotentConsumer-eip.md).

#### Settings of the Dead Letter Channel

Set `deadLetterHandleNewException=false`. By default, the Dead Letter Channel also handles a failure of its own endpoint. When this endpoint is not Kafka, such as a JMS queue, **the record is then lost**. See [Dead Letter Channel](../eips/dead-letter-channel.md).

The producer of the dead letter URI does not belong to a route. So Camel does not add a route ID to its `transactionalId`. All steps of a route, and all routes with the same error handler, share one Kafka producer for it, which can have only one transaction at a time. When several routes run at the same time, give each route a dead letter URI with its own `transactionalId`.