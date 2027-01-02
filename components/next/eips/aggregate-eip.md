# Aggregate

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Collects messages that belong together, and sends them on as one message. Use it to write 500 rows to a database at once, to wait for the order and its payment, or to send one e-mail for all the alerts of an hour.

![Three messages with an inventory item each go through an aggregator, and come out as one inventory order](_images/eip/Aggregator.gif)

It is the [Aggregator](https://www.enterpriseintegrationpatterns.com/patterns/messaging/Aggregator.html) from the [EIP patterns](enterprise-integration-patterns.md). You always answer three questions:

  
| Question | Set | Such as |
| --- | --- | --- |
| Which messages belong together? | `correlationExpression` | The header `orderId`. Use `constant(true)` to put all the messages into one group. |
| How do they become one message? | `aggregationStrategy` | A list of the bodies. See [Aggregation Strategies](aggregation-strategy.md). |
| When is a group complete? | One or more completions | After 10 messages, or after 5 seconds without a new one. See [When Is a Group Complete?](#_completion) |
> **Tip**
> To take one message apart and join its parts again, use the [Split](split-eip.md) EIP alone. It knows when all the parts are done. See [Aggregate After a Split](#_split_then_aggregate).

## Example

Each message is one line of an order. The route collects the lines of each order in a list, and sends the list on when it has 10 lines, or when there is no new line for 5 seconds:

**Java**

```java
from("direct:lines")
    .aggregate(header("orderId"), new GroupedBodyAggregationStrategy())
        .completionSize(10)
        .completionTimeout(5000)
        .to("direct:order")
    .end()
    .log("Got a line of order ${header.orderId}");
```

**XML**

```xml
<camel>

  <bean name="toList"
        type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>

  <route>
    <from uri="direct:lines"/>
    <aggregate aggregationStrategy="toList"
               completionSize="10" completionTimeout="5s">
      <correlationExpression>
        <header>orderId</header>
      </correlationExpression>
      <to uri="direct:order"/>
    </aggregate>
    <log message="Got a line of order ${header.orderId}"/>
  </route>

</camel>
```

**YAML**

```yaml
- beans:
    - name: toList
      type: org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy
- route:
    from:
      uri: direct:lines
      steps:
        - aggregate:
            aggregationStrategy: toList
            completionSize: 10
            completionTimeout: 5s
            correlationExpression:
              header:
                expression: orderId
            steps:
              - to:
                  uri: direct:order
        - log:
            message: "Got a line of order ${header.orderId}"
```

-   `direct:order` is called once for each group, with the list as the body. The headers are those of the first message.
    
-   The log is called once for each line that comes in, right away. So put everything that needs the complete order **into** the Aggregate. In Java, this is before `end()`.
    

## When Is a Group Complete?

Set at least one completion, or the route does not start. You can use many together, and the first one that is true completes the group:

![Timeline of five messages. completionSize 3 sends messages 1 to 3 after the third one, and 4 and 5 wait. completionTimeout and completionInterval send them later. With size and timeout together, 1 to 3 are sent after the third one, and 4 and 5 after the timeout](_images/eip/aggregate-completion.svg)

 
| Option | The group is complete |
| --- | --- |
| `completionSize` | When it has this number of messages. Add a timeout, or the last messages wait for ever. |
| `completionTimeout` | When there is no new message for the group for this time |
| `completionInterval` | Every time this time has passed, for all the groups. Not together with `completionTimeout`. |
| `completionPredicate` | When the condition is true, see [Completing With a Condition](#_completing_with_a_condition) |
| `completionFromBatchConsumer` | When all the files, rows or mails of one poll are in it, see [Batch Consumer](../../../manual/batch-consumer.md). Set `eagerCheckCompletion` too. |
| `completionOnNewCorrelationGroup` | When a message for another group arrives. For sorted data only. The last group needs another completion, such as a timeout. |
| `forceCompletionOnStop` | When the application or the route stops, see [Stopping the Application](#_stopping_the_application) |

Camel looks for groups with a timeout once per second, so they can be up to one second late. For short timeouts, set `completionTimeoutCheckerInterval` to a smaller value, such as `100` milliseconds.

In the aggregated message, the exchange property `CamelAggregatedCompletedBy` says why the group was complete: `size`, `timeout`, `interval`, `predicate`, `consumer`, `strategy` or `force`. `CamelAggregatedSize` is the number of messages.

### Completing With a Condition

With `eagerCheckCompletion`, the condition looks at the message that comes in. Here, the last line of an order has the header `last`:

**Java**

```java
from("direct:lines")
    .aggregate(header("orderId"), new GroupedBodyAggregationStrategy())
        .completionPredicate(simple("${header.last} == true"))
        .eagerCheckCompletion()
        .completionTimeout(60000)
        .to("direct:order");
```

**XML**

```xml
<camel>

  <bean name="toList"
        type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>

  <route>
    <from uri="direct:lines"/>
    <aggregate aggregationStrategy="toList"
               eagerCheckCompletion="true" completionTimeout="1m">
      <correlationExpression>
        <header>orderId</header>
      </correlationExpression>
      <completionPredicate>
        <simple>${header.last} == true</simple>
      </completionPredicate>
      <to uri="direct:order"/>
    </aggregate>
  </route>

</camel>
```

**YAML**

```yaml
- beans:
    - name: toList
      type: org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy
- route:
    from:
      uri: direct:lines
      steps:
        - aggregate:
            aggregationStrategy: toList
            eagerCheckCompletion: true
            completionTimeout: 1m
            correlationExpression:
              header:
                expression: orderId
            completionPredicate:
              simple:
                expression: "${header.last} == true"
            steps:
              - to:
                  uri: direct:order
```

Without `eagerCheckCompletion`, the condition looks at the aggregated message so far. With a strategy that keeps the first message, such as `GroupedBodyAggregationStrategy`, these are the headers of the **first** line.

> **Warning**
> The strategies that make a list or join text only set the body when the group is complete. In a condition, `${body}` is still the body of the first message, so `${body.size}` fails. For the number of messages, use `${exchangeProperty.CamelAggregatedSize}`.

### Completing By Hand

Send a message with one of these exchange properties (or headers), set to `true`, to the Aggregate to complete all its groups:

 
| Property | The message itself |
| --- | --- |
| `CamelAggregationCompleteAllGroups` | Is only a signal, and is not added to a group |
| `CamelAggregationCompleteAllGroupsInclusive` | Is added to its group first |

In Java, an `AggregateController` can also complete a single group:

_Java-only: a controller for an Aggregate_

```java
AggregateController controller = new DefaultAggregateController();

from("direct:lines")
    .aggregate(header("orderId"), new GroupedBodyAggregationStrategy())
        .completionSize(10)
        .aggregateController(controller)
        .to("direct:order");
```

`controller.forceCompletionOfGroup("123")` completes one group, and `forceCompletionOfAllGroups()` all of them. In XML and YAML, set `aggregateController` to the name of a bean. The same operations are in [JMX](../../../manual/jmx.md), on the MBean of the Aggregate.

## Messages From Several Sources

An Aggregate is a step of one route. To join messages from two queues, let the route of each queue send to the same [Direct](../direct-component.md) endpoint. This example joins each order with its payment. When one of the two never arrives, the other one goes on alone after 30 seconds:

**Java**

```java
from("jms:queue:orders")
    .to("direct:combine");

from("jms:queue:payments")
    .to("direct:combine");

from("direct:combine")
    .aggregate(header("orderId"), new GroupedBodyAggregationStrategy())
        .completionSize(2)
        .completionTimeout(30000)
        .to("direct:orderAndPayment");
```

**XML**

```xml
<camel>

  <bean name="toList"
        type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>

  <route>
    <from uri="jms:queue:orders"/>
    <to uri="direct:combine"/>
  </route>

  <route>
    <from uri="jms:queue:payments"/>
    <to uri="direct:combine"/>
  </route>

  <route>
    <from uri="direct:combine"/>
    <aggregate aggregationStrategy="toList"
               completionSize="2" completionTimeout="30s">
      <correlationExpression>
        <header>orderId</header>
      </correlationExpression>
      <to uri="direct:orderAndPayment"/>
    </aggregate>
  </route>

</camel>
```

**YAML**

```yaml
- beans:
    - name: toList
      type: org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy
- route:
    from:
      uri: jms:queue:orders
      steps:
        - to:
            uri: direct:combine
- route:
    from:
      uri: jms:queue:payments
      steps:
        - to:
            uri: direct:combine
- route:
    from:
      uri: direct:combine
      steps:
        - aggregate:
            aggregationStrategy: toList
            completionSize: 2
            completionTimeout: 30s
            correlationExpression:
              header:
                expression: orderId
            steps:
              - to:
                  uri: direct:orderAndPayment
```

How these routes are connected, drawn by Camel:

![Diagram: the routes from the queues orders and payments both send to a third route, from direct:combine, which aggregates](_images/eip/route-aggregate.png)

The two can arrive in any order. When the next steps must know which one is which, use your own [strategy](aggregation-strategy.md#_as_a_java_class), or look at the headers with `GroupedMessageAggregationStrategy`.

## What Happens to the Incoming Message

The Aggregate puts a copy of each message into its group. For the message that came in, the work is then done:

 
|  | What it means |
| --- | --- |
| The consumer | Commits at the end of the route, also when the group is not complete yet: the file is moved, and the message is deleted from the queue. |
| The reply | Is the message that came in, and not the aggregated one. To answer a web service with the joined result, use [Split](split-eip.md) or [Multicast](multicast-eip.md). |
| Errors in the group | Go to the error handler of the route. The senders of the messages do not get them. |
| Errors in the strategy, or in the correlation expression | Go back to the sender of this message. The group stays as it is. With `ignoreInvalidCorrelationKeys`, a message without a key is ignored instead. |
> **Important**
> By default, the groups are only in memory. When the application crashes, their messages are lost, as the queue has already deleted them. Use a [repository](#_aggregate_with_persistent_repository). To process many messages of a JMS queue in one transaction, use the [batch consumer of SJMS2](../sjms2-component.md#_batch_consuming) instead.

## Keeping the Groups

Set `aggregationRepository` to a bean that stores the groups outside of the memory of the application:

  
| Repository | Groups are in | Sends a failed group again |
| --- | --- | --- |
| `JdbcAggregationRepository` and three more, see [SQL](../others/sql-aggregation-repository.md) | A database | Yes |
| `CassandraAggregationRepository`, see [CQL](../cql-component.md) | Cassandra | Yes |
| `RedisAggregationRepository`, see [Redis](../others/redis.md) | Redis | Yes |
| `InfinispanRemoteAggregationRepository`, see [Infinispan](../infinispan-component.md) | Infinispan | Yes |
| `HazelcastAggregationRepository`, see [Hazelcast](../hazelcast-summary.md) | The memory of a cluster | Yes |
| `EhcacheAggregationRepository`, see [Ehcache](../ehcache-component.md) | Memory, or a disk | Yes |
| `JCacheAggregationRepository`, see [JCache](../jcache-component.md) | Depends on the cache that you use | No |
| `KeyValueAggregationRepository`, see [Key-Value Repository](../../../manual/key-value-repository.md) | Any key-value store of Camel, as JSON | Yes |

With the ones that say _yes_, Camel stores a complete group until the steps in the Aggregate are done. When they fail, or the application crashes, it sends the group again. So the steps can get a group twice.

> **Important**
> Most of them store the messages with Java serialization. A body that is not `Serializable` is left out, with only a warning in the log. Convert streams and other such bodies before the Aggregate, for example to a `String`.

## Stopping the Application

By default, groups that are not complete are lost when the application stops, as with a crash. With `forceCompletionOnStop`, Camel completes all groups at the stop, and sends them. `completeAllOnStop` does the same, and also waits for the groups of messages that were still on their way.

With a repository that keeps the groups, you do not need this: they go on after the next start.

## Threads

Adding a message and sending a group on are two separate jobs:

  
|  | Adding a message to its group | Sending a complete group |
| --- | --- | --- |
| Runs on | The thread of the message | Another thread, named _Aggregator_ |
| By default | One message at a time, for all groups together | One group after the other |
| To do more at a time | `optimisticLocking` | `parallelProcessing`, with up to 10 groups at a time, or your own `executorService` |

So a slow step in the Aggregate does not stop the messages that come in. Up to 1,000 complete groups wait for their turn. When there are more, the thread of the incoming message must do the work itself, which slows down the sender. To change these numbers, see [Threading Model](../../../manual/threading-model.md).

But a slow _strategy_ stops all others, as only one message is added at a time. With `optimisticLocking`, messages of different groups are added at the same time. The strategy must then be safe for many threads, and the repository must support it: the default one does, and so do JDBC, Redis, Hazelcast and JCache. On the last three, also set `optimistic` to `true`. When two messages change the same group, the second one tries again, see `optimisticLockRetryPolicy`.

With an instance of `SynchronousExecutorService` as the `executorService`, there is no other thread: the message that completes the group also runs the steps in the Aggregate. Errors still do not reach its sender.

## Aggregate After a Split

Most of the time, you do not need an Aggregate here:

-   To join the parts of a message again, use the [aggregation strategy of the Split](split-eip.md#_split_and_aggregate_example).
    
-   To make bigger parts, such as 100 lines each, use the [`group` option of the Split](split-eip.md#_chunking_with_group).
    

A separate Aggregate is useful when the parts of one message go to different groups. It does not know how many parts there are. So complete the groups with a timeout, or with the exchange property `CamelSplitComplete`, which is `true` for the last part. This example collects the lines of each file:

**Java**

```java
from("file:inbox")
    .split(body().tokenize("\n"))
        .to("direct:line");

from("direct:line")
    .aggregate(header("CamelFileName"), new GroupedBodyAggregationStrategy())
        .completionPredicate(exchangeProperty("CamelSplitComplete"))
        .eagerCheckCompletion()
        .completionTimeout(60000)
        .to("direct:file");
```

**XML**

```xml
<camel>

  <bean name="toList"
        type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>

  <route>
    <from uri="file:inbox"/>
    <split>
      <tokenize token="\n"/>
      <to uri="direct:line"/>
    </split>
  </route>

  <route>
    <from uri="direct:line"/>
    <aggregate aggregationStrategy="toList"
               eagerCheckCompletion="true" completionTimeout="1m">
      <correlationExpression>
        <header>CamelFileName</header>
      </correlationExpression>
      <completionPredicate>
        <exchangeProperty>CamelSplitComplete</exchangeProperty>
      </completionPredicate>
      <to uri="direct:file"/>
    </aggregate>
  </route>

</camel>
```

**YAML**

```yaml
- beans:
    - name: toList
      type: org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy
- route:
    from:
      uri: file:inbox
      steps:
        - split:
            expression:
              tokenize:
                token: "\n"
            steps:
              - to:
                  uri: direct:line
- route:
    from:
      uri: direct:line
      steps:
        - aggregate:
            aggregationStrategy: toList
            eagerCheckCompletion: true
            completionTimeout: 1m
            correlationExpression:
              header:
                expression: CamelFileName
            completionPredicate:
              exchangeProperty:
                expression: CamelSplitComplete
            steps:
              - to:
                  uri: direct:file
```

-   The last part must arrive last. With `parallelProcessing` of the Split, or an asynchronous endpoint between the two, it can overtake others. Use only the timeout then.
    
-   When the parts of a file go to many groups, `CamelSplitComplete` completes only the group of the last part. To complete all of them, set the exchange property `CamelAggregationCompleteAllGroupsInclusive` to the value of `CamelSplitComplete` before the Aggregate. This also completes the groups of other files, so use it when there is only one file at a time.
    

## Options

The Aggregate eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **correlationExpression** | **Required** The expression used to calculate the correlation key to use for aggregation. Exchanges with the same correlation key are aggregated together. If the correlation key cannot be evaluated an Exception is thrown. |  | ExpressionSubElementDefinition |
| **completionPredicate** | A predicate to indicate when an aggregated exchange is complete. If not specified and the AggregationStrategy implements Predicate, it will be used as the completionPredicate. |  | ExpressionSubElementDefinition |
| **completionTimeoutExpression** | Time in millis that an aggregated exchange should be inactive before it is complete (timeout), evaluated as an expression allowing dynamic timeout values. |  | ExpressionSubElementDefinition |
| **completionSizeExpression** | Number of messages aggregated before the aggregation is complete, evaluated as an expression allowing dynamic size values. |  | ExpressionSubElementDefinition |
| **optimisticLockRetryPolicy** | Configures retry settings when using optimistic locking. |  | OptimisticLockRetryPolicyDefinition |
| **parallelProcessing** | When completed exchanges are sent out of the aggregator, this option indicates whether Camel should use a thread pool with multiple threads for concurrency. | false | Boolean |
| **optimisticLocking** | Turns on optimistic locking, which requires the aggregation repository to implement OptimisticLockingAggregationRepository. | false | Boolean |
| **optimisticLockingSyncRetry** | When optimistic locking is enabled, retries happen synchronously in the same thread instead of being scheduled on a background thread. This preserves transaction context for repositories that require single-thread transactional guarantees. Only takes effect when optimisticLocking is enabled. | false | Boolean |
| **executorService** | Reference to a custom thread pool to use for parallel processing and sending out aggregated exchanges. |  | ExecutorService |
| **timeoutCheckerExecutorService** | Reference to a custom thread pool for the background completion timeout checker. |  | ScheduledExecutorService |
| **aggregateController** | Reference to an AggregateController to allow external sources to control this aggregator. |  | AggregateController |
| **aggregationRepository** | Reference to the AggregationRepository to use. By default uses MemoryAggregationRepository. |  | AggregationRepository |
| **aggregationStrategy** | **Required** The AggregationStrategy to use. Required. Merges each incoming exchange with the existing already merged exchanges. At first call the oldExchange parameter is null. |  | AggregationStrategy |
| **aggregationStrategyMethodName** | The method name to use when using a POJO as the AggregationStrategy. |  | String |
| **aggregationStrategyMethodAllowNull** | If true then null is used as the oldExchange at the very first aggregation, when using POJOs as the AggregationStrategy. | false | Boolean |
| **completionSize** | Number of messages aggregated before the aggregation is complete. Can also be set as an expression via completionSizeExpression. |  | Integer |
| **completionInterval** | A repeating period by which the aggregator will complete all current aggregated exchanges. Cannot be used together with completionTimeout. |  | String |
| **completionTimeout** | Time that an aggregated exchange should be inactive before it is complete (timeout). Cannot be used together with completionInterval. The timeout is an approximation, and there is no guarantee that it triggers exactly after the timeout value. |  | String |
| **completionTimeoutCheckerInterval** | Interval in millis for the background task that checks for completion timeouts. Default is 1000 (1 second). | 1000 | String |
| **completionFromBatchConsumer** | Enables batch completion mode where aggregation completes based on the total number of exchanges reported by a batch consumer. Cannot be used together with discardOnAggregationFailure. Enable eagerCheckCompletion as well, so the batch completion is detected on each incoming exchange. | false | Boolean |
| **completionOnNewCorrelationGroup** | Enables completion on all previous groups when a new incoming correlation group starts. Only one correlation group can be in progress at a time. | false | Boolean |
| **eagerCheckCompletion** | If enabled then the completion predicate evaluates against the incoming exchange. Otherwise it evaluates against the aggregated exchange. | false | Boolean |
| **ignoreInvalidCorrelationKeys** | If enabled then a correlation key that cannot be evaluated is logged and ignored, instead of throwing an exception. | false | Boolean |
| **closeCorrelationKeyOnCompletion** | Closes a correlation key when it is complete. Late arriving exchanges with a closed correlation key will throw a ClosedCorrelationKeyException. The value is the maximum cache size of closed keys. Use 0 for unbounded. |  | Integer |
| **discardOnCompletionTimeout** | If enabled then the aggregated message is discarded (dropped) on completion timeout instead of being sent out of the aggregator. | false | Boolean |
| **discardOnAggregationFailure** | If enabled then the partly aggregated message is discarded when aggregation failed (an exception was thrown from AggregationStrategy). Cannot be used together with completionFromBatchConsumer. | false | Boolean |
| **forceCompletionOnStop** | If enabled then all current aggregated exchanges are completed when the context is stopped. | false | Boolean |
| **completeAllOnStop** | If enabled then waits to complete all current and partial (pending) aggregated exchanges when the context is stopped, ensuring the aggregation repository is empty before shutdown. | false | Boolean |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Aggregate EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | The message goes on with its body as it was; the aggregated message goes through the steps. |
| **Steps** | `unknown` | The aggregated message, as the aggregationStrategy makes it. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Aggregate eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAggregatedSize** | Number of exchanges that was grouped together. |  | int |
| **CamelAggregatedTimeout** | The time in millis this group will timeout. |  | long |
| **CamelAggregatedCompletedBy** | Enum that tell how this group was completed. |  | String |
| **CamelAggregatedCorrelationKey** | The correlation key for this aggregation group. |  | String |
| **CamelAggregationCompleteCurrentGroup** | Input property. Set to true to force completing the current group. This allows to overrule any existing completion predicates, sizes, timeouts etc, and complete the group. |  | boolean |
| **CamelAggregationCompleteAllGroups** | Input property. Set to true to force completing all the groups (excluding this message). This allows to overrule any existing completion predicates, sizes, timeouts etc, and complete the group. This message is considered a signal message only, the message headers/contents will not be processed otherwise. Instead use CamelAggregationCompleteAllGroupsInclusive if this message should be included in the aggregator. |  | boolean |
| **CamelAggregationCompleteAllGroupsInclusive** | Input property. Set to true to force completing all the groups (including this message). This allows to overrule any existing completion predicates, sizes, timeouts etc, and complete the group. |  | boolean |

## See Also

-   [Aggregation Strategies](aggregation-strategy.md): the ready ones, your own as a bean or a Java class, and strategies that decide when a group is complete
    
-   [Split](split-eip.md), [Multicast](multicast-eip.md) and [Scatter-Gather](scatter-gather.md), which join answers by themselves
    
-   [Resequence](resequence-eip.md), to sort messages without joining them
    
-   [Delivery Guarantees](../../../manual/delivery-guarantees.md)