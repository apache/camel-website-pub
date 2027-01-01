# IBM Watson Language

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

> **Warning**
> **Deprecated:** This ibm-watson-language is deprecated and may be removed in a future release.

The IBM Watson Language component provides natural language understanding capabilities using [IBM Watson Natural Language Understanding](https://www.ibm.com/cloud/watson-natural-language-understanding).

Prerequisites

You must have a valid IBM Cloud account and have provisioned a Watson Natural Language Understanding service instance.

-   **Category**: AI, Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, deprecated, since Camel 4.16
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ibm-watson-language.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ibm-watson-language.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ibm-watson-language</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ibm-watson-language-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ibm-watson-language</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ibm-watson-language` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
ibm-watson-language:label[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (11) | [Component Options](#_generated_component) (14) | [Message Headers](#_generated_headers) (12) | [Message Body](#_generated_body)

Where `label` is a logical name for the endpoint.

Required IBM Watson Language component options

You must provide the `apiKey` for authentication and optionally the `serviceUrl` for your Watson service instance.

## Usage

### IBM Watson Natural Language Understanding

This component integrates with IBM Watson Natural Language Understanding service to analyze text and extract metadata like sentiment, entities, keywords, concepts, categories, and emotions.

### Authentication

IBM Watson services use IBM Cloud IAM (Identity and Access Management) for authentication. You need to provide:

-   `apiKey`: Your IBM Cloud API key
    
-   `serviceUrl`: The endpoint URL for your Watson service instance (optional, defaults to the public endpoint)
    

You can find your service credentials in the IBM Cloud console.

### Operations

1.  `analyzeText` - Analyze text content provided in the message body or header
    
2.  `analyzeUrl` - Analyze content from a URL
    

### Analysis Features

You can enable/disable various analysis features:

-   `analyzeSentiment` - Detect positive, negative, or neutral sentiment (default: true)
    
-   `analyzeEntities` - Extract people, companies, organizations, cities, etc. (default: true)
    
-   `analyzeKeywords` - Extract important keywords (default: true)
    
-   `analyzeEmotion` - Detect emotions like joy, anger, sadness (default: false)
    
-   `analyzeConcepts` - Identify high-level concepts (default: false)
    
-   `analyzeCategories` - Classify content into categories (default: false)
    

## Examples

### Sentiment Analysis Example

Analyze sentiment of text:

**Java**

```java
from("direct:sentiment")
    .setBody(constant("I love this product! It's amazing!"))
    .to("ibm-watson-language:default?apiKey=RAW(yourApiKey)&operation=analyzeText&analyzeSentiment=true&analyzeEntities=false&analyzeKeywords=false")
    .process(exchange -> {
        AnalysisResults results = exchange.getIn().getBody(AnalysisResults.class);
        String sentiment = results.getSentiment().getDocument().getLabel();
        Double score = results.getSentiment().getDocument().getScore();
        // Or use convenience headers:
        String sentimentLabel = exchange.getIn().getHeader("CamelIBMWatsonLanguageSentimentLabel", String.class);
        Double sentimentScore = exchange.getIn().getHeader("CamelIBMWatsonLanguageSentimentScore", Double.class);
    });
```

**YAML**

```yaml
- route:
    from:
      uri: direct:sentiment
      steps:
        - setBody:
            expression:
              constant:
                expression: "I love this product! It's amazing!"
        - to:
            uri: ibm-watson-language:default
            parameters:
              apiKey: RAW(yourApiKey)
              operation: analyzeText
              analyzeSentiment: true
              analyzeEntities: false
              analyzeKeywords: false
        - log:
            message: "Sentiment: ${header.CamelIBMWatsonLanguageSentimentLabel} (${header.CamelIBMWatsonLanguageSentimentScore})"
```

The full `AnalysisResults` object is returned in the body, containing all requested analyses (sentiment, entities, keywords, etc.). Common values like sentiment score and label are also available as headers for convenience.

### Extract Entities and Keywords

Analyze text to extract entities and keywords:

**Java**

```java
from("direct:analyze")
    .setBody(constant("IBM Watson is an AI platform developed by IBM in Armonk, New York."))
    .to("ibm-watson-language:default?apiKey=RAW(yourApiKey)&operation=analyzeText&analyzeSentiment=false&analyzeEntities=true&analyzeKeywords=true")
    .process(exchange -> {
        AnalysisResults results = exchange.getIn().getBody(AnalysisResults.class);
        results.getEntities().forEach(entity ->
            System.out.println("Entity: " + entity.getText() + " (" + entity.getType() + ")")
        );
        results.getKeywords().forEach(keyword ->
            System.out.println("Keyword: " + keyword.getText() + " (relevance: " + keyword.getRelevance() + ")")
        );
    });
```

**YAML**

```yaml
- route:
    from:
      uri: direct:analyze
      steps:
        - setBody:
            expression:
              constant:
                expression: "IBM Watson is an AI platform developed by IBM in Armonk, New York."
        - to:
            uri: ibm-watson-language:default
            parameters:
              apiKey: RAW(yourApiKey)
              operation: analyzeText
              analyzeSentiment: false
              analyzeEntities: true
              analyzeKeywords: true
        - log:
            message: "Analysis complete: ${body}"
```

### Comprehensive Analysis

Analyze text with multiple features enabled:

**Java**

```java
from("direct:comprehensive")
    .setBody(constant("Apple Inc. announced record profits. The CEO praised the team's innovation."))
    .to("ibm-watson-language:default?apiKey=RAW(yourApiKey)&operation=analyzeText&analyzeSentiment=true&analyzeEntities=true&analyzeKeywords=true&analyzeEmotion=true")
    .process(exchange -> {
        AnalysisResults results = exchange.getIn().getBody(AnalysisResults.class);
        System.out.println("Sentiment: " + results.getSentiment().getDocument().getLabel());
        System.out.println("Entities: " + results.getEntities().size());
        System.out.println("Keywords: " + results.getKeywords().size());
        if (results.getEmotion() != null) {
            System.out.println("Emotions: " + results.getEmotion().getDocument().getEmotion());
        }
    });
```

**YAML**

```yaml
- route:
    from:
      uri: direct:comprehensive
      steps:
        - setBody:
            expression:
              constant:
                expression: "Apple Inc. announced record profits. The CEO praised the team's innovation."
        - to:
            uri: ibm-watson-language:default
            parameters:
              apiKey: RAW(yourApiKey)
              operation: analyzeText
              analyzeSentiment: true
              analyzeEntities: true
              analyzeKeywords: true
              analyzeEmotion: true
```

### Analyze URL

Analyze content from a webpage:

**Java**

```java
from("direct:url")
    .setHeader("CamelIBMWatsonLanguageUrl", constant("https://www.ibm.com/watson"))
    .to("ibm-watson-language:default?apiKey=RAW(yourApiKey)&operation=analyzeUrl&analyzeSentiment=true&analyzeKeywords=true")
    .process(exchange -> {
        AnalysisResults results = exchange.getIn().getBody(AnalysisResults.class);
        System.out.println("Page language: " + results.getLanguage());
        System.out.println("Page sentiment: " + results.getSentiment().getDocument().getLabel());
    });
```

**YAML**

```yaml
- route:
    from:
      uri: direct:url
      steps:
        - setHeader:
            name: CamelIBMWatsonLanguageUrl
            expression:
              constant:
                expression: "https://www.ibm.com/watson"
        - to:
            uri: ibm-watson-language:default
            parameters:
              apiKey: RAW(yourApiKey)
              operation: analyzeUrl
              analyzeSentiment: true
              analyzeKeywords: true
        - log:
            message: "Page sentiment: ${header.CamelIBMWatsonLanguageSentimentLabel}"
```

### Dynamic Feature Selection

Use headers to dynamically enable/disable analysis features:

**Java**

```java
from("direct:dynamic")
    .setBody(constant("This is great news for the company!"))
    .setHeader(WatsonLanguageConstants.ANALYZE_SENTIMENT, constant(true))
    .setHeader(WatsonLanguageConstants.ANALYZE_EMOTION, constant(true))
    .setHeader(WatsonLanguageConstants.ANALYZE_KEYWORDS, constant(false))
    .to("ibm-watson-language:default?apiKey=RAW(yourApiKey)&operation=analyzeText");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:dynamic
      steps:
        - setBody:
            expression:
              constant:
                expression: "This is great news for the company!"
        - setHeader:
            name: CamelIBMWatsonLanguageAnalyzeSentiment
            expression:
              constant:
                expression: true
        - setHeader:
            name: CamelIBMWatsonLanguageAnalyzeEmotion
            expression:
              constant:
                expression: true
        - setHeader:
            name: CamelIBMWatsonLanguageAnalyzeKeywords
            expression:
              constant:
                expression: false
        - to:
            uri: ibm-watson-language:default
            parameters:
              apiKey: RAW(yourApiKey)
              operation: analyzeText
```

### Custom Service URL

If your Watson service is in a specific region, specify the service URL:

**Java**

```java
from("direct:regional")
    .to("ibm-watson-language:default?apiKey=RAW(yourApiKey)&serviceUrl=https://api.us-south.natural-language-understanding.watson.cloud.ibm.com&operation=analyzeText");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:regional
      steps:
        - to:
            uri: ibm-watson-language:default
            parameters:
              apiKey: RAW(yourApiKey)
              serviceUrl: "https://api.us-south.natural-language-understanding.watson.cloud.ibm.com"
              operation: analyzeText
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The IBM Watson Language endpoint is configured using URI syntax:

```
ibm-watson-language:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A name of your choice for the endpoint. The component does not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **analyzeCategories** (producer) | Whether to request the categories of the content in a hierarchical taxonomy, by default the top three. The CamelIBMWatsonLanguageAnalyzeCategories header replaces this option. | false | boolean |
| **analyzeConcepts** (producer) | Whether to request the high-level concepts of the content, which can include concepts that the text does not name. The CamelIBMWatsonLanguageAnalyzeConcepts header replaces this option. | false | boolean |
| **analyzeEmotion** (producer) | Whether to request the emotions of the whole document: a score from 0 to 1 for anger, disgust, fear, joy and sadness. The service supports it for English only. The CamelIBMWatsonLanguageAnalyzeEmotion header replaces this option. | false | boolean |
| **analyzeEntities** (producer) | Whether to request the entities, such as people, cities and organizations, that the content mentions. The CamelIBMWatsonLanguageAnalyzeEntities header replaces this option. | true | boolean |
| **analyzeKeywords** (producer) | Whether to request the important keywords of the content. The CamelIBMWatsonLanguageAnalyzeKeywords header replaces this option. | true | boolean |
| **analyzeSentiment** (producer) | Whether to request the sentiment of the whole document. The producer then sets the CamelIBMWatsonLanguageSentimentScore and CamelIBMWatsonLanguageSentimentLabel headers. The CamelIBMWatsonLanguageAnalyzeSentiment header replaces this option. | true | boolean |
| **operation** (producer) | 
The operation that the producer performs: analyzeText analyzes the given text, and analyzeUrl the web page at the given URL, which the service retrieves. The CamelIBMWatsonLanguageOperation header replaces this option. The producer fails if neither is set.

Enum values:

-   analyzeText
    
-   analyzeUrl
    





 |  | WatsonLanguageOperations |
| **serviceUrl** (producer) | The URL of the Natural Language Understanding service instance, as given in its service credentials. If not set, the SDK uses [https://api.us-south.natural-language-understanding.watson.cloud.ibm.com](https://api.us-south.natural-language-understanding.watson.cloud.ibm.com) (Dallas). |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **apiKey** (security) | **Required** The IBM Cloud API key of the Natural Language Understanding service instance. The IBM Cloud IAM authenticator of the SDK exchanges it for an access token. The endpoint fails to start if it is not set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ibm-watson-language.`

All 14 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **analyzeCategories** (producer) | Whether to request the categories of the content in a hierarchical taxonomy, by default the top three. The CamelIBMWatsonLanguageAnalyzeCategories header replaces this option. | false | boolean |
| **analyzeConcepts** (producer) | Whether to request the high-level concepts of the content, which can include concepts that the text does not name. The CamelIBMWatsonLanguageAnalyzeConcepts header replaces this option. | false | boolean |
| **analyzeEmotion** (producer) | Whether to request the emotions of the whole document: a score from 0 to 1 for anger, disgust, fear, joy and sadness. The service supports it for English only. The CamelIBMWatsonLanguageAnalyzeEmotion header replaces this option. | false | boolean |
| **analyzeEntities** (producer) | Whether to request the entities, such as people, cities and organizations, that the content mentions. The CamelIBMWatsonLanguageAnalyzeEntities header replaces this option. | true | boolean |
| **analyzeKeywords** (producer) | Whether to request the important keywords of the content. The CamelIBMWatsonLanguageAnalyzeKeywords header replaces this option. | true | boolean |
| **analyzeSentiment** (producer) | Whether to request the sentiment of the whole document. The producer then sets the CamelIBMWatsonLanguageSentimentScore and CamelIBMWatsonLanguageSentimentLabel headers. The CamelIBMWatsonLanguageAnalyzeSentiment header replaces this option. | true | boolean |
| **configuration** (producer) | The configuration shared by the endpoints. Each endpoint starts from a copy of it, and its endpoint options replace single values. |  | WatsonLanguageConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation that the producer performs: analyzeText analyzes the given text, and analyzeUrl the web page at the given URL, which the service retrieves. The CamelIBMWatsonLanguageOperation header replaces this option. The producer fails if neither is set.

Enum values:

-   analyzeText
    
-   analyzeUrl
    





 |  | WatsonLanguageOperations |
| **serviceUrl** (producer) | The URL of the Natural Language Understanding service instance, as given in its service credentials. If not set, the SDK uses [https://api.us-south.natural-language-understanding.watson.cloud.ibm.com](https://api.us-south.natural-language-understanding.watson.cloud.ibm.com) (Dallas). |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | **Deprecated** Used for enabling or disabling all consumer based health checks from this component. Deprecation note: Has no effect: this component has no consumer and no health checks. | true | boolean |
| **healthCheckProducerEnabled** (health) | **Deprecated** Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. Deprecation note: Has no effect: the producer of this component has no health check. | true | boolean |
| **apiKey** (security) | **Required** The IBM Cloud API key of the Natural Language Understanding service instance. The IBM Cloud IAM authenticator of the SDK exchanges it for an access token. The endpoint fails to start if it is not set. |  | String |

## Message Headers

The IBM Watson Language component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIBMWatsonLanguageOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#OPERATION) | 
The operation to perform, analyzeText or analyzeUrl. It replaces the operation option.

Enum values:

-   analyzeText
    
-   analyzeUrl
    





 |  | WatsonLanguageOperations |
| **CamelIBMWatsonLanguageText** (producer) Constant: [`TEXT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#TEXT) | The text to analyze for analyzeText. If not set, the producer analyzes the message body. |  | String |
| **CamelIBMWatsonLanguageUrl** (producer) Constant: [`URL`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#URL) | The URL of the web page to analyze for analyzeUrl, which the service retrieves. If not set, the producer reads the URL from the message body. |  | String |
| **CamelIBMWatsonLanguageAnalyzeSentiment** (producer) Constant: [`ANALYZE_SENTIMENT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#ANALYZE_SENTIMENT) | Whether to request the sentiment of the document. It replaces the analyzeSentiment option. |  | Boolean |
| **CamelIBMWatsonLanguageAnalyzeEmotion** (producer) Constant: [`ANALYZE_EMOTION`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#ANALYZE_EMOTION) | Whether to request the emotions of the document. It replaces the analyzeEmotion option. |  | Boolean |
| **CamelIBMWatsonLanguageAnalyzeEntities** (producer) Constant: [`ANALYZE_ENTITIES`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#ANALYZE_ENTITIES) | Whether to request the entities of the content. It replaces the analyzeEntities option. |  | Boolean |
| **CamelIBMWatsonLanguageAnalyzeKeywords** (producer) Constant: [`ANALYZE_KEYWORDS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#ANALYZE_KEYWORDS) | Whether to request the keywords of the content. It replaces the analyzeKeywords option. |  | Boolean |
| **CamelIBMWatsonLanguageAnalyzeConcepts** (producer) Constant: [`ANALYZE_CONCEPTS`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#ANALYZE_CONCEPTS) | Whether to request the concepts of the content. It replaces the analyzeConcepts option. |  | Boolean |
| **CamelIBMWatsonLanguageAnalyzeCategories** (producer) Constant: [`ANALYZE_CATEGORIES`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#ANALYZE_CATEGORIES) | Whether to request the categories of the content. It replaces the analyzeCategories option. |  | Boolean |
| **CamelIBMWatsonLanguageLanguage** (producer) Constant: [`LANGUAGE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#LANGUAGE) | The ISO 639-1 code of the language that the service detected and used for the analysis, for example en. The producer sets it after each analysis. |  | String |
| **CamelIBMWatsonLanguageSentimentScore** (producer) Constant: [`SENTIMENT_SCORE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#SENTIMENT_SCORE) | The sentiment score of the whole document, from -1 (negative) to 1 (positive). The producer sets it when sentiment is requested. |  | Double |
| **CamelIBMWatsonLanguageSentimentLabel** (producer) Constant: [`SENTIMENT_LABEL`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-language/latest/org/apache/camel/component/ibm/watson/language/WatsonLanguageConstants.html#SENTIMENT_LABEL) | The sentiment label of the whole document: positive, neutral or negative. The producer sets it when sentiment is requested. |  | String |

## Message Body

The message body at each side of the IBM Watson Language component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | The text to analyze for analyzeText, or the URL of the page for analyzeUrl, read as text, unless the CamelIBMWatsonLanguageText or CamelIBMWatsonLanguageUrl header gives it. Without the header, no body or a blank one fails, and a Map or a POJO is analyzed as its toString(): marshal it first. |
| **Producer output** | `pojo` (`com.ibm.watson.natural_language_understanding.v1.model.AnalysisResults`) | The results of the features enabled (sentiment, entities, keywords and so on), with the sentiment score and label and the language in headers too. Converted to text, it is the JSON of the results. |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).