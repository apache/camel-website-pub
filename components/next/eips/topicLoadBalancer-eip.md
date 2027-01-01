# Topic Load Balancer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sends each message to all the endpoints, one after the other. Each one gets a copy. It is a policy of the [Load Balance](loadBalance-eip.md) EIP.

> **Tip**
> [Multicast](multicast-eip.md) does the same and can do more: send to all at the same time, go on after a failure, and collect the replies. Use it for a new route.

## Example

**Java**

```java
from("direct:start")
    .loadBalance().topic()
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
    <topicLoadBalancer/>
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
            topicLoadBalancer: {}
            steps:
              - to:
                  uri: seda:x
              - to:
                  uri: seda:y
              - to:
                  uri: seda:z
```

Two messages go to these endpoints:

 
| Message | Endpoints |
| --- | --- |
| 1 | `x`, `y`, `z` |
| 2 | `x`, `y`, `z` |

## Good to Know

-   When an endpoint fails, the exchange fails. The endpoints before it have the message already, and those after it do not get it.
    
-   The route goes on with the message that it had before. The replies of the endpoints are not used.
    

## Options

The Topic Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |