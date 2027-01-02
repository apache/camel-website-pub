# LangChain4j Content Retriever

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

**Since Camel 4.24**

With `CamelContentRetriever`, a model that you use with the Java API of [LangChain4j](https://github.com/langchain4j/langchain4j) gets its facts from a Camel route: from a database, a REST API, a queue, or anything else that Camel can reach. This is [retrieval-augmented generation](https://docs.langchain4j.dev/tutorials/rag) (RAG).

> **Tip**
> When the question comes from a Camel route, you do not need this class. See [RAG with LangChain4j Chat](../langchain4j-chat-component.md#_retrieval_augmented_generation_rag).

Add this dependency to your project:

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-core</artifactId>
    <version>x.x.x</version>
    <!-- use the same version as your Camel core version -->
</dependency>
```

## Example

This shop assistant answers questions about the orders of a customer. Before LangChain4j asks the model, it calls the route `direct:orders`, and adds the rows to the question:

ShopRoute.java

```java
public class ShopRoute extends RouteBuilder {

    interface Shop {
        @SystemMessage("Answer in one sentence, only from the given orders.")
        String ask(@UserMessage String question, InvocationParameters params);
    }

    @Override
    public void configure() throws Exception {
        ChatModel model = OllamaChatModel.builder()
            .baseUrl("http://localhost:11434").modelName("qwen3").build();

        CamelContentRetriever orders
            = new CamelContentRetriever(getContext(), "orders", "direct:orders")
                .setMaxResults(5);
        getContext().addService(orders);

        Shop shop = AiServices.builder(Shop.class)
            .chatModel(model).contentRetriever(orders).build();

        from("direct:ask")
            .process(e -> e.getMessage().setBody(shop.ask(
                e.getMessage().getBody(String.class),
                InvocationParameters.from("customerId",
                    e.getMessage().getHeader("customerId")))));

        from("direct:orders")
            .setProperty("customer",
                simple("${exchangeProperty.CamelLangChain4jRetrieverParams[customerId]}"))
            .to("sql:select id, product, status from orders"
                + " where customer = :#${exchangeProperty.customer}");
    }
}
```

-   Also add `dev.langchain4j:langchain4j` for `AiServices`, the module of the model, here `dev.langchain4j:langchain4j-ollama`, and `camel-sql`
    
-   `CamelContentRetriever` is in the package `org.apache.camel.component.langchain4j.core.rag`
    
-   `orders` is the name of the source, for the log and for the answer. `direct:orders` can be any endpoint
    
-   **Always add the retriever with `addService`**, after you have set its options. Then Camel stops it together with the application
    
-   `InvocationParameters` carry who asks. The model does not see them, and cannot change them
    

## What the Route Receives

The body is the query as text. These exchange properties say more:

 
| Exchange property | Value |
| --- | --- |
| `CamelLangChain4jRetrieverParams` | The `InvocationParameters` of the call, as a `Map`. **Only use these to find out who asks** |
| `CamelLangChain4jRetrieverUserMessage` | What the user wrote. The body can be different, as LangChain4j can let a model write a better query first |
| `CamelLangChain4jRetrieverMemoryId` | The ID of the conversation |

A property is missing when there is no such value. The text of the user is also missing when the message has a picture.

## What the Route Returns

Each element of the body is one text for the model:

 
| Body | What the model gets |
| --- | --- |
| `String` | The text |
| `Map`, such as a row of a database | One line for each entry: `status: shipped` |
| `EmbeddingMatch` | The text that was found. This is what a search with [LangChain4j Embedding Store](../langchain4j-embeddingstore-component.md) gives |
| `TextSegment` or `Content` | The text. Its metadata is kept |
| Another object | Its text from a Camel type converter, or else `toString()`, such as `Order@1b2c3d`. So use `marshal` first, for example to JSON |
| `null` or an empty list | Nothing |

-   A `List`, an array, an `Iterator` and a `Stream` have many elements. Empty texts are left out
    
-   The body is read after the route has ended. A result that the route closes at its end, such as `outputType=StreamList` of SQL, gives nothing. Use `SelectList`
    
-   A header `langchain4j.metadata.author` becomes the metadata `author` of each text. Remove such headers when they come from another system that you do not trust
    

## When the Route Is Slow or Fails

```java
new CamelContentRetriever(getContext(), "orders", "direct:orders")
    .setTimeout(Duration.ofSeconds(5))
    .setOnError(OnError.EMPTY)
    .setMaxResults(5);
```

  
| Option | Default | What it does |
| --- | --- | --- |
| `timeout` | 30 seconds | How long to wait for the route. `null` waits without an end, so do not use it |
| `onError` | `FAIL` | `FAIL` throws the exception to the caller. With `EMPTY`, the model answers without this source, and Camel logs a warning |
| `maxResults` | no limit | How many texts go to the model |
| `maxChars` | no limit | How many characters go to the model, for all texts together |
| `concurrency` | 2 | How many calls of the route run at the same time |
| `queueCapacity` | 64 | How many more calls can wait. Others fail at once, as `onError` says |
| `documentIdKey` |  | Where the ID of the document is. See [below](#_metadata_keys) |

-   **Set `maxResults` or `maxChars`.** You pay for each word that goes to the model
    
-   After the `timeout`, a route that is already running goes on until its end. So also set a timeout in the route, such as `responseTimeout` for HTTP
    
-   With `EMPTY`, the model does not know that something is missing, and can make up an answer
    

### Count the Failures

`getRetrievalCount()` and `getFailureCount()` tell how often the retriever was called, and how often it failed. `getFailureCount(RetrievalFailure.TIMEOUT)` has the number for one reason. The others are `REJECTED` (too many calls), `STOPPED`, `ROUTE_FAILURE` and `CONVERSION`.

With `camel-management`, the numbers are in JMX too. For a retriever that you add after the start, also set the system property `org.apache.camel.jmx.registerAlways=true`.

## Show Where an Answer Comes From

Each text has metadata with its source. The model only sees the keys that you name in the `RetrievalAugmentor`:

```java
RetrievalAugmentor augmentor = DefaultRetrievalAugmentor.builder()
    .contentRetriever(orders.setDocumentIdKey("id"))
    .contentInjector(DefaultContentInjector.builder()
        .metadataKeysToInclude(List.of(
            "camel_retrieval_source", "camel_retrieval_document_id"))
        .build())
    .build();

Shop shop = AiServices.builder(Shop.class)
    .chatModel(model)
    .retrievalAugmentor(augmentor)
    .build();
```

 
| Key | Value |
| --- | --- |
| `camel_retrieval_source` | The name of the source, such as `orders` |
| `camel_retrieval_document_id` | The ID of the document: the value with the name in `documentIdKey`, here the column `id`. Without this option, the ID from LangChain4j Ingest |
| `camel_ingest_document_id`, `camel_ingest_pipeline`, `camel_ingest_content_type` | What [LangChain4j Ingest](../langchain4j-ingest-component.md) stored with the text |

-   Headers cannot set these keys, so another system cannot fake them
    
-   For a picture that LangChain4j Ingest stored, the text is only the ID of the file. Replace it in the route by a description, or leave it out
    

## Several Sources

With more than one source, the model can choose the right one from its description:

```java
RetrievalAugmentor augmentor = DefaultRetrievalAugmentor.builder()
    .queryRouter(LanguageModelQueryRouter.builder()
        .chatModel(model)
        .retrieverToDescription(Map.of(
            orders, "The orders of the customer",
            articles, "Articles about delivery and refunds"))
        .build())
    .build();
```

This is one more call of the model for each question. To always ask all sources, use `new DefaultQueryRouter(orders, articles)`.

## Security

-   Limit each query to the user who asks, with `CamelLangChain4jRetrieverParams`. Never take the user from the body
    
-   The body is text from a user or from a model. Only use it as a parameter, and never as a part of an SQL statement, an LDAP filter or a path
    
-   Give the route a login that can only read
    
-   A text that the route finds can have instructions for the model. So be careful with texts that others can write