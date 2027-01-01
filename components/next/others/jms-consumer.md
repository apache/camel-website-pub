# JMS - Consumers and Transactions

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to JMS Component](../jms-component.md)

What happens to a message that you receive, how to process several at a time, and how not to miss one.

## When a Message Leaves the Queue

  
| Option | The message leaves the queue | When your route fails |
| --- | --- | --- |
| None, the same as `acknowledgementModeName=AUTO_ACKNOWLEDGE` | Before your route begins | The message is lost |
| `transacted=true` | When your route is done | The message goes back to the queue. What your route sent with JMS is undone |
| `acknowledgementModeName=CLIENT_ACKNOWLEDGE` | When your route is done | The message goes back to the queue. What your route sent with JMS stays sent, so it is sent again with each attempt |
| `acknowledgementModeName=DUPS_OK_ACKNOWLEDGE` | Some time later, for many messages at once | The message is lost. When your application crashes, you can get a message twice |

For messages that matter, use `transacted=true`.

A route fails when an exception is left at the end. When your error handler has handled it, the message is done, and leaves the queue.

Be careful with two options: with `asyncConsumer=true` or `consumerType=Simple`, a message can leave the queue before your route is done, also with `CLIENT_ACKNOWLEDGE`.

## Transactions

Set `transacted=true`, nothing else:

**Java**

```java
from("jms:queue:orders?transacted=true")
    .to("bean:warehouse?method=reserve")
    .to("jms:queue:reserved");
```

**XML**

```xml
<route>
  <from uri="jms:queue:orders?transacted=true"/>
  <to uri="bean:warehouse?method=reserve"/>
  <to uri="jms:queue:reserved"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders
      parameters:
        transacted: true
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: reserve
        - to:
            uri: jms:queue:reserved
```

-   **The messages that you send** are in the same transaction when `to` uses the same connection factory and user as `from`. This is so when both are of the same component. An endpoint with its own `connectionFactory` or `username` sends at once.
    
-   **A database** is not part of it. So after a crash, a message can come again though the database has its changes. Use an [Idempotent Consumer](../eips/idempotentConsumer-eip.md), or one transaction for both, see [Transactional Client](../eips/transactional-client.md).
    
-   **A request with a reply** does not work in the transaction. The request would leave only when your route is done, so the step waits for a reply that cannot come, and times out. Give this endpoint a connection factory of its own, such as `jms:queue:stock?connectionFactory=#artemisCF`, and the request is sent at once.
    

### Faster Transactions

With `transacted=true`, Camel makes a new JMS consumer for each message. It is faster to keep it:

```text
jms:queue:orders?transacted=true&lazyCreateTransactionManager=false
    &cacheLevelName=CACHE_CONSUMER
```

Then the JMS session does the transaction, without a transaction manager of Spring. Do not use this with XA transactions.

## Attempts

The broker counts the attempts, and not Camel. By default, Artemis tries 10 times at once, and then moves the message to the queue `DLQ`. Set a delay in its `broker.xml`:

```xml
<address-setting match="orders">
  <dead-letter-address>DLQ</dead-letter-address>
  <redelivery-delay>5000</redelivery-delay>
  <max-delivery-attempts>5</max-delivery-attempts>
</address-setting>
```

The header `JMSXDeliveryCount` tells you which attempt this is, from 1.

## A Dead Letter Queue of Your Own

To keep failed messages with the reason, handle the exception and send the message to a queue yourself:

**Java**

```java
onException(Exception.class)
    .handled(true).useOriginalMessage()
    .setHeader("reason", simple("${exception.message}"))
    .to("jms:queue:orders.failed");

from("jms:queue:orders?transacted=true")
    .to("bean:warehouse?method=reserve");
```

**XML**

```xml
<route>
  <from uri="jms:queue:orders?transacted=true"/>
  <onException useOriginalMessage="true">
    <exception>java.lang.Exception</exception>
    <handled><constant>true</constant></handled>
    <setHeader name="reason">
      <simple>${exception.message}</simple>
    </setHeader>
    <to uri="jms:queue:orders.failed"/>
  </onException>
  <to uri="bean:warehouse?method=reserve"/>
</route>
```

**YAML**

```yaml
- onException:
    exception:
      - java.lang.Exception
    handled:
      constant:
        expression: "true"
    useOriginalMessage: "true"
    steps:
      - setHeader:
          name: reason
          expression:
            simple:
              expression: "${exception.message}"
      - to:
          uri: jms:queue:orders.failed
- route:
    from:
      uri: jms:queue:orders
      parameters:
        transacted: true
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: reserve
```

`useOriginalMessage` takes the message as it came from the queue, and not what your route made of it. All is in one transaction, so the message is always in exactly one of the two queues.

To try some times before, add a [redelivery policy](../../../manual/exception-clause.md), such as `maximumRedeliveries` and `redeliveryDelay`. The other messages wait meanwhile.

### Keep the Whole Exchange

To keep also the exchange properties and the exception itself, set two options on the queue for the failed messages:

```text
jms:queue:orders.failed?transferExchange=true&objectMessageEnabled=true
```

The message is then a serialized Java object, which only Camel can read. The route that receives it needs `objectMessageEnabled=true` too. It finds the exception in the exchange property `CamelExceptionCaught`. Use it only when you trust everybody who can send to this queue, as Java creates objects from what it receives.

## Several Messages at a Time

By default, a route takes one message after the other. With `concurrentConsumers`, it takes several:

**Java**

```java
from("jms:queue:orders?concurrentConsumers=5&maxConcurrentConsumers=20")
    .to("bean:warehouse?method=reserve");
```

**XML**

```xml
<route>
  <from uri="jms:queue:orders?concurrentConsumers=5&amp;maxConcurrentConsumers=20"/>
  <to uri="bean:warehouse?method=reserve"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders
      parameters:
        concurrentConsumers: 5
        maxConcurrentConsumers: 20
      steps:
        - to:
            uri: bean:warehouse
            parameters:
              method: reserve
```

Camel starts with 5 threads, and has up to 20 when there is much to do. Several instances of your application share the messages of a queue too.

With `asyncConsumer=true`, a consumer takes the next message while a step of your route waits for an answer without a thread, such as with the [Vert.x HTTP](../vertx-http-component.md) component. Then a message that fails can be lost, see [above](#_acknowledgement_modes).

## The Order of the Messages

With several consumers, a later message can be done before an earlier one. To keep the order of messages that belong together, give them the same header `JMSXGroupID` when you send them:

**Java**

```java
from("direct:order")
    .setHeader("JMSXGroupID", simple("${header.customer}"))
    .to("jms:queue:orders");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <setHeader name="JMSXGroupID">
    <simple>${header.customer}</simple>
  </setHeader>
  <to uri="jms:queue:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - setHeader:
            name: JMSXGroupID
            expression:
              simple:
                expression: "${header.customer}"
        - to:
            uri: jms:queue:orders
```

ActiveMQ and Artemis then give all messages of a customer to the same consumer, one after the other.

## Some Consumers Have Nothing to Do

The client library loads messages before your route asks for them. So one consumer can have many messages waiting, while the others have none. When a message takes long, load less:

 
| Broker | Set in the address of the broker |
| --- | --- |
| Artemis | `tcp://localhost:61616?consumerWindowSize=0`, for one message at a time. By default, it is 1 MB for each consumer |
| ActiveMQ Classic | `tcp://localhost:61616?jms.prefetchPolicy.queuePrefetch=1`. By default, it is 1000 messages |

## Durable Subscriptions

A consumer of a topic gets only the messages that are sent while it is connected. With a durable subscription, the broker keeps the others for you:

**Java**

```java
from("jms:topic:news?subscriptionDurable=true"
        + "&subscriptionShared=true&subscriptionName=my-app")
    .log("News: ${body}");
```

**XML**

```xml
<route>
  <from uri="jms:topic:news?subscriptionDurable=true&amp;subscriptionShared=true&amp;subscriptionName=my-app"/>
  <log message="News: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:topic:news
      parameters:
        subscriptionDurable: true
        subscriptionShared: true
        subscriptionName: my-app
      steps:
        - log:
            message: "News: ${body}"
```

The subscription is shared. So all consumers with this name share the messages, as if they had a queue: several instances of your application, and `concurrentConsumers` too. Use another name for each topic. It needs a broker with JMS 2.0 or later, such as Artemis.

 
| Topic consumer | What it gets |
| --- | --- |
| No option | Each message, while it is connected |
| `concurrentConsumers=3` | Each message **three times**, once for each consumer. Camel logs a warning |
| `subscriptionShared=true` with a name | Each message once for all consumers with this name, while one is connected |
| Also `subscriptionDurable=true` | Also the messages that came while none was connected |
> **Warning**
> When you change the `selector` of a durable subscription, or remove it, the broker deletes the subscription with all messages that wait in it. So use a new name for another selector.

### With a Client ID

A durable subscription that is not shared needs a `clientId` too. This is the only kind in JMS 1.1, such as for ActiveMQ Classic 5:

**Java**

```java
from("jms:topic:news?durableSubscriptionName=news&clientId=my-app"
        + "&connectionFactory=#artemisCF")
    .log("News: ${body}");
```

**XML**

```xml
<route>
  <from uri="jms:topic:news?durableSubscriptionName=news&amp;clientId=my-app&amp;connectionFactory=#artemisCF"/>
  <log message="News: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:topic:news
      parameters:
        durableSubscriptionName: news
        clientId: my-app
        connectionFactory: "#artemisCF"
      steps:
        - log:
            message: "News: ${body}"
```

-   **Without the pool:** a client ID cannot be set on a connection of a pool. The consumer tries it again and again, with the error `setClientID can only be called directly after the connection is created`. So use the connection factory of the client library for this endpoint, as here.
    
-   **Once:** only one connection can have a client ID. So each route, and each instance of your application, needs another one.
    

When several routes must have the same client ID, let them share one connection:

**Application properties**

```properties
camel.beans.durableCF = #class:org.springframework.jms.connection.SingleConnectionFactory
camel.beans.durableCF.targetConnectionFactory = #bean:myConnectionFactory
camel.beans.durableCF.clientId = orders-app
```

**XML**

```xml
<bean name="durableCF" type="org.springframework.jms.connection.SingleConnectionFactory">
  <properties>
    <property key="targetConnectionFactory" value="#bean:myConnectionFactory"/>
    <property key="clientId" value="orders-app"/>
  </properties>
</bean>
```

Each route then refers to that connection factory, with its own subscription name:

**Java**

```java
from("jms:topic:orders?connectionFactory=#durableCF&durableSubscriptionName=orders")
    .to("direct:orders");

from("jms:topic:invoices?connectionFactory=#durableCF&durableSubscriptionName=invoices")
    .to("direct:invoices");
```

**XML**

```xml
<routes>
  <route>
    <from uri="jms:topic:orders?connectionFactory=#durableCF&amp;durableSubscriptionName=orders"/>
    <to uri="direct:orders"/>
  </route>
  <route>
    <from uri="jms:topic:invoices?connectionFactory=#durableCF&amp;durableSubscriptionName=invoices"/>
    <to uri="direct:invoices"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:topic:orders
      parameters:
        connectionFactory: "#durableCF"
        durableSubscriptionName: orders
      steps:
        - to:
            uri: direct:orders
- route:
    from:
      uri: jms:topic:invoices
      parameters:
        connectionFactory: "#durableCF"
        durableSubscriptionName: invoices
      steps:
        - to:
            uri: direct:invoices
```

## When the Broker Is Down

Your route stays started. It logs the error, and tries to connect again every 5 seconds (`recoveryInterval`).

 
| You want | Set |
| --- | --- |
| Your application fails at the start when there is no broker | `testConnectionOnStartup=true` |
| Your own code gets the errors | `exceptionListener=#myListener`, a `jakarta.jms.ExceptionListener` |
| A connection of a Spring `CachingConnectionFactory` is opened again after an error | `reconnectOnException` of this connection factory, to `true` |

`bridgeErrorHandler` does not work with JMS.

### Stopping While the Broker Does Not Answer

When you stop or suspend a route, Camel closes its connection. A broker that does not answer can hold this up, for Artemis up to 30 seconds (`callTimeout` in its address). Camel waits for 10 seconds, logs a warning, and then goes on. The connection is closed in the background.

A subscription of a topic that is not durable ends with it. The messages until the route is started again are lost for this consumer.

With `asyncStopListener=true`, a stop does not wait at all. But stopping your application first suspends the route, and that waits as above.

With `consumerType=Simple` and a `SyncTaskExecutor` of Spring, a stop also waits until your route is done with its message.