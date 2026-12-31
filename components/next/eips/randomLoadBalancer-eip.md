# Random Load Balancer

Random mode for the [Load Balancer](loadBalance-eip.md) EIP.

The destination endpoints are selected randomly. This is a well-known and classic policy, which spreads the load randomly.

> **Note**
> When an endpoint fails, the exchange fails. The message does not go to another endpoint. See [When an Endpoint Is Down](loadBalance-eip.md#_when_an_endpoint_is_down).

The Random Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |

## Example

We want to load balance between three endpoints in random mode.

This is done as follows:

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