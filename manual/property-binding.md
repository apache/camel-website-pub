# Property Binding

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

_Property binding_ is how Camel takes a name and a text, such as from `application.properties`, and sets the option of a Java object with it. It converts the text to the type of the option, and can also find or create other objects.

## Example

```properties
# an option of a component
camel.component.kafka.brokers = kafka1:9092,kafka2:9092

# create a bean, and set its options
camel.beans.shop = #class:com.acme.Shop
camel.beans.shop.name = The Shop
camel.beans.shop.size = 5
camel.beans.shop.owner.name = Ann
```

The first line does the same as this Java code:

```java
KafkaComponent kafka = context.getComponent("kafka", KafkaComponent.class);
kafka.setBrokers("kafka1:9092,kafka2:9092");
```

You can use the same names and values in these places:

-   `application.properties`, for `camel.component...`, `camel.beans...` and others, see [Camel Main](camel-main.md)
    
-   The `properties` of a bean in the [YAML DSL](../components/4.22.x/others/yaml-dsl.md) and XML DSL
    
-   The options in an endpoint URI
    

Spring Boot and Quarkus set the options of components in their own way. `#bean:` works there too.

## The Name

 
| Name | What it sets |
| --- | --- |
| `size` | The option, with the method `setSize`. When there is none, with a method such as `withSize` that returns the object. |
| `owner.name` | The option `name` of the object in the option `owner`. When this is empty, Camel creates the object first. |
| `labels[color]` | The key `color` of the `Map` in the option `labels` |
| `cities[0]` | The first element of the `List`. `cities[last]` is the last one. |
| `staff[0].name` | An option of the first element |
| `?size` | Only when the object has this option. Without the `?`, an option that does not exist is an error. |

-   `max-orders` is the same as `maxOrders`.
    
-   Start a list with 0. With `cities[2]` alone, the first two are `null`.
    
-   You cannot set a `List` with one line such as `Oslo,Rome`. Write a line for each element.
    

## The Value

 
| Value | What it is |
| --- | --- |
| `5`, `true`, `5s`, `com.acme.Shop` | Text, which Camel converts to the type of the option, such as a number, a duration or a class. See [Type Converter](type-converter.md). |
| `{{shop.size}}` | A [property placeholder](using-propertyplaceholder.md) |
| `#bean:bob` | The bean with this name in the [registry](registry.md). `#bob` is the same. |
| `#type:com.acme.Owner` | The bean of this type. There must be only one. |
| `#autowired` | The bean of the type that the option has. There must be only one. |
| `#class:com.acme.Shop` | A new object of this class |
| `#property:shop.name` | The value of the property with this key |
| `#valueAs(int):123` | The value as this type. It is only needed when the option can be anything, such as an `Object` or the value of a map. |

### Creating an Object

 
| Value | Created with |
| --- | --- |
| `#class:com.acme.Shop` | The constructor without arguments. When there is none, the static method `builder()` or `newBuilder()` of the class. |
| `#class:com.acme.Shop('The Shop', 5, true)` | A constructor with arguments |
| `#class:com.acme.Shop#create('The Shop', 5)` | A static method of the class |
| `#class:com.acme.Shop#com.acme.Factory:create('The Shop')` | A static method of another class |
| `#class:com.acme.Shop#myFactory:create('The Shop')` | A method of a bean in the registry |

There are examples in [Beans in application.properties](camel-main.md#_specifying_custom_beans).

## In Java Code

This is for writers of components and tools. `PropertyBindingSupport` does the same for any object:

_Java-only: setting the options of an object_

```java
Shop shop = new Shop();

PropertyBindingSupport.build()
    .withCamelContext(context)
    .withTarget(shop)
    .withProperty("name", "The Shop")
    .withProperty("size", "5")
    .withProperty("owner", "#class:com.acme.Owner")
    .withProperty("owner.name", "Ann")
    .bind();
```

`bind()` returns `false` when an option could not be set. To get an exception, add `withMandatory(true)`. For names in upper or lower case, add `withIgnoreCase(true)`. When you have the options in a `Map`, use `withProperties`.

When an object is made by a builder class, bind the options to the builder, and get the object from `build`:

_Java-only: creating an object with its builder_

```java
Driver driver = PropertyBindingSupport.build()
    .withCamelContext(context)
    .withTarget(new DriverBuilder())
    .withFluentBuilder(true)
    .withProperty("url", "localhost:1234")
    .withProperty("username", "scott")
    .build(Driver.class);
```

This calls the method `build` of the `DriverBuilder`. For another name, use `build(Driver.class, "create")`.

## See Also

-   [Camel Main](camel-main.md), with the names of all the options in `application.properties`
    
-   [Property placeholders](using-propertyplaceholder.md)
    
-   [Registry](registry.md)