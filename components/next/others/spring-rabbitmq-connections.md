# Spring RabbitMQ - Connections

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Spring RabbitMQ Component](../spring-rabbitmq-component.md)

How to use several brokers and TLS, and how your route notices that the broker is gone.

## Several Brokers

Make a connection factory for each broker, and name it in the endpoint:

**Java**

```java
from("spring-rabbitmq:orders?queues=eu-orders&routingKey=eu"
        + "&connectionFactory=#rabbitCF")
    .to("spring-rabbitmq:audit?connectionFactory=#auditCF");
```

**XML**

```xml
<route>
  <from uri="spring-rabbitmq:orders?queues=eu-orders&amp;routingKey=eu&amp;connectionFactory=#rabbitCF"/>
  <to uri="spring-rabbitmq:audit?connectionFactory=#auditCF"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: spring-rabbitmq:orders
      parameters:
        queues: eu-orders
        routingKey: eu
        connectionFactory: "#rabbitCF"
      steps:
        - to:
            uri: spring-rabbitmq:audit
            parameters:
              connectionFactory: "#auditCF"
```

With two of them, Camel does not choose one for you. To have a default, set it on the component:

```properties
camel.component.spring-rabbitmq.connection-factory = #bean:rabbitCF
```

## TLS

TLS is a setting of the connection factory, and not of Camel.

> **Warning**
> **An address with `amqps://` alone is not safe.** The connection is encrypted, but the library accepts every certificate, also the one of an attacker. Use it only for tests.

With Spring Boot, set `spring.rabbitmq.ssl.enabled=true`, and your certificates with `spring.rabbitmq.ssl.bundle`. Spring Boot checks the certificate and the name of the host.

Otherwise, do it in Java:

```java
SSLContext sslContext = sslContextParameters.createSSLContext(camelContext);

com.rabbitmq.client.ConnectionFactory rabbit = new com.rabbitmq.client.ConnectionFactory();
rabbit.setHost("rabbit.example.com");
rabbit.setPort(5671);
rabbit.useSslProtocol(sslContext);
rabbit.enableHostnameVerification();

CachingConnectionFactory connectionFactory = new CachingConnectionFactory(rabbit);
```

## When the Broker Is Gone

**When you send**, you only notice it with `publisherConfirmType`, as in the [settings of the connection](../spring-rabbitmq-component.md#_connect_to_rabbitmq). Camel then waits up to 5 seconds (`confirmTimeout`) until RabbitMQ has confirmed the message, and your route fails otherwise. Without it, your route goes on as if all was well, and the message is lost.

**When you receive**, the library asks the broker all the time whether it is still there (the _heartbeat_). By default, it takes about 2 minutes until it notices a broker that does not answer, such as when a firewall drops the connection. Until then, your route receives nothing, and there is no error. Use a shorter heartbeat to notice it earlier. With 15 seconds, it takes about 34 seconds:

**Application properties**

```properties
camel.beans.rabbitCF.requestedHeartBeat = 15
```

**Spring Boot**

```properties
spring.rabbitmq.requested-heartbeat=15s
spring.rabbitmq.channel-rpc-timeout=30s
```

**When you stop**, the library can wait up to 10 minutes for an answer of a dead broker. Set the channel timeout for this, as above, or in Java with `connectionFactory.getRabbitConnectionFactory().setChannelRpcTimeout(30000)`.

When the broker is back, Camel connects again by itself. Messages that your route had not finished come again, up to 250 for each consumer, see [When a Message Comes Twice](spring-rabbitmq-consumer.md#_when_a_message_comes_twice).