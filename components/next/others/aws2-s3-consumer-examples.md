# AWS S3 - Reading Objects

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to AWS S3 Component](../aws2-s3-component.md)

How to choose the objects that your route reads, and what to do with them afterwards.

## Move the Objects

Without more options, an object is deleted when your route is done with it. Use `moveAfterRead` to keep it in another bucket:

**Java**

```java
from("aws2-s3:my-bucket?moveAfterRead=true"
        + "&destinationBucket=my-archive"
        + "&destinationBucketPrefix=RAW(${date:now:yyyy/MM/dd}/)")
    .to("bean:invoices?method=pay");
```

**XML**

```xml
<route>
  <from uri="aws2-s3:my-bucket?moveAfterRead=true&amp;destinationBucket=my-archive&amp;destinationBucketPrefix=RAW(${date:now:yyyy/MM/dd}/)"/>
  <to uri="bean:invoices?method=pay"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-s3:my-bucket
      parameters:
        moveAfterRead: true
        destinationBucket: my-archive
        destinationBucketPrefix: "RAW(${date:now:yyyy/MM/dd}/)"
      steps:
        - to:
            uri: bean:invoices
            parameters:
              method: pay
```

Here, `report.csv` becomes `2027/01/31/report.csv` in the other bucket. Put an expression in `RAW()`, as above. There is also `destinationBucketSuffix`, for the end of the key. Without these two options, the key stays the same.

You can also move the object inside the same bucket, like to another folder. Then always use a `prefix`, or else Camel finds the moved object again:

**Java**

```java
from("aws2-s3:my-bucket?prefix=in/&moveAfterRead=true"
        + "&removePrefixOnMove=true&destinationBucket=my-bucket"
        + "&destinationBucketPrefix=done/")
    .to("bean:invoices?method=pay");
```

**XML**

```xml
<route>
  <from uri="aws2-s3:my-bucket?prefix=in/&amp;moveAfterRead=true&amp;removePrefixOnMove=true&amp;destinationBucket=my-bucket&amp;destinationBucketPrefix=done/"/>
  <to uri="bean:invoices?method=pay"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-s3:my-bucket
      parameters:
        prefix: in/
        moveAfterRead: true
        removePrefixOnMove: true
        destinationBucket: my-bucket
        destinationBucketPrefix: done/
      steps:
        - to:
            uri: bean:invoices
            parameters:
              method: pay
```

This moves `in/report.csv` to `done/report.csv`.

To change the object on its way, write the new one with a second S3 endpoint. It has the same key, as the header `CamelAwsS3Key` is still there:

**Java**

```java
from("aws2-s3:my-bucket")
    .to("bean:invoices?method=clean")
    .to("aws2-s3:my-clean-bucket");
```

**XML**

```xml
<route>
  <from uri="aws2-s3:my-bucket"/>
  <to uri="bean:invoices?method=clean"/>
  <to uri="aws2-s3:my-clean-bucket"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-s3:my-bucket
      steps:
        - to:
            uri: bean:invoices
            parameters:
              method: clean
        - to:
            uri: aws2-s3:my-clean-bucket
```

The bucket is the one of the second endpoint, and not the one in the header `CamelAwsS3BucketName`.

## Keep the Objects

With `deleteAfterRead=false`, the objects stay where they are, and **each poll reads them again**. Let the [Idempotent Consumer](../eips/idempotentConsumer-eip.md) skip the ones that you had already:

**Java**

```java
from("aws2-s3:my-bucket?deleteAfterRead=false")
    .idempotentConsumer(
        simple("${header.CamelAwsS3Key}-${header.CamelAwsS3ETag}"))
            .idempotentRepository("myRepository")
        .to("bean:invoices?method=pay")
    .end();
```

**XML**

```xml
<route>
  <from uri="aws2-s3:my-bucket?deleteAfterRead=false"/>
  <idempotentConsumer idempotentRepository="myRepository">
    <simple>${header.CamelAwsS3Key}-${header.CamelAwsS3ETag}</simple>
    <to uri="bean:invoices?method=pay"/>
  </idempotentConsumer>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-s3:my-bucket
      parameters:
        deleteAfterRead: false
      steps:
        - idempotentConsumer:
            idempotentRepository: myRepository
            expression:
              simple:
                expression: "${header.CamelAwsS3Key}-${header.CamelAwsS3ETag}"
            steps:
              - to:
                  uri: bean:invoices
                  parameters:
                    method: pay
```

The ETag changes with the content, so an object with new content is read again. But Camel still downloads all objects at each poll. For a bucket with many objects, move them instead.

## Choose the Objects

 
| You want | Use |
| --- | --- |
| The objects of a folder | `prefix=invoices/` |
| Only PDF files | A filter in your route, see below |
| One object | `fileName=reports/summary.pdf`. This is the whole key, and not a pattern |
| To wait until all objects are there | `doneFileName=ready.done`. Camel reads the bucket only when an object with this key exists |
| No folders | `includeFolders=false`. Some tools store an empty object for a folder, with a `/` at the end of the key |
| An object whose key is in the message | [getObject](aws2-s3-producer-operations.md#_getting_an_object_whose_key_is_known_at_runtime), and not the consumer |

-   **The done file** is read by your route like the others, and deleted with them. To leave it out, use a `prefix` that it does not have. There is one done file for the whole bucket, and not one for each object.
    
-   **With `fileName`**, nothing happens while there is no such object.
    

A filter in the route does not help against the deletion: **also the objects that it drops are deleted**. So give your files a folder of their own, or keep all objects:

**Java**

```java
from("aws2-s3:my-bucket?deleteAfterRead=false&prefix=invoices/")
    .filter(simple("${header.CamelAwsS3Key} endsWith '.pdf'"))
        .to("bean:invoices?method=pay");
```

**XML**

```xml
<route>
    <from uri="aws2-s3:my-bucket?deleteAfterRead=false&amp;prefix=invoices/"/>
    <filter>
        <simple>${header.CamelAwsS3Key} endsWith '.pdf'</simple>
        <to uri="bean:invoices?method=pay"/>
    </filter>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-s3:my-bucket
      parameters:
        deleteAfterRead: false
        prefix: invoices/
      steps:
        - filter:
            expression:
              simple:
                expression: "${header.CamelAwsS3Key} endsWith '.pdf'"
            steps:
              - to:
                  uri: bean:invoices
                  parameters:
                    method: pay
```

## Large Objects

By default, Camel reads each object into memory, as a byte array. For large objects, use `includeBody=false`. Then the body is a stream, and the file goes to its target piece by piece:

**Java**

```java
from("aws2-s3:my-bucket?includeBody=false")
    .setHeader("CamelFileName", simple("${header.CamelAwsS3Key}"))
    .to("file:downloads");
```

**XML**

```xml
<route>
  <from uri="aws2-s3:my-bucket?includeBody=false"/>
  <setHeader name="CamelFileName">
    <simple>${header.CamelAwsS3Key}</simple>
  </setHeader>
  <to uri="file:downloads"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: aws2-s3:my-bucket
      parameters:
        includeBody: false
      steps:
        - setHeader:
            name: CamelFileName
            expression:
              simple:
                expression: "${header.CamelAwsS3Key}"
        - to:
            uri: file:downloads
```

Begin to read the stream within 60 seconds, as the AWS library closes it after that. So do slow work afterwards.

To get only the headers, such as the size and the date, use `ignoreBody=true`. The content is not downloaded.

## How Fast, and in Which Order

Camel looks into the bucket every half second, and reads up to 10 objects each time, one after the other.

 
| You want | Use |
| --- | --- |
| Fewer requests, as AWS bills them | `delay=60000`, for once in a minute |
| More objects in each poll | `maxMessagesPerPoll=100`. At most 1,000 are possible |
| To go on at once while there are more | `greedy=true` |

S3 lists the objects by their key, and not by their date. When the order is important, put the time into the key, such as `2027-01-31-1001.csv`.

## Several Instances of Your Application

S3 has no locks. When two instances read the same bucket, **both can get the same object**, and it is processed twice. So let only one of them read, with the [Master](../master-component.md) component. When it stops, another one goes on:

**Java**

```java
from("master:invoices:aws2-s3:my-bucket")
    .to("bean:invoices?method=pay");
```

**XML**

```xml
<route>
  <from uri="master:invoices:aws2-s3:my-bucket"/>
  <to uri="bean:invoices?method=pay"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: master:invoices:aws2-s3:my-bucket
      steps:
        - to:
            uri: bean:invoices
            parameters:
              method: pay
```

It needs a cluster service, such as the one for Kubernetes, see [Clustering](../../../manual/clustering.md).

For many objects, let S3 tell you about new objects: it can send an event to a queue, which you read with [AWS SQS](../aws2-sqs-component.md). All instances can read from the queue, and you do not need to list the bucket.

## Collect the Objects of a Poll

Each message has the [batch properties](../../../manual/batch-consumer.md), such as `CamelBatchSize`, so that you can collect all objects of a poll with an [Aggregate](../eips/aggregate-eip.md).

But `completionFromBatchConsumer` can wait for ever for an object that was skipped, as another application has deleted it, or as it is a folder. Then the group is completed with objects of the next poll. So use `completionTimeout` instead, which is longer than your route needs for one object, and shorter than the `delay`.