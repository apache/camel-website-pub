# LangChain4j Tokenizer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

> **Warning**
> **Deprecated:** This langchain4j-tokenizer is deprecated and may be removed in a future release.

**Since Camel 4.8**

> **Warning**
> This module is deprecated. Use [camel-langchain4j-chunker](langchain4j-chunker.md) with the [Chunk EIP](../eips/chunker-eip.md).

The [Tokenizer EIP](../eips/tokenizer-eip.md) cuts a long text into pieces for a vector database. Its code is now in `camel-langchain4j-chunker`, and this module only depends on that one.

Add this dependency to your project:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-tokenizer</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## Move to the Chunk EIP

First replace the dependency with `camel-langchain4j-chunker`. Your routes work as before. Then change them one by one:

**Before**

```java
from("direct:start")
    .tokenize(tokenizer().byParagraph()
        .maxSegmentSize(1024)
        .maxOverlap(10)
        .using(LangChain4jTokenizerDefinition.TokenizerType.OPEN_AI)
        .end())
    .split().body()
        .log("${body}");
```

**After**

```java
from("direct:start")
    .chunk(chunker().paragraph()
        .maxSegmentSize(1024)
        .maxOverlap(10)
        .end())
    .split().body()
        .log("${body}");
```

-   The result is a `List` and no longer an array. `split` works with both
    
-   **The pieces are different.** The Tokenizer EIP makes one piece of each paragraph, and ignores the sizes. The Chunk EIP puts short paragraphs together, and cuts long ones, up to `maxSegmentSize`
    
-   To count tokens and not characters, set `tokenCountEstimator` and `modelName`
    

See [Migrating from the Tokenizer EIP](../eips/chunker-eip.md#_migrating_from_the_tokenizer_eip) for all options, and for XML and YAML.