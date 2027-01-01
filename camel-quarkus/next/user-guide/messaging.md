# Messaging Support

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel Quarkus provides support for various messaging platforms, brokers and protocols via a diverse range of component extensions.

 
| Platform / Broker / Protocol | Extension(s) |
| --- | --- |
| AMQP | [`camel-quarkus-amqp`](../reference/extensions/amqp.md) |
| Apache ActiveMQ Classic | [`camel-quarkus-activemq`](../reference/extensions/activemq.md) or [`camel-quarkus-activemq6`](../reference/extensions/activemq6.md) |
| Apache ActiveMQ Artemis | [`quarkus-artemis`](https://quarkus.io/guides/jms#artemis-jms) in conjunction with either [`camel-quarkus-jms`](../reference/extensions/jms.md) or [`camel-quarkus-sjms2`](../reference/extensions/sjms2.md) |
| Apache Kafka | [`camel-quarkus-kafka`](../reference/extensions/kafka.md) |
| Apache Pulsar | [`camel-quarkus-pulsar`](../reference/extensions/pulsar.md) (JVM mode only) |
| AWS Kinesis | [`camel-quarkus-aws2-kinesis`](../reference/extensions/aws2-kinesis.md) |
| AWS Simple Notification Service (SNS) | [`camel-quarkus-aws2-sns`](../reference/extensions/aws2-sns.md) |
| AWS Simple Queue Service (SQS) | [`camel-quarkus-aws2-sqs`](../reference/extensions/aws2-sqs.md) |
| Azure Event Hubs | [`camel-quarkus-azure-eventhubs`](../reference/extensions/azure-eventhubs.md) |
| Azure Service Bus | [`camel-quarkus-azure-servicebus`](../reference/extensions/azure-servicebus.md) |
| Azure Storage Queue | [`camel-quarkus-azure-storage-queue`](../reference/extensions/azure-storage-queue.md) |
| Google PubSub | [`camel-quarkus-google-pubsub`](../reference/extensions/google-pubsub.md) |
| IBM MQ | [`camel-quarkus-jms`](../reference/extensions/jms.md) in conjunction with the IBM MQ Jakarta client `com.ibm.mq:com.ibm.mq.jakarta.client`. There is no Quarkus extension for this client, so you produce the `ConnectionFactory` bean yourself, as the [`IBMMQConnectionFactory`](https://github.com/apache/camel-quarkus/tree/main/integration-tests/jms-ibmmq-client/src/main/java/org/apache/camel/quarkus/component/jms/ibmmq/it/IBMMQConnectionFactory.java) of the integration tests does. |
| Ignite | [`camel-quarkus-ignite`](../reference/extensions/ignite.md) (JVM mode only) |
| JT400 | [`camel-quarkus-jt400`](../reference/extensions/jt400.md) |
| MQTT 5 | [`camel-quarkus-paho-mqtt5`](../reference/extensions/paho-mqtt5.md) |
| NATS | [`camel-quarkus-nats`](../reference/extensions/nats.md) |
| RabbitMQ | [`camel-quarkus-spring-rabbitmq`](../reference/extensions/spring-rabbitmq.md) |
> **Note**
> For JMS brokers not listed in the table above, use `camel-quarkus-jms`, `camel-quarkus-sjms` or `camel-quarkus-sjms2`. Then add your preferred JMS client libraries to the project dependencies. Not all third party client libraries are guaranteed to work out of the box in native mode.

## More than one broker

The default `jms` component looks up the `jakarta.jms.ConnectionFactory` beans when neither `connectionFactory` nor `transactionManager` is configured, and uses it only if it finds exactly one. If the application has more than one `ConnectionFactory` bean, for example a second one with `@Named`, the `jms` component does not pick any of them.

To connect to a second broker, produce a second `JmsComponent` bean with its own `ConnectionFactory`. Camel looks up components by the URI scheme in its registry, so a `@Named("jms2")` bean is used by the `jms2:` endpoints. See [Producing a `@Named` component instance](configuration.md#_producing_a_named_component_instance) for more about this approach.

```java
import com.ibm.mq.jakarta.jms.MQConnectionFactory;
import com.ibm.msg.client.jakarta.wmq.WMQConstants;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import jakarta.inject.Named;
import jakarta.inject.Singleton;
import jakarta.jms.JMSException;
import org.apache.camel.component.jms.JmsComponent;

@ApplicationScoped
public class JmsBrokers {

    @Produces
    @Singleton
    @Named("jms2") (1)
    JmsComponent jms2() throws JMSException {
        MQConnectionFactory connectionFactory = new MQConnectionFactory(); (2)
        connectionFactory.setHostName("ibmmq.example.com");
        connectionFactory.setPort(1414);
        connectionFactory.setChannel("DEV.APP.SVRCONN");
        connectionFactory.setQueueManager("QM1");
        connectionFactory.setTransportType(WMQConstants.WMQ_CM_CLIENT);

        JmsComponent component = new JmsComponent();
        component.setConnectionFactory(connectionFactory);
        return component;
    }
}
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>The name of the component in endpoint URIs, such as <code>jms2:queue:orders</code>.</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>The <code>ConnectionFactory</code> of the second broker is created inside the producer method and is not a CDI bean. The default <code>jms</code> component still finds exactly one <code>ConnectionFactory</code> bean, the one of the first broker, and uses it.</td></tr></tbody></table>

The routes then use both brokers:

```java
from("jms:queue:orders")
    .to("jms2:queue:orders");
```

If both `ConnectionFactory` instances must be CDI beans, the `jms` component does not pick one. Then configure the `connectionFactory` option of each endpoint with a reference to the bean, such as `jms:queue:orders?connectionFactory=#broker1`.