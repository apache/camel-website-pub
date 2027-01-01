# Cron

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Trigger events at the times of a cron expression, using a cron implementation such as camel-quartz or camel-spring.

## What’s inside

-   [Cron component](../../../components/next/cron-component.md), URI syntax: `cron:name`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-cron-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 4 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.cron.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.cron.bridge-error-handler | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | Boolean |
| camel.component.cron.cron-service | The CamelCronService to use. When set, it is the name of a CamelCronService bean in the registry, or the id of a classpath cron service (quartz for camel-quartz, spring for camel-spring). The component fails to start when neither matches. When not set, the only CamelCronService in the registry is used, or else the one from a classpath module. |  | String |
| camel.component.cron.enabled | Whether to enable auto configuration of the cron component. This is enabled by default. |  | Boolean |