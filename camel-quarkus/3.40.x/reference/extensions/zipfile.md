# Zip File

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since0.2.0 Native since0.2.0

Compression and decompress streams using java.util.zip.Zip\*Stream

## What’s inside

-   [Zip File data format](../../../../components/4.22.x/dataformats/zipFile-dataformat.md)
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-zipfile)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-zipfile</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Usage

### Reading ZSTD compressed ZIP entries

Reading ZIP entries compressed with the ZSTD method requires the optional `com.github.luben:zstd-jni` library. It is not added to the classpath by this extension, so you must add it to your application yourself.

```xml
<dependency>
    <groupId>com.github.luben</groupId>
    <artifactId>zstd-jni</artifactId>
</dependency>
```