# Type Converter

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

You say which type you want, and Camel converts the value to it. A _type converter_ is a small Java method that does this for two types. Camel has hundreds of them, so you do not need to know if a body is a file, a stream or an array of bytes.

## Example

This route reads a file and converts it to an XML document:

**Java**

```java
from("file:inbox")
    .convertBodyTo(Document.class)
    .to("direct:order");
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <convertBodyTo type="org.w3c.dom.Document"/>
    <to uri="direct:order"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - convertBodyTo:
            type: org.w3c.dom.Document
        - to:
            uri: direct:order
```

Often you do not have to write anything, as Camel also converts by itself:

-   A bean method with a parameter of the type `String` gets the body as text, whatever it was. See [Bean Binding](bean-binding.md).
    
-   A component gets the body in the type that it needs. The File component writes text, bytes and streams.
    
-   `${bodyAs(String)}` converts in the [Simple](../components/4.22.x/languages/simple-language.md) language.
    

In your own Java code, ask the message for the type: `message.getBody(Document.class)`.

## What Camel Converts

 
| From | To |
| --- | --- |
| `String`, `byte[]`, `InputStream`, `Reader`, `File` | `String`, `byte[]`, `InputStream`, and also `org.w3c.dom.Document` when it is XML |
| `org.w3c.dom.Document` | `String`, `byte[]`, `InputStream`, `Source` |
| `String` | Numbers, `Boolean` (only `true` and `false`), an `enum`, and a `Duration` such as `5s` |
| A number | Other types of numbers |
| An array | A `List` |
| Any object | `String`, with its `toString()` method when there is nothing better |

A JAR can bring more of them, such as `camel-cxf` or `camel-netty`.

> **Warning**
> Camel converts a number to a smaller type without an error. `12.7` as an `Integer` is `12`, and `99999999999` as an `Integer` is `1215752191`. Use a `Long` for numbers that can be so large.

### JSON and Your Own Classes

A type converter does not turn JSON into an object of your class. Use [Unmarshal](../components/4.22.x/eips/unmarshal-eip.md) with a data format such as [Jackson 3](../components/4.22.x/dataformats/jackson3-dataformat.md).

You can also turn on a type converter in `camel-jackson` or `camel-jackson3` that does it:

```properties
camel.main.globalOptions[CamelJacksonEnableTypeConverter] = true
camel.main.globalOptions[CamelJacksonTypeConverterToPojo] = true
```

### Lists

Java does not know at runtime what is in a `List`. So Camel cannot convert a list of one type to a list of another type: `getBody(List.class)` returns the list as it is. Convert the elements in a [Processor](processor.md) or a bean.

## When It Does Not Work

There are two methods, and they differ when there is no converter:

  
|  | `getBody(type)` | `getMandatoryBody(type)` |
| --- | --- | --- |
| There is no converter for the two types | `null` | `InvalidPayloadException`, which says why |
| The body is `null` | `null` | `InvalidPayloadException` |
| The converter fails, such as `abc` as an `Integer` | `TypeConversionException` | `InvalidPayloadException` |

So when `getBody` gives you `null`, and you do not know why, use `getMandatoryBody`. The cause of the exception is then such as `No type converter available to convert from type: java.lang.String to the required type: com.acme.Order`.

The [Convert Body To](../components/4.22.x/eips/convertBodyTo-eip.md) EIP fails too, unless you turn off its option `mandatory`.

## Writing Your Own

Write a class with the annotation `@Converter`, and a method for each conversion with the same annotation. The parameter is the type it converts from, and the return type is what it converts to:

_Java-only: type converters for an order_

```java
@BindToRegistry
@Converter
public class OrderConverters implements TypeConverters {

    @Converter
    public static Order toOrder(String text) {
        String[] parts = text.split(";");
        return new Order(parts[0], Integer.parseInt(parts[1]));
    }

    @Converter
    public static String toText(Order order) {
        return order.getProduct() + ";" + order.getAmount();
    }
}
```

Now `pen;3` can be an `Order` everywhere: in `convertBodyTo(Order.class)`, in `getBody(Order.class)`, and as the parameter of a bean method.

-   Many threads can call a method at the same time, so do not keep values in fields.
    
-   A second parameter of the type `Exchange` is optional. With it you can use, for example, the character set: `ExchangeHelper.getCharset(exchange)`.
    
-   When a method returns `null`, Camel takes this as "cannot convert", and does not call the method again. When `null` is a good answer, say `@Converter(allowNull = true)`.
    

## How Camel Finds Your Converters

 
| With | Do this |
| --- | --- |
| Camel Main | Let the class implement `TypeConverters`, and make it a bean, such as with `@BindToRegistry` as above |
| Spring Boot | The same, with `@Component` in place of `@BindToRegistry` |
| Quarkus | Only the annotation `@Converter` is needed |
| Camel CLI | Only the annotation `@Converter` is needed |
| A JAR for other applications | Say `@Converter(generateLoader = true)`, and add the [Camel Component Maven Plugin](camel-component-maven-plugin.md) to the build. It writes a class that loads the converters, and the file `META-INF/services/org/apache/camel/TypeConverterLoader`. Camel finds this in every JAR. |
| Java code | `context.getTypeConverterRegistry().addTypeConverters(new OrderConverters())` |

### In a Fat JAR

Each Camel JAR has a file `META-INF/services/org/apache/camel/TypeConverterLoader`. When you build one big JAR, only one of these files is left, unless the build merges them. Then even `String` to `Integer` does not work, and Camel logs a warning at startup.

Use the goal `camel:prepare-fatjar` of the [Camel Maven Plugin](camel-maven-plugin.md), which merges them.

### Scanning the Classpath

An old JAR may have a file `META-INF/services/org/apache/camel/TypeConverter`, with names of packages or classes. Camel does not read it by default, and logs a warning. To use it, set `camel.main.loadTypeConverters = true`.

## For Writers of Components

The converters of Camel itself use `@Converter(generateBulkLoader = true)`. All the converters of a Maven module are then in one generated class, with plain `instanceof` checks, which is the fastest way. Use it on all the converter classes of the module.

-   Fallback converters are not possible with it.
    
-   The order matters when two methods convert to the same type, and one of them takes a more special type. Give the special one the lower number. In `camel-xml-jaxp`, a `Document` is also a `Node`, so it comes first:
    

_Java-only: the order of two converters_

```java
@Converter(order = 5)
public DOMSource toDOMSource(Document document) { ... }

@Converter(order = 6)
public DOMSource toDOMSource(Node node) { ... }
```

### Fallback Converters

A _fallback_ converter is for many types at once. Camel asks it last, when no other converter fits. It returns `null` when it cannot help. This one looks at the body in a `GenericFile`, and converts that:

_Java-only: a fallback converter_

```java
@Converter(fallback = true)
public static <T> T convertTo(
        Class<T> type, Exchange exchange, Object value, TypeConverterRegistry registry) {

    if (value instanceof GenericFile<?> file) {
        Object body = file.getBody();
        TypeConverter converter = registry.lookup(type, body.getClass());
        if (converter != null) {
            return converter.convertTo(type, exchange, body);
        }
    }
    return null;
}
```

## The Registry of Converters

All converters are in the `TypeConverterRegistry`. You can ask it if there is a converter for two types, first the one you want, and then the one you have:

```java
TypeConverterRegistry registry = context.getTypeConverterRegistry();
TypeConverter converter = registry.lookup(Document.class, InputStream.class);
```

Camel can count how often converters are used, and how often there was none. It is off by default, as it costs a little time. Turn it on before Camel starts, and see the numbers in [JMX](jmx.md):

```properties
camel.main.typeConverterStatisticsEnabled = true
```