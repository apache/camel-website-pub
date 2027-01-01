# Huawei Cloud Image Recognition

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Recognize celebrities and tag the objects, scenes and concepts in images with Huawei Cloud Image Recognition.

## What’s inside

-   [Huawei Cloud Image Recognition component](../../../components/next/hwcloud-imagerecognition-component.md), URI syntax: `hwcloud-imagerecognition:operation`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-huaweicloud-imagerecognition-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 3 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.hwcloud-imagerecognition.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.hwcloud-imagerecognition.enabled | Whether to enable auto configuration of the hwcloud-imagerecognition component. This is enabled by default. |  | Boolean |
| camel.component.hwcloud-imagerecognition.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |