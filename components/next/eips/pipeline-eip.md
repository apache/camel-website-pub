# Pipeline

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

In a pipeline, a message goes through one step after the other, and the result of a step is the input of the next one, as with `|` in a Linux shell. It is the [Pipes and Filters](https://www.enterpriseintegrationpatterns.com/patterns/messaging/PipesAndFilters.html) pattern from the [EIP patterns](enterprise-integration-patterns.md).

![An incoming order goes through the filters decrypt, authenticate and de-dup, connected by pipes, and comes out as a clean order](_images/eip/PipesAndFilters.gif)

Every route is a pipeline already. You only need the Pipeline EIP to put some steps together where another EIP takes each step as a branch of its own.

## Example

A [Multicast](multicast-eip.md) sends a copy of the message to each of its steps. Here, each branch has several steps, so each one is a pipeline. The first one calls a bean, and logs the result. The second one calls two beans, and sends the result to a queue:

**Java**

```java
from("activemq:SomeQueue")
    .multicast()
        .pipeline()
            .to("bean:something")
            .to("log:something")
        .end()
        .pipeline()
            .to("bean:foo")
            .to("bean:bar")
            .to("activemq:OutputQueue")
        .end()
    .end() // ends multicast
    .to("log:result");
```

Notice how we have to use `end()` to mark the end of the blocks.

**XML**

```xml
<route>
  <from uri="activemq:SomeQueue"/>
  <multicast>
    <pipeline>
      <to uri="bean:something"/>
      <to uri="log:Something"/>
    </pipeline>
    <pipeline>
      <to uri="bean:foo"/>
      <to uri="bean:bar"/>
      <to uri="activemq:OutputQueue"/>
    </pipeline>
  </multicast>
  <to uri="log:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:SomeQueue
      steps:
        - multicast:
            steps:
              - pipeline:
                  steps:
                    - to:
                        uri: bean:something
                    - to:
                        uri: log:something
              - pipeline:
                  steps:
                    - to:
                        uri: bean:foo
                    - to:
                        uri: bean:bar
                    - to:
                        uri: activemq:OutputQueue
        - to:
            uri: log:result
```

In Java, each block ends with `end()`.

The route above, drawn by Camel:

![Diagram: from the queue SomeQueue to a multicast with two pipelines next to each other, each with its own steps below each other, and then to log:result](_images/eip/route-pipeline.png)

## A Route Is a Pipeline

This route has a pipeline with three steps:

**Java**

```java
from("activemq:cheese")
    .pipeline()
        .to("bean:foo")
        .to("bean:bar")
        .to("activemq:wine");
```

**XML**

```xml
<route>
    <from uri="activemq:cheese"/>
    <pipeline>
        <to uri="bean:foo"/>
        <to uri="bean:bar"/>
        <to uri="activemq:wine"/>
    </pipeline>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:cheese
      steps:
        - pipeline:
            steps:
              - to:
                  uri: bean:foo
              - to:
                  uri: bean:bar
              - to:
                  uri: activemq:wine
```

It does the same as the route without it, which is how you would write it:

**Java**

```java
from("activemq:cheese")
    .to("bean:foo")
    .to("bean:bar")
    .to("activemq:wine");
```

**XML**

```xml
<route>
    <from uri="activemq:cheese"/>
    <to uri="bean:foo"/>
    <to uri="bean:bar"/>
    <to uri="activemq:wine"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:cheese
      steps:
        - to:
            uri: bean:foo
        - to:
            uri: bean:bar
        - to:
            uri: activemq:wine
```

## Pipeline or Multicast?

  
|  | Pipeline | [Multicast](multicast-eip.md) |
| --- | --- | --- |
| Each step gets | The result of the step before | A copy of the message that came in |
| The steps run | One after the other | One after the other, or at the same time with `parallelProcessing` |
| The route goes on with | The result of the last step | The result of the [aggregation strategy](aggregation-strategy.md), or of the last step when there is none |

## Options

The Pipeline eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Pipeline EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What its steps end with. |
| **Steps** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).