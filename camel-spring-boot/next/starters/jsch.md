# SCP

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Copy files to remote hosts using the secure copy protocol (SCP).

## What’s inside

-   [SCP component](../../../components/next/scp-component.md), URI syntax: `scp:host:port/directoryName`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-jsch-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 6 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.scp.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.scp.enabled | Whether to enable auto configuration of the scp component. This is enabled by default. |  | Boolean |
| camel.component.scp.health-check-consumer-enabled | Used for enabling or disabling all consumer based health checks from this component | true | Boolean |
| camel.component.scp.health-check-producer-enabled | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | Boolean |
| camel.component.scp.lazy-start-producer | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | Boolean |
| camel.component.scp.verbose-logging | Whether to log the INFO messages of JSch at INFO level. JSch logs much at INFO level, so by default the component logs these messages at DEBUG level. The component passes the JSch log messages, with the \[JSCH\] prefix, to its own logger. | false | Boolean |