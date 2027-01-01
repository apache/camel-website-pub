# Spring JDBC

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Execute the SQL statement of the message body on a database through a JDBC DataSource, using the connection of the current Spring transaction when there is one.

## What’s inside

-   [Spring JDBC component](../../../components/next/spring-jdbc-component.md), URI syntax: `spring-jdbc:dataSourceName`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-spring-jdbc-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 4 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.spring-jdbc.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.spring-jdbc.connection-strategy | A custom ConnectionStrategy for all the endpoints of this component, that gets the java.sql.Connection from the DataSource (the default calls DataSource.getConnection()) and tells whether the connection takes part in a transaction: the producer does not commit or roll back such a connection, and gives it back with ConnectionStrategy.releaseConnection (the default closes it). Do not set it with the spring-jdbc component, whose strategy takes part in Spring transactions. The option is a org.apache.camel.component.jdbc.ConnectionStrategy type. |  | ConnectionStrategy |
| camel.component.spring-jdbc.enabled | Whether to enable auto configuration of the spring-jdbc component. This is enabled by default. |  | Boolean |
| camel.component.spring-jdbc.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |