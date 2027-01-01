# Kamelet

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Calls a Kamelet that decides itself when the route goes on, such as one that collects five messages into one. For all other Kamelets, use the [kamelet](../kamelet-component.md) component, as in `to("kamelet:name")`.

## Example

This Kamelet collects messages, and sends one to `kamelet:sink` when it has enough. Here, it is a [route template](../../../manual/route-template.md):

**Java**

```java
routeTemplate("collect")
    .templateParameter("count")
    .from("kamelet:source")
    .aggregate(constant(true))
            .completionSize("{{count}}")
            .aggregationStrategy(AggregationStrategies.string(","))
        .to("kamelet:sink")
    .end();
```

**XML**

```xml
<camel>

  <bean name="join" type="org.apache.camel.processor.aggregate.StringAggregationStrategy">
    <properties>
      <property key="delimiter" value=","/>
    </properties>
  </bean>

  <routeTemplate id="collect">
    <templateParameter name="count"/>
    <route>
      <from uri="kamelet:source"/>
      <aggregate completionSize="{{count}}" aggregationStrategy="join">
        <correlationExpression>
          <constant>true</constant>
        </correlationExpression>
        <to uri="kamelet:sink"/>
      </aggregate>
    </route>
  </routeTemplate>

</camel>
```

**YAML**

```yaml
- beans:
    - name: join
      type: org.apache.camel.processor.aggregate.StringAggregationStrategy
      properties:
        delimiter: ","
- routeTemplate:
    id: collect
    parameters:
      - name: count
    from:
      uri: kamelet:source
      steps:
        - aggregate:
            completionSize: "{{count}}"
            aggregationStrategy: join
            correlationExpression:
              constant:
                expression: "true"
            steps:
              - to:
                  uri: kamelet:sink
```

The route calls it with `kamelet`. The steps after it run once for five messages:

**Java**

```java
from("direct:start")
    .kamelet("collect?count=5")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <kamelet name="collect?count=5">
    <to uri="mock:result"/>
  </kamelet>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - kamelet:
            name: collect?count=5
            steps:
              - to:
                  uri: mock:result
```

With `to("kamelet:collect?count=5")` instead, the steps after it run for each message, with the message as it was.

## Dependency

The EIP is in `camel-kamelet`. The Camel CLI adds it itself.

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-kamelet</artifactId>
</dependency>
```

## Options

The Kamelet eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **name** | **Required** Name of the Kamelet (templateId/routeId) to call. Options for the kamelet can be specified using uri syntax, eg myname?count=4&type=gold. |  | String |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the Kamelet EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unknown` | What the Kamelet route leaves. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).