# Sticky Load Balancer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Sends all messages with the same key to the same endpoint, such as all orders of one customer. Use it when the endpoint keeps something in memory for the key, or when the messages of a key must stay in order. It is a policy of the [Load Balance](loadBalance-eip.md) EIP.

## Example

The key is the header `customer`. It can be any [expression](../../../manual/expression.md):

**Java**

```java
from("direct:start")
    .loadBalance().sticky(header("customer"))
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
        <header>customer</header>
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
                  expression: customer
            steps:
              - to:
                  uri: seda:x
              - to:
                  uri: seda:y
              - to:
                  uri: seda:z
```

Seven messages go to these endpoints:

       
| Customer | Anna | Ben | Anna | Carl | Dora | Ben | Anna |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Endpoint | `x` | `y` | `x` | `z` | `x` | `y` | `x` |

Anna and Dora have the same endpoint, as there are more customers than endpoints.

## Good to Know

-   A new key goes to the next endpoint in turn. Camel keeps this in memory: it starts anew when the application restarts, and each instance of the application has its own memory.
    
-   All messages without a key go to the same endpoint.
    
-   When an endpoint fails, the exchange fails. The message does not go to another endpoint. See [When an Endpoint Is Down](loadBalance-eip.md#_when_an_endpoint_is_down).
    

## Options

The Sticky Load Balancer eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **correlationExpression** | **Required** The correlation expression to use to calculate the correlation key. |  | ExpressionSubElementDefinition |