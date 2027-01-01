# Specialized tokenizer for AI applications

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

> **Warning**
> **Deprecated:** This tokenizer is deprecated and may be removed in a future release.

> **Warning**
> The Tokenizer EIP is deprecated: use the [Chunk EIP](chunker-eip.md) instead, which packs the parts of the text into segments of at most `maxSegmentSize`, with an overlap, and can parse documents such as PDF files. See [Migrating from the Tokenizer EIP](chunker-eip.md#_migrating_from_the_tokenizer_eip).

The Tokenizer EIP provides support to tokenize (chunk) larger blocks of text into text segments that can be used when interacting with LLMs. Tokenization is particularly helpful when used with [vector databases](https://en.wikipedia.org/wiki/Vector_database) to provide better and more contextual search results for [retrieval-augmented generation (RAG)](https://en.wikipedia.org/wiki/Retrieval-augmented_generation).

This EIP uses the [LangChain4j document splitter](https://docs.langchain4j.dev/tutorials/rag/#document-splitter) to handle chunking.

## Example

The tokenization creates a composite message (an array of Strings). This composite message can be split using the [Split EIP](split-eip.md) so that each text segment is sent separately to an endpoint.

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

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <tokenizer>
        <langChain4jParagraphTokenizer maxTokens="1024" maxOverlap="10" tokenizerType="OPEN_AI"/>
    </tokenizer>
    <split>
        <simple>${body}</simple>
        <to uri="mock:result"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - tokenizer:
            langChain4jParagraphTokenizer:
              maxTokens: 1024
              maxOverlap: 10
              tokenizerType: OPEN_AI
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: mock:result
```

The route above, drawn by Camel:

![Diagram: from direct:start to the tokenizer, and then a split with mock:result in it](_images/eip/route-tokenizer.png)

### Tokenize by tokens

Starting with Camel 4.12, the code defaults to using segment sizes for determining the maximum amount of data to tokenize. To tokenize by tokens, you must specify the underlying model:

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

**XML**

```xml
<route>
    <from uri="direct:start"/>
    <tokenizer>
        <langChain4jParagraphTokenizer maxTokens="1024" modelName="gpt-4o-mini" maxOverlap="10" tokenizerType="OPEN_AI"/>
    </tokenizer>
    <split>
        <simple>${body}</simple>
        <to uri="mock:result"/>
    </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - tokenizer:
            langChain4jParagraphTokenizer:
              maxTokens: 1024
              modelName: gpt-4o-mini
              maxOverlap: 10
              tokenizerType: OPEN_AI
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - to:
                  uri: mock:result
```

## Supported Splitters

The following type of splitters is supported:

-   By paragraph: using the DSL `tokenizer().byParagraph()`
    
-   By sentence: using the DSL `tokenizer().bySentence()`
    
-   By word: using the DSL `tokenizer().byWord()`
    
-   By line: using the DSL `tokenizer().byLine()`
    
-   By character: using the DSL `tokenizer().byCharacter()`
    

## Supported Tokenizers

The following tokenizers are supported:

-   OpenAI: using `LangChain4jTokenizerDefinition.TokenizerType.OPEN_AI`
    
-   Azure: using `LangChain4jTokenizerDefinition.TokenizerType.AZURE`
    
-   Qwen: using `LangChain4jTokenizerDefinition.TokenizerType.QWEN`
    

## Dependencies

Maven users will need to add the following dependency (or the deprecated `camel-langchain4j-tokenizer`, which only depends on it):

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-chunker</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

The application must also provide the specific tokenizer implementation from LangChain4j:

-   OpenAI: `dev.langchain4j:langchain4j-open-ai`
    
-   Azure: `dev.langchain4j:langchain4j-azure-open-ai`
    
-   Qwen: `dev.langchain4j:langchain4j-community-dashscope`
    

## Options

The Specialized tokenizer for AI applications eip supports the following options which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **note** | The note for this node. |  | String |
| **description** | The description for this node. |  | String |
| **disabled** | Whether to disable this EIP from the route during build time. Once an EIP has been disabled then it cannot be enabled later at runtime. | false | Boolean |
| **tokenizerImplementation** | **Required** The tokenizer implementation to use, such as LangChain4j character, line, paragraph, sentence, or word tokenizers. |  | TokenizerImplementationDefinition |

## Message Body

The message body at each side of the Specialized tokenizer for AI applications EIP: _EIP input_ is the body it needs, _EIP output_ the body after it, and _Steps_ the body its own steps start with.

  
| Side | Body | Description |
| --- | --- | --- |
| **EIP input** | `text` | The text to split into chunks. |
| **EIP output** | `list` (`java.lang.String[]`) | The chunks of the text, as an array. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../../manual/body-types.md).

## See Also

-   [Chunk EIP](chunker-eip.md)
    
-   [Split EIP](split-eip.md)