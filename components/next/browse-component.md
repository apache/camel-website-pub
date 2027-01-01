# Browse

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Browse component provides a simple BrowsableEndpoint which can be useful for testing, visualization tools or debugging. The exchanges sent to the endpoint are all available to be browsed.

-   **Category**: Core, Monitoring
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 1.3
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/browse.md), [Quarkus](../../camel-quarkus/next/reference/extensions/browse.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-browse</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-browse-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-browse</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-browse` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
browse:someId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (4) | [Message Body](#_generated_body)

Where _someId_ can be any string to uniquely identify the endpoint.

## Examples

In the route below, we insert a `browse:` component to be able to browse the Exchanges that are passing through:

**Java**

```java
from("activemq:order.in").to("browse:orderReceived").to("bean:processOrder");
```

**XML**

```xml
<route>
  <from uri="activemq:order.in"/>
  <to uri="browse:orderReceived"/>
  <to uri="bean:processOrder"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:order.in
      steps:
        - to:
            uri: browse:orderReceived
        - to:
            uri: bean:processOrder
```

We can now inspect the received exchanges from within the Java code:

_Java-only: inspecting received exchanges using the BrowsableEndpoint API_

```java
private CamelContext context;

public void inspectReceivedOrders() {
    BrowsableEndpoint browse = context.getEndpoint("browse:orderReceived", BrowsableEndpoint.class);
    List<Exchange> exchanges = browse.getExchanges();

    // then we can inspect the list of received exchanges from Java
    for (Exchange exchange : exchanges) {
        String payload = exchange.getIn().getBody(String.class);
        // do something with payload
    }
}
```

> **Note**
> The endpoint keeps the exchanges themselves, not copies. The route goes on with the same exchange after the `browse:` endpoint, and so does a route that consumes from it, so a later step that changes the message also changes what is browsed. To browse a message as it was when it reached the endpoint, send a copy of the exchange, for example with `.wireTap("browse:orderReceived")`. The copy has its own headers, but a body object that can be changed is still shared.

The `filter` option only chooses which exchanges are kept for browsing. A route that consumes from the same endpoint gets every exchange, also the ones the filter does not keep.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Browse endpoint is configured using URI syntax:

```
browse:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (common) | **Required** The name of the endpoint, which can be any string. The routes that send to and consume from the same endpoint URI share its list of messages. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 
Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **browseLimit** (advanced) | The maximum number of messages that the endpoint keeps in memory for browsing. When a new message goes over the limit, the oldest message is removed from the list. The default is the browseLimit of the component, and 0 means no limit, so every message is kept until CamelContext stops. |  | int |
| **filter** (advanced) | A predicate that the producer tests on each message: true keeps the message for browsing, false skips it. The filter only chooses what is browsed: the route that consumes from the endpoint gets every message. If not set, every message is kept. |  | Predicate |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.browse.`

All 4 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **browseLimit** (advanced) | The maximum number of messages that each endpoint keeps in memory for browsing, for the endpoints that do not set their own browseLimit. When a new message goes over the limit, the oldest message is removed from the list. Use 0 for no limit. |  | int |

## Message Body

The message body at each side of the Browse component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unchanged` | The body the producer sent: the route runs on the same exchange, in the thread of the producer. |
| **Producer input** | `any` | 
 |
| **Producer output** | `unchanged` | Unchanged, unless a route consumes from the same browse endpoint: it runs on the same exchange, so the body is the one that route ends with. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).