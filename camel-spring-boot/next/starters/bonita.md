# Bonita

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Start cases of processes in a remote Bonita engine through its REST API.

## What’s inside

-   [Bonita component](../../../components/next/bonita-component.md), URI syntax: `bonita:operation`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-bonita-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 4 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.bonita.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.bonita.enabled | Whether to enable auto configuration of the bonita component. This is enabled by default. |  | Boolean |
| camel.component.bonita.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.bonita.use-global-ssl-context-parameters | Enable usage of global SSL context parameters, for the endpoints with the https protocol that have no sslContextParameters of their own. | false | Boolean |