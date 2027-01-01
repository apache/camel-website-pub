# AWS S3 Storage Service

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Read files from [Amazon S3](https://aws.amazon.com/s3), and store files there. It also works with other stores that have the same API, such as MinIO and Dell ECS.

In S3, a file is called an _object_. It is in a _bucket_, and its name is its _key_, such as `invoices/2027/1001.pdf`. There are no real folders: they are only a part of the key.

-   **Category**: Cloud, File
-   **Use it as**: Consumer (`from`) and producer (`to`)
-   **Consumer**: Polls every 500 milliseconds by default, set with [`delay`](#_endpoint_query_option_delay)
-   **Status**: Stable, since Camel 3.2
-   **Runtimes**: Camel Main, [Spring Boot](../../camel-spring-boot/next/starters/aws2-s3.md), [Quarkus](../../camel-quarkus/next/reference/extensions/aws2-s3.md) (JVM and native)
-   **Secrets**: [`accessKey`](#_endpoint_query_option_accessKey), [`secretKey`](#_endpoint_query_option_secretKey), [`sessionToken`](#_endpoint_query_option_sessionToken), [`customerKeyId`](#_endpoint_query_option_customerKeyId)  
    Keep them in [property placeholders](../../manual/using-propertyplaceholder.md) or a [vault](../../manual/security.md#_configuration_security_using_vaults)
-   **Health checks**: [Supported](../../manual/health-check.md)
-   **Run it locally**: `camel infra run aws s3` ([Dev Services](../../manual/camel-jbang-dev-services.md))

Add the component to your project:

**Maven**

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-aws2-s3</artifactId>
</dependency>
```

**Spring Boot**

```xml
<dependency>
    <groupId>org.apache.camel.springboot</groupId>
    <artifactId>camel-aws2-s3-starter</artifactId>
</dependency>
```

**Quarkus**

```xml
<dependency>
    <groupId>org.apache.camel.quarkus</groupId>
    <artifactId>camel-quarkus-aws2-s3</artifactId>
</dependency>
```

**Camel CLI**

Nothing to add. [`camel run`](../../manual/camel-jbang-running.md) downloads `camel-aws2-s3` when a route uses the component.

The version comes from the BOM of your runtime, see [Adding Camel to an existing project](../../manual/getting-started.md#_adding_camel_to_an_existing_project).

Jump to: [Endpoint Options](#_generated_endpoint) (83) | [Component Options](#_generated_component) (64) | [Message Headers](#_generated_headers) (58) | [Message Body](#_generated_body)

## Example

The first route stores each file of the folder `invoices` in a bucket. The second route reads them from there, and moves each one to another bucket when it is done:

**Java**

```java
from("file:invoices")
    .setHeader("CamelAwsS3Key", simple("invoices/${file:name}"))
    .to("aws2-s3:my-bucket");

from("aws2-s3:my-bucket?prefix=invoices/&moveAfterRead=true"
        + "&destinationBucket=my-archive")
    .log("Got ${header.CamelAwsS3Key}")
    .to("bean:invoices?method=pay");
```

**XML**

```xml
<routes>
  <route>
    <from uri="file:invoices"/>
    <setHeader name="CamelAwsS3Key">
      <simple>invoices/${file:name}</simple>
    </setHeader>
    <to uri="aws2-s3:my-bucket"/>
  </route>
  <route>
    <from uri="aws2-s3:my-bucket?prefix=invoices/&amp;moveAfterRead=true&amp;destinationBucket=my-archive"/>
    <log message="Got ${header.CamelAwsS3Key}"/>
    <to uri="bean:invoices?method=pay"/>
  </route>
</routes>
```

**YAML**

```yaml
- route:
    from:
      uri: file:invoices
      steps:
        - setHeader:
            name: CamelAwsS3Key
            expression:
              simple:
                expression: "invoices/${file:name}"
        - to:
            uri: aws2-s3:my-bucket
- route:
    from:
      uri: aws2-s3:my-bucket
      parameters:
        prefix: invoices/
        moveAfterRead: true
        destinationBucket: my-archive
      steps:
        - log:
            message: "Got ${header.CamelAwsS3Key}"
        - to:
            uri: bean:invoices
            parameters:
              method: pay
```

When you store an object, you must give its key, in the header `CamelAwsS3Key` or the option `keyName`. An object with the same key is replaced.

The buckets must exist. For a test, let Camel create them with `autoCreateBucket=true`.

To try it on your machine, start a local S3 with `camel infra run aws s3`, and use the settings for [other stores](#_other_stores).

## What Happens to an Object

> **Warning**
> Camel **deletes each object from the bucket** after your route has read it. To keep it, use `moveAfterRead=true` or `deleteAfterRead=false`.

![How the S3 consumer works. Each poll lists up to 10 objects of the bucket, and gets one after the other for your route. When the route is done, the object is deleted, which is the default, or moved with moveAfterRead=true, or kept with deleteAfterRead=false, and then the next poll reads it again. When the route fails, the object stays in the bucket, and a later poll tries it again](_images/s3-object-life.svg)

With `deleteAfterRead=false`, each poll reads the same objects again. See [Keep the Objects](others/aws2-s3-consumer-examples.md#_keep_the_objects) for what to do about it.

## Connect to S3

Put the settings in `application.properties`, so that they are not in your routes.

### On AWS

On EC2, ECS, EKS or Lambda, your application has a role. Then you need no password:

```properties
camel.component.aws2-s3.use-default-credentials-provider = true
camel.component.aws2-s3.region = eu-west-1
```

It also works on your own machine, when you have logged in with the AWS command line. The AWS library looks in these places, and takes the first one that it finds:

1.  The Java system properties `aws.accessKeyId` and `aws.secretAccessKey`
    
2.  The environment variables `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`
    
3.  A web identity token, as EKS gives it to your application
    
4.  The files of the AWS command line, in the folder `.aws`
    
5.  The role of the ECS container
    
6.  The role of the EC2 machine
    

Without the option `region`, it takes the region from `AWS_REGION` or from these files. The region must be the one of the bucket. With another one, S3 answers `301 Moved Permanently`.

### Other Ways to Log In

 
| You have | Use |
| --- | --- |
| An access key | `access-key` and `secret-key`, such as `camel.component.aws2-s3.secret-key = {{env:S3_SECRET}}` |
| A profile of the AWS command line | `use-profile-credentials-provider = true`, and `profile-credentials-name` for another one than the default |
| A temporary access key | `use-session-credentials = true`, with `access-key`, `secret-key` and `session-token` |

Use only one of these ways. See also the [AWS documentation](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/credentials.html), and [which permissions you need](others/aws2-s3-producer-operations.md#_minimum_iam_permissions).

### Other Stores

For MinIO, Dell ECS, or the local S3 of `camel infra run aws s3`, give the address too. These are the settings for the local one:

```properties
camel.component.aws2-s3.access-key = accesskey
camel.component.aws2-s3.secret-key = secretkey
camel.component.aws2-s3.region = us-east-1
camel.component.aws2-s3.override-endpoint = true
camel.component.aws2-s3.uri-endpoint-override = http://localhost:4566
camel.component.aws2-s3.force-path-style = true
```

With `force-path-style`, the name of the bucket is in the path of the address, as most of these stores want it. A region is always needed, also when the store has none.

### Your Own S3 Client

For settings that Camel does not have, such as timeouts, make an `S3Client` yourself:

```java
@BindToRegistry("myS3Client")
public S3Client myS3Client() {
    return S3Client.builder()
        .region(Region.EU_WEST_1)
        .overrideConfiguration(c -> c.apiCallTimeout(Duration.ofSeconds(30)))
        .build();
}
```

When there is only one, Camel uses it for all your S3 endpoints. Otherwise, name it in the endpoint, with `amazonS3Client=#myS3Client`. The options for the region, the credentials and the address have no effect then.

## More About S3

 
| You want to | See |
| --- | --- |
| Choose which objects to read, move them, read large ones, or read with several applications | [Reading Objects](others/aws2-s3-consumer-examples.md) |
| Store large files, get one object, list, copy or delete objects, make a download link, or encrypt | [Producer Operations](others/aws2-s3-producer-operations.md) |
| Write many small messages, such as from Kafka, to one file | [Streaming Upload](others/aws2-s3-streaming.md) |

## Configuring Options

Set the options of an endpoint in its URI, or as `parameters` in the YAML DSL. Set what all endpoints share, such as a server address or credentials, once on the component, for example in `application.properties`. Keep passwords and other values that change per environment in [property placeholders](../../manual/using-propertyplaceholder.md).

In Java you can also use the type safe [Endpoint DSL](../../manual/Endpoint-dsl.md) and [Component DSL](../../manual/java-dsl-builders.md#_component_dsl).

## Endpoint Options

The AWS S3 Storage Service endpoint is configured using URI syntax:

```
aws2-s3://bucketNameOrArn
```

With the following _path_ and _query_ parameters:

### Path Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **bucketNameOrArn** (common) | **Required** The name of the bucket, or its ARN such as arn:aws:s3:::mybucket, of which the part after the last colon is used as the name. The producer operations evaluate a Simple expression in it, such as $\\{header.bucket}, for each message, and the CamelAwsS3OverrideBucketName header replaces it. |  | String |

### Query Parameters

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autoCreateBucket** (common) | Whether to create the bucket (CreateBucket) when the endpoint starts and HeadBucket answers that it does not exist. With moveAfterRead, the consumer also creates the destinationBucket. When false, a missing bucket is not created, and the operations on it fail. Not used when fileName is set. | false | boolean |
| **delimiter** (common) | The delimiter of the ListObjectsV2 request of the consumer and of the listObjects operation, where the CamelAwsS3Delimiter header replaces it. S3 groups the keys that contain the delimiter after the prefix into common prefixes and does not return them as objects: for example the delimiter / with the prefix logs/ lists only the objects directly under logs/, not those under logs/2024/. |  | String |
| **forcePathStyle** (common) | Whether the S3 client uses path-style requests, with the bucket name in the path of the URL ([https://s3.eu-west-1.amazonaws.com/mybucket/key](https://s3.eu-west-1.amazonaws.com/mybucket/key)), instead of virtual-hosted-style requests, with the bucket name in the host name ([https://mybucket.s3.eu-west-1.amazonaws.com/key](https://mybucket.s3.eu-west-1.amazonaws.com/key)). Many S3-compatible stores used with uriEndpointOverride need it. | false | boolean |
| **ignoreBody** (common) | Whether to get only the metadata of the objects, without their content: the consumer and the getObject operation send a HeadObject request instead of GetObject, set the same headers, and set no body (the consumer) or keep the body (getObject). The headBucket operation then keeps the body too. It takes precedence over includeBody. | false | boolean |
| **overrideEndpoint** (common) | Whether the S3 client sends the requests to the URI of the uriEndpointOverride option instead of the S3 endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (common) | Whether the producer operations take their request from the message body: the request of the AWS SDK for the operation, such as a GetObjectRequest for getObject or a ListObjectsV2Request for listObjects. The upload (no operation), listBuckets, headBucket, headObject, createDownloadLink and createUploadLink do not use it. | false | boolean |
| **policy** (common) | A bucket policy, as JSON, that the endpoint sets on the bucket with PutBucketPolicy when it starts. It is set only when the bucket does not exist yet, after autoCreateBucket created it: the policy of an existing bucket is not changed. |  | String |
| **prefix** (common) | Only the objects whose key begins with this prefix are listed: by the consumer (the Prefix of its ListObjectsV2 request) and by the listObjects operation, where the CamelAwsS3Prefix header replaces it. The removePrefixOnMove option also uses it. |  | String |
| **region** (common) | 
The ID of the AWS region of the S3 client, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). autoCreateBucket creates the bucket in this region. If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   eu-isoe-west-1
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   ca-west-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 |  | String |
| **uriEndpointOverride** (common) | The URI that the S3 client sends the requests to, for example [http://localhost:9000](http://localhost:9000) for a local S3-compatible store. The client uses it only when overrideEndpoint is true, while the presigner of createDownloadLink and createUploadLink uses it whenever it is set. |  | String |
| **customerAlgorithm** (common (advanced)) | The encryption algorithm of SSE-C, used when useCustomerKey is true. S3 supports only AES256. |  | String |
| **customerKeyId** (common (advanced)) | The customer-provided key of SSE-C, used when useCustomerKey is true: the 256-bit key itself, base64-encoded, not an ID. In an endpoint URI, use RAW() around it, as a base64 value can contain + and / characters. |  | String |
| **customerKeyMD5** (common (advanced)) | The base64-encoded 128-bit MD5 digest of the customer-provided key of customerKeyId, which S3 uses to check that it received the key without error. Used when useCustomerKey is true. |  | String |
| **useCustomerKey** (common (advanced)) | Whether to use server-side encryption with a customer-provided key (SSE-C), the key of the customerKeyId, customerKeyMD5 and customerAlgorithm options. The key is sent with the get of each consumed object, and by the producer with PutObject, multipart uploads (also in streaming upload mode), getObject, getObjectRange, headObject and copyObject (for the source and the copy). S3 needs the same key to read an object stored with it. Amazon S3 blocks SSE-C by default on the general purpose buckets created since April 2026 and rejects the uploads with a 403 AccessDenied: allow it on the bucket first, with PutBucketEncryption and BlockedEncryptionTypes set to NONE. | false | boolean |
| **deleteAfterRead** (consumer) | Whether to delete each consumed object from the bucket after its exchange completes successfully. If the exchange fails, the object is not deleted, and a later poll consumes it again. When false, the polls consume the same objects again and again: use the Idempotent Consumer EIP to filter out the duplicates, for example on the CamelAwsS3Key header. With moveAfterRead, the object is deleted after it is copied. | true | boolean |
| **destinationBucket** (consumer) | The bucket that moveAfterRead copies the consumed objects to. The consumer checks at startup that it exists, and creates it when autoCreateBucket is true. |  | String |
| **destinationBucketPrefix** (consumer) | A prefix that moveAfterRead puts before the key of the object in the destinationBucket, for example archive/. It can be a Simple expression, evaluated with the exchange of the object. |  | String |
| **destinationBucketSuffix** (consumer) | A suffix that moveAfterRead appends to the key of the object in the destinationBucket, after its extension, for example .processed. It can be a Simple expression, evaluated with the exchange of the object. |  | String |
| **doneFileName** (consumer) | The key of a done file: when it is set, a poll consumes objects only when an object with this key exists in the bucket (checked with HeadObject at the start of each poll). It is one fixed key, not a pattern. The done file is listed and consumed like the other objects, unless the prefix option leaves it out. |  | String |
| **fileName** (consumer) | The key of the one object to consume. When it is set, each poll gets this object instead of listing the bucket, and the endpoint does not check at startup that the bucket exists (so autoCreateBucket and policy are not applied). |  | String |
| **includeBody** (consumer) | Whether the consumer reads the content of each object into the message body as a byte array, and then closes the object stream. When false, the body is the object stream itself (a ResponseInputStream of the AWS SDK), which holds an HTTP connection of the S3 client until it is closed: autocloseBody closes it when the exchange completes, otherwise the route must close it. ignoreBody takes precedence over this option. | true | boolean |
| **includeFolders** (consumer) | Whether the consumer consumes the folder objects: the zero-byte objects whose key ends with / and the objects whose Content-Type starts with application/x-directory (such as the S3 console creates for a folder). When false, they are skipped and stay in the bucket; zero-byte objects whose key ends with / are skipped before getting or heading them. | true | boolean |
| **maxConnections** (consumer) | **Deprecated** Set the maxConnections parameter in the S3 client configuration. This option is deprecated and has no effect: the S3 client that Camel creates uses the connection pool of the AWS SDK, of 50 connections by default. The consumer gets each object right before routing its exchange, so it does not hold a connection for every object of a poll. To use another pool size, set the amazonS3Client option to an S3 client built with an HTTP client of that size. Deprecation note: This option has no effect and will be removed in a future release. | 60 | int |
| **maxMessagesPerPoll** (consumer) | The maximum number of objects that one poll lists and consumes: the MaxKeys of the ListObjectsV2 request. S3 returns at most 1,000 keys for each request, so 0, a negative number (no limit) or a larger value lists up to 1,000 objects. The next poll continues the listing where the previous one stopped. | 10 | int |
| **moveAfterRead** (consumer) | Whether to copy each consumed object to the destinationBucket after its exchange completes successfully, with the key destinationBucketPrefix + key + destinationBucketSuffix. The object is removed from the bucket only by deleteAfterRead (true by default): with deleteAfterRead false, it is copied, not moved. If the exchange fails, nothing is copied. | false | boolean |
| **removePrefixOnMove** (consumer) | Whether moveAfterRead removes the value of the prefix option from the start of the object key, before it adds destinationBucketPrefix and destinationBucketSuffix: with the prefix demo/notify/ and the destinationBucketPrefix demo/archive/, the object demo/notify/example.txt is copied as demo/archive/example.txt, and without destinationBucketPrefix as example.txt. | false | boolean |
| **sendEmptyMessageWhenIdle** (consumer) | If the polling consumer did not poll any files, you can enable this option to send an empty message (no body) instead. | false | boolean |
| **autocloseBody** (consumer (advanced)) | Whether the consumer closes the object stream when the exchange completes, when includeBody is false and the body is the stream. When false, the route must close the stream, otherwise the HTTP connection that it holds does not go back to the connection pool of the S3 client. Not used when includeBody is true, as the stream is then closed once read. | true | boolean |
| **bridgeErrorHandler** (consumer (advanced)) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **exceptionHandler** (consumer (advanced)) | To let the consumer use a custom ExceptionHandler. Notice if the option bridgeErrorHandler is enabled then this option is not in use. By default the consumer will deal with exceptions, that will be logged at WARN or ERROR level and ignored. |  | ExceptionHandler |
| **exchangePattern** (consumer (advanced)) | 

Sets the exchange pattern when the consumer creates an exchange.

Enum values:

-   InOnly
    
-   InOut
    





 |  | ExchangePattern |
| **inProgressRepository** (consumer (advanced)) | The org.apache.camel.spi.IdempotentRepository of the keys of the objects that are being consumed, so that a poll skips an object that the exchange of an earlier poll is still processing. A key is removed when its exchange completes or fails. By default an in-memory repository of up to 10000 keys. |  | IdempotentRepository |
| **pollStrategy** (consumer (advanced)) | A pluggable org.apache.camel.spi.PollingConsumerPollStrategy allowing you to provide your custom implementation to control error handling usually occurred during the poll operation before an Exchange have been created and being routed in Camel. In other words the error occurred while the polling was gathering information, for instance access to a file network failed so Camel cannot access it to scan for files. The default implementation will log the caused exception at WARN level and ignore it. |  | PollingConsumerPollStrategy |
| **batchMessageNumber** (producer) | The number of messages after which a batch is complete in streaming upload mode: its object is uploaded, and the next message starts a new object. | 10 | int |
| **batchSize** (producer) | The size in bytes after which a batch is complete in streaming upload mode: when the buffered data reaches it, the object is uploaded and the next data starts a new object, so the data of a large message can be split between two objects. | 1000000 | int |
| **bufferSize** (producer) | The number of bytes that the producer reads from the message body at a time in streaming upload mode, when multiPartUpload is false (with multiPartUpload, it reads up to partSize bytes). The batchSize is checked after each read. | 1000000 | int |
| **deleteAfterWrite** (producer) | Whether to delete the local file after it is uploaded, when the message body is a java.io.File (for example from the file component). Bodies of other types are not affected. Not used in streaming upload mode. | false | boolean |
| **keyName** (producer) | The key of the object for the producer operations, used when the CamelAwsS3Key header is not set. It can be a Simple expression, such as $\\{header.name}, evaluated for each message. In streaming upload mode it is required, and the uploaded objects are named from it by the namingStrategy: the header and Simple expressions are not used there. |  | String |
| **multiPartUpload** (producer) | Whether the producer uploads a body of at least partSize bytes with a multipart upload (CreateMultipartUpload, UploadPart for each part of partSize bytes, then CompleteMultipartUpload). A smaller body is uploaded with a single PutObject. If a part fails, the multipart upload is aborted. In streaming upload mode, the parts are uploaded as the data of a batch is buffered, instead of the whole batch when it is complete. | false | boolean |
| **namingStrategy** (producer) | 

How the objects of the batches are named from keyName in streaming upload mode: progressive adds a counter before the extension (the first object is keyName itself, then name-1.ext, name-2.ext and so on), random adds a random UUID, and timestamp adds the time the upload started, in milliseconds. Not used with timestampGroupingEnabled.

Enum values:

-   progressive
    
-   random
    
-   timestamp
    





 | progressive | AWSS3NamingStrategyEnum |
| **operation** (producer) | 

The operation that the producer performs. The CamelAwsS3Operation header replaces this option. When neither is set, the producer uploads the message body (PutObject, or a multipart upload with multiPartUpload). In streaming upload mode, the producer only uploads and does not use it.

Enum values:

-   copyObject
    
-   listObjects
    
-   deleteObject
    
-   deleteObjects
    
-   deleteBucket
    
-   listBuckets
    
-   getObject
    
-   getObjectRange
    
-   createDownloadLink
    
-   createUploadLink
    
-   headBucket
    
-   headObject
    
-   restoreObject
    
-   getObjectTagging
    
-   putObjectTagging
    
-   deleteObjectTagging
    
-   getObjectAcl
    
-   putObjectAcl
    
-   createBucket
    
-   getBucketTagging
    
-   putBucketTagging
    
-   deleteBucketTagging
    
-   getBucketVersioning
    
-   putBucketVersioning
    
-   getBucketPolicy
    
-   putBucketPolicy
    
-   deleteBucketPolicy
    





 |  | AWS2S3Operations |
| **partSize** (producer) | The size in bytes of each part of a multipart upload, used when multiPartUpload is true. A body smaller than it is uploaded with a single PutObject. S3 requires each part except the last to be at least 5 MiB (5242880 bytes), and accepts at most 10,000 parts and 5 GiB per part. In streaming upload mode, it must also fit in an int. | 26214400 | long |
| **restartingPolicy** (producer) | 

Where the progressive namingStrategy starts counting when the producer starts in streaming upload mode: override starts again from keyName, so the new objects replace the objects written before; lastPart finds the most recently modified object whose key starts with keyName (without its extension) and continues after its number. Only used with the progressive namingStrategy.

Enum values:

-   override
    
-   lastPart
    





 | override | AWSS3RestartingPolicyEnum |
| **storageClass** (producer) | The storage class of the uploaded or copied objects, a value of the S3 StorageClass such as STANDARD\_IA, INTELLIGENT\_TIERING or GLACIER. The CamelAwsS3StorageClass header replaces it. It applies to PutObject, multipart uploads (including streaming upload mode), and copyObject. |  | String |
| **streamingUploadMode** (producer) | Whether the producer uploads the messages in streaming upload mode: it buffers the data of the messages and writes it to objects with multipart uploads, one object for each batch. A batch is complete at batchMessageNumber messages or batchSize bytes, when streamingUploadTimeout runs, or when the producer stops. The objects are named from keyName by the namingStrategy. In this mode the operation option and the headers that name the key or the bucket are not used. | false | boolean |
| **streamingUploadTimeout** (producer) | The interval in milliseconds at which the producer completes the open uploads in streaming upload mode, whatever their number of messages or size, so that buffered data does not wait for batchMessageNumber or batchSize. It is a fixed interval, not counted from the last message. 0 turns it off. |  | long |
| **timestampGroupingEnabled** (producer) | Whether in streaming upload mode the producer writes the messages to one object for each time window of timestampWindowSizeMillis, by the timestamp in the timestampHeaderName header, instead of naming the objects by the namingStrategy. The objects are named from keyName and the window in UTC, for example name\_20240101\_0800\_0800-0805.txt. Only used in streaming upload mode. | false | boolean |
| **timestampHeaderName** (producer) | The name of the header with the timestamp of each message for timestampGroupingEnabled: a Long or a String of milliseconds since the epoch, or a java.util.Date. A message without a valid timestamp goes to the window of the current time. | CamelMessageTimestamp | String |
| **timestampWindowSizeMillis** (producer) | The length in milliseconds of the time windows of timestampGroupingEnabled. The windows start at multiples of it since the epoch: 300000 (5 minutes) gives the windows 08:00-08:05, 08:05-08:10 and so on. | 300000 | long |
| **awsKMSKeyId** (producer (advanced)) | The AWS KMS key (key ID, key ARN or alias) that encrypts the uploaded objects when useAwsKMS is true. |  | String |
| **conditionalWritesEnabled** (producer (advanced)) | Whether an upload stores the object only if no object with its key exists in the bucket yet: the producer sends If-None-Match: \* with PutObject and with CompleteMultipartUpload, and S3 rejects the upload with the status 412 (Precondition Failed) when the key exists. Not used by copyObject, nor in streaming upload mode. | false | boolean |
| **lazyStartProducer** (producer (advanced)) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **useAwsKMS** (producer (advanced)) | Whether to encrypt the uploaded objects with SSE-KMS (server-side encryption with AWS KMS keys), with the KMS key of the awsKMSKeyId option. It applies to PutObject, multipart uploads (also in streaming upload mode) and the copy of copyObject. Without awsKMSKeyId, S3 uses the AWS managed key aws/s3. | false | boolean |
| **useSSES3** (producer (advanced)) | Whether to encrypt the uploaded objects with SSE-S3 (server-side encryption with Amazon S3 managed keys, AES256). It applies to PutObject, multipart uploads (also in streaming upload mode) and the copy of copyObject. | false | boolean |
| **amazonS3Client** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.s3.S3Client, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override, forcePathStyle and trustAllCertificates options are not used for the client. The endpoint does not close a client that is set or autowired. |  | S3Client |
| **amazonS3Presigner** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.s3.presigner.S3Presigner for the createDownloadLink and createUploadLink operations, which is autowired when the registry has a single one. When it is not set, the producer creates a presigner for each link from the credentials, region, forcePathStyle and uriEndpointOverride options, and closes it after use. |  | S3Presigner |
| **proxyHost** (proxy) | The host name of the proxy that the S3 client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the S3 client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the S3 client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **backoffErrorThreshold** (scheduler) | The number of subsequent error polls (failed due some error) that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffIdleThreshold** (scheduler) | The number of subsequent idle polls that should happen before the backoffMultipler should kick-in. |  | int |
| **backoffMultiplier** (scheduler) | To let the scheduled polling consumer backoff if there has been a number of subsequent idles/errors in a row. The multiplier is then the number of polls that will be skipped before the next actual attempt is happening again. When this option is in use then backoffIdleThreshold and/or backoffErrorThreshold must also be configured. |  | int |
| **delay** (scheduler) | Milliseconds before the next poll. | 500 | long |
| **greedy** (scheduler) | If greedy is enabled, then the ScheduledPollConsumer will run immediately again, if the previous run polled 1 or more messages. | false | boolean |
| **healthCheckMaxPollDuration** (scheduler) | How long a poll may run before the health check of the consumer reports DOWN. The health check is otherwise based on the polls that are done, so it stays UP while a poll hangs, for example on a read without timeout from a connection that went silent. A poll includes routing the messages it polled, so set this above the longest poll you expect. The poll is not interrupted. The value is in millis (not affected by timeUnit). The default 0 turns this off. | 0 | long |
| **initialDelay** (scheduler) | Milliseconds before the first poll starts. | 1000 | long |
| **repeatCount** (scheduler) | Specifies a maximum limit of number of fires. So if you set it to 1, the scheduler will only fire once. If you set it to 5, it will only fire five times. A value of zero or negative means fire forever. | 0 | long |
| **runLoggingLevel** (scheduler) | 

The consumer logs a start/complete log line when it polls. This option allows you to configure the logging level for that.

Enum values:

-   TRACE
    
-   DEBUG
    
-   INFO
    
-   WARN
    
-   ERROR
    
-   OFF
    





 | TRACE | LoggingLevel |
| **scheduledExecutorService** (scheduler) | Allows for configuring a custom/shared thread pool to use for the consumer. By default each consumer has its own single threaded thread pool. This option allows you to share a thread pool among multiple consumers. |  | ScheduledExecutorService |
| **scheduler** (scheduler) | The scheduler that fires the polls of the consumer: none (the default) uses the built-in scheduler of the consumer, spring or quartz uses the scheduler of camel-spring or camel-quartz, and a reference such as #myScheduler uses a custom org.apache.camel.spi.ScheduledPollConsumerScheduler from the registry. With a scheduler other than none, the options initialDelay, useFixedDelay, timeUnit and scheduledExecutorService may not be in use. | none | Object |
| **schedulerProperties** (scheduler) | To configure additional properties when using a custom scheduler or any of the Quartz, Spring based scheduler. This is a multi-value option with prefix: scheduler. |  | Map |
| **startScheduler** (scheduler) | Whether the scheduler should be auto started. | true | boolean |
| **timeUnit** (scheduler) | 

Time unit for initialDelay and delay options.

Enum values:

-   NANOSECONDS
    
-   MICROSECONDS
    
-   MILLISECONDS
    
-   SECONDS
    
-   MINUTES
    
-   HOURS
    
-   DAYS
    





 | MILLISECONDS | TimeUnit |
| **useFixedDelay** (scheduler) | Controls if fixed delay or fixed rate is used. See ScheduledExecutorService in JDK for details. | true | boolean |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonS3Client is set or useDefaultCredentialsProvider, useProfileCredentialsProvider or useSessionCredentials is true. Session credentials (useSessionCredentials) use it too, together with the sessionToken option. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonS3Client is set or useDefaultCredentialsProvider, useProfileCredentialsProvider or useSessionCredentials is true. Session credentials (useSessionCredentials) use it too, together with the sessionToken option. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the S3 client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Component Options

These options are set once, on the component, and are the defaults of all its endpoints. You often need none of them. In `application.properties` the name of an option starts with `camel.component.aws2-s3.`

All 64 component options

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **autoCreateBucket** (common) | Whether to create the bucket (CreateBucket) when the endpoint starts and HeadBucket answers that it does not exist. With moveAfterRead, the consumer also creates the destinationBucket. When false, a missing bucket is not created, and the operations on it fail. Not used when fileName is set. | false | boolean |
| **configuration** (common) | The component configuration. |  | AWS2S3Configuration |
| **delimiter** (common) | The delimiter of the ListObjectsV2 request of the consumer and of the listObjects operation, where the CamelAwsS3Delimiter header replaces it. S3 groups the keys that contain the delimiter after the prefix into common prefixes and does not return them as objects: for example the delimiter / with the prefix logs/ lists only the objects directly under logs/, not those under logs/2024/. |  | String |
| **forcePathStyle** (common) | Whether the S3 client uses path-style requests, with the bucket name in the path of the URL ([https://s3.eu-west-1.amazonaws.com/mybucket/key](https://s3.eu-west-1.amazonaws.com/mybucket/key)), instead of virtual-hosted-style requests, with the bucket name in the host name ([https://mybucket.s3.eu-west-1.amazonaws.com/key](https://mybucket.s3.eu-west-1.amazonaws.com/key)). Many S3-compatible stores used with uriEndpointOverride need it. | false | boolean |
| **ignoreBody** (common) | Whether to get only the metadata of the objects, without their content: the consumer and the getObject operation send a HeadObject request instead of GetObject, set the same headers, and set no body (the consumer) or keep the body (getObject). The headBucket operation then keeps the body too. It takes precedence over includeBody. | false | boolean |
| **overrideEndpoint** (common) | Whether the S3 client sends the requests to the URI of the uriEndpointOverride option instead of the S3 endpoint of the region. It has no effect when uriEndpointOverride is not set. | false | boolean |
| **pojoRequest** (common) | Whether the producer operations take their request from the message body: the request of the AWS SDK for the operation, such as a GetObjectRequest for getObject or a ListObjectsV2Request for listObjects. The upload (no operation), listBuckets, headBucket, headObject, createDownloadLink and createUploadLink do not use it. | false | boolean |
| **policy** (common) | A bucket policy, as JSON, that the endpoint sets on the bucket with PutBucketPolicy when it starts. It is set only when the bucket does not exist yet, after autoCreateBucket created it: the policy of an existing bucket is not changed. |  | String |
| **prefix** (common) | Only the objects whose key begins with this prefix are listed: by the consumer (the Prefix of its ListObjectsV2 request) and by the listObjects operation, where the CamelAwsS3Prefix header replaces it. The removePrefixOnMove option also uses it. |  | String |
| **region** (common) | 
The ID of the AWS region of the S3 client, in lower case, for example eu-west-1 (the value of Region.EU\_WEST\_1.id()). autoCreateBucket creates the bucket in this region. If not set, the AWS SDK resolves the region itself, for example from the AWS\_REGION environment variable.

Enum values:

-   ap-south-2
    
-   ap-south-1
    
-   eu-south-1
    
-   eu-south-2
    
-   us-gov-east-1
    
-   me-central-1
    
-   il-central-1
    
-   ca-central-1
    
-   eu-central-1
    
-   us-iso-west-1
    
-   eu-central-2
    
-   eu-isoe-west-1
    
-   us-west-1
    
-   us-west-2
    
-   af-south-1
    
-   eu-north-1
    
-   eu-west-3
    
-   eu-west-2
    
-   eu-west-1
    
-   ap-northeast-3
    
-   ap-northeast-2
    
-   ap-northeast-1
    
-   me-south-1
    
-   sa-east-1
    
-   ap-east-1
    
-   cn-north-1
    
-   ca-west-1
    
-   us-gov-west-1
    
-   ap-southeast-1
    
-   ap-southeast-2
    
-   us-iso-east-1
    
-   ap-southeast-3
    
-   ap-southeast-4
    
-   us-east-1
    
-   us-east-2
    
-   cn-northwest-1
    
-   us-isob-east-1
    
-   aws-global
    
-   aws-cn-global
    
-   aws-us-gov-global
    
-   aws-iso-global
    
-   aws-iso-b-global
    





 |  | String |
| **uriEndpointOverride** (common) | The URI that the S3 client sends the requests to, for example [http://localhost:9000](http://localhost:9000) for a local S3-compatible store. The client uses it only when overrideEndpoint is true, while the presigner of createDownloadLink and createUploadLink uses it whenever it is set. |  | String |
| **customerAlgorithm** (common (advanced)) | The encryption algorithm of SSE-C, used when useCustomerKey is true. S3 supports only AES256. |  | String |
| **customerKeyId** (common (advanced)) | The customer-provided key of SSE-C, used when useCustomerKey is true: the 256-bit key itself, base64-encoded, not an ID. In an endpoint URI, use RAW() around it, as a base64 value can contain + and / characters. |  | String |
| **customerKeyMD5** (common (advanced)) | The base64-encoded 128-bit MD5 digest of the customer-provided key of customerKeyId, which S3 uses to check that it received the key without error. Used when useCustomerKey is true. |  | String |
| **useCustomerKey** (common (advanced)) | Whether to use server-side encryption with a customer-provided key (SSE-C), the key of the customerKeyId, customerKeyMD5 and customerAlgorithm options. The key is sent with the get of each consumed object, and by the producer with PutObject, multipart uploads (also in streaming upload mode), getObject, getObjectRange, headObject and copyObject (for the source and the copy). S3 needs the same key to read an object stored with it. Amazon S3 blocks SSE-C by default on the general purpose buckets created since April 2026 and rejects the uploads with a 403 AccessDenied: allow it on the bucket first, with PutBucketEncryption and BlockedEncryptionTypes set to NONE. | false | boolean |
| **bridgeErrorHandler** (consumer) | Allows for bridging the consumer to the Camel routing Error Handler, which means any exceptions (if possible) occurred while the Camel consumer is trying to pickup incoming messages, or the likes, will now be processed as a message and handled by the routing Error Handler. Important: This is only possible if the 3rd party component allows Camel to be alerted if an exception was thrown. Some components handle this internally only, and therefore bridgeErrorHandler is not possible. In other situations we may improve the Camel component to hook into the 3rd party component and make this possible for future releases. By default the consumer will use the org.apache.camel.spi.ExceptionHandler to deal with exceptions, that will be logged at WARN or ERROR level and ignored. | false | boolean |
| **deleteAfterRead** (consumer) | Whether to delete each consumed object from the bucket after its exchange completes successfully. If the exchange fails, the object is not deleted, and a later poll consumes it again. When false, the polls consume the same objects again and again: use the Idempotent Consumer EIP to filter out the duplicates, for example on the CamelAwsS3Key header. With moveAfterRead, the object is deleted after it is copied. | true | boolean |
| **destinationBucket** (consumer) | The bucket that moveAfterRead copies the consumed objects to. The consumer checks at startup that it exists, and creates it when autoCreateBucket is true. |  | String |
| **destinationBucketPrefix** (consumer) | A prefix that moveAfterRead puts before the key of the object in the destinationBucket, for example archive/. It can be a Simple expression, evaluated with the exchange of the object. |  | String |
| **destinationBucketSuffix** (consumer) | A suffix that moveAfterRead appends to the key of the object in the destinationBucket, after its extension, for example .processed. It can be a Simple expression, evaluated with the exchange of the object. |  | String |
| **doneFileName** (consumer) | The key of a done file: when it is set, a poll consumes objects only when an object with this key exists in the bucket (checked with HeadObject at the start of each poll). It is one fixed key, not a pattern. The done file is listed and consumed like the other objects, unless the prefix option leaves it out. |  | String |
| **fileName** (consumer) | The key of the one object to consume. When it is set, each poll gets this object instead of listing the bucket, and the endpoint does not check at startup that the bucket exists (so autoCreateBucket and policy are not applied). |  | String |
| **includeBody** (consumer) | Whether the consumer reads the content of each object into the message body as a byte array, and then closes the object stream. When false, the body is the object stream itself (a ResponseInputStream of the AWS SDK), which holds an HTTP connection of the S3 client until it is closed: autocloseBody closes it when the exchange completes, otherwise the route must close it. ignoreBody takes precedence over this option. | true | boolean |
| **includeFolders** (consumer) | Whether the consumer consumes the folder objects: the zero-byte objects whose key ends with / and the objects whose Content-Type starts with application/x-directory (such as the S3 console creates for a folder). When false, they are skipped and stay in the bucket; zero-byte objects whose key ends with / are skipped before getting or heading them. | true | boolean |
| **moveAfterRead** (consumer) | Whether to copy each consumed object to the destinationBucket after its exchange completes successfully, with the key destinationBucketPrefix + key + destinationBucketSuffix. The object is removed from the bucket only by deleteAfterRead (true by default): with deleteAfterRead false, it is copied, not moved. If the exchange fails, nothing is copied. | false | boolean |
| **removePrefixOnMove** (consumer) | Whether moveAfterRead removes the value of the prefix option from the start of the object key, before it adds destinationBucketPrefix and destinationBucketSuffix: with the prefix demo/notify/ and the destinationBucketPrefix demo/archive/, the object demo/notify/example.txt is copied as demo/archive/example.txt, and without destinationBucketPrefix as example.txt. | false | boolean |
| **autocloseBody** (consumer (advanced)) | Whether the consumer closes the object stream when the exchange completes, when includeBody is false and the body is the stream. When false, the route must close the stream, otherwise the HTTP connection that it holds does not go back to the connection pool of the S3 client. Not used when includeBody is true, as the stream is then closed once read. | true | boolean |
| **batchMessageNumber** (producer) | The number of messages after which a batch is complete in streaming upload mode: its object is uploaded, and the next message starts a new object. | 10 | int |
| **batchSize** (producer) | The size in bytes after which a batch is complete in streaming upload mode: when the buffered data reaches it, the object is uploaded and the next data starts a new object, so the data of a large message can be split between two objects. | 1000000 | int |
| **bufferSize** (producer) | The number of bytes that the producer reads from the message body at a time in streaming upload mode, when multiPartUpload is false (with multiPartUpload, it reads up to partSize bytes). The batchSize is checked after each read. | 1000000 | int |
| **deleteAfterWrite** (producer) | Whether to delete the local file after it is uploaded, when the message body is a java.io.File (for example from the file component). Bodies of other types are not affected. Not used in streaming upload mode. | false | boolean |
| **keyName** (producer) | The key of the object for the producer operations, used when the CamelAwsS3Key header is not set. It can be a Simple expression, such as $\\{header.name}, evaluated for each message. In streaming upload mode it is required, and the uploaded objects are named from it by the namingStrategy: the header and Simple expressions are not used there. |  | String |
| **lazyStartProducer** (producer) | Whether the producer should be started lazy (on the first message). By starting lazy you can use this to allow CamelContext and routes to startup in situations where a producer may otherwise fail during starting and cause the route to fail being started. By deferring this startup to be lazy then the startup failure can be handled during routing messages via Camel’s routing error handlers. Beware that when the first message is processed then creating and starting the producer may take a little time and prolong the total processing time of the processing. | false | boolean |
| **multiPartUpload** (producer) | Whether the producer uploads a body of at least partSize bytes with a multipart upload (CreateMultipartUpload, UploadPart for each part of partSize bytes, then CompleteMultipartUpload). A smaller body is uploaded with a single PutObject. If a part fails, the multipart upload is aborted. In streaming upload mode, the parts are uploaded as the data of a batch is buffered, instead of the whole batch when it is complete. | false | boolean |
| **namingStrategy** (producer) | 

How the objects of the batches are named from keyName in streaming upload mode: progressive adds a counter before the extension (the first object is keyName itself, then name-1.ext, name-2.ext and so on), random adds a random UUID, and timestamp adds the time the upload started, in milliseconds. Not used with timestampGroupingEnabled.

Enum values:

-   progressive
    
-   random
    
-   timestamp
    





 | progressive | AWSS3NamingStrategyEnum |
| **operation** (producer) | 

The operation that the producer performs. The CamelAwsS3Operation header replaces this option. When neither is set, the producer uploads the message body (PutObject, or a multipart upload with multiPartUpload). In streaming upload mode, the producer only uploads and does not use it.

Enum values:

-   copyObject
    
-   listObjects
    
-   deleteObject
    
-   deleteObjects
    
-   deleteBucket
    
-   listBuckets
    
-   getObject
    
-   getObjectRange
    
-   createDownloadLink
    
-   createUploadLink
    
-   headBucket
    
-   headObject
    
-   restoreObject
    
-   getObjectTagging
    
-   putObjectTagging
    
-   deleteObjectTagging
    
-   getObjectAcl
    
-   putObjectAcl
    
-   createBucket
    
-   getBucketTagging
    
-   putBucketTagging
    
-   deleteBucketTagging
    
-   getBucketVersioning
    
-   putBucketVersioning
    
-   getBucketPolicy
    
-   putBucketPolicy
    
-   deleteBucketPolicy
    





 |  | AWS2S3Operations |
| **partSize** (producer) | The size in bytes of each part of a multipart upload, used when multiPartUpload is true. A body smaller than it is uploaded with a single PutObject. S3 requires each part except the last to be at least 5 MiB (5242880 bytes), and accepts at most 10,000 parts and 5 GiB per part. In streaming upload mode, it must also fit in an int. | 26214400 | long |
| **restartingPolicy** (producer) | 

Where the progressive namingStrategy starts counting when the producer starts in streaming upload mode: override starts again from keyName, so the new objects replace the objects written before; lastPart finds the most recently modified object whose key starts with keyName (without its extension) and continues after its number. Only used with the progressive namingStrategy.

Enum values:

-   override
    
-   lastPart
    





 | override | AWSS3RestartingPolicyEnum |
| **storageClass** (producer) | The storage class of the uploaded or copied objects, a value of the S3 StorageClass such as STANDARD\_IA, INTELLIGENT\_TIERING or GLACIER. The CamelAwsS3StorageClass header replaces it. It applies to PutObject, multipart uploads (including streaming upload mode), and copyObject. |  | String |
| **streamingUploadMode** (producer) | Whether the producer uploads the messages in streaming upload mode: it buffers the data of the messages and writes it to objects with multipart uploads, one object for each batch. A batch is complete at batchMessageNumber messages or batchSize bytes, when streamingUploadTimeout runs, or when the producer stops. The objects are named from keyName by the namingStrategy. In this mode the operation option and the headers that name the key or the bucket are not used. | false | boolean |
| **streamingUploadTimeout** (producer) | The interval in milliseconds at which the producer completes the open uploads in streaming upload mode, whatever their number of messages or size, so that buffered data does not wait for batchMessageNumber or batchSize. It is a fixed interval, not counted from the last message. 0 turns it off. |  | long |
| **timestampGroupingEnabled** (producer) | Whether in streaming upload mode the producer writes the messages to one object for each time window of timestampWindowSizeMillis, by the timestamp in the timestampHeaderName header, instead of naming the objects by the namingStrategy. The objects are named from keyName and the window in UTC, for example name\_20240101\_0800\_0800-0805.txt. Only used in streaming upload mode. | false | boolean |
| **timestampHeaderName** (producer) | The name of the header with the timestamp of each message for timestampGroupingEnabled: a Long or a String of milliseconds since the epoch, or a java.util.Date. A message without a valid timestamp goes to the window of the current time. | CamelMessageTimestamp | String |
| **timestampWindowSizeMillis** (producer) | The length in milliseconds of the time windows of timestampGroupingEnabled. The windows start at multiples of it since the epoch: 300000 (5 minutes) gives the windows 08:00-08:05, 08:05-08:10 and so on. | 300000 | long |
| **awsKMSKeyId** (producer (advanced)) | The AWS KMS key (key ID, key ARN or alias) that encrypts the uploaded objects when useAwsKMS is true. |  | String |
| **conditionalWritesEnabled** (producer (advanced)) | Whether an upload stores the object only if no object with its key exists in the bucket yet: the producer sends If-None-Match: \* with PutObject and with CompleteMultipartUpload, and S3 rejects the upload with the status 412 (Precondition Failed) when the key exists. Not used by copyObject, nor in streaming upload mode. | false | boolean |
| **useAwsKMS** (producer (advanced)) | Whether to encrypt the uploaded objects with SSE-KMS (server-side encryption with AWS KMS keys), with the KMS key of the awsKMSKeyId option. It applies to PutObject, multipart uploads (also in streaming upload mode) and the copy of copyObject. Without awsKMSKeyId, S3 uses the AWS managed key aws/s3. | false | boolean |
| **useSSES3** (producer (advanced)) | Whether to encrypt the uploaded objects with SSE-S3 (server-side encryption with Amazon S3 managed keys, AES256). It applies to PutObject, multipart uploads (also in streaming upload mode) and the copy of copyObject. | false | boolean |
| **amazonS3Client** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.s3.S3Client, which is autowired when the registry has a single one. When this option is set, the credentials, region, proxy, endpoint override, forcePathStyle and trustAllCertificates options are not used for the client. The endpoint does not close a client that is set or autowired. |  | S3Client |
| **amazonS3Presigner** (advanced) | **Autowired** To use a custom software.amazon.awssdk.services.s3.presigner.S3Presigner for the createDownloadLink and createUploadLink operations, which is autowired when the registry has a single one. When it is not set, the producer creates a presigner for each link from the credentials, region, forcePathStyle and uriEndpointOverride options, and closes it after use. |  | S3Presigner |
| **autowiredEnabled** (advanced) | Whether autowiring is enabled. This is used for automatic autowiring options (the option must be marked as autowired) by looking up in the registry to find if there is a single instance of matching type, which then gets configured on the component. This can be used for automatic configuring JDBC data sources, JMS connection factories, AWS Clients, etc. | true | boolean |
| **healthCheckConsumerEnabled** (health) | Used for enabling or disabling all consumer based health checks from this component. | true | boolean |
| **healthCheckProducerEnabled** (health) | Used for enabling or disabling all producer based health checks from this component. Notice: Camel has by default disabled all producer based health-checks. You can turn on producer checks globally by setting camel.health.producersEnabled=true. | true | boolean |
| **proxyHost** (proxy) | The host name of the proxy that the S3 client uses. The client uses a proxy only when the proxyPort option is set too. |  | String |
| **proxyPort** (proxy) | The port of the proxy that the S3 client uses. The client uses a proxy only when the proxyHost option is set too. |  | Integer |
| **proxyProtocol** (proxy) | 

The protocol of the proxy that the S3 client uses. It is used only when the proxyHost and proxyPort options are both set.

Enum values:

-   HTTP
    
-   HTTPS
    





 | HTTPS | Protocol |
| **accessKey** (security) | The access key ID of the AWS credentials, used together with the secretKey option. The endpoint requires it, unless amazonS3Client is set or useDefaultCredentialsProvider, useProfileCredentialsProvider or useSessionCredentials is true. Session credentials (useSessionCredentials) use it too, together with the sessionToken option. |  | String |
| **profileCredentialsName** (security) | The name of the profile in the AWS shared credentials and config files, used when useProfileCredentialsProvider is true. If not set, the AWS SDK uses its default profile, which the AWS\_PROFILE environment variable can change. |  | String |
| **secretKey** (security) | The secret access key of the AWS credentials, used together with the accessKey option. The endpoint requires it, unless amazonS3Client is set or useDefaultCredentialsProvider, useProfileCredentialsProvider or useSessionCredentials is true. Session credentials (useSessionCredentials) use it too, together with the sessionToken option. |  | String |
| **sessionToken** (security) | The session token of temporary AWS credentials, for example of an assumed IAM role. It is used only when useSessionCredentials is true, together with the accessKey and secretKey options. All three are then required: if one of the three is missing, creating the client fails. |  | String |
| **trustAllCertificates** (security) | Whether the S3 client accepts any TLS certificate of the server without checking it. It applies whether or not the endpoint is overridden. Use it only for tests, for example with a local emulator. | false | boolean |
| **useDefaultCredentialsProvider** (security) | Whether to load the credentials with the default credentials provider chain of the AWS SDK, which looks in system properties, environment variables, the shared credentials and config files, and the container or instance role. It takes precedence over the other credentials options. | false | boolean |
| **useProfileCredentialsProvider** (security) | Whether to load the credentials from a profile of the AWS shared credentials and config files, the one of the profileCredentialsName option. It is not used when useDefaultCredentialsProvider is true, and it takes precedence over the session and static credentials. | false | boolean |
| **useSessionCredentials** (security) | Whether to use temporary credentials made of the accessKey, secretKey and sessionToken options, for example those of an assumed IAM role. It is not used when useDefaultCredentialsProvider or useProfileCredentialsProvider is true. | false | boolean |

## Message Headers

The AWS S3 Storage Service component supports the following message header(s), which is/are listed below:

   
| Name | Description | Default | Type |
| --- | --- | --- | --- |
| **CamelAwsS3BucketName** (common) Constant: [`BUCKET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#BUCKET_NAME) | The name of the bucket of the consumed object. The producer does not read this header: use CamelAwsS3OverrideBucketName to use another bucket than the one of the endpoint. |  | String |
| **CamelAwsS3ProducedBucketName** (producer) Constant: [`PRODUCED_BUCKET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#PRODUCED_BUCKET_NAME) | The bucket that the producer used for the operation (from the CamelAwsS3OverrideBucketName header or the bucket of the endpoint), set after the operation. |  | String |
| **CamelAwsS3BucketDestinationName** (producer) Constant: [`BUCKET_DESTINATION_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#BUCKET_DESTINATION_NAME) | The bucket that the copyObject operation copies the object to. Required by copyObject. |  | String |
| **CamelAwsS3BucketExists** (common) Constant: [`BUCKET_EXISTS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#BUCKET_EXISTS) | Whether the bucket exists, set by the headBucket operation: false when S3 answers that there is no such bucket. |  | boolean |
| **CamelAwsS3ContentControl** (common) Constant: [`CACHE_CONTROL`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#CACHE_CONTROL) | The **optional** Cache-Control HTTP header which allows the user to specify caching behavior along the HTTP request/reply chain. |  | String |
| **CamelAwsS3ContentDisposition** (common) Constant: [`CONTENT_DISPOSITION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#CONTENT_DISPOSITION) | The **optional** Content-Disposition HTTP header, which specifies presentational information such as the recommended filename for the object to be saved as. |  | String |
| **CamelAwsS3ContentEncoding** (common) Constant: [`CONTENT_ENCODING`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#CONTENT_ENCODING) | The **optional** Content-Encoding HTTP header specifying what content encodings have been applied to the object and what decoding mechanisms must be applied in order to obtain the media-type referenced by the Content-Type field. |  | String |
| **CamelAwsS3ContentLength** (common) Constant: [`CONTENT_LENGTH`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#CONTENT_LENGTH) | The size of the object in bytes (Content-Length). The consumer and the getObject operation set it. An upload uses it as the length of a body whose length is not known without reading it, such as a stream. |  | Long |
| **CamelAwsS3ContentMD5** (common) Constant: [`CONTENT_MD5`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#CONTENT_MD5) | The base64-encoded 128-bit MD5 digest of the content to upload (Content-MD5, RFC 1864), which S3 uses to check that it received the content without error. Only a single PutObject upload sends it, not a multipart upload. |  | String |
| **CamelAwsS3ContentType** (common) Constant: [`CONTENT_TYPE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#CONTENT_TYPE) | The Content-Type HTTP header, which indicates the type of content stored in the associated object. The value of this header is a standard MIME type. |  | String |
| **CamelAwsS3ETag** (common) Constant: [`E_TAG`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#E_TAG) | The entity tag (ETag) of the object: of the consumed or got object, or of the object that an upload stored. For an object uploaded with a single PutObject and not encrypted with SSE-KMS or SSE-C, it is the hex MD5 digest of its content; for a multipart upload it is not. |  | String |
| **CamelAwsS3Key** (common) Constant: [`KEY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#KEY) | The key of the object: of the consumed object, and for the producer the key that the operation uses, instead of the keyName option. The producer uses the value of the header as it is: Simple expressions are only evaluated in the keyName option. Not used in streaming upload mode. |  | String |
| **CamelAwsS3ProducedKey** (producer) Constant: [`PRODUCED_KEY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#PRODUCED_KEY) | The key that the producer used for the operation (from the CamelAwsS3Key header or the keyName option), set after the operation. |  | String |
| **CamelAwsS3DestinationKey** (producer) Constant: [`DESTINATION_KEY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#DESTINATION_KEY) | The key of the copy that the copyObject operation creates in the destination bucket. Required by copyObject. |  | String |
| **CamelAwsS3LastModified** (common) Constant: [`LAST_MODIFIED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#LAST_MODIFIED) | The value of the Last-Modified header, indicating the date and time at which Amazon S3 last recorded a modification to the associated object. |  | Date |
| **CamelAwsS3StorageClass** (common) Constant: [`STORAGE_CLASS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#STORAGE_CLASS) | The storage class of the object, set by the consumer and the getObject operation. An upload or copyObject operation uses it instead of the storageClass option. |  | String |
| **CamelAwsS3VersionId** (common) Constant: [`VERSION_ID`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#VERSION_ID) | (producer) The **optional** version ID of the newly uploaded object. (consumer) The version ID of the associated Amazon S3 object if available. Version IDs are only assigned to objects when an object is uploaded to an Amazon S3 bucket that has object versioning enabled. |  | String |
| **CamelAwsS3CannedAcl** (producer) Constant: [`CANNED_ACL`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#CANNED_ACL) | The canned ACL to apply to the uploaded or copied object, and the one that the putObjectAcl operation sets (required there). Accepts either an S3 canned ACL value (such as private, public-read or bucket-owner-full-control) or the name of a constant of `software.amazon.awssdk.services.s3.model.ObjectCannedACL` (such as PRIVATE or BUCKET\_OWNER\_FULL\_CONTROL). |  | String |
| **CamelAwsS3Acl** (producer) Constant: [`ACL`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#ACL) | 
A canned ACL, as a BucketCannedACL, whose value (such as private or public-read) is applied to the uploaded object. It replaces CamelAwsS3CannedAcl when both are set.

Enum values:

-   private
    
-   public-read
    
-   public-read-write
    
-   authenticated-read
    
-   null
    





 |  | BucketCannedACL |
| **CamelAwsS3GrantFullControl** (producer) Constant: [`GRANT_FULL_CONTROL`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#GRANT_FULL_CONTROL) | Gives the grantee READ, READ\_ACP, and WRITE\_ACP permissions on the object. The value is a grantee expression: `id=` followed by the canonical user ID, `emailAddress=` followed by the email address, or `uri=` followed by the URI of the group. |  | String |
| **CamelAwsS3GrantRead** (producer) Constant: [`GRANT_READ`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#GRANT_READ) | Allows the grantee to read the object data and its metadata. The value is a grantee expression: `id=` followed by the canonical user ID, `emailAddress=` followed by the email address, or `uri=` followed by the URI of the group. |  | String |
| **CamelAwsS3GrantReadACP** (producer) Constant: [`GRANT_READ_ACP`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#GRANT_READ_ACP) | Allows the grantee to read the object ACL. The value is a grantee expression: `id=` followed by the canonical user ID, `emailAddress=` followed by the email address, or `uri=` followed by the URI of the group. |  | String |
| **CamelAwsS3GrantWriteACP** (producer) Constant: [`GRANT_WRITE_ACP`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#GRANT_WRITE_ACP) | Allows the grantee to write the ACL for the object. The value is a grantee expression: `id=` followed by the canonical user ID, `emailAddress=` followed by the email address, or `uri=` followed by the URI of the group. |  | String |
| **CamelAwsS3Operation** (common) Constant: [`S3_OPERATION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#S3_OPERATION) | 

The operation that the producer performs, one of the values of the operation option, which this header replaces.

Enum values:

-   copyObject
    
-   listObjects
    
-   deleteObject
    
-   deleteObjects
    
-   deleteBucket
    
-   listBuckets
    
-   getObject
    
-   getObjectRange
    
-   createDownloadLink
    
-   createUploadLink
    
-   headBucket
    
-   headObject
    
-   restoreObject
    
-   getObjectTagging
    
-   putObjectTagging
    
-   deleteObjectTagging
    
-   getObjectAcl
    
-   putObjectAcl
    
-   createBucket
    
-   getBucketTagging
    
-   putBucketTagging
    
-   deleteBucketTagging
    
-   getBucketVersioning
    
-   putBucketVersioning
    
-   getBucketPolicy
    
-   putBucketPolicy
    
-   deleteBucketPolicy
    





 |  | AWS2S3Operations |
| **CamelAwsS3ServerSideEncryption** (common) Constant: [`SERVER_SIDE_ENCRYPTION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#SERVER_SIDE_ENCRYPTION) | The server-side encryption of the object as S3 returns it, such as AES256 or aws:kms, set by the consumer and the getObject operation. The producer does not read it: use the useSSES3 or useAwsKMS option. |  | String |
| **CamelAwsS3ExpirationTime** (consumer) Constant: [`EXPIRATION_TIME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#EXPIRATION_TIME) | When a lifecycle rule of the bucket expires the object, the expiry date and the ID of the rule (the x-amz-expiration header of the response). |  | String |
| **CamelAwsS3ReplicationStatus** (consumer) Constant: [`REPLICATION_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#REPLICATION_STATUS) | 

Amazon S3 can return this if your request involves a bucket that is either a source or destination in a replication rule.

Enum values:

-   COMPLETE
    
-   PENDING
    
-   FAILED
    
-   REPLICA
    
-   COMPLETED
    
-   null
    





 |  | ReplicationStatus |
| **CamelAwsS3RangeStart** (producer) Constant: [`RANGE_START`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#RANGE_START) | The position of the first byte to get with the getObjectRange operation, counted from 0. Required by getObjectRange. |  | String |
| **CamelAwsS3RangeEnd** (producer) Constant: [`RANGE_END`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#RANGE_END) | The position of the last byte to get with the getObjectRange operation, included in the range. Required by getObjectRange. |  | String |
| **CamelAwsS3DowloadLinkExpirationTime** (producer) Constant: [`DOWNLOAD_LINK_EXPIRATION_TIME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#DOWNLOAD_LINK_EXPIRATION_TIME) | How long the link of the createDownloadLink operation is valid, in milliseconds. The default is one hour. A presigned URL is valid for at most 7 days. |  | Long |
| **CamelAwsS3DownloadLinkBrowserCompatible** (producer) Constant: [`DOWNLOAD_LINK_BROWSER_COMPATIBLE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#DOWNLOAD_LINK_BROWSER_COMPATIBLE) | Whether the link of the createDownloadLink operation works from a browser, without other headers or payload than the URL. Set by createDownloadLink. |  | boolean |
| **CamelAwsS3DownloadLinkHttpRequestHeaders** (producer) Constant: [`DOWNLOAD_LINK_HTTP_REQUEST_HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#DOWNLOAD_LINK_HTTP_REQUEST_HEADERS) | The HTTP headers that a request to the link of createDownloadLink must send, set when the link is not browser compatible. |  | Map |
| **CamelAwsS3DownloadLinkSignedPayload** (producer) Constant: [`DOWNLOAD_LINK_SIGNED_PAYLOAD`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#DOWNLOAD_LINK_SIGNED_PAYLOAD) | The payload that a request to the link of createDownloadLink must send, set when the link is not browser compatible and has a signed payload. |  | String |
| **CamelAwsS3Metadata** (common) Constant: [`METADATA`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#METADATA) | The user-defined metadata of the object (the x-amz-meta-\* headers), as a map. An upload stores it with the object (not in streaming upload mode), copyObject applies it with MetadataDirective.REPLACE when non-empty (which replaces system metadata too, forwarding CamelAwsS3ContentType, CamelAwsS3ContentControl, CamelAwsS3ContentDisposition and CamelAwsS3ContentEncoding when set), and the consumer and the getObject operation set it. More details about metadata [here](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingMetadata.html). |  | Map |
| **CamelMessageTimestamp** (common) Constant: [`MESSAGE_TIMESTAMP`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#MESSAGE_TIMESTAMP) | The timestamp of the message: the last modified time of the object. |  | long |
| **CamelHttpResponseCode** (producer) Constant: [`HTTP_RESPONSE_CODE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#HTTP_RESPONSE_CODE) | Set by the producer after most operations, and after a streaming upload: the HTTP status code of the response of S3, as an Integer. |  | Integer |
| **CamelAwsS3Prefix** (common) Constant: [`PREFIX`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#PREFIX) | The prefix of the listObjects operation: only the objects whose key begins with it are listed. It replaces the prefix option. |  |  |
| **CamelAwsS3Delimiter** (common) Constant: [`DELIMITER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#DELIMITER) | The delimiter of the listObjects operation, which replaces the delimiter option: the keys that contain it after the prefix are grouped into common prefixes and not listed as objects. |  | String |
| **CamelAwsS3ContinuationToken** (producer) Constant: [`CONTINUATION_TOKEN`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#CONTINUATION_TOKEN) | The continuation token of the listObjects and listBuckets operations. Set it to list the page that follows the one a previous call returned. The producer sets it after the operation to the token of the next page, and removes it when the page is the last one. |  | String |
| **CamelAwsS3MaxKeys** (producer) Constant: [`MAX_KEYS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#MAX_KEYS) | The maximum number of objects that one listObjects call returns, or of buckets that one listBuckets call returns. Amazon S3 caps it at 1000 for listObjects and at 10000 for listBuckets, and both caps are also the defaults. |  | Integer |
| **CamelAwsS3IsTruncated** (producer) Constant: [`IS_TRUNCATED`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#IS_TRUNCATED) | Whether the listObjects or listBuckets answer was truncated, so that more pages follow. The producer sets it after the operation. |  | Boolean |
| **CamelAwsS3IfMatchCondition** (common) Constant: [`IF_MATCH_CONDITION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#IF_MATCH_CONDITION) | The getObject and copyObject operations get or copy the object only if its entity tag (ETag) is the one of this header; otherwise S3 answers with the status 412 (Precondition Failed). |  | String |
| **CamelAwsS3IfModifiedSinceCondition** (common) Constant: [`IF_MODIFIED_SINCE_CONDITION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#IF_MODIFIED_SINCE_CONDITION) | The getObject and copyObject operations get or copy the object only if it was modified after this time, a java.time.Instant; otherwise S3 answers with the status 304 (Not Modified) for getObject, and 412 (Precondition Failed) for copyObject. |  | String |
| **CamelAwsS3IfNoneMatchCondition** (common) Constant: [`IF_NONE_MATCH_CONDITION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#IF_NONE_MATCH_CONDITION) | The getObject and copyObject operations get or copy the object only if its entity tag (ETag) is not the one of this header; otherwise S3 answers with the status 304 (Not Modified) for getObject, and 412 (Precondition Failed) for copyObject. |  | String |
| **CamelAwsS3IfUnmodifiedSinceCondition** (common) Constant: [`IF_UNMODIFIED_SINCE_CONDITION`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#IF_UNMODIFIED_SINCE_CONDITION) | The getObject and copyObject operations get or copy the object only if it was not modified after this time, a java.time.Instant; otherwise S3 answers with the status 412 (Precondition Failed). |  | String |
| **CamelAwsS3OverrideBucketName** (common) Constant: [`OVERRIDE_BUCKET_NAME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#OVERRIDE_BUCKET_NAME) | The bucket that the producer operation uses, instead of the bucket of the endpoint. The producer uses the value of the header as it is: Simple expressions are only evaluated in the bucket of the endpoint. Not used in streaming upload mode. |  | String |
| **CamelAwsS3KeysToDelete** (producer) Constant: [`KEYS_TO_DELETE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#KEYS_TO_DELETE) | The keys of the objects that the deleteObjects operation deletes. Required by deleteObjects. |  | List |
| **CamelAwsS3RestoreDays** (producer) Constant: [`RESTORE_DAYS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#RESTORE_DAYS) | The number of days that the copy of the object that the restoreObject operation restores stays available. The default is 1. |  | Integer |
| **CamelAwsS3RestoreTier** (producer) Constant: [`RESTORE_TIER`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#RESTORE_TIER) | The retrieval tier of the restoreObject operation: Standard (the default), Bulk or Expedited. |  | String |
| **CamelAwsS3ObjectTags** (producer) Constant: [`OBJECT_TAGS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#OBJECT_TAGS) | The tags, as a map of key and value, that the putObjectTagging operation sets on the object, replacing its tags. Required by putObjectTagging. |  | Map |
| **CamelAwsS3BucketTags** (producer) Constant: [`BUCKET_TAGS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#BUCKET_TAGS) | The tags, as a map of key and value, that the putBucketTagging operation sets on the bucket, replacing its tags. Required by putBucketTagging. |  | Map |
| **CamelAwsS3BucketPolicy** (producer) Constant: [`BUCKET_POLICY`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#BUCKET_POLICY) | The bucket policy, as JSON, that the putBucketPolicy operation sets. Required by putBucketPolicy. |  | String |
| **CamelAwsS3VersioningStatus** (producer) Constant: [`VERSIONING_STATUS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#VERSIONING_STATUS) | The versioning status that the putBucketVersioning operation sets: Enabled or Suspended. Required by putBucketVersioning. |  | String |
| **CamelAwsS3MfaDelete** (producer) Constant: [`MFA_DELETE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#MFA_DELETE) | The MFA delete status that the putBucketVersioning operation sets: Enabled or Disabled. |  | String |
| **CamelAwsS3UploadLinkExpirationTime** (producer) Constant: [`UPLOAD_LINK_EXPIRATION_TIME`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#UPLOAD_LINK_EXPIRATION_TIME) | How long the link of the createUploadLink operation is valid, in milliseconds. The default is one hour. A presigned URL is valid for at most 7 days. |  | Long |
| **CamelAwsS3UploadLinkBrowserCompatible** (producer) Constant: [`UPLOAD_LINK_BROWSER_COMPATIBLE`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#UPLOAD_LINK_BROWSER_COMPATIBLE) | Whether the link of the createUploadLink operation works from a browser, without other headers or payload than the URL. Set by createUploadLink. |  | boolean |
| **CamelAwsS3UploadLinkHttpRequestHeaders** (producer) Constant: [`UPLOAD_LINK_HTTP_REQUEST_HEADERS`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#UPLOAD_LINK_HTTP_REQUEST_HEADERS) | The HTTP headers that a request to the link of createUploadLink must send, set when the link is not browser compatible. |  | Map |
| **CamelAwsS3UploadLinkSignedPayload** (producer) Constant: [`UPLOAD_LINK_SIGNED_PAYLOAD`](https://javadoc.io/doc/org.apache.camel/camel-aws2-s3/latest/org/apache/camel/component/aws2/s3/AWS2S3Constants.html#UPLOAD_LINK_SIGNED_PAYLOAD) | The payload that a request to the link of createUploadLink must send, set when the link is not browser compatible and has a signed payload. |  | String |

## Message Body

The message body at each side of the AWS S3 Storage Service component: _Consumer_ is the body of the messages the consumer creates, _Consumer reply_ the bodies a consumer that answers its caller can reply with, _Producer input_ the bodies the producer can send or write, and _Producer output_ the body after the producer.

  
| Side | Body | Description |
| --- | --- | --- |
| **Consumer** | `bytes` (`byte[]`) | 
The content of the object as a byte array, one message per object, with its key and metadata in headers. With includeBody=false the stream of the object, and with ignoreBody=true no body.

-   With `includeBody=false`: `stream`
    
-   With `ignoreBody=true`: `null`
    





 |
| **Producer input** | `text`, `bytes`, `stream` or `file` | The content to upload, when no operation is set: text, bytes, a stream or a file. A Map or a List fails: marshal it first. The operations take their input from headers, or with pojoRequest=true from the request of the AWS SDK in the body, such as a GetObjectRequest.

Not known when `operation` or `pojoRequest` is set.

 |
| **Producer output** | `unchanged` | 

Unchanged after an upload and a copyObject, with the ETag in a header. By the operation: the stream of the object for getObject and getObjectRange, a List for the lists and the tagging gets, the URL as text for the links, the policy JSON for getBucketPolicy, true for deleteObject, and the response of the AWS SDK for the others. getObject with ignoreBody=true, headBucket for a bucket that does not exist and streamingUploadMode keep the body.

-   With `operation=getObject`: `stream`
    
-   With `operation=getObjectRange`: `stream`
    
-   With `operation=listObjects`: `list` (`java.util.List<software.amazon.awssdk.services.s3.model.S3Object>`)
    
-   With `operation=listBuckets`: `list` (`java.util.List<software.amazon.awssdk.services.s3.model.Bucket>`)
    
-   With `operation=getObjectTagging`: `list` (`java.util.List<software.amazon.awssdk.services.s3.model.Tag>`)
    
-   With `operation=getBucketTagging`: `list` (`java.util.List<software.amazon.awssdk.services.s3.model.Tag>`)
    
-   With `operation=createDownloadLink`: `text` (`java.lang.String`)
    
-   With `operation=createUploadLink`: `text` (`java.lang.String`)
    
-   With `operation=getBucketPolicy`: `text` (`java.lang.String`)
    
-   With `operation=deleteObject`: `value` (`java.lang.Boolean`)
    
-   With `operation=headBucket`: `pojo` or `unchanged`
    
-   With `operation=headObject`: `pojo` (`software.amazon.awssdk.services.s3.model.HeadObjectResponse`)
    
-   With `operation=deleteObjects`: `pojo` (`software.amazon.awssdk.services.s3.model.DeleteObjectsResponse`)
    
-   With `operation=deleteBucket`: `pojo` (`software.amazon.awssdk.services.s3.model.DeleteBucketResponse`)
    
-   With `operation=createBucket`: `pojo` (`software.amazon.awssdk.services.s3.model.CreateBucketResponse`)
    
-   With `operation=restoreObject`: `pojo` (`software.amazon.awssdk.services.s3.model.RestoreObjectResponse`)
    
-   With `operation=putObjectTagging`: `pojo` (`software.amazon.awssdk.services.s3.model.PutObjectTaggingResponse`)
    
-   With `operation=deleteObjectTagging`: `pojo` (`software.amazon.awssdk.services.s3.model.DeleteObjectTaggingResponse`)
    
-   With `operation=getObjectAcl`: `pojo` (`software.amazon.awssdk.services.s3.model.GetObjectAclResponse`)
    
-   With `operation=putObjectAcl`: `pojo` (`software.amazon.awssdk.services.s3.model.PutObjectAclResponse`)
    
-   With `operation=putBucketTagging`: `pojo` (`software.amazon.awssdk.services.s3.model.PutBucketTaggingResponse`)
    
-   With `operation=deleteBucketTagging`: `pojo` (`software.amazon.awssdk.services.s3.model.DeleteBucketTaggingResponse`)
    
-   With `operation=getBucketVersioning`: `pojo` (`software.amazon.awssdk.services.s3.model.GetBucketVersioningResponse`)
    
-   With `operation=putBucketVersioning`: `pojo` (`software.amazon.awssdk.services.s3.model.PutBucketVersioningResponse`)
    
-   With `operation=putBucketPolicy`: `pojo` (`software.amazon.awssdk.services.s3.model.PutBucketPolicyResponse`)
    
-   With `operation=deleteBucketPolicy`: `pojo` (`software.amazon.awssdk.services.s3.model.DeleteBucketPolicyResponse`)
    





 |

The bodies are the ones with the default options. A side that is not listed is not known, and tooling does not guess it. The carriers, the sides and the tools that use them are described in [Message Body Types](../../manual/body-types.md).