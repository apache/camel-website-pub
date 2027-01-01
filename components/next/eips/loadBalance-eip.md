# Load Balance

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Load Balance EIP has a list of endpoints, and sends each message to one of them. A policy says which one.

## Example

The messages go to the two services in turn:

**Java**

```java
from("direct:start")
    .loadBalance().roundRobin()
        .to("http:service1")
        .to("http:service2")
    .end();
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <loadBalance>
        <roundRobinLoadBalancer/>
        <to uri="http:service1"/>
        <to uri="http:service2"/>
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
                  uri: http:service1
              - to:
                  uri: http:service2
```

## Built-in load balancing policies

  
| Policy | Which endpoint gets the message | When that endpoint fails |
| --- | --- | --- |
| [Failover](failoverLoadBalancer-eip.md) | The first one. With `roundRobin` or `sticky`, it starts at another one. | The message goes to the next endpoint |
| [Round Robin](roundRobinLoadBalancer-eip.md) | Each one in turn | The exchange fails |
| [Random](randomLoadBalancer-eip.md) | A random one | The exchange fails |
| [Weighted](weightedLoadBalancer-eip.md) | More messages for the endpoints with a higher number | The exchange fails |
| [Sticky](stickyLoadBalancer-eip.md) | The same one for all messages with the same key, such as a customer id | The exchange fails |
| [Topic](topicLoadBalancer-eip.md) | All of them, one after the other | The exchange fails, and the endpoints after it do not get the message |
| [Custom](customLoadBalancer-eip.md) | Your own code decides | Your own code decides |

## When an Endpoint Is Down

Only Failover tries another endpoint. The other policies do not know that an endpoint is down, and send it messages as before: with two endpoints and Round Robin, every second message fails.

[Redelivery](../../../manual/error-handler.md) does not change this. The error handler tries the same endpoint again, not the next one.

To spread the messages, and also skip an endpoint that fails, use [Failover with `roundRobin`](failoverLoadBalancer-eip.md#_using_round_robin_mode).

## See Also

-   [Multicast](multicast-eip.md), to send a message to several endpoints and collect the replies
    
-   [Recipient List](recipientList-eip.md), when the message says which endpoints get it
    
-   [Circuit Breaker](circuitBreaker-eip.md), to stop calling a service that is down