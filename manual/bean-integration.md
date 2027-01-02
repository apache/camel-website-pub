# Annotations for Java Classes

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With annotations, your Java classes get what they need from Camel, such as a value of `application.properties`, a bean, or an endpoint to send messages to.

## Example

_Java-only: a route class with a property and a bean_

```java
public class OrderRoute extends RouteBuilder {

    @PropertyInject(value = "shop.name", defaultValue = "Books")
    private String shop;

    @BeanInject
    private Discount discount;

    @Override
    public void configure() {
        from("direct:order")
            .log("New order in " + shop)
            .bean(discount, "price");
    }
}
```

Camel sets the fields before it calls `configure()`.

## All Annotations

 
| Annotation | What you get |
| --- | --- |
| `@PropertyInject` | [A property](#_using_propertyinject) |
| `@BeanInject` | [A bean](#_using_beaninject) of the [Registry](registry.md) |
| `@BeanConfigInject` | [Many properties](#_many_properties_in_one_object) in one object |
| `@EndpointInject` | An endpoint, or a template that sends to it. See [Sending Messages from a Java Class](pojo-producing.md). |
| `@Produce` | A template, or your own interface, to send messages. See [Sending Messages from a Java Class](pojo-producing.md). |
| `@Consume` | The method is called for each message of an endpoint. See [Receiving Messages in a Java Class](pojo-consuming.md). |
| `@BindToRegistry` | The other way around: it adds an object to the [Registry](registry.md) |
| `@DynamicRouter`, `@RecipientList`, `@RoutingSlip` | The method says where the message goes. See the [Dynamic Router](../components/4.22.x/eips/dynamicRouter-eip.md), [Recipient List](../components/4.22.x/eips/recipientList-eip.md) and [Routing Slip](../components/4.22.x/eips/routingSlip-eip.md). |

## Where They Work

They work in the classes that Camel, or Spring Boot, creates for you:

-   Route classes that are found, or that you add to Camel Main
    
-   Classes with `@BindToRegistry`, and beans of Spring Boot
    

They do not work in an object that you create yourself with `new`, also not in a `RouteBuilder` for `context.addRoutes(new OrderRoute())`. The fields are then `null`, and there is no error. In a `RouteBuilder`, call `propertyInject("shop.name", String.class)` in `configure()` instead.

You can have them on a field, on a setter, and on a parameter of a method with `@BindToRegistry`:

_Java-only: create a bean with a property and another bean_

```java
@BindToRegistry("orderService")
public OrderService orderService(
        @PropertyInject("shop.name") String shop,
        @BeanInject Discount discount) {
    return new OrderService(shop, discount);
}
```

> **Warning**
> They do not work on the parameters of a constructor. A class with `@BindToRegistry` needs a public constructor without parameters. Without it, the bean is not created, and the log has a `WARN` with the name of the class.

With Spring Boot you can also use `@Autowired`, and with Quarkus `@Inject`, to get the beans and the objects of Camel, such as a `ProducerTemplate`.

## Properties

 
| Annotation | What you get |
| --- | --- |
| `@PropertyInject("shop.name")` | The value of `shop.name`. When there is none, Camel does not start. |
| `@PropertyInject(value = "shop.name", defaultValue = "Books")` | `Books` when there is no value |
| `@PropertyInject("Welcome to {{shop.name}}")` | A text with values in it |

-   The field can have another type, such as `int` or `boolean`.
    
-   For a time such as `5s`, use a `Duration`. A `long` gives an error.
    

### Lists and Maps

Set a `separator` for a property with more than one value:

```properties
shop.hosts = web1, web2, web3
shop.ports = web=80,mail=25
```

_Java-only: a list, numbers by name_

```java
@PropertyInject(value = "shop.hosts", separator = ",")
private List<String> hosts;

@PropertyInject(value = "shop.ports", separator = ",")
private Map<String, Integer> ports;
```

The spaces around a value are removed. You can also use an array, such as `String[]` or `int[]`, or a `Set`.

## Many Properties in One Object

When a class needs many properties, give them the same first part, and get them all in one object:

```properties
discount.percent = 15
discount.max-price = 300
```

_Java-only: a class with setters, and where it is used_

```java
public class DiscountConfig {

    private int percent;
    private int maxPrice;

    // getters and setters
}

public class OrderRoute extends RouteBuilder {

    @BeanConfigInject("discount")
    private DiscountConfig config;
```

`maxPrice` gets the value of `max-price`. For how names and values are matched, see [Property Binding](property-binding.md).

## Beans

 
| Annotation | What you get |
| --- | --- |
| `@BeanInject` | The bean with the type of the field. When there is none, or more than one, Camel does not start. The error is `No bean could be found in the registry for` with the type, also when there are two. |
| `@BeanInject("tax")` | The bean with this name |

For how to add a bean, see [Registry](registry.md).