# JMS - Message Mapping

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to JMS Component](../jms-component.md)

How the body and the headers of a Camel message become a JMS message, and back.

## The Body

  
| Body that you send | JMS message | Body of the receiver |
| --- | --- | --- |
| `String` and other text, an XML document | `TextMessage` | `String` |
| `Map` | `MapMessage` | `Map`. Values must be simple: texts, numbers, `true` and `false`, and `byte[]` |
| `byte[]`, a file, a stream, a reader | `BytesMessage` | `byte[]` |
| `null` | `Message` | `null` |
| An object that is `Serializable`, such as a list | None, sending fails | With `objectMessageEnabled=true` on both sides, the object |
| Any other object | None, sending fails | Make it JSON first, with [Marshal](../eips/marshal-eip.md) |
> **Warning**
> With `objectMessageEnabled=true`, Java creates objects from what it receives. Use it only when you trust everybody who can send to this queue.

For streams instead of bytes, set `streamMessageTypeEnabled=true`. For large messages with Artemis, `artemisStreamingEnabled=true` is better: it does not keep the whole body in memory.

### Choose the Type

With `jmsMessageType`, you choose the type, and Camel converts the body. This sends a file as text:

**Java**

```java
from("file:orders")
    .to("jms:queue:orders?jmsMessageType=Text");
```

**XML**

```xml
<route>
  <from uri="file:orders"/>
  <to uri="jms:queue:orders?jmsMessageType=Text"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:orders
      steps:
        - to:
            uri: jms:queue:orders
            parameters:
              jmsMessageType: Text
```

For one message, set the header `CamelJmsMessageType`. The values are `Text`, `Bytes`, `Map`, `Object`, `Stream` and `Blob`.

## Headers That You Send

Headers become properties of the JMS message, with some rules:

 
| Header | What happens |
| --- | --- |
| Text, number, `true` or `false` | It is sent |
| A date, `BigDecimal` or `BigInteger` | It is sent as text |
| Another value, such as a list or an object | It is **not** sent. You see it only with `DEBUG` logging |
| A name with a dot or a hyphen, such as `order-id` | It is sent as `order_HYPHEN_id`, and a dot as `_DOT_`. A Camel receiver gets the right name back. Others do not |
| `Camel...` | It is not sent |
| `JMSCorrelationID`, `JMSType` and `JMSReplyTo` | They are set on the message |
| `JMSPriority`, `JMSExpiration` and `JMSDeliveryMode` | They are used only with `preserveMessageQos=true`, see [Priority, Expiry and Persistence](jms-sending.md#_quality_of_service) |
| `JMSXGroupID` | It is sent, and keeps the [order](jms-consumer.md#_message_order_with_concurrent_consumers) of a group |
| `JMS_IBM_...` and others of a broker | They are sent, see [below](#_vendor_specific_properties) |

To change the names in another way, use `jmsKeyFormatStrategy`.

### Send the Headers of Camel Too

Up to Camel 4.8, headers such as `CamelFileName` were sent too. When another Camel application needs them, set the old strategy there and here:

```properties
camel.beans.allHeaders = #class:org.apache.camel.component.jms.ClassicJmsHeaderFilterStrategy
camel.component.jms.header-filter-strategy = #bean:allHeaders
```

Or send only the ones that you need, with a name of your own.

### Vendor-specific properties

The JMS specification keeps the `JMS_<vendor>_` prefix for the properties of a JMS provider, such as `JMS_IBM_Character_Set` of IBM MQ. Set them as message headers: Camel sends such a header as a property of the JMS message, while it does not send exchange properties.

Since Camel 4.22, when the JMS provider refuses a vendor-specific property, for example because it is read-only, Camel logs a WARN and sends the message without it.

A JMS property holds only primitives and strings, so Camel drops a header whose value is a `byte[]`, such as the IBM MQ message descriptor field `JMS_IBM_MQMD_MsgId`, unless the `allowAdditionalHeaders` option names it, for example `allowAdditionalHeaders=JMS_IBM_MQMD_*`. IBM MQ also writes the `JMS_IBM_MQMD_*` fields only to a destination with its `WMQ_MQMD_WRITE_ENABLED` property set to `true`, see [Options of IBM MQ](jms-sending.md#_setting_jms_provider_options_on_the_destination).

## Headers That You Receive

Each property of the JMS message is a header. In addition, you get:

  
| Header | Type | What it is |
| --- | --- | --- |
| `JMSMessageID` | `String` | The ID that the broker client gave it |
| `JMSCorrelationID` | `String` | The ID that connects a reply to its request |
| `JMSDestination` | `Destination` | The queue or topic |
| `JMSReplyTo` | `Destination` | Where the sender wants the reply |
| `JMSTimestamp`, `JMSExpiration` | `long` | When it was sent, and when it expires, or 0 |
| `JMSPriority`, `JMSDeliveryMode` | `int` | From 0 to 9, and 2 for persistent |
| `JMSRedelivered` | `boolean` | Whether it was delivered before |
| `JMSXDeliveryCount` | `int` | Which attempt this is, from 1 |
| `JMSXGroupID`, `JMSType` | `String` | As the sender has set them |

## Move Messages Without Reading Them

To move messages from one queue to another as they are, tell Camel not to read them:

**Java**

```java
from("jms:queue:in?mapJmsMessage=false")
    .to("jms:queue:out?forceSendOriginalMessage=true");
```

**XML**

```xml
<route>
  <from uri="jms:queue:in?mapJmsMessage=false"/>
  <to uri="jms:queue:out?forceSendOriginalMessage=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:in
      parameters:
        mapJmsMessage: false
      steps:
        - to:
            uri: jms:queue:out
            parameters:
              forceSendOriginalMessage: true
```

The body is then the `jakarta.jms.Message` itself. This also works for messages with Java classes that you do not have. The message gets a new `JMSMessageID` and a new timestamp.

## A Mapping of Your Own

To do it all yourself, write a `MessageConverter` of Spring, and set it on the endpoint, to send or to receive:

**Java**

```java
from("file:orders")
    .to("jms:queue:orders?messageConverter=#myConverter");
```

**XML**

```xml
<route>
  <from uri="file:orders"/>
  <to uri="jms:queue:orders?messageConverter=#myConverter"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:orders
      steps:
        - to:
            uri: jms:queue:orders
            parameters:
              messageConverter: "#myConverter"
```

## One Message With Poll Enrich

With [Poll Enrich](../eips/pollEnrich-eip.md) or a `ConsumerTemplate`, Camel reads the whole body at once, and then closes the connection to the queue. So you can use the message later. With `mapJmsMessage=false`, or for a `StreamMessage`, the body is not read. You cannot read it later, as the connection is closed.