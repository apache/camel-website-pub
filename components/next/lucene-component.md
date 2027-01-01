# Lucene

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Lucene component is based on the Apache Lucene project. Apache Lucene is a powerful high-performance, full-featured text search engine library written entirely in Java. For more details about Lucene, please see the following links

-   [http://lucene.apache.org/java/docs/](http://lucene.apache.org/java/docs/)
    
-   [http://lucene.apache.org/java/docs/features.html](http://lucene.apache.org/java/docs/features.html)
    

The lucene component in camel facilitates integration and utilization of Lucene endpoints in enterprise integration patterns and scenarios. The lucene component does the following

-   builds a searchable index of documents when payloads are sent to the Lucene Endpoint
    
-   facilitates performing of indexed searches in Camel
    

-   **Category**: Database, Search
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 2.2
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/lucene.md), [Quarkus](../../camel-quarkus/next/reference/extensions/lucene.md) (JVM only)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-lucene</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-lucene-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-lucene</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-lucene` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI format

```
lucene:searcherName:insert[?options]
lucene:searcherName:query[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (7) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

## Usage

### Lucene Producers

This component supports 2 producer endpoints.

**insert**: the insert producer builds a searchable index by analyzing the body in incoming exchanges and associating it with the field `contents`. Each exchange is indexed as one document, which holds the body in the field `contents`, the exchange id in the field `exchangeId`, and each header in a field of the header name. Each file under the `srcDir` directory, including its subdirectories, is indexed as one document, which holds the file contents in the field `contents` and the file path, not tokenized, in the field `path`. **query**: the query producer performs searches on a pre-created index. The query uses the searchable index to perform score & relevance based searches. Queries are sent via the incoming exchange contains a header property name called `CamelLuceneQuery`. The value of the header property `CamelLuceneQuery` is a Lucene Query. For more details on how to create Lucene Queries, check out [Query Parser Classic syntax](https://lucene.apache.org/core/8_4_1/queryparser/org/apache/lucene/queryparser/classic/package-summary.html#package.description)

### Lucene Processor

There is a processor called LuceneQueryProcessor available to perform queries against lucene without the need to create a producer.

## Examples

Lucene usage samples.

### Example 1: Creating a Lucene index

**Java**

```java
from("direct:start")
    .to("lucene:whitespaceQuotesIndex:insert?analyzer=#whitespaceAnalyzer&indexDir=#whitespace&srcDir=#load_dir")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <to uri="lucene:whitespaceQuotesIndex:insert?analyzer=#whitespaceAnalyzer&amp;indexDir=#whitespace&amp;srcDir=#load_dir"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - to:
            uri: lucene:whitespaceQuotesIndex:insert
            parameters:
              analyzer: "#whitespaceAnalyzer"
              indexDir: "#whitespace"
              srcDir: "#load_dir"
        - to:
            uri: mock:result
```

### Example 2: Binding beans in the registry of the Camel Context

_Java-only: programmatic CamelContext and registry configuration_

```java
CamelContext context = new DefaultCamelContext();
Registry registry = context.getRegistry();
registry.bind("whitespace", new File("./whitespaceIndexDir"));
registry.bind("load_dir", new File("src/test/resources/sources"));
registry.bind("whitespaceAnalyzer", new WhitespaceAnalyzer());
```

### Example 2: Performing searches using a Query Producer

**Java**

```java
from("direct:start")
    .setHeader("CamelLuceneQuery", constant("Seinfeld"))
    .to("lucene:searchIndex:query?analyzer=#whitespaceAnalyzer&indexDir=#whitespace&maxHits=20")
    .to("direct:next");

from("direct:next")
    .to("bean:searchResultProcessor")
    .to("mock:searchResult");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:start"/>
    <setHeader name="CamelLuceneQuery">
      <constant>Seinfeld</constant>
    </setHeader>
    <to uri="lucene:searchIndex:query?analyzer=#whitespaceAnalyzer&amp;indexDir=#whitespace&amp;maxHits=20"/>
    <to uri="direct:next"/>
  </route>
  <route>
    <from uri="direct:next"/>
    <to uri="bean:searchResultProcessor"/>
    <to uri="mock:searchResult"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelLuceneQuery
            expression:
              constant:
                expression: Seinfeld
        - to:
            uri: lucene:searchIndex:query
            parameters:
              analyzer: "#whitespaceAnalyzer"
              indexDir: "#whitespace"
              maxHits: 20
        - to:
            uri: direct:next

- route:
    from:
      uri: direct:next
      steps:
        - to:
            uri: bean:searchResultProcessor
        - to:
            uri: mock:searchResult
```

### Example 3: Performing searches using a Query Processor

_Java-only: uses LuceneQueryProcessor_

```java
from("direct:start")
    .setHeader("CamelLuceneQuery", constant("Rodney Dangerfield"))
    .process(new LuceneQueryProcessor("target/stdindexDir", analyzer, null, 20))
    .to("direct:next");

from("direct:next")
    .to("bean:searchResultProcessor")
    .to("mock:searchResult");
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Lucene endpoint is configured using URI syntax:

```
lucene:host:operation
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **host** (producer) | **Required** A name of your choice for the endpoint. Lucene runs embedded, so this is not a server address: the index is located by indexDir. |  | String |
| **operation** (producer) | 
**Required** The operation: insert adds the message to the index as a Lucene document, query searches the index with the query in the CamelLuceneQuery header.

Enum values:

-   insert
    
-   query
    





 |  | LuceneOperation |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **analyzer** (producer) | The Lucene Analyzer that breaks text into terms: insert uses it to analyze the fields of the documents it adds, and query uses it to analyze the query text, so use the same analyzer for both. Refer to an org.apache.lucene.analysis.Analyzer bean in the registry, such as #myAnalyzer. When not set, the Lucene StandardAnalyzer is used. |  | Analyzer |
| **indexDir** (producer) | The file system directory of the Lucene index: insert writes the index there (the directory is created when missing) and query searches the index there. Refer to a java.io.File bean in the registry, such as #myIndexDir: a plain path is looked up as a bean name. When not set, the directory indexDirectory in the current working directory is used. |  | File |
| **maxHits** (producer) | The maximum number of hits that the query operation returns, the documents with the highest score first. Must be greater than 0: a query endpoint with a lower value fails to start. Not used by the insert operation. | 10 | int |
| **srcDir** (producer) | A directory of files that the insert operation adds to the index when the endpoint is created. Each file, also in subdirectories, is indexed as one Lucene document with the file text in the contents field and the file path in the path field; the document of a path that is already in the index is replaced. Not used by the query operation. Refer to a java.io.File bean in the registry, such as #mySourceDir: a plain path is looked up as a bean name. |  | File |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.lucene.`

All 7 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **analyzer** (producer) | The Lucene Analyzer that breaks text into terms: insert uses it to analyze the fields of the documents it adds, and query uses it to analyze the query text, so use the same analyzer for both. Refer to an org.apache.lucene.analysis.Analyzer bean in the registry, such as #myAnalyzer. When not set, the Lucene StandardAnalyzer is used. |  | Analyzer |
| **indexDir** (producer) | The file system directory of the Lucene index: insert writes the index there (the directory is created when missing) and query searches the index there. Refer to a java.io.File bean in the registry, such as #myIndexDir: a plain path is looked up as a bean name. When not set, the directory indexDirectory in the current working directory is used. |  | File |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxHits** (producer) | The maximum number of hits that the query operation returns, the documents with the highest score first. Must be greater than 0: a query endpoint with a lower value fails to start. Not used by the insert operation. | 10 | int |
| **srcDir** (producer) | A directory of files that the insert operation adds to the index when the endpoint is created. Each file, also in subdirectories, is indexed as one Lucene document with the file text in the contents field and the file path in the path field; the document of a path that is already in the index is replaced. Not used by the query operation. Refer to a java.io.File bean in the registry, such as #mySourceDir: a plain path is looked up as a bean name. |  | File |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **config** (advanced) | A shared configuration that each endpoint starts from: an option that is not set in the endpoint URI gets the value of this configuration. |  | LuceneConfiguration |

## Message Headers

The Lucene component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelLuceneQuery** (producer) Constant: [`HEADER_QUERY`](https://javadoc.io/doc/org.apache.camel/camel-lucene/latest/org/apache/camel/component/lucene/LuceneConstants.html#HEADER_QUERY) | The query that the query operation runs against the index, in the syntax of the Lucene classic QueryParser: terms, phrases in quotes, wildcards, boolean operators and field:term. A term without a field searches the contents field, and the query text is analyzed with the analyzer of the endpoint. Required by the query operation. |  | String |
| **CamelLuceneReturnLuceneDocs** (producer) Constant: [`HEADER_RETURN_LUCENE_DOCS`](https://javadoc.io/doc/org.apache.camel/camel-lucene/latest/org/apache/camel/component/lucene/LuceneConstants.html#HEADER_RETURN_LUCENE_DOCS) | Set to true to include the Lucene Document of each hit, with all its stored fields, in the result of the query operation (the document of each Hit). Without it, a Hit holds only the score, the document number and the contents field. |  | String |

## Message Body

The message body at each side of the Lucene component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
insert indexes the body as text in the contents field: bytes, a stream or a file are read as text, another object as its toString(), and no body fails; each header is indexed too, as a field of its name. query does not use the body: the query is the CamelLuceneQuery header.

-   With `operation=insert`: `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `unchanged` or `pojo` | 

insert leaves the body unchanged. query gives the Hits: the number of hits and a List of Hit with the score and the contents of each document found (and the Lucene Document with the CamelLuceneReturnLuceneDocs header).

-   With `operation=insert`: `unchanged`
    
-   With `operation=query`: `pojo` (`org.apache.camel.processor.lucene.support.Hits`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).