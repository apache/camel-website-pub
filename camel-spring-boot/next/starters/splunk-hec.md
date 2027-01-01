# Splunk HEC

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Send events to Splunk using the HTTP Event Collector (HEC).

## What’s inside

-   [Splunk HEC component](../../../components/next/splunk-hec-component.md), URI syntax: `splunk-hec:splunkURL`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-splunk-hec-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 5 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.splunk-hec.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.splunk-hec.enabled | Whether to enable auto configuration of the splunk-hec component. This is enabled by default. |  | Boolean |
| camel.component.splunk-hec.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.splunk-hec.ssl-context-parameters | The SSL configuration (such as the trust store) for the HTTPS connections of all the endpoints. An endpoint can override it with its own sslContextParameters. The option is a org.apache.camel.support.jsse.SSLContextParameters type. |  | SSLContextParameters |
| camel.component.splunk-hec.use-global-ssl-context-parameters | Enable usage of global SSL context parameters. | false | Boolean |