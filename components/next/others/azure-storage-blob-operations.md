# Azure Storage Blob - Writing and Managing Blobs

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Azure Storage Blob Component](../azure-storage-blob-component.md)

The examples use the login of [the component page](../azure-storage-blob-component.md#_login). The name of the blob is in the option `blobName`, or in the header `CamelAzureStorageBlobBlobName`.

> **Caution**
> The header is stronger than the option. When your route starts with an `azure-storage-blob` consumer, the header has the name of the blob that came in. To write to another name, set the header again. When the content has changed too, see [Read, Change and Write](../azure-storage-blob-component.md#_read_change_and_write).

## Write a Large File

For files of hundreds of megabytes, use `uploadBlockBlobChunked`. It sends several parts at the same time:

**Java**

```java
from("file:videos")
    .setHeader("CamelAzureStorageBlobBlobName", simple("${file:name}"))
    .to("azure-storage-blob:myaccount/videos?operation=uploadBlockBlobChunked"
        + "&blockSize=52428800&maxConcurrency=4");
```

**XML**

```xml
<route>
  <from uri="file:videos"/>
  <setHeader name="CamelAzureStorageBlobBlobName">
    <simple>${file:name}</simple>
  </setHeader>
  <to uri="azure-storage-blob:myaccount/videos?operation=uploadBlockBlobChunked&amp;blockSize=52428800&amp;maxConcurrency=4"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: file:videos
      steps:
        - setHeader:
            name: CamelAzureStorageBlobBlobName
            expression:
              simple:
                expression: "${file:name}"
        - to:
            uri: azure-storage-blob:myaccount/videos
            parameters:
              operation: uploadBlockBlobChunked
              blockSize: 52428800
              maxConcurrency: 4
```

Each part has the size `blockSize`, in bytes (here 50 MiB), and `maxConcurrency` is how many go at the same time. This needs about 200 MiB of memory here, which is one times the other. A file of up to 256 MiB still goes in one request. Change this with `maxSingleUploadSize`.

## Read One Blob

The operation `getBlob` gives you the blob in the body, as a stream:

**Java**

```java
from("direct:report")
    .to("azure-storage-blob:myaccount/reports?operation=getBlob"
        + "&blobName=july.csv")
    .to("file:in?fileName=july.csv");
```

**XML**

```xml
<route>
  <from uri="direct:report"/>
  <to uri="azure-storage-blob:myaccount/reports?operation=getBlob&amp;blobName=july.csv"/>
  <to uri="file:in?fileName=july.csv"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:report
      steps:
        - to:
            uri: azure-storage-blob:myaccount/reports
            parameters:
              operation: getBlob
              blobName: july.csv
        - to:
            uri: file:in
            parameters:
              fileName: july.csv
```

`downloadBlobToFile` with the option `fileDir` does the same in one step. When the blob does not exist, both fail with the status 404. When the body is an `OutputStream`, `getBlob` writes into it.

## Make a Link

With a link, somebody without an account can download the blob for a limited time:

**Java**

```java
from("direct:link")
    .to("azure-storage-blob:myaccount/reports?operation=downloadLink"
        + "&blobName=july.pdf&downloadLinkExpiration=600000")
    .log("${header.CamelAzureStorageBlobDownloadLink}");
```

**XML**

```xml
<route>
  <from uri="direct:link"/>
  <to uri="azure-storage-blob:myaccount/reports?operation=downloadLink&amp;blobName=july.pdf&amp;downloadLinkExpiration=600000"/>
  <log message="${header.CamelAzureStorageBlobDownloadLink}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:link
      steps:
        - to:
            uri: azure-storage-blob:myaccount/reports
            parameters:
              operation: downloadLink
              blobName: july.pdf
              downloadLinkExpiration: 600000
        - log:
            message: "${header.CamelAzureStorageBlobDownloadLink}"
```

The link works for 10 minutes here. The time is in milliseconds, and the default is one hour. The link can only read this blob.

> **Caution**
> Camel signs the link with the key of the account. So this operation needs a login with `accessKey`, and does not work with `AZURE_IDENTITY`.

## Copy a Blob

This route copies `july.pdf` from the container `reports` to the container `archive`:

**Java**

```java
from("direct:copy")
    .setHeader("CamelAzureStorageBlobSourceBlobAccountName", constant("myaccount"))
    .setHeader("CamelAzureStorageBlobSourceBlobContainerName", constant("reports"))
    .to("azure-storage-blob:myaccount/archive?operation=copyBlob"
        + "&blobName=july.pdf&sourceBlobAccessKey=RAW({{azure.key}})");
```

**XML**

```xml
<route>
  <from uri="direct:copy"/>
  <setHeader name="CamelAzureStorageBlobSourceBlobAccountName">
    <constant>myaccount</constant>
  </setHeader>
  <setHeader name="CamelAzureStorageBlobSourceBlobContainerName">
    <constant>reports</constant>
  </setHeader>
  <to uri="azure-storage-blob:myaccount/archive?operation=copyBlob&amp;blobName=july.pdf&amp;sourceBlobAccessKey=RAW({{azure.key}})"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:copy
      steps:
        - setHeader:
            name: CamelAzureStorageBlobSourceBlobAccountName
            expression:
              constant:
                expression: myaccount
        - setHeader:
            name: CamelAzureStorageBlobSourceBlobContainerName
            expression:
              constant:
                expression: reports
        - to:
            uri: azure-storage-blob:myaccount/archive
            parameters:
              operation: copyBlob
              blobName: july.pdf
              sourceBlobAccessKey: "RAW({{azure.key}})"
```

The copy has the same name. The source can be in another account. `sourceBlobAccessKey` is the key of the account of the source.

## Find Blobs by Tags

Tags are names and values on a blob, and Azure can search for them. Put them on a blob with a `Map`:

**Java**

```java
from("direct:tag")
    .setBody(constant(Map.of("customer", "42", "state", "open")))
    .to("azure-storage-blob:myaccount/orders?operation=setBlobTags"
        + "&blobName=order1.csv");
```

**XML**

```xml
<route>
  <from uri="direct:tag"/>
  <setBody>
    <groovy>[customer: '42', state: 'open']</groovy>
  </setBody>
  <to uri="azure-storage-blob:myaccount/orders?operation=setBlobTags&amp;blobName=order1.csv"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:tag
      steps:
        - setBody:
            expression:
              groovy:
                expression: "[customer: '42', state: 'open']"
        - to:
            uri: azure-storage-blob:myaccount/orders
            parameters:
              operation: setBlobTags
              blobName: order1.csv
```

This replaces all tags that the blob has. Find the blobs of a customer in all containers of the account:

**Java**

```java
from("direct:find")
    .setBody(constant("\"customer\" = '42' AND \"state\" = 'open'"))
    .to("azure-storage-blob:myaccount?operation=findBlobsByTags")
    .split(body())
        .log("${body.containerName}/${body.name}");
```

**XML**

```xml
<route>
  <from uri="direct:find"/>
  <setBody>
    <constant>"customer" = '42' AND "state" = 'open'</constant>
  </setBody>
  <to uri="azure-storage-blob:myaccount?operation=findBlobsByTags"/>
  <split>
    <simple>${body}</simple>
    <log message="${body.containerName}/${body.name}"/>
  </split>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:find
      steps:
        - setBody:
            expression:
              constant:
                expression: "\"customer\" = '42' AND \"state\" = 'open'"
        - to:
            uri: azure-storage-blob:myaccount
            parameters:
              operation: findBlobsByTags
        - split:
            expression:
              simple:
                expression: "${body}"
            steps:
              - log:
                  message: "${body.containerName}/${body.name}"
```

A new tag can take a moment until the search finds it. With `AZURE_IDENTITY`, tags need the role _Storage Blob Data Owner_.

## Add to a Blob

An append blob is good for a log, as you can only add to its end. The operation `commitAppendBlob` creates the blob when it is not there:

**Java**

```java
from("direct:audit")
    .setBody(simple("${date:now:HH:mm:ss} ${body}\\n"))
    .to("azure-storage-blob:myaccount/logs?operation=commitAppendBlob"
        + "&blobName=audit.log");
```

**XML**

```xml
<route>
  <from uri="direct:audit"/>
  <setBody>
    <simple>${date:now:HH:mm:ss} ${body}\n</simple>
  </setBody>
  <to uri="azure-storage-blob:myaccount/logs?operation=commitAppendBlob&amp;blobName=audit.log"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:audit
      steps:
        - setBody:
            expression:
              simple:
                expression: '${date:now:HH:mm:ss} ${body}\n'
        - to:
            uri: azure-storage-blob:myaccount/logs
            parameters:
              operation: commitAppendBlob
              blobName: audit.log
```

You cannot add to a blob that `uploadBlockBlob` has made.

## Cheaper Storage

Blobs that you seldom read cost less in another tier:

_Java-only: the tier is an object of the Azure library_

```java
from("direct:cool")
    .setHeader("CamelAzureStorageBlobAccessTier", constant(AccessTier.COOL))
    .to("azure-storage-blob:myaccount/reports?operation=setBlobTier"
        + "&blobName=july.pdf");
```

The tiers are `HOT`, `COOL`, `COLD` and `ARCHIVE`. You cannot read a blob in `ARCHIVE`. To get it back, set the tier `HOT` or `COOL`. This takes hours. It is faster, and costs more, with the header `CamelAzureStorageBlobRehydratePriority` set to `RehydratePriority.HIGH`.

> **Tip**
> Azure can do this by itself, with a [lifecycle policy](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview).

## Snapshots and Versions

A snapshot keeps the blob as it is now. This route makes one before it writes the blob again:

**Java**

```java
from("direct:save")
    .to("azure-storage-blob:myaccount/reports?operation=createBlobSnapshot"
        + "&blobName=plan.txt")
    .log("The old one is ${header.CamelAzureStorageBlobSnapshotId}")
    .setBody(constant("The new plan"))
    .to("azure-storage-blob:myaccount/reports?operation=uploadBlockBlob"
        + "&blobName=plan.txt")
    .to("azure-storage-blob:myaccount/reports?operation=getBlob"
        + "&blobName=plan.txt")
    .log("It was: ${body}");
```

**XML**

```xml
<route>
  <from uri="direct:save"/>
  <to uri="azure-storage-blob:myaccount/reports?operation=createBlobSnapshot&amp;blobName=plan.txt"/>
  <log message="The old one is ${header.CamelAzureStorageBlobSnapshotId}"/>
  <setBody>
    <constant>The new plan</constant>
  </setBody>
  <to uri="azure-storage-blob:myaccount/reports?operation=uploadBlockBlob&amp;blobName=plan.txt"/>
  <to uri="azure-storage-blob:myaccount/reports?operation=getBlob&amp;blobName=plan.txt"/>
  <log message="It was: ${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:save
      steps:
        - to:
            uri: azure-storage-blob:myaccount/reports
            parameters:
              operation: createBlobSnapshot
              blobName: plan.txt
        - log:
            message: "The old one is ${header.CamelAzureStorageBlobSnapshotId}"
        - setBody:
            expression:
              constant:
                expression: The new plan
        - to:
            uri: azure-storage-blob:myaccount/reports
            parameters:
              operation: uploadBlockBlob
              blobName: plan.txt
        - to:
            uri: azure-storage-blob:myaccount/reports
            parameters:
              operation: getBlob
              blobName: plan.txt
        - log:
            message: "It was: ${body}"
```

The last step reads the **old** plan, as the header `CamelAzureStorageBlobSnapshotId` is still there. Remove the header to read the new one. The option `snapshotId` does the same.

When your account has versions turned on, Azure keeps each old version by itself. `listBlobVersions` lists them. Read one with the option `versionId` or the header `CamelAzureStorageBlobVersionId`. This works with `getBlob`, `downloadBlobToFile` and `downloadLink`.

## Protect a Blob

With a legal hold, nobody can change or delete the blob until you take the hold away with `false`:

**Java**

```java
from("direct:hold")
    .setHeader("CamelAzureStorageBlobLegalHold", constant("true"))
    .to("azure-storage-blob:myaccount/reports?operation=setBlobLegalHold"
        + "&blobName=july.pdf");
```

**XML**

```xml
<route>
  <from uri="direct:hold"/>
  <setHeader name="CamelAzureStorageBlobLegalHold">
    <constant>true</constant>
  </setHeader>
  <to uri="azure-storage-blob:myaccount/reports?operation=setBlobLegalHold&amp;blobName=july.pdf"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: direct:hold
      steps:
        - setHeader:
            name: CamelAzureStorageBlobLegalHold
            expression:
              constant:
                expression: "true"
        - to:
            uri: azure-storage-blob:myaccount/reports
            parameters:
              operation: setBlobLegalHold
              blobName: july.pdf
```

The account needs the immutability of versions for this. To protect a blob until a certain day, use `setBlobImmutabilityPolicy`, with the day as an `OffsetDateTime` in the header `CamelAzureStorageBlobImmutabilityPolicyExpiryTime`.

## Your Own Blocks and Pages

Use these only when you must decide yourself how a blob is made. This route makes one blob from two parts:

_Java-only: the blocks are objects of the component_

```java
from("direct:blocks")
    .process(e -> e.getMessage().setBody(List.of(
        BlobBlock.createBlobBlock(new ByteArrayInputStream("Hello ".getBytes())),
        BlobBlock.createBlobBlock(new ByteArrayInputStream("Camel".getBytes())))))
    .to("azure-storage-blob:myaccount/parts?operation=stageBlockBlobList"
        + "&blobName=hello.txt&commitBlockListLater=false");
```

By default, `stageBlockBlobList` only sends the blocks. The blob is there after `commitBlobBlockList`, with the list of the blocks in the body.

A page blob has pages of 512 bytes, which you can change one by one. The range is in a header:

_Java-only: the range is an object of the Azure library_

```java
from("direct:page")
    .setBody(constant(new byte[512]))
    .setHeader("CamelAzureStorageBlobPageBlobRange",
        constant(new PageRange().setStart(0).setEnd(511)))
    .to("azure-storage-blob:myaccount/disks?operation=uploadPageBlob"
        + "&blobName=disk1");
```

`resizePageBlob`, `clearPageBlob` and `getPageBlobRanges` take the same header.

## Login With a SAS Token

A SAS token gives access to one container for a limited time, so it is safer than the key of the account. Make it with the Azure command line:

```bash
az storage container generate-sas --account-name myaccount --name reports \
  --permissions rcwdl --expiry END-DATE --auth-mode login --as-user
```

Give it to Camel, and keep it secret like a password:

```properties
camel.component.azure-storage-blob.sas-token = {{env:AZURE_SAS_TOKEN}}
```

A token that is made with your login, as here, works for 7 days at most, so write a date such as `2027-06-30` for `END-DATE`. The letters are the rights: read, create, write, delete and list.