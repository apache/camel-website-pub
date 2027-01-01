# Dynamic Router

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Dynamic Router component routes exchanges to recipients, and the recipients (and their rules) may change at runtime.

## What’s inside

-   [Dynamic Router component](../../../components/4.22.x/dynamic-router-component.md), URI syntax: `dynamic-router:channel`
    
-   [Dynamic Router Control component](../../../components/4.22.x/dynamic-router-control-component.md), URI syntax: `dynamic-router-control:controlAction`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-dynamic-router-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 6 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.dynamic-router-control.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.dynamic-router-control.enabled | Whether to enable auto configuration of the dynamic-router-control component. This is enabled by default. |  | Boolean |
| camel.component.dynamic-router-control.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.dynamic-router.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.dynamic-router.enabled | Whether to enable auto configuration of the dynamic-router component. This is enabled by default. |  | Boolean |
| camel.component.dynamic-router.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |