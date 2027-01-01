# Weighted Load Balancer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sends more messages to some endpoints than to others. Use it when one server is stronger, or to send only a few messages to a new version of a service. It is a policy of the [Load Balance](loadBalance-eip.md) EIP.

## Example

The ratio `4,2,1` has one number for each endpoint. Of every 7 messages, 4 go to the first endpoint, 2 to the second, and 1 to the third:

**Java**

```java
from("direct:start")
    .loadBalance().weighted("4,2,1")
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
    <weightedLoadBalancer distributionRatio="4,2,1"/>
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
            weightedLoadBalancer:
              distributionRatio: "4,2,1"
            steps:
              - to:
                  uri: seda:x
              - to:
                  uri: seda:y
              - to:
                  uri: seda:z
```

The order in each round is random. Two rounds can look like this:

       
| Message | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| First round | `x` | `y` | `x` | `x` | `z` | `y` | `x` |
| Second round | `z` | `y` | `x` | `y` | `x` | `x` | `x` |

## Good to Know

-   There must be one number for each endpoint. If not, the route does not start.
    
-   An endpoint with `0` gets no messages. At least one number must be higher than `0`, none can be negative, and the sum can be `2147483647` at most.
    
-   When an endpoint fails, the exchange fails. The message does not go to another endpoint. See [When an Endpoint Is Down](loadBalance-eip.md#_when_an_endpoint_is_down).
    

## Options

The Weighted Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **distributionRatio** | **Required** The distribution ratio is a delimited String consisting of integer weights separated by delimiters for example "2,3,5". The distributionRatio must match the number of endpoints and/or processors specified in the load balancer list. |  | String |
| **distributionRatioDelimiter** | Delimiter used to specify the distribution ratio. The default value is comma. | , | String |
| **roundRobin** | Whether to enable round robin mode. By default the weighted distribution mode is used. | false | Boolean |