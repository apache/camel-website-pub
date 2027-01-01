# Enrich

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Enrich EIP asks another system for data, and adds the answer to the message. For example, the message is an order, and the stock service says how many there are. It is the [Content Enricher](https://www.enterpriseintegrationpatterns.com/patterns/messaging/DataEnricher.html) from the [EIP patterns](enterprise-integration-patterns.md).

![An enricher receives a basic message, gets the missing data from a resource, and sends on the enriched message](_images/eip/DataEnricher.gif)

## Example

The order goes to the stock service, and the route waits for the answer. `variableReceive` puts the answer into the [variable](../../../manual/variables.md) `stock`. The body is still the order:

**Java**

```java
from("jms:queue:orders")
    .enrich().constant("jms:queue:stock").variableReceive("stock")
    .log("Stock service answered for ${header.orderId}: ${variable.stock}")
    .to("jms:queue:reserved");
```

**XML**

```xml
<route>
  <from uri="jms:queue:orders"/>
  <enrich variableReceive="stock">
    <constant>jms:queue:stock</constant>
  </enrich>
  <log message="Stock service answered for ${header.orderId}: ${variable.stock}"/>
  <to uri="jms:queue:reserved"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders
      steps:
        - enrich:
            expression:
              constant:
                expression: jms:queue:stock
            variableReceive: stock
        - log:
            message: "Stock service answered for ${header.orderId}: ${variable.stock}"
        - to:
            uri: jms:queue:reserved
```

The headers of the answer are variables too, such as `header:stock.JMSCorrelationID`.

To send something else than the body, put it in a variable, and give its name as `variableSend`.

## Which One to Use

 
| Use | When |
| --- | --- |
| Enrich | You ask another system and it answers, such as a web service, a database or another route |
| [Poll](poll-eip.md) | You fetch one message from a place, such as a file or a queue, and it replaces the body |
| [Poll Enrich](pollEnrich-eip.md) | The same, but you want to merge the message with the one that you have |
| [To](to-eip.md) | You ask another system, and the answer replaces the body, or goes into a variable |

To add a value that is in the message already, use [Set Body](setBody-eip.md) or [Set Header](setHeader-eip.md). See also [Message Translator](message-translator.md).

## Merge the Answer with the Message

To make a new body from the message and the answer, write a method that takes both bodies:

_Java-only: the bean_

```java
@BindToRegistry("merger")
public class Merger {

    public String merge(String original, String resource) {
        return original + ":" + resource;
    }
}
```

Give the name of the bean as `aggregationStrategy`:

**Java**

```java
from("direct:start")
    .enrich().constant("http:stock.acme.com/count").aggregationStrategy("merger")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <enrich aggregationStrategy="merger">
    <constant>http:stock.acme.com/count</constant>
  </enrich>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - enrich:
            aggregationStrategy: merger
            expression:
              constant:
                expression: http:stock.acme.com/count
        - to:
            uri: mock:result
```

When you need the headers too, implement `AggregationStrategy`. The first exchange is your message, and the second one is the answer:

_Java-only: an AggregationStrategy_

```java
@BindToRegistry("merger")
public class Merger implements AggregationStrategy {

    @Override
    public Exchange aggregate(Exchange original, Exchange resource) {
        String count = resource.getMessage().getBody(String.class);
        original.getMessage().setHeader("stock", count);
        return original;
    }
}
```

> **Note**
> Enrich only calls the `aggregate` method. A strategy that sets the body in `onCompletion`, such as `AggregationStrategies.string(":")`, does not change the message.

## Without a Variable or a Strategy

Then the answer replaces the body, and Enrich does the same as [To](to-eip.md). Use To in that case, it is easier to read.

## An Endpoint That Depends on the Message

The endpoint is an [expression](../../../manual/expression.md). With [Simple](../languages/simple-language.md), the URI can have values of the message in it:

**Java**

```java
from("direct:start")
    .enrich().simple("http:shop.acme.com/orders/${header.orderId}")
    .to("direct:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <enrich>
    <simple>http:shop.acme.com/orders/${header.orderId}</simple>
  </enrich>
  <to uri="direct:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - enrich:
            expression:
              simple:
                expression: "http:shop.acme.com/orders/${header.orderId}"
        - to:
            uri: direct:result
```

This works as with [To D](toD-eip.md). Read there how to [keep control of the URI](toD-eip.md#_restricting_the_allowed_component_schemes), and about [many different URIs](toD-eip.md#_avoid_creating_endless_dynamic_endpoints_that_take_up_resources).

## When the Other System Fails

The message does not go to the next step, and the [error handler](../../../manual/error-handler.md) of the route handles the error, as with any endpoint.

Sometimes the route can go on without the data. With `aggregateOnException=true`, Camel calls the strategy also after an error. The second exchange then has the exception:

_Java-only: go on without the data_

```java
@BindToRegistry("optionalStock")
public class OptionalStock implements AggregationStrategy {

    @Override
    public Exchange aggregate(Exchange original, Exchange resource) {
        if (resource.isFailed()) {
            original.getMessage().setHeader("stock", "unknown");
        } else {
            String count = resource.getMessage().getBody(String.class);
            original.getMessage().setHeader("stock", count);
        }
        return original;
    }
}
```

**Java**

```java
from("direct:start")
    .enrich().constant("http:stock.acme.com/count")
        .aggregationStrategy("optionalStock").aggregateOnException(true)
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <enrich aggregationStrategy="optionalStock" aggregateOnException="true">
    <constant>http:stock.acme.com/count</constant>
  </enrich>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - enrich:
            aggregationStrategy: optionalStock
            aggregateOnException: true
            expression:
              constant:
                expression: http:stock.acme.com/count
        - to:
            uri: mock:result
```

## Options

The Enrich eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression to compute the endpoint URI to enrich from. |  | ExpressionDefinition |
| **variableSend** | To use a variable as the source for the message body to send. When using send variable then the message body is taken from this variable instead of the current message, however the headers from the message will still be used as well. |  | String |
| **variableReceive** | To use a variable to store the received message body (only body, not headers). This makes it handy to use variables for user data and to easily control what data to use for sending and receiving. The received body is stored only in this variable, and not on the current message. |  | String |
| **aggregationStrategy** | Sets the AggregationStrategy to be used to merge the reply from the external service, into a single outgoing message. By default Camel will use the reply from the external service as outgoing message. |  | AggregationStrategy |
| **aggregationStrategyMethodName** | This option can be used to explicitly declare the method name to use, when using POJOs as the AggregationStrategy. |  | String |
| **aggregationStrategyMethodAllowNull** | If this option is false then the aggregate method is not used if there was no data to enrich. If this option is true then null values is used as the oldExchange (when no data to enrich), when using POJOs as the AggregationStrategy. |  | String |
| **aggregateOnException** | If this option is false then the aggregate method is not used if there was an exception thrown while trying to retrieve the data to enrich from the resource. Setting this option to true allows end users to control what to do if there was an exception in the aggregate method. | false | Boolean |
| **shareUnitOfWork** | Shares the UnitOfWork with the parent and the resource exchange. Enrich will by default not share unit of work between the parent exchange and the resource exchange. This means the resource exchange has its own individual unit of work. | false | Boolean |
| **cacheSize** | Sets the maximum size used by the ProducerCache which is used to cache and reuse producers when uris are reused. Use 0 for default cache size, or -1 to turn cache off. |  | Integer |
| **ignoreInvalidEndpoint** | Whether to ignore an invalid endpoint URI when trying to create a producer with that endpoint. | false | Boolean |
| **allowOptimisedComponents** | Whether to allow components to optimise enricher if they are SendDynamicAware. | true | Boolean |
| **autoStartComponents** | Whether to auto startup components when enricher is starting up. | true | Boolean |
| **allowedSchemes** | Sets an optional comma-separated allow-list of component schemes that the dynamic recipient may resolve to (e.g. http,https). When set, a dynamic endpoint whose scheme is not in the list is rejected. This is a defence-in-depth restriction, useful for low-code / Kamelet deployments; by default (unset) any scheme is allowed. |  | String |

## Message Body

The message body at each side of the Enrich EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | what the producer of its endpoint sends | 
With variableSend the variable is sent, and the body is not read.

-   With `variableSend` set: `any`
    





 |
| **EIP output** | what the producer of its endpoint leaves | The reply of the endpoint, with the default aggregation strategy. With variableReceive the reply goes into the variable, and the body stays as it was.

-   With `variableReceive` set: `unchanged`
    

Not known when `aggregationStrategy` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Enrich eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelToEndpoint** | Endpoint URI where this Exchange is being sent to. |  | String |