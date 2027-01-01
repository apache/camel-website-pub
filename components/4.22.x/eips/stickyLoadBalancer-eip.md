# Sticky Load Balancer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sticky mode for the [Load Balancer](loadBalance-eip.md) EIP.

A stick mode means that a correlation key (calculated as [Expression](../../../manual/expression.md)) is used to determine the destination. This allows routing all messages with the same key to the same destination.

## Options

The Sticky Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **correlationExpression** | **Required** The correlation expression to use to calculate the correlation key. |  | ExpressionSubElementDefinition |

## Exchange properties

The Sticky Load Balancer eip has no exchange properties.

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
            steps:
              - stickyLoadBalancer:
                  correlationExpression:
                    header:
                      expression: myKey
              - to:
                  uri: seda:x
              - to:
                  uri: seda:y
              - to:
                  uri: seda:z
```