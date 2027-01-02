# Chunk

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Chunk EIP chunks a text, or a document such as a PDF or a Word file, into segments of bounded size, so that each segment can be embedded and stored in a [vector database](https://en.wikipedia.org/wiki/Vector_database) for [retrieval-augmented generation (RAG)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation).

It replaces the message body with the segments, in order, as a `java.util.List`. The chunker has no nested steps: send the `List` to an endpoint that takes a batch, or split it with the [Split EIP](split-eip.md) to process each segment on its own.

The chunker uses the [document splitters](https://docs.langchain4j.dev/tutorials/rag/#document-splitter) and [document parsers](https://docs.langchain4j.dev/tutorials/rag/#document-parser) of LangChain4j. It needs the `camel-langchain4j-chunker` dependency (see [Dependencies](#_dependencies)): without it, a route that uses the chunker fails to start.

> **Note**
> The chunker replaces the deprecated [Tokenizer EIP](tokenizer-eip.md). See [Migrating from the Tokenizer EIP](#_migrating_from_the_tokenizer_eip).

## Example

Chunk a text into segments of at most 32 characters, which repeat at most 14 characters of the previous segment, and send each segment to an endpoint:

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - chunker:
            recursive:
              maxSegmentSize: 32
              maxOverlap: 14
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: mock:segment
```

**Java**

```java
from("direct:start")
    .chunk(chunker().recursive().maxSegmentSize(32).maxOverlap(14).end())
    .split(body())
        .to("mock:segment");
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <chunker>
        <recursive maxSegmentSize="32" maxOverlap="14"/>
    </chunker>
    <split>
        <simple>${body}</simple>
        <to uri="mock:segment"/>
    </split>
</route>
```

The text `One red fox. Two red foxes. Three red foxes. Four red foxes.` gives three segments, and the second one repeats the last sentence of the first one:

```
One red fox. Two red foxes.
Two red foxes. Three red foxes.
Four red foxes.
```

## Splitters

The chunker has exactly one splitter. Each splitter cuts the text at a kind of boundary and packs the parts into segments of at most `maxSegmentSize`. A part that is too long on its own is split again at the next, smaller boundary:

  
| Splitter | Cuts at | A part that is too long is split by |
| --- | --- | --- |
| `recursive` | paragraphs, then lines, sentences and words: the usual choice | the next boundary, down to characters |
| `paragraph` | paragraphs (two or more line breaks) | sentences |
| `line` | lines (a line break) | sentences |
| `sentence` | sentences (with Apache OpenNLP) | words |
| `word` | words (whitespace) | characters |
| `character` | characters | (none: it fails) |

Each splitter has the same options:

-   `maxSegmentSize` (required): the maximum size of a segment, in characters, or in tokens with a token count estimator. It must be greater than 0.
    
-   `maxOverlap` (0 by default): the maximum size of the end of a segment that is repeated at the start of the next one, so that a segment keeps some context of the previous one. It must be 0 or more and smaller than `maxSegmentSize`. The overlap is made of the last whole sentences of the previous segment, as LangChain4j finds them in that segment: when the last one is longer than `maxOverlap`, the next segment repeats nothing, and with the `word` and `character` splitters, which cut inside sentences, the overlap can be the start of a sentence that the previous segment cut.
    
-   `tokenCountEstimator` and `modelName`: to count the sizes in tokens instead of characters, see [Sizes in tokens](#_sizes_in_tokens).
    
-   `parser`: to parse a document, such as a PDF, before it is chunked, see [Documents](#_documents).
    
-   `textSegments`: to get LangChain4j `TextSegment` objects with their metadata instead of strings, see [Output](#_output).
    

The options are checked when the route starts, after its property placeholders are resolved: a wrong value fails the start of the route, not each message.

## Output

By default, the body becomes a `List<String>` of the segments, in the order of the text.

With `textSegments` set to `true`, the body becomes a `List` of LangChain4j `TextSegment` objects. Each segment has the metadata of the document, such as what the parser extracted and the name of the file (`file_name`), and an `index` metadata key with its position in the list, from `"0"`. The name of the file is set when the body is a file. It is also set when the body is the content of the file of a File, FTP, SFTP or SMB consumer, also once stream caching has turned a downloaded stream into a stream cache, as long as the `CamelFileNameOnly` header still names that file. The parser can set its own. LangChain4j sets `index`: it replaces an `index` key that the document already has.

An empty text, a text of whitespace only, a `null` body and a document in which the parser finds no text (such as a scanned PDF without a text layer) give an empty `List`. A document that the parser cannot read, such as a damaged PDF, fails the exchange.

### One segment at a time

Split the `List` with the [Split EIP](split-eip.md), for example to embed each segment and store it with its text. An empty `List` gives no message:

**YAML**

```yaml
- route:
    from:
      uri: direct:index
      steps:
        - chunker:
            recursive:
              maxSegmentSize: 1000
              maxOverlap: 200
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - setVariable:
                  name: text
                  expression:
                    simple:
                      expression: "${body}"
              - to:
                  uri: openai:embeddings
                  parameters:
                    embeddingModel: nomic-embed-text
              - to:
                  uri: direct:store
```

**Java**

```java
from("direct:index")
    .chunk(chunker().recursive().maxSegmentSize(1000).maxOverlap(200).end())
    .split(body())
        .setVariable("text", body())
        .to("openai:embeddings?embeddingModel=nomic-embed-text")
        .to("direct:store");
```

**XML**

```xml
<route>
    <from uri="direct:index"/>
    <chunker>
        <recursive maxSegmentSize="1000" maxOverlap="200"/>
    </chunker>
    <split>
        <simple>${body}</simple>
        <setVariable name="text">
            <simple>${body}</simple>
        </setVariable>
        <to uri="openai:embeddings?embeddingModel=nomic-embed-text"/>
        <to uri="direct:store"/>
    </split>
</route>
```

The route above, drawn by Camel:

![Diagram: from direct:index to the chunker, and then a split with a variable, the call for the embeddings and direct:store in it](_images/eip/route-chunker.png)

### All the segments at once

An endpoint that takes a batch takes the `List` as it is:

-   `openai:embeddings` embeds a `List<String>` in one request (set its `embeddingModel` option);
    
-   `langchain4j-embeddings` embeds a `List` of strings or of `TextSegment` objects;
    
-   `langchain4j-ingest` writes a `List<TextSegment>` (use `textSegments`) as one document that is already split, under the id of the document, such as the `CamelFileName` header of the file consumer or the `CamelAwsS3Key` header of the AWS S3 consumer, which its `documentIdHeader` option names. A `List<String>` is refused.
    

The embedding endpoints refuse an empty batch: when the text can be blank, filter out the empty `List` first:

**YAML**

```yaml
- route:
    from:
      uri: direct:index
      steps:
        - chunker:
            recursive:
              maxSegmentSize: 1000
              maxOverlap: 200
        - filter:
            expression:
              simple:
                expression: "${body.size()} > 0"
            steps:
              - to:
                  uri: openai:embeddings
                  parameters:
                    embeddingModel: nomic-embed-text
```

**Java**

```java
from("direct:index")
    .chunk(chunker().recursive().maxSegmentSize(1000).maxOverlap(200).end())
    .filter(simple("${body.size()} > 0"))
        .to("openai:embeddings?embeddingModel=nomic-embed-text");
```

**XML**

```xml
<route>
    <from uri="direct:index"/>
    <chunker>
        <recursive maxSegmentSize="1000" maxOverlap="200"/>
    </chunker>
    <filter>
        <simple>${body.size()} &gt; 0</simple>
        <to uri="openai:embeddings?embeddingModel=nomic-embed-text"/>
    </filter>
</route>
```

## Message body

The chunker reads the body as follows:

-   a `String` or another `CharSequence`, and a `Reader`: the text, never parsed;
    
-   a LangChain4j `Document`: split as it is, with its metadata, never parsed;
    
-   bytes (`byte[]`, `ByteBuffer`), an `InputStream` (such as the object of the AWS S3 consumer), a stream cache, a file (`java.io.File`, `java.nio.file.Path`, or the file of the File, FTP, SFTP or SMB consumers): parsed with the `parser`, or, without a `parser`, read as text with the charset of the exchange or the `charset` of the file endpoint;
    
-   `null`: an empty `List`.
    

Any other body, such as a `Map` or a POJO, fails the exchange with an `InvalidPayloadException` rather than chunking its `toString()`: convert it to text first.

The chunker owns a stream it reads: an `InputStream` body is closed after the chunker reads it, whether the chunker succeeds or fails, and so is a stream that the chunker opens on a file. A parser may stop before the end of the stream: the stream is closed, not read to its end. With the AWS S3 consumer, `includeBody=false` and `autocloseBody=false` give the stream of the object to the chunker, which closes it (turn off stream caching on the route, which would otherwise read the stream first).

A stream cache (see [Stream caching](../../../manual/stream-caching.md)) is not consumed, and the chunker does not close it: the unit of work deletes its spool file as usual. When stream caching has cached a stream body, in memory or in a spool file for a large body, the chunker reads a copy of the cache that shares its content but has a position of its own:

-   the content is not copied in memory before parsing, though a parser such as PDFBox may still load the whole document in memory;
    
-   the position of the body does not move, so the error handler, a redelivery, or the other recipients of a parallel recipient list read the same body as before.
    

Any other stream cache is copied in memory with `writeTo`, from its start, and reset afterwards. This applies, for example, to the cache that stream caching keeps of a `ByteArrayInputStream`, the cache of an XML `Source`, and the caches of components such as Netty HTTP.

A file of the File consumer is read from its resume offset, if any, as Camel’s converters read it.

## Documents

To chunk a PDF, an Office file or another document, set `parser` to the LangChain4j document parser that reads it, by name:

  
| Parser | Reads | Maven dependency |
| --- | --- | --- |
| `apache-pdfbox` | PDF | `dev.langchain4j:langchain4j-document-parser-apache-pdfbox` |
| `apache-poi` | Word, Excel and PowerPoint (doc, docx, xls, xlsx, ppt, pptx) | `dev.langchain4j:langchain4j-document-parser-apache-poi` |
| `apache-tika` | most formats (with Apache Tika) | `dev.langchain4j:langchain4j-document-parser-apache-tika` |

The application adds the dependency of the parser it uses. A parser whose dependency is missing fails the start of the route with an error that names it. The parser is used only for bytes, a stream or a file: a text and a `Document` are never parsed.

To configure a parser, for example to extract the metadata of a PDF, or to use another LangChain4j `DocumentParser`, refer to a bean with `#`, such as `#myParser`. In YAML, quote a value that starts with `#`, or it is read as a comment.

Chunk each PDF that arrives in a folder:

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - chunker:
            recursive:
              maxSegmentSize: 1000
              maxOverlap: 200
              parser: apache-pdfbox
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: direct:embed
```

**Java**

```java
from("file:inbox")
    .chunk(chunker().recursive().maxSegmentSize(1000).maxOverlap(200).parser("apache-pdfbox").end())
    .split(body())
        .to("direct:embed");
```

**XML**

```xml
<route>
    <from uri="file:inbox"/>
    <chunker>
        <recursive maxSegmentSize="1000" maxOverlap="200" parser="apache-pdfbox"/>
    </chunker>
    <split>
        <simple>${body}</simple>
        <to uri="direct:embed"/>
    </split>
</route>
```

A parser reads the whole document into memory and extracts its whole text before it is chunked: `maxSegmentSize` does not limit the memory that parsing needs. Configure the limits of the parser, such as the maximum number of characters of the PDFBox parser, on a parser bean. Documents from untrusted sources are best parsed in a separate process.

## Sizes in tokens

By default, `maxSegmentSize` and `maxOverlap` count characters, and the chunker needs no other dependency. To count tokens, as an embedding model does, set a token count estimator:

-   `open-ai` with `modelName`, such as `gpt-6-luna` or `text-embedding-3-small`: counts the tokens of an OpenAI model on the machine, and needs `dev.langchain4j:langchain4j-open-ai`;
    
-   `azure-open-ai` with `modelName`: the same for Azure OpenAI, and needs `dev.langchain4j:langchain4j-azure-open-ai`;
    
-   `#name`: any LangChain4j `TokenCountEstimator` bean, configured on the bean. Setting `modelName` too fails the start of the route: configure the model on the bean.
    

The route fails to start when LangChain4j does not know the encoding of `modelName`, except for a name that starts with `o` or `gpt-4.` (and, with `open-ai`, `gpt-5` or `gpt-6`): LangChain4j counts any such name with the `o200k_base` encoding, even a misspelled one.

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - chunker:
            recursive:
              maxSegmentSize: 500
              maxOverlap: 50
              tokenCountEstimator: open-ai
              modelName: text-embedding-3-small
```

**Java**

```java
from("direct:start")
    .chunk(chunker().recursive().maxSegmentSize(500).maxOverlap(50)
            .tokenCountEstimator("open-ai").modelName("text-embedding-3-small").end());
```

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <chunker>
        <recursive maxSegmentSize="500" maxOverlap="50" tokenCountEstimator="open-ai" modelName="text-embedding-3-small"/>
    </chunker>
</route>
```

To decide whether the next part fits, a splitter adds the size of the segment so far, the size of the part, and the size of the separator between them. The separator is a space or a line break, and it is counted in characters, not by the estimator. Tokens do not add up exactly: once joined, the text of a segment can count a few tokens more than the sum, and so more than `maxSegmentSize`. Keep `maxSegmentSize` a little below the limit of the embedding model.

The estimator counts each part, even a part that is larger than `maxSegmentSize`. After each part is appended, it also counts the whole segment again. It therefore counts the same text many times, and a larger `maxSegmentSize` means more text for each count.

> **Important**
> An estimator that calls a service sends the text to it. The Qwen estimator of LangChain4j (`QwenTokenCountEstimator` of `dev.langchain4j:langchain4j-community-dashscope`) sends each part of the text to Alibaba Cloud DashScope, with your API key, for each count: think of the confidentiality of the text, the cost and the time. Such an estimator is therefore only used as a bean that you configure.

## Limitations

These limitations come from the splitters of LangChain4j:

-   The `character` splitter, and the other splitters when they split a word that is too long, cut at UTF-16 characters: a character outside the Basic Multilingual Plane, such as an emoji, can be cut in two.
    
-   The `character` splitter fails when a run of whitespace is as long as `maxSegmentSize`.
    
-   The overlap is made of the last sentences of the previous segment, as found in that segment: it can be empty, or the fragment of a sentence that the segment cut.
    
-   With a token count estimator, a segment can count a few tokens more than `maxSegmentSize`, see [Sizes in tokens](#_sizes_in_tokens).
    

## Migrating from the Tokenizer EIP

The [Tokenizer EIP](tokenizer-eip.md) is deprecated. Its options map to the chunker as follows:

 
| Tokenizer EIP | Chunk EIP |
| --- | --- |
| `.tokenize(tokenizer().byParagraph()...end())` | `.chunk(chunker().paragraph()...end())` |
| `tokenizer` with `langChain4jParagraphTokenizer`, `langChain4jSentenceTokenizer`, `langChain4jLineTokenizer`, `langChain4jWordTokenizer`, `langChain4jCharacterTokenizer` | `chunker` with `paragraph`, `sentence`, `line`, `word`, `character`; or `recursive` |
| `maxTokens` (XML and YAML), `maxSegmentSize` (Java) | `maxSegmentSize` |
| `maxOverlap` | `maxOverlap` |
| `tokenizerType` `OPEN_AI` or `AZURE` with `modelName` | `tokenCountEstimator` `open-ai` or `azure-open-ai` with `modelName` |
| `tokenizerType` `QWEN` with an API key | `tokenCountEstimator` `#name` of a `QwenTokenCountEstimator` bean |
| a `String[]` body | a `List<String>` body (the Split EIP splits both) |
| the dependency `camel-langchain4j-tokenizer` | the dependency `camel-langchain4j-chunker` |

The segments are not the same: the Tokenizer EIP gives one segment per part (one per paragraph, line, sentence, word or character) and ignores `maxSegmentSize`, `maxOverlap` and `modelName`, while the chunker packs the parts into segments of at most `maxSegmentSize`, with an overlap of at most `maxOverlap`. A blank text gives an empty `List`.

The Tokenizer EIP never counts tokens, so its Qwen tokenizer never calls DashScope. The chunker does count them: with a Qwen estimator bean, it sends the text to Alibaba Cloud DashScope (see [Sizes in tokens](#_sizes_in_tokens)).

## Dependencies

Maven users need to add the following dependency, and the dependency of the parser or of the token count estimator they use, if any:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-chunker</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

See [LangChain4j Chunker](../others/langchain4j-chunker.md) for the versions of the LangChain4j dependencies.

## Options

The Chunk eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **splitter** | **Required** The document splitter, which decides where the text is cut: recursive (paragraphs, then lines, sentences, words and characters), paragraph, line, sentence, word or character. |  | DocumentSplitterDefinition |

## Message Body

The message body at each side of the Chunk EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | `text`, `bytes`, `stream`, `file`, `pojo` or `null` | Text, bytes, a stream, a file or a LangChain4j Document. With a parser, the bytes are parsed first; without one, they are read as text. A null body gives an empty List. |
| **EIP output** | `list` (`java.util.List`) | The segments in order: a List of String, or of LangChain4j TextSegment with textSegments. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## See Also

-   [Split EIP](split-eip.md)
    
-   [LangChain4j Chunker](../others/langchain4j-chunker.md)