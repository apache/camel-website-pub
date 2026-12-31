# Custom Load Balancer

This EIP allows you to use your own [Load Balancer](loadBalance-eip.md) implementation.

## Example

An example using Java DSL:

**Java**

```java
from("direct:start")
    // using our custom load balancer
    .loadBalance(new MyLoadBalancer())
        .to("seda:x")
        .to("seda:y")
        .to("seda:z")
    .end();
```

**XML**

```xml
<camel>
  <!-- this is the implementation of our custom load balancer -->
  <bean name="myBalancer" type="com.foo.MyLoadBalancer"/>

  <route>
    <from uri="direct:start"/>
    <loadBalance>
      <!-- refer to my custom load balancer -->
      <customLoadBalancer ref="myBalancer"/>
      <!-- these are the endpoints to balance -->
      <to uri="seda:x"/>
      <to uri="seda:y"/>
      <to uri="seda:z"/>
    </loadBalance>
  </route>
</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: direct
      parameters:
        name: start
      steps:
        - loadBalance:
            customLoadBalancer:
              ref: myBalancer
            steps:
              - to:
                  uri: seda:x
              - to:
                  uri: seda:y
              - to:
                  uri: seda:z
```

### Implementing a custom Load Balancer

Extend `org.apache.camel.processor.loadbalancer.LoadBalancerSupport`. The method `getProcessors` gives the endpoints, in the order of the route. This load balancer chooses one by the message body:

```java
@BindToRegistry("myBalancer")
public class MyLoadBalancer extends LoadBalancerSupport {

    @Override
    public boolean process(Exchange exchange, AsyncCallback callback) {
        String body = exchange.getMessage().getBody(String.class);
        int index;
        if ("x".equals(body)) {
            index = 0;
        } else if ("y".equals(body)) {
            index = 1;
        } else {
            index = 2;
        }
        return getProcessors().get(index).process(exchange, callback);
    }
}
```

Return what the endpoint returns, and do not call the callback yourself: the endpoint calls it when it is done.

## Options

The Custom Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **ref** | **Required** Refers to the custom load balancer to lookup from the registry. |  | String |