# Route Template

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A route template is a route with parameters. You write the route once, and create as many routes from it as you need, each with its own values: one for each customer, for each queue, or for each folder.

![The route template myTemplate with the parameters name, greeting and myPeriod. The parameters one and Hello create the route first with a timer of 3 seconds, and the parameters two, Bonjour and 5s create the route second.](_images/route-template.svg)

## Example

The template has two parameters that you must give, `name` and `greeting`, and one with a default value. Then, two routes are created from it:

**Java**

```java
routeTemplate("myTemplate")
    .templateParameter("name")
    .templateParameter("greeting")
    .templateParameter("myPeriod", "3s")
    .from("timer:{{name}}?period={{myPeriod}}")
        .log("{{greeting}} from ${routeId}");

templatedRoute("myTemplate")
    .routeId("first")
    .parameter("name", "one")
    .parameter("greeting", "Hello");

templatedRoute("myTemplate")
    .routeId("second")
    .parameter("name", "two")
    .parameter("greeting", "Bonjour")
    .parameter("myPeriod", "5s");
```

**XML**

```xml
<camel>
    <routeTemplate id="myTemplate">
        <templateParameter name="name"/>
        <templateParameter name="greeting"/>
        <templateParameter name="myPeriod" defaultValue="3s"/>
        <route>
            <from uri="timer:{{name}}?period={{myPeriod}}"/>
            <log message="{{greeting}} from ${routeId}"/>
        </route>
    </routeTemplate>

    <templatedRoute routeTemplateRef="myTemplate" routeId="first">
        <parameter name="name" value="one"/>
        <parameter name="greeting" value="Hello"/>
    </templatedRoute>

    <templatedRoute routeTemplateRef="myTemplate" routeId="second">
        <parameter name="name" value="two"/>
        <parameter name="greeting" value="Bonjour"/>
        <parameter name="myPeriod" value="5s"/>
    </templatedRoute>
</camel>
```

**YAML**

```yaml
- routeTemplate:
    id: myTemplate
    parameters:
      - name: name
      - name: greeting
      - name: myPeriod
        defaultValue: 3s
    from:
      uri: timer:{{name}}
      parameters:
        period: "{{myPeriod}}"
      steps:
        - log:
            message: "{{greeting}} from ${routeId}"

- templatedRoute:
    routeTemplateRef: myTemplate
    routeId: first
    parameters:
      - name: name
        value: one
      - name: greeting
        value: Hello

- templatedRoute:
    routeTemplateRef: myTemplate
    routeId: second
    parameters:
      - name: name
        value: two
      - name: greeting
        value: Bonjour
      - name: myPeriod
        value: 5s
```

The template and the routes can be in different files, in any order. A template that no route uses does nothing.

## Parameters

 
| Option of a parameter | What it does |
| --- | --- |
| `name` | The name to use in the route |
| `defaultValue` | The value when a route does not give one |
| `required` | A parameter without a default value is required. With `required: false`, or `templateOptionalParameter` in Java, it can be left out. |
| `description` | A text for the reader |

When a required parameter is missing, Camel does not start:

```text
Route template myTemplate the following mandatory parameters must be provided: greeting
```

> **Warning**
> Camel does not check the names of the parameters that you give. With `greting` instead of `greeting`, you get the error above when the parameter is required, but nothing tells you when it has a default value.

In the route, parameters work as [property placeholders](using-propertyplaceholder.md). A parameter wins over a property with the same name, and a property is not used for a parameter that is missing.

### Optional Parameters and Steps

 
| Write | Result |
| --- | --- |
| `{{name}}` | The value of the parameter |
| `{{?name}}` | The value, or nothing when the parameter has no value. In an option of an endpoint, the option is left out, so its default value is used. As the URI of a `to`, `toD`, `wireTap`, `enrich`, `pollEnrich` or `poll`, the whole step is left out. |
| `{{!name}}` | The opposite, for a parameter that is `true` or `false` |

In this template, a route without `replyQueue` does not set `replyTo`, and a route without `audit` has no such step:

**Java**

```java
routeTemplate("orders")
    .templateParameter("queue")
    .templateOptionalParameter("replyQueue")
    .templateOptionalParameter("audit")
    .from("direct:{{queue}}")
        .to("{{?audit}}")
        .to("jms:{{queue}}?replyTo={{?replyQueue}}");
```

**XML**

```xml
<routeTemplate id="orders">
    <templateParameter name="queue"/>
    <templateParameter name="replyQueue" required="false"/>
    <templateParameter name="audit" required="false"/>
    <route>
        <from uri="direct:{{queue}}"/>
        <to uri="{{?audit}}"/>
        <to uri="jms:{{queue}}?replyTo={{?replyQueue}}"/>
    </route>
</routeTemplate>
```

**YAML**

```yaml
- routeTemplate:
    id: orders
    parameters:
      - name: queue
      - name: replyQueue
        required: false
      - name: audit
        required: false
    from:
      uri: direct:{{queue}}
      steps:
        - to:
            uri: "{{?audit}}"
        - to:
            uri: jms:{{queue}}
            parameters:
              replyTo: "{{?replyQueue}}"
```

## Create Routes from a Template

 
| Where | Good for |
| --- | --- |
| `templatedRoute` in a route file | Routes that you know when you write the application, as in the example above |
| [`application.properties`](#_routes_from_properties) | Routes that are different on each environment |
| [`TemplatedRouteBuilder` in Java](#_add_and_remove_routes_at_runtime) | Routes that come and go while the application runs |
| [`RouteTemplateParameterSource` in Java](#_routes_from_a_database) | Routes from a database or another system, when the application starts |

A `templatedRoute` has these options:

 
| Option | What it does |
| --- | --- |
| `routeId` | The id of the new route. Without it, Camel gives it one, such as `route1`. |
| `parameters` | The values of the parameters |
| `group` | The [group](route-group.md) of the route |
| `prefixId` | A prefix for the ids of the steps, instead of a generated one |
| `beans` | Beans only for this route, see [Route Template Bean Binding](route-template-bean-binding.md) |
> **Important**
> Give each route its own `routeId`. When a route of the same template has this id already, Camel removes it and adds the new one, without an error. When any other route has it, the application does not start.

### Routes from Properties

With the template in a route file, you can create routes in `application.properties`:

**Camel CLI and Camel Main**

The name in the brackets is the id of the route:

```properties
camel.route-template[first].template-id = myTemplate
camel.route-template[first].name = one
camel.route-template[first].greeting = Hello

camel.route-template[second].template-id = myTemplate
camel.route-template[second].name = two
camel.route-template[second].greeting = Bonjour
```

**Spring Boot**

```properties
camel.route-template.config[0].template-id = myTemplate
camel.route-template.config[0].route-id = first
camel.route-template.config[0].name = one
camel.route-template.config[0].greeting = Hello

camel.route-template.config[1].template-id = myTemplate
camel.route-template.config[1].route-id = second
camel.route-template.config[1].name = two
camel.route-template.config[1].greeting = Bonjour
```

### Add and Remove Routes at Runtime

`TemplatedRouteBuilder` adds a route to an application that is running. The route starts at once:

```java
String id = TemplatedRouteBuilder.builder(camelContext, "myTemplate")
    .routeId("third")
    .parameter("name", "three")
    .parameter("greeting", "Hola")
    .add();

// and later
camelContext.getRouteController().stopRoute(id);
camelContext.removeRoute(id);
```

When you add a route before Camel has started, it starts together with Camel. Give it a `routeId` then: without one, `add` returns `null`, as the route gets its id later.

### Routes from a Database

Add a `RouteTemplateParameterSource` to the [registry](registry.md) to read the routes from anywhere when Camel starts. The parameter `templateId` has the id of the template:

```java
@BindToRegistry("customers")
public class CustomerRoutes implements RouteTemplateParameterSource {

    @Override
    public Set<String> routeIds() {
        return Set.of("acme", "globex"); // for example from a database
    }

    @Override
    public Map<String, Object> parameters(String routeId) {
        return Map.of(
                "templateId", "myTemplate",
                "name", routeId,
                "greeting", "Hello " + routeId);
    }
}
```

## Error Handling

 
| Where it is written | Used for the routes of the template |
| --- | --- |
| In the route of the template | Yes |
| In a [route configuration](route-configuration.md) | Yes |
| `errorHandler` of the same `RouteBuilder` or YAML file | Yes |
| `onException`, `onCompletion`, `intercept`, `interceptFrom` and `interceptSendToEndpoint` of the same `RouteBuilder` or file | No |

Camel logs a warning for a `RouteBuilder` or a file that has any of the last row, and has no routes they are for.

## Parameters in Simple Expressions

In the Java DSL, write a [Simple](../components/4.22.x/languages/simple-language.md) predicate as one text:

```java
.when(simple("'{{color}}' == 'red'"))
```

> **Warning**
> Do not write `simple("{{color}}").isEqualTo("red")`. All routes of the template then use the value of the _first_ route.

## Ids of the Steps

A step in a template can have an id. Each route gets its own prefix for the ids of its steps, so they are not there twice. To choose the prefix, for example to find the step in the metrics, use `prefixId`:

**Java**

```java
templatedRoute("orderTemplate")
    .routeId("webOrder")
    .prefixId("web")
    .parameter("queue", "order.web");
```

**XML**

```xml
<templatedRoute routeTemplateRef="orderTemplate" routeId="webOrder" prefixId="web">
    <parameter name="queue" value="order.web"/>
</templatedRoute>
```

**YAML**

```yaml
- templatedRoute:
    routeTemplateRef: orderTemplate
    routeId: webOrder
    prefixId: web
    parameters:
      - name: queue
        value: order.web
```

Two routes with the same prefix fail with a _duplicate id detected_ error.

## Beans of a Route

A template can create beans that belong to one route, for example a client with the address from a parameter. See [Route Template Bean Binding](route-template-bean-binding.md).

A bean that you give when you create the route wins over the bean with the same name in the template, which is then not created. With this, a test can use a mock.

> **Note**
> When you call `addRouteFromTemplate` several times with the same `RouteTemplateContext`, the routes share the beans of the first one. Use a new `RouteTemplateContext` for each route to get new beans.

## Run Code When a Route Is Created

In the Java DSL, `configure` runs your code each time that a route is created from the template, for example to create a bean that belongs to the route:

```java
routeTemplate("fromCustomer")
    .templateParameter("customer")
    .configure(rtc -> {
        String customer = rtc.getProperty("customer", String.class);
        rtc.bind("greeter", new Greeter(customer));
    })
    .from("direct:{{customer}}")
        .bean("{{greeter}}");
```

> **Note**
> The parameters are already filled in the route at this moment. A call of `setParameter` does not change the route.

## Route Template or Kamelet?

  
|  | Route template | Kamelet |
| --- | --- | --- |
| What you get | A complete route | An endpoint to use in your routes, such as `kamelet:my-source` |
| Where it is | In your route files | In its own file, with a title, a description and a type for each parameter |
| Good for | The same route many times in one application | A building block for many applications, or for others |

See [Kamelet](../components/4.22.x/kamelet-component.md) for more.

## See Also

-   [Route Template Bean Binding](route-template-bean-binding.md)
    
-   [Route Configuration](route-configuration.md), to share error handling between routes
    
-   With [JMX](jmx.md), `dumpRouteTemplatesAsXml` of the CamelContext shows the templates of a running application
    
-   Examples: [standalone](https://github.com/apache/camel-examples/tree/main/routetemplate), [Spring Boot](https://github.com/apache/camel-spring-boot-examples/tree/main/routetemplate), and [Spring Boot with XML](https://github.com/apache/camel-spring-boot-examples/tree/main/routetemplate-xml)