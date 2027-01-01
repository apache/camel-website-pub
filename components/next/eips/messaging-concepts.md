# Messaging Concepts

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The book [Enterprise Integration Patterns](enterprise-integration-patterns.md) has names for the basic parts of every messaging system. In Camel, these are not steps of a route. They are what a route is made of:

  
| Pattern | What it is | In Camel |
| --- | --- | --- |
| [Message](#_message) | The data that goes from one application to another | The `Message` of an [Exchange](../../../manual/exchange.md), with a body and headers |
| [Message Channel](#_message_channel) | Where the sender puts a message, and the receiver gets it | What an endpoint URI points to, such as the queue of `jms:queue:orders` |
| [Message Endpoint](#_message_endpoint) | How an application sends to a channel, or receives from it | An [Endpoint](../../../manual/endpoint.md), used in `from` and `to` |
| [Event Driven Consumer](#_event_driven_consumer) | A receiver that works when a message arrives | The consumer in the `from` of a route |
| [Channel Adapter](#_channel_adapter) | A connection between a messaging system and an application that does not know about messaging | A route with a [component](../index.md) for the application |
| [Messaging Gateway](#_messaging_gateway) | A class that hides the messaging from the rest of the application | An interface of your own with `@Produce` |
| [Messaging Bridge](#_messaging_bridge) | A connection between two messaging systems | A route from one to the other |
| [Message Broker](#_message_broker) | A central system that receives messages, and gives them to the right receivers | A system that Camel connects to, such as Kafka or ActiveMQ |
| [Message Bus](#_message_bus) | One set of channels that all applications share | Routes that connect each application to the same broker |

## Message

The [Message](https://www.enterpriseintegrationpatterns.com/patterns/messaging/Message.html) is what an application sends to another one.

![A sender sends a message, with a header and a body, to a receiver](_images/eip/MessageSolution.gif)

It is the interface `org.apache.camel.Message`, a part of the [Exchange](../../../manual/exchange.md):

 
| Part | What it is |
| --- | --- |
| Body | The data, of any Java type. See [Message Body Types](../../../manual/body-types.md). |
| Headers | Information about the message, such as `CamelFileName`. The names are case-insensitive: `getHeader("JMSCorrelationID")` and `${header.jmscorrelationid}` find the same header. The message keeps the name as it was first set: setting the header again, with the name in another case, only changes its value. |
| Message id | The id of the exchange, unless the component has an id of its own, such as JMS. |
| Timestamp | When the message was made, if the system says so, such as Kafka, JMS and AWS SQS. |

## Message Channel

A [Message Channel](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageChannel.html) connects the sender and the receiver. The sender does not need to know who receives the message.

![A sender application puts a message in a message channel of the messaging system, and a receiver application takes it out](_images/eip/MessageChannelSolution.gif)

In Camel, an endpoint URI points to the channel: `jms:queue:foo` is a queue, `jms:topic:foo` and `kafka:foo` are topics. Inside one application, `seda:foo` is a channel in memory.

See [Point to Point Channel](point-to-point-channel.md) for one receiver, and [Publish Subscribe Channel](publish-subscribe-channel.md) for many.

## Message Endpoint

A [Message Endpoint](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageEndpoint.html) is how an application uses a channel.

![The message endpoint of the sender application turns data into a message and sends it to a channel; the message endpoint of the receiver application turns the message into data again](_images/eip/MessageEndpointSolution.gif)

In Camel this is the [Endpoint](../../../manual/endpoint.md) interface. In a route, you write its [URI](../../../manual/endpoint.md), and Camel creates the endpoint with the [component](../index.md) of that name. This route has two endpoints. It reads files, and sends each one to a queue:

**Java**

```java
from("file:messages/foo")
    .to("jms:queue:foo");
```

**XML**

```xml
<route>
    <from uri="file:messages/foo"/>
    <to uri="jms:queue:foo"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:messages/foo
      steps:
        - to:
            uri: jms:queue:foo
```

## Event Driven Consumer

An [Event Driven Consumer](https://www.enterpriseintegrationpatterns.com/patterns/messaging/EventDrivenConsumer.html) works as soon as a message arrives. The application does not ask for it.

![A sender sends a message, which starts the event-driven consumer of the receiver by itself](_images/eip/EventDrivenConsumerSolution.gif)

The consumer in the `from` of a route is one: it creates an exchange for each message, and the route processes it. Camel handles the threads. This route calls a bean for each message of a queue:

**Java**

```java
from("jms:queue:foo")
    .bean(MyBean.class);
```

**XML**

```xml
<route>
    <from uri="jms:queue:foo"/>
    <bean beanType="com.foo.MyBean"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:foo
      steps:
        - bean:
            beanType: com.foo.MyBean
```

Some components, such as file and FTP, look for new messages at an interval, as the other system cannot tell when there is one. For the route there is no difference. See [Scheduled Polling](../../../manual/scheduled-polling.md).

To get a message at the moment when the route needs it, use a [Polling Consumer](polling-consumer.md).

## Channel Adapter

A [Channel Adapter](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ChannelAdapter.html) connects an application to a messaging system, when the application itself does not know about messaging.

![A channel adapter between an application and a message channel turns the data of the application into messages, and messages into its data](_images/eip/ChannelAdapterSolution.gif)

The [components](../index.md) of Camel do this work. Here, an existing Java class gets the messages of a Kafka topic:

**Java**

```java
from("kafka:cheese?brokers={{kafka.host}}:{{kafka.port}}")
  .to("bean:cheeseBean");
```

**XML**

```xml
<route>
    <from uri="kafka:cheese?brokers={{kafka.host}}:{{kafka.port}}"/>
    <to uri="bean:cheeseBean"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka
      parameters:
        topic: cheese
        brokers: "{{kafka.host}}:{{kafka.port}}"
      steps:
        - to:
            uri: bean
            parameters:
              beanName: cheeseBean
```

The class has no Camel code. Camel converts the message to the type of the parameter:

```java
public class CheeseBean {

  public void receiveCheeseData(byte[] data) {
    // do something
  }
}
```

Without a route, use `@Consume` on the method. See [POJO consuming](../../../manual/pojo-consuming.md).

## Messaging Gateway

A [Messaging Gateway](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessagingGateway.html) hides the messaging system from the rest of the application, which only calls methods of its own.

![Two applications that use a messaging system only through their messaging gateways, so the rest of the application does not know about messaging](_images/eip/MessagingGatewaySolution.gif)

In Camel, write an interface and let Camel implement it with `@Produce`. Each call sends a message, and the reply is the return value:

```java
public interface OrderService {
    String placeOrder(String order);
}

public class Shop {

    @Produce("jms:queue:orders")
    OrderService orders;

    public void checkout(String cart) {
        String confirmation = orders.placeOrder(cart);
    }
}
```

See [POJO Producing](../../../manual/pojo-producing.md).

## Messaging Bridge

A [Messaging Bridge](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessagingBridge.html) copies the messages of one messaging system to another.

![A messaging bridge between two messaging systems passes the messages of each system to the other, in both directions](_images/eip/MessagingBridge.gif)

In Camel, this is one route. For example, from Kafka to a JMS queue:

**Java**

```java
from("kafka:orders?groupId=bridge")
  .to("jms:queue:orders");
```

**XML**

```xml
<route>
    <from uri="kafka:orders?groupId=bridge"/>
    <to uri="jms:queue:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:orders
      parameters:
        groupId: bridge
      steps:
        - to:
            uri: jms:queue:orders
```

For both directions, use a second route, with other names for the queue and the topic. Otherwise, each message goes back to where it came from, without end.

What happens to a message when the bridge stops in the middle? See [Delivery Guarantees](../../../manual/delivery-guarantees.md).

To copy the changes of a database instead, see [Change Data Capture](change-data-capture.md).

## Message Broker

A [Message Broker](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageBroker.html) receives the messages of many applications, and finds out where each one goes.

![A message broker in the middle, with six applications that are connected to the broker and not to each other](_images/eip/MessageBroker.gif)

Camel is not a broker: it does not store messages for other applications. It connects to one, and its routes can decide where a message goes, for example with [Choice](choice-eip.md). Some of the components for brokers are:

-   [Kafka](../kafka-component.md)
    
-   [ActiveMQ](../activemq6-component.md), or [JMS](../jms-component.md) for any JMS broker
    
-   [RabbitMQ](../spring-rabbitmq-component.md)
    
-   [MQTT](../paho-mqtt5-component.md)
    
-   [AWS SQS](../aws2-sqs-component.md), [Azure Service Bus](../azure-servicebus-component.md) and [Google Pub/Sub](../google-pubsub-component.md)
    

## Message Bus

With a [Message Bus](https://www.enterpriseintegrationpatterns.com/patterns/messaging/MessageBus.html), all applications use the same channels and the same kind of messages. You can add or remove an application, and the others do not notice.

![Three applications send and receive messages over one message bus, one of them through an adapter](_images/eip/MessageBusSolution.gif)

The bus is usually a broker. Camel connects the applications that cannot use it themselves. The route of [Message Endpoint](#_message_endpoint) is an example: an application writes files, and Camel puts them on the bus.

## See Also

-   [Enterprise Integration Patterns](enterprise-integration-patterns.md), the list of all patterns
    
-   [Request Reply and Event Message](requestReply-eip.md)
    
-   [Exchange](../../../manual/exchange.md)
    
-   [Endpoint](../../../manual/endpoint.md)