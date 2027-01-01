# IBM Watson Language

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Perform natural language processing using IBM Watson Natural Language Understanding

## What’s inside

-   [IBM Watson Language component](../../../components/4.22.x/ibm-watson-language-component.md), URI syntax: `ibm-watson-language:label`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-ibm-watson-language-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 15 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.ibm-watson-language.analyze-categories | Enable category classification | false | Boolean |
| camel.component.ibm-watson-language.analyze-concepts | Enable concept extraction | false | Boolean |
| camel.component.ibm-watson-language.analyze-emotion | Enable emotion analysis | false | Boolean |
| camel.component.ibm-watson-language.analyze-entities | Enable entity extraction | true | Boolean |
| camel.component.ibm-watson-language.analyze-keywords | Enable keyword extraction | true | Boolean |
| camel.component.ibm-watson-language.analyze-sentiment | Enable sentiment analysis | true | Boolean |
| camel.component.ibm-watson-language.api-key | The IBM Cloud API key for authentication |  | String |
| camel.component.ibm-watson-language.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.ibm-watson-language.configuration | Component configuration. The option is a org.apache.camel.component.ibm.watson.language.WatsonLanguageConfiguration type. |  | WatsonLanguageConfiguration |
| camel.component.ibm-watson-language.enabled | Whether to enable auto configuration of the ibm-watson-language component. This is enabled by default. |  | Boolean |
| camel.component.ibm-watson-language.health-check-consumer-enabled | Used for enabling or disabling all consumer based health checks from this component | true | Boolean |
| camel.component.ibm-watson-language.health-check-producer-enabled | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | Boolean |
| camel.component.ibm-watson-language.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.ibm-watson-language.operation | The operation to perform |  | WatsonLanguageOperations |
| camel.component.ibm-watson-language.service-url | The service endpoint URL. If not specified, the default URL will be used. |  | String |