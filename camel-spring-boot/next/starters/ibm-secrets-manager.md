# IBM Secrets Manager

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Create, get, update, list and delete secrets in IBM Cloud Secrets Manager.

## What’s inside

-   [IBM Secrets Manager component](../../../components/next/ibm-secrets-manager-component.md), URI syntax: `ibm-secrets-manager:label`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ibm-secrets-manager-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 3 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.ibm-secrets-manager.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.ibm-secrets-manager.enabled | Whether to enable auto configuration of the ibm-secrets-manager component. This is enabled by default. |  | Boolean |
| camel.component.ibm-secrets-manager.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |