# PostgreSQL Replication Slot

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Poll for PostgreSQL Write-Ahead Log (WAL) records using Streaming Replication Slots.

## What’s inside

-   [PostgreSQL Replication Slot component](../../../components/4.22.x/pg-replication-slot-component.md), URI syntax: `pg-replication-slot:host:port/database/slot:outputPlugin`
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-pg-replication-slot-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 5 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.component.pg-replication-slot.autowired-enabled | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | Boolean |
| camel.component.pg-replication-slot.bridge-error-handler | Allows for bridging the consumer to the Camel routing Error Handler, which mean any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | Boolean |
| camel.component.pg-replication-slot.enabled | Whether to enable auto configuration of the pg-replication-slot component. This is enabled by default. |  | Boolean |
| camel.component.pg-replication-slot.health-check-consumer-enabled | Used for enabling or disabling all consumer based health checks from this component | true | Boolean |
| camel.component.pg-replication-slot.health-check-producer-enabled | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | Boolean |