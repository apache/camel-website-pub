# A2A Sub Task

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Tell the caller of an [A2A](../a2a-component.md) agent how far the work is. Put some steps into a sub task, and Camel sends a text before them, after them, and when they fail.

## Example

**Java**

```java
from("a2a:classpath:card.json")
    .a2aSubTask()
        .id("find")
        .emitBefore("Looking up the order")
        .emitAfter("Found order ${body}")
        .emitOnError("Not found: ${exception.message}")
        .to("direct:findOrder")
    .end()
    .a2aSubTask()
        .id("ask")
        .emitBefore("Asking the warehouse")
        .emitAfter("The warehouse has answered")
        .to("direct:askWarehouse")
    .end()
    .setBody(simple("The order is ${body}"));
```

**XML**

```xml
<route>
  <from uri="a2a:classpath:card.json"/>
  <a2aSubTask id="find"
              emitBefore="Looking up the order"
              emitAfter="Found order ${body}"
              emitOnError="Not found: ${exception.message}">
    <to uri="direct:findOrder"/>
  </a2aSubTask>
  <a2aSubTask id="ask"
              emitBefore="Asking the warehouse"
              emitAfter="The warehouse has answered">
    <to uri="direct:askWarehouse"/>
  </a2aSubTask>
  <setBody>
    <simple>The order is ${body}</simple>
  </setBody>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: a2a:classpath:card.json
      steps:
        - a2aSubTask:
            id: "find"
            emitBefore: "Looking up the order"
            emitAfter: "Found order ${body}"
            emitOnError: "Not found: ${exception.message}"
            steps:
              - to:
                  uri: direct:findOrder
        - a2aSubTask:
            id: "ask"
            emitBefore: "Asking the warehouse"
            emitAfter: "The warehouse has answered"
            steps:
              - to:
                  uri: direct:askWarehouse
        - setBody:
            expression:
              simple:
                expression: "The order is ${body}"
```

A caller that wants progress gets all these texts while the route runs, and at the end the answer. Others only get the answer. See [Be an Agent](../others/a2a-consumer.md#_sse_streaming_with_a2aemit).

## Good to Know

-   The texts are [Simple](../languages/simple-language.md) expressions. When such an expression has a mistake, the route fails
    
-   All three texts are optional
    
-   After `emitOnError`, the error goes on as if there was no sub task. So your error handling works as usual
    
-   When a text cannot be sent, the route goes on. The reason is in the log with the level `DEBUG`
    
-   When the route was not called as an agent, no text is sent. To fail then, set `failIfNoTaskContext=true`
    
-   Give each sub task an `id`, to find it again in traces
    

## Options

The A2A Sub Task eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **emitBefore** | Simple expression template to emit before the nested steps run. |  | String |
| **emitAfter** | Simple expression template to emit after the nested steps complete successfully. |  | String |
| **emitOnError** | Simple expression template to emit when the nested steps fail. |  | String |
| **failIfNoTaskContext** | Whether to fail if the current Exchange does not have an active A2A task context. | false | Boolean |
| **outputs** | **Required** |  | List |

## Message Body

The message body at each side of the A2A Sub Task EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | what its steps end with | What its steps end with. |
| **Steps** | `unchanged` | 
 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).