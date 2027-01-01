# GZip Deflater

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Compress and decompress messages using java.util.zip.GZIP\*Stream

## What’s inside

-   [GZip Deflater data format](../../../components/4.22.x/dataformats/gzipDeflater-dataformat.md)
    
-   [Zip Deflater data format](../../../components/4.22.x/dataformats/zipDeflater-dataformat.md)
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-zip-deflater-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 3 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.dataformat.gzip-deflater.enabled | Whether to enable auto configuration of the gzipDeflater data format. This is enabled by default. |  | Boolean |
| camel.dataformat.zip-deflater.compression-level | Compression level to use (0-9). -1 is default compression, 0 is no compression, and 9 is the best compression. | \-1 | Integer |
| camel.dataformat.zip-deflater.enabled | Whether to enable auto configuration of the zipDeflater data format. This is enabled by default. |  | Boolean |