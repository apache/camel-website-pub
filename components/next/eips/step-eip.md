# Step

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

A Step gives a name to some steps of a route. It does not change what the route does. It is for management and monitoring: a long route has a few steps such as `validate` and `enrich`, and each of them has its own statistics.

So there are statistics on four levels:

1.  the application (the CamelContext)
    
2.  each route
    
3.  each Step
    
4.  each processor
    

## Example

The bean and the queue are the step `foo`:

**Java**

```java
from("activemq:SomeQueue")
    .step("foo")
      .bean("foo")
      .to("activemq:OutputQueue")
    .end()
    .to("direct:bar");
```

**XML**

In XML, you use the `<step>` tag:

```xml
<route>
  <from uri="activemq:SomeQueue"/>
  <step id="foo">
    <bean ref="foo"/>
    <to uri="activemq:OutputQueue"/>
  </step>
  <to uri="direct:bar"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:SomeQueue
      steps:
        - step:
            id: foo
            steps:
              - bean:
                  ref: foo
              - to:
                  uri: activemq:OutputQueue
        - to:
            uri: direct:bar
```

> **Note**
> In YAML, `step` is the EIP, and `steps` is the list of what is in it.

The route above, drawn by Camel:

![Diagram: from the queue SomeQueue to a step with a bean and the queue OutputQueue in it, and then to direct:bar](_images/eip/route-step.png)

A route can have many of them:

**Java**

```java
from("activemq:SomeQueue")
    .step("foo")
      .bean("foo")
      .to("activemq:OutputQueue")
    .end()
    .step("bar")
      .bean("something")
      .to("log:Something")
    .end();
```

**XML**

```xml
<route>
  <from uri="activemq:SomeQueue"/>
  <step id="foo">
    <bean ref="foo"/>
    <to uri="activemq:OutputQueue"/>
  </step>
  <step id="bar">
    <bean ref="something"/>
    <to uri="log:Something"/>
  </step>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: activemq:SomeQueue
      steps:
        - step:
            id: foo
            steps:
              - bean:
                  ref: foo
              - to:
                  uri: activemq:OutputQueue
        - step:
            id: bar
            steps:
              - bean:
                  ref: something
              - to:
                  uri: log:Something
```

## Statistics

Each Step is an MBean in [JMX](../../../manual/jmx.md), under `type=steps`, with the number of messages and failures, and the processing times. The operation `dumpStepStatsAsXml` of the MBeans of the CamelContext and of the route returns the statistics of all the steps as XML.

In the route, the exchange property `CamelStepId` has the id of the current step, for example for a log message: `${exchangeProperty.CamelStepId}`.

## Options

The Step eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Step EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What its steps end with. |
| **Steps** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## Exchange properties

The Step eip supports the following exchange properties which are listed below.

The exchange properties are set on the `Exchange` by the EIP, unless otherwise specified in the description. This means those properties are available after this EIP has completed processing the `Exchange`.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelStepId** | The id of the Step EIP. |  | String |