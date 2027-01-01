# Minio

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

JVM since1.5.0 Native since1.6.0 ⚠️Deprecated

Store and retrieve objects in MinIO or another Amazon S3 compatible object storage.

## What’s inside

-   [Minio component](../../../../components/next/minio-component.md), URI syntax: `minio:bucketName`
    

Please refer to the above link for usage and configuration details.

## Maven coordinates

[Create a new project with this extension on code.quarkus.io](https://code.quarkus.io/?extension-search=camel-quarkus-minio)

Or add the coordinates to your existing project:

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-minio</artifactId>
</dependency>
```

Check the [User guide](../../user-guide/index.md) for more information about writing Camel Quarkus applications.

## Additional Camel Quarkus configuration

There are two different configuration approaches:

-   Minio client can be defined via quarkus properties leveraging the Quarkiverse Minio (see [documentation](https://docs.quarkiverse.io/quarkus-minio/dev/index.html#_configuration_reference)). Camel will autowire client into the Minio component. This configuration allows definition of only one minio client, therefore it isn’t possible to define several different minio endpoints, which run together.
    
-   Provide client/clients for camel registry (e.g. CDI producer/bean) and reference them from endpoint.
    

```
minio:foo?minioClient=#minioClient
```