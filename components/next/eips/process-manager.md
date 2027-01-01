# Process Manager

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A message goes through several steps, but which step comes next depends on the result of the last one. A Process Manager knows where the message is in the process, and decides after each step what comes next.

It is the [Process Manager](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ProcessManager.html) from the [EIP patterns](enterprise-integration-patterns.md) book. In Camel, you use the [Dynamic Router](dynamicRouter-eip.md) for it.

![A trigger message starts the process manager, which calls process A, B and C one after the other, and decides after each reply what comes next](_images/eip/ProcessManager.gif)

## Example

An order is checked, paid and shipped. When the product is not in stock, it is ordered from the supplier first:

**Java**

```java
from("direct:orders")
    .dynamicRouter().method("orderProcess", "next")
    .log("Order ${body} is done");
```

**XML**

```xml
<route>
  <from uri="direct:orders"/>
  <dynamicRouter>
    <method ref="orderProcess" method="next"/>
  </dynamicRouter>
  <log message="Order ${body} is done"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:orders
      steps:
        - dynamicRouter:
            expression:
              method:
                ref: orderProcess
                method: next
        - log:
            message: "Order ${body} is done"
```

The bean is the process manager. Camel calls it before the first step and after each one, until it returns `null`:

_Java-only: the bean that decides the next step_

```java
import org.apache.camel.BindToRegistry;
import org.apache.camel.Exchange;
import org.apache.camel.ExchangeProperty;
import org.apache.camel.Header;

@BindToRegistry("orderProcess")
public class OrderProcess {

    public String next(@ExchangeProperty(Exchange.SLIP_ENDPOINT) String previous, @Header("inStock") Boolean inStock) {
        if (previous == null) {
            return "direct:check-stock";
        }
        return switch (previous) {
            case "direct://check-stock" -> Boolean.TRUE.equals(inStock) ? "direct:payment" : "direct:order-from-supplier";
            case "direct://order-from-supplier" -> "direct:payment";
            case "direct://payment" -> "direct:ship";
            default -> null;
        };
    }
}
```

Each step is a route of its own. The one for `direct:check-stock` sets the header `inStock`, and the bean reads it to decide. These are the steps of two orders:

 
| In stock | Steps |
| --- | --- |
| Yes | `check-stock`, `payment`, `ship` |
| No | `check-stock`, `order-from-supplier`, `payment`, `ship` |

Camel gives the last endpoint in its full form, so the bean compares with `direct://payment`, and not `direct:payment`.

## Which One to Use

 
| Use | When |
| --- | --- |
| [Pipeline](pipeline-eip.md), so a normal route | The steps are always the same |
| [Routing Slip](routingSlip-eip.md) | The steps are known when the message arrives, and run one after the other |
| [Dynamic Router](dynamicRouter-eip.md) | The next step depends on the result of the last one |
| [Multicast](multicast-eip.md) with parallel processing | Some steps can run at the same time. It can be one step of a Dynamic Router. |
| [Saga](saga-eip.md) | The steps that are done must be undone when a later one fails |
| A process engine, with the [Flowable](../flowable-component.md) or [Camunda](../camunda-component.md) component | The process runs for days, waits for people, or must go on after a restart |
> **Note**
> The Dynamic Router keeps its state in the message, in memory. When the application stops in the middle of a process, the state is lost, and the message starts again from the beginning if the broker delivers it again.