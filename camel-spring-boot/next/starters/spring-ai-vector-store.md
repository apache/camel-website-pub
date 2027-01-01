# Spring AI Vector Store

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Store, delete and search documents in a vector database with Spring AI.

## What’s inside

-   [Spring AI Vector Store component](../../../components/next/spring-ai-vector-store-component.md), URI syntax: `spring-ai-vector-store:storeId`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-ai-vector-store-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 10 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.spring-ai-vector-store.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.spring-ai-vector-store.configuration | The configuration that the endpoints start from. Each endpoint uses a copy, so its own options replace the options of this configuration. The option is a org.apache.camel.component.springai.vectorstore.SpringAiVectorStoreConfiguration type. |  | SpringAiVectorStoreConfiguration |
| camel.component.spring-ai-vector-store.enabled | Whether to enable auto configuration of the spring-ai-vector-store component. This is enabled by default. |  | Boolean |
| camel.component.spring-ai-vector-store.filter-expression | The filter on the metadata of the documents for SIMILARITY\_SEARCH, in the portable filter expression syntax of Spring AI, for example country == 'UK' && year >= 2020. The CamelSpringAiVectorStoreFilterExpression header replaces this option. Only SIMILARITY\_SEARCH uses it: DELETE does not delete by filter, and fails without ids. |  | String |
| camel.component.spring-ai-vector-store.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.spring-ai-vector-store.operation | The operation that the producer performs: ADD adds documents, which the vector store embeds; UPSERT writes documents with their vectors as they are, and replaces a document with the same id; DELETE deletes documents by id; SIMILARITY\_SEARCH finds the documents most similar to a query. The CamelSpringAiVectorStoreOperation header replaces this option. | add | SpringAiVectorStoreOperation |
| camel.component.spring-ai-vector-store.search-by-vector | Whether SIMILARITY\_SEARCH of a float\[\] body, such as the vector of spring-ai-embeddings, searches with this vector. By default it searches for the text of the CamelSpringAiEmbeddingInputText header, which the vector store embeds again. The vector store must support the search with a vector, and the vector must come from the same embedding model as the stored vectors. | false | Boolean |
| camel.component.spring-ai-vector-store.similarity-threshold | The minimum similarity score, from 0 to 1, of the documents that SIMILARITY\_SEARCH returns. The default 0.0 accepts all documents. The CamelSpringAiVectorStoreSimilarityThreshold header replaces this option. |  | Double |
| camel.component.spring-ai-vector-store.top-k | The maximum number of documents that SIMILARITY\_SEARCH returns. The value must not be negative. The CamelSpringAiVectorStoreTopK header replaces this option. | 5 | Integer |
| camel.component.spring-ai-vector-store.vector-store | The Spring AI org.springframework.ai.vectorstore.VectorStore that the producer uses, such as a Qdrant or PGvector vector store. For ADD and for SIMILARITY\_SEARCH of a text, the vector store embeds the text with its own embedding model. The option is a org.springframework.ai.vectorstore.VectorStore type. |  | VectorStore |