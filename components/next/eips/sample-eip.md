# Sample

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Sample EIP lets one message through from time to time, and stops the others. Use it to look at a few messages of a busy route, such as one per second for a dashboard, or every 100th for a check.

![The sampling throttler receives messages 1, 2 and 3, and lets only message 3 through](_images/eip/Sample.png)

 
| Sample by | Which message goes through |
| --- | --- |
| `samplePeriod`, 1 second when you set nothing | The first message, and then the first one after each period |
| `messageFrequency` | Every nth message: with 10, the messages 10, 20, 30 and so on |

To limit how many messages go through per second without losing any, use [Throttle](throttle-eip.md).

## Sampling by Time

This route lets one message per 5 seconds through:

**Java**

```java
from("direct:sample")
    .sample(Duration.ofSeconds(5))
    .to("direct:sampled");
```

**XML**

```xml
<route>
    <from uri="direct:sample"/>
    <sample samplePeriod="5s"/>
    <to uri="direct:sampled"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:sample
      steps:
        - sample:
            samplePeriod: 5s
        - to:
            uri: direct:sampled
```

Without a period, as in `.sample()`, it is one message per second.

## Sampling by Number of Messages

This route lets every 10th message through:

**Java**

```java
from("direct:sample")
    .sample(10)
    .to("direct:sampled");
```

**XML**

```xml
<route>
    <from uri="direct:sample"/>
    <sample messageFrequency="10"/>
    <to uri="direct:sampled"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:sample
      steps:
        - sample:
            messageFrequency: 10
        - to:
            uri: direct:sampled
```

## What Happens to the Other Messages

The messages that do not go through [stop](stop-eip.md): no step after the Sample gets them, and neither do the next steps of a route that calls this one with [Direct](../direct-component.md).

Most of the time, you want to process all the messages, and look at some of them. For that, send a copy to the sampling route with [Wire Tap](wireTap-eip.md). Here, `direct:regularProcessing` gets every message, and `direct:sampleProcessing` every 10th:

**Java**

```java
from("direct:start")
  .wireTap("direct:sample")
  .to("direct:regularProcessing");

from("direct:sample")
  .sample(10)
  .to("direct:sampleProcessing");
```

**XML**

```xml
<routes>
  <route>
      <from uri="direct:start"/>
      <wireTap uri="direct:sample"/>
      <to uri="direct:regularProcessing"/>
  </route>
  <route>
      <from uri="direct:sample"/>
      <sample messageFrequency="10"/>
      <to uri="direct:sampleProcessing"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - wireTap:
            uri: direct:sample
        - to:
            uri: direct:regularProcessing
- route:
    from:
      uri: direct:sample
      steps:
        - sample:
            messageFrequency: 10
        - to:
            uri: direct:sampleProcessing
```

## Options

The Sample eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **samplePeriod** | The period between samples, using a time-based approach. Default is 1 second. | 1000 | String |
| **messageFrequency** | The frequency of samples as a message count, using a message-frequency approach. For example, a value of 5 means every 5th message is sampled. |  | Long |

## Message Body

The message body at each side of the Sample EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Lets one message in a period through and stops the others: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).