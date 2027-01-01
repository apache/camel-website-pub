# Neo4j

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Neo4j component provides support for Neo4j graph database.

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

## URI format

```
neo4j:name[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (19) | [Component Options](#_generated_component) (20) | [Message Headers](#_generated_headers) (12) | [Message Body](#_generated_body)

Where **name** is the database name.

The `operation` option of the endpoint, or the `CamelNeo4jOperation` header, selects the operation, such as `neo4j:test?operation=RETRIEVE_NODES`. The header, when set, wins over the option, so one endpoint can also run several operations. Without either, the producer fails.

## Connect and log in

Set the server and the login once, in `application.properties`. All endpoints use them:

```properties
camel.component.neo4j.databaseUrl = neo4j://neo4j.example.com:7687
camel.component.neo4j.username = neo4j
camel.component.neo4j.password = {{env:NEO4J_PASSWORD}}
```

For TLS, use `neo4j+s://` in the address.

There are two other ways to log in: `token` for single sign-on, and `kerberosAuthTicket`. When several are set, `kerberosAuthTicket` wins, then `token`.

With a wrong password, the route starts, and the first message fails: `The client is unauthorized due to authentication failure`.

## Graph database usage - simple operations

### Create a Node

To create a node in a database named `test`, define the body as a string containing the JSON body. Use the operation `CREATE_NODE`. The URI endpoint should contain also specify the label and the alias. A message without a body fails with an `InvalidPayloadException`.

_Java-only: ProducerTemplate test API_

```java
var body = "{\"name\": \"Alice\", \"email\": \"alice@example.com\", \"age\": 30}";

Exchange result = fluentTemplate.to("neo4j:test?alias=u1&label=User")
        .withBodyAs(body, String.class)
        .withHeader("CamelNeo4jOperation", Neo4Operation.CREATE_NODE)
        .request(Exchange.class);
```

### Create a Node with properties

To create a node in a database named `test` with properties, define the body as a Map containing the properties and values. Use the operation `CREATE_NODE`. The URI endpoint should contain also specify the label and the alias.

_Java-only: ProducerTemplate test API with \`Map.of()\`_

```java
Map<String, Object> params = Map.of(
        "name", "Bob",
        "email", "bob@example.com",
        "age", 25);

Exchange result = fluentTemplate.to("neo4j:test?alias=u2&label=User")
        .withBodyAs(params, Map.class)
        .withHeader("CamelNeo4jOperation", Neo4Operation.CREATE_NODE)
        .request(Exchange.class);
```

### Retrieve Node

To retrieve a node in a database named `test`. Define the header `CamelNeo4jMatchProperties` as a JSON object with the properties to match. Use the operation `RETRIEVE_NODES`. The URI endpoint should also specify the label and the alias. The response is a List of Map<String, Object>. Each map represents the list of properties of a single node.

_Java-only: ProducerTemplate test API_

```java
Exchange result = fluentTemplate.to("neo4j:test?alias=u&label=User")
        .withHeader("CamelNeo4jOperation", Neo4Operation.RETRIEVE_NODES)
        .withHeader("CamelNeo4jMatchProperties", "{\"name\": \"Alice\"}")
        .request(Exchange.class);
```

To retrieve all nodes with label=`User`, use the same request without specifying any `CamelNeo4jMatchProperties`.

_Java-only: ProducerTemplate test API_

```java
Exchange result = fluentTemplate.to("neo4j:test?alias=u&label=User")
        .withHeader("CamelNeo4jOperation", Neo4Operation.RETRIEVE_NODES)
        .request(Exchange.class);
```

### Delete Node

To delete a node in a database named `test`. Define the header `CamelNeo4jMatchProperties` as a JSON object with the properties to match. Use the operation `DELETE_NODE`. The URI endpoint should also specify the label and the alias.

_Java-only: ProducerTemplate test API_

```java
Exchange result = fluentTemplate.to("neo4j:test?alias=u&label=User")
        .withHeader("CamelNeo4jOperation", Neo4Operation.DELETE_NODE)
        .withHeader("CamelNeo4jMatchProperties", "{\"name\": \"Alice\"}")
        .request(Exchange.class);
```

### Delete Node with relationships

If a node has relationships, it won’t be deleted unless we either delete the relationships or delete it with detached relationships. To delete a node with detached relationships, set the option `detachRelationship` to `true`.

_Java-only: ProducerTemplate test API_

```java
Exchange result = fluentTemplate.to("neo4j:test?alias=u&label=User&detachRelationship=true")
        .withHeader("CamelNeo4jOperation", Neo4Operation.DELETE_NODE)
        .withHeader("CamelNeo4jMatchProperties", "{\"name\": \"Alice\"}")
        .request(Exchange.class);
```

### The operations in a route

In a route, the `operation` option or the `CamelNeo4jOperation` header selects the operation. The first route below creates a node from a JSON body, and the second finds the nodes whose `name` is the message body:

```yaml
- route:
    from:
      uri: direct:createUser
      steps:
        - setHeader:
            name: CamelNeo4jOperation
            expression:
              constant:
                expression: CREATE_NODE
        - to:
            uri: neo4j:test
            parameters:
              alias: u1
              label: User
- route:
    from:
      uri: direct:findUser
      steps:
        - setHeader:
            name: CamelNeo4jOperation
            expression:
              constant:
                expression: RETRIEVE_NODES
        - setHeader:
            name: CamelNeo4jMatchProperties
            expression:
              simple:
                expression: '{"name": "${body}"}'
        - to:
            uri: neo4j:test
            parameters:
              alias: u
              label: User
        - log:
            message: "Found: ${body}"
```

## Graph database usage - use Cypher Queries

### Create / Delete Nodes with a Cypher query

To create or delete nodes with a Cypher query in a database named `test`, set the Cypher query in the body. Use the operation `ADD_OR_DELETE_NODE_WITH_CYPHER_QUERY`. The operation can be used too to create multiple nodes and relationships between nodes.

_Java-only: ProducerTemplate test API_

```java
var cypherQuery = "CREATE (u3:User {name: 'Charlie', email: 'charlie@example.com', age: 35})";
Exchange result = fluentTemplate.to("neo4j:test")
        .withHeader("CamelNeo4jOperation", Neo4Operation.ADD_OR_DELETE_NODE_WITH_CYPHER_QUERY)
        .withBodyAs(cypherQuery, String.class)
        .request(Exchange.class);
```

_Java-only: ProducerTemplate test API_

```java
var cypherQuery = "MATCH (u:User {name: 'Bob'}) DELETE u";
Exchange result = fluentTemplate.to("neo4j:test")
        .withHeader("CamelNeo4jOperation", Neo4Operation.ADD_OR_DELETE_NODE_WITH_CYPHER_QUERY)
        .withBodyAs(cypherQuery, String.class)
        .request(Exchange.class);
```

### Retrieve / Update nodes with a Cypher query

To retrieve or update nodes with Cypher Query in a database named `test`, set the Cypher query in the body. Use the operation `RETRIEVE_NODES_AND_UPDATE_WITH_CYPHER_QUERY`.

The operation is the same as `ADD_OR_DELETE_NODE_WITH_CYPHER_QUERY`, except that it returns a list of retrieved or updated nodes represented as `Map<String, Object>`.

When the first column that the query returns is a node, each `Map` holds the properties of that node. Otherwise, such as for `MATCH (u:User) RETURN u.name AS name, u.age AS age` or a `count(*)`, each `Map` holds the columns of one record by name, such as `{name=Ethan, age=41}`. The `CamelNeo4jQueryResultListNeo4jNodes` header has the records of the Neo4j driver, with all their columns.

_Java-only: ProducerTemplate test API with string concatenation_

```java
var cypherQuery = "MATCH "
        + "(u:User {name: 'Ethan'})"
        + "SET u.age=41 "
        + "RETURN u";

Exchange result = fluentTemplate.to("neo4j:test")
        .withBodyAs(cypherQuery, String.class)
        .withHeader("CamelNeo4jOperation", Neo4Operation.RETRIEVE_NODES_AND_UPDATE_WITH_CYPHER_QUERY)
        .request(Exchange.class);
```

## Vector database embeddings usage

### Create a vector index

To use Neo4j as a Vector database, we must create first a vector index for a label.

To create a vector index in a database named `test`, use the operation `CREATE_VECTOR_INDEX`. The URI endpoint should also specify the label, the alias, the vector index name and the dimension of embeddings.

_Java-only: ProducerTemplate test API_

```java
Exchange result = fluentTemplate.to("neo4j:test?vectorIndexName=movieIdx&alias=m&label=Movie&dimension=2")
        .withHeader("CamelNeo4jOperation", Neo4Operation.CREATE_VECTOR_INDEX)
        .request(Exchange.class);
```

### Drop a vector index

To drop a vector index in a database named `test`, use the operation `DROP_VECTOR_INDEX`. The URI endpoint should contain also specify the vector index name.

_Java-only: ProducerTemplate test API_

```java
Exchange result = fluentTemplate.to("neo4j:test?vectorIndexName=movieIdx")
        .withHeader("CamelNeo4jOperation", Neo4Operation.DROP_VECTOR_INDEX)
        .request(Exchange.class);
```

### Create a vector

To create a vector in a database named `test`, use the operation `CREATE_VECTOR`. The URI endpoint should also specify the label, the alias and the vector index name. Put the vector array in the `CamelLangChain4jEmbeddingsVector` header, and the corresponding text in the body. The `id` can be generated by Camel Neo4j.

Camel Neo4j will create the node and store the vector as an `embedding` property, the text as `text` property and the ``id`as `id`` property.

_Java-only: ProducerTemplate test API with `float[]` vector_

```java
Exchange result = fluentTemplate.to("neo4j:test?vectorIndexName=myIndex&label=Test&alias=t")
        .withHeader("CamelNeo4jOperation", Neo4Operation.CREATE_VECTOR)
        .withHeader("CamelNeo4jVectorEmbeddingId", "1")
        .withHeader("CamelLangChain4jEmbeddingsVector", new float[] { 10.8f, 10.6f })
        .withBody("Hello World!")
        .request(Exchange.class);
```

### Similarity search

To perform a similarity search using vectors in a database named `test`, use the operation `VECTOR_SIMILARITY_SEARCH`. The URI endpoint should also specify the label, the alias and the vector index name.

The body is the vector to search for: a `Neo4jEmbedding`, a `float[]`, or a `List` or an array of numbers, such as a `List<Double>`. Another body, such as text, or a message without a body, fails with an `InvalidPayloadException`.

The result is a List of `Map<String, Object>`: the properties of each node found, and its similarity score as a `Double` under the `score` key (it replaces a property of the node named `score`). The `CamelNeo4jQueryResultListNeo4jNodes` header has the records of the Neo4j driver, with the `node` and `score` columns.

_Java-only: ProducerTemplate test API with `List.of()` vector_

```java
Exchange result = fluentTemplate.to("neo4j:test?vectorIndexName=myIndex&label=Test&alias=t")
        .withHeader("CamelNeo4jOperation", Neo4Operation.VECTOR_SIMILARITY_SEARCH)
        .withBody(List.of(0.75f, 0.65f))
        .request(Exchange.class);
```

## Generate Embeddings with Langchain4j-embeddings

You can generate embeddings with an Embedding Models using the camel Lancghain4j Embeddings components. Camel Neo4j introduces a DataType `neo4j:embeddings` that automates the transformations of the Lancghain4j embeddings to Neo4j vectors.

The `label` option sets the label of the nodes that `CREATE_VECTOR` creates (`Embedding` when it is not set). The deprecated `CamelNeo4jLabel` header is not used.

Example of a camel Route that create embeddings with Camel Langchain4j Embeddings, and ingest them into Neo4j database.

**Java**

```java
from("direct:in")
    .to("langchain4j-embeddings:test")
    .setHeader("CamelNeo4jOperation").constant(Neo4Operation.CREATE_VECTOR)
    .transformDataType(new DataType("neo4j:embeddings"))
    .to("neo4j:neo4j?vectorIndexName=myIndex&label=Test");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:in
      steps:
        - to:
            uri: langchain4j-embeddings:test
        - setHeader:
            name: CamelNeo4jOperation
            expression:
              constant:
                expression: CREATE_VECTOR
        - transformDataType:
            toType: neo4j:embeddings
        - to:
            uri: neo4j:neo4j
            parameters:
              vectorIndexName: myIndex
              label: Test
```

## Similarity Search for LangChain4j RAG

You can enhance the Camel LangChain4j chat RAG experience by integrating Neo4j similarity search with Camel Neo4j DataTypes.

To achieve this, use the `neo4j:embeddings` DataType to generate embeddings from the prompt. These embeddings will then be utilized for the similarity search operation.

Next, use the `neo4j:rag` DataType to convert the retrieved embeddings into a List<String> for RAG. This list can be directly used with the `LangChain4jRagAggregatorStrategy` from the LangChain4j chat component. Each element is the `text` property of a node: a value of another type, such as a number, is converted to a String, and a node without the property gives an empty String.

> **Note**
> The retrieved embeddings must be ingested in Neo4j as LangChain4j embeddings.

Example of a camel Route that performs a similarity search in the Vector index, using a string and returning a list of strings

**Java**

```java
from("direct:search")
    .to("langchain4j-embeddings:test")
    .transformDataType(new DataType("neo4j:embeddings"))
    .setHeader("CamelNeo4jOperation", constant(Neo4Operation.VECTOR_SIMILARITY_SEARCH))
    .to("neo4j:neo4j?vectorIndexName=myIndex&label=Test")
    .transformDataType(new DataType("neo4j:rag"));
```

**YAML**

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: langchain4j-embeddings:test
        - transformDataType:
            toType: neo4j:embeddings
        - setHeader:
            name: CamelNeo4jOperation
            expression:
              constant:
                expression: VECTOR_SIMILARITY_SEARCH
        - to:
            uri: neo4j:neo4j
            parameters:
              vectorIndexName: myIndex
              label: Test
        - transformDataType:
            toType: neo4j:rag
```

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