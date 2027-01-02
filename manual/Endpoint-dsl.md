# Endpoint DSL

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With the Endpoint DSL, you write an endpoint in Java with a method for each option, and not as a text. Your editor completes the options, and the compiler finds a wrong name. It is for the Java DSL only.

## Example

This is a route with a URI:

_Java-only: the options are in a text_

```java
public class OrderRoute extends RouteBuilder {

    @Override
    public void configure() {
        from("ftp:shop@ftp.acme.com/orders?password=RAW(sec+ret%42)&delete=true"
                + "&ftpClient.dataTimeout=30000")
            .to("file:orders?fileExist=Append");
    }
}
```

And the same with the Endpoint DSL. Extend `EndpointRouteBuilder`:

_Java-only: a method for each option_

```java
import org.apache.camel.builder.endpoint.EndpointRouteBuilder;
import org.apache.camel.component.file.GenericFileExist;

public class OrderRoute extends EndpointRouteBuilder {

    @Override
    public void configure() {
        from(ftp("ftp.acme.com/orders").username("shop").password("sec+ret%42")
                .delete(true)
                .advanced().ftpClientParameters("dataTimeout", 30000))
            .to(file("orders").fileExist(GenericFileExist.Append));
    }
}
```

-   There is a method for each component, such as `ftp`, `kafka` and `jms`.
    
-   A consumer and a producer have different options. In a `from`, you only see the ones of a consumer.
    
-   The rare options are behind `advanced()`. With `basic()`, you go back.
    
-   Write a password as it is, also when it has a `+` or a `%`. A URI needs `RAW(...)` for this.
    
-   An option with the value `null` counts as not set.
    
-   A placeholder is a text: `.password("{{ftp.password}}")`. For an option that is not a text, there is a second method that takes one, such as `.delete("{{ftp.delete}}")`.
    

Add this to the project:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-endpointdsl</artifactId>
</dependency>
```

With Spring Boot, it is `camel-endpointdsl-starter`. The components themselves are not in it, so you also need, such as here, `camel-ftp` and `camel-file`. With Camel CLI, use `camel run OrderRoute.java --dep=camel:endpointdsl`.

## Header Names

The names of the headers of each component are methods too:

_Java-only: headers of the file and Kafka components_

```java
from(direct("orders"))
    .setHeader(headers().file().fileName(), simple("${header.id}.txt"))
    .setHeader(headers().kafka().kafkaKey(), simple("${header.id}"))
    .to(file("orders"));
```

The description of a header says if it is for a consumer or a producer. Outside an `EndpointRouteBuilder`, use `EndpointHeaderBuilders` of the package `org.apache.camel.builder.endpoint`, such as `EndpointHeaderBuilders.kafka().kafkaKey()`.

## Two Components of the Same Kind

You can have two [components](component.md) of the same kind with their own name, such as for two JMS brokers. The name is then the first parameter:

_Java-only: from one JMS broker to the other_

```java
from(jms("warehouse", "orders").concurrentConsumers(5))
    .to(jms("shop", "confirmed"));
```

## Outside a Route

In other classes, use the static methods of `StaticEndpointBuilders`, such as to send a message with a [ProducerTemplate](producertemplate.md):

_Java-only: send a message to Kafka_

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.FluentProducerTemplate;
import org.apache.camel.Produce;
import org.apache.camel.builder.EndpointProducerBuilder;

import static org.apache.camel.builder.endpoint.StaticEndpointBuilders.kafka;

@BindToRegistry("orderSender")
public class OrderSender {

    private final EndpointProducerBuilder orders
        = kafka("orders").clientId("shop").compressionCodec("gzip");

    @Produce
    private FluentProducerTemplate producer;

    public void send(String order) {
        producer.withBody(order).to(orders).send();
    }
}
```

`orders` is not an endpoint yet, only the text and options for one. So you can make it before Camel starts, and Camel creates the endpoint when you send the first message. To get the endpoint yourself, use `resolve`:

_Java-only: get the endpoint_

```java
Endpoint endpoint = kafka("orders").clientId("shop").resolve(context);
```

> **Tip**
> For the options of a component, there is the [Component DSL](java-dsl-builders.md#_component_dsl).