# Route Template Bean Binding

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Route Template](route-template.md)

Routes from the same template often need their own object, such as a client with the address of this route. A template can create it, with the parameters of the route. No other route can use it, and it goes away with the route.

## Example

In this template, each shop has its own discount:

**Java**

```java
routeTemplate("shop")
    .templateParameter("name")
    .templateParameter("percent", "10")
    .templateBean("discount")
        .typeClass(Discount.class)
        .property("percent", "{{percent}}")
    .end()
    .from("direct:{{name}}")
        .bean("{{discount}}", "price");
```

**XML**

```xml
<routeTemplate id="shop">
    <templateParameter name="name"/>
    <templateParameter name="percent" defaultValue="10"/>
    <templateBean name="discount" type="com.acme.Discount">
        <properties>
            <property key="percent" value="{{percent}}"/>
        </properties>
    </templateBean>
    <route>
        <from uri="direct:{{name}}"/>
        <bean ref="{{discount}}" method="price"/>
    </route>
</routeTemplate>
```

**YAML**

```yaml
- routeTemplate:
    id: shop
    parameters:
      - name: name
      - name: percent
        defaultValue: "10"
    beans:
      - name: discount
        type: com.acme.Discount
        properties:
          percent: "{{percent}}"
    from:
      uri: "direct:{{name}}"
      steps:
        - bean:
            ref: "{{discount}}"
            method: price
```

The class is a usual one:

_Java-only: the class of the bean_

```java
public class Discount {

    private int percent;

    public void setPercent(int percent) {
        this.percent = percent;
    }

    public int price(int price) {
        return price - price * percent / 100;
    }
}
```

When you create a route `toys` with `percent` 25, and a route `books` without it, a price of 200 is 150 in `toys` and 180 in `books`.

> **Important**
> Write the name of the bean in the template as `{{discount}}`, and not as `discount`. Each route has its own bean, so Camel gives it a new name, and puts this name there. In an option that takes a bean, write it with a `#`, such as `amazonS3Client=#{{client}}`.

## Ways to Create the Bean

