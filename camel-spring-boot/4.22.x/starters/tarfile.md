# Tar File

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Archive files into tarballs or extract files from tarballs

## What’s inside

-   [Tar File data format](../../../components/4.22.x/dataformats/tarFile-dataformat.md)
    

Please refer to the above links for usage and configuration details.

## Maven coordinates

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-tarfile-starter</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

The starter supports 5 options, which are listed below.

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| camel.dataformat.tar-file.allow-empty-directory | Whether to allow getting the iterator even if the directory is empty, when the tar file has more than one entry. | false | Boolean |
| camel.dataformat.tar-file.enabled | Whether to enable auto configuration of the tarFile data format. This is enabled by default. |  | Boolean |
| camel.dataformat.tar-file.max-decompressed-size | The maximum decompressed size of a tar file (in bytes). An IOException is thrown if the decompressed size exceeds this amount. Set to -1 to disable. | 1073741824 | Long |
| camel.dataformat.tar-file.preserve-path-elements | Whether to preserve path elements when the file name contains path elements in the tar file. | false | Boolean |
| camel.dataformat.tar-file.using-iterator | Whether to use an iterator to split tar entries when the tar file has more than one entry, for use with the splitter EIP in streaming mode. | false | Boolean |