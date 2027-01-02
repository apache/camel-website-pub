# LangChain4j Ingest

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Put documents into a vector database, so that a language model can answer from them. The component cuts each document into pieces (_segments_), lets a model make a vector of each piece, and stores both with [LangChain4j](https://github.com/langchain4j/langchain4j).

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Preview, since Camel 4.23
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/langchain4j-ingest.md), [Quarkus](../../camel-quarkus/next/reference/extensions/langchain4j-ingest.md) (JVM and native)
-   **Run it locally**: `camel infra run qdrant` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-ingest</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-langchain4j-ingest-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-langchain4j-ingest</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-langchain4j-ingest` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (18) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Example

The first route reads all files of a folder into the database. The other two answer questions from them:

![Above: a document is cut into segments, the embedding model makes a vector of each one, and the store keeps them. Below: the model makes a vector of the question, the store finds the closest segments, and the chat model answers from them.](_images/langchain4j-ingest-flow.svg)

**Java**

```java
from("file:docs?noop=true&readLock=changed&charset=UTF-8")
    .to("langchain4j-ingest:docs?documentIdHeader=CamelFileName")
    .log("${body}");

from("direct:ask")
    .enrich("direct:search", new LangChain4jRagAggregatorStrategy())
    .to("langchain4j-chat:docs")
    .log("${body}");

from("direct:search")
    .to("langchain4j-embeddings:docs")
    .to("langchain4j-embeddingstore:docs?action=SEARCH"
        + "&returnTextContent=true&minScore=0.7");
```

**XML**

```xml
<routes>
  <route>
    <from uri="file:docs?noop=true&amp;readLock=changed&amp;charset=UTF-8"/>
    <to uri="langchain4j-ingest:docs?documentIdHeader=CamelFileName"/>
    <log message="${body}"/>
  </route>
  <route>
    <from uri="direct:ask"/>
    <enrich aggregationStrategy="#class:org.apache.camel.component.langchain4j.chat.rag.LangChain4jRagAggregatorStrategy">
      <constant>direct:search</constant>
    </enrich>
    <to uri="langchain4j-chat:docs"/>
    <log message="${body}"/>
  </route>
  <route>
    <from uri="direct:search"/>
    <to uri="langchain4j-embeddings:docs"/>
    <to uri="langchain4j-embeddingstore:docs?action=SEARCH&amp;
             returnTextContent=true&amp;minScore=0.7"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: file:docs
      parameters:
        noop: true
        readLock: changed
        charset: UTF-8
      steps:
        - to:
            uri: langchain4j-ingest:docs
            parameters:
              documentIdHeader: CamelFileName
        - log:
            message: "${body}"

- route:
    from:
      uri: direct:ask
      steps:
        - enrich:
            aggregationStrategy: "#class:org.apache.camel.component.langchain4j.chat.rag.LangChain4jRagAggregatorStrategy"
            expression:
              constant:
                expression: "direct:search"
        - to:
            uri: langchain4j-chat:docs
        - log:
            message: "${body}"

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - to:
            uri: langchain4j-embeddingstore:docs
            parameters:
              action: SEARCH
              returnTextContent: true
              minScore: 0.7
```

The component needs two beans: the _embedding model_, which makes the vectors, and the store. For a first try, this store keeps everything in memory:

```properties
camel.beans.store = #class:dev.langchain4j.store.embedding.inmemory.InMemoryEmbeddingStore
```

**Java**

```java
@BindToRegistry("embeddingModel")
public EmbeddingModel embeddingModel() {
    return OllamaEmbeddingModel.builder()
        .baseUrl("http://localhost:11434")
        .modelName("all-minilm")
        .build();
}
```

**XML**

```xml
<camel>
  <bean name="embeddingModel" type="dev.langchain4j.model.embedding.EmbeddingModel"
        scriptLanguage="groovy">
    <script>
      dev.langchain4j.model.ollama.OllamaEmbeddingModel.builder()
        .baseUrl('http://localhost:11434')
        .modelName('all-minilm')
        .build()
    </script>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: embeddingModel
      type: dev.langchain4j.model.embedding.EmbeddingModel
      scriptLanguage: groovy
      script: |
        dev.langchain4j.model.ollama.OllamaEmbeddingModel.builder()
          .baseUrl('http://localhost:11434')
          .modelName('all-minilm')
          .build()
```

-   `noop=true` leaves the files where they are, and reads each one only once while the application runs. `readLock=changed` waits until a file is complete
    
-   The name after `langchain4j-ingest:` is the name of the _pipeline_. It is stored with each segment
    
-   The store and the model are found by their type. With more than one of a type, name them: `embeddingStore=#store&embeddingModel=#embeddingModel`
    
-   For a real database, see [Choose the Database](langchain4j-embeddingstore-component.md#_configuring_an_embedding_store). Search with the same model that made the vectors
    
-   The XML and YAML files with the bean need `camel-groovy`. The model for the answer is set up as on the page of [LangChain4j Chat](langchain4j-chat-component.md)
    

## The ID of a Document

Each document needs an ID, such as its file name. Without one, the message fails. `documentIdHeader` names the header that has it:

 
| Documents from | `documentIdHeader` |
| --- | --- |
| Files, FTP, SFTP, SMB | `CamelFileName` |
| AWS S3 | `CamelAwsS3Key`. Also set `deleteAfterRead=false` on the consumer, as it deletes the objects otherwise |
| Kafka | `CamelKafkaKey` |
| Others | Leave the option out, and set the header `CamelLangChain4jIngestDocumentId` yourself |

The ID is stored with each segment as `camel_ingest_document_id`, and the name of the pipeline as `camel_ingest_pipeline`. So you can show where an answer comes from, or remove the segments of one document.

## What You Send, and What You Get

The body is the document as text: a `String`, bytes, a stream or a file. A `List` of `TextSegment` is a document that is [already cut](#_ingesting_segments_that_are_already_split). Other bodies, such as a `Map`, fail. Turn them into text first, for example with `marshal`.

Afterwards, the body is an `IngestResult` with `pipeline`, `documentId`, `segmentsWritten` and `outcome`:

 
| `outcome` | Meaning |
| --- | --- |
| `INGESTED` | The segments are in the store |
| `EMPTY` | The document has no text, so nothing was stored. This is also what you get for a PDF without text, such as a scan |
| `SKIPPED` | This ID was stored before. See [Each Document Only Once](#_deduplicating_deliveries) |
| `FILTERED` | You left it out with one of the [filters](#_filtering_deliveries) |

## The Size of the Segments

A segment should have one thought. When it is too long, its vector is about everything and nothing. When it is too short, the model lacks the context.

  
| Option | Default | What it does |
| --- | --- | --- |
| `maxSegmentSize` | 500 | The longest segment, in characters. Camel cuts at paragraphs first, then at lines, sentences and words |
| `maxOverlapSize` | 50 | How many characters a segment repeats from the one before, so that no thought is lost at the cut |
| `documentSplitter` |  | Your own `DocumentSplitter` bean. The two options above then do nothing |
| `embeddingBatchSize` | 32 | How many segments go to the model in one request. More is faster, up to the limit of the provider |
| `maxDocumentSize` | no limit | A longer document fails. **Set this when the documents come from others**, as each one is in memory as a whole |

The component counts the characters of the text. A small PDF can have a lot of text, and a stream is often in memory before it gets here. So also limit the size where the documents come in.

### Cut the Document Yourself

The [Chunk EIP](eips/chunker-eip.md) can cut in more ways than this component, and count tokens instead of characters. It also reads PDF and Office files:

**Java**

```java
from("file:manuals?noop=true&include=.*\\.pdf")
    .chunk(chunker().recursive().maxSegmentSize(1000).maxOverlap(200)
        .parser("apache-pdfbox").textSegments().end())
    .to("langchain4j-ingest:manuals?documentIdHeader=CamelFileName");
```

**XML**

```xml
<route>
  <from uri="file:manuals?noop=true&amp;include=.*\.pdf"/>
  <chunker>
    <recursive maxSegmentSize="1000" maxOverlap="200"
               parser="apache-pdfbox" textSegments="true"/>
  </chunker>
  <to uri="langchain4j-ingest:manuals?documentIdHeader=CamelFileName"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:manuals
      parameters:
        noop: true
        include: ".*\\.pdf"
      steps:
        - chunker:
            recursive:
              maxSegmentSize: 1000
              maxOverlap: 200
              parser: apache-pdfbox
              textSegments: true
        - to:
            uri: langchain4j-ingest:manuals
            parameters:
              documentIdHeader: CamelFileName
```

-   The list is one document with one ID. Each `TextSegment` is stored as it is, with its own metadata, such as a heading or the number of the page. Some stores keep only the metadata that you name in their settings
    
-   A `List` of texts fails. Use `TextSegment.from(text, metadata)` in your code
    
-   [LangChain4j Chunker](others/langchain4j-chunker.md) lists the dependencies for PDF and Office. [Docling](docling-component.md) can cut a document by its headings and tables
    

## Leave Out Some Documents

**Java**

```java
from("file:docs?noop=true")
    .to("langchain4j-ingest:docs?documentIdHeader=CamelFileName"
        + "&includeId=**/*.md,**/*.txt&excludeId=**/draft-*"
        + "&minDocumentSize=100");
```

**XML**

```xml
<route>
  <from uri="file:docs?noop=true"/>
  <to uri="langchain4j-ingest:docs?documentIdHeader=CamelFileName&amp;
           includeId=**/*.md,**/*.txt&amp;excludeId=**/draft-*&amp;
           minDocumentSize=100"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:docs
      parameters:
        noop: true
      steps:
        - to:
            uri: langchain4j-ingest:docs
            parameters:
              documentIdHeader: CamelFileName
              includeId: "**/*.md,**/*.txt"
              excludeId: "**/draft-*"
              minDocumentSize: 100
```

 
| Option | What it does |
| --- | --- |
| `includeId` | Only documents with such an ID. Separate several patterns with a comma. `**` is any folder, and `*` any name |
| `excludeId` | Not these documents, also when `includeId` has them |
| `minDocumentSize` | Not documents with fewer characters |
| `documentFilter` | A `Predicate` bean of yours, which can look at the body and the headers |

When an ID begins with `/`, the pattern must do so too: `docs/**` does not fit to `/docs/guide.md`. In Java, `IngestIdFilter.of(includeId, excludeId).accepts(id)` makes the same check, for example before you parse a large file.

## Replace or Remove a Document

The component only adds. When a document changes and comes again, its old segments stay, and the model can answer from both. So remove them first:

**Java**

```java
from("file:docs?noop=true&idempotentKey=${file:name}-${file:modified}")
    .process(e -> e.getMessage().setHeader(
        "CamelLangchain4jEmbeddingStoreFilter",
        MetadataFilterBuilder.metadataKey("camel_ingest_document_id")
            .isEqualTo(e.getMessage().getHeader("CamelFileName", String.class))))
    .to("langchain4j-embeddingstore:docs?action=REMOVE")
    .to("langchain4j-ingest:docs?documentIdHeader=CamelFileName");
```

**XML**

```xml
<route>
  <from uri="file:docs?noop=true&amp;idempotentKey=${file:name}-${file:modified}"/>
  <setHeader name="CamelLangchain4jEmbeddingStoreFilter">
    <groovy>
      import dev.langchain4j.store.embedding.filter.MetadataFilterBuilder

      MetadataFilterBuilder.metadataKey('camel_ingest_document_id')
        .isEqualTo(header.CamelFileName)
    </groovy>
  </setHeader>
  <to uri="langchain4j-embeddingstore:docs?action=REMOVE"/>
  <to uri="langchain4j-ingest:docs?documentIdHeader=CamelFileName"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:docs
      parameters:
        noop: true
        idempotentKey: "${file:name}-${file:modified}"
      steps:
        - setHeader:
            name: CamelLangchain4jEmbeddingStoreFilter
            expression:
              groovy:
                expression: |
                  import dev.langchain4j.store.embedding.filter.MetadataFilterBuilder

                  MetadataFilterBuilder.metadataKey('camel_ingest_document_id')
                    .isEqualTo(header.CamelFileName)
        - to:
            uri: langchain4j-embeddingstore:docs
            parameters:
              action: REMOVE
        - to:
            uri: langchain4j-ingest:docs
            parameters:
              documentIdHeader: CamelFileName
```

-   The `idempotentKey` has the time of the last change, so a changed file is read again
    
-   A file that you delete from the folder stays in the store. Remove it in the same way, when you know its ID
    
-   Between the two steps, a search does not find the document
    

## Each Document Only Once

Kafka and other brokers can deliver a message twice. With an idempotent repository, the component remembers the IDs, and answers `SKIPPED` for the second one:

**Java**

```java
from("kafka:documents?groupId=ingest")
    .to("langchain4j-ingest:docs?documentIdHeader=CamelKafkaKey"
        + "&idempotentRepository=#seen");
```

**XML**

```xml
<route>
  <from uri="kafka:documents?groupId=ingest"/>
  <to uri="langchain4j-ingest:docs?documentIdHeader=CamelKafkaKey&amp;
           idempotentRepository=#seen"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:documents
      parameters:
        groupId: ingest
      steps:
        - to:
            uri: langchain4j-ingest:docs
            parameters:
              documentIdHeader: CamelKafkaKey
              idempotentRepository: "#seen"
```

```properties
camel.beans.seen = #class:org.apache.camel.support.processor.idempotent.MemoryIdempotentRepository
```

-   This one forgets everything at a restart, and only works for one instance. See [Idempotent Consumer](eips/idempotentConsumer-eip.md) for those that use a file or a database
    
-   The first version wins. A changed document with the same ID is skipped too
    
-   When storing fails, the ID is free again, and the document can come again. This is also so for `EMPTY` and `FILTERED`
    
-   When the same document comes twice at the same time, the second one is skipped, even if the first one fails afterwards. So the source must deliver the failed one again
    
-   When the store itself fails in the middle of its work, some segments can be stored, and are stored twice the next time
    

## PDF and Other Files with Tika

The [Tika](tika-component.md) component gets the text out of many kinds of files:

**Java**

```java
from("file:reports?noop=true&readLock=changed")
    .setProperty("CamelLangChain4jIngestDocumentId", header("CamelFileName"))
    .to("tika:parse?tikaParseOutputFormat=text&tikaParseOutputEncoding=UTF-8")
    .process(new TikaTextDecode())
    .to("langchain4j-ingest:reports");
```

**XML**

```xml
<camel>
  <bean name="tikaTextDecode"
        type="org.apache.camel.component.langchain4j.ingest.TikaTextDecode"/>
  <route>
    <from uri="file:reports?noop=true&amp;readLock=changed"/>
    <setProperty name="CamelLangChain4jIngestDocumentId">
      <header>CamelFileName</header>
    </setProperty>
    <to uri="tika:parse?tikaParseOutputFormat=text&amp;
             tikaParseOutputEncoding=UTF-8"/>
    <process ref="tikaTextDecode"/>
    <to uri="langchain4j-ingest:reports"/>
  </route>
</camel>
```

**YAML**

```yaml
- beans:
    - name: tikaTextDecode
      type: org.apache.camel.component.langchain4j.ingest.TikaTextDecode
- route:
    from:
      uri: file:reports
      parameters:
        noop: true
        readLock: changed
      steps:
        - setProperty:
            name: CamelLangChain4jIngestDocumentId
            expression:
              header:
                expression: CamelFileName
        - to:
            uri: tika:parse
            parameters:
              tikaParseOutputFormat: text
              tikaParseOutputEncoding: UTF-8
        - process:
            ref: tikaTextDecode
        - to:
            uri: langchain4j-ingest:reports
```

-   **Keep the ID in the property before you parse.** Tika sets headers from the data inside the file, so a file could give itself the ID of another one. The property always wins over the header
    
-   `TikaTextDecode` reads the output as UTF-8, whatever the file says about its encoding
    
-   Each format needs its module of Tika, such as `org.apache.tika:tika-parser-pdf-module`. Without it, there is no text, and the outcome is `EMPTY`
    
-   When the route goes on, remove the headers that Tika has set
    

## Pictures, Audio and Video

Some embedding models also take pictures, such as those of Jina, Voyage AI, Cohere, Google Gemini and Amazon Titan. With `modality=media`, each file gets one vector, and a question can find a picture:

**Java**

```java
from("file:photos?noop=true&readLock=changed&antInclude=**/*.jpg,**/*.png")
    .to("langchain4j-ingest:photos?modality=media"
        + "&documentIdHeader=CamelFileName");
```

**XML**

```xml
<route>
  <from uri="file:photos?noop=true&amp;readLock=changed&amp;
             antInclude=**/*.jpg,**/*.png"/>
  <to uri="langchain4j-ingest:photos?modality=media&amp;
           documentIdHeader=CamelFileName"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:photos
      parameters:
        noop: true
        readLock: changed
        antInclude: "**/*.jpg,**/*.png"
      steps:
        - to:
            uri: langchain4j-ingest:photos
            parameters:
              modality: media
              documentIdHeader: CamelFileName
```

-   The store gets the vector, and the ID of the document as its text. The kind of file is stored as `camel_ingest_content_type`
    
-   The kind comes from the end of the ID, such as `.png`. When the ID has none, set `contentType=image/png`. Files of an unknown kind are `FILTERED`
    
-   A file of a kind that the model does not take fails, and a file consumer then tries it again and again. So only select the right files, as above
    
-   Do not set `charset` on the file consumer, as this damages pictures
    
-   `maxDocumentSize` and `minDocumentSize` count bytes here. The options for segments do nothing
    
-   A model that only takes text stops the application at the start. So does a model with an `EmbeddingModelListener`
    

## When Something Goes Wrong

When the model or the store fails, the message fails, and nothing of the document is stored. What happens then depends on where it came from:

 
| Source | What happens |
| --- | --- |
| File, FTP | The file stays, and is read again at the next poll, without an end. Use `moveFailed=.error` to put it aside |
| Kafka | By default, the consumer logs the error and goes on. The document is lost. See [how to change this](others/kafka-commits.md) |
| A route that calls with `direct` | It gets the exception |

When the provider has too many calls, trying again after a while helps. See [LangChain4j Embeddings](langchain4j-embeddings-component.md#_structured_error_exchange_properties) for the kinds of errors.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The LangChain4j Ingest endpoint is configured using URI syntax:

```
langchain4j-ingest:pipelineName
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **pipelineName** (producer) | **Required** The pipeline name, stamped on every written segment as the camel\_ingest\_pipeline metadata and used in error messages. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **contentType** (producer) | MIME type of a media body, such as audio/wav or image/png, handed to the embedding model; matched case-insensitively, parameters after a semicolon are dropped. When not set, it is derived from the document id’s file extension through Camel’s own MIME table (the x- audio variants rewritten to their registered form): wav, mp3, flac, ogg, opus, m4a, aac, aiff, png, jpg, gif, webp, mp4, mov, webm (video), pdf and every other extension the table knows. A document whose type cannot be determined is answered with a filtered result; one whose type is no medium (text/plain, say), or whose medium the model does not declare, fails the exchange. Both happen before the dedup claim and before the body is read. Only valid with modality=media - with modality=text the endpoint refuses to start, the option being a sign that modality=media was forgotten. |  | String |
| **documentIdHeader** (producer) | Name of the header carrying the document id, such as CamelAwsS3Key for an S3 consumer or CamelKafkaKey for a Kafka one. The CamelLangChain4jIngestDocumentId exchange property, when set, takes precedence - a route that parses documents captures the id into that property before the parse, so a document cannot forge its own identity. An exchange without an id fails. | CamelLangChain4jIngestDocumentId | String |
| **embeddingBatchSize** (producer) | How many segments are passed to the EmbeddingModel in one embedAll call. All the segments of a document are embedded first and then added to the EmbeddingStore in one call. A provider with generous request limits ingests large documents faster with a bigger batch; with the default splitter a batch carries at most embeddingBatchSize x maxSegmentSize characters, so tune the two together against the provider’s token limits. Must be positive. Not used with modality=media. | 32 | int |
| **embeddingModel** (producer) | **Autowired** The LangChain4j EmbeddingModel that embeds the segments, or with modality=media the whole body. When not set, the single bean of that type in the registry is used; zero or several beans fail the start of the route with an error naming this option. |  | EmbeddingModel |
| **embeddingStore** (producer) | **Autowired** The LangChain4j EmbeddingStore that the embeddings and their segments are added to. When not set, the single bean of that type in the registry is used; zero or several beans fail the start of the route with an error naming this option. |  | EmbeddingStore |
| **maxOverlapSize** (producer) | Maximum size, in characters, of the end of a segment that the next segment repeats, for the default recursive DocumentSplitter. LangChain4j repeats only whole sentences: as many of the last ones as fit. A last sentence longer than this value gives no overlap; 0 turns the overlap off. Must be smaller than maxSegmentSize. Not used when documentSplitter is set or with modality=media. | 50 | int |
| **maxSegmentSize** (producer) | Maximum size of one segment, in characters, for the default recursive DocumentSplitter of LangChain4j, which splits by paragraphs, then lines, sentences and words until the parts fit. Must be greater than maxOverlapSize. Not used when documentSplitter is set or with modality=media. | 500 | int |
| **modality** (producer) | 
What the message body is. text, the default, is read as a String, split into segments and embedded segment by segment. media is read as bytes and embedded whole, as one vector: audio, an image, video or a PDF, told apart by the MIME type, each needing an EmbeddingModel whose supportedContentTypes() include the matching type - the route fails to start with a text-only model, or with a model that has EmbeddingModelListeners attached. In media mode the splitter options and embeddingBatchSize do not apply, documentSplitter must not be set, and maxDocumentSize and minDocumentSize count bytes.

Enum values:

-   TEXT
    
-   MEDIA
    





 | TEXT | IngestModality |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **documentSplitter** (advanced) | The LangChain4j DocumentSplitter that splits the text into segments, instead of the default recursive splitter that maxSegmentSize and maxOverlapSize configure (both are then ignored). Referenced as #bean:name; it is not looked up by type, as an application may hold unrelated splitters. A segment returned without the camel\_ingest\_document\_id metadata gets the pipeline and document id metadata added, so retrieval can still cite it. Setting it with modality=media fails the start of the route. |  | DocumentSplitter |
| **idempotentRepository** (advanced) | The IdempotentRepository remembering already ingested document ids, referenced as #bean:name. When set, a delivery whose id was already written is answered with a skipped result instead of being re-ingested: first write wins per id. A delivery that writes nothing (a blank or filtered document) or fails releases its claim, so a later delivery under the same id still ingests. The claim is eager: a duplicate racing an in-flight first delivery is answered skipped even if that delivery then fails - with an at-least-once source the skipped duplicate is acknowledged and the failed original may be the only other copy, so pair eager deduplication with a source that redelivers on failure. Not looked up by type on purpose - an application may hold unrelated idempotent repositories. The repository is started but never stopped by the endpoint (it may be shared); a persistent repository’s lifecycle belongs to whoever created it. |  | IdempotentRepository |
| **maxDocumentSize** (advanced) | Maximum size of one document: characters of its text before splitting, or bytes of the body with modality=media; 0 means no limit. A larger document fails the exchange and, with an idempotentRepository, releases its claim on the id. A body not yet held as a String (text) or byte array (media), such as a file or a stream, is read only one character or byte past the limit, and with modality=media the CamelFileLength header of a file consumer is checked before the body is read. The whole document is held in memory, so set a limit when untrusted senders feed the route. | 0 | int |
| **documentFilter** (filter) | A Predicate deciding whether a delivery is ingested, referenced as #bean:name and evaluated with the message body available. A rejected delivery is answered with a filtered result and releases its dedup claim. Runs after the id patterns and after the dedup claim, so a duplicate is answered skipped without the filter being evaluated. The body is still as the consumer delivered it, a file or stream say, not yet read as text or bytes. Not looked up by type on purpose - an application may hold unrelated predicates. |  | Predicate |
| **excludeId** (filter) | Comma-separated list of Ant-style patterns for document ids to skip. Exclusion wins over includeId. A matching delivery is answered with a filtered result, before the dedup claim and without reading the body. Matching is case-sensitive, and a pattern only matches an id that agrees with it on a leading path separator. See the component documentation for pattern examples. |  | String |
| **includeId** (filter) | Comma-separated list of Ant-style patterns the document id must match to be ingested. A non-matching delivery is answered with a filtered result, before the dedup claim and without reading the body. When not set, every id is accepted. Matching is case-sensitive, and a pattern only matches an id that agrees with it on a leading path separator - an id derived from an absolute path needs a pattern starting with one. See the component documentation for pattern examples. |  | String |
| **minDocumentSize** (filter) | Minimum size of one document in characters (bytes with modality=media); 0, the default, means no minimum. A shorter document - boilerplate too small to carry retrievable content - is answered with a filtered result instead of being written, and releases its dedup claim like a blank one. | 0 | int |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.langchain4j-ingest.`

All 18 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **configuration** (producer) | The configuration that the endpoints start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | LangChain4jIngestConfiguration |
| **contentType** (producer) | MIME type of a media body, such as audio/wav or image/png, handed to the embedding model; matched case-insensitively, parameters after a semicolon are dropped. When not set, it is derived from the document id’s file extension through Camel’s own MIME table (the x- audio variants rewritten to their registered form): wav, mp3, flac, ogg, opus, m4a, aac, aiff, png, jpg, gif, webp, mp4, mov, webm (video), pdf and every other extension the table knows. A document whose type cannot be determined is answered with a filtered result; one whose type is no medium (text/plain, say), or whose medium the model does not declare, fails the exchange. Both happen before the dedup claim and before the body is read. Only valid with modality=media - with modality=text the endpoint refuses to start, the option being a sign that modality=media was forgotten. |  | String |
| **documentIdHeader** (producer) | Name of the header carrying the document id, such as CamelAwsS3Key for an S3 consumer or CamelKafkaKey for a Kafka one. The CamelLangChain4jIngestDocumentId exchange property, when set, takes precedence - a route that parses documents captures the id into that property before the parse, so a document cannot forge its own identity. An exchange without an id fails. | CamelLangChain4jIngestDocumentId | String |
| **embeddingBatchSize** (producer) | How many segments are passed to the EmbeddingModel in one embedAll call. All the segments of a document are embedded first and then added to the EmbeddingStore in one call. A provider with generous request limits ingests large documents faster with a bigger batch; with the default splitter a batch carries at most embeddingBatchSize x maxSegmentSize characters, so tune the two together against the provider’s token limits. Must be positive. Not used with modality=media. | 32 | int |
| **embeddingModel** (producer) | **Autowired** The LangChain4j EmbeddingModel that embeds the segments, or with modality=media the whole body. When not set, the single bean of that type in the registry is used; zero or several beans fail the start of the route with an error naming this option. |  | EmbeddingModel |
| **embeddingStore** (producer) | **Autowired** The LangChain4j EmbeddingStore that the embeddings and their segments are added to. When not set, the single bean of that type in the registry is used; zero or several beans fail the start of the route with an error naming this option. |  | EmbeddingStore |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxOverlapSize** (producer) | Maximum size, in characters, of the end of a segment that the next segment repeats, for the default recursive DocumentSplitter. LangChain4j repeats only whole sentences: as many of the last ones as fit. A last sentence longer than this value gives no overlap; 0 turns the overlap off. Must be smaller than maxSegmentSize. Not used when documentSplitter is set or with modality=media. | 50 | int |
| **maxSegmentSize** (producer) | Maximum size of one segment, in characters, for the default recursive DocumentSplitter of LangChain4j, which splits by paragraphs, then lines, sentences and words until the parts fit. Must be greater than maxOverlapSize. Not used when documentSplitter is set or with modality=media. | 500 | int |
| **modality** (producer) | 
What the message body is. text, the default, is read as a String, split into segments and embedded segment by segment. media is read as bytes and embedded whole, as one vector: audio, an image, video or a PDF, told apart by the MIME type, each needing an EmbeddingModel whose supportedContentTypes() include the matching type - the route fails to start with a text-only model, or with a model that has EmbeddingModelListeners attached. In media mode the splitter options and embeddingBatchSize do not apply, documentSplitter must not be set, and maxDocumentSize and minDocumentSize count bytes.

Enum values:

-   TEXT
    
-   MEDIA
    





 | TEXT | IngestModality |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **documentSplitter** (advanced) | The LangChain4j DocumentSplitter that splits the text into segments, instead of the default recursive splitter that maxSegmentSize and maxOverlapSize configure (both are then ignored). Referenced as #bean:name; it is not looked up by type, as an application may hold unrelated splitters. A segment returned without the camel\_ingest\_document\_id metadata gets the pipeline and document id metadata added, so retrieval can still cite it. Setting it with modality=media fails the start of the route. |  | DocumentSplitter |
| **idempotentRepository** (advanced) | The IdempotentRepository remembering already ingested document ids, referenced as #bean:name. When set, a delivery whose id was already written is answered with a skipped result instead of being re-ingested: first write wins per id. A delivery that writes nothing (a blank or filtered document) or fails releases its claim, so a later delivery under the same id still ingests. The claim is eager: a duplicate racing an in-flight first delivery is answered skipped even if that delivery then fails - with an at-least-once source the skipped duplicate is acknowledged and the failed original may be the only other copy, so pair eager deduplication with a source that redelivers on failure. Not looked up by type on purpose - an application may hold unrelated idempotent repositories. The repository is started but never stopped by the endpoint (it may be shared); a persistent repository’s lifecycle belongs to whoever created it. |  | IdempotentRepository |
| **maxDocumentSize** (advanced) | Maximum size of one document: characters of its text before splitting, or bytes of the body with modality=media; 0 means no limit. A larger document fails the exchange and, with an idempotentRepository, releases its claim on the id. A body not yet held as a String (text) or byte array (media), such as a file or a stream, is read only one character or byte past the limit, and with modality=media the CamelFileLength header of a file consumer is checked before the body is read. The whole document is held in memory, so set a limit when untrusted senders feed the route. | 0 | int |
| **documentFilter** (filter) | A Predicate deciding whether a delivery is ingested, referenced as #bean:name and evaluated with the message body available. A rejected delivery is answered with a filtered result and releases its dedup claim. Runs after the id patterns and after the dedup claim, so a duplicate is answered skipped without the filter being evaluated. The body is still as the consumer delivered it, a file or stream say, not yet read as text or bytes. Not looked up by type on purpose - an application may hold unrelated predicates. |  | Predicate |
| **excludeId** (filter) | Comma-separated list of Ant-style patterns for document ids to skip. Exclusion wins over includeId. A matching delivery is answered with a filtered result, before the dedup claim and without reading the body. Matching is case-sensitive, and a pattern only matches an id that agrees with it on a leading path separator. See the component documentation for pattern examples. |  | String |
| **includeId** (filter) | Comma-separated list of Ant-style patterns the document id must match to be ingested. A non-matching delivery is answered with a filtered result, before the dedup claim and without reading the body. When not set, every id is accepted. Matching is case-sensitive, and a pattern only matches an id that agrees with it on a leading path separator - an id derived from an absolute path needs a pattern starting with one. See the component documentation for pattern examples. |  | String |
| **minDocumentSize** (filter) | Minimum size of one document in characters (bytes with modality=media); 0, the default, means no minimum. A shorter document - boilerplate too small to carry retrievable content - is answered with a filtered result instead of being written, and releases its dedup claim like a blank one. | 0 | int |

## Message Headers

The LangChain4j Ingest component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelLangChain4jIngestDocumentId** (producer) Constant: [`DOCUMENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-ingest/latest/org/apache/camel/component/langchain4j/ingest/LangChain4jIngestHeaders.html#DOCUMENT_ID) | The stable document id of the ingested payload, read when the documentIdHeader endpoint option does not name another header. The CamelLangChain4jIngestDocumentId exchange property, when set, takes precedence over any header. An exchange without an id fails, as update and delete are built on it. |  | String |
| **CamelFileLength** (producer) Constant: [`FILE_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-langchain4j-ingest/latest/org/apache/camel/component/langchain4j/ingest/LangChain4jIngestHeaders.html#FILE_LENGTH) | The size of the file in bytes, as a file consumer sets it. With modality=media and a maxDocumentSize, a larger file is refused before its body is read. |  | Long |

## Message Body

The message body at each side of the LangChain4j Ingest component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `text`, `bytes`, `stream`, `file`, `list` or `null` | 
The document read as text, then split and embedded; a LangChain4j TextSegment or Document gives its text, a List of TextSegments is a document already split, embedded as it is with the metadata of each segment, and another body, such as a Map, a POJO or a List of anything else, fails. With modality=MEDIA it is read as bytes and embedded whole, and a Map or a POJO fails. No body, a blank one or an empty List writes nothing. The document id comes from the CamelLangChain4jIngestDocumentId header or exchange property.

-   With `modality=MEDIA`: `bytes`, `stream`, `file` or `null`
    





 |
| **Producer output** | `pojo` (`org.apache.camel.component.langchain4j.ingest.IngestResult`) | An IngestResult with the pipeline, the document id, the number of segments written and the outcome: INGESTED, EMPTY, SKIPPED or FILTERED. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).