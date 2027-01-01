# Sending Messages from a Java Class

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Your own class can send messages to any [endpoint](endpoint.md). This is also called _POJO producing_.

```java
@BindToRegistry("shop")
public class Shop {

    @Produce("jms:queue:orders")
    ProducerTemplate orders;

    public void buy(String item) {
        orders.sendBody(item);
    }
}
```

`sendBody` does not wait for an answer, and `requestBody` does. See [ProducerTemplate](producertemplate.md) for all methods.

The class must be a bean that Camel knows: with `@BindToRegistry` for Camel Main and the Camel CLI, or a bean of Spring Boot (`@Component`) or Quarkus (`@ApplicationScoped`).

> **Note**
> This call is not part of a route, so [error handlers](error-handler.md) and [`onException`](exception-clause.md) do not apply. When sending fails, your code gets the exception. To let a route handle the errors, send to a `direct` endpoint of a route.

## What you can inject

 
| Field | What for |
| --- | --- |
| `@Produce("jms:queue:orders") ProducerTemplate` | Send to this endpoint |
| `@Produce("jms:queue:orders") FluentProducerTemplate` | The same, for messages with headers: `orders.withBody(item).withHeader("customer", name).send()` |
| `@Produce ProducerTemplate` | Say the endpoint in each call |
| `@Produce("jms:queue:orders") OrderApi` | An interface of your own, as below |
| `@EndpointInject("jms:queue:orders") Endpoint` | The endpoint itself |

The URI can be a [property placeholder](using-propertyplaceholder.md), such as `{{orders.queue}}`.

## Hide Camel behind an interface

Your code can call an interface of its own, and know nothing of Camel. This is also easy to replace in a unit test:

```java
public interface OrderApi {

    // sends the item, and waits for the answer
    String price(String item);

    // sends the item, and does not wait
    @InOnly
    void buy(@Body String item, @Header("customer") String customer);
}
```

```java
@BindToRegistry("shop")
public class Shop {

    @Produce("jms:queue:orders")
    OrderApi orders;

    public void buyPen() {
        orders.buy("pen", "Ann");
    }
}
```

-   The parameter is the body, and the answer is the return value.
    
-   Two or more parameters need `@Body`, `@Header`, `@Variable` or `@ExchangeProperty`. Without them, the body is an array with all values.
    
-   When the call fails, the method throws the exception.
    

> **Caution**
> A method waits for an answer also when it is `void`. With JMS, it then fails after 20 seconds when nobody answers. Set `@InOnly` on each method that only sends.

To make such an object without the annotation, use `ProxyBuilder`:

```java
OrderApi orders = new ProxyBuilder(context)
    .endpoint("jms:queue:orders")
    .build(OrderApi.class);
```

## With or without an answer

`@InOnly` and `@InOut` set the [exchange pattern](exchange-pattern.md) of a method. Without one of them, it is `InOut`.

On the interface, they are for all of its methods. A method can still have its own:

```java
@InOnly
public interface OrderApi {

    void buy(String item);

    void cancel(String item);

    @InOut
    String price(String item);
}
```

An annotation of your own can set the pattern too, with `@Pattern`:

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
@Pattern(ExchangePattern.InOnly)
public @interface FireAndForget {
}
```