# Batch Consumer

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

Many consumers that [poll](scheduled-polling.md) find more than one message: three new files, ten objects in a bucket, 50 rows. This is a _batch_. Camel routes its messages one after the other, and each one knows its place in the batch.

This route makes one list of all files of a poll:

**Java**

```java
from("file:inbox?maxMessagesPerPoll=100")
    .convertBodyTo(String.class)
    .log("File ${exchangeProperty.CamelBatchIndex}"
        + " of ${exchangeProperty.CamelBatchSize}")
    .aggregate(constant(true), new GroupedBodyAggregationStrategy())
        .completionFromBatchConsumer()
        .log("All files of this poll: ${body}");
```

**XML**

```xml
<camel>
    <bean name="list"
          type="org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"/>
    <route>
        <from uri="file:inbox?maxMessagesPerPoll=100"/>
        <convertBodyTo type="String"/>
        <log message="File ${exchangeProperty.CamelBatchIndex} of ${exchangeProperty.CamelBatchSize}"/>
        <aggregate aggregationStrategy="list" completionFromBatchConsumer="true">
            <correlationExpression>
                <constant>true</constant>
            </correlationExpression>
            <log message="All files of this poll: ${body}"/>
        </aggregate>
    </route>
</camel>
```

**YAML**

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        maxMessagesPerPoll: 100
      steps:
        - convertBodyTo:
            type: String
        - log:
            message: "File ${exchangeProperty.CamelBatchIndex} of ${exchangeProperty.CamelBatchSize}"
        - aggregate:
            aggregationStrategy: "#class:org.apache.camel.processor.aggregate.GroupedBodyAggregationStrategy"
            completionFromBatchConsumer: true
            correlationExpression:
              constant:
                expression: "true"
            steps:
              - log:
                  message: "All files of this poll: ${body}"
```

With `completionFromBatchConsumer`, the [Aggregate](../components/4.22.x/eips/aggregate-eip.md) EIP waits for as many messages as the batch has. So do not remove messages with a filter before it.

## The place in the batch

Each message has these exchange properties:

  
| Property | Type | Description |
| --- | --- | --- |
| `CamelBatchSize` | `Integer` | How many messages this poll has |
| `CamelBatchIndex` | `Integer` | The number of this message. The first one is `0`. |
| `CamelBatchComplete` | `Boolean` | `true` for the last message of the poll |

To do something after the last message, use `${exchangeProperty.CamelBatchComplete}` as the condition of a [Filter](../components/4.22.x/eips/filter-eip.md).

## Limit the number of messages

The option `maxMessagesPerPoll` limits the size of a batch. The rest comes with the next poll. The default differs:

 
| Default | Components |
| --- | --- |
| No limit | [File](../components/4.22.x/file-component.md), [FTP](../components/4.22.x/ftp-component.md), [SFTP](../components/4.22.x/sftp-component.md), [SMB](../components/4.22.x/smb-component.md), [SQL](../components/4.22.x/sql-component.md), [JPA](../components/4.22.x/jpa-component.md), [MyBatis](../components/4.22.x/mybatis-component.md), [Mail](../components/4.22.x/mail-component.md), [Azure Storage Blob](../components/4.22.x/azure-storage-blob-component.md) |
| `10` | [AWS S3](../components/4.22.x/aws2-s3-component.md), [AWS SQS](../components/4.22.x/aws2-sqs-component.md), [AWS EventBridge](../components/4.22.x/aws2-eventbridge-component.md), [Minio](../components/4.22.x/minio-component.md), [IBM COS](../components/4.22.x/ibm-cos-component.md), [Huawei OBS](../components/4.22.x/hwcloud-obs-component.md), [CouchDB](../components/4.22.x/couchdb-component.md) |
| `50` | [Microsoft Teams](../components/next/microsoft-teams-component.md) |

Other batch consumers are [AWS CloudTrail](../components/4.22.x/aws-cloudtrail-component.md), [AWS Kinesis](../components/4.22.x/aws2-kinesis-component.md), [AWS DynamoDB Streams](../components/4.22.x/aws2-ddbstream-component.md), [JOOQ](../components/4.22.x/jooq-component.md), [Keycloak](../components/4.22.x/keycloak-component.md), and [Slack](../components/4.22.x/slack-component.md). See the page of the component for its limit.

Where there is no limit, set one when thousands of messages can be waiting. With `0` or a negative number, there is no limit.

> **Important**
> The file components apply the limit before they sort. To get the first 100 files by name, set `eagerMaxMessagesPerPoll=false` together with `sortBy=file:name`.

See [Scheduled Polling](scheduled-polling.md) for how to get the rest at once and not after the next delay.

## Shutdown and health

-   When the application stops, a consumer finishes the message it works on, and leaves the rest of the batch for the next start. To finish the whole batch, set `shutdownRunningTask` to `CompleteAllTasks`. See [Graceful Shutdown](graceful-shutdown.md#_shutdownrunningtask).
    
-   A poll takes as long as the route needs for all of its messages. To see in the health check when one hangs, set `healthCheckMaxPollDuration`. See [Health Checks](health-check.md#_detecting_a_poll_that_hangs).
    

## Many records in one message

Some components can put all records in **one** message, with a list as the body. This is another thing, and there are no batch properties then. Examples are `batching=true` of [Kafka](../components/4.22.x/kafka-component.md), and `useIterator=false` of SQL.