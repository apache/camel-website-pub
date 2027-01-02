# CamelContext

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The `CamelContext` is the running Camel. It holds the routes, the components and all the rest, and it starts and stops them. An application usually has one.

## Example

You rarely create it yourself, as Camel Main, Spring Boot and Quarkus do it. You use it when your own code needs something of Camel. This processor starts another route:

_Java-only: get the CamelContext from the exchange_

```java
public class StartImport implements Processor {

    @Override
    public void process(Exchange exchange) throws Exception {
        CamelContext context = exchange.getContext();
        context.getRouteController().startRoute("import");
    }
}
```

## How to Get It

 
| In | Use |
| --- | --- |
| A `RouteBuilder` | `getContext()` |
| A `Processor` | `exchange.getContext()` |
| A method that a route calls | A parameter of the type `CamelContext` |
| A bean of the registry | Implement `CamelContextAware`. Camel then calls `setCamelContext`. |
| Spring Boot | `@Autowired CamelContext context` |
| Quarkus | `@Inject CamelContext context` |

## How to Configure It

Most settings are properties, such as `camel.main.name = orders` in `application.properties`. They work with Camel Main, the Camel CLI and Spring Boot, see [the options](../components/4.22.x/others/main.md). For the rest, write a class:

_Java-only: change the CamelContext before the routes are loaded_

```java
public class MyConfiguration implements CamelConfiguration {

    @Override
    public void configure(CamelContext context) {
        context.getGlobalOptions().put("CamelJacksonEnableTypeConverter", "true");
    }
}
```

 
| Runtime | How Camel finds the class |
| --- | --- |
| Camel CLI | It is one of the files of `camel run` |
| Camel Main | It is in the package of your main class, or you give it to `main.configure().addConfiguration(...)` |
| Spring Boot | Use a bean of the type `CamelContextConfiguration` instead |
| Quarkus | See the documentation of [Camel Quarkus](/camel-quarkus/latest/) |

## What You Can Do with It

 
| To | Call |
| --- | --- |
| Send a message | `createProducerTemplate()`, see [ProducerTemplate](producertemplate.md) |
| Start or stop a route | `getRouteController()`, see [Route Controller](route-controller.md) |
| Add a route | `addRoutes(...)`, see [Routes](routes.md#_managing_routes_at_runtime) |
| Look up or add a bean | `getRegistry()`, see [Registry](registry.md) |
| Convert a value to another type | `getTypeConverter()`, see [Type Converter](type-converter.md) |
| Get the value of a placeholder | `resolvePropertyPlaceholders("{{shop.name}}")`, see [Property Placeholders](using-propertyplaceholder.md) |
| Get an endpoint or a component | `getEndpoint("jms:queue:orders")`, `getComponent("jms")` |
| Get a thread pool | `getExecutorServiceManager()`, see [Threading Model](threading-model.md) |
| Know when something happens | An [Event Notifier](event-notifier.md) |

## How the Parts Work Together

For a table of all concepts, see [Architecture](architecture.md). Here is what they do when a message comes.

### From the URI to the Endpoint

A route names its [endpoints](endpoint.md) with a URI. The first part chooses the [component](component.md), and the component creates the endpoint from the rest:

![The endpoint URI file:data/inbox?delay=5000 has three parts: the scheme file selects the File component, the context path data/inbox is the folder to read, and the option delay=5000 polls every 5 seconds.](_images/endpoint-uri-syntax.svg)

The endpoint creates a _consumer_ when it is in `from`, and a _producer_ when the route sends to it:

![A component creates endpoints from URIs. An endpoint creates the consumer, the producer and the exchanges, and the consumer calls the processor of the route for each exchange.](_images/endpoint-factory.svg)

-   The consumer receives something, such as a file or a JMS message, and makes an [exchange](exchange.md) of it.
    
-   The producer does the opposite: it makes a file or a JMS message of the exchange.
    

### Two Kinds of Consumers

![An event-driven consumer, such as jms, kafka or platform-http, waits until the system sends a message. A scheduled polling consumer, such as file, ftp, mail or sql, wakes up on a schedule and fetches the messages from the system.](_images/consumer-event-driven-polling.svg)

For how often a consumer looks for new messages, see [Scheduled Polling](scheduled-polling.md). To fetch one message in the middle of a route, use [Poll](../components/4.22.x/eips/poll-eip.md) or [Poll Enrich](../components/4.22.x/eips/pollEnrich-eip.md).

### Through the Route

The consumer gives the exchange to the first [processor](processor.md) of the route, and each one gives it to the next. Every step is a processor:

![The consumer creates the exchange, each processor works on the current message, and at the end of the route the exchange pattern decides: InOnly sends no reply, InOut returns the message to the caller as the reply.](_images/route-message-flow.svg)

For what an exchange holds, and where to keep your own data, see [Message Exchange](exchange.md). Whether the caller gets an answer depends on the [Exchange Pattern](exchange-pattern.md).

## See Also

-   [Lifecycle](lifecycle.md), for what happens at the start and at the end
    
-   [Camel Main](camel-main.md)
    
-   [Architecture](architecture.md)