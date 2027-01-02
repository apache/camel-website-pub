# OpenAI - Decisions

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to OpenAI Component](../openai-component.md)

Ask questions about a text or an image, and get a probability or a choice for each in place of a text. For example: is this message urgent?

## Example

The body is a `DecisionCreateParams` of the OpenAI library, and afterwards it is a `Decision`:

_Java-only: the request is an object of the OpenAI library_

```java
from("direct:message")
    .process(e -> e.getMessage().setBody(DecisionCreateParams.builder()
        .model("gpt-6-luna")
        .input(e.getMessage().getBody(String.class))
        .addQuestion(DecisionCreateParams.Question.Predicate.builder()
            .name("urgent")
            .instructions("Does this message need an answer today?")
            .build())
        .build()))
    .to("openai:decisions")
    .process(e -> {
        Decision decision = e.getMessage().getBody(Decision.class);
        double urgent = decision.answers().get(0).asPredicate().probability();
        e.getMessage().setHeader("urgent", urgent > 0.8);
    })
    .to("direct:sort");
```

You get a probability, and decide yourself which value is high enough.

> **Tip**
> To do this in XML and YAML, and without the classes of OpenAI, use the [Semantic](../languages/semantic-language.md) language with [camel-semantic-openai](semantic-openai.md).

See the [Decisions guide](https://developers.openai.com/api/docs/guides/decisions) of OpenAI for what you can ask.

## Limits

-   The model is the one in the request. The option `model` is not used.
    
-   A request has 1 to 200 questions, and at most 128 images.
    
-   The input is text, or messages of the user with text and images. An image must be in the request as a data URL (PNG, JPEG, GIF or WebP). The address of an image does not work.
    
-   Tools and MCP servers are not used.
    

## When Something Goes Wrong

An error never turns into a decision. You get one of these exceptions, from the package `org.apache.camel.component.openai`:

 
| Exception | Why |
| --- | --- |
| `OpenAIDecisionRefusalException` | The model does not want to answer |
| `OpenAIDecisionResponseException` | The answer does not fit the questions. Camel checks all answers before you get them |
| `OpenAIDecisionServiceException` | The call itself failed, for example with HTTP 429, or there is no connection |