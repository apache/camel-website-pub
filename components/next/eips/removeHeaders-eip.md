# Remove Headers

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Removes all headers whose names match a pattern. For one header, use [Remove Header](removeHeader-eip.md).

## Example

This is the most common use. A web service calls another web service. The message still has the headers of the first request, such as `CamelHttpPath` and `CamelHttpQuery`, and the HTTP component would use them for the second one. So remove them:

**Java**

```java
from("platform-http:/orders")
    .removeHeaders("CamelHttp*")
    .to("http:stock.acme.com/count");
```

**XML**

```xml
<route>
  <from uri="platform-http:/orders"/>
  <removeHeaders pattern="CamelHttp*"/>
  <to uri="http:stock.acme.com/count"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: platform-http:/orders
      steps:
        - removeHeaders:
            pattern: "CamelHttp*"
        - to:
            uri: http:stock.acme.com/count
```

Without this step, Camel would call the other service with the path and the method of the first request. When the URL is not valid then, the call fails with _Invalid url …​ If you are forwarding/bridging http endpoints, then enable the bridgeEndpoint option_.

The headers of the client, such as `Accept` or `Authorization`, are still in the message, and are sent to the other service. Remove them too when it must not get them.

## The Pattern

 
| Pattern | What it removes |
| --- | --- |
| `myHeader` | This header |
| `Camel*` | All headers that start with `Camel` |
| `foo|bar.*` | What the regular expression matches, here `foo` and all headers that start with `bar` |
| `*` | All headers |

Upper and lower case do not matter.

## Remove All Headers

**Java**

```java
from("seda:b")
    .removeHeaders("*")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <removeHeaders pattern="*"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - removeHeaders:
            pattern: "*"
        - to:
            uri: mock:result
```

## Keep Some Headers

`excludePattern` says which headers stay. This removes all headers, except `header1`, `header3` and the ones that start with `Camel`:

**Java**

```java
from("seda:b")
    .removeHeaders("*", "header1", "header3", "Camel*")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="seda:b"/>
  <removeHeaders pattern="*" excludePattern="header1|header3|Camel.*"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: seda:b
      steps:
        - removeHeaders:
            pattern: "*"
            excludePattern: "header1|header3|Camel.*"
        - to:
            uri: mock:result
```

> **Note**
> `excludePattern` is one pattern. A comma does not work: for several names, write a regular expression with `|`. In a regular expression, write `Camel.*`, and not `Camel*`. In Java, you can give several patterns instead.

## Which Headers Are Sent

Most components do not send the headers that start with `Camel` to other systems. All others are sent when the system has headers too, such as HTTP, JMS, Kafka or a [mail](../mail-component.md). When a mail or a request has headers that you do not want, remove them before the `to`.

Related: [Remove Header](removeHeader-eip.md), [Remove Headers](#), [Remove Property](removeProperty-eip.md), [Remove Properties](removeProperties-eip.md) and [Remove Variable](removeVariable-eip.md).

## Options

The Remove Headers eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **pattern** | **Required** Name or pattern of headers to remove. The pattern supports exact match, wildcard (pattern ends with \*), and regular expression (all case-insensitive). |  | String |
| **excludePattern** | Name or pattern of headers to not remove. The pattern supports exact match, wildcard (pattern ends with \*), and regular expression (all case-insensitive). To keep several headers, use a regular expression such as header1|header3. |  | String |

## Message Body

The message body at each side of the Remove Headers EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Removes headers: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).