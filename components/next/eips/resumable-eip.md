# Resumable

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Resumable EIP allows consuming data from the last known offset after a restart, using a resume strategy to track and restore the position.

This is useful when consuming large data sources where you want to avoid reprocessing data that has already been consumed. The resume strategy points the consumer to the exact offset to resume operations.

## Example

This route reads only the lines that were added to a file since the last time, also after a restart:

**Java**

```java
from("file:{{log.dir}}?fileName=app.log&noop=true&idempotent=false&delay=5000")
    .resumable("fileOffsets")
    .process("readNewLines")
    .filter(simple("${body} != ''"))
        .log("New lines: ${body}")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:{{log.dir}}?fileName=app.log&amp;noop=true&amp;idempotent=false&amp;delay=5000"/>
  <resumable resumeStrategy="fileOffsets"/>
  <process ref="readNewLines"/>
  <filter>
    <simple>${body} != ''</simple>
    <log message="New lines: ${body}"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:{{log.dir}}
      parameters:
        fileName: app.log
        noop: true
        idempotent: false
        delay: 5000
      steps:
        - resumable:
            resumeStrategy: fileOffsets
        - process:
            ref: readNewLines
        - filter:
            expression:
              simple:
                expression: "${body} != ''"
            steps:
              - log:
                  message: "New lines: ${body}"
```

`fileOffsets` is the resume strategy, which stores the offsets, and `readNewLines` is a processor that sets the `CamelOffset` header to the new offset. Both are in [the complete example](resume-strategies.md#_example_read_only_what_was_added_to_a_file), with the list of the components that support resume.

> **Note**
> Without the `CamelOffset` header, the exchange fails with a `NoOffsetException`. Set `intermittent` to `true` if the route sets the offset only now and then: see [Intermittent Mode](resume-strategies.md#_intermittent_mode).

## Options

The Resumable eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **resumeStrategy** | **Required** The resume strategy to use for resuming processing from the last known offset. |  | ResumeStrategy |
| **loggingLevel** | 
The logging level to use in case of failures.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | ERROR | LoggingLevel |
| **intermittent** | Whether the offsets will be intermittently present or whether they must be present in every exchange. | false | Boolean |

## Message Body

The message body at each side of the Resumable EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP output** | `unchanged` | Records where the consumer is: the body stays as it was. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## See Also

-   [Resume Strategies](resume-strategies.md)
    
-   [Pausable EIP](pausable-eip.md)