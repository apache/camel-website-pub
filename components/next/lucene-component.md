# Lucene

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Search in texts with [Apache Lucene](https://lucene.apache.org/). It runs inside your application, and keeps its index in a folder, so you need no server.

For a search server, see [Elasticsearch](elasticsearch-component.md), [OpenSearch](opensearch-component.md) and [Solr](solr-component.md).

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

## Example

The first route puts each file of a folder into the index. The second one searches:

**Java**

```java
from("file:articles")
    .to("lucene:shop:insert");

from("platform-http:/search")
    .setHeader("CamelLuceneQuery", simple("${header.q}"))
    .setHeader("CamelLuceneReturnLuceneDocs", constant("true"))
    .to("lucene:shop:query")
    .setBody().groovy("""
        body.hit.collect {
            it.document.get('CamelFileName') + ': ' + it.data
        }.join('')""");
```

**XML**

```xml
<routes>
  <route>
    <from uri="file:articles"/>
    <to uri="lucene:shop:insert"/>
  </route>
  <route>
    <from uri="platform-http:/search"/>
    <setHeader name="CamelLuceneQuery">
      <simple>${header.q}</simple>
    </setHeader>
    <setHeader name="CamelLuceneReturnLuceneDocs">
      <constant>true</constant>
    </setHeader>
    <to uri="lucene:shop:query"/>
    <setBody>
      <groovy>
        body.hit.collect {
            it.document.get('CamelFileName') + ': ' + it.data
        }.join('')
      </groovy>
    </setBody>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: file:articles
      steps:
        - to:
            uri: lucene:shop:insert

- route:
    from:
      uri: platform-http:/search
      steps:
        - setHeader:
            name: CamelLuceneQuery
            expression:
              simple:
                expression: "${header.q}"
        - setHeader:
            name: CamelLuceneReturnLuceneDocs
            expression:
              constant:
                expression: "true"
        - to:
            uri: lucene:shop:query
        - setBody:
            expression:
              groovy:
                expression: |-
                  body.hit.collect {
                      it.document.get('CamelFileName') + ': ' + it.data
                  }.join('')
```

The index is in a folder of your choice:

```properties
camel.component.lucene.index-dir = #class:java.io.File('data/index')
```

```bash
echo "The lamp Luna has a warranty of seven years" > articles/luna.txt
echo "The chair Sol is made of oak" > articles/sol.txt
curl 'http://localhost:8080/search?q=warranty+OR+oak'
```

-   `shop` is only a name. Two endpoints with the same folder use the same index
    
-   `insert` stores the body in the field `contents`, and each header in a field with its name
    
-   `query` takes the question from the header `CamelLuceneQuery`, and not from the body
    
-   You get the ten best texts. Set `maxHits` for more
    

> **Note**
> The component can only add. When you send a text twice, it is in the index twice. To change or delete texts, use a search server, or delete the folder and fill it again.

## Questions

 
| Query | It finds |
| --- | --- |
| `warranty oak` | Texts with one of the words. Those with both come first |
| `warranty AND lamp` | Texts with both words |
| `"made of oak"` | The words next to each other |
| `warr*` | Words that begin with `warr` |
| `lanp~` | Words that are written nearly so, such as `lamp` |
| `CamelFileName:luna.txt` | Looks in the field `CamelFileName`, and not in the text |

These are the rules of the [query parser](https://lucene.apache.org/core/10_0_0/queryparser/org/apache/lucene/queryparser/classic/package-summary.html) of Lucene. A question that it does not understand, such as one with a single `(`, fails the route. For text from users, `QueryParser.escape` makes all signs to plain text.

## The Result

The body is a `Hits` object:

 
| Simple | What it is |
| --- | --- |
| `${body.numberOfHits}` | How many there are |
| `${body.hit}` | The list of them, the best first |
| `${body.hit[0].data}` | The text |
| `${body.hit[0].score}` | How good it fits. A higher number is better |
| `${body.hit[0].document.get('CamelFileName')}` | A header that was stored with it. Only with `CamelLuceneReturnLuceneDocs` |

## The exact rules

The rest of the page is for looking up.

## Add a Folder at the Start

With `srcDir`, `insert` reads a folder and all folders below it when the route starts, and adds each file to the index. The field `path` has the path of the file.

It does this at each start, and replaces the files that are in the index already. New files are not seen until the next start. To see them at once, use the file component, as in the example.

## Another Language

The analyzer cuts a text into words. The default one only changes them to small letters, so `lamp` does not find `lamps`. With the one for English, it does:

```properties
camel.component.lucene.analyzer = #class:org.apache.lucene.analysis.en.EnglishAnalyzer
```

It must be the same for `insert` and `query`. So fill the index again after a change.

`indexDir`, `srcDir` and `analyzer` can also be set on an endpoint. There, they are names of beans, such as `indexDir=#archive`:

```properties
camel.beans.archive = #class:java.io.File('data/archive')
```

## A Processor in Java

In Java, a processor can search too, without an endpoint:

_Java-only: uses LuceneQueryProcessor_

```java
from("direct:find")
    .setHeader("CamelLuceneQuery", constant("warranty"))
    .process(new LuceneQueryProcessor("data/index", analyzer, null, 20))
    .log("${body.numberOfHits} found");
```

## URI format

```
lucene:name:operation[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (7) | [Component Options](#_generated_component) (7) | [Message Headers](#_generated_headers) (2) | [Message Body](#_generated_body)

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