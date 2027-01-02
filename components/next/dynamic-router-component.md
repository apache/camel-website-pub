# Dynamic Router

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send a message to the receivers that asked for it. A receiver subscribes to a channel with a condition, and it can come and go while your application runs. The route that sends does not change.

 
| Component | What it does |
| --- | --- |
| `dynamic-router` | Sends each message of a channel to the receivers whose condition is true. This page |
| [`dynamic-router-control`](dynamic-router-control-component.md) | Adds, changes and removes the receivers |

-   **Category**: Messaging, Core
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 3.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/dynamic-router.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-dynamic-router</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-dynamic-router-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-dynamic-router` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## Example

Orders from Denmark have a receiver of their own, and all others go to `direct:world`:

**Java**

```java
from("platform-http:/orders?httpMethodRestrict=POST")
    .to("dynamic-router:orders");

from("timer:subscribe?repeatCount=1")
    .to("dynamic-router-control:subscribe?subscribeChannel=orders"
        + "&subscriptionId=denmark&destinationUri=direct:denmark"
        + "&priority=10&predicate=${header.country} == 'DK'")
    .to("dynamic-router-control:subscribe?subscribeChannel=orders"
        + "&subscriptionId=world&destinationUri=direct:world"
        + "&priority=100&predicate=true");

from("direct:denmark")
    .setBody(simple("Denmark sends ${body}"));

from("direct:world")
    .setBody(simple("We ship ${body}"));
```

**XML**

```xml
<routes>
  <route>
    <from uri="platform-http:/orders?httpMethodRestrict=POST"/>
    <to uri="dynamic-router:orders"/>
  </route>
  <route>
    <from uri="timer:subscribe?repeatCount=1"/>
    <to uri="dynamic-router-control:subscribe?subscribeChannel=orders&amp;
             subscriptionId=denmark&amp;destinationUri=direct:denmark&amp;
             priority=10&amp;predicate=${header.country} == 'DK'"/>
    <to uri="dynamic-router-control:subscribe?subscribeChannel=orders&amp;
             subscriptionId=world&amp;destinationUri=direct:world&amp;
             priority=100&amp;predicate=true"/>
  </route>
  <route>
    <from uri="direct:denmark"/>
    <setBody>
      <simple>Denmark sends ${body}</simple>
    </setBody>
  </route>
  <route>
    <from uri="direct:world"/>
    <setBody>
      <simple>We ship ${body}</simple>
    </setBody>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: POST
      steps:
        - to:
            uri: dynamic-router:orders

- route:
    from:
      uri: timer:subscribe
      parameters:
        repeatCount: 1
      steps:
        - to:
            uri: dynamic-router-control:subscribe
            parameters:
              subscribeChannel: orders
              subscriptionId: denmark
              destinationUri: direct:denmark
              priority: 10
              predicate: "${header.country} == 'DK'"
        - to:
            uri: dynamic-router-control:subscribe
            parameters:
              subscribeChannel: orders
              subscriptionId: world
              destinationUri: direct:world
              priority: 100
              predicate: true

- route:
    from:
      uri: direct:denmark
      steps:
        - setBody:
            expression:
              simple:
                expression: "Denmark sends ${body}"

- route:
    from:
      uri: direct:world
      steps:
        - setBody:
            expression:
              simple:
                expression: "We ship ${body}"
```

```bash
curl -H 'Content-Type: text/plain' -H 'country: DK' -d '1 mug' http://localhost:8080/orders
```

The answer is `Denmark sends 1 mug`. Without the header, it is `We ship 1 mug`.

-   The first route only knows the channel `orders`. It does not know who receives
    
-   The second route runs once at the start and adds two receivers. Here they are in the same application, but the subscriptions can also come [from other applications](dynamic-router-control-component.md#_let_other_applications_subscribe)
    
-   `predicate` is the condition, in the [Simple](languages/simple-language.md) language. `true` takes everything
    

## Who Gets the Message

 
| recipientMode | The message goes to |
| --- | --- |
| `firstMatch` (default) | One receiver: the one with the lowest `priority` number whose condition is true |
| `allMatch` | Every receiver whose condition is true, one after the other, in the order of `priority` |

**Java**

```java
from("direct:order")
    .to("dynamic-router:orders?recipientMode=allMatch");
```

**XML**

```xml
<route>
  <from uri="direct:order"/>
  <to uri="dynamic-router:orders?recipientMode=allMatch"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:order
      steps:
        - to:
            uri: dynamic-router:orders
            parameters:
              recipientMode: allMatch
```

-   The route waits for the receivers, and goes on with the answer of the last one. An `aggregationStrategy` can combine all answers
    
-   `parallelProcessing=true` sends to all receivers at the same time
    
-   When a receiver fails, the route fails too. With `seda:` or a message broker as the destination, each receiver works, and fails, on its own
    

## When Nobody Wants the Message

> **Caution**
> The message is dropped, and the route goes on without an error. The body is then a text that says `no filters matched`, and the header `originalBody` has the old body.

By default, the log does not show it. There are two ways to notice it:

-   Add a last receiver with `predicate=true` and a high `priority` number, as in the first example
    
-   Set `warnDroppedMessage=true`, which writes a warning for each dropped message
    

## Good to Know

 
| What | What it means for you |
| --- | --- |
| One channel, one address | All routes that send to a channel must use exactly the same address, with the same options. Otherwise, the application does not start: `can have only one processor per channel` |
| Subscriptions are in memory | After a restart, there are none. Each receiver must subscribe again |
| Each copy of the application has its own ones | When several copies run, a receiver must subscribe to all of them |
| The start | A message that comes before the first subscription is dropped |

## Receivers in Other Applications

The router sends to an endpoint of its **own** application. So a receiver in another one needs an address that both can reach, such as `kafka:orders-denmark` or `jms:queue:orders.denmark`. An address like `direct:denmark` only works inside one application.

When others can choose the destination, allow only the components that you expect:

**Java**

```java
from("kafka:orders")
    .to("dynamic-router:orders?allowedSchemes=kafka");
```

**XML**

```xml
<route>
  <from uri="kafka:orders"/>
  <to uri="dynamic-router:orders?allowedSchemes=kafka"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:orders
      steps:
        - to:
            uri: dynamic-router:orders
            parameters:
              allowedSchemes: kafka
