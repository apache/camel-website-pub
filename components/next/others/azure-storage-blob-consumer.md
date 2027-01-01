# Azure Storage Blob - Reading Blobs

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Azure Storage Blob Component](../azure-storage-blob-component.md)

## Move a Blob When It Is Done

This route reads the blobs of the container `incoming`, and moves each one to the container `archive`:

**Java**

```java
from("azure-storage-blob:myaccount/incoming?moveAfterRead=true"
        + "&destinationContainer=archive")
    .to("bean:orders");
```

**XML**

```xml
<route>
  <from uri="azure-storage-blob:myaccount/incoming?moveAfterRead=true&amp;destinationContainer=archive"/>
  <to uri="bean:orders"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-storage-blob:myaccount/incoming
      parameters:
        moveAfterRead: true
        destinationContainer: archive
      steps:
        - to:
            uri: bean:orders
```

Camel moves the blob after the route is done. When the route fails, the blob stays where it is, and Camel reads it again the next time. The container `archive` must exist, in the same account.

These options change the name of the moved blob:

 
| Option | What it does |
| --- | --- |
| `removePrefixOnMove=true` | Takes the `prefix` of the endpoint away from the name |
| `destinationBlobPrefix` | Puts this text before the name |
| `destinationBlobSuffix` | Puts this text after the name |

So with `prefix=new/&removePrefixOnMove=true&destinationBlobPrefix=done/&destinationBlobSuffix=.ok`, the blob `new/order1.csv` becomes `done/order1.csv.ok`.

## Delete It, or Keep It

To delete the blob instead, use `deleteAfterRead=true`. This also happens only when the route worked.

> **Warning**
> Without one of the two options, Camel reads **all** blobs again each time, twice a second.

When you must not change the container, let the route remember the names that it has seen, with the [Idempotent Consumer](../eips/idempotentConsumer-eip.md). Make the time between two looks longer too, as Camel still downloads the blobs each time:

**Java**

```java
from("azure-storage-blob:myaccount/reports?delay=5m")
    .idempotentConsumer(header("CamelAzureStorageBlobBlobName"))
        .idempotentRepository("seen")
        .to("bean:reports");
```

**XML**

```xml
<route>
  <from uri="azure-storage-blob:myaccount/reports?delay=5m"/>
  <idempotentConsumer idempotentRepository="seen">
    <header>CamelAzureStorageBlobBlobName</header>
    <to uri="bean:reports"/>
  </idempotentConsumer>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-storage-blob:myaccount/reports
      parameters:
        delay: 5m
      steps:
        - idempotentConsumer:
            idempotentRepository: seen
            expression:
              header:
                expression: CamelAzureStorageBlobBlobName
            steps:
              - to:
                  uri: bean:reports
```

The repository `seen` is a bean. Use one that stores the names in a database or a file, so that they are there after a restart.

## Choose the Blobs

 
| Option | What Camel reads |
| --- | --- |
| `prefix=orders/` | Blobs with a name that starts with this text. Azure looks for them, so this is fast |
| `regex=.*\.csv` | Blobs whose whole name fits. Camel lists all blobs, and chooses then. `prefix` is not used with it |
| `blobName=prices.csv` | Only this blob |
| `maxMessagesPerPoll=10` | At most 10 blobs each time. Without it, Camel opens **all** blobs before the first one goes through your route |

## Large Blobs

The body is a stream that comes from Azure while your route reads it. With the option `fileDir`, Camel first downloads the blob into this folder, and the body is the file:

**Java**

```java
from("azure-storage-blob:myaccount/videos?fileDir=/tmp/videos"
        + "&deleteAfterRead=true")
    .log("${body}");
```

**XML**

```xml
<route>
  <from uri="azure-storage-blob:myaccount/videos?fileDir=/tmp/videos&amp;deleteAfterRead=true"/>
  <log message="${body}"/>
</route>
```

**YAML**

```yaml
- route:
    from:
      uri: azure-storage-blob:myaccount/videos
      parameters:
        fileDir: /tmp/videos
        deleteAfterRead: true
      steps:
        - log:
            message: "${body}"
```

> **Note**
> Camel does not delete the file in `fileDir`.

When somebody writes the blob while you read the stream, Azure stops with the status 412 and `ConditionNotMet`. So you never get one half of the old and one half of the new blob. With `deleteAfterRead` or `moveAfterRead`, Camel tries the blob again the next time. Large blobs on a slow network have this problem more often, and `fileDir` makes the time shorter.

## Several Instances

> **Caution**
> There is no lock. When two instances of your application read the same container, both can get the same blob.

Let only one of them read, with the [Master](../master-component.md) component. Or let Azure tell you about new blobs: Event Grid puts a message for each new blob into a queue, and each message goes to one instance only. Read it with [Storage Queue](../azure-storage-queue-component.md) or [Service Bus](../azure-servicebus-component.md), and get the blob with the operation `getBlob`.