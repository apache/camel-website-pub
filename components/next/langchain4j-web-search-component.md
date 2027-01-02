# LangChain4j Web Search

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Search the web from a route, with [Tavily](https://tavily.com), Google or another search engine of [LangChain4j](https://github.com/langchain4j/langchain4j). The results are texts, so you can give them to a language model.

-   **Category**: AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.8
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/langchain4j-web-search.md), [Quarkus](../../camel-quarkus/next/reference/extensions/langchain4j-web-search.md) (JVM and native)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-langchain4j-web-search</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-langchain4j-web-search-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-langchain4j-web-search</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-langchain4j-web-search` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (12) | [Component Options](#_generated_component) (13) | [Message Body](#_generated_body)

## Example

A language model does not know what happened after its training. This route searches the web, and lets the model answer from the results:

**Java**

```java
from("direct:ask")
    .enrich("langchain4j-web-search:news?maxResults=3", new LangChain4jRagAggregatorStrategy())
    .to("langchain4j-chat:news")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:ask"/>
  <enrich aggregationStrategy="#class:org.apache.camel.component.langchain4j.chat.rag.LangChain4jRagAggregatorStrategy">
    <constant>langchain4j-web-search:news?maxResults=3</constant>
  </enrich>
  <to uri="langchain4j-chat:news"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:ask
      steps:
        - enrich:
            aggregationStrategy: "#class:org.apache.camel.component.langchain4j.chat.rag.LangChain4jRagAggregatorStrategy"
            expression:
              constant:
                expression: "langchain4j-web-search:news?maxResults=3"
        - to:
            uri: langchain4j-chat:news
        - log:
            message: "${body}"
```

The search engine is a bean. This one is for Tavily:

**Java**

```java
@BindToRegistry("tavily")
public WebSearchEngine tavily() {
    return TavilyWebSearchEngine.builder()
        .apiKey(System.getenv("TAVILY_API_KEY"))
        .build();
}
```

**XML**

```xml
<camel>
  <bean name="tavily" type="dev.langchain4j.web.search.WebSearchEngine"
        scriptLanguage="groovy">
    <script>
      dev.langchain4j.web.search.tavily.TavilyWebSearchEngine.builder()
        .apiKey(System.getenv('TAVILY_API_KEY'))
        .build()
    </script>
  </bean>
</camel>
```

**YAML**

```yaml
- beans:
    - name: tavily
      type: dev.langchain4j.web.search.WebSearchEngine
      scriptLanguage: groovy
      script: |
        dev.langchain4j.web.search.tavily.TavilyWebSearchEngine.builder()
          .apiKey(System.getenv('TAVILY_API_KEY'))
          .build()
```

-   When there is one such bean, Camel finds it. Otherwise, name it with `webSearchEngine=#tavily`
    
-   The XML and YAML files need the dependency `camel-groovy`
    
-   How to set up the model is on the page of [LangChain4j Chat](langchain4j-chat-component.md). `enrich` with the strategy adds the results to the question, as explained [there](langchain4j-chat-component.md#_retrieval_augmented_generation_rag)
    
-   The name after `langchain4j-web-search:` is free, and only tells your endpoints apart
    

> **Caution**
> Anyone can write a web page, also one with instructions for your model. Do not give tools that change something to a model that reads web pages.

## Search Engines

Add the module of the search engine to your project:

  
| Engine | Dependency | Class |
| --- | --- | --- |
| Tavily | `dev.langchain4j:langchain4j-web-search-engine-tavily` | `TavilyWebSearchEngine` |
| Google Custom Search | `dev.langchain4j:langchain4j-web-search-engine-google-custom` | `GoogleCustomWebSearchEngine` |
| SearXNG, on your own server | `dev.langchain4j:langchain4j-community-web-search-engine-searxng` | `SearXNGWebSearchEngine` |

These modules have a version with `-beta`. Use the one that belongs to the LangChain4j version of your Camel release. The community of LangChain4j has [more](https://docs.langchain4j.dev/category/web-search-engines), such as Brave and DuckDuckGo. You can also write your own class that implements `WebSearchEngine`.

## What You Send, and What You Get

The body is the text to search for. Two options say what you get:

 
| Option | Result |
| --- | --- |
| `maxResults=1` (default) | One result |
| `maxResults=3`, or another number | A `List` of results, also when there is only one |
| `resultType=CONTENT` (default) | The text of the page, or the short text when the engine does not give more |
| `resultType=SNIPPET` | The short text that a search engine shows below the title |
| `resultType=LANGCHAIN4J_WEB_SEARCH_ORGANIC_RESULT` | An object with `title`, `url`, `snippet`, `content` and `metadata` |

-   Nothing found gives no body (`null`), and no error
    
-   Tavily gives the text of the whole page only when its builder has `includeRawContent(true)`. Google never does
    
-   A whole page can be long, and the model wants money for each word. Start with `SNIPPET`
    

This route shows where the results come from:

**Java**

```java
from("direct:links")
    .to("langchain4j-web-search:links?maxResults=5"
        + "&resultType=LANGCHAIN4J_WEB_SEARCH_ORGANIC_RESULT")
    .split(body())
        .log("${body.title}: ${body.url}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:links"/>
  <to uri="langchain4j-web-search:links?maxResults=5&amp;
           resultType=LANGCHAIN4J_WEB_SEARCH_ORGANIC_RESULT"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.title}: ${body.url}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:links
      steps:
        - to:
            uri: langchain4j-web-search:links
            parameters:
              maxResults: 5
              resultType: LANGCHAIN4J_WEB_SEARCH_ORGANIC_RESULT
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.title}: ${body.url}"
```

## Limit the Search

The options `language`, `geoLocation`, `startPage`, `startIndex`, `safeSearch` and `additionalParams` go to the search engine as they are. Each engine only uses some of them: see its page in the [documentation of LangChain4j](https://docs.langchain4j.dev/category/web-search-engines).

For a search that is always the same, you can also make a `WebSearchRequest` bean, and name it with `webSearchRequest=#dailySearch`. The component then ignores the body and the other options for the search:

_Java-only: bean for a fixed search_

```java
@BindToRegistry("dailySearch")
public WebSearchRequest dailySearch() {
    return WebSearchRequest.builder()
        .searchTerms("Apache Camel release")
        .maxResults(5)
        .build();
}
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The LangChain4j Web Search endpoint is configured using URI syntax:

```
langchain4j-web-search:searchId
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **searchId** (producer) | **Required** A name that identifies the endpoint. The producer does not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **additionalParams** (producer) | More parameters for the search engine, as a Map of names to values, such as the parameters of the search API that no option covers. Which names are used depends on the engine, and the Tavily engine ignores them. |  | Map |
| **geoLocation** (producer) | The geographic location of the search results, such as a country code, in the format that the search engine expects. The Tavily engine ignores it. |  | String |
| **language** (producer) | The language of the search results, in the format that the search engine expects. The Tavily engine ignores it. |  | String |
| **maxResults** (producer) | The number of results that the producer asks the search engine for. With 1 the body is a single result, otherwise a List. An engine can return fewer results and can have its own maximum. | 1 | Integer |
| **resultType** (producer) | 
What the producer returns for each result: CONTENT its content as a String, or its snippet when the result has no content (as some engines give none), SNIPPET its snippet, or LANGCHAIN4J\_WEB\_SEARCH\_ORGANIC\_RESULT the dev.langchain4j.web.search.WebSearchOrganicResult. The body is a single value when the request asks for one result, otherwise a List, and null when there is no result.

Enum values:

-   LANGCHAIN4J\_WEB\_SEARCH\_ORGANIC\_RESULT
    
-   CONTENT
    
-   SNIPPET
    





 | CONTENT | LangChain4jWebSearchResultType |
| **safeSearch** (producer) | Whether the search engine filters explicit content out of the results. If not set, LangChain4j uses true. The Tavily engine ignores it. |  | Boolean |
| **startIndex** (producer) | The index of the first search result to return, in the numbering that the search engine uses. The Tavily engine ignores it. |  | Integer |
| **startPage** (producer) | The page number of the search results to return. If not set, LangChain4j uses 1. The Tavily engine ignores it. |  | Integer |
| **webSearchEngine** (producer) | **Autowired** The dev.langchain4j.web.search.WebSearchEngine that runs the search, for example a TavilyWebSearchEngine or a GoogleCustomWebSearchEngine of the LangChain4j web search engine modules. It can be set on the endpoint or on the component. If neither sets it, the single instance in the registry is used, and the producer fails to start when there is none. |  | WebSearchEngine |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **webSearchRequest** (advanced) | A dev.langchain4j.web.search.WebSearchRequest that the producer sends as it is. When set, the producer does not read the message body and does not use the other search options, and only a maxResults of 1 in this request gives a single result instead of a List. |  | WebSearchRequest |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.langchain4j-web-search.`

All 13 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **additionalParams** (producer) | More parameters for the search engine, as a Map of names to values, such as the parameters of the search API that no option covers. Which names are used depends on the engine, and the Tavily engine ignores them. |  | Map |
| **configuration** (producer) | The configuration that each endpoint starts from. Options set on the endpoint override it. |  | LangChain4jWebSearchConfiguration |
| **geoLocation** (producer) | The geographic location of the search results, such as a country code, in the format that the search engine expects. The Tavily engine ignores it. |  | String |
| **language** (producer) | The language of the search results, in the format that the search engine expects. The Tavily engine ignores it. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxResults** (producer) | The number of results that the producer asks the search engine for. With 1 the body is a single result, otherwise a List. An engine can return fewer results and can have its own maximum. | 1 | Integer |
| **resultType** (producer) | 
What the producer returns for each result: CONTENT its content as a String, or its snippet when the result has no content (as some engines give none), SNIPPET its snippet, or LANGCHAIN4J\_WEB\_SEARCH\_ORGANIC\_RESULT the dev.langchain4j.web.search.WebSearchOrganicResult. The body is a single value when the request asks for one result, otherwise a List, and null when there is no result.

Enum values:

-   LANGCHAIN4J\_WEB\_SEARCH\_ORGANIC\_RESULT
    
-   CONTENT
    
-   SNIPPET
    





 | CONTENT | LangChain4jWebSearchResultType |
| **safeSearch** (producer) | Whether the search engine filters explicit content out of the results. If not set, LangChain4j uses true. The Tavily engine ignores it. |  | Boolean |
| **startIndex** (producer) | The index of the first search result to return, in the numbering that the search engine uses. The Tavily engine ignores it. |  | Integer |
| **startPage** (producer) | The page number of the search results to return. If not set, LangChain4j uses 1. The Tavily engine ignores it. |  | Integer |
| **webSearchEngine** (producer) | **Autowired** The dev.langchain4j.web.search.WebSearchEngine that runs the search, for example a TavilyWebSearchEngine or a GoogleCustomWebSearchEngine of the LangChain4j web search engine modules. It can be set on the endpoint or on the component. If neither sets it, the single instance in the registry is used, and the producer fails to start when there is none. |  | WebSearchEngine |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **webSearchRequest** (advanced) | A dev.langchain4j.web.search.WebSearchRequest that the producer sends as it is. When set, the producer does not read the message body and does not use the other search options, and only a maxResults of 1 in this request gives a single result instead of a List. |  | WebSearchRequest |

## Message Body

The message body at each side of the LangChain4j Web Search component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The search terms as text; another body is converted to text, so a Map or a POJO is searched as its toString(), and no body fails. With webSearchRequest the body is not read. |
| **Producer output** | `text` or `null` | The content of the first result as text (its snippet with resultType SNIPPET, the WebSearchOrganicResult with LANGCHAIN4J\_WEB\_SEARCH\_ORGANIC\_RESULT), or null when there is no result. A result without content gives its snippet. With maxResults above 1 it is a List of them, which can hold nulls.
-   With `resultType=LANGCHAIN4J_WEB_SEARCH_ORGANIC_RESULT`: `pojo` or `null`
    

Not known when `maxResults` or `webSearchRequest` is set.

 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).