```

Camel checks this when it sends a message: when one of its receivers has an address with another component, the message fails with `Scheme file is not in the allowed schemes`. Remove such a subscription, as it stops the messages for the other receivers too.

See [Let Other Applications Subscribe](dynamic-router-control-component.md#_let_other_applications_subscribe) for the other half. Two complete Spring Boot examples are `dynamic-router-eip` and `dynamic-router-eip-multimodule` in [camel-spring-boot-examples](https://github.com/apache/camel-spring-boot-examples).

## Component or EIP

Camel also has an EIP with the name Dynamic Router, and it does something else:

 
| Use | When |
| --- | --- |
| This component | The receivers decide themselves what they get, and they come and go |
| [Dynamic Router EIP](eips/dynamicRouter-eip.md) | Your code decides, after each step, where the message goes next, until it is done |
| [Recipient List EIP](eips/recipientList-eip.md) | The message, or your code, has the list of receivers |
| [Choice EIP](eips/choice-eip.md) | The receivers are fixed in the route |

## JMX

The [control component](dynamic-router-control-component.md#_jmx_control_and_monitoring_operations) has JMX operations to add and remove receivers, and to see how many messages each one got.

## URI format

```
dynamic-router:channel[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (22) | [Component Options](#_generated_component) (2) | [Message Body](#_generated_body)

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Dynamic Router endpoint is configured using URI syntax:

```
dynamic-router:channel
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **channel** (producer) | The name of the channel. An exchange sent to this endpoint goes to the subscriptions made on this channel (the subscribeChannel of the dynamic-router-control endpoint), and channels keep their subscriptions apart. Only one endpoint URI per channel can be in use at a time, so that URI sets the options of the channel. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **aggregationStrategy** (common) | The name of the bean in the registry that combines the replies of the recipients into the outgoing message: an AggregationStrategy, a BiFunction that takes the old and the new exchange, or a POJO with an aggregate method (see aggregationStrategyMethodName). By default the reply of the last recipient is used. |  | String |
| **aggregationStrategyBean** (common) | The AggregationStrategy that combines the replies of the recipients into the outgoing message, instead of aggregationStrategy. By default the reply of the last recipient is used. |  | AggregationStrategy |
| **aggregationStrategyMethodAllowNull** (common) | Whether the aggregate method of a POJO or BiFunction aggregationStrategy is also called when the old exchange (for the first reply) or the new exchange is null. When disabled, the other exchange is used as the result without calling the method. | false | boolean |
| **aggregationStrategyMethodName** (common) | The name of the method that aggregates the replies, when the aggregationStrategy bean is a POJO. When not set, Camel selects the method. |  | String |
| **cacheSize** (common) | The maximum number of producers to cache and reuse for the destination URIs of the subscriptions. Use 0 for the default maximum cache size of the CamelContext, or -1 to turn the cache off. | 100 | int |
| **executorService** (common) | The thread pool for parallelProcessing: the name of an ExecutorService bean in the registry, or else the ID of a thread pool profile to create one from. It is only used when parallelProcessing is enabled. By default a thread pool of the default thread pool profile is created. |  | String |
| **executorServiceBean** (common) | The ExecutorService to use as the thread pool for parallelProcessing, instead of executorService. It is only used when parallelProcessing is enabled. |  | ExecutorService |
| **ignoreInvalidEndpoints** (common) | Whether to skip a recipient whose destination URI cannot be resolved to an endpoint, such as one with an unknown component scheme, instead of failing the exchange. | false | boolean |
| **onPrepare** (common) | The name of a Processor bean in the registry to call with the copy of the exchange for each recipient before it is sent, for example to deep-clone the message body. |  | String |
| **onPrepareProcessor** (common) | A Processor to call with the copy of the exchange for each recipient before it is sent. It takes precedence over onPrepare. |  | Processor |
| **parallelAggregate** (common) | Whether the aggregate method of the AggregationStrategy may be called concurrently for several replies, which requires a thread-safe AggregationStrategy. By default Camel calls it for one reply at a time. | false | boolean |
| **parallelProcessing** (common) | Whether to send the exchange to the recipients concurrently, in a thread pool (see executorService). The route continues when all recipients are done, on the thread of the last reply unless synchronous is enabled. Only matters with recipientMode allMatch, where an exchange can have several recipients. | false | boolean |
| **recipientMode** (common) | 
How many subscriptions receive an exchange. firstMatch sends it to the first subscription whose predicate matches, evaluating the subscriptions in order of priority (the lowest number first). allMatch sends it to every subscription whose predicate matches, in order of priority.

Enum values:

-   firstMatch
    
-   allMatch
    





 | firstMatch | String |
| **shareUnitOfWork** (common) | Whether the copies of the exchange sent to the recipients share the unit of work of the original exchange. By default each copy has its own unit of work. | false | boolean |
| **stopOnException** (common) | Whether to stop sending the exchange to further recipients as soon as a recipient fails, also when the error handler handled the exception (such as with onException), and fail the exchange with that exception. By default all recipients get the exchange. | false | boolean |
| **streaming** (common) | Whether to aggregate the replies in the order they come back, instead of the order of the recipients. Only has an effect with parallelProcessing. | false | boolean |
| **synchronous** (common) | Whether to process the exchange synchronously: the calling thread waits until all recipients have processed the exchange and then continues the route, also with parallelProcessing enabled. | false | boolean |
| **timeout** (common) | The total time in milliseconds to wait for the replies of all recipients, which requires parallelProcessing (otherwise the endpoint fails to start). When it expires, the Dynamic Router calls the timeout method of the AggregationStrategy and continues with the replies aggregated so far, while the recipients that are still running are not stopped. 0 or less means no timeout. | \-1 | long |
| **warnDroppedMessage** (common) | Whether to log at WARN level, instead of DEBUG, when no subscription on the channel matches an exchange. Such an exchange goes to a log endpoint, with its body replaced by a text that says so and the original body in the originalBody header. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **allowedSchemes** (security) | Comma-separated list of the component schemes that the destination URIs of the subscriptions may use (such as kafka,jms). It is checked when an exchange is sent: an exchange that matches a subscription with another scheme fails, also when ignoreInvalidEndpoints is enabled. By default (unset) any scheme is allowed. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.dynamic-router.`

All 2 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |

## Message Body

The message body at each side of the Dynamic Router component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The message to route: the predicates of the subscriptions on the channel decide where it goes. |
| **Producer output** | `unknown` | The body the recipient ends with; with allMatch, the one of the last recipient unless an aggregationStrategy is set. When no subscription matches, a text that says so, with the body in the originalBody header. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).