# LangChain4j Chunker

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 4.25**

This module provides the [Chunk EIP](../eips/chunker-eip.md), which chunks a text, or a document such as a PDF or a Word file, into segments of bounded size for embedding and [retrieval-augmented generation (RAG)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation), with the [document splitters](https://docs.langchain4j.dev/tutorials/rag/#document-splitter) and [document parsers](https://docs.langchain4j.dev/tutorials/rag/#document-parser) of LangChain4j.

For the options and the behaviour, see the [Chunk EIP](../eips/chunker-eip.md) documentation.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-chunker</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## Usage

### From files to segments

A route that reads the PDF files of a folder and stores their segments with the [LangChain4j Ingest](../langchain4j-ingest-component.md) component, which takes the `List<TextSegment>` of a document as it is, with no processor. The chunker needs no bean; the LangChain4j Ingest component needs an `EmbeddingModel` and an `EmbeddingStore` bean (see its page):

**YAML**

```yaml
- route:
    from:
      uri: file:/var/data/manuals
      parameters:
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

**Java**

```java
from("file:/var/data/manuals?include=.*\\.pdf")
    .chunk(chunker().recursive().maxSegmentSize(1000).maxOverlap(200)
            .parser("apache-pdfbox").textSegments().end())
    .to("langchain4j-ingest:manuals?documentIdHeader=CamelFileName");
```

**XML**

```xml
<route>
    <from uri="file:/var/data/manuals?include=.*\.pdf"/>
    <chunker>
        <recursive maxSegmentSize="1000" maxOverlap="200" parser="apache-pdfbox" textSegments="true"/>
    </chunker>
    <to uri="langchain4j-ingest:manuals?documentIdHeader=CamelFileName"/>
</route>
```

The same route reads the objects of an AWS S3 bucket with `from("aws2-s3:manuals")`, using the `CamelAwsS3Key` header as the document id, or the files of an FTP, SFTP or SMB server.

### LangChain4j dependencies

The chunker depends on the core `dev.langchain4j:langchain4j` module only. The application adds the module of the parser and of the token count estimator it uses, if any:

 
| Option | Maven dependency |
| --- | --- |
| `parser` `apache-pdfbox` | `dev.langchain4j:langchain4j-document-parser-apache-pdfbox` |
| `parser` `apache-poi` | `dev.langchain4j:langchain4j-document-parser-apache-poi` |
| `parser` `apache-tika` | `dev.langchain4j:langchain4j-document-parser-apache-tika` |
| `tokenCountEstimator` `open-ai` | `dev.langchain4j:langchain4j-open-ai` |
| `tokenCountEstimator` `azure-open-ai` | `dev.langchain4j:langchain4j-azure-open-ai` |
| `tokenCountEstimator` `#name` of a `QwenTokenCountEstimator` | `dev.langchain4j:langchain4j-community-dashscope` |

Use the LangChain4j version of your Camel release. The document parsers are released with a `-beta` version suffix: importing the LangChain4j BOM gives the right version of each module. The BOM does not manage `langchain4j-community-dashscope`, which the LangChain4j community project releases: give its version, the one of the LangChain4j community modules of your Camel release, explicitly.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>dev.langchain4j</groupId>
            <artifactId>langchain4j-bom</artifactId>
            <version>${langchain4j-version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>dev.langchain4j</groupId>
        <artifactId>langchain4j-document-parser-apache-pdfbox</artifactId>
    </dependency>
</dependencies>
```

> **Warning**
> The Apache Tika parser of LangChain4j uses Apache Tika 3, while the [Tika](../tika-component.md) component of Camel uses Apache Tika 4: the two cannot be on the same class path. To parse documents with Tika in a route that uses camel-tika, convert the document to text with the Tika component and chunk the text, without a `parser`.
>
> The Apache POI parser and the Apache Tika parser change JVM-wide settings of Apache POI. See the Javadoc of `ApachePoiDocumentParser` and parse documents from untrusted sources in a separate process.

### Migrating from camel-langchain4j-tokenizer

The [LangChain4j Tokenizer](langchain4j-tokenizer.md) module and the [Tokenizer EIP](../eips/tokenizer-eip.md) are deprecated. The implementation of the Tokenizer EIP moved to this module, under the same class names, so a route that uses the Tokenizer EIP keeps working with this dependency instead of camel-langchain4j-tokenizer. Use the same Camel version for both modules when you have both.

To migrate the routes to the Chunk EIP, see [Migrating from the Tokenizer EIP](../eips/chunker-eip.md#_migrating_from_the_tokenizer_eip).