# Dynamic Router

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A Dynamic Router sends a message from one endpoint to the next, and asks after each one: where to now? It is the [Dynamic Router](https://www.enterpriseintegrationpatterns.com/patterns/messaging/DynamicRouter.html) from the [EIP patterns](enterprise-integration-patterns.md).

![A dynamic router sends each message to one of the output channels A, B and C, by the rules in its rule base; the receivers change the rules over a control channel](_images/eip/DynamicRouter.gif)

## Example

Every order is checked first. A big order then needs an approval, and all others are done:

**Java**

```java
from("direct:start")
    .dynamicRouter(method(OrderRouter.class, "next"));
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <dynamicRouter>
        <!-- use a method call on a bean as dynamic router -->
        <method beanType="com.acme.OrderRouter" method="next"/>
    </dynamicRouter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - dynamicRouter:
            expression:
              method:
                beanType: com.acme.OrderRouter
                method: next
```

The method of the [bean](../languages/bean-language.md) returns the next endpoint, or `null` when there is no other one:

_Java-only: the bean_

```java
public class OrderRouter {

    public String next(
            @ExchangeProperty(Exchange.SLIP_ENDPOINT) String previous,
            @Header("amount") int amount) {

        if (previous == null) {
            return "direct:check";
        }
        if (previous.endsWith("check") && amount > 1000) {
            return "direct:approve";
        }
        return null;
    }
}
```

Camel calls the method before the first endpoint, and again after each one. The exchange property `CamelSlipEndpoint` (`Exchange.SLIP_ENDPOINT`) has the endpoint that the message comes from, and is empty the first time. The method can return several endpoints with a comma between them.

> **Warning**
> The method must return `null` at some time. Otherwise, the message goes round and round, and never stops.

### Remembering More Than the Last Endpoint

All messages use the same bean, also at the same time. So do not count or remember anything in a field of it. Keep it in the properties of the exchange:

_Java-only: a router with its own state_

```java
public String next(@ExchangeProperties Map<String, Object> properties) {
    int round = (int) properties.getOrDefault("round", 0) + 1;
    properties.put("round", round);

    return switch (round) {
        case 1 -> "mock:a";
        case 2 -> "mock:b,mock:c";
        case 3 -> "mock:result";
        default -> null;
    };
}
```

> **Warning**
> Never take the endpoints from a header or body that somebody else can set, such as a client of an HTTP service: they could send the message to any endpoint, for example to a file or a server of their choice. Let the route compute them, and only from values that you know.

## When a step fails

When a step fails with an exception, the Dynamic Router stops. The expression is not called again for the next step, and the exception is handled by the error handler of the route, as with any other EIP.

Each step is sent within the error handler of the route that has the `dynamicRouter`. So redelivery configured on that route (with `errorHandler` or `onException` and `maximumRedeliveries`) retries only the failing step, not the whole Dynamic Router from the first step. When a redelivery succeeds, the Dynamic Router continues, and calls the expression for the next step. Inside a [doTry](doTry-eip.md) block, the steps are not wrapped in the error handler, so a failing step is not redelivered and the exception goes to the `doCatch`.

A step that is a route of its own, such as `direct:foo`, can also have its own error handling.

## Which One Do I Need?

  
| Use | When | The route decides |
| --- | --- | --- |
| [Choice](choice-eip.md) | The route has all the ways in it, and one of them is for this message | Once |
| [To D](toD-eip.md) | The address of one endpoint depends on the message | Once |
| [Recipient List](recipientList-eip.md) | Many endpoints get a copy of the same message | Once |
| [Routing Slip](routingSlip-eip.md) | The message goes through many endpoints, one after the other | Once, at the start |
| [Dynamic Router](#) | The same, but the next endpoint depends on the result of the last one | After each endpoint |

## @DynamicRouter annotation

You can also use [Bean Integration](../../../manual/bean-integration.md) with the `@DynamicRouter` annotation, on a Java bean method.

In the example below the `route` method would then be invoked repeatedly as the message is processed dynamically. The idea is to return the next endpoint uri where to go, and to return `null` to end. You can return multiple endpoints if you like, just as the [Routing Slip](routingSlip-eip.md), where each endpoint is separated by a comma.

```java
public class MyDynamicRouter {

    @Consume(uri = "activemq:foo")
    @DynamicRouter
    public String route(@XPath("/customer/id") String customerId, @Header("Location") String location, Document body) {
        // Query a database to find the best match of the endpoint based on the input parameters
        // return the next endpoint uri, where to go. Return null to indicate the end.
    }
}
```

The parameters on the `route` method is bound to information from the Exchange using [Bean Parameter Binding](../../../manual/bean-binding.md).

## Options

The Dynamic Router eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression to compute the next endpoint URI to route to. The expression is called iteratively until it returns null to indicate the end of routing. |  | ExpressionDefinition |
| **uriDelimiter** | The delimiter used to separate endpoint URIs when the expression returns multiple endpoints. Default is comma. | , | String |
| **ignoreInvalidEndpoints** | If enabled then invalid endpoint URIs are ignored and logged instead of throwing an exception. | false | Boolean |
| **cacheSize** | Configures the cache size for ProducerCache which caches producers for reuse. The default cache size is 1000. Set to -1 to turn off caching. |  | Integer |
| **allowedSchemes** | Sets an optional comma-separated allow-list of component schemes that the dynamic recipient may resolve to (e.g. http,https). When set, a dynamic endpoint whose scheme is not in the list is rejected. This is a defence-in-depth restriction, useful for low-code / Kamelet deployments; by default (unset) any scheme is allowed. |  | String |

## Message Body

The message body at each side of the Dynamic Router EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unknown` | What the last endpoint the router chose leaves. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Dynamic Router eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSlipEndpoint** | The uri of the endpoint the Routing Slip or Dynamic Router sent the message to last. It is not set before the first endpoint: a Dynamic Router expression that sends to its endpoints once can return them when this property is null, and null to stop otherwise. |  | String |