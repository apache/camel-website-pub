# LangChain4j Tokenizer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

> **Warning**
> **Deprecated:** This langchain4j-tokenizer is deprecated and may be removed in a future release.

**Since Camel 4.8**

> **Warning**
> This module is deprecated: use the [Chunk EIP](../eips/chunker-eip.md) of [camel-langchain4j-chunker](langchain4j-chunker.md) instead. The module now only depends on `camel-langchain4j-chunker`, which contains the implementation of the deprecated [Tokenizer EIP](../eips/tokenizer-eip.md): routes that use the Tokenizer EIP keep working with either dependency. See [Migrating to the Chunk EIP](#_migrating_to_the_chunk_eip).

The LangChain4j tokenizer component provides support to tokenize (chunk) larger blocks of texts into text segments that can be used when interacting with LLMs. Tokenization is particularly helpful when used with [vector databases](https://en.wikipedia.org/wiki/Vector_database) to provide better and more contextual search results for [retrieval-augmented generation (RAG)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation).

This component uses the [LangChain4j document splitter](https://docs.langchain4j.dev/tutorials/rag/#document-splitter) to handle chunking.

Maven users will need to add the following dependency to their `pom.xml` for this component:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-tokenizer</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## Usage

### Chunking DSL

The tokenization process is done in route, using a DSL that handles the parameters of the tokenization:

**Java**

```java
from("direct:start")
    .tokenize(tokenizer()
            .byParagraph()
                .maxSegmentSize(1024)
                .maxOverlap(10)
                .using(LangChain4jTokenizerDefinition.TokenizerType.OPEN_AI)
                .end())
    .split().body()
    .to("mock:result");
```

The tokenization creates a composite message (i.e.: an array of Strings). This composite message, then can be split using the [Split EIP](../eips/split-eip.md) so that each text segment is separately to an endpoint. Alternatively, the contents of the composite message may be passed through a processor so that invalid data is filtered.

### Supported Splitters

The following type of splitters is supported:

-   By paragraph: using the DSL `tokenizer().byParagraph()`
    
-   By sentence: using the DSL `tokenizer().bySentence()`
    
-   By word: using the DSL `tokenizer().byWord()`
    
-   By line: using the DSL `tokenizer().byLine()`
    
-   By character: using the DSL `tokenizer().byCharacter()`
    

### Supported Tokenizers

The following tokenizers are supported:

-   OpenAI: using `LangChain4jTokenizerDefinition.TokenizerType.OPEN_AI`
    
-   Azure: using `LangChain4jTokenizerDefinition.TokenizerType.AZURE`
    
-   Qwen: using `LangChain4jTokenizerDefinition.TokenizerType.QWEN`
    

The application must provide the specific implementation of the tokenizer from LangChain4j. At this moment, they are:

**Open AI**

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <version>${langchain4j-version}</version>
</dependency>
```

**Azure**

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-azure-open-ai</artifactId>
    <version>${langchain4j-version}</version>
</dependency>
```

**Qwen**

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-community-dashscope</artifactId>
    <version>${langchain4j-beta-version}</version>
</dependency>
```

Starting with Camel 4.12, the code defaults to using segment sizes for determining the maximum number of data to tokenize. To actually tokenize by tokens, you must inform the underlying model used instead. For instance:

**Java**

```java
from("direct:start")
    .tokenize(tokenizer()
            .byParagraph()
                .maxTokens(1024, "gpt-4o-mini")
                .maxOverlap(10)
                .using(LangChain4jTokenizerDefinition.TokenizerType.OPEN_AI)
                .end())
    .split().body()
    .to("mock:result");
```

## Migrating to the Chunk EIP

Replace the dependency `camel-langchain4j-tokenizer` with `camel-langchain4j-chunker`, and the Tokenizer EIP with the [Chunk EIP](../eips/chunker-eip.md):

**Java**

```java
from("direct:start")
    .chunk(chunker()
            .paragraph()
                .maxSegmentSize(1024)
                .maxOverlap(10)
                .tokenCountEstimator("open-ai")
                .modelName("gpt-4o-mini")
                .end())
    .split().body()
    .to("mock:result");
```

The Chunk EIP gives a `List` instead of an array, packs the parts of the text into segments of at most `maxSegmentSize`, and needs a bean for Qwen. Unlike the Tokenizer EIP, which never counts tokens, the Chunk EIP uses the token count estimator: a Qwen estimator then sends the text to Alibaba Cloud DashScope. See the migration table of the [Chunk EIP](../eips/chunker-eip.md#_migrating_from_the_tokenizer_eip).