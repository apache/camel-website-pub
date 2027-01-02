# Property placeholders

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A _property placeholder_ is a name in double curly braces, such as `{{orders.dir}}`. Camel puts the value of the property there. So you can run the same routes on your laptop and in production, with other folders, hosts and passwords.

## Example

The values are in `application.properties`:

```properties
orders.dir = /var/orders/inbox
```

The route takes the folder from there, and looks in it every 5 seconds, unless you set `orders.delay`:

**Java**

```java
from("file:{{orders.dir}}?delay={{orders.delay:5000}}")
    .log("New order in {{orders.dir}}");
```

**XML**

```xml
<route>
    <from uri="file:{{orders.dir}}?delay={{orders.delay:5000}}"/>
    <log message="New order in {{orders.dir}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:{{orders.dir}}
      parameters:
        delay: "{{orders.delay:5000}}"
      steps:
        - log:
            message: "New order in {{orders.dir}}"
```

You can use placeholders almost everywhere: in endpoint URIs, in the options of [EIPs](../components/4.22.x/eips/enterprise-integration-patterns.md), in expressions, in beans, and in the values of other properties.

> **Tip**
> In YAML, put quotes around a value that starts with a placeholder. Without them, `{` is the start of a YAML map.

## All the Forms

 
| Write | To get |
| --- | --- |
| `{{key}}` | The value. When there is none, the application does not start. |
| `{{key:5000}}` | The value, or `5000` when there is none |
| `{{?key}}` | The value, or no option at all. See [Optional Values](#_using_optional_property_placeholders). |
| `{{!key}}` | `false` when the value is `true`, and the other way around. See [The Opposite of a Boolean](#_reverse_a_boolean_value). |
| `{{key?nested=false}}` | The value as it is, also when it has `{{` in it. See [Text With Curly Braces](#_escaping_a_property_placeholder). |
| `{{env:HOME}}`, `{{base64:key}}`, `{{hashicorp:...}}` | The result of a function, such as a secret from a vault. See [Property Placeholder Functions](property-placeholder-functions.md) and [Secrets and Vaults](vaults.md). |

Do not put spaces in the braces: `{{ key }}` looks for a property with spaces in its name, and fails.

## Where the Value Comes From

Camel takes the first one that it finds:

1.  An environment variable. For `order.size`, this is `ORDER_SIZE`: in capital letters, and with `_` for each dot and dash.
    
2.  A JVM system property, such as `-Dorder.size=10`
    
3.  The properties of the application, such as `application.properties`. See [Where Properties Are Loaded From](camel-main.md#_where_properties_are_loaded_from). Spring Boot and Quarkus use their own configuration here.
    
4.  The default value in the placeholder
    

> **Warning**
> An environment variable wins also when you did not think of it. A property with the name `home`, `user` or `path` gets the value of `HOME`, `USER` or `PATH`. Use names with a dot, such as `orders.home`.

To take the values from another place, such as a database, write a class that implements `PropertiesSource`, and add it in a [configuration class](camel-main.md#_configuration_classes):

_Java-only: a source of properties_

```java
public class ShopConfiguration implements CamelConfiguration {

    @Override
    public void configure(CamelContext context) {
        context.getPropertiesComponent().addPropertiesSource(new ShopProperties());
    }

    public static class ShopProperties implements PropertiesSource {

        @Override
        public String getName() {
            return "shop";
        }

        @Override
        public String getProperty(String name) {
            // look up the value, and return null when there is none
            return "shop.city".equals(name) ? "Aarhus" : null;
        }
    }
}
```

With Spring Boot, a `PropertiesSource` bean is enough. With Camel Main and Camel CLI it is not, as Camel looks for such beans before yours are created.

Implement `LoadablePropertiesSource` instead to load all the properties at once when Camel starts. A JAR can bring its own source with the file `META-INF/services/org/apache/camel/properties-source-factory`, which has the line `class=` and the name of the class.

## ConfigMaps and Secrets in Kubernetes

When a ConfigMap or Secret is mounted as a folder in the container, each key is a file. Tell Camel where the folders are, with commas between them:

```properties
camel.main.cloud-properties-location = /etc/camel/conf.d/_secrets/my-secret
```

With a Secret that has the key `db-password`, there is a file with this name, and you can use `{{db-password}}` in the routes. When a file name ends with `.properties`, Camel loads all the properties in it.

This works with Camel Main and Camel CLI. To read them from the Kubernetes API, without mounting them, see [Kubernetes functions](property-placeholder-functions.md#_using_kubernetes_property_placeholder_functions).

## Optional Values

With `?` before the key, an endpoint does not get the option when there is no value. The default of the component is then used, and you do not have to know it:

**Java**

```java
from("direct:save")
    .to("file:outbox?bufferSize={{?orders.buffer}}");
```

**XML**

```xml
<route>
    <from uri="direct:save"/>
    <to uri="file:outbox?bufferSize={{?orders.buffer}}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:save
      steps:
        - to:
            uri: file:outbox
            parameters:
              bufferSize: "{{?orders.buffer}}"
```

## The Opposite of a Boolean

With `!` before the key, `true` becomes `false`. Here one property decides which of two routes starts:

```properties
orders.ftp = true
```

**Java**

```java
from("ftp:shop.acme.com/orders").autoStartup("{{orders.ftp}}")
    .to("direct:order");

from("jms:queue:orders").autoStartup("{{!orders.ftp}}")
    .to("direct:order");
```

**XML**

```xml
<routes>
    <route autoStartup="{{orders.ftp}}">
        <from uri="ftp:shop.acme.com/orders"/>
        <to uri="direct:order"/>
    </route>
    <route autoStartup="{{!orders.ftp}}">
        <from uri="jms:queue:orders"/>
        <to uri="direct:order"/>
    </route>
</routes>
```

**YAML**

```yaml
- route:
    autoStartup: "{{orders.ftp}}"
    from:
      uri: ftp:shop.acme.com/orders
      steps:
        - to:
            uri: direct:order
- route:
    autoStartup: "{{!orders.ftp}}"
    from:
      uri: jms:queue:orders
      steps:
        - to:
            uri: direct:order
```

## Passwords and Special Characters

The value becomes a part of the endpoint URI. There, `&`, `+` and `%` have a meaning of their own, so a password such as `a&b+c%d` breaks the URI. Put it in `RAW(...)`, and Camel takes it as it is:

**Java**

```java
from("ftp:shop.acme.com/orders?username=scott&password=RAW({{ftp.password}})")
    .to("direct:order");
```

**XML**

```xml
<route>
    <from uri="ftp:shop.acme.com/orders?username=scott&amp;password=RAW({{ftp.password}})"/>
    <to uri="direct:order"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: ftp:shop.acme.com/orders
      parameters:
        username: scott
        password: "RAW({{ftp.password}})"
      steps:
        - to:
            uri: direct:order
```

See [URIs](endpoint.md) for more. When you set the password on the component, such as `camel.component.ftp...` in `application.properties`, it is not a part of a URI, and you do not need `RAW`.

## Looking Up a Value for Each Message

Camel replaces a placeholder _once_, when it creates the route. When the value changes later, the route keeps the old one until it is created again, such as by a [context reload](context-reload.md).

To look up the value for each message, use the function `properties` of the [Simple](../components/4.22.x/languages/simple-language.md) language. A part of the key can then come from the message. This route greets in the language of the header `lang`:

```properties
greet.en = Hello
greet.da = Hej
```

**Java**

```java
from("direct:greet")
    .setBody(simple("${properties:greet.${header.lang}:Hi} ${body}"))
    .log("${body}");
```

**XML**

```xml
<route>
    <from uri="direct:greet"/>
    <setBody>
        <simple>${properties:greet.${header.lang}:Hi} ${body}</simple>
    </setBody>
    <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:greet
      steps:
        - setBody:
            expression:
              simple:
                expression: "${properties:greet.${header.lang}:Hi} ${body}"
        - log:
            message: "${body}"
```

`Hi` is the default, for a language that has no property.

> **Note**
> A property is not an _exchange property_. These belong to one message, see [Exchange](exchange.md).

## Properties That Use Other Properties

The value of a property can have placeholders too:

```properties
shop.host = shop.acme.com
shop.orders = https://{{shop.host}}/orders
```

`{{shop.orders}}` is then `https://shop.acme.com/orders`.

## Text With Curly Braces

Other tools, such as Mustache, use double curly braces as well. Camel would look for a property with that name, and fail. There are two ways to keep them:

-   In the properties file, put a backslash before them. The file needs two backslashes for one:
    
    ```properties
    greeting = Hello \\{{name\\}}
    ```
    
-   In the route, add `?nested=false` to the key, such as `{{greeting?nested=false}}`. Camel then takes the value as it is. This is for all the placeholders of the same text. To do this for all properties, set `camel.component.properties.nested-placeholder=false`.
    

In the text of a route, escape them with one backslash: `\{{name\}}`. A Java string needs two.

> **Warning**
> Do not build the text of a route from data that comes from outside, such as a database. Any `{{` in it is taken as a placeholder. Put the data in the body or in a header instead.

## In Java Code

In your own beans, let Camel set a field with [`@PropertyInject`](bean-integration.md). In other code, ask the `CamelContext`:

_Java-only: getting values in a processor_

```java
from("direct:start")
    .process(exchange -> {
        CamelContext context = exchange.getContext();

        // one property, which may not be there
        Optional<String> city
            = context.getPropertiesComponent().resolveProperty("shop.city");

        // a text with placeholders
        String text = context.resolvePropertyPlaceholders("Orders of {{shop.city}}");

        exchange.getMessage().setBody(text);
    });
```

-   `loadProperties()` of `getPropertiesComponent()` returns all the properties.
    
-   `addOverrideProperty` changes a value while Camel is running. Only `${properties:...}` and new routes see it.
    
-   [ProducerTemplate](producertemplate.md) and [ConsumerTemplate](consumertemplate.md) take placeholders in the endpoint too, such as `template.sendBody("{{shop.orders}}", order)`.
    

## In XML

A placeholder can be in every attribute, also when the option is a number or `true` and `false`:

_XML-only: a placeholder for a boolean option_

```xml
<multicast stopOnException="{{stop}}">
  ...
</multicast>
```

The old `prop:` attributes are not supported. For applications made of Spring XML files, see [Spring XML](spring-xml-extensions.md#_bridging_spring_and_camel_property_placeholders).

## See Also

-   [Property Placeholder Functions](property-placeholder-functions.md), for environment variables, Kubernetes and your own functions
    
-   [Secrets and Vaults](vaults.md)
    
-   [Properties](../components/4.22.x/properties-component.md) component, with all its options
    
-   [Camel Main](camel-main.md)