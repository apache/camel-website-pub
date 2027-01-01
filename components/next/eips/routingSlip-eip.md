# Routing Slip

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

With a Routing Slip, a message goes through several endpoints, one after the other, and each message can have its own list of them. It is the [Routing Slip](https://www.enterpriseintegrationpatterns.com/patterns/messaging/RoutingTable.html) from the [EIP patterns](enterprise-integration-patterns.md).

![A routing slip with A and C is attached to the message, which then goes to process A and from there to process C, and not to process B](_images/eip/RoutingTableSimple.gif)

## Example

An order from the US goes through two routes. All others also go through customs:

**Java**

```java
from("jms:queue:orders")
    .setVariable("slip", simple("${header.country == 'US' ? 'direct:tax,direct:ship' : 'direct:customs,direct:tax,direct:ship'}"))
    .routingSlip(variable("slip"));
```

**XML**

```xml
<route>
    <from uri="jms:queue:orders"/>
    <setVariable name="slip">
        <simple>${header.country == 'US' ? 'direct:tax,direct:ship' : 'direct:customs,direct:tax,direct:ship'}</simple>
    </setVariable>
    <routingSlip>
        <variable>slip</variable>
    </routingSlip>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: jms:queue:orders
      steps:
        - setVariable:
            name: slip
            expression:
              simple:
                expression: "${header.country == 'US' ? 'direct:tax,direct:ship' : 'direct:customs,direct:tax,direct:ship'}"
        - routingSlip:
            expression:
              variable:
                expression: slip
```

The result of each endpoint is the message for the next one, as in a [pipeline](pipeline-eip.md).

> **Warning**
> Never take the endpoints from a header or body that somebody else can set, such as a client of an HTTP service: they could send the message to any endpoint, for example to a file or a server of their choice. Let the route compute them, and only from values that you know.

## The Slip

The slip is the result of an [expression](../../../manual/expression.md): a text with the endpoints and a comma between them, or a `Collection`, `Iterable`, `Iterator` or array. The expression can also be a [method of a bean](../languages/bean-language.md) that returns one of them.

-   When an endpoint URI has a comma in it, set another separator with `uriDelimiter`, or use a list.
    
-   When the slip is empty, the message goes nowhere, and the route goes on.
    
-   Camel computes the slip once, at the start. When a step must decide about the next one, use the [Dynamic Router](dynamicRouter-eip.md).
    
-   The exchange property `CamelSlipEndpoint` (`Exchange.SLIP_ENDPOINT`) has the current endpoint.
    

Camel keeps the producers for the endpoints of the slips in a cache. When there are thousands of different ones, see the option `cacheSize`.

## When a step fails

When a step fails with an exception, the Routing Slip stops. The remaining endpoints of the slip are not called, and the exception is handled by the error handler of the route, as with any other EIP.

Each step is sent within the error handler of the route that has the `routingSlip`. So redelivery configured on that route (with `errorHandler` or `onException` and `maximumRedeliveries`) retries only the failing step, not the whole slip from the first endpoint. When a redelivery succeeds, the Routing Slip continues with the next endpoint of the slip. Inside a [doTry](doTry-eip.md) block, the steps are not wrapped in the error handler, so a failing step is not redelivered and the exception goes to the `doCatch`.

A step that is a route of its own, such as `direct:foo`, can also have its own error handling.

## Ignore Invalid Endpoints

The Routing Slip supports `ignoreInvalidEndpoints` (like [Recipient List](recipientList-eip.md) EIP). You can use it to skip endpoints which are invalid.

**Java**

```java
from("direct:start")
  .routingSlip(header("myHeader")).ignoreInvalidEndpoints();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <routingSlip ignoreInvalidEndpoints="true">
    <header>myHeader</header>
  </routingSlip>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - routingSlip:
            ignoreInvalidEndpoints: true
            expression:
              header:
                expression: myHeader
```

Then let us say the `myHeader` contains the following two endpoints `direct:foo,xxx:bar`. The first endpoint is valid and works. However, the second one is invalid and will just be ignored. Camel logs at DEBUG level about it, so you can see why the endpoint was invalid.

## Which One Do I Need?

  
| Use | When | The route decides |
| --- | --- | --- |
| [Choice](choice-eip.md) | The route has all the ways in it, and one of them is for this message | Once |
| [To D](toD-eip.md) | The address of one endpoint depends on the message | Once |
| [Recipient List](recipientList-eip.md) | Many endpoints get a copy of the same message | Once |
| [Routing Slip](#) | The message goes through many endpoints, one after the other | Once, at the start |
| [Dynamic Router](dynamicRouter-eip.md) | The same, but the next endpoint depends on the result of the last one | After each endpoint |

## Options

The Routing Slip eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **expression** | **Required** The expression to compute the routing slip of endpoint URIs. The result is a delimited list of endpoint URIs that defines the series of processing steps. |  | ExpressionDefinition |
| **uriDelimiter** | The delimiter used to separate endpoint URIs in the routing slip expression. Default is comma. | , | String |
| **ignoreInvalidEndpoints** | If enabled then invalid endpoint URIs are ignored and logged instead of throwing an exception. | false | Boolean |
| **cacheSize** | Configures the cache size for ProducerCache which caches producers for reuse. The default cache size is 1000. Set to -1 to turn off caching. |  | Integer |
| **allowedSchemes** | Sets an optional comma-separated allow-list of component schemes that the dynamic recipient may resolve to (e.g. http,https). When set, a dynamic endpoint whose scheme is not in the list is rejected. This is a defence-in-depth restriction, useful for low-code / Kamelet deployments; by default (unset) any scheme is allowed. |  | String |

## Message Body

The message body at each side of the Routing Slip EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unknown` | What the last endpoint of the slip leaves. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

> **Tip**
> See the `cacheSize` option for more details on _how much cache_ to use depending on how many or few unique endpoints are used.

## Exchange properties

The Routing Slip eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelSlipEndpoint** | The uri of the endpoint the Routing Slip or Dynamic Router sent the message to last. It is not set before the first endpoint: a Dynamic Router expression that sends to its endpoints once can return them when this property is null, and null to stop otherwise. |  | String |
| **CamelToEndpoint** | Endpoint URI where this Exchange is being sent to. |  | String |