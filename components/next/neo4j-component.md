# Neo4j

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store, find and delete nodes in a [Neo4j](https://neo4j.com) graph database, run Cypher queries, and use Neo4j as a vector database for AI.

-   **Category**: Database, AI
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.10
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/neo4j.md)
-   **Secrets**: [`password`](#_endpoint_query_option_password), [`token`](#_endpoint_query_option_token), [`kerberosAuthTicket`](#_endpoint_query_option_kerberosAuthTicket), [`realm`](#_endpoint_query_option_realm), [`username`](#_endpoint_query_option_username)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Run it locally**: `camel infra run neo4j` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-neo4j</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-neo4j-starter</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-neo4j` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (20) | [Message Headers](#_generated_headers) (12) | [Message Body](#_generated_body)

## Example

The first route stores a user, and the second one finds it by its name:

**Java**

```java
from("direct:create")
    .to("neo4j:neo4j?operation=CREATE_NODE&label=User&alias=u");

from("direct:find")
    .setHeader("CamelNeo4jMatchProperties")
        .groovy("groovy.json.JsonOutput.toJson([name: body])")
    .to("neo4j:neo4j?operation=RETRIEVE_NODES&label=User&alias=u")
    .log("Found ${body}");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:create"/>
    <to uri="neo4j:neo4j?operation=CREATE_NODE&amp;label=User&amp;alias=u"/>
  </route>
  <route>
    <from uri="direct:find"/>
    <setHeader name="CamelNeo4jMatchProperties">
      <groovy>groovy.json.JsonOutput.toJson([name: body])</groovy>
    </setHeader>
    <to uri="neo4j:neo4j?operation=RETRIEVE_NODES&amp;label=User&amp;alias=u"/>
    <log message="Found ${body}"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:create
      steps:
        - to:
            uri: neo4j:neo4j
            parameters:
              operation: CREATE_NODE
              label: User
              alias: u

- route:
    from:
      uri: direct:find
      steps:
        - setHeader:
            name: CamelNeo4jMatchProperties
            expression:
              groovy:
                expression: "groovy.json.JsonOutput.toJson([name: body])"
        - to:
            uri: neo4j:neo4j
            parameters:
              operation: RETRIEVE_NODES
              label: User
              alias: u
        - log:
            message: "Found ${body}"
```

Send the JSON `{"name": "Alice", "age": 30}` to the first route, and then `Alice` to the second one. The log shows `Found [{name=Alice, age=30}]`.

-   The name after `neo4j:` is the database. `neo4j` is the one that a new server has
    
-   `label` is the kind of node, here `User`. `alias` is only the name of the variable in the query that Camel makes, so any letter will do
    
-   `groovy` makes correct JSON, also when a name has quotes in it. It needs the dependency `camel-groovy`
    

## Connect and log in

Set the server and the login once, in `application.properties`. All endpoints use them:

```properties
camel.component.neo4j.databaseUrl = neo4j://neo4j.example.com:7687
camel.component.neo4j.username = neo4j
camel.component.neo4j.password = {{env:NEO4J_PASSWORD}}
```

-   To try it out, start a server with `camel infra run neo4j`, and use the address that it shows
    
-   For TLS, use `neo4j+s://` in the address
    
-   There are two other ways to log in: `token` for single sign-on, and `kerberosAuthTicket`. When several are set, `kerberosAuthTicket` wins, then `token`
    
-   With a wrong password, the route starts, and the first message fails: `The client is unauthorized due to authentication failure`
    

## Operations

Set the operation with the option `operation`, or with the header `CamelNeo4jOperation`, which wins. Without one, the message fails.

  
| Operation | Message | What you get |
| --- | --- | --- |
| `CREATE_NODE` | The properties, as a `Map` or JSON | The body stays. `CamelNeo4jQueryResultNodesCreated` |
| `RETRIEVE_NODES` | `CamelNeo4jMatchProperties`, or nothing for all nodes of the label | A `List` of `Map`, one for each node |
| `DELETE_NODE` | `CamelNeo4jMatchProperties` | The body stays. `CamelNeo4jQueryResultNodesDeleted` |
| `RETRIEVE_NODES_AND_UPDATE_WITH_CYPHER_QUERY` | A Cypher query | A `List` of `Map` |
| `ADD_OR_DELETE_NODE_WITH_CYPHER_QUERY` | A Cypher query | The body stays. Headers with the number of nodes and relationships |
| `CREATE_VECTOR_INDEX`, `DROP_VECTOR_INDEX` | The name is in `vectorIndexName` | The body stays |
| `CREATE_VECTOR` | A text, and its vector in a header | The body stays |
| `VECTOR_SIMILARITY_SEARCH` | A vector | A `List` of `Map`, with the `score` |

`RETRIEVE_NODES` also sets the header `CamelNeo4jQueryResultRetrieveSize` to the number of nodes.

## Delete Nodes

**Java**

```java
from("direct:delete")
    .filter(simple("${body} != null && ${body} != ''"))
        .setHeader("CamelNeo4jMatchProperties")
            .groovy("groovy.json.JsonOutput.toJson([name: body])")
        .to("neo4j:neo4j?operation=DELETE_NODE&label=User&alias=u"
            + "&detachRelationship=true")
        .log("${header.CamelNeo4jQueryResultNodesDeleted} deleted")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:delete"/>
  <filter>
    <simple>${body} != null &amp;&amp; ${body} != ''</simple>
    <setHeader name="CamelNeo4jMatchProperties">
      <groovy>groovy.json.JsonOutput.toJson([name: body])</groovy>
    </setHeader>
    <to uri="neo4j:neo4j?operation=DELETE_NODE&amp;label=User&amp;alias=u&amp;
             detachRelationship=true"/>
    <log message="${header.CamelNeo4jQueryResultNodesDeleted} deleted"/>
  </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:delete
      steps:
        - filter:
            expression:
              simple:
                expression: "${body} != null && ${body} != ''"
            steps:
              - setHeader:
                  name: CamelNeo4jMatchProperties
                  expression:
                    groovy:
                      expression: "groovy.json.JsonOutput.toJson([name: body])"
              - to:
                  uri: neo4j:neo4j
                  parameters:
                    operation: DELETE_NODE
                    label: User
                    alias: u
                    detachRelationship: true
              - log:
                  message: "${header.CamelNeo4jQueryResultNodesDeleted} deleted"
```

> **Caution**
> Without the header `CamelNeo4jMatchProperties`, or with an empty `{}`, `DELETE_NODE` deletes **all** nodes with this label.

-   A node that has relationships is not deleted, and the message fails: `Cannot delete node<0>, because it still has relationships`. With `detachRelationship=true`, Neo4j deletes the relationships too
    
-   A node must have all the given properties with exactly these values. For other conditions, write a Cypher query
    

## Your Own Cypher Queries

Relationships and all other things need a query in Cypher, the language of Neo4j. The body is the query. This route lists who knows whom:

**Java**

```java
from("direct:friends")
    .setBody(constant("MATCH (a:User)-[:KNOWS]->(b:User) RETURN a.name AS who, b.name AS knows"))
    .to("neo4j:neo4j?operation=RETRIEVE_NODES_AND_UPDATE_WITH_CYPHER_QUERY")
    .split(body())
        .log("${body[who]} knows ${body[knows]}")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:friends"/>
  <setBody>
    <constant>MATCH (a:User)-[:KNOWS]->(b:User) RETURN a.name AS who, b.name AS knows</constant>
  </setBody>
  <to uri="neo4j:neo4j?operation=RETRIEVE_NODES_AND_UPDATE_WITH_CYPHER_QUERY"/>
  <split>
    <simple>${body}</simple>
    <log message="${body[who]} knows ${body[knows]}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:friends
      steps:
        - setBody:
            expression:
              constant:
                expression: "MATCH (a:User)-[:KNOWS]->(b:User) RETURN a.name AS who, b.name AS knows"
        - to:
            uri: neo4j:neo4j
            parameters:
              operation: RETRIEVE_NODES_AND_UPDATE_WITH_CYPHER_QUERY
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body[who]} knows ${body[knows]}"
```

-   Each `Map` has the columns of the query by name, here `who` and `knows`. When the first column is a whole node, as in `RETURN a`, the `Map` has the properties of this node, and the other columns are only in the header `CamelNeo4jQueryResultListNeo4jNodes`
    
-   To write, use the same operation or `ADD_OR_DELETE_NODE_WITH_CYPHER_QUERY`. The second one does not return any rows, and sets headers with the numbers, such as `CamelNeo4jQueryResultRelationshipsCreated`
    

> **Caution**
> These two operations have no parameters. Do not put a value from a message into the query, as its sender could then change the query (Cypher injection). The other operations send values as parameters, and are safe. For a query with values, use the Neo4j driver in a [bean](bean-component.md).

## Store Texts for AI, and Search by Meaning

A vector is a list of numbers for the meaning of a text. [LangChain4j Embeddings](langchain4j-embeddings-component.md) makes it with a model. The first route stores a text with its vector, and the second one finds the texts that are close to a question:

**Java**

```java
from("direct:store")
    .to("langchain4j-embeddings:docs")
    .to("neo4j:neo4j?operation=CREATE_VECTOR&label=Doc");

from("direct:search")
    .to("langchain4j-embeddings:docs")
    .transformDataType("neo4j:embeddings")
    .to("neo4j:neo4j?operation=VECTOR_SIMILARITY_SEARCH"
        + "&vectorIndexName=docs&minScore=0.7")
    .split(body())
        .log("${body[score]}: ${body[text]}")
    .end();
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:store"/>
    <to uri="langchain4j-embeddings:docs"/>
    <to uri="neo4j:neo4j?operation=CREATE_VECTOR&amp;label=Doc"/>
  </route>
  <route>
    <from uri="direct:search"/>
    <to uri="langchain4j-embeddings:docs"/>
    <transformDataType toType="neo4j:embeddings"/>
    <to uri="neo4j:neo4j?operation=VECTOR_SIMILARITY_SEARCH&amp;
             vectorIndexName=docs&amp;minScore=0.7"/>
    <split>
      <simple>${body}</simple>
      <log message="${body[score]}: ${body[text]}"/>
    </split>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:store
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - to:
            uri: neo4j:neo4j
            parameters:
              operation: CREATE_VECTOR
              label: Doc

- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: neo4j:embeddings
        - to:
            uri: neo4j:neo4j
            parameters:
              operation: VECTOR_SIMILARITY_SEARCH
              vectorIndexName: docs
              minScore: 0.7
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body[score]}: ${body[text]}"
```

-   The node has the properties `id`, `text` and `embedding`. Camel makes a new ID each time. Set the header `CamelNeo4jVectorEmbeddingId` to choose it: a text with the same ID replaces the old one
    
-   The search takes a vector and no text. `transformDataType` puts the vector into the body
    
-   You get at most 3 texts. Set `maxResults` to change this
    
-   **Set `minScore`.** Without it, you get the closest texts, also when none of them fits to the question. Texts that have nothing to do with each other have about 0.5
    
-   Neo4j needs a moment to add a new text to the index, so a search right after can miss it
    

### Create the Index

The search needs an index for the label. This route creates it at the start, and does nothing when there is one already:

**Java**

```java
from("timer:index?repeatCount=1")
    .to("neo4j:neo4j?operation=CREATE_VECTOR_INDEX"
        + "&vectorIndexName=docs&label=Doc&alias=d&dimension=384");
```

**XML**

```xml
<route>
  <from uri="timer:index?repeatCount=1"/>
  <to uri="neo4j:neo4j?operation=CREATE_VECTOR_INDEX&amp;
           vectorIndexName=docs&amp;label=Doc&amp;alias=d&amp;
           dimension=384"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: timer:index
      parameters:
        repeatCount: 1
      steps:
        - to:
            uri: neo4j:neo4j
            parameters:
              operation: CREATE_VECTOR_INDEX
              vectorIndexName: docs
              label: Doc
              alias: d
              dimension: 384
```

`dimension` is how many numbers the model makes: 384 for `all-minilm`. To change to a model with another number, drop the index with `DROP_VECTOR_INDEX`, create it again, and store all texts again.

## Let a Model Answer from Your Texts

With _retrieval-augmented generation_ (RAG), the route sends the texts that it found along with the question. The data type `neo4j:rag` makes the list of texts for it:

**Java**

```java
from("direct:ask")
    .enrich("direct:find-texts", new LangChain4jRagAggregatorStrategy())
    .to("langchain4j-chat:docs");

from("direct:find-texts")
    .to("langchain4j-embeddings:docs")
    .transformDataType("neo4j:embeddings")
    .to("neo4j:neo4j?operation=VECTOR_SIMILARITY_SEARCH"
        + "&vectorIndexName=docs&minScore=0.7")
    .transformDataType("neo4j:rag");
```

**XML**

```xml
<routes>
  <route>
    <from uri="direct:ask"/>
    <enrich aggregationStrategy="#class:org.apache.camel.component.langchain4j.chat.rag.LangChain4jRagAggregatorStrategy">
      <constant>direct:find-texts</constant>
    </enrich>
    <to uri="langchain4j-chat:docs"/>
  </route>
  <route>
    <from uri="direct:find-texts"/>
    <to uri="langchain4j-embeddings:docs"/>
    <transformDataType toType="neo4j:embeddings"/>
    <to uri="neo4j:neo4j?operation=VECTOR_SIMILARITY_SEARCH&amp;
             vectorIndexName=docs&amp;minScore=0.7"/>
    <transformDataType toType="neo4j:rag"/>
  </route>
</routes>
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
                expression: "direct:find-texts"
        - to:
            uri: langchain4j-chat:docs

- route:
    from:
      uri: direct:find-texts
      steps:
        - to:
            uri: langchain4j-embeddings:docs
        - transformDataType:
            toType: neo4j:embeddings
        - to:
            uri: neo4j:neo4j
            parameters:
              operation: VECTOR_SIMILARITY_SEARCH
              vectorIndexName: docs
              minScore: 0.7
        - transformDataType:
            toType: neo4j:rag
```

See [LangChain4j Chat](langchain4j-chat-component.md#_retrieval_augmented_generation_rag) for how it works.

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The Neo4j endpoint is configured using URI syntax:

```
neo4j:name
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **name** (producer) | **Required** The name of the Neo4j database that the queries run in, such as neo4j. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **alias** (producer) | The Cypher variable that the generated queries bind the node to, such as u in MATCH (u:User). It is not stored in the database. Required by CREATE\_NODE, RETRIEVE\_NODES, DELETE\_NODE and CREATE\_VECTOR\_INDEX. CREATE\_VECTOR uses e when not set. |  | String |
| **databaseUrl** (producer) | The URI of the Neo4j server that the driver connects to, such as neo4j://localhost:7687 or bolt://localhost:7687 (the neo4j+s and bolt+s schemes use TLS). The credentials are kerberosAuthTicket, token, or username and password; without any of them the driver connects without authentication, for a server that has authentication disabled. The endpoint closes the driver it creates when it stops. Required unless the driver option is set, which wins over this option and the credentials. |  | String |
| **detachRelationship** (producer) | Whether DELETE\_NODE deletes the nodes with DETACH DELETE, which also deletes their relationships. When false, deleting a node that still has relationships fails. | false | boolean |
| **dimension** (producer) | The number of dimensions of the vectors in the vector index, set as vector.dimensions by CREATE\_VECTOR\_INDEX. It must be the length of the embedding vectors. Required by CREATE\_VECTOR\_INDEX. |  | Integer |
| **label** (producer) | The label of the nodes. CREATE\_NODE gives it to the new node, RETRIEVE\_NODES and DELETE\_NODE match the nodes that have it, and CREATE\_VECTOR\_INDEX indexes the nodes that have it. Required by these operations. CREATE\_VECTOR gives it to the node it creates, and uses Embedding when not set. |  | String |
| **maxResults** (producer) | The number of nearest neighbours that VECTOR\_SIMILARITY\_SEARCH asks the vector index for. The nodes that score below minScore are then left out, so the result can have fewer. | 3 | int |
| **minScore** (producer) | The lowest similarity score that a node needs to be in the result of VECTOR\_SIMILARITY\_SEARCH. Neo4j gives scores from 0 to 1, where 1 is the most similar, so 0 keeps all the nodes that the vector index returns. | 0 | double |
| **operation** (producer) | 
The operation to perform. The CamelNeo4jOperation header, when set, wins over this option.

Enum values:

-   CREATE\_NODE
    
-   DELETE\_NODE
    
-   RETRIEVE\_NODES
    
-   RETRIEVE\_NODES\_AND\_UPDATE\_WITH\_CYPHER\_QUERY
    
-   ADD\_OR\_DELETE\_NODE\_WITH\_CYPHER\_QUERY
    
-   CREATE\_VECTOR\_INDEX
    
-   DROP\_VECTOR\_INDEX
    
-   CREATE\_VECTOR
    
-   VECTOR\_SIMILARITY\_SEARCH
    





 |  | Neo4Operation |
| **query** (producer) | **Deprecated** Cypher Query. Deprecation note: Not used: RETRIEVE\_NODES\_AND\_UPDATE\_WITH\_CYPHER\_QUERY and ADD\_OR\_DELETE\_NODE\_WITH\_CYPHER\_QUERY take the Cypher query from the message body. |  | String |
| **similarityFunction** (producer) | 

The similarity function of the vector index that CREATE\_VECTOR\_INDEX creates, set as vector.similarity\_function. It decides how VECTOR\_SIMILARITY\_SEARCH scores the nodes.

Enum values:

-   cosine
    
-   euclidean
    





 | cosine | Neo4jSimilarityFunction |
| **vectorIndexName** (producer) | The name of the vector index that CREATE\_VECTOR\_INDEX creates (unless an index with this name already exists), DROP\_VECTOR\_INDEX drops and VECTOR\_SIMILARITY\_SEARCH queries. Required by these operations. |  | String |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **driver** (advanced) | **Autowired** The Neo4j Driver to use. When set, databaseUrl and the credentials are not used. Autowired when the registry has a single Driver. |  | Driver |
| **kerberosAuthTicket** (security) | The Kerberos ticket, encoded in Base64, for Kerberos authentication. It wins over token, username and password. |  | String |
| **password** (security) | The password for basic authentication, used together with username. |  | String |
| **realm** (security) | The realm for basic authentication, used only together with username and password. When not set, the driver sends no realm. |  | String |
| **token** (security) | The token for bearer authentication, such as a token of a single sign-on provider. It wins over username and password. |  | String |
| **username** (security) | The user name for basic authentication, used together with password when neither kerberosAuthTicket nor token is set. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.neo4j.`

All 20 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **alias** (producer) | The Cypher variable that the generated queries bind the node to, such as u in MATCH (u:User). It is not stored in the database. Required by CREATE\_NODE, RETRIEVE\_NODES, DELETE\_NODE and CREATE\_VECTOR\_INDEX. CREATE\_VECTOR uses e when not set. |  | String |
| **configuration** (producer) | The shared configuration of the component. Each endpoint starts from a copy of it. |  | Neo4jConfiguration |
| **databaseUrl** (producer) | The URI of the Neo4j server that the driver connects to, such as neo4j://localhost:7687 or bolt://localhost:7687 (the neo4j+s and bolt+s schemes use TLS). The credentials are kerberosAuthTicket, token, or username and password; without any of them the driver connects without authentication, for a server that has authentication disabled. The endpoint closes the driver it creates when it stops. Required unless the driver option is set, which wins over this option and the credentials. |  | String |
| **detachRelationship** (producer) | Whether DELETE\_NODE deletes the nodes with DETACH DELETE, which also deletes their relationships. When false, deleting a node that still has relationships fails. | false | boolean |
| **dimension** (producer) | The number of dimensions of the vectors in the vector index, set as vector.dimensions by CREATE\_VECTOR\_INDEX. It must be the length of the embedding vectors. Required by CREATE\_VECTOR\_INDEX. |  | Integer |
| **label** (producer) | The label of the nodes. CREATE\_NODE gives it to the new node, RETRIEVE\_NODES and DELETE\_NODE match the nodes that have it, and CREATE\_VECTOR\_INDEX indexes the nodes that have it. Required by these operations. CREATE\_VECTOR gives it to the node it creates, and uses Embedding when not set. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **maxResults** (producer) | The number of nearest neighbours that VECTOR\_SIMILARITY\_SEARCH asks the vector index for. The nodes that score below minScore are then left out, so the result can have fewer. | 3 | int |
| **minScore** (producer) | The lowest similarity score that a node needs to be in the result of VECTOR\_SIMILARITY\_SEARCH. Neo4j gives scores from 0 to 1, where 1 is the most similar, so 0 keeps all the nodes that the vector index returns. | 0 | double |
| **operation** (producer) | 
The operation to perform. The CamelNeo4jOperation header, when set, wins over this option.

Enum values:

-   CREATE\_NODE
    
-   DELETE\_NODE
    
-   RETRIEVE\_NODES
    
-   RETRIEVE\_NODES\_AND\_UPDATE\_WITH\_CYPHER\_QUERY
    
-   ADD\_OR\_DELETE\_NODE\_WITH\_CYPHER\_QUERY
    
-   CREATE\_VECTOR\_INDEX
    
-   DROP\_VECTOR\_INDEX
    
-   CREATE\_VECTOR
    
-   VECTOR\_SIMILARITY\_SEARCH
    





 |  | Neo4Operation |
| **query** (producer) | **Deprecated** Cypher Query. Deprecation note: Not used: RETRIEVE\_NODES\_AND\_UPDATE\_WITH\_CYPHER\_QUERY and ADD\_OR\_DELETE\_NODE\_WITH\_CYPHER\_QUERY take the Cypher query from the message body. |  | String |
| **similarityFunction** (producer) | 

The similarity function of the vector index that CREATE\_VECTOR\_INDEX creates, set as vector.similarity\_function. It decides how VECTOR\_SIMILARITY\_SEARCH scores the nodes.

Enum values:

-   cosine
    
-   euclidean
    





 | cosine | Neo4jSimilarityFunction |
| **vectorIndexName** (producer) | The name of the vector index that CREATE\_VECTOR\_INDEX creates (unless an index with this name already exists), DROP\_VECTOR\_INDEX drops and VECTOR\_SIMILARITY\_SEARCH queries. Required by these operations. |  | String |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **driver** (advanced) | **Autowired** The Neo4j Driver to use. When set, databaseUrl and the credentials are not used. Autowired when the registry has a single Driver. |  | Driver |
| **kerberosAuthTicket** (security) | The Kerberos ticket, encoded in Base64, for Kerberos authentication. It wins over token, username and password. |  | String |
| **password** (security) | The password for basic authentication, used together with username. |  | String |
| **realm** (security) | The realm for basic authentication, used only together with username and password. When not set, the driver sends no realm. |  | String |
| **token** (security) | The token for bearer authentication, such as a token of a single sign-on provider. It wins over username and password. |  | String |
| **username** (security) | The user name for basic authentication, used together with password when neither kerberosAuthTicket nor token is set. |  | String |

## Message Headers

The Neo4j component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelNeo4jOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#OPERATION) | 
The operation to perform. It wins over the operation option.

Enum values:

-   CREATE\_NODE
    
-   DELETE\_NODE
    
-   RETRIEVE\_NODES
    
-   RETRIEVE\_NODES\_AND\_UPDATE\_WITH\_CYPHER\_QUERY
    
-   ADD\_OR\_DELETE\_NODE\_WITH\_CYPHER\_QUERY
    
-   CREATE\_VECTOR\_INDEX
    
-   DROP\_VECTOR\_INDEX
    
-   CREATE\_VECTOR
    
-   VECTOR\_SIMILARITY\_SEARCH
    





 |  | String |
| **CamelNeo4jMatchProperties** (producer) Constant: [`MATCH_PROPERTIES`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#MATCH_PROPERTIES) | The properties that RETRIEVE\_NODES and DELETE\_NODE match the nodes on, as a JSON object of property names and values. A node matches when all the properties are equal. A property name has letters, digits and underscores, and does not start with a digit. Without this header, or with an empty object, all the nodes with the label match, so DELETE\_NODE deletes them all. |  | String |
| **CamelNeo4jQueryResult** (producer) Constant: [`QUERY_RESULT`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#QUERY_RESULT) | The text of the Cypher query that the operation ran, set by CREATE\_NODE, DELETE\_NODE, ADD\_OR\_DELETE\_NODE\_WITH\_CYPHER\_QUERY, CREATE\_VECTOR\_INDEX, DROP\_VECTOR\_INDEX and CREATE\_VECTOR. |  | String |
| **CamelNeo4jQueryResultNodesCreated** (producer) Constant: [`QUERY_RESULT_NODES_CREATED`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#QUERY_RESULT_NODES_CREATED) | The number of nodes that the query created. Set by the operations that set CamelNeo4jQueryResult. |  | Integer |
| **CamelNeo4jQueryResultNodesDeleted** (producer) Constant: [`QUERY_RESULT_NODES_DELETED`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#QUERY_RESULT_NODES_DELETED) | The number of nodes that the query deleted. Set by the operations that set CamelNeo4jQueryResult. |  | Integer |
| **CamelNeo4jQueryResultContainsUpdates** (producer) Constant: [`QUERY_RESULT_CONTAINS_UPDATES`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#QUERY_RESULT_CONTAINS_UPDATES) | Whether the query changed the database: created or deleted nodes, relationships, indexes or constraints, set properties, or added or removed labels. Set by the operations that set CamelNeo4jQueryResult. |  | Boolean |
| **CamelNeo4jQueryResultRelationshipsCreated** (producer) Constant: [`QUERY_RESULT_RELATIONSHIPS_CREATED`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#QUERY_RESULT_RELATIONSHIPS_CREATED) | The number of relationships that the query created. Set by the operations that set CamelNeo4jQueryResult. |  | Integer |
| **CamelNeo4jQueryResultRelationshipsDeleted** (producer) Constant: [`QUERY_RESULT_RELATIONSHIPS_DELETED`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#QUERY_RESULT_RELATIONSHIPS_DELETED) | The number of relationships that the query deleted. Set by the operations that set CamelNeo4jQueryResult. |  | Integer |
| **CamelNeo4jQueryResultRetrieveSize** (producer) Constant: [`QUERY_RETRIEVE_SIZE`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#QUERY_RETRIEVE_SIZE) | The number of records that RETRIEVE\_NODES, RETRIEVE\_NODES\_AND\_UPDATE\_WITH\_CYPHER\_QUERY or VECTOR\_SIMILARITY\_SEARCH retrieved. |  | Integer |
| **CamelNeo4jQueryResultListNeo4jNodes** (producer) Constant: [`QUERY_RETRIEVE_LIST_NEO4J_NODES`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#QUERY_RETRIEVE_LIST_NEO4J_NODES) | The records that RETRIEVE\_NODES, RETRIEVE\_NODES\_AND\_UPDATE\_WITH\_CYPHER\_QUERY or VECTOR\_SIMILARITY\_SEARCH retrieved, as the Records of the Neo4j driver, with all their columns. |  | List |
| **CamelNeo4jVectorEmbeddingId** (producer) Constant: [`VECTOR_ID`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#VECTOR_ID) | The id of the node that CREATE\_VECTOR creates when the body is not a Neo4jEmbedding. A random UUID when not set. |  | String |
| **CamelNeo4jLabel** (producer) Constant: [`LABEL`](https://javadoc.io/doc/org.apache.camel/camel-neo4j/latest/org/apache/camel/component/neo4j/Neo4jHeaders.html#LABEL) | **Deprecated** Label for the Node - used when inserting from Embeddings. Deprecation note: Not used: the producer does not read this header. CREATE\_VECTOR takes the label of the node from the label option, and Embedding when the option is not set. |  | String |

## Message Body

The message body at each side of the Neo4j component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
What the operation of the operation option or the CamelNeo4jOperation header needs: CREATE\_NODE the properties of the node as a Map or as JSON text (bytes, a stream, a POJO or no body fail); the two Cypher operations the query as text (bytes or a stream are read as text); CREATE\_VECTOR a Neo4jEmbedding, or the text with the float\[\] vector in the CamelLangChain4jEmbeddingsVector header; VECTOR\_SIMILARITY\_SEARCH a Neo4jEmbedding, a float\[\], or a List or an array of numbers (text or no body fail). The other operations do not use the body.

-   With `operation=CREATE_NODE`: `map` or `text`
    
-   With `operation=RETRIEVE_NODES_AND_UPDATE_WITH_CYPHER_QUERY`: `text`
    
-   With `operation=ADD_OR_DELETE_NODE_WITH_CYPHER_QUERY`: `text`
    
-   With `operation=CREATE_VECTOR`: `pojo` or `text`
    
-   With `operation=VECTOR_SIMILARITY_SEARCH`: `pojo` or `list`
    
-   With `operation=DELETE_NODE`: `any`
    
-   With `operation=RETRIEVE_NODES`: `any`
    
-   With `operation=CREATE_VECTOR_INDEX`: `any`
    
-   With `operation=DROP_VECTOR_INDEX`: `any`
    





 |
| **Producer output** | `list` or `unchanged` | 

RETRIEVE\_NODES, RETRIEVE\_NODES\_AND\_UPDATE\_WITH\_CYPHER\_QUERY and VECTOR\_SIMILARITY\_SEARCH give a List of Maps (empty when none), the properties of each node found, with the Records of the driver in the CamelNeo4jQueryResultListNeo4jNodes header. A record of a Cypher query whose first column is not a node is a Map of its columns, and VECTOR\_SIMILARITY\_SEARCH adds the score of each node under the score key. The other operations leave the body unchanged, with the counts in the CamelNeo4jQueryResult headers.

-   With `operation=RETRIEVE_NODES`: `list` (`java.util.List<java.util.Map<java.lang.String, java.lang.Object>>`)
    
-   With `operation=RETRIEVE_NODES_AND_UPDATE_WITH_CYPHER_QUERY`: `list` (`java.util.List<java.util.Map<java.lang.String, java.lang.Object>>`)
    
-   With `operation=VECTOR_SIMILARITY_SEARCH`: `list` (`java.util.List<java.util.Map<java.lang.String, java.lang.Object>>`)
    
-   With `operation=CREATE_NODE`: `unchanged`
    
-   With `operation=DELETE_NODE`: `unchanged`
    
-   With `operation=ADD_OR_DELETE_NODE_WITH_CYPHER_QUERY`: `unchanged`
    
-   With `operation=CREATE_VECTOR_INDEX`: `unchanged`
    
-   With `operation=DROP_VECTOR_INDEX`: `unchanged`
    
-   With `operation=CREATE_VECTOR`: `unchanged`
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).