# Lucene

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Perform inserts or queries against Apache Lucene databases.

## What’s inside

-   [Lucene component](../../../components/4.22.x/lucene-component.md), URI syntax: `lucene:host:operation`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-lucene-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 8 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.lucene.analyzer | An Analyzer builds TokenStreams, which analyze text. It thus represents a policy for extracting index terms from text. The value for analyzer can be any class that extends the abstract class org.apache.lucene.analysis.Analyzer. Lucene also offers a rich set of analyzers out of the box. The option is a org.apache.lucene.analysis.Analyzer type. |  | Analyzer |
| camel.component.lucene.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.lucene.config | To use a shared lucene configuration. The option is a org.apache.camel.component.lucene.LuceneConfiguration type. |  | LuceneConfiguration |
| camel.component.lucene.enabled | Whether to enable auto configuration of the lucene component. This is enabled by default. |  | Boolean |
| camel.component.lucene.index-dir | A file system directory in which index files are created upon analysis of the document by the specified analyzer |  | File |
| camel.component.lucene.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.lucene.max-hits | An integer value that limits the result set of the search operation |  | Integer |
| camel.component.lucene.src-dir | An optional directory containing files to be used to be analyzed and added to the index at producer startup. |  | File |