This is what you set in `templateBean`, or in `beans` in YAML:

 
| How to create it | What you set |
| --- | --- |
| With setters | `type` and `properties`, as above |
| With a constructor | `type` and `constructors`, with a number from `0` for each argument |
| With a builder, such as the clients of AWS | `type` and `properties`. Camel finds the method `builder()` or `newBuilder()` of the class. For another builder, set `builderClass`. |
| With a static method without parameters | `type` and `factoryMethod` |
| With Java code in the Java DSL | [A lambda](#_with_java_code) |
| With your own method, which gets the parameters | [A method of a class](#_with_a_method_of_a_class) |
| With a few lines of code in XML and YAML | [A script](#_with_a_script) |

-   With `initMethod` and `destroyMethod`, Camel calls a method when the bean is ready, and when it stops.
    
-   With a script, the `type` is optional. Set it when Camel must find the bean by its type.
    

### With Java Code

In the Java DSL, use a lambda. It runs each time that a route is created. `rtc` is the `RouteTemplateContext`, which knows the parameters:

_Java-only: an S3 client for each route_

```java
routeTemplate("s3template")
    .templateParameter("region")
    .templateParameter("bucket")
    .templateBean("client", S3Client.class, rtc -> S3Client.builder()
        .region(Region.of(rtc.getProperty("region", String.class)))
        .build())
    .from("direct:{{bucket}}")
        .to("aws2-s3:{{bucket}}?amazonS3Client=#{{client}}");
```

### With a Method of a Class

When the template is in XML or YAML, and creating the bean needs more than a few lines, write a Java method for it:

_Java-only: the method gets the parameters of the route_

```java
public class Discounts {

    public static Discount create(RouteTemplateContext rtc) {
        int percent = rtc.getProperty("percent", Integer.class);
        return new Discount(Math.min(percent, 50));
    }
}
```

Call it with the language `bean`:

**Java**

```java
routeTemplate("shop")
    .templateParameter("name")
    .templateParameter("percent", "10")
    .templateBean("discount", "bean", "com.acme.Discounts?method=create")
    .from("direct:{{name}}")
        .bean("{{discount}}", "price");
```

**XML**

```xml
<routeTemplate id="shop">
    <templateParameter name="name"/>
    <templateParameter name="percent" defaultValue="10"/>
    <templateBean name="discount" scriptLanguage="bean">
        <script>com.acme.Discounts?method=create</script>
    </templateBean>
    <route>
        <from uri="direct:{{name}}"/>
        <bean ref="{{discount}}" method="price"/>
    </route>
</routeTemplate>
```

**YAML**

```yaml
- routeTemplate:
    id: shop
    parameters:
      - name: name
      - name: percent
        defaultValue: "10"
    beans:
      - name: discount
        type: com.acme.Discount
        scriptLanguage: bean
        script: com.acme.Discounts?method=create
    from:
      uri: "direct:{{name}}"
      steps:
        - bean:
            ref: "{{discount}}"
            method: price
```

### With a Script

Or write the code in the template, such as in Groovy. The script returns the bean:

**Java**

```java
routeTemplate("shop")
    .templateParameter("name")
    .templateParameter("percent", "10")
    .templateBean("discount", "groovy", """
        int percent = rtc.getProperty("percent", Integer.class)
        new com.acme.Discount(Math.min(percent, 50))
        """)
    .from("direct:{{name}}")
        .bean("{{discount}}", "price");
```

**XML**

```xml
<routeTemplate id="shop">
    <templateParameter name="name"/>
    <templateParameter name="percent" defaultValue="10"/>
    <templateBean name="discount" scriptLanguage="groovy">
        <script>
            int percent = rtc.getProperty("percent", Integer.class)
            new com.acme.Discount(Math.min(percent, 50))
        </script>
    </templateBean>
    <route>
        <from uri="direct:{{name}}"/>
        <bean ref="{{discount}}" method="price"/>
    </route>
</routeTemplate>
```

**YAML**

```yaml
- routeTemplate:
    id: shop
    parameters:
      - name: name
      - name: percent
        defaultValue: "10"
    beans:
      - name: discount
        type: com.acme.Discount
        scriptLanguage: groovy
        script: |
          int percent = rtc.getProperty("percent", Integer.class)
          new com.acme.Discount(Math.min(percent, 50))
    from:
      uri: "direct:{{name}}"
      steps:
        - bean:
            ref: "{{discount}}"
            method: price
```

-   The script can be in a file: `script: resource:classpath:discount.groovy`.
    
-   `rtc.getCamelContext()` gives you the CamelContext.
    
-   `scriptLanguage` can be `groovy` or `java`, or another language that can create an object, such as `jactl`, `js` or `python`. Add its component to the project, such as `camel-groovy`, or `camel-joor` for `java`.
    

## Give the Bean When You Create the Route

A template can use `{{discount}}` without creating the bean. Then you give it with each route, in the same ways as above:

**Java**

```java
templatedRoute("shop")
    .parameter("name", "toys")
    .bean("discount", Discount.class, rtc -> new Discount(25));
```

**XML**

```xml
<templatedRoute routeTemplateRef="shop">
    <parameter name="name" value="toys"/>
    <bean name="discount" type="com.acme.Discount">
        <properties>
            <property key="percent" value="25"/>
        </properties>
    </bean>
</templatedRoute>
```

**YAML**

```yaml
- templatedRoute:
    routeTemplateRef: shop
    parameters:
      - name: name
        value: toys
    beans:
      - name: discount
        type: com.acme.Discount
        properties:
          percent: 25
```

While the application runs, use the `TemplatedRouteBuilder`. It also takes an object that you have already:

_Java-only: create a route with an object that exists_

```java
Discount discount = new Discount(25);

TemplatedRouteBuilder.builder(context, "shop")
    .parameter("name", "toys")
    .bean("discount", discount)
    .add();
```

> **Tip**
> It is better when the template creates the bean, as who uses the template then does not need to know about it. When both do it, the bean that you give with the route wins. Tests can use this to replace a client.