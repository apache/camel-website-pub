# Pausable

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Stop reading messages while another system is down, and go on when it is back. The messages stay in Kafka in the meantime, and none is lost. It works only with the [Kafka](../kafka-component.md) component.

## Example

The route reads orders from Kafka and sends them to a shop. While the shop is down, it does not read any orders:

**Java**

```java
from("kafka:orders?brokers=localhost:9092&groupId=shop&autoOffsetReset=earliest")
    .pausable(new KafkaConsumerListener(), new ShopIsUp())
    .log("Sending ${body}")
    .to("http:localhost:8085/orders");
```

**XML**

```xml
<camel>
  <bean name="pauseKafka" type="org.apache.camel.component.kafka.consumer.errorhandler.KafkaConsumerListener"/>

  <route>
    <from uri="kafka:orders?brokers=localhost:9092&amp;groupId=shop&amp;autoOffsetReset=earliest"/>
    <pausable consumerListener="pauseKafka" untilCheck="shopIsUp"/>
    <log message="Sending ${body}"/>
    <to uri="http:localhost:8085/orders"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: pauseKafka
      type: org.apache.camel.component.kafka.consumer.errorhandler.KafkaConsumerListener
- route:
    from:
      uri: kafka:orders
      parameters:
        brokers: localhost:9092
        groupId: shop
        autoOffsetReset: earliest
      steps:
        - pausable:
            consumerListener: pauseKafka
            untilCheck: shopIsUp
        - log:
            message: "Sending ${body}"
        - to:
            uri: http:localhost:8085/orders
```

The check is a `java.util.function.Predicate`. It returns `true` when the route can go on. This one asks the shop:

_Java-only: the check, which calls the shop_

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse.BodyHandlers;
import java.util.function.Predicate;

import org.apache.camel.BindToRegistry;

@BindToRegistry("shopIsUp")
public class ShopIsUp implements Predicate<Object> {

    private final HttpClient client = HttpClient.newHttpClient();

    @Override
    public boolean test(Object ignored) {
        try {
            var request = HttpRequest.newBuilder(URI.create("http://localhost:8085/health")).build();
            return client.send(request, BodyHandlers.discarding()).statusCode() == 200;
        } catch (Exception e) {
            return false;
        }
    }
}
```

To try it, start Kafka with `camel infra run kafka`, and the route with `camel run * --dep=camel-kafka`.

## How It Works

Camel calls the check each time after it has polled Kafka, so at least every 5 seconds (`pollTimeoutMs`), also while the consumer is paused.

 
| What happens | What the consumer does |
| --- | --- |
| The check returns `false` | It pauses, and goes back to the first record that the route did not get. |
| The check returns `true` again | It goes on with this record. |
| The route fails for a record | It pauses too, and tries the same record again after the next poll, if the check returns `true`. The records after it wait. |

The consumer stays in its group, so Kafka does not give its partitions to another one.

> **Warning**
> A record that always fails is tried again for ever, and blocks those after it. Handle such an error in the route, for example with [onException](../../../manual/exception-clause.md) and `handled`, or with a [Dead Letter Channel](dead-letter-channel.md).

> **Note**
> With `consumersCount` greater than `1`, each consumer thread gets its own copy of the listener, with the same check. A route also works with a copy when another running route already uses the same listener bean. In both cases, a subclass of `KafkaConsumerListener` must override `newInstance()` to return a new instance of its own type, or the route fails to start. Give each route its own listener: a listener holds one check.

## Options

The Pausable eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **consumerListener** | **Required** The consumer listener to use for pausing and resuming the consumer. |  | ConsumerListener |
| **untilCheck** | **Required** Predicate to evaluate whether the processing can resume. Returns true if consumption can resume, or false otherwise. When the predicate is called depends on the component. |  | Predicate |

## Message Body

The message body at each side of the Pausable EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Pauses the consumer while the condition holds: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## See Also

-   [Circuit Breaker](circuitBreaker-eip.md), to stop calling a system that is down, for all components
    
-   [Route Policy](../../../manual/route-policy.md), to stop or suspend a whole route
    
-   [Resume Strategies](resume-strategies.md), to go on at the right place after a restart