# Docling

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Turn PDF, Word, PowerPoint and HTML files, and scanned pages, into Markdown, plain text or data, for example to search them or to give them to a language model. [Docling](https://github.com/docling-project/docling) finds the headings and the tables, and reads the text in pictures. It runs on your own machines, so no document leaves them.

-   **Category**: Transformation, AI
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 4.15
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/docling.md), [Quarkus](../../camel-quarkus/next/reference/extensions/docling.md) (JVM and native)
-   **Secrets**: [`authenticationToken`](#_endpoint_query_option_authenticationToken)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run docling` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-docling</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-docling-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-docling</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-docling` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (90) | [Component Options](#_generated_component) (72) | [Message Headers](#_generated_headers) (39) | [Message Body](#_generated_body)

## Example

This route converts each file in the folder `documents` to Markdown:

**Java**

```java
from("file:documents?noop=true")
    .to("docling:CONVERT_TO_MARKDOWN")
    .to("file:markdown?fileName=${file:name.noext}.md");
```

**XML**

```xml
<route>
  <from uri="file:documents?noop=true"/>
  <to uri="docling:CONVERT_TO_MARKDOWN"/>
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
        - to:
            uri: file:markdown
            parameters:
              fileName: "${file:name.noext}.md"
```

Tell Camel to use the Docling server, in `application.properties`:

```properties
camel.component.docling.use-docling-serve = true
camel.component.docling.docling-serve-url = http://localhost:5001
```

`camel infra run docling` starts the server. Its image is large, about 5 GB to download. A PDF file with a table gives:

```markdown
## Lamp Report 2026

This report is about the lamps of our shop. We sold more lamps than last year.

## Sales

The table shows how many lamps we sold in each country.

| Country   |   Lamps |   Returns |
|-----------|---------|-----------|
| Denmark   |    1200 |        14 |
| Italy     |    3400 |        52 |
```

## Server or Command Line

Camel can use Docling in two ways:

  
|  | Server | Command line |
| --- | --- | --- |
| Option | `useDoclingServe=true` | `useDoclingServe=false`. This is the default |
| What you need | A running [docling-serve](others/docling-serve.md) | Python and `pip install docling` on the same machine |
| Speed | The models stay in memory | Each document starts a new process, which loads the models again |
| Pieces for a vector database, batch and async | Yes | No |
| The result | In the message body | A file, or the body with `contentInBody=true` |

Prefer the server. For the other way, see [Command Line](others/docling-cli.md). All examples on this page use the server.

## Operations

```
docling:operation[?options]
```

 
| Operation | Message body afterwards |
| --- | --- |
| `CONVERT_TO_MARKDOWN` | The document as Markdown |
| `CONVERT_TO_HTML` | The document as HTML |
| `EXTRACT_TEXT` | The plain text. Tables stay readable |
| `CONVERT_TO_JSON` | A `DoclingDocument` object with all parts of the document |
| `EXTRACT_STRUCTURED_DATA` | The same object, and the model for tables is always on. See [Read the Tables](#_tables) |
| `EXTRACT_METADATA` | A `DocumentMetadata` object. See [Number of Pages and File Type](#_metadata) |
| `CHUNK_HYBRID`, `CHUNK_HIERARCHICAL` | The document in pieces. See [Cut a Document into Pieces](#_chunking) |
| `SUBMIT_ASYNC_CONVERSION`, `CHECK_CONVERSION_STATUS` | See [Large Documents](others/docling-async-processing.md) |
| `BATCH_...` | See [Many Documents at Once](others/docling-batch-processing.md) |

The header `CamelDoclingOperation` changes the operation for one message.

> **Caution**
> Check the spelling. Camel takes any other word, such as `TO_HTML`, as a name for the endpoint, and converts to Markdown without an error.

## What You Can Send

 
| Message body | What happens |
| --- | --- |
| A file, also from the [File](file-component.md) component | Docling reads it. This is the best way, as Docling also gets the name of the file |
| Bytes or a stream, such as from HTTP or FTP | Camel writes them to a temporary file first |
| Text, such as a HTML page | The text is the document |
| Text with a path | Set `allowFilePathSource=true`. Otherwise the message fails |
| Text with a URL | Set `allowUrlSource=true`. Otherwise the message fails. The server downloads the document |

The header `CamelDoclingInputFilePath` can name a file too. Camel then does not read the body.

Docling knows many more types, such as Excel, OpenDocument, e-mail, EPUB and pictures.

> **Note**
> Markdown, AsciiDoc and plain text only work when Docling sees the name of the file. When you send them as bytes or text, you get `File format not allowed`. Write them to a file first.

> **Important**
> When a path or a URL comes from a user, limit what it can reach:
>
> -   `inputBaseDirectory` allows only files in this folder. It does not follow symbolic links to check them
>     
> -   With `allowUrlSource=true`, a user can let the server call addresses in your own network. Check the URL before
>     
>
> See [Security Model](../../manual/security-model.md).

## Read the Tables

This route makes a message for each row of each table. A row is a list of cells:

**Java**

```java
from("file:documents?noop=true")
    .to("docling:EXTRACT_STRUCTURED_DATA")
    .split(simple("${body.tables}"))
        .split(simple("${body.data.grid}"))
            .log("${body[0].text}: ${body[1].text}")
        .end()
    .end();
```

**XML**

```xml
<route>
  <from uri="file:documents?noop=true"/>
  <to uri="docling:EXTRACT_STRUCTURED_DATA"/>
  <split>
    <simple>${body.tables}</simple>
    <split>
      <simple>${body.data.grid}</simple>
      <log message="${body[0].text}: ${body[1].text}"/>
    </split>
  </split>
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
            uri: docling:EXTRACT_STRUCTURED_DATA
        - split:
            expression:
              simple:
                expression: "${body.tables}"
            steps:
              - split:
                  expression:
                    simple:
                      expression: "${body.data.grid}"
                  steps:
                    - log:
                        message: "${body[0].text}: ${body[1].text}"
```

For the document above, this logs `Country: Lamps`, `Denmark: 1200` and `Italy: 3400`.

The class is `ai.docling.core.DoclingDocument`. It also has the `texts`, `pictures` and `pages` of the document.

> **Tip**
> `tableMode=FAST` is faster, but makes more mistakes. In our test it put numbers into the wrong column of this small table. Keep the default, `ACCURATE`, when you need the numbers.

## Number of Pages and File Type

This route puts long documents into another folder:

**Java**

```java
from("file:documents")
    .setVariable("document", simple("${body}"))
    .to("docling:EXTRACT_METADATA")
    .setBody(variable("document"))
    .choice()
        .when(simple("${header.CamelDoclingMetadataPageCount} > 100"))
            .to("file:long")
        .otherwise()
            .to("file:short")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:documents"/>
  <setVariable name="document">
    <simple>${body}</simple>
  </setVariable>
  <to uri="docling:EXTRACT_METADATA"/>
  <setBody>
    <variable>document</variable>
  </setBody>
  <choice>
    <when>
      <simple>${header.CamelDoclingMetadataPageCount} > 100</simple>
      <to uri="file:long"/>
    </when>
    <otherwise>
      <to uri="file:short"/>
    </otherwise>
  </choice>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:documents
      steps:
        - setVariable:
            name: document
            expression:
              simple:
                expression: "${body}"
        - to:
            uri: docling:EXTRACT_METADATA
        - setBody:
            expression:
              variable:
                expression: document
        - choice:
            when:
              - expression:
                  simple:
                    expression: "${header.CamelDoclingMetadataPageCount} > 100"
                steps:
                  - to:
                      uri: file:long
            otherwise:
              steps:
                - to:
                    uri: file:short
```

The operation replaces the body, so the route keeps the document in a variable. The headers are:

 
| Header | Value |
| --- | --- |
| `CamelDoclingMetadataPageCount` | The number of pages. It is `0` for types without fixed pages, such as Word |
| `CamelDoclingMetadataDocumentType` | Such as `PDF` or `DOCX`. It is `TMP` when you send bytes, so use the format then |
| `CamelDoclingMetadataFormat` | The MIME type, such as `application/pdf` |
| `CamelDoclingMetadataFileName`, `CamelDoclingMetadataFileSize` | The name, and the size in bytes |
| `CamelDoclingMetadataTitle` | The title, if Docling finds one. For most PDF files it does not, as it takes the title for a normal heading |

This needs a full conversion, so it takes as long as the other operations. `includeRawMetadata=true` also gives you the whole document as a `Map`.

## Cut a Document into Pieces

A language model works best with short texts. Docling cuts a document where a heading or a paragraph ends, and not in the middle of a sentence:

**Java**

```java
from("file:documents?noop=true")
    .to("docling:CHUNK_HYBRID?contentInBody=true&chunkingMaxTokens=200")
    .split(body())
        .log("${body.chunkIndex}, page ${body.pageNumbers}: ${body.text}")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:documents?noop=true"/>
  <to uri="docling:CHUNK_HYBRID?contentInBody=true&amp;
           chunkingMaxTokens=200"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.chunkIndex}, page ${body.pageNumbers}: ${body.text}"/>
  </split>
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
            uri: docling:CHUNK_HYBRID
            parameters:
              contentInBody: true
              chunkingMaxTokens: 200
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.chunkIndex}, page ${body.pageNumbers}: ${body.text}"
```

Each piece begins with the heading that it belongs to. Without `contentInBody=true`, the body is the whole answer of the server, a `ChunkDocumentResponse`.

 
| Operation | How it cuts |
| --- | --- |
| `CHUNK_HYBRID` | By the structure, and no piece is longer than `chunkingMaxTokens`. Small pieces under the same heading are put together. Use this one for a vector database |
| `CHUNK_HIERARCHICAL` | By the structure only, so a piece can be of any length |

A _token_ is a part of a word. Set `chunkingTokenizer` to your embedding model, so that Docling counts in the same way, such as `sentence-transformers/all-MiniLM-L6-v2`, which is the default.

### Store the Pieces in a Vector Database

There is a transformer for each way to make the vectors:

  
| You use | Transformer | Example |
| --- | --- | --- |
| LangChain4j | `langchain4j-embeddings:docling-chunks` | [LangChain4j Embeddings](langchain4j-embeddings-component.md#_docling_chunks) |
| Spring AI | `spring-ai-vector-store:docling-chunks` | [Spring AI Vector Store](spring-ai-vector-store-component.md#_add_docling_chunks) |
| OpenAI, or a server with the same API | `docling:chunk-texts` | Below |

This route stores a document with the [OpenAI](openai-component.md) and the [PGVector](pgvector-component.md) component:

**Java**

```java
from("file:documents?noop=true")
    .to("docling:CHUNK_HYBRID?contentInBody=true")
    .transformDataType("docling:chunk-texts")
    .filter(simple("${body.size} > 0"))
        .to("openai:embeddings?embeddingModel={{embedding.model}}")
        .transformDataType("pgvector:batch-embeddings")
        .setHeader("CamelPgVectorMetadatas",
            simple("${header.CamelDoclingChunkMetadatas}"))
        .to("pgvector:docs?action=UPSERT")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:documents?noop=true"/>
  <to uri="docling:CHUNK_HYBRID?contentInBody=true"/>
  <transformDataType toType="docling:chunk-texts"/>
  <filter>
    <simple>${body.size} > 0</simple>
    <to uri="openai:embeddings?embeddingModel={{embedding.model}}"/>
    <transformDataType toType="pgvector:batch-embeddings"/>
    <setHeader name="CamelPgVectorMetadatas">
      <simple>${header.CamelDoclingChunkMetadatas}</simple>
    </setHeader>
    <to uri="pgvector:docs?action=UPSERT"/>
  </filter>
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
            uri: docling:CHUNK_HYBRID
            parameters:
              contentInBody: true
        - transformDataType:
            toType: docling:chunk-texts
        - filter:
            expression:
              simple:
                expression: "${body.size} > 0"
            steps:
              - to:
                  uri: openai:embeddings
                  parameters:
                    embeddingModel: "{{embedding.model}}"
              - transformDataType:
                  toType: pgvector:batch-embeddings
              - setHeader:
                  name: CamelPgVectorMetadatas
                  expression:
                    simple:
                      expression: "${header.CamelDoclingChunkMetadatas}"
              - to:
                  uri: pgvector:docs
                  parameters:
                    action: UPSERT
```

-   The body becomes a list with the texts, so the model makes all vectors in one call
    
-   The header `CamelDoclingChunkMetadatas` has the metadata of each piece as JSON, with the keys `filename`, `chunk_index`, `page_numbers` and `headings`
    
-   When Docling can read the document only in part, there are no pieces. The filter skips such a document. Set `failOnPartialSuccess=true` to get an error instead
    
-   When you store a document again, delete its old pieces first. See [PGVector](pgvector-component.md#_ingesting_the_chunks_of_a_document)
    

## Scanned Pages and Pictures

Docling reads the text in scanned pages and pictures. This is called OCR, and it is on unless you turn it off:

 
| You want to | Option |
| --- | --- |
| Turn it off, as all your files have real text | `enableOCR=false`. This is faster, but a scanned page then gives an empty text |
| Use it although the PDF file has text, as this text is broken | `forceOcr=true` |
| Set the language | `ocrLanguage`, or the header `CamelDoclingOCRLanguage`. The names depend on the engine, such as `de` or `deu` |
| Use another engine | `ocrPreset`, such as `easyocr` or `tesseract`. The engine must be installed on the server |

Docling leaves out the text at the top and the bottom of each page, such as page numbers. The server cannot include it, see [docling-serve#271](https://github.com/docling-project/docling-serve/issues/271).

## Get More out of a Document

The server can do more than the default. Most of this takes more time, and some of it needs more models on the server:

 
| You want | Option |
| --- | --- |
| Only some pages | `pageRange=2-5` |
| The right level for the headings of a PDF file | `doPdfHeadingHierarchy=true`. Otherwise all have the same level |
| A mark between two pages | `mdPageBreakPlaceholder` |
| Short tables, which use fewer tokens of a language model | `mdCompactTables=true` |
| The pictures in the document | `includeImages=true` and `imageExportMode=EMBEDDED` |
| A text that describes each picture | `doPictureDescription=true` |
| The kind of each picture, such as a photo or a chart | `doPictureClassification=true` |
| The numbers in a chart | `doChartExtraction=true` |
| Formulas as LaTeX | `doFormulaEnrichment=true` |
| Source code as code | `doCodeEnrichment=true` |
| One vision model for the whole page, for documents with a difficult layout | `pipeline=VLM` and `vlmPipelinePreset=default` |
> **Note**
> With `pipeline=VLM`, always set `vlmPipelinePreset`. Without it, the server uses an old model.

Most of these have a _preset_, which chooses the model, such as `pictureDescriptionPreset`. The administrator of the server decides which ones are allowed.

## When Something Goes Wrong

When Docling cannot read a document, the message fails with a `DoclingConversionException`. All other problems are an `IOException` or an `IllegalArgumentException`. So a route can put broken documents aside, and try again when the server is down:

**Java**

```java
from("file:documents")
    .doTry()
        .to("docling:CONVERT_TO_MARKDOWN")
        .to("file:markdown?fileName=${file:name.noext}.md")
    .doCatch(DoclingConversionException.class)
        .log("Cannot read ${file:name}: ${exception.message}")
        .to("file:broken")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:documents"/>
  <doTry>
    <to uri="docling:CONVERT_TO_MARKDOWN"/>
    <to uri="file:markdown?fileName=${file:name.noext}.md"/>
    <doCatch>
      <exception>org.apache.camel.component.docling.DoclingConversionException</exception>
      <log message="Cannot read ${file:name}: ${exception.message}"/>
      <to uri="file:broken"/>
    </doCatch>
  </doTry>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:documents
      steps:
        - doTry:
            steps:
              - to:
                  uri: docling:CONVERT_TO_MARKDOWN
              - to:
                  uri: file:markdown
                  parameters:
                    fileName: "${file:name.noext}.md"
            doCatch:
              - exception:
                  - org.apache.camel.component.docling.DoclingConversionException
                steps:
                  - log:
                      message: "Cannot read ${file:name}: ${exception.message}"
                  - to:
                      uri: file:broken
```

 
| Message | What to do |
| --- | --- |
| `Connection refused` | The server does not run, or `doclingServeUrl` is wrong |
| `request timed out` | It took longer than `processTimeout`, which is 30 seconds. Set for example `120000` |
| `Conversion is taking too long` | The server waits two minutes at most. See [Large Documents](others/docling-async-processing.md) |
| `Unauthorized` | See [Log In](others/docling-serve.md#_log_in) |
| `File size (...) exceeds maximum allowed size` | The limit is `maxFileSize`, which is 50 MB |
| `File format not allowed` | See [What You Can Send](#_usage) |
| `An error occurred while making POST request` | The server does not accept a value, such as an unknown preset. Its log says which one |

### Documents That Are Only Read in Part

Docling can also stop in the middle, for example after the time of `documentTimeout`. You then get what it has read so far, and these headers:

-   `CamelDoclingDocumentStatus` is `partial_success`
    
-   `CamelDoclingDocumentErrors` is a list with the reasons, if the server gives any
    

When all is well, the headers are not set. With `failOnPartialSuccess=true`, such a document fails instead.

## More

-   [Docling Server](others/docling-serve.md): how to start it, and how to log in
    
-   [Large Documents](others/docling-async-processing.md): do not wait for the result
    
-   [Many Documents at Once](others/docling-batch-processing.md)
    
-   [Command Line](others/docling-cli.md): without a server
    

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Docling endpoint is configured using URI syntax:

```
docling:operationId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **operationId** (common) | **Required** The name of the operation, such as CONVERT\_TO\_MARKDOWN. When it is one of the operation values, it sets the operation unless the operation option is given; any other value is only a name. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **contentInBody** (common) | With the docling CLI, whether the message body is the content of the output file, which is then deleted. When false, the body is the path of the output file; when the CamelDoclingOutputFilePath header is set the file stays in that directory, otherwise it is moved next to the input file. When the body is a String, byte\[\] or InputStream (temp input), the conversion fails because the output would be placed in the temp input directory, which is deleted when the exchange completes. Use contentInBody=true or set the CamelDoclingOutputFilePath header instead. CONVERT\_TO\_JSON, EXTRACT\_STRUCTURED\_DATA and EXTRACT\_METADATA do not use it: they always read the JSON output and delete the file. With the chunking operations, whether the body is the List of chunks instead of the ChunkDocumentResponse. The other docling-serve operations always return the content. | false | boolean |
| **doclingServeUrl** (common) | Base URL of the docling-serve API, used with useDoclingServe. | [http://localhost:5001](http://localhost:5001) | String |
| **enableOCR** (common) | Whether to run OCR on the bitmap content of the documents, such as scanned pages. When false, the docling CLI gets --no-ocr and docling-serve gets do\_ocr=false. When true, the docling CLI runs OCR, and docling-serve uses doOcr, ocrLanguage or its own default. The CamelDoclingEnableOCR header overrides it per message. | true | boolean |
| **includeLayoutInfo** (common) | **Deprecated** Whether to pass --show-layout to the docling CLI, which draws the bounding boxes of the items on the page images. The docling CLI applies it only to the html\_split\_page output, which this component does not request. Not used with useDoclingServe. Deprecation note: No effect: the docling CLI draws the layout only for the html\_split\_page output, which this component does not request. | false | boolean |
| **ocrLanguage** (common) | Language code for OCR processing. With the docling CLI, en is used when it is not set. With docling-serve, setting it turns OCR on (do\_ocr=true) unless enableOCR or doOcr is false, and when it is not set the server uses its own default languages. |  | String |
| **operation** (common) | 
**Required** The operation to perform. The CamelDoclingOperation header overrides it per message.

Enum values:

-   CONVERT\_TO\_MARKDOWN
    
-   CONVERT\_TO\_HTML
    
-   CONVERT\_TO\_JSON
    
-   EXTRACT\_TEXT
    
-   EXTRACT\_STRUCTURED\_DATA
    
-   SUBMIT\_ASYNC\_CONVERSION
    
-   CHECK\_CONVERSION\_STATUS
    
-   BATCH\_CONVERT\_TO\_MARKDOWN
    
-   BATCH\_CONVERT\_TO\_HTML
    
-   BATCH\_CONVERT\_TO\_JSON
    
-   BATCH\_EXTRACT\_TEXT
    
-   BATCH\_EXTRACT\_STRUCTURED\_DATA
    
-   EXTRACT\_METADATA
    
-   CHUNK\_HYBRID
    
-   CHUNK\_HIERARCHICAL
    





 | CONVERT\_TO\_MARKDOWN | DoclingOperations |
| **outputFormat** (common) | Output format of the SUBMIT\_ASYNC\_CONVERSION operation; the other operations always use their own format. The html\_split\_page value is rejected, as docling-serve does not return the split pages; use html instead. doclang is DocLang, the native format of Granite-Docling v2. An unknown value, such as a typo, is rejected as well. | markdown | String |
| **useDoclingServe** (common) | Whether to call the docling-serve API at doclingServeUrl instead of running the docling CLI. The async, batch and chunking operations require it. | false | boolean |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **abortOnError** (advanced) | Whether docling-serve aborts the conversion on the first error. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **asyncPollInterval** (advanced) | Interval in milliseconds between the status polls of an async docling-serve task, with useAsyncMode and SUBMIT\_ASYNC\_CONVERSION. It must be greater than 0. | 2000 | long |
| **asyncTaskTtl** (advanced) | Time in milliseconds that a task of SUBMIT\_ASYNC\_CONVERSION is kept in memory. A task that is older is cancelled and removed, and can no longer be checked or consumed. Only the value of the component configuration is used. | 86400000 | long |
| **asyncTimeout** (advanced) | Maximum time in milliseconds for an async docling-serve task to complete, with useAsyncMode and SUBMIT\_ASYNC\_CONVERSION. A task that takes longer fails. It must be greater than 0. | 300000 | long |
| **chartExtractionPreset** (advanced) | The preset of the chart extraction model of docling-serve (chart\_extraction\_preset), with doChartExtraction, such as granite\_vision\_v4, or default for the default preset of the server. The server must allow the preset. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **codeFormulaPreset** (advanced) | The preset of the model of docling-serve that recognizes code and formulas (code\_formula\_preset), with doCodeEnrichment or doFormulaEnrichment: default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **doChartExtraction** (advanced) | Whether docling-serve extracts the data of the bar, pie and line charts with a vision-language model (do\_chart\_extraction). When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **doclingCommand** (advanced) | The docling CLI command to run: a name found on the PATH, or the path of the executable. Not used with useDoclingServe. |  | String |
| **doCodeEnrichment** (advanced) | Whether docling-serve runs the code enrichment model on the code blocks. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **documentTimeout** (advanced) | Timeout in seconds for docling-serve to process each document. When not set, the server default applies. Used by the docling-serve conversions only. |  | Long |
| **doFormulaEnrichment** (advanced) | Whether docling-serve recognizes the formulas and returns them as LaTeX. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doOcr** (advanced) | The do\_ocr value sent to docling-serve. When not set, false is sent if enableOCR is false, true if ocrLanguage is set, and otherwise nothing, so the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doPdfHeadingHierarchy** (advanced) | Whether docling-serve infers the levels of the section headers of PDF and image documents from the bookmarks, the numbering and the font style of the headings (do\_pdf\_heading\_hierarchy), with the default settings of the server. When false, every heading has level 1. Standard pipeline only. Used by the docling-serve conversions only. | false | boolean |
| **doPictureClassification** (advanced) | Whether docling-serve classifies the pictures of the documents. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doPictureDescription** (advanced) | Whether docling-serve describes the pictures of the documents with a vision-language model. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doTableStructure** (advanced) | Whether docling-serve extracts the structure of the tables. When not set, the server default applies, except EXTRACT\_STRUCTURED\_DATA and BATCH\_EXTRACT\_STRUCTURED\_DATA, which send true. Used by the docling-serve conversions only. |  | Boolean |
| **failOnPartialSuccess** (advanced) | Whether a document that docling-serve converted only in part (status partial\_success), for example because the documentTimeout ran out, fails like a document that it could not convert. When false, the content that was converted is returned, and the CamelDoclingDocumentStatus and CamelDoclingDocumentErrors headers tell that it is partial. docling-serve chunks only the documents that it converted completely, so the chunking operations return no chunks for such a document. Used with docling-serve by the conversion, chunking and batch operations, by CHECK\_CONVERSION\_STATUS and by the consumer. | false | boolean |
| **forceOcr** (advanced) | Whether docling-serve replaces the existing text of the documents with the text from OCR (force\_ocr). When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **imageExportMode** (advanced) | How docling-serve puts the images in the Markdown, HTML or JSON output: EMBEDDED, PLACEHOLDER or REFERENCED. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **imagesScale** (advanced) | Scale factor of the images that docling-serve exports. When not set, the server default applies. Used by the docling-serve conversions only. |  | Double |
| **includeImages** (advanced) | Whether docling-serve extracts the images of the documents. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **includePageImages** (advanced) | Whether docling-serve generates an image of each whole page and includes it in the output (include\_page\_images), independently of includeImages, which covers the pictures only. When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **layoutPreset** (advanced) | The preset of the layout model of docling-serve (layout\_preset): default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **mdCompactTables** (advanced) | Whether the tables of the Markdown output of docling-serve are compact, without padding in the columns (md\_compact\_tables), which suits large tables and further processing. When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **mdPageBreakPlaceholder** (advanced) | Text that docling-serve puts between the pages of the Markdown output. Used by the docling-serve conversions only. |  | String |
| **ocrEngine** (advanced) | **Deprecated** The OCR engine of docling-serve (ocr\_engine). When not set, the server default applies. Used by the docling-serve conversions only. Deprecation note: docling-serve deprecates ocr\_engine in favour of ocr\_preset: use ocrPreset, with the engine in lower case, such as ocrPreset=tesseract. ocrPreset wins when both are set. The --ocr-engine flag of the docling CLI is not deprecated. |  | String |
| **ocrPreset** (advanced) | The OCR preset of docling-serve (ocr\_preset): an OCR engine such as auto, easyocr, rapidocr, tesserocr, tesseract or ocrmac, or a custom OCR preset of the server (docling-serve 1.37.0 or later). Unlike the other presets, there is no built-in default preset: docling-serve rejects default unless a custom OCR preset has that name. It replaces ocrEngine, and wins over it when both are set. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pageRange** (advanced) | The pages that docling-serve converts (page\_range): FIRST-LAST, such as 2-5, or a single page. The first page is 1. When not set, all the pages are converted. Used by the docling-serve conversions only. |  | String |
| **pdfBackend** (advanced) | The backend docling-serve uses to parse PDF files. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pictureClassificationPreset** (advanced) | The preset of the picture classification model of docling-serve (picture\_classification\_preset), with doPictureClassification: default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pictureDescriptionPreset** (advanced) | The preset of the vision-language model that describes the pictures in docling-serve (picture\_description\_preset), with doPictureDescription, such as smolvlm or granite\_vision, or default for the default preset of the server. The server must allow the preset. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pipeline** (advanced) | The pipeline docling-serve uses to process the documents: STANDARD, VLM (vision-language model) or ASR (speech recognition for audio). When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **processTimeout** (advanced) | Timeout in milliseconds. With the docling CLI, the time to wait for the process to exit before it is killed. With docling-serve, the read timeout of each HTTP request, which also bounds a sync conversion; it must be greater than 0. | 30000 | long |
| **tableCellMatching** (advanced) | Whether docling-serve matches the predicted table cells back to the cells of the PDF. When false, the table structure model defines the text cells. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **tableMode** (advanced) | The mode of the TableFormer model that recognizes the table structure: ACCURATE or FAST. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **tableStructurePreset** (advanced) | The preset of the table structure model of docling-serve (table\_structure\_preset), such as tableformer\_v1\_accurate, tableformer\_v1\_fast, tableformer\_v2, or default for the default preset of the server. The server must allow the preset. When set, docling-serve ignores tableMode and tableCellMatching. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **useAsyncMode** (advanced) | Whether the conversions use the async API of docling-serve: the task is submitted, its status is polled every asyncPollInterval, and the producer waits for the result up to asyncTimeout. Applies to the conversion and batch operations, not to EXTRACT\_METADATA and the chunking operations. The CamelDoclingUseAsyncMode header overrides it per message. | false | boolean |
| **vlmPipelinePreset** (advanced) | The preset of the VLM pipeline of docling-serve (vlm\_pipeline\_preset), sent as it is: default for the default preset of the server (Granite-Docling v2 granite\_docling\_v2\_500m since docling-serve 1.41.0), or the ID of a preset such as granite\_docling\_v2\_2b. The server must allow the preset. When not set, docling-serve runs the VLM pipeline with the legacy Granite-Docling model, not with its default preset. Used by the docling-serve conversions only. |  | String |
| **workingDirectory** (advanced) | Working directory of the docling CLI process. When not set, the process runs in the working directory of the JVM. Not used with useDoclingServe. |  | String |
| **batchFailOnFirstError** (batch) | Whether the batch stops at the first failed document: the documents not started yet are skipped and the exchange fails. When false, all documents are converted and the failures are in the results. The CamelDoclingBatchFailOnFirstError header overrides it per message. | true | boolean |
| **batchParallelism** (batch) | Number of threads that convert the documents of a batch in parallel. The CamelDoclingBatchParallelism header overrides it per message. | 4 | int |
| **batchSize** (batch) | Number of documents to submit per sub-batch. Documents are partitioned into sub-batches of this size and each sub-batch is processed before starting the next one. Within each sub-batch, up to batchParallelism threads are used concurrently. This controls memory usage and back-pressure when processing large document sets. | 10 | int |
| **batchTimeout** (batch) | Maximum time in milliseconds for the whole batch, across all its sub-batches. When it is exceeded, the pending documents are cancelled and the exchange fails. The CamelDoclingBatchTimeout header overrides it per message. | 300000 | long |
| **splitBatchResults** (batch) | Whether the body of a batch operation is a List of BatchConversionResult, one per document, to use with the Split EIP, instead of a single BatchProcessingResults. The CamelDoclingBatchSplitResults header overrides it per message. | false | boolean |
| **chunkingIncludeRawText** (chunking) | Whether each chunk of the chunking operations also holds raw\_text, the text without the context of its headings, besides text. | false | Boolean |
| **chunkingMaxTokens** (chunking) | Maximum number of tokens per chunk of CHUNK\_HYBRID. When not set, the server takes it from the tokenizer. The CamelDoclingChunkingMaxTokens header overrides it per message. |  | Integer |
| **chunkingMergePeers** (chunking) | Whether CHUNK\_HYBRID merges undersized successive chunks that have the same headings. When not set, nothing is sent and the server default (true) applies. The CamelDoclingChunkingMergePeers header overrides it per message. | true | Boolean |
| **chunkingTokenizer** (chunking) | Hugging Face model whose tokenizer CHUNK\_HYBRID uses to count tokens. When not set, the server uses sentence-transformers/all-MiniLM-L6-v2. The CamelDoclingChunkingTokenizer header overrides it per message. |  | String |
| **chunkingUseMarkdownTables** (chunking) | Whether the chunking operations serialize the tables in Markdown instead of as triplets. | false | Boolean |
| **includeMetadataInHeaders** (metadata) | Whether EXTRACT\_METADATA also sets the extracted fields as CamelDoclingMetadata headers. | true | boolean |
| **includeRawMetadata** (metadata) | Whether EXTRACT\_METADATA also returns the whole Docling document as a Map, in the rawMetadata of the DocumentMetadata and, with includeMetadataInHeaders, in the CamelDoclingMetadataRaw header. | false | boolean |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |
| **allowFilePathSource** (security) | Whether a String message body that starts with / or contains \\ is interpreted as a local filesystem path to read. When disabled, such a body is rejected instead of being read. This does not affect the CamelDoclingInputFilePath header, nor File, byte\[\] or explicit path collection bodies used by the batch operations. | false | boolean |
| **allowUrlSource** (security) | Whether a String message body that starts with http:// or https:// is interpreted as a remote URL for Docling to fetch. When disabled, such a body is rejected instead of being fetched. This does not affect the CamelDoclingInputFilePath header, nor bodies of any other type. | false | boolean |
| **apiKeyHeader** (security) | **Deprecated** Header name for API key authentication. Deprecation note: Not used: the docling-serve client always sends the API key in the X-Api-Key header. | X-Api-Key | String |
| **authenticationScheme** (security) | 

How authenticationToken is sent to docling-serve: BEARER in the Authorization header, API\_KEY in the X-Api-Key header, or NONE to send no token.

Enum values:

-   NONE
    
-   BEARER
    
-   API\_KEY
    





 | NONE | AuthenticationScheme |
| **authenticationToken** (security) | The token sent to docling-serve: in the Authorization header as a Bearer token with authenticationScheme BEARER, or in the X-Api-Key header with API\_KEY. It is not sent with NONE. |  | String |
| **inputBaseDirectory** (security) | When set, every local input file path must resolve inside this directory once normalized. Applies to the CamelDoclingInputFilePath header, to file path message bodies, and to the paths used by the batch operations. When empty, no directory restriction is applied. |  | String |
| **maxFileSize** (security) | Maximum file size in bytes for processing. | 52428800 | long |
| **oauthProfile** (security) | OAuth profile name for obtaining an access token via the OAuth 2.0 Client Credentials grant. When set, the token is acquired from the configured identity provider for each request and sent to docling-serve in the Authorization header as a Bearer token, whatever authenticationScheme is. Requires camel-oauth on the classpath. |  | String |
| **outputBaseDirectory** (security) | When set, the output directory passed to the docling CLI must resolve inside this directory once normalized. Applies to the CamelDoclingOutputFilePath header. The check is lexical and does not resolve symbolic links, matching inputBaseDirectory. When empty, the header value must be a relative path that does not leave the working directory once normalized; set this option to use absolute output directories. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.docling.`

All 72 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (common) | The shared configuration of the endpoints: each endpoint starts from a copy of it. |  | DoclingConfiguration |
| **contentInBody** (common) | With the docling CLI, whether the message body is the content of the output file, which is then deleted. When false, the body is the path of the output file; when the CamelDoclingOutputFilePath header is set the file stays in that directory, otherwise it is moved next to the input file. When the body is a String, byte\[\] or InputStream (temp input), the conversion fails because the output would be placed in the temp input directory, which is deleted when the exchange completes. Use contentInBody=true or set the CamelDoclingOutputFilePath header instead. CONVERT\_TO\_JSON, EXTRACT\_STRUCTURED\_DATA and EXTRACT\_METADATA do not use it: they always read the JSON output and delete the file. With the chunking operations, whether the body is the List of chunks instead of the ChunkDocumentResponse. The other docling-serve operations always return the content. | false | boolean |
| **doclingServeUrl** (common) | Base URL of the docling-serve API, used with useDoclingServe. | [http://localhost:5001](http://localhost:5001) | String |
| **enableOCR** (common) | Whether to run OCR on the bitmap content of the documents, such as scanned pages. When false, the docling CLI gets --no-ocr and docling-serve gets do\_ocr=false. When true, the docling CLI runs OCR, and docling-serve uses doOcr, ocrLanguage or its own default. The CamelDoclingEnableOCR header overrides it per message. | true | boolean |
| **includeLayoutInfo** (common) | **Deprecated** Whether to pass --show-layout to the docling CLI, which draws the bounding boxes of the items on the page images. The docling CLI applies it only to the html\_split\_page output, which this component does not request. Not used with useDoclingServe. Deprecation note: No effect: the docling CLI draws the layout only for the html\_split\_page output, which this component does not request. | false | boolean |
| **ocrLanguage** (common) | Language code for OCR processing. With the docling CLI, en is used when it is not set. With docling-serve, setting it turns OCR on (do\_ocr=true) unless enableOCR or doOcr is false, and when it is not set the server uses its own default languages. |  | String |
| **operation** (common) | 
**Required** The operation to perform. The CamelDoclingOperation header overrides it per message.

Enum values:

-   CONVERT\_TO\_MARKDOWN
    
-   CONVERT\_TO\_HTML
    
-   CONVERT\_TO\_JSON
    
-   EXTRACT\_TEXT
    
-   EXTRACT\_STRUCTURED\_DATA
    
-   SUBMIT\_ASYNC\_CONVERSION
    
-   CHECK\_CONVERSION\_STATUS
    
-   BATCH\_CONVERT\_TO\_MARKDOWN
    
-   BATCH\_CONVERT\_TO\_HTML
    
-   BATCH\_CONVERT\_TO\_JSON
    
-   BATCH\_EXTRACT\_TEXT
    
-   BATCH\_EXTRACT\_STRUCTURED\_DATA
    
-   EXTRACT\_METADATA
    
-   CHUNK\_HYBRID
    
-   CHUNK\_HIERARCHICAL
    





 | CONVERT\_TO\_MARKDOWN | DoclingOperations |
| **outputFormat** (common) | Output format of the SUBMIT\_ASYNC\_CONVERSION operation; the other operations always use their own format. The html\_split\_page value is rejected, as docling-serve does not return the split pages; use html instead. doclang is DocLang, the native format of Granite-Docling v2. An unknown value, such as a typo, is rejected as well. | markdown | String |
| **useDoclingServe** (common) | Whether to call the docling-serve API at doclingServeUrl instead of running the docling CLI. The async, batch and chunking operations require it. | false | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **abortOnError** (advanced) | Whether docling-serve aborts the conversion on the first error. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **asyncPollInterval** (advanced) | Interval in milliseconds between the status polls of an async docling-serve task, with useAsyncMode and SUBMIT\_ASYNC\_CONVERSION. It must be greater than 0. | 2000 | long |
| **asyncTaskTtl** (advanced) | Time in milliseconds that a task of SUBMIT\_ASYNC\_CONVERSION is kept in memory. A task that is older is cancelled and removed, and can no longer be checked or consumed. Only the value of the component configuration is used. | 86400000 | long |
| **asyncTimeout** (advanced) | Maximum time in milliseconds for an async docling-serve task to complete, with useAsyncMode and SUBMIT\_ASYNC\_CONVERSION. A task that takes longer fails. It must be greater than 0. | 300000 | long |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **chartExtractionPreset** (advanced) | The preset of the chart extraction model of docling-serve (chart\_extraction\_preset), with doChartExtraction, such as granite\_vision\_v4, or default for the default preset of the server. The server must allow the preset. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **codeFormulaPreset** (advanced) | The preset of the model of docling-serve that recognizes code and formulas (code\_formula\_preset), with doCodeEnrichment or doFormulaEnrichment: default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **doChartExtraction** (advanced) | Whether docling-serve extracts the data of the bar, pie and line charts with a vision-language model (do\_chart\_extraction). When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **doclingCommand** (advanced) | The docling CLI command to run: a name found on the PATH, or the path of the executable. Not used with useDoclingServe. |  | String |
| **doCodeEnrichment** (advanced) | Whether docling-serve runs the code enrichment model on the code blocks. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **documentTimeout** (advanced) | Timeout in seconds for docling-serve to process each document. When not set, the server default applies. Used by the docling-serve conversions only. |  | Long |
| **doFormulaEnrichment** (advanced) | Whether docling-serve recognizes the formulas and returns them as LaTeX. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doOcr** (advanced) | The do\_ocr value sent to docling-serve. When not set, false is sent if enableOCR is false, true if ocrLanguage is set, and otherwise nothing, so the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doPdfHeadingHierarchy** (advanced) | Whether docling-serve infers the levels of the section headers of PDF and image documents from the bookmarks, the numbering and the font style of the headings (do\_pdf\_heading\_hierarchy), with the default settings of the server. When false, every heading has level 1. Standard pipeline only. Used by the docling-serve conversions only. | false | boolean |
| **doPictureClassification** (advanced) | Whether docling-serve classifies the pictures of the documents. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doPictureDescription** (advanced) | Whether docling-serve describes the pictures of the documents with a vision-language model. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **doTableStructure** (advanced) | Whether docling-serve extracts the structure of the tables. When not set, the server default applies, except EXTRACT\_STRUCTURED\_DATA and BATCH\_EXTRACT\_STRUCTURED\_DATA, which send true. Used by the docling-serve conversions only. |  | Boolean |
| **failOnPartialSuccess** (advanced) | Whether a document that docling-serve converted only in part (status partial\_success), for example because the documentTimeout ran out, fails like a document that it could not convert. When false, the content that was converted is returned, and the CamelDoclingDocumentStatus and CamelDoclingDocumentErrors headers tell that it is partial. docling-serve chunks only the documents that it converted completely, so the chunking operations return no chunks for such a document. Used with docling-serve by the conversion, chunking and batch operations, by CHECK\_CONVERSION\_STATUS and by the consumer. | false | boolean |
| **forceOcr** (advanced) | Whether docling-serve replaces the existing text of the documents with the text from OCR (force\_ocr). When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **imageExportMode** (advanced) | How docling-serve puts the images in the Markdown, HTML or JSON output: EMBEDDED, PLACEHOLDER or REFERENCED. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **imagesScale** (advanced) | Scale factor of the images that docling-serve exports. When not set, the server default applies. Used by the docling-serve conversions only. |  | Double |
| **includeImages** (advanced) | Whether docling-serve extracts the images of the documents. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **includePageImages** (advanced) | Whether docling-serve generates an image of each whole page and includes it in the output (include\_page\_images), independently of includeImages, which covers the pictures only. When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **layoutPreset** (advanced) | The preset of the layout model of docling-serve (layout\_preset): default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **mdCompactTables** (advanced) | Whether the tables of the Markdown output of docling-serve are compact, without padding in the columns (md\_compact\_tables), which suits large tables and further processing. When not set, the server default (false) applies. Used by the docling-serve conversions only. |  | Boolean |
| **mdPageBreakPlaceholder** (advanced) | Text that docling-serve puts between the pages of the Markdown output. Used by the docling-serve conversions only. |  | String |
| **ocrEngine** (advanced) | **Deprecated** The OCR engine of docling-serve (ocr\_engine). When not set, the server default applies. Used by the docling-serve conversions only. Deprecation note: docling-serve deprecates ocr\_engine in favour of ocr\_preset: use ocrPreset, with the engine in lower case, such as ocrPreset=tesseract. ocrPreset wins when both are set. The --ocr-engine flag of the docling CLI is not deprecated. |  | String |
| **ocrPreset** (advanced) | The OCR preset of docling-serve (ocr\_preset): an OCR engine such as auto, easyocr, rapidocr, tesserocr, tesseract or ocrmac, or a custom OCR preset of the server (docling-serve 1.37.0 or later). Unlike the other presets, there is no built-in default preset: docling-serve rejects default unless a custom OCR preset has that name. It replaces ocrEngine, and wins over it when both are set. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pageRange** (advanced) | The pages that docling-serve converts (page\_range): FIRST-LAST, such as 2-5, or a single page. The first page is 1. When not set, all the pages are converted. Used by the docling-serve conversions only. |  | String |
| **pdfBackend** (advanced) | The backend docling-serve uses to parse PDF files. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pictureClassificationPreset** (advanced) | The preset of the picture classification model of docling-serve (picture\_classification\_preset), with doPictureClassification: default for the default preset of the server, or another preset that the server allows. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pictureDescriptionPreset** (advanced) | The preset of the vision-language model that describes the pictures in docling-serve (picture\_description\_preset), with doPictureDescription, such as smolvlm or granite\_vision, or default for the default preset of the server. The server must allow the preset. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **pipeline** (advanced) | The pipeline docling-serve uses to process the documents: STANDARD, VLM (vision-language model) or ASR (speech recognition for audio). When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **processTimeout** (advanced) | Timeout in milliseconds. With the docling CLI, the time to wait for the process to exit before it is killed. With docling-serve, the read timeout of each HTTP request, which also bounds a sync conversion; it must be greater than 0. | 30000 | long |
| **tableCellMatching** (advanced) | Whether docling-serve matches the predicted table cells back to the cells of the PDF. When false, the table structure model defines the text cells. When not set, the server default applies. Used by the docling-serve conversions only. |  | Boolean |
| **tableMode** (advanced) | The mode of the TableFormer model that recognizes the table structure: ACCURATE or FAST. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **tableStructurePreset** (advanced) | The preset of the table structure model of docling-serve (table\_structure\_preset), such as tableformer\_v1\_accurate, tableformer\_v1\_fast, tableformer\_v2, or default for the default preset of the server. The server must allow the preset. When set, docling-serve ignores tableMode and tableCellMatching. When not set, the server default applies. Used by the docling-serve conversions only. |  | String |
| **useAsyncMode** (advanced) | Whether the conversions use the async API of docling-serve: the task is submitted, its status is polled every asyncPollInterval, and the producer waits for the result up to asyncTimeout. Applies to the conversion and batch operations, not to EXTRACT\_METADATA and the chunking operations. The CamelDoclingUseAsyncMode header overrides it per message. | false | boolean |
| **vlmPipelinePreset** (advanced) | The preset of the VLM pipeline of docling-serve (vlm\_pipeline\_preset), sent as it is: default for the default preset of the server (Granite-Docling v2 granite\_docling\_v2\_500m since docling-serve 1.41.0), or the ID of a preset such as granite\_docling\_v2\_2b. The server must allow the preset. When not set, docling-serve runs the VLM pipeline with the legacy Granite-Docling model, not with its default preset. Used by the docling-serve conversions only. |  | String |
| **workingDirectory** (advanced) | Working directory of the docling CLI process. When not set, the process runs in the working directory of the JVM. Not used with useDoclingServe. |  | String |
| **batchFailOnFirstError** (batch) | Whether the batch stops at the first failed document: the documents not started yet are skipped and the exchange fails. When false, all documents are converted and the failures are in the results. The CamelDoclingBatchFailOnFirstError header overrides it per message. | true | boolean |
| **batchParallelism** (batch) | Number of threads that convert the documents of a batch in parallel. The CamelDoclingBatchParallelism header overrides it per message. | 4 | int |
| **batchSize** (batch) | Number of documents to submit per sub-batch. Documents are partitioned into sub-batches of this size and each sub-batch is processed before starting the next one. Within each sub-batch, up to batchParallelism threads are used concurrently. This controls memory usage and back-pressure when processing large document sets. | 10 | int |
| **batchTimeout** (batch) | Maximum time in milliseconds for the whole batch, across all its sub-batches. When it is exceeded, the pending documents are cancelled and the exchange fails. The CamelDoclingBatchTimeout header overrides it per message. | 300000 | long |
| **splitBatchResults** (batch) | Whether the body of a batch operation is a List of BatchConversionResult, one per document, to use with the Split EIP, instead of a single BatchProcessingResults. The CamelDoclingBatchSplitResults header overrides it per message. | false | boolean |
| **chunkingIncludeRawText** (chunking) | Whether each chunk of the chunking operations also holds raw\_text, the text without the context of its headings, besides text. | false | Boolean |
| **chunkingMaxTokens** (chunking) | Maximum number of tokens per chunk of CHUNK\_HYBRID. When not set, the server takes it from the tokenizer. The CamelDoclingChunkingMaxTokens header overrides it per message. |  | Integer |
| **chunkingMergePeers** (chunking) | Whether CHUNK\_HYBRID merges undersized successive chunks that have the same headings. When not set, nothing is sent and the server default (true) applies. The CamelDoclingChunkingMergePeers header overrides it per message. | true | Boolean |
| **chunkingTokenizer** (chunking) | Hugging Face model whose tokenizer CHUNK\_HYBRID uses to count tokens. When not set, the server uses sentence-transformers/all-MiniLM-L6-v2. The CamelDoclingChunkingTokenizer header overrides it per message. |  | String |
| **chunkingUseMarkdownTables** (chunking) | Whether the chunking operations serialize the tables in Markdown instead of as triplets. | false | Boolean |
| **includeMetadataInHeaders** (metadata) | Whether EXTRACT\_METADATA also sets the extracted fields as CamelDoclingMetadata headers. | true | boolean |
| **includeRawMetadata** (metadata) | Whether EXTRACT\_METADATA also returns the whole Docling document as a Map, in the rawMetadata of the DocumentMetadata and, with includeMetadataInHeaders, in the CamelDoclingMetadataRaw header. | false | boolean |
| **allowFilePathSource** (security) | Whether a String message body that starts with / or contains \\ is interpreted as a local filesystem path to read. When disabled, such a body is rejected instead of being read. This does not affect the CamelDoclingInputFilePath header, nor File, byte\[\] or explicit path collection bodies used by the batch operations. | false | boolean |
| **allowUrlSource** (security) | Whether a String message body that starts with http:// or https:// is interpreted as a remote URL for Docling to fetch. When disabled, such a body is rejected instead of being fetched. This does not affect the CamelDoclingInputFilePath header, nor bodies of any other type. | false | boolean |
| **apiKeyHeader** (security) | **Deprecated** Header name for API key authentication. Deprecation note: Not used: the docling-serve client always sends the API key in the X-Api-Key header. | X-Api-Key | String |
| **authenticationScheme** (security) | 

How authenticationToken is sent to docling-serve: BEARER in the Authorization header, API\_KEY in the X-Api-Key header, or NONE to send no token.

Enum values:

-   NONE
    
-   BEARER
    
-   API\_KEY
    





 | NONE | AuthenticationScheme |
| **authenticationToken** (security) | The token sent to docling-serve: in the Authorization header as a Bearer token with authenticationScheme BEARER, or in the X-Api-Key header with API\_KEY. It is not sent with NONE. |  | String |
| **inputBaseDirectory** (security) | When set, every local input file path must resolve inside this directory once normalized. Applies to the CamelDoclingInputFilePath header, to file path message bodies, and to the paths used by the batch operations. When empty, no directory restriction is applied. |  | String |
| **maxFileSize** (security) | Maximum file size in bytes for processing. | 52428800 | long |
| **oauthProfile** (security) | OAuth profile name for obtaining an access token via the OAuth 2.0 Client Credentials grant. When set, the token is acquired from the configured identity provider for each request and sent to docling-serve in the Authorization header as a Bearer token, whatever authenticationScheme is. Requires camel-oauth on the classpath. |  | String |
| **outputBaseDirectory** (security) | When set, the output directory passed to the docling CLI must resolve inside this directory once normalized. Applies to the CamelDoclingOutputFilePath header. The check is lexical and does not resolve symbolic links, matching inputBaseDirectory. When empty, the header value must be a relative path that does not leave the working directory once normalized; set this option to use absolute output directories. |  | String |

## Message Headers

The Docling component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelDoclingOperation** (common) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#OPERATION) | 
The operation to perform, overriding the operation option.

Enum values:

-   CONVERT\_TO\_MARKDOWN
    
-   CONVERT\_TO\_HTML
    
-   CONVERT\_TO\_JSON
    
-   EXTRACT\_TEXT
    
-   EXTRACT\_STRUCTURED\_DATA
    
-   SUBMIT\_ASYNC\_CONVERSION
    
-   CHECK\_CONVERSION\_STATUS
    
-   BATCH\_CONVERT\_TO\_MARKDOWN
    
-   BATCH\_CONVERT\_TO\_HTML
    
-   BATCH\_CONVERT\_TO\_JSON
    
-   BATCH\_EXTRACT\_TEXT
    
-   BATCH\_EXTRACT\_STRUCTURED\_DATA
    
-   EXTRACT\_METADATA
    
-   CHUNK\_HYBRID
    
-   CHUNK\_HIERARCHICAL
    





 |  | DoclingOperations |
| **CamelDoclingOutputFormat** (common) Constant: [`OUTPUT_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#OUTPUT_FORMAT) | The output format of SUBMIT\_ASYNC\_CONVERSION, overriding the outputFormat option. |  | String |
| **CamelDoclingInputFilePath** (common) Constant: [`INPUT_FILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#INPUT_FILE_PATH) | The input file path of the document. When it is set, the message body is not read. |  | String |
| **CamelDoclingOutputFilePath** (common) Constant: [`OUTPUT_FILE_PATH`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#OUTPUT_FILE_PATH) | The output directory for saving the CLI result. The docling CLI writes the converted file into this directory; with contentInBody=true the producer reads and deletes it, with contentInBody=false the body is the path of the file inside this directory. |  | String |
| **CamelDoclingProcessingOptions** (common) Constant: [`PROCESSING_OPTIONS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#PROCESSING_OPTIONS) | **Deprecated** Not used by the component. Deprecation note: Not used: configure the conversion on the endpoint, or per message with the CamelDoclingEnableOCR and CamelDoclingOCRLanguage headers. |  | Map |
| **CamelDoclingEnableOCR** (common) Constant: [`ENABLE_OCR`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#ENABLE_OCR) | Whether to run OCR on this message, overriding the enableOCR option. |  | Boolean |
| **CamelDoclingOCRLanguage** (common) Constant: [`OCR_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#OCR_LANGUAGE) | The OCR language of this message, overriding the ocrLanguage option. With docling-serve, it also turns OCR on unless OCR is turned off. |  | String |
| **CamelDoclingCustomArguments** (common) Constant: [`CUSTOM_ARGUMENTS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#CUSTOM_ARGUMENTS) | Custom command line arguments to pass to the docling CLI. Not used with docling-serve. |  | List |
| **CamelDoclingUseAsyncMode** (common) Constant: [`USE_ASYNC_MODE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#USE_ASYNC_MODE) | Whether to use the async API of docling-serve for this message, overriding the useAsyncMode option. |  | Boolean |
| **CamelDoclingAsyncPollInterval** (common) Constant: [`ASYNC_POLL_INTERVAL`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#ASYNC_POLL_INTERVAL) | **Deprecated** Not used by the component: the asyncPollInterval option applies. Deprecation note: Not used: the asyncPollInterval option applies to every message, as the docling-serve client is created with it when the producer starts. |  | Long |
| **CamelDoclingAsyncTimeout** (common) Constant: [`ASYNC_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#ASYNC_TIMEOUT) | **Deprecated** Not used by the component: the asyncTimeout option applies. Deprecation note: Not used: the asyncTimeout option applies to every message, as the docling-serve client is created with it when the producer starts. |  | Long |
| **CamelDoclingTaskId** (common) Constant: [`TASK_ID`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#TASK_ID) | The id of an async conversion task. SUBMIT\_ASYNC\_CONVERSION and the consumer set it, and CHECK\_CONVERSION\_STATUS reads it, or the message body when it is not set. |  | String |
| **CamelDoclingBatchSize** (common) Constant: [`BATCH_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_SIZE) | The number of documents per sub-batch of this message, overriding the batchSize option. |  | Integer |
| **CamelDoclingBatchParallelism** (common) Constant: [`BATCH_PARALLELISM`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_PARALLELISM) | The number of threads of the batch of this message, overriding the batchParallelism option. |  | Integer |
| **CamelDoclingBatchFailOnFirstError** (common) Constant: [`BATCH_FAIL_ON_FIRST_ERROR`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_FAIL_ON_FIRST_ERROR) | Whether the batch of this message stops at the first failed document, overriding the batchFailOnFirstError option. |  | Boolean |
| **CamelDoclingBatchTimeout** (common) Constant: [`BATCH_TIMEOUT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_TIMEOUT) | The timeout in milliseconds of the batch of this message, overriding the batchTimeout option. |  | Long |
| **CamelDoclingBatchTotalDocuments** (common) Constant: [`BATCH_TOTAL_DOCUMENTS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_TOTAL_DOCUMENTS) | Total number of documents in the batch. |  | Integer |
| **CamelDoclingBatchSuccessCount** (common) Constant: [`BATCH_SUCCESS_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_SUCCESS_COUNT) | Number of successfully processed documents in the batch. |  | Integer |
| **CamelDoclingBatchFailureCount** (common) Constant: [`BATCH_FAILURE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_FAILURE_COUNT) | Number of failed documents in the batch. |  | Integer |
| **CamelDoclingBatchProcessingTime** (common) Constant: [`BATCH_PROCESSING_TIME`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_PROCESSING_TIME) | Total processing time for the batch in milliseconds. |  | Long |
| **CamelDoclingBatchSplitResults** (common) Constant: [`BATCH_SPLIT_RESULTS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#BATCH_SPLIT_RESULTS) | Whether the body of the batch of this message is a List of BatchConversionResult, overriding the splitBatchResults option. |  | Boolean |
| **CamelDoclingMetadataPageCount** (common) Constant: [`METADATA_PAGE_COUNT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_PAGE_COUNT) | Number of pages in the document. |  | Integer |
| **CamelDoclingMetadataTitle** (common) Constant: [`METADATA_TITLE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_TITLE) | The title of the document: its first text labelled as a title. |  | String |
| **CamelDoclingMetadataLanguage** (common) Constant: [`METADATA_LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_LANGUAGE) | **Deprecated** Not set by the component. Deprecation note: Not set: docling does not tell the language of a document. |  | String |
| **CamelDoclingMetadataDocumentType** (common) Constant: [`METADATA_DOCUMENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_DOCUMENT_TYPE) | The type of the document in upper case, such as PDF or DOCX: the extension of its file name, or else the subtype of its MIME type. |  | String |
| **CamelDoclingMetadataFormat** (common) Constant: [`METADATA_FORMAT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_FORMAT) | The MIME type of the document. |  | String |
| **CamelDoclingMetadataFileSize** (common) Constant: [`METADATA_FILE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_FILE_SIZE) | The size in bytes of the input file, when it is a local file. |  | Long |
| **CamelDoclingMetadataFileName** (common) Constant: [`METADATA_FILE_NAME`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_FILE_NAME) | The name of the input file, when it is a local file. |  | String |
| **CamelDoclingMetadataRaw** (common) Constant: [`METADATA_RAW`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#METADATA_RAW) | The whole Docling document as a Map, with the includeRawMetadata option. |  | Map |
| **CamelDoclingChunkingTokenizer** (common) Constant: [`CHUNKING_TOKENIZER`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#CHUNKING_TOKENIZER) | The tokenizer model of CHUNK\_HYBRID for this message, overriding the chunkingTokenizer option. |  | String |
| **CamelDoclingChunkingMaxTokens** (common) Constant: [`CHUNKING_MAX_TOKENS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#CHUNKING_MAX_TOKENS) | The maximum number of tokens per chunk of CHUNK\_HYBRID for this message, overriding the chunkingMaxTokens option. |  | Integer |
| **CamelDoclingChunkingMergePeers** (common) Constant: [`CHUNKING_MERGE_PEERS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#CHUNKING_MERGE_PEERS) | Whether CHUNK\_HYBRID merges undersized peer chunks for this message, overriding the chunkingMergePeers option. |  | Boolean |
| **CamelDoclingTaskStatus** (common) Constant: [`TASK_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#TASK_STATUS) | Status of the async conversion task checked by CHECK\_CONVERSION\_STATUS: PENDING, IN\_PROGRESS, COMPLETED, FAILED or UNKNOWN. |  | String |
| **CamelDoclingTaskProgress** (common) Constant: [`TASK_PROGRESS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#TASK_PROGRESS) | Progress of the async conversion task, when the server reports one. |  | Integer |
| **CamelDoclingResult** (common) Constant: [`TASK_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#TASK_RESULT) | The converted document of a completed async conversion task. |  | String |
| **CamelDoclingErrorMessage** (common) Constant: [`TASK_ERROR_MESSAGE`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#TASK_ERROR_MESSAGE) | The error message of a failed async conversion task. |  | String |
| **CamelDoclingDocumentStatus** (common) Constant: [`DOCUMENT_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#DOCUMENT_STATUS) | The status that docling-serve reports for the document, when it is not success: partial\_success when it converted only part of it, for example when the documentTimeout ran out. Set by the operations that convert or chunk a document with docling-serve, by CHECK\_CONVERSION\_STATUS for a completed task, and by the consumer. A document whose status is failure or skipped fails the exchange instead. The batch operations give the status of each document in its BatchConversionResult. |  | String |
| **CamelDoclingDocumentErrors** (common) Constant: [`DOCUMENT_ERRORS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#DOCUMENT_ERRORS) | The errors that docling-serve reports for the document, such as the reason why it converted only part of it. Set when the server reports errors. |  | List |
| **CamelDoclingChunkMetadatas** (common) Constant: [`CHUNK_METADATAS`](https://javadoc.io/doc/org.apache.camel/camel-docling/latest/org/apache/camel/component/docling/DoclingHeaders.html#CHUNK_METADATAS) | The metadata of the chunks, set by the docling:chunk-texts transformer: one JSON object per text of the body, in the same order, with the filename (a string), chunk\_index (a number), page\_numbers and headings (JSON arrays written as strings) of the chunk, without the absent ones. Every docling operation removes it. |  | List |

## Message Body

The message body at each side of the Docling component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `text` | The document of an async conversion that completed (SUBMIT\_ASYNC\_CONVERSION on the same component), as text in the outputFormat it was submitted with: markdown by default, JSON text for json. The task id is in the CamelDoclingTaskId header, and a failed conversion goes to the error handler. |
| **Producer input** | `any` | 
The document: its content as text, bytes or a stream, or a File (the GenericFile of the file consumers too). A Path fails: convert it to bytes first. Text that looks like a URL or a path (it starts with http://, https:// or /, or has a backslash) is read as one only with allowUrlSource or allowFilePathSource, and fails otherwise. With the CamelDoclingInputFilePath header the body is not read. The batch operations take a List or an array of paths or files (a directory path with allowFilePathSource), and CHECK\_CONVERSION\_STATUS the task id, unless the CamelDoclingTaskId header gives it.

-   With `operation=BATCH_CONVERT_TO_MARKDOWN`: `list`
    
-   With `operation=BATCH_CONVERT_TO_HTML`: `list`
    
-   With `operation=BATCH_CONVERT_TO_JSON`: `list`
    
-   With `operation=BATCH_EXTRACT_TEXT`: `list`
    
-   With `operation=BATCH_EXTRACT_STRUCTURED_DATA`: `list`
    





 |
| **Producer output** | `text` | 

By the operation: text for the conversions to markdown, HTML and text, which with the docling CLI is the path of the output file unless contentInBody (useDoclingServe gives the content); the task id for SUBMIT\_ASYNC\_CONVERSION; a DoclingDocument for CONVERT\_TO\_JSON and EXTRACT\_STRUCTURED\_DATA; a BatchProcessingResults for the batch operations, a List of BatchConversionResult with splitBatchResults; and a ChunkDocumentResponse for the chunking, a List of Chunk with contentInBody.

-   With `operation=CONVERT_TO_JSON`: `pojo` (`ai.docling.core.DoclingDocument`)
    
-   With `operation=EXTRACT_STRUCTURED_DATA`: `pojo` (`ai.docling.core.DoclingDocument`)
    
-   With `operation=CHECK_CONVERSION_STATUS`: `pojo` (`org.apache.camel.component.docling.ConversionStatus`)
    
-   With `operation=EXTRACT_METADATA`: `pojo` (`org.apache.camel.component.docling.DocumentMetadata`)
    
-   With `operation=BATCH_CONVERT_TO_MARKDOWN`: `pojo` or `list`
    
-   With `operation=BATCH_CONVERT_TO_HTML`: `pojo` or `list`
    
-   With `operation=BATCH_CONVERT_TO_JSON`: `pojo` or `list`
    
-   With `operation=BATCH_EXTRACT_TEXT`: `pojo` or `list`
    
-   With `operation=BATCH_EXTRACT_STRUCTURED_DATA`: `pojo` or `list`
    
-   With `operation=CHUNK_HYBRID`: `pojo` or `list`
    
-   With `operation=CHUNK_HIERARCHICAL`: `pojo` or `list`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).