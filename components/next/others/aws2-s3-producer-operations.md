# AWS S3 - Producer Operations

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to AWS S3 Component](../aws2-s3-component.md)

## How to Use an Operation

Without the option `operation`, Camel stores the message body as an object. With it, Camel does something else, such as to get an object:

**Java**

```java
from("direct:getLogo")
    .setHeader("CamelAwsS3Key", constant("images/logo.png"))
    .to("aws2-s3:my-bucket?operation=getObject")
    .to("file:downloads?fileName=logo.png");
```

**XML**

```xml
<route>
  <from uri="direct:getLogo"/>
  <setHeader name="CamelAwsS3Key">
    <constant>images/logo.png</constant>
  </setHeader>
  <to uri="aws2-s3:my-bucket?operation=getObject"/>
  <to uri="file:downloads?fileName=logo.png"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getLogo
      steps:
        - setHeader:
            name: CamelAwsS3Key
            expression:
              constant:
                expression: images/logo.png
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: getObject
        - to:
            uri: file:downloads
            parameters:
              fileName: logo.png
```

-   **The key** is in the header `CamelAwsS3Key`, or else in the option `keyName`. Operations for a whole bucket, such as `listObjects`, need no key.
    
-   **The bucket** is the one of the endpoint, or else of the header `CamelAwsS3OverrideBucketName`. With [toD](../eips/toD-eip.md), such as `toD("aws2-s3:${header.bucket}")`, all the buckets share one endpoint and one S3 client.
    
-   **The operation** can also be in the header `CamelAwsS3Operation`.
    

### Getting an object whose key is known at runtime

The consumer gets the objects that it lists in the bucket, or the one object of its `fileName` option, whose key is fixed. To get an object whose key comes from the message, set the `CamelAwsS3Key` header and call the `getObject` operation:

**Java**

```java
from("direct:getInvoice")
    .setHeader("CamelAwsS3Key", simple("invoices/${header.invoiceId}.pdf"))
    .to("aws2-s3:my-bucket?operation=getObject")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:getInvoice"/>
  <setHeader name="CamelAwsS3Key">
    <simple>invoices/${header.invoiceId}.pdf</simple>
  </setHeader>
  <to uri="aws2-s3:my-bucket?operation=getObject"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getInvoice
      steps:
        - setHeader:
            name: CamelAwsS3Key
            expression:
              simple:
                expression: "invoices/${header.invoiceId}.pdf"
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: getObject
        - to:
            uri: mock:result
```

When no object has the key, `getObject` and `headObject` fail with the AWS SDK `NoSuchKeyException` (S3 answers 403 instead when the credentials may not list the bucket). Use `headObject` to check that an object exists, and catch the exception with `doTry`/`doCatch` or `onException`. `headBucket` does not fail when the bucket does not exist: it sets the `CamelAwsS3BucketExists` header to `false`.

To get several objects, list them with `listObjects`, split the list, and get each object. The body of `listObjects` is a list of `S3Object`, one page of up to 1,000 objects (see [\[listPaging\]](#listPaging)):

**Java**

```java
from("direct:getInvoices")
    .setHeader("CamelAwsS3Prefix", constant("invoices/"))
    .to("aws2-s3:my-bucket?operation=listObjects")
    .split(body())
        .setHeader("CamelAwsS3Key", simple("${body.key()}"))
        .to("aws2-s3:my-bucket?operation=getObject")
        .to("mock:result")
    .end();
```

**XML**

```xml
<route>
  <from uri="direct:getInvoices"/>
  <setHeader name="CamelAwsS3Prefix">
    <constant>invoices/</constant>
  </setHeader>
  <to uri="aws2-s3:my-bucket?operation=listObjects"/>
  <split>
    <simple>${body}</simple>
    <setHeader name="CamelAwsS3Key">
      <simple>${body.key()}</simple>
    </setHeader>
    <to uri="aws2-s3:my-bucket?operation=getObject"/>
    <to uri="mock:result"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getInvoices
      steps:
        - setHeader:
            name: CamelAwsS3Prefix
            expression:
              constant:
                expression: "invoices/"
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: listObjects
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - setHeader:
                  name: CamelAwsS3Key
                  expression:
                    simple:
                      expression: "${body.key()}"
              - to:
                  uri: aws2-s3:my-bucket
                  parameters:
                          operation: getObject
              - to:
                  uri: mock:result
```

## Operations Reference

  
| Operation | Description | Notes |
| --- | --- | --- |
| `listBuckets` | List all buckets for this account in this region. | Paged, see [\[listPaging\]](#listPaging) |
| `createBucket` | Create a new bucket. |  |
| `deleteBucket` | Delete a bucket. |  |
| `headBucket` | Check if a bucket exists and you have permission to access it. | Sets the `CamelAwsS3BucketExists` header |
| `listObjects` | List objects in a bucket. | Paged, see [\[listPaging\]](#listPaging) |
| `getObject` | Get a single object. Returns its content as a stream. |  |
| `getObjectRange` | Get a byte range from an object. | See [\[getObjectRange\]](#getObjectRange) |
| `deleteObject` | Delete an object. |  |
| `deleteObjects` | Delete multiple objects in a single request. | See [\[deleteObjects\]](#deleteObjects) |
| `copyObject` | Copy an object from one bucket to another. | See [\[copyObject\]](#copyObject) |
| `headObject` | Retrieve metadata from an object without returning the object itself. | Requires a key (the `keyName` option or the `CamelAwsS3Key` header) |
| _(no operation)_ | Upload the body to S3. This is what the producer does when neither the `operation` option nor the `CamelAwsS3Operation` header is set; there is no operation name for it. | See [\[uploadObject\]](#uploadObject) |
| _(no operation, with `multiPartUpload=true`)_ | Upload the body in parts. `multiPartUpload` is an endpoint option, not an operation. | See [\[multipartUpload\]](#multipartUpload) |
| `createDownloadLink` | Generate a presigned download URL. | See [\[createDownloadLink\]](#createDownloadLink) |
| `createUploadLink` | Generate a presigned upload URL. | Requires `accessKey`, `secretKey`, `region` |
| `restoreObject` | Restore an archived object from Glacier storage. | See [\[restoreObject\]](#restoreObject) |
| `getObjectTagging` | Get the tags of an object. |  |
| `putObjectTagging` | Set tags on an object. | Requires `Map<String, String>` via `CamelAwsS3ObjectTags` header |
| `deleteObjectTagging` | Delete all tags from an object. |  |
| `getObjectAcl` | Get the ACL of an object. |  |
| `putObjectAcl` | Set the ACL on an object. | Use `CamelAwsS3CannedAcl` header with an S3 canned ACL value (e.g., `public-read`) or `ObjectCannedACL` constant name (e.g., `PUBLIC_READ`) |
| `getBucketTagging` | Get the tags of a bucket. |  |
| `putBucketTagging` | Set tags on a bucket. | Requires `Map<String, String>` via `CamelAwsS3BucketTags` header |
| `deleteBucketTagging` | Delete all tags from a bucket. |  |
| `getBucketVersioning` | Get the versioning configuration of a bucket. |  |
| `putBucketVersioning` | Set the versioning configuration of a bucket. | Use `CamelAwsS3VersioningStatus` header (`Enabled` or `Suspended`) |
| `getBucketPolicy` | Get the bucket policy as a JSON string. |  |
| `putBucketPolicy` | Set a bucket policy. | See [\[putBucketPolicy\]](#putBucketPolicy) |
| `deleteBucketPolicy` | Delete the bucket policy. |  |

## Operation Details

This section covers operations that require special configuration beyond the common pattern.

### Paging listObjects and listBuckets

Amazon S3 answers `listObjects` and `listBuckets` one page at a time: `listObjects` returns at most 1,000 objects per page, `listBuckets` at most 10,000 buckets, and both default to that maximum. Set `CamelAwsS3MaxKeys` to ask for a smaller page. When more entries follow, the producer sets `CamelAwsS3IsTruncated` to `true` and `CamelAwsS3ContinuationToken` to the token of the next page; send that token back in `CamelAwsS3ContinuationToken` to read on. On the last page the producer sets `CamelAwsS3IsTruncated` to `false` and **removes** `CamelAwsS3ContinuationToken`, so a route that loops while the header is present stops by itself.

```java
from("direct:listAll")
    .loopDoWhile(PredicateBuilder.or(header("CamelAwsS3ContinuationToken").isNotNull(),
            exchangeProperty("firstPass").isNull()))
        .setProperty("firstPass", constant(false))
        .to("aws2-s3:my-bucket?operation=listObjects")
        .log("got ${body.size()} objects, more: ${header.CamelAwsS3IsTruncated}")
    .end();
```

The two operations share the headers. A token of one operation is not valid for the other, so remove `CamelAwsS3ContinuationToken` and `CamelAwsS3MaxKeys` before another list call, for example between a `listBuckets` page and the `listObjects` call made for each of its buckets; otherwise S3 rejects the request.

In POJO mode the token is read from the `ListObjectsV2Request` body, and the producer still sets the two headers on the answer.

### Upload (Single Upload)

Upload a file to S3 based on the body content:

**Java**

```java
from("direct:start")
    .setHeader("CamelAwsS3Key", constant("camel.txt"))
    .setBody(constant("Camel rocks!"))
    .to("aws2-s3:my-bucket")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelAwsS3Key"><constant>camel.txt</constant></setHeader>
  <setBody><constant>Camel rocks!</constant></setBody>
  <to uri="aws2-s3:my-bucket"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelAwsS3Key
            expression:
              constant:
                expression: "camel.txt"
        - setBody:
            expression:
              constant:
                expression: "Camel rocks!"
        - to:
            uri: aws2-s3:my-bucket
        - to:
            uri: mock:result
```

The upload sets no tags on the object. To tag it, call the `putObjectTagging` operation after the upload. It uses the same `CamelAwsS3Key` header, with the tags as a `Map` in the `CamelAwsS3ObjectTags` header, here with [Groovy](../languages/groovy-language.md). It replaces all the tags of the object.

**Java**

```java
from("direct:storeWithTags")
    .setHeader("CamelAwsS3Key", constant("camel.txt"))
    .to("aws2-s3:my-bucket")
    .setHeader("CamelAwsS3ObjectTags", constant(Map.of("project", "camel", "owner", "team-a")))
    .to("aws2-s3:my-bucket?operation=putObjectTagging");
```

**XML**

```xml
<route>
  <from uri="direct:storeWithTags"/>
  <setHeader name="CamelAwsS3Key">
    <constant>camel.txt</constant>
  </setHeader>
  <to uri="aws2-s3:my-bucket"/>
  <setHeader name="CamelAwsS3ObjectTags">
    <groovy>[project: 'camel', owner: 'team-a']</groovy>
  </setHeader>
  <to uri="aws2-s3:my-bucket?operation=putObjectTagging"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:storeWithTags
      steps:
        - setHeader:
            name: CamelAwsS3Key
            expression:
              constant:
                expression: camel.txt
        - to:
            uri: aws2-s3:my-bucket
        - setHeader:
            name: CamelAwsS3ObjectTags
            expression:
              groovy:
                expression: "[project: 'camel', owner: 'team-a']"
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: putObjectTagging
```

### Large Files

S3 takes at most 5 GB in one request. For large files, use `multiPartUpload=true`, which sends them in parts:

**Java**

```java
from("file:videos")
    .setHeader("CamelAwsS3Key", simple("videos/${file:name}"))
    .to("aws2-s3:my-bucket?multiPartUpload=true");
```

**XML**

```xml
<route>
  <from uri="file:videos"/>
  <setHeader name="CamelAwsS3Key">
    <simple>videos/${file:name}</simple>
  </setHeader>
  <to uri="aws2-s3:my-bucket?multiPartUpload=true"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:videos
      steps:
        - setHeader:
            name: CamelAwsS3Key
            expression:
              simple:
                expression: "videos/${file:name}"
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              multiPartUpload: true
```

-   **The size of a part** is 25 MB, or what you set with `partSize`, in bytes. S3 wants at least 5 MB, and at most 10,000 parts. So with the default, a file can have 244 GB.
    
-   **A stream** of unknown length is sent while it is read, with one part in memory. Without `multiPartUpload`, Camel must copy it first to know its length.
    
-   **When it fails**, Camel tells S3 to delete the parts.
    

See also [Large Payloads](../../../manual/large-payloads.md).

### copyObject

Copy an object between buckets using destination headers:

**Java**

```java
from("direct:start")
    .setHeader("CamelAwsS3BucketDestinationName", constant("camelDestinationBucket"))
    .setHeader("CamelAwsS3Key", constant("camelKey"))
    .setHeader("CamelAwsS3DestinationKey", constant("camelDestinationKey"))
    .to("aws2-s3:my-bucket?operation=copyObject")
    .to("mock:result");
```

**XML**

```xml
<route>
  <from uri="direct:start"/>
  <setHeader name="CamelAwsS3BucketDestinationName"><constant>camelDestinationBucket</constant></setHeader>
  <setHeader name="CamelAwsS3Key"><constant>camelKey</constant></setHeader>
  <setHeader name="CamelAwsS3DestinationKey"><constant>camelDestinationKey</constant></setHeader>
  <to uri="aws2-s3:my-bucket?operation=copyObject"/>
  <to uri="mock:result"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:start
      steps:
        - setHeader:
            name: CamelAwsS3BucketDestinationName
            expression:
              constant:
                expression: "camelDestinationBucket"
        - setHeader:
            name: CamelAwsS3Key
            expression:
              constant:
                expression: "camelKey"
        - setHeader:
            name: CamelAwsS3DestinationKey
            expression:
              constant:
                expression: "camelDestinationKey"
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: copyObject
        - to:
            uri: mock:result
```

This copies the object `camelKey` from `my-bucket` to `camelDestinationBucket` with the key `camelDestinationKey`.

`copyObject` also applies the `CamelAwsS3CannedAcl`, `CamelAwsS3Metadata` (sending `MetadataDirective.REPLACE` when the map is non-empty), and `CamelAwsS3StorageClass` headers, as well as the `storageClass` endpoint option. With `MetadataDirective.REPLACE`, S3 replaces system metadata too (`Content-Type`, `Cache-Control`, `Content-Disposition`, and `Content-Encoding`), so `copyObject` forwards `CamelAwsS3ContentType`, `CamelAwsS3ContentControl`, `CamelAwsS3ContentDisposition`, and `CamelAwsS3ContentEncoding` when set; otherwise S3 defaults `Content-Type` to `binary/octet-stream` and drops the other system headers. Because the consumer and the `getObject` and `headObject` operations populate `CamelAwsS3Metadata` and `CamelAwsS3StorageClass`, a consume-then-copy or `getObject`\-then-copy route will forward those headers onto the copied object unless removed beforehand.

### getObjectRange

Download a specific byte range from an object using the `CamelAwsS3RangeStart` and `CamelAwsS3RangeEnd` headers:

**Java**

```java
from("direct:getStart")
    .setHeader("CamelAwsS3Key", constant("camel.txt"))
    .setHeader("CamelAwsS3RangeStart", constant("0"))
    .setHeader("CamelAwsS3RangeEnd", constant("9"))
    .to("aws2-s3:my-bucket?operation=getObjectRange");
```

**XML**

```xml
<route>
  <from uri="direct:getStart"/>
  <setHeader name="CamelAwsS3Key">
    <constant>camel.txt</constant>
  </setHeader>
  <setHeader name="CamelAwsS3RangeStart">
    <constant>0</constant>
  </setHeader>
  <setHeader name="CamelAwsS3RangeEnd">
    <constant>9</constant>
  </setHeader>
  <to uri="aws2-s3:my-bucket?operation=getObjectRange"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:getStart
      steps:
        - setHeader:
            name: CamelAwsS3Key
            expression:
              constant:
                expression: camel.txt
        - setHeader:
            name: CamelAwsS3RangeStart
            expression:
              constant:
                expression: "0"
        - setHeader:
            name: CamelAwsS3RangeEnd
            expression:
              constant:
                expression: "9"
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: getObjectRange
```

This returns the first 10 bytes (0 to 9) of the object.

### createDownloadLink

Make a link with which anybody can download the object, without an AWS account, for one hour:

**Java**

```java
from("direct:link")
    .setHeader("CamelAwsS3Key", constant("camel.txt"))
    .setHeader("CamelAwsS3DowloadLinkExpirationTime", constant("600000"))
    .to("aws2-s3:my-bucket?operation=createDownloadLink")
    .log("The link is ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:link"/>
  <setHeader name="CamelAwsS3Key">
    <constant>camel.txt</constant>
  </setHeader>
  <setHeader name="CamelAwsS3DowloadLinkExpirationTime">
    <constant>600000</constant>
  </setHeader>
  <to uri="aws2-s3:my-bucket?operation=createDownloadLink"/>
  <log message="The link is ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:link
      steps:
        - setHeader:
            name: CamelAwsS3Key
            expression:
              constant:
                expression: camel.txt
        - setHeader:
            name: CamelAwsS3DowloadLinkExpirationTime
            expression:
              constant:
                expression: "600000"
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: createDownloadLink
        - log:
            message: "The link is ${body}"
```

For another time, set the header `CamelAwsS3DowloadLinkExpirationTime` (written like this, without the `n`) to the number of milliseconds, here 10 minutes.

`createUploadLink` makes a link to store an object with a `PUT` request. Its header is `CamelAwsS3UploadLinkExpirationTime`.

> **Note**
> With your own `S3Client`, the link does not use its settings. Also give the region and the credentials as options of Camel, see [Connect to S3](../aws2-s3-component.md#_connect_to_s3).

### deleteObjects

Delete multiple objects in a single request. Requires a `List<String>` of keys via the `CamelAwsS3KeysToDelete` header:

**Java**

```java
from("direct:deleteSome")
    .setHeader("CamelAwsS3KeysToDelete", constant(List.of("key1", "key2", "key3")))
    .to("aws2-s3:my-bucket?operation=deleteObjects");
```

**XML**

```xml
<route>
  <from uri="direct:deleteSome"/>
  <setHeader name="CamelAwsS3KeysToDelete">
    <groovy>['key1', 'key2', 'key3']</groovy>
  </setHeader>
  <to uri="aws2-s3:my-bucket?operation=deleteObjects"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:deleteSome
      steps:
        - setHeader:
            name: CamelAwsS3KeysToDelete
            expression:
              groovy:
                expression: "['key1', 'key2', 'key3']"
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: deleteObjects
```

### restoreObject

Restore an archived object from Glacier storage:

**Java**

```java
from("direct:restore")
    .setHeader("CamelAwsS3Key", constant("old/2019.zip"))
    .setHeader("CamelAwsS3RestoreDays", constant("1"))
    .setHeader("CamelAwsS3RestoreTier", constant("Expedited"))
    .to("aws2-s3:my-bucket?operation=restoreObject");
```

**XML**

```xml
<route>
  <from uri="direct:restore"/>
  <setHeader name="CamelAwsS3Key">
    <constant>old/2019.zip</constant>
  </setHeader>
  <setHeader name="CamelAwsS3RestoreDays">
    <constant>1</constant>
  </setHeader>
  <setHeader name="CamelAwsS3RestoreTier">
    <constant>Expedited</constant>
  </setHeader>
  <to uri="aws2-s3:my-bucket?operation=restoreObject"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:restore
      steps:
        - setHeader:
            name: CamelAwsS3Key
            expression:
              constant:
                expression: old/2019.zip
        - setHeader:
            name: CamelAwsS3RestoreDays
            expression:
              constant:
                expression: "1"
        - setHeader:
            name: CamelAwsS3RestoreTier
            expression:
              constant:
                expression: Expedited
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: restoreObject
```

### putBucketPolicy

Set the policy of the bucket, here from the file `policy.json` of your application:

**Java**

```java
from("direct:policy")
    .setHeader("CamelAwsS3BucketPolicy", constant("resource:classpath:policy.json"))
    .to("aws2-s3:my-bucket?operation=putBucketPolicy");
```

**XML**

```xml
<route>
  <from uri="direct:policy"/>
  <setHeader name="CamelAwsS3BucketPolicy">
    <constant>resource:classpath:policy.json</constant>
  </setHeader>
  <to uri="aws2-s3:my-bucket?operation=putBucketPolicy"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:policy
      steps:
        - setHeader:
            name: CamelAwsS3BucketPolicy
            expression:
              constant:
                expression: "resource:classpath:policy.json"
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: putBucketPolicy
```

> **Note**
> S3 refuses a policy that makes the bucket public, with `403 AccessDenied`, unless you turn off its Block Public Access first.

## Encryption

S3 encrypts all objects by itself. To use your own key, which is in AWS KMS, give its ID. To read the object later, you need no option, only the permission to use the key:

**Java**

```java
from("direct:storeSecret")
    .setHeader("CamelAwsS3Key", constant("secret.txt"))
    .to("aws2-s3:my-bucket?useAwsKMS=true"
        + "&awsKMSKeyId=3f0637ad-296a-3dfe-a796-e60654fb128c");
```

**XML**

```xml
<route>
  <from uri="direct:storeSecret"/>
  <setHeader name="CamelAwsS3Key">
    <constant>secret.txt</constant>
  </setHeader>
  <to uri="aws2-s3:my-bucket?useAwsKMS=true&amp;awsKMSKeyId=3f0637ad-296a-3dfe-a796-e60654fb128c"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:storeSecret
      steps:
        - setHeader:
            name: CamelAwsS3Key
            expression:
              constant:
                expression: secret.txt
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              useAwsKMS: true
              awsKMSKeyId: 3f0637ad-296a-3dfe-a796-e60654fb128c
```

### A Key That AWS Does Not Have

You can also send a key of your own with each request. S3 uses it, and forgets it. Then you need the same key to read the object:

```java
byte[] secretKey = generateSecretKey();
String b64Key = Base64.getEncoder().encodeToString(secretKey);
String b64KeyMd5 = Md5Utils.md5AsBase64(secretKey);

String awsEndpoint = "aws2-s3:my-bucket?useCustomerKey=true&customerAlgorithm=AES256"
    + "&customerKeyId=RAW(" + b64Key + ")&customerKeyMD5=RAW(" + b64KeyMd5 + ")";

from("direct:putObject")
    .setHeader("CamelAwsS3Key", constant("test.txt"))
    .setBody(constant("Test"))
    .to(awsEndpoint);
```

> **Note**
> S3 does not allow this for new buckets, from April 2026 on, and answers `403 AccessDenied`. Allow it first in the bucket, with `PutBucketEncryption` and `BlockedEncryptionTypes` set to `NONE`.

## The Answer as JSON

Operations such as `listObjects` give you Java objects of the AWS library. To have JSON, use the data type `aws2-s3:application-json`:

**Java**

```java
from("direct:list")
    .to("aws2-s3:my-bucket?operation=listObjects")
    .transformDataType("aws2-s3:application-json")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="direct:list"/>
  <to uri="aws2-s3:my-bucket?operation=listObjects"/>
  <transformDataType toType="aws2-s3:application-json"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:list
      steps:
        - to:
            uri: aws2-s3:my-bucket
            parameters:
              operation: listObjects
        - transformDataType:
            toType: aws2-s3:application-json
        - log:
            message: "${body}"
```

The names are those of AWS, such as `Key` and `Size`. Empty fields are left out, and a time is in milliseconds. The content of an object, from `getObject`, is not changed.

## Requests of the AWS Library

When there is no header for what you need, make the request yourself, with `pojoRequest=true`:

```java
from("direct:listMany")
    .setBody(constant(ListObjectsV2Request.builder()
        .bucket("my-bucket").prefix("invoices/").build()))
    .to("aws2-s3:my-bucket?operation=listObjects&pojoRequest=true");
```

## Minimum IAM Permissions

### To Read a Bucket

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-bucket"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

With `deleteAfterRead=false`, leave out `s3:DeleteObject`. With `moveAfterRead`, you also need `s3:PutObject` for the objects of the other bucket, and `s3:ListBucket` for that bucket.

### To Store Objects

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-bucket"
    },
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

With `autoCreateBucket=true`, you also need `s3:CreateBucket` for the bucket. The operations need the permission of the same name, such as `s3:GetObject` for `getObject`.