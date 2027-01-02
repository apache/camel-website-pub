# Large Payloads

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Camel can move files of many gigabytes with little memory. But with the default settings, some components and some steps load the whole message into memory, and the application stops with an `OutOfMemoryError`. This page shows what to change.

![Three ways to download a file of 600 MB with HTTP and write it to a file, with a Java heap of 160 MB. With the defaults, the whole body is kept in memory, and the application stops with an OutOfMemoryError. With spooling, the body is copied to a temporary file on disk: it works, and the body can be read many times. With stream caching off and disableStreamCache=true, the body goes straight through without a copy: it works, and the body can be read only once.](_images/large-payloads-ways.svg)

## In Short

1.  Use the streaming option of the component, such as `streamDownload=true` for SFTP. See the [table of the components](#_components).
    
2.  Turn on [spooling to disk](#_stream_caching). Or turn stream caching off for the route.
    
3.  Do not make a `String` of the body, such as with `log("${body}")`. See [Steps That Load the Whole Body](#_route_steps_that_load_the_whole_body).
    
4.  Run with the `prod` [profile](profiles.md). See [The dev Profile](#_the_dev_profile).
    

This is what we got with a file of 600 MB, and a Java heap of 160 MB:

  
| Route | Settings | Result |
| --- | --- | --- |
| Download with [HTTP](../components/4.22.x/http-component.md), write to a file | Defaults | `OutOfMemoryError` |
| Spooling | Works |
| `disableStreamCache=true`, and stream caching off for the route | Works |
| Upload to [Platform HTTP](../components/4.22.x/platform-http-component.md), write to a file | Defaults | Status 413 |
| `useStreaming=true` | `OutOfMemoryError` |
| `useStreaming=true` and spooling | Works |

## Example

This route downloads a large file, without a copy in memory or on disk:

**Java**

```java
from("timer:download?repeatCount=1")
    .streamCache("false")
    .to("http:localhost:8099/big.bin?disableStreamCache=true")
    .to("file:downloads?fileName=big.bin");
```

**XML**

```xml
<route streamCache="false">
  <from uri="timer:download?repeatCount=1"/>
  <to uri="http:localhost:8099/big.bin?disableStreamCache=true"/>
  <to uri="file:downloads?fileName=big.bin"/>
</route>
```

**YAML**

```yaml
- route:
    streamCache: false
    from:
      uri: timer:download
      parameters:
        repeatCount: 1
      steps:
        - to:
            uri: http:localhost:8099/big.bin
            parameters:
              disableStreamCache: true
        - to:
            uri: file:downloads
            parameters:
              fileName: big.bin
```

More routes are [below](#_examples).

## The dev Profile

`camel run` uses the `dev` [profile](profiles.md), and there Camel keeps the last messages for tools, such as `camel trace`. From a large body that is a file or a cached stream, it reads only the start. But it reads other bodies as a whole into memory, such as an XML source, or a remote file with `streamDownload=true` when stream caching is off for the route. There are two ways out:

-   Use the `prod` profile, with `camel run --profile=prod`.
    
-   Keep the `dev` profile, and set `camel.trace.standby = false` in `application.properties`. Or set `camel.trace.bodyMaxChars = -1` to have the messages without their body.
    

## Stream Caching

[Stream caching](stream-caching.md) is enabled by default, but spooling to disk is **not**. When a message body is a stream, such as an `InputStream` returned by a component, stream caching copies it into a re-readable cache the next time a processor needs the body. Without spooling, that cache is kept in memory, so a stream of several gigabytes ends up in the heap.

For routes that handle large payloads, choose one of the following:

-   Enable spooling, so bodies above the spool threshold (128 KB by default) are cached in a temporary file:
    
    ```properties
    camel.main.streamCachingSpoolEnabled = true
    # a volume with room for the largest payload times the number of concurrent exchanges
    camel.main.streamCachingSpoolDirectory = /data/camel-spool
    ```
    
    The body can then be read many times, for example by redelivery, and the heap stays bounded. The cost is one full copy of the payload to the spool directory. In containers, make sure the spool directory is writable and large enough.
    
-   Disable stream caching for the route, so the stream is passed from component to component as-is:
    
    ```java
    from("sftp:...?streamDownload=true")
        .streamCache("false")
        .to("http:...");
    ```
    
    Nothing is copied, but the body can only be read once. Do not use steps that read the body again, such as redelivery, a `choice` on the body, `multicast`, `wireTap` or `recipientList`.
    

A body that is a file (`java.io.File`, `java.nio.file.Path`, or the file of the [File](../components/4.22.x/file-component.md) component) is not cached, as it can already be read many times. Keeping a large payload as a file is often the cheapest option.

## Steps That Load the Whole Body

Even when the components stream, the following steps load the whole body into memory:

-   converting the body to a `String` or `byte[]`, for example with `convertBodyTo(String.class)`
    
-   using `${body}` in a [Simple](../components/4.22.x/languages/simple-language.md) expression, including `.log("${body}")`
    
-   unmarshalling the whole body with a data format, such as JSON or XML
    
-   the tools of the [dev profile](#_the_dev_profile), the [Tracer](tracer.md) and the [Backlog Tracer](tracer.md#_keep_messages_for_a_tool), when the body is not a file or a cached stream
    
-   the [Split](../components/4.22.x/eips/split-eip.md) EIP without `streaming()`
    
-   the binding of the [Rest DSL](rest-dsl.md) when `bindingMode` is not `off`: it reads the whole request body as a `String` before the route runs, also when the verb has no `type`. Keep `bindingMode` at `off` (the default) for a service that receives large bodies
    

To process a large file record by record, split it in streaming mode. With `group`, each message has many lines:

**Java**

```java
from("file:inbox")
    .split().tokenize("\n", 1000).streaming()
        .to("direct:orders")
    .end();
```

**XML**

```xml
<route>
  <from uri="file:inbox"/>
  <split streaming="true">
    <tokenize token="\n" group="1000"/>
    <to uri="direct:orders"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      steps:
        - split:
            streaming: true
            expression:
              tokenize:
                token: "\n"
                group: "1000"
            steps:
              - to:
                  uri: direct:orders
```

## Data Formats

When a route marshals with any data format, Camel writes the result into a stream cache. The same happens when a route unmarshals with the [GZip Deflater](../components/4.22.x/dataformats/gzipDeflater-dataformat.md), [Zip Deflater](../components/4.22.x/dataformats/zipDeflater-dataformat.md), [Zip File](../components/4.22.x/dataformats/zipFile-dataformat.md), [Tar File](../components/4.22.x/dataformats/tarFile-dataformat.md), [Crypto](../components/4.22.x/dataformats/crypto-dataformat.md) or [PGP](../components/4.22.x/dataformats/pgp-dataformat.md) data formats. With spooling enabled, a large result is written to a temporary file. Without spooling the whole result is kept in memory, and a result larger than about 2 GB fails, as that is the maximum size of a Java byte array. With stream caching disabled, the result is always a byte array.

The GZip Deflater, Zip Deflater, Zip File and Tar File data formats stop unmarshalling with an `IOException` when the decompressed data is larger than `maxDecompressedSize`. The default is 1073741824 bytes (1 GB). Raise it for larger content, or set it to `-1` for no limit.

A zip or tar file with many entries can be split into one message per entry, with `usingIterator=true` and the Split EIP in streaming mode. Each entry is copied into a stream cache of its own, and `maxDecompressedSize` applies to each entry.

## Components

The following table describes how the most common components handle large payloads, and which options make them stream. When a stream is received, stream caching applies to it as described above.

  
| Component | Receiving (consumer, download) | Sending (producer, upload) |
| --- | --- | --- |
| [File](../components/4.22.x/file-component.md) | The body is the file; it is not read until it is used. | A `File` or `InputStream` body is streamed to the file. With `charset`, the body is converted while it is written. |
| [FTP](../components/4.22.x/ftp-component.md), [SFTP](../components/4.22.x/sftp-component.md), [SMB](../components/4.22.x/smb-component.md) | By default the whole file is loaded into memory. Set `streamDownload=true` to receive an `InputStream`, or `localWorkDirectory` to download to a local file first (the body is then a file). | A `File` or `InputStream` body is streamed. With `charset`, the body is converted while it is uploaded. |
| [SCP](../components/4.22.x/scp-component.md) | Not supported. | The scp protocol sends the size of the file before its content. A file, or a stream whose length is known (a stream cache), is streamed. Text is converted to bytes in memory. Otherwise the body is copied first to find its length: with stream caching and spooling enabled the copy is a temporary file, otherwise it is in memory. This includes a file that the file consumer reads with `charset`, as the length of the converted content is not known. |
| [AWS S3](../components/4.22.x/aws2-s3-component.md) | By default (`includeBody=true`) the whole object is loaded into memory. Set `includeBody=false` to receive the object stream, and `autocloseBody=true` to close it when the exchange is done. | A file, or a stream whose length is known (a stream cache, or the `CamelAwsS3ContentLength` header), is uploaded as a stream. Otherwise the body is copied first to find its length: with stream caching and spooling enabled the copy is a temporary file, otherwise it is in memory. Use `multiPartUpload=true` to upload large objects in parts. With a `partSize` below 2 GiB, a stream of unknown length is then not copied first, but uploaded part by part as it is read, holding one part (`partSize` bytes) in memory. |
| [Azure Storage Blob](../components/4.22.x/azure-storage-blob-component.md), [Azure Storage Data Lake](../components/4.22.x/azure-storage-datalake-component.md) | The blob is received as a stream. With `fileDir`, the blob is downloaded to a file. | Same as AWS S3. For blobs, the length can also be given with the `CamelAzureStorageBlobBlobUploadSize` header. |
| [Google Storage](../components/4.22.x/google-storage-component.md) | With `includeBody=true` the object is copied into a stream cache (a temporary file when spooling is enabled). With `downloadFileName`, the object is downloaded to a file. | Same as AWS S3. The length can also be given with the `CamelGoogleCloudStorageContentLength` header. |
| [MinIO](../components/4.22.x/minio-component.md), [IBM Cloud Object Storage](../components/4.22.x/ibm-cos-component.md) | MinIO loads the whole object into memory when the body is included. | Same as AWS S3. |
| [HTTP](../components/4.22.x/http-component.md) | The response is copied into a stream cache (a temporary file when spooling is enabled). With `disableStreamCache=true` the producer returns the raw response stream, which the route’s stream caching then handles; disable stream caching on the route to pass it on without any copy. | A `File` or `InputStream` body is streamed. A `Content-Encoding: gzip` request header compresses the whole body in memory. |
| [Platform HTTP](../components/4.22.x/platform-http-component.md) | By default the whole request body is loaded into memory. Multipart file uploads are written to temporary files, and a single uploaded file becomes the body. With `useStreaming=true` the request body is written into a stream cache as it arrives (a temporary file when spooling is enabled), and the route starts once the whole request is received. | A `File` or `InputStream` response body is streamed to the client. |
| [Servlet](../components/4.22.x/servlet-component.md), [Jetty](../components/4.22.x/jetty-component.md) | The request body is copied into a stream cache (a temporary file when spooling is enabled) before the route starts. With `disableStreamCache=true` the body is the raw request stream, which the route’s stream caching then handles; disable stream caching on the route to pass it on without any copy. Jetty writes the parts of a multipart request to files in `filesLocation`, above `fileSizeThreshold` (0 by default, so every part), and limits them with `maxFileSize` and `maxRequestSize`. | A stream response body is streamed to the client with chunked transfer encoding. With `chunked=false` the whole body is copied first, to set the `Content-Length` header. |
| [Undertow](../components/4.22.x/undertow-component.md) | By default the whole request body is loaded into memory. With `useStreaming=true` the body is the request stream, which the route’s stream caching then handles. | By default the whole request body and the whole response are loaded into memory. With `useStreaming=true` an `InputStream` body is sent with chunked transfer encoding, and the response body is a stream, which must be read or closed to release the connection. |
| [Vert.x HTTP](../components/4.22.x/vertx-http-component.md) | The whole response is loaded into memory. | The whole request body is loaded into memory, unless it is a Vert.x `ReadStream`. |

### Platform HTTP Request Size Limits

The size of an uploaded request is limited by the runtime:

-   Camel Main and the Camel CLI: `camel.server.maxBodySize`. When it is not set, the Vert.x default of 10 MB applies. With `useStreaming=true` this limit does not apply, so limit the size of requests in front of Camel if needed.
    
-   Quarkus: `quarkus.http.limits.max-body-size`, and the `quarkus.http.body.*` options for file uploads. See the Quarkus documentation.
    
-   Spring Boot: `spring.servlet.multipart.max-file-size` and `spring.servlet.multipart.max-request-size` for multipart uploads. See the Spring Boot documentation.
    

On Camel Main, the Camel CLI and Quarkus, `useStreaming=true` does not accept multipart requests; use a separate endpoint for multipart uploads.

### Rest DSL

The [Rest DSL](rest-dsl.md) creates a route for each operation, from the HTTP consumer to the endpoint in `to`, usually a `direct` route. Both routes use stream caching, unless it is turned off. To stream a large request through an operation:

-   set `streamCache` to `false` on the operation, and on the route that it calls;
    
-   set the streaming option of the HTTP consumer with `endpointProperty` of the rest configuration, such as `disableStreamCache=true` for Servlet and Jetty, or `useStreaming=true` for Platform HTTP;
    
-   keep the binding mode of the operation `off` (the default). The `json`, `xml` and `auto` binding modes read the whole request body as a `String`.
    

**XML**

```xml
<camel>
  <restConfiguration component="servlet">
    <endpointProperty key="disableStreamCache" value="true"/>
  </restConfiguration>
  <rest path="/files">
    <put path="/{name}" streamCache="false">
      <to uri="direct:upload"/>
    </put>
  </rest>
  <route streamCache="false">
    <from uri="direct:upload"/>
    <to uri="file:/data/uploads?fileName=${header.name}"/>
  </route>
</camel>
```

**YAML**

```yaml
- restConfiguration:
    component: servlet
    endpointProperty:
      - key: disableStreamCache
        value: "true"
- rest:
    path: /files
    put:
      - path: "/{name}"
        streamCache: false
        to:
          uri: direct:upload
- route:
    streamCache: false
    from:
      uri: direct:upload
      steps:
        - to:
            uri: file:/data/uploads
            parameters:
              fileName: "${header.name}"
```

The Java DSL of the Rest DSL has no method for the `streamCache` option of an operation. In Java, turn stream caching off for the whole CamelContext (`camel.main.streamCachingEnabled = false`), and turn it on with `streamCache("true")` for the routes that need it.

## More Examples

### From SFTP to HTTP

Receive the remote file as a stream and send it on without copying it:

```java
from("sftp:host/inbox?username=...&streamDownload=true")
    .streamCache("false")
    .to("http:backend/upload");
```

The HTTP producer sends the stream with chunked transfer encoding. Alternatively, keep stream caching and set `localWorkDirectory` on the SFTP endpoint, so the file is downloaded to disk and the body is a file.

### From Platform HTTP to AWS S3

Multipart uploads are written to temporary files by the HTTP server, and the uploaded file is then sent to S3 from disk:

```java
from("platform-http:/upload?httpMethodRestrict=POST")
    .setHeader(AWS2S3Constants.KEY, header(Exchange.FILE_NAME))
    .to("aws2-s3:my-bucket");
```

Raise the request size limit of the runtime, as described above.

For a raw request body (not multipart), enable spooling and use `useStreaming=true`:

```java
from("platform-http:/upload?httpMethodRestrict=PUT&useStreaming=true")
    .to("aws2-s3:my-bucket?keyName=upload.bin");
```

The request is written to the spool directory while it is received, and S3 uploads it from there with its known length.

### From AWS S3 to SFTP

Receive the object as a stream and upload it without copying it:

```java
from("aws2-s3:my-bucket?includeBody=false&autocloseBody=true")
    .streamCache("false")
    .setHeader(Exchange.FILE_NAME, header(AWS2S3Constants.KEY))
    .to("sftp:host/outbox?username=...");
```