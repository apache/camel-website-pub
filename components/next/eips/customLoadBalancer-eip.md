# Custom Load Balancer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Your own Java code says which endpoint gets the message. It is a policy of the [Load Balance](loadBalance-eip.md) EIP.

> **Tip**
> To choose an endpoint by the content of the message, a [Choice](choice-eip.md) is easier. Write your own load balancer when it needs to know more, such as how busy the endpoints are.

## Example

The route has two endpoints, and uses the load balancer `myBalancer`:

**Java**

```java
from("direct:start")
    .loadBalance(new MyLoadBalancer())
        .to("seda:large")
        .to("seda:normal")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <loadBalance>
    <customLoadBalancer ref="myBalancer"/>
    <to uri="seda:large"/>
    <to uri="seda:normal"/>
  </loadBalance>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - loadBalance:
            customLoadBalancer:
              ref: myBalancer
            steps:
              - to:
                  uri: seda:large
              - to:
                  uri: seda:normal
```

### The Java Class

Extend `LoadBalancerSupport`. The method `getProcessors` gives the endpoints, in the order of the route. This one sends orders above 1000 to the first endpoint:

_Java-only: a load balancer that looks at the amount of the order_

```java
import org.apache.camel.AsyncCallback;
import org.apache.camel.BindToRegistry;
import org.apache.camel.Exchange;
import org.apache.camel.processor.loadbalancer.LoadBalancerSupport;

@BindToRegistry("myBalancer")
public class MyLoadBalancer extends LoadBalancerSupport {

    @Override
    public boolean process(Exchange exchange, AsyncCallback callback) {
        int amount = exchange.getMessage().getHeader("amount", 0, Integer.class);
        int index = amount > 1000 ? 0 : 1;
        return getProcessors().get(index).process(exchange, callback);
    }
}
```

-   Return what the endpoint returns, and do not call the callback yourself. The endpoint calls it when it is done.
    
-   Many messages use the same object, also at the same time. So a counter must be an `AtomicInteger`, and not an `int`.
    
-   `@BindToRegistry` gives the name for XML and YAML, with Camel Main and the Camel CLI. With Spring Boot, use `@Component("myBalancer")` instead.
    

## Options

The Custom Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **ref** | **Required** Refers to the custom load balancer to lookup from the registry. |  | String |