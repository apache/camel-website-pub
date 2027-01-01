# Receiving Messages in a Java Class

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With `@Consume` on a method, Camel calls the method for each message. No route is needed. This is also called _POJO consuming_.

```java
@BindToRegistry("orders")
public class OrderService {

    @Consume("jms:queue:orders")
    public void onOrder(String body, @Header("customer") String customer) {
        LOG.info("Order of {}: {}", customer, body);
    }
}
```

It does the same as this route:

```java
from("jms:queue:orders")
    .bean(OrderService.class, "onOrder");
```

The parameters get their values as in every [Java method that Camel calls](bean-binding.md): the first one is the body, and the others need an annotation. When the sender waits for an answer, the return value is the answer.

The class must be a bean that Camel knows: with `@BindToRegistry` for Camel Main and the Camel CLI, or a bean of Spring Boot (`@Component`) or Quarkus (`@ApplicationScoped`).

## Errors

> **Warning**
> The method is not part of a route, so there is no [error handler](error-handler.md), no [`onException`](exception-clause.md) and no redelivery.

When the method throws an exception, it goes back to the endpoint. SEDA logs a warning, and the message is lost. With `direct`, the caller gets the exception. A broker can deliver the message again, when the endpoint uses transactions. So for messages that must not get lost, use a route.

## Only some messages

With `predicate`, the method gets only the messages for which a [Simple](../components/4.22.x/languages/simple-language.md) expression is true:

```java
@Consume(value = "seda:orders", predicate = "${header.total} > 1000")
public void onBigOrder(String body) {
    LOG.info("Big: {}", body);
}

@Consume(value = "seda:orders", predicate = "${header.total} <= 1000")
public void onOrder(String body) {
    LOG.info("Normal: {}", body);
}
```

The first method that fits gets the message. A message that no method wants is dropped, without an error.

## The endpoint from the configuration

Use a [property placeholder](using-propertyplaceholder.md) in the URI:

```java
@Consume("{{orders.queue}}")
public void onOrder(String body) {
```

When one class is used for several beans, each with its own endpoint, the bean can say the URI itself. `property` is the name of the getter, without `get`:

```java
public class OrderService {

    private final String queue;

    public OrderService(String queue) {
        this.queue = queue;
    }

    public String getQueue() {
        return queue;
    }

    @Consume(property = "queue")
    public void onOrder(String body) {
        LOG.info("Order from {}: {}", queue, body);
    }
}
```

```java
@BindToRegistry
public class OrderBeans {

    @BindToRegistry(beanPostProcess = true)
    public OrderService shop() {
        return new OrderService("jms:queue:shop");
    }

    @BindToRegistry(beanPostProcess = true)
    public OrderService web() {
        return new OrderService("jms:queue:web");
    }
}
```

`beanPostProcess = true` is needed, so Camel looks for `@Consume` and other annotations in the bean that the method returns.

> **Note**
> This does not work for a bean whose properties are set with `camel.beans`, or in YAML or XML, as Camel reads the URI before it sets them ([CAMEL-29079](https://issues.apache.org/jira/browse/CAMEL-29079)). Use a placeholder for these.

`@Produce` has this attribute too.

`property` can also be left out. Then Camel looks for a getter with the name of the method: for `onOrder`, these are `getOnOrderEndpoint`, `getOnOrder`, `getOrderEndpoint` and `getOrder`.