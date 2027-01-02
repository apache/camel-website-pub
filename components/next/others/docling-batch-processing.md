# Docling - Many Documents at Once

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Docling](../docling-component.md)

This page is about folders with many documents. It needs the [Docling server](docling-serve.md).

## Several Files at a Time

Often you do not need a batch. This route converts four files at the same time:

**Java**

```java
from("file:documents")
    .threads(4)
    .to("docling:CONVERT_TO_MARKDOWN")
    .to("file:markdown?fileName=${file:name.noext}.md");
```

**XML**

```xml
<route>
  <from uri="file:documents"/>
  <threads poolSize="4"/>
  <to uri="docling:CONVERT_TO_MARKDOWN"/>
  <to uri="file:markdown?fileName=${file:name.noext}.md"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:documents
      steps:
        - threads:
            poolSize: 4
        - to:
            uri: docling:CONVERT_TO_MARKDOWN
        - to:
            uri: file:markdown
            parameters:
              fileName: "${file:name.noext}.md"
```

Each file is its own message. So when one fails, the others go on, and the File component keeps the files that are not done. The server works on two documents at a time by default. Its setting `DOCLING_SERVE_ENG_LOC_NUM_WORKERS` changes this.

## One Message for Many Documents

With a batch, one message has many documents, and you know when all of them are done. This route converts all files in a folder once in the night:

**Java**

```java
from("quartz:night?cron=0 0 2 * * ?")
    .setBody(constant("/data/documents"))
    .to("docling:BATCH_CONVERT_TO_MARKDOWN?allowFilePathSource=true"
        + "&batchFailOnFirstError=false&splitBatchResults=true")
    .log("${header.CamelDoclingBatchFailureCount} documents failed")
    .split(body())
        .choice()
            .when(simple("${body.success}"))
                .setHeader("CamelFileName",
                    simple("doc-${body.batchIndex}.md"))
                .setBody(simple("${body.result}"))
                .to("file:markdown")
            .otherwise()
                .log("${body.originalPath}: ${body.errorMessage}")
        .end()
    .end();
```

**XML**

```xml
<route>
  <from uri="quartz:night?cron=0 0 2 * * ?"/>
  <setBody>
    <constant>/data/documents</constant>
  </setBody>
  <to uri="docling:BATCH_CONVERT_TO_MARKDOWN?allowFilePathSource=true&amp;
           batchFailOnFirstError=false&amp;splitBatchResults=true"/>
  <log message="${header.CamelDoclingBatchFailureCount} documents failed"/>
  <split>
    <simple>${body}</simple>
    <choice>
      <when>
        <simple>${body.success}</simple>
        <setHeader name="CamelFileName">
          <simple>doc-${body.batchIndex}.md</simple>
        </setHeader>
        <setBody>
          <simple>${body.result}</simple>
        </setBody>
        <to uri="file:markdown"/>
      </when>
      <otherwise>
        <log message="${body.originalPath}: ${body.errorMessage}"/>
      </otherwise>
    </choice>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: quartz:night
      parameters:
        cron: 0 0 2 * * ?
      steps:
        - setBody:
            expression:
              constant:
                expression: "/data/documents"
        - to:
            uri: docling:BATCH_CONVERT_TO_MARKDOWN
            parameters:
              allowFilePathSource: true
              batchFailOnFirstError: false
              splitBatchResults: true
        - log:
            message: "${header.CamelDoclingBatchFailureCount} documents failed"
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - choice:
                  when:
                    - expression:
                        simple:
                          expression: "${body.success}"
                      steps:
                        - setHeader:
                            name: CamelFileName
                            expression:
                              simple:
                                expression: "doc-${body.batchIndex}.md"
                        - setBody:
                            expression:
                              simple:
                                expression: "${body.result}"
                        - to:
                            uri: file:markdown
                  otherwise:
                    steps:
                      - log:
                          message: "${body.originalPath}: ${body.errorMessage}"
```

## Operations and Message Body

The operations are `BATCH_CONVERT_TO_MARKDOWN`, `BATCH_CONVERT_TO_HTML`, `BATCH_CONVERT_TO_JSON`, `BATCH_EXTRACT_TEXT` and `BATCH_EXTRACT_STRUCTURED_DATA`. The message body can be:

 
| Message body | What happens |
| --- | --- |
| Text with a folder | All files in it, but not in the folders below. It needs `allowFilePathSource=true` |
| A list of paths | Each of them |
| A list of `File` | Each of them. A single `File` fails, so put it in a list |
> **Caution**
> When you collect the files of a File route with [Aggregate](../eips/aggregate-eip.md), set `noop=true` on it. Otherwise the File component moves each file away before the batch reads it.

## The Result

With `splitBatchResults=true` the body is a list with one result for each document. Otherwise it is a `BatchProcessingResults`, which has this list in `results`. A result has:

 
| Field | Value |
| --- | --- |
| `originalPath`, `batchIndex` | The document, and its place in the list, starting with 0 |
| `success` | Whether it worked |
| `result` | The text, or JSON, of the document |
| `errorMessage` | Why it failed |
| `documentStatus`, `documentErrors` | What the server says. A document that is only read in part counts as a success, unless you set `failOnPartialSuccess=true` |
| `processingTimeMs` | How long it took |

The numbers of the whole batch are in the headers `CamelDoclingBatchTotalDocuments`, `CamelDoclingBatchSuccessCount`, `CamelDoclingBatchFailureCount` and `CamelDoclingBatchProcessingTime`.

## Errors, Time and Speed

> **Caution**
> By default, the first document that fails stops the whole batch. The message then fails, and you get no result at all, also not of the documents that worked. Set `batchFailOnFirstError=false` to get them.

   
| Option | Default | Header for one message | Meaning |
| --- | --- | --- | --- |
| `batchFailOnFirstError` | `true` | `CamelDoclingBatch​FailOnFirstError` | Stop at the first document that fails |
| `batchParallelism` | `4` | `CamelDoclingBatch​Parallelism` | How many documents Camel sends at the same time |
| `batchTimeout` | `300000` | `CamelDoclingBatch​Timeout` | The longest time for the whole batch, in milliseconds. Raise it for a large folder |
| `batchSize` | `10` | `CamelDoclingBatch​Size` | Camel works through the list in groups of this size |
| `splitBatchResults` | `false` | `CamelDoclingBatch​SplitResults` | The body is the list of results |