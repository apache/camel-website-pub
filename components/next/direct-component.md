# Direct

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Direct component provides direct, synchronous invocation of any consumers when a producer sends a message exchange. This endpoint can be used to connect existing routes in the **same** camel context.

> **Tip**
> **Asynchronous**
>
> The [SEDA](seda-component.md) component provides asynchronous invocation of any consumers when a producer sends a message exchange.

> **Tip**
> Is this the right one? See [Which one should I use](../../manual/choosing.md#_from_one_route_to_another) for calls between routes.

-   **Category**: Core, Messaging
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Status**: Stable, since Camel 1.0
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/direct.md), [Quarkus](../../camel-quarkus/next/reference/extensions/direct.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-direct</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-direct-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-direct</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-direct` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
direct:someId[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (9) | [Component Options](#_generated_component) (5) | [Message Body](#_generated_body)

Where _someId_ can be any string to uniquely identify the endpoint.

## Usage

![Direct and SEDA: with Direct, one thread runs your route, the other route and your next step. With SEDA and InOnly, your next step runs at once, and another thread takes the message from the queue. With SEDA and InOut, your route waits for the answer of the other route](_images/direct-seda-threads.svg)

The route that consumes from a direct endpoint runs in the thread of the producer, and the producer continues with the message as that route leaves it. A direct endpoint is therefore called like a method: from Java code, call a route with `requestBody` of a [ProducerTemplate](../../manual/producertemplate.md) to get its reply:

```java
String reply = template.requestBody("direct:processOrder", order, String.class);
```

Sending to the input endpoint of a route, such as a file or JMS endpoint, does not call that route. See [Calling a route from Java code](../../manual/producertemplate.md#_calling_a_route_from_java_code).

### One route per endpoint

Only one route can consume from a direct endpoint. A second route that consumes from the same endpoint fails to start, for example with `Multiple consumers for the same endpoint is not allowed: direct://processOrder, already consumed by route: route1`. Here `route1` is the id of the route that already consumes from the endpoint. When Camel knows the source location of a route, this error names it after the id of that route. An example is `Failed to start route: route2 (source: OrderRoutes:25) because: Multiple consumers for the same endpoint is not allowed: direct://processOrder, already consumed by route: route1 (source: OrderRoutes:20)`. To send a message to several routes, use the [Multicast](eips/multicast-eip.md) or [Recipient List](eips/recipientList-eip.md) EIP, or the [SEDA](seda-component.md) component with `multipleConsumers=true`.

### When no route consumes from the endpoint

When no started route consumes from the endpoint, the producer waits up to `timeout` milliseconds (30 seconds by default) for one to start, for example while Camel starts or reloads routes. Then the exchange fails with `DirectConsumerNotAvailableException`. Its message starts with `No consumers available on endpoint:`, and says which route consumes from the endpoint and its status, or that no route does (with a similar endpoint name when there is one), and how long the producer waited.

Set `block=false` to fail without waiting, or `failIfNoConsumers=false` to drop the message (logged at `DEBUG`) instead of failing.

The common causes are:

-   The route is not loaded. With Spring Boot, the `RouteBuilder` class must be a Spring bean, for example annotated with `@Component`. With Camel Quarkus, a `RouteBuilder` class from another jar is only found when that jar has a Jandex index. XML and YAML routes must be in the files Camel loads routes from.
    
-   The producer and the route use a different name, for example because of a typo.
    
-   The route is stopped or suspended, or it did not start because of `autoStartup=false`.
    
-   The route is in another CamelContext: a direct endpoint only reaches the routes of its own CamelContext.
    
-   With the [Rest DSL](../../manual/rest-dsl.md), a direct route that only one REST service calls is inlined into that service (the `inlineRoutes` option, enabled by default), so other routes cannot call it.
    

When the shutdown of the CamelContext is forced, because its graceful shutdown timed out, or when the direct component is stopping, the producer stops waiting and the exchange fails with `RouteStoppingException`, also with `failIfNoConsumers=false`.

> **Note**
> A `ProducerTemplate` sends only once the CamelContext has started. Sending earlier, for example from a Spring `@PostConstruct` method, fails with another exception, before any direct endpoint is called.

## Examples

In the route below, we use the direct component to link the two routes together:

**Java**

```java
from("activemq:queue:order.in")
    .to("bean:orderService?method=validate")
    .to("direct:processOrder");

from("direct:processOrder")
    .to("bean:orderService?method=process")
    .to("activemq:queue:order.out");
```

**XML**

```xml
<routes>
  <route>
   <from uri="activemq:queue:order.in"/>
   <to uri="bean:orderService?method=validate"/>
   <to uri="direct:processOrder"/>
  </route>
  <route>
   <from uri="direct:processOrder"/>
   <to uri="bean:orderService?method=process"/>
   <to uri="activemq:queue:order.out"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:queue:order.in
      steps:
        - to:
            uri: bean:orderService
            parameters:
              method: validate
        - to:
            uri: direct:processOrder
- route:
    from:
      uri: direct:processOrder
      steps:
        - to:
            uri: bean:orderService
            parameters:
              method: process
        - to:
            uri: activemq:queue:order.out
```

See also samples from the [SEDA](seda-component.md) component, how they can be used together.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Direct endpoint is configured using URI syntax:

```
direct:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (common) | **Required** The name of the direct endpoint. A producer calls the route that consumes from the direct endpoint with the same name in the same CamelContext. Only one route can consume from a name. |  | String |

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
| **block** (producer) | Whether the producer waits, for up to the time set by timeout, when no consumer is active on the endpoint, because no route consumes from it, or its route is not started yet, or is suspended or stopped. The producer waits on the caller thread, and calls the route as soon as it starts or resumes. When disabled, the producer does not wait, and failIfNoConsumers decides what happens. | true | boolean |
| **failIfNoConsumers** (producer) | Whether the exchange fails with a DirectConsumerNotAvailableException when no consumer is active on the endpoint (after waiting, when block is enabled). When disabled, the message is dropped: the producer logs it at DEBUG level, and the exchange continues unchanged without calling a route. | true | boolean |
| **timeout** (producer) | The time in milliseconds that the producer waits for an active consumer when block is enabled. When it expires and there is still no consumer, failIfNoConsumers decides whether the exchange fails or the message is dropped. Zero or a negative value means that the producer does not wait. | 30000 | long |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **synchronous** (advanced) | Whether the caller thread blocks until the called route has completed the exchange. The route starts on the caller thread in any case, so this matters only when the route continues on another thread, for example after an asynchronous component or the Threads EIP. When disabled, the caller thread is then freed, and the caller continues on the thread that completes the route. Set on a producer endpoint it applies to the calls of that producer; set on the consumer endpoint (from) it applies to every call of the route. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.direct.`

All 5 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **block** (producer) | The default of the block option of the endpoints: whether the producer waits, for up to the time set by timeout, when no consumer is active on the endpoint, because no route consumes from it, or its route is not started yet, or is suspended or stopped. The producer waits on the caller thread, and calls the route as soon as it starts or resumes. When disabled, the producer does not wait, and failIfNoConsumers decides what happens. | true | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **timeout** (producer) | The default of the timeout option of the endpoints: the time in milliseconds that the producer waits for an active consumer when block is enabled. When it expires and there is still no consumer, failIfNoConsumers decides whether the exchange fails or the message is dropped. Zero or a negative value means that the producer does not wait. | 30000 | long |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the Direct component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `unchanged` | The body the caller sent. |
| **Producer input** | `any` | 
 |
| **Producer output** | `unknown` | The body the route it calls ends with. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).