# Random Load Balancer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sends each message to one of the endpoints, and takes a random one. It is a policy of the [Load Balance](loadBalance-eip.md) EIP.

## Example

**Java**

```java
from("direct:start")
    .loadBalance().random()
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
    <randomLoadBalancer/>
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
            randomLoadBalancer: {}
            steps:
              - to:
                  uri: seda:x
              - to:
                  uri: seda:y
              - to:
                  uri: seda:z
```

Seven messages can go to these endpoints, for example:

       
| Message | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Endpoint | `y` | `y` | `y` | `z` | `z` | `x` | `z` |

## Good to Know

-   With few messages, one endpoint can get many more than another one. With many messages, each gets about the same number. For an equal number at any time, use [Round Robin](roundRobinLoadBalancer-eip.md).
    
-   When an endpoint fails, the exchange fails. The message does not go to another endpoint. See [When an Endpoint Is Down](loadBalance-eip.md#_when_an_endpoint_is_down).
    

## Options

The Random Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |