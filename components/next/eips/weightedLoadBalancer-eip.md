# Weighted Load Balancer

Weighted mode for [Load Balancer](loadBalance-eip.md) EIP. Each endpoint has a number, and gets that share of the messages.

> **Note**
> When an endpoint fails, the exchange fails. The message does not go to another endpoint. See [When an Endpoint Is Down](loadBalance-eip.md#_when_an_endpoint_is_down).

## Options

The Weighted Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **distributionRatio** | **Required** The distribution ratio is a delimited String consisting of integer weights separated by delimiters for example "2,3,5". The distributionRatio must match the number of endpoints and/or processors specified in the load balancer list. |  | String |
| **distributionRatioDelimiter** | Delimiter used to specify the distribution ratio. The default value is comma. | , | String |
| **roundRobin** | Whether to enable round robin mode. By default the weighted distribution mode is used. | false | Boolean |

## Examples

In this example, most messages go to the first endpoint, and only a few to the last.

The distribution ratio is `7 = 4 + 2 + 1`. Of every 7 messages, 4 go to the first endpoint, 2 to the second, and 1 to the last.

Each ratio must be zero or a positive number. At least one ratio must be positive, and the sum must not be greater than `2147483647`. Otherwise, the route fails to start. An endpoint with ratio `0` does not receive any messages.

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