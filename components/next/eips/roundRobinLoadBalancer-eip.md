# Round Robin Load Balancer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sends each message to the next endpoint in the list, and starts again after the last one. So each endpoint gets the same number of messages. It is a policy of the [Load Balance](loadBalance-eip.md) EIP.

## Example

**Java**

```java
from("direct:start")
    .loadBalance().roundRobin()
        .to("seda:x")
        .to("seda:y")
        .to("seda:z")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <loadBalance>
    <roundRobinLoadBalancer/>
    <to uri="seda:x"/>
    <to uri="seda:y"/>
    <to uri="seda:z"/>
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
            roundRobinLoadBalancer: {}
            steps:
              - to:
                  uri: seda:x
              - to:
                  uri: seda:y
              - to:
                  uri: seda:z
```

The route, drawn by Camel:

![Diagram: from direct:start to a load balancer with seda:x, seda:y and seda:z next to each other](_images/eip/route-roundRobinLoadBalancer.png)

Seven messages go to these endpoints:

       
| Message | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Endpoint | `x` | `y` | `z` | `x` | `y` | `z` | `x` |

## Good to Know

-   Each instance of the application counts for itself, and starts with the first endpoint.
    
-   An endpoint that is slow gets as many messages as a fast one. When one server is stronger than the others, use [Weighted](weightedLoadBalancer-eip.md).
    
-   When an endpoint fails, the exchange fails. The message does not go to another endpoint. See [When an Endpoint Is Down](loadBalance-eip.md#_when_an_endpoint_is_down).
    

## Options

The Round Robin Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |