# LangChain4j Chunker

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 4.25**

This module contains the [Chunk EIP](../eips/chunker-eip.md), which cuts a text, a PDF or an Office file into pieces (_segments_) for a vector database. It uses the [document splitters](https://docs.langchain4j.dev/tutorials/rag/#document-splitter) and the [document parsers](https://docs.langchain4j.dev/tutorials/rag/#document-parser) of LangChain4j.

Here you find the dependencies. See the [Chunk EIP](../eips/chunker-eip.md) for all the ways to cut, and their options.

Add this dependency to your project:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-chunker</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## Example

This route reads PDF files, cuts them, and stores the segments with [LangChain4j Ingest](../langchain4j-ingest-component.md). That page shows how to set up the model and the database:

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

The same works for other sources, such as S3 or SFTP. Only the header with the [ID of the document](../langchain4j-ingest-component.md#_the_id_of_a_document) is different.

## Dependencies for Parsers and Tokens

To cut a text by its characters, you need nothing else. To read files, or to count tokens, add one of these:

 
| What for | Artifact, with the group `dev.langchain4j` |
| --- | --- |
| PDF: `parser=apache-pdfbox` | `langchain4j-document-parser-apache-pdfbox` |
| Word, Excel, PowerPoint: `parser=apache-poi` | `langchain4j-document-parser-apache-poi` |
| Many kinds of files: `parser=apache-tika` | `langchain4j-document-parser-apache-tika` |
| Count tokens for OpenAI: `tokenCountEstimator=open-ai` | `langchain4j-open-ai` |
| Count tokens for Azure: `tokenCountEstimator=azure-open-ai` | `langchain4j-azure-open-ai` |
| Count tokens for Qwen: a `QwenTokenCountEstimator` bean | `langchain4j-community-dashscope` |

The parsers have a version with `-beta`. With the BOM of LangChain4j, you do not have to look for it. Take the version that your Camel release uses:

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

The BOM does not have `langchain4j-community-dashscope`, so give this one its version.

-   **`apache-tika` does not work together with the [Tika](../tika-component.md) component**, as they use different versions of Tika. When you need both, let the component turn the file into text, and chunk the text without a `parser`
    
-   `apache-poi` and `apache-tika` change settings of Apache POI for the whole application. Read files from people that you do not trust in an application of its own
    

## Move from the Tokenizer

The module [camel-langchain4j-tokenizer](langchain4j-tokenizer.md) and the [Tokenizer EIP](../eips/tokenizer-eip.md) are deprecated. Replace the dependency with this one, and your routes work as before. Then change them to the Chunk EIP: see [Migrating from the Tokenizer EIP](../eips/chunker-eip.md#_migrating_from_the_tokenizer_eip).