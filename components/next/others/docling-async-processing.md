# Docling - Large Documents

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Docling](../docling-component.md)

A large document can take many minutes. The server only waits two minutes for the result of a normal call, and then the message fails with `Conversion is taking too long`. This page shows two ways around this.

Both need the [Docling server](docling-serve.md).

## Wait Longer

With `useAsyncMode=true`, Camel gives the document to the server, and asks again and again if it is done. The route still waits at this step, but there is no limit of two minutes:

**Java**

```java
from("file:documents?noop=true")
    .to("docling:CONVERT_TO_MARKDOWN?useAsyncMode=true&asyncTimeout=1800000")
    .to("file:markdown?fileName=${file:name.noext}.md");
```

**XML**

```xml
<route>
  <from uri="file:documents?noop=true"/>
  <to uri="docling:CONVERT_TO_MARKDOWN?useAsyncMode=true&amp;
           asyncTimeout=1800000"/>
  <to uri="file:markdown?fileName=${file:name.noext}.md"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:documents
      parameters:
        noop: true
      steps:
        - to:
            uri: docling:CONVERT_TO_MARKDOWN
            parameters:
              useAsyncMode: true
              asyncTimeout: 1800000
        - to:
            uri: file:markdown
            parameters:
              fileName: "${file:name.noext}.md"
```

`asyncTimeout` is the longest time to wait, here 30 minutes. The default is five minutes. `asyncPollInterval` is the time between two questions, two seconds by default. Both are in milliseconds. The header `CamelDoclingUseAsyncMode` turns this on for one message.

## Do Not Wait

The first route only gives the document to the server, and is done. The second route gets each result when it is ready:

**Java**

```java
from("file:documents")
    .to("docling:SUBMIT_ASYNC_CONVERSION?outputFormat=markdown")
    .log("Task ${body} is ${file:name}");

from("docling:done?delay=5000")
    .log("Task ${header.CamelDoclingTaskId} is done")
    .to("file:markdown?fileName=${header.CamelDoclingTaskId}.md");
```

**XML**

```xml
<routes>
  <route>
    <from uri="file:documents"/>
    <to uri="docling:SUBMIT_ASYNC_CONVERSION?outputFormat=markdown"/>
    <log message="Task ${body} is ${file:name}"/>
  </route>
  <route>
    <from uri="docling:done?delay=5000"/>
    <log message="Task ${header.CamelDoclingTaskId} is done"/>
    <to uri="file:markdown?fileName=${header.CamelDoclingTaskId}.md"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: file:documents
      steps:
        - to:
            uri: docling:SUBMIT_ASYNC_CONVERSION
            parameters:
              outputFormat: markdown
        - log:
            message: "Task ${body} is ${file:name}"

- route:
    from:
      uri: docling:done
      parameters:
        delay: 5000
      steps:
        - log:
            message: "Task ${header.CamelDoclingTaskId} is done"
        - to:
            uri: file:markdown
            parameters:
              fileName: "${header.CamelDoclingTaskId}.md"
```

-   The word after `docling:` in the second route is only a name
    
-   The header `CamelDoclingTaskId` is in both routes. The name of the file is not in the second one, so keep it together with the task ID when you need it
    
-   `outputFormat` can be `markdown`, `html`, `json`, `text` or `doclang`
    
-   When a document fails, the second route gets the error, so `onException` works there
    
-   `asyncTimeout` counts here too, so raise it for large documents
    

> **Caution**
> The list of open tasks is only in memory. After a restart it is empty, and you do not get these results. The first route above has already moved the file away, so keep a copy when you cannot lose one.

Use only one route from `docling:` in an application. It gets the results of all tasks, and two of them would share the results.

## Ask for the Status

Instead of the second route, you can ask for one task, for example from your own REST service. The body is the task ID:

**Java**

```java
from("direct:status")
    .to("docling:CHECK_CONVERSION_STATUS")
    .choice()
        .when(simple("${body.completed}"))
            .setBody(simple("${body.result}"))
        .when(simple("${body.failed}"))
            .log("Failed: ${body.errorMessage}")
        .otherwise()
            .log("Not done yet")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:status"/>
  <to uri="docling:CHECK_CONVERSION_STATUS"/>
  <choice>
    <when>
      <simple>${body.completed}</simple>
      <setBody>
        <simple>${body.result}</simple>
      </setBody>
    </when>
    <when>
      <simple>${body.failed}</simple>
      <log message="Failed: ${body.errorMessage}"/>
    </when>
    <otherwise>
      <log message="Not done yet"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:status
      steps:
        - to:
            uri: docling:CHECK_CONVERSION_STATUS
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${body.completed}"
                steps:
                  - setBody:
                      expression:
                        simple:
                          expression: "${body.result}"
              - expression:
                  simple:
                    expression: "${body.failed}"
                steps:
                  - log:
                      message: "Failed: ${body.errorMessage}"
            otherwise:
              steps:
                - log:
                    message: "Not done yet"
```

The header `CamelDoclingTaskStatus` has the status too: `PENDING`, `IN_PROGRESS`, `COMPLETED` or `FAILED`.

> **Caution**
> You get the result only once. Camel forgets the task afterwards, and the next question gives `FAILED` with `Task not found`. Also do not use this together with a route from `docling:`, as each of them takes the results away from the other.

Camel also forgets a task after 24 hours. The option `asyncTaskTtl` of the component changes this.