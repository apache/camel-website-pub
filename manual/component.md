# Components

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A _component_ connects routes to one kind of system, such as Kafka, HTTP, a database or files. Camel has more than 350. The text before the first `:` of a URI is the name of the component: `kafka:orders` uses the component `kafka`.

A component makes _endpoints_, one for each topic, queue, folder or address:

![One Kafka component, which knows the address of the brokers, makes two endpoints: kafka:orders, which is used in a from and gets messages, and kafka:invoices, which is used in a to and sends messages](_images/component-endpoints.svg)

## Using a component

1.  Find it in the [list of components](../components/4.22.x/index.md), which you can filter. When there are more for the same job, see [Which One Should I Use](choosing.md).
    
2.  Add the dependency. The page of the component has it for Maven, Spring Boot and Quarkus. The [Camel CLI](camel-jbang.md) downloads it by itself.
    
3.  Set the options that all endpoints share, such as the address of the server, in `application.properties`:
    
    ```properties
    camel.component.kafka.brokers = localhost:9092
    ```
    
4.  Use it in a route:
    

**Java**

```java
from("kafka:orders?groupId=billing")
    .to("bean:invoiceService")
    .to("kafka:invoices");
```

**XML**

```xml
<route>
    <from uri="kafka:orders?groupId=billing"/>
    <to uri="bean:invoiceService"/>
    <to uri="kafka:invoices"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:orders
      parameters:
        groupId: billing
      steps:
        - to:
            uri: bean:invoiceService
        - to:
            uri: kafka:invoices
```

## Setting options

The page of each component has two tables of options:

  
| Table | For | Where you set them |
| --- | --- | --- |
| Endpoint options | One endpoint | In the URI, in `parameters` in YAML, or in Java with the [Endpoint DSL](Endpoint-dsl.md) |
| Component options | All endpoints of the component | In `application.properties`, as `camel.component.<name>.<option>`, or in Java with the [Component DSL](java-dsl-builders.md#_component_dsl) |

When both have the same option, the one of the endpoint is used. Some endpoint options are only for a _consumer_, which is an endpoint in `from`, and some only for a _producer_, which is an endpoint in `to`. The table says which.

Put addresses, user names and passwords in [property placeholders](using-propertyplaceholder.md) and not in the URI. [Endpoints](endpoint.md) shows how to refer to a bean, and how to write a password with special characters.

## Options that Camel sets by itself

More than 140 components have an option that needs a Java object, such as a `DataSource`, a JMS `ConnectionFactory` or an AWS client. When there is **exactly one** bean of this type in the [Registry](registry.md), Camel uses it, and you do not need to set the option. The log says so when the application starts:

```text
Autowired property: dataSource on component: sql as exactly one instance of type:
javax.sql.DataSource (org.apache.commons.dbcp2.BasicDataSource) found in the registry
```

When there are two of them, Camel does not choose. If the option is required, the application does not start:

```text
Failed to resolve endpoint: sql://... due to: Property 'dataSource' is required
```

Then say which one to use, for all endpoints or for one:

```properties
camel.component.sql.dataSource = #bean:orders
```

```text
sql:select * from product?dataSource=#bean:stock
```

These options have the label _autowired_ in the table. To turn this off, set `autowiredEnabled` to `false` on the component, or `camel.main.autowiredEnabled` for all.

## Options that most components have

 
| Option | What it does |
| --- | --- |
| `lazyStartProducer` | Some components connect to the server when the application starts. When the server is down, the application does not start. With `lazyStartProducer=true`, the application starts, and the producer connects with the first message. When this fails, the message fails, and the [error handler](error-handler.md) takes it. The first message takes longer. |
| `bridgeErrorHandler` | When a consumer cannot get messages, for example as a file is locked or a login fails, it writes this to the log. With `bridgeErrorHandler=true`, the error handler of the route gets the exception, so `onException` can react. See [Scheduled Polling](scheduled-polling.md). |
| `healthCheckConsumerEnabled`, `healthCheckProducerEnabled` | About 100 components have a [health check](health-check.md). These two options turn it off for the component. |
| `delay`, `greedy`, `backoffMultiplier` and others | Components that ask a server again and again share the options of [Scheduled Polling](scheduled-polling.md). |

For example, for all endpoints of MQTT 5:

```properties
camel.component.paho-mqtt5.lazyStartProducer = true
```

## Two connections with the same component

An application can use two databases or two Kafka clusters. For one or two endpoints, set the option on the endpoint, such as `kafka:orders?brokers=other:9092`. When there are more, define the component a second time, with a name of its own.

Here, `sql` uses the database `orders`, and `stockdb` is another `SqlComponent` that uses the database `stock`:

```properties
camel.beans.orders = #class:org.apache.commons.dbcp2.BasicDataSource
camel.beans.orders.url = jdbc:postgresql://localhost:5432/orders
camel.beans.stock = #class:org.apache.commons.dbcp2.BasicDataSource
camel.beans.stock.url = jdbc:postgresql://localhost:5432/stock

camel.component.sql.dataSource = #bean:orders

camel.beans.stockdb = #class:org.apache.camel.component.sql.SqlComponent
camel.beans.stockdb.dataSource = #bean:stock
```

In a route, use the new name instead of `sql`:

**Java**

```java
from("direct:order")
    .to("sql:insert into orders (id) values (:#id)")
    .to("stockdb:update stock set amount = amount - 1 where id = :#id");
```

**XML**

```xml
<route>
    <from uri="direct:order"/>
    <to uri="sql:insert into orders (id) values (:#id)"/>
    <to uri="stockdb:update stock set amount = amount - 1 where id = :#id"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: "sql:insert into orders (id) values (:#id)"
        - to:
            uri: "stockdb:update stock set amount = amount - 1 where id = :#id"
```

Any bean that is a component works like this, and its name is the name in the URI. With Spring Boot, write a `@Bean` method with the name `stockdb` that returns a `SqlComponent`. Use letters and digits for the name, and no dash.

> **Note**
> The Camel CLI looks at the names in the URIs to find out what to download, and does not know `stockdb`. If the route does not use `sql` too, add `camel.jbang.dependencies = camel:sql`.

## Changing a component in Java

For an option that needs Java code, use `customize` in the `configure` method of a `RouteBuilder`. It gives you the component before the routes use it:

```java
customize(LogComponent.class, log -> log.setExchangeFormatter(new MyFormatter()));

from("direct:start")
    .to("log:orders");
```

When the change is not part of one route builder, make a `ComponentCustomizer` bean. Camel calls it for each component of this type, before it is used, in every runtime. This also works for a component that Spring Boot configures:

```java
@BindToRegistry("logCustomizer")
public ComponentCustomizer logCustomizer() {
    return ComponentCustomizer.forType(LogComponent.class,
            log -> log.setExchangeFormatter(new MyFormatter()));
}
```

With Spring Boot, use `@Bean` instead of `@BindToRegistry`. For data formats and languages, there are `DataFormatCustomizer` and `LanguageCustomizer`.

## Which headers are sent

Components such as HTTP, JMS and Kafka send the headers of the message with it. A `HeaderFilterStrategy` decides which ones. About 50 components have the option `headerFilterStrategy`. By default, the headers that Camel uses itself, which start with `Camel`, are not sent.

To keep more headers back, use the class `DefaultHeaderFilterStrategy` with a regular expression for their names. This one does not send the header `internalId`, nor those that start with `x-`, and still none that start with `Camel`:

```properties
camel.beans.myHeaders = #class:org.apache.camel.support.DefaultHeaderFilterStrategy
camel.beans.myHeaders.outFilterPattern = internalId|x-.*

camel.component.kafka.headerFilterStrategy = #bean:myHeaders
```

`outFilterPattern` is for the headers that are sent, and `inFilterPattern` for those that come in. The headers that are not sent stay in the message in the route.

## How Camel finds a component

When a route uses the name `kafka` for the first time, Camel looks for the component in this order:

1.  A component that was added in Java with `context.addComponent("kafka", component)`.
    
2.  A bean with the name `kafka` in the registry, that is a component.
    
3.  The file `META-INF/services/org/apache/camel/component/kafka` in the JAR files. It has the name of the class. Each Camel component has such a file.
    

When it finds nothing, the application does not start, with the error `No endpoint could be found for: kafka://orders`. Most often, the dependency is missing.

To write your own, see [Writing Components](writing-components.md).