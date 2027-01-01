# DuckDB

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Execute SQL statements and queries, insert rows and bulk load files into DuckDB, the in-process analytical SQL database.

## What’s inside

-   [DuckDB component](../../../components/next/duckdb-component.md), URI syntax: `duckdb:databasePath`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-duckdb-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 5 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.duckdb.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.duckdb.database-path | The database of the endpoints whose URI has no database path: :memory: for an in-memory database, or the path of a database file. Not used when jdbcUrl or a DataSource is set. | :memory: | String |
| camel.component.duckdb.enabled | Whether to enable auto configuration of the duckdb component. This is enabled by default. |  | Boolean |
| camel.component.duckdb.jdbc-url | The JDBC URL of the database, such as jdbc:duckdb:/data/analytics.db, that the endpoints use instead of the URL built from databasePath. The jdbcUrl option of an endpoint overrides it. |  | String |
| camel.component.duckdb.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |