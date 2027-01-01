# LangChain4j Ingest

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The LangChain4j Ingest component feeds documents into a [LangChain4j](https://github.com/langchain4j/langchain4j) `EmbeddingStore`: the message body is split into overlapping segments, embedded in batches and written to the store. It is the ingestion half of a Retrieval-Augmented Generation (RAG) setup — retrieval is served by the [LangChain4j Embedding Store](langchain4j-embeddingstore-component.md) component or a LangChain4j retriever over the same store.

Every written segment carries two metadata entries, so retrieval can cite where an answer came from and a future synchronising engine can find a document’s vectors again:

-   `camel_ingest_pipeline` — the pipeline name from the endpoint URI
    
-   `camel_ingest_document_id` — the stable document id of the ingested payload
    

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

## URI format

```
langchain4j-ingest:pipelineName[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (17) | [Component Options](#_generated_component) (18) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Usage

### Ingesting a directory

Point a file consumer at a folder and the files in it become a knowledge base:

**Java**

```java
from("file:/var/data/product-docs?noop=true&recursive=true&readLock=changed&charset=UTF-8")
    .to("langchain4j-ingest:products?documentIdHeader=CamelFileName");
```

**YAML**

```yaml
- route:
    from:
      uri: file:/var/data/product-docs
      parameters:
        noop: true
        recursive: true
        readLock: changed
        charset: UTF-8
      steps:
        - to:
            uri: langchain4j-ingest:products
            parameters:
              documentIdHeader: CamelFileName
```

Each file is read as UTF-8 text, split into overlapping segments (`maxSegmentSize`, `maxOverlapSize`), embedded in batches (`embeddingBatchSize`, 32 by default) and written to the store; a document is held in memory whole while it is split. Providers with generous per-request limits ingest large documents faster with a bigger batch — a batch carries at most `embeddingBatchSize × maxSegmentSize` characters, so tune the two together against the provider’s token limits. A custom LangChain4j `DocumentSplitter` bean can replace the default recursive splitting (`documentSplitter=#bean:name`); the two size options are then ignored, and segments are re-stamped with the identity metadata regardless of what the splitter returns. `noop=true` leaves the documents where they are — a knowledge base reads its source, it does not consume it — and already implies the file consumer’s idempotent register, so unchanged files are not re-ingested within a run. The `changed` read lock keeps a file still being copied in from being half-ingested.

The `embeddingStore` and `embeddingModel` options may be omitted when the registry holds exactly one bean of each type — the endpoint autowires them. With zero or several candidates the endpoint fails to start with a message naming the option to set.

> **Note**
> This component keeps no record of what it wrote: an edited document re-ingests on top of its old segments, and removing a document from the source removes nothing from the store. What can be remembered is which document ids were already ingested — the `idempotentRepository` option below.

### Any consumer as the source

Any Camel consumer can feed the endpoint; where the document id lives in the exchange is the consumer’s business, and `documentIdHeader` names it:

**Java**

```java
from("aws2-s3://product-docs?region=eu-west-1&deleteAfterRead=false")
    .to("langchain4j-ingest:s3docs?documentIdHeader=CamelAwsS3Key"
        + "&embeddingStore=#bean:productsStore&embeddingModel=#bean:miniLm");
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-s3://product-docs
      parameters:
        region: eu-west-1
        deleteAfterRead: false
      steps:
        - to:
            uri: langchain4j-ingest:s3docs
            parameters:
              documentIdHeader: CamelAwsS3Key
              embeddingStore: "#bean:productsStore"
              embeddingModel: "#bean:miniLm"
```

Mind each component’s own defaults: the `aws2-s3` consumer **deletes objects after reading them** unless `deleteAfterRead=false` is set. Without a `documentIdHeader` the producer expects the `CamelLangChain4jIngestDocumentId` header and fails the exchange when no id is found — identity is what update and delete semantics are built on, so a generated fallback would silently break replacement.

The body is read as text: a String, bytes, a stream, a `Reader` or a file. A LangChain4j `TextSegment` or `Document` gives its text; its metadata is not ingested, the written segments carry the identity metadata above. A `List` of `TextSegment` is a document that is already split, written with its segments and their metadata (see [below](#_ingesting_segments_that_are_already_split)). Any other body, such as a `Map` or a POJO, fails the exchange with an `InvalidPayloadException` instead of being ingested as its `toString()`: turn it into text first, with a marshal step, say. With `modality=media` the body is read as bytes instead (see below).

After ingestion the message body is replaced with the `IngestResult`, so a request-reply caller receives the outcome of its call: the pipeline, the document id, the number of segments written and the outcome — `ingested`, `empty` (blank document or empty list of segments, nothing written), `skipped` (duplicate id, see below) or `filtered` (rejected by a filter option, or media of a type that cannot be told; see below).

### Filtering deliveries

Not everything a consumer delivers belongs in a knowledge base. `includeId` and `excludeId` take comma-separated Ant-style patterns matched against the document id — exclusion wins — and act before the body is read and before the dedup claim, so a rejected delivery costs nothing and never occupies its id. A pattern and an id must agree on a leading `/`: `docs/**` never matches `/docs/guide.md`, so ids derived from absolute paths need patterns starting with `/`. `minDocumentSize` filters documents too short to carry retrievable content, and `documentFilter` names a `Predicate` bean evaluated with the body available; both answer `filtered` and release the dedup claim like a blank document does, so a later, acceptable delivery under the same id still ingests. A duplicate id is answered `skipped` before the content filters run, and the predicate runs before the blank-document check — it must tolerate an absent body, and rejecting a blank delivery answers `filtered` rather than `empty`.

**Java**

```java
from("file:knowledge-base?noop=true")
    .to("langchain4j-ingest:docs?documentIdHeader=CamelFileName"
        + "&includeId=**/*.md,**/*.txt&excludeId=**/draft-*&minDocumentSize=100");
```

**YAML**

```yaml
- route:
    from:
      uri: file:knowledge-base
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

`IngestIdFilter` applies the same id patterns outside the endpoint: a route that parses documents first can check `IngestIdFilter.of(includeId, excludeId).accepts(documentId)`, with the same values as the endpoint, before the parse, so a filtered document is never parsed.

### Deduplicating deliveries

With an `idempotentRepository` configured, the producer claims each document id before writing: a redelivered record or re-listed object ingests once, and a duplicate is answered `skipped` instead of being written twice — first write wins per id. An update arriving under the same id is skipped, not replaced; streams that carry updates need a version-aware id. Only a delivery that wrote segments keeps its claim: a blank document answers `empty` and releases it, so an object created empty and populated later under the same id still ingests, and a failed write releases it so the delivery can be retried. The claim is eager — a duplicate racing an in-flight first delivery is answered `skipped` even if that delivery then fails.

**Java**

```java
from("kafka:ingest-events?groupId=ingest")
    .to("langchain4j-ingest:events?documentIdHeader=CamelKafkaKey"
        + "&idempotentRepository=#bean:eventsRegister");
```

**YAML**

```yaml
- route:
    from:
      uri: kafka:ingest-events
      parameters:
        groupId: ingest
      steps:
        - to:
            uri: langchain4j-ingest:events
            parameters:
              documentIdHeader: CamelKafkaKey
              idempotentRepository: "#bean:eventsRegister"
```

The repository is any `IdempotentRepository` bean — in-memory, file-backed or, to deduplicate across application instances, a JDBC one. It is referenced by name on purpose: an application may hold unrelated idempotent repositories, so none is picked up by type. The endpoint starts the repository but never stops it (the bean may be shared); a persistent repository’s lifecycle belongs to whoever created it.

Two limits of this deduplication are worth knowing. The claim is **eager**: a duplicate racing an in-flight first delivery is answered `skipped` even if that delivery then fails and releases the id — with an at-least-once source the skipped duplicate is acknowledged, so the failed original must be redelivered by its own source or the document ends up in neither the store nor a queue. And deduplication tracks **document ids, not segments**: the store is written in one call after all segments are embedded, so a mid-embedding failure writes nothing — but a store that fails half-way through that one write leaves the written half behind, and the retried delivery then duplicates it. The synchronising engine, which can replace a document’s segments by their identity metadata, is the eventual answer to both.

### Parsed documents and the id property

A parser such as Tika copies document metadata over the message headers, so a route that parses untrusted documents must capture the id **before** the parse — a crafted document could otherwise forge its own identity. The `CamelLangChain4jIngestDocumentId` exchange property exists for exactly this and always wins over the header:

**Java**

```java
from("file:/var/data/reports?noop=true&readLock=changed")
    .setProperty(LangChain4jIngest.DOCUMENT_ID_PROPERTY, header(Exchange.FILE_NAME))
    .to("tika:parse?tikaParseOutputFormat=text&tikaParseOutputEncoding=UTF-8")
    .process(new TikaTextDecode())
    .to("langchain4j-ingest:reports");
```

**YAML**

```yaml
- beans:
    - name: tikaTextDecode
      type: org.apache.camel.component.langchain4j.ingest.TikaTextDecode
- route:
    from:
      uri: file:/var/data/reports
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

Each format needs its Tika parser module on the classpath: camel-tika ships the HTML and text modules only, so a PDF needs `org.apache.tika:tika-parser-pdf-module`. A format without its module parses to nothing and the document is answered `EMPTY`.

`TikaTextDecode` ships with this component for exactly this route shape: it decodes Tika’s text output as the pinned UTF-8 without consulting the exchange — a plain `getBody(String.class)` resolves its charset from the `CamelCharsetName` **header** first (then the property), so a message-supplied `CamelCharsetName` surviving up to the conversion would steer the decode. Since CAMEL-25034, `convertBodyTo(String.class, "UTF-8")` also overrides that header while it converts, but `TikaTextDecode` keeps the decode independent of how the route converts the body. Tika also copies the parsed document’s remaining metadata over the message headers (Camel-namespace names are filtered out by camel-tika); when the route continues past ingestion, sweep them with a `removeHeaders` step — the same hygiene the docling recipe applies to `CamelDocling*` — so document-chosen values do not leak into later steps.

### Ingesting segments that are already split

A splitter that counts characters cuts where the size runs out: in the middle of a table, or between a heading and the paragraph under it. A structure-aware chunker splits along the structure of the document instead and can size each chunk with the tokenizer of the embedding model; Docling’s hybrid chunker is one. To keep those boundaries, send the segments themselves: in text mode, a `List` of LangChain4j `TextSegment` is one document that is already split.

-   **Identity:** the list is one document under the usual document id, the `CamelLangChain4jIngestDocumentId` exchange property, else the header that `documentIdHeader` names. The segment metadata is never a source of identity: `camel_ingest_pipeline` and `camel_ingest_document_id` are stamped on every segment and override the same keys in its metadata, and a `camel_ingest_content_type` key, which marks a media document, is removed.
    
-   **Segments:** nothing is split again, so `maxSegmentSize`, `maxOverlapSize` and a `documentSplitter` do not apply. Each segment keeps its text and the rest of its metadata, such as the headings or the page numbers the chunker found, and hands it to the store; some stores keep only the metadata keys they are configured with, so configure the ones retrieval needs. Keeping every segment within what the embedding model accepts is up to the chunker.
    
-   **Checks:** every element must be a `TextSegment`. Any other element, `null` included, fails the exchange with an `InvalidPayloadException` naming its index, before anything is embedded; with `maxDocumentSize` set, the elements after the segment that crosses it are not looked at, as the document is refused for its size. A list of Strings fails as well, as Strings carry no metadata and a list of texts is as often several documents as one: build the segments with `TextSegment.from(text, metadata)`, or send the document as text to have it split. The id patterns, the dedup claim and `documentFilter` act in the same order as for text, the predicate seeing the `List`. `maxDocumentSize` and `minDocumentSize` count the sum of the segment texts, and an empty list answers `empty`.
    
-   **Writing:** the segments are embedded in batches of `embeddingBatchSize` and written to the store in one call once every batch has succeeded, as for a document the endpoint splits itself. A failed batch writes nothing; whether the one write is atomic depends on the store, see the limits of deduplication above.
    

A processor before the endpoint turns the document into segments, here one per second-level Markdown section, with its heading as metadata; a chunker would take its place:

```java
public class MarkdownSections implements Processor {

    @Override
    public void process(Exchange exchange) {
        String markdown = exchange.getMessage().getBody(String.class);
        List<TextSegment> segments = new ArrayList<>();
        for (String section : markdown.split("\n(?=## )")) {
            if (!section.isBlank()) {
                String heading = section.lines().findFirst().orElse("").replaceFirst("^#+\\s*", "");
                segments.add(TextSegment.from(section, Metadata.from("heading", heading)));
            }
        }
        exchange.getMessage().setBody(segments);
    }
}
```

**Java**

```java
from("file:/var/data/manuals?noop=true&readLock=changed&charset=UTF-8&antInclude=*.md")
    .process(new MarkdownSections())
    .to("langchain4j-ingest:manuals?documentIdHeader=CamelFileName");
```

**YAML**

```yaml
- beans:
    - name: markdownSections
      type: com.example.MarkdownSections
- route:
    from:
      uri: file:/var/data/manuals
      parameters:
        noop: true
        readLock: changed
        charset: UTF-8
        antInclude: "*.md"
      steps:
        - process:
            ref: markdownSections
        - to:
            uri: langchain4j-ingest:manuals
            parameters:
              documentIdHeader: CamelFileName
```

The written segments are the sections as they are, each with its `heading` beside the identity metadata, whatever the section length.

### Limiting document size

The pipeline holds a document in memory whole — the parsed text, its segments and their embeddings all exist at once — so a single oversized document can exhaust the heap. The `maxDocumentSize` option caps it: unset (the default) means no limit, which is fine for a directory of documents you control, while a consumer-fed pipeline accepts whatever its source delivers and should set the cap.

The cap counts the text handed to the endpoint, in characters, before splitting — a route with a parse step in front should bound the raw payload as well, since a parse is itself memory- and CPU-expensive and a small file can still parse into a lot of text. For a `List` of segments it counts the sum of their texts, and the list is looked at only up to the segment that crosses the cap. An oversized document fails the exchange like any other error (see below) and releases its dedup claim, so a trimmed re-delivery under the same id still ingests.

A body that is not yet a String, such as a file or a stream, is read only one character past the cap. Stream caching, on by default, reads a stream into memory before the route reaches the endpoint, unless it spools to disk: on a consumer-fed pipeline, limit the size at the consumer as well, or enable spooling.

### Ingesting media: images, audio, video and PDF

With `modality=media` the body is read as bytes and embedded whole, as one vector, by a multimodal embedding model. The model must list the medium (`IMAGE`, `AUDIO`, `VIDEO` or `PDF`) in its `supportedContentTypes()`; a text-only model fails the start. The vector is stored under a placeholder segment whose text is the document id, with the same identity metadata as text segments plus the MIME type under `camel_ingest_content_type`, so retrieval and citation work unchanged and a retriever on a shared store can tell a media hit from text.

**Java**

```java
from("file:/var/data/photos?noop=true&recursive=true&readLock=changed&antInclude=**/*.jpg,**/*.png")
    .to("langchain4j-ingest:photos?modality=media&documentIdHeader=CamelFileName");
```

**YAML**

```yaml
- route:
    from:
      uri: file:/var/data/photos
      parameters:
        noop: true
        recursive: true
        readLock: changed
        antInclude: "**/*.jpg,**/*.png"
      steps:
        - to:
            uri: langchain4j-ingest:photos
            parameters:
              modality: media
              documentIdHeader: CamelFileName
```

Leave `charset` unset on the consumer: a file consumer with one converts the file through a Reader, which corrupts media. Keep other files out of the folder with the consumer’s `antInclude`, as above, or the endpoint’s `includeId` and `excludeId`: a file whose type is not a medium (`README.txt`, `notes.json`), or is one the model does not support, fails the exchange and is retried on every poll.

The medium is taken from the MIME type: the `contentType` option when set, otherwise the document id’s file extension looked up in Camel’s MIME table (`MimeTypeHelper` in camel-util: wav, mp3, png, mp4, pdf and the like). Message headers are never consulted. An id ending in a query string, a URL say, has no usable extension and needs `contentType`. A document whose type cannot be told is answered `filtered`, like an id the patterns reject, so a README or an editor backup beside the media is left out; so is a media file with a misspelled extension, which is why a hint is logged at INFO. A document whose type is not a medium, or is one the model does not support, fails the exchange, so a mixed folder fails per file. Both happen before the dedup claim and before the body is read. A `.webm` file counts as video; a browser audio recording needs `contentType=audio/webm`. The family decides the medium and the provider decides the formats within it, so an `image/svg+xml` file passes as an image and fails at the provider. A `contentType` the model does not support, or one set with `modality=text`, fails the start.

Nothing is split: `maxSegmentSize`, `maxOverlapSize` and `embeddingBatchSize` do not apply, a configured `documentSplitter` fails the start, and `maxDocumentSize` and `minDocumentSize` count bytes. Base64 encoding adds a third, so set `maxDocumentSize` against the model’s request limit. A file consumer announces the length in `CamelFileLength`, which is checked against the cap before the file is read; any other body not yet in memory is read only one byte past the cap. A `documentFilter` runs before the body is read and sees it as delivered, a file or stream rather than text, so filter on headers or the id.

Several LangChain4j providers embed images (Jina, Voyage AI, Cohere, Google Gemini and Bedrock Titan among them); none embeds audio yet, so an audio model is typically a custom `EmbeddingModel` calling a service such as Wav2Vec2 or CLAP. The same bean embeds the query at retrieval time. A model with an `EmbeddingModelListener` attached is refused at start: LangChain4j 1.20 builds the listener context from the input text, which media lacks. Only a listener added by hand is affected; the Quarkus and Spring Boot LangChain4j integrations attach none to embedding models today. Media embedding goes through LangChain4j’s `EmbeddingRequest` API, still experimental in 1.20, so it may change.

### When ingestion fails

A failure while splitting, embedding or storing — a rate-limited model, an unreachable store — propagates to the consumer, and a claimed document id is released. For a file consumer the file stays where it is and is retried on the next poll; a permanently failing file is retried forever, loudly, on every poll, so remove or fix such a file, or use the file consumer’s `moveFailed` option to quarantine failures. For other consumers the component’s own error handling applies: a request-reply caller receives the exception, while a Kafka consumer with default settings logs the failure and commits the offset, so the record is dropped.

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