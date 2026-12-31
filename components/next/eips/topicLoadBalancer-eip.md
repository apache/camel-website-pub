# Topic Load Balancer

Topic mode for the [Load Balancer](loadBalance-eip.md) EIP. With this policy, all endpoints get a copy of the message.

> **Note**
> The endpoints get the message one after the other. When one fails, the exchange fails, and the endpoints after it do not get the message. To go on after a failure, or to collect the replies, use [Multicast](multicast-eip.md).

## Options

The Topic Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |

## Examples

In this example, we send the message to all three endpoints:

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