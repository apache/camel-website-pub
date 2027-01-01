# Syslog

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Marshall SyslogMessages to RFC3164 and RFC5424 messages and back

## What’s inside

-   [Syslog data format](../../../components/4.22.x/dataformats/syslog-dataformat.md)
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-syslog-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 1 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.dataformat.syslog.enabled | Whether to enable auto configuration of the syslog data format. This is enabled by default. |  | Boolean |