# Sticky Load Balancer

Sticky mode for the [Load Balancer](loadBalance-eip.md) EIP.

Sticky mode means that a correlation key (calculated as [Expression](../../../manual/expression.md)) is used to determine the destination. This allows routing all messages with the same key to the same destination.

The first message with a new key goes to the next endpoint in turn. Camel remembers this in memory: it starts anew when the application restarts, and each instance of the application has its own memory.

> **Note**
> When an endpoint fails, the exchange fails. The message does not go to another endpoint. See [When an Endpoint Is Down](loadBalance-eip.md#_when_an_endpoint_is_down).

## Options

The Sticky Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **correlationExpression** | **Required** The correlation expression to use to calculate the correlation key. |  | ExpressionSubElementDefinition |

## Examples

In this case, we are using the header myKey as correlation expression:

**Java**

```java
from("direct:start")
    .loadBalance().sticky(header("myKey"))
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
       <stickyLoadBalancer>
           <correlationExpression>
               <header>myKey</header>
           </correlationExpression>
       </stickyLoadBalancer>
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
            stickyLoadBalancer:
              correlationExpression:
                header:
                  expression: myKey
            steps:
              - to:
                  uri: seda:x
              - to:
                  uri: seda:y
              - to:
                  uri: seda:z
```