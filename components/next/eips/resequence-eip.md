# Resequence

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Messages do not always arrive in the order in which they were sent. The [Resequencer](https://www.enterpriseintegrationpatterns.com/patterns/messaging/Resequencer.html) from the [EIP patterns](enterprise-integration-patterns.md) keeps messages back, and sends them on in the right order.

![A resequencer receives messages 3, 1 and 2 out of order, and sends them on in the order 1, 2, 3](_images/eip/Resequencer.gif)

An [expression](../../../manual/expression.md) says what to order by, such as a header with a number. There are two ways:

  
|  | Batch (default) | Stream |
| --- | --- | --- |
| How it works | Collects messages, sorts them, and sends them all | Sends each message as soon as the one before it was sent |
| Order by | Numbers, text, or any `Comparable` | Numbers without gaps: 1, 2, 3 and so on |
| Sends when | It has 100 messages, or after 1 second | The next number is there, or after 1 second without it |
| Use it for | Priorities, and small groups of messages | Messages with a sequence number that never ends |

## Waiting Messages Are Only in Memory

> **Warning**
> The messages that wait in the Resequencer are lost when the application crashes or is killed.

What happens to the waiting messages when something stops:

 
| What stops | The waiting messages |
| --- | --- |
| Only the route | Stay in memory. The Resequencer goes on with them when the route starts again. |
| The application, in an orderly way | The Resequencer sends them in order, without waiting for more messages. Before Camel 4.25, they were lost. |
| The application, and the [shutdown timeout](../../../manual/graceful-shutdown.md) passes | The ones that are not sent yet are lost. The log has a WARN with their number. |
| The application crashes or is killed | Are lost. |

As soon as the Resequencer has a message, the first part of the route is done with it. So:

-   A file is moved to the `.camel` folder, and a message from a queue is acknowledged, before the steps after the Resequencer run.
    
-   A caller, such as an HTTP client, gets the message back as it was before the Resequencer.
    
-   When a later step fails, the caller does not see the error, and a transaction does not roll back.
    

When you must not lose a message, keep the order in another way, for example with one partition per customer in [Kafka](../kafka-component.md), or with message groups in a [JMS](../jms-component.md) broker.

## Batch Resequencing

This route orders the messages by the number in the header `mySeqNo`:

**Java**

```java
from("direct:start")
    .resequence(header("mySeqNo"))
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <resequence>
        <header>mySeqNo</header>
        <to uri="mock:result"/>
    </resequence>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - resequence:
            expression:
              header:
                expression: mySeqNo
            batchConfig: {}
            steps:
              - to:
                  uri: mock:result
```

A batch is sorted and sent when it has 100 messages, or 1 second after the first one. Change this with the size and the timeout, here 300 messages or 4 seconds:

**Java**

```java
from("direct:start")
    .resequence(body()).batch().size(300).timeout(4000L)
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <resequence>
        <batchConfig batchSize="300" batchTimeout="4000"/>
        <simple>${body}</simple>
        <to uri="mock:result"/>
    </resequence>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - resequence:
            expression:
              simple:
                expression: "${body}"
            batchConfig:
              batchSize: 300
              batchTimeout: 4000
            steps:
              - to:
                  uri: mock:result
```

The order is only right within a batch. A message that comes after its batch was sent goes with the next one.

### Allow Duplicates

When two messages have the same number, the Resequencer keeps the first one, and drops the other. To keep both, allow duplicates:

**Java**

```java
from("direct:start")
    .resequence(header("mySeqNo")).allowDuplicates()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <resequence>
        <batchConfig allowDuplicates="true"/>
        <header>mySeqNo</header>
        <to uri="mock:result"/>
    </resequence>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - resequence:
            expression:
              header:
                expression: mySeqNo
            batchConfig:
              allowDuplicates: "true"
            steps:
              - to:
                  uri: mock:result
```

### Reverse Ordering

The lowest number goes first. To send the highest number first, use `reverse`:

**Java**

```java
from("direct:start")
    .resequence(header("mySeqNo")).reverse()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <resequence>
        <batchConfig reverse="true"/>
        <header>mySeqNo</header>
        <to uri="mock:result"/>
    </resequence>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - resequence:
            expression:
              header:
                expression: mySeqNo
            batchConfig:
              reverse: "true"
            steps:
              - to:
                  uri: mock:result
```

### Resequence JMS messages based on JMSPriority

JMS messages have a priority from 0 to 9, where 9 is the most important. Many messages have the same one, so this needs `allowDuplicates` as well as `reverse`:

**Java**

```java
from("jms:queue:foo")
    .resequence(header("JMSPriority")).batch().timeout(3000).allowDuplicates().reverse()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="jms:queue:foo"/>
    <resequence>
        <batchConfig reverse="true" allowDuplicates="true" batchTimeout="3000"/>
        <header>JMSPriority</header>
        <to uri="mock:result"/>
    </resequence>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:foo
      steps:
        - resequence:
            expression:
              header:
                expression: JMSPriority
            batchConfig:
              reverse: "true"
              allowDuplicates: "true"
              batchTimeout: 3000
            steps:
              - to:
                  uri: mock:result
```

### How Values Are Compared

In batch mode, the expression should give a number, a `String` or another `Comparable` value. The batch Resequencer compares two `Number` values with their decimals, so 1.2 and 1.9 are not equal. It compares every other pair of values that both convert to a `Long` by these `Long` values. So it compares two `NodeList` values with `<id>9</id>` and `<id>10</id>` as the numbers 9 and 10. It compares the `String` values `9.5` and `10.5` as texts, and as a text `10.5` is less than `9.5`. To order such values as numbers, convert them in the expression, as in `header("price").convertTo(Double.class)`. In a batch that mixes numbers with `String` values, the result can depend on the order of arrival. So convert the values of such a batch to one number type in the expression.

The default result type of an XPath expression is `NodeList`. The batch Resequencer compares two other `NodeList` values by their texts, when both have a text:

-   The text of a `NodeList` of elements is the joined text content of the elements. The same holds for a DOM `Element` that is a `NodeList` itself, and a `Document` counts as its root element.
    
-   The text of every other `NodeList` is its conversion to a `String`.
    

So it compares two `NodeList` values with `<id>A1</id>` and `<id>A10</id>` as the texts `A1` and `A10`. The tags and the attributes of an element are not part of its text content. So two messages whose elements differ only in their tags or attributes can be duplicates. To order by an attribute, select the attribute, as in `/order/@id`. With a `NodeList` or a `String` result, two messages in which the expression selects nothing can be duplicates.

## Stream Resequencing

This route orders by the number in the header `seqnum`:

**Java**

```java
from("direct:start")
  .resequence(header("seqnum")).stream()
  .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <resequence>
        <streamConfig/>
        <header>seqnum</header>
        <to uri="mock:result"/>
    </resequence>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - resequence:
            expression:
              header:
                expression: seqnum
            streamConfig: {}
            steps:
              - to:
                  uri: mock:result
```

The numbers must be whole numbers, each one higher by 1 than the one before. With the messages 2, 1, 3 and 5, the Resequencer sends 1, 2 and 3, and keeps 5 until 4 is there. When 4 does not come within the `timeout`, it sends 5. When 4 comes after that, it is sent too, unless you [reject old messages](#_rejecting_old_messages).

Up to 1000 messages can wait. When there are more, the route that sends them waits. Change both, here to 5000 messages and 4 seconds:

**Java**

```java
from("direct:start")
    .resequence(header("seqnum")).stream().capacity(5000).timeout(4000)
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <resequence>
        <streamConfig capacity="5000" timeout="4000"/>
        <header>seqnum</header>
        <to uri="mock:result"/>
    </resequence>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - resequence:
            expression:
              header:
                expression: seqnum
            streamConfig:
              timeout: 4000
              capacity: 5000
            steps:
              - to:
                  uri: mock:result
```

### Which Timeout?

Set the `timeout` to the longest time that a message can be late. A shorter one sends messages in the wrong order. A longer one makes the messages wait longer when a number is really missing, so the `capacity` must be large enough for all the messages of this time.

The Resequencer does not know the first number of the stream. So the first message after the start waits for the full `timeout`, and the messages that follow it in the sequence wait with it.

The last number is in memory only. It stays when you stop and start the route. When the application starts again, the first message waits for the full timeout again.

### Making the Number From the Message

When the message has no such number, a [bean](../languages/bean-language.md) can make one, for example from a file name with a date and a number:

_Java-only: the bean_

```java
public class FileNumber {

    // 20261230-D003 is the number 20261230003
    public long number(String fileName) {
        String[] parts = fileName.split("-D");
        return Long.parseLong(parts[0]) * 1000 + Long.parseLong(parts[1]);
    }
}
```

**Java**

```java
from("direct:start")
    .resequence(method(FileNumber.class, "number")).stream().timeout(2000)
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <resequence>
        <streamConfig timeout="2000"/>
        <method beanType="com.acme.FileNumber" method="number"/>
        <to uri="mock:result"/>
    </resequence>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - resequence:
            expression:
              method:
                beanType: com.acme.FileNumber
                method: number
            streamConfig:
              timeout: 2000
            steps:
              - to:
                  uri: mock:result
```

### Rejecting old messages

To never send a message after a later one, turn on `rejectOld`. A message with a lower number than the last one that was sent then fails with a `MessageRejectedException`, and the [error handler](../../../manual/error-handler.md) deals with it:

**Java**

```java
from("direct:start")
    .resequence(header("seqno")).stream().timeout(1000).rejectOld()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <resequence>
        <streamConfig rejectOld="true" timeout="1000"/>
        <header>seqno</header>
        <to uri="mock:result"/>
    </resequence>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - resequence:
            expression:
              header:
                expression: seqno
            streamConfig:
              rejectOld: "true"
            steps:
              - to:
                  uri: mock:result
```

## Ignoring invalid messages

A message without the header or the value to order by fails with a `CamelExchangeException`. To drop such messages instead, use `ignoreInvalidExchanges`. It works for batch and for stream:

**Java**

```java
from("direct:start")
    .resequence(header("seqno")).batch()
        // ignore invalid exchanges (they are discarded)
        .ignoreInvalidExchanges()
    .to("mock:result");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <resequence>
        <batchConfig ignoreInvalidExchanges="true"/>
        <header>seqno</header>
        <to uri="mock:result"/>
    </resequence>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - resequence:
            expression:
              header:
                expression: seqno
            batchConfig:
              ignoreInvalidExchanges: "true"
            steps:
              - to:
                  uri: mock:result
```

## Options

The Resequence eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** Expression to use for re-ordering the messages, such as a header with a sequence number. |  | ExpressionDefinition |
| **resequencerConfig** | **Required** Resequencer configuration using either batch or stream mode. Defaults to batch mode. |  | ResequencerConfig |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Resequence EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **Steps** | `unchanged` | Its steps get the messages, in the new order. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

The options of `batchConfig` and `streamConfig` are on [Batch Config](batchConfig-eip.md) and [Stream Config](streamConfig-eip.md).