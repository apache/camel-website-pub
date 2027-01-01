# IBM Watson Discovery

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The IBM Watson Discovery component provides document understanding and intelligent search capabilities using [IBM Watson Discovery](https://www.ibm.com/cloud/watson-discovery).

Prerequisites

You must have a valid IBM Cloud account and have provisioned a Watson Discovery service instance with a project.

-   **Category**: AI, Cloud
-   **Use it as**: Producer only (`to`)
-   **Status**: Stable, since Camel 4.16
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/ibm-watson-discovery.md), [Quarkus](../../camel-quarkus/next/reference/extensions/ibm-watson-discovery.md) (JVM and native)
-   **Secrets**: [`apiKey`](#_endpoint_query_option_apiKey)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-ibm-watson-discovery</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ibm-watson-discovery-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-ibm-watson-discovery</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-ibm-watson-discovery` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

## URI Format

```
ibm-watson-discovery:label[?options]
```

Jump to: [Endpoint Options](#_generated_endpoint) (8) | [Component Options](#_generated_component) (9) | [Message Headers](#_generated_headers) (11) | [Message Body](#_generated_body)

Where `label` is a logical name for the endpoint.

Required IBM Watson Discovery component options

You must provide the `apiKey` for authentication, `projectId` for your Watson Discovery project, and optionally the `serviceUrl` for your Watson service instance.

## Usage

### IBM Watson Discovery

This component integrates with IBM Watson Discovery service to perform intelligent document search, natural language querying, and document management operations.

### Authentication

IBM Watson services use IBM Cloud IAM (Identity and Access Management) for authentication. You need to provide:

-   `apiKey`: Your IBM Cloud API key
    
-   `projectId`: Your Watson Discovery project ID
    
-   `serviceUrl`: The endpoint URL for your Watson service instance (optional, defaults to the public endpoint)
    

You can find your service credentials and project ID in the IBM Cloud console.

### Operations

1.  `query` - Perform natural language queries against your document collections
    
2.  `listCollections` - List all collections in your project
    
3.  `createCollection` - Create a new document collection
    
4.  `deleteCollection` - Delete a collection
    
5.  `addDocument` - Add a document to a collection
    
6.  `updateDocument` - Update an existing document
    
7.  `deleteDocument` - Delete a document from a collection
    

## Examples

### Query Documents

Search for documents using natural language:

**Java**

```java
from("direct:search")
    .setBody(constant("What is artificial intelligence?"))
    .to("ibm-watson-discovery:default?apiKey=RAW(yourApiKey)&projectId=yourProjectId&operation=query")
    .process(exchange -> {
        QueryResponse response = exchange.getIn().getBody(QueryResponse.class);
        System.out.println("Found " + response.getMatchingResults() + " results");
        response.getResults().forEach(result -> {
            System.out.println("Document: " + result);
        });
    });
```

**YAML**

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - setBody:
            expression:
              constant:
                expression: "What is artificial intelligence?"
        - to:
            uri: ibm-watson-discovery:default
            parameters:
              apiKey: RAW(yourApiKey)
              projectId: yourProjectId
              operation: query
        - log:
            message: "Found ${body.matchingResults} results"
```

### Query with Filters

Apply filters to narrow down search results:

**Java**

```java
from("direct:searchFiltered")
    .process(exchange -> {
        exchange.getIn().setBody("cloud computing");
        exchange.getIn().setHeader(WatsonDiscoveryConstants.FILTER, "enriched_text.entities.type:Company");
        exchange.getIn().setHeader(WatsonDiscoveryConstants.COUNT, 10);
    })
    .to("ibm-watson-discovery:default?apiKey=RAW(yourApiKey)&projectId=yourProjectId&operation=query");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:searchFiltered
      steps:
        - setBody:
            expression:
              constant:
                expression: "cloud computing"
        - setHeader:
            name: CamelIBMWatsonDiscoveryFilter
            expression:
              constant:
                expression: "enriched_text.entities.type:Company"
        - setHeader:
            name: CamelIBMWatsonDiscoveryCount
            expression:
              constant:
                expression: 10
        - to:
            uri: ibm-watson-discovery:default
            parameters:
              apiKey: RAW(yourApiKey)
              projectId: yourProjectId
              operation: query
```

### List Collections

List all collections in your project:

**Java**

```java
from("direct:listCollections")
    .to("ibm-watson-discovery:default?apiKey=RAW(yourApiKey)&projectId=yourProjectId&operation=listCollections")
    .process(exchange -> {
        ListCollectionsResponse response = exchange.getIn().getBody(ListCollectionsResponse.class);
        response.getCollections().forEach(collection -> {
            System.out.println("Collection: " + collection.getName() + " (ID: " + collection.getCollectionId() + ")");
        });
    });
```

**YAML**

```yaml
- route:
    from:
      uri: direct:listCollections
      steps:
        - to:
            uri: ibm-watson-discovery:default
            parameters:
              apiKey: RAW(yourApiKey)
              projectId: yourProjectId
              operation: listCollections
        - log:
            message: "Collections: ${body}"
```

### Create Collection

Create a new document collection:

**Java**

```java
from("direct:createCollection")
    .process(exchange -> {
        exchange.getIn().setHeader(WatsonDiscoveryConstants.COLLECTION_NAME, "My Documents");
        exchange.getIn().setHeader(WatsonDiscoveryConstants.COLLECTION_DESCRIPTION, "Collection for project documents");
    })
    .to("ibm-watson-discovery:default?apiKey=RAW(yourApiKey)&projectId=yourProjectId&operation=createCollection")
    .process(exchange -> {
        CollectionDetails collection = exchange.getIn().getBody(CollectionDetails.class);
        System.out.println("Created collection with ID: " + collection.getCollectionId());
    });
```

**YAML**

```yaml
- route:
    from:
      uri: direct:createCollection
      steps:
        - setHeader:
            name: CamelIBMWatsonDiscoveryCollectionName
            expression:
              constant:
                expression: "My Documents"
        - setHeader:
            name: CamelIBMWatsonDiscoveryCollectionDescription
            expression:
              constant:
                expression: "Collection for project documents"
        - to:
            uri: ibm-watson-discovery:default
            parameters:
              apiKey: RAW(yourApiKey)
              projectId: yourProjectId
              operation: createCollection
        - log:
            message: "Created collection: ${body.collectionId}"
```

### Add Document

Add a document to a collection:

**Java**

```java
from("file:input?noop=true")
    .process(exchange -> {
        exchange.getIn().setHeader(WatsonDiscoveryConstants.COLLECTION_ID, "your-collection-id");
        exchange.getIn().setHeader(WatsonDiscoveryConstants.DOCUMENT_FILENAME, exchange.getIn().getHeader(Exchange.FILE_NAME));
        exchange.getIn().setHeader(WatsonDiscoveryConstants.DOCUMENT_CONTENT_TYPE, "application/pdf");
        // Body is already the file InputStream
    })
    .to("ibm-watson-discovery:default?apiKey=RAW(yourApiKey)&projectId=yourProjectId&operation=addDocument")
    .process(exchange -> {
        String documentId = exchange.getIn().getHeader(WatsonDiscoveryConstants.DOCUMENT_ID, String.class);
        System.out.println("Added document with ID: " + documentId);
    });
```

**YAML**

```yaml
- route:
    from:
      uri: file:input
      parameters:
        noop: true
      steps:
        - setHeader:
            name: CamelIBMWatsonDiscoveryCollectionId
            expression:
              constant:
                expression: "your-collection-id"
        - setHeader:
            name: CamelIBMWatsonDiscoveryDocumentFilename
            expression:
              simple:
                expression: "${header.CamelFileName}"
        - setHeader:
            name: CamelIBMWatsonDiscoveryDocumentContentType
            expression:
              constant:
                expression: "application/pdf"
        - to:
            uri: ibm-watson-discovery:default
            parameters:
              apiKey: RAW(yourApiKey)
              projectId: yourProjectId
              operation: addDocument
        - log:
            message: "Added document: ${header.CamelIBMWatsonDiscoveryDocumentId}"
```

### Delete Document

Delete a document from a collection:

**Java**

```java
from("direct:deleteDoc")
    .process(exchange -> {
        exchange.getIn().setHeader(WatsonDiscoveryConstants.COLLECTION_ID, "your-collection-id");
        exchange.getIn().setHeader(WatsonDiscoveryConstants.DOCUMENT_ID, "document-to-delete");
    })
    .to("ibm-watson-discovery:default?apiKey=RAW(yourApiKey)&projectId=yourProjectId&operation=deleteDocument")
    .log("Document deleted successfully");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deleteDoc
      steps:
        - setHeader:
            name: CamelIBMWatsonDiscoveryCollectionId
            expression:
              constant:
                expression: "your-collection-id"
        - setHeader:
            name: CamelIBMWatsonDiscoveryDocumentId
            expression:
              constant:
                expression: "document-to-delete"
        - to:
            uri: ibm-watson-discovery:default
            parameters:
              apiKey: RAW(yourApiKey)
              projectId: yourProjectId
              operation: deleteDocument
        - log:
            message: "Document deleted successfully"
```

### Custom Service URL

If your Watson service is in a specific region, specify the service URL:

**Java**

```java
from("direct:search")
    .to("ibm-watson-discovery:default?apiKey=RAW(yourApiKey)&projectId=yourProjectId&serviceUrl=https://api.us-south.discovery.watson.cloud.ibm.com&operation=query");
```

**YAML**

```yaml
- route:
    from:
      uri: direct:search
      steps:
        - to:
            uri: ibm-watson-discovery:default
            parameters:
              apiKey: RAW(yourApiKey)
              projectId: yourProjectId
              serviceUrl: "https://api.us-south.discovery.watson.cloud.ibm.com"
              operation: query
```

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The IBM Watson Discovery endpoint is configured using URI syntax:

```
ibm-watson-discovery:label
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **label** (producer) | **Required** A free-form name of the endpoint, which only identifies it in the endpoint URI. The producer does not use it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **projectId** (common) | **Required** The ID of the IBM Watson Discovery project that every operation acts on, as shown on the Integrate and deploy page of the project. Starting the endpoint fails without it. |  | String |
| **serviceUrl** (common) | The URL of the IBM Watson Discovery service instance, as shown in its service credentials, such as [https://api.us-south.discovery.watson.cloud.ibm.com/instances/{instance-id}](https://api.us-south.discovery.watson.cloud.ibm.com/instances/{instance-id}). When not set, the IBM Watson SDK takes it from its external configuration (such as the DISCOVERY\_URL environment variable), or else uses [https://api.us-south.discovery.watson.cloud.ibm.com](https://api.us-south.discovery.watson.cloud.ibm.com). |  | String |
| **version** (common) | The version of the IBM Watson Discovery v2 API to use: a release date in YYYY-MM-DD format, sent as the version query parameter of every request. | 2023-03-31 | String |
| **collectionId** (producer) | The ID of the collection to act on, used when the CamelIBMWatsonDiscoveryCollectionId header is not set. deleteCollection, addDocument, updateDocument and deleteDocument fail without one. query searches only this collection, or all the collections of the project when none is set. listCollections and createCollection do not use it. |  | String |
| **operation** (producer) | 
The operation to perform. query runs a natural language query on the project, listCollections lists the collections of the project, createCollection creates the collection named by the CamelIBMWatsonDiscoveryCollectionName header, and deleteCollection deletes a collection. addDocument uploads the message body as a new document of a collection, updateDocument replaces the document of the CamelIBMWatsonDiscoveryDocumentId header (or adds one with that ID), and deleteDocument deletes that document. The CamelIBMWatsonDiscoveryOperation header overrides it, and processing a message fails when neither is set.

Enum values:

-   query
    
-   listCollections
    
-   createCollection
    
-   deleteCollection
    
-   addDocument
    
-   updateDocument
    
-   deleteDocument
    





 |  | WatsonDiscoveryOperations |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **apiKey** (security) | **Required** The IBM Cloud API key to authenticate with. The IamAuthenticator of the IBM Cloud SDK exchanges it for an IAM access token. Starting the endpoint fails without it. |  | String |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.ibm-watson-discovery.`

All 9 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **projectId** (common) | **Required** The ID of the IBM Watson Discovery project that every operation acts on, as shown on the Integrate and deploy page of the project. Starting the endpoint fails without it. |  | String |
| **serviceUrl** (common) | The URL of the IBM Watson Discovery service instance, as shown in its service credentials, such as [https://api.us-south.discovery.watson.cloud.ibm.com/instances/{instance-id}](https://api.us-south.discovery.watson.cloud.ibm.com/instances/{instance-id}). When not set, the IBM Watson SDK takes it from its external configuration (such as the DISCOVERY\_URL environment variable), or else uses [https://api.us-south.discovery.watson.cloud.ibm.com](https://api.us-south.discovery.watson.cloud.ibm.com). |  | String |
| **version** (common) | The version of the IBM Watson Discovery v2 API to use: a release date in YYYY-MM-DD format, sent as the version query parameter of every request. | 2023-03-31 | String |
| **collectionId** (producer) | The ID of the collection to act on, used when the CamelIBMWatsonDiscoveryCollectionId header is not set. deleteCollection, addDocument, updateDocument and deleteDocument fail without one. query searches only this collection, or all the collections of the project when none is set. listCollections and createCollection do not use it. |  | String |
| **configuration** (producer) | The configuration that the endpoints of this component start from. Each endpoint gets a copy of it, and the options of the endpoint replace its values. |  | WatsonDiscoveryConfiguration |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **operation** (producer) | 
The operation to perform. query runs a natural language query on the project, listCollections lists the collections of the project, createCollection creates the collection named by the CamelIBMWatsonDiscoveryCollectionName header, and deleteCollection deletes a collection. addDocument uploads the message body as a new document of a collection, updateDocument replaces the document of the CamelIBMWatsonDiscoveryDocumentId header (or adds one with that ID), and deleteDocument deletes that document. The CamelIBMWatsonDiscoveryOperation header overrides it, and processing a message fails when neither is set.

Enum values:

-   query
    
-   listCollections
    
-   createCollection
    
-   deleteCollection
    
-   addDocument
    
-   updateDocument
    
-   deleteDocument
    





 |  | WatsonDiscoveryOperations |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **apiKey** (security) | **Required** The IBM Cloud API key to authenticate with. The IamAuthenticator of the IBM Cloud SDK exchanges it for an IAM access token. Starting the endpoint fails without it. |  | String |

## Message Headers

The IBM Watson Discovery component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelIBMWatsonDiscoveryOperation** (producer) Constant: [`OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#OPERATION) | 
The operation to perform, which overrides the operation option.

Enum values:

-   query
    
-   listCollections
    
-   createCollection
    
-   deleteCollection
    
-   addDocument
    
-   updateDocument
    
-   deleteDocument
    





 |  | WatsonDiscoveryOperations |
| **CamelIBMWatsonDiscoveryQuery** (producer) Constant: [`QUERY`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#QUERY) | The natural language query of the query operation. When not set, the message body is the query; a blank query fails. |  | String |
| **CamelIBMWatsonDiscoveryCount** (producer) Constant: [`COUNT`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#COUNT) | The number of results that the query operation returns. When not set, the default query settings of the project apply. |  | Integer |
| **CamelIBMWatsonDiscoveryFilter** (producer) Constant: [`FILTER`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#FILTER) | A filter in the Discovery Query Language for the query operation, such as enriched\_text.entities.type:Company. It runs before the natural language query, so only the documents that match it are searched. |  | String |
| **CamelIBMWatsonDiscoveryCollectionId** (producer) Constant: [`COLLECTION_ID`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#COLLECTION_ID) | The ID of the collection to act on, which overrides the collectionId option. The query operation then searches only this collection. |  | String |
| **CamelIBMWatsonDiscoveryCollectionName** (producer) Constant: [`COLLECTION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#COLLECTION_NAME) | The name of the collection that the createCollection operation creates. Required by createCollection. |  | String |
| **CamelIBMWatsonDiscoveryCollectionDescription** (producer) Constant: [`COLLECTION_DESCRIPTION`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#COLLECTION_DESCRIPTION) | The description of the collection that the createCollection operation creates. |  | String |
| **CamelIBMWatsonDiscoveryDocumentId** (producer) Constant: [`DOCUMENT_ID`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#DOCUMENT_ID) | The ID of the document that the updateDocument and deleteDocument operations act on; both fail without it. The addDocument operation sets it to the ID of the added document. |  | String |
| **CamelIBMWatsonDiscoveryDocumentFile** (producer) Constant: [`DOCUMENT_FILE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#DOCUMENT_FILE) | The content of the document that the addDocument and updateDocument operations upload, converted to an InputStream. When not set, the message body is uploaded. |  | InputStream |
| **CamelIBMWatsonDiscoveryDocumentFilename** (producer) Constant: [`DOCUMENT_FILENAME`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#DOCUMENT_FILENAME) | The filename of the document that the addDocument and updateDocument operations upload, document when not set. |  | String |
| **CamelIBMWatsonDiscoveryDocumentContentType** (producer) Constant: [`DOCUMENT_CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-ibm-watson-discovery/latest/org/apache/camel/component/ibm/watson/discovery/WatsonDiscoveryConstants.html#DOCUMENT_CONTENT_TYPE) | The content type of the document that the addDocument and updateDocument operations upload, such as application/pdf or application/json; application/octet-stream when not set. |  | String |

## Message Body

The message body at each side of the IBM Watson Discovery component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Producer input** | `any` | 
The natural language query for query, read as text unless the CamelIBMWatsonDiscoveryQuery header gives it: no body fails, and a Map is sent as its toString(). addDocument and updateDocument upload the body as the document, with the CamelIBMWatsonDiscoveryDocumentFilename and CamelIBMWatsonDiscoveryDocumentContentType headers (document and application/octet-stream when not set): no body or a Map fails. The other operations do not read the body.

-   With `operation=addDocument`: `text`, `bytes`, `stream` or `file`
    
-   With `operation=updateDocument`: `text`, `bytes`, `stream` or `file`
    





 |
| **Producer output** | `pojo` | 

The response of the IBM Watson SDK, such as the QueryResponse of a query; converted to text, it is its JSON. addDocument also sets the document ID in the CamelIBMWatsonDiscoveryDocumentId header. deleteCollection gives the text Collection deleted successfully.

-   With `operation=query`: `pojo` (`com.ibm.watson.discovery.v2.model.QueryResponse`)
    
-   With `operation=listCollections`: `pojo` (`com.ibm.watson.discovery.v2.model.ListCollectionsResponse`)
    
-   With `operation=createCollection`: `pojo` (`com.ibm.watson.discovery.v2.model.CollectionDetails`)
    
-   With `operation=deleteCollection`: `text` (`java.lang.String`)
    
-   With `operation=addDocument`: `pojo` (`com.ibm.watson.discovery.v2.model.DocumentAccepted`)
    
-   With `operation=updateDocument`: `pojo` (`com.ibm.watson.discovery.v2.model.DocumentAccepted`)
    
-   With `operation=deleteDocument`: `pojo` (`com.ibm.watson.discovery.v2.model.DeleteDocumentResponse`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).