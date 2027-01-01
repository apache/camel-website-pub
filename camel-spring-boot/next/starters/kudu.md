# Kudu

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Insert, update, upsert, delete and scan rows of Apache Kudu tables, and create tables.

## What’s inside

-   [Kudu component](../../../components/next/kudu-component.md), URI syntax: `kudu:host:port/tableName`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-kudu-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 4 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.kudu.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.kudu.enabled | Whether to enable auto configuration of the kudu component. This is enabled by default. |  | Boolean |
| camel.component.kudu.kudu-client | To use a custom org.apache.kudu.client.KuduClient for all the endpoints of this component. When it is set or autowired, the endpoints do not create a client for the host and port of their URI, and do not shut the client down when they stop. The option is a org.apache.kudu.client.KuduClient type. |  | KuduClient |
| camel.component.kudu.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |