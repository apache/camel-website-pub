# Kafka - Errors

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Kafka Component](../kafka-component.md)

What happens when a record fails in your route, and when Camel cannot read from Kafka.

## When the Route Fails

By default, a record that fails is written to the log and skipped. Use the error handler to try again, and the [Dead Letter Channel](../eips/dead-letter-channel.md) to keep the record in another topic. See the example in [When a Record Fails](../kafka-component.md#_when_a_record_fails).

A consumer thread routes the records of a poll one at a time, and waits for each exchange to complete. The redeliveries of the error handler (`maximumRedeliveries` and `redeliveryDelay`) run on that thread too, before the next record. Kafka expects the consumer to poll again within `maxPollIntervalMs` (5 minutes by default). Keep the time to route all the records of one poll below it, redeliveries included: a poll returns up to `maxPollRecords` (500 by default) records. Otherwise Kafka considers the consumer failed and rebalances the group, and the records whose offset was not committed are consumed again.

## Stop at the First Error

With `breakOnFirstError=true`, a record that fails is read again, and again, until it works. So no record is lost, and the order is kept. Use this when the reason is another system that is down for a while.

> **Warning**
> A record that can never work, such as one with broken JSON, stops its partition for ever. Combine it with a Dead Letter Channel for such errors: an exception that is handled does not count as an error here.

```properties
camel.component.kafka.break-on-first-error=true
camel.component.kafka.break-on-first-error-delay-ms=5000
```

You can also set both options on an endpoint. This is what happens:

1.  The consumer stops at the record that failed. It does not route the other records of this poll.
    
2.  It goes back to the last offset that was committed, and waits `breakOnFirstErrorDelayMs`, by default 1 second.
    
3.  It polls again. It is still in the group, so Kafka does not move any partition.
    

Which records are read again depends on who commits:

 
| Commits | What is read again |
| --- | --- |
| By Kafka (`autoCommitEnable=true`, the default), or by your route with `KafkaManualCommit` | All records after the last commit. Some of them had worked already |
| By Camel, with a synchronous or asynchronous [commit manager](kafka-commits.md) | Only the record that failed and the ones after it, as Camel commits the ones before |

So your route must accept that a record comes twice, such as with an [Idempotent Consumer](../eips/idempotentConsumer-eip.md).

-   A partition without any commit goes back to the first record of the poll. So `autoOffsetReset=latest` does not skip it. When the failed record is in a batch that began in an earlier poll, it goes back to the first record of this batch.
    
-   With `offsetRepository` or a resume strategy, the offset that is stored there is used.
    
-   If Camel cannot find the position, it connects again and starts from the committed offset, or else from `autoOffsetReset`.
    

## When Camel Cannot Read

Errors can also come before your route gets a record: the value cannot be deserialized, or Kafka does not let the consumer in. Camel tries again by itself when Kafka says that this can help. For all other errors, `pollOnError` says what to do:

 
| Value | What Camel does |
| --- | --- |
| `ERROR_HANDLER` | Gives the exception to the error handler of the route, and goes on with the next record. This is the default |
| `DISCARD` | Skips the record, and goes on |
| `RETRY` | Reads the same record again |
| `RECONNECT` | Makes a new connection, and reads the record again |
| `STOP` | Stops the consumer. Start the route again by hand |

**Kafka does not let the consumer in.** With `ERROR_HANDLER` and `RECONNECT`, the consumer stops after an authentication error, and with `ERROR_HANDLER` also after an authorization error, such as `TopicAuthorizationException`. Fix the reason, and start the route again. With `RETRY`, it tries until Kafka lets it in.

**A class cannot be loaded.** When a deserializer fails with a `java.lang.Error`, such as `NoClassDefFoundError`, `pollOnError` is not used. The consumer writes this to the log and stops, and its health check is `DOWN`. This is often a wrong version of a library.

### Your Own Strategy

To choose for each exception, write a class that implements `org.apache.camel.component.kafka.PollExceptionStrategy`, and set it on the component.

A single `PollExceptionStrategy` is shared by all consumer threads of an endpoint. If the strategy must be bound to its consumer thread, for example to drive a reconnect or to wrap one of the built-in strategies, configure a `org.apache.camel.component.kafka.PollExceptionStrategyFactory` with the `pollExceptionStrategyFactory` option instead. The factory is invoked each time a consumer thread creates its Kafka consumer, so each thread gets its own strategy. Use it when the endpoint runs more than one consumer thread (`consumersCount` > 1), or to decorate a built-in strategy by extending `org.apache.camel.component.kafka.consumer.errorhandler.DefaultPollExceptionStrategyFactory